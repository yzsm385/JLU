# 第二次课后实践作业：Rust 工具链安装与首个项目实践

> 本作业不要求学 Rust 语法，只需看懂 `fn main() { println!("…"); }` 这一句；变量、类型、所有权留到后续课程。

## 一、任务目标

在第 1 次作业装好的 openEuler 环境（或你自己的 Linux 环境）上，用第 2 章学过的软件管理方法完成以下三个模块：
- **模块一**：用 `dnf` 安装 Rust 工具链（`rust` 与 `cargo` 两个包）
- **模块二**：验证工具链（版本、判断内建与外部命令）
- **模块三**：用 `cargo` 创建并运行一个 Rust 项目（改源码、跑起来、比较两种构建），并用简答题总结出对 Rust 项目结构的初步认识

## 二、模块一：用 `dnf` 安装 Rust 工具链

1. 先确认仓库里有这两个包：执行 `dnf search rust`，记录输出；
2. 安装：`sudo dnf install rust cargo`（安装需要提权，密码是你自己的登录密码）；
3. 确认装上了并记录版本：`rpm -q rust cargo`（版本号写进下面的思考题答案）。

## 三、模块二：验证工具链

1. 查版本：`rustc --version`、`cargo --version`；
2. 判断类型：`type rustc`，说明它是内建命令还是外部命令，并写出可执行文件的完整路径；
3. 需要时查帮助：`rustc --help`。

## 四、模块三：用 `cargo` 创建并运行项目

1. **创建项目**：在家目录下执行 `cargo new hello_rust`（登录后默认就在家目录，可用 `pwd` 确认）；
2. **进入项目目录**：`cd hello_rust`（下面所有命令都在这里执行）；
3. **看结构**：`ls -R` 或 `ls -l`，确认能看到 `Cargo.toml`（清单）与 `src/main.rs`（源码）两个关键文件；
4. **查看这两个文件**：`cat Cargo.toml`、`cat src/main.rs`，各用一句话说清作用；
5. **用 vi 修改 `src/main.rs`**，做两处改动（vi 的使用方法见《参考资料2.1-极简vi教程》）：
   - 输出内容改成 `你的学号 你的姓名`；
   - 再加一行输出（内容自定）；
6. **运行**：`cargo run`（输出里要能看到你的学号与姓名）；
7. **两种构建**：`cargo build` 与 `cargo build --release`，然后 `ls -l target/debug target/release` 比较两个目录的差别；
8. **查看并运行编译产物**（在项目根目录下依次执行，最后一步回到项目根目录）：

```bash
cd target
ls                  # 应看到 debug 与 release 两个子目录
cd release
ls                  # 看到可执行文件 hello_rust（名字与项目名一致；改过包名就按实际名字写）
./hello_rust        # 直接运行这个可执行文件，输出应与 cargo run 一致
cd ../..            # 回到项目根目录，后面的命令都要在这里执行
```

   - **选做**：到 `target/debug` 里再跑一次同名文件，用 `ls -l` 比较两个可执行文件的体积。
9. **交前清理**：回到项目根目录执行 `cargo clean`，把编译产物删掉（源码保留，`cargo run` 时还能重新生成）。
10. **截图**：`01_cargo_run.png`，要求见第六节。

## 五、学习要求

通过查阅资料或使用大模型工具（如 DeepSeek、Kimi、智谱、千问等）自学 `dnf`、`rustc`、`cargo` 的用法，理解三者的分工：包管理器负责装，编译器负责编，构建工具负责带项目；并用自己的话总结出 Rust 项目的目录结构与编译方法，完成第六节的《思考题》。

## 六、需上传的产出物（三件）

| 产出物 | 说明 |
| --- | --- |
| `hello_rust/` | 你的项目目录：含 `Cargo.toml` 与改后的 `src/main.rs`；交前执行 `cargo clean`，不要带 `target/` |
| `思考题.md` | 下面 5 题的简答，每题 2—3 句 |
| `01_cargo_run.png` | 一张截图：项目根目录里执行 `cargo run`，命令与提示符可见，输出里能看到你的学号与姓名 |

### 思考题（5 题；每题只问一件事，用 2—3 句作答）

| 题号 | 题目 |
| --- | --- |
| 1 | `cargo new hello_rust` 之后，项目里有哪些文件与目录？它们各是什么作用 |
| 2 | 本次用到的 `dnf`、`rustc`、`cargo` 各负责什么？你用什么命令确认工具装在哪里、结果是什么 |
| 3 | 你只输入了 `cargo run`，屏幕上为什么依次出现 `Compiling`、`Finished`、`Running` 三行？它们各表示什么 |
| 4 | 构建之后多出来的 `target/` 里，`debug` 与 `release` 有什么差别？交前执行 `cargo clean` 时 `target/` 怎样了 |
| 5 | 用你自己的话说说 `src/main.rs` 里的程序做了什么（不要求讲语法细节） |

### 提交格式

`学号_姓名.zip`，内含：
- `hello_rust/`（`Cargo.toml` + `src/main.rs`，已 `cargo clean`）
- `思考题.md`（5 题答案，按模板填写）
- `01_cargo_run.png`（含学号与姓名的 `cargo run` 输出）

### 备注：如何把文件从虚拟机里的 openEuler 传到 Windows

需要传出来的只有 `hello_rust/` 目录：截图是在 Windows 侧截的，思考题答案也可以在 Windows 侧撰写。传出来的应当是已按第 9 步执行过 `cargo clean` 的那一份（目录里不含 `target/`）。

