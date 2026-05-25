涉及知识点：设备树、GPIO子系统、字符设备驱动、Platform设备驱动

设备树：设备树语法、设备树编译、设备树加载
GPIO子系统：获取GPIO、设置GPIO方向、设置GPIO输出
字符设备驱动：字符设备驱动的注册流程、私有数据
Platform设备驱动：匹配方式、probe/release




## DHT11数据采集流程

```
起始信号：主机拉低18ms再拉高20-30us
从机响应（切换为输入）:从机拉低70-100us
开始传输：从机拉高70-100us,等待高电平结束开始接收
接收数据：由高电平时长决定是0还是1，26-28us为0、70us为1，在40us处采样（接收40个bit、5字节）
校验：检查第五个字节是否为前四个字节之和
```


## 设备树

```dts
/ {
    dht11@0 {
        compatible    = "dht11";                           //匹配驱动
        gpios         = <&gpio1 RK_PA0 GPIO_ACTIVE_HIGH>;
        pinctrl-names = "default";
        pinctrl-0     = <&dht11_pins>;
        status        = "okay";
    };
};

&pinctrl {
    dht11 {
        dht11_pins: dht11-pins {
            rockchip,pins = <1 RK_PA0 RK_FUNC_GPIO &pcfg_pull_none>;
        };
    };
};
```

