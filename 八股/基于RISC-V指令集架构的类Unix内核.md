## 项目描述
	基于RISC-V指令集架构的xv6教学操作系统，对其系统调用、虚拟内存、中断机制、进程管理、文件系统等核心模块进行深度扩展与优化，独立完成从内核态到用户态的全链路功能开发与性能调优。
## 项目内容

系统调用与页表机制重构： 新增多个系统调用接口，建立内核页表与用户页表共享的统一映射方案，消除用户空间与内核空间数据传递时的多次拷贝，简化copyin/copyout流程。

内存页面懒分配与写时复制（COW）： 利用缺页故障（Page Fault）机制实现sbrk的懒分配策略，页面仅在首次访问时实际分配物理帧；fork时采用写时复制，通过PTE标志位追踪页面引用状态，父子进程共享物理页直至写操作触发拷贝，显著降低fork的内存开销与延迟。

中断处理与用户态协程： 理解xv6的trap处理全流程（uservec → usertrap → usertrapret → userret），基于RISC-V中断机制实现alarm系统调用，支持用户态周期性定时回调；以此为基础在用户态实现协程原型，掌握上下文切换中寄存器保存与恢复的完整流程。

内核锁优化与并发改进： 重新设计内存空闲页链表与磁盘块缓存区（Buffer Cache）的数据结构，将单一全局锁拆分为细粒度的哈希桶锁，降低多核场景下的锁争用，提升并发吞吐。

文件系统扩展： 修改inode的块索引结构，引入二级间接块索引，将单文件大小上限从268KB扩展至65803KB；实现符号链接（Symbolic Link）系统调用，支持跨目录的文件软链接；实现mmap内存映射文件接口，将文件映射到用户虚拟地址空间，通过懒加载与缺页处理减少磁盘I/O次数。
### 创建系统调用接口
#### 创建系统调用接口的流程
#### trace系统调用

按照系统调用的流程，用户从用户态调用系统调用，所以用户态要存在这个函数
* 创建函数调用
```c
// user/user.h
// system calls
int fork(void);
int exit(int) __attribute__((noreturn));
int wait(int*);

......
    
int sleep(int);
int uptime(void);
int trace(int);         // 用户态程序可以找到trace系统调用的跳板入口函数
```

* 声明函数调用
```c
#include "kernel/param.h"
#include "kernel/types.h"
#include "kernel/stat.h"
#include "user/user.h"

int
main(int argc, char *argv[])
{
  int i;
  char *nargv[MAXARG];

  if(argc < 3 || (argv[1][0] < '0' || argv[1][0] > '9')){
    fprintf(2, "Usage: %s mask command\n", argv[0]);
    exit(1);
  }

  if (trace(atoi(argv[1])) < 0) {   //开启跟踪，失败会返回
    fprintf(2, "%s: trace failed\n", argv[0]);
    exit(1);
  }
  
  for(i = 2; i < argc && i < MAXARG; i++){
    nargv[i-2] = argv[i];
  }
  exec(nargv[0], nargv);  //执行后面的程序，此时已经开启跟踪
  exit(0);
}
```

* 修改Makefile

要从用户态到内核态，要触发trap，需要修改user/usys.pl 生成跳板代码
```
# user/usys.pl
entry("sbrk");
entry("sleep");
entry("uptime");
entry("trace"); #为trace添加系统调用接口
```
Perl 脚本会自动生成汇编：
```
trace:
    li a7, SYS_trace
    ecall
    ret
```
把系统调用号放入a7寄存器，通过ecall触发trap进入内核

接下来要修改内核态的代码
* 添加系统调用号
```c
// kernel/syscall.h
// System call numbers
#define SYS_fork    1
#define SYS_exit    2
#define SYS_wait    3

......
    
#define SYS_mkdir  20
#define SYS_close  21
#define SYS_trace  22       // trace系统调用号
```
* 声明处理函数，关联系统调用号和处理函数
```c
// kernel/syscall.c
extern uint64 sys_chdir(void);
extern uint64 sys_close(void);
extern uint64 sys_dup(void);
extern uint64 sys_exec(void);
extern uint64 sys_exit(void);
extern uint64 sys_fork(void);
extern uint64 sys_fstat(void);
extern uint64 sys_getpid(void);
extern uint64 sys_kill(void);
extern uint64 sys_link(void);
extern uint64 sys_mkdir(void);
extern uint64 sys_mknod(void);
extern uint64 sys_open(void);
extern uint64 sys_pipe(void);
extern uint64 sys_read(void);
extern uint64 sys_sbrk(void);
extern uint64 sys_sleep(void);
extern uint64 sys_unlink(void);
extern uint64 sys_wait(void);
extern uint64 sys_write(void);
extern uint64 sys_uptime(void);
extern uint64 sys_trace(void);      // 全局声明trace系统调用处理函数

static uint64 (*syscalls[])(void) = {
[SYS_fork]    sys_fork,
[SYS_exit]    sys_exit,
[SYS_wait]    sys_wait,
[SYS_pipe]    sys_pipe,
[SYS_read]    sys_read,
[SYS_kill]    sys_kill,
[SYS_exec]    sys_exec,
[SYS_fstat]   sys_fstat,
[SYS_chdir]   sys_chdir,
[SYS_dup]     sys_dup,
[SYS_getpid]  sys_getpid,
[SYS_sbrk]    sys_sbrk,
[SYS_sleep]   sys_sleep,
[SYS_uptime]  sys_uptime,
[SYS_open]    sys_open,
[SYS_write]   sys_write,
[SYS_mknod]   sys_mknod,
[SYS_unlink]  sys_unlink,
[SYS_link]    sys_link,
[SYS_mkdir]   sys_mkdir,
[SYS_close]   sys_close,
[SYS_trace]   sys_trace,        // 系统调用号与处理函数关联
};
```

* 实现处理函数
由于要跟踪的掩码是只局限于当前进程的全局变量，所以可以定义在进程的结构体中。
```c
// kernel/proc.h
// Per-process state
struct proc {
  struct spinlock lock;

  ......

  // these are private to the process, so p->lock need not be held.
  uint64 kstack;               // Virtual address of kernel stack
  uint64 sz;                   // Size of process memory (bytes)
  pagetable_t pagetable;       // User page table
  struct trapframe *trapframe; // data page for trampoline.S
  struct context context;      // swtch() here to run process
  struct file *ofile[NOFILE];  // Open files
  struct inode *cwd;           // Current directory
  char name[16];               // Process name (debugging)
  uint64 kama_syscall_trace;   // 存储进程的系统调用跟踪掩码,用于记录哪些系统调用需要被跟踪
};
```
由于修改了proc，用到proc的地方需要进行修改
**初始化**
```c
// kernel/proc.c
static struct proc*
allocproc(void)
{
  ......

  // Set up new context to start executing at forkret,
  // which returns to user space.
  memset(&p->context, 0, sizeof(p->context));
  p->context.ra = (uint64)forkret;
  p->context.sp = p->kstack + PGSIZE;

  p->kama_syscall_trace = 0;         //创建新进程的时候，kama_syscall_trace 设置为默认值0

  return p;
}
```
**子进程继承这个属性**
```c
int
fork(void)
{
  ......

  // increment reference counts on open file descriptors.
  for(i = 0; i < NOFILE; i++)
    if(p->ofile[i])
      np->ofile[i] = filedup(p->ofile[i]);
  np->cwd = idup(p->cwd);

  safestrcpy(np->name, p->name, sizeof(p->name));

  pid = np->pid;

  np->state = RUNNABLE;

  release(&np->lock);

  np->kama_syscall_trace = p->kama_syscall_trace;      //子进程继承父进程的syscall_trace

  return pid;
}
```
**实现函数接收这个掩码值**
```c
// kernel/sysproc.c
// 当前进程的系统调用跟踪掩码
uint64
sys_trace(void)
{
    int mask;

    if(argint(0, &mask) < 0)                // 获取用户程序传入的数据
        return -1;

    myproc()->kama_syscall_trace = mask;    // 设置调用进程的kama_syscall_trace掩码mask
    return 0;
}
```
**在系统调用的处理中根据掩码值打印信息**
```c
// kernel/syscall.c
void
syscall(void)
{
  int num;
  struct proc *p = myproc();

  // 获取系统调用号
  num = p->trapframe->a7;
  // 如果系统调用编号有效（大于 0 且小于 syscalls 数组的长度，并且对应的处理函数存在）
  if(num > 0 && num < NELEM(syscalls) && syscalls[num]) {
      // 调用对应的处理函数，并将返回值存储在 a0 寄存器中
      p->trapframe->a0 = syscalls[num]();                           

      // 如果当前进程启用了trace跟踪，则按照题设要求打印信息
      if ((p->kama_syscall_trace >> num) & 1) {				
          printf("%d: syscall %s -> %d\n",p->pid, kama_syscall_names[num], p->trapframe->a0); 
      }
  }
  else {
    printf("%d %s: unknown sys call %d\n",
            p->pid, p->name, num);
    p->trapframe->a0 = -1;
  }
}
```
**定义一下函数调用的名字，方便打印**
```c
// kernel/syscall.c
// 定义系统调用名称的字符串数组

const char* kama_syscall_names[] = {
[SYS_fork]    "fork",
[SYS_exit]    "exit",
[SYS_wait]    "wait",
[SYS_pipe]    "pipe",
[SYS_read]    "read",
[SYS_kill]    "kill",
[SYS_exec]    "exec",
[SYS_fstat]   "fstat",
[SYS_chdir]   "chdir",
[SYS_dup]     "dup",
[SYS_getpid]  "getpid",
[SYS_sbrk]    "sbrk",
[SYS_sleep]   "sleep",
[SYS_uptime]  "uptime",
[SYS_open]    "open",
[SYS_write]   "write",
[SYS_mknod]   "mknod",
[SYS_unlink]  "unlink",
[SYS_link]    "link",
[SYS_mkdir]   "mkdir",
[SYS_close]   "close",
[SYS_trace]   "trace",
};
```

