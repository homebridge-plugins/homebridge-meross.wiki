⚠️ It is recommended (and easier) to use the Homebridge UI plugin settings screen to configure the plugin. The settings screen is generated from the same source as this page, and always reflects the full, current set of options.

This page is for reference and for users who edit their configuration JSON manually.

## Required Settings

Add the following to your configuration file inside the `platforms` array.

```json
{
   "name": "Meross",
   "username": "your-meross-email",
   "password": "your-meross-password",
   "platform": "Meross"
}
```

- ⚠️ The `"platform": "Meross"` line **must not** be changed
- Use the **email address** of your Meross account as the username. Credentials are needed for cloud-connected devices; devices can also be configured for local-only control without credentials - see the [[Local Control|Local-Control]] page.

## Optional Settings

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `mfaCode` | `string` | - | Enter the 6 digit code from your MFA app. |
| `showUserKey` | `boolean` | - | Show Meross User Key |
| `userkey` | `string` | - | Enter your Meross key to enable local devices. You don't need to enter this if you have entered your username and password above, even for local devices. For help with obtaining this value see [the wiki](https://github.com/homebridge-plugins/homebridge-meross/wiki/Local-Control). |
| `connection` | `string` | - | Global setting for device connection type. This can also be set per accessory later in the config. |
| `ignoreHKNative` | `boolean` | - | Ignore HomeKit Native Devices |
| `ignoreMatter` | `boolean` | - | Ignore Matter Devices |
| `disableDeviceLogging` | `boolean` | - | Global logging setting for accessory status changes. If true then accessory status changes will not be logged. This can also be set per accessory later in the config. |
| `domain` | `string` | - | Used to connect to Meross API, varies by region, example: `iotx-eu.meross.com` is a possible domain in Europe - inspect API calls to figure this if needed. |
| `cloudRefreshRate` | `number` | - | Number of seconds between polls to cloud devices. Maximum value 600. If set to 0, 600 will be used. |
| `refreshRate` | `number` | - | Number of seconds between polls to local devices. Maximum value 600. If set to 0, 600 will be used. |

## Device Settings

These sections are arrays: each entry is an object defining custom options for one device (or one group of settings). In the Homebridge UI these appear as their own sections in the plugin settings.

### Single-Channel Devices (`singleDevices`)

Optional settings for single-channel Meross switches/outlets.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `name` | `string` | - | A label for this device, will be used as the HomeKit name if setting up a local device. |
| `serialNumber` | `string` | - | Device UUIDs are 32 characters long, and can be found in the Homebridge log when the plugin starts. |
| `connection` | `string` | - | Connection Type |
| `deviceUrl` | `string` | - | Enter the IP address of this device for local connection. |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `model` | `string` | - | The model of this device. |
| `showAs` | `string` | - | Show As |
| `inUsePowerThreshold` | `number` | - | HomeKit will set the 'In Use' status of outlet devices to true when the wattage is above this number. Only applies to models that support power readings. Must be 0 or more. |
| `temperatureSource` | `string` | - | Enter a Meross, eWeLink or Govee device ID which provides a current temperature reading. |
| `firmwareRevision` | `string` | - | For local devices, HomeKit will show this as the firmware version. |
| `userkey` | `string` | - | Override the user key for this device if it is registered to a different Meross account. |

### Multi-Channel Devices (`multiDevices`)

Optional settings for multi-channel Meross switches and outlets.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `name` | `string` | - | A label for this device, will be used as the HomeKit name if setting up a local device. |
| `serialNumber` | `string` | - | Device UUIDs are 32 characters long, and can be found in the Homebridge log when the plugin starts. |
| `connection` | `string` | - | Connection Type |
| `deviceUrl` | `string` | - | Enter the IP address of this device for local connection. |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `model` | `string` | - | The model of this device. |
| `showAs` | `string` | - | Show As |
| `hideChannels` | `string` | - | A comma separated list of channels to hide for this device. Use '0' to hide the 'All On/Off' accessory. For example '0' or '0,1,2'. |
| `firmwareRevision` | `string` | - | For local devices, HomeKit will show this as the firmware version. |
| `userkey` | `string` | - | Override the user key for this device if it is registered to a different Meross account. |

