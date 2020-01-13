## Manual Install & Config

### Install without Config-UI-X

Assuming you have a working Homebridge setup, this is how you add the
Meross plug-in:

```
npm install -g --unsafe-perm homebridge-meross`
```
### Config without Config-UI-X

- Edit your `config.json` to include the plug `name`, `deviceUrl`, `hardwareVersion`, `channel`,
  `messageId`, `timestamp`, & `sign`.