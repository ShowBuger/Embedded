# OTA 与 Bootloader 项目面试问答

> 简历描述：高可靠 OTA 与 Bootloader 实现 —— 独立开发 Bootloader，Flash 规划为 4 分区（Bootloader / App-A / App-B / 参数区）；新固件经 UART 分包接收，CRC32 校验后写入备用分区，支持启动失败自动回滚，实现无损固件升级。
## 一、方案与架构

### Q1. 讲一下你这个 OTA 项目的整体架构？

**回答要点**
- 目标芯片：STM32G431CBT6，Flash 128KB，SRAM 32KB，单 Bank。
- 方案：Bootloader + A/B 双备份 + 参数区，"安全升级"模式。
- 上位机通过 UART（115200，8N1，IDLE 中断 + DMA-like 接收）把固件分包发下来；Bootloader 校验 CRC32 后写入**备用分区**（非当前运行的那个），然后置位 `update_pending` 标志。下次复位 Bootloader 读到标志就切换 active 分区，把控制权交给新固件。
- 新固件启动后调用 `Bootloader_AppConfirmBoot()` 清零 `boot_count`，表示"启动成功"。如果新固件跑飞，`boot_count` 没被清零，Bootloader 下次发现超过阈值就自动回滚到旧分区。

**追问预案**
- *为什么不用 IAP 内置方案？* —— 灵活性差，CubeMX 的 IAP example 没有双分区、没有回滚、没有协议层。
- *为什么选 UART 不选 CAN / USB / WiFi？* —— 开发板只有 UART；协议层是抽象的，换物理层只需换接收驱动。

---

### Q2. Flash 分区为什么分 4 块？具体怎么分的？

**回答要点**

| 分区         | 起始地址       | 大小           | 用途                                             |
| ---------- | ---------- | ------------ | ---------------------------------------------- |
| Bootloader | 0x08000000 | 16 KB (8 页)  | 升级器本体，不参与 OTA                                  |
| App-A      | 0x08004000 | 48 KB (24 页) | 应用槽位 0                                         |
| App-B      | 0x08010000 | 48 KB (24 页) | 应用槽位 1（备份）                                     |
| Params     | 0x0801C000 | 16 KB (8 页)  | 启动参数（active 分区、各 App 的 size/CRC/版本、boot_count） |

- G431 每页 2KB。所有分区都**对齐到页**，是 Flash 擦除的最小单位要求。
- A、B 容量对称 48KB，保证任何一块都能装下完整 App。
- 参数区单独占 8 页是为了**写参数不会误擦 App**；实际只用首页，其他页是保留（后续扩展日志 / 配置）。

**追问预案**
- *为什么不是 2 分区（只 Bootloader + App）？* —— 覆盖式升级不可回滚，掉电/校验失败就变砖。
- *Bootloader 16KB 够吗？* —— 实测本项目 Bootloader 代码 + CRC + HAL 大约 10KB，留 6KB 余量。
- *参数区为什么不用 EEPROM 模拟库？* —— 代码量大，本项目写入频率低（每次升级 2~3 次），自己用 magic + CRC 的方式足够。

---

### Q3. 为什么要做 A/B 双备份？单分区升级不行吗？

**回答要点**
- 单分区升级的三大风险：
  1. **擦除后掉电** → App 区全 0xFF，下次上电变砖。
  2. **写入过程中掉电** → App 不完整，跳转即 HardFault。
  3. **新固件自身有 bug** → 启动失败，又没办法回到旧版本。
- A/B 方案的关键性质：**升级过程不动 active 分区**。即使备份分区写到一半掉电，只要不置位 `update_pending`，下次照样跑 active 分区的旧固件。
- 回滚机制：新固件启动 N 次都没调 `Bootloader_AppConfirmBoot`，Bootloader 自动切回旧 active。对应代码中 `BOOT_MAX_RETRY = 3`。

**追问预案**
- *参数区如果写到一半掉电呢？* —— 用 magic + CRC 校验，读出来 CRC 不对就用默认值，避免读到残缺数据。写之前先擦整页（原子的），擦完后写入是单次双字，两个操作中只有一个会出错，不会同时坏。

---

## 二、Flash 操作细节

### Q4. STM32G4 的 Flash 编程有什么特殊之处？

**回答要点**
- **写入必须按双字（64 bit）对齐**。G4 比 F1/F4 严格，不能写半字或字节。这是因为 G4 每个双字带 ECC 校验位，写入时硬件一次计算 ECC 并落盘。
- **同一地址只能写一次**。重写不擦除会触发 ECC 错误，读出来直接 BusFault。
- 擦除最小单位是 1 页 = 2KB。
- 必须先 `HAL_FLASH_Unlock()` 才能擦/写，完事立刻 Lock。

**追问预案**
- *如果固件不是 8 字节整数倍怎么办？* —— 用 0xFF 补齐到 8。0xFF 是擦除后的默认值，不影响程序执行（多出来的字节不在 .text/.data 范围内）。
- *ECC 是啥？* —— G4 每 64 bit 数据配 8 bit ECC。写时硬件计算 ECC 写入辅助区，读时硬件校验。读到 ECC 错误的地址 CPU 抛 BusFault。这也是为什么不能对同一位置重复写——第二次写会让 ECC 区也要写第二次，触发错误。