##### 总结

创建系统调用的核心流程可以概括为**用户态 → 内核态 → 数据处理 → 返回用户态**四个阶段：

| 阶段 | 文件 | 关键操作 |
|------|------|--------|
| **用户态声明** | `user/user.h` | 声明系统调用函数原型 |
| **跳板生成** | `user/usys.pl` + Makefile | 生成汇编跳板代码，将系统调用号放入 a7 寄存器，执行 ecall 触发陷阱 |
| **内核态映射** | `kernel/syscall.h` | 定义系统调用号（如 `#define SYS_trace 22`） |
| **处理函数绑定** | `kernel/syscall.c` | 声明处理函数并在 `syscalls[]` 数组中关联号码与实现函数 |
| **功能实现** | `kernel/sysproc.c` / 其他 | 实现具体的 `sys_trace()` 等处理函数，通过 `argint/argstr` 等获取用户参数 |
| **进程状态管理** | `kernel/proc.h` + `proc.c` | 在 `struct proc` 中添加相关字段（如 `kama_syscall_trace`），初始化和继承该属性 |
| **日志输出** | `kernel/syscall.c` | 在系统调用处理函数中根据条件打印跟踪信息 |

**关键流程**：用户态调用函数 → `ecall` 触发陷阱进入内核 → 从 a7 寄存器获取系统调用号 → 查表调用相应处理函数 → 处理函数获取参数并执行逻辑 → 返回值存入 a0 寄存器 → 返回用户态。

#### sysinfo系统调用
* 用户态声明，跳板函数、修改Makefile

```c
/user/user.h
struct sysinfo;

int sysinfo(struct sysinfo*);


/user/usys.pl

entry("sysinfo");


/Makefile

    $U/_sysinfotest\

```

* 添加系统调用号、绑定系统调用号和调用函数
```c

/kernel/syscall.h

#define SYS_sysinfo  23


/kernel/syscall.c

static uint64 (*syscalls[])(void) = {
...
[SYS_sysinfo]   sys_sysinfo,
};
```
* 编写系统调用函数
```c

/kernel/sysproc.c 进程
uint64
sys_sysinfo(void)
{
  struct sysinfo info;
  kama_freebytes(&info.freemem);
  kama_procnum(&info.nproc);

  uint64 dstaddr;
  argaddr(0,&dstaddr);   //使用argraw()获取寄存器a0的值，a0存放的是系统调用的传入参数地址

  if(copyout(myproc()->pagetable,dstaddr,(char*)&info,sizeof info) < 0)  //通过myproc获取当前进程的页表 将info写入当前页表地址为dstaddr的位置。
    return -1;
  return 0;
}

/kernel/kalloc.c 内存


void kama_freebytes(uint64* dst)
{
  *dst = 0;
  
  acquire(&kmem.lock);
  struct run* p = kmem.freelist;

  while(p){
    *dst += PGSIZE;
    p = p->next;
  }
  release(&kmem.lock);
}

/kernel/proc.c

void
kama_procnum(uint64* dst)
{
  *dst = 0;
  struct proc* p;
  for(p = proc;p< &proc[NPROC]; p++){
    if(p->state != UNUSED)
      (*dst)++;
  }
}
```

##### 注意
`kmem` 是 xv6 中管理**物理内存分配**的全局结构体，定义在 `kalloc.c` 中：

```c
struct {
    struct spinlock lock;
    struct run *freelist;
} kmem;
```

两个字段的含义：

- `lock` — 自旋锁，保证多 CPU 环境下对空闲链表的操作是原子的
- `freelist` — 空闲物理页链表的头指针

其中 `struct run` 的定义很简单：

```c
struct run {
    struct run *next;
};
```

每个空闲物理页的**起始位置**被复用来存放这个 `run` 结构体，`next` 指向下一个空闲页。页面空闲时里面的数据没有用，所以直接拿页面的前几个字节当链表节点，不需要额外的内存开销。

**整个工作流程：**

```
kmem.freelist → [空闲页A] → [空闲页B] → [空闲页C] → NULL
```
 
 `proc` — 是 xv6 中的全局进程表，定义在 `proc.c` 中：

```c
struct proc proc[NPROC];  // NPROC 通常为 64
```

这是一个固定大小的数组，系统中所有进程都从这个数组中分配。

遍历整个进程表，只要进程状态不是 `UNUSED`，就说明该槽位正在被使用，计数加一

**进程的状态有这几种：**
```c
enum procstate {
    UNUSED,     // 空闲槽位
    USED,       // 已分配但未就绪
    SLEEPING,   // 等待中
    RUNNABLE,   // 可运行
    RUNNING,    // 正在运行
    ZOMBIE      // 已结束，等待父进程回收
};
```

只有 `UNUSED` 表示这个槽位没有被任何进程占用，其余状态都算是"正在使用"的进程。

### 深入修改RISC-V三级页表的遍历与映射逻辑
#### 递归打印页表
XV6使用三级树形结构的页表，每个页表包含512个页表条目（pte）

```c
/kernel/vm.c
int kama_pgtblprint(pagetable_t pagetable,int depth)
{
  for(int i = 0;i < 512;i++){
    pte_t pte = pagetable[i];  //遍历512个页表条目

    if(pte & PTE_V){  //如果有效
      printf("..");  //打印缩进，一级页表为.. 二级页表为....
      for(int j = 0; j<depth;++j)
        printf(" ..");
      printf("%d: pte %p pa %p\n",i,pte,PTE2PA(pte)); //打印页表条目编号及其物理地址

      if((pte & (PTE_R | PTE_W | PTE_X)) == 0){  //如果可读或可写或可执行
        uint64 child = PTE2PA(pte);
        kama_pgtblprint((pagetable_t)child,depth+1); //递归遍历，深度+1 
      }
    }

  }
  return 0;
}

int kama_vmprint(pagetable_t pagetable){
  printf("page table %p\n",pagetable);
  return kama_pgtblprint(pagetable,0);  
}
```

```
/kernel/exec.c

int
exec(char *path, char **argv)
{
...
	if(p->pid == 1) //只对初始化进程调用
		kama_vmprint(p->pagetable);
	return argc; // this ends up in a0, the first argument to main(argc, argv)
	
...
}
```

### 为每个用户进程分配独立的内核页表

#### 意义
XV6中的所有用户进程共享一个内核页表，进程可能会意外或恶意地访问其他进程的内核数据。如果一个进程因为BUG或恶意操作访问了内核中的敏感数据，它肯呢个会影响其他进程或系统的整体稳定性。
每次创建或删除进程时，都需要小心更新共享的页表条目，以确保不同进程之间的内存不会冲突或被错误覆盖。这会增加系统的复杂性，并且在多核系统中，这种全局共享的管理会增加同步开销和冲突的可能性。
如果每个进程进入内核态后之后，都能有自己独立的内核页表，可以避免很多麻烦。

#### 修改内核页表的初始化

