If you enter your Meross username and password in the configuration then the plugin will download a list of your supported devices into HomeKit. By default the plugin tries local control first, then the cloud. Choose **Force Cloud Control** for a device to use only the cloud.

If HomeKit native devices appear twice in the Home app, turn on **Ignore HomeKit Native Devices** - the plugin then skips models it knows are HomeKit native. There is a matching option for Matter models. You can also use the 'Hide From HomeKit' option to remove and ignore single devices.

#### Benefits of Cloud Control (over local control)

* Easier setup - no need to enter the device's IP in the configuration
* Remote devices - device does not need to be on the same network as Homebridge
* Real-time updates - if a device is controlled outside of Homebridge (e.g. physically) then the change will appear instantly in HomeKit (no need for polling unlike local control)

#### Benefits of Local Control (over cloud control)

* Stability - if your internet connection goes down or there is a cloud outage, your devices will continue to work
* Privacy - you can block your devices from the internet and they will continue to function with Homebridge