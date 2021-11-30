Use the 'Single Channel Devices' (`singleDevices[]`) configuration section to customise how your single-channel switch, outlet and light switch devices are exposed to HomeKit. 

See [[Supported Devices]] to see which devices can be customised using this section.

By default, a device will appear in Homebridge as a single switch. You can use the Home app to change how this accessory appears:

* a switch (by default)
* a light
* a fan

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

* `"HP110A"`
* `"MSS110"`
* `"MSS110R"`
* `"MSS1101"`
* `"MSS1102"`
* `"MSS210"`
* `"MSS210N"`
* `"MSS310"`
* `"MSS310H"`
* `"MSS310R"`
* `"MSS510"`
* `"MSS510H"`
* `"MSS510M"`
* `"MSS510X"`
* `"MSS550"`
* `"MSS550K"`
* `"MSS550L"`
* `"MSS550X"`
* `"MSS5X0"`
* `"MSS710"`
* `"MSS810"`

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

* `"default"` - 1 Switch (Default)
* `"outlet"` - 1 Outlet
* `"purifier"` - 1 Air Purifier

</td>
</tr>
<tr>
<td><code>inUsePowerThreshold</code></td>
<td align="center"><code>int</code></td>
<td align="center">No</td>
<td align="center"><code>0</code></td>
<td align="center"><code>0</code></td>
<td>HomeKit will set the 'In Use' status of outlet devices to true when the wattage is above this number.</td>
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

An example for a single channel outlet device (that provides energy data) to show as an outlet and to set the `OutletInUse` state to true only when the when power is over 5W:

```json
"singleDevices": [
   {
      "name": "Fan Outlet",
      "serialNumber": "2009############################",
      "showAs": "outlet",
      "inUsePowerThreshold": 5
   }
]
```

The same example as above, but using local connection mode (by providing the `deviceUrl`, `model` and optionally `firmwareRevision`:

```json
"singleDevices": [
   {
      "name": "Fan Outlet",
      "serialNumber": "2009############################",
      "deviceUrl": "192.168.1.34",
      "model": "MSS310",
      "showAs": "outlet",
      "inUsePowerThreshold": 5,
      "firmwareRevision": "2.1.17"
   }
]
```