# Linux 真题 2024A

> 2025–2026 学年 第 1 学期 · 2024 级《Linux 技术》期末考试试题（A 卷）
> 说明：请将答案写在答题纸上，写明题号，不必抄题，字迹工整、清晰；交卷时将试题纸、答题纸和草纸一并交上来。

## 第一题 基础知识（45 分）

### （1）单选题（15 分，每题 1 分）

1. Linux 的内核在哪个开源协议下发行（ ）。
   - A. Apache
   - B. GPL
   - C. BSD
   - D. MIT

2. Linux 系统中默认的超级用户（最高权限账户）名称是（ ）。
   - A. admin
   - B. root
   - C. adminstrator
   - D. sys

3. 命令中选项的作用是（ ）。
   - A. 调整命令的执行行为
   - B. 指明命令作用的对象
   - C. 加速命令执行
   - D. 调整命令优先级

4. 使用 `dnf` 命令安装软件包的子命令是（ ）。
   - A. setup
   - B. mount
   - C. install
   - D. installation

5. 开机自检（POST）是由什么完成的（ ）。
   - A. 操作系统
   - B. 固件（BIOS/UEFI）
   - C. 引导程序
   - D. 内核

6. 存放 Linux 内核的文件的目录为（ ）。
   - A. `/kernel`
   - B. `/boot`
   - C. `/root`
   - D. `/`

7. 哪个目录用于存放系统日志文件（ ）。
   - A. `/tmp`
   - B. `/var/log`
   - C. `/run`
   - D. `/srv`

8. 命令（ ）能够在已存在文件和新文件之间建立链接。
   - A. `cp`
   - B. `mv`
   - C. `ln`
   - D. `lk`

9. 在 `/etc/passwd` 文件中查找不包含 `root` 的行的命令（ ）。
   - A. `grep root /etc/passwd`
   - B. `grep -n root /etc/passwd`
   - C. `grep -v root /etc/passwd`
   - D. `grep -r root /etc/passwd`

10. 将文件 `filea` 的文本按照数值倒序排序的命令是（ ）。
    - A. `sort -vr filea`
    - B. `sort -nr filea`
    - C. `sort -fn filea`
    - D. `sort -dr filea`

11. 修改文件权限的命令是（ ）。
    - A. `chown`
    - B. `chperm`
    - C. `chmod`
    - D. `chsh`

12. 输出重定向允许命令（进程）的输出保存到（ ）中。
    - A. 标准输入设备
    - B. 标准输出设备
    - C. 文件
    - D. 标准出错设备

13. 哪个命令可以仅在指定时间执行一个或一组命令（ ）。
    - A. `crontab`
    - B. `at`
    - C. `bash`
    - D. `kill`

14. `umount` 命令的功能是（ ）。
    - A. 挂载文件系统
    - B. 创建文件系统
    - C. 删除磁盘分区
    - D. 卸载文件系统

15. 使用 `cut` 命令从文件中取出指定域的选项是（ ）。
    - A. `f`
    - B. `d`
    - C. `c`
    - D. `t`

### （2）多选题（20 分，每题 2 分）

1. 在 GPL 协议下发布的软件，用户可以（ ）。
   - A. 运行该软件
   - B. 查看该软件源代码
   - C. 修改该软件
   - D. 发布修改后的软件

2. 命令的三个组成部分为（ ）。
   - A. 命令名
   - B. 选项
   - C. 分隔符
   - D. 参数

3. 获得命令帮助信息的途径（可能）有（ ）。
   - A. 命令 `meaning`
   - B. 命令 `help`
   - C. 命令 `man`
   - D. 命令 `info`

4. 以下哪些命令可以用来关闭 Linux 系统（ ）。
   - A. `shutdown -h now`
   - B. `reboot`
   - C. `halt`
   - D. `poweroff`

5. 按照 FHS 标准，下面哪些目录应该是根目录的子目录（ ）。
   - A. `bin`
   - B. `usr`
   - C. `dev`
   - D. 普通用户 `tom` 的家目录

6. 下列路径名为相对路径的有哪些（ ）。
   - A. `dir/report`
   - B. `..`
   - C. `my_first.c`
   - D. `/usr`

