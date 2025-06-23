<details>
  <summary>
    
  ## 📝 Table Of Contents

  </summary>

  - [Why is this breaking update happening?](#why-is-this-breaking-update-happening)
  - [Which accessories will be affected?](#which-accessories-will-be-affected)
  - [Configuration changes required for Virtual Accessories for Homebridge v3.5.16](#configuration-changes-required-for-virtual-accessories-for-homebridge-v3516)
    - [Updating Security System accessories](#updating-security-system-accessories)
</details>

## <!-- Thin separator line -->

### Why is this breaking update happening?

The Security System accessory is adding the new required field `Available Armed States`. HomeKit allows armed states of "Away", "Home", and "Home", however not all security systems support all modes. Now Virtual Accessories for Homebridge provides the ability to select which armed modes are available.

### Which accessories will be affected?

The only affected accessory is `Security System`.

> [!Caution]
> Before updating to Virtual Accessories For Homebridge v3.5.16, make sure to toggle the Keep Accessories Of Uninstalled Plugins option to on. This setting is in the Settings screen, Startup & Environment section:
> 
> <img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/keepaccessories.png" height="240" />

## Configuration changes required for Virtual Accessories for Homebridge v3.5.16

> [!Caution]
The recommended way to update to Virtual Accessories for Homebridge v3.5.16 is to manually edit your configuration, click the "Save" button, **do not click the "Restart" button**, install plugin v3.5.16, and then restart Homebridge.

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
                "armedModes": [
                    "Away"
                ],
                "defaultState": "disarmed"
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```

> [!Caution]
> When updating the configuration, the selected `defaultState` **must be** in the `armedModes` list, unless it is set to `disarmed`. However, due to an issue with an underlying framework, the values for `defaultState` and `armedModes` are different.<br>
For each value of `defaultState`, this is what `armedModes` must contain:<br>
`"defaultState": "armedaway"  ==> "armedModes": [ "Away" ]`<br>
`"defaultState": "armednight" ==> "armedModes": [ "Night" ]`<br>
`"defaultState": "armedstay"  ==> "armedModes": [ "Home" ]` (this is a weirdness of HomeKit, that uses "Home" to display the "armed stay" mode)<br>
`"defaultState": "disabled"   ==> "armedModes": [ <minimum of any one mode> ]`<br>

### Examples

#### Armed-Away default state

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
                    "Away",                  <== contains "Away"
                    "Night"
                ],
                "defaultState": "armedaway"
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```

#### Armed-Night default state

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
                    "Night"                  <== contains "Night"
                ],
                "defaultState": "armednight"
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```

#### Armed-Stay (Home) default state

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
                    "Night",
                    "Home"                   <== contains "Home"
                ],
                "defaultState": "armedstay"
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```

#### Disarmed default state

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
                    "Night",                 <== requires minimum of one armed mode
                    "Home"
                ],
                "defaultState": "disarmed"
            }
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```
