
___
 如何写出一个通用的LED驱动框架？之前的[[imx6ull的GPIO驱动方法]]虽然可以进行GPIO的控制来实现LED的驱动，但是这个驱动只能在百问网的100ask_imx6ull中使用，若更换开发板引脚发生改变则无法使用。

对于复杂的驱动程序，需要有面向对象的思想，即分层和分离。
## 面向对象思想的分层与分离

### 核心思想

将**做什么** 和**怎么做**分开，让驱动程序具备可移植性和可复用性。

### 分层（Layering）

把驱动按照功能职责垂直划分为多层，每层只关心自己的事。

```
┌─────────────────────────┐
│      应用层 (App)        │  open/read/write/ioctl
├─────────────────────────┤
│    驱动框架层 (Core)     │  通用LED逻辑，不关心硬件细节
├─────────────────────────┤
│    硬件抽象层 (HAL)      │  具体板子的GPIO操作
├─────────────────────────┤
│      硬件层              │  寄存器/引脚
└─────────────────────────┘
```

比如 LED 驱动：

- **框架层**负责提供 `file_operations`，处理应用的 `open`、`write` 调用
- **硬件层**只负责实现 `led_on()`、`led_off()` 这类具体操作

框架层不关心你是 imx6ull 还是 stm32，它只调用统一的接口。

### 分离（Separation）

把**驱动逻辑**和**板级信息**水平分离成两个独立的文件/模块。

```
led_drv.c（驱动逻辑，通用，不改动）
    +
board_imx6ull.c（板级信息，换板子只改这个）
    或
board_stm32mp1.c
```

以 LED 为例：

```c
/* led_drv.c - 通用框架，不涉及具体硬件 */
static struct led_operations *led_ops;  // 指向具体硬件操作

void register_led_operations(struct led_operations *ops) {
    led_ops = ops;  // 谁来注册，就用谁的实现
}

static ssize_t led_write(struct file *fp, ...) {
    led_ops->led_ctl(minor, status);  // 只调接口，不管实现
}
```

```c
/* board_imx6ull.c - 只关心这块板子的硬件细节 */
static struct led_operations board_ops = {
    .init    = imx6ull_led_init,
    .led_ctl = imx6ull_led_ctl,   // 具体操作imx6ull的GPIO
};

static int __init board_init(void) {
    register_led_operations(&board_ops);  // 向框架注册自己
}
```

换板子时，只需要新写一个 `board_xxx.c`，`led_drv.c` 完全不动。

## 程序示例
### 驱动程序 `led_drv.c`
只负责调用接口
```c
#include <linux/module.h>
#include <linux/fs.h>
#include <linux/kernel.h>
#include <linux/init.h>
#include <linux/device.h>
#include <linux/uaccess.h>
#include "led_opr.h"

/*1:确定主设备号*/ 
static int major = 0;
static struct class *led_class;

struct led_operations *p_led_opr;

/*3.定义自己的file_operations结构体*/
#define MIN(a, b) (a < b ? a : b)

/* 3. 实现对应的open/read/write等函数，填入file_operations结构体                   */
static ssize_t led_drv_read (struct file *file, char __user *buf, size_t size, loff_t *offset)
{
   //read 暂时用不到
	return 0;
}

static ssize_t led_drv_write (struct file *file, const char __user *buf, size_t size, loff_t *offset)
{
	int err;
    char status;
    struct inode *inode = file_inode(file);
    int minor = iminor(inode);

	printk("%s %s line %d\n", __FILE__, __FUNCTION__, __LINE__); //打印调试信息
	err = copy_from_user(&status, buf, 1);

    /* 根据次设备号和status控制LED */
    p_led_opr->ctl(minor,status); //这里只调用，具体实现由硬件抽象层实现

	return 1;
}

static int led_drv_open (struct inode *node, struct file *file)
{
    int minor = iminor(node);
	printk("%s %s line %d\n", __FILE__, __FUNCTION__, __LINE__);
    /* 根据次设备号和status控制LED */

    p_led_opr->init(minor);  //这里只调用，具体实现由硬件抽象层实现

	return 0;
}

static int led_drv_close (struct inode *node, struct file *file)
{
	printk("%s %s line %d\n", __FILE__, __FUNCTION__, __LINE__);
	return 0;
}

/*2.定义自己的file_operations结构体*/
static struct file_operations led_drv = {
    .owner   = THIS_MODULE,
    .open    = led_drv_open,
    .read    = led_drv_read,
    .write   = led_drv_write,
    .release = led_drv_close,
};

static int __init led_init(void)
{
    int err;
    int i;

    printk("%s %s line %d\n", __FILE__, __FUNCTION__, __LINE__);
    major = register_chrdev(0, "cbb_led", &led_drv);
    
    led_class = class_create(THIS_MODULE, "cbb_led_class");
    err = PTR_ERR (led_class);
    if(IS_ERR(led_class)){
        unregister_chrdev(major, "cbb_led");
        return -1;
    }
    p_led_opr = get_board_led_opr();         //获得led_operation结构体指针，这个函数由实际使用的板级信息提供

    for(i = 0 ; i < p_led_opr->num; i++){

        device_create(led_class, NULL, MKDEV(major,i), NULL, "cbb_led%d",i);
    }

    return 0;
}

static void __exit led_exit(void)
{
    int i;
    printk("%s %s line %d\n", __FILE__, __FUNCTION__, __LINE__);
    for(i = 0 ; i < p_led_opr->num; i++){
        device_destroy(led_class,MKDEV(major,i));
    }
    class_destroy(led_class);
    unregister_chrdev(major, "cbb_led");
}

module_init (led_init);
module_exit (led_exit);

MODULE_LICENSE("GPL");

```

### LED_OPERATION结构体声明 `led_opr.h

