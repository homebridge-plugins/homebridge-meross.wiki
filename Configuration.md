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