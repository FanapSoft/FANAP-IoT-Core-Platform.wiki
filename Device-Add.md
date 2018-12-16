You can add a new device by using this service. (As mentioned before, after [creating a deviceType](#1-DeviceType), you have to [add a device role](#3-Role), then you can create a new device from that deviceType.)

**JSON Structure**

```javascript
url: ../device
method: POST
header: {userToken , timeStamp}

Parameters:
        "name":"",
        "label":"",
        "deviceTypeId":"",
        "serialNumber":"",
        "pushURL":"",
        "[attributeValues]":[
		{
			"name":"",
			"value":""
		}
	]

Response:
{
	"timeStamp":"",
	"message":{
		"statusCode":"",
		"statusText":""
	},
	"data":{
		"id":"",
		"encryptionKey":"",
		"deviceToken":"",
	}
}
```

**Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  name               | String        |  Required         |
| 2  |  label              | String        |  Optional         |
| 3  | deviceTypeId        | String        |   Required        |
| 4  |  serialNumber       |String         | Optional-Duplicate value is allowed          |
| 5  |  pushURL            |url            | Optional          |

**Output Parameters**

| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        | Required          |
|    |  statusText          | String        | Required          |
| 3  |  data                |               |                   | 
|    |  id                  | String        | Required          |  
|    |  encryptionKey       | String        | Required          |  
|    |  deviceToken         | String        | Required          |  


**Exceptions**

| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Device is already available |
| 4  |     Time Out   |
| 5  |   Access Denied           | 
