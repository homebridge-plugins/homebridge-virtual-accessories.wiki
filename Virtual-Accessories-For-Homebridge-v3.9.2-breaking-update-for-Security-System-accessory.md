<details>
  <summary>
    
  ## 📝 Table Of Contents

  </summary>

  - [Why is this breaking update happening?](#why-is-this-breaking-update-happening)
  - [Which accessories will be affected?](#which-accessories-will-be-affected)
  - [Configuration changes required for Virtual Accessories for Homebridge v3.9.2](#configuration-changes-required-for-virtual-accessories-for-homebridge-v392)
    - [Updating Security System accessories](#updating-security-system-accessories)
</details>

## <!-- Thin separator line -->

### Why is this breaking update happening?

The Security System accessory is making the "Away" and "Home" armed states available by default and "Night" is an optional armed state. Although HomeKit does not specify that the "Away" and "Home" armed states are required, the Home app expects them to be available armed states. If they are not available, the Security System accessory in the Home app will show "No Response" when arming.

### Which accessories will be affected?

The only affected accessory is `Security System`.

> [!Caution]
> Before updating to Virtual Accessories For Homebridge v3.9.2, make sure to toggle the Keep Accessories Of Uninstalled Plugins option to on. This setting is in the Settings screen, Startup & Environment section:
> 
> <img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/keepaccessories.png" height="240" />

## Configuration changes required for Virtual Accessories for Homebridge v3.9.2

> [!Caution]
The recommended way to update to Virtual Accessories for Homebridge v3.9.2 is to manually edit your configuration, click the "Save" button, **do not click the "Restart" button**, install plugin v3.9.2, and then restart Homebridge.

### Updating Security System accessories

#### Old configuration

```json
{
    "name": "Virtual Accessories Platform",
    "devices": [
        {
            "accessoryID": "1234567",
            "accessoryName": "My Security System",
            "accessoryType": "securitysystem",
            "securitySystem": {
                "armedModes": [
                    "Away",
                    "Home",
                    "Night",
                ],
                "defaultState": "disarmed"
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
            "accessoryName": "My Security System",
            "accessoryType": "securitysystem",
            "securitySystem": {
                "hasNightMode": true,
                "defaultState": "disarmed"
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```
