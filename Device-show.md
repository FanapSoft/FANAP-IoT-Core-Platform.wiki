You can show a device specifications with this service.

**JSON Structure**

```javascript
url: ../device/{deviceId}
method: GET (show)
header: {userToken , timeStamp} 
Response:
{
	"timeStamp":"",
	"message":{
		"statusCode":"",
		"statusText":""
	},
	"data":{
		"id":"",
		"name":"",
		"deviceTypeId":"",
		"deviceTypeName":"",
		"serialNumber":"",
		"encryptionKey":"",
		"deviceToken":"",
		"pushURL":""
	}
}
```

**Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  id               | String        |  Required         |


**Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        | Required          |
| 3  |  data                |               |                   | 
|    |  id                  | String        | Required          |  
|    |  name                | String        | Required          |  
|    |  deviceTypeId        | String        | Required          |  
|    |  deviceTypeName      | String        | Required          |  
|    |  serialNumber        | String        | Required          |  
|    |  encryptionKey       | String        | Required          |  
|    |  deviceToken         | String        | Required          |  


**Exceptions**

| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Device Not Found |
| 4  |     Time Out   |
| 5  |   Access Denied           | 


