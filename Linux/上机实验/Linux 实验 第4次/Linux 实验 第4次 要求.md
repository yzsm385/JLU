# Linux 实验 4：Shell 原理与应用

## 基本要求与实验环境

- **实验报告**：基于 `3.实验报告 4模板.docx` 填写，命名为 `学号-姓名.docx`，上传到学习通。
- **填写原则**：模板列出的项目必须填写；未列出的操作只需实际完成并核对结果。重点填写指定结果、现象说明和必要结论；除模板明确要求的位置外，实验结果打字输入，不要截图。
- **实验环境**：Oracle VirtualBox、openEuler 24.03 LTS-SP4、`openEuler2403sp4-exp1.ova`、桥接网卡。

### 前置用户准备

以 `root` 身份准备普通用户 `s学号`（如 `s<学号>`），保留默认主目录和登录 Shell，设置登录密码即可（本实验不要求加入 `wheel` 组，也无需配置 `sudo`）：

```bash
getent passwd s<学号> || useradd -m s<学号>
passwd s<学号>
id s<学号>
```

切换到普通用户并在后续全部任务中统一使用该用户：

```bash
su - s<学号>
whoami
groups
```

## 一、Shell 功能与变量

### 1. 使用 `echo` 命令输出指定信息

1. `Hello World`
2. `"Hello World"`
3. `? ' * [ ] & ( ) ; > " <`

### 2. Shell 变量

1. 查看当前 Shell 所使用的全部变量；分页查看 Shell 所使用的全部变量。
2. 创建变量 `name`，赋值为自己的姓名字母缩写，显示变量 `name` 的值，再将 `name` 的值改为"学号姓名字母缩写"，然后确认修改成功。
3. 使用 `vi` 分别创建文件 `file?` 和 `file *`（`file` 和 `*` 间有个空格，目前 openEuler 支持带空格的文件名），然后再删除它们。
4. 在自己的家目录中创建 `bin` 目录，然后将 `bin` 目录加入 `PATH` 变量。
5. 显示环境变量 `HOME`、`SHELL`、`PWD`、`USER` 的值，考虑这些变量的用途。
6. 显示环境变量 `PS1` 的值，思考 `PS1` 值中各转义序列的含义。
7. 将命令行提示符分别修改为 `Hello World：` 和 `% `，然后再修改回默认值。

### 第一部分报告要求

按模板填写 `echo` 输出命令、分页查看全部变量、`file?` 和 `file *` 的创建与删除、`bin` 目录加入 `PATH`、`PS1` 转义序列。`name` 变量修改、常见环境变量用途等其余操作只需实际完成并核对结果。

## 二、输入输出重定向与元字符

1. 命令行中只输入 `cat`，回车后输入内容，输入完毕后按 `Ctrl+D`，体会命令的默认输入输出。
2. 命令行中只输入 `wc`，回车后输入内容，输入完毕后按 `Ctrl+D`，体会命令的默认输入输出。
3. 执行 `cat /etc/passwd`、`cat < /etc/passwd`，观察输出内容是否不同，分析两条命令的不同语法结构。
4. 使用 `echo` 命令将下面内容输出到屏幕上：

```text
AI is a great teacher for learning, but a large model's understanding does not equate to ours. Its value lies in helping us overcome knowledge barriers and deepen comprehension, not just in solving problems for us.
```

5. 使用输出重定向将第 4 步输出的内容保存到文件 `llm` 中。
6. 使用 `cat` 结合输入输出重定向，将文件 `llm` 的内容保存到文件 `llmbk` 中。
7. 使用 `wc` 对 `llm` 文件内容进行统计，结果保存到文件 `wcllm` 中；再对 `llmbk` 文件内容进行统计，结果追加保存到文件 `wcllm` 中。
8. 使用 `ls` 命令，后面使用一个不存在的文件名作为参数，将出错信息保存到 `ls.err` 文件中。
9. 将 `ls /etc` 命令的输出分页显示。
10. 显示 `/etc` 目录中共有多少个文件。
11. 显示 `/etc/passwd` 文件中的第 10 行到第 30 行。
12. 统计当前登录会话数，将结果显示在屏幕上的同时保存到文件 `loginusers` 中。
13. 使用 `echo`、`hostnamectl` 命令结合命令替换，实现第一行输出 `Current System is:`，第二行及以下为 `hostnamectl` 命令的输出。
14. 执行命令序列：`echo "Current System is:"; hostnamectl`。考虑和上一道题输出差异的原因。
15. 在后台执行命令 `date`。
16. 在同一个命令行中，分别将 `date`、`pwd` 和 `ls` 放到后台执行，使三条命令各自成为一个后台作业。

