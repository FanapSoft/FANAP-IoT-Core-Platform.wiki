In Role granting, a specific role of a specific device is granted to a user. This means that the user accesses the device with the defined permissions in the role. In other words, the pair of device-role can granted to a user that is not the owner of the device. We let the user access the device (device twin) based on the defined pattern in his role. 
This service is only provided for the user role.

 **JSON Structure**

```javascript
url: ../role/grant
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
| 3  | Role for Device not found|
| 3  | DeviceID not found |
| 4  |     Time Out   |
| 5  |   Access Denied           | 
