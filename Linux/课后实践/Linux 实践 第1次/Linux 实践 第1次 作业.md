# 第一次课后实践作业：虚拟化平台搭建与 openEuler 系统安装实践

## 一、任务目标

使用 VirtualBox（开源）或 VMware Workstation（免费个人版）虚拟化软件，完成以下实验模块：
- **模块一**：虚拟化软件安装与 openEuler 24.03 LTS SP4 系统安装
- **模块二**：Posix man 手册页安装与图形桌面环境配置
- **模块三**：NVMe 磁盘添加、分区、格式化与挂载操作

## 二、安装 VirtualBox/VMware 与 openEuler 系统

根据附件中《参考资料1-VirtualBox7.2.2安装openEuler24.03步骤》，完成以下实验：
1. 安装 VirtualBox 或 VMware Workstation 虚拟机软件；
2. 在虚拟机中安装 openEuler 24.03 LTS SP4；
3. 启动 openEuler 系统，使用 `root` 账户登录，执行 `hostnamectl` 命令，截图上传。

## 三、安装 Posix man 手册页与图形桌面

根据附件中《参考资料2-安装Posix man手册页与图形桌面》，完成以下实验：
1. 在 openEuler 中安装 Posix man 手册页；
2. 安装图形桌面；
3. 执行 `man ls` 命令，截图上传；
4. 启动图形界面，截图整个虚拟机界面并上传。

## 四、添加 NVMe 磁盘并操作分区

根据附件中《参考资料3-创建nvme磁盘分区及挂载卸载》，完成以下实验：
1. 为虚拟机添加 NVMe 磁盘；
2. 在 NVMe 磁盘上创建分区，完成挂载与卸载操作；
3. 添加磁盘后，首次执行 `lsblk` 命令，截图上传；
4. 完成 NVMe 磁盘分区、格式化及挂载操作后，再次执行 `lsblk` 命令，截图上传。

## 五、学习要求

通过查阅资料或使用大模型工具（如 DeepSeek、Kimi、智谱、千问等）自学掌握"参考资料 1-3"中全部命令的用法，并理解其作用。

## 六、需上传的截图（规范命名）

必须提供以下可视化证据，严格按照标准文件名命名：

| 序号 | 标准文件名 | 对应实验 | 截图内容要求 |
| --- | --- | --- | --- |
| 01 | `01_hostnamectl.png` | 模块一 | 终端执行 `hostnamectl`，清晰显示：`Static hostname`（主机名）、`Operating System: openEuler 24.03 LTS SP4`、`Kernel` 版本 |
| 02 | `02_man_ls.png` | 模块二 | 终端执行 `man ls`，清晰显示：页头 `LS(1)` 或 `LS(1POSIX)`、`NAME` 与 `DESCRIPTION` 段落、底部 `Manual page` 提示 |
| 03 | `03_desktop.png` | 模块二 | 完整虚拟机窗口截图（含软件标题栏"VirtualBox"或"VMware"），显示图形桌面环境 |
| 04 | `04_lsblk_first.png` | 模块三 | 首次执行 `lsblk`，显示：原始系统磁盘、新增 NVMe 设备（`nvme0n1`，无分区，无挂载点） |
| 05 | `05_lsblk_second.png` | 模块三 | 二次执行 `lsblk`，显示：NVMe 分区（`nvme0n1p1`）、文件系统类型（`FSTYPE`）、挂载点（`MOUNTPOINT`） |

> **提交格式**：`学号_姓名.zip`，内含上述 5 个 png 文件。

## 七、评分标准

| 维度 | 权重 | 评价要点 |
| --- | --- | --- |
| 操作完成度 | 80% | 5 个截图检查点全部通过：`hostnamectl` 显示 openEuler 24.03 LTS SP3 系统信息（16 分）；`man ls` 显示 Posix 手册页（16 分）；图形桌面完整窗口截图（16 分）；首次 `lsblk` 显示 NVMe 设备无分区（16 分）；二次 `lsblk` 显示分区已挂载（16 分） |
| 文档规范 | 20% | 图片命名规范（10 分）：严格按照 `01_hostnamectl.png` 至 `05_lsblk_second.png` 命名；压缩包命名规范（5 分）：`学号_姓名.zip`；图片清晰度（5 分）：分辨率适中，文字清晰可读 |

### 扣分项
- 图片文件名错误：每个扣 2 分
- NVMe 设备名错误（如显示为 `sdb` 而非 `nvme0n1`）：相关检查点扣 8 分
- `03_desktop.png` 非完整窗口截图（无软件边框）：扣 8 分
- 截图模糊 / 关键信息遮挡：相关检查点扣 4 分

## 八、特别提示

1. **虚拟化平台选择**：支持 VirtualBox（开源）或 VMware Workstation Player（免费个人版）均可。添加磁盘时需在"虚拟硬盘类型"中手动选择 NVMe（默认可能为 SCSI/SATA）。
2. **NVMe 命名规则**：openEuler 中 NVMe 设备命名为 `nvme0n1`，第一分区为 `nvme0n1p1`，与 SATA 磁盘的 `sda`/`sda1` 不同，操作时务必通过 `lsblk` 确认设备名。
3. **数据安全**：实验涉及分区与格式化操作，务必确认操作对象为新增的 NVMe 磁盘（`nvme0n1`），而非系统磁盘，否则将导致系统损坏。
4. **截图要求**：
   - 终端截图需保留命令提示符（如 `[root@localhost ~]#`）和完整输出；
   - `03_desktop.png` 必须为完整虚拟机窗口（含软件标题栏），不可仅截取桌面内部区域。

## 附件

- `资料参考1-VirtualBox7.2.2安装openEuler24.03.pdf`（VMware Workstation Player 按照步骤与方法类似）
- `参考资料2-安装Posix man手册页与图形桌面.pdf`
- `参考资料3-创建nvme磁盘分区及挂载卸载.pdf`
