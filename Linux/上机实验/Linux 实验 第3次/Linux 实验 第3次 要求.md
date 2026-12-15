# Linux 实验 第3次 要求

实验 3：文件高级操作按照如下要求进行实验并填写实验报告，上传到学习通。实验报告基于“3.实验报告3模板.docx”填写，文件名为“学号-姓名.docx”。

报告只写模板要求的内容，重点说明指定结果、现象和必要结论，不必逐条抄录全部命令。模板未设置填写区的操作只需实际完成并核对结果，实验环境与前置操作不写入报告。

除模板明确要求的位置外，实验结果打字输入，不要截图。

实验环境与前置要求先以 root 登录 openEuler24.03LTS-SP4 虚拟机，完成实验组、个人普通用户和 sudo权限配置。下文的 s<学号> 仅作示例，请替换为本人学号（保留开头的 s）；后续实验统一使用该普通用户完成。

(1)创建实验组 linuxlab，并确认组已写入系统。若提示该组已存在，可跳过创建命令，

直接执行查询命令。

groupadd linuxlab getent group linuxlab

(2)创建个人普通用户，将其主组设为 linuxlab，并设置该用户自己的登录密码。参数

-m 创建主目录，-g 指定主组，-s 指定登录 Shell。

useradd -m -g linuxlab -s /bin/bash s<学号> passwd s<学号> id s<学号>

(3)将普通用户追加到 openEuler 默认的 wheel 管理组，使其获得 sudo 权限，然后

分别检查 wheel 组成员和该用户的 sudo 授权。

usermod -aG wheel s<学号> getent group wheel

sudo -l -U s<学号>

(4)以新用户身份重新建立登录会话，验证当前身份、所属组和 sudo 提权结果。sudo 首

次使用时应输入 s<学号> 自己的密码，而不是 root 密码。

su - s<学号> whoami groups

sudo -l

sudo whoami

一、文件的复制、移动与链接

(1) 在自己的家目录中，使用mkdir命令创建如图1所示的目录结构（注意目录名称的

大小写）。

![](assets/Linux_实验_第3次_要求/p2_1.jpg)

图1 目录结构

(2) 执行 tree exp3 命令，查看所创建的目录和要求是否相符。

(3) 在自己的家目录中，使用 cp 命令，将 /etc/passwd 文件复制到 MyDoc 子目录中。

思考系统允许普通用户复制 /etc/passwd 文件的原因，并通过命令验证对于文件权限设置的思考。

(4) 使用 mv 命令将 MyDoc 目录中的 passwd 文件重命名为 mypwd 。

(5) 使用一条 ls -i 命令同时查看 /etc/passwd 文件和 mypwd 文件的索引节点号。

(6) 使用 ln 命令，在 MyDoc 目录中创建 mypwd 文件的硬链接文件 mypwdhl 。

(7) 使用 ln 命令，在 MyDoc 目录中为 /etc/passwd 文件创建软链接文件

passwdsl 。

(8) 使用一条 ls -il 命令，同时查看 /etc/passwd 、 mypwd 、 mypwdhl 和

passwdsl 四个文件的索引结点号和文件大小，并思考他们索引节点号和文件大小异同的原因。

(9) 在 exp3 目录中，使用 ln 命令为目前系统中已有的 /etc 目录创建软链接文件

etclink 。写出这条命令。然后使用 ls 命令分别查看目录 /etc 和 etclink 中的内容。

第一部分报告要求：按模板填写普通用户能够读取 /etc/passwd 的原因及验证命令、ls-i 命令、硬链接创建命令、四个文件 inode 与大小的异同，以及 etclink 目录软链接创建命令。其余目录、索引节点和链接观察只需实际完成并核对结果。

二、通配符的使用

(1) 进入 Tool 目录，使用touch命令创建文件 report 、 report1 、 report2 、

areport 、 breport 和 report32 。

(2) 使用 ls 命令列出以 report 开头，后面是一个任意字符的文件。

(3) 使用 ls 命令列出以 report 开头，后面是两个任意字符的文件。

(4) 使用 ls 命令列出以 report 结尾的文件。

(5) 使用 ls 命令列出 r 开头，2结尾的文件。

(6) 使用 ls 命令列出以 a 或者 b 开头的文件。

(7) 使用 ls 命令列出不以 a 或者 b 开头的文件。

(8) 使用 ls 命令列出以1或者2或者3结尾的文件。

(9) 将当前目录中的所有文件拷贝到 Game 目录中。

(10)将 report 开头的文件移动到 MyBin 目录中。

第二部分报告要求：按模板填写创建 report 系列文件的命令、将当前目录全部文件复制到 Game 的命令，以及将 report 开头文件移动到 MyBin 的命令。

三、文件查找与处理

以下命令要求在家目录中执行。

(1) 在家目录中，查找所有名为 report 的文件。

(2) 在Game目录中，查找所有以 report 结尾的文件。

(3) 在Game目录中，查找以数字 1或者 2 结尾，或者以字母 a 或者 b 开头的文件。

