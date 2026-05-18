# input_dev 和 input_handler 链表的创建时机

## 先看两个全局链表

在 `drivers/input/input.c` 中定义了两个全局链表：

```c
/* input.c */
static LIST_HEAD(input_dev_list);      // 所有已注册的 input_dev
static LIST_HEAD(input_handler_list);  // 所有已注册的 input_handler
```

这两个链表在**内核启动时随 input.c 模块初始化就存在了**，是全局静态链表。

---

## 一、input_dev 何时加入链表

### 调用路径

```
硬件驱动 probe()
    └→ input_register_device(input_dev)
            └→ list_add_tail(&dev->node, &input_dev_list)
                    └→ 遍历 input_handler_list 寻找匹配
```

### 源码分析

```c
// drivers/input/input.c
int input_register_device(struct input_dev *dev)
{
    struct input_handler *handler;
    int error;

    /* 1. 设置设备默认属性 */
    __set_bit(EV_SYN, dev->evbit);

    /* 2. 加入全局 input_dev 链表 ← 关键点 */
    list_add_tail(&dev->node, &input_dev_list);

    /* 3. 遍历所有已注册的 handler，尝试匹配 */
    list_for_each_entry(handler, &input_handler_list, node) {
        input_attach_handler(dev, handler);
        // 匹配成功 → 调用 handler->connect()
        // connect() 内部创建 input_handle 建立连接
    }

    /* 4. 注册到 sysfs */
    error = device_add(&dev->dev);

    return 0;
}
```

### 时机总结

```
内核启动 / 驱动模块加载
        ↓
硬件驱动 probe() 被调用
        ↓
驱动填充 input_dev（evbit、keybit 等能力位图）
        ↓
调用 input_register_device()
        ↓
input_dev 加入 input_dev_list   ← 就在这里
```

---

## 二、input_handler 何时加入链表

### 调用路径

```
evdev/mousedev 模块初始化
    └→ input_register_handler(input_handler)
            └→ list_add_tail(&handler->node, &input_handler_list)
                    └→ 遍历 input_dev_list 寻找匹配
```

### 源码分析

```c
// drivers/input/input.c
int input_register_handler(struct input_handler *handler)
{
    struct input_dev *dev;
    int error;

    /* 1. 加入全局 handler 链表 ← 关键点 */
    list_add_tail(&handler->node, &input_handler_list);

    /* 2. 遍历所有已注册的 input_dev，尝试匹配 */
    list_for_each_entry(dev, &input_dev_list, node) {
        input_attach_handler(dev, handler);
        // 匹配成功 → 调用 handler->connect()
    }

    return 0;
}
```

### 时机总结

```
内核启动时 evdev 模块初始化
        ↓
evdev_init() 被调用
        ↓
调用 input_register_handler(&evdev_handler)
        ↓
handler 加入 input_handler_list   ← 就在这里
```

---

## 三、谁先注册不重要——双向扫描机制

这是输入子系统设计的精妙之处：

```
情况一：先有 handler，后有 dev
──────────────────────────────────
evdev_init()
  → handler 加入 input_handler_list
  → 扫描 input_dev_list（此时可能为空，没有匹配）

keyboard 驱动 probe()
  → dev 加入 input_dev_list
  → 扫描 input_handler_list       ← 找到 evdev_handler，建立连接


情况二：先有 dev，后有 handler
──────────────────────────────────
keyboard 驱动 probe()
  → dev 加入 input_dev_list
  → 扫描 input_handler_list（此时为空，没有匹配）

evdev_init()
  → handler 加入 input_handler_list
  → 扫描 input_dev_list           ← 找到 keyboard dev，建立连接
```

**无论谁先注册，后注册的一方都会主动扫描另一方的链表**，确保连接不会遗漏。

---

## 四、匹配过程 input_attach_handler

```c
static int input_attach_handler(struct input_dev *dev,
                                struct input_handler *handler)
{
    const struct input_device_id *id;

    /* 用 handler 的 id_table 与 dev 匹配 */
    id = input_match_device(handler, dev);
    if (!id)
        return -ENODEV;   // 不匹配，跳过

    /* 匹配成功，调用 handler->connect() 创建 input_handle */
    return handler->connect(handler, dev, id);
}
```

---

## 五、完整时序图

```
内核启动
   │
   ├─ input_init()
   │      └─ 创建 input_dev_list（空）
   │      └─ 创建 input_handler_list（空）
   │
   ├─ evdev_init()
   │      └─ input_register_handler(&evdev_handler)
   │              └─ evdev_handler 加入 input_handler_list
   │              └─ 扫描 input_dev_list → 空，无匹配
   │
   ├─ mousedev_init()
   │      └─ input_register_handler(&mousedev_handler)
   │              └─ mousedev_handler 加入 input_handler_list
   │
   │  （此后某个时刻，USB 键盘插入 / I2C 触摸屏 probe）
   │
   └─ keyboard_driver probe()
          └─ input_register_device(kbd_dev)
                  └─ kbd_dev 加入 input_dev_list
                  └─ 扫描 input_handler_list
                          ├─ 与 evdev_handler 匹配 ✓
                          │       └─ evdev_handler->connect()
                          │               └─ 创建 input_handle
                          │               └─ 生成 /dev/input/event0
                          │
                          └─ 与 mousedev_handler 不匹配 ✗（键盘没有 REL 事件）
```

---

## 总结

|链表|创建时机|加入时机|触发函数|
|---|---|---|---|
|`input_dev_list`|内核启动 `input_init()`|硬件驱动 `probe()` 调用时|`input_register_device()`|
|`input_handler_list`|内核启动 `input_init()`|evdev 等模块初始化时|`input_register_handler()`|

两个链表本身在 **`input_init()` 时就以空链表形式存在**，真正的节点是在各自的 `register` 函数调用时加入的，且每次加入都会触发对另一条链表的扫描匹配。