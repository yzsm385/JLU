# 🐧 Linux 考前终极速查手册

> **时间地点**：12月15日 18:00–20:00｜`敬信-F8`（闭卷 120 分钟）  
> **客观 45 分**：单选 15 + 多选 20 + 判断 10（基于两次练习）  
> **主观 55 分**：简答、问答、Shell 编程/解析（重点考**实验 1–6 + 实践 3 & 5**）  
> **明确不考**：`gcc`、头文件、`make`/Makefile、VirtualBox、Rust、`myecho`

## 一、12 大“为什么”简答模板

### 1. 文件有 `r` 权限，为何 `cat` 还报 `Permission denied`？
- 内核逐级解析路径时，**每一级父目录都必须有 `x`（搜索）权限**。
- 缺任意一级父目录的 `x`，就找不到目标文件；文件自身的 `r` 无法绕过。

### 2. 为何同盘 `mv` 瞬间完成，跨盘 `mv` 很慢？
- 文件分三层：**目录项**（文件名→inode）、**`inode`**（属性/链接数/块指针）、**数据块**（内容）。
- 同盘 `mv`：只改目录项名字，`inode` 和数据块不动。
- 跨盘 `mv`：新分区分配新 `inode` → 复制数据 → 删源文件。

### 3. 为何删硬链接数据还在？误删为何可能恢复？
- 硬链接是多个目录项指向**同一个 `inode`**，无主从之分。
- `rm` 只删目录项并让链接数 `-1`，**归 `0` 才释放**。
- `rm` 不清零数据块，未被新写入覆盖前就有恢复可能。

### 4. 实验 3 四文件 `inode` 与大小对比
- `/etc/passwd`（原文件）vs `mypwd`（`cp` 副本）：**`inode` 不同**，大小相同。
- `mypwdhl`（硬链接）vs `mypwd`：**`inode` 相同**，大小相同，链接数变为 `2`。
- `passwdsl`（软链接）：**独立新 `inode`**，类型 `l`，大小极小（路径长度 11 字节）；删原文件变断链。

### 5. 为何 `/proc/cpuinfo` 用 `ls -l` 看是 `0`，`wc -c` 非 `0`？
- `/etc/passwd` 在磁盘实体文件系统，数据预先存好，两者一致。
- `/proc` 是内核在**内存**维护的**伪文件系统（procfs）**，不占磁盘。
- 内容不是提前存的，而是**读取那一刻内核实时生成**，所以元数据大小显示 `0`。

### 6. `cat /etc/passwd` vs `cat < /etc/passwd`
- 输出相同，机制不同：
  - 前者：`cat` 把路径当**参数**，自己打开文件读取。
  - 后者：**Shell 先把文件重定向到 `fd 0`**，`cat` 不知文件名，只读标准输入。

### 7. 脚本里 `cd` 或改变量，为何跑完当前终端没变？
- `bash a.sh` / `./a.sh` 会 `fork` **子进程**执行，环境隔离，无法回写父 Shell。
- 要影响当前 Shell，必须用 **`source a.sh`**（或 `. a.sh`）。

### 8. 子 Shell 执行 `exec date` 后，为何 `echo $$` 变回父 PID？
- `exec` **不建新进程**，用 `date` 原地替换子 Shell 的内存映像。
- `date` 跑完一退出，子 Shell 随之结束，终端自动回到父 Shell。

### 9. `source exit.sh`（内容 `exit`）会发生什么？
- `source` 在**当前 Shell** 执行，直接关闭当前终端会话。
- 用 `bash exit.sh` 则只退出子进程，当前终端无事。

### 10. 后台跑 `cat &` 为何立刻卡住（Stopped）？
- `cat` 需要读终端输入，但后台作业没有**终端输入权**。
- 内核发 `SIGTTIN` 将其暂停（`T`）；用 `fg %作业号` 拉回前台即可继续。

### 11. 为何普通用户不能 `chown`，却能 `cp /etc/passwd`？
- 只有 `root` 能改**拥有者**；普通用户只能把组改成**自己所属的组**。
- `/etc/passwd` 权限 `644`（查 UID↔用户名用）；真正密码哈希在 `/etc/shadow`。

### 12. 为何 SSH 要求 `.ssh` 为 `700`、`authorized_keys` 为 `600`？
- SSH 开启严格检查（`StrictModes`）。
- 若权限过宽允许他人写入，别人可偷加公钥免密登录，因此 SSH 直接拒绝认证。

