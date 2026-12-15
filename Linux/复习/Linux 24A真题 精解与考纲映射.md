# Linux 真题 2024A 精解与任课老师考纲映射

> 📌 **使用说明**：本卷除 **第四题（一）第 1–2 问（Makefile）❌ 不考** 外，其余约 **90%** 题型与今年任课老师考纲高度重合。客观题**不要背 ABCD**，重点看每题的「错因/核心机制」。

## 一、考纲命中总览

| 试卷大题 | 分值 | 今年考纲命中度 | 对应核心机制 / 章节 |
| --- | ---: | --- | --- |
| 第一题（1）单选 15 题 | 15 分 | 100% 命中（除第 13 题 `at` 偏冷） | Ch 1–6 基础命令与机制 |
| 第一题（2）多选 10 题 | 20 分 | 100% 命中 | GPL、命令语法、FHS、权限、配置文件、进程周期 |
| 第一题（3）辨析 5 题 | 10 分 | 100% 命中（错必须写原因） | FSF、硬/软链接、`chmod =`、`task_struct`、`fdisk` |
| 第二题 `vi` 15 问 | 15 分 | 高频必背 | 实验 1 + 极简 vi 教程 + 进阶底行命令 |
| 第三题 文件与 Shell 10 问 | 20 分 | 100% 命中核心 | Ch 3、Ch 4、Ch 6（重定向/管道/`PS1`/`PATH`/`.bashrc`） |
| 第四题（一）1–2 问 Makefile | — | ❌ **今年明确不考，跳过** | Ch 8.1–8.4（已划掉） |
| 第四题（一）3 问 Git | ~6 分 | 100% 命中 | Ch 8.5 Git（工作区→暂存区→版本库→远程） |
| 第四题（二）`logmgr.sh` | ~14 分 | 100% 命中（Shell 编程模板） | Ch 7 + 实验 6（`if`/`date`/`tar`/`case`/3 次重试循环） |

## 二、第一题 基础知识精解（45 分）

### （1）单选题（15 分）

| 题号 | 答案 | 一句话核心机制 & 易错点 |
| --- | :---: | --- |
| 1 | `B` | Linux 内核采用 **GPL（GPLv2）** 协议；Apache/BSD/MIT 都是宽松型 |
| 2 | `B` | Linux 默认超级用户是 `root`（UID = 0），不是 `admin` |
| 3 | `A` | 选项调整命令执行行为；操作数（参数）才指明作用对象 |
| 4 | `C` | `dnf install` 安装、`dnf remove` 卸载、`dnf upgrade` 更新 |
| 5 | `B` | 启动链第 1 步：**固件（BIOS/UEFI）** 完成 POST 自检 → 引导程序 → 内核 → `systemd` |
| 6 | `B` | `/boot` 放内核镜像 `vmlinuz-*`、`initramfs` 和 GRUB 配置 |
| 7 | `B` | `/var/log` 存放系统与服务日志（`/tmp` 临时文件、`/run` 当前启动周期运行数据） |
| 8 | `C` | `ln` 建硬链接、`ln -s` 建软链接；`cp` 是复制、`mv` 是移动/改名 |
| 9 | `C` | `grep -v` **反向匹配**（不含）；`-n` 显示行号、`-r` 递归目录 |
| 10 | `B` | `sort -nr`：`-n` 按数值排序、`-r` 逆序（倒序） |
| 11 | `C` | `chmod` 改权限；`chown` 改所有者/组；`chsh` 改默认 Shell |
| 12 | `C` | 输出重定向（`>` / `>>`）把标准输出保存到**文件**中 |
| 13 | `B` | `at` 一次性定时任务；`crontab` 周期性定时任务 |
| 14 | `D` | `umount` 卸载文件系统；`mount` 挂载 |
| 15 | `A` | `cut -f` 选字段（field），`-d` 指定分隔符（delimiter），`-c` 按字符切片 |

### （2）多选题（20 分）

| 题号 | 答案 | 逐项排坑 |
| --- | :---: | --- |
| 1 | `ABCD` | GPL 保障自由软件四项自由：运行、查看源码、修改、再分发修改版 |
| 2 | `ABD` | 命令三要素：**命令名 + 选项 + 参数（操作数）**；分隔符（空格）不算组成部分 |
| 3 | `BCD` | `help`（内建）、`man`（手册）、`info`；没有 `meaning` 命令 |
| 4 | `ACD` | `shutdown -h now`、`halt`、`poweroff` 关机；`reboot` 是重启 |
| 5 | `ABC` | FHS 根目录下一级含 `/bin`、`/usr`、`/dev`；普通用户家目录在 `/home/tom`，不在 `/` 下 |
| 6 | `ABC` | 相对路径**不以 `/` 开头**；`/usr` 以 `/` 开头是绝对路径 |
| 7 | `AC` | 原权限 `rwxr--r--`（组已有 `r`）：`g+w` 追加 `w` 得 `rw`；`g=rw` 直接设为 `rw`；`a+w` 改了所有人、`g=w` 会清掉原有 `r` |
| 8 | `BCD` | `cp`、输出重定向 `cat filea > fileb`、`cat < filea > fileb` 均生成独立副本；`ln` 是硬链接共享同一 `inode`，不是复制 |
| 9 | `AB` | `/etc/profile`、`/etc/bashrc` 面向**所有用户**；`~/.bashrc`、`~/.bash_profile` 仅对当前用户生效 |
| 10 | `ABCD` | 进程生命周期完整四步：`fork()` 创建 → `exec()` 替换映像 → `exit()` 结束 → 父进程 `wait()` 回收 |

