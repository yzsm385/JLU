# Linux 实验 1：系统操作、软件包管理与 vi 编辑器

## 基本要求

按照如下要求进行实验并填写实验报告，上传到学习通。实验所执行的命令、指定截图和生成文件共同作为评分依据。

| 提交项目 | 命名 / 要求 | 说明 |
| --- | --- | --- |
| 实验报告 | `学号-姓名.docx` | 模板设置填写区的项目必须填写；未设置填写区的操作只需实际完成并核对结果 |
| 登录截图 | 粘贴到模板指定图片区 | 普通用户登录成功截图 |
| vi 生成文件 | `vi_practice` | 单独上传，与实验报告一起提交 |

> 报告不必逐条抄录全部命令，重点填写指定结果、现象说明和必要体会。

## 一、系统启动、登录与 Shell 操作

### 1. 完成实验环境设置

先以 `root` 登录 openEuler 24.03 LTS-SP4 虚拟机，完成实验组、个人普通用户和 `sudo` 权限配置。下文的 `s<学号>` 仅作示例，请替换为本人学号（保留开头的 `s`）；后续实验统一使用该普通用户完成。

1. 创建实验组 `linuxlab`，并确认组已写入系统。若提示该组已存在，可跳过创建命令，直接执行查询命令：

```bash
groupadd linuxlab
getent group linuxlab
```

2. 创建个人普通用户，将其主组设为 `linuxlab`，并设置该用户自己的登录密码（`-m` 创建主目录，`-g` 指定主组，`-s` 指定登录 Shell）：

```bash
useradd -m -g linuxlab -s /bin/bash s<学号>
passwd s<学号>
id s<学号>
```

3. 将普通用户追加到 openEuler 默认的 `wheel` 管理组，使其获得 `sudo` 权限，然后分别检查 `wheel` 组成员和该用户的 `sudo` 授权：

```bash
usermod -aG wheel s<学号>
getent group wheel
sudo -l -U s<学号>
```

4. 以新用户身份重新建立登录会话，验证当前身份、所属组和 `sudo` 提权结果。`sudo` 首次使用时应输入 `s<学号>` 自己的密码，而不是 `root` 密码：

```bash
su - s<学号>
whoami
groups
sudo -l
sudo whoami
```

> **注意事项**：`usermod -aG` 中的 `-a` 表示追加；如果遗漏 `-a`，可能覆盖用户原有的附加组。openEuler 的标准 `sudo` 规则允许 `wheel` 组成员执行管理命令，因此本实验不需要直接修改 `/etc/sudoers`。若确需修改 `sudo` 配置，必须使用 `visudo` 或 `/etc/sudoers.d` 下的独立配置文件，不能直接用普通编辑器编辑 `/etc/sudoers`。

### 2. 观察系统启动状态

依次执行以下命令，记录各阶段耗时及总耗时、PID 1 的进程名和它在启动流程中的作用、系统默认运行目标，并比较 `multi-user.target` 与 `graphical.target` 的区别：

```bash
systemd-analyze
ps -p 1 -o pid,comm
systemctl get-default
```

### 3. 使用 Shell

1. 执行 `hostnamectl`，了解服务器的主机名、Linux 发行版本号和内核版本号，并将关键结果填入实验报告模板 1.3。
2. 分别执行 `help exit` 和 `help ls`，比较两条命令的运行结果，并将差异及原因填入实验报告模板 1.3。
3. 执行 `man cal` 命令，浏览 `cal` 命令的选项和功能，并执行验证（只需完成操作，不要求写入报告）。
4. 执行 `who` 命令和 `who am i`，比较其输出差异，并将差异填入实验报告模板 1.3。
5. 执行 `date` 命令，查看当前日期时间（只需完成操作，不要求写入报告）。
6. 执行 `tty` 命令，查看自己所在的登录终端（只需完成操作，不要求写入报告）。
7. 分别执行 `file /`、`file /etc/passwd`、`file /bin/bash`、`file /dev/tty1`、`file /dev/sda1`，查看文件类型结论；选择至少三种对象的结果填入实验报告模板 1.3。
8. 执行 `Ctrl-D` 或 `exit` 命令退出当前终端。

