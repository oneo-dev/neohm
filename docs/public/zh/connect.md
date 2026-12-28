---
title: 连接 Home Assistant
description: 在 Home Assistant 中创建访问令牌，并用它连接 NeoHM。
group: 快速开始
order: 3
---

NeoHM 需要两样东西：Home Assistant 的地址，以及允许它访问的令牌。

## 创建访问令牌

1. 在浏览器中打开 Home Assistant，点击侧边栏底部你的名字，进入用户资料。
2. 打开**安全**标签页，找到**长期访问令牌**。
3. 点击**创建令牌**，取一个名字，例如 `NeoHM`。
4. 复制令牌。Home Assistant 只显示这一次。

## 连接 NeoHM

1. 启动 NeoHM。连接成功之前，它打开时会显示**设置**。
2. 在 **Home Assistant** 下的**地址**中，填写你在浏览器中使用的地址，包括端口：

   ```text
   http://homeassistant.local:8123
   ```

3. 把令牌粘贴到**访问令牌**。
4. 点击**连接**。NeoHM 会显示找到了多少设备，例如**已连接，共 12 个设备**。
5. 点击右上角的按钮关闭设置，就能看到你的设备。

如果 macOS 询问是否允许 NeoHM 查找本地网络中的设备，请选择允许。

如果看到错误，请在[故障排除](troubleshooting.md)中查找。

## 选择合适的地址

| 在哪里使用 NeoHM | 地址示例 |
| --- | --- |
| 在家 | `http://homeassistant.local:8123` |
| 在家，但域名打不开 | `http://192.168.1.20:8123` |
| 外出 | `https://home.example.com` |

- 地址没有以 `http://` 或 `https://` 开头时，NeoHM 使用 `http://`。
- 不要带上仪表盘的路径，例如 `/lovelace`。
- NeoHM 只保存一个地址。如果电脑经常带出门，请填写在哪里都能用的地址。

## 换一个 Home Assistant

在**设置**中填写另一个地址和令牌，再次点击**连接**。

## 保管好令牌

令牌能做你的 Home Assistant 账户能做的一切。

- NeoHM 把它以明文保存在电脑上，位于个人文件夹的 `.neohm` 文件夹中，只有你的用户账户能读取。
- NeoHM 只把它发送到你填写的地址。
- 要收回 NeoHM 的访问权限，请在 Home Assistant 用户资料中删除这个令牌。
