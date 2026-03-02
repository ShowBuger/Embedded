
---
## Linux 驱动程序基础概念

### 驱动的本质

Linux 驱动程序是运行在**内核空间**的代码，它是硬件与用户程序之间的桥梁。
### 驱动的三种类型

|类型|说明|典型设备|
|---|---|---|
|字符设备驱动|按字节流读写，最常用|GPIO、串口、传感器|
|块设备驱动|按块读写，支持随机访问|硬盘、SD 卡、Flash|
|网络设备驱动|专门处理网络数据包|网卡、WiFi 模块|

### 2.3 内核模块 vs 编译进内核

- **内核模块（.ko 文件）**：动态加载/卸载，开发调试首选
    
- **编译进内核**：启动时自动加载，产品发布时使用
    
---
## 第一个驱动程序：Hello World

### 编写驱动源码

新建文件 `hello.c`：
```
#include <linux/module.h>   // MODULE_LICENSE 等宏  
#include <linux/kernel.h>   // printk  
#include <linux/init.h>     // module_init / module_exit  
​  
// 模块加载函数  
static int __init hello_init(void)  
{  
    printk(KERN_INFO "Hello, Linux Driver!\n");  
    return 0;  // 返回 0 表示成功  
}  
​  
// 模块卸载函数  
static void __exit hello_exit(void)  
{  
    printk(KERN_INFO "Goodbye, Linux Driver!\n");  
}  
​  
module_init(hello_init);   // 注册加载函数  
module_exit(hello_exit);   // 注册卸载函数  
​  
MODULE_LICENSE("GPL");           // 许可证，必须填写  
MODULE_AUTHOR("Your Name");      // 作者  
MODULE_DESCRIPTION("Hello World Driver");  // 描述
```
### 编译、加载、测试

```
# 编译  
make  
​ 
# 加载模块  
sudo insmod hello.ko 
​  
# 查看内核日志  
dmesg | tail -5  
​  
# 查看已加载模块  
lsmod | grep hello  
​  
# 卸载模块  
sudo rmmod hello  
​  
# 再次查看日志确认卸载  
dmesg | tail -5
```

**预期输出：**

```
[ 1234.567] Hello, Linux Driver!  
[ 1235.678] Goodbye, Linux Driver!
```

---
## 字符设备驱动

字符设备是最常用的驱动类型，核心步骤如下：
### 申请设备号

```
#include <linux/fs.h>  
  
// 方法一：静态分配（不推荐，可能冲突）  
#define MY_MAJOR  200  
#define MY_MINOR  0  
register_chrdev_region(MKDEV(MY_MAJOR, MY_MINOR), 1, "mydev");  
  
// 方法二：动态分配（推荐）  
dev_t devno;  
alloc_chrdev_region(&devno, 0, 1, "mydev");  
int major = MAJOR(devno);  // 获取主设备号  
int minor = MINOR(devno);  // 获取次设备号
```

### 注册字符设备

```
#include <linux/cdev.h>  
  
struct cdev my_cdev;  
  
// 初始化 cdev  
cdev_init(&my_cdev, &my_fops);  // my_fops  
my_cdev.owner = THIS_MODULE;  
  
// 向内核注册  
cdev_add(&my_cdev, devno, 1);
```
### 创建设备节点（自动创建 /dev/xxx）
```
#include <linux/device.h>  
  
struct class  *my_class;  
struct device *my_device;  
  
// 创建 class（在 /sys/class/ 下）  
my_class = class_create(THIS_MODULE, "myclass");  
  
// 创建 device（自动生成 /dev/mydev）  
my_device = device_create(my_class, NULL, devno, NULL, "mydev");
```
### 卸载时清理

```
device_destroy(my_class, devno);  
class_destroy(my_class);  
cdev_del(&my_cdev);  
unregister_chrdev_region(devno, 1);
```

---
## 6. 设备文件与 file_operations

