# Virtual Accessories For Homebridge v2.0.0 will be a breaking update

I initially wrote Virtual Accessories For Homebridge to:
1. better manage my virtual accessories
2. reduce the number of plugins used
3. replace unmaintained or abandoned plugins with a Homebridge 2.0 ready plugin.

This plugin started out with 4 virtual accessories, which I had a need for. Seeing I had gone through the trouble of writing it, I figured that I might as well share it. Maybe someone might find it useful. Apparently people have found it useful and they asked for additional accessories and now the number of supported virtual accessories stands at 10. And more features have been requested for existing accessories. I honestly didn't expect it to get this far, just maybe add 1 or 2 additional virtual accessories and maybe some additional switch types and sensor trigger types.

### Why is this breaking update happening?

However, as it has gotten bigger, it is starting to become a little bit unwieldy. So, to make it easier to support additional functionality, I need to make some changes to the configuration layout and this will be breaking changes. Anyone using this plugin will need to make manual edits or reconfigure all of their accessories from scratch. I will add below the changes once work on v2.0 gets underway.

> [!CAUTION]
> Instead of a single breaking update, this transition will occur one accessory at a time. This will make it easier to go through the necessary changes without making one massive update, which would increase the risk for bugs. This means updating your configuration multiple times, but in smaller steps.

### Updating Lock accessories

This configuration change is required for Virtual Accessories for Homebridge vX.X.X (version yet unreleased)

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
            "lockDefaultState": "unlocked",
            "accessoryIsStateful": false,
            "lockHardwareFinish": "tan"
        }
    ],
    "platform": "VirtualAccessoriesForHomebridge"
}
```
