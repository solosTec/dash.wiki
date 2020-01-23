# Requests
## Subscribe Gateway Configuration Data 

```json
{"cmd":"subscribe","channel":"config.gateway"}
```

## Subscribe Gateway Table Size
```json
{"cmd":"subscribe","channel":"table.gateway.count"}
```

## Query Meter Configuration Data (GetProcParameterRequest)

```json
{
    "cmd": "com:sml",
    "msgType": "GetProcParameterRequest",
    "channel": "81811006FFFF",
    "gw": [ "bd065994-fe7b-4985-b2ab-d9d64082ecfe" ],
    "params": { "params": null }
}
```

## Query Gateway Status (GetProcParameterRequest)

```json
{
    "cmd": "com:sml",
    "msgType": "GetProcParameterRequest",
    "channel": "810060050000",
    "gw": [ "2c0fc607-95d6-4843-a8d5-fec087780447" ],
    "params": { "params": null }
}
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
            "manufacturer": "SYL",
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

## Response with Meter Configuration Data

```
{
    "cmd": "update",
    "channel": "GetProcParameterRequest",
    "section": "81811106FFFF",
    "rec": {
        "srv": "00:15:3b:02:29:7e",
        "gw": "bd065994-fe7b-4985-b2ab-d9d64082ecfe",
        "values": {
            "818111060109": {
                "010000090B00": "2020-01-23 20:21:21.75178000",
                "8181C78202FF": "2d2d2d",
                "8181C78204FF": "01-e61e-13090016-3c-07",
                "maker": "SYL",
                "mc": "CH0000019021118190579800000000000016000913",
                "nr": 9,
                "pk": [ "b6b03195-2309-4159-8cf4-6239be12d3be" ],
                "serial": "16000913",
                "type": 1
            }
        }
    }
}
```

## Response Gateway Status (GetProcParameterRequest)
{
    "cmd": "update",
    "channel": "GetProcParameterRequest",
    "section": "810060050000",
    "rec": {
        "srv": "00:15:3b:01:ec:46",
        "gw": "2c0fc607-95d6-4843-a8d5-fec087780447",
        "values": {
            "word": {
                "AUTHORIZED_IPT": true,
                "EXT_IF_AVAILABLE": true,
                "FATAL_ERROR": false,
                "MBUS_IF_AVAILABLE": true,
                "NO_TIMEBASE": false,
                "OUT_OF_MEMORY": false,
                "PLC_AVAILABLE": false,
                "SERVICE_IF_AVAILABLE": true
            }
        }
    }
}