`file_operations` 结构体是驱动的核心，定义了用户程序调用系统调用时驱动的响应函数。
### 定义 file_operations

```
#include <linux/fs.h>  
  
static int     mydev_open(struct inode *inode, struct file *filp);  
static int     mydev_release(struct inode *inode, struct file *filp);  
static ssize_t mydev_read(struct file *filp, char __user *buf,  
                           size_t count, loff_t *ppos);  
static ssize_t mydev_write(struct file *filp, const char __user *buf,  
                            size_t count, loff_t *ppos);  
static long    mydev_ioctl(struct file *filp, unsigned int cmd,  
                            unsigned long arg);  
  
static const struct file_operations my_fops = {  
    .owner   = THIS_MODULE,  
    .open    = mydev_open,  
    .release = mydev_release,  
    .read    = mydev_read,  
    .write   = mydev_write,  
    .unlocked_ioctl = mydev_ioctl,  
};
```
### 实现各操作函数

```
static int mydev_open(struct inode *inode, struct file *filp)  
{  
    printk(KERN_INFO "mydev: opened\n");  
    return 0;  
}  
  
static int mydev_release(struct inode *inode, struct file *filp)  
{  
    printk(KERN_INFO "mydev: closed\n");  
    return 0;  
}  
  
static ssize_t mydev_read(struct file *filp, char __user *buf,  
                           size_t count, loff_t *ppos)  
{  
    // 从内核读数据到用户空间（见第7章）  
    return count;  
}  
  
static ssize_t mydev_write(struct file *filp, const char __user *buf,  
                            size_t count, loff_t *ppos)  
{  
    // 从用户空间写数据到内核（见第7章）  
    return count;  
}
```

---
## 内核与用户空间数据交换

内核不能直接访问用户空间指针，必须使用专用函数。
### copy_to_user / copy_from_user

```
#include <linux/uaccess.h>  
  
// 内核 → 用户（read 时使用）  
static ssize_t mydev_read(struct file *filp, char __user *buf,  
                           size_t count, loff_t *ppos)  
{  
    char kernel_buf[] = "Hello from kernel!";  
    int  len = strlen(kernel_buf);  
  
    if (count < len)  
        return -EINVAL;  
  
    // copy_to_user(用户buf, 内核buf, 长度)  
    if (copy_to_user(buf, kernel_buf, len))  
        return -EFAULT;  
  
    return len;  
}  
  
// 用户 → 内核（write 时使用）  
static ssize_t mydev_write(struct file *filp, const char __user *buf,  
                            size_t count, loff_t *ppos)  
{  
    char kernel_buf[128] = {0};  
  
    if (count > sizeof(kernel_buf))  
        return -EINVAL;  
  
    // copy_from_user(内核buf, 用户buf, 长度)  
    if (copy_from_user(kernel_buf, buf, count))  
        return -EFAULT;  
  
    printk(KERN_INFO "mydev: received: %s\n", kernel_buf);  
    return count;  
}
```
###  ioctl 传参
```
// 定义 ioctl 命令（在头文件中，驱动和应用共用）  
#define MY_IOC_MAGIC  'k'  
#define MY_IOC_SET    _IOW(MY_IOC_MAGIC, 1, int)  
#define MY_IOC_GET    _IOR(MY_IOC_MAGIC, 2, int)  
  
// 驱动中实现  
static long mydev_ioctl(struct file *filp, unsigned int cmd, unsigned long arg)  
{  
    int val;  
  
    switch (cmd) {  
    case MY_IOC_SET:  
        if (copy_from_user(&val, (int __user *)arg, sizeof(int)))  
            return -EFAULT;  
        printk(KERN_INFO "ioctl SET: %d\n", val);  
        break;  
  
    case MY_IOC_GET:  
        val = 100;  // 返回给用户的值  
        if (copy_to_user((int __user *)arg, &val, sizeof(int)))  
            return -EFAULT;  
        break;  
  
    default:  
        return -EINVAL;  
    }  
    return 0;  
}
```
---
