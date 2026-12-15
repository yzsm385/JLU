# Linux 实践 第1次 参考资料 安装Posix手册与图形桌面

## 一、更新 openEuler 操作系统

将 openEuler 虚拟机上已经安装的软件更新到最新版本：

1. 使用管理员 `root` 账号登录 openEuler 虚拟机。
2. 执行以下命令更新软件包：

```bash
dnf -y upgrade
```

## 二、在 openEuler 中安装 Posix man 手册页

openEuler 默认未安装 man 手册页（执行 `man ls` 时提示 `No manual entry for ls`）。以 `root` 身份依次执行以下命令：

1. 下载 Posix man 手册页压缩包：

```bash
wget https://mirrors.edge.kernel.org/pub/linux/docs/man-pages/man-pages-posix/man-pages-posix-2017-a.tar.gz
```

2. 解压缩：

```bash
tar -xvzf man-pages-posix-2017-a.tar.gz
```

3. 安装 Posix man 手册页：

```bash
cd man-pages-posix-2017
make
```

4. 创建和更新预格式化的 man 手册页：

```bash
cd
catman
```

5. 验证安装：

```bash
man ls
```

## 三、安装图形桌面

根据 openEuler 社区技术文档《图形桌面使用 | 文档 | openEuler 社区》为虚拟机安装图形用户界面。

> 备注：命令行模式为 `multi-user.target`，可用 `systemctl set-default` 命令重新设回。
