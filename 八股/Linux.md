## 设备树

### 设备树的作用

设备树的作用就是把硬件描述从内核代码中分离出来

1. 设备树本质上是一种操作系统可读的硬件描述的书拒结构，用来描述板级硬件信息，例如CPU,内存，GPIO，中断，时钟等。

2. 有了设备树之后，内核和驱动就不要把硬件信息硬编码再源码中，同一套内核可以适配不同的硬件平台。

3. 启动bootloader时把dtb文件传给内核，内核解析后根据节点里的compatible、reg、interrupt等信息去创建设备并匹配驱动

4. 这样板级差异主要放在dts/dtsi里维护，驱动更多关注于“这个设备怎么驱动”，不用关心这快板子接到哪了。这是linux设备树使用模型的核心

5. 使用设备树的作用可以概括成：描述硬件、解耦板级信息和驱动、提升内核复用性和可移植性

---
### 在DTS出现前，linux如何管理设备

在设备树出现之前，linux对嵌入式硬件的管理完全依赖板级支持包（BSP）[[BSP包内容]]，每一款硬件板子对于内核中一个独立的板文件，如（arch/arm/mach-s3c24xx/board-s3c2440.c），所有硬件信息（寄存器地址、中断号、gpio、总线拓扑）都硬编码在这个文件中，驱动则通过设备名匹配，而非dts的compatible属性绑定硬件。

---
### 设备树的编译过程

总体流程是：.dts/.dtsi -> .dtb -> bootloader传给内核 -> 内核展开并创建设备节点

1. 开发时先写.dts,公共部分通常拆到.dtsi，内核构建系统会调用dtc把源码编译成二进制的.dtb。

