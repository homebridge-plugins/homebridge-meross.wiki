The plugin can control supported devices on your local network without the need for your Meross credentials in the configuration.

It is recommended to give your devices fixed IPs from your router.

#### Benefits of Local Control (over cloud control)

* Privacy - you can block your devices from the internet and they will continue to function with Homebridge
* Stability - if your internet connection goes down or there is a cloud outage, your devices will continue to work

#### Benefits of Cloud Control (over local control)

* Easier setup - no need to enter the device's IP in the configuration
* Remote devices - device does not need to be on the same network as Homebridge
* Real-time updates - if a device is controlled outside of Homebridge (e.g. physically) then the change will appear instantly in HomeKit (no need for polling unlike local control)

## Version 6 & Above

The plugin uses an account 'user key' which is linked to your Meross account. The devices must have been setup in the Meross app logged into this account.


> **Note from v5**  
    This version of the plugin removes the need to find the `messageId`, `timestamp`, and `sign` - the user key now generates these


#### User Key Setup

* If you have configured your Meross username and password into the plugin then the plugin will already have access to this 'key' so no action is needed
* If you don't have your Meross username and password configured then you need to find and configure this key manually
  * **Easier Method**: You can find this key by enabling plugin debug mode and entering your Meross username and password into the configuration once. Restart the plugin and your 'key' will be shown in the log. You can then remove your Meross username and password from the configuration again and enter the key.
  * **Harder Method**: You can [see the structure](https://github.com/bwp91/homebridge-meross/blob/a5a3b1418db0c3e9deb19d993a55120330c584a0/lib/connection/cloud/http.js#L19) of the HTTP request the plugin uses and you can use this to mimic your own HTTP request

#### Device Setup

* In the 'Device Settings' section of the configuration, add an entry for each of your devices to control locally
* In the 'Connection Type' field, select 'Force Local Control' and enter the local IP address of the device e.g. `192.168.1.23` into the field that will appear below, you also need to set the `model` and optionally the `firmwareRevision`

## Version 5 & Below

You need to find the `name`, `deviceUrl`, `channel`, `messageId`, `timestamp`, and `sign` of a device you wish to control locally.

If you're setting this plug up fresh, make sure you go through the
typical Meross app for the initial setup.

### HTTP Catcher

- Download and Install [HTTP Catcher](https://apps.apple.com/us/app/http-catcher/id1445874902).
- Click Configure and then Allow to setup/enable VPN.
- Then Click Start to start collecting requests.
- You will now go into the meross app and turn on the outlet that you want to first setup.
- Return to the [HTTP Catcher](https://apps.apple.com/us/app/http-catcher/id1445874902) App, Search for the IP Address of your meross plug in `Search URL`.
- You will see an `application/json` Post to `/config`, with a `200` Response.
- Click into that and hit Response header.
- From there you will find the `sign`,`timestamp`, and `messageId`.

<img alt="homebridge-meross" src="https://user-images.githubusercontent.com/43026681/127475296-d2824a6a-6a22-4482-9e07-d1b27ec92f68.mov" width="200px">

### Charles Proxy
You will also have to obtain some information that the Meross mobile app uses in its HTTP request headers. The [Charles](https://www.charlesproxy.com) proxy application can be used to sniff the network requests sent from the iOS app.

A detailed tutorial on how to set up Charles with your iOS device can be found [here](https://www.raywenderlich.com/641-charles-proxy-tutorial-for-ios).

### Hardware Versions

There are currently two hardware versions:

<img src="https://user-images.githubusercontent.com/11139929/57955871-0cca8480-78c5-11e9-8185-6efd358bd1b1.png" width="400">

There are some differences in requests sent between hardware version 1 and version 2. Note the brown and black markings. This is the information needed for your `config.json` file. Also note there is no 'channel' attribute for hardware version 1. You may safely set that to 0 in your config.

<img src="https://user-images.githubusercontent.com/11139929/57955231-50bc8a00-78c3-11e9-9989-1d390cc7ca42.png" width="400">
<img src="https://user-images.githubusercontent.com/11139929/57955272-6b8efe80-78c3-11e9-9bc0-2a54a97d9ac9.png" width="400">