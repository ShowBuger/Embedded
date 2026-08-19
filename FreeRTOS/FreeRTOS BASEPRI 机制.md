
## 什么是 BASEPRI？

BASEPRI 是 ARM Cortex-M3/M4/M7 处理器的一个特殊寄存器，用于**屏蔽低于某一优先级的中断**。

```
BASEPRI = 0x00  → 不屏蔽任何中断（默认）
BASEPRI = 0x50  → 屏蔽优先级 ≥ 0x50 数值的中断（即低优先级中断）
```

> ⚠️ ARM 中优先级数值越小，优先级越高。BASEPRI 屏蔽的是**数值 ≥ 设定值**的中断。

---

## FreeRTOS 中的配置

```c
// FreeRTOSConfig.h
#define configMAX_SYSCALL_INTERRUPT_PRIORITY    0x50  // 或具体值取决于芯片
#define configKERNEL_INTERRUPT_PRIORITY         0xFF  // 最低优先级
```

| 宏定义                                    | 含义                         |
| -------------------------------------- | -------------------------- |
| `configMAX_SYSCALL_INTERRUPT_PRIORITY` | 能调用 FreeRTOS API 的最高中断优先级  |
| `configKERNEL_INTERRUPT_PRIORITY`      | 内核自身（SysTick/PendSV）运行的优先级 |

---

## 临界区实现原理

FreeRTOS 进入/退出临界区的核心就是操作 BASEPRI：

```c
/* 进入临界区 */
static inline void portENTER_CRITICAL_FROM_ISR(void) {
    __set_BASEPRI(configMAX_SYSCALL_INTERRUPT_PRIORITY);
    __DSB();  // 数据同步屏障
    __ISB();  // 指令同步屏障
}

/* 退出临界区 */
static inline void portEXIT_CRITICAL_FROM_ISR(void) {
    __set_BASEPRI(0);  // 恢复所有中断
}
```

### 中断优先级分层示意

```
优先级数值   中断类型                    能否调用FreeRTOS API
─────────────────────────────────────────────────────────
  0x00      不可屏蔽中断 (NMI)          ❌ 绝对不能
  0x10      硬件故障 (HardFault)        ❌ 不能
  0x40      高优先级外设中断             ❌ 不能（高于SYSCALL线）
════════════ configMAX_SYSCALL_INTERRUPT_PRIORITY = 0x50 ════
  0x50      可用 FromISR API 的中断      ✅ 能（用xxxFromISR）
  0x80      普通外设中断                 ✅ 能（用xxxFromISR）
  0xFF      SysTick / PendSV (内核)     ✅ 内核专用
```

---

## taskENTER_CRITICAL 完整调用链

```c
// 任务级别
taskENTER_CRITICAL()
    └─> portENTER_CRITICAL()
            └─> vPortEnterCritical()
                    ├─> portDISABLE_INTERRUPTS()   // 设置 BASEPRI
                    └─> uxCriticalNesting++         // 支持嵌套

taskEXIT_CRITICAL()
    └─> portEXIT_CRITICAL()
            └─> vPortExitCritical()
                    ├─> uxCriticalNesting--
                    └─> if(uxCriticalNesting == 0)
                            portENABLE_INTERRUPTS() // 清零 BASEPRI
```

---

## BASEPRI vs PRIMASK

| 特性         | BASEPRI   | PRIMASK       |
| ---------- | --------- | ------------- |
| 屏蔽方式       | 屏蔽低于阈值的中断 | 屏蔽**所有**可屏蔽中断 |
| 精细度        | 按优先级级别屏蔽  | 全部开/关         |
| FreeRTOS使用 | ✅ 主要机制    | 仅在极少数场景       |
| 高优先级中断     | 仍可响应      | 全部屏蔽          |

BASEPRI 的优势在于：**屏蔽中断的同时，仍允许高优先级（实时性要求高）的中断响应**，这是 FreeRTOS 选择它的核心原因。

---

## 常见陷阱

```c
// ❌ 错误：在高于 SYSCALL 优先级的 ISR 中调用普通 API
void HighPriority_IRQHandler(void) {
    xQueueSend(queue, &data, 0);  // 可能导致断言失败或崩溃！
}

// ✅ 正确：使用 FromISR 版本，且中断优先级需 <= SYSCALL 优先级
void SafePriority_IRQHandler(void) {
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;
    xQueueSendFromISR(queue, &data, &xHigherPriorityTaskWoken);
    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}
```