---

### Q5. 你怎么处理 UART 分包和 8 字节对齐的冲突？

**回答要点**
- 上位机每包 DATA 长度不一定是 8 的倍数（比如 1024、512 这种虽然是 8 的倍数，但协议允许任意长度）。
- 实现上维护一个 8 字节对齐缓冲区 `align_buf[8]` 和一个计数 `align_len`：
  - 来的每个字节先塞进 `align_buf`
  - `align_len == 8` 时刷到 Flash，`flash_cursor += 8`，清空缓冲
  - OTA 结束时如果 `align_len > 0`，用 0xFF 补齐到 8 字节再写最后一次

```c
for (uint16_t i = 0; i < data_len; i++) {
    align_buf[align_len++] = data[i];
    if (align_len == 8) {
        Flash_WriteData(target_addr + flash_cursor, align_buf, 8);
        flash_cursor += 8;
        align_len = 0;
    }
}
```

**追问预案**
- *为什么不等收完整个固件再一次性写？* —— 固件 48KB，SRAM 只有 32KB，装不下。
- *为什么不攒一页（2KB）再写？* —— 会好一点，但 SRAM 占用也大；而且 Flash 双字编程本身没有 batching 加速，累积反而增加掉电丢失窗口。

---

### Q6. 擦除一整个备份分区（48KB / 24 页）要多久？会不会阻塞接收？

**回答要点**
- G431 擦一页约 22~25 ms，24 页约 550ms。这段时间 CPU 被 HAL_FLASHEx_Erase 卡住。
- 实际做法：**把擦除放在 `OTA_START` 命令处理里，握手后、发数据前一次性擦完**，响应 `OTA_STS_OK` 才让上位机发数据。上位机要在收到 START 的 ACK 后再开始发数据。
- 这样数据包到来时 Flash 是"干净的"，写入期间单次写只要约 80μs，115200 波特率下一包 1KB 传输约 89ms >> 写 1KB 用 ~10ms，不会阻塞。

**追问预案**
- *为什么不边擦边收？* —— HAL 擦除是阻塞的，IDLE 中断能到但 UART FIFO 只有 8 字节，擦单页 22ms 内能涨到上限，后续会丢数据。如果要边擦边收，需要改成分块擦除 + 非阻塞，复杂度不值。

---

## 三、协议与接收

### Q7. 你的 OTA 协议帧格式是什么？

**回答要点**

**请求帧（上位机 → MCU）**：
```
+------+-----+------+------+---------+-------+
| SOF  | CMD | SEQ  | LEN  |  DATA   | CRC32 |
| 2B   | 1B  | 2B   | 2B   | 0~1024B |  4B   |
+------+-----+------+------+---------+-------+
SOF = 0xAA 0x55
```

**响应帧（MCU → 上位机）**：SOF + CMD + STATUS + CRC32 = 8B。

**命令码**：`HANDSHAKE / START / DATA / END / REBOOT`。

**设计考量**：
- SOF 双字节幻数：过滤串口噪声和误触发。
- CMD 单字节：好扩展。
- SEQ：检测丢包、乱序、重传。
- LEN：边界清晰，避免以固定长度粘包。
- 全帧 CRC32：链路层纠错。
- 单帧最大 DATA = 1024 字节：平衡传输效率（过小开销大）和 RAM 占用（G431 只有 32KB SRAM）。

---

### Q8. 为什么既有 SEQ 又有 CRC32？作用不重复吗？

**回答要点**
- **CRC 解决"帧内容是否正确"**：对抗线路噪声、波特率漂移导致的位翻转。CRC 不对就要求重传这一帧。
- **SEQ 解决"帧是否按顺序到达"**：对抗丢帧、重复帧、交错帧。
  - SEQ 跳号 → 丢了前面某包，返回 `ERR_SEQ`，上位机回退重发。
  - SEQ 回溯 → 上位机重传（可能是我们的 ACK 丢了，上位机以为没收到）。
- 两者正交：一个管**内容完整性**，一个管**流完整性**。

**追问预案**
- *为什么不加窗口和滑动重传？* —— UART 半双工、点对点、低速场景，stop-and-wait 足够；加窗口复杂度高收益小。
- *CRC 用 CRC16 够不够？* —— 1KB 数据 CRC16 的碰撞概率约 1/65536，CRC32 约 1/4G。CRC32 计算代价在 G4 上可忽略，直接用 CRC32 更稳。

---

### Q9. UART 接收是怎么实现的？为什么选 ReceiveToIdle_IT？

**回答要点**
- 用 HAL 的 `HAL_UARTEx_ReceiveToIdle_IT`：**接收到达指定长度或检测到 IDLE 空闲帧**时触发回调。
- 为什么不用纯字节中断或阻塞接收？
  - 字节中断（`HAL_UART_Receive_IT`）要自己判断帧边界，耗 CPU 还易错。
  - 阻塞接收（`HAL_UART_Receive`）无法并行做其他事。
