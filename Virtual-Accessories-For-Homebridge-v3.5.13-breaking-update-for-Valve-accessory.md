<details>
  <summary>
    
  ## 📝 Table Of Contents

  </summary>

  - [Why is this breaking update happening?](#why-is-this-breaking-update-happening)
  - [Which accessories will be affected?](#which-accessories-will-be-affected)
  - [Configuration changes required for Virtual Accessories for Homebridge v3.5.13](#configuration-changes-required-for-virtual-accessories-for-homebridge-v3513)
    - [Updating Valve accessories](#updating-valve-accessories)
</details>

## <!-- Thin separator line -->

### Why is this breaking update happening?

The current Valve runtime input is not user friendly. When entering the Valve runtime value, the user can can only enter values in units of `seconds`. The maximum value allowed by HomeKit is 1 hour, which is 3600 seconds. This is not a problem until you want to enter 30 minutes and 45 seconds, or (30 * 60) + 45 = 1845 seconds. Fingers crossed, my calculations are correct, but if you are reaching for a calculator right now to check my math, you just made my point. To make matters worse, the difficulty in converting 1845 seconds to 30 minutes and 45 seconds makes this approach borderline unusable.

The goal then is to create a more usable UI for entering complex Valve runtime valves and be able to more easily understand the runtime values.

The aim is to replace the current input UI field `runtime` ...

<img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/wiki/valve-timer-duration-old.png" height="340" />

... with a more fine grained input system, where you can specify values for `minutes`, and `seconds`.

<img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/wiki/valve-timer-duration-new.png" height="500" />

All fields will be required and, while it might be a bit annoying to have to enter 30 minutes, 0 seconds, I think the one-time effort is worth the added ease of readability.
The fields will be constrained to these value ranges:

- minutes: 0 to 60
- seconds: 0 to 59 (60 seconds = 1 minute)

### Which accessories will be affected?

The only affected accessory is `Valve`.

> [!Caution]
> Before updating to Virtual Accessories For Homebridge v3.5.13, make sure to toggle the Keep Accessories Of Uninstalled Plugins option to on. This setting is in the Settings screen, Startup & Environment section:
> 
> <img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/keepaccessories.png" height="240" />

## Configuration changes required for Virtual Accessories for Homebridge v3.5.13

> [!Caution]
The recommended way to update to Virtual Accessories for Homebridge v3.5.13 is to manually edit your configuration, click the "Save" button, **do not click the "Restart" button**, install plugin v3.5.13, and then restart Homebridge.

### Updating Valve accessories

#### Old configuration

```json
{
    "name": "Virtual Accessories Platform",
    "devices": [
        {
            "accessoryID": "1234567",
            "accessoryName": "My Valve",
            "accessoryType": "valve",
            "valve": {
                "type": "waterfaucet",
                "duration": 0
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
            "accessoryName": "My Valve",
            "accessoryType": "valve",
            "valve": {
                "type": "waterfaucet",
                "duration": {
                    "minutes": 60,
                    "seconds": 0
                }
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```