```c
#ifndef _LED_OPR_H
#define _LED_OPR_H

struct led_operations  
{
    int num;
    int (*init) (int which);      /*初始化LED,which-哪个LED*/            
    int (*ctl) (int which,char status);  /*控制LED,which-哪个LED,status:1-亮，0-灭*/

};

struct led_operations *get_board_led_opr(void);

#endif

```

### 板级信息 `board.c`
具体的硬件操作在这里实现
```c
#include <linux/kernel.h>
#include <asm/io.h>
#include "led_opr.h"

static volatile unsigned int *CCM_CCGR1;
static volatile unsigned int *IOMUXC_SNVS_SW_MUX_CTL_PAD_SNVS_TAMPER3;
static volatile unsigned int *GPIO5_GDIR;
static volatile unsigned int *GPIO5_DR;


static int board_led_init (int which) /* 初始化LED, which-哪个LED */	   
{
	unsigned int val;
    printk("%s %s line %d\n", __FILE__, __FUNCTION__, __LINE__);
    if(which == 0)
    {
        if(!CCM_CCGR1)
        {
            CCM_CCGR1 = ioremap(0x20C406C , 4);
            IOMUXC_SNVS_SW_MUX_CTL_PAD_SNVS_TAMPER3 = ioremap(0x2290014 , 4);
            GPIO5_GDIR = ioremap(0x20AC000 + 0x4 , 4);
            GPIO5_DR = ioremap(0x20AC000 + 0 , 4);
        }

        *CCM_CCGR1 |= (3<<30);

        val = *IOMUXC_SNVS_SW_MUX_CTL_PAD_SNVS_TAMPER3;
        val &= ~(0xf);
        val |= (5);
        *IOMUXC_SNVS_SW_MUX_CTL_PAD_SNVS_TAMPER3 = val;

        *GPIO5_GDIR |= (1<<3);
    }
 	return 0;
}

static int board_led_ctl (int which, char status) /* 控制LED, which-哪个LED, status:1-亮,0-灭 */
{
    printk("%s %s line %d\n", __FILE__, __FUNCTION__, __LINE__);
	if(which == 0)
    {
        if(status)
        {
            *GPIO5_DR  &= ~(1 << 3);
        }
        else
        {
            *GPIO5_DR  |= (1 << 3);
        }
    }
	return 0;
}

static struct led_operations board_led_opr = {
    .num  = 1,
	.init = board_led_init,
	.ctl  = board_led_ctl,
};

struct led_operations *get_board_led_opr(void)
{
	return &board_led_opr;
}
```

## 分离LED引脚与控制
对于之前的代码，想要修改控制的LED引脚必须修改板级信息文件，led的控制与引脚信息密不可分，对于团队协作的项目，需要懂得LED的控制方法，寄存器操作才能完成修改，这不符合之前所说的分离思想，因此引入`led_resource`结构体，利用`led_resource`结构体来实现控制代码与引脚信息的分离。

### LED_RESOURCE结构体声明 `led_resource`
```c
#ifndef _LED_RESOURCE_H
#define _LED_RESOURCE_H

//便于计算的宏定义
#define GROUP(x) x >> 16
#define PIN(x) (x&0xffff)
#define GROUP_PIN(g,p) ((g<<16) | (p))

/*GPIO3_0*/
/* Ibit[31:16] = group*/
/* Ibit[15:0]  = pin*/
struct led_resource  
{
    int pin;    //存储引脚信息
};
struct led_resource *get_led_resource(void);   //传递结构体指针
#endif
```

### 板级信息 `chip_demo_gpio`
这里只是demo，具体控制代码根据不同的gpio和芯片替换掉case中的内容
```c
#include <linux/module.h>
#include <linux/fs.h>
#include <linux/errno.h>
#include <linux/miscdevice.h>
#include <linux/kernel.h>
#include <linux/major.h>
#include <linux/mutex.h>
#include <linux/proc_fs.h>
#include <linux/seq_file.h>
#include <linux/stat.h>
#include <linux/init.h>
#include <linux/device.h>
#include <linux/tty.h>
#include <linux/kmod.h>
#include <linux/gfp.h>
#include "led_opr.h"
#include "led_resource.h"

static struct led_resource *led_rsc;
static int board_demo_led_init(int which)
{
    if(!led_rsc)
    {
        led_rsc = get_led_resource();
    }

    printk("init gpio:group %d,pin %d\n",GROUP(led_rsc->pin),PIN(led_rsc->pin));
    switch(GROUP(led_rsc->pin))
    {
        case 0:
        {
            printk("init pin of group 0 ...\n");
            break;
        }
        case 1:
        {
            printk("init pin of group 1 ...\n");
            break;
        }
        case 2:
        {
            printk("init pin of group 2 ...\n");
            break;
        }
        case 3:
        {
            printk("init pin of group 3 ...\n");
            break;
        }
    }
    return 0;
}

static int board_demo_led_ctl(int which,char status)
{
    printk("set led %s:group %d,pin %d\n",status ? "on" : "off",GROUP(led_rsc->pin),PIN(led_rsc->pin));

    switch(GROUP(led_rsc->pin))
    {
        case 0:
        {
            printk("set pin of group 0...\n");
            break;
        }
        case 1:
        {
            printk("set pin of group 1...\n");
            break;
        }
        case 2:
        {
            printk("set pin of group 2...\n");
            break;
        }
        case 3:
        {
            printk("set pin of group 3...\n");
            break;
        }
    }
        return 0;
}

static struct led_operations board_demo_led_opr = {
        .init = board_demo_led_init,
        .ctl  = board_demo_led_ctl,
};

struct led_operations *get_board_led_opr(void)
{
        return &board_demo_led_opr;
}
```