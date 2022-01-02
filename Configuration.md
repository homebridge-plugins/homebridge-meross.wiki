⚠️ It is recommended (and easier) to use the Homebridge/HOOBS UI plugin settings screen to configure the plugin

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
* For local device control, enter your `username` and `password` OR your `userkey` ([read more](https://github.com/bwp91/homebridge-meross/wiki/Local-Control#version-6))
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
<td><code>ignoreHKNative</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, the plugin will attempt to match known HomeKit native models to your devices and skip them.</td>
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
<td><code>disableDeviceLogging</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>Global logging setting for accessory status changes. If <code>true</code> then accessory status changes will not be logged. This can also be set per accessory later in the config.</td>
</tr>
<tr>
<td><code>cloudRefreshRate</code></td>
<td align="center"><code>int</code></td>
<td align="center"><code>0</code></td>
<td>Number of seconds between polls to devices using cloud connection. Should not be needed since the plugin supports real-time updates. Must be <code>30</code> or more. If <code>0</code> is set then a value of <code>600</code> will be used.</td>
</tr>
<tr>
<td><code>refreshRate</code></td>
<td align="center"><code>int</code></td>
<td align="center"><code>5</code></td>
<td>Number of seconds between polls to local Meross devices. Must be <code>5</code> or more. If <code>0</code> is set then a value of <code>600</code> will be used.</td>
</tr>
<tr>
<td><code>singleDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>Optional settings for single-channel Meross switches and outlets.<br>See [[Single Channel Devices]] for a further explanation about this option and configuration examples.</td>
</tr>
<tr>
<td><code>multiDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>Optional settings for multi-channel Meross switches and outlets.<br>See [[Multi Channel Devices]] for a further explanation about this option and configuration examples.</td>
</tr>
<tr>
<td><code>lightDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>Optional settings for Meross light dimmers/bulbs/strips.<br>See [[Light Devices]] for a further explanation about this option and configuration examples.</td>
</tr>
<tr>
<td><code>diffuserDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>Optional settings for Meross diffuser devices.<br>See [[Diffuser Devices]] for a further explanation about this option and configuration examples.</td>
</tr>
<tr>
<td><code>humidifierDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>Optional settings for Meross humidifier devices.<br>See [[Humidifier Devices]] for a further explanation about this option and configuration examples.</td>
</tr>
<tr>
<td><code>garageDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>Optional settings for Meross garage devices.<br>See [[Garage Devices]] for a further explanation about this option and configuration examples.</td>
</tr>
<tr>
<td><code>rollerDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>Optional settings for Meross rolling motor devices.<br>See [[Roller Devices]] for a further explanation about this option and configuration examples.</td>
</tr>
<tr>
<td><code>babyDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>Optional settings for Meross baby light/sound devices.<br>See [[Baby Devices]] for a further explanation about this option and configuration examples.</td>
</tr>
<tr>
<td><code>sensorDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>Optional settings Meross sensor hubs and subdevices.<br>See [[Sensor Devices]] for a further explanation about this option and configuration examples.</td>
</tr>
</table>