把原先的内核页表初始化抽象出来，以支持多次创建
```
/kernel/vm.c 是 xv6 的虚拟内存管理模块，负责所有和页表相关的操作。
void
kvminit()  //内核进程的初始化
{
  kernel_pagetable = kama_kvminit_newpgtbl();  //内核页表创建抽象成一个函数
}


pagetable_t
kama_kvminit_newpgtbl()
{
  pagetable_t pgtbl = (pagetable_t) kalloc();  //分配一个新的页
  memset(pgtbl, 0, PGSIZE); 
  kama_kvm_map_pagetable(pgtbl);  //做内核物理地址和虚拟地址的映射
  return pgtbl;
}


void kama_kvm_map_pagetable(pagetable_t pgtbl) //这部分修改主要是为了能够适应任何传入的页表，之前是使用的全局内核页表
{
    // uart registers
  kvmmap(pgtbl, UART0, UART0, PGSIZE, PTE_R | PTE_W);

  // virtio mmio disk interface
  kvmmap(pgtbl, VIRTIO0, VIRTIO0, PGSIZE, PTE_R | PTE_W);

  // CLINT
  kvmmap(pgtbl, CLINT, CLINT, 0x10000, PTE_R | PTE_W);

  // PLIC
  kvmmap(pgtbl, PLIC, PLIC, 0x400000, PTE_R | PTE_W);

  // map kernel text executable and read-only.
  kvmmap(pgtbl, KERNBASE, KERNBASE, (uint64)etext-KERNBASE, PTE_R | PTE_X);

  // map kernel data and the physical RAM we'll make use of.
  kvmmap(pgtbl, (uint64)etext, (uint64)etext, PHYSTOP-(uint64)etext, PTE_R | PTE_W);

  // map the trampoline for trap entry/exit to
  // the highest virtual address in the kernel.
  kvmmap(pgtbl, TRAMPOLINE, (uint64)trampoline, PGSIZE, PTE_R | PTE_X);
}


void
kvmmap(pagetable_t pgtbl, uint64 va, uint64 pa, uint64 sz, int perm)
{
  if(mappages(pgtbl, va, sz, pa, perm) != 0)
    panic("kvmmap");
}

uint64
kvmpa(pagetable_t pgtbl,uint64 va) //这两个函数也是为了修改成支持任意页表
{
  uint64 off = va % PGSIZE;
  pte_t *pte;
  uint64 pa;
  
  pte = walk(pgtbl, va, 0);
  if(pte == 0)
    panic("kvmpa");
  if((*pte & PTE_V) == 0)
    panic("kvmpa");
  pa = PTE2PA(*pte);
  return pa+off;
}
```

#### 修改进程操作以支持创建自己的内核页表
给进程结构体添加一个自己的内核页表成员(用来存储内核页表地址)
```
/kernel/proc.h
struct proc {
  struct spinlock lock;

  // p->lock must be held when using these:
  enum procstate state;        // Process state
  struct proc *parent;         // Parent process
  void *chan;                  // If non-zero, sleeping on chan
  int killed;                  // If non-zero, have been killed
  int xstate;                  // Exit status to be returned to parent's wait
  int pid;                     // Process ID

  // these are private to the process, so p->lock need not be held.
  uint64 kstack;               // Virtual address of kernel stack
  uint64 sz;                   // Size of process memory (bytes)
  pagetable_t pagetable;       // User page table
  struct trapframe *trapframe; // data page for trampoline.S
  struct context context;      // swtch() here to run process
  struct file *ofile[NOFILE];  // Open files
  struct inode *cwd;           // Current directory
  char name[16];               // Process name (debugging)
  pagetable_t kama_kernelpgtbl; //存储进程独享的内核页表  
};
```

```
/kernel/proc.c

void
procinit(void)  //在系统启动时一次性为所有进程槽位初始化，但此时大部分进程还不存在。
{
  struct proc *p;
  
  initlock(&pid_lock, "nextpid");
  for(p = proc; p < &proc[NPROC]; p++) {
      initlock(&p->lock, "proc");

      // Allocate a page for the process's kernel stack.
      // Map it high in memory, followed by an invalid
      // guard page.
      // char *pa = kalloc();
      // if(pa == 0)
      //   panic("kalloc");
      // uint64 va = KSTACK((int) (p - proc));
      // kvmmap(va, (uint64)pa, PGSIZE, PTE_R | PTE_W);
      // p->kstack = va;   //注释掉这里的内核栈分配，这时候大部分进程还没有被创建。
  }
  kvminithart();

```

# 简历项目深度解析

这个项目是基于 xv6 教学操作系统的深度扩展，每个点都涉及操作系统核心知识，下面逐一拆解。

---

## 一、系统调用与页表机制重构

### 项目内容

- 新增多个系统调用接口
- 建立内核页表与用户页表共享的统一映射方案
- 消除用户空间与内核空间数据传递时的多次拷贝
- 简化 `copyin/copyout` 流程

### 背景知识

**xv6原始问题**：内核和用户进程使用**两套独立的页表**

```
原始xv6:
    内核态：使用 kernel_pagetable
    用户态：每个进程自己的 pagetable
    
    系统调用传数据：
    用户空间 → copyin() 拷贝到内核 → 处理 → copyout() 拷贝回用户
    （多次内存拷贝，性能差）
```

**优化方案**：在每个进程的页表中**额外映射用户空间**到内核

```
优化后:
    每个进程页表 = 用户空间映射 + 内核空间映射
    
    系统调用：
    内核可以直接通过用户虚拟地址访问数据
    （无需拷贝，性能提升）
```

### 面试可能的问题

**Q1：为什么原本xv6需要copyin/copyout？**

> 因为内核和用户进程使用不同的页表。当系统调用进入内核时，CPU使用的是内核页表，此时用户空间的虚拟地址在内核页表中没有映射，所以需要先通过软件方式（遍历用户页表找到物理地址）把数据拷贝到内核空间才能访问。

**Q2：你是怎么实现共享映射的？**

> 在创建进程时，除了建立用户页表外，还把内核空间的映射也复制到进程页表中。这样进程切换到内核态时不需要切换页表（CR3寄存器/satp寄存器不变），内核代码可以直接访问用户虚拟地址。
> 
> 关键点：
> 
> - 用户空间映射权限设为U=1（用户可访问）
> - 内核空间映射权限设为U=0（用户不可访问）
> - 在用户态执行时，MMU会因为U=0权限阻止用户访问内核
> - 进入内核态后，权限检查通过，可以访问所有映射

**Q3：有什么风险？**

> Meltdown漏洞就是利用了类似的共享映射，通过侧信道攻击读取内核数据。生产系统需要KPTI（内核页表隔离）来防御。但xv6是教学项目，不考虑这个问题。

**Q4：simplify copyin/copyout是怎么做的？**

> 重写后的copyin/copyout不再遍历用户页表手动翻译地址，而是直接memcpy，因为用户虚拟地址在当前页表中就能直接访问。

---

## 二、内存页面懒分配与写时复制（COW）

### 项目内容

- 利用缺页故障（Page Fault）机制实现 sbrk 的懒分配
- fork 时不立即拷贝物理页，只复制PTE并标记追踪页面引用状态
- 父子进程共享物理页直至写操作触发复制

### 背景知识

**懒分配（Lazy Allocation）**

```
传统sbrk:
    sbrk(1MB) → 立即分配1MB物理内存 + 建立页表映射
    问题：很多内存可能从来用不到，浪费物理内存

懒分配:
    sbrk(1MB) → 只增加进程的虚拟地址空间，不分配物理内存
    访问该地址 → 触发Page Fault → 在fault handler里分配物理页
    优点：用多少分配多少
```

**写时复制（COW）**

```
传统fork:
    父进程内存全部复制一份给子进程（即使后续不用）
    问题：性能差，浪费内存

COW fork:
    子进程页表 = 父进程页表副本
    所有页面标记为只读 + COW标志位
    
    读操作：直接读，无影响
    写操作：触发Page Fault
        → fault handler 分配新物理页
        → 复制内容
        → 修改页表权限为可读写
        → 取消COW标志
```

### 面试可能的问题

**Q1：Page Fault发生时CPU做了什么？**

> 1. CPU把出错的虚拟地址保存到特定寄存器（x86是CR2，RISC-V是stval）
> 2. 把出错原因（缺页/权限错误）保存到错误码寄存器
> 3. 切换到内核态，跳转到trap处理函数
> 4. 内核根据错误类型处理：分配新页、复制页、或者杀掉进程

**Q2：怎么区分懒分配的fault和COW的fault？**

