Use the 'Multi Channel Devices' (`multiDevices[]`) configuration section to customise how your multi-channel switch, outlet and light switch devices are exposed to HomeKit.

See [[Supported Devices]] to see which devices can be customised using this section.

By default, each channel of a multi-channel device will appear in Homebridge as a single switch. You can use the Home app to change how this accessory appears:

* a switch
* a light
* a fan

### All ON/OFF Accessory

An extra accessory will also be added to Homebridge which acts as an "All On/Off". This accessory will show as

* `ON` if **any** of it's channels are on, and turning it off will turn **all** of it's channels off
* `OFF` if **all** it's channels are off, and turning it on will turn **all** of it's channels on

### Hiding Channels

It is possible to hide both the "All On/Off" accessory and any other channel accessory from Homebridge. You can do this using the `hideChannels` option. If you hide any channel using the above method then it will not be available to be used in any HomeKit automation.

### Configuration

The easiest way to customise these devices is via the Homebridge/HOOBS UI. However, if you prefer to edit your Homebridge config file manually then here is a list of the options and and examples:

