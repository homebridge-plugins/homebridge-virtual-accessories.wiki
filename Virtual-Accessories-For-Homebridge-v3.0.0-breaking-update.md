<details>
  <summary>
    
  ## 📝 Table Of Contents

  </summary>

  - [Why is this breaking update happening?](#why-is-this-breaking-update-happening)
  - [Which accessories will be affected?](#which-accessories-will-be-affected)
  - [Configuration changes required for Virtual Accessories for Homebridge v3.0.0](#configuration-changes-required-for-virtual-accessories-for-homebridge-v300)
    - [Updating Switch accessories with reset timer](#updating-switch-accessories-with-reset-timer)
    - [Updating Switch accessories with random reset timer](#updating-switch-accessories-with-random-reset-timer)
</details>

## <!-- Thin separator line -->

### Why is this breaking update happening?

The current timer duration input is problematic. When entering the timer duration value, the user can select unit types of `days`, `hours`, `minutes`, or `seconds`. As long as the timer duration is a simple value like 2 days, 14 hours, 30 minutes, or similar, it works well. If the timer duration is a more complex duration, like 2 days and 14 hours and 30 minutes, then this value must be expressed as minutes, or 30 + (14 * 60) + (2 * 24 * 60) = 3750 minutes. Fingers crossed, my calculations are correct, but if you're reaching for a calculator right now to check my math, you just made my point. To make matters worse, the difficulty in converting 3750 minutes to 2 days and 14 hours and 30 minutes makes this approach simply unusable.

The goal then is to create a more usable UI for entering complex timer durations and be able to more easily understand the duration values.

### Which accessories will be affected?

The only affected accessory is `Switch with a reset timer`, for both set duration and random duration.

> [!Caution]
> Before updating to Virtual Accessories For Homebridge v2.0.0, make sure to toggle the Keep Accessories Of Uninstalled Plugins option to on. This setting is in the Settings screen, Startup & Environment section:
> 
> <img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/keepaccessories.png" height="240" />

## Configuration changes required for Virtual Accessories for Homebridge v3.0.0

> [!Caution]
The recommended way to update to Virtual Accessories for Homebridge v3.0.0 is to manually edit your configuration, click the "Save" button, **do not click the "Restart" button**, install plugin v3.0.0, and then restart Homebridge.

### Updating Switch accessories with reset timer

#### Old configuration

```json
{
    "name": "Virtual Accessories Platform",
    "devices": [
        {
            "accessoryID": "1234567",
            "accessoryName": "My Switch",
            "accessoryType": "switch",
            "accessoryIsStateful": false,
            "switch": {
                "defaultState": "off",
                "hasResetTimer": true
            },
            "resetTimer": {
                "duration": 3750,
                "units": "minutes",
                "isResettable": true
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```

#### New configuration

```json
{
    "name": "Virtual Accessories Platform",
    "devices": [
        {
            "accessoryID": "1234567",
            "accessoryName": "My Switch",
            "accessoryType": "switch",
            "accessoryIsStateful": false,
            "switch": {
                "defaultState": "off",
                "hasResetTimer": true
            },
            "resetTimer": {
                "duration": {
                    "days": 2,
                    "hours": 14,
                    "minutes": 30,
                    "seconds": 0,
                },
                "isResettable": true
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```

#

### Updating Switch accessories with random reset timer

#### Old configuration

```json
{
    "name": "Virtual Accessories Platform",
    "devices": [
        {
            "accessoryID": "1234567",
            "accessoryName": "My Switch",
            "accessoryType": "switch",
            "accessoryIsStateful": false,
            "switch": {
                "defaultState": "off",
                "hasResetTimer": true
            },
            "resetTimer": {
                "durationIsRandom": true,
                "durationRandomMin": 5,
                "durationRandomMax": 20,
                "units": "seconds",
                "isResettable": true
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```

#### New configuration

```json
{
    "name": "Virtual Accessories Platform",
    "devices": [
        {
            "accessoryID": "1234567",
            "accessoryName": "My Switch",
            "accessoryType": "switch",
            "accessoryIsStateful": false,
            "switch": {
                "defaultState": "off",
                "hasResetTimer": true
            },
            "resetTimer": {
                "durationIsRandom": true,
                "durationRandomMin": {
                    "days": 2,
                    "hours": 14,
                    "minutes": 30,
                    "seconds": 0,
                },
                "durationRandomMax": {
                    "days": 3,
                    "hours": 30,
                    "minutes": 0,
                    "seconds": 0,
                },
                "isResettable": true
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```
