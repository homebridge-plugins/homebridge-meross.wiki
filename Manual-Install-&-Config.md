## Manual Install & Config

### Install without Config-UI-X

Assuming you have a working Homebridge setup, this is how you add the
Meross plug-in:

```
npm install -g --unsafe-perm homebridge-meross
```


### Config without Config-UI-X

- Edit your `config.json` to include the plug `name`, `deviceUrl`, `hardwareVersion`, `channel`,
  `messageId`, `timestamp`, & `sign`.

### config.json Configuration

- The `name` attribute is how the device name will be displayed in iOS Home app.
- The `deviceUrl` is the local address of the specific plug.
  - Hint: Toggle the plug in the Meross app multiple times to see Charles send requests for that plug.
- The `hardwareVersion` attribute is the first number of the "version" sent in the HTTP request.
- The `channel` attribute can be set to 0 unless you are setting up the MSS425 Surge Protector.
- The `messageId`, `timestamp`, & `sign` attributes are unique to you but
  can be shared between every device in your `config.json` file.

``` json
{
  "accessories": [
    {
      "accessory": "Meross",
      "name": "Bedroom lamp",
      "deviceUrl": "http://192.168.1.5",
      "hardwareVersion": 1,
      "channel": 0,
      "messageId": "ea3a20d62868f6c709b6e1b8aeab1ecc",
      "timestamp": 1550640748,
      "sign": "9430a84459d15a522a8cb91c93f63b45"
    },
    {
      "accessory": "Meross",
      "name": "Entertainment center lights",
      "deviceUrl": "http://192.168.1.6",
      "hardwareVersion": 2,
      "channel": 0,
      "messageId": "ea3a20d62868f6c709b6e1b8aeab1ecc",
      "timestamp": 1550640748,
      "sign": "9430a84459d15a522a8cb91c93f63b45"
    }
  ]
}
```