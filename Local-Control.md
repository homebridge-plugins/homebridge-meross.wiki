The plugin can control supported devices on your local network without the need for your Meross credentials in the configuration.

It is recommended to give your devices fixed IPs from your router.

#### Benefits of Local Control (over cloud control)

* Privacy - you can block your devices from the internet and they will continue to function with Homebridge
* Stability - if your internet connection goes down or there is a cloud outage, your devices will continue to work

#### Benefits of Cloud Control (over local control)

* Easier setup - no need to enter the device's IP in the configuration
* Remote devices - device does not need to be on the same network as Homebridge
* Real-time updates - if a device is controlled outside of Homebridge (e.g. physically) then the change will appear instantly in HomeKit (no need for polling unlike local control)

## Setup

The plugin uses an account 'user key' which is linked to your Meross account. The devices must have been set up in the Meross app logged into this account.

#### User Key Setup

* If you have configured your Meross username and password into the plugin then the plugin will already have access to this 'key' so no action is needed
* If you don't want your Meross username and password in the configuration, you can find the key and enter it instead:
  * Enter your Meross email and password, turn on **Show Meross User Key**, and restart. The key is shown as a warning in the log when the plugin next logs in to Meross. If the plugin was already logged in, it uses its saved login and the key may not appear, so it is easiest to turn this on when you first enter your email and password
  * Then remove your email and password, and enter the key in **Meross Key**
  * To see how the key is used, look at the [local request the plugin makes](https://github.com/homebridge-plugins/homebridge-meross/blob/latest/lib/platform.js)

#### Device Setup

* In the section for your device type (for example **Single-Channel Devices**), add an entry for each device to control locally:
  * Fill in the **Name** and the **Device UUID** first (32 characters, shown in the Homebridge log)
  * Then enter its local IP address (e.g. `192.168.1.23`) and its model. The firmware version is optional
* With only a Meross Key (no email and password), every entry with an IP address and model is controlled locally
* With your email and password entered, a **Connection Type** field appears for each device - select **Force Local Control (with configured IP)** to control that device locally
* MS600 sensors cannot be set up as local-only, but use local control in **Hybrid** mode
* Hubs (MSH300, MSH300HK, MSH400 and MSH450), and the sensors and valves joined to them, need your Meross email and password. They cannot be set up as local-only