(4) 在家目录中，查找所有以My开头的目录文件。

(5) 在Game目录中，找到以 a 或者 b 开头的文件，并将它们复制到目录 MyBin 中。

(6) 使用 grep 命令查找 /etc/passwd 文件中包含root字符串的行。

(7) 使用 grep 命令查找 /etc/passwd 文件中包含自己学号的行。

(8) 使用 grep 命令查找 /etc/passwd 文件中不包含 root 字符串的行。

(9) 执行命令 grep ^s..25 /etc/passwd ，查看所得结果并思考命令的含义。

(10)执行命令 grep login$ /etc/passwd ，查看所得结果并思考命令的含义。

(11)使用vi创建文件phone.list，内容如下（下面字段间的分隔符应为tab，不要简

单复制粘贴，否则会出错）：

Alice 555-1234 32 alice@qq.com Bob 555-5678 28 bob@gmail.com Alice 555-0011 28 alice2nd@qq.com Charlie 555-9012 35 charlie@qq.com David 555-3456 22 david@tom.com Eva 555-7890 29 eva@gmail.com Frank 555-2345 41 frank@qq.com Grace 555-6789 26 grace@tom.com Henry 555-0123 33 henry@gmail.com Ivy 555-4567 24 ivy@qq.com Jack 555-8901 31 jack@tom.com使用 cut 命令从 phone.list 文件中提取第1，2，4个字段。

(12)使用 cut 命令从 phone.list 文件中提取第1-4个字符，根据结果思考tab键算

几个字符。

(13)使用 cut 命令从 /etc/passwd 文件中提取第1，3，4，7个字段。

(14)使用vi创建文件numbers，内容如下：

-3.5

3.14

-15.2

-7.8

2.718

-0.5

使用 sort 命令分别对numbers 文件安装默认和数值进行排序。

(15)使用 sort 命令对phone.list 文件按照默认进行排序。

(16)使用 sort 命令对phone.list 文件分别按照第1个字段进行排序和第3个字段进

行排序。

(17)使用 sort 命令对phone.list 文件按照第1个字段和第2个字段进行排序。

第三部分报告要求：按模板填写 find、grep、cut 和 sort 的指定命令及结果说明。phone.list、numbers 等内容只需按题目创建，不要求抄录。

四、文件权限

1. 创建实验对象

(1) 进入 MyDoc 目录，执行 mkdirdir1 创建目录 dir1，执行 echo"thisisfile1" >

file1 创建文件 file1。执行 ls -ld dir1 file1，确认两个对象均由当前普通用户拥有。

2. 符号模式

(2) 使用 chmod 命令剥夺目录 dir1 所有者的读权限，然后执行ls dir1 观察命令执

行结果。

(3) 使用 chmod 命令恢复目录 dir1 所有者的读权限，然后剥夺所有者的写权限。接

着在dir1中创建子目录subdir，查看命令执行效果。

(4) 使用 chmod 命令恢复目录 dir1 所有者的写权限，然后剥夺所有者的执行权限。

接着执行命令 cd dir1 ，查看命令的执行效果。

(5) 使用chmod命令剥夺文件 file1 所有者的读权限，然后使用 cat 命令查看 file1

内容，观察命令执行效果。

(6) 使用 chmod 命令恢复文件 file1 所有者的读权限，剥夺文件 file1 所有者的写

权限。接着使用 vi 编辑文件 file1 ，然后使用 :wq 命令保存修改内容，查看命令执行效果。

(7) 将文件 /bin/date 拷贝到 MyDoc 目录中并重命名为 datetime 。使

用 ./datetime 执行该命令，查看命令执行结果。使用chmod命令剥夺datetime文件所有者的执行权限，然后再次执行 ./datetime ，查看命令执行情况。

3. 数字权限模式

(8) 使用数字模式完成以下权限设置：将 file1 设置为所有者可读、可写、不可执行，

组用户和其他用户可读、不可写、不可执行；观察后，将 file1 设置为所有者可读、可写、不可执行，组用户和其他用户无任何权限。分别写出各步骤的 chmod 命令；每次执行后使用 stat file1 查看。

4. 修改拥有者与所属组

(9) 执行 id，记录当前用户名、UID、主组名和 GID；执行 ls-lfile1，记录文件初

始状态的拥有者和所属组。

(10)先不使用 sudo，分别执行 chown root:root file1 和 chown :root file1，记录

两条命令的实际输出，并依据输出分析各自的结果和原因。

(11)执行 sudo chown root:root file1，然后执行 sudo chown 用户名:主组名 file1

（替换为前面记录的用户名和主组名），将文件恢复给当前普通用户。两条命令执行后分别运行 ls-lfile1，将初始状态、改为 root 和恢复后的三种状态填入同一张表并比较。

第四部分报告要求：按模板填写创建 file1 的命令及初始归属、符号权限观察表、数字模式设置与 file1 恢复命令、归属状态表、未使用 sudo 的 chown 结果分析，以及目录和文件读、写、执行权限的含义。
