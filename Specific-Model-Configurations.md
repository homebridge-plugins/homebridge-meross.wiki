
### MSS-420/MSS-425/MSS-425F - Power Strips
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

### MSS-620 - Outdoor Plug with two outlets.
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

### MSS-530H - Plug with 3 outlets.
```
"accessories": [
        {
            "model": "MSS530H",
            "name": "Outlet 1",
            "deviceUrl": "192.168.x.x",
            "channel": 1, <top outlet>
            "messageId": "********************************",
            "timestamp": **********,
            "sign": "********************************",
            "accessory": "Meross"
        },
        {
            "model": "MSS530H",
            "name": "Outlet 2",
            "deviceUrl": "192.168.x.x",
            "channel": 2, <bottom left outlet>
            "messageId": "********************************",
            "timestamp": **********,
            "sign": "********************************",
            "accessory": "Meross"
        },
        {
            "model": "MSS530H",
            "name": "Outlet 3",
            "deviceUrl": "192.168.x.x",
            "channel": 3, <bottom right outlet>
            "messageId": "********************************",
            "timestamp": **********,
            "sign": "********************************",
            "accessory": "Meross"
        }
    ],
```