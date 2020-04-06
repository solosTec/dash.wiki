# General
The web application can communicate directly with the gateways that are connected to the IP-T master. The corresponding command is `com:sml`. The communication is organized in request/response pairs. The following are examples of what this might look like using JSON objects.

# Requests
## Subscribe Gateway Configuration Data 

```javascript
{"cmd":"subscribe","channel":"config.gateway"}
```

After subscription of a channel, the client receives

* insert
* modify
* clear 
* delete 
* load and

messages.

## Subscribe Gateway Table Size
```javascript
{"cmd":"subscribe","channel":"table.gateway.count"}
```

## Query Meter Configuration Data (GetProcParameterRequest)

```javascript
{
    "cmd": "com:sml",
    "msgType": "GetProcParameterRequest",
    "channel": "81811006FFFF",
    "gw": [ "bd065994-fe7b-4985-b2ab-d9d64082ecfe" ],
    "params": { "params": null }
}
```

## Query Gateway Status (GetProcParameterRequest)

```javascript
{
    "cmd": "com:sml",
    "msgType": "GetProcParameterRequest",
    "channel": "810060050000",
    "gw": [ "2c0fc607-95d6-4843-a8d5-fec087780447" ],
    "params": { "params": null }
}
```

## Query IP-T Configuration (GetProcParameterRequest)

```javascript
{
    "cmd": "com:sml",
    "msgType": "GetProcParameterRequest",
    "channel": "81490D0600FF",
    "gw": [ "f72f7307-40e6-483b-8106-115290f8f1fe" ],
    "params": { "params": null }
}
```

## Query Firmware Versions (GetProcParameterRequest)

```javascript
{
    "cmd": "com:sml",
    "msgType": "GetProcParameterRequest",
    "channel": "8181C78201FF",
    "gw": [ "2c0fc607-95d6-4843-a8d5-fec087780447" ],
    "params": { "params": null }
}
```

## Query Memory/Storage Usage (GetProcParameterRequest)

```javascript
{
    "cmd": "com:sml",
    "msgType": "GetProcParameterRequest",
    "channel": "0080800010FF",
    "gw": [ "ec563e58-f0d6-4d6a-8a13-63f639f6c9a7" ],
    "params": { "params": null }
}
```

## Query wireless M-Bus Configuration (GetProcParameterRequest)

```javascript
{
    "cmd": "com:sml",
    "msgType": "GetProcParameterRequest",
    "channel": "81060F0600FF",
    "gw": [ "bd065994-fe7b-4985-b2ab-d9d64082ecfe" ],
    "params": { "params": null }
}
{
    "cmd": "com:sml",
    "msgType": "GetProcParameterRequest",
    "channel": "8106190700FF",
    "gw": [ "bd065994-fe7b-4985-b2ab-d9d64082ecfe" ],
    "params": { "params": null }
}
```

## Query IEC Configuration (GetProcParameterRequest)

```javascript
{
    "cmd": "com:sml",
    "msgType": "GetProcParameterRequest",
    "channel": "8181C79300FF",
    "gw": [ "2c0fc607-95d6-4843-a8d5-fec087780447" ],
    "params": { "params": null }
}
```

## Query Access Rights (GetProcParameterRequest)

```javascript
{
    "cmd": "com:sml",
    "msgType": "GetProcParameterRequest",
    "channel": "81818160FFFF",
    "gw": [ "2c0fc607-95d6-4843-a8d5-fec087780447" ],
    "params": { roleNr: 3, userNr: 1, meterNr: 6 }
}
```


# Response

Note: Operational inserts don't contain a **load** message.

## Bulk Response Gateway Configuration Data 

```javascript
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

## Response with Meter Configuration Data
### Example

```javascript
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

### Mapping to meter table

* pk: rec.values.'8181110601NN'.pk[ 0 ]
* nr: rec.values.'8181110601NN'.nr
* ident: rec.values.'8181110601NN'.'8181C78204FF' (SML_CODES.CODE_SERVER_ID)
* meter: rec.values.'8181110601NN'.serial
* maker: rec.values.'8181110601NN'.maker,
* lastSeen: rec.values.'8181110601NN'.'010000090B00' (SML_CODES.CURRENT_UTC)
* type: rec.values.'8181110601NN'.type,
* visible: -- depends from record type visible/active --
* active: -- depends from record type visible/active --,
* serverId: rec.srv

## Response Gateway Status (GetProcParameterRequest)

```javascript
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
```

## Response IP-T Configuration (GetProcParameterRequest)

```javascript
{
    "cmd": "update",
    "channel": "GetProcParameterRequest",
    "section": "81490D0700FF",
    "rec": {
        "srv": "00:15:3b:02:17:74",
        "gw": "f72f7307-40e6-483b-8106-115290f8f1fe",
        "values": {
            "0080800003FF": false,
            "0080800004FF": {},
            "814827320601": 1,
            "814831320201": 3,
            "81490D070001": {
                "814917070001": "192.168.1.21",
                "814919070001": 26862,
                "81491A070001": 26862,
                "8149633C0101": "LSMTest3",
                "8149633C0201": "LSMTest3",
                "idx": 1
            },
            "81490D070002": {
                "814917070002": "192.168.1.21",
                "814919070002": 26862,
                "81491A070002": 26863,
                "8149633C0102": "LSMTest3",
                "8149633C0202": "LSMTest3",
                "idx": 2
            },
            "idx": 255
        }
    }
}
```

## Response Firmware Versions (GetProcParameterRequest)