1. **前提**：虚拟机用桥接网络（安装时已选「桥接网卡」）。在虚拟机里执行 `ip a` 查到自己的 IP（形如 `192.168.x.x`），Windows 侧能 ping 通这个地址即可。若当初装成了 NAT，请在 VirtualBox「设置 → 网络 → 连接方式」里改回桥接网卡（改之前先把虚拟机关机），改完再用 `ip a` 重新查一次 IP。
2. **SCP（推荐，Windows 10/11 自带）**：在 Windows 的 PowerShell 里执行 `scp -r 用户名@IP:~/hello_rust .`（`用户名` 与 `IP` 换成你自己的：用户名是你登录 openEuler 用的账号，IP 用 `ip a` 查）。
3. **图形化工具**：WinSCP / Xftp / FileZilla 任选其一，协议选 SFTP，主机填虚拟机的 IP、端口 22，登录后把 `hello_rust` 拖到 Windows 侧。
4. **共享文件夹（不走网络也可用）**：VirtualBox 先装增强功能（「设备 → 安装增强功能」），再在「设置 → 共享文件夹」添加共享目录（例如 `share`）；虚拟机里执行 `sudo mkdir -p /mnt/share`、`sudo mount -t vboxsf share /mnt/share`，然后 `cp -r ~/hello_rust /mnt/share/`。
5. **连不上时依次检查**：Windows 能否 ping 通虚拟机 IP（ping 不通，多半是还在 NAT 模式或不在同一网段）→ `systemctl status sshd` 是否在运行 → 防火墙是否放行 22 端口（`sudo firewall-cmd --add-service=ssh`，或临时 `sudo systemctl stop firewalld`）。
6. 传到 Windows 后，把 `hello_rust/`、`思考题.md`、`01_cargo_run.png` 放进同一个文件夹，压缩成 `学号_姓名.zip` 提交。

## 七、评分标准

| 证据 | 权重 | 评价要点 |
| --- | --- | --- |
| 思考题（简答） | 30 | 5 题各 6 分：目录结构、工具链与验证、`cargo run` 的三步、编译产物（`debug` 与 `release`）、读懂程序；要求用自己的话作答 |
| 项目：源码 | 25 | `src/main.rs` 里有学号与姓名，且新增了一行输出（不是模板原样） |
| 项目：结构与清单 | 10 | `Cargo.toml` 完整未被改坏；`src/main.rs` 在 `src/` 下；项目可正常编译运行 |
| 项目：可复现 | 10 | 用你交的 `hello_rust/` 重新 `cargo run`，能得到与截图一致的输出（源码与输出对得上） |
| 截图 1 张 | 15 | `01_cargo_run.png`：命令与提示符可见，输出里有学号与姓名 |
| 文档规范 | 10 | 截图与思考题文件命名 4 分；压缩包命名 `学号_姓名.zip` 3 分；清晰可读 3 分 |

### 扣分项
- `src/main.rs` 缺学号姓名，或是模板原样：扣 25 分
- 项目缺 `Cargo.toml`，或 `main.rs` 不在 `src/` 下：扣 10 分
- 项目无法编译运行（`cargo run` 报错）：扣 10 分
- 压缩包里含 `target/` 目录：扣 3 分
- 截图里看不到命令或提示符，或输出中没有学号姓名：该检查点 0 分
- 图片文件名错误：扣 4 分
- 压缩包或思考题文件名不符要求：各扣 2 分
- 思考题整段照抄课件或网上：该题按 0—3 分给
- 思考题的描述与产物或截图不符（例如说比较过 release 但项目里没有对应记录）：扣 4 分
- 截图模糊、关键信息被遮挡：扣 3 分

## 八、特别提示

1. **包名**：openEuler 24.03 上 Rust 工具链的包名是 `rust` 与 `cargo`；若 `dnf install` 报找不到包，先 `dnf search rust` 看实际包名，再决定装法与写法。
2. **提权**：安装会写入系统目录，必须 `sudo`；输入的是你自己的密码，不建议直接用 `root` 登录做作业（呼应第 2 章"最小权限"）。
3. **先 `cd` 再干活**：`cargo new` 会在当前目录下建 `hello_rust`，先 `cd hello_rust` 再执行后面的命令（`vi src/main.rs`、`cargo run` 都要求站在项目根目录，也就是能看到 `Cargo.toml` 的那一层）；提示符里能看到当前目录，可随时用 `pwd` 确认。
4. **`target/` 不要交**：它是编译产物，体积大且可重新生成；打包前执行 `cargo clean`。
5. **只改输出**：本作业只要求改 `println!` 里的内容，不要求写逻辑；语法细节后面章节再讲。
6. **截图只交一张**：就是含学号与姓名的 `cargo run` 输出那一页，保留命令与提示符（如 `[tux@localhost hello_rust]$`），不要只截结果。
7. **思考题怎么答**：允许查资料、问大模型，但答案要用你自己的话；只抄现成结论不给分（与课程 AI 使用协议一致，要留下自己的验证痕迹）。
8. **为什么要写 `./hello_rust`**：当前目录通常不在命令的查找路径里，所以运行当前目录下的程序要写 `./`（`./` 就是"当前目录"这个路径分量）；在 `target/release` 里跑完记得 `cd ../..` 回到项目根目录。

## 附件（参考）

- The Rust Programming Language（Rust 官方教程，`https://doc.rust-lang.org/book/`）
- `参考资料2.1-极简vi教程.md`（本次作业第 5 步使用；含四项基本操作、修改 `src/main.rs` 的具体步骤与常见错误五例）
