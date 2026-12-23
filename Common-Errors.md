Here are some of the common errors you may experience with the plugin and how to resolve.

## Login Errors

Entries in the log may be displayed as:

- `Disabling cloud client as login failed - {...}` - the part in brackets is Meross's own reply, which says why
- If no Meross Key is set either, this is followed by `Disabling plugin.` and `Neither of username and password nor user key has been configured, or there was an issue obtaining cloud devices.`

To resolve:

- Make sure the username is the **email address** of your Meross account (not a display name)
- Make sure the password is your Meross account password
- If you log into the Meross app with Apple/Google sign-in, you may need to set an account password in the Meross app first

## MFA / Verification Code Required

If your Meross account has multi-factor authentication enabled, the login will fail until you provide a code:

1. Get the current 6-digit code from your authenticator app
2. Enter it in the **Meross MFA Code** field in the plugin settings (`mfaCode`)
3. Save and restart Homebridge quickly - codes only last about 30 seconds

Without a valid code the log shows `Disabling cloud client as MFA code missing or incorrect - please update your config.`

Once logged in, the session is cached and the code is no longer needed - you can remove it from the config. If the saved login later expires, you will need to enter a new code and restart.

## Failed To Save Cached Accessories

Entries in the log may be displayed as:

- `Failed to save cached accessories to disk: Cannot serialize accessory ... missing associated platform`

This can appear on Homebridge v2 with older versions of the plugin. To resolve, update the plugin to the latest version. If the message still appears on the latest version, please [create an issue](https://github.com/homebridge-plugins/homebridge-meross/issues/new/choose) with your full startup log.

## Duplicate Devices (HomeKit Native Models)

Some Meross models are HomeKit native - they can be added straight to the Home app without Homebridge. If you have added such a device directly to HomeKit **and** the plugin also exposes it, you will see it twice.

To resolve, enable the **Ignore HomeKit Native Devices** option (`ignoreHKNative`) in the plugin settings - the plugin will then skip models it knows to be HomeKit native. There is an equivalent option for Matter models (`ignoreMatter`).

## Device Shows 'No Response'

- Check the device is online in the Meross app
- Local control needs Homebridge and the device on the same network - see [[Local Control]]
- Cloud control needs valid credentials and an internet connection - see [[Cloud Control]]

## Too Many Requests / Rate Limiting

Meross's cloud limits how often you can log in. If you restart Homebridge many times in a short period, the login can fail, and Meross's reply in the `login failed - {...}` message will say so. Wait a while (up to an hour) and try again - the plugin caches its login token to keep requests to a minimum.