```javascript
{
    "cmd": "update",
    "channel": "GetProcParameterRequest",
    "section": "8181C78201FF",
    "rec": {
        "srv": "00:15:3b:01:ec:46",
        "gw": "2c0fc607-95d6-4843-a8d5-fec087780447",
        "values": {
            "8181C78202FF": "8181c78253ff",
            "8181C78203FF": "EMH",
            "8181C78204FF": "0500153b01ec46",
            "8181C78206FF": {
                "8181C7820701": {
                    "818100020000": "MILLNIUEM-FALCON-1.407_14232___11X022a",
                    "8181C78208FF": "CURRENT VERSION",
                    "8181C7820EFF": true,
                    "idx": 1
                },
                "8181C7820702": {
                    "818100020000": "MILLNIUEM-FALCON-1.405_14020002__X022a",
                    "8181C78208FF": "FACTORY VERSION",
                    "8181C7820EFF": false,
                    "idx": 2
                },
                "8181C7820703": {
                    "818100020000": "MILLNIUEM-FALCON-1.407_14232___11X022a",
                    "8181C78208FF": "INSTALLATION [0]",
                    "8181C7820EFF": true,
                    "idx": 3
                },
                "8181C7820704": {
                    "818100020000": "MILLNIUEM-FALCON-1.406_14132___18X022e",
                    "8181C78208FF": "INSTALLATION [1]",
                    "8181C7820EFF": false,
                    "idx": 4
                },
                "8181C7820705": {
                    "818100020000": "2.6.20.7 (#1 Fri Mar 30 12:25:42 CEST 2018)",
                    "8181C78208FF": "KERNEL",
                    "8181C7820EFF": true,
                    "idx": 5
                }
            },
            "8181C78209FF": {
                "8181C7820A01": "VMET-1KW-221-1F0",
                "8181C7820A02": "3894517"
            }
        }
    }
}
```

## Response Memory/Storage Usage (GetProcParameterRequest)

```javascript
{
    "cmd": "update",
    "channel": "GetProcParameterRequest",
    "section": "0080800010FF",
    "rec": {
        "srv": "00:15:3b:02:23:b3",
        "gw": "ec563e58-f0d6-4d6a-8a13-63f639f6c9a7",
        "values": {
            "0080800011FF": 40,
            "0080800012FF": 0
        }
    }
}
```

## Response wireless M-Bus Configuration (GetProcParameterRequest)

```json
{
    "cmd": "modify",
    "channel": "config.gateway",
    "key": [ "bd065994-fe7b-4985-b2ab-d9d64082ecfe" ],
    "value": { "mbus": "" }
}
{
    "cmd": "update",
    "channel": "GetProcParameterRequest",
    "section": "81060F0600FF",
    "rec": {
        "srv": "00:15:3b:02:29:7e",
        "gw": "bd065994-fe7b-4985-b2ab-d9d64082ecfe",
        "values": {
            "810600000100": "RC1180-MBUS3",
            "810600000300": "a815927472040131",
            "810600020000": "3.08",
            "8106000203FF": "2.00"
        }
    }
}
```

## Response IEC Configuration (GetProcParameterRequest)

```javascript
{
    "cmd": "update",
    "channel": "GetProcParameterRequest",
    "section": "8181C79300FF",
    "rec": {
        "srv": "00:15:3b:01:ec:46",
        "gw": "2c0fc607-95d6-4843-a8d5-fec087780447",
        "values": {
            "8181C79301FF": true,
            "8181C79302FF": 60,
            "8181C79303FF": 3,
            "8181C79304FF": 200,
            "8181C79305FF": 5000,
            "8181C79306FF": 10240,
            "8181C79308FF": 2,
            "8181C79309FF": [
                {
                    "8181C7930AFF": "04045057",
                    "8181C7930BFF": 9600,
                    "8181C7930CFF": "04045057",
                    "nr": 1
                },
                {
                    "8181C7930AFF": "04365663",
                    "8181C7930BFF": 300,
                    "8181C7930CFF": "04365663",
                    "nr": 2
                }
            ],
            "8181C79310FF": true
        }
    }
}
```

## Response Access Rights (GetProcParameterRequest)

"818181640106" is the meter ID.

```javascript
{
    "cmd": "update",
    "channel": "GetProcParameterRequest",
    "section": "81818160FFFF",
    "rec": {
        "srv": "00:15:3b:02:29:80",
        "gw": "95e1fd79-21ee-4d58-9dbf-db93f41e3946",
        "values": {
            "010000090B00": "2020-02-08 18:58:53.59297100",
            "810060050000": 7,
            "818181640106": "01e61e29436587bf03",
            "8181C78201FF": 7,
            "8181C78600FF": 7,
            "8181C78610FF": 7,
            "8181C78611FF": 7,
            "8181C78612FF": 7,
            "8181C78613FF": 7,
            "8181C78614FF": 7,
            "8181C78615FF": 7,
            "8181C78616FF": 7,
            "8181C78617FF": 7,
            "8181C7861801": 3,
            "8181C7861802": 6,
            "8181C7861803": 7,
            "8181C7861804": 7,
            "8181C7861805": 7,
            "8181C7861806": 7,
            "8181C7861807": 7,
            "8181C7861808": 7,
            "8181C7861809": 7,
            "8181C786180A": 7,
            "8181C78618FF": 7,
            "8181C78620FF": 7,
            "8181C789E1FF": 7,
            "8181C78A01FF": 7,
            "990000000003": 7
        }
    }
}
```

The value for access rights is 0 up to 7:

| execute (X)  | write (W) | read (R) | value |
| ------------ | --------- | -------- | ----- |
| 0            | 0         | X        | 1     |
| 0            | X         | 0        | 2     |
| 0            | X         | X        | 3     |
| X            | 0         | 0        | 4     |
| X            | 0         | X        | 5     |
| X            | X         | 0        | 6     |
| X            | X         | X        | 7     |
