## Version 6

## Version 5

### MSS-420/MSS-425/MSS-425F - Power Strips

- If you are configuring a Power Strip, treat each outlet as its own accessory. Each outlet on the strip must be added as a new accessory and provided a different channel number, typically 0 - 4.

```json
{
  "platform": [
    {
      "name": "Meross",
      "platform": "Meross",
      "devices": [
        {
          "model": "MSS530H",
          "name": "Outlet 1",
          "deviceUrl": "192.168.1.1",
          "channel": 1,  <first_plug>
          "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
          "timestamp": 123456789,
          "sign": "abcdefghijklmnopqrstuvwxyz123456789",
          "accessory": "Meross"
        },
        {
          "model": "MSS530H",
          "name": "Outlet 2",
          "deviceUrl": "192.168.1.1",
          "channel": 2,  <second_plug>
          "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
          "timestamp": 123456789,
          "sign": "abcdefghijklmnopqrstuvwxyz123456789",
          "accessory": "Meross"
        },
        {
          "model": "MSS530H",
          "name": "Outlet 3",
          "deviceUrl": "192.168.1.1",
          "channel": 3,  <third_plug>
          "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
          "timestamp": 123456789,
          "sign": "abcdefghijklmnopqrstuvwxyz123456789",
          "accessory": "Meross"
        },
        {
          "model": "MSS530H",
          "name": "Outlet 4",
          "deviceUrl": "192.168.1.1",
          "channel": 4,  <fourth_plug>
          "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
          "timestamp": 123456789,
          "sign": "abcdefghijklmnopqrstuvwxyz123456789",
          "accessory": "Meross"
        }
      ]
    }
  ]
}
```

### MSS-620 - Outdoor Plug with two outlets.

```json
{
  "platform": [
    {
      "name": "Meross",
      "platform": "Meross",
      "devices": [
        {
          "model": "MSS530H",
          "name": "Outlet 1",
          "deviceUrl": "192.168.1.1",
          "channel": 1,  <first_plug>
          "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
          "timestamp": 123456789,
          "sign": "abcdefghijklmnopqrstuvwxyz123456789",
          "accessory": "Meross"
        },
        {
          "model": "MSS530H",
          "name": "Outlet 2",
          "deviceUrl": "192.168.1.1",
          "channel": 2,  <second_plug>
          "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
          "timestamp": 123456789,
          "sign": "abcdefghijklmnopqrstuvwxyz123456789",
          "accessory": "Meross"
        }
      ]
    }
  ]
}
```

### MSS-530H - Plug with 3 outlets.

```json
{
  "platform": [
    {
      "name": "Meross",
      "platform": "Meross",
      "devices": [
        {
          "model": "MSS530H",
          "name": "Outlet 1",
          "deviceUrl": "192.168.1.1",
          "channel": 1,  <top_outlet>
          "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
          "timestamp": 123456789,
          "sign": "abcdefghijklmnopqrstuvwxyz123456789",
          "accessory": "Meross"
        },
        {
          "model": "MSS530H",
          "name": "Outlet 2",
          "deviceUrl": "192.168.1.1",
          "channel": 2,  <bottom_left_outlet>
          "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
          "timestamp": 123456789,
          "sign": "abcdefghijklmnopqrstuvwxyz123456789",
          "accessory": "Meross"
        },
        {
          "model": "MSS530H",
          "name": "Outlet 3",
          "deviceUrl": "192.168.1.1",
          "channel": 3,  <bottom_right_outlet>
          "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
          "timestamp": 123456789,
          "sign": "abcdefghijklmnopqrstuvwxyz123456789",
          "accessory": "Meross"
        }
      ]
    }
  ]
}
```

## Version 4 and below

### MSS-420/MSS-425/MSS-425F - Power Strips

- If you are configuring a Power Strip, treat each outlet as its own accessory. Each outlet on the strip must be added as a new accessory and provided a different channel number, typically 0 - 4.
```json
{
  "accessories": [
    {
      "model": "MS425",
      "name": "Outlet 1",
      "deviceUrl": "192.168.1.1",
      "channel": 1,  <first_outlet>
      "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
      "timestamp": 123456789,
      "sign": "abcdefghijklmnopqrstuvwxyz123456789",
      "accessory": "Meross"
    },
    {
      "model": "MS425",
      "name": "Outlet 2",
      "deviceUrl": "192.168.1.1",
      "channel": 2,  <second_outlet>
      "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
      "timestamp": 123456789,
      "sign": "abcdefghijklmnopqrstuvwxyz123456789",
      "accessory": "Meross"
    },
    {
      "model": "MS425",
      "name": "Outlet 3",
      "deviceUrl": "192.168.1.1",
      "channel": 3,  <third_outlet>
      "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
      "timestamp": 123456789,
      "sign": "abcdefghijklmnopqrstuvwxyz123456789",
      "accessory": "Meross"
    },
    {
      "model": "MS425",
      "name": "Outlet 4",
      "deviceUrl": "192.168.1.1",
      "channel": 4,  <fourth_outlet>
      "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
      "timestamp": 123456789,
      "sign": "abcdefghijklmnopqrstuvwxyz123456789",
      "accessory": "Meross"
    }
  ]
}
```

### MSS-620 - Outdoor Plug with two outlets.

```json
{
  "accessories": [
    {
      "model": "MSS620",
      "name": "Outlet 1",
      "deviceUrl": "192.168.1.1",
      "channel": 1,  <first_outlet>
      "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
      "timestamp": 123456789,
      "sign": "abcdefghijklmnopqrstuvwxyz123456789",
      "accessory": "Meross"
    },
    {
      "model": "MSS620",
      "name": "Outlet 2",
      "deviceUrl": "192.168.1.1",
      "channel": 2,  <second_outlet>
      "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
      "timestamp": 123456789,
      "sign": "abcdefghijklmnopqrstuvwxyz123456789",
      "accessory": "Meross"
    }
  ]
}
```

### MSS-530H - Plug with 3 outlets.

```json
{
  "accessories": [
    {
      "model": "MSS530H",
      "name": "Outlet 1",
      "deviceUrl": "192.168.1.1",
      "channel": 1,  <top_outlet>
      "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
      "timestamp": 123456789,
      "sign": "abcdefghijklmnopqrstuvwxyz123456789",
      "accessory": "Meross"
    },
    {
      "model": "MSS530H",
      "name": "Outlet 2",
      "deviceUrl": "192.168.1.1",
      "channel": 2,  <bottom_left_outlet>
      "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
      "timestamp": 123456789,
      "sign": "abcdefghijklmnopqrstuvwxyz123456789",
      "accessory": "Meross"
    },
    {
      "model": "MSS530H",
      "name": "Outlet 3",
      "deviceUrl": "192.168.1.1",
      "channel": 3,  <bottom_right_outlet>
      "messageId": "abcdefghijklmnopqrstuvwxyz123456789",
      "timestamp": 123456789,
      "sign": "abcdefghijklmnopqrstuvwxyz123456789",
      "accessory": "Meross"
    }
  ]
}
```