### 第二部分报告要求

按模板填写 `cat` 与输入重定向的差异、使用 `echo` 输出指定段落、输出保存与复制、`wc` 统计追加、错误重定向、分页、目录条目统计、文本行提取、登录会话数、命令替换和后台执行相关命令及必要结果。单独使用 `cat`、`wc` 体验标准输入输出等过程只需实际完成并核对结果。

## 三、进程相关命令

1. 执行命令序列：`date ; sleep 5 ; date`。
2. 使用 `ps` 查看自己终端中的进程及其属性信息。
3. 查看系统中所有进程信息。
4. 查看所有进程信息中属于自己的进程信息，同时保存到文件 `ps1` 中。
5. 执行 `echo $$` 获取当前 Shell 的 PID，再使用 `ps -o pid,ppid,comm -p <PID>`（将 `<PID>` 替换为实际进程号）逐级查询父进程，直到 PID 为 `1` 的进程。记录当前 Shell 到 PID 1 的进程链，并说明 PPID 的作用。
6. 使用 `cat /proc/sys/kernel/pid_max` 查看系统允许的最大 PID。执行 `sleep 3 & sleep 3 & sleep 3 & sleep 3 & sleep 3 &`，再执行 `jobs -l`，记录 5 个子进程获得的 PID，观察 PID 的分配规律，并说明 PID 为什么能够唯一标识一个正在存在的进程。
7. 在后台执行命令 `vi background`，然后使用 `kill` 命令终止该命令的执行。
8. 使用 `ps` 查看一条属于 `root` 用户的进程的进程号，分别向该进程发送 `15` 号和 `9` 号信号，观察能否终止该进程。
9. 前台执行 `sleep 300`，第一次按 `Ctrl+C`，观察进程是否结束；再次执行并按 `Ctrl+Z`，使用 `ps` 查看进程状态。说明 `SIGINT` 与 `SIGTSTP` 的作用差异。
10. 执行 `sleep 300 &`，记录 Shell 输出的作业号和 PID；执行 `jobs -l` 查看作业，再使用 `ps -o pid,ppid,stat,cmd -p <PID>` 验证作业号与 PID 的区别。
11. 前台执行 `sleep 300`，按 `Ctrl+Z` 暂停，依次执行 `jobs`、`bg %1`、`jobs`、`fg %1`，最后按 `Ctrl+C` 结束。记录每一步的进程状态以及 `bg`、`fg` 对终端输入权的影响。
12. 执行 `cat &`，使用 `jobs` 和 `ps` 观察该后台命令的状态。再执行 `fg %<作业号>` 将其调回前台，输入几行内容并按 `Ctrl+D`。说明后台进程尝试读取终端输入时会发生什么，以及前后台切换如何恢复终端输入权。

### 第三部分报告要求

按模板填写指定 `ps` 信息、PID/PPID 进程链、`pid_max` 与 PID 分配、信号和作业控制状态，以及后台 `cat` 的终端输入权。完整系统进程列表及重复的 `jobs`、`ps` 输出只需实际观察，不写入报告。

## 四、配置文件与进程管理

1. 修改家目录中的 `.bashrc` 文件，在最后一行加入命令 `echo hello bash user!`，执行 `bash` 命令，查看结果。
2. 使用 `echo $$` 查看当前 Shell 的 PID；执行 `bash` 进入子 Shell，再次执行 `echo $$` 查看子 Shell 的 PID。随后在子 Shell 中执行 `exec date`，待命令结束并出现提示符后再次执行 `echo $$`。记录并比较三次输出，思考 PID、Shell 进程及所执行程序发生了什么变化，以及变化发生的原因。
3. 在 Shell 中定义变量 `name`，将其赋值为你的姓名（拼音简写），然后查看该变量的值。
4. 执行 `bash` 命令，查看变量 `name` 的值，然后退出子 Shell。
5. 将变量 `name` 提升为全局变量，再次执行 `bash` 命令，再次查看变量 `name` 的值，然后退出子 Shell。
6. 查看 Shell 中定义的所有别名，执行一些未见过的别名。
7. 将 `rm -i` 命令定义别名 `del`，使用 `alias` 命令确认别名定义成功，最后使用 `del` 删除文件 `ps1`。
8. 取消别名 `del`，然后使用 `del` 删除不存在的文件 `fileno`，查看命令执行效果。

### 第四部分报告要求

按模板填写 `.bashrc` 行为、`exec` 前后 `bash` 变化、子 Shell 变量继承与 `export`、别名命令；其余过程只需观察。
