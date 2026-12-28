---
title: Rooms, tiles and favorites
description: Open the panel, switch devices from their tiles, pin favorites and put your rooms in order.
group: Use NeoHM
order: 4
---

The panel shows your devices as tiles, grouped by room. A lit tile is on, open or at work, and the line below its name says more, such as **On · 60%**.

## Open the panel

| System | Open the panel |
| --- | --- |
| macOS | Click the NeoHM icon in the menu bar |
| Windows | Click the NeoHM icon in the tray |
| Linux | Choose **Open panel** from the tray icon's menu |

Click anywhere outside the panel to close it. The next time, it opens at the top of your rooms again.

While the panel is open, NeoHM reads your devices every 3 seconds. While it is closed, it reads nothing.

## Switch a device

- **Click a tile** to turn its device on or off, or to open or close a cover.
- **Click the arrow on a tile** to open the device's page, with [all its controls](devices.md).
- A tile without an arrow, such as a lock or a sensor, opens its page when you click it.

## Pin favorites

Right-click a tile and choose **Pin to Top**. It moves to the **Pinned** group, which always comes first.

To return it to its room, right-click it and choose **Unpin**.

## Put rooms and tiles in order

- **Move a room**: drag its name up or down.
- **Move a tile**: drag it to another place in the same room, or within **Pinned**.
- **Fold a room**: click its name. The number beside it says how many tiles it holds. Click again to unfold it.

Press Esc while dragging to put everything back. NeoHM remembers your order, and nothing changes in Home Assistant.

## Change a device's room

Rooms are the areas of Home Assistant, so change a device's area there. Devices without an area are under **Other**.

A change of area can take up to five minutes to show. To see it at once, open **Settings** and click **Connect**.

## Which devices appear

NeoHM shows the devices you control or read, not every entity of Home Assistant:

- A device shows its main controls. An air conditioner that also has a switch for its display gets one tile, not two.
- A device that only measures gets one tile, with its other readings on its page.
- Entities you hid in Home Assistant stay hidden, as do those that only configure or diagnose a device.

If one you expect isn't there, see [A device is missing](troubleshooting.md#a-device-is-missing).
