
---
## Freertos移植流程
### 下载源码

[FreeRTOS Real Time Kernel (RTOS) - Browse /FreeRTOS at SourceForge.net](https://sourceforge.net/projects/freertos/files/FreeRTOS/)

### 解压
![[file-20260226153619197 1.png]]


包含上述文件，其中include是头文件
![[file-20260226153619197.png]]
portable文件夹中包含了各种编译软件所需要的文件和内存管理文件(根据所使用的编译工具选择)

### 准备操作（以Keil为例）

将portable中不需要的文件删除

![[file-20260226153619196.png]]
从keil_demo中拷贝FreeRTOSConfig到include文件夹

![[file-20260226153619196 1.png]]

将所需要的文件放入一个文件夹中并置于工程目录下

![[file-20260226153619193 1.png]]
### Keil中操作

创建两个新的文件夹并添加源文件

![[file-20260226153619195 1.png]]


![[file-20260226153619193.png]]
![[file-20260226153619195.png]]
其中port.c要选择mcu对应内核的版本

添加头文件路径

![[file-20260226153619192.png]]

选择了正确的移植文件后，编译程序不会报错

![[file-20260226153619173.png]]

### 移植函数

在FreeRTOSConfig.h中添加

```c
#define xPortPendSVHandler PendSV_Handler      //任务切换
#define vPortSVCHandler SVC_Handler            //启动第一个任务
#define xPortSysTickHandler SysTick_Handler    //系统节拍时钟
```

将freertos的中断处理函数映射到STM32标准中断处理函数名

之后将对应的函数在stm32f10x_it.c中注释掉，由于freertos对这些函数进行了定义，不注释掉原有定义会出现重复定义的情况

### 创建任务

```c
//主函数
int main(void)
{ 
  systemInit(); //Hardware initialization //硬件初始化
	
	//Create the start task //创建开始任务
	xTaskCreate((TaskFunction_t )start_task, 
	               (const char*)"start_task",            
	               (uint16_t)START_STK_SIZE,
                   (void*)NULL(UBaseType_t)START_TASK_PRIO,
                   (TaskHandle_t*)&StartTask_Handler));    			
	vTaskStartScheduler();  //Enables task scheduling //开启任务调度						
}

```









