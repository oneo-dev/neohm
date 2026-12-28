---
title: Install NeoHM
description: Download and install NeoHM on macOS, Windows or Linux.
group: Get started
order: 2
---

Download NeoHM from [GitHub Releases](https://github.com/oneo-dev/neohm/releases/latest), then follow the steps for your system.

| System | Works on | Download |
| --- | --- | --- |
| macOS | macOS 13 or later, Apple silicon and Intel | `.dmg` |
| Windows | x64 and ARM64 | Setup `.exe` |
| Linux | x64 and ARM64 | `install.sh` or `.deb` |

## macOS

1. Open the `.dmg` and drag NeoHM to the Applications folder.
2. NeoHM is not notarized by Apple, so macOS blocks its first launch. Allow it once in Terminal:

   ```sh
   xattr -dr com.apple.quarantine /Applications/NeoHM.app
   ```

3. Open NeoHM from Applications. Its icon appears in the menu bar, not in the Dock.

Keep NeoHM in the Applications folder, so that it can [update itself](updates.md).

## Windows

1. Run the setup `.exe` for your processor: x64, also called `amd64`, or ARM64.
2. The installer is not signed, so SmartScreen may warn you. Click **More info**, then **Run anyway**.
3. Open NeoHM from the Start menu. Its icon appears in the taskbar's tray, sometimes among the hidden icons.

## Linux

Run this in a terminal as your normal user, not as root:

```sh
curl -fsSL https://github.com/oneo-dev/neohm/releases/latest/download/install.sh | sh
```

Then open NeoHM from the applications menu. If the script reports that something is missing, run the command it prints.

The tray icon has two needs of its own:

- **The AppIndicator library**: `libayatana-appindicator3`, which some distributions don't install by default.
- **On GNOME**: the AppIndicator extension, as GNOME shows no tray icons without it.

:::note[The .deb package]
Releases also has `.deb` packages, which install NeoHM for every user of the computer. NeoHM doesn't update itself when installed this way, so use `install.sh` if you want updates from the app.
:::

## Next step

[Connect NeoHM to Home Assistant](connect.md).
