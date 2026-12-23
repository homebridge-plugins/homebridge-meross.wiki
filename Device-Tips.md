Tips for how some Meross devices appear in HomeKit. The full list of settings for each device type is on the [[Configuration]] page.

## Switches and Outlets

By default, a single-channel device appears as a switch. You can use the Home app to show it as a switch, a light or a fan.

The **Show As** setting can also show it as:

- an **Outlet**
- an **Air Purifier**
- a **Heater** or a **Cooler** - set **Temperature Sensor ID** to a Meross, eWeLink or Govee device that provides the current temperature

## Multi-Channel Devices

By default, each channel of a multi-channel device appears as its own switch. As above, you can use the Home app to show each one as a switch, a light or a fan.

### All On/Off Accessory

An extra accessory is also added which acts as an "All On/Off". It shows as:

- `ON` if **any** of its channels are on - turning it off turns **all** the channels off
- `OFF` if **all** its channels are off - turning it on turns **all** the channels on

### Hiding Channels

Use **Hide Channels** to hide the "All On/Off" accessory (channel `0`) or any other channel, for example `0` or `0,1,2`. A hidden channel cannot be used in HomeKit automations.

### Show As

**Show As** can show the channels as **Outlets**, or as one **Power Strip** accessory with an outlet for each channel. Hide Channels is not used in Power Strip mode.

## Roller Shutters and Blinds

- Newer roller motors (hardware version 6 to 9) appear as a Window Blind/Covering. **Show As** can show these as a **Door** or a **Window** instead.
- Older motors appear as three switches: Open, Close and Stop. **Reverse Polarity** only applies to these.
- If you use only a Meross Key, without your email and password, you always get the three switches.

## Baby Light/Sound Devices

The night light appears with your other Homebridge accessories - no extra steps needed.

The sound part is published as a separate (external) accessory, so it needs to be added to HomeKit yourself:

- From the Home app, select the plus icon and click "Add Accessory"
- Select the "More options..." link just above the camera view
- Select the accessory with your device's name (it shows a speaker icon)
- Enter the setup code that is shown in the Homebridge log when the plugin starts:
    ```
    Please add [Device 00AA] manually in Home app. Setup Code: XXX-XX-XXX
    ```

You will also need to remove this accessory from HomeKit yourself if you ever need to.