## 二、实验 1–4 与实践 3 & 5 核心命令

### 1. 用户、提权、启停与 `dnf`（实验 1）
```bash
# 建组、建用户、设密码
groupadd linuxlab
useradd -m -g linuxlab -s /bin/bash s学号
passwd s学号

# 加 wheel 组拿 sudo（-a 追加，漏掉会覆盖原附加组！）
usermod -aG wheel s学号
```
- 改 `/etc/sudoers`：必须用 **`visudo`**（有语法检查）。
- `help exit` 成功（内建），`help ls` 报错（外部，用 `man ls`）；判类型用 `type`。
- `who` 看全部登录会话；`who am i` 只看当前终端。
- **开机 4 步**：固件 POST → GRUB（加载 `vmlinuz` + `initramfs`）→ 内核 → **`systemd`（PID 1）** 按 `target` 启服务。
- **关机顺序**：**先**逆序停服务 → **再**同步卸载文件系统 → 断电。
- **`shutdown`**：`-h` 关机、`-r` 重启、`-c` 取消；时间 `now` / `+n` / `hh:mm`。
- **`dnf`**：装 `Development Tools` 组会因依赖把卸载的 `git` 装回来；不可直接 `rm` 卸载。

### 2. 文件系统、设备与权限（实验 2 & 3）
- **FHS 目录**：
  - `/boot`：内核与引导（**没有 `/usr/boot`**）
  - `/etc`：配置
  - `/var/log`：日志
  - `/tmp`：临时文件
  - `/dev`：设备
  - `/proc`：内存伪文件
  - `/sbin`：管理员命令
  - `/root`：root 家目录
  - `/mnt`：手动挂载点
- openEuler 中 `/bin`、`/sbin`、`/lib`、`/lib64` 是指向 `/usr` 下对应目录的**软链接**。
- **设备文件**：`b` 块设备（硬盘，有缓存）、`c` 字符设备（终端，字节流）；Size 列为 **`主设备号, 次设备号`**（驱动类型, 具体设备）。
- **查属性**：完整属性用 **`stat`**（非 `ls -l`）；分区 inode 用量用 **`df -i`**。
- **目录权限**：
  - `r`：`ls` 看文件名列表
  - `w`：目录内新建/删除/重命名文件
  - `x`：`cd` 进入或穿过目录
- **数字权限**（三位**八进制**，`r=4, w=2, x=1`）：
  - `755` = `rwxr-xr-x`
  - `644` = `rw-r--r--`
  - `700` = `rwx------`
  - `600` = `rw-------`
  - `740` = `rwxr-----`
- **磁盘挂载四步**：
```bash
fdisk /dev/sdb              # 1. 分区
mkfs.ext4 /dev/sdb1         # 2. 格式化建文件系统
mount /dev/sdb1 /mnt/data   # 3. 挂载
umount /mnt/data            # 4. 卸载
```

### 3. 查找、通配符、正则与文本（实验 3 & 4）
- **通配符（文件名）**：
  - `*` 任意字符（**默认不匹配 `.` 隐藏文件**；`.*` 会含 `.` 和 `..`）
  - `?` 单字符
  - `[ab]` 匹配 a 或 b
  - **`[!ab]`** 不匹配 a 和 b
- **正则（文件内容）**：
  - `^` 行首、`$` 行尾
  - `.` 任意单字符
  - `*` **前一字符重复 0 或多次**（与通配符 `*` 不同）
- **`grep`（天生支持正则）**：
  - `-i` 忽略大小写
  - `-r` 递归目录
  - `-v` 反选（不含）
  - `-n` 行号
  - （**逆序排序是 `sort -r`**，与 `grep` 无关！）
- **`find` 三段式**：`find 路径 条件 动作`（无动作默认打印**路径**）
  - `-type f/d/l`（文件/目录/软链）
  - 多条件默认 AND，**`-o`** 表示 OR
  - `-exec 命令 {} \;`：每找 1 个文件执行 1 次，`{}` 换路径，**`\;` 必须转义**（换 `+` 才批量执行）
