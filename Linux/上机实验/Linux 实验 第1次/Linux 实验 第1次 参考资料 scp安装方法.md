# Windows 中 `scp` 客户端安装方法

> Linux 技术实验（一）辅助材料，适用于 Windows 10 和 Windows 11。安装完成后，即可在 Windows 命令提示符（`cmd`）中使用 `scp`。

## 一、检查是否已安装 `scp`

按 `Win + R`，输入 `cmd` 并回车，在命令提示符中执行：

```cmd
where scp
```

- 如果显示以 `scp.exe` 结尾的路径，说明已经安装，无需继续。
- 如果提示找不到 `scp`，请任选下面一种方法安装 OpenSSH 客户端。

## 二、通过 Windows 设置安装

| 系统版本 | 操作路径 | 安装按钮 |
| --- | --- | --- |
| Windows 11 | 设置 → 系统 → 可选功能 → 查看功能 | 选择后点击"添加" |
| Windows 10 | 设置 → 应用 → 应用和功能 → 可选功能 → 添加功能 | 选择后点击"安装" |

在可选功能页面搜索 **OpenSSH 客户端**（OpenSSH Client），按上表点击对应按钮并等待安装完成。

## 三、通过管理员命令提示符安装

如果在设置页面中找不到"可选功能"，可在开始菜单中搜索 `cmd`，右键"命令提示符"，选择 **以管理员身份运行**，再执行：

```cmd
dism /online /Add-Capability /CapabilityName:OpenSSH.Client~~~~0.0.1.0
```

看到 `操作成功完成` 或 `The operation completed successfully` 后，关闭并重新打开命令提示符，执行：

```cmd
where scp
```

能够显示 `scp.exe` 的路径即表示安装成功。
