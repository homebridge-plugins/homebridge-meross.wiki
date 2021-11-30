Use the 'Roller Devices' (`rollerDevices[]`) configuration section to customise how your rolling motor devices are exposed to HomeKit. 

See [[Supported Devices]] to see which devices can be customised using this section.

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

* `"MRS100"`

</td>
</tr>
<tr>
<td><code>reversePolarity</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>false</code></td>
<td align="center"></td>
<td>If <code>true</code>, the plugin will reverse the open/close commands that it sends.</td>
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