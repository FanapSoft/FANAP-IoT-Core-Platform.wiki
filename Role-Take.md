This service takes a role from a user on a specific device.
 
**JSON Structure**

```javascript
url: ../role/take
method: POST
header: {userToken , timeStamp}

parameters:
    "roleId":"",
	"username":"",
	"deviceId":""

Response:
{
	"timeStamp":"",
	"message":{
		"statusCode":"",
		"statusText":""
	},
	"data":{
	}
} 
```
**Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  roleId               | String        |  Required         |
| 2  |  username             | String        |  Required         |
| 3  |  deviceId             | String        |  Required         |

**Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        | Required          |
| 3  |  data                |               |                   | 

**Exceptions**

| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | User not found |
| 4  | Role for Device not found|
| 5  | DeviceID not found |
| 6  | Role is not granted to user |
| 7  |     Time Out   |
| 8  |   Access Denied           | 