---

## 总结

BASEPRI 机制让 FreeRTOS 实现了**精细化的中断管理**：既保护了内核数据结构的一致性，又不影响系统对紧急事件的响应能力，是 Cortex-M 上实时操作系统设计的核心技术之一。

# 临界区 (Critical Section)

## 核心概念

临界区是指**访问共享资源的那段代码**，这段代码在同一时刻只能被一个执行流（任务/中断）执行。

```
共享资源：全局变量、外设寄存器、队列、链表...
         ↓
   访问它的那段代码 = 临界区
         ↓
   必须保证"原子性"执行，不能被打断
```

---

## 为什么需要临界区？

### 经典问题：读-改-写竞争

```c
int g_counter = 0;

// 任务A 和 任务B 同时执行：
g_counter++;
```

这一行 C 代码，编译后实际是 **3条汇编指令**：

```asm
LDR  R0, [g_counter]   ; 1. 读取
ADD  R0, R0, #1        ; 2. 加1
STR  R0, [g_counter]   ; 3. 写回
```

### 问题场景

```
时间轴 ──────────────────────────────────────────▶

任务A:  LDR(读到0)  ADD(得到1)  ← 被切换走！
                                    任务B:  LDR(读到0)  ADD(得到1)  STR(写入1)
任务A:                          STR(写入1)

结果：g_counter = 1   ← 期望是 2！  数据丢失！
```

这就是**竞态条件 (Race Condition)**，临界区就是为了解决这个问题。

---

## 临界区的三个核心要求

```
┌─────────────────────────────────────────┐
│  1. 互斥性   同一时刻只有一个执行流进入   │
│  2. 有限等待 不能让其他任务永远等待       │
│  3. 让权等待 等待时应释放CPU（可选）      │
└─────────────────────────────────────────┘
```

---

## FreeRTOS 中临界区的实现方式

### 方式一：关中断（最彻底）

```c
taskENTER_CRITICAL();
// ===== 临界区开始 =====

g_counter++;          // 不会被任何任务/中断打断
修改链表节点...
读写外设寄存器...

// ===== 临界区结束 =====
taskEXIT_CRITICAL();
```

**原理：** 设置 BASEPRI 寄存器，屏蔽所有受管理的中断，调度器无法切换任务。

### 方式二：挂起调度器（允许中断）

```c
vTaskSuspendAll();
// ===== 临界区开始 =====

// 中断仍然可以发生，但任务不会被切换
操作较耗时的共享数据结构...

// ===== 临界区结束 =====
xTaskResumeAll();
```

**原理：** 禁止任务调度，但不关中断，实时性更好，适合较长的临界区。

### 方式三：互斥量（最温和）

```c
xSemaphoreTake(xMutex, portMAX_DELAY);
// ===== 临界区开始 =====

访问共享资源...

// ===== 临界区结束 =====
xSemaphoreGive(xMutex);
```

**原理：** 任务竞争失败时会**阻塞让出CPU**，不浪费处理器资源。

---

## 三种方式对比

```
                关中断              挂起调度器           互斥量
─────────────────────────────────────────────────────────────
中断响应        ❌ 受影响            ✅ 正常              ✅ 正常
任务切换        ❌ 禁止              ❌ 禁止              ✅ 允许
等待时占用CPU   占用                 占用                 ❌ 不占用
适用长度        极短（微秒级）        短（毫秒内）          任意长度
使用场景        寄存器/简单变量       复杂数据结构          通用资源保护
ISR中可用        ✅                  ❌                   ❌
```

---

## 临界区的嵌套

FreeRTOS 支持临界区嵌套，内部用计数器管理：

```c
taskENTER_CRITICAL();          // 计数器: 1，关中断
    taskENTER_CRITICAL();      // 计数器: 2，已关无需重复
        g_counter++;
    taskEXIT_CRITICAL();       // 计数器: 1，还不能开
taskEXIT_CRITICAL();           // 计数器: 0，真正开中断 ✅
```

---

## 黄金原则

```
┌──────────────────────────────────────────────┐
│  临界区要尽可能短！                            │
│                                              │
│  ❌ 临界区内：延时、等待、打印、复杂计算        │
│  ✅ 临界区内：读写变量、修改标志位、操作寄存器  │
└──────────────────────────────────────────────┘
```

临界区本质上是**用短暂牺牲并发性来换取数据一致性**，区域越小，对系统实时性的影响就越小。