### 4. `shutdown` 命令实验（不要求写入报告）

重新登录虚拟机后，按以下顺序完成操作。下列命令只在本实验虚拟机中执行；第 2、3 条用于观察定时关机和取消过程，第 4 条会立即关闭虚拟机，因此必须最后执行：

```bash
shutdown -h now        # 第 1 条：普通用户执行，观察是否提示权限不足
sudo shutdown -h +5    # 第 2 条：计划 5 分钟后关机
sudo shutdown -c       # 第 3 条：立即取消关机计划并确认提示
sudo shutdown -h now   # 第 4 条：使用 sudo 立即关机，重启虚拟机后继续后续实验
```

### 第一部分报告要求

- **模板 1.1.1**：用不超过 200 字，从前置条件、原理和步骤三方面概括普通用户获得 `sudo` 权限的方法。
- **模板 1.1.2**：粘贴普通用户登录成功截图。
- **启动与目标**：填写 `systemd-analyze` 各阶段耗时及总耗时、PID 1 进程名与作用、系统默认运行目标，以及 `multi-user.target` 与 `graphical.target` 的区别。
- **模板 1.3**：填写 `hostnamectl`、`help exit` 与 `help ls`、`who` 与 `who am i`、至少三种 `file` 对象的关键结果；说明执行 `exit`、`Ctrl-D` 后当前会话和整个系统的状态。
- `man cal`、`date`、`tty` 和 `shutdown` 实验只需操作观察，无需写入报告。

## 二、`dnf` 软件包管理

本部分适用于 openEuler 等使用 `dnf` 的系统。实验前创建虚拟机快照，以下操作均使用已获得 `sudo` 权限的普通用户完成。

### 1. 检查 `dnf` 环境和软件源

执行以下命令，记录系统发行版、`dnf` 版本和可用软件源的数量（软件源名称供操作观察，不要求写入报告）：

```bash
cat /etc/os-release
dnf --version
dnf repolist
```

### 2. 更新系统软件包

执行系统升级。系统已是最新版本时，观察命令显示的结果（不要求写入报告）：

```bash
sudo dnf -y upgrade
```

### 3. 安装 Git 并验证

安装 Git 后，分别使用版本命令、命令路径和已安装列表进行验证。如果 Git 已预装，观察 `dnf -y install git` 如何处理（模板 2.1 只需填写 `git --version` 与 `command -v git` 的结果）：

```bash
sudo dnf -y install git
git --version
command -v git
dnf list installed git
```

### 4. 卸载 Git 并验证

执行不带 `-y` 的卸载命令，观察 `dnf` 给出的软件包清单、释放空间和确认提示。确认卸载后，从命令路径和已安装列表两个方面验证结果（只将 `dnf list installed git` 的结果填入模板 2.1）：

```bash
sudo dnf remove git
command -v git
dnf list installed git
```

### 5. 查询并安装软件包组

先查询可用软件包组和组内软件，确认准确名称后再安装。观察 `Development Tools` 组的描述和主要工具（不要求写入报告）：

```bash
dnf group list
dnf group info "Development Tools"
sudo dnf groupinstall "Development Tools"
```

### 6. 验证软件包组安装结果

检查编译器、构建工具和已安装组，并确认 Git 是否因为属于该软件包组而被重新安装（Git 重新出现的原因写入模板 2.2）：

```bash
gcc --version
make --version
dnf group list --installed
dnf list installed git
```

### 7. 比较软件包和软件包组

结合 Git 与 `Development Tools` 在已安装列表、软件包组列表和组信息中的表现，理解单个软件包与软件包组在安装对象、依赖关系和验证方式上的区别（结论在模板 2.2 和 2.3 中概括）：