```bash
find Game -name "[ab]*" -exec cp {} MyBin/ \;
```
- **文本四小件**：
```bash
# cut：-d 分隔符，-f 字段，-c 字符
cut -d: -f1,3 /etc/passwd

# sort：-t 分隔符，-k 列，-n 数值，-r 逆序
sort -t: -k3 -nr /etc/passwd

# 取第 501-1000 行
head -n 1000 /etc/passwd | tail -n 500

# 屏幕输出同时存文件
who | wc -l | tee loginusers
```
- `wc` 默认输出**行数、单词数、字节数**；`tail -f` 盯日志；`head` 默认前 10 行。

### 4. 重定向、管道、引号与变量（实验 4）
- **fd 编号**：`0` 输入（`<`）、`1` 输出（`>` / `>>`）、`2` 错误（`2>`）。
- **合并输出与错误**：`cmd > out.log 2>&1`（顺序不能反）。
- **管道 `|`** ：左 `fd 1` → 右 `fd 0`，走**内核内存缓冲区**，不写磁盘。
- **引号三兄弟（圆括号不是引用）**：
  - 单引号 `'...'`：**全屏蔽**（如 `vi 'file?'`、`vi 'file *'`）
  - 双引号 `"..."`：屏蔽空格和 `*`，**保留 `$`、反引号、`\`**
  - 反斜杠 `\`：只转义后面 1 个字符
- **连接符**：`&&` 前成功才跑后；`||` 前失败才跑后；`;` 顺序都跑。
- **变量与 `PATH`**：
  - `x=1` 局部变量；`export x=1` 环境变量（子进程可继承）。
  - 追加 `PATH`（**用 `export` 和 `:`，绝不用 `>>`**）：
```bash
export PATH="$PATH:$HOME/bin"
```
  - `env` 只列环境变量；`set` 列全部变量和函数。
  - `PS1`：`\u` 用户名、`\h` 主机名、`\w` 路径、`\$` 提示符（`$`/`#`）。
  - **openEuler 启动文件**：
    - 系统级：`/etc/profile`、`/etc/bashrc`
    - 用户级：`~/.bash_profile`、`~/.bashrc`
    - 登录 Shell 读 4 个，非登录读 2 个（`~/.bashrc` + `/etc/bashrc`）。

### 5. 实践 3（SSH）与实践 5（Git）
- **SSH 免密**：
  - 首选 **Ed25519**（`ssh-keygen -t ed25519`）：比 RSA 更短、更快、更安全。
  - 公钥**追加**（`>>`）到服务器 `~/.ssh/authorized_keys`。
  - 首次连接确认主机指纹入 `~/.ssh/known_hosts`，防**中间人攻击**。
  - 个人配置**不需也不允许 `sudo`** 改系统配置。
  - `~/.ssh/config` 写法（配完直接 `ssh myserver`）：
```text
Host myserver
    HostName <校内服务器IP>
    User 用户名
    Port 5525
    IdentityFile ~/.ssh/id_ed25519
```
- **Git 核心命令**：
```bash
# 本地三区：工作区 → 暂存区(.git/index) → 版本库(.git)
git add .
git commit -m "fix bug"
git push origin dev

# 分支与回退
git branch feat          # 新建分支（指向当前提交）
git switch feat          # 切换分支
git merge feat           # 合并到当前分支
git branch -d feat       # 删已合并分支（-D 强删）
git restore 文件         # 撤工作区未暂存改动
git reset --hard 版本    # 硬重置（丢未提交改动）
```
- **开源 PR 流**：平台 Fork → `git clone` → **建功能分支**提交 → `git push origin 分支` → 发起 **Pull Request**（跨仓库合并请求）。

## 三、进程与信号（Signal）专杀

### 1. `ps` 选项与列
- 裸 `ps`：仅当前终端，4 列 `PID`、`TTY`、`TIME`、`CMD`。
- `ps -ef`：`-e` 全部进程、`-f` 完整格式（含 `PPID`）；**`-o`** 自定义列（不是文件描述符）。
- `ps aux` 关键列：
  - `USER`：**进程所有者**
  - `COMMAND`：**启动命令（不是所有者！）**
  - `START`：启动时刻；`TIME`：累计 CPU 时间
  - `VSZ`：虚拟内存；`RSS`：物理内存
  - `STAT`：`R` 运行、`S` 可中断睡眠、`D` 不可中断睡眠、`T` 暂停、`Z` 僵尸、`+` 前台组

