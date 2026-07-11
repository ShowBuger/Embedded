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
