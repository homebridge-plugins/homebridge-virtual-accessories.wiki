## ⚠️ In progress

<details>
  <summary>
    
  ## 📝 Table Of Contents

  </summary>

  - [Updating the virtual Humidifier/Dehumidifier relative humidity sensor](#updating-the-virtual-humidifierdehumidifier-relative-humidity-sensor)
  - [Step 1: Enable the webhook service](#step-1-enable-the-webhook-service)
  - [Step 2:](#step-2)
  - [Step 3:](#step-3)
  - [Step 4:](#step-4)
</details>

## <!-- Thin separator line -->

### Updating the virtual Humidifier/Dehumidifier relative humidity sensor

The Humidifier/Dehumidifier accessory exposes a humidity sensor. The virtual Humidifier/Dehumidifier accessory, though, does not have a humidity sensor. However, the logic is there to trigger the accessory state based on the humidity level, based on the defined threshold values and capabilities supported. So if the humidity rises above the dehumidifying threshold value, the virtual Humidifier/Dehumidifier accessory will switch state to dehumidifying. If the humidity drops below the humidifying threshold value, the virtual Humidifier/Dehumidifier accessory will switch state to humidifying.

So what does all this mean? If you have a separate humidity sensor or have a HomePod mini (which has a humidity sensor on-board), you can link the real sensor to the virtual Humidifier/Dehumidifier accessory sensor. The virtual device switching state can be used to trigger a HomeKit automation to control another device.

A recent example is the user that requested the virtual Humidifier/Dehumidifier accessory to control a SwitchBot device that turned on and off a dumb dehumidifier device. While this wiki document is geared towards this particular case, you can adapt this to similar cases.

### Step 1: Enable the webhook service

In the plugin configuration, expand the `Sensor Webhooks` section and select enabled. You can enter a custom port on leave the field empty and let the plugin use the default port of 60221. Please ensure that no other process is using the chosen port.

<img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/wiki/enable-sensor-webhooks.png" height="480" /><p>

### Step 2:

### Step 3:

### Step 4:
