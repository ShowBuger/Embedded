下面按 **从设备驱动调用 `i2c_transfer()` 到 I2C 控制器真正拉 SCL/SDA** 的方向逐层拆。

以这个调用为例：

```
ret = i2c_transfer(client->adapter, msgs, 2);
```

其中：

```
client          = 某个 I2C 从设备，比如触摸 IC
client->adapter = 它所在的 I2C 控制器/总线
msgs            = 要执行的 I2C 消息数组
2               = 两段消息，比如“先写寄存器地址，再读数据”
```

---

## 1. 设备驱动层

比如 Goodix 触摸驱动要读寄存器：

```
static int gt9xx_i2c_read(struct i2c_client *client, u16 reg, u8 *buf, int len)
{
    u8 addr_buf[2];
    struct i2c_msg msgs[2];

    addr_buf[0] = reg >> 8;
    addr_buf[1] = reg & 0xff;

    msgs[0].addr = client->addr;
    msgs[0].flags = 0;
    msgs[0].len = 2;
    msgs[0].buf = addr_buf;

    msgs[1].addr = client->addr;
    msgs[1].flags = I2C_M_RD;
    msgs[1].len = len;
    msgs[1].buf = buf;

    return i2c_transfer(client->adapter, msgs, 2);
}
```

这一层只描述“我要怎么读写”。

它并不关心：

- SCL 怎么拉
- SDA 怎么变
- 控制器寄存器怎么配置
- 中断还是轮询
- FIFO 怎么填

它只负责构造 `i2c_msg`。

---

## 2. I2C Core 层：`i2c_transfer()`

`i2c_transfer()` 在内核 `drivers/i2c/i2c-core-base.c` 里。

逻辑大概是：

```
int i2c_transfer(struct i2c_adapter *adap,
                 struct i2c_msg *msgs,
                 int num)
{
    int ret;

    if (!adap->algo->master_xfer)
        return -EOPNOTSUPP;

    /* 加锁，防止多个 client 同时抢同一条 I2C 总线 */
    i2c_lock_bus(adap, I2C_LOCK_SEGMENT);

    ret = __i2c_transfer(adap, msgs, num);

    i2c_unlock_bus(adap, I2C_LOCK_SEGMENT);

    return ret;
}
```

这一层主要做几件事：

```
1. 检查 adapter 是否支持 master_xfer
2. 给 I2C 总线加锁
3. 调用 __i2c_transfer()
4. 解锁
5. 返回结果
```

为什么要加锁？

因为同一条 I2C 总线上可能挂了多个设备：

```
i2c1
 ├── gt9xx@5d
 ├── eeprom@50
 └── pmic@1b
```

如果两个驱动同时调用 `i2c_transfer()`，总线时序会乱，所以 I2C core 要串行化访问。

---

## 3. I2C Core 内部：`__i2c_transfer()`

`__i2c_transfer()` 更接近真正发起传输。

简化逻辑：

```
int __i2c_transfer(struct i2c_adapter *adap,
                   struct i2c_msg *msgs,
                   int num)
{
    int ret;
    int try;

    for (try = 0; try <= adap->retries; try++) {
        ret = adap->algo->master_xfer(adap, msgs, num);
        if (ret != -EAGAIN)
            break;
    }

    return ret;
}
```

它的重点是：

```
调用 adap->algo->master_xfer()
```

这里就进入具体 I2C 控制器驱动了。

比如 Rockchip 平台，可能是：

```
rockchip_i2c_xfer()
```

STM32 平台可能是：

```
stm32f7_i2c_xfer()
```

DesignWare I2C 可能是：

```
i2c_dw_xfer()
```

也就是说：

```
adap->algo->master_xfer(adap, msgs, num);
```

是一个函数指针调用。

I2C core 并不知道你是哪家的控制器，它只知道：

```
adapter 有一个 algo
algo 里面有 master_xfer
调用它就行
```

---

## 4. `i2c_adapter` 和 `i2c_algorithm`