- IDLE 机制的优势：**不需要预先知道本包长度**，上位机发完自然空闲，硬件自动告诉我们"一包来了"。

**关键实现**：
```c
void HAL_UARTEx_RxEventCallback(UART_HandleTypeDef *huart, uint16_t Size)
{
    if (huart->Instance == USART1) {
        if (!frame_ready && Size <= OTA_FRAME_MAX_SIZE) {
            memcpy(frame_buf, uart_rx_buf, Size);
            frame_len = Size;
            frame_ready = true;
        }
        HAL_UARTEx_ReceiveToIdle_IT(&huart1, uart_rx_buf, BOOTLOADER_UART_RX_BUF_LEN);
    }
}
```

回调里只搬数据 + 重新 arm，**业务逻辑在主循环跑**（`Bootloader_Run` → `OTA_ProcessFrame`），避免长耗时操作卡中断。

**追问预案**
- *搬数据用 memcpy 不阻塞中断吗？* —— 一包最多 1KB，memcpy 在 170MHz Cortex-M4 上约 20μs，可接受。
- *为什么要 `!frame_ready` 判断？* —— 主循环没处理完上一帧时，新帧直接丢弃而不是覆盖缓冲区，保护正在被处理的数据。丢帧由 SEQ 机制触发重传。

---

## 四、CRC32 实现

### Q10. 你 CRC32 怎么实现的？用查表还是逐位？

**回答要点**
- 最开始用 256 项的反射表（IEEE 802.3 / zlib 标准），`poly = 0xEDB88320`（反射的 0x04C11DB7）。每字节 1 次 XOR + 1 次查表。
- 后来踩过一个坑：**表数据在某一版本被意外改错了**（行末重复、部分值错误），校验恒失败，现象是所有 OTA 都在 `OTA_END` 返回 `ERR_VERIFY`，`BootDecision` 也拒绝启动 App。排查花了半天，最后用在线 CRC 工具对拍才定位到。
- 现在改用**逐位计算**版本：

```c
static uint32_t crc32_update_byte(uint32_t crc, uint8_t byte) {
    crc ^= byte;
    for (int j = 0; j < 8; j++) {
        uint32_t mask = 0U - (crc & 1U);
        crc = (crc >> 1) ^ (0xEDB88320U & mask);
    }
    return crc;
}
```

对 48KB 固件在 170MHz 下约 2~3ms，可接受；且没有表数据被改的风险。

**追问预案**
- *STM32 有硬件 CRC 单元，为什么不用？* —— G4 的硬件 CRC 默认用 0x04C11DB7 多项式和 MSB 优先，和 IEEE 802.3 的反射/位序不一致；要改配置（`CRC_InitTypeDef` + `HAL_CRCEx_Polynomial_Set` + 配置输入/输出反转）。能做，只是 Bootloader 想依赖最少，少引一个 HAL 模块。
- *逐位慢吗？* —— 每字节 8 次 XOR + shift，整片 48KB 约 40 万次循环，M4 单指令周期约 100 万次/ms，约 2ms 上下。够用。
- *为什么是 0xEDB88320 而不是 0x04C11DB7？* —— 两者互为反射。IEEE 802.3 标准定义的是"输入 LSB 优先、输出反射"，等价于用 0xEDB88320 做 LSB 优先计算，写起来更直接。

---

### Q11. CRC 和 SHA256 的区别？OTA 什么时候用哪个？

**回答要点**
- **CRC**：防**偶然错误**（线路噪声、位翻转）。线性、可逆、碰撞概率 1/2³²（CRC32）。算法公开，恶意构造者能造出同 CRC 的不同内容。
- **SHA / HMAC / 数字签名**：防**恶意篡改**。加密学意义上的碰撞抵抗，需要配合密钥或私钥。
- 选型：
  - 链路层、磁盘/Flash 完整性：CRC 足够。
  - 防止刷入非法固件：需要 SHA + 公钥签名。
  - 本项目定位是"可靠升级"不是"安全升级"，用 CRC32。生产环境如果有安全需求，升级到 ed25519 或 RSA-2048 签名。

---

## 五、跳转机制

### Q12. 从 Bootloader 跳到 App，具体都做了什么？

**回答要点**（按执行顺序）：

1. **校验栈指针**：读 App 向量表第 0 项（初始 MSP），必须落在 SRAM 范围 `[0x20000000, 0x20008000)`（G431 是 32KB SRAM）。不在范围说明 App 无效或损坏，直接返回。

2. **读取 Reset Handler**：向量表第 1 项是 Reset_Handler 地址。

3. **清理外设**：
   - `HAL_UART_Abort(&huart1)` —— 清 UART busy 状态，避免 App 重新初始化 UART 时冲突。
   - 停 TIM1（Bootloader 的 HAL tick 源）：清 CEN / DIER / SR，防止跳转后残留中断。
   - `HAL_RCC_DeInit()` —— 把时钟复位回 HSI 16MHz，关 PLL。否则 App 的 `HAL_RCC_OscConfig` 会因为 PLL 已在用而返回 `HAL_ERROR`，App 直接进 Error_Handler 死循环。