> 检查PTE是否存在：
> 
> - PTE不存在 → 懒分配fault，分配物理页并建立映射
> - PTE存在但写入只读页 → 检查COW标志位 → COW fault，复制页面

**Q3：COW中怎么管理页面引用计数？**

> 维护一个全局的物理页引用计数数组（按物理页号索引）：
> 
> - fork时，父子页表都映射同一个物理页，引用计数+1
> - 写时复制后，引用计数-1，分配新页给写入者
> - 当引用计数减到0，释放物理页
> - 注意：要用锁保护引用计数，避免多核竞争

**Q4：如果COW页只剩一个引用了，写入时还要复制吗？**

> 不需要。引用计数为1说明只有当前进程在用，直接修改PTE权限为可写即可，不用分配新页。这是一个优化点。

**Q5：COW和懒分配能不能同时存在？**

> 可以。fork时复制页表，新增的sbrk未分配的虚拟地址在子进程中也是未映射状态，触发fault后再分配。

---

## 三、中断处理与用户态协程

### 项目内容

- 理解xv6的trap处理全流程
- 基于RISC-V中断机制实现 alarm 系统调用
- 支持用户态周期性定时调用
- 实现协程原型，掌握上下文切换中寄存器保存与恢复

### 背景知识

**RISC-V trap机制**

```
RISC-V trap三种触发源：
    1. Exception（异常）：除0、缺页、非法指令
    2. Interrupt（中断）：定时器、外设中断
    3. Trap（系统调用）：ecall指令

trap处理流程：
    用户态代码 → ecall/异常 → 进入内核态
        ↓
    保存用户态寄存器到trapframe
        ↓
    切换到内核栈
        ↓
    执行trap handler
        ↓
    恢复用户态寄存器
        ↓
    sret返回用户态
```

**alarm系统调用**

类似Unix的`alarm()`，定时调用用户函数：

```c
/* 用户使用 */
sigalarm(100, handler);  /* 每100个tick调用handler */

/* 内核实现思路 */
1. 进程结构体里记录: alarm_interval, alarm_handler, ticks_left
2. 时钟中断处理：ticks_left--
3. 当ticks_left==0时：
   - 保存当前用户态上下文（寄存器）到进程结构体
   - 修改trapframe的epc（返回地址）为handler函数
   - sret返回用户态时跳到handler
4. handler执行完调用sigreturn → 内核恢复原上下文继续执行
```

### 面试可能的问题

**Q1：RISC-V中trap时哪些寄存器自动保存？**

> RISC-V的trap机制非常简洁，硬件**只**保存：
> 
> - sepc：触发trap时的PC
> - scause：trap原因
> - stval：辅助信息（比如缺页地址）
> - sstatus：状态寄存器
> 
> 通用寄存器需要软件手动保存，xv6里在uservec.S用sscratch寄存器作为跳板，把所有通用寄存器保存到trapframe。

**Q2：用户态handler执行时，寄存器是什么状态？**

> 必须把当前用户态的所有寄存器（特别是返回地址ra、栈指针sp）保存起来，然后修改trapframe的epc到handler，sret后handler在用户态执行，使用的是用户态的栈。handler执行完通过sigreturn系统调用恢复保存的寄存器，继续原来的执行。

**Q3：协程切换和进程切换的区别？**

> |对比|协程切换|进程切换|
> |---|---|---|
> |切换主体|用户态|内核态|
> |切换内容|寄存器+栈指针|寄存器+页表+TLB+内核栈|
> |性能|几十ns|几μs|
> |调度|协作式|抢占式|

**Q4：写一个简单的协程切换怎么做？**

> 核心是swap_context汇编：
> 
> 1. 把当前所有callee-saved寄存器（s0-s11、ra、sp）保存到当前协程的context结构
> 2. 从目标协程的context结构加载寄存器
> 3. ret指令利用新的ra跳转到目标协程
> 
> 这样就完成了执行流的切换。

---

## 四、内核锁优化与并发改进

### 项目内容

- 重新设计内存空闲页链表与磁盘块缓存区（Buffer Cache）的数据结构
- 将单一全局锁拆分为细粒度的哈希桶锁
- 降低多核场景下的锁争用，提升并发吞吐

### 背景知识

**xv6原始问题**：每个核心争抢同一把锁

```
原始kalloc():
    所有空闲页 → 一个全局链表
    所有CPU分配/释放页都要拿同一把锁
    
    多核场景下：
    CPU0要拿锁 → 等待
    CPU1要拿锁 → 等待
    CPU2持有锁
    → 严重的锁竞争（Lock Contention）
```

**优化方案**：

**1. kalloc每CPU空闲链表**

```
每个CPU维护自己的空闲页链表：
    CPU0: free_list[0] + lock[0]
    CPU1: free_list[1] + lock[1]
    CPU2: free_list[2] + lock[2]
    
    分配：先从自己的链表拿（不需要竞争）
    自己链表为空时：从其他CPU的链表偷一些
```

**2. Buffer Cache哈希桶**

```
原始：
    所有缓存块 → 一个LRU链表 + 一把全局锁

优化：
    建立哈希表，每个桶有独立的锁
    bufcache[NBUCKET]: 每个桶 = 链表 + 锁
    
    查找：hash(blockno) → 定位桶 → 加桶锁
    
    多个CPU访问不同的桶 → 完全并发
```

### 面试可能的问题

**Q1：为什么细粒度锁能提升性能？**

> 锁的本质是串行化，多核同时拿一把锁时，实际只有一个核在工作，其他核都在自旋等待。把一把大锁拆成多把小锁后，访问不同数据的CPU可以并行执行，吞吐量随核数线性提升。

**Q2：哈希桶怎么设计？**

> 1. 桶数量一般取质数（如13、17），减少哈希冲突
> 2. 哈希函数：blockno % NBUCKET
> 3. 每个桶维护一个LRU链表
> 4. 每个桶有自己的spinlock
> 5. 跨桶操作（比如LRU淘汰找不到时去其他桶找）需要小心死锁

**Q3：怎么避免死锁？**

> 1. **锁顺序**：规定加锁顺序，比如总是先加小编号桶的锁
> 2. **try_lock**：拿不到目标锁就释放当前锁重试
> 3. **避免嵌套加锁**：尽量一个临界区只持有一把锁

**Q4：从其他CPU偷页的实现？**

> ```c
> void *kalloc(void) {
>     int cpu = cpuid();
>     acquire(&kmem[cpu].lock);
>     if (kmem[cpu].freelist) {
>         /* 从自己的链表拿 */
>         page = kmem[cpu].freelist;
>         kmem[cpu].freelist = page->next;
>         release(&kmem[cpu].lock);
>         return page;
>     }
>     release(&kmem[cpu].lock);
>     
>     /* 自己没有，去其他CPU偷 */
>     for (int i = 0; i < NCPU; i++) {
>         if (i == cpu) continue;
>         acquire(&kmem[i].lock);
>         if (kmem[i].freelist) {
>             /* 偷一批页过来 */
>             page = kmem[i].freelist;
>             kmem[i].freelist = page->next;
>             release(&kmem[i].lock);
>             return page;
>         }
>         release(&kmem[i].lock);
>     }
>     return NULL;  /* 真的没内存了 */
> }
> ```

**Q5：缓存命中和未命中怎么处理？**

> - 命中：哈希定位到桶 → 加桶锁 → 找到block → 引用计数+1 → 解锁
> - 未命中：找空闲缓冲块（先在本桶找LRU最久的，没有再去其他桶找）→ 重新初始化 → 读磁盘

---

## 五、文件系统扩展

### 项目内容

- 修改inode的块索引结构
- 引入二级间接块索引
- 单文件大小上限从268KB扩展至65803KB
- 实现符号链接（Symbolic Link）系统调用
- 实现mmap内存映射文件接口

### 背景知识

**inode索引结构**

```
原始xv6 inode:
    12个直接块指针 + 1个一级间接块指针
    
    单文件最大:
    12 × 1KB + 256 × 1KB = 268KB
    （直接块）  （间接块256个指针）

扩展后:
    11个直接块 + 1个一级间接块 + 1个二级间接块
    
    最大:
    11×1KB + 256×1KB + 256×256×1KB = 65803KB
                                   ≈ 64MB
```

**文件大小计算**

```
块大小：BSIZE = 1024 字节
块号大小：4字节
每个间接块可存：1024/4 = 256 个块号

直接索引：     11 × 1024  = 11KB
一级间接索引： 256 × 1024  = 256KB
二级间接索引： 256 × 256 × 1024 = 65536KB

总和：11 + 256 + 65536 = 65803KB
```

