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