### 2. `fork` vs `exec`
- **`fork`**：建新进程（新 PID），**写时复制（COW）**，返回两次（父得子 PID，子得 `0`）。
- **`exec`**：**不建新进程，PID 不变**，原地替换内存映像。
- **僵尸（`Z`）**：子死父未 `wait`，占 PID/PCB；**孤儿**：父先死，由 **PID 1（`systemd`）** 收养。

### 3. Signal 信号记忆卡
- **终止（礼貌）**：**`SIGTERM`**（15，`kill PID` 默认，可捕获清理）
- **终止（强制）**：**`SIGKILL`**（9，`kill -9`，**不可捕获/不可忽略**）
- **暂停（礼貌）**：**`SIGTSTP`**（20，**`Ctrl + Z`** 发它，可捕获）
- **暂停（强制）**：**`SIGSTOP`**（19，**不可捕获/不可忽略**）
- **中断快捷键**：**`Ctrl + C`** → **`SIGINT`**（2，中断前台进程，可捕获）
- **配套信号**：
  - **`SIGCHLD`**：子进程结束，通知父进程 `wait` 收尸
  - **`SIGCONT`**：`fg`/`bg` 恢复暂停进程继续跑
- **铁律**：全系统**唯二不可捕获/忽略** = `SIGKILL` 和 `SIGSTOP`；关进程先 `SIGTERM`，无效再 `SIGKILL`。

## 四、`vi` 必考 18 键与 4 条公式

- **三模式**：普通模式（迷糊就按 `Esc`）→ 插入模式（`i`/`a`/`o`）→ 底行模式（`:`）。
- **进插入**：`i` 光标前、`a` 光标后、`o` 下一行新开。
- **移动**：`h` 左（**不是 `i`！**）、`j` 下、`k` 上、`l` 右；`0` 行首、`$` 行尾；`gg` 首行、`G` 末行。
- **编辑**：
  - `dd` 删整行、`yy` 复制整行、`p` 贴下一行
  - 连招复制 1–3 行贴末尾：**`gg` → `3yy` → `G` → `p`**
  - `u` 撤销、**`Ctrl + r`** 重做、`.` 重复上次修改
- **底行 4 公式（必带冒号 `:`）**：
  - 显示行号：`:set nu`（永久写进 **`~/.vimrc`**）
  - 查找：`/Word`（`n` 下一个，`N` 上一个）
  - 全文替换：**`:%s/旧词/新词/g`**
  - 读写外部：`:1,5w header`、`:r header`、**`:r !date`**
  - 存退：`:w` 保存、`:wq` 保存退出、`:q!` 强制放弃退出

## 五、Shell 编程与程序解析（实验 5 & 6）

### 1. C++ 转 Bash 4 条保命铁律
- **赋值无空格**：`today=$(date +%Y%m%d)` ✅
- **`[ ]` 里外留空格**：`if [ ! -d "logs" ]; then` ✅
- **配对不串台**：
  - `if ... then ... fi`（**绝不是 `do`！**）
  - `for` / `while` / `until ... do ... done`
  - `case ... in ... ;; ... esac`
- **双括号分清**：`$(命令)` 取输出文字；`$((算式))` 整数运算（`10/3` 得 `3`）。

### 2. `[ ... ]` 三类测试
- **文件/目录**：`-e` 存在、`-f` 文件、`-d` 目录、`-r/-w/-x` 权限；前加 **`!`** 取反。
- **字符串**：`=` 相等、`!=` 不等、`-z` 为空、`-n` 非空（变量加双引号 `"$var"`）。
- **整数**：`-eq`（==）、`-ne`（!=）、`-lt`（<）、`-le`（<=）、`-gt`（>）、`-ge`（>=）。

### 3. 特殊参数、算术、函数与调试
- **参数**：`$0` 脚本名、`$1`…`${10}` 位置参数、`$#` 个数、`"$@"` 独立列表、`"$*"` 合并串、**`$?`** 退出码（`0` 成功）、**`$$`** 当前 PID。
- **三种算术**：
  - `expr \( 10 + 5 \) \* 2`（两侧空格，括号与 `*` 转义）
  - `let x=100`
  - **`$((a % 3))`**（写脚本首选）
- **函数**：独立 `$1`/`$2`；`local` 局部变量；**`return`** 只返 `0–255` 状态码，返文字用 **`echo`** + `res=$(func)`。
- **调试**：`bash -n a.sh` 只查语法；`bash -x a.sh`（或 `set -x` / `set +x`）逐行追踪。