## 驱动程序
```c
#include <linux/module.h>
#include <linux/init.h>                
#include <linux/platform_device.h>
#include <linux/gpio/consumer.h>
#include <linux/cdev.h>
#include <linux/of.h>
#include <linux/mutex.h>
#include <linux/delay.h>
#include <linux/fs.h>
#include <linux/device.h>
#include <linux/uaccess.h> //提供用户拷贝相关
#include <linux/jiffies.h> //定时相关

#define DRIVER_NAME     "dht11" //设备名
#define DHT11_BUF_SIZE 32 
#define DHT11_MIN_INTERVAL_MS 2000

static dev_t        dht11_devno; //设备号
static struct class *dht11_class; //类

//私有数据
struct dht11_dev{
    struct cdev cdev; //cdev结构体描述一个字符设备
    struct device *device;   //device结构体，用来描述一个设备节点
    struct gpio_desc *gpiod; //引脚描述符
    struct mutex lock; //互斥锁，防并发

    /*缓存上次有效数据*/
    int temperature;  // 单位：℃ × 10，如 253
    int humidity;   // 单位：% × 10 
    unsigned long last_read; //jiffies，上次成功读取时刻
    bool data_valid;
};

static int dht11_read_raw(struct dht11_dev *priv, u8 data[5])
{
    struct gpio_desc *gpio = priv->gpiod;
    int i;
    int bit;
    int byte_idx;
    unsigned long timeout;
    u8 checksum;

    memset(data,0,5); //清空data数据

    //主机起始信号，拉低至少18ms 再拉高20-30us
    gpiod_direction_output(gpio, 0);   /* 输出低 */
    mdelay(20);                         /* 20ms   */
    gpiod_set_value(gpio, 1);
    udelay(30);   

    //切换为输入，等待响应(DHT11接收到主机的开始信号后，发送（70~100）us低电平响应信号)
    gpiod_direction_input(gpio);
    timeout = jiffies + msecs_to_jiffies(1);
    while(gpiod_get_value(gpio) == 1){
        if(time_after(jiffies,timeout))
            return -ETIMEDOUT;
        cpu_relax();
    }

    //然后然后 DHT11 拉高总线 （70~100）us
    timeout = jiffies + msecs_to_jiffies(1);
    while(gpiod_get_value(gpio) == 0){
        if(time_after(jiffies,timeout))
            return -ETIMEDOUT;
        cpu_relax();
    }
    /* 等待高电平结束，准备接收数据 */
    timeout = jiffies + msecs_to_jiffies(1);
    while (gpiod_get_value(gpio) == 1) {
        if (time_after(jiffies, timeout))
            return -ETIMEDOUT;
        cpu_relax();
    }

    for(i = 0; i < 40; i++){
        byte_idx = i/8;
         timeout = jiffies + msecs_to_jiffies(1);
        while (gpiod_get_value(gpio) == 0) {
            if (time_after(jiffies, timeout))
                return -ETIMEDOUT;
            cpu_relax();
        }
         /*
         * 高电平时长决定 bit 值：
         *   ~26-28us → bit = 0
         *   ~70us    → bit = 1
         * 在 40us 处采样：若此时仍为高则是 1，否则是 0。
         */
        udelay(40);
        bit = gpiod_get_value(gpio);
        data[byte_idx] = (data[byte_idx] << 1) | (bit ? 1 : 0);

        /* 等待高电平结束 */
        timeout = jiffies + msecs_to_jiffies(1);
        while (gpiod_get_value(gpio) == 1) {
            if (time_after(jiffies, timeout))
                return -ETIMEDOUT;
            cpu_relax();
        }
    }

    checksum = data[0] + data[1] + data[2] +data[3];
    if(checksum  != data[4]){
        printk("checksum error: %02x != %02x\n", checksum, data[4]);
        return -EIO;
    }

    return 0;
}


//数据解析
static void dht11_parse(const u8 data[5], int *temp, int *humi){
    *humi = data[0]*10 + data[1];
    *temp = data[2]*10 + data[3];
}


static int dht11_open(struct inode *inode, struct file *filp)
{
    struct dht11_dev *priv =
        container_of(inode->i_cdev, struct dht11_dev, cdev);
    filp->private_data = priv;
    return 0;
}

static int dht11_release(struct inode *inode, struct file *filp)
{
    return 0;
}

static ssize_t dht11_read(struct file *filp, char __user *buf,
                           size_t count, loff_t *ppos)
{
    struct dht11_dev *priv = filp->private_data;
    char kbuf[DHT11_BUF_SIZE];
    u8 raw[5];

    int ret;
    int len;
    int temp; //温度数据
    int humi; //湿度数据
    int retries; //重试次数
    if(*ppos > 0)  //每次 read 只读一次
    {
        return 0;
    }

    if (mutex_lock_interruptible(&priv->lock))// 加锁失败说明被信号中断（比如 Ctrl+C）
        return -ERESTARTSYS;

    //判断是否需要重新采集，1：数据无效，2：达到采集时间
    if(!priv->data_valid || time_after(jiffies,priv->last_read + msecs_to_jiffies(DHT11_MIN_INTERVAL_MS))){
        ret = -EIO;
        for(retries = 0;retries < 3;retries++){
            ret = dht11_read_raw(priv,raw);
            if(ret == 0)
                break;
            msleep(100); //重试前短暂等待
        }
        if(ret){ //读取失败
            mutex_unlock(&priv->lock);
            return ret;            
        }
        dht11_parse(raw,&temp,&humi);
        priv->temperature = temp;
        priv->humidity = humi;
        priv->last_read = jiffies;
        priv->data_valid = true;
    }

    len = snprintf(kbuf, sizeof(kbuf), "temp=%d.%d humi=%d.%d\n",
                   priv->temperature / 10, priv->temperature % 10,
                   priv->humidity    / 10, priv->humidity    % 10);
    mutex_unlock(&priv->lock);
    
    if (count < len)  //如果用户buf小于kbuf长度，返回失败
        return -EINVAL;

    if (copy_to_user(buf, kbuf, len)) //把数据拷贝到用户空间
        return -EFAULT;

    *ppos += len;
    return len;
}

//文件操作体
static const struct file_operations dht11_fops = {
    .owner   = THIS_MODULE,
    .open    = dht11_open,
    .release = dht11_release,
    .read    = dht11_read,
};

static int dht11_probe(struct platform_device *pdev){
    
    struct dht11_dev *priv;
    int ret;

    priv = devm_kzalloc(&pdev->dev, sizeof(*priv), GFP_KERNEL);
    if (!priv)
        goto memerr;

    //获取GPIO描述符
    priv->gpiod = devm_gpiod_get(&pdev->dev, NULL, GPIOD_IN);
    if (IS_ERR(priv->gpiod)) {
        dev_err(&pdev->dev, "failed to get gpio: %ld\n",PTR_ERR(priv->gpiod));
        goto gpioerr;
    }

    mutex_init(&priv->lock);
    platform_set_drvdata(pdev, priv); //把私有数据指针挂到设备结构体上
 
    //注册字符设备
    cdev_init(&priv->cdev,&dht11_fops);
    priv->cdev.owner = THIS_MODULE;

    //添加字符设备
    ret = cdev_add(&priv->cdev,dht11_devno,1);
    if(ret){
        dev_err(&pdev->dev, "failed to add cdev: %d\n",ret);
        goto cdev_err;
    }

    //创建设备节点
    priv->device = device_create(dht11_class, &pdev->dev,
                                  dht11_devno, NULL, DRIVER_NAME);
    if (IS_ERR(priv->device)) {
        cdev_del(&priv->cdev);
        return PTR_ERR(priv->device);
    }   

    printk("DHT11 driver probed, /dev/%s ready\n",DRIVER_NAME);

    return 0;
cdev_err:
    return ret;

gpioerr:
    return PTR_ERR(priv->gpiod);

memerr:
    return -ENOMEM;
}


static int dht11_remove(struct platform_device *pdev){

    struct dht11_dev *priv = platform_get_drvdata(pdev);

    //删除设备节点
    device_destroy(dht11_class, dht11_devno);
    //删除字符设备  
    cdev_del(&priv->cdev);

    printk("DHT11 driver removed\n");

    return 0;
}


static const struct of_device_id of_match_table_id[] = {
    {.compatible = "dht11"},
    {}
};

MODULE_DEVICE_TABLE(of, of_match_table_id);

static struct platform_driver dht11_driver = {
    .probe  = dht11_probe,
    .remove = dht11_remove,
    .driver = {
        .name           = DRIVER_NAME,
        .of_match_table = of_match_table_id ,
    },
};

static int __init dht11_init(void){           //驱动加载函数

    int ret;
    ret = alloc_chrdev_region(&dht11_devno, 0, 1, DRIVER_NAME);
    if (ret) {
        printk("alloc_chrdev_region_error\n");
        goto allocerr;
    }
    dht11_class = class_create(THIS_MODULE, DRIVER_NAME);
    if (IS_ERR(dht11_class)) {
        printk("class_create_error\n");
        goto classerr;
    }
    ret = platform_driver_register(&dht11_driver);
    if (ret) {
            printk("platform_driver_init_error\n");
            goto deviceerr;
        }
    printk("dht11 module loaded \n");
    return 0;

deviceerr:
    class_destroy(dht11_class);

classerr: 
    unregister_chrdev_region(dht11_devno, 1);

allocerr:
    return ret;
}

static void __exit dht11_exit(void){          //驱动卸载函数
    platform_driver_unregister(&dht11_driver);
    class_destroy(dht11_class);
    unregister_chrdev_region(dht11_devno, 1);
    printk("dht11 module exit\n");
}

module_init(dht11_init);           //声明驱动加载函数
module_exit(dht11_exit);           //声明驱动卸载函数


MODULE_LICENSE("GPL v2");                  //许可证声明
MODULE_AUTHOR("CBB");                   
MODULE_VERSION("V1.0");                 //作者和版本信息
```


## 测试程序
```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <fcntl.h>
#include <unistd.h>

#define DHT11_DEVICE "/dev/dht11"
#define BUF_SIZE     32

int main(int argc, char *argv[])
{
    int fd;
    int ret;
    char buf[BUF_SIZE];
    char *device = DHT11_DEVICE;
    int interval = 3;

    if (argc >= 2)
        device = argv[1];
    if (argc >= 3)
        interval = atoi(argv[2]);

    printf("=============================\n");
    printf("DHT11 Test Program\n");
    printf("device  : %s\n", device);
    printf("interval: %d s\n", interval);
    printf("=============================\n\n");

    while (1) {
        fd = open(device, O_RDONLY);
        if (fd < 0) {
            perror("open device failed");
            return -1;
        }

        memset(buf, 0, sizeof(buf));

        ret = read(fd, buf, sizeof(buf) - 1);
        if (ret < 0) {
            perror("read failed");
            printf("read error, retrying...\n");
        } else if (ret == 0) {
            printf("no data\n");
        } else {
            buf[ret] = '\0';
            if (buf[ret - 1] == '\n')
                buf[ret - 1] = '\0';
            printf("[DHT11] %s\n", buf);
        }

        close(fd);
        sleep(interval);
    }

    return 0;
}
```