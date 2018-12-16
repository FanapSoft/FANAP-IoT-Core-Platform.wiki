This service shows the role specifications. It's provided for both user role and device role.
 
**JSON Structure**

```javascript
url: ../role/{roleId}
method: GET
header: {userToken , timeStamp}

Response:
{
	"timeStamp":"",
	"message":{
		"statusCode":"",
		"statusText":""
	},
	"data":{
		"name":"",
		"description":"",
		"deviceTypeId":"",
		"[attributePermissions]":[{
			"attributeTypeName":"",
			"permission":""
		}]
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
|    |  name                | String        | Required          |  
|    |  description         | String        | Required          |  
|    |  deviceTypeId        | String        | Required          |  
|    |  attributePermissions|               |                   |  
|    |  attributeTypeName   | String        | Required          |  
|    |  permission          | String        | Required          |  

**Exceptions**

| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Role not found|
| 4  |     Time Out   |
| 5  |   Access Denied           | 