7. 已知文件 `filea` 的权限设置为 `rwxr--r--`，要实现对组用户再赋予写的权限且其他权限不变，可以使用命令（ ）。
   - A. `chmod g+w filea`
   - B. `chmod a+w filea`
   - C. `chmod g=rw filea`
   - D. `chmod g=w filea`

8. 下面命令中，能够复制文件 `filea` 为 `fileb` 的有（ ）。
   - A. `ln filea fileb`
   - B. `cat filea > fileb`
   - C. `cat < filea > fileb`
   - D. `cp filea fileb`

9. openEuler 中适用所有用户的全局性系统配置文件有（ ）。
   - A. `/etc/profile`
   - B. `/etc/bashrc`
   - C. `~/.bashrc`
   - D. `~/.bash_profile`

10. 在 Linux 进程的完整生命周期中，以下哪些系统调用是可能被使用的（ ）。
    - A. `fork()`
    - B. `exec()`
    - C. `wait()`
    - D. `exit()`

### （3）辨析题（10 分）

判断每条内容是否正确，如果错误，需要解释错误的原因。

1. FSF（Free Software Foundation）组织中，Free 的含义是免费。
2. 已知 `fileb` 是 `filea` 的链接文件，删除文件 `fileb` 后，`filea` 的链接数属性值减一。
3. 在 `chmod` 命令中，使用 `=` 为用户赋予权限，会先将用户原有权限清除，再赋予新权限。
4. 内核使用红黑树等高效数据结构来组织所有 `task_struct`，以便快速调度和查找。
5. `fdisk` 命令用于创建和删除文件系统。

## 第二题 vi 编辑器与应用（15 分）

假设当前处于 Linux 终端环境，且已使用 `vi` 打开了一个名为 `practice` 的文件，光标处于命令模式下。请写出完成以下操作所需的具体命令或按键序列。

1. 显示行号：在底行模式下，输入什么命令可以显示文本的行号？
2. 如果希望每次打开 `vi` 时都自动生效某些设置（如自动缩进、显示行号），需要编辑当前用户家目录下的哪个配置文件？
3. 删除当前行：在命令模式下，快速删除光标所在行的快捷键是什么？
4. 撤销操作：误删除了内容，想要撤销上一步的操作，应按哪个键？
5. 重复执行：想要重复执行上一次的删除或修改命令，应按哪个键？
6. 查找：写出在文件中查找单词 `"Word"` 的命令。
7. 全局替换：文件内容中多次出现了单词 `"Word"`，请写出一条底行命令，将全文中所有的 `"Word"` 替换为 `"World"`。
8. 将光标移动到第 1 行。
9. 复制第 1–3 行内容。
10. 将光标移动到最后一行。
11. 将刚才复制的内容粘贴到最后一行下面。
12. 导入命令输出：不退出 `vi` 编辑器，如何将当前的系统日期（使用 `date` 命令生成）直接插入到光标所在行的下一行？
13. 部分保存：请写出命令将当前文件的第 1 行到第 5 行的内容，另存为一个名为 `header` 的新文件。
14. 在当前文件中，将刚才保存的文件 `header` 的内容导入到当前行的下面。
15. 命令 `:w` 与 `:wq` 的区别是什么？

## 第三题 文件与 Shell（20 分）

1. 请解释命令 `cd /var/log && ls -l` 中 `&&` 的含义是什么，整条命令的含义是什么？
2. 普通用户能否在根目录 `/` 下创建或删除目录？为什么？
3. 命令 `cd ..` 与 `cd ~` 执行后的效果分别是什么？
4. 若要删除一个非空目录 `xyz`（目录中包含子目录或文件），应使用 `rm` 命令还是 `rmdir` 命令？请写出具体的命令。
5. 写出使用 `head` 与 `tail` 命令查看 `/etc/passwd` 文件第 501 行到第 1000 行的命令。
6. `PS1` 变量用于定义命令提示符，请解释下面 `PS1` 片段的含义：`\u@\h:\w\$`，简要说明每个转义序列的含义。
7. 写出如下命令：在自己的家目录中创建 `bin` 目录，然后将 `bin` 目录加入 `PATH` 变量。
8. 写出使用 `vi` 分别打开名为 `file?` 和 `file *` 的文件（注意文件名中包含空格或特殊字符，Bash 支持带空格的文件名）的命令。提示：请考虑到 Shell 对文件名中空格和通配符的处理机制。
9. 已知 C 语言程序 `loop` 在当前目录（当前目录不在 `PATH` 变量的路径中）中，写出在后台执行 `loop` 程序的命令。如果想终止在后台执行的 `loop` 进程，应该如何操作？
10. 修改家目录中的 `.bashrc` 文件，在最后一行加入 `echo hello bash user!`，然后执行 `bash` 命令。问：执行后终端输出了什么？如果退出登录并重新登录，能否看到这个输出？请说明原因。

