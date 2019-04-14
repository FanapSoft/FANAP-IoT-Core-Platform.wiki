# Example for using platform

Define and using AC controller device. 

## Get Token
Login and get token from `HOST/user/token` in browser. Use the token as value for `userToken` key for all API calls

## Add DeviceType
Define a new devicetype `HOST/devicetype`
```javascript
{
"name":"AC Ctrl Device",
"encryptionEnabled":false,
"description":"Fictional Cool AC Controller!",
"attributeTypes": [
    {"name":"target_temperature", "type":"Number"},
    {"name":"current_temperature", "type":"Number"},
    {"name":"fan", "type":["OFF", "LOW", "MEDIUM", "HIGH"]},
    {"name":"set_state", "type":["OFF","COOLING","HEATING"]},
    {"name":"state", "type":["OFF","COOLING","HEATING"]},
    {"name":"location", "type":"String"},
    {"name":"brand", "type":"String"}
]}
```

Get `devicetype_id` from response:

```javascript
{
    "timestamp": 1552012968,
    "message": {
        "statusCode": "MNC-M000",
        "statusText": "Success!"
    },
    "data": {
        "id": "DT9e9a479ab81b4354"
    }
}
```

## Add Device-Role
Define `device-role` for newly defined devicetype using `HOST/role`. For example here `location` and `brand` fields are device attributes.

```javascript
{
"name":"device",
"deviceTypeId":"DT9e9a479ab81b4354",
"description":"Role for device",
"attributePermissions":[
    {"attributeTypeName":"target_temperature", "permission":"RW"},
    {"attributeTypeName":"current_temperature", "permission":"RW"},
    {"attributeTypeName":"fan", "permission":"RW"},
    {"attributeTypeName":"set_state", "permission":"RW"},
    {"attributeTypeName":"state", "permission":"RW"},
    {"attributeTypeName":"location", "permission":"N"},
    {"attributeTypeName":"brand", "permission":"N"}
]
}
```

## Add a Device
Add a new device in `HOST/device`

```javascript
{
"name":"AC-Room1",
"label":"Controller-V1",
"pushURL":"http://YOUR-PUSHURL-HOST/callback/${DEVICE_ID}/${TIMESTAMP}",
"deviceTypeId":"DT9e9a479ab81b4354"
}
```
Successful response contains `device_id` and encryption key

```javascript
{
"timestamp": 1552012977,
"message": {
    "statusCode": "MNC-M000",
    "statusText": "Success!"
},
"data": {
    "id": "DIaa45678aeb7a94a28",
    "encryptionKey": "8e34548c97ea445345828c39a4",
    "deviceToken": "DTK95cc834534fda79aeef3426e04ea4fc965"
}
}
```
## Read Device Data
Get last device data snapshot from `HOST/deviceData/{DEVICE_ID}`

Response for current device `HOST/deviceData/DIaa45678aeb7a94a28`:
```javascript

{
    "timestamp": 1552012980,
    "message": {
        "statusCode": "MNC-M000",
        "statusText": "Success!"
    },
    "data": {
        "attributes": [
            {
                "name": "target_temperature",
                "value": null
            },
            {
                "name": "current_temperature",
                "value": null
            },
            {
                "name": "fan",
                "value": null
            },
            {
                "name": "set_state",
                "value": null
            },
            {
                "name": "state",
                "value": null
            },
            {
                "name": "location",
                "value": null
            },
            {
                "name": "brand",
                "value": null
            }
        ]
    }
}
```
## Device Data
For sending data to the device use `HOST/deviceData/todevice/{DEVICE_ID}`. For updating device attributes use 
`HOST/deviceData/{DEVICE_ID}`.

Update device fields (transmit over MQTT):
```javascript
POST: HOST/deviceData/todevice/DIaa45678aeb7a94a28
{
"attributes": [ 
   {"name":"fan",  "value":"HIGH"}, 
   {"name":"target_temperature", "value":22}
]}
```

Update device attributes: 
```javascript
POST: HOST/deviceData/todevice/DIaa45678aeb7a94a28
{
"attributes": [ 
   {"name":"location",  "value":"Room-1"}, 
   {"name":"brand", "value":"GoodAirCo!"}
]}
```

## Packets Over MQTT
Format of data (when encryption is off) for platform-to-device:
```javascript
Topic: /DIa96846aeb7a94a28/p2d
{"DeviceName": "AC-Room1", "TimeStamp": 1552012998, "data": [{"fan": "HIGH", "target_temperature": 22}]
```

Format of device data (to platform):
```javascript
Topic: /DIa96846aeb7a94a28/d2p
{"DeviceName": "AC-Room1", "TimeStamp": 1552013000, "data": [{"fan": "HIGH", "current_temperature": 31}]
```
