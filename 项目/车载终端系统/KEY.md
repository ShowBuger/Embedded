涉及知识点：设备树、GPIO子系统、输入子系统、Platform设备驱动、中断

设备树：设备树语法、设备树编译、设备树加载
GPIO子系统：获取GPIO、设置GPIO方向、设置GPIO输出
输入子系统
Platform设备驱动：匹配方式、probe/release

## 设备树
```
/ {
    user_key: user-key {
        compatible = "user-key";
        key-gpio = <&gpio1 RK_PB0 GPIO_ACTIVE_LOW>;
        pinctrl-names = "default";
        pinctrl-0 = <&key_pin>;
        status = "okay";
    };
};

/* GPIO4_C4 引脚配置 */
&pinctrl {
    key {
        key_pin: key-pin {
            rockchip,pins = <1 RK_PB0 RK_FUNC_GPIO &pcfg_pull_up>;
        };
    };
};
```

## 驱动程序


```
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>
#include <linux/gpio.h>
#include <linux/interrupt.h>
#include <linux/input.h>
#include <linux/workqueue.h>
#include <linux/platform_device.h>
#include <linux/of_gpio.h>

#define DRIVER_NAME "user-key"
#define DEBOUNCE_MS 20
//私有数据
struct key_dev{
    int gpio;  /* GPIO 编号*/
    int irq;   /*中断号*/
    struct input_dev *input;  /*input 设备*/
    struct delayed_work dwork;  /*延迟工作队列*/
};

static struct key_dev keydev;


/*延迟工作队列处理函数*/
static void key_work_func(struct work_struct *work)
{

    int val;
    
    struct key_dev *dev = container_of(work,struct key_dev,dwork.work);

    val = gpio_get_value(dev->gpio);

    if(val == 0){
        input_report_key(dev->input,KEY_ENTER,1);
        input_sync(dev->input);
        printk("key pressed\n");
    }else{
        input_report_key(dev->input,KEY_ENTER,0);
        input_sync(dev->input);
        printk("key released\n");        
    }
}

/*中断处理函数*/
static irqreturn_t key_irq_handler(int irq, void *dev_id){
    struct key_dev *dev = (struct key_dev *)dev_id;

    cancel_delayed_work(&dev->dwork);

    schedule_delayed_work(&dev->dwork,msecs_to_jiffies(DEBOUNCE_MS));

    return IRQ_HANDLED;

}



static int key_probe(struct platform_device *pdev){
    
    int ret;
    struct device_node *np = pdev->dev.of_node;

    keydev.gpio = of_get_named_gpio(np,"key-gpio",0);
    if(!gpio_is_valid(keydev.gpio)){
        printk("invalid\n");
        return -EINVAL;
    }

    //申请gpio,配置为输入
    ret = devm_gpio_request_one(&pdev->dev,keydev.gpio,GPIOF_IN,DRIVER_NAME);

    if(ret){
        printk("gpio request failed\n");
        return ret;
    }

    //获取中断号

    keydev.irq = gpio_to_irq(keydev.gpio);
    if(keydev.irq < 0){
        printk("gpio to irq failed\n");
        return keydev.irq;
    }

    //初始化延迟工作队列
    INIT_DELAYED_WORK(&keydev.dwork,key_work_func);
    //注册中断，上下降沿都触发

    ret = devm_request_irq(&pdev->dev,keydev.irq,key_irq_handler,IRQF_TRIGGER_FALLING | IRQF_TRIGGER_RISING,DRIVER_NAME,&keydev);
    if(ret){
        printk("request irq failed\n");
        return ret;
    }

    //分配input设备
    keydev.input = devm_input_allocate_device(&pdev->dev);
    if(!keydev.input){
        printk("alloc input dev failed\n");
        return -ENOMEM;
    }
    keydev.input->name = "user-key";
    set_bit(EV_KEY, keydev.input->evbit);
    set_bit(KEY_ENTER, keydev.input->keybit);

    ret = input_register_device(keydev.input);
    if (ret) {
        printk("register input dev failed\n");
        return ret;
    }
    printk("key driver probe ok!\n");
    return 0;
}


static int key_remove(struct platform_device *pdev){

    cancel_delayed_work_sync(&keydev.dwork);
    input_unregister_device(keydev.input);
    return 0;
}


static const struct of_device_id of_match_table_id[] = {
    {.compatible = "user-key"},
    {}
};

MODULE_DEVICE_TABLE(of, of_match_table_id);

static struct platform_driver key_driver = {
    .probe  = key_probe,
    .remove = key_remove,
    .driver = {
        .name           = DRIVER_NAME,
        .of_match_table = of_match_table_id ,
    },
};

static int __init key_driver_init(void)
{
    return platform_driver_register(&key_driver);
}

static void __exit key_driver_exit(void)
{
    platform_driver_unregister(&key_driver);
}

module_init(key_driver_init);
module_exit(key_driver_exit);


MODULE_LICENSE("GPL v2");                  //许可证声明
MODULE_AUTHOR("CBB");                   
MODULE_VERSION("V1.0");                 //作者和版本信息
```


## 测试程序