### （3）辨析题（10 分｜错题必须写清原因）

1. **错误**。FSF 中的 Free 指**自由**（用户自由运行、研究修改、分发软件的权利），不是价格"免费"（自由软件也可以收费）。
2. **错误**（需分硬/软链接）。只有当 `fileb` 是 `filea` 的**硬链接**时，删除 `fileb` 才会使 `filea` 的链接数减 1；若 `fileb` 是**软链接（符号链接）**，它有独立 `inode`，删除 `fileb` 不改变 `filea` 的链接数。
3. **正确**。`chmod` 符号模式中 `=` 表示"精确赋值"，会清除该用户类原有权限位再设为新权限（如 `g=w` 会清掉原本的 `r`）。
4. **正确**。Linux 内核维护 `task_struct` 描述进程，CFS 等调度器使用红黑树等高效数据结构组织可运行进程，以实现 $O(\log n)$ 快速查找与调度。
5. **错误**。`fdisk` 用于**管理磁盘分区**（创建/删除分区表），创建文件系统应使用 `mkfs`（如 `mkfs.ext4`）。

## 三、第二题 `vi` 编辑器与应用精解（15 分）

> 考前直接按这张表背，15 个动作全覆盖！

| 题号 | 目标操作 | 标准命令 / 按键 | 所属模式 |
| --- | --- | --- | --- |
| 1 | 显示行号 | `:set nu`（或 `:set number`） | 底行模式 |
| 2 | 永久生效配置文件 | `~/.vimrc`（家目录下的 `.vimrc`） | 文件路径 |
| 3 | 删除当前行 | `dd` | 命令模式 |
| 4 | 撤销上一步 | `u` | 命令模式 |
| 5 | 重复上次删除/修改 | `.`（英文句点） | 命令模式 |
| 6 | 查找 `"Word"` | `/Word`（回车，按 `n` 下一个、`N` 上一个） | 命令/底行 |
| 7 | 全文替换 `"Word"` → `"World"` | `:%s/Word/World/g` | 底行模式 |
| 8 | 光标移到第 1 行 | `gg` 或 `1G` 或 `:1` | 命令/底行 |
| 9 | 复制第 1–3 行 | `3yy`（光标在第 1 行时）或 `:1,3y` | 命令/底行 |
| 10 | 光标移到最后一行 | `G` | 命令模式 |
| 11 | 粘贴到最后一行下面 | `p`（小写 `p` 贴在下一行，大写 `P` 贴在上一行） | 命令模式 |
| 12 | 导入 `date` 命令输出到下一行 | `:r !date` | 底行模式 |
| 13 | 第 1–5 行另存为 `header` | `:1,5w header` | 底行模式 |
| 14 | 导入文件 `header` 到当前行下 | `:r header` | 底行模式 |
| 15 | `:w` 与 `:wq` 区别 | `:w` **只保存不退出**；`:wq` **保存并退出** `vi` | 概念对比 |

## 四、第三题 文件与 Shell 精解（20 分）

1. **`cd /var/log && ls -l`**：
   - `&&` 是逻辑与（短路执行）：仅当前一条命令成功（退出状态码为 `0`）时，才执行后一条命令。
   - 整条含义：先尝试切换到 `/var/log` 目录，切换成功后以长格式列出该目录内容；若切换失败则不执行 `ls -l`。
2. **普通用户能否在 `/` 下建/删目录？**
   - **不能**。根目录 `/` 的所有者是 `root`，权限通常为 `755`（`rwxr-xr-x`）或 `555`，普通用户对 `/` **没有写（`w`）权限**，而创建/删除目录项需要父目录的 `w`（及 `x`）权限。
3. **`cd ..` vs `cd ~`**：
   - `cd ..`：切换到当前工作目录的**上一级（父）目录**。
   - `cd ~`：切换到当前用户的**家目录**（等价于不带参数的 `cd`）。
4. **删除非空目录 `xyz`**：
   - 使用 **`rm`** 命令（`rmdir` 只能删空目录）：`rm -r xyz`（或 `rm -rf xyz` 强制递归删除）。
5. **查看 `/etc/passwd` 第 501 行到第 1000 行**：
   ```bash
   head -n 1000 /etc/passwd | tail -n 500
   ```
   （先取前 1000 行，再从末尾取 500 行，恰好是 501–1000 行；共 `1000 - 501 + 1 = 500` 行。）