## 第四题 程序开发与脚本编程（20 分）

### 一、程序开发与 Git 应用

项目 `la` 用于日志数据分析，在用户家目录下的 `laproj` 子目录中，存在以下文件：

- **源文件**：
  - `main.c`：程序入口，负责与用户交互，并调用其他模块的函数
  - `math_functions.c`：实现计算数据平均值、方差、标准差
  - `stat_functions.c`：实现“异常点”数量统计等功能
- **头文件**：
  - `math_functions.h`：数学计算函数的声明
  - `stat_functions.h`：统计功能的函数声明
- **各文件的包含关系**：
  - `main.c` 中包含：`#include "math_functions.h"` 和 `#include "stat_functions.h"`
  - `math_functions.c` 中包含：`#include "math_functions.h"`
  - `stat_functions.c` 中包含：`#include "stat_functions.h"`

假定上述代码本身是正确的，可以单独用 `gcc` 编译通过。本题只关注如何用 `Makefile` 管理这些文件的编译与链接。

**题目要求**：

1. 在 `laproj` 目录下，为 `la` 编写一个 `Makefile`，实现自动编译项目中的所有源文件，生成可执行文件 `data_analyzer`。要求：
   - （1）目标 `data_analyzer` 依赖 `main.o`、`math_functions.o`、`stat_functions.o`。
   - （2）写出每个 `.o` 文件对 `.c` 和 `.h` 文件的依赖关系。
   - （3）使用 `gcc` 作为编译器。
   - （4）提供一个 `clean` 目标，用于清理编译生成的中间文件和可执行文件（例如删除 `.o` 文件和 `data_analyzer`）。
2. 如果用户修改了 `math_functions.h` 文件，再执行 `make` 时：
   - （1）写出会被重新编译的所有目标文件的名称。
   - （2）写出会被重新链接生成的所有目标的名称。
3. 项目使用 Git 工具进行管理，用户当前的工作目录为 `laproj`，所在开发分支为 `development`，假设远程仓库名为 `origin`。写出一组 Git 命令，将当前分支上的开发成果添加到暂存区、提交到本地仓库，并推送到远程仓库。

### 二、Shell 脚本编程

请编写一个名为 `logmgr.sh` 的 Shell 脚本，用于对某个应用的日志目录进行备份与清理。

**具体要求**：

1. **用户身份检查**
   - 如果当前用户是 `root`：输出 `"Warning: do not run this script as root!"`，退出脚本（状态码 `1`）。
   - 如果当前用户不是 `root`：输出 `"Current user: [当前用户名]"`（当前用户名为你的学号）。
2. **日志目录检查**
   - 检查当前目录下是否存在 `logs` 子目录。
   - 如果不存在：输出 `"The directory logs does not exist."`，退出脚本（状态码 `2`）。
3. **创建备份目录**
   - 在家目录下创建 `log_backups` 目录。
   - 在 `log_backups` 中创建以当前日期（如 `20251127`）命名的子目录。
   - 日期部分需要通过命令替换自动生成，不允许手写固定日期（命令 `date +%Y%m%d` 可以生成 `YYYYMMDD` 格式的日期）。
4. **备份操作**
   - 将 `logs` 目录中所有以 `.log` 结尾的文件拷贝到当日备份目录。
   - 进入 `log_backups` 目录，将当日备份目录打包压缩为 `logs-YYYYMMDD.tar.gz`。
5. **清理确认**
   - 提示：`"Do you want to delete original log files in logs directory? (y/n):"`
   - 使用 `case` 语句处理：
     - 用户输入 `y`：删除 `logs` 中所有 `.log` 文件，输出 `"Original log files have been deleted."`
     - 用户输入 `n`：不删除，输出 `"Original log files are kept."`
     - 其他输入：输出 `"Invalid choice, please run the script again if needed."`，然后重新提示
   - 对于无效输入，最多重试 3 次后自动退出。
