<details>
  <summary>
    
  ## 📝 Table Of Contents

  </summary>

  - [Using query parameters in webhook requests](#using-query-parameters-in-webhook-requests)
  - [Standard webhook request example](#standard-webhook-request-example)
  - [Custom webhook request using query parameters example](#custom-webhook-request-using-query-parameters-example)
</details>

## <!-- Thin separator line -->

### Using query parameters in webhook requests

Some environments, like UniFi Alarm Manager, do not allow adding custom content to the POST body. This makes it impossible to make web calls to the Virtual Accessories for Homebridge webhook server. To address this issue a workaround was added to the plugin, by adding a custom header in the the POST request. This header instructs the webhook server to look for the request parameters in the query portion of the URL, as opposed to the POST body, for this request. This design decision accommodates the particular environments described above, while conveying that it is a custom workaround. Also, this approach retains the ability to service the standard webhook requests. The advanced plugin user is not required to choose between request types.

### Standard webhook request example

To update the state of a Sensor with a webhook trigger, issue a POST request with a raw json payload in the request body. Make sure `Content-Type: application/json` is added to the request headers.

The target URL (replace hostname and port per your setup) will specify the `triggersensor` path:

```
http://localhost:60221/triggersensor
```

The raw json payload will contain the accessory id of the Sensor accessory and the triggered state value:

```
{
    "id": "1234567",
    "value": true
}
```

### Custom webhook request using query parameters example

To update the state of a Sensor with a webhook trigger using query parameters, issue a POST request with the parameters in the request body. Instead of adding the `Content-Type` request header, you will need to add the header `Use-Query-Params: true` which will instruct the webhook server where to find the request parameters.

The target URL (replace hostname and port per your setup) will specify the `triggersensor` path.

```
http://localhost:60221/triggersensor?id=1234567&value=true
```
