# Requests
## Subscribe Gateway Configuration Data 

```json
{"cmd":"subscribe","channel":"config.gateway"}
```

## Subscribe Gateway Table Size
```json
{"cmd":"subscribe","channel":"table.gateway.count"}
```

# Response
## Bulk Response Gateway Configuration Data 
```json
{
    "cmd": "load",
    "channel": "config.gateway",
    "show": true
}
{
    "cmd": "insert",
    "channel": "config.gateway",
    "rec": {
        "key": { "pk": "bd065994-fe7b-4985-b2ab-d9d64082ecfe" },
        "data": {
            "descr": "Testdevice 5",
            "factoryNr": "factory-nr",
            "gen": 10,
            "ifData": "00:01:02:03:04:06",
            "ifService": "00:01:02:03:04:05",
            "made": "2019-02-22 20:48:08.00000000",
            "manufacturer": "EMH",
            "mbus": "mbus",
            "model": "EMH-VSES",
            "name": "LSMTest5",
            "online": 1,
            "pwdDef": "user",
            "pwdRoot": "pwd",
            "serverId": "0500153B02297E",
            "userName": "operator",
            "userPwd": "operator",
            "vFirmware": "VSES-1.13_1133000038X025d"
        }
    }
}
{
    "cmd": "load",
    "channel": "config.gateway",
    "level": 83
}
{
    "cmd": "load",
    "channel": "config.gateway",
    "show": false
}
```

Note: Operational inserts don't contain a **load **message.