2. 编译出的.dtb文件是flattened device tree blob,也就是扁平化二进制结构[[06.设备树#DTB文件格式]]，便于bootloader或内核加载。

3. 启动时一般由bootloader把dtb放到内存里并传给内核，有时也可以把dtb链接进镜像（需开启 `CONFIG_BUILTIN_DTB`，并指定要链接的DTB文件名 (`CONFIG_BUILTIN_DTB_NAME`))，或者直接在qemu中用-dtb传入 。

4. 内核启动早期会先解析这个扁平dtb，再把它unflatten成内核里的树形结构[[06.设备树#内核对设备树的处理]]，也就是live device tree，后续驱动匹配，平台设备创建都基于这棵树。

5. 如果用了overlay[[06.设备树#设备树插件]]，那就是先有基础的dtb，再把.dtbo这类覆盖内容做动态解析和合并，最后再作用到live tree上。
---
### 设备树冲突如何排查

设备树冲突的本质是”硬件描述的唯一性被破坏“，排查时抓住”资源唯一“、"路径唯一"，”匹配兼容“ 三个核心原则。

1. 节点/路径冲突：
```
dtc编译报错 "duplicate node",内核启动报 "Redefining node /xxx"
```

2. 资源冲突：
```
内核报 "resource xxx(0x4005400-0x40005ffff) busy",设备无法probe
```

3. compatible属性冲突：
```
驱动加载失败，dmesg报 "no driver matched for compatible[xxx]"
```

4. dtsi/include层级冲突：
```
编译报"redefinition of node /xxx",多dtsi包含同一节点导致重复
```

5. 总线子设备冲突：
```
I2C/SPI报 "slave addr xxx busy",外设通信失败
```

6. 状态别名冲突：
```
节点 status=okay 但设备无响应，或别名&i2c1重复定义
```

---
### compatible属性在驱动中的作用

驱动程序不会硬编码绑定某一个设备，而是通过`compatible`属性实现"软匹配"：

1. 驱动侧：在驱动代码中定义【兼容字符串列表】（of_match_table），声明该驱动支持的硬件型号；

2. 设备树侧：在硬件节点中定义`compatible`属性，声明当前硬件的型号；

3. 内核侧：启动时遍历所有设备树节点和驱动，对比双方的兼容字符串，匹配成功则加载驱动并调用`probe`函数初始化硬件。 

---
### 设备树中的compatible是怎么完成驱动匹配的？

设备树中的`compatible`完成驱动匹配，本质上是一个字符串的比较过程。

1. 内核会把dtb文件unflatten成一个树形结构(node->device_node)。

2. 对于符合条件的device_node[[06.设备树##转换规则]],会去自动创建platform_device，这些平台总线设备会含有各自的compatible属性。

3. 驱动程序通过 `struct of_device_id` 数组来声明它支持哪些 `compatible` 字符串。

4. 基于匹配算法[[06.设备树#platform_device 与 platform_driver 配对]]进行device和driver的匹配。

---
### 设备树的父子节点是如何解析的

设备树的父节点和子节点解析遵循“父节点定义规则，子节点遵循规则”的核心逻辑，内核先解析父节点（如总线、控制器）的属性（如#address-cells、ranges），再基于这些规则解析子节点（如外设、传感器）的硬件信息，如（reg、compatible），最终完成“硬件拓扑识别+设备-驱动匹配”

```
static int sht30_probe(struct i2c_client *client,
                       const struct i2c_device_id *id)
{
    // 获取设备树对应的节点（当前设备：sht30）
    struct device_node *sht30_node = client->dev.of_node;

    // 获取父节点（比如 I2C 控制器节点）
    struct device_node *i2c1_node = of_get_parent(sht30_node);

    // 读取父节点（i2c1）的时钟频率
    u32 i2c_clk;
    of_property_read_u32(i2c1_node,
                         "clock-frequency",
                         &i2c_clk);

    printk("I2C1时钟频率：%d Hz\n", i2c_clk);

    // 读取当前节点（sht30）的 compatible 属性
    const char *compatible;
    of_property_read_string(sht30_node,
                            "compatible",
                            &compatible);

    printk("SHT30兼容属性：%s\n", compatible);

    // 释放父节点引用（避免内存泄漏）
    of_node_put(i2c1_node);

    return 0;
}
```
---
### 如何设备树里写错了一个字符串，内核驱动怎么处理

| 错误类型                                 | 是否编译报错 | 结果            |
| ------------------------------------ | ------ | ------------- |
| DTS语法错误（括号/语法）                       | ✔ 会报错  | dtc 编译失败      |
| 属性名写错（clock-freq vs clock-frequency） | ❌ 不报错  | 内核读不到值        |
| compatible 写错                        | ❌ 不报错  | 驱动 probe 不会触发 |
| reg/interrupt 写错                     | ❌ 不报错  | 设备可能初始化失败     |
| 节点路径错                                | ❌ 不报错  | API找不到节点      |

---
### 设备树插件(overlay)的加载和合并流程

总体流程为： .dtso  → dtc -@ 编译成 .dtbo → bootloader 或内核加载 dtbo → resolver 修正 phandle 和 label 引用 → overlay 合并到 live device tree

1. 编译：将 .dtso 编译成 .dtbo。为了让 overlay 能通过 `&label` 找到基础树中的节点，通常需要用 `dtc -@` 编译，这样会生成符号信息。

2. 启动时加载：U-Boot 会把 .dtb和一个或多个 .dtbo 加载到内存，先选中 base DTB，再 `fdt resize` 预留空间，然后执行 `fdt apply <overlay_addr>`，最后把已经合并好的 DTB 传给内核。

3. 运行时加载：内核通过 **ConfigFS** 文件系统提供了一个接口，用户可以通过在 **ConfigFS** 目录下创建目录、向 `dtbo` 文件写入 `.dtbo` 文件内容、向 `status` 文件写入 `1` 等操作来触发插件的动态加载[[06.设备树#使用dtbo]]。内核 API 层面对应的是 `of_overlay_fdt_apply()`，它会创建并应用一个 overlay changeset，返回一个 cookie；移除时用 `of_overlay_remove()`，如果 overlay 上面还叠着别的 overlay，不能直接移除底层 overlay。 

4. 第三步是解析引用。overlay 里可能有两类引用：一类是引用基础树里的节点，比如 `target = <&spi0>`；另一类是 overlay 内部节点之间互相引用。编译后的 .dtbo 会包含 `__fixups__` 和 `__local_fixups__` 等辅助节点。Linux 的 dynamic resolver 会先取得 live tree 当前最大的 phandle 值加一，然后调整 overlay 内部的本地 phandle，接着根据 `__fixups__` 找到基础树中被 label 标记的目标节点，并把 overlay 中相应位置替换成真实 phandle。

5. resolver 把引用修好之后，overlay 框架会把每个 `fragment` 的 `__overlay__` 内容应用到目标节点上。合并规则可以粗略理解为：同名属性会被新增或覆盖；不存在的子节点会被添加；同名子节点会继续向下合并；`status = "okay"` 常用于启用原本 disabled 的外设；新增带 `compatible` 的有效节点后，内核设备模型会尝试匹配驱动并 probe。

---
### address-cells/size-cells的作用
[[06.设备树#` address-cells` 、` size-cells`]]

| 属性              | 作用                                    | 取值说明                                       |
| --------------- | ------------------------------------- | ------------------------------------------ |
| `address-cells` | 规定子节点reg属性中地址段 address 要用多少个 32 位数来表示 | 32位地址取1；64位地址取2;I2C/SPI子设备取1，无地址取0         |
| `size-cells`    | 规定子节点reg属性中大小段size 要用多少个 32 位数来表示     | 有地址+大小(如外设寄存器)取1/2，无大小(如I2C子设备)取0；无大小无地址取0 |

---

## 驱动基础

### 驱动加载进内核的方式

驱动加载进内核有两种方式：编译进内核镜像（built-in driver）或编译成内核模块（loadable kernel module）

| 对比维度 | 静态编译进内核                    | 动态加载模块            |
| ---- | -------------------------- | ----------------- |
| 编译产物 | 嵌入内核镜像（zImage / Image）     | 独立 `.ko` 文件       |
| 加载时机 | 内核启动初始化阶段自动加载              | 系统运行时手动 / 自动加载    |
| 灵活性  | 差，无法卸载，修改驱动需要重新编译内核        | 高，可动态加载 / 卸载，调试高效 |
| 内核体积 | 大                          | 小                 |
| 依赖问题 | 无                          | 需要处理模块依赖、版本匹配     |
| 适用场景 | 核心驱动，例如 UART、MMC、根文件系统相关驱动 | 非核心驱动、开发调试阶段      |
| 稳定性  | 高，无模块加载失败风险                | 依赖匹配，可能加载失败       |

---
### 驱动编译进内核的过程

1. 添加Makefile和Kconfig文件[[驱动如何编译进内核]]

2. 配置内核编译选项：通过make menuconfig将目标驱动的选项选为<\*>

3. 编译内核镜像、烧写、启动内核

## 字符设备驱动

## IIC子系统

### IIC设备驱动框架

理解iic的驱动结构[[11.I2C#驱动框架]]

1. Linux IIC驱动框架核心有3个对象：`i2c_adapter`、`i2c_client`、`i2c_driver`,分别表示i2c控制器、i2c从设备、i2c从设备驱动
2. IIC控制器驱动负责注册`i2c_adapter`，本质是告诉内核，我这条IIC总线能发什么时序，怎么收发数据
3. IIC设备驱动`i2c_driver`，通过`of_match_table`、`id_table`和`i2c_client`匹配，匹配成功后进入`probe()`
4. 进入`probe()`后，驱动通常通过`i2c_master_send()`、`i2c_master_recv()`、`i2c_transfer()`与从设备通信。
5. 所以IIC驱动框架的本质就是：控制器提供总线能力，设备驱动基于这条总线访问具体从设备。
---

### i2c_transfer()和i2c_master_send()的区别

`i2c_master_send()` 本质上是对 `i2c_transfer()` 的封装，适合单次写操作；而 `i2c_transfer()` 更底层、更灵活，能一次完成多个消息的组合传输，比如先写寄存器地址再读数据。  如果只是简单写设备，用 `i2c_master_send()` 就够了；如果要做复杂读写时序，通常用 `i2c_transfer()`[[11.I2C#i2c读写]]。
举个例子：

```
// 只写
i2c_master_send(client, buf, len);
```

```
// 先写寄存器地址，再读数据
struct i2c_msg msgs[2];
msgs[0].flags = 0;        // write
msgs[0].buf = &reg;
msgs[0].len = 1;

msgs[1].flags = I2C_M_RD;  // read
msgs[1].buf = data;
msgs[1].len = 4;

i2c_transfer(client->adapter, msgs, 2);
```
---
### IIC控制器驱动里i2c_algorithm的作用

`i2c_algorithm` 是 I2C 控制器驱动提供给 I2C 核心层的操作接口，核心作用是把通用的 I2C 访问请求映射到具体硬件实现。其中最重要的是 `master_xfer()`，负责把 `i2c_transfer()` 传下来的 `i2c_msg` 数组真正转换成控制器上的 I2C 时序；`functionality()` 用来声明控制器支持哪些 I2C/SMBus 能力。   所以它本质上是 I2C 核心和硬件控制器之间的桥梁。

---
### IIC常见的错误码有几种

| 错误码           | 含义         | 常见原因                     |
| ------------- | ---------- | ------------------------ |
| `-ENXIO`      | 从设备地址无响应   | 设备不存在、地址错、没上电            |
| `-EREMOTEIO`  | 数据阶段 NACK  | 地址 ACK 了，但读写数据时被 NACK    |
| `-ETIMEDOUT`  | 传输超时       | 控制器等不到完成中断或总线卡住          |
| `-EAGAIN`     | 临时失败，可重试   | 常见于仲裁丢失 arbitration lost |
| `-EIO`        | 通用 I/O 错误  | 底层传输异常但无法细分              |
| `-EINVAL`     | 参数非法       | `msg` 数量、长度、`buffer` 不合法 |
| `-ENOMEM`     | 内存分配失败     | 少见，通常在驱动申请 `buffer` 时出现  |
| `-EOPNOTSUPP` | 控制器不支持某种操作 | 比如不支持对应 SMBus 功能         |
| `-EBUSY`      | 总线忙        | `SDA/SCL` 被占用或控制器状态异常    |

---
### I2C适配器这个结构体在哪一层

![[Linux-1783444914623.webp]]
## Linux基础

### linux启动流程
以RK3568这类ARM64开发板为例，Linux完整启动流程可以分成：

```
上电
 ↓
BootROM
 ↓
SPL/TPL
 ↓
TF-A（可选但常见）
 ↓
U-Boot
 ↓
Linux内核
 ↓
挂载根文件系统
 ↓
启动PID 1
 ↓
启动系统服务和应用
```

## 一、BootROM阶段

设备上电或复位后，CPU从固定地址开始执行芯片内部固化的BootROM代码。

BootROM主要完成：

- 最基础的CPU初始化；
- 判断启动介质，如eMMC、SD卡、SPI Flash、USB；
- 从启动介质读取下一阶段程序；
- 可选的安全启动校验；
- 将SPL加载到片内SRAM；
- 跳转执行SPL。

为什么先加载到SRAM？

因为这时DDR控制器还没有初始化，外部DDR暂时不能使用。

```
上电
 ↓
BootROM运行在片内ROM
 ↓
从eMMC/SD/SPI读取SPL
 ↓
SPL放入片内SRAM
```

BootROM通常由芯片厂商固化，用户不能修改。

## 二、SPL阶段

SPL全称是Secondary Program Loader，是U-Boot的精简版本。

它最重要的任务是初始化DDR：

```
SPL
 ├── 初始化时钟
 ├── 初始化PMIC
 ├── 初始化引脚
 ├── 初始化DDR控制器
 ├── 初始化启动介质
 └── 加载后续镜像到DDR
```

DDR可用后，SPL才能把更大的U-Boot、TF-A等程序加载到DDR。

在部分复杂平台上，SPL前面或内部还可能有TPL阶段。具体启动链取决于芯片和厂商实现。

## 三、TF-A阶段

ARM64平台常使用Trusted Firmware-A：

```
BL31：TF-A
BL32：TEE，可选
BL33：普通世界Bootloader，通常是U-Boot
```

TF-A主要负责：

- 设置ARM异常级别；
- 初始化安全世界相关环境；
- 配置安全监控；
- 提供PSCI接口；
- 管理CPU启动、关闭、休眠；
- 最终跳转到普通世界的U-Boot。

RK3568的实际镜像经常由SPL加载包含TF-A和U-Boot的FIT镜像，不过具体打包顺序取决于厂商BSP。

## 四、U-Boot阶段

进入U-Boot后，DDR已经可以使用。

U-Boot主要完成：

1. 初始化串口、存储、网络等外设；
2. 读取环境变量；
3. 执行`bootcmd`；
4. 加载Linux内核；
5. 加载DTB；
6. 可选地加载initramfs；
7. 修改内存中的DTB；
8. 设置CPU启动状态；
9. 跳转到内核入口。

典型命令：

```
load mmc 0:1 ${kernel_addr_r} Image
load mmc 0:1 ${fdt_addr_r} rk3568-board.dtb

setenv bootargs \
"console=ttyS2,1500000 root=/dev/mmcblk0p2 rootwait rw"

booti ${kernel_addr_r} - ${fdt_addr_r}
```

内存中可能是：

```
DDR
├── Linux Image
├── DTB
└── initramfs（可选）
```

U-Boot可能在DTB中补充：

```
chosen {
    bootargs = "...";
    linux,initrd-start = <...>;
    linux,initrd-end = <...>;
};
```

对于ARM64，U-Boot跳转内核前设置：

```
x0 = DTB物理地址
x1 = 0
x2 = 0
x3 = 0
```

然后跳转到内核入口。[Linux ARM64启动协议](https://docs.kernel.org/arch/arm64/booting.html)

执行`booti`之后，串口通常会看到：

```
Starting kernel ...
```

这表示U-Boot的主要任务已经完成。

## 五、Linux内核早期启动

内核从入口汇编代码开始执行。

ARM64大致经历：

```
内核入口
 ↓
检查CPU状态
 ↓
建立临时页表
 ↓
设置异常向量
 ↓
开启MMU
 ↓
进入C语言启动代码
 ↓
start_kernel()
```

内核还会保存U-Boot通过`x0`传入的DTB地址。

### 解析设备树

内核首先检查DTB头部及魔数：

```
0xd00dfeed
```

然后进行早期扫描：

```
/chosen → 读取bootargs、initrd地址
/memory → 获取可用物理内存
/reserved-memory → 获取保留内存
```

之后把扁平的FDT展开成：

```
struct device_node
```

组成的设备树。

## 六、`start_kernel()`初始化

`start_kernel()`可以理解为Linux内核的C语言主入口。

它会初始化：

- 内存管理；
- 调度器；
- 中断系统；
- 时钟和定时器；
- RCU；
- VFS；
- 工作队列；
- 内核日志；
- SMP多核；
- 设备模型。

简化流程：

```
start_kernel()
 ├── setup_arch()
 │    ├── 解析设备树
 │    ├── 建立内存信息
 │    └── 初始化体系结构
 │
 ├── 初始化内存管理
 ├── 初始化调度器
 ├── 初始化中断和定时器
 ├── 初始化VFS
 └── rest_init()
```

最后进入：

```
rest_init();
```

它会创建重要的内核线程：

```
kernel_init
kthreadd
```

## 七、驱动初始化与设备匹配

内核通过不同级别的初始化调用执行驱动初始化函数：

```
early_initcall
core_initcall
postcore_initcall
arch_initcall
subsys_initcall
fs_initcall
device_initcall
late_initcall
```

驱动使用：

```
module_init(demo_init);
```

编译进内核时，最终会进入相应的initcall阶段。

平台驱动注册后：

```
platform_driver_register()
 ↓
驱动进入platform总线
 ↓
platform_match()
 ↓
of_match_table匹配compatible
 ↓
调用probe()
```

设备树中的普通SoC外设通常在相关初始化阶段被创建成`platform_device`。

注意：`probe()`的执行顺序不能简单地看源码文件顺序。它会受到initcall等级、依赖资源和`-EPROBE_DEFER`等因素影响。

## 八、挂载根文件系统

驱动初始化后，内核需要找到根文件系统。

U-Boot传入的命令行可能是：

```
root=/dev/mmcblk0p2 rootwait rw
```

含义：

- `root=/dev/mmcblk0p2`：根文件系统所在分区；
- `rootwait`：等待存储设备出现；
- `rw`：以可读写方式挂载。

内核需要提前具备：

- eMMC/SD控制器驱动；
- 分区解析；
- ext4等文件系统驱动。

如果根文件系统需要的驱动被编译成模块，而又没有initramfs帮助加载模块，内核可能无法挂载根文件系统。因此关键启动驱动经常需要编译进内核。

典型错误：

```
VFS: Unable to mount root fs on unknown-block(...)
```

常见原因：

- `root=`写错；
- 存储驱动没有启用；
- 文件系统驱动没有启用；
- 设备树配置错误；
- 分区尚未出现又没有添加`rootwait`。

## 九、initramfs与真实rootfs

如果使用initramfs，流程通常是：

```
内核解包initramfs
 ↓
执行/init
 ↓
加载必要驱动
 ↓
寻找并挂载真实根文件系统
 ↓
switch_root
```

initramfs适合处理：

- 加载存储驱动模块；
- 解密磁盘；
- RAID/LVM初始化；
- A/B分区选择；
- 系统恢复；
- 挂载网络根文件系统。

不使用initramfs时，内核直接根据`root=`挂载真实根文件系统。

## 十、启动PID 1

根文件系统挂载成功后，内核启动第一个用户空间进程。

常见程序包括：

```
/sbin/init
/lib/systemd/systemd
/bin/busybox
```

这个进程的PID固定为：

```
PID = 1
```

如果找不到init程序，可能看到：

```
Kernel panic - not syncing:
No working init found
```

PID 1随后负责启动：

- udev/mdev；
- 网络服务；
- 日志服务；
- 图形界面；
- Qt应用；
- 产品业务程序。

如果使用systemd：

```
kernel
 ↓
systemd（PID 1）
 ↓
各种target和service
 ↓
用户登录/业务应用
```

## 十一、完整流程总结

```
1. 上电复位
2. BootROM从启动介质加载SPL
3. SPL初始化DDR并加载后续镜像
4. TF-A配置ARM64安全状态和异常级别
5. TF-A进入U-Boot
6. U-Boot执行bootcmd
7. U-Boot加载Image、DTB、initramfs
8. U-Boot修改内存中的DTB
9. U-Boot将DTB地址放入x0
10. U-Boot跳转到Linux内核
11. 内核建立页表、开启MMU
12. start_kernel()初始化核心子系统
13. 解析设备树并注册设备
14. 驱动匹配，调用probe()
15. 挂载根文件系统
16. 启动PID 1
17. PID 1启动系统服务和应用
```

## 面试回答版

> Linux系统上电后，首先执行芯片内部的BootROM，由BootROM从启动介质加载SPL。SPL初始化DDR，并加载TF-A和U-Boot。U-Boot加载Linux Image、DTB以及可选的initramfs，对DTB补充bootargs、内存等运行时信息。ARM64平台上，U-Boot把DTB物理地址放入x0，然后跳转到内核入口。内核建立页表并开启MMU，进入`start_kernel()`初始化内存、调度、中断、VFS和设备模型，同时解析设备树、创建设备并匹配驱动。最后内核挂载根文件系统并启动PID 1，由systemd或BusyBox init继续启动系统服务和应用。

## Linux的同步机制
### 自旋锁
### 互斥锁

### 原子操作

### 信号量