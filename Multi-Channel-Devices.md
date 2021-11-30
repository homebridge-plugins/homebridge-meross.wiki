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

<table>
<thead>
<th>Entry</th>
<th>Type</th>
<th>Required</th>
<th>Default</th>
<th>Min</th>
<th>Explanation</th>
</thead>
<tr>
<td><code>name</code></td>
<td align="center"><code>str</code></td>
<td align="center">Yes</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>A label for this device, will be used as the HomeKit name if setting up a local device.</td>
</tr>
<tr>
<td><code>serialNumber</code></td>
<td align="center"><code>str</code></td>
<td align="center">Yes</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>32 digit serial number (uuid) of the device.</td>
</tr>
<tr>
<td><code>connection</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>"default"</code></td>
<td align="center"></td>
<td>

Connection method to use for this device. Must be one of:

* `"default"` - to use a hybrid connection of local control when possible or revert to the cloud when necessary
* `"cloud"` - only use cloud control
* `"local"` - only use local control

</td>
</tr>
<tr>
<td><code>deviceUrl</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>IP address to use for the device when <code>connection</code> is <code>local</code>.</td>
</tr>
<tr>
<td><code>ignoreDevice</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>false</code></td>
<td align="center"></td>
<td>If <code>true</code>, this accessory will be removed and ignored from HomeKit.</td>
</tr>
<tr>
<td><code>model</code></td>
<td align="center"><code>str</code></td>
<td align="center">See <sup>1</sup></td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>

<sup>2</sup> Required when device has been setup as local

Set the model for this device. One of:

* `"MSS120B"`
* `"MSS420"`
* `"MSS420F"`
* `"MSS425"`
* `"MSS425E"`
* `"MSS425F"`
* `"MSS530"`
* `"MSS530H"`
* `"MSS620"`
* `"MSS620B"`
* `"MSS620S"`
* `"MSS630"`

</td>
</tr>
<tr>
<td><code>showAs</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>"default"</code></td>
<td align="center"></td>
<td>

Expose this device as a different HomeKit accessory type.

* `"default"` - Switches (Default)
* `"outlet"` - Outlets

</td>
</tr>
<tr>
<td><code>hideChannels</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>A comma separated list of channels to hide for this device. Use <code>"0"</code> to hide the 'All On/Off' accessory. For example <code>"0,1,2"</code>.</td>
</tr>
<tr>
<td><code>firmwareRevision</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>For local devices, HomeKit will show this as the firmware version.</td>
</tr>
<tr>
<td><code>userkey</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>Override the user key for this device if it is registered to a different Meross account.</td>
</tr>
<tr>
<td><code>overrideLogging</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>"default"</code></td>
<td align="center"></td>
<td>

Override global logging setting for this device.

* `"default"` - follows global setting
* `"standard"` for standard logging
* `"debug"` for debug logging
* `"disable"` to disable all accessory logging

</td>
</tr>
</table>

### Examples

An example for a multi channel outlet device opting to hide the 'All On/Off' accessory:

```json
"multiDevices": [
   {
      "name": "Extension Lead",
      "serialNumber": "2009############################",
      "showAs": "outlet",
      "hideChannels": "0"
   }
]
```

The same example as above, also hiding channel 2, but using local connection mode (by providing the `deviceUrl`, `model` and optionally `firmwareRevision`:

```json
"multiDevices": [
   {
      "name": "Extension Lead",
      "serialNumber": "2009############################",
      "deviceUrl": "192.168.1.33",
      "model": "MSS420",
      "showAs": "outlet",
      "hideChannels": "0,2",
      "firmwareRevision": "2.1.0"
   }
]
```