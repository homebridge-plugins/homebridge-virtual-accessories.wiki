## ⚠️ In progress

<details>
  <summary>
    
  ## 📝 Table Of Contents

  </summary>

  - [Updating the virtual Humidifier/Dehumidifier relative humidity sensor](#updating-the-virtual-humidifierdehumidifier-relative-humidity-sensor)
  - [Step 1: Enable the webhook service](#step-1-enable-the-webhook-service)
  - [Step 2: Create a virtual accessory](#step-2-create-a-virtual-accessory)
  - [Step 3:](#step-3)
  - [Step 4:](#step-4)
</details>

## <!-- Thin separator line -->

### Updating the virtual Humidifier/Dehumidifier relative humidity sensor

The Humidifier/Dehumidifier accessory exposes a humidity sensor. The virtual Humidifier/Dehumidifier accessory, though, does not have a humidity sensor. However, the logic is there to trigger the accessory state based on the humidity level, based on the defined threshold values and capabilities supported. So if the humidity rises above the dehumidifying threshold value, the virtual Humidifier/Dehumidifier accessory will switch state to `dehumidifying`. If the humidity drops below the humidifying threshold value, the virtual Humidifier/Dehumidifier accessory will switch state to `humidifying`.

So what does all this mean? If you have a separate humidity sensor or have a HomePod mini (which has a humidity sensor on-board), you can link the real sensor to the virtual Humidifier/Dehumidifier accessory sensor. The virtual device switching state can be used to trigger a HomeKit automation to control another device.

A recent example is the user that requested the virtual Humidifier/Dehumidifier accessory to control a SwitchBot device that turned on and off a dumb dehumidifier device. While this wiki document was written with that particular case in mind, you can adapt this to similar cases.

### Step 1: Enable the webhook service

In the plugin configuration, expand the `Sensor Webhooks` section and select `Enabled`. You can enter a custom port on leave the field empty and let the plugin use the default port `60221`. Please ensure that no other process is using the chosen port.

<img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/wiki/enable-sensor-webhooks.png" width="700" /><p>

### Step 2: Create a virtual accessory

In the plugin configuration, create a new Humidifier/Dehumidifier accessory. The `Humidifier Threshold` and `Dehumidifier Threshold` values will control when the virtual accessory will switch state to `humidifying` and `dehumidifying`.

<img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/wiki/humidifier-dehumidifier-config.png" width="700" /><p>

Once the virtual device is created, it will be automatically registered with the `Webhook Service`. This will enable you to update the virtual humidity sensor via a web call.

### Step 3:

### Step 4:
