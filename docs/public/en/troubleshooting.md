---
title: Troubleshooting
description: Fix a missing icon, a failed connection, missing devices and other problems.
group: Help
order: 9
---

Find what you see below. If nothing helps, [report the problem](#report-a-problem).

## macOS won't open NeoHM

NeoHM is not notarized by Apple. Allow it once with the [command for macOS](install.md#macos).

## The NeoHM icon is missing

- **macOS**: a full menu bar hides icons. Quit other menu bar apps, or hold ⌘ and drag their icons away. On macOS 26 or later, also check **System Settings → Menu Bar**, where NeoHM must be allowed.
- **Windows**: click the arrow in the taskbar to see hidden icons, and drag NeoHM out to keep it in view.
- **Linux**: check the [needs of the tray icon](install.md#linux).

On Windows and Linux, opening NeoHM again also shows its panel.

If NeoHM can't create its icon, it opens in a normal window instead. It works the same there, but closing the window quits NeoHM.

## Home Assistant could not be reached

The end of the message says what went wrong. Check these in order:

1. Open the same address in the browser of this computer. If it doesn't open there, NeoHM can't reach it either.
2. Make sure the address has the right port, usually `:8123`, and starts with `https://` if yours needs it.
3. If the address ends in `.local`, try the IP address of Home Assistant instead.
4. On macOS 15 or later, open **System Settings → Privacy & Security → Local Network** and turn on NeoHM.
5. If the message mentions a certificate, your computer doesn't trust the one Home Assistant uses. Use an address with a trusted certificate.

## Home Assistant rejected the access token

The token is incomplete or was deleted. [Create a new one](connect.md#create-an-access-token), paste it into **Access token** and click **Connect**.

## Rooms and sensors are missing

If all devices are in one list without room names, and no sensors show, NeoHM couldn't read your areas. It reads them over a WebSocket connection.

If you use a reverse proxy, let WebSocket connections through to `/api/websocket`. Then click **Connect** in **Settings**.

If only one device is in the wrong place, [change its room](rooms-and-tiles.md#change-a-devices-room).

## A device is missing

- **It is hidden**: in Home Assistant, open the settings of its entity and turn on **Visible**.
- **It is part of another device**: a device shows only its main controls. A light with an extra switch shows the light.
- **It isn't a device NeoHM shows**: scenes, scripts, automations, and helpers such as toggles and numbers don't appear. Nor does a sensor that belongs to no device.
- **It only reports a battery level or similar**: NeoHM shows readings such as temperature, humidity, air quality, motion, doors and power.

**No devices** means Home Assistant has nothing for NeoHM to show. Check that your account may see your devices.

## A device or button is dimmed

- **The whole tile**: Home Assistant can't reach the device. Check its power and its integration in Home Assistant.
- **A button of a lock or an alarm**: it [needs a code](devices.md#locks-and-alarms-with-a-code).
- **A control of an air conditioner**: see [When a control is dimmed](air-conditioners.md#when-a-control-is-dimmed).

## Preferences could not be read or saved

- **Could not be read**: the settings file is damaged. Enter your address and token again and click **Connect** to write a new one. You need to arrange your rooms again.
- **Could not be saved**: check that your disk has space, and that you may write to the `.neohm` folder in your home folder.

## Reset NeoHM

1. Quit NeoHM.
2. Delete the `.neohm` folder in your home folder. Its name starts with a dot, so your file manager may hide it.
3. Open NeoHM and [connect it again](connect.md).

This removes your address, token, language, pinned tiles and the order of your rooms. Nothing changes in Home Assistant.

## Report a problem

[Open an issue on GitHub](https://github.com/oneo-dev/neohm/issues). For a device, include:

- its kind, brand and model, and the Home Assistant integration it uses;
- its state and attributes, from the **States** page of Home Assistant's **Tools**, called **Developer tools** in older versions;
- what you did, what you expected and what NeoHM showed, with a screenshot.

:::caution[Before you post]
Remove anything private from what you copy, and never share your access token.
:::
