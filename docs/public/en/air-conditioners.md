---
title: Air conditioners
description: Set the temperature, mode, fan speed, airflow, Eco Mode and Sleep of an air conditioner.
group: Use NeoHM
order: 6
---

Click the arrow on an air conditioner's tile to open its remote. The current room temperature is below its name, and the target temperature is large in the middle.

Heaters and thermostats that Home Assistant treats as climate devices use the same page.

## Switch it on or off

Click the power button at the top right, the drawing of the unit, or its tile among your rooms.

Turning it on starts **Cool**. A unit that can't cool starts in its first mode instead.

## Set the temperature

Drag the slider, or click the minus and plus buttons. The limits and the size of a step come from your unit.

## Change mode, fan speed and airflow

Click a control and choose from its menu:

| Control | Choices, as far as your unit has them |
| --- | --- |
| **Mode** | **Cool**, **Heat**, **Heat/Cool**, **Auto**, **Dry**, **Fan** |
| **Fan speed** | **Auto**, **Low**, **Medium**, **High**, **Quiet**, **Turbo** and others |
| **Airflow** | **Fixed**, **Swing**, **Vertical**, **Horizontal**, **Both** |

Choosing a mode while the unit is off turns it on in that mode.

## Use Eco Mode or Sleep

Click **Eco Mode** below the temperature, or **Sleep** among the controls. Click it again to turn it off. Only one of them can be on at a time.

## When a control is dimmed

- **One control**: your unit doesn't offer it to Home Assistant.
- **Every control**: Home Assistant can't reach the unit, and **Unavailable** shows below its name.
- **The temperature shows `--`**: the unit has no single target now, for example because it keeps between two temperatures. NeoHM can't set such a range.