```bash
dnf list installed git
dnf group list --installed
dnf group info "Development Tools"
```

### 第二部分报告要求

- **模板 2.1**：填写系统发行版、`dnf` 版本和可用软件源数量，以及安装后 `git --version` 与 `command -v git` 的结果、卸载后 `dnf list installed git` 的结果。
- **模板 2.2**：说明安装软件包组后 Git 为何可能重新出现。
- **模板 2.3**：结合依赖关系说明为什么应使用 `dnf` 管理软件，而不是直接删除程序文件。

## 三、vi 操作

本次实验使用极简 vi 教程中的操作，在同一个文本文件上完成"新建、输入、保存退出、验证、再次修改、撤销、保存和放弃修改"的完整流程。目标文本内容如下（全部使用英文和半角字符，替换占位符为本人学号和姓名拼音）：

```text
Linux vi experiment
Student ID: <your student ID>
Name: <your name>
I am learning to use the vi editor.
```

### 1. 新建文件并输入内容

1. 在用户主目录执行 `vi vi_practice`（文件不存在时，vi 会新建空文件）。
2. 按 `i` 进入插入模式，观察屏幕左下方是否出现 `-- INSERT --` 提示。
3. 输入上述内容，将占位符替换为本人学号和姓名拼音（全部使用英文和半角字符）。
4. 按 `Esc` 返回普通模式，确认 `-- INSERT --` 提示消失。
5. 输入 `:wq` 并回车，保存文件并退出 vi。
6. 执行 `cat vi_practice` 查看文件内容，确认内容完整、学号和姓名正确，并记录插入模式与普通模式的切换方法。

### 2. 再次打开文件，练习修改、撤销和保存

1. 执行 `vi vi_practice`。
2. 在普通模式下按 `G` 定位到文件末尾，再按 `o` 在下一行进入插入模式，输入 `Completion date: YYYY-MM-DD`（将 `YYYY-MM-DD` 改为实际日期）。
3. 按 `Esc` 返回普通模式，按 `u` 撤销刚输入的一行，再按 `Ctrl-R` 恢复该行。
4. 输入 `:w` 保存文件，再输入 `:q` 退出 vi。
5. 执行 `cat vi_practice`，确认新增的完成日期行存在且没有重复。

### 3. 测试放弃修改

1. 执行 `vi vi_practice`。
2. 按 `i` 进入插入模式，按回车换到新的一行，输入 `This line should not be saved.`；按 `Esc`，然后输入 `:q!` 放弃修改并退出 vi。
3. 执行 `cat vi_practice`，确认临时内容没有被保存。

### 4. 将 `vi_practice` 文件传回 Windows

在虚拟机终端中确认文件存在，并查看桥接网卡对应的 IPv4 地址：

```bash
ls -l ~/vi_practice
ip addr
```

在 Windows 中打开"命令提示符"（`cmd`），执行以下命令（命令末尾的英文句点 `.` 表示复制到当前目录；如不确定当前目录，可先执行 `cd` 查看）：

```cmd
scp s<学号>@192.168.1.100:/home/s<学号>/vi_practice .
```

将示例中的学号 `s<学号>` 和 IP 地址 `192.168.1.100` 替换为实际值。首次连接时输入 `yes`，然后输入虚拟机普通用户的登录密码（输入密码时屏幕不会显示）。

传输完成后，确认 `vi_practice` 已保存在当前目录：

```cmd
dir vi_practice
```

> 如果 Windows 尚未安装 `scp`，请先阅读同目录下的《Linux 实验 第1次 参考资料 scp安装方法》。

### 第三部分报告要求

- 说明普通模式、插入模式和命令行模式的作用与切换方法，以及 `:w`、`:wq`、`:q`、`:q!` 的区别。
- 将最终文件保存为 `vi_practice` 并单独上传。
- 提示：按 `i` 输入、`Esc` 返回普通模式；冒号命令须在普通模式输入。