4. **关中断**：`__disable_irq()`，然后清 SysTick 和所有 NVIC ICER/ICPR。

5. **重定向向量表**：`SCB->VTOR = app_addr`。这一步必须在切 MSP **之前**，否则切栈后再访问 SCB 的指令万一压栈就用错了向量。

6. **切栈 + 开中断 + 跳转**：
   ```c
   __set_MSP(app_sp);
   __enable_irq();
   ((void (*)(void))app_reset)();
   ```

**追问预案**
- *栈指针 app_sp 从哪里来？* —— App 向量表的第 0 项就是初始 MSP，由链接器生成（通常是 `_estack`，指向 SRAM 顶部）。
- *为什么先关中断再操作？* —— 防止清 NVIC / 改 VTOR 过程中有中断进来触发异常入口，入口表可能是半切换状态。

---

### Q13. 为什么要调 `HAL_RCC_DeInit()`？不调会怎样？

**回答要点**
- Bootloader 已经把 SYSCLK 切到 PLL，寄存器状态是"PLL ON / HSE ON"。
- App 的 `SystemClock_Config` 会再次调 `HAL_RCC_OscConfig` 配 HSE + PLL，但 HAL 的实现里**如果 PLL 当前是 SYSCLK 源，拒绝重新配置 PLL**，返回 `HAL_ERROR`。
- App 把这个错误当致命错误进 `Error_Handler`，LED 不亮、串口不出东西，看着就是"跳转没成功"。
- `HAL_RCC_DeInit()` 把 SYSCLK 切回 HSI、关掉 PLL，App 再配置就能成功。

**追问预案**
- *如果 Bootloader 和 App 用同样的时钟配置，是不是就不用 DeInit 了？* —— 理论上 App 可以不 Config，但这需要约定好两端完全一致，耦合太紧。DeInit 是更解耦的做法，App 只要管自己的时钟就行。

---

### Q14. 为什么 Bootloader 用 TIM1 做 HAL tick 源，不用 SysTick？

**回答要点**
- CubeMX 生成时我选择了"HAL Timebase Source = TIM1"。动机：**把 SysTick 留给 App**。
- 场景：如果 App 内嵌 FreeRTOS，FreeRTOS 默认用 SysTick 做调度器 tick。Bootloader 如果也用 SysTick，跳到 App 前需要 deinit，容易出错。用独立的 TIM6/TIM1 做 Bootloader tick 源，App 的 SysTick 就是"干净"的。
- 代价：跳转前要记得停 TIM1，否则中断还在跑，App 接管后 `HAL_TIM_IRQHandler(&htim1)` 里 `htim1.Instance == NULL`，解引用 HardFault。

**追问预案**
- *那为什么不干脆 Bootloader 不开中断用 polling？* —— `HAL_Delay` 需要 tick，而 `HAL_UART_Transmit` 里的超时判断、Flash 擦写里的超时判断都依赖 HAL_Delay，动起来没法用。

---

### Q15. 为什么要校验 App 的栈指针？

**回答要点**
- App 分区如果是空白（0xFF）、写坏了、或者根本没烧进去，向量表第 0 项会读到 0xFFFFFFFF 或其他非法值。
- 把 0xFFFFFFFF 直接塞给 MSP，然后跳转到 0xFFFFFFFF（非法地址）→ HardFault，调试模式下还看得到，正式产品里就是"不响应、不能重启"。
- 校验范围 `[0x20000000, 0x20008000)` 正好是 G431 SRAM 全部 32KB。校验失败直接 return，让外层继续走 OTA 流程或者尝试另一分区。

**追问预案**
- *栈指针一般指向 SRAM 高地址，为什么不判断必须 > 某个阈值？* —— 理论上可以更严格，但 App 的栈大小是链接器决定的，Bootloader 不知道。判断"落在 SRAM 里"已经能过滤掉绝大多数异常。

---

## 六、回滚机制

### Q16. "启动失败自动回滚"是怎么实现的？

**回答要点**

完整流程：

1. Bootloader 每次启动，进 `BootDecision`，读参数区 `boot_params`。
2. 如果 `update_pending == 1`（上次升级完成，等新固件第一次运行），把 `active_part` 切到另一边，清 `update_pending` 和 `boot_count`。
3. 如果 `boot_count >= BOOT_MAX_RETRY (3)`，判定当前 active 分区有问题，回滚：`active_part` 切回原来，`boot_count = 0`。
4. 把 active 分区的 `boot_count++`，写回参数区，然后 `Bootloader_JumpToApp`。
5. App 启动成功后（比如主循环跑了 3 秒、或者初始化完成），调用 `Bootloader_AppConfirmBoot()` 清零 `boot_count`。
6. 如果 App 崩溃、跑飞、没调 Confirm，下次复位 `boot_count` 还是非 0，第 3 次复位就会触发回滚。

