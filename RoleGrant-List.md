This service shows a list of granted roles. You can also find a granted role by its name. Pagination is available in this service. 
 
**JSON Structure**

```javascript
url: ../role/grant
method: GET
header: {userToken , timeStamp}

parameters:
        "deviceId":"",
        "username":"",
        "roleId":"",
        "sortBy":"", 
        "pageNumber":"",
        "pageSize":""


Response:
{
	"timeStamp":"",
	"message":{
		"statusCode":"",
		"statusText":""
	},
	"data":{
            "[roles]":[{
               "deviceTypeName": "",
               "deviceTypeId": "",
               "deviceName":"",
               "deviceId":"",
               "roleName":"",
               "roleId":"",
               "username":"",  
               "userid":""
            }]
	}
}
```

**Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  deviceId           | String        |  Optional         |
| 2  |  username           | String        |  Optional         |
| 3  |  sortBy             | String        |  Optional         |
| 4  |  deviceTypeId       | String        |  Optional        |
| 5  |  pageNumber         | Number        |  Optional - Default Value: 0   |
| 6  |  pageSize           | Number        |  Optional - Default Value: 20    |

**Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    |  statusCode          | String        |  Required         |
|    |  statusText          | String        | Required          |
|  3 |  data                |               |                   |
|    |  roles                |               |                   | 
|    |  deviceTypeName      | String        | Required          |  
|    |  deviceTypeId        | String        | Required          |  
|    |  deviceName          | String        | Required          |  
|    |  deviceId            | String        | Required          |  
|    |  roleName            | String        | Required          |  
|    |  roleId              | String        | Required          |  
|    |  username            | String        | Required          |  
|    |  userid              | String        | Required          |  

**Exceptions**

| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Numbers Exceeded |
| 4  |     Time Out   |
| 5  |   Access Denied           | 

