## FreeRTOS IPC 机制

```
同步类：
  信号量 Semaphore   -> 任务同步、资源计数
  互斥量 Mutex       -> 临界区保护
  事件组 Event Group -> 多事件组合等待
  任务通知 Task Notification ->  

通信类：
  队列 Queue          → 传递数据（最常用）
  流缓冲 StreamBuffer → 字节流传输
  消息缓冲 MessageBuffer → 带长度的消息
```

---

### 队列 Queue

**本质：** 固定大小的环形缓冲区，FIFO，线程安全。

```c
/* 创建：能存 10 个 int 的队列 */
QueueHandle_t xQueue = xQueueCreate(10, sizeof(int));

/* 发送（生产者任务） */
int data = 100;
xQueueSend(xQueue, &data, portMAX_DELAY);  // 满了就阻塞等待
xQueueSendToFront(xQueue, &data, 0);       // 插队到队首，不等待
xQueueSendFromISR(xQueue, &data, &xHigherPriorityTaskWoken); // 中断里用

/* 接收（消费者任务） */
int recv;
xQueueReceive(xQueue, &recv, portMAX_DELAY);  // 空了就阻塞等待
xQueuePeek(xQueue, &recv, 0);                 // 只看不取

/* 其他 */
uxQueueMessagesWaiting(xQueue);  // 当前有几个数据
xQueueReset(xQueue);             // 清空队列
```

**适用场景：**

```
传感器任务 → [队列] → 处理任务
中断        → [队列] → 任务（中断延迟处理标准做法）
```

---

### 信号量 Semaphore

**二值信号量**

只有 0 和 1，用于**任务同步**：

```c
SemaphoreHandle_t xSem = xSemaphoreCreateBinary();

/* 中断里释放（给信号） */
void EXTI_IRQHandler(void) {
    BaseType_t xWoken;
    xSemaphoreGiveFromISR(xSem, &xWoken);
    portYIELD_FROM_ISR(xWoken);  // 如果有更高优先级任务被唤醒，立刻切换
}

/* 任务里等待（同步点） */
void vTask(void *p) {
    while (1) {
        xSemaphoreTake(xSem, portMAX_DELAY);  // 阻塞等中断
        // 中断发生后才执行到这里
        process_data();
    }
}
```

**计数信号量（Counting）**

有最大值，用于**资源计数**：

```c
/* 创建：最大值5，初始值0 */
SemaphoreHandle_t xSem = xSemaphoreCreateCounting(5, 0);

/* 生产资源 */
xSemaphoreGive(xSem);   // 计数+1

/* 消耗资源 */
xSemaphoreTake(xSem, portMAX_DELAY);  // 计数-1，为0则阻塞
```

**适用场景：**

```
停车场：车位数量 = 计数信号量初始值
有车进  → Take（车位-1）
有车出  → Give（车位+1）
车位满  → Take 阻塞等待
```

---

### 互斥量 Mutex

**专门用于保护临界区**，和二值信号量的关键区别：

```
二值信号量：任何任务都能 Give
互斥量：    只有 Take 的那个任务才能 Give
           + 有优先级继承机制
```

```c
MutexHandle_t xMutex = xSemaphoreCreateMutex();

void vTask(void *p) {
    while (1) {
        xSemaphoreTake(xMutex, portMAX_DELAY);  // 加锁

        /* 临界区：操作共享资源 */
        shared_data++;

        xSemaphoreGive(xMutex);  // 解锁
    }
}
```

#### 优先级继承（Priority Inheritance）

```
问题（优先级反转）：
  低优先级任务 L 持有锁
  高优先级任务 H 等锁
  中优先级任务 M 抢占 L
  → H 被 M 间接阻塞，优先级反转

互斥量的解决方案：
  L 持有锁时，临时继承 H 的优先级
  → L 能抢占 M，尽快释放锁
  → H 等待时间缩短
```

#### 递归互斥量

同一任务可以多次加锁：

```c
MutexHandle_t xMutex = xSemaphoreCreateRecursiveMutex();

// 同一任务可以连续 Take
xSemaphoreTakeRecursive(xMutex, portMAX_DELAY);
xSemaphoreTakeRecursive(xMutex, portMAX_DELAY);  // 不会死锁
// 对应要 Give 同样次数
xSemaphoreGiveRecursive(xMutex);
xSemaphoreGiveRecursive(xMutex);
```