**追问预案**
- *为什么是 3 次？* —— 偶发硬件复位（电源毛刺、WDG 超时）可能让 App 跑一次就重启但实际没问题，1 次太激进。3 次是一个经验值。可通过宏 `BOOT_MAX_RETRY` 调。
- *Confirm 调早了会不会误判？* —— 会。最佳实践是在 App "正常进入主业务循环"后调，比如通信初始化完成、第一次成功收到上位机心跳。不能在 main 的前几行就调。

---

### Q17. 每次启动都写参数区，Flash 寿命会不会出问题？

**回答要点**
- G4 Flash 擦写寿命约 10K 次。
- 每次启动写 1 次参数区（更新 boot_count），假设每天重启 10 次，10000 天 = 27 年才磨损，完全够用。
- 真正的寿命压力来自 OTA 升级本身：每次升级擦 24 页（48KB），但这是 App 分区，参数区只有 OTA 完成时写一次。
- 如果场景确实高频重启（比如电池供电、按需唤醒），可以优化：
  - 只在 `update_pending` 变化或 `boot_count` 达到阈值时写参数区。
  - 或者用两块参数页交替写（磨损均衡）。

**追问预案**
- *有没有更高频的写入？* —— 有。OTA 接收过程中不写参数区（只写 App 区），所以频率可控。

---

### Q18. 参数区本身损坏了怎么办？

**回答要点**
- 参数结构体里有 `magic = 0xB007ABCD` + `param_crc32`。
- 读出来先查 magic，再校验 CRC，两者任一不对就认为参数区坏了。
- 此时调 `InitDefaultParams()`：把 `active_part = 0`（默认跑 App-A）、其他字段清零，写回参数区。
- 这种情况通常发生在：首次烧录（参数区是全 0xFF，magic 不匹配）、或者参数区擦除过程中掉电。
- 副作用：可能会误跑到全是 0xFF 的 App-A（刚刚烧录 Bootloader 但没烧 App）。`Bootloader_JumpToApp` 里的栈指针校验会兜住这种情况，直接返回，Bootloader 进入 OTA 模式等上位机。

---

## 七、调试与踩坑

### Q19. 开发过程中遇到过最难的 bug 是什么？

**回答要点**（讲一个具体故事，体现排查能力）

**故事一：跳转后 HardFault**
- 现象：Bootloader 写完 App，跳过去立刻 HardFault。
- 排查：打断点在 Reset_Handler，发现跳到了正确位置。继续单步，跑到 `HAL_Init` 里的 `HAL_InitTick` 时 HardFault。
- 定位：MCU Fault 状态寄存器 CFSR 显示 IBUSERR（指令总线错误）。翻栈看调用链，发现是 `HAL_TIM_IRQHandler(&htim1)` 里 `htim1.Instance` 是 NULL。
- 根因：Bootloader 没停 TIM1，TIM1 的中断在 App 的 HAL_Init 还没初始化 `htim1` 之前就触发了。
- 修复：跳转前 `TIM1->CR1 &= ~CEN; TIM1->DIER = 0; TIM1->SR = 0;`。

**故事二：所有固件校验都失败**
- 现象：OTA_END 永远返 `ERR_VERIFY`，Bootloader 永远回滚。
- 排查：在 PC 端用 Python `binascii.crc32` 算了 48KB 固件的 CRC，和 MCU 返回的不一致。
- 定位：单字节测试对比。`Flash_CalcCRC32("\x00")` 在 MCU 是 0xD202EF8D，标准应该是 0xD202EF8D。单字节对的。再测 `"\x00\x00"`，MCU 出 0x41D912FF，标准是 0x41D912FF。对的。继续增加数据量，到第 112 字节时 MCU 计算错位。
- 根因：CRC32 查表数据从下标 112 开始被误编辑成了之前某几行的重复，属于"编辑历史"里某次粘贴失误。
- 修复：改用逐位计算，消除查表被改的可能性。

这类题目主要看**排查方法**：用 CFSR、压栈回溯、最小复现、端对端对比。

---

### Q20. App 跳不过去怎么排查？

**回答要点**（按成本从低到高）：

1. **看栈指针是否合理**：`*(uint32_t*)APP_ADDR` 打印出来，必须在 SRAM 范围。
2. **看 App 是否真的烧进去了**：用 J-Link/ST-Link 在线读 `APP_ADDR` 处的 32 字节，检查是否全 0xFF。
3. **看 VTOR 是否改了**：在跳转前后打断点，读 `SCB->VTOR`。
4. **看时钟状态**：有 J-Link 可以直接读 RCC 寄存器，确认 PLL 状态。不方便就在 App 的 `SystemClock_Config` 里加 `__asm("NOP")` 打断点，看走到哪一步。
5. **把 App 链接脚本的起始地址调到和 Bootloader 预期一致**：这是最常见的疏忽。App 的 `.ld` / `.sct` 里 `ORIGIN = 0x08004000`，`VTOR_OFFSET` 也要在 `system_stm32g4xx.c` 里设成 `0x4000`。
6. **App 直接烧到 0x08000000 能跑吗**：排除 App 自身的问题。

---

### Q21. 怎么在没有 Bootloader 的情况下先测试 App？

