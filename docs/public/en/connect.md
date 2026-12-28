---
title: Connect to Home Assistant
description: Create an access token in Home Assistant and connect NeoHM with it.
group: Get started
order: 3
---

NeoHM needs two things: the address of your Home Assistant, and an access token that lets it in.

## Create an access token

1. Open Home Assistant in your browser and click your name at the bottom of the sidebar to open your profile.
2. Open the **Security** tab and find **Long-lived access tokens**.
3. Click **Create token** and give it a name, such as `NeoHM`.
4. Copy the token. Home Assistant shows it only once.

## Connect NeoHM

1. Start NeoHM. Until it is connected, it opens on **Settings**.
2. Under **Home Assistant**, enter the **Address** you use in your browser, including the port:

   ```text
   http://homeassistant.local:8123
   ```

3. Paste the token into **Access token**.
4. Click **Connect**. NeoHM tells you how many devices it found, such as **Connected, 12 devices**.
5. Close Settings with the button at its top right to see your devices.

If macOS asks whether NeoHM may find devices on your local network, allow it.

If you see an error instead, look it up in [Troubleshooting](troubleshooting.md).

## Choose the right address

| Where you use NeoHM | Address, for example |
| --- | --- |
| At home | `http://homeassistant.local:8123` |
| At home, when the name doesn't work | `http://192.168.1.20:8123` |
| Away from home | `https://home.example.com` |

- Without `http://` or `https://`, NeoHM uses `http://`.
- Leave out the path of a dashboard, such as `/lovelace`.
- NeoHM keeps one address. If your computer travels, enter one that works everywhere.

## Switch to another Home Assistant

Enter the other address and token in **Settings**, then click **Connect** again.

## Keep your token safe

A token can do whatever your Home Assistant account can.

- NeoHM saves it on your computer in the `.neohm` folder of your home folder, as plain text that only your user account can read.
- NeoHM sends it only to the address you entered.
- To cut NeoHM off, delete the token in your Home Assistant profile.