**符号链接**

```
硬链接：多个文件名指向同一个inode（必须同一文件系统）
软链接：一个特殊文件，内容是目标路径字符串
        symlink "/data/file.txt" → 创建一个符号链接

实现要点:
    1. 新增一个文件类型 T_SYMLINK
    2. symlink系统调用：创建T_SYMLINK的inode，文件内容存储目标路径
    3. open时遇到符号链接：读取内容（路径） → 递归打开真实文件
    4. 防止循环：限制递归深度（如最多10层）
```

**mmap内存映射**

```
传统文件读写:
    read(fd, buf, n)  
    → 用户态进入内核态
    → 内核读磁盘到内核缓冲区
    → 拷贝到用户缓冲区
    → 返回用户态
    多次拷贝

mmap:
    addr = mmap(NULL, len, PROT_READ, MAP_PRIVATE, fd, offset);
    → 在进程虚拟地址空间分配一段VMA
    → 不立即读文件，标记PTE无效
    
    访问addr → Page Fault → 内核读对应文件块 → 建立映射
    后续访问 → 直接通过PTE访问，无系统调用开销
```

### 面试可能的问题

**Q1：二级间接块怎么实现？**

> ```c
> uint bmap(struct inode *ip, uint bn) {
>     /* bn 是文件内的块号 */
>     
>     /* 直接块 */
>     if (bn < NDIRECT) {
>         return ip->addrs[bn];  /* 直接返回 */
>     }
>     bn -= NDIRECT;
>     
>     /* 一级间接块 */
>     if (bn < NINDIRECT) {
>         读ip->addrs[NDIRECT]指向的间接块;
>         return 间接块[bn];
>     }
>     bn -= NINDIRECT;
>     
>     /* 二级间接块 */
>     if (bn < NINDIRECT * NINDIRECT) {
>         读ip->addrs[NDIRECT+1]指向的一级间接块;
>         一级间接块[bn / NINDIRECT] 指向二级间接块;
>         return 二级间接块[bn % NINDIRECT];
>     }
>     
>     panic("bmap: out of range");
> }
> ```

**Q2：mmap的lazy实现是怎么做的？**

> 1. mmap调用：在proc的VMA数组中记录映射信息（地址范围、文件、偏移、权限），但不分配物理页
> 2. 访问触发fault：在fault handler里检查地址是否在某个VMA范围内
> 3. 在VMA中：分配物理页 → 从文件读取数据 → 建立PTE映射
> 4. munmap：根据MAP_SHARED标志决定是否写回 → 释放物理页 → 取消PTE

**Q3：mmap的MAP_PRIVATE和MAP_SHARED区别？**

> - **MAP_PRIVATE**：写入是COW的，修改不会写回文件，进程独享修改
> - **MAP_SHARED**：写入会同步到文件，多进程mmap同一文件可以共享数据

**Q4：符号链接和硬链接的区别？**

> |对比|硬链接|符号链接|
> |---|---|---|
> |实现|多个目录项指向同一inode|独立inode，内容是路径|
> |跨文件系统|不支持|支持|
> |链接目录|不支持|支持|
> |删除原文件|链接仍可用（引用计数）|链接失效（悬空）|
> |性能|直接访问inode|需要解析路径|

**Q5：循环符号链接怎么处理？**

> 设置最大递归深度（比如10层），open时每解析一次符号链接就+1，超过就返回ELOOP错误。

---

## 通用面试技巧

### 项目深挖类问题

**"这个项目你最大的收获是什么？"**

> 从教学操作系统xv6入手，但实际涉及的都是工业级内核的核心机制：虚拟内存、并发控制、文件系统索引。最大收获是理解了**性能优化的本质——发现瓶颈、设计数据结构、用代码验证**。比如锁优化前用benchmark测出锁竞争是瓶颈，拆分后量化提升幅度，这种思维比写代码本身更重要。

### 难点类问题

**"实现过程中遇到最难的bug是什么？"** 建议准备一个具体的bug：

- COW中页面引用计数的race condition
- 哈希桶死锁
- mmap fault时VMA查找性能问题

把**现象→排查过程→根因→解决方案→反思**讲清楚，面试官最看重的就是这个。

### 设计类问题

**"如果让你重新设计这个项目，会怎么改？"**

- 引入RCU机制进一步降低锁开销
- 用红黑树代替链表管理VMA
- 实现journal机制保证文件系统一致性
- 加入页面回收（swap）机制

---

要不要我针对某一个点再深入展开？比如某个具体的代码实现细节，或者准备一个项目介绍话术？


# 可能会问的问题

## 内核页表相关
### 你简历内核页表和用户页表的共享映射方案是不是意味着一个进程有两张表

是的，在 xv6 的原始设计中，内核有一张全局共享的内核页表，所有进程进入内核态时都使用这同一张页表。每个进程有自己独立的用户页表，用于用户态运行。

这样带来的一个问题是，当系统调用需要访问用户空间传进来的指针时，内核页表里没有用户地址的映射，不能直接解引用，必须通过 `copyin`/`copyout` 这类函数，手动查用户页表走一遍软件页表遍历，把用户虚拟地址翻译成物理地址，再逐页拷贝数据。这个过程效率比较低。

我做的改进是给每个进程维护一张独立的内核页表，在这张内核页表中不仅包含原来的内核地址映射，还把该进程用户页表中的映射也同步进去。这样进程陷入内核后，切换到自己的内核页表，用户空间的地址在内核态也是有效的，可以直接解引用用户指针，不需要再做软件层面的页表遍历和逐页拷贝了。

具体实现上，每次用户页表发生变化时（比如 `sbrk` 扩展内存、`exec` 加载新程序、`fork` 后修改映射），需要同步更新对应进程的内核页表中的用户部分映射。进程调度切换时，把 `satp` 寄存器指向当前进程的内核页表而不是全局内核页表，这样就完成了切换。

### `copyin`/`copyout` 是通过walk实现的吗？

是的。在 xv6 原始实现中，`copyin`/`copyout` 底层就是通过 `walkaddr` 函数来做软件页表遍历的。

`walkaddr` 接收用户页表和一个用户虚拟地址，模拟 MMU 的行为，逐级查页表。RISC-V 的 Sv39 方案下是三级页表，`walkaddr` 先从页表基地址取出顶级页目录，用虚拟地址的高 9 位索引找到一级页表项，从中提取下一级页表的物理地址，再用中间 9 位索引找到二级页表项，再提取下一级，最后用低 9 位找到三级页表项，从中取出物理页帧号，加上页内偏移得到最终的物理地址。

`copyin` 的大致流程是这样的：要从用户空间地址 `srcva` 拷贝 `len` 字节到内核缓冲区 `dst`。因为一段连续的用户虚拟地址在物理上可能跨多个不连续的物理页，所以它必须逐页处理。每次循环先调用 `walkaddr` 把当前虚拟地址翻译成物理地址，算出这一页内还剩多少字节可以拷贝，然后用 `memmove` 拷贝这一段，接着移动到下一页继续，直到全部拷贝完。`copyout` 方向相反，从内核拷贝到用户空间，逻辑一样。

这个过程效率低的原因在于，每拷贝一个页面的数据就要做一次三级页表遍历，每次遍历涉及三次内存访问去读页表项。如果拷贝 64KB 的数据，就是 16 个页，要走 16 次 `walkaddr`，总共 48 次额外的内存访问。而且这一切都是软件在做，不能利用 MMU 的 TLB 缓存加速。

这也是我做内核页表和用户页表共享映射的动机。把用户映射同步到内核页表后，内核态可以直接解引用用户指针，MMU 硬件自动完成地址翻译，而且 TLB 会缓存最近访问过的页表项，大部分情况下根本不需要真正遍历页表，一次 TLB 命中就直接得到物理地址了。整个 `copyin`/`copyout` 变成普通的 `memmove`，不需要逐页处理，不需要软件页表遍历。

### 这样做内存不会很浪费吗？

确实会增加内存开销，但实际上增加的量是可控的。

首先分析一下多出来的到底是什么。每个进程多了一张内核页表，但这张内核页表中内核部分的映射是所有进程都一样的。我的做法是内核部分的页表页不重复分配，只有顶级页目录项是各进程独立的，顶级页目录中内核地址对应的条目直接指向全局内核页表的下级页表页，多个进程共享同一批物理页。真正需要独立分配的只有顶级页目录本身一页（4KB），以及用户地址部分的映射条目所需要的页表页。

