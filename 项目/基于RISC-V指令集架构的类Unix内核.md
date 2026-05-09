## 项目描述
	基于RISC-V指令集架构的xv6教学操作系统，对其系统调用、虚拟内存、中断机制、进程管理、文件系统等核心模块进行深度扩展与优化，独立完成从内核态到用户态的全链路功能开发与性能调优。
## 项目内容

系统调用与页表机制重构： 新增多个系统调用接口，深入修改RISC-V三级页表的遍历与映射逻辑，建立内核页表与用户页表共享的统一映射方案，消除用户空间与内核空间数据传递时的多次拷贝，简化copyin/copyout流程。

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