控制器驱动注册 adapter 时会填：

```
static const struct i2c_algorithm rockchip_i2c_algorithm = {
    .master_xfer = rockchip_i2c_xfer,
    .functionality = rockchip_i2c_func,
};
```

然后：

```
adap->algo = &rockchip_i2c_algorithm;
i2c_add_adapter(adap);
```

所以调用链就是：

```
i2c_transfer()
  -> __i2c_transfer()
    -> adap->algo->master_xfer()
      -> rockchip_i2c_xfer()
```

`i2c_algorithm` 的作用就是：

```
把 I2C core 的通用请求，转成具体控制器驱动的实现
```

---

## 5. 控制器驱动层：`master_xfer()`

以通用逻辑来说，`master_xfer()` 会遍历每个 `i2c_msg`：

```
static int xxx_i2c_xfer(struct i2c_adapter *adap,
                        struct i2c_msg *msgs,
                        int num)
{
    struct xxx_i2c *i2c = i2c_get_adapdata(adap);
    int i;

    for (i = 0; i < num; i++) {
        xxx_i2c_start(i2c, &msgs[i]);

        if (msgs[i].flags & I2C_M_RD)
            xxx_i2c_read(i2c, &msgs[i]);
        else
            xxx_i2c_write(i2c, &msgs[i]);

        xxx_i2c_wait_complete(i2c);
    }

    xxx_i2c_stop(i2c);

    return num;
}
```

真实驱动比这个复杂，但核心就是：

```
1. 从 adapter 里拿到控制器私有结构体
2. 配置当前 msg 的地址、方向、长度
3. 写控制器寄存器启动传输
4. 等中断或轮询完成
5. 处理 ACK/NACK/仲裁丢失/超时
6. 处理下一个 msg
7. 最后 STOP
```

---

## 6. 控制器私有结构体

每个 I2C 控制器驱动都会有自己的私有结构体，比如：

```
struct rockchip_i2c {
    struct i2c_adapter adap;
    void __iomem *regs;
    struct clk *clk;
    int irq;
    struct completion done;

    struct i2c_msg *msg;
    int msg_pos;
    int state;
};
```

里面通常有：

```
regs        控制器寄存器基地址
clk         I2C 控制器时钟
irq         中断号
done        等待传输完成的 completion
msg         当前正在传输的 i2c_msg
msg_pos     当前发送/接收到第几个字节
state       当前状态
```

`i2c_transfer()` 的参数最终会进入这些字段。

---

## 7. 写硬件寄存器

控制器驱动真正控制硬件，一般是写寄存器。

伪代码：

```
writel(speed_config, i2c->regs + I2C_CLKDIV);
writel(client_addr,  i2c->regs + I2C_ADDR);
writel(cmd_start,    i2c->regs + I2C_CON);
writel(data,         i2c->regs + I2C_TXDATA);
```

读的时候：

```
data = readl(i2c->regs + I2C_RXDATA);
```

控制器硬件收到这些寄存器配置后，就会自动在引脚上产生：

```
START
ADDR + W/R
DATA
ACK/NACK
STOP
```

软件不一定逐位拉 SDA/SCL。多数 SoC 是 **硬件 I2C 控制器自动产生时序**。

---

## 8. 中断处理

很多控制器不是写完寄存器后死等，而是靠中断。

流程大概：

```
master_xfer()
  配置 msg
  启动 I2C 控制器
  wait_for_completion_timeout()

I2C 控制器硬件
  发完地址/数据/收到数据
  触发中断

irq handler
  读中断状态寄存器
  继续填 TX FIFO / 读 RX FIFO
  判断是否完成
  complete()
```

伪代码：

```
static irqreturn_t xxx_i2c_irq(int irq, void *dev_id)
{
    struct xxx_i2c *i2c = dev_id;
    u32 status = readl(i2c->regs + I2C_STATUS);

    if (status & TX_EMPTY)
        xxx_i2c_fill_tx_fifo(i2c);

    if (status & RX_FULL)
        xxx_i2c_read_rx_fifo(i2c);

    if (status & TRANS_DONE)
        complete(&i2c->done);

    if (status & NACK)
        i2c->error = -ENXIO;

    return IRQ_HANDLED;
}
```

