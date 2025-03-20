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

The current timer duration input is problematic. When entering the timer duration value, the user can select unit types of `days`, `hours`, `minutes`, or `seconds`. As long as the timer duration is a simple value like 2 days, 14 hours, 30 minutes, or similar, it works well. If the timer duration is a more complex duration, like 2 days and 14 hours and 30 minutes, then this value must be expressed as minutes, or 30 + (14 * 60) + (2 * 24 * 60) = 3750 minutes. Fingers crossed, my calculations are correct, but if you are reaching for a calculator right now to check my math, you just made my point. To make matters worse, the difficulty in converting 3750 minutes to 2 days and 14 hours and 30 minutes makes this approach simply unusable.

The goal then is to create a more usable UI for entering complex timer durations and be able to more easily understand the duration values.

The aim is to replace the current input UI fields of `duration value` and `duration units` ...

<img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/wiki/timer-duration-old.png" height="340" />

.. with a more fine grained input system, where you can specify values for `days`, `hours`, `minutes`, and `seconds`.

<img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/wiki/timer-duration-new.png" height="480" />

All fields will be required and, while it might be a bit annoying to have to enter 1 day, 0 hours, 0 minutes, 0 seconds, I think the one-time effort is worth the added ease of readability.
The fields will be constrained to these value ranges:

- days: 0 to 7
- hours: 0 to 23 (24 hours = 1 day)
- minutes: 0 to 59 (60 minutes = 1 hour)
- seconds: 0 to 59 (60 seconds = 1 minute)

The constraint on the value range for `days` is purely arbitrary, but extending it in the future would be a simple, non-breaking change.

Although I am wondering if selecting 300 days and 30 seconds makes any sense, does it really matter if someone wants to a timer with a duration of 300 days and 30 seconds? 🤷‍♂️

### Which accessories will be affected?

The only affected accessory (at the moment) is `Switch with a reset timer`, for both set duration (`timer duration` field) and random duration (`min timer duration` and `max timer duration` fields).

While there are other accessories that use reset timers, such as Valve and Lock, the value ranges and units for the timeouts are set by HomeKit.

> [!Caution]
> Before updating to Virtual Accessories For Homebridge v3.0.0, make sure to toggle the Keep Accessories Of Uninstalled Plugins option to on. This setting is in the Settings screen, Startup & Environment section:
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
                    "seconds": 0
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
                "durationRandomMin": 3750,
                "durationRandomMax": 3800,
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
                "durationIsRandom": true,
                "durationRandomMin": {
                    "days": 2,
                    "hours": 14,
                    "minutes": 30,
                    "seconds": 0
                },
                "durationRandomMax": {
                    "days": 2,
                    "hours": 15,
                    "minutes": 20,
                    "seconds": 0
                },
                "isResettable": true
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```
