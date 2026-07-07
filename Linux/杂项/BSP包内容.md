在还没有 Device Tree（DTS）之前，Linux 的板级支持（BSP，Board Support Package）基本上是“靠代码硬写死硬件描述”的，主要由 **arch/xxx/mach-xxx + board-xxx.c + 平台设备注册代码**组成。

可以把它理解成：**“硬件信息不是一份数据文件，而是散落在 C 代码里的初始化逻辑”**。

---

# 一、BSP 的典型长相（pre-DTS 时代）

以 ARM Linux 为例（最典型），结构大概是这样：

```
arch/arm/
 ├── mach-s3c2440/
 │    ├── board-smdk2440.c
 │    ├── mach-smdk2440.c
 │    ├── devices.c
 │    ├── clock.c
 │    ├── irq.c
 │    └── ...
 ├── mach-omap2/
 │    ├── board-xxx.c
 │    ├── ...
```

---

# 二、核心组成（非常关键）

## 1. mach-xxx（SoC 级别支持）

这一层描述：

- CPU 是什么
    
- 中断控制器
    
- 时钟系统
    
- 定时器
    
- 内存初始化
    
- SoC 级外设框架
    

例如：

```c
static void __init s3c2440_map_io(void)
{
    s3c24xx_init_io(s3c2440_iodesc, ARRAY_SIZE(s3c2440_iodesc));
}
```

👉 类似 DTS 里的 SoC 节点（/soc）

---

## 2. board-xxx.c（板级文件，核心）

这一层是“把硬件拼起来”的地方：

### 会做这些事：

- 注册 GPIO
    
- 注册 I2C/SPI 设备
    
- 注册 LCD / NAND / Ethernet
    
- 写 platform_device
    
- 指定资源（IRQ / MMIO）
    

---

### 例子（经典写法）

```c
static struct resource led_resource[] = {
    {
        .start = 0x56000010,
        .end   = 0x56000010 + 4,
        .flags = IORESOURCE_MEM,
    },
};

static struct platform_device led_device = {
    .name = "myled",
    .id = -1,
    .num_resources = ARRAY_SIZE(led_resource),
    .resource = led_resource,
};

static struct platform_device *board_devices[] __initdata = {
    &led_device,
};

static void __init smdk2440_init(void)
{
    platform_add_devices(board_devices,
                         ARRAY_SIZE(board_devices));
}
```

👉 这段代码本质就是 DTS 里：

```dts
led {
    compatible = "myled";
    reg = <0x56000010 0x4>;
};
```

---

## 3. platform_device / platform_driver 模型

这是 BSP 的核心机制：

### BSP 负责：

👉 “我这里有一个设备”

```c
platform_device
```

### Driver 负责：

👉 “我能驱动这种设备”

```c
platform_driver
```

---

### 匹配方式：

```c
.driver = {
    .name = "myled",
}
```

靠 name 字符串匹配（非常原始）

---

# 三、硬件描述是“写死在代码里的”

这是 pre-DTS 最大特点：

## GPIO

```c
s3c2410_gpio_cfgpin(S3C2410_GPF5, S3C2410_GPF5_OUTP);
```

## 中断

```c
request_irq(IRQ_EINT0, handler, ...);
```

## I2C设备

```c
i2c_register_board_info(0, &eeprom_info, 1);
```

---

# 四、BSP 的整体“长相总结”

可以理解成三层拼装：

```
[ mach-xxx ]   → SoC初始化（CPU/中断/时钟）
      ↓
[ board-xxx ]  → 板级设备注册（LED/LCD/NAND）
      ↓
[ driver ]     → 驱动实现（platform_driver/i2c_driver）
```

---

# 五、和 DTS 的本质区别

|项目|旧 BSP（C代码）|DTS|
|---|---|---|
|硬件描述|写死在 C|数据文件|
|修改硬件|改内核代码|改 .dts|
|可移植性|很差|很好|
|编译依赖|强依赖内核|设备树可复用|
|可读性|差|清晰树结构|

---

# 六、一个直观理解

### 没 DTS：

👉 “每换一块板子，就要改 kernel 源码”

### 有 DTS：

👉 “换板子 = 换一份描述文件”

---

# 七、一个关键点（很多人容易忽略）

pre-DTS 时代 BSP 的本质是：

> Linux 内核 + “半个硬件定义层 + 驱动 + 初始化逻辑”混在一起

所以当时 BSP：

- 很大
    
- 很乱
    
- 很难维护
    
- 强绑定内核版本
    
