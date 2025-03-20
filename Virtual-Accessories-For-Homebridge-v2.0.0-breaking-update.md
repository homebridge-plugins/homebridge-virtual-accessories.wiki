<details>
  <summary>
    
  ## 📝 Table Of Contents

  </summary>

  - [Why is this breaking update happening?](#why-is-this-breaking-update-happening)
  - [Which accessories will be affected?](#which-accessories-will-be-affected)
  - [Configuration changes required for Virtual Accessories for Homebridge v2.0.0](#configuration-changes-required-for-virtual-accessories-for-homebridge-v200)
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

I initially wrote Virtual Accessories For Homebridge to:
1. better manage my virtual accessories
2. reduce the number of plugins used
3. replace unmaintained or abandoned plugins with a supported and Homebridge 2.0 ready plugin

This plugin started out with 4 virtual accessories, which I had a need for. Seeing I had gone through the trouble of writing it, I figured that I might as well share it. Maybe someone might find it useful. Apparently people have found it useful and they asked for additional accessories and now the number of supported virtual accessories stands at 10. And more features have been requested for existing accessories. I honestly didn't expect it to get this far, just maybe add 1 or 2 additional virtual accessories and maybe some additional switch types and sensor trigger types.

As Virtual Accessories For Homebridge has started supporting more accessories, it is starting to become harder to add new functionality. So, to simplify the process, I need to make some changes to the configuration layout and this will be a breaking change. Anyone using this plugin will need to make manual edits or reconfigure all of their accessories from scratch. I will add details below as the changes are introduced.

### Which accessories will be affected?

The affected accessories are: Doorbell, Garage Door, Lock, Sensor, Switch, Valve, and Window Covering. The newer accessories are already using the new configuration format.

> [!Caution]
> Before updating to Virtual Accessories For Homebridge v2.0.0, make sure to toggle the Keep Accessories Of Uninstalled Plugins option to on. This setting is in the Settings screen, Startup & Environment section:
> 
> <img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/keepaccessories.png" height="240" />

## Configuration changes required for Virtual Accessories for Homebridge v2.0.0

> [!Caution]
The recommended way to update to Virtual Accessories for Homebridge v2.0.0 is to manually edit your configuration, click the "Save" button, **do not click the "Restart" button**, install plugin v2.0.0, and then restart Homebridge.

### Updating Doorbell accessories

#### Old configuration

```json
{
    "name": "Virtual Accessories Platform",
    "devices": [
        {
            "accessoryID": "1234567",
            "accessoryName": "My Doorbell",
            "accessoryType": "doorbell",
            "doorbellVolume": 100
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
            "accessoryName": "My Doorbell",
            "accessoryType": "doorbell",
            "doorbell": {
                "volume": 100
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```

#

### Updating Garage Door accessories

#### Old configuration

```json
{
    "name": "Virtual Accessories Platform",
    "devices": [
        {
            "accessoryID": "1234567",
            "accessoryName": "My Garage Door",
            "accessoryType": "garagedoor",
            "garageDoorDefaultState": "closed",
            "accessoryIsStateful": false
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
            "accessoryName": "My Garage Door",
            "accessoryType": "garagedoor",
            "accessoryIsStateful": false,
            "garageDoor": {
                "defaultState": "closed"
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```

#

### Updating Lock accessories

#### Old configuration

```json
{
    "name": "Virtual Accessories Platform",
    "devices": [
        {
            "accessoryID": "1234567",
            "accessoryName": "My Lock",
            "accessoryType": "lock",
            "lockDefaultState": "unlocked",
            "accessoryIsStateful": false,
            "lockHardwareFinish": "tan"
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
            "accessoryName": "My Lock",
            "accessoryType": "lock",
            "lock": {
                "defaultState": "locked",
                "hardwareFinish": "silver",
                "hasAudioFeedback": false,
                "autoSecurityTimeout": 5
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```

#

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
            "valveType": "waterfaucet",
            "valveDuration": 0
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
                "duration": 0
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```

#

### Updating Window Covering accessories

#### Old configuration

```json
{
    "name": "Virtual Accessories Platform",
    "devices": [
        {
            "accessoryID": "1234567",
            "accessoryName": "My Blinds",
            "accessoryType": "windowcovering",
            "windowCoveringDefaultState": "closed",
            "transitionDuration": 3,
            "accessoryIsStateful": false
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
            "accessoryName": "My Blinds",
            "accessoryType": "windowcovering",
            "accessoryIsStateful": false,
            "windowCovering": {
                "defaultState": "closed",
                "transitionDuration": 3
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```

#

### Updating Switch accessories

> [!Note]
> Example shown has both a reset timer and a companion sensor. Update your configuration as appropriate.

#### Old configuration

```json
{
    "name": "Virtual Accessories Platform",
    "devices": [
        {
            "accessoryID": "1234567",
            "accessoryName": "My Switch",
            "accessoryType": "switch",
            "switchDefaultState": "off",
            "accessoryIsStateful": false,
            "accessoryHasResetTimer": true,
            "accessoryHasCompanionSensor": true,
            "resetTimer": {
                "duration": 10,
                "units": "seconds",
                "isResettable": true
            },
            "companionSensor": {
                "name": "My Companion Sensor",
                "type": "contact"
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
                "hasResetTimer": true,
                "hasCompanionSensor": true
            },
            "resetTimer": {
                "duration": 10,
                "units": "seconds",
                "isResettable": true
            },
            "companionSensor": {
                "name": "My Companion Sensor",
                "type": "contact"
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```

#

### Updating Sensor accessories

> [!Note]
> Example shown has type "contact" and a ping trigger. Update your configuration as appropriate.

#### Old configuration

```json
{
    "name": "Virtual Accessories Platform",
    "devices": [
        {
            "accessoryID": "1234567",
            "accessoryName": "My Ping Sensor",
            "accessoryType": "sensor",
            "sensorType": "contact",
            "sensorTrigger": "ping",
            "pingTrigger": {
                "host": "192.168.0.200",
                "failureRetryCount": 3,
                "isDisabled": false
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
            "accessoryName": "My Ping Sensor",
            "accessoryType": "sensor",
            "sensor": {
                "type": "contact",
                "trigger": "ping"
            },
            "pingTrigger": {
                "host": "192.168.0.200",
                "failureRetryCount": 3,
                "isDisabled": false
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```