### 4. 实验 6 四大高频脚本模板

**模板 A：奇偶与多分支 `elif`**
```bash
#!/bin/bash
if [ $(($1 % 2)) -eq 0 ]; then
    echo "Even"
else
    echo "Odd"
fi

if [ "$1" -lt 14 ]; then
    echo "Child"
elif [ "$1" -le 17 ]; then
    echo "Youngster"
else
    echo "Adult"
fi
```

**模板 B：`case` 计算器（防 `*` 坑）**
```bash
#!/bin/bash
# 调用乘法需引号：./calculator.sh 3 '*' 4
case "$2" in
    +) echo $(($1 + $3)) ;;
    -) echo $(($1 - $3)) ;;
    # 乘号必加引号或 \*，裸写 *) 是 default！
    '*') echo $(($1 * $3)) ;;
    /) echo $(($1 / $3)) ;;
    *) echo "Invalid" ;;
esac
```

**模板 C：三种循环 + `continue` / `break`**
```bash
#!/bin/bash
for i in {1..10}; do
    echo "$i"
done

# while：条件真时循环
i=1; sum=0
while [ "$i" -le 100 ]; do
    sum=$((sum + i))
    i=$((i + 2))
done

# until：条件假时循环（直到为真才停）
n=10
until [ "$n" -lt 1 ]; do
    echo "$n"
    n=$((n - 1))
done
```

**模板 D：压轴综合 `four.sh`（+ 3 次重试）**
```bash
#!/bin/bash
# 1. 判 root
user=$(whoami)
if [ "$user" = "root" ]; then
    echo "Current user : root"
else
    echo "Current user : $user"
fi

# 2. 判家目录
if [ "$PWD" = "$HOME" ]; then
    echo "You are in the home directory!"
else
    cd "$HOME"
    echo "You have gone back to your home directory!"
fi

# 3. 检测并重建 dir
if [ -d "dir" ]; then
    rm -rf dir
    mkdir dir
    echo "dir has been recreated!"
else
    mkdir dir
    echo "dir has been created!"
fi

# 4. 建 100 文件 + 打包 + 移动 + 改 740
touch dir/file{001..100}
tar -czf allfiles.tar.gz dir
mv allfiles.tar.gz "$HOME/"
ls -l "$HOME/allfiles.tar.gz"
chmod 740 "$HOME/allfiles.tar.gz"
```

**3 次重试循环积木（`logmgr.sh` 同款）**
```bash
count=0
while [ "$count" -lt 3 ]; do
    read -p "Delete logs? (y/n): " c
    case "$c" in
        y) rm -f logs/*.log; break ;;
        n) echo "Kept"; break ;;
        *) count=$((count + 1)) ;;
    esac
done
```
*(中途若 `cd` 去了备份目录，删原目录文件前记得 `cd - > /dev/null` 切回！)*

## 六、14 道顽固错题 1 分钟扫雷

1. **无数据块**：设备文件、管道、套接字。
2. **完整属性**：`stat`（不是 `ls -l`）。
3. **通配符 `*`**：默认不匹配 `.` 隐藏文件；`.*` 含 `.` 和 `..`。
4. **`grep`**：支持正则（`-i` 忽略大小写、`-r` 递归）；逆序是 `sort -r`。
5. **`ps`**：`-e` 全部、`-f` 完整、`-o` 自定义列（非文件描述符）。
6. **`ps aux`**：`USER` 所有者，`COMMAND` 启动命令。
7. **`fork`**：写时复制 COW，独立新 PID，继承 PCB/fd/信号设置。
8. **`exec`**：原地替换内存映像，**不建新进程，PID 不变**。
9. **`2>`**：只重定向 `fd 2`；`2>&1` 把 `fd 2` 并入 `fd 1`。
10. **引用方式**：单引号、双引号、反斜杠（圆括号不是）。
11. **临时改 `PATH`**：关终端失效，永久需写配置文件。
12. **Shell 脚本**：逐行解释的纯文本，**无需编译**。
13. **`git commit -m`**：把**暂存区**固化进版本库，非只改说明。
14. **开源 PR**：Fork → Clone → **建分支**提交 → Push 自己 Fork → 发 PR。
