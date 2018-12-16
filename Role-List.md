This service shows a list of roles in your sandbox. It includes both user roles and device roles.
 
**JSON Structure**

```javascript
url: ../role
method: GET
header: {userToken , timeStamp}
parameters:
	"name":"",
    "deviceTypeId":"",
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
	           "id":"",
               "name": "",
               "deviceTypeName": "",
               "deviceTypeId": ""
            }]
	}
}
```

**Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  name               | String        |  Optional         |
| 2  |  sortBy             | String        |  Optional         |
| 3  |  deviceTypeId       | String        |  Optional        |
| 4  |  pageNumber         | Number        |  Optional - Default Value: 0   |
| 5  |  pageSize           | Number        |  Optional - Default Value: 20    |

**Output Parameters**

| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        | Required          |
|  3 |  data                |               |                   |
|    |  role                |               |                   | 
|    |  id                  | String        | Required          |  
|    |  name                | String        | Required          |
|    |  deviceTypeName      | String        | Required          |
|    |  deviceTypeId        | String        | Required          |

**Exceptions**

| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Numbers Exceeded |
| 4  |     Time Out   |
| 5  |   Access Denied     | 