所以 `master_xfer()` 很多时候会阻塞等待：

```
wait_for_completion_timeout(&i2c->done, timeout);
```

不是 CPU 一直手动 bit-bang。

---

## 9. 两个 msg 如何变成 repeated start

这是 `i2c_transfer()` 的精髓。

比如：

```
msgs[0] = 写寄存器地址
msgs[1] = 读数据
i2c_transfer(adap, msgs, 2);
```

控制器驱动看到 `num = 2`，就知道这是一个组合事务。

它可能产生：

```
START
ADDR + W
REG
RESTART
ADDR + R
DATA...
STOP
```

而不是：

```
START
ADDR + W
REG
STOP
START
ADDR + R
DATA
STOP
```

很多芯片要求中间不能 STOP，否则内部寄存器地址指针会失效。

这就是为什么读寄存器时常用 `i2c_transfer()`，而不是：

```
i2c_master_send();
i2c_master_recv();
```

因为后者可能变成两个独立事务。

---

## 10. 错误处理

底层可能返回这些错误：

```
-ENXIO      地址无应答，设备不存在或地址错
-EREMOTEIO  数据阶段 NACK
-ETIMEDOUT  控制器等待超时
-EAGAIN     仲裁丢失，可重试
-EIO        一般 I/O 错误
-EINVAL     参数错误
```

所以设备驱动一般这样判断：

```
ret = i2c_transfer(client->adapter, msgs, 2);
if (ret != 2) {
    if (ret >= 0)
        ret = -EIO;
    return ret;
}
```

成功返回的是完成的 `msg` 数量，不是字节数。

---

## 11. 总调用链

完整链路可以记成：

```
设备驱动
  构造 struct i2c_msg
        ↓
i2c_transfer(client->adapter, msgs, num)
        ↓
i2c_lock_bus()
        ↓
__i2c_transfer()
        ↓
adap->algo->master_xfer(adap, msgs, num)
        ↓
SoC I2C 控制器驱动
        ↓
写 I2C 控制器寄存器
        ↓
控制器硬件产生 START / ADDR / DATA / ACK / STOP
        ↓
中断或轮询等待完成
        ↓
返回完成的 msg 数量或错误码
```

---

## 面试回答版

你可以这样说：

> `i2c_transfer()` 是 I2C core 提供的通用传输入口。设备驱动先构造 `i2c_msg` 数组，每个 `msg` 描述一次读或写，包括从机地址、方向、长度和 buffer。  
> 调用 `i2c_transfer()` 后，I2C core 会先检查 adapter 能力并对总线加锁，然后进入 `__i2c_transfer()`，最终通过 `adapter->algo->master_xfer()` 调到具体 I2C 控制器驱动。  
> 控制器驱动的 `master_xfer()` 会解析这些 `i2c_msg`，配置控制器寄存器、启动传输，通过中断或轮询等待完成，并处理 ACK/NACK、超时、仲裁丢失等错误。  
> 硬件控制器根据寄存器配置真正产生 SCL/SDA 上的 START、设备地址、读写位、数据、ACK 和 STOP。  
> 如果传入多个 `i2c_msg`，比如先写寄存器地址再读数据，底层通常会生成 repeated start，从而形成一个完整 I2C 事务。成功时返回完成的 msg 数量，失败时返回负错误码。

---

## 更短一点

> 设备驱动只构造 `i2c_msg`；`i2c_transfer()` 做总线加锁和通用调度；`__i2c_transfer()` 调用 `adapter->algo->master_xfer()`；真正的控制器驱动在 `master_xfer()` 里写寄存器、启动硬件、处理中断和错误；最后由 I2C 控制器硬件产生 SCL/SDA 时序。