**回答要点**
- App 烧到 0x08004000 位置，但 MCU 上电默认从 0x08000000 开始。
- 两种办法：
  1. **临时改 App 的起始地址为 0x08000000**，调通再改回去。
  2. **临时写一个"极简 Bootloader"**，就做向量表偏移 + 跳转，跳到 0x08004000。这个项目里最开始就是这么做的，之后才加 OTA 功能。
- 调试阶段推荐用 Ozone / J-Link RTT 打日志，比串口快且不会被 Bootloader 的串口初始化干扰。

---

## 八、扩展与优化方向

### Q22. 如果要做加密升级怎么加？

**回答要点**
- **防篡改（完整性 + 真实性）**：固件体尾部追加 ed25519 签名（64B）。Bootloader 内嵌一个公钥（Bootloader 编译进 Flash 不可改），OTA 结束时验签，验不过直接丢弃。
- **防泄露（机密性）**：用 AES-128-CTR 加密固件体，Bootloader 用硬编码 key 或者从 OTP 区读 key 解密。需要权衡 key 泄露风险。
- STM32G4 自带硬件 AES 和 PKA，可以加速。
- 成本：加个 mbedTLS 或者 micro-ecc，Flash 占用多 20KB 左右。

**追问预案**
- *key 放哪里？* —— 产品级做法是放在 OTP 区或者 RDP-Level2 之后的 Bootloader 区；开发阶段可以放在 `const`。绝不要放在能被 OTA 升级进来的 App 区。

---

### Q23. A/B 分区各占 48KB，太浪费 Flash 了，有什么替代？

**回答要点**
- **单分区 + 独立 stage 区**：把新固件先存在"stage 区"（比如外挂 SPI Flash），写完校验 OK 后擦掉 App 区，从 stage 区拷到 App 区。缺点：拷贝过程掉电 = 变砖。
- **Swap 方案（MCUBoot 用这个）**：A、B 交换，用一个小 scratch 区记录交换进度，掉电能续传。复杂度高，但只要 App 一倍 + scratch 大小。
- **压缩固件**：App 压缩后存 B 区，Bootloader 解压到 A 区。压缩比 30%~50% 可期，但 Bootloader 要带解压代码。
- 本项目定位是"可靠性第一，内部调试用"，选最简单稳定的双备份。

---

### Q24. 上位机工具怎么做？

**回答要点**
- 简单的 Python 脚本：`pyserial` 打开串口 → 握手 → 发 START（携带 fw_size / crc32 / version）→ 按 1KB 分片发 DATA → 发 END → 等响应 → 发 REBOOT。
- 关键是 ACK 超时和重传逻辑：每发一帧等 200ms，没收到 ACK 重发，重试 3 次仍失败整体中断。
- CRC 用 Python `zlib.crc32`，和 MCU 端 IEEE 802.3 CRC32 一致。
- 进阶：做个 GUI（PyQt / tauri），显示进度条、历史版本、回滚按钮。

---

## 九、基础问题兜底

### Q25. Cortex-M 的向量表是什么？

**回答要点**
- Cortex-M 上电后 CPU 硬件从 0x00000000（STM32 把 Flash 映射过去）读两个字：
  - 第 0 个字：初始 MSP（主栈指针）。
  - 第 1 个字：Reset_Handler 地址，CPU 跳过去开始执行。
- 之后每个中断号对应向量表里一项。发生中断时 CPU 查 VTOR 指向的向量表，读对应项作为 PC。
- VTOR（`SCB->VTOR`）默认是 0，可以改成任意 32 字节对齐的地址。Bootloader 跳 App 前就是把它改成 App 起始地址。

---

### Q26. `__disable_irq()` 和 `NVIC_DisableIRQ()` 区别？

**回答要点**
- `__disable_irq()`：设 PRIMASK=1，**全局**屏蔽除 NMI 和 HardFault 外的所有中断。开销一条指令，原子。
- `NVIC_DisableIRQ(IRQn)`：清 NVIC_ICER 对应位，**单个中断**不再送到 CPU。外设中断标志位仍然会置位（外设 SR），只是 NVIC 不转发。
- 场景：临界区用 `__disable_irq`（快、简单），长期关某个外设中断用 `NVIC_DisableIRQ`。Bootloader 跳转前两个都用：先全局关，再清 NVIC 防止下次开中断时残留位触发。

---

### Q27. MSP 和 PSP 的区别？

**回答要点**
- Cortex-M 有两个栈指针：MSP（Main Stack Pointer）和 PSP（Process Stack Pointer）。
- 上电默认用 MSP。进入异常/中断也强制用 MSP。
- 普通线程模式可以切到 PSP（CONTROL 寄存器 bit 1）。典型场景：RTOS 下，每个任务有独立的 PSP 指向自己的栈，切换任务就切 PSP；内核和中断共用 MSP。
- 裸机（本项目）只用 MSP 就够。

---

## 十、一句话速记卡

> 这些是最可能被问的"硬核题"，记熟这些答案：

