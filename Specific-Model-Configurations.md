
### MSS420/MSS425 - Power Strips
- If you are configuring a Power Strip, treat each outlet as its own accessory. Each outlet on the strip must be added as a new accessory and provided a different channel number, typically 0 - 4.
```
"accessories": [
        {
            "model": "MS425",
            "name": "Outlet 1",
            "deviceUrl": "192.168.x.x",
            "channel": 1, <first plug>
            "messageId": "********************************",
            "timestamp": **********,
            "sign": "********************************",
            "accessory": "Meross"
        },
        {
            "model": "MS425",
            "name": "Outlet 2",
            "deviceUrl": "192.168.x.x",
            "channel": 2, <second plug>
            "messageId": "********************************",
            "timestamp": **********,
            "sign": "********************************",
            "accessory": "Meross"
        },
        {
            "model": "MS425",
            "name": "Outlet 3",
            "deviceUrl": "192.168.x.x",
            "channel": 3, <third plug>
            "messageId": "********************************",
            "timestamp": **********,
            "sign": "********************************",
            "accessory": "Meross"
        },
        {
            "model": "MS425",
            "name": "Outlet 4",
            "deviceUrl": "192.168.x.x",
            "channel": 4, <forth plug>
            "messageId": "********************************",
            "timestamp": **********,
            "sign": "********************************",
            "accessory": "Meross"
        }
    ],
```

### MSS620 - Outdoor Plug with two outlets.
```
"accessories": [
        {
            "model": "MSS620",
            "name": "Outlet 1",
            "deviceUrl": "192.168.x.x",
            "channel": 1, <first plug>
            "messageId": "********************************",
            "timestamp": **********,
            "sign": "********************************",
            "accessory": "Meross"
        },
        {
            "model": "MSS620",
            "name": "Outlet 2",
            "deviceUrl": "192.168.x.x",
            "channel": 2, <second plug>
            "messageId": "********************************",
            "timestamp": **********,
            "sign": "********************************",
            "accessory": "Meross"
        }
    ],
```