而用户部分的页表页，这些页表页本来在用户页表里就已经存在了，内核页表里只是多建了一套映射指向相同的物理页帧，页表页本身确实是多了一份，但页表页的数量和进程的虚拟地址空间使用量有关，一个普通进程可能也就多几页到十几页，每页 4KB，总共多几十 KB 的量级。

而且 xv6 的进程数量本来就很少，总共也就几十个进程的规模。即使每个进程多几十 KB，总共也就多了几百 KB 到 1MB 左右，对于一个教学系统来说完全可以接受。

## 懒分配和写时复制相关
### 缺页故障机制怎么区分故障类型的

在 RISC-V 架构下，CPU 触发缺页异常时会通过 `scause` 寄存器告诉内核是哪种类型的缺页，同时 `stval` 寄存器保存引发故障的虚拟地址。

`scause` 的值直接区分了三种缺页类型：值为 12 是指令缺页（Instruction Page Fault），CPU 取指令时发现页表中没有对应的有效映射；值为 13 是读缺页（Load Page Fault），执行 load 指令读内存时触发；值为 15 是写缺页（Store Page Fault），执行 store 指令写内存时触发。

拿到 `scause` 和 `stval` 之后，内核的缺页处理函数会进一步判断具体应该怎么处理。这个判断不仅靠 `scause`，还要结合页表项（PTE）的标志位和当前地址所在的虚拟内存区域的属性。

比如触发了一个写缺页，内核先拿 `stval` 中的地址去查页表。如果 PTE 的 Valid 位为 0，说明这一页根本没有映射过物理页帧，那就可能是懒分配的情况，需要检查这个地址是否在进程通过 `sbrk` 合法扩展的堆范围内。如果在，就分配一个物理页帧建立映射；如果不在任何合法区域内，那就是非法访问，直接杀死进程。

如果 PTE 的 Valid 位为 1 但 Write 位为 0，说明这一页有映射但被标记为只读。这时候要进一步判断：这个页是不是因为写时复制（COW）而被标记成只读的。我在实现中用了 PTE 的 RSW（Reserved for Software）位来标记 COW 页，如果这个位被置上了，说明这是一个 COW 页，内核就分配一个新的物理页、把原页内容拷贝过去、更新 PTE 指向新页并设置写权限，同时把原页的引用计数减一。如果 RSW 位没有置上，那就是真的写了一个只读页，属于非法操作。
### 我执行写时复制时怎么确定从哪个页表复制

不需要去找另一个进程的页表。写时复制触发的时候，要复制的内容就在当前这个物理页里，直接复制物理页的内容就行。

具体过程是这样的。`fork` 的时候，父子进程的页表项指向的是同一个物理页，假设是物理页帧 100。两边的页表项都标记为只读加 COW 标记。此时物理页帧 100 里存着数据，父进程的页表项指向它，子进程的页表项也指向它。

之后子进程试图写这个地址，触发写缺页。内核从子进程当前的页表项中取出物理页帧号 100，这就是要复制的源。然后分配一个新的物理页帧，比如页帧 200，把页帧 100 的 4KB 内容原样拷贝到页帧 200 中。接着更新子进程的页表项，让它指向页帧 200，恢复写权限，清除 COW 标记。页帧 100 的引用计数从 2 减到 1。

## 中断和用户态协程相关

### 讲一下xv6的中断处理流程
**第一阶段：硬件自动完成**

中断或异常发生的瞬间，RISC-V 硬件自动做几件事：把当前 PC 保存到 `sepc` 寄存器；把中断原因写入 `scause`；如果是缺页异常，把出错的虚拟地址写入 `stval`；把当前的特权级保存到 `sstatus` 的 SPP 位中；关闭中断（`sstatus` 的 SIE 位清零）；然后把 PC 设置为 `stvec` 寄存器中保存的地址，跳转过去执行。在用户态时 `stvec` 指向 `uservec`，这就是中断处理的入口。

**第二阶段：uservec（trampoline.S 中的汇编代码）**

此时 CPU 已经处于 S 模式，但页表还没切换，还是用户页表。这里有一个关键问题：所有通用寄存器里装的都是用户程序的数据，内核需要用寄存器来工作，但又不能直接覆盖用户的值。

RISC-V 提供了 `sscratch` 寄存器来解决冷启动问题。在进入用户态之前，内核会把当前进程的 trapframe 页面地址放进 `sscratch`。`uservec` 的第一条指令就是 `csrrw a0, sscratch, a0`，把 `a0` 和 `sscratch` 互换，这样 `a0` 指向了 trapframe，原来 `a0` 的用户值被暂存到了 `sscratch` 里。

接下来 `uservec` 把所有 31 个通用寄存器逐一保存到 trapframe 结构体的对应偏移位置。`sscratch` 里暂存的用户 `a0` 值也取出来存好。然后从 trapframe 中加载预先准备好的内核栈指针、内核页表地址、`usertrap` 函数地址和当前进程的 hartid。切换 `satp` 为内核页表，刷新 TLB，然后跳转到 `usertrap`。

这段代码放在 trampoline 页中，这个页在用户页表和内核页表中都映射到同一个虚拟地址，这样切换页表前后 PC 指向的虚拟地址都是有效的，不会因为页表切换导致取指令失败。

**第三阶段：usertrap（trap.c 中的 C 代码）**

到这里已经在内核态、用内核页表、用内核栈了，可以正常执行 C 代码。`usertrap` 根据 `scause` 的值判断中断类型。

如果 `scause` 等于 8，是系统调用（ecall 指令触发）。内核把 `sepc` 加 4（跳过 ecall 指令，让返回后执行下一条指令），打开中断，然后根据 trapframe 中保存的 `a7` 寄存器值查系统调用表，调用对应的处理函数，返回值存到 trapframe 的 `a0` 中。

如果是设备中断（时钟中断、UART 中断等），调用 `devintr()` 处理。时钟中断会让当前进程让出 CPU（调用 `yield`）。

如果是缺页异常（`scause` 为 13 或 15），就是前面讨论过的缺页处理，根据 PTE 状态和地址所在区域判断是懒分配、COW 还是非法访问。

其他异常视为非法操作，杀死进程。

处理完之后调用 `usertrapret` 准备返回用户态。

**第四阶段：usertrapret（trap.c 中的 C 代码）**

这个函数为返回用户态做准备工作。关闭中断，把 `stvec` 重新设为 `uservec`（因为内核执行期间 `stvec` 可能被改成了内核的中断处理入口）。在 trapframe 中保存好内核页表地址、内核栈指针、`usertrap` 的地址等信息，这些是下次中断进来时 `uservec` 需要用的。设置 `sstatus` 的 SPP 位为用户模式，设置 `sepc` 为 trapframe 中保存的用户 PC（系统调用时已经加了 4）。然后跳转到 trampoline 页中的 `userret`。

**第五阶段：userret（trampoline.S 中的汇编代码）**

先切换 `satp` 为用户页表，刷新 TLB。然后把 trapframe 的地址存回 `sscratch`（为下一次中断做准备）。从 trapframe 中逐一恢复所有通用寄存器的用户值。最后执行 `sret` 指令。

`sret` 是硬件指令，它做的事情和进入中断时硬件的操作相反：把 `sepc` 的值赋给 PC，根据 `sstatus` 的 SPP 位切回用户模式，恢复中断使能。然后 CPU 就回到用户程序继续执行了。

整个流程概括就是：硬件保存最小现场跳转 `uservec` → `uservec` 保存全部寄存器、切换到内核页表和内核栈 → `usertrap` 判断原因并处理 → `usertrapret` 准备返回 → `userret` 恢复寄存器、切回用户页表 → `sret` 返回用户态。

### alarm系统调用是怎么修改回调函数的

alarm 系统调用本身只是在进程的 PCB 中记录两个信息：回调间隔和回调函数地址。真正触发回调是靠时钟中断。

**注册阶段**

用户程序调用 `sigalarm(interval, handler)`，内核在当前进程的 `proc` 结构体中保存这两个值，同时初始化一个 tick 计数器为 0。

```c
// proc 结构体中新增的字段
int alarm_interval;          // 每隔多少个 tick 触发一次
uint64 alarm_handler;        // 用户态回调函数的地址
int alarm_ticks;             // 已经过去了多少个 tick
int alarm_handling;          // 是否正在执行回调
struct trapframe alarm_saved; // 保存的现场
```
**触发阶段**

