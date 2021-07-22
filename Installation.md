## 1. Install

### Homebridge UI & HOOBS

Simply go to the 'Plugins' page, search `homebridge-meross` and click 'Install'.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i homebridge-meross -g
```

## 2. Configure

If you use the Homebridge UI or HOOBS then a configuration screen will appear after installing the plugin where you can enter your Meross credentials for cloud devices and/or configure local devices.

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila your supported Meross devices *should* be added to your Homebridge/HOOBS instance.