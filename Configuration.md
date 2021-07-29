⚠️ It is recommended (and easier) to use the Homebridge/HOOBS UI plugin settings screen to configure the plugin

> If you are using v5.0.3 or below, see [[Configuration (v5)]]

## Required Settings
Add the following to your configuration file in the appropriate place. The following are the basic required fields.
```json
{
   "name": "Meross",
   "username": "your-meross-username",
   "password": "your-meross-password",
   "userkey": "your-meross-userkey",
   "platform": "Meross"
}
```

* ⚠️ The `"platform": "Meross"` line **must not** be changed
* For cloud device control, enter your `username` and `password`
* For local device control, enter your `username` and `password` OR your `userkey` ([read more](https://github.com/bwp91/homebridge-meross/wiki/Local-Devices#version-6))
* You can optionally use a `base64`-encoded version of your password

## Optional Settings

<table>
<thead>
<th>Entry</th>
<th>Type</th>
<th>Default</th>
<th>Explanation</th>
</thead>
<tr>
<td><code>cloudRefreshRate</code></td>
<td align="center"><code>integer</code></td>
<td align="center"><code>0</code></td>
<td>Number of seconds between polls to devices using cloud connection. Should not be needed since the plugin supports real-time updates. Leave at <code>0</code> to disable polling, otherwise must be <code>30</code> or more.</td>
</tr>
<tr>
<td><code>refreshRate</code></td>
<td align="center"><code>integer</code></td>
<td align="center"><code>5</code></td>
<td>Number of seconds between polls to local Meross devices. Set to <code>0</code> to disable polling, otherwise must be <code>5</code> or more.</td>
</tr>
<tr>
<td><code>disableDeviceLogging</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>Global logging setting for accessory status changes. If <code>true</code> then accessory status changes will not be logged. This can also be set per accessory later in the config.</td>
</tr>
<tr>
<td><code>debug</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>Global logging setting for the plugin. If <code>true</code> then debug information will be added to the log. This can also be set per accessory later in the config.</td>
</tr>
<tr>
<td><code>disablePlugin</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, the plugin will remove all accessories and not load the plugin on restart.</td>
</tr>
<tr>
<td><code>devices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your Meross devices.
* `name` - A label for this device, will be used as the HomeKit name if setting up a local device (required)
* `serialNumber` - The serial number (or uuid) of this device (required)
* `connection` - Should be `"cloud"` (default) or `"local"` (required)
* `ignoreDevice` - If `true`, this accessory will be removed and ignored from HomeKit
* `model` - The device model
* `showAs` - Expose this device as a HomeKit Switch (`"default"`) or Outlet (`"outlet"`)
* `deviceUrl` - The IP address of this device (required only if connection is `"local"`)
* `channelCount` - The number of separate controllable switches/outlets this device has (required only if connection is `"local"`)
* `hideChannels` - A comma separated list of channels to hide for this device. Use `"0"` to hide the 'All On/Off' accessory. For example `"0"` or `"0,1,2"`
* `garageDoorOpeningTime` - The number of seconds for which it takes the garage door to open/close (only applies to garage models)
* `reversePolarity` - If `true`, the plugin will reverse the open/close commands that it sends (only applies to rolling motor models)
* `firmwareRevision` - Optionally override the firmware version for this device. Can be used to override firmware to hide HomeKit firmware update available messages
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
"devices": [
   {
      "deviceId": "20091234567890123abcdef123456789",
      "name": "Kitchen Multi-Plug",
      "connection": "local",
      "model": "MSS620",
      "showAs": "outlet",
      "deviceUrl": "192.168.2.18",
      "channelCount": 2,
      "hideChannels": "0,2",
      "firmwareRevision": "4.1.32",
      "overrideLogging": "debug"
   }
]
```

</td>
</tr>
</table>