每次时钟中断进入 `usertrap` 时，如果当前进程设置了 alarm，内核把 `alarm_ticks` 加 1。当 `alarm_ticks` 达到 `alarm_interval` 时，需要让进程返回用户态后去执行回调函数而不是回到原来被中断的位置。

做法是把 trapframe 中的 `sepc`（返回地址）改成 `alarm_handler`。这样 `sret` 返回用户态后，PC 就指向了回调函数，进程就去执行回调了。

但这里有一个关键问题：回调函数执行完之后怎么回到原来被中断的地方继续执行？如果直接改了 `sepc` 就丢失了原来的返回地址和所有寄存器状态。

所以在修改 `sepc` 之前，内核先把整个 trapframe 备份一份保存到 `alarm_saved` 中。这里面包含了被中断时所有寄存器的值和原始的返回地址。

c

```c
// usertrap 中的处理逻辑
if (which_dev == 2) {  // 时钟中断
    if (p->alarm_interval > 0) {
        p->alarm_ticks++;
        if (p->alarm_ticks >= p->alarm_interval 
            && p->alarm_handling == 0) {
            p->alarm_ticks = 0;
            p->alarm_handling = 1;
            // 备份整个 trapframe
            memmove(&p->alarm_saved, p->trapframe, 
                    sizeof(struct trapframe));
            // 修改返回地址为回调函数
            p->trapframe->epc = p->alarm_handler;
        }
    }
}
```

**回调返回阶段**

用户态的回调函数执行完后，必须调用 `sigreturn` 系统调用来恢复现场。`sigreturn` 在内核中做的事情就是把之前备份的 `alarm_saved` 整个拷贝回 trapframe，这样所有寄存器和原始返回地址全部恢复，`alarm_handling` 标志清零。然后正常的中断返回流程就会把进程带回到最初被时钟中断打断的那条指令继续执行。

c

```c
uint64 sys_sigreturn(void) {
    struct proc *p = myproc();
    memmove(p->trapframe, &p->alarm_saved, 
            sizeof(struct trapframe));
    p->alarm_handling = 0;
    return p->trapframe->a0;  // 保持 a0 不被系统调用返回值覆盖
}
```

`alarm_handling` 这个标志位的作用是防止重入。如果回调函数执行时间比较长，超过了一个 interval，期间又来了时钟中断，没有这个标志的话内核会再次修改 `sepc` 触发回调，覆盖掉之前保存的现场，第一次回调就永远回不去了。有了这个标志，回调期间的时钟中断不会再次触发 alarm。

整个流程就是：注册回调 → 时钟中断中计数到期 → 备份现场 → 篡改返回地址为回调 → 用户态执行回调 → `sigreturn` 恢复现场 → 回到原来被中断的位置。
### 用户态协程是怎么实现的

**数据结构**

每个协程有一个控制块，记录它的状态和上下文：

```c
struct coroutine {
    uint64 context[13];    // 保存 ra, sp, s0-s11 共13个寄存器
    char stack[4096];      // 独立的栈空间
    int state;             // UNUSED / RUNNABLE / RUNNING / FINISHED
    void (*func)(void);    // 协程执行的函数
};
```

为什么只保存这 13 个寄存器？因为 RISC-V 的调用约定规定 `s0-s11` 是被调用者保存的（callee-saved），`ra` 是返回地址，`sp` 是栈指针。其他寄存器如 `a0-a7`、`t0-t6` 是调用者保存的，按照 C 调用约定，在调用切换函数的时候编译器已经帮我们保存好了，不需要我们手动处理。这和 xv6 内核中 `swtch` 函数的设计思路完全一样。

**切换的核心：汇编实现的 co_switch**

```asm
# a0 = 当前协程的 context 指针
# a1 = 目标协程的 context 指针
co_switch:
    # 保存当前协程的寄存器
    sd ra,  0(a0)
    sd sp,  8(a0)
    sd s0,  16(a0)
    sd s1,  24(a0)
    sd s2,  32(a0)
    sd s3,  40(a0)
    sd s4,  48(a0)
    sd s5,  56(a0)
    sd s6,  64(a0)
    sd s7,  72(a0)
    sd s8,  80(a0)
    sd s9,  88(a0)
    sd s10, 96(a0)
    sd s11, 104(a0)

    # 恢复目标协程的寄存器
    ld ra,  0(a1)
    ld sp,  8(a1)
    ld s0,  16(a1)
    ld s1,  24(a1)
    ld s2,  32(a1)
    ld s3,  40(a1)
    ld s4,  48(a1)
    ld s5,  56(a1)
    ld s6,  64(a1)
    ld s7,  72(a1)
    ld s8,  80(a1)
    ld s9,  88(a1)
    ld s10, 96(a1)
    ld s11, 104(a1)

    ret   # 跳转到目标协程的 ra 地址
```

最后的 `ret` 指令会跳转到刚恢复的 `ra` 地址。如果目标协程之前是通过 `co_switch` 让出的，`ra` 就是它当时调用 `co_switch` 后的返回地址，执行流就无缝接回去了。如果是一个新创建的协程第一次被调度，`ra` 被初始化为协程函数的入口地址，`ret` 就会跳转过去开始执行。

**创建协程**

c

```c
void co_create(struct coroutine *co, void (*func)(void)) {
    co->func = func;
    co->state = RUNNABLE;
    memset(co->context, 0, sizeof(co->context));
    // ra 设为包装函数，不直接设为 func，
    // 因为需要在 func 返回后标记协程结束
    co->context[0] = (uint64)co_entry;
    // sp 指向栈顶（栈向下生长，所以指向数组末尾）
    co->context[1] = (uint64)(co->stack + 4096);
}

void co_entry(void) {
    struct coroutine *co = current_co();
    co->func();          // 执行协程函数
    co->state = FINISHED; // 函数返回后标记完成
    co_yield();           // 让出，永远不会再被调度回来
}
```

**让出和调度**

```c
void co_yield(void) {
    struct coroutine *cur = current_co();
    struct coroutine *next = schedule(); // 找下一个 RUNNABLE 的协程
    if (next != cur) {
        cur->state = RUNNABLE;  // 当前变为可运行
        next->state = RUNNING;  // 下一个变为运行中
        co_switch(cur->context, next->context);
    }
}
```

协程主动调用 `co_yield` 让出执行权，调度器用简单的轮转找下一个可运行的协程，然后调用 `co_switch` 切换过去。这是协作式调度，协程不主动让出就会一直执行，不存在被抢占的情况。

## 内核锁与并发优化相关

### 为什么把磁盘块读进buffer cache需要锁
因为 Buffer Cache 是全局共享资源，多个进程可能同时访问同一个磁盘块。

最典型的场景是两个进程同时读同一个文件。进程 A 在 CPU 0 上要读磁盘块 42，进程 B 在 CPU 1 上也要读磁盘块 42。如果没有锁，可能发生这样的情况：

A 查找 Buffer Cache 发现块 42 不在缓存中，准备分配一个空闲缓冲区去磁盘读取。但在 A 还没完成读取之前，B 也来查找，也发现块 42 不在缓存中，B 也去分配一个空闲缓冲区去读。结果同一个磁盘块被读了两次、占了两个缓冲区，不仅浪费内存，而且之后一个进程修改了其中一份，另一个进程看到的还是旧的，数据就不一致了。

更严重的是写的场景。进程 A 正在修改缓冲区里块 42 的数据，写到一半，进程 B 也来修改同一个缓冲区，两边交替写入，最终数据就是乱的。写回磁盘后文件系统就损坏了。

xv6 原始设计中 Buffer Cache 用了一把全局的 `bcache.lock` 来保护整个缓冲区链表。任何进程想要获取一个缓冲区，必须先拿到这把锁，查找或分配完之后释放。每个缓冲区自身还有一把 `sleep lock`，进程拿到缓冲区后持有这把锁直到用完释放，这样同一个磁盘块在任意时刻只有一个进程能读写它的内容。

但这个全局锁在多核场景下是性能瓶颈。所有核心访问任何磁盘块都要争抢同一把锁，即使它们访问的是完全不同的磁盘块，也会互相阻塞。

我做的优化就是把单一的全局锁拆成哈希桶锁。用磁盘块号做哈希映射到不同的桶，每个桶一把锁。访问块 42 的进程拿桶 3 的锁，访问块 97 的进程拿桶 7 的锁，两边互不干扰，并发度大幅提升。只有哈希到同一个桶的不同块号之间才会有锁争用，而且桶的数量可以调整，桶越多争用越少。

### 哈希桶的实现