6. **`PS1` 片段 `\u@\h:\w\$`**：
   - `\u`：当前用户名
   - `\h`：主机名（简短形式）
   - `\w`：当前工作目录的完整路径（家目录简写为 `~`）
   - `\$`：普通用户显示 `$`，`root` 用户显示 `#`
7. **家目录建 `bin` 并加入 `PATH`**：
   ```bash
   mkdir ~/bin
   export PATH="$PATH:$HOME/bin"
   ```
8. **用 `vi` 打开 `file?` 和 `file *`**（防止 Shell 通配符展开和空格分词）：
   ```bash
   vi 'file?'        # 或 vi file\?
   vi 'file *'       # 或 vi "file *" 或 vi file\ \*
   ```
9. **后台运行当前目录的 `loop` 及终止方法**：
   - 后台运行：`./loop &`（因当前目录不在 `PATH` 中必须加 `./`；`&` 放入后台）。
   - 终止方法：先用 `jobs -l` 或 `ps` 查到 `loop` 的 PID（或作业号 `%1`），再执行 `kill <PID>`（发 `SIGTERM` 15 号优雅终止；若无响应再 `kill -9 <PID>` 强制终止），也可 `kill %1`。
10. **修改 `~/.bashrc` 后执行 `bash` 与重新登录**：
    - 执行 `bash`：启动一个**交互式非登录子 Shell**，会自动读取 `~/.bashrc`，终端输出 `hello bash user!`。
    - 退出重新登录：**一般也能看到**。登录 Shell 读取 `~/.bash_profile`，而 openEuler 默认的 `~/.bash_profile` 内部会判断并调用 `~/.bashrc`（`if [ -f ~/.bashrc ]; then . ~/.bashrc; fi`），因此重新登录也会输出 `hello bash user!`。

## 五、第四题 程序开发与脚本编程精解（20 分）

### （一）程序开发与 Git 应用

- ❌ **第 1 问（编写 Makefile）与第 2 问（修改 `math_functions.h` 增量编译）**：**2026 考纲明确不考，直接跳过！**
- ✅ **第 3 问（Git 提交流程｜必考）**：在 `laproj` 目录、`development` 分支、远程 `origin` 下：

```bash
git add .                          # 将工作区改动添加到暂存区
git commit -m "完成日志分析开发"     # 将暂存区内容提交到本地仓库
git push origin development        # 将本地 development 分支推送到远程 origin
```

### （二）Shell 脚本编程：`logmgr.sh`（必背标准模板）

> 逐行对照题目 5 条要求，重点盯防：`$(whoami)` 判 `root`、`[ ! -d "logs" ]`、`$(date +%Y%m%d)`、`mkdir -p`、`tar -czf`、`case` + `while` 最多重试 3 次！

```bash
#!/bin/bash

# 1. 用户身份检查
user=$(whoami)
if [ "$user" = "root" ]; then
    echo "Warning: do not run this script as root!"
    exit 1
else
    echo "Current user: $user"
fi

# 2. 日志目录检查
if [ ! -d "logs" ]; then
    echo "The directory logs does not exist."
    exit 2
fi

# 3. 创建备份目录（使用命令替换生成当日日期）
today=$(date +%Y%m%d)
backup_root="$HOME/log_backups"
backup_dir="$backup_root/$today"
mkdir -p "$backup_dir"

# 4. 拷贝 .log 文件并打包压缩
cp logs/*.log "$backup_dir/"
cd "$backup_root" || exit 3
tar -czf "logs-${today}.tar.gz" "$today"
cd - > /dev/null || exit 3   # 切回原工作目录，确保下面能删到 logs/*.log

# 5. 清理确认（case + 无效输入最多重试 3 次）
count=0
while [ "$count" -lt 3 ]; do
    read -p "Do you want to delete original log files in logs directory? (y/n): " choice
    case "$choice" in
        y)
            rm -f logs/*.log
            echo "Original log files have been deleted."
            break
            ;;
        n)
            echo "Original log files are kept."
            break
            ;;
        *)
            count=$((count + 1))
            echo "Invalid choice, please run the script again if needed."
            ;;
    esac
done
```

#### 逐行防丢分要点
1. **`cd - > /dev/null` 不能漏**：第 4 步 `cd "$backup_root"` 进入了 `~/log_backups`，如果不切回原目录，第 5 步 `rm -f logs/*.log` 会找不到原目录下的 `logs`！
2. **退出状态码严格按题写**：`root` 退出 `exit 1`，无 `logs` 目录退出 `exit 2`。
3. **引号习惯**：变量一律双引号（`"$user"`、`"$backup_dir"`、`"$choice"`），防止空值或空格报错。
4. **重试计数**：`count=0` 配合 `while [ "$count" -lt 3 ]`，输入 `y`/`n` 后 `break` 跳出，非法输入 `count=$((count + 1))`，满 3 次自动结束循环。
