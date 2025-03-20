<details>
  <summary>
    
  ## Table Of Contents

  </summary>

  - [Why is this breaking update happening?](#why-is-this-breaking-update-happening)
  - [Which accessories will be affected?](#which-accessories-will-be-affected)
  - [Configuration changes required for Virtual Accessories for Homebridge v3.0.0](#configuration-changes-required-for-virtual-accessories-for-homebridge-v300)
    - [Updating Doorbell accessories](#updating-doorbell-accessories)
    - [Updating Garage Door accessories](#updating-garage-door-accessories)
    - [Updating Lock accessories](#updating-lock-accessories)
    - [Updating Valve accessories](#updating-valve-accessories)
    - [Updating Window Covering accessories](#updating-window-covering-accessories)
    - [Updating Switch accessories](#updating-switch-accessories)
    - [Updating Sensor accessories](#updating-sensor-accessories)
</details>

## <!-- Thin separator line -->

### Why is this breaking update happening?

The current timer duration input is unwieldy. When entering the timer duration value, the user can select unit types of `days`, `hours`, `minutes`, or `seconds`. As long as the timer duration is a simple value like 2 days, 14 hours, 30 minutes, or similar, it works well. If the timer duration is more complex, like 2 days and 14 hours and 30 minutes, then this value must be expressed as minutes, or as 30 + (14 * 60) + (2 * 24 * 60) = 3750 minutes, and hope that the calculations are correct. Figuring out that 3750 minutes is 2 days and 14 hours and 30 minutes is simply unusable.

The goal then is to create a more usable UI for entering complex timer durations and more immediate to read the duration values.

### Which accessories will be affected?

The only affected accessory is Switch with a reset timer, both set and random durations.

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