### Light Devices (`lightDevices`)

Optional settings for Meross light dimmers/bulbs/strips.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `name` | `string` | - | A label for this device, will be used as the HomeKit name if setting up a local device. |
| `serialNumber` | `string` | - | Device UUIDs are 32 characters long, and can be found in the Homebridge log when the plugin starts. |
| `connection` | `string` | - | Connection Type |
| `deviceUrl` | `string` | - | Enter the IP address of this device for local connection. |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `model` | `string` | - | The model of this device. |
| `brightnessStep` | `number` | - | A minimum step for the brightness slider in the Home app. Must be 1 or more. |
| `adaptiveLightingShift` | `number` | - | The mired for each Adaptive Lighting update will be increased by this value, making the light appear warmer. Set to -1 to remove Adaptive Lighting feature. Must be -1 or more. |
| `firmwareRevision` | `string` | - | For local devices, HomeKit will show this as the firmware version. |
| `userkey` | `string` | - | Override the user key for this device if it is registered to a different Meross account. |

### Fan Devices (`fanDevices`)

Optional settings for Meross fan controllers.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `name` | `string` | - | A label for this device, will be used as the HomeKit name if setting up a local device. |
| `serialNumber` | `string` | - | Device UUIDs are 32 characters long, and can be found in the Homebridge log when the plugin starts. |
| `connection` | `string` | - | Connection Type |
| `deviceUrl` | `string` | - | Enter the IP address of this device for local connection. |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `hideLight` | `boolean` | - | If true, the light service for this fan controller will be removed from HomeKit while keeping the fan service available. |
| `model` | `string` | - | The model of this device. |
| `firmwareRevision` | `string` | - | For local devices, HomeKit will show this as the firmware version. |
| `userkey` | `string` | - | Override the user key for this device if it is registered to a different Meross account. |

### Diffuser Devices (`diffuserDevices`)

Optional settings for Meross diffuser devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `name` | `string` | - | A label for this device, will be used as the HomeKit name if setting up a local device. |
| `serialNumber` | `string` | - | Device UUIDs are 32 characters long, and can be found in the Homebridge log when the plugin starts. |
| `connection` | `string` | - | Connection Type |
| `deviceUrl` | `string` | - | Enter the IP address of this device for local connection. |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `model` | `string` | - | The model of this device. |
| `brightnessStep` | `number` | - | A minimum step for the brightness slider in the Home app. Must be 1 or more. |
| `firmwareRevision` | `string` | - | For local devices, HomeKit will show this as the firmware version. |
| `userkey` | `string` | - | Override the user key for this device if it is registered to a different Meross account. |

### Purifier Devices (`purifierDevices`)

Optional settings for Meross purifier devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `name` | `string` | - | A label for this device, will be used as the HomeKit name if setting up a local device. |
| `serialNumber` | `string` | - | Device UUIDs are 32 characters long, and can be found in the Homebridge log when the plugin starts. |
| `connection` | `string` | - | Connection Type |
| `deviceUrl` | `string` | - | Enter the IP address of this device for local connection. |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `model` | `string` | - | The model of this device. |
| `firmwareRevision` | `string` | - | For local devices, HomeKit will show this as the firmware version. |
| `userkey` | `string` | - | Override the user key for this device if it is registered to a different Meross account. |

### Humidifier Devices (`humidifierDevices`)

Optional settings for Meross humidifier devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `name` | `string` | - | A label for this device, will be used as the HomeKit name if setting up a local device. |
| `serialNumber` | `string` | - | Device UUIDs are 32 characters long, and can be found in the Homebridge log when the plugin starts. |
| `connection` | `string` | - | Connection Type |
| `deviceUrl` | `string` | - | Enter the IP address of this device for local connection. |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `model` | `string` | - | The model of this device. |
| `firmwareRevision` | `string` | - | For local devices, HomeKit will show this as the firmware version. |
| `userkey` | `string` | - | Override the user key for this device if it is registered to a different Meross account. |

