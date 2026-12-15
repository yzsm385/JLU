# 资料参考1-VirtualBox7.2.2安装openEuler24.03

VirtualBox-7.2.2 安装 openEuler-24.03

一、下载安装软件

1.1 下载安装VirtualBox7.2.2与VirtualBox 7.2.2 Extension Pack

下载链接：https://www.VirtualBox.org/wiki/Downloads安装VirtualBox7.2.2,然后再安装VirtualBox 7.2.2 Extension Pack。

1.2 下载openEuler 24.03 LTS SP4

下载链接：

openEuler下载 | openEuler ISO镜像 | openEuler社区下载选项：

架构：x86_64 ； 场景：服务器 ； 软件包类型：Offline Standard ISO

二、新建虚拟机

2.1 依次点击：主页－〉新建

![](assets/资料参考1-VirtualBox7.2.2安装openEuler24.03/p1_1.jpg)

①②

2.2 输入虚拟机名和操作系统

![](assets/资料参考1-VirtualBox7.2.2安装openEuler24.03/p2_1.jpg)

指定虚拟机名称①选择保存虚拟机文件的文件夹②③选择用于安装虚拟机的iso文件步骤③选择完ISOImage后，系统会自动识别类型和版本

![](assets/资料参考1-VirtualBox7.2.2安装openEuler24.03/p2_2.jpg)

① 保持默认用户名或重新命名用户名，然后设置密码②可采用默认设置或根据需要进行修改

2.3 设置虚拟机内存大小与CPU数量（建议内存不少于4GB，CPU核心数不少于2），并勾

选Use EFI

![](assets/资料参考1-VirtualBox7.2.2安装openEuler24.03/p3_1.jpg)

2.4 设置虚拟机硬盘大小（建议不少于40G）

![](assets/资料参考1-VirtualBox7.2.2安装openEuler24.03/p3_2.jpg)

2.5 点击“完成”，完成虚拟机创建。

三、安装 openEuler 系统

上一步完成后，系统会自动启动该虚拟机，进行openEuler系统安装过程，步骤如下：

![](assets/资料参考1-VirtualBox7.2.2安装openEuler24.03/p4_1.jpg)

![](assets/资料参考1-VirtualBox7.2.2安装openEuler24.03/p4_2.jpg)

![](assets/资料参考1-VirtualBox7.2.2安装openEuler24.03/p5_1.jpg)

点击此处，设置安装磁盘

![](assets/资料参考1-VirtualBox7.2.2安装openEuler24.03/p5_2.jpg)

点击此处，选择默认磁盘及分区方案

![](assets/资料参考1-VirtualBox7.2.2安装openEuler24.03/p6_1.jpg)

点击此处，激活root账号

![](assets/资料参考1-VirtualBox7.2.2安装openEuler24.03/p6_2.jpg)

勾选此处，并设置root的密码，然后按 Done

![](assets/资料参考1-VirtualBox7.2.2安装openEuler24.03/p7_1.jpg)

点击此处，并设置网络

![](assets/资料参考1-VirtualBox7.2.2安装openEuler24.03/p7_2.jpg)

打开此处网络开关，然后按 Done

![](assets/资料参考1-VirtualBox7.2.2安装openEuler24.03/p8_1.jpg)

点击此处，选择系统安装规模与类型

![](assets/资料参考1-VirtualBox7.2.2安装openEuler24.03/p8_2.jpg)

选择Server，然后单击 Done

![](assets/资料参考1-VirtualBox7.2.2安装openEuler24.03/p9_1.jpg)
