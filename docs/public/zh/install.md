---
title: 安装 NeoHM
description: 在 macOS、Windows 或 Linux 上下载并安装 NeoHM。
group: 快速开始
order: 2
---

从 [GitHub Releases](https://github.com/oneo-dev/neohm/releases/latest) 下载 NeoHM，然后按你的系统操作。

| 系统 | 适用于 | 下载 |
| --- | --- | --- |
| macOS | macOS 13 或更高版本，Apple 芯片和 Intel | `.dmg` |
| Windows | x64 和 ARM64 | 安装程序 `.exe` |
| Linux | x64 和 ARM64 | `install.sh` 或 `.deb` |

## macOS

1. 打开 `.dmg`，把 NeoHM 拖到“应用程序”文件夹。
2. NeoHM 没有经过 Apple 公证，macOS 会阻止它首次启动。请在终端中放行一次：

   ```sh
   xattr -dr com.apple.quarantine /Applications/NeoHM.app
   ```

3. 从“应用程序”中打开 NeoHM。它的图标出现在菜单栏，不在程序坞中。

请把 NeoHM 留在“应用程序”文件夹，这样它才能[自行更新](updates.md)。

## Windows

1. 运行与处理器对应的安装程序 `.exe`：x64（也叫 `amd64`）或 ARM64。
2. 安装程序没有签名，SmartScreen 可能会弹出警告。点击**更多信息**，再点击**仍要运行**。
3. 从“开始”菜单打开 NeoHM。它的图标出现在任务栏的托盘中，有时在隐藏的图标里。

## Linux

用普通用户（不要用 root）在终端中运行：

```sh
curl -fsSL https://github.com/oneo-dev/neohm/releases/latest/download/install.sh | sh
```

然后从应用程序菜单打开 NeoHM。如果脚本提示缺少组件，请运行它给出的命令。

托盘图标另有两个条件：

- **AppIndicator 库**：`libayatana-appindicator3`，有些发行版默认没有安装。
- **使用 GNOME 时**：需要 AppIndicator 扩展，没有它 GNOME 不会显示托盘图标。

:::note[关于 .deb 软件包]
Releases 中也有 `.deb` 软件包，会为电脑上的所有用户安装 NeoHM。这样安装的 NeoHM 不会自行更新，想在应用内更新请使用 `install.sh`。
:::

## 下一步

[把 NeoHM 连接到 Home Assistant](connect.md)。
