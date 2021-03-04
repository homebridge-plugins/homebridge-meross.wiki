## Beta v5.0.0 and After
### Manual Install & Config

#### Install without Config-UI-X

Assuming you have a working Homebridge setup, this is how you add the
Meross plug-in:

```
npm install -g --unsafe-perm homebridge-meross
```


#### Config without Config-UI-X

- Edit your `config.json` to include the plug `name`, `deviceUrl`, `model`, `channel`,
  `messageId`, `timestamp`, & `sign`.

#### config.json Configuration

- The `name` attribute is how the device name will be displayed in iOS Home app.
- The `deviceUrl` is the local address of the specific plug.
  - Hint: Toggle the plug in the Meross app multiple times to see Charles send requests for that plug.
- The `hardwareVersion` attribute is the first number of the "version" sent in the HTTP request.
- The `channel` attribute can be set to 0 unless you are setting up the MSS425 Surge Protector.
- The `messageId`, `timestamp`, & `sign` attributes are unique to you but
  can be shared between every device in your `config.json` file.

``` json
{
  "platform": [
    {
      "name": "Meross",
      "platform": "Meross",
      "devices": [
        {
          "model": "MS425",
          "name": "Bedroom lamp",
          "deviceUrl": "192.168.1.5",
          "channel": 0,
          "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
          "timestamp": 123456789,
          "sign": "abcdefghijklmnopqrstuvwxyz123456789"
        },
        {
          "model": "MS425",
          "name": "Entertainment center lights",
          "deviceUrl": "192.168.1.6",
          "channel": 0,
          "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
          "timestamp": 123456789,
          "sign": "abcdefghijklmnopqrstuvwxyz123456789"
        }
      ]
    }
  ]
}
```

## v4.0.0 and Before
### Manual Install & Config

#### Install without Config-UI-X

Assuming you have a working Homebridge setup, this is how you add the
Meross plug-in:

```
npm install -g --unsafe-perm homebridge-meross
```


#### Config without Config-UI-X

- Edit your `config.json` to include the plug `name`, `deviceUrl`, `model`, `channel`,
  `messageId`, `timestamp`, & `sign`.

#### config.json Configuration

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
      "deviceUrl": "192.168.1.5",
      "model": "MS425",
      "channel": 0,
      "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
      "timestamp": 123456789,
      "sign": "abcdefghijklmnopqrstuvwxyz123456789"
    },
    {
      "accessory": "Meross",
      "name": "Entertainment center lights",
      "deviceUrl": "192.168.1.6",
      "model": "MS425",
      "channel": 0,
      "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
      "timestamp": 123456789,
      "sign": "abcdefghijklmnopqrstuvwxyz123456789"
    }
  ]
}
```