
---
## imx6ull GPIO结构

![[file-20260311160219785.png|525]]

---
##  相关寄存器

### GPIOx_DR

![[file-20260311160219784.png]]

GPIO_DR 寄存器用于存储即将被驱动至输出线的数据

![[file-20260311160219783 1.png|775]]

### GPIOx_GDIR

![[file-20260311160219753 1.png]]

GPIOx_GDIR寄存器用于控制GPIO的方向
![[file-20260311160219753.png]]
0 为输入，1为输出

### GPIOx_PSR
![[file-20260311160219752 2.png]]
只读的GPIO引脚状态寄存器，用于获取输入模式的引脚值
![[file-20260311160219719.png]]

### 寄存器基地址

![[file-20260311160219721.png]]

---
## 编程指南

### 手册上的说明

读模式：
![[file-20260311160219752 1.png]]

写模式：
![[file-20260311160219752.png]]

### 实际编程流程

#### 使能GPIO
对于IMX6ULL GPIO5默认使能
##### CCM_CCGRx

![[file-20260311160219751.png]]
寄存器CCM_CCGR寄存器用于控制各个外设的使能
对于GPIO5,imx6ull的CCM_CCGR1的31-30位是保留的，用来控制GPIO5,所以GPIO5是默认使能的，无需开启时钟，对于其他的GPIO需要找到对应的寄存器位
![[file-20260311160219750.png]]

#### 配置引脚复用为GPIO功能
##### IOMUXC_SNVS
![[file-20260311160219722.png]]
要把IOMUXC_SNVS_CTL 的MUX_MODE改为101 才能使引脚工作在GPIO模式
#### 配置GPIO方向
##### GPIOx_GDIR
配置GPIOx_GDIR寄存器来控制GPIO的方向
### LED驱动程序示例代码
对于驱动的编写参考：**[[Linux驱动程序框架]]**
```c
#include <linux/module.h>
#include <linux/types.h>
#include <linux/fs.h>
#include <linux/init.h>
#include <linux/device.h>
#include <linux/uaccess.h>
#include <linux/io.h>

/*define register*/
// IOMUXC   0x02290000 +0x14
// GPIO5_DR   0x20AC000 + 0x00
// GPIO5_GDIR 0x20AC000 + 0x04
// GPIO5_PSR 0x20AC000 + 0x08
//寄存器的物理地址不能直接使用，需要通过remap进行映射
static volatile unsigned int *IOMUXC_SNYS_SW_MUX_CTL_PAD_SNVS_TAMPER3;
static volatile unsigned int *GPIO5_DR;
static volatile unsigned int *GPIO5_GDIR;

static int major;  

static struct class *led_class;

 static ssize_t led_write(struct file *file, const char __user *buf, size_t count,
 			    loff_t *ppos)
 {
    char val;
    int ret;
    ret = copy_from_user(&val,buf,1);
    /* to set gpio register out 1/0*/
    if(val)
    {
        /*set gpio to let led on*/
        *GPIO5_DR &= ~(1<<3);
    }
    else
    {
        /*set gpio to let led off*/
        *GPIO5_DR |= 1<<3;
    }
    return 1;
 }
static int led_open(struct inode *inode, struct file *file)
{
    /* enable gpio*/
    *IOMUXC_SNYS_SW_MUX_CTL_PAD_SNVS_TAMPER3 &= ~0xf;     //clear
    *IOMUXC_SNYS_SW_MUX_CTL_PAD_SNVS_TAMPER3 |= 0x5;     //SET MUX_MODE TO 101
    
    /*configure gpio as output*/
    *GPIO5_GDIR |= (1<<3);
    return 0;
}
static  struct file_operations led_fops = {
	.owner		= THIS_MODULE,
	 .write		= led_write,
	.open		= led_open,
};

static int __init led_init(void)
{
    major = register_chrdev(0,"led_drv",&led_fops); 
        
    /*ioremap*/
    IOMUXC_SNYS_SW_MUX_CTL_PAD_SNVS_TAMPER3 = ioremap(0x02290000 +0x14, 4);
    GPIO5_DR = ioremap(0x20AC000, 4);
    GPIO5_GDIR = ioremap(0x20AC000 + 0x04,4);
    
    led_class = class_create(THIS_MODULE,"myled");
    device_create(led_class,NULL,MKDEV(major,0),NULL,"myled");
    
    return 0;
}

module_init(led_init);

static void __exit led_exit(void)
{
    iounmap(IOMUXC_SNYS_SW_MUX_CTL_PAD_SNVS_TAMPER3);
    iounmap(GPIO5_DR);
    iounmap(GPIO5_GDIR);
    
    device_destroy(led_class,MKDEV(major,0));
    class_destroy(led_class);
    unregister_chrdev(major,"led_drv");
    
}

module_exit(led_exit);
MODULE_LICENSE("GPL");
```

### 测试程序示例

```c
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <string.h>
#include <stdio.h>
#include <unistd.h>
int main(int argc,char **argv)
{
    int fd;
    char status = 0;

    if(argc !=3)
    {
        printf("Usage: %s <dev> <on|off>\n",argv[0]);
        printf("   eg: %s /dev/myled on\n",argv[0]);
        printf("   eg: %s /dev/myled off\n",argv[0]);
        return -1;
    }

    //open
    fd = open(argv[1],O_RDWR);
    if(fd < 0)
    {
        printf("can not open %s\n",argv[1]);
        return -1;        
    }
    //write
    if(strcmp(argv[2],"on") == 0)
    {
        status = 1;
    }

    write(fd,&status,1);
    return 0;
}
```
