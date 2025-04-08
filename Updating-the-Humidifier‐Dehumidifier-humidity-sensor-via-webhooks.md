<details>
  <summary>
    
  ## 📝 Table Of Contents

  </summary>

  - [Updating the virtual Humidifier/Dehumidifier relative humidity sensor](#updating-the-virtual-humidifierdehumidifier-relative-humidity-sensor)
  - [Step 1: Enable the Webhook Service](#step-1-enable-the-webhook-service)
  - [Step 2: Create the virtual Humidifier/Dehumidifier accessory](#step-2-create-the-virtual-humidifierdehumidifier-accessory)
  - [Step 3: Create the Contact Sensor with Cron Schedule trigger](#step-3-create-the-contact-sensor-with-cron-schedule-trigger)
  - [Step 4: Create the HomeKit automation](#step-4-create-the-homekit-automation)
</details>

## <!-- Thin separator line -->

### Updating the virtual Humidifier/Dehumidifier relative humidity sensor

The Humidifier/Dehumidifier accessory exposes a readonly humidity sensor. While the virtual Humidifier/Dehumidifier accessory only has a virtual humidity sensor, not a real one, the plugin is designed to trigger the state of the virtual accessory based on the virtual humidity sensor level. The operating state will switch based on the user specified threshold values and the capabilities supported (humidifier-only, dehumidifier-only, humidifier & dehumidifier). So if the virtual humidity level rises above the dehumidifying threshold value, the virtual Humidifier/Dehumidifier accessory will switch state to `dehumidifying`. If the virtual humidity drops below the humidifying threshold value, the virtual Humidifier/Dehumidifier accessory will switch state to `humidifying`.

So why does this matter if the humidity sensor is a virtual and not real? If you have a real humidity sensor or have a HomePod mini (which has an on-board humidity sensor), you can link the real sensor to the virtual Humidifier/Dehumidifier accessory sensor. The virtual device switching state can then be used to trigger a HomeKit automation to control other devices.

This was created to improve the experience for a user that recently requested the virtual Humidifier/Dehumidifier accessory. He wanted to have a Humidifier/Dehumidifier tile in the Home app and use the virtual accessory to control the SwitchBot device that turns on and off a dumb dehumidifier. I thought it would be fun to provide this to take his experience a step further. If it's not fun, what's the point, right?

While this wiki document was written with that particular case in mind, feel free to adapt this to your particular situation or create your own automations.

### Step 1: Enable the Webhook Service

In the plugin configuration, expand the `Sensor Webhooks` section and select `Enabled`. You can enter a custom port on leave the field empty and let the plugin use the default port `60221`. Please ensure that no other process is using the chosen port.

<img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/wiki/enable-sensor-webhooks.png" width="700" /><p>

### Step 2: Create the virtual Humidifier/Dehumidifier accessory

In the plugin configuration, create a new Humidifier/Dehumidifier accessory. The `Humidifier Threshold` and `Dehumidifier Threshold` values will control when the virtual accessory will switch state to `humidifying` and `dehumidifying`.

<img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/wiki/humidifier-dehumidifier-config.png" width="700" /><p>

Once the virtual device is created, it will be automatically registered with the `Webhook Service`. This will enable you to update the virtual humidity sensor via a web call.

### Step 3: Create the Contact Sensor with Cron Schedule trigger

In the plugin configuration, create a new Contact Sensor. You can select any sensor type, but you may want to avoid `critical` sensors. Select the sensor trigger as `Cron Schedule` and set the `Cron Pattern` to the desired schedule. The example pattern `*/5 * * * *` will trigger the sensor every 5 minutes, thereby updating the virtual sensor every 5 minutes. You can use [crontab guru](https://crontab.guru/) to help you generate the desired pattern, however avoid non-standard patterns as they are not supported.

<img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/wiki/cron-schedule-config.png" width="700" /><p>

Every time the sensor is triggered, an event is published to the logs. If you find that your chosen schedule is causing a lot of "noise" in your logs, you can suppress publishing the event by selecting the `Disable Trigger Event Logging` option.

### Step 4: Create the HomeKit automation

This is where everything comes together.

<img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/wiki/new-automation.png" width="350" /><p>

Create a new automation selecting the sensor created in `Step 3` as the trigger, then convert the automation to a shortcut. Create the shortcut as shown below.

<img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/wiki/automation-shortcut-1.png" width="350" />
<img src="https://github.com/justjam2013/homebridge-virtual-accessories/blob/latest/assets/wiki/automation-shortcut-2.png" width="350" /><p>

Modify the text that populates the `URL` variable to use the IP address of your Homebridge server and the port number you entered in Step 1. If you did not enter a custom port number, then use the default value of `60221`.<br>
Modify the text that populated the `accessoryID` variable to use the Id of the accessory you created in Step 2.<br>
Get the `Current Relative Humidity` from the real humidity sensor (creatively named `Humidity Sensor` in the example above).<br>
Make sure to double check that the web request is setup correctly:
- Select the `Method` of the web request
  - `POST`
- Add a header to the web request to indicate that the payload is a json data structure
  - `Content-Type` - `application/json`
- Select the `Request Body` of the web request (this will assemble the json for you with the fields defined below)
  - `JSON`
- Add the request fields to the body of the web request
  - `id` - <the Id of the accessory you created in Step 2>
  - `value` - <the humidity level read from the real sensor>

Finally, test the automation shortcut. You should see the humidity value of the virtual humidifier/dehumidifier accessory update in the Home app. If the virtual humidifier/dehumidifier accessory is turned on and the provided humidity value is outside the threshold values, the virtual accessory will automatically switch to the appropriate operating state.

> [!IMPORTANT]
> **Do not control the virtual accessory from the Homebridge UI** as it does not properly implement the power state (`on/off`) and the operating state (`auto/humidifying/dehumidifying/idle`). A ticket has been opened to update the UI.

> [!IMPORTANT]
> **Each accessory must have it's own unique accessory ID.** The values displayed on the screenshots above are just example values to show the necessary steps. Do not reuse the same accessory ID for the virtual Humidifier/Dehumidifier and the virtual Contact Sensor.