### Thermostat Devices (`thermostatDevices`)

Optional settings for Meross thermostat devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `name` | `string` | - | A label for this device, will be used as the HomeKit name if setting up a local device. |
| `serialNumber` | `string` | - | Device UUIDs are 32 characters long, and can be found in the Homebridge log when the plugin starts. |
| `connection` | `string` | - | Connection Type |
| `deviceUrl` | `string` | - | Enter the IP address of this device for local connection. |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `model` | `string` | - | The model of this device. |
| `firmwareRevision` | `string` | - | For local devices, HomeKit will show this as the firmware version. |
| `userkey` | `string` | - | Override the user key for this device if it is registered to a different Meross account. |

### Garage Devices (`garageDevices`)

Optional settings for Meross garage devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `name` | `string` | - | A label for this device, will be used as the HomeKit name if setting up a local device. |
| `serialNumber` | `string` | - | Device UUIDs are 32 characters long, and can be found in the Homebridge log when the plugin starts. |
| `connection` | `string` | - | Connection Type |
| `deviceUrl` | `string` | - | Enter the IP address of this device for local connection. |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `model` | `string` | - | The model of this device. |
| `garageDoorOpeningTime` | `number` | - | The number of seconds for which it takes the garage door to open/close. |
| `hideChannels` | `string` | - | Only applies to MSG200. A comma separated list of channels to hide for this device. For example '2,3'. |
| `firmwareRevision` | `string` | - | For local devices, HomeKit will show this as the firmware version. |
| `userkey` | `string` | - | Override the user key for this device if it is registered to a different Meross account. |

### Roller Devices (`rollerDevices`)

Optional settings for Meross rolling motor devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `name` | `string` | - | A label for this device, will be used as the HomeKit name if setting up a local device. |
| `serialNumber` | `string` | - | Device UUIDs are 32 characters long, and can be found in the Homebridge log when the plugin starts. |
| `connection` | `string` | - | Connection Type |
| `deviceUrl` | `string` | - | Enter the IP address of this device for local connection. |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `model` | `string` | - | The model of this device. |
| `reversePolarity` | `boolean` | - | If true, the plugin will reverse the open/close commands that it sends. This does not apply to accessories that appear as Window Blinds/Coverings in HomeKit. |
| `showAs` | `string` | - | Select the accessory type to show in HomeKit. Note you can only change this if your device already appears as a Window Blind/Covering in HomeKit. |
| `firmwareRevision` | `string` | - | For local devices, HomeKit will show this as the firmware version. |
| `userkey` | `string` | - | Override the user key for this device if it is registered to a different Meross account. |

### Baby Devices (`babyDevices`)

Optional settings for Meross baby light/sound devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `name` | `string` | - | A label for this device, will be used as the HomeKit name if setting up a local device. |
| `serialNumber` | `string` | - | Device UUIDs are 32 characters long, and can be found in the Homebridge log when the plugin starts. |
| `connection` | `string` | - | Connection Type |
| `deviceUrl` | `string` | - | Enter the IP address of this device for local connection. |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `model` | `string` | - | The model of this device. |
| `firmwareRevision` | `string` | - | For local devices, HomeKit will show this as the firmware version. |
| `userkey` | `string` | - | Override the user key for this device if it is registered to a different Meross account. |

### Sensor Devices (`sensorDevices`)

Optional settings for Meross sensor hubs and subdevices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `name` | `string` | - | A label for this device, will be used as the HomeKit name if setting up a local device. |
| `serialNumber` | `string` | - | Device UUIDs are 32 characters long, and can be found in the Homebridge log when the plugin starts. |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `model` | `string` | - | The model of this device. |
| `ignoreSubdevices` | `string` | - | A comma-separated list of subdevice ids to ignore for this device. |
| `lowBattThreshold` | `number` | - | HomeKit will set the low battery status for a subdevice when its battery reaches this percentage level. Must be 1 or more. |
