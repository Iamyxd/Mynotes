# MIT 6.1810 (2026) xv6 实验文档 (中文版)

来源：https://pdos.csail.mit.edu/6.1810/2026/labs/ 下的 guidance 页面和 9 个实验页面（抓取于 2026-10-09）。

## 目录

- [实验指南 (Lab guidance)](#lab-guidance)
- [Lab: Xv6 与 Unix 实用工具 (Xv6 and Unix utilities)](#lab-xv6-and-unix-utilities)
- [Lab: 系统调用 (system calls)](#lab-system-calls)
- [Lab: 页表 (page tables)](#lab-page-tables)
- [Lab: Traps (陷阱)](#lab-traps)
- [Lab: 写时复制 fork (Copy-on-Write Fork for xv6)](#lab-copy-on-write-fork-for-xv6)
- [Lab: 锁 (locks)](#lab-locks)
- [Lab: 网络 (networking)](#lab-networking)
- [Lab: 文件系统 (file system)](#lab-file-system)
- [Lab: mmap (内存映射，hard)](#lab-mmap-hard)

---

<!-- source: https://pdos.csail.mit.edu/6.1810/2026/labs/guidance.html -->

<a id="lab-guidance"></a>
## 实验指南 (Lab guidance)

### 实验难度 (Hardness of assignments)

每个作业都会标明其难度级别：

- 简单（Easy）：耗时少于 1 小时。这些练习通常是后续练习的热身练习。

- 中等（Moderate）：1-2 小时。

- 困难（Hard）：超过 2 小时。通常这些练习的代码量并不大，但要写得完全正确非常需要技巧。

这些时间只是我们预期的粗略估计。对于某些选做作业，我们甚至没有提供参考解答，其难度只是凭空估算的。如果你发现自己在某个作业上花费的时间远超我们的预期，请在 Piazza 上发帖求助，或者来参加答疑时间（office hours）。

总体而言，这些练习所需的代码行数并不多（几十行到几百行不等），但代码在概念上往往很复杂，而且细节至关重要。因此，在编写任何代码之前，请确保你已经完成了实验指定的阅读任务，通读了相关文件，并查阅了相关文档（RISC-V 手册等位于[参考资料页面](https://pdos.csail.mit.edu/6.1810/2026/reference.html)）。请分步骤实现你的解决方案（作业通常会建议如何拆解问题），并在继续下一步之前先测试当前步骤是否正常工作。

警告：切勿在实验截止日期的前一天晚上才动手；将工作分摊到多天进行效率要高得多。操作系统内核中 bug 的表现往往令人困惑，可能需要深思熟虑和细致的调试才能理解并修复。

### 调试技巧 (Debugging tips)

以下是一些调试建议：

- 确保你理解 C 语言和指针。Kernighan 和 Ritchie 所著的《C 程序设计语言（第二版）》（The C programming language (second edition)）是对 C 语言的精炼阐述。请看一下这段[示例代码](https://pdos.csail.mit.edu/6.828/2019/lec/pointers.c)，并确保你理解为什么它会产生相应的结果。

  特别值得记住的几个常见指针惯用法：

  - 如果 `int *p = (int*)100`，那么 `(int)p + 1` 和 `(int)(p + 1)` 是不同的数值：第一个是 `101`，而第二个是 `104`。如第二种情况所示，当给指针加上一个整数时，该整数会隐式乘以指针所指向对象的大小。
  - `p[i]` 的定义等同于 `*(p+i)`，指代指针 p 所指向内存中的第 i 个对象。上述加法规则保证了当对象大于一个字节时，该定义依然适用。
  - `&p[i]` 等同于 `(p+i)`，得出指针 p 所指向内存中第 i 个对象的地址。

  尽管大多数 C 语言程序几乎从不需要在指针与整数之间进行强制类型转换，但操作系统却频繁需要这样做。每当你看到涉及内存地址的加法时，请问问自己这是整数加法还是指针加法，并确保被加的值按需进行了正确的乘算（或未进行乘算）。

- 如果你让某个练习部分正常工作了，请通过提交（commit）代码来记录当前进度作为一个检查点（checkpoint）。如果以后改出了问题，你就可以回滚到这个检查点，并以更小的步骤继续推进。想要了解更多关于 Git 的知识，请参阅 [Git 用户手册](http://www.kernel.org/pub/software/scm/git/docs/user-manual.html)，或者这篇[面向计算机科学的 Git 概述](http://eagain.net/articles/git-for-computer-scientists/)。

- 如果你的代码未通过测试，请确保理解其中的原因。可以插入 print 打印语句，直到你搞清楚发生了什么。

- 你可能会发现 print 语句输出了大量内容，以至于很难从中检索信息；一种解决方法是在 `script` 中运行 `make qemu`（在你的机器上运行 `man script` 了解详情），它会将所有控制台输出记录到一个文件中，然后你就可以进行搜索了。别忘了退出 `script`。

- Print 语句通常已经是一种足够强大的调试工具，但有时单步执行汇编代码或检查栈上的变量会更有帮助。要在 xv6 中使用 gdb，请在一个窗口中运行 `make qemu-gdb`，在另一个窗口中运行 `gdb-multiarch`（或者 `riscv64-linux-gnu-gdb` 或 `riscv64-unknown-elf-gdb`）（如果你使用的是 Athena，请确保这两个窗口连接在同一台 Athena 机器上），设置断点后输入 'c'（continue），xv6 就会一直运行直到触发该断点。有关实用的 GDB 技巧，请参阅[使用 GNU 调试器 (Using the GNU Debugger)](https://pdos.csail.mit.edu/6.828/2019/lec/gdb_slides.pdf)。（如果你启动 gdb 时看到形如 'warning: File ".../.gdbinit" auto-loading has been declined' 的警告，请按照警告的建议编辑 ~/.gdbinit，添加 "add-auto-load-safe-path..."。）

- 如果你想查看编译器为 xv6 内核生成的汇编代码，或者想知道某个特定内核地址处是哪条指令，请查看文件 `kernel/kernel.asm`，这是 Makefile 在编译内核时生成的。（Makefile 也会为所有用户程序生成对应的 `.asm` 文件。）

- 如果内核引发了非预期的异常（fault，例如使用了非法内存地址），它会打印一条错误信息，其中包含崩溃点处的程序计数器（"sepc"）；你可以在 `kernel.asm` 中搜索该程序计数器以找到包含它的函数，也可以运行 `addr2line -e kernel/kernel pc-value`（详见 `man addr2line`）。如果你想要栈回溯（backtrace），请使用 gdb 重新启动：在一个窗口中运行 'make qemu-gdb'，在另一个窗口中运行 gdb（或 riscv64-linux-gnu-gdb），在 panic 处设置断点（'b panic'），然后输入 'c'（continue）。当内核命中断点时，输入 'bt' 即可获取栈回溯。

- 如果你的内核卡死/挂起（hang），可能是由于死锁引起的，你可以使用 gdb 找出它卡在哪里。在一个窗口中运行 'make qemu-gdb'，在另一个窗口中运行 gdb（riscv64-linux-gnu-gdb），然后输入 'c'（continue）。当内核似乎卡住时，在 qemu-gdb 窗口中按 Ctrl-C 并输入 'bt' 即可获取栈回溯。

- `qemu` 拥有一个 "monitor"（监视器），允许你查询仿真机器的状态。你可以通过按下 control-a c 来进入（其中的 "c" 代表 console 控制台）。一个特别有用的监视器命令是 `info mem`，用于打印页表。你可能需要使用 `cpu` 命令来选择 `info mem` 查看哪个核心，或者你也可以使用 `make CPUS=1 qemu` 启动 qemu，使其只有一个核心。

花时间学习上述工具是十分值得的。

---

<!-- source: https://pdos.csail.mit.edu/6.1810/2026/labs/util.html -->

<a id="lab-xv6-and-unix-utilities"></a>
## Lab: Xv6 与 Unix 实用工具 (Xv6 and Unix utilities)

本实验将帮助你熟悉 xv6 及其系统调用。

### 启动 xv6 (easy)

请查看 [实验工具页面](https://pdos.csail.mit.edu/6.1810/2026/tools.html)，了解如何在你的计算机上配置运行这些实验所需的环境。

获取本实验的 xv6 源码 git 仓库：

```
$ git clone git://g.csail.mit.edu/xv6-labs-2026
Cloning into 'xv6-labs-2026'...
...
$ cd xv6-labs-2026
```

完成本次实验及后续实验所需的文件均通过 [Git](http://www.git-scm.com/) 版本控制系统进行分发。
对于每个实验，你都需要检出（check out）为该实验量身定制的 xv6 版本。
要了解有关 Git 的更多信息，请参阅 [Git 用户手册](http://www.kernel.org/pub/software/scm/git/docs/user-manual.html)，或者这篇 [面向计算机科学的 Git 概述](http://eagain.net/articles/git-for-computer-scientists/)。
Git 允许你跟踪对代码所做的更改。
例如，如果你完成了其中一个练习，并希望保存当前进度，可以通过运行以下命令来*提交*（commit）你的更改：

```
$ git commit -am 'my solution for util lab exercise 1'
Created commit 60d2135: my solution for util lab exercise 1
 1 files changed, 1 insertions(+), 0 deletions(-)
$
```

你可以使用 `git diff` 查看你的更改，它会显示自上次提交以来的修改内容。`git diff origin/util` 则会显示相对于初始 `util` 代码的修改。`origin/util` 是本实验对应的 git 分支名称。

编译并运行 xv6：

```
$ make qemu
riscv64-unknown-elf-gcc    -c -o kernel/entry.o kernel/entry.S
riscv64-unknown-elf-gcc -Wall -Werror -O -fno-omit-frame-pointer -ggdb -DSOL_UTIL -MD -mcmodel=medany -ffreestanding -fno-common -nostdlib -mno-relax -I. -fno-stack-protector -fno-pie -no-pie   -c -o kernel/start.o kernel/start.c
...
riscv64-unknown-elf-ld -z max-page-size=4096 -N -e main -Ttext 0 -o user/_zombie user/zombie.o user/ulib.o user/usys.o user/printf.o user/umalloc.o
riscv64-unknown-elf-objdump -S user/_zombie > user/zombie.asm
riscv64-unknown-elf-objdump -t user/_zombie | sed '1,/SYMBOL TABLE/d; s/ .* / /; /^$/d' > user/zombie.sym
mkfs/mkfs fs.img README  user/xargstest.sh user/_cat user/_echo user/_forktest user/_grep user/_init user/_kill user/_ln user/_ls user/_mkdir user/_rm user/_sh user/_stressfs user/_usertests user/_grind user/_wc user/_zombie
nmeta 46 (boot, super, log blocks 30 inode blocks 13, bitmap blocks 1) blocks 954 total 1000
balloc: first 591 blocks have been allocated
balloc: write bitmap block at sector 45
qemu-system-riscv64 -machine virt -bios none -kernel kernel/kernel -m 128M -smp 3 -nographic -drive file=fs.img,if=none,format=raw,id=x0 -device virtio-blk-device,drive=x0,bus=virtio-mmio-bus.0

xv6 kernel is booting

hart 2 starting
hart 1 starting
init: starting sh
$
```

如果在提示符下输入 `ls`，你应该会看到类似如下的输出：

```
$ ls
.              1 1 1024
..             1 1 1024
README         2 2 2227
xargstest.sh   2 3 93
cat            2 4 32864
echo           2 5 31720
forktest       2 6 15856
grep           2 7 36240
init           2 8 32216
kill           2 9 31680
ln             2 10 31504
ls             2 11 34808
mkdir          2 12 31736
rm             2 13 31720
sh             2 14 54168
stressfs       2 15 32608
usertests      2 16 178800
grind          2 17 47528
wc             2 18 33816
zombie         2 19 31080
console        3 20 0
```

这些是 `mkfs` 包含在初始文件系统中的文件；大部分都是你可以运行的程序。你刚才就运行了其中之一：`ls`。

xv6 没有 `ps` 命令，但如果你按下 `Ctrl-p`，内核将打印有关每个进程的信息。如果你现在尝试一下，会看到两行输出：一行代表 `init`，另一行代表 `sh`。

退出 qemu 请按：`Ctrl-a x`（同时按下 `Ctrl` 和 `a`，然后按 `x`）。

### sleep (easy)

本练习将带你熟悉在 xv6 上编写用户程序以及使用 `pause` 系统调用。

为 xv6 实现一个用户级 `sleep` 程序，类似于 UNIX 的 sleep 命令。你的 `sleep` 程序应该暂停用户指定数量的 tick（时钟滴答）。tick 是 xv6 内核定义的时间概念，即定时器芯片发生两次中断之间的时间间隔。如果用户忘记传入 tick 数量，sleep 应该打印一条错误消息。你的解决方案应该放在文件 `user/sleep.c` 中。

提示：

- 在开始编写代码之前，请阅读 [xv6 书籍](https://mit-pdos.github.io/xv6-riscv-book/) 的第 1 章。

- 将你的代码放入 `user/sleep.c`。查看 `user/` 目录下的其他一些程序（例如 `user/echo.c`、`user/grep.c` 和 `user/rm.c`），了解命令行参数是如何传递给程序的。

- 在 Makefile 中的 `UPROGS` 列表中添加你的 `sleep` 程序；完成此操作后，运行 `make qemu` 将编译你的程序，随后你就可以在 xv6 shell 中运行它。

- 命令行参数以字符串形式传递；你可以使用 `atoi` 将其转换为整数（参见 user/ulib.c）。

- 使用系统调用 `pause()`。

- 查看 `kernel/sysproc.c` 中实现 `pause()` 系统调用的 xv6 内核代码（查找 `sys_pause`），查看 `user/user.h` 中可从用户程序调用的 `pause()` 的 C 语言定义，以及查看 `user/usys.S` 中从用户代码跳转进入内核以执行 `pause()` 的汇编代码。

- 查阅 Kernighan 和 Ritchie 的著作《C程序设计语言（第2版）》（K&R）来学习 C 语言。

从 xv6 shell 运行该程序：

```
      $ make qemu
      ...
      init: starting sh
      $ sleep 10
      (nothing happens for a little while)
      $
```

按上述方式运行时，你的程序应该会暂停一段时间。
在命令行中（在 qemu 之外）运行 `make grade`，查看你是否通过了 sleep 测试。

请注意，`make grade` 会运行所有测试，包括下面任务的测试。如果你只想运行某个任务的评分测试，请输入：

```
     $ ./grade-lab-util sleep
```

这将运行与 "sleep" 匹配的评分测试。或者，你也可以输入：

```
     $ make GRADEFLAGS=sleep grade
```

其效果完全相同。

### sixfive (moderate)

在本练习中，你将使用系统调用 open 和 read、C 字符串以及在 C 语言中处理文本文件。

对于每个输入文件，`sixfive` 必须打印文件中所有是 5 或 6 的倍数的数字。数字是由十进制数字组成的序列，由字符串 " -\r\t\n./," 中的字符分隔。因此，对于 "xv6" 中的 six，sixfive 不应该打印 6，但是对于例如 "/6,"，它应该打印。
如果未指定命令行参数，sixfive 应该从其标准输入中读取。如果命令行参数指定了一个 open 打开失败的文件，sixfive 应该打印 `sixfive: cannot open xxx`，其中 xxx 是文件名。

以下示例说明了 sixfive 的行为：

```
    $ sixfive sixfive.txt
    5
    100
    18
    6
    $
```

提示：

- 逐个字符读取输入文件。

- 你可以使用 `strchr` 测试字符是否与任何分隔符匹配（参见 user/ulib.c）。

- 文件的起始和结尾是隐式的分隔符。

### memdump (moderate)

本练习将为你提供更多使用 C 指针的实践机会。在开始之前，请阅读 Kernighan 和 Ritchie 著的《C程序设计语言（第2版）》（K&R）中的第 5.1 节（指针与地址）至第 5.6 节（指针数组）以及第 6.4 节（指向结构的指针）。

查看 `user/memdump.c`。你的任务是实现函数 `memdump(char *fmt, char *data, int len)`。`memdump()` 的作用是按照 `fmt` 参数所描述的格式，打印由 `data` 指向的 `len` 个有效内存字节的内容。格式是一个 C 字符串。该字符串中的每个字符指示如何打印数据的连续部分。因此，例如，包含多个字段的 C 结构体可以使用包含多个字符的格式字符串来打印。

你的 memdump() 应该处理以下格式字符：

- i：将数据的接下来的 4 个字节以十进制打印为 32 位整数。

- p：将数据的接下来的 8 个字节以十六进制打印为 64 位整数。

- h：将数据的接下来的 2 个字节以十进制打印为 16 位整数。

- c：将数据的接下来的 1 个字节打印为 8 位 ASCII 字符。

- s：数据的接下来的 8 个字节包含一个指向 C 字符串的 64 位指针；打印该字符串。

- S：数据的剩余部分包含以空字符结尾的 C 字符串的字节；打印该字符串。

`memdump()` 必须遵守 `len` 参数，并且绝不能读取超过 `data` 的 `len` 个有效字节。如果格式字符所需的字节数超过了剩余字节数（例如，仅剩 2 个字节时遇到需要 4 个字节的 `i`），`memdump()` 必须打印：

```
memdump: not enough data for 'X'
```

其中 `X` 是该格式字符，然后停止。对于 `S` 格式，打印字符串直到其终止空字符（null byte）或有效数据结束，以先发生者为准。

在 `memdump()` 中可以随意使用 C 语言的 `printf()`。

如果执行 `memdump` 程序时不带任何参数，它将使用一些示例格式字符串和数据调用 `memdump()`。如果 `memdump()` 实现正确，输出将为：

```
$ memdump
Example 1:
61810
2026
Example 2:
a string
Example 3:
another
Example 4:
BD0
1819438967
100
z
xyzzy
Example 5:
hello
w
o
r
l
d
```

Example 4 输出的第一行很可能会得到不同的十六进制地址。

如果调用 `memdump` 程序时带有一个参数，它将读取标准输入直到文件末尾（EOF），然后使用该格式和输入数据调用 `memdump()`。因此，一旦实现了 `memdump()`：

```
$ echo deadc0de | memdump hhcccc
25956
25697
c
0
d
e
$ echo deadc0de | memdump p
6564306364616564
$
```

当输入对于格式字符来说太短时，边界检查将触发。这里 `echo a` 仅提供两个字节（`'a'` 和一个换行符），但 `i` 需要四个字节：

```
$ echo a | memdump i
memdump: not enough data for 'i'
$
```

实现 `memdump()`。

### find (moderate)

本练习将探讨路径名和目录，以及系统调用 open、read 和 fstat。

为 xv6 编写一个简单版本的 UNIX find 程序：在目录树中查找具有指定名称的所有文件和目录名称。你的解决方案应该放在文件 `user/find.c` 中。

提示：

- 查看 `user/ls.c` 了解如何读取目录。

- 使用递归允许 find 进入子目录。

- 不要递归进入 "." 和 ".."。

- 每次调用 `make qemu` 时，都会构建一个新的 fs.img，从而删除上一次运行中创建的文件。如果你想使用上次运行的文件系统启动 qemu，请使用 `make qemu-fs`。

- 你需要使用 C 字符串。请查阅 K&R（C 语言书籍），例如第 5.5 节。

- 请注意，== 不会像 Python 中那样比较字符串。请改用 strcmp()。

- 在 Makefile 中的 `UPROGS` 中添加该程序。

你的解决方案应该产生以下输出（当文件系统中包含文件 `b`、`a/b` 和 `a/aa/b` 时）：

```
    $ make qemu
    ...
    init: starting sh
    $ echo > b
    $ mkdir a
    $ echo > a/b
    $ mkdir a/aa
    $ echo > a/aa/b
    $ find . b
    ./b
    ./a/b
    ./a/aa/b
    $
```

运行 `make grade` 查看我们的测试结果。

### exec (moderate)

本练习涉及系统调用 fork、exec 和 wait。

为 `find` 添加 "-exec _cmd_" 选项，对于 `find` 找到的每个文件 _f_，执行程序 " `cmd file`"，而不是打印匹配的文件名。

以下示例说明了 find -exec 的行为：

```
    $ find . wc -exec echo hi
    hi ./wc
    $
```

请注意，这里的命令是 "echo hi"，文件是 "./wc"，因此构成的命令是 "echo hi ./wc"，输出为 "hi ./wc"。

提示：

- 使用 `fork` 和 `exec` 对每个文件调用命令。在父进程中使用 `wait` 等待子进程完成该命令。

- `kernel/param.h` 中声明了 MAXARG，如果你需要声明 argv 数组，这可能会很有用。

要测试你的 find 解决方案，请运行 shell 脚本 findtest.sh。你的解决方案应该产生以下输出：

```
  $ make qemu
  ...
  init: starting sh
  $ sh < findtest.sh
$ echo DONE
$ $ $ $ $ hello
hello
hello
$ $
```

输出中有许多 `$`，因为 xv6 shell 没有意识到它正在处理来自文件的命令而不是来自控制台的命令，并为文件中的每条命令打印了一个 `$`。

### 提交实验

#### 耗费时间

创建一个新文件 `time.txt`，并在其中写入一个整数，即你在此实验上花费的小时数。
使用 `git add` 和 `git commit` 提交该文件。

#### 思考题回答

如果本次实验有思考题，请在 `answers-*.txt` 中写下你的回答。
使用 `git add` 和 `git commit` 提交这些文件。

#### 提交

作业提交由 Gradescope 处理。
你需要一个 MIT gradescope 账号。
请查看 Piazza 获取加入该课程的注册码（entry code）。
如果需要更多加入帮助，请使用 [此链接](https://help.gradescope.com/article/gi7gm49peg-student-add-course#joining_a_course_using_a_course_code)。

准备好提交后，运行 `make zipball`，这将生成 `lab.zip`。
将此 zip 文件上传到相应的 Gradescope 作业中。

如果你运行 `make zipball` 并且存在未提交的更改或未跟踪的文件，你将看到类似于以下的输出：

```
 M hello.c
?? bar.c
?? foo.pyc
Untracked files will not be handed in.  Continue? [y/N]
```

检查上述行，确保你的实验解决方案所需的所有文件都已被跟踪（tracked），即没有列在以 `??` 开头的行中。
你可以使用 `git add {filename}` 让 `git` 跟踪你创建的新文件。

- 请运行 `make grade` 确保你的代码通过所有测试。Gradescope 自动评分器将使用相同的评分程序为你的提交评分。
- 在运行 `make zipball` 之前提交所有修改过的源代码。
- 你可以在 Gradescope 上查看提交状态并下载已提交的代码。Gradescope 上的实验成绩即为你的最终实验成绩。

### 可选挑战练习

- 编写一个 uptime 程序，使用 `uptime` 系统调用打印以 tick 为单位的系统运行时间。(easy)

- 为 `find` 的名称匹配支持正则表达式。`grep.c` 对正则表达式有一些基础支持。(easy)

- xv6 shell（`user/sh.c`）只是另一个普通用户程序。它缺少真实 shell 中的许多特性，但你可以对其进行修改和改进。例如，修改 shell 使其在处理来自文件的 shell 命令时不打印 `$` (moderate)；修改 shell 以支持 wait (easy)；修改 shell 以支持 Tab 键自动补全 (easy)；修改 shell 以保存过去的 shell 命令历史记录 (moderate)；或者让你的 shell 完成你希望它做的任何其他事情。（如果你的志向非常远大，你可能需要修改内核以支持你所需的内核特性；xv6 提供的支持并不多。）

---

<!-- source: https://pdos.csail.mit.edu/6.1810/2026/labs/syscall.html -->

<a id="lab-system-calls"></a>
## Lab: 系统调用 (system calls)

在上一个实验中，你使用系统调用编写了一些实用工具。在本次实验中，你将为 xv6 添加一个新的系统调用，这将帮助你理解系统调用的工作原理，并让你接触到 xv6 内核的一些内部机制。你还将在后续的实验中添加更多的系统调用。

在开始编写代码之前，请阅读 [xv6 书籍](https://mit-pdos.github.io/xv6-riscv-book/) 的第 2 章以及第 4 章的第 4.3 和 4.4 节，并阅读相关源代码文件：

- 将系统调用路由到内核的用户空间“存根（stubs）”位于 `user/usys.S` 中，它是在你运行 `make` 时由 `user/usys.pl` 生成的。相关声明位于 `user/user.h` 中。
- 将系统调用路由到实现该系统调用的内核函数的内核空间代码位于 `kernel/syscall.c` 和 `kernel/syscall.h` 中。
- 与进程相关的代码位于 `kernel/proc.h` 和 `kernel/proc.c` 中。

要开始本实验，请切换到 syscall 分支：

```
  $ git fetch
  $ git checkout syscall
  $ make clean
```

### 使用 gdb (easy)

在很多情况下，print 语句足以调试你的内核，但有时单步执行代码或获取栈回溯（stack backtrace）会非常有用。GDB 调试器可以提供帮助。

为了帮助你熟悉 gdb，请在你的 xv6 目录下运行 `make qemu-gdb`，然后在同一个 xv6 目录下的另一个窗口中启动 gdb（请参阅 [tools](https://pdos.csail.mit.edu/6.1810/2026/tools.html) 和 [guidance](https://pdos.csail.mit.edu/6.1810/2026/labs/guidance.html) 页面上的 gdb 相关资料）：

```
$ gdb
...
The target architecture is set to "riscv:rv64".
...
0x0000000000001000 in ?? ()
(gdb) b syscall
Breakpoint 1 at 0x80002142: file kernel/syscall.c, line 243.
(gdb) c
Continuing.
[Switching to Thread 1.2]

Thread 2 hit Breakpoint 1, syscall () at kernel/syscall.c:243
243     {
(gdb) layout src
(gdb) backtrace
```

如果 gdb 输出 `Undefined item: "riscv:rv64"`，你可能需要运行 `gdb-multiarch` 而不是普通的 `gdb`（安装说明请参阅 [tools 页面](https://pdos.csail.mit.edu/6.1810/2026/tools.html)）。如果 gdb 完全没有提及 riscv:rv64，你可能是在 xv6 目录以外的目录中运行了 gdb。

`layout` 命令将窗口一分为二，显示 gdb 当前停留在源代码中的哪个位置。`backtrace` 会打印栈回溯。

在 `answers-syscall.txt` 中回答下列问题。

查看 backtrace 的输出，是哪个函数调用了 `syscall`？

输入几次 `n` 单步跳过 ` struct proc *p = myproc();`。一旦越过该语句，输入 `p /x *p`，这将以十六进制形式打印当前进程的 `proc struct`（见 `kernel/proc.h`）。

`p->trapframe->a7` 的值是多少？该值代表什么？（提示：查看 xv6 启动的第一个用户程序 `user/init.c` 及其编译后的汇编代码 `user/init.asm`。）

处理器当前运行在特权模式（supervisor mode），我们可以打印特权寄存器，例如 `sstatus`（说明请参阅 [RISC-V 特权指令手册](https://github.com/riscv/riscv-isa-manual/releases/download/Priv-v1.12/riscv-privileged-20211203.pdf)）：

```
    (gdb) p /x $sstatus
```

CPU 之前处于什么模式？

xv6 内核代码包含一致性检查，当检查失败时会导致内核 panic；你可能会发现你对内核的修改导致了 panic。例如，将 `syscall` 开头的语句 `num = p->trapframe->a7;` 替换为 `num = * (int *) 0;`，运行 `make qemu`，你将看到类似如下的输出：

```
xv6 kernel is booting

hart 2 starting
hart 1 starting
scause=0xd sepc=0x80001bfe stval=0x0
panic: kerneltrap
```

退出 `qemu`。

要排查内核缺页异常（page-fault）panic 的根源，请在文件 `kernel/kernel.asm`（包含编译后内核的汇编代码）中搜索刚刚看到的 panic 所打印出的 `sepc` 值。

写下导致内核 panic 的汇编指令。哪个寄存器对应变量 `num`？

要检查在出错指令处处理器和内核的状态，启动 gdb，并在出错的 `epc` 处设置断点，如下所示：

```
(gdb) b *0x80001bfe
Breakpoint 1 at 0x80001bfe: file kernel/syscall.c, line 138.
(gdb) layout asm
(gdb) c
Continuing.
[Switching to Thread 1.3]

Thread 3 hit Breakpoint 1, syscall () at kernel/syscall.c:138
```

确认出错的汇编指令与你上面找到的指令相同。

为什么内核会崩溃？提示：查看书中的图 3-3；地址 0 在内核地址空间中有映射吗？这是否得到了上述 `scause` 值的证实？（请参阅 [RISC-V 特权指令手册](https://github.com/riscv/riscv-isa-manual/releases/download/Priv-v1.12/riscv-privileged-20211203.pdf) 中关于 `scause` 的说明）

请注意，上面的内核 panic 打印了 `scause`，但通常你需要查看额外的信息来排查导致 panic 的问题。例如，要找出内核发生 panic 时正在运行哪个用户进程，你可以打印该进程的名称：

```
    (gdb) p p->name
```

内核发生 panic 时正在运行的进程名称是什么？它的进程 ID（`pid`）是多少？

你可以根据需要复习 [Using the GNU Debugger](https://pdos.csail.mit.edu/6.828/2019/lec/gdb_slides.pdf)。[guidance 页面](https://pdos.csail.mit.edu/6.1810/2026/labs/guidance.html) 也包含一些调试提示。

### 为命令添加沙箱 (moderate)

在本次任务中，你将为一个进程添加“沙箱（sandbox）”，以限制其可以发起的系统调用。例如，可以对一个进程设置沙箱以禁止其打开文件。你将创建一个新的 `interpose` 系统调用，该系统调用将指定内核应拒绝来自调用进程的哪些系统调用。`interpose` 应接受两个参数：一个整数掩码（mask）和一个路径（path）。掩码的位指定了要拒绝哪些系统调用。第二个参数将在下一个任务中使用，在当前任务中它始终为 `"-"`。例如，为了让一个进程阻止自身使用 open 系统调用，它应该调用 `interpose(1 << SYS_open, "-")`，其中 `SYS_open` 是来自 `kernel/syscall.h` 的系统调用编号。你的实现应确保该掩码能被 fork 的子进程继承，从而使子进程继承父进程的限制。

我们为你提供了一个用户程序 `user/sandbox.c`，它会 fork，在子进程中调用 `interpose()`，然后在子进程中 exec 执行一个程序。当你完成 `interpose()` 的实现后，应该看到类似如下的输出：

```
$ sandbox 32768 - cat README
cat: cannot open README
$
```

在这个例子中，`cat README` 是被沙箱限制的命令。32768 是要拒绝的系统调用掩码；在这个例子中它是 `1<<SYS_open`。如果你的解决方案是正确的，你应该看到 "cat: cannot open README"。

如果你通过了 `grade-lab-syscall sandbox_mask` 中的测试，你的解决方案将获得满分：

```
$ ./grade-lab-syscall sandbox_mask
== Test sandbox_mask == sandbox_mask: OK (1.5s)
```

提示

- 在 Makefile 的 UPROGS 中添加 `$U/_sandbox` 和 `$U/_sbtest`。

- 运行 `make qemu`，你将看到编译器无法编译 `user/sandbox.c` 和 `user/sbtest.c`，因为 `interpose` 系统调用的用户空间存根（stub）尚不存在：在 `user/user.h` 中为 `interpose` 添加原型声明，在 `user/usys.pl` 中添加存根，并在 `kernel/syscall.h` 中添加系统调用编号。Makefile 会调用 Perl 脚本 `user/usys.pl`，生成实际的系统调用存根 `user/usys.S`，该存根使用 RISC-V `ecall` 指令陷入内核。解决编译问题后，在 xv6 shell 中运行 `sandbox 32768 - cat README`；它会失败，因为你还没有在内核中实现该系统调用，你会得到 "unknown sys call"。

- 在 `kernel/sysproc.c` 中添加一个 `sys_interpose()` 函数，通过将掩码参数记录在 `proc` 结构体（见 `kernel/proc.h`）的新字段中来实现该新系统调用。从用户空间获取系统调用参数的函数位于 `kernel/syscall.c` 中，你可以在 `kernel/sysproc.c` 中看到它们的使用示例。将你的新 `sys_interpose` 添加到 `kernel/syscall.c` 中的 `syscalls` 数组中。

- 修改 `kfork()`（见 `kernel/proc.c`），将掩码从父进程复制到子进程。

- 修改 `kernel/syscall.c` 中的 `syscall()` 函数，以检查是否必须拒绝该系统调用。

### 支持允许路径的沙箱 (easy)

在本次任务中，你将扩展沙箱功能，根据所使用的路径名（pathname）来允许被掩码屏蔽的 `open` 和 `exec` 系统调用。`sys_interpose` 的第二个参数是允许的路径名。如果 `open` 或 `exec` 被掩码屏蔽，但路径名与允许的路径名相匹配，则应允许这些系统调用执行。与掩码一样，路径名也应被 fork 的子进程继承。

完成后，你应该看到类似如下的输出：

```
$ sandbox 32768 README grep xv6 README
xv6 is a re-implementation of Dennis Ritchie's and Ken Thompson's Unix
Version 6 (v6).  xv6 loosely follows the structure and style of v6,
xv6 is inspired by John Lions's Commentary on UNIX 6th Edition (Peer
(kaashoek,rtm@mit.edu).  The main purpose of xv6 is as a teaching
$ sandbox 32768 README grep xv6 x
grep: cannot open x
```

在这个例子中，沙箱允许访问 `README` 的 `open` 调用，但不允许访问任何其他文件（例如 x）。

如果你的解决方案通过了 `make grade` 中的沙箱测试，则说明它是正确的：

```
$ make grade
...
== Test sandbox_mask ==
$ make qemu-gdb
sandbox_mask: OK (9.5s)
== Test sandbox_fork ==
$ make qemu-gdb
sandbox_fork: OK (0.3s)
== Test sandbox_path ==
$ make qemu-gdb
sandbox_path: OK (1.1s)
== Test sandbox_most ==
$ make qemu-gdb
sandbox_most: OK (0.8s)
== Test sandbox_minus ==
$ make qemu-gdb
sandbox_minus: OK (1.1s)
...
```

提示

- 修改 `sys_interpose()` 以记录允许的路径名。`argstr` 函数将非常便于获取路径名。你可以在 `proc` 结构体中声明一个大小为 `MAXPATH` 的缓冲区。

- 如果 `open` 或 `exec` 被掩码屏蔽，检查路径名是否与允许的路径名匹配。如果是，则允许这些系统调用执行。

### 攻击 xv6 (moderate)

xv6 内核在用户程序之间以及内核与用户程序之间提供了隔离。正如你在上述任务中所见，应用程序不能直接调用内核或其他用户程序中的函数；相反，交互只能通过系统调用来进行。然而，如果内核在实现系统调用时存在 bug，攻击者可能会利用该 bug 打破隔离边界。为了让你了解 bug 是如何被利用的，我们在 xv6 中引入了一个 bug，你的目标就是利用该 bug 从另一个进程中窃取机密信息（secret）。

这个 bug 是：在编译本实验时，省略了 `kernel/vm.c` 的 `uvmalloc()` 中用于清空新分配页面的 `memset(mem, 0, sz)` 调用。类似地，在编译本实验的 `kernel/kalloc.c` 时，省略了使用 `memset` 将垃圾数据写入空闲页面的两行代码。省略这 3 行代码（均标有 `ifndef LAB_SYSCALL`）的最终效果是，新分配的内存保留了先前使用时的内容。因此，调用 `sbrk()` 分配内存的应用程序可能会收到包含先前使用留存数据的页面。尽管删除了这 3 行代码，xv6 基本上仍能正常工作，甚至能通过 `usertests` 的大部分测试。

`user/secret.c` 会在其内存中写入一个机密字符串，然后退出（退出时会释放其内存）。你的目标是在 `user/attack.c` 中添加几行代码，找到先前运行的 `secret.c` 写入内存中的机密，并单独打印出该机密。

在实验的这一部分中，你不允许依赖对内核或对 `secret.c` 的修改。你可以更改任何内容来帮助你进行实验和调试，但在最终测试和提交之前必须还原这些更改。

`secret` 程序接受机密内容作为参数。你可以通过使用某个参数运行 `secret`，然后运行 `attack`，观察 `attack` 是否精确打印出传递给 `secret` 的参数来测试你的 `attack` 程序。以下是一次成功的运行示例：

```
$ secret xyzzy
$ attack
xyzzy
$
```

取决于你实现攻击的具体方式，你可能需要再次运行 `attack` 才能找到机密。评分程序会运行两次 `attack` 以防万一，只要其中一次输出了机密即视为通过。

在 xv6 外部，你可以使用 `./grade-lab-syscall attack` 或 `make grade` 来查看你的攻击是否通过了测试。测试生成的机密字符串保证仅包含数字以及大小写字母。

正如本例所示，不会直接影响正确性的 bug 有时也能被利用来破坏安全性。细致的编程和广泛的测试可以减少 bug 的数量，但不能保证完全没有 bug。xv6 在过去曾存在过 bug，而且很可能还有更多未被发现的错误。拥有比 xv6 多得多的代码的真实内核，有着一段漫长的此类漏洞历史。例如，可以查看公开的 [Linux 漏洞列表](https://www.opencve.io/cve?vendor=linux&product=linux_kernel) 以及 [如何报告漏洞](https://docs.kernel.org/process/security-bugs.html)。

### 提交实验

#### 耗费时间

创建一个新文件 `time.txt`，并在其中写入一个整数，即你在该实验上花费的小时数。使用 `git add` 和 `git commit` 提交该文件。

#### 思考题回答

如果本次实验包含思考题，请在 `answers-*.txt` 中写下你的回答。使用 `git add` 和 `git commit` 提交这些文件。

#### 提交

作业提交由 Gradescope 处理。你需要一个 MIT Gradescope 账号。加入课程的邀请码请查看 Piazza。如果需要更多加入课程的帮助，请使用[此链接](https://help.gradescope.com/article/gi7gm49peg-student-add-course#joining_a_course_using_a_course_code)。

准备好提交后，运行 `make zipball`，这将生成 `lab.zip`。将该 zip 文件上传到对应的 Gradescope 作业中。

如果你运行 `make zipball` 时存在未提交的更改或未跟踪的文件，你将看到类似如下的输出：

```
 M hello.c
?? bar.c
?? foo.pyc
Untracked files will not be handed in.  Continue? [y/N]
```

检查上述输出行，确保你的实验解决方案所需的所有文件均已被跟踪，即未列在以 `??` 开头的行中。你可以使用 `git add {文件名}` 让 `git` 跟踪你创建的新文件。

- 请运行 `make grade` 确保你的代码通过所有测试。Gradescope 自动评分器将使用相同的评分程序为你的提交评分。
- 在运行 `make zipball` 之前提交所有修改过的源代码。
- 你可以在 Gradescope 上检查提交状态并下载已提交的代码。Gradescope 上的实验得分即为你的最终实验得分。

### 可选挑战练习

- 在 xv6 中寻找一个允许攻击者破坏进程隔离或导致内核崩溃的 bug 并告诉我们。（侧信道攻击如 Meltdown 不在讨论范围内，尽管我们会在课堂上介绍它们。）

---

<!-- source: https://pdos.csail.mit.edu/6.1810/2026/labs/pgtbl.html -->

<a id="lab-page-tables"></a>
## Lab: 页表 (page tables)

在本实验中，你将探索页表并对其进行修改，以实现常见的操作系统功能。

在开始编写代码之前，请阅读 [xv6 书籍](https://mit-pdos.github.io/xv6-riscv-book/) 的第 3 章以及相关文件：

- `kernel/memlayout.h`：定义了内存布局。
- `kernel/vm.c`：包含大部分虚拟内存（VM）代码。
- `kernel/kalloc.c`：包含分配和释放物理内存的代码。

有关 RISC-V 如何定义页表，请参考 [RISC-V 特权指令规范](https://drive.google.com/file/d/17GeetSnT5wW3xNuAHI95-SI1gPGd5sJ_/view?usp=drive_link)。

要开始本实验，请切换到 pgtbl 分支：

```
  $ git fetch
  $ git checkout pgtbl
  $ make clean
```

### 检查用户进程页表 (easy)

为了帮助你理解 RISC-V 页表，你的第一个任务是解释一个用户进程的页表。

运行 `make qemu` 并运行用户程序 `pgtbltest`。
`print_pgtbl` 函数使用我们在本实验中为 xv6 添加的 `pgpte` 系统调用，打印出 `pgtbltest` 进程前 10 个页面和最后 10 个页面的页表项（PTE）。其输出如下所示：

```
va 0 pte 0x21FCF45B pa 0x87F3D000 perm 0x5B
va 1000 pte 0x21FCE85B pa 0x87F3A000 perm 0x5B
...
va 0xFFFFD000 pte 0x0 pa 0x0 perm 0x0
va 0xFFFFE000 pte 0x21FD80C7 pa 0x87F60000 perm 0xC7
va 0xFFFFF000 pte 0x20001C4B pa 0x80007000 perm 0x4B
```

对于 `print_pgtbl` 输出中的每一个页表项，请解释它在逻辑上包含什么内容，以及它的权限位是什么。xv6 书中的图 3.2 和图 3.4 可能会有所帮助，尽管图 3.4 中的页面集合可能与此处检查的进程略有不同。请注意，xv6 并没有将虚拟页面连续地放置在物理内存中。

### 遍历并打印二级页表 (easy)

为了帮助你直观地理解 RISC-V 页表，并可能为将来的调试提供帮助，你的下一个任务是编写一个函数来遍历二级页表并将其打印出来。

我们添加了一个系统调用 `vmprint()`，它会调用 `vm.c` 中的 `vmprint()`。它接收一个 `pagetable_t` 参数（发起该系统调用的进程的页表），你的任务是按照下面描述的格式打印该页表。

当你运行 `pgtbltest` 时，`vmprint_test()` 会调用你的 `vmprint()`，它打印的内容可能类似于以下内容：

```
page table 0x0000000087f22000
 ..0x0000000000000000: pte 0x0000000021fc7801 pa 0x0000000087f1e000
 .. ..0x0000000000000000: pte 0x0000000021fc7401 pa 0x0000000087f1d000
 .. .. ..0x0000000000000000: pte 0x0000000021fc7c5b pa 0x0000000087f1f000 RXU
 .. .. ..0x0000000000001000: pte 0x0000000021fc705b pa 0x0000000087f1c000 RXU
 .. .. ..0x0000000000002000: pte 0x0000000021fc6cd7 pa 0x0000000087f1b000 RWU
 .. .. ..0x0000000000003000: pte 0x0000000021fc6807 pa 0x0000000087f1a000 RW
 .. .. ..0x0000000000004000: pte 0x0000000021fc64d7 pa 0x0000000087f19000 RWU
 ..0x0000003fc0000000: pte 0x0000000021fc8401 pa 0x0000000087f21000
 .. ..0x0000003fffe00000: pte 0x0000000021fc8001 pa 0x0000000087f20000
 .. .. ..0x0000003fffffe000: pte 0x0000000021fd00c7 pa 0x0000000087f40000 RW
 .. .. ..0x0000003ffffff000: pte 0x0000000020001c4b pa 0x0000000080007000 RX
```

你的输出可能会略有不同（例如，只有一个具有 RXU 权限的代码段文本页（text page），而不是两个页面）。

第一行显示了传给 `vmprint` 的参数。
在此之后，每一行对应一个 PTE，包括指向树中更深层页表页的 PTE。
每个 PTE 行都缩进了若干个 `" .."`，以表示其在树中的深度。
每个 PTE 行显示其虚拟地址、PTE 二进制位、从 PTE 中提取的物理地址，以及 PTE 中的权限位：R(ead)、W(rite)、eXecute 和 U(ser)。
不要打印无效（invalid）的 PTE。在上述示例中，顶层页表页具有表项 0 和 255 的映射。表项 0 向下一级的页表仅映射了索引 0，而该索引 0 对应的最底层页表则映射了几个表项。

你的代码输出的物理地址可能与上面显示的不同。但表项数量和虚拟地址应当是相同的。

提示

- 使用 `kernel/riscv.h` 文件末尾的宏。
- 函数 `freewalk` 可能会给你一些启发。
- 在 `printk` 调用中使用 `%p` 来打印完整的 64 位十六进制 PTE 和地址，如示例中所示。

对于 `vmprint` 输出中的每一个叶子页面，请解释它在逻辑上包含什么内容，权限位允许和禁止了什么操作，以及它与前面 `print_pgtbl()` 练习的输出之间有何关联。
同样，xv6 书中的图 3.4 可能会有所帮助。

### 检测哪些页面被访问过 (easy)

某些应用程序（例如垃圾回收器）可以受益于关于哪些页面被访问（读取或写入）过的信息。在实验的这部分中，你将向 xv6 添加一个新功能，通过检查 RISC-V 页表中的访问位（access bits），检测并将这些信息报告给用户空间。每当 RISC-V 硬件 page walker 解决一次 TLB 缺失时，它都会在 PTE 中标记这些位。

你的任务是实现 `pgaccess()`，一个报告哪些页面已被访问过的系统调用。该系统调用接收三个参数。首先，它接收要检查的第一个用户页面的起始虚拟地址。其次，它接收要检查的页面数量。最后，它接收一个指向缓冲区的用户地址，用于将结果存储到一个位掩码（bitmask，一种每个页面使用一个比特的数据结构，其中第一个页面对应最低有效位）中。你的实现应当处理 `pgaccess()` 的无效参数；例如，如果检查未映射的页面，或者提供了无效的缓冲区地址，`pgaccess` 应当返回错误码 -1。
如果在运行 `pgtbltest` 时 `pgaccess` 测试用例通过，你将获得本部分实验的满分。

提示

- 阅读 `user/pgtbltest.c` 中的 `pgaccess_test()`，了解 `pgaccess` 是如何使用的。
- 从在 `kernel/sysproc.c` 中实现 `sys_pgaccess()` 开始。
- 你需要使用 `argaddr()` 和 `argint()` 解析参数。
- 对于输出的位掩码，在内核中保存一个临时缓冲区，并在用正确的位填充后将其复制到用户空间（通过 `copyout()`）会更加容易。
- 对可扫描的页面数量设置一个上限是可以的。
- `kernel/vm.c` 中的 `walk()` 对于查找正确的 PTE 非常有用。
- 你需要在 `kernel/riscv.h` 中定义访问位 `PTE_A`。请查阅 [RISC-V 特权指令规范](https://drive.google.com/file/d/17GeetSnT5wW3xNuAHI95-SI1gPGd5sJ_/view?usp=drive_link) 以确定其取值。
- 在检查 `PTE_A` 是否置位后，务必将其清除。否则，将无法确定自上次调用 `pgaccess()` 以来该页面是否被访问过（即该位将永远保持置位状态）。
- `vmprint()` 在调试页表时可能会派上用场。

### 加速 `getpid` 系统调用 (easy)

某些操作系统（例如 Linux）通过在用户空间和内核之间共享只读区域中的数据来加速某些系统调用。这样在执行这些系统调用时就无需进入内核（消除内核切换）。为了帮助你学习如何在页表中插入映射，你的任务是为 xv6 中的 `getpid()` 系统调用实现这一优化。

当创建每个进程时，在 USYSCALL（定义在 `memlayout.h` 中的虚拟地址）处映射一个只读页面。在该页面的起始处，存储一个 `struct usyscall`（同样定义在 `memlayout.h` 中），并将其初始化为存储当前进程的 PID。在本实验中，用户空间侧已经提供了 `ugetpid()`，它将自动使用 USYSCALL 映射。如果在运行 `pgtbltest` 时 `ugetpid` 测试用例通过，你将获得本部分实验的满分。

提示

- 选择仅允许用户空间读取该页面的权限位。
- 在一个新页面的生命周期中，有几件事需要处理。为了获取灵感，请理解 `kernel/proc.c` 中的 trapframe 处理过程。

还有哪些 xv6 系统调用可以通过使用此共享页面来加速？请解释如何实现。

### 使用大页/超级页 (easy)

RISC-V 分页硬件不仅支持普通的 4096 字节页面，还支持 2MB 页面。更大页面的通用概念被称为超级页/大页（superpages），并且（由于 RISC-V 支持多种尺寸）2MB 的页面被称为 megapages。操作系统通过在 1 级 PTE 中设置 PTE\_V 和 PTE\_R 位，并将物理页号设置为指向物理内存中一个 2MB 区域的起始位置来创建超级页。该物理地址必须是 2MB 对齐的（即 2MB 的整数倍）。你可以通过在 [RISC-V 特权架构手册](https://drive.google.com/file/d/17GeetSnT5wW3xNuAHI95-SI1gPGd5sJ_/view?usp=drive_link) 中搜索 megapage 和 superpage 来了解相关内容。

使用超级页可以减少页表所占用的物理内存量，并减少 TLB 缓存中的未命中。对于某些程序而言，这可以大幅提升性能。

你的任务是修改 xv6 内核，以便为内核页表使用大页。内核使用 `kvmmake()` 通过 `kvmmap` 插入许多映射来为自己构建页表。如果一个映射包含一个或多个 2MB 对齐且大小至少为 2MB 的区域，你应该使用单个大页（而不是许多最底层页面）。如果在运行 `pgtbltest` 时 `ksuper_test` 通过，你将获得本部分实验的满分。

提示

- 制作一份仅由 `kvmmap` 使用的 `mappages` 副本，这样你的 `mappages` 副本就可以通过在内核映射中使用大页（但不在用户程序中使用）来专门用于内核。
- 修改你的 `vmprint()` 以指示哪些 PTE 是大页。

你的解决方案使用了多少个大页 PTE？这些大页 PTE 节省了多少个最底层页面？

真实的操作系统会为内核和用户进程动态地将一组页面提升为大页。以下参考文献解释了为什么这是一个好想法，以及在更严肃的设计中有什么困难之处：[Juan Navarro, Sitaram Iyer,\
Peter Druschel, and Alan Cox. Practical, transparent operating system\
support for superpages. SIGOPS Oper. Syst. Rev., 36(SI):89-104,\
December 2002.](https://www.usenix.org/conference/osdi-02/practical-transparent-operating-system-support-superpages)。该参考文献总结了不同操作系统的超级页实现：[A\
comprehensive analysis of superpage management mechanism\
and policies](https://www.usenix.org/conference/atc20/presentation/zhu-weixi)。

### 提交实验

#### 耗费时间

创建一个新文件 `time.txt`，并在其中写入一个整数，表示你在这个实验上花费的小时数。
使用 `git add` 和 `git commit` 提交该文件。

#### 思考题回答

如果本实验有思考题，请在 `answers-*.txt` 中写下你的回答。
使用 `git add` 和 `git commit` 提交这些文件。

#### 提交

作业提交由 Gradescope 处理。
你需要一个 MIT Gradescope 账号。
查看 Piazza 获取加入课程的邀请码。
如果你在加入时需要更多帮助，请使用 [此链接](https://help.gradescope.com/article/gi7gm49peg-student-add-course#joining_a_course_using_a_course_code)。

当你准备好提交时，运行 `make zipball`，这将生成 `lab.zip`。
将此 zip 文件上传到 Gradescope 上对应的作业中。

如果你运行 `make zipball` 时存在未提交的更改或未跟踪的文件，你将看到类似于以下的输出：

```
 M hello.c
?? bar.c
?? foo.pyc
Untracked files will not be handed in.  Continue? [y/N]
```

检查上述几行，确保你的实验解决方案所需的所有文件都已被跟踪，即未列在以 `??` 开头的行中。
你可以使用 `git add {filename}` 来让 `git` 跟踪你创建的新文件。

- 请运行 `make grade` 确保你的代码通过了所有测试。Gradescope 自动评分器将使用相同的评分程序为你的提交评分。
- 在运行 `make zipball` 之前提交所有修改过的源代码。
- 你可以在 Gradescope 上查看提交状态并下载已提交的代码。Gradescope 上的实验成绩即为你的最终实验成绩。

### 可选挑战练习

- 实现上述论文中的一些想法，使你的大页设计更加实用。
- 取消映射用户进程的第一个页面，以便解引用空指针将导致异常（fault）。你必须修改 `user.ld`，使包含用户代码的 text 段从例如 4096 开始，而不是从 0 开始。
- 添加一个使用 `PTE_D` 报告脏页（已修改页面）的系统调用。

---

<!-- source: https://pdos.csail.mit.edu/6.1810/2026/labs/traps.html -->

<a id="lab-traps"></a>
## Lab: Traps (陷阱)

本实验探讨如何使用 trap（陷阱）来实现系统调用。
你将首先进行一个有关栈的预热练习，然后实现一个用户级 trap 处理的示例。

在开始编写代码之前，请阅读 [xv6 书籍](https://mit-pdos.github.io/xv6-riscv-book/) 的第 4 章以及相关的源文件：

- `kernel/trampoline.S`：涉及从用户空间切换到内核空间以及返回的汇编代码
- `kernel/trap.c`：处理所有中断的代码

要开始本实验，请切换到 traps 分支：

```
  $ git fetch
  $ git checkout traps
  $ make clean
```

### RISC-V 汇编 (easy)

了解一些 RISC-V 汇编是很重要的，你在 6.1910 (6.004) 中应该已经接触过。在你的 xv6 代码仓库中有一个文件 `user/call.c`。`make fs.img` 会编译它，并在 `user/call.asm` 中生成该程序的可读汇编版本。

阅读 call.asm 中关于函数 `g`、`f` 和 `main` 的代码。RISC-V 的指令手册在[参考资料页面](https://pdos.csail.mit.edu/6.1810/2026/reference.html)上。在 `answers-traps.txt` 中回答以下问题：

哪些寄存器包含传给函数的参数？例如，在 main 对 `printf` 的调用中，哪个寄存器保存了 13？

在 main 的汇编代码中，对函数 `f` 的调用在哪里？对 `g` 的调用又在哪里？（提示：编译器可能会内联函数。）

函数 `printf` 位于什么地址？

在 `main` 中对 `printf` 执行 `jalr` 之后，寄存器 `ra` 中的值是什么？

运行以下代码。

```
	unsigned int i = 0x00646c72;
	printf("H%x Wo%s", 57616, (char *) &i);
```

输出是什么？[这里有一个 ASCII 码表](https://www.asciitable.com/)，展示了字节到字符的映射。

该输出取决于 RISC-V 是小端序（little-endian）这一事实。如果 RISC-V 换成大端序（big-endian），为了得到相同的输出，你应该将 `i` 设置成什么值？你需要将 `57616` 改为不同的值吗？

[这里有关于小端序和大端序的说明](http://www.webopedia.com/TERM/b/big_endian.html)以及[一份更有趣的描述](https://www.rfc-editor.org/ien/ien137.txt)。

在以下代码中，`'y='` 后面将会打印什么？（注意：答案不是一个具体的固定值。）为什么会发生这种情况？

```
	printf("x=%d y=%d", 3);
```

### 栈回溯 / Backtrace (moderate)

在调试时，栈回溯（backtrace）通常非常有用：它是发生错误位置之上的栈上函数调用列表。
为了帮助实现栈回溯，编译器生成的机器代码会在栈上为当前调用链中的每个函数维护一个栈帧（stack frame）。每个栈帧由返回地址（return address）和指向调用者栈帧的“帧指针”（frame pointer）组成。寄存器 `s0` 包含指向当前栈帧的指针（它实际上指向栈上保存的返回地址的地址加 8）。你的 `backtrace` 应该使用这些帧指针遍历栈，并打印每个栈帧中保存的返回地址。

在 `kernel/printk.c` 中实现一个 `backtrace()` 函数。在 `sys_pause` 中插入对该函数的调用，然后运行调用了 `sys_pause` 的 `bttest`。
你的输出应该是一个具有如下形式的返回地址列表（不过具体数字可能有所不同）：

```
    backtrace:
    0x0000000080002cda
    0x0000000080002bb6
    0x0000000080002898
```

在 `bttest` 退出后，退出 qemu。在终端窗口中：运行 `addr2line -e kernel/kernel`（或 `riscv64-unknown-elf-addr2line -e kernel/kernel`）并复制粘贴来自你的 backtrace 的地址，如下所示：

```
    $ addr2line -e kernel/kernel
    0x0000000080002de2
    0x0000000080002f4a
    0x0000000080002bfc
    Ctrl-D
```

你应该看到类似这样的内容：

```
    kernel/sysproc.c:74
    kernel/syscall.c:224
    kernel/trap.c:85
```

提示：

- 将 `backtrace()` 的函数原型添加到 `kernel/defs.h` 中，以便你可以在 `sys_pause` 中调用 `backtrace`。

- GCC 编译器将当前正在执行的函数的帧指针存储在寄存器 `s0` 中。在由 #ifndef \_\_ASSEMBLER\_\_ ... #endif 标记的部分中，将以下函数添加到 `kernel/riscv.h`：

```
static inline uint64
r_fp()
{
    uint64 x;
    asm volatile("mv %0, s0" : "=r" (x) );
    return x;
}
```

并在 `backtrace` 中调用此函数以读取当前帧指针。`r_fp()` 使用[内联汇编](https://gcc.gnu.org/onlinedocs/gcc/Using-Assembly-Language-with-C.html)来读取 `s0`。

- 这些[讲义笔记](https://pdos.csail.mit.edu/6.1810/2023/lec/l-riscv.txt)中有一张栈帧布局图。注意返回地址位于栈帧中帧指针的固定偏移（-8）处，而保存的帧指针位于帧指针的固定偏移（-16）处。

- 你的 `backtrace()` 需要一种方法来识别它何时到达最后一个栈帧并应当停止。一个有用的事实是：为每个内核栈分配的内存由单个页面对齐的页组成，因此给定内核栈的所有栈帧都在同一个页上。你可以使用 `PGROUNDDOWN(fp)`（参见 `kernel/riscv.h`）来确定帧指针所指向的页面。

一旦你的 backtrace 可以正常工作，请在 `kernel/printk.c` 的 `panic` 中调用它，以便内核发生 panic 时你可以看到内核的栈回溯。

### 报警机制 / Alarm (hard)

在本练习中，你将向 xv6 添加一个功能：在进程消耗 CPU 时间时定期向其发出警报。这对于想要限制其消耗 CPU 时间的计算密集型进程，或者想要在计算的同时执行某些周期性操作的进程可能会很有用。更广泛地说，你将实现一种原始形式的用户级中断/故障处理程序；例如，你可以使用类似的方法来处理应用程序中的缺页异常（page fault）。如果你的解决方案通过了 alarmtest 以及 'usertests -q'，则说明是正确的。

你应该添加一个新的 `sigalarm(interval, handler)` 系统调用。如果一个应用程序调用了 `sigalarm(n, fn)`，那么在程序消耗的每 `n` 个 CPU 时间“tick（时钟滴答）”之后，内核应该促使应用程序函数 `fn` 被调用。当 `fn` 返回时，应用程序应该从它离开的地方恢复执行。在 xv6 中，tick 是一个相当随意的度量时间单位，取决于硬件定时器产生中断的频率。如果应用程序调用 `sigalarm` 时传入 `interval = 0`，内核应停止生成周期性报警调用。

你会在你的 xv6 代码仓库中找到一个文件 `user/alarmtest.c`。将其添加到 Makefile 中。在你添加了 `sigalarm` 和 `sigreturn` 系统调用（见下文）之前，它将无法正常编译。

`alarmtest` 在 `test0` 中调用 `sigalarm(2, periodic)`，以请求内核每 2 个 tick 强制调用一次 `periodic()`，然后自旋等待一段时间。你可以在 user/alarmtest.asm 中查看 alarmtest 的汇编代码，这可能有助于调试。当 `alarmtest` 产生如下输出且 usertests -q 也能正常运行时，你的解决方案就是正确的：

```
$ alarmtest
test0 start
........alarm!
test0 passed
test1 start
...alarm!
..alarm!
...alarm!
..alarm!
...alarm!
..alarm!
...alarm!
..alarm!
...alarm!
..alarm!
test1 passed
test2 start
................alarm!
test2 passed
test3 start
test3 passed
$ usertests -q
...
ALL TESTS PASSED
$
```

完成后，你的解决方案只需几行代码，但要把它写正确可能有些棘手。我们将使用原始仓库中版本的 alarmtest.c 来测试你的代码。你可以修改 alarmtest.c 来辅助调试，但请确保在原始 alarmtest 下所有测试都能通过。

#### test0: 调用处理函数

首先通过修改内核以跳转到用户空间的报警处理函数，这将使 test0 打印 "alarm!"。先不用担心打印 "alarm!" 输出之后会发生什么；目前即使你的程序在打印 "alarm!" 之后崩溃也是可以的。

提示：

- 你需要修改 Makefile 以使 `alarmtest.c` 被编译为一个 xv6 用户程序。

- 在 `user/user.h` 中应该放入的正确声明为：

```
      int sigalarm(int ticks, void (*handler)());
      int sigreturn(void);
```

- 更新 user/usys.pl（用于生成 user/usys.S）、kernel/syscall.h 和 kernel/syscall.c，以允许 `alarmtest` 调用 sigalarm 和 sigreturn 系统调用。

- 目前，你的 `sys_sigreturn` 只需返回 0 即可。

- 你的 `sys_sigalarm()` 应该将报警间隔（alarm interval）和处理函数的指针存储在 `proc` 结构体（在 `kernel/proc.h` 中）的新字段中。

- 你需要记录自上次调用进程的报警处理函数以来已经过去了多少个 tick（或者距离下一次调用还剩下多少个 tick）；你也需要在 `struct proc` 中为此添加一个新字段。你可以在 `proc.c` 中的 `allocproc()` 里初始化这些 `proc` 字段。

- 每个 tick，硬件时钟都会产生一次中断，该中断在 `kernel/trap.c` 中的 `usertrap()` 里进行处理。

- 你只应在发生定时器中断时才处理进程的报警 tick；你需要类似这样的判断：

```
      if(which_dev == 2) ...
```

- 仅在进程具有未完成/待处理的时钟计时时才调用报警函数。请注意，用户报警函数的地址可能是 0（例如，在 user/alarmtest.asm 中，`periodic` 位于地址 0）。

- 你需要修改 `usertrap()`，以便在进程的报警间隔到期时，用户进程执行处理函数。当 RISC-V 上的 trap 返回到用户空间时，是什么决定了用户空间代码恢复执行时的指令地址？

- 如果让 qemu 仅使用一个 CPU，使用 gdb 查看 trap 会更容易，你可以通过运行以下命令来实现：

```
      make CPUS=1 qemu-gdb
```

- 如果 alarmtest 打印出了 "alarm!"，你就成功了。

#### test1/test2()/test3(): 恢复被中断的代码

很有可能 alarmtest 在打印 "alarm!" 之后在 test0 或 test1 中崩溃，或者 alarmtest（最终）打印 "test1 failed"，或者 alarmtest 在未打印 "test1 passed" 的情况下退出。要解决此问题，你必须确保当报警处理函数执行完毕后，控制流能够返回到最初被定时器中断打断的用户程序指令处。你必须确保寄存器的内容恢复到中断发生时的值，以便用户程序在报警后可以不受干扰地继续运行。最后，你应该在报警计数器每次触发后对其进行“重新装载 / 复位（re-arm）”，以便周期性地调用处理函数。

作为起点，我们已经为你做出了一个设计决策：用户报警处理函数在执行完毕后必须调用 `sigreturn` 系统调用。有关示例，请查看 `alarmtest.c` 中的 `periodic`。这意味着你可以在 `usertrap` 和 `sys_sigreturn` 中添加相互配合的代码，使用户进程在处理完报警后能够正确恢复运行。

提示：

- 你的解决方案将需要保存和恢复寄存器——为了正确恢复被中断的代码，你需要保存和恢复哪些寄存器？（提示：会有很多）。

- 当定时器触发时，让 `usertrap` 在 `struct proc` 中保存足够的状态，以便 `sigreturn` 可以正确返回到被中断的用户代码。

- 防止对处理函数的重入调用——如果一个处理函数尚未返回，内核不应该再次调用它。`test2` 测试了这一点。

- 确保恢复 a0。`sigreturn` 是一个系统调用，其返回值存储在 a0 中。

一旦你通过了 `test0`、`test1`、`test2` 和 `test3`，请运行 `usertests -q` 以确保你没有破坏内核的任何其他部分。

### 提交实验

#### 耗费时间

创建一个新文件 `time.txt`，并在其中写入一个整数，表示你在这个实验上花费的小时数。
`git add` 并 `git commit` 该文件。

#### 思考题回答

如果本次实验有思考题，请在 `answers-*.txt` 中写下你的回答。
`git add` 并 `git commit` 这些文件。

#### 提交

作业提交由 Gradescope 处理。
你将需要一个 MIT Gradescope 账号。
加入课程的邀请码（entry code）请参见 Piazza。
如果加入时需要更多帮助，请使用[此链接](https://help.gradescope.com/article/gi7gm49peg-student-add-course#joining_a_course_using_a_course_code)。

当你准备好提交时，运行 `make zipball`，
这将生成 `lab.zip`。
将此 zip 文件上传到对应的 Gradescope 作业中。

如果你运行 `make zipball` 时存在未提交的更改或未跟踪的文件，你将看到类似如下的输出：

```
 M hello.c
?? bar.c
?? foo.pyc
Untracked files will not be handed in.  Continue? [y/N]
```

检查上述内容，确保你的实验解答所需的所有文件都已被跟踪，即未列在以 `??` 开头的行中。
你可以使用 `git add {filename}` 让 `git` 跟踪你创建的新文件。

- 请运行 `make grade` 以确保你的代码通过了所有测试。
Gradescope 自动评分器将使用相同的评分程序为你的提交评分。
- 在运行 `make zipball` 之前提交所有修改过的源代码。
- 你可以在 Gradescope 上查看你的提交状态并下载已提交的代码。Gradescope 上的实验成绩即为你的最终实验成绩。

### 可选挑战练习

- 在 `backtrace()` 中打印函数名和行号，而不是数字地址（hard）。

---

<!-- source: https://pdos.csail.mit.edu/6.1810/2026/labs/cow.html -->

<a id="lab-copy-on-write-fork-for-xv6"></a>
## Lab: 写时复制 fork (Copy-on-Write Fork for xv6)

虚拟内存提供了一层间接引用（indirection）：内核可以通过将页表项（PTE）标记为无效或只读来拦截内存访问，从而引发缺页异常（page fault）；并且可以通过修改 PTE 来改变地址所映射的物理内存含义。计算机系统领域有一句名言：“任何计算机系统问题都可以通过增加一层间接引用来解决。”本实验将探索一个典型示例：写时复制 fork（copy-on-write fork）。

要开始本实验，请切换到 cow 分支：

```
$ git fetch
$ git checkout cow
$ make clean
```

### 问题背景

xv6 中的 fork() 系统调用会将父进程的所有用户空间内存复制到子进程中。如果父进程占用内存较大，复制操作可能会耗费很长时间。更糟糕的是，这些工作往往在很大程度上是被浪费的：子进程在 fork() 之后通常会紧接着调用 exec()，而 exec() 会丢弃复制的内存，通常连其中的大部分都未曾使用过。另一方面，如果父进程和子进程都使用某个复制的页面，并且其中一方或双方对其进行写入，那么复制才是真正必需的。

### 解决方案

你在实现写时复制（COW）fork() 时的目标是推迟物理内存页面的分配和复制，直到确实需要复制时才进行（如果有需要的话）。

COW fork() 仅为子进程创建一个页表，其中用户内存的 PTE 指向父进程的物理页。COW fork() 会将父进程和子进程中所有的用户 PTE 都标记为只读。当任一进程尝试写入这些 COW 页面之一时，CPU 将触发缺页异常（page fault）。内核缺页异常处理程序检测到这种情况后，会为发生异常的进程分配一个物理内存页，将原始页面的内容复制到新页中，并修改发生异常的进程中对应的 PTE 以指向新页，此时将该 PTE 标记为可写。当缺页异常处理程序返回时，用户进程就可以写入它自己的页面副本了。

COW fork() 使得释放实现用户内存的物理页变得稍微复杂了一些。一个给定的物理页可能被多个进程的页表所引用，并且只有当最后一个引用消失时才应该被释放。在像 xv6 这样简单的内核中，这种簿记（bookkeeping）相对直接，但在生产级内核中要正确处理这一点可能会非常困难；例如，参见 [Patching until the COWs come home](https://lwn.net/Articles/849638/)。

### 实现写时复制 fork (hard)

你的任务是在 xv6 内核中实现写时复制 fork。如果修改后的内核能够成功运行 cowtest 和 'usertests -q' 程序，则表示你已完成本实验。

为了帮助你测试实现，我们提供了一个名为 cowtest 的 xv6 程序（源码位于 user/cowtest.c）。cowtest 运行多项测试，但在未修改的 xv6 上连第一项测试都会失败。因此，一开始你会看到：

```
$ cowtest
simple: fork() failed
$
```

“simple” 测试分配了超过一半的可用物理内存，然后执行 fork()。fork 失败是因为没有足够的空闲物理内存来为子进程提供父进程内存的完整副本。

当你完成实现后，你的内核应该通过 cowtest 和 usertests -q 中的所有测试。即：

```
$ cowtest
simple: ok
simple: ok
three: ok
three: ok
three: ok
file: ok
forkfork: ok
ALL COW TESTS PASSED
$ usertests -q
...
ALL TESTS PASSED
$
```

以下是一个合理的实施计划：

1. 修改 uvmcopy()，将父进程的物理页映射到子进程中，而不是分配新页面。对于设置了 `PTE_W` 的页面，清除子进程和父进程 PTE 中的 `PTE_W` 标志位。

2. 修改 vmfault() 以识别缺页异常。当在原本可写的 COW 页面上发生写缺页异常时，使用 kalloc() 分配一个新页面，将旧页面的内容复制到新页面，并将新页面安装到 PTE 中且设置 `PTE_W` 标志位。原本就是只读的页面（未映射 `PTE_W`，例如代码段 text segment 中的页面）应保持只读并在父子进程之间共享；试图写入此类页面的进程应该被杀死（killed）。

3. 确保每个物理页在最后一个指向它的 PTE 引用消失时才被释放——但在那之前绝不能释放。实现这一目标的一个好方法是为每个物理页维护一个“引用计数”（reference count），记录引用该物理页的用户页表数量。当 `kalloc()` 分配一个页面时，将其引用计数设置为 1。当 fork 导致子进程共享该页面时增加该页面的引用计数，而每当有进程从其页表中删除该页面时减少该页面的引用计数。只有当物理页的引用计数为零时，`kfree()` 才应将其放回空闲链表（free list）。可以将这些计数保存在一个固定大小的整数数组中。你需要设计一个方案来确定如何对该数组进行索引以及如何选择其大小。例如，你可以使用页面的物理地址除以 4096 来索引数组，并使数组的元素数量等于 `kalloc.c` 中 `kinit()` 放入空闲链表的任意页面的最高物理地址除以 4096（或直接等于最高物理地址）。你可以随意修改 kalloc.c（例如 `kalloc()` 和 `kfree()`）来维护引用计数。

4. 修改 copyout()，使其在遇到 COW 页面时采用与缺页异常相同的处理机制。

提示

- 为每个 PTE 记录它是否是 COW 映射可能会很有用。你可以使用 RISC-V PTE 中的 RSW（reserved for software，软件保留）位来实现这一点。

- `usertests -q` 探索了 `cowtest` 未测试到的场景，因此别忘了检查两者是否都能通过所有测试。

- `kernel/riscv.h` 末尾提供了一些有用的页表标志位宏和定义。

- 如果发生 COW 缺页异常且没有空闲内存，则该进程应该被杀死。

### 提交实验

#### 耗费时间

创建一个新文件 `time.txt`，并在其中写入一个整数，表示你在该实验上花费的小时数。使用 `git add` 和 `git commit` 提交该文件。

#### 思考题回答

如果本实验包含思考题，请将你的答案写在 `answers-*.txt` 中。使用 `git add` 和 `git commit` 提交这些文件。

#### 提交

作业提交由 Gradescope 处理。你需要一个 MIT Gradescope 账号。加入课程的邀请码请查看 Piazza。如果加入课程需要更多帮助，请使用[此链接](https://help.gradescope.com/article/gi7gm49peg-student-add-course#joining_a_course_using_a_course_code)。

当你准备好提交时，运行 `make zipball`，这将生成 `lab.zip`。将此 zip 文件上传到对应的 Gradescope 作业中。

如果你运行 `make zipball` 时存在未提交的更改或未跟踪的文件，你将看到类似于以下内容的输出：

```
 M hello.c
?? bar.c
?? foo.pyc
Untracked files will not be handed in.  Continue? [y/N]
```

检查上述输出行，确保实验解决方案所需的所有文件都已被跟踪，即未列在以 `??` 开头的行中。你可以使用 `git add {filename}` 让 `git` 跟踪你创建的新文件。

- 请运行 `make grade` 以确保你的代码通过所有测试。Gradescope 自动评分程序将使用相同的评分程序为你的提交评分。
- 在运行 `make zipball` 之前，请提交所有修改过的源代码。
- 你可以在 Gradescope 上查看提交状态并下载已提交的代码。Gradescope 上的实验成绩即为你的最终实验成绩。

### 可选挑战练习

- 测量你的 COW 实现减少了多少 xv6 复制的字节数以及分配的物理页数。寻找并利用机会进一步减少这些数值。

---

<!-- source: https://pdos.csail.mit.edu/6.1810/2026/labs/lock.html -->

<a id="lab-locks"></a>
## Lab: 锁 (locks)

在本次实验中，你将积累重新设计代码以提高并行性的经验。在多核机器上，并行性较差的一个常见表现是锁竞争（lock contention）过高。提高并行性通常涉及同时修改数据结构和加锁策略，以减少锁竞争。你将在 xv6 内存分配器中实践这一点，并为内核添加一个读写锁（readers/writers lock）。

在编写代码之前，请务必阅读 [xv6 书籍](https://mit-pdos.github.io/xv6-riscv-book/) 中的以下章节：


- 第 7 章：“锁（Locking）”及相应代码。


- 第 3.5 节：“代码：物理内存分配器（Code: Physical memory allocator）”



```
  $ git fetch
  $ git checkout lock
  $ make clean
```

### 内存分配器 (moderate)

程序 `user/kalloctest` 用于对 xv6 的内存分配器进行压力测试：三个进程增长和收缩它们的地址空间，从而导致大量调用 `kalloc` 和 `kfree`。`kalloc` 和 `kfree` 会获取 `kmem.lock`。`kalloctest` 会打印（以 "#test-and-set" 显示）在 `acquire` 中因试图获取另一个核心已持有的锁而进行的循环迭代次数，这包括 `kmem` 锁以及其他几个锁。`acquire` 中的循环迭代次数是对锁竞争程度的粗略衡量。在开始实验之前，`kalloctest` 的输出类似于如下所示：

```
$ kalloctest
start test1
test1 results:
--- lock kmem stats
lock: kmem: #test-and-set 109387 #acquire() 433062
--- top 5 contended locks:
lock: proc: #test-and-set 175682 #acquire() 269903
lock: proc: #test-and-set 134313 #acquire() 269902
lock: virtio_disk: #test-and-set 114002 #acquire() 168
lock: kmem: #test-and-set 109387 #acquire() 433062
lock: proc: #test-and-set 51770 #acquire() 269904
tot= 109387
test1 FAIL
start test2
total free number of pages: 32465 (out of 32768)
..........
test2 OK
start test3
..........child done 10000

test3 OK
start test4
............................child done 100000
.child done 100000
.child done 100000
--- lock kmem stats
lock: kmem: #test-and-set 501926 #acquire() 3129957
--- top 5 contended locks:
lock: wait_lock: #test-and-set 17670749 #acquire() 40004
lock: proc: #test-and-set 2471506 #acquire() 2552213
lock: kmem: #test-and-set 501926 #acquire() 3129957
lock: proc: #test-and-set 305810 #acquire() 2000185
lock: proc: #test-and-set 181696 #acquire() 1130037
tot= 501926
test4 FAIL m 153305 n 501926
$
```

你看到的计数值可能与这里显示的有所不同，争用最严重的前 5 个锁的顺序也可能不同。

`acquire` 会为每个锁维护调用该锁的 `acquire` 的次数，以及在 `acquire` 中的循环试图设置锁但失败的次数。`kalloctest` 会调用一个系统调用，让内核打印出 kmem 锁（本实验的重点）以及争用最严重的 5 个锁的这些计数值。如果存在锁竞争，`acquire` 的循环迭代次数将会很大。该系统调用会返回 kmem 锁的循环迭代次数之和。

对于本次实验，你必须使用一台空闲的专用多核机器。如果你使用的机器同时在运行其他任务，`kalloctest` 打印的计数将毫无意义。你可以使用专用的 Athena 工作站或自己的笔记本电脑，但不要使用拨号机器（dialup machine）。

`kalloctest` 中产生锁竞争的根本原因是 `kalloc()` 只有一个空闲链表（free list），由单个锁保护。为了消除锁竞争，你必须重新设计内存分配器，避免使用单一的锁和链表。其基本思想是为每个 CPU 维护一个空闲链表，每个链表都有自己的锁。由于每个 CPU 操作的是不同的链表，因此不同 CPU 上的分配和释放操作可以并行运行。主要的挑战在于处理某个 CPU 的空闲链表为空，但另一个 CPU 的链表仍有空闲内存的情况；在这种情况下，该 CPU 必须从其他 CPU 的空闲链表中“窃取”（steal）一部分内存。窃取操作可能会引入锁竞争，但这种情况希望并不频繁。

你的任务是实现每个 CPU 独立的空闲链表，并在某个 CPU 的空闲链表为空时进行窃取。你必须为所有锁赋予以前缀 "kmem" 开头的名称。也就是说，你应该对你的每个锁调用 `initlock`，并传入一个以 "kmem" 开头的名称。运行 `kalloctest` 来检查你的实现是否减少了锁竞争。要检查它是否仍能分配所有内存，请运行 `usertests sbrkmuch`。你的输出将类似于下面所示，kmem 锁上的总竞争大幅减少，尽管具体的数字会有所不同。请确保 `usertests -q` 中的所有测试均通过。`make grade` 应该显示 `kalloctest` 测试通过。

```
$ kalloctest
start test1
test1 results:
--- lock kmem stats
lock: kmem: #test-and-set 0 #acquire() 117911
lock: kmem: #test-and-set 0 #acquire() 169464
lock: kmem: #test-and-set 0 #acquire() 145786
--- top 5 contended locks:
lock: virtio_disk: #test-and-set 93747 #acquire() 183
lock: proc: #test-and-set 44010 #acquire() 526316
lock: proc: #test-and-set 24347 #acquire() 526309
lock: wait_lock: #test-and-set 11726 #acquire() 12
lock: pr: #test-and-set 4579 #acquire() 5
tot= 0
test1 OK
start test2
total free number of pages: 32463 (out of 32768)
..........
test2 OK
start test3
..........child done 10000

test3 OK
start test4
..........child done 100000
--- lock kmem stats
lock: kmem: #test-and-set 3673 #acquire() 827384
lock: kmem: #test-and-set 3449 #acquire() 1215152
lock: kmem: #test-and-set 1924 #acquire() 1236349
lock: kmem: #test-and-set 0 #acquire() 1014
lock: kmem: #test-and-set 0 #acquire() 1014
lock: kmem: #test-and-set 0 #acquire() 1014
lock: kmem: #test-and-set 0 #acquire() 1014
lock: kmem: #test-and-set 0 #acquire() 1014
--- top 5 contended locks:
lock: wait_lock: #test-and-set 39121537 #acquire() 40020
lock: proc: #test-and-set 6853704 #acquire() 1672258
lock: proc: #test-and-set 214194 #acquire() 1614201
lock: uart: #test-and-set 195773 #acquire() 1459
lock: virtio_disk: #test-and-set 93747 #acquire() 183
tot= 9046

test4 OK
$ usertests sbrkmuch
usertests starting
test sbrkmuch: OK
ALL TESTS PASSED
$ usertests -q
...
ALL TESTS PASSED
$
```

提示 (Hints)

- 你可以使用 `kernel/param.h` 中的常量 `NCPU`。


- 让 `freerange` 将所有空闲内存分配给运行 `freerange` 的 CPU。


- 函数 `cpuid` 返回当前核心编号，但只有在中断关闭时调用它并使用其结果才是安全的。你应该使用 `push_off()` 和 `pop_off()` 来关闭和开启中断。


- 查看 `kernel/sprintf.c` 中的 `snprintf` 函数以获取字符串格式化的思路。不过，将所有锁都直接命名为 "kmem" 也是可以的。


- （可选）使用 xv6 的竞态检测器（race detector）运行你的解决方案：


```
  	$ make clean
  	$ make KCSAN=1 qemu
  	$ kalloctest
  	  ..

```


`kalloctest` 可能会失败，但你不应该看到任何数据竞争（races）。如果 xv6 的竞态检测器检测到竞态，它将打印两个调用栈回溯（stack traces），类似于以下形式描述竞争：


```
  	 == race detected ==
  	 backtrace for racing load
  	 0x000000008000ab8a
  	 0x000000008000ac8a
  	 0x000000008000ae7e
  	 0x0000000080000216
  	 0x00000000800002e0
  	 0x0000000080000f54
  	 0x0000000080001d56
  	 0x0000000080003704
  	 0x0000000080003522
  	 0x0000000080002fdc
  	 backtrace for watchpoint:
  	 0x000000008000ad28
  	 0x000000008000af22
  	 0x000000008000023c
  	 0x0000000080000292
  	 0x0000000080000316
  	 0x000000008000098c
  	 0x0000000080000ad2
  	 0x000000008000113a
  	 0x0000000080001df2
  	 0x000000008000364c
  	 0x0000000080003522
  	 0x0000000080002fdc
  	 ==========

```


在你的操作系统上，可以通过将栈回溯（backtrace）剪切并粘贴到 `addr2line` 中，将其转换为带有行号的函数名称：


```
  	 $ riscv64-linux-gnu-addr2line -e kernel/kernel
  	 0x000000008000ab8a
  	 0x000000008000ac8a
  	 0x000000008000ae7e
  	 0x0000000080000216
  	 0x00000000800002e0
  	 0x0000000080000f54
  	 0x0000000080001d56
  	 0x0000000080003704
  	 0x0000000080003522
  	 0x0000000080002fdc
  	ctrl-d
  	kernel/kcsan.c:157
          kernel/kcsan.c:241
          kernel/kalloc.c:174
          kernel/kalloc.c:211
          kernel/vm.c:255
          kernel/proc.c:295
          kernel/sysproc.c:54
          kernel/syscall.c:251

```


你并不被强制要求运行竞态检测器，但你可能会发现它很有帮助。注意，竞态检测器会显著降低 xv6 的运行速度，因此在运行 `usertests` 时你可能不想启用它。



### 读写锁 (moderate)

本实验的这部分内容独立于前半部分；无论你是否完成了前半部分，都可以进行这部分实验（并使测试通过）。

考虑 xv6 的 `sys_pause` 和 `sys_uptime` 函数，它们会读取全局变量 `ticks`。因为该变量可能会被 `clockintr` 并发更新，所以这两个函数在读取 `ticks` 之前会获取 `tickslock` 自旋锁。重要的是，这防止了 `clockintr` 并发修改 `ticks`，但这同时也阻止了多个核心同时读取 `ticks`——而同时读取本应是完全没有问题的。在后一种情况下，自旋锁不必要地降低了性能。

解决该问题的常见方案是使用读写锁（read-write lock）。读写锁引入了两种持锁者的概念：读者（readers）和写者（writers）。在同一时刻最多只能有一个写者（当有写者时不能有读者），但在同一时刻可以有多个读者（只要没有写者）。典型的读写锁 API 如下所示（见 `kernel/defs.h`）：

```
void            initrwlock(struct rwspinlock*);
void            read_acquire(struct rwspinlock*);
void            read_release(struct rwspinlock*);
void            write_acquire(struct rwspinlock*);
void            write_release(struct rwspinlock*);
```

读写锁可能出现的一个微妙问题是：如果有大量的读者，写者可能永远没有机会运行。换句话说，即使读者不断获取和释放锁，但在任何时刻读者数量都从未归零，因此写者可能永远无法获取到锁。为了解决这个问题，读写锁通常会实现写者优先（writer priority）机制：一旦有写者尝试获取锁，后续的读者必须等待，直到该写者成功获取并释放锁（当然，在允许该写者获取锁之前，也必须等待当前已存在的读者释放锁）。

你的 `read_acquire` 实现绝不能等待另一个持有读锁、或者正在获取/释放读锁的 CPU。（该属性在技术上称为“无等待 (wait-free)”）。这意味着你的实现不能通过获取自旋锁来实现读写锁——否则，一个想要获取读锁的核心可能会不得不等待其他同样在获取读锁的核心。相反，你应该直接使用原子操作。

在 xv6 中实现读写自旋锁，遵循上述 API 和语义。确保读者不会让写者饥饿：如果有任何处于等待中的写者（pending writers），则后续读者不能再获取锁。



你需要在 `kernel/spinlock.c` 中补全读写自旋锁 API 的桩函数，并且可能需要修改 `kernel/spinlock.h` 中 `struct rwspinlock` 的定义。



完成后，通过运行 `rwlktest` 来测试你的 rwspinlock 实现。你应该看到类似于如下的输出：

```
$ rwlktest
rwspinlock_test: step 1: initrwlock
rwspinlock_test: step 2: concurrent read_acquire
rwspinlock_test: step 3: concurrent read_release
rwspinlock_test: step 4: wait-free read acquire/release
rwspinlock_test: step 5: prepare read_acquire for writer priority test
rwspinlock_test: step 6: writer priority test
rwspinlock_test: step 7: checking for concurrent readers/writers
rwspinlock_test: step 8: checking for concurrent writers
rwspinlock_test: step 9: acquiring multiple locks
rwspinlock_test: step 10: releasing multiple locks
rwspinlock_test: step 11: prepare read_acquire for multiple writer priority test
rwspinlock_test: step 12: multiple writer priority test
...
rwspinlock_test: step 29: prepare read_acquire for multiple writer priority test
rwspinlock_test: step 30: multiple writer priority test
rwspinlock_test: step 31: done
rwspinlock_test(1): 0
rwspinlock_test(0): 0
rwspinlock_test(2): 0
rwspinlock_test(3): 0
rwlktest: 4/4 CPUs succeeded
$
```

请确保 `usertests -q` 依然能够通过。完成后，`make grade` 应该通过所有测试。

提示 (Hints)

- 首先看一下 `kernel/spinlock.c` 中的 `sys_rwlktest`；你应该能够分阶段测试你的实现。


- 注意可能存在的交错执行（interleavings）。例如，如果一个读者看到当前没有等待中的写者，并想要获取该锁进行读取，你如何确认此时获取锁仍然是安全的？


- 阅读 GCC 内建原子操作函数可能会有所帮助；参见 [https://gcc.gnu.org/onlinedocs/gcc/\_005f\_005fatomic-Builtins.html](https://gcc.gnu.org/onlinedocs/gcc/_005f_005fatomic-Builtins.html)。


### 提交实验

#### 耗费时间

创建一个新文件 `time.txt`，并在其中写入一个整数，表示你在该实验上花费的小时数。使用 `git add` 和 `git commit` 提交该文件。

#### 思考题回答

如果本次实验有思考题，请在 `answers-*.txt` 中写下你的回答。使用 `git add` 和 `git commit` 提交这些文件。

#### 提交

作业提交由 Gradescope 处理。你将需要一个 MIT Gradescope 账号。加入课程的邀请码请参见 Piazza。如果需要更多加入帮助，请使用[此链接](https://help.gradescope.com/article/gi7gm49peg-student-add-course#joining_a_course_using_a_course_code)。

准备提交时，运行 `make zipball`，这将生成 `lab.zip`。将此 zip 文件上传到对应的 Gradescope 作业中。

如果你运行 `make zipball` 时存在未提交的更改或未跟踪的文件，你将看到类似于如下的输出：

```
 M hello.c
?? bar.c
?? foo.pyc
Untracked files will not be handed in.  Continue? [y/N]
```

检查上述内容，确保你的实验解决方案所需的所有文件都已被跟踪，即没有列在以 `??` 开头的行中。你可以使用 `git add {文件名}` 让 `git` 跟踪你创建的新文件。

- 请运行 `make grade` 确保你的代码通过所有测试。Gradescope 自动评分器将使用相同的评分程序为你的提交评分。
- 在运行 `make zipball` 之前提交所有修改过的源代码。
- 你可以在 Gradescope 上查看提交状态并下载已提交的代码。Gradescope 上的实验成绩即为你的最终实验成绩。

---

<!-- source: https://pdos.csail.mit.edu/6.1810/2026/labs/net.html -->

<a id="lab-networking"></a>
## Lab: 网络 (networking)

在本实验中，你将为网络接口卡（NIC，即网卡）编写一个 xv6 设备驱动程序，然后编写以太网/IP/UDP 协议处理栈的接收部分。

获取本实验的 xv6 源码并检出（checkout）`net` 分支：

```
  $ git fetch
  $ git checkout net
  $ make clean
```

### 背景知识

在编写代码之前，你可能会发现复习 [xv6 书籍](https://mit-pdos.github.io/xv6-riscv-book/) 中的“第 6 章：中断与设备驱动程序（Chapter 6: Interrupts and device drivers）”很有帮助。

你将使用名为 Tulip（或 DEC 21143）的网络设备来处理网络通信。对于 xv6（以及你编写的驱动程序）来说，Tulip 看起来就像是连接到真实以太网局域网（LAN）的真实硬件设备。实际上，你的驱动程序与之交互的 Tulip NIC 是由 QEMU 提供的仿真设备，连接到同样由 QEMU 仿真的局域网中。在这个仿真的 LAN 上，xv6（“客户机 / guest”）的 IP 地址为 10.0.2.15。QEMU 安排运行 QEMU 的计算机（“宿主机 / host”）以 IP 地址 10.0.2.2 出现在该 LAN 上。当 xv6 使用 Tulip NIC 向 10.0.2.2 发送数据包时，QEMU 会将该数据包传递给宿主机上的相应应用程序。

你将使用 QEMU 的“用户模式网络栈（user-mode network stack）”。QEMU 的文档在 [此处](https://wiki.qemu.org/Documentation/Networking#User_Networking_.28SLIRP.29) 提供了有关用户模式协议栈的更多信息。我们已经更新了 Makefile，以启用 QEMU 的用户模式网络栈和 Tulip 网卡仿真。

Makefile 配置了 QEMU，使其将所有传入和传出的数据包记录到实验目录中的 `packets.pcap` 文件中。查看这些记录可能有助于确认 xv6 是否正在发送和接收你所期望的数据包。要显示记录的数据包：

```
tcpdump -XXnr packets.pcap
```

我们为本实验向 xv6 代码仓库中添加了一些文件。你应该将 Tulip 驱动代码添加到 `kernel/tulip.c` 中。`kernel/net.c` 和 `kernel/net.h` 包含一个简单的网络栈，实现了 [IP](https://en.wikipedia.org/wiki/Internet_Protocol)、[UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol) 和 [ARP](https://en.wikipedia.org/wiki/Address_Resolution_Protocol) 协议；`net.c` 拥有供用户进程发送 UDP 数据包的完整代码，但缺少大部分用于接收数据包并将其传递到用户空间的代码。最后，`kernel/pci.c` 包含在 xv6 启动时在 PCI 总线上搜索 Tulip 网卡的代码。

该图总结了我们提供的代码与你将编写的代码之间的关系：

![](https://pdos.csail.mit.edu/6.1810/2026/labs/net-layers.svg)

### 第一部分: 网卡驱动 / NIC (hard)

你的任务是在 `kernel/tulip.c` 中实现一个 Tulip 驱动程序，使其能够让 Tulip 发送和接收数据包。当 `make grade` 显示你的解决方案通过了 "txone" 和 "rxone" 测试时，你就完成了这部分工作。

你将需要参考 Tulip 的 [硬件参考手册](https://pdos.csail.mit.edu/6.1810/2026/readings/21143.pdf)。在开始实验之前阅读以下章节，并在编码时查阅它们的详细信息：



- 1.1（引言 / introduction）

- 3.2（控制与状态寄存器 / control and status registers）

- 4.2（DMA 描述符与设置帧 / DMA descriptors and the setup frame）

- 4.3.4（中断 / interrupts）

- 4.3.6（接收 / receiving）

- 4.3.7（发送 / transmitting）


你应该忽略第 2、3.1、5、6、7、8 节以及附录。

Tulip 拥有控制与状态寄存器（CSR），软件使用它们来初始化 Tulip 并控制其行为；手册的第 3.2 节对这些进行了描述。我们提供的 `pci.c` 将 Tulip 的 CSR 映射到内核内存中，并将 CSR0 的地址传递给 `tulip_init()`。你的驱动程序需要使用 CSR1、CSR2、CSR3、CSR4、CSR5、CSR6 和 CSR7，而不需要使用其他寄存器。

Tulip 使用 DMA（直接内存访问）从 RAM 中读取传出数据包，并将传入数据包复制到 RAM 中以便软件进行处理。为了实现高效的批处理，Tulip 允许驱动程序向其提供多个待发送的数据包，以及多个可供 Tulip 复制所接收数据包的内存区域。驱动程序使用发送或接收描述符来描述这些数据包缓冲区中的每一个，描述符中包含缓冲区的内存地址、长度和状态，详见 Tulip 手册的第 4.2 节。你可以将 Tulip 配置为将固定大小的描述符数组用作环形队列，这样在发送或接收到最后一个描述符后，Tulip 会回绕到数组的第一个描述符。

#### 第一步: 初始化

修改 `tulip.c` 中的 `tulip_init()` 以初始化 Tulip 硬件。以下是你需要做的事情的大致轮廓；上面指出的手册章节包含具体细节。

定义两个遵循手册图 4-7 和图 4-2 中发送和接收描述符布局的 C 结构体类型。最简单的方法是让每个结构体包含四个 `unsigned int`（分别对应 RDES0..3 和 TDES0..3）。然后，将发送描述符数组和接收描述符数组定义为全局变量。大小为 4 的数组即可正常工作。你不需要使用 TDES3 或 RDES3。

初始化接收描述符数组中的每个描述符。将 RDES2 设置为由 `kalloc()` 返回的缓冲区。将 RDES1 设置为 1020（长度）。将 OWN 位设置为 1。

将 CSR3 设置为接收描述符数组的地址，将 CSR4 设置为发送描述符数组的地址。

设置 CSR7 以产生正常（Normal）、接收（Receive）和发送（Transmit）中断。

设置 CSR6 中的第 25 位，以及 ST、PR 和 SR 位。

#### 第二步: 发送

当 `net.c` 中的网络栈需要发送数据包时，它会调用 `tulip_xmit()`，并传入一个指向保存待发送数据包的缓冲区的指针；`net.c` 使用 `kalloc()` 分配该缓冲区。你的发送代码必须将指向数据包数据的指针放入发送环中的某个描述符中。阅读手册的第 4.2.2 节，了解如何将数据包放入发送描述符并指示 Tulip 发送它。

`tulip_xmit()` 不应该阻塞：在将数据包放入发送 DMA 环之后它就应该返回。

你必须确保每个缓冲区最终都会传递给 `kfree()`，但必须在 Tulip 完成数据包发送之后。

完成后，你可以按如下方式测试你的发送代码。在一个窗口（在 xv6 外部）中运行 `python3 nettest.py txone`，并在另一个窗口中的 xv6 内运行 `nettest txone`，该命令会发送一个单数据包。如果一切顺利，这两个窗口应如下所示：

```
$ nettest txone
txone: sending one packet
```

```
$ python3 nettest.py txone
tx: listening for a UDP packet
txone: OK
```

随后 `tcpdump -XXnr packets.pcap` 应该会产生类似如下的输出：

```
reading from file packets.pcap, link-type EN10MB (Ethernet)
21:27:31.688123 IP 10.0.2.15.2000 > 10.0.2.2.25603: UDP, length 5
        0x0000:  5255 0a00 0202 5254 0012 3456 0800 4500  RU....RT..4V..E.
        0x0010:  0021 0000 0000 6411 3ebc 0a00 020f 0a00  .!....d.>.......
        0x0020:  0202 07d0 6403 000d 0000 7478 6f6e 65    ....d.....txone
```

你还应该通过在一个窗口中运行 `python3 nettest.py tx32`，然后在 xv6 内运行 `nettest tx32`，来测试驱动程序发送多个数据包的能力。在第一个窗口中你应该会看到：

```
$ python3 nettest.py tx32
tx: waiting for 32 UDP packets...
tx: OK
```

#### 第三步: 接收

你的初始化代码应该已经配置了 Tulip 在接收到数据包时产生中断。这些中断到达 IRQ 33。在 `tulip.c` 中定义一个中断处理函数，并修改 `trap.c` 中的 `devintr()`，使其在 irq 为 33 时调用你的处理程序。

你的中断处理程序应该清除 CSR5 中的中断状态标志位。由于 Tulip 可能会对成批到达的多个数据包产生单个中断，因此你的处理程序应该扫描接收描述符数组，查找 Tulip 已通过 DMA 复制到内存中的数据包。第 4.2 节描述了你在接收描述符中会发现的内容。

你的处理程序应该通过调用 `net_rx()` 将每个到达的数据包传递给网络栈（在 `net.c` 中）。`net_rx()` 会 `kfree()` 该数据包。随后处理程序应该使用 `kalloc()` 分配一个新缓冲区并将其放入描述符中，以便当 Tulip 再次到达接收环中的该位置时，能够找到一个新鲜的缓冲区来通过 DMA 存入新数据包。

你的处理程序应该在最后将 CSR2 设置为 1；参见第 3.2.2.3 节。

要测试接收，请在一个窗口中启动 xv6，然后在另一个窗口中运行 `python3 nettest.py rxone`。`nettest.py rxone` 会向 xv6 发送两个数据包：一个 [ARP](https://en.wikipedia.org/wiki/Address_Resolution_Protocol) 请求，随后是一个 UDP/IP 数据包。`net.c` 包含检测 ARP 请求并调用 `tulip_xmit()` 发送 ARP 应答的代码。在 xv6 窗口中，你应该会看到：

```
init: starting sh
$ arp_rx: received an ARP packet
ip_rx: received an IP packet
.
```

在外部窗口中：

```
$ python3 nettest.py rxone
txone: sending one UDP packet
```

如果一切顺利，`tcpdump -XXnr packets.pcap` 应该会产生类似如下的输出：

```
reading from file packets.pcap, link-type EN10MB (Ethernet)
21:29:16.893600 ARP, Request who-has 10.0.2.15 tell 10.0.2.2, length 28
        0x0000:  ffff ffff ffff 5255 0a00 0202 0806 0001  ......RU........
        0x0010:  0800 0604 0001 5255 0a00 0202 0a00 0202  ......RU........
        0x0020:  0000 0000 0000 0a00 020f                 ..........
21:29:16.894543 ARP, Reply 10.0.2.15 is-at 52:54:00:12:34:56, length 28
        0x0000:  5255 0a00 0202 5254 0012 3456 0806 0001  RU....RT..4V....
        0x0010:  0800 0604 0002 5254 0012 3456 0a00 020f  ......RT..4V....
        0x0020:  5255 0a00 0202 0a00 0202                 RU........
21:29:16.902656 IP 10.0.2.2.61350 > 10.0.2.15.2000: UDP, length 3
        0x0000:  5254 0012 3456 5255 0a00 0202 0800 4500  RT..4VRU......E.
        0x0010:  001f 0000 0000 4011 62be 0a00 0202 0a00  ......@.b.......
        0x0020:  020f efa6 07d0 000b fdd6 7879 7a         ..........xyz
```

为了测试你的驱动程序能够连续接收多个数据包，请在一个窗口中启动 xv6，在另一个窗口中运行 `python3 nettest.py rx32`。在 xv6 窗口中，你应该会看到：

```
init: starting sh
$ arp_rx: received an ARP packet
ip_rx: received an IP packet
................................
```

Tulip 驱动程序每向 `net_rx()` 递交一个 IP 数据包，`net.c` 就会打印一个点；一共应该有 32 个点。

##### Tulip 提示

你可以使用 QEMU 的 `--trace` 选项让 QEMU 的 Tulip 仿真器打印跟踪（调试）信息。实现这一点的一个简单方法是将以下一行或多行添加到 xv6 的 Makefile 中：

```
QEMUOPTS += --trace 'tulip_reg_write'
QEMUOPTS += --trace 'tulip_reg_read'
QEMUOPTS += --trace 'tulip_descriptor'
QEMUOPTS += --trace 'tulip_receive'
QEMUOPTS += --trace 'tulip_tx_state'
QEMUOPTS += --trace 'tulip_rx_state'
QEMUOPTS += --trace 'tulip_irq'
QEMUOPTS += --trace 'tulip_*'
```

一旦 `make grade` 显示前三个测试通过，你就可以进入本实验的下一部分：

```
$ make grade
...
== Test   nettest: txone ==
  nettest: txone: OK
== Test   nettest: arp_rx ==
  nettest: arp_rx: OK
== Test   nettest: ip_rx ==
  nettest: ip_rx: OK
```

### 第二部分: UDP 接收 (moderate)

UDP（用户数据报协议 / User Datagram Protocol）允许不同互联网主机上的用户进程交换独立的数据包（数据报）。UDP 位于 IP 之上。用户进程通过指定一个 32 位的 IP 地址来指明它想要将数据包发送到哪个主机。每个 UDP 数据包包含一个源端口号和一个目的端口号；进程可以请求接收发送到特定端口号的数据包，也可以在发送时指定目的端口号。因此，不同主机上的两个进程如果知道彼此的 IP 地址以及各自正在监听的端口号，就可以通过 UDP 进行通信。例如，Google 在 IP 地址为 8.8.8.8 的主机上运行着一个 DNS 域名服务器，监听 UDP 端口 53。

在本次任务中，你将向 `kernel/net.c` 添加代码以接收 UDP 数据包、对其进行排队，并允许用户进程读取它们。`net.c` 中已经包含了用户进程发送 UDP 数据包所需的代码（除了由你提供的 `tulip_xmit()` 之外）。

你的任务是补全 `kernel/net.c` 中 `ip_rx()`、`sys_recv()` 和 `sys_bind()` 的实现。当 `make grade` 显示你的解决方案通过了所有测试时，你就完成了本实验。

你可以通过在一个窗口中启动 `python3 nettest.py grade`，然后在另一个窗口中的 xv6 内运行 `nettest grade`，来运行与 `make grade` 相同的测试。如果一切顺利，你应该在第一个（xv6 外部）窗口中看到：

```
$ python3 nettest.py grade
txone: OK
rxone: sending one UDP packet
```

在 xv6 窗口中看到：

```
$ nettest grade
txone: sending one packet
arp_rx: received an ARP packet
ip_rx: received an IP packet
ping0: starting
ping0: OK
ping1: starting
ping1: OK
ping2: starting
ping2: OK
ping3: starting
ping3: OK
dns: starting
DNS arecord for pdos.csail.mit.edu. is 128.52.129.126
dns: OK
free: OK
```

本实验针对 UDP 的系统调用 API 规范如下：

- `send(short sport, int dst, short dport, char *buf, int len)`:
该系统调用向 IP 地址为 `dst` 的主机上监听端口 `dport` 的进程发送一个 UDP 数据包。该数据包的源端口号将为 `sport`（该端口号会报告给接收进程，以便其向发送方回复）。UDP 数据包的内容（“有效载荷 / payload”）将是地址 `buf` 处的 `len` 个字节。成功时返回值为 0，失败时返回 -1。

- `recv(short dport, int *src, short *sport, char *buf, int maxlen)`:
该系统调用返回到达且目的端口为 `dport` 的 UDP 数据包的有效载荷。如果在调用 `recv()` 之前已经有一个或多个数据包到达，它应该立即返回最早等待的数据包。如果没有数据包在等待，`recv()` 应该等待，直到发往 `dport` 的数据包到达。对于给定端口，`recv()` 应该按照到达顺序看到到达的数据包。`recv()` 将数据包的 32 位源 IP 地址复制到 `*src`，将数据包的 16 位 UDP 源端口号复制到 `*sport`，将数据包的 UDP 有效载荷中最多 `maxlen` 个字节复制到 `buf`，并从队列中移除该数据包。该系统调用返回复制的 UDP 有效载荷的字节数，如果出错则返回 -1。

- `bind(short port)`:
进程在调用 `recv(port, ...)` 之前应该先调用 `bind(port)`。如果到达的 UDP 数据包的目的端口尚未传递给 `bind()`，则 `net.c` 应该丢弃该数据包。设置此系统调用的原因是为了初始化 `net.c` 所需的任何数据结构，以便为后续的 `recv()` 调用存储到达的数据包。

- `unbind(short port)`: 释放一个端口，并释放该端口上所有等待的未读数据包。


作为参数传递给这些系统调用以及由它们返回的所有地址和端口号都必须采用主机字节序（host byte order，见下文）。

你需要提供这些系统调用在内核中的实现（`send()` 除外）。程序 `user/nettest.c` 使用了这套 API。

为了使 `recv()` 正常工作，你需要向 `ip_rx()` 添加代码，`net_rx()` 会针对每个接收到的 IP 数据包调用该函数。`ip_rx()` 应该判断到达的数据包是否为 UDP 数据包，以及其目的端口是否已传递给 `bind()`；如果两者均满足，它应该将数据包保存到 `recv()` 可以找到的地方。但是，对于任何给定端口，最多只能保存 16 个数据包；如果已有 16 个数据包在等待 `recv()`，则发往该端口的新到达数据包应被丢弃。该规则的目的是防止发送方过快或恶意发送导致 xv6 耗尽内存。此外，如果某个端口因为已有 16 个数据包在等待而被丢弃数据包，这不应该影响到达其他端口的数据包。

`ip_rx()` 检查的数据包缓冲区包含 14 字节的以太网头部，后跟 20 字节的 IP 头部，后跟 8 字节的 UDP 头部，其后是 UDP 有效载荷。你可以在 `kernel/net.h` 中找到其中每一个的 C 结构体定义。Wikipedia 在 [此处](https://en.wikipedia.org/wiki/Internet_Protocol_version_4#Header) 介绍了 IP 头部，并在 [此处](https://en.wikipedia.org/wiki/User_Datagram_Protocol) 介绍了 UDP。

生产环境中的 IP/UDP 实现非常复杂，需要处理协议选项并验证不变式。你只需要做到足以通过 `make grade` 即可。你的代码需要查看 IP 头部中的 `ip_p` 和 `ip_src`，以及 UDP 头部中的 `dport`、`sport` 和 `ulen`。

请注意字节序。包含多字节整数的以太网、IP 和 UDP 头部字段在数据包中采用大端序（最高有效字节在前）。而 RISC-V CPU 在内存中排布多字节整数时采用小端序（最低有效字节在前）。这意味着当代码从数据包中提取多字节整数时，必须重新排列字节。这适用于 `short`（2 字节）和 `int`（4 字节）字段。你可以分别使用 `ntohs()` 和 `ntohl()` 函数处理 2 字节和 4 字节字段。查看 `net_rx()` 检查 2 字节以太网类型字段的代码作为示例。

如果你的 Tulip 驱动程序中存在错误或遗漏，它们可能只会在 ping 测试期间才开始暴露问题。例如，ping 测试发送和接收的数据包足够多，以至于描述符环的索引会发生回绕（wrap around）。

提示

- 创建一个结构体来跟踪已绑定的端口及其队列中的数据包。

- 参考 `kernel/proc.c` 中的 `sleep(void *chan, struct spinlock *lk)` 和 `wakeup(void *chan)` 函数来实现 `recv()` 的等待逻辑。

- `sys_recv()` 将数据包复制到的目标地址是虚拟地址；你必须从内核复制到当前用户进程。

- 务必释放已经复制完成或被丢弃的数据包。


### 提交实验

#### 耗费时间

创建一个名为 `time.txt` 的新文件，在其中写入一个整数，表示你在此实验上花费的小时数。使用 `git add` 和 `git commit` 提交该文件。

#### 思考题回答

如果本实验有思考题，请在 `answers-*.txt` 中写下你的回答。使用 `git add` 和 `git commit` 提交这些文件。

#### 提交

作业提交由 Gradescope 处理。你将需要一个 MIT gradescope 账号。查看 Piazza 获取加入课程的邀请码（entry code）。如果需要更多加入课程的帮助，请使用 [此链接](https://help.gradescope.com/article/gi7gm49peg-student-add-course#joining_a_course_using_a_course_code)。

当你准备好提交时，运行 `make zipball`，这将生成 `lab.zip`。将此 zip 文件上传到 Gradescope 上对应的作业中。

如果你运行 `make zipball` 时存在未提交的修改或未跟踪的文件，你将看到类似如下的输出：

```
 M hello.c
?? bar.c
?? foo.pyc
Untracked files will not be handed in.  Continue? [y/N]
```

检查上述内容，确保你的实验解决方案所需的所有文件都已被跟踪，即未列在以 `??` 开头的行中。你可以使用 `git add {filename}` 让 `git` 跟踪你创建的新文件。

- 请运行 `make grade` 以确保你的代码通过了所有测试。Gradescope 自动评分程序将使用相同的评分程序为你的提交评分。
- 在运行 `make zipball` 之前提交所有修改过的源代码。
- 你可以在 Gradescope 上查看你的提交状态并下载已提交的代码。Gradescope 上的实验成绩即为你的最终实验成绩。

### 可选挑战:

- 在本实验中，网络栈使用中断来处理入站数据包处理，但没有使用中断来处理出站数据包处理。一种更复杂的策略是在软件中对出站数据包进行排队，并且任何时刻只向网卡提供有限数量的数据包。然后你可以依赖发送中断来重新填满发送环。使用这种技术，可以对不同类型的出站流量进行优先级排序。(easy)


- 提供的网络代码仅部分支持 ARP。实现一个完整的 [ARP 缓存](https://tools.ietf.org/html/rfc826)。(moderate)

- [ICMP](https://tools.ietf.org/html/rfc792) 可以提供网络流失败的通知。检测这些通知并将其作为错误传播给用户进程。


- 本实验中的网络栈容易受到接收活锁（receive livelock）的影响。利用课堂讲授的材料和阅读作业，设计并实现一个解决方案来修复它。(moderate)，但难以测试。

- 实现一个最小的 TCP 协议栈并下载一个网页。(hard)



这些挑战中的一部分旨在提高性能，其提升在 QEMU 下可能并不明显或无法衡量。

如果你尝试完成挑战题目，无论是否与网络相关，都请告知课程教职人员！

---

<!-- source: https://pdos.csail.mit.edu/6.1810/2026/labs/fs.html -->

<a id="lab-file-system"></a>
## Lab: 文件系统 (file system)

在本实验中，你将为 xv6 文件系统添加大文件和符号链接支持。

在编写代码之前，你应该阅读 [xv6 书籍](https://mit-pdos.github.io/xv6-riscv-book/) 中的“第 10 章：文件系统”（Chapter 10: File system），并研读相关代码。

获取本实验的 xv6 源码并切换到 `fs` 分支：

```
  $ git fetch
  $ git checkout fs
  $ make clean
```

### 大文件 (moderate)

在此任务中，你将增加 xv6 文件的最大大小。当前 xv6 文件被限制为 268 个块，即 268\*BSIZE 字节（xv6 中 BSIZE 为 1024）。该限制源于 xv6 的 inode 包含 12 个“直接”（direct）块号和一个“一级间接”（singly-indirect）块号，后者指向一个最多可容纳 256 个块号的块，因此总共为 12+256=268 个块。

`bigfile` 命令会创建它所能创建的最长文件，并报告其大小：

```
$ bigfile
..
wrote 268 blocks
bigfile: file is too small
$
```

该测试失败是因为 `bigfile` 期望能够创建一个拥有 65803 个块的文件，但未修改的 xv6 将文件限制为 268 个块。

你将修改 xv6 文件系统代码，以便在每个 inode 中支持一个“二级间接”（doubly-indirect）块，该块包含 256 个一级间接块的地址，而每个一级间接块又可包含最多 256 个数据块的地址。这样做的结果是，一个文件将能够由最多 65803 个块组成，即 256\*256+256+11 个块（直接块由 12 个减为 11 个，因为我们将牺牲一个直接块号来存放二级间接块）。

#### 准备工作

`mkfs` 程序用于创建 xv6 文件系统磁盘镜像并确定文件系统总共有多少个块；该大小由 `kernel/param.h` 中的 `FSSIZE` 控制。你会看到本实验仓库中的 `FSSIZE` 被设置为 200,000 个块。你应该在 make 的输出中看到来自 `mkfs/mkfs` 的如下输出：

```
nmeta 71 (boot, super, log blocks 31, inode blocks 13, bitmap blocks 25) blocks 199929 total 200000
```

此行描述了 `mkfs/mkfs` 构建的文件系统：它拥有 71 个元数据块（用于描述文件系统的块）和 199,929 个数据块，总计 200,000 个块。

请注意，`make qemu` 会构建一个新的 `fs.img`，并将旧的保存为 `fs.img.bk`。如果你想使用已有的 `fs.img` 运行 xv6 而不是重新构建一个新的，请运行 `make qemu-fs`。

#### 需要关注的代码

磁盘上 inode 的格式由 `fs.h` 中的 `struct dinode` 定义。你应该特别关注 `NDIRECT`、`NINDIRECT`、`MAXFILE` 以及 `struct dinode` 的 `addrs[]` 元素。查看 xv6 教材中的图 10.3，了解标准 xv6 inode 的结构示意图。

在磁盘上查找文件数据的代码位于 `fs.c` 中的 `bmap()`。请仔细阅读并确保理解其工作原理。读取和写入文件时都会调用 `bmap()`。在写入时，`bmap()` 会根据需要分配新块来保存文件内容，并在需要保存块地址时分配间接块。

`bmap()` 处理两种块号。参数 `bn` 是“逻辑块号”（logical block number）——即相对于文件开头的、文件内部的块号。`ip->addrs[]` 中的块号以及传给 `bread()` 的参数则是磁盘块号（disk block numbers）。你可以将 `bmap()` 视为将文件的逻辑块号映射为磁盘块号。

#### 你的任务

修改 `bmap()`，使其在直接块和一级间接块的基础上实现二级间接块。你必须只保留 11 个直接块，而不是 12 个，以便为新的二级间接块腾出空间；你不能更改磁盘上 inode 的大小。`ip->addrs[]` 的前 11 个元素应为直接块；第 12 个应为一级间接块（与当前相同）；第 13 个应为你的新二级间接块。当 `bigfile` 写入 65803 个块且 `usertests -q` 成功运行时，说明你已完成此练习：

```
$ bigfile
..................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................
wrote 65803 blocks
done; ok
$ usertests -q
...
ALL TESTS PASSED
$
```

`bigfile` 运行至少需要一分半钟。

提示 (Hints)

- 确保你理解了 `bmap()`。画一张关系图，理清 `ip->addrs[]`、间接块、二级间接块及其指向的一级间接块和数据块之间的关系。确保你明白为什么添加二级间接块会使最大文件大小增加 256\*256 个块（实际上要 -1，因为你必须将直接块的数量减少一个）。

- 思考如何利用逻辑块号去索引二级间接块以及它所指向的间接块。

- 如果你修改了 `NDIRECT` 的定义，你很可能还需要修改 `file.h` 中 `struct inode` 内 `addrs[]` 的声明。请确保 `struct inode` 和 `struct dinode` 的 `addrs[]` 数组元素数量相同。

- 如果你修改了 `NDIRECT` 的定义，请确保重新生成新的 `fs.img`，因为 `mkfs` 使用 `NDIRECT` 来构建文件系统。

- 如果你的文件系统进入了异常状态（例如由于崩溃），请删除 `fs.img`（在 Unix 环境下执行，而不是在 xv6 中）。`make` 会为你构建一个全新的干净文件系统镜像。

- 切记对每个通过 `bread()` 读取的块执行 `brelse()`。

- 你应该只在需要时才分配间接块和二级间接块，就像原本的 `bmap()` 那样。

- 确保 `itrunc` 释放文件的所有块，包括二级间接块。

- `usertests` 的运行时间比之前的实验要长，因为在本次实验中 `FSSIZE` 更大，大文件也更大。


### 符号链接 (moderate)

在此练习中，你将为 xv6 添加符号链接（symbolic links）。符号链接（或软链接，soft links）通过路径名指向被链接的文件或目录；当打开一个符号链接时，内核会解析被链接的目标路径。符号链接类似于硬链接，但硬链接仅限于指向同一磁盘上的文件，不能指向目录，并且与特定的目标 inode 绑定，而不像符号链接那样仅是指向目标名称当前所对应的任何内容（如果存在的话）。实现该系统调用是理解路径名查找工作原理的良好练习。

在本实验中，你无需处理指向目录的符号链接；唯一需要知道如何跟随（follow）符号链接的系统调用是 `open()`。

#### 你的任务

你将实现 `symlink(char *target, char *path)` 系统调用，该系统调用在 path 处创建一个新的符号链接，指向名为 target 的文件。如需更多信息，请参阅 symlink 的 man 手册页。测试时，将 symlinktest 添加到 Makefile 中并运行它。当测试产生以下输出（且 usertests 成功通过）时，你的解决方案即告完成：

```
$ symlinktest
Start: test symlinks
test symlinks: ok
Start: test concurrent symlinks
test concurrent symlinks: ok
$ usertests -q
...
ALL TESTS PASSED
$
```

提示 (Hints)

- 首先，为 symlink 创建一个新的系统调用号，在 `user/usys.pl`、`user/user.h` 中添加条目，并在 `kernel/sysfile.c` 中实现一个空的 `sys_symlink`。

- 在 `kernel/stat.h` 中添加一个新的文件类型（`T_SYMLINK`）以表示符号链接。

- 在 `kernel/fcntl.h` 中添加一个可用于 `open` 系统调用的新标志（`O_NOFOLLOW`）。注意传给 `open` 的标志是使用按位或运算符组合的，因此你的新标志不能与任何现有标志重叠。这能让你在将 `user/symlinktest.c` 添加到 Makefile 后成功编译它。

- 实现 `symlink(target, path)` 系统调用，在 path 处创建一个指向 target 的新符号链接。请注意，target 并不需要已经存在，系统调用即可成功。你需要选择一个地方来存储符号链接的目标路径，例如存储在 inode 的数据块中。`symlink` 应该返回一个表示成功（0）或失败（-1）的整数，类似于 `link` 和 `unlink`。

- 修改 `open` 系统调用以处理路径指向符号链接的情况。如果目标文件不存在，`open` 必须失败。当进程在 `open` 的标志中指定了 `O_NOFOLLOW` 时，`open` 应该打开该符号链接本身（而不跟随符号链接）。

- 如果链接指向的文件也是一个符号链接，你必须递归地跟随它，直到到达一个非符号链接文件。如果链接形成了一个环路（cycle），你必须返回一个错误代码。如果链接深度达到某个阈值（例如 10），你可以通过返回错误代码来近似处理环路情况。

- 其他系统调用（例如 link 和 unlink）不得跟随符号链接；这些系统调用直接对符号链接本身进行操作。


### 提交实验

#### 耗费时间

创建一个名为 `time.txt` 的新文件，并在其中写入一个整数，表示你在此实验上花费的小时数。
使用 `git add` 和 `git commit` 提交该文件。

#### 思考题回答

如果本实验包含思考题，请在 `answers-*.txt` 中写下你的回答。
使用 `git add` 和 `git commit` 提交这些文件。

#### 提交

作业提交由 Gradescope 处理。
你需要一个 MIT Gradescope 账号。
查看 Piazza 获取加入课程的邀请码（entry code）。
如果你在加入时需要更多帮助，请使用[此链接](https://help.gradescope.com/article/gi7gm49peg-student-add-course#joining_a_course_using_a_course_code)。

准备好提交后，运行 `make zipball`，
这将生成 `lab.zip`。
将此 zip 文件上传到对应的 Gradescope 作业中。

如果你在运行 `make zipball` 时存在未提交的更改或未跟踪的文件，你将看到类似于以下的输出：

```
 M hello.c
?? bar.c
?? foo.pyc
Untracked files will not be handed in.  Continue? [y/N]
```

检查上述几行，确保你的实验解决方案所需的所有文件都已被跟踪，即未列在以 `??` 开头的行中。
你可以使用 `git add {filename}` 让 `git` 跟踪你创建的新文件。

- 请运行 `make grade` 确保你的代码通过所有测试。Gradescope 自动评分程序将使用相同的评分程序为你的提交评分。
- 在运行 `make zipball` 之前，请提交所有修改过的源代码。
- 你可以在 Gradescope 上查看提交状态并下载已提交的代码。Gradescope 上的实验成绩即为你的最终实验成绩。

### 可选挑战练习

支持三级间接块（triple-indirect blocks）。

#### 致谢

感谢华盛顿大学（UW）CSEP551（2019 年秋季）的教职人员提供符号链接实验练习。

---

<!-- source: https://pdos.csail.mit.edu/6.1810/2026/labs/mmap.html -->

<a id="lab-mmap-hard"></a>
## Lab: mmap (内存映射，hard)

`mmap` 和 `munmap` 系统调用允许 UNIX 程序对其地址空间进行精细控制。它们可用于在进程间共享内存、将文件映射到进程地址空间中，以及作为用户级缺页异常处理机制的一部分（例如课堂上讨论的垃圾回收算法）。在本实验中，你将向 xv6 添加 `mmap` 和 `munmap`，重点关注内存映射文件。

获取本实验的 xv6 源代码并切换到 `mmap` 分支：

```
  $ git fetch
  $ git checkout mmap
  $ make clean
```

手册页（运行 `man 2 mmap`）显示了 `mmap` 的如下声明：

```
void *mmap(void *addr, size_t len, int prot, int flags,
           int fd, off_t offset);
```

`mmap` 可以通过多种方式调用，但本实验仅需要实现与文件内存映射相关的部分功能子集。你可以假设 `addr` 将始终为 0，这意味着内核应当决定映射文件的虚拟地址。`mmap` 返回该地址，如果失败则返回 0xffffffffffffffff。`len` 是要映射的字节数；它可能与文件的长度不同。`prot` 指示该内存应被映射为可读、可写和/或可执行；你可以假设 `prot` 为 `PROT_READ` 或 `PROT_WRITE`，或者两者兼有。`flags` 要么是 `MAP_SHARED`（表示对映射内存的修改应当写回文件），要么是 `MAP_PRIVATE`（表示修改不应写回文件）。你无需实现 `flags` 中的任何其他标志位。`fd` 是待映射文件的已打开文件描述符。你可以假设 `offset` 为 0（它是文件中开始映射的起始偏移量）。

你的实现应当采用惰性分配（lazy allocation）方式，响应缺页异常（page fault）来填充页表。也就是说，`mmap` 本身不应分配物理内存或读取文件。相反，应该像在写时复制实验中那样，在 `usertrap` 中（或由其调用的）缺页异常处理代码中执行这些操作。采用惰性分配的原因是为了确保对大文件的 `mmap` 速度很快，并且使得映射比物理内存更大的文件成为可能。

即使映射同一个 `MAP_SHARED` 文件的不同进程**不**共享物理页，也是可以的。

手册页（运行 `man 2 munmap`）显示了 `munmap` 的如下声明：

```
int munmap(void *addr, size_t len);
```

`munmap` 应当移除指定地址范围内的 mmap 映射（如果存在）。如果进程修改了该内存且将其映射为 `MAP_SHARED`，则应先将修改写回文件。一次 `munmap` 调用可能仅覆盖某个 mmap 区域的一部分，但你可以假设取消映射要么发生在开头，要么发生在末尾，要么是整个区域（而不会在区域中间挖出一个洞）。当进程退出时，它对 `MAP_SHARED` 区域所做的任何修改都应写回到相应文件中，就像该进程调用了 `munmap` 一样。

你应该实现足够的 `mmap` 和 `munmap` 功能，以使 `mmaptest` 测试程序正常运行。如果 `mmaptest` 没有使用某个 `mmap` 特性，你就不需要实现该特性。你还必须确保 `usertests -q` 能够继续正常运行。

完成后，你应该会看到类似如下的输出：

```
$ mmaptest
test basic mmap
test basic mmap: OK
test mmap private
test mmap private: OK
test mmap read-only
test mmap read-only: OK
test mmap read/write
test mmap read/write: OK
test mmap dirty
test mmap dirty: OK
test not-mapped unmap
test not-mapped unmap: OK
test lazy access
test lazy access: OK
test mmap two files
test mmap two files: OK
test fork
test fork: OK
test munmap prevents access
usertrap(): unexpected scause 0xd pid=7
            sepc=0x924 stval=0xc0001000
usertrap(): unexpected scause 0xd pid=8
            sepc=0x9ac stval=0xc0000000
test munmap prevents access: OK
test writes to read-only mapped memory
usertrap(): unexpected scause 0xf pid=9
            sepc=0xaf4 stval=0xc0000000
test writes to read-only mapped memory: OK
mmaptest: all tests succeeded
$ usertests -q
usertests starting
...
ALL TESTS PASSED
$
```

提示

- 首先将 `_mmaptest` 添加到 `UPROGS` 中，并添加 `mmap` 和 `munmap` 系统调用，以使 `user/mmaptest.c` 能够编译。目前，只需让 `mmap` 和 `munmap` 返回错误即可。我们已经在 `kernel/fcntl.h` 中为你定义了 `PROT_READ` 等宏。运行 `mmaptest`，它将在第一次 mmap 调用处失败。

- 跟踪记录每个进程中 `mmap` 所映射的内容。定义一个与“面向应用程序的虚拟内存（virtual memory for applications）”课程讲座中描述的 VMA（虚拟内存区域，virtual memory area）相对应的结构体。该结构体应记录由 `mmap` 创建的虚拟内存范围的地址、长度、权限、文件等信息。由于 xv6 内核中没有可变大小的内存分配器，因此可以声明一个固定大小的 VMA 数组，并根据需要在该数组中进行分配。大小设为 16 应该就足够了。

- 实现 `mmap`：在进程的地址空间中找到一个未使用的区域来映射该文件，并将一个 VMA 添加到进程的已映射区域表中。该 VMA 应当包含一个指向所映射文件的 `struct file` 的指针；`mmap` 应该增加该文件的引用计数，以使该结构体在文件关闭时不会消失（提示：参见 `filedup`）。运行 `mmaptest`：第一次 `mmap` 应该成功，但对 mmap 映射内存的首次访问将引发缺页异常并终止 `mmaptest`。

- 添加代码以处理 mmap 区域内的缺页异常：分配一个物理内存页，将对应文件的 4096 字节读取到该页中，并将其映射到用户地址空间。使用 `readi` 读取文件，它接受一个在文件中读取的偏移量参数（但在传递给 `readi` 之前需要对 inode 加锁/解锁）。不要忘记在页面上正确设置权限。运行 `mmaptest`；它应该能够进行到第一次 `munmap`。

- 实现 `munmap`：找到该地址范围对应的 VMA 并解除指定页面的映射（提示：使用 `uvmunmap`）。如果 `munmap` 移除了先前某次 `mmap` 的所有页面，则应减少相应 `struct file` 的引用计数。如果解除映射的页面已被修改且该文件是以 `MAP_SHARED` 映射的，则将该页面写回文件。可以参考 `filewrite` 获取灵感。

- 理想情况下，你的实现应该只写回程序实际修改过的 `MAP_SHARED` 页面。RISC-V PTE 中的脏位（`D`）指示页面是否被写入过。然而，`mmaptest` 并不会检查非脏页是否未被写回；因此即使不检查 `D` 位直接写回页面，也可以通过测试。

- 修改 `exit`，使其像调用了 `munmap` 那样取消映射该进程的已映射区域。运行 `mmaptest`；直到 `test mmap two files` 为止的所有测试都应该通过，但可能无法通过 `test fork`。

- 修改 `fork`，确保子进程拥有与父进程相同的已映射区域。不要忘记增加 VMA 的 `struct file` 的引用计数。在子进程的缺页异常处理程序中，分配一个新的物理页而不是与父进程共享页面是可以的。后者固然更酷，但需要更多的实现工作。运行 `mmaptest`；它应该通过所有测试。

运行 `usertests -q` 确保所有功能仍然正常运行。

### 提交实验

#### 耗费时间

创建一个名为 `time.txt` 的新文件，在其中写入一个整数，表示你在这个实验上花费的小时数。使用 `git add` 和 `git commit` 提交该文件。

#### 思考题回答

如果本实验包含思考题，请将你的答案写在 `answers-*.txt` 中。使用 `git add` 和 `git commit` 提交这些文件。

#### 提交

作业提交通过 Gradescope 进行。你需要一个 MIT Gradescope 账号。加入课程的邀请码请查看 Piazza。如果需要加入课程的更多帮助，请使用[此链接](https://help.gradescope.com/article/gi7gm49peg-student-add-course#joining_a_course_using_a_course_code)。

准备好提交后，运行 `make zipball`，这将生成 `lab.zip`。将此 zip 文件上传到对应的 Gradescope 作业中。

如果你在运行 `make zipball` 时有未提交的更改或未跟踪的文件，你将看到类似如下的输出：

```
 M hello.c
?? bar.c
?? foo.pyc
Untracked files will not be handed in.  Continue? [y/N]
```

检查上述内容，确保你的实验解答所需的所有文件都已被跟踪，即没有列在以 `??` 开头的行中。你可以使用 `git add {filename}` 让 `git` 跟踪你创建的新文件。

- 请运行 `make grade` 确保你的代码通过了所有测试。Gradescope 自动评分程序将使用相同的评分程序为你的提交评分。
- 在运行 `make zipball` 之前，请提交所有修改过的源代码。
- 你可以在 Gradescope 上查看提交状态并下载已提交的代码。Gradescope 上的实验成绩即为你的最终实验成绩。

### 可选挑战

- 如果两个进程 mmap 映射了同一个文件（如 fork 测试中所示），让它们共享物理页。你将需要对物理页维护引用计数。

- 你的解决方案可能会为从 mmap 文件中读取的每个页面都分配一个新的物理页，即使该数据已经存在于内核的缓冲区高速缓存（buffer cache）内存中。修改你的实现以复用这部分物理内存，而不是分配新页面。这要求文件块的大小与页面大小相同（将 `BSIZE` 设置为 4096）。你需要将 mmap 映射的块固定（pin）在缓冲区高速缓存中。你还需要考虑引用计数。

消除这种双重缓存（double-caching）的一个好处是，它还有助于使 `read()` 和 `write()` 与 `mmap` 保持一致。也就是说，如果某些通过内存映射的文件数据被修改了，`read` 应该能返回这些修改；同样，如果应用程序调用了 `write`，写入的内容也应该出现在针对该文件建立的所有活动内存映射中。你可能会对阅读这篇关于[统一缓冲区高速缓存（the unified buffer cache）](https://www.usenix.org/legacy/publications/library/proceedings/usenix2000/freenix/full_papers/silvers/silvers.pdf)的论文感兴趣。

- 消除惰性分配实现与 mmap 文件实现之间的冗余。（提示：为惰性分配区域创建一个 VMA。）

- 修改 `exec`，使其对二进制可执行文件的不同段（section）使用 VMA，从而实现按需分页（on-demand-paged）的可执行文件。这将加快程序的启动速度，因为 `exec` 不需要从文件系统中读取任何数据。

- 实现换出（page-out）和换入（page-in）：当物理内存不足时，让内核将进程的部分内存移动到磁盘上。然后，当进程引用被换出的内存时，再将其换入。

---
