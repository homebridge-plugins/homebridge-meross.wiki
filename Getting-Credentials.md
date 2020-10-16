### Getting Credentials
`name`, `deviceUrl`, `hardwareVersion`, `channel`,
  `messageId`, `timestamp`, & `sign`.

If you're setting this plug up fresh, make sure you go through the
typical Meross app for the initial setup.

## HTTP Catcher

- Download and Install [HTTP Catcher](https://apps.apple.com/us/app/http-catcher/id1445874902).
- Click Configure and then Allow to setup/enable VPN.
- Then Click Start to start collecting requests.
- You will now go into the meross app and turn on the outlet that you want to first setup.
- Return to the [HTTP Catcher](https://apps.apple.com/us/app/http-catcher/id1445874902) App, Search for the IP Address of your meross plug in `Search URL`.
- You will see an `application/json` Post to `/config`, with a `200` Response.
- Click into that and hit Response header.
- From there you will find the `sign`,`timestamp`, and `messageId`.


<span align="center">


<a href="https://github.com/donavanbecker/homebridge-meross"><img alt="homebridge-meross" src="https://raw.githubusercontent.com/donavanbecker/homebridge-meross/master/meross/merosssetup.mov?sanitize=true" width="200px"></a>

<a href="https://github.com/donavanbecker/homebridge-meross"><img alt="homebridge-meross" src="https://raw.githubusercontent.com/donavanbecker/homebridge-meross/master/meross/merosssetup.m4v?sanitize=true" width="200px"></a>

<a href="https://github.com/donavanbecker/homebridge-meross"><img alt="homebridge-meross" src="https://raw.githubusercontent.com/donavanbecker/homebridge-meross/master/meross/merosssetup.mp4?sanitize=true" width="200px"></a>



 </span>

## Charles Proxy
You will also have to obtain some information that the Meross mobile
app uses in its HTTP request headers. The [Charles](https://www.charlesproxy.com)
proxy application can be used to sniff the network requests sent from the iOS app.
A detailed tutorial on how to set up Charles with your iOS device can be found
[here](https://www.raywenderlich.com/641-charles-proxy-tutorial-for-ios).

There are currently
[two](https://user-images.githubusercontent.com/11139929/57955871-0cca8480-78c5-11e9-8185-6efd358bd1b1.png)
hardware versions.
There are some differences in requests sent between hardware
[version 1](https://user-images.githubusercontent.com/11139929/57955231-50bc8a00-78c3-11e9-9989-1d390cc7ca42.png)
and
[version 2](https://user-images.githubusercontent.com/11139929/57955272-6b8efe80-78c3-11e9-9bc0-2a54a97d9ac9.png). Note the brown and black markings.
This is the information needed for your `config.json` file.
Also note there is no "channel" attribute for hardware version 1.
You may safely set that to 0 in your config.