---

### 事件组 Event Group

**等待多个事件的组合**，每个 bit 代表一个事件：

```c
EventGroupHandle_t xEG = xEventGroupCreate();

#define BIT_SENSOR  (1 << 0)   // bit0
#define BIT_NETWORK (1 << 1)   // bit1
#define BIT_BUTTON  (1 << 2)   // bit2

/* 各任务设置对应 bit */
xEventGroupSetBits(xEG, BIT_SENSOR);   // 传感器就绪
xEventGroupSetBits(xEG, BIT_NETWORK);  // 网络就绪

/* 等待多个条件同时满足 */
xEventGroupWaitBits(
    xEG,
    BIT_SENSOR | BIT_NETWORK,  // 等这两个
    pdTRUE,                     // 满足后自动清除
    pdTRUE,                     // AND：两个都要满足
    portMAX_DELAY
);
// 到这里说明 sensor 和 network 都就绪了

/* 等待任意一个满足（OR） */
xEventGroupWaitBits(xEG,
    BIT_SENSOR | BIT_BUTTON,
    pdTRUE, pdFALSE,            // pdFALSE = OR
    portMAX_DELAY);
```

**适用场景：**

```
开机初始化：等待 WiFi初始化完成 AND 传感器校准完成 AND 显示初始化完成
才进入主界面
```

---
### 任务通知 Task Notification

每个任务天生自带一个 **32bit 通知值** 和一个**通知状态**，不需要额外创建对象。

```
其他 IPC：
  发送方 → [内核对象：队列/信号量/...] → 接收方
  需要额外创建，有内存开销

任务通知：
  发送方 → 直接 → 目标任务（内置的通知值）
  无需创建，更快更省内存
```

```c
/* 发送通知给某个任务 */
xTaskNotify(xTaskHandle, value, eAction);
xTaskNotifyFromISR(xTaskHandle, value, eAction, &xWoken); // 中断版本

/* 目标任务等待通知 */
uint32_t ulValue;
xTaskNotifyWait(0, 0xFFFFFFFF, &ulValue, portMAX_DELAY);

/* 简化版：相当于二值信号量 */
xTaskNotifyGive(xTaskHandle);       // 发
ulTaskNotifyTake(pdTRUE, portMAX_DELAY); // 收
```

---

#### eAction 四种模式

```c
eNoAction          // 只通知，不改变通知值
eSetBits           // 通知值 |= value（类似事件组）
eIncrement         // 通知值++（类似计数信号量）
eSetValueWithOverwrite    // 直接覆盖通知值
eSetValueWithoutOverwrite // 只在没有待处理通知时才写入
```



### 流缓冲 StreamBuffer

**传字节流**，适合 UART 这类场景：

```c
/* 创建：100字节缓冲，触发阈值1字节 */
StreamBufferHandle_t xSB = xStreamBufferCreate(100, 1);

/* 发送（可以在中断里） */
uint8_t data[] = "hello";
xStreamBufferSend(xSB, data, sizeof(data), 0);

/* 接收 */
uint8_t buf[20];
size_t n = xStreamBufferReceive(xSB, buf, sizeof(buf), portMAX_DELAY);
```

---

### 消息缓冲 MessageBuffer

和 StreamBuffer 类似，但**保留消息边界**：

```c
MessageBufferHandle_t xMB = xMessageBufferCreate(200);

/* 发送一条消息 */
char msg[] = "sensor_data";
xMessageBufferSend(xMB, msg, strlen(msg), portMAX_DELAY);

/* 接收一条完整消息（不会粘包） */
char buf[50];
xMessageBufferReceive(xMB, buf, sizeof(buf), portMAX_DELAY);
```

---

## 八、中断里使用的注意事项

```c
/* 中断里必须用 FromISR 版本 */
xSemaphoreGiveFromISR(xSem, &xHigherPriorityTaskWoken);
xQueueSendFromISR(xQueue, &data, &xHigherPriorityTaskWoken);
xEventGroupSetBitsFromISR(xEG, BIT_SENSOR, &xHigherPriorityTaskWoken);

/* 最后必须加这句，让调度器决定是否切换任务 */
portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
```

不用 FromISR 版本在中断里调用会直接崩溃，这是最常见的错误。