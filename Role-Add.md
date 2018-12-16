This service adds both a user role and a device role. Notice that in adding a device role you have to name it only “device” and attributes can have RW or N permissions.
 
**JSON Structure**

```javascript
url: ../role
method: POST
header: {userToken , timeStamp}

parameters:
    "name":"",
	"deviceTypeId":"",
	"description":"",
	"[attributePermissions]":[
		{"attributeTypeName":"","permission":""},
		{"attributeTypeName":"","permission":""}
	]

Response:
{
	"timeStamp":"",
	"message":{
		"statusCode":"",
		"statusText":""
	},
	"data":{
		"id":""
	}
}  
```


**Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  name               | String        |  Required         |
| 2  |  deviceTypeId       | String        |  Required         |
| 3  | description        | String        |   Optional        |
| 4  |  attributePermissions  |               |                |
|  |  attributeTypeName |String         | Optional          |
|  |  permission        |String         | Optional          |

**Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        | Required         |
|    |  statusText          | String        | Required          |
| 3  |  data                |               |                   | 
|    |  id                  | String        | Required          |  

**Exceptions**

| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | RoleName for DeviceType already exists|
| 4  |     Time Out   |
| 5  |   Access Denied           | 
