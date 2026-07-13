## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `Meross` and install the `@homebridge-plugins/homebridge-meross` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-meross
```

## 2. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin where you can enter your Meross credentials for cloud devices (use your account **email address** as the username) and/or configure local devices.

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, your supported Meross devices *should* be added to your Homebridge instance.