- **G4 写 Flash 必须 8 字节对齐**：ECC 每 64 bit 一组，只能整组写。
- **Flash 擦除态是 0xFF**，所以补齐时填 0xFF 不影响程序。
- **跳 App 必做四件事**：Abort UART / 停 TIM / DeInit RCC / 清 NVIC。
- **VTOR 要在 `__set_MSP` 之前改**：切完栈如果还要访问 SCB，地址就乱了。
- **栈指针校验范围**：SRAM 全部空间 `[0x20000000, 0x20000000 + SRAM_SIZE)`。
- **回滚计数时机**：Bootloader 跳转前 `boot_count++`，App 稳定后 `AppConfirmBoot` 清零。
- **CRC32 和签名不能互相替代**：CRC 防偶然错误，签名防恶意篡改。
- **参数区用 magic + CRC 兜底**：损坏就用默认值，避免读残缺数据。

---

## 附：可以被面试官追问的"陷阱点"

1. 你说用了 IDLE 中断，那 UART FIFO 满了会怎样？—— ORE 位置位，如果不清理下一次收不到。我们在回调里 `__HAL_UART_CLEAR_OREFLAG` 清了。
2. CRC 算 Flash 内容时直接读地址安全吗？—— G4 Flash 映射到 0x0800xxxx 可以直接字节读，读到 ECC 错误会 BusFault。所以校验的地址范围必须是**已写过的**，不能校验未写区域。
3. 跳转后 Bootloader 占的 16KB 能被 App 用吗？—— 不能。Bootloader 占 Flash，App 的 .text 段链接到 0x08004000 之后，编译期就固定了。SRAM 倒是可以全用（跳转后栈重置）。
4. OTA 过程中突然掉电会怎样？—— 看时机：写参数区前掉电 = `update_pending` 未置位，下次仍跑旧固件；写参数区过程中掉电 = magic/CRC 可能坏，下次用默认值重走流程。关键点是**更新 active_part 的写操作必须放在最后一步**。


## 执行流程

```
上电后->时钟初始化->GPIO初始化->串口初始化

执行Bootloader_Init()

```

### Bootloader_Init
```
void Bootloader_Init(void)
{
    OTA_Reset();
    BootDecision();

    /* 未找到有效应用 - 进入 OTA 模式，启动串口接收 */
    HAL_UARTEx_ReceiveToIdle_IT(&huart1, uart_rx_buf, BOOTLOADER_UART_RX_BUF_LEN);
}
```

这个函数做3件事：
#### OTA_Reset
```
static void OTA_Reset(void)
{
    memset(&ota_session, 0, sizeof(ota_session)); //清空会话上下文
    ota_session.state = OTA_STATE_IDLE; 
    align_len = 0; //清空8字节对齐缓冲
    flash_cursor = 0; //清空 Flash 写入游标
}
```
相关结构体`ota_session` 会话上下文
```
typedef struct {
    ota_state_t  state;
    uint32_t     fw_size;           /* 期望的固件总字节数 */
    uint32_t     fw_crc32;          /* 期望的固件 CRC32 */
    uint32_t     fw_version;        /* 固件版本号 */
    uint32_t     received_size;     /* 已接收字节数 */
    uint16_t     expected_seq;      /* 下一个期望的帧序号 */
    uint32_t     target_addr;       /* 目标分区起始地址 */
    uint32_t     target_page_start; /* 目标分区起始页号 */
    uint32_t     target_page_count; /* 目标分区页数 */
    uint8_t      target_part;       /* 目标分区编号（0=A，1=B） */
} ota_session_t;
```
会话状态机
```
/* OTA 会话状态机 */
typedef enum {
    OTA_STATE_IDLE = 0,
    OTA_STATE_RECEIVING,
    OTA_STATE_COMPLETE,
} ota_state_t;
```
#### BootDecision
```
static void BootDecision(void)
{
    if (!Bootloader_ReadParams(&boot_params)) {
        InitDefaultParams();
    }

    /* 若有待生效的更新，则切换激活分区 */
    if (boot_params.update_pending) {
        boot_params.active_part = boot_params.active_part ? 0 : 1;
        boot_params.update_pending = 0;
        boot_params.boot_count = 0;
        Bootloader_WriteParams(&boot_params);
    }

    /* 回滚：启动失败次数超限，切换到另一个分区 */
    if (boot_params.boot_count >= BOOT_MAX_RETRY) {
        boot_params.active_part = boot_params.active_part ? 0 : 1;
        boot_params.boot_count = 0;
        Bootloader_WriteParams(&boot_params);
    }

    /* 尝试启动当前激活分区 */
    uint32_t app_addr, app_size, app_crc;
    if (boot_params.active_part == 0) {
        app_addr = APP_A_ADDR;
        app_size = boot_params.app_a_size;
        app_crc  = boot_params.app_a_crc32;
    } else {
        app_addr = APP_B_ADDR;
        app_size = boot_params.app_b_size;
        app_crc  = boot_params.app_b_crc32;
    }

    if (app_size > 0 && app_size <= APP_MAX_SIZE) {
        if (Flash_CalcCRC32_Flash(app_addr, app_size) == app_crc) {
            boot_params.boot_count++;
            Bootloader_WriteParams(&boot_params);
            Bootloader_JumpToApp(app_addr);
        }
    }

    /* 激活分区启动失败，尝试备用分区 */
    uint8_t fallback = boot_params.active_part ? 0 : 1;
    if (fallback == 0) {
        app_addr = APP_A_ADDR;
        app_size = boot_params.app_a_size;
        app_crc  = boot_params.app_a_crc32;
    } else {
        app_addr = APP_B_ADDR;
        app_size = boot_params.app_b_size;
        app_crc  = boot_params.app_b_crc32;
    }

    if (app_size > 0 && app_size <= APP_MAX_SIZE) {
        if (Flash_CalcCRC32_Flash(app_addr, app_size) == app_crc) {
            boot_params.active_part = fallback;
            boot_params.boot_count = 1;
            Bootloader_WriteParams(&boot_params);
            Bootloader_JumpToApp(app_addr);
        }
    }

    /* 两个分区都无效，停留在 Bootloader OTA 模式 */
}
```
1. 读 Params 区 → `Bootloader_ReadParams`，校验 `magic = 0xB007ABCD` + `param_crc32`，损坏则用默认值。
2. 若 `update_pending == 1`：切换 `active_part`，清 `update_pending` 与 `boot_count`，写回参数区。
3. 若 `boot_count >= BOOT_MAX_RETRY (3)`：判定新固件跑飞，**自动回滚** active 到旧分区。
4. `boot_count++` 写回 → `Bootloader_JumpToApp(addr)`。
5. 跳转前校验 App 向量表第 0 项（MSP）必须落在 `[0x20000000, 0x20008000)`，否则进入 OTA 等待模式。

