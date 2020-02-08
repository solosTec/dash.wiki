# Requests
## Subscribe Meter Configuration Data 

```javascript
{
    "cmd": "subscribe",
    "channel": "config.meter"
}
```

## Modify/Update Meter Configuration Data 

```javascript
{
    "cmd": "modify",
    "channel": "config.meter",
    "rec": {
        "key": [ "be0c2134-d487-44a6-99cf-ed0720843ebf" ],
        "data": {
            "ident": "01-a815-74314504-01-02",
            "code": "CH000001916213232723700000000000004453174",
            "maker": "EMH",
            "vFirmware": "",
            "vParam": "",
            "factoryNr": "",
            "item": "",
            "mClass": "A2"
        }
    }
}
```

## Request current data record

```javascript
{
    "cmd": "com:sml",
    "msgType": "GetListRequest",
    "channel": "990000000003",
    "gw": [ "95e1fd79-21ee-4d58-9dbf-db93f41e3946" ],
    "params": { "meter": "01-e61e-57140621-36-03" }
}
```

## Request meter parameters

```javascript
{
    "cmd": "com:sml",
    "msgType": "GetProcParameterRequest",
    "channel": "8181C78600FF",
    "gw": [ "95e1fd79-21ee-4d58-9dbf-db93f41e3946" ],
    "params": { "meter": "01-e61e-57140621-36-03" }
}
```

## Request push parameters

```javascript
{
    "cmd": "com:sml",
    "msgType": "GetProcParameterRequest",
    "channel": "8181C78A01FF",
    "gw": [ "95e1fd79-21ee-4d58-9dbf-db93f41e3946" ],
    "params": { "meter": "01-e61e-57140621-36-03" }
}
```

## Request profile parameters (data mirror)

```javascript
{
    "cmd": "com:sml",
    "msgType": "GetProcParameterRequest",
    "channel": "8181C78620FF",
    "gw": [ "95e1fd79-21ee-4d58-9dbf-db93f41e3946" ],
    "params": { "meter": "01-e61e-57140621-36-03" }
}
```

# Response
Note: Operational inserts don't contain a **load** message.

## Bulk Loading of Meter Configuration Data 

```javascript
{
    "cmd": "load",
    "channel": "config.meter",
    "show": true
}
{
    "cmd": "insert",
    "channel": "config.meter",
    "rec": {
        "key": { "pk": "77f56ce3-eb5d-4aec-8bb3-16fe7087b260" },
        "data": {
            "code": "CH00000961781351122542200000000000021061457",
            "factoryNr": "",
            "gen": 3,
            "gw": "31cad258-45f1-4b1d-b131-8a55eb671bb1",
            "ident": "01-e61e-57140621-36-03",
            "item": "",
            "mClass": "+++",
            "maker": "SOL",
            "meter": "21061457",
            "online": 1,
            "serverId": "0500FFB04B94F8",
            "tom": "2020-01-19 17:41:12.00000000",
            "vFirmware": "",
            "vParam": ""
        }
    }
}
```

Update load level in percent (%)

```javascript
{
    "cmd": "load",
    "channel": "config.meter",
    "level": 91
}
```

## Modify Response 

A modify response contains only data that really changed.

```javascript
{
    "cmd": "modify",
    "channel": "config.meter",
    "key": [ "be0c2134-d487-44a6-99cf-ed0720843ebf" ],
    "value": { "mClass": "A2" }
}
```

## Receive current data record

```javascript
{
    "cmd": "update",
    "channel": "GetListRequest",
    "section": "990000000003",
    "rec": {
        "srv": "01-e61e-57140621-36-03",
        "gw": "95e1fd79-21ee-4d58-9dbf-db93f41e3946",
        "values": {
            "abortOnError": 0,
            "actGatewayTime": 125682095,
            "actSensorTime": null,
            "code": 1793,
            "crc16": 62893,
            "groupNo": 1,
            "listSignature": null,
            "pk": "00000000-0000-0000-0000-000000000000",
            "values": {
                "0000600101FF": {
                    "raw": "e61e571406213603",
                    "scaler": 0,
                    "status": null,
                    "unit": 0,
                    "valTime": null,
                    "value": "e61e571406213603"
                },
                "0000616100FF": {
                    "raw": 0,
                    "scaler": 0,
                    "status": null,
                    "unit": 0,
                    "valTime": null,
                    "value": 0
                },
                "070003010001": {
                    "raw": 1631963,
                    "scaler": -2,
                    "status": null,
                    "unit": 13,
                    "valTime": null,
                    "value": "16319.63"
                },
                "0700030100FF": {
                    "raw": 1631963,
                    "scaler": -2,
                    "status": null,
                    "unit": 13,
                    "valTime": null,
                    "value": "16319.63"
                },
                "8181C78203FF": {
                    "raw": "475746",
                    "scaler": 0,
                    "status": null,
                    "unit": 0,
                    "valTime": null,
                    "value": "SOL"
                }
            }
        }
    }
}
```

## Receive meter parameters

```javascript
{
    "cmd": "update",
    "channel": "GetProcParameterRequest",
    "section": "8181C78600FF",
    "rec": {
        "srv": "01-e61e-57140621-36-03",
        "gw": "95e1fd79-21ee-4d58-9dbf-db93f41e3946",
        "values": {
            "010000090B00": "2020-02-08 20:42:59.42917700",
            "810060050000": "00",
            "8181613C01FF": null,
            "8181613C02FF": null,
            "8181C78202FF": "",
            "8181C78203FF": "SOL",
            "8181C78204FF": "01e61e571406213603",
            "8181C78205FF": null,
            "8181C78601FF": 4352,
            "8181C78602FF": 60000,
            "8181C78603FF": ""
        }
    }
}
```

## Receive push parameters

```javascript
{
    "cmd": "update",
    "channel": "GetProcParameterRequest",
    "section": "8181C78A01FF",
    "rec": {
        "srv": "01-e61e-57140621-36-03",
        "gw": "95e1fd79-21ee-4d58-9dbf-db93f41e3946",
        "values": {
            "8181C78A0101": {
                "8147170700FF": "e360",
                "8149000010FF": "8181c78a21ff",
                "8181C78A02FF": 3600,
                "8181C78A03FF": 0,
                "8181C78A04FF": {
                    "8181C78A04FF": "8181c78a42ff",
                    "8181C78A81FF": "01e61e571406213603",
                    "8181C78A82FF": null,
                    "8181C78A83FF": "8181c78612ff"
                }
            }
        }
    }
}
```

## Receive profile parameters (data mirror)

```javascript
{
    "cmd": "update",
    "channel": "GetProcParameterRequest",
    "section": "8181C78620FF",
    "rec": {
        "srv": "01-e61e-57140621-36-03",
        "gw": "95e1fd79-21ee-4d58-9dbf-db93f41e3946",
        "values": {
            "8181C7862001": {
                "8181C78621FF": true,
                "8181C78622FF": 100,
                "8181C78781FF": 0,
                "8181C78A23FF": {
                    "8181C78A2301": "0700030100ff",
                    "8181C78A2302": "070003010001"
                },
                "8181C78A83FF": "8181c78612ff"
            }
        }
    }
}
```

