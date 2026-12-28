---
title: 安裝 NeoHM
description: 在 macOS、Windows 或 Linux 上下載並安裝 NeoHM。
group: 開始使用
order: 2
---

從 [GitHub Releases](https://github.com/oneo-dev/neohm/releases/latest) 下載 NeoHM，然後依你的系統操作。

| 系統 | 適用於 | 下載 |
| --- | --- | --- |
| macOS | macOS 13 或以上版本，Apple 晶片和 Intel | `.dmg` |
| Windows | x64 和 ARM64 | 安裝程式 `.exe` |
| Linux | x64 和 ARM64 | `install.sh` 或 `.deb` |

## macOS

1. 打開 `.dmg`，把 NeoHM 拖到「應用程式」檔案夾。
2. NeoHM 未經 Apple 公證，macOS 會阻擋它第一次啟動。請在終端機中允許一次：

   ```sh
   xattr -dr com.apple.quarantine /Applications/NeoHM.app
   ```

3. 從「應用程式」中打開 NeoHM。它的圖示會出現在選單列，不在 Dock 中。

請把 NeoHM 留在「應用程式」檔案夾，這樣它才能[自行更新](updates.md)。

## Windows

1. 執行符合處理器的安裝程式 `.exe`：x64（也稱為 `amd64`）或 ARM64。
2. 安裝程式沒有簽章，SmartScreen 可能會跳出警告。點一下**其他資訊**，再點一下**仍要執行**。
3. 從「開始」功能表打開 NeoHM。它的圖示會出現在工作列的系統匣中，有時在隱藏的圖示裡。

## Linux

用一般使用者（不要用 root）在終端機中執行：

```sh
curl -fsSL https://github.com/oneo-dev/neohm/releases/latest/download/install.sh | sh
```

然後從應用程式選單打開 NeoHM。如果指令碼提示缺少元件，請執行它提供的指令。

系統匣圖示另有兩個條件：

- **AppIndicator 函式庫**：`libayatana-appindicator3`，有些發行版預設沒有安裝。
- **使用 GNOME 時**：需要 AppIndicator 擴充功能，沒有它 GNOME 不會顯示系統匣圖示。

:::note[關於 .deb 套件]
Releases 中也有 `.deb` 套件，會為電腦上的所有使用者安裝 NeoHM。這樣安裝的 NeoHM 不會自行更新，想在應用程式中更新請使用 `install.sh`。
:::

## 下一步

[把 NeoHM 連線到 Home Assistant](connect.md)。