启动参数结构体
```
typedef struct {
    uint32_t magic;             /* 必须等于 BOOT_PARAM_MAGIC */
    uint8_t  active_part;       /* 0 = App-A，1 = App-B */
    uint8_t  boot_count;        /* 每次启动 +1，App 调用 Confirm 后清零 */
    uint8_t  update_pending;    /* 1 = 已有新固件待切换，下次启动生效 */
    uint8_t  reserved;
    uint32_t app_a_size;        /* App-A 固件字节数 */
    uint32_t app_a_crc32;       /* App-A 固件 CRC32 */
    uint32_t app_a_version;     /* App-A 版本号 */
    uint32_t app_b_size;        /* App-B 固件字节数 */
    uint32_t app_b_crc32;       /* App-B 固件 CRC32 */
    uint32_t app_b_version;     /* App-B 版本号 */
    uint32_t param_crc32;       /* 前面所有字段的 CRC32 */
} boot_params_t;
```
##### Bootloader_JumpToApp
```
void Bootloader_JumpToApp(uint32_t app_addr)
{
    uint32_t app_sp = *((volatile uint32_t *)app_addr);

    /* 校验栈指针：必须指向 SRAM 范围（0x20000000 - 0x20008000） */
    if (app_sp < 0x20000000 || app_sp > 0x20008000) {
        return;
    }

    uint32_t app_reset = *((volatile uint32_t *)(app_addr + 4));

    /* 停止 UART 接收，清除 busy 状态，避免 App 初始化 UART 时冲突 */
    HAL_UART_Abort(&huart1);

    /* 停掉 TIM1（Bootloader 的 HAL tick 源）：
     *   App 的 HAL_Init 要走到 HAL_InitTick 才会重新配置 TIM1，
     *   在这之前若 TIM1 还在跑，产生的中断会进入 App 的 handler，
     *   但 htim1 还没初始化（Instance=NULL），解引用直接 HardFault。*/
    TIM1->CR1  &= ~TIM_CR1_CEN;   /* 停止计数器 */
    TIM1->DIER  = 0;              /* 关掉所有 TIM 事件中断 */
    TIM1->SR    = 0;              /* 清除所有状态标志 */

    /* 把时钟复位到上电默认（HSI 16MHz，关 PLL）。
     *   否则 SYSCLK 挂在 PLL 上，App 的 HAL_RCC_OscConfig 无法重配 PLL，
     *   会返回 HAL_ERROR → App 进 Error_Handler 死循环。*/
    HAL_RCC_DeInit();

    /* 关闭全局中断 */
    __disable_irq();

    /* 关闭 SysTick（保险，HAL_RCC_DeInit 后理论已经停了） */
    SysTick->CTRL = 0;
    SysTick->LOAD = 0;
    SysTick->VAL  = 0;

    /* 清除所有 NVIC 中断使能位和挂起位 */
    for (uint32_t i = 0; i < 8; i++) {
        NVIC->ICER[i] = 0xFFFFFFFF;
        NVIC->ICPR[i] = 0xFFFFFFFF;
    }

    /* 重定位中断向量表（先于 __set_MSP，避免栈切换后再访问 SCB） */
    SCB->VTOR = app_addr;

    /* 设置主栈指针并跳转 */
    __set_MSP(app_sp);
    __enable_irq();

    ((void (*)(void))app_reset)();
}
```
总结，关中断，清标志位和使能位，修改中断向量表