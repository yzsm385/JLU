# 参考资料3-创建nvme磁盘分区及挂载卸载

创建、挂载、卸载 nvme 磁盘分区

一、创建 nvme 磁盘

1. 创建nvme控制器

（1）在VirtualBox7.2.2软件主界面中，依次点击：Machines->openEuler24.03(安装好的

虚拟机)->存储

![](assets/参考资料3-创建nvme磁盘分区及挂载卸载/p1_1.jpg)

①②③

（2）在弹出窗口中点击下面的加号，然后选择NVMe(PCIe)，创建NVMe控制器

![](assets/参考资料3-创建nvme磁盘分区及挂载卸载/p1_2.jpg)

2. 创建NVMe磁盘

（1）点击NVMe控制器行中右侧的“加号”

![](assets/参考资料3-创建nvme磁盘分区及挂载卸载/p2_1.jpg)

（2）在弹出窗口中点击“创建”

![](assets/参考资料3-创建nvme磁盘分区及挂载卸载/p2_2.jpg)

（3）设定磁盘大小后，点击“完成”

![](assets/参考资料3-创建nvme磁盘分区及挂载卸载/p3_1.jpg)

（4）点击“选择”

![](assets/参考资料3-创建nvme磁盘分区及挂载卸载/p3_2.jpg)

（5）点击“确定”，完成磁盘创建

![](assets/参考资料3-创建nvme磁盘分区及挂载卸载/p4_1.jpg)

二、nvme 磁盘挂载与卸载

1. 使用管理员账号root登录，执行 lsblk 命令后观察nvme磁盘的名称（NAME）与挂载点

（MOUNTPOINTS）。(注意：此处命令执行需要截图) lsblk

2. 使用 fdisk 命令在nvme磁盘上创建一个主分区，假设nvme磁盘名称为nvme0n1。

fdisk /dev/nvme0n1

在fdisk的交互命令中依次输入：

n (新建) p (主分区) 1 (分区号)回车 (默认起始扇区)回车 (默认结束扇区) w (写入并退出)

3. 使用 mkfs 命令为新分区创建ext4类型的文件系统

mkfs.ext4 /dev/nvme0n1p1

4. 挂载nvme0n1p1分区。

（1）在/mnt目录中创建子目录 nvmedisk 。

mkdir /mnt/nvmedisk

（2）将nvme0n1p1分区挂载到目录 nvmedisk 。

mount /dev/nvme0n1p1 /mnt/nvmedisk

（3）执行命令lsblk，查看nvme磁盘与分区的名称（NAME）与挂载点（MOUNTPOINTS）。

(注意：此处命令执行需要截图) lsblk

5. 卸载nvme0n1p1分区

（1）使用umount命令，卸载分区。

umount /dev/nvme0n1p1

（2）执行lsblk命令，观察nvme磁盘与分区的名称（NAME）与挂载点（MOUNTPOINTS）。

lsblk