好的。原始的 xv6 Buffer Cache 就是一个双向链表加一把全局锁，所有缓冲区串在一条链表上，用 LRU 策略淘汰。我的改进是把这条链表拆成多个桶。

**数据结构**

```c
#define NBUCKET 13  // 质数，减少哈希冲突

struct {
    struct spinlock lock[NBUCKET];       // 每个桶一把锁
    struct buf head[NBUCKET];            // 每个桶一个链表头
} bcache;

// 哈希函数
int hash(uint blockno) {
    return blockno % NBUCKET;
}
```

选质数作为桶数量是因为磁盘块号对质数取模后分布更均匀，减少多个热点块号落到同一个桶导致的不均衡争用。

**初始化**

```c
void binit(void) {
    for (int i = 0; i < NBUCKET; i++) {
        initlock(&bcache.lock[i], "bcache.bucket");
        bcache.head[i].prev = &bcache.head[i];
        bcache.head[i].next = &bcache.head[i];
    }
    // 把所有缓冲区初始分配到桶 0
    for (struct buf *b = bcache.buf; 
         b < bcache.buf + NBUF; b++) {
        b->next = bcache.head[0].next;
        b->prev = &bcache.head[0];
        bcache.head[0].next->prev = b;
        bcache.head[0].next = b;
        initsleeplock(&b->lock, "buffer");
    }
}
```

**查找缓冲区（bget）**

这是最复杂的部分，分三种情况：

```c
static struct buf* bget(uint dev, uint blockno) {
    int id = hash(blockno);
    acquire(&bcache.lock[id]);

    // 第一步：在目标桶中查找是否已缓存
    for (struct buf *b = bcache.head[id].next;
         b != &bcache.head[id]; b = b->next) {
        if (b->dev == dev && b->blockno == blockno) {
            b->refcnt++;
            release(&bcache.lock[id]);
            acquiresleep(&b->lock);
            return b;
        }
    }

    // 第二步：目标桶中没找到，在本桶找空闲缓冲区
    for (struct buf *b = bcache.head[id].next;
         b != &bcache.head[id]; b = b->next) {
        if (b->refcnt == 0) {
            b->dev = dev;
            b->blockno = blockno;
            b->valid = 0;
            b->refcnt = 1;
            release(&bcache.lock[id]);
            acquiresleep(&b->lock);
            return b;
        }
    }

    // 第三步：本桶没有空闲的，去其他桶偷一个
    for (int i = 0; i < NBUCKET; i++) {
        if (i == id) continue;
        acquire(&bcache.lock[i]);
        for (struct buf *b = bcache.head[i].next;
             b != &bcache.head[i]; b = b->next) {
            if (b->refcnt == 0) {
                // 从原桶摘下来
                b->next->prev = b->prev;
                b->prev->next = b->next;
                release(&bcache.lock[i]);

                // 挂到目标桶
                b->next = bcache.head[id].next;
                b->prev = &bcache.head[id];
                bcache.head[id].next->prev = b;
                bcache.head[id].next = b;

                b->dev = dev;
                b->blockno = blockno;
                b->valid = 0;
                b->refcnt = 1;
                release(&bcache.lock[id]);
                acquiresleep(&b->lock);
                return b;
            }
        }
        release(&bcache.lock[i]);
    }

    panic("bget: no buffers");
}
```

**第三步偷缓冲区时有一个死锁风险需要处理。** 此时持有目标桶 `id` 的锁，又要去获取其他桶 `i` 的锁。如果另一个 CPU 上的进程恰好持有桶 `i` 的锁并试图获取桶 `id` 的锁，就会死锁。解决办法是规定加锁顺序：永远按桶编号从小到大的顺序加锁。如果目标桶编号大于要偷的桶编号，就需要先释放目标桶的锁，按顺序重新加锁。或者用另一种更简单的策略：偷之前先释放目标桶的锁，获取其他桶的锁偷完缓冲区后释放，再重新获取目标桶的锁把缓冲区挂进去。但这样会引入一个窗口期，需要重新检查目标桶中是否已经被其他核心缓存了这个块号，避免重复缓存。

我的实现中用的是第二种策略：

```c
// 第三步改进版：先释放目标桶锁，避免死锁
release(&bcache.lock[id]);

for (int i = 0; i < NBUCKET; i++) {
    if (i == id) continue;
    acquire(&bcache.lock[i]);
    for (struct buf *b = ...) {
        if (b->refcnt == 0) {
            // 从桶 i 摘下
            b->next->prev = b->prev;
            b->prev->next = b->next;
            release(&bcache.lock[i]);

            // 重新获取目标桶锁
            acquire(&bcache.lock[id]);

            // 重新检查：可能其他核心已经缓存了这个块
            for (struct buf *check = bcache.head[id].next;
                 check != &bcache.head[id]; 
                 check = check->next) {
                if (check->dev == dev 
                    && check->blockno == blockno) {
                    // 已经有了，把偷来的还回去
                    check->refcnt++;
                    release(&bcache.lock[id]);
                    // 把 b 挂回某个桶...
                    acquiresleep(&check->lock);
                    return check;
                }
            }

            // 确认没有，挂到目标桶
            b->next = bcache.head[id].next;
            b->prev = &bcache.head[id];
            bcache.head[id].next->prev = b;
            bcache.head[id].next = b;
            b->dev = dev;
            b->blockno = blockno;
            b->valid = 0;
            b->refcnt = 1;
            release(&bcache.lock[id]);
            acquiresleep(&b->lock);
            return b;
        }
    }
    release(&bcache.lock[i]);
}
```

**释放缓冲区（brelse）**

```c
void brelse(struct buf *b) {
    releasesleep(&b->lock);
    int id = hash(b->blockno);
    acquire(&bcache.lock[id]);
    b->refcnt--;
    release(&bcache.lock[id]);
}
```

释放时只需要拿自己桶的锁减引用计数就行，不影响其他桶。

**优化效果**

原来所有核心抢一把锁，现在分散到 13 个桶上。理想情况下并发度提升 13 倍。实际中不同块号的访问分布不一定均匀，但比单一全局锁好很多。xv6 的 lab 测试中锁争用次数从几十万次降到几千次。

## 文件系统相关

### 什么是软链接
软链接是一个独立的文件，它有自己的 inode，它的数据块里存的是目标文件的路径字符串。

当你创建一个软链接：

```bash
ln -s /home/user/test.txt link.txt
```

文件系统做的事情是分配一个新的 inode，类型标记为符号链接（`T_SYMLINK`），然后把目标路径字符串 `/home/user/test.txt` 写到这个 inode 对应的数据块中。

访问 `link.txt` 时，文件系统读取它的 inode，发现类型是符号链接，就把数据块里的路径取出来，重新走一遍路径解析流程去找 `/home/user/test.txt`，最终打开的是目标文件的 inode。对用户来说感觉像是直接访问了目标文件，但底层是跳转了一次。

我在 xv6 中实现 `symlink` 系统调用时大致是这样的：

```c
uint64 sys_symlink(void) {
    char target[MAXPATH], path[MAXPATH];
    argstr(0, target, MAXPATH);  // 目标路径
    argstr(1, path, MAXPATH);    // 软链接自身的路径

    begin_op();
    struct inode *ip = create(path, T_SYMLINK, 0, 0);
    // 把目标路径写进 inode 的数据块
    writei(ip, 0, (uint64)target, 0, strlen(target));
    iunlockput(ip);
    end_op();
    return 0;
}
```

在 `open` 系统调用中需要处理软链接的跟随：

```c
// sys_open 中
if (ip->type == T_SYMLINK && !(omode & O_NOFOLLOW)) {
    for (int depth = 0; depth < MAX_SYMLINK_DEPTH; depth++) {
        // 读出目标路径
        readi(ip, 0, (uint64)target, 0, MAXPATH);
        iunlockput(ip);
        // 重新解析路径
        ip = namei(target);
        ilock(ip);
        if (ip->type != T_SYMLINK)
            break;
    }
    // 超过深度限制说明有循环链接，返回错误
}
```

这里需要设置一个深度上限，因为软链接可以指向另一个软链接，如果 A 指向 B、B 指向 A 就形成了循环，没有深度限制就会无限循环。Linux 中这个上限是 40 层。

和硬链接的核心区别在于，硬链接是在目录中多建一个目录项指向同一个 inode，两个名字完全平等，删一个另一个不受影响。软链接是创建了一个全新的 inode，它只是记录了一个路径字符串，目标文件被删了它就变成悬空链接，访问会报错。但软链接的优势是可以跨文件系统、可以指向目录，硬链接做不到这两点。