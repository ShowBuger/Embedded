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

---

### 设备树中的compatible是怎么完成驱动匹配的？

设备树中的`compatible`完成驱动匹配，本质上是一个字符串的比较过程。

1. 内核会把dtb文件unflatten成一个树形结构(node->device_node)。

2. 对于符合条件的device_node[[06.设备树##转换规则]],会去自动创建platform_device，这些平台总线设备会含有各自的compatible属性。

3. 驱动程序通过 `struct of_device_id` 数组来声明它支持哪些 `compatible` 字符串。

4. 基于匹配算法[[06.设备树#platform_device 与 platform_driver 配对]]进行device和driver的匹配。

---

### 设备树的父子节点是如何解析的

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



## 字符设备驱动

## 驱动子系统

## Linux基础
