This service updates the role fields. It is provided for both user role and device role. Their difference is that in device role, you're not allowed to change the name of the role. 

**JSON Structure**

```javascript
url: ../role/{roleId}
method: PUT
header: {userToken , timeStamp}

parameters:
    "forceUpdate":"", 
    "name":"", 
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
| 1  |  roleId             | String        |   Required        |
| 2  |  forceUpdate*        | Boolean       |  Optional - Default Value: false|
| 3  |  name**               | String        |  Optional         |
| 4  | description         | String        |  Optional         |
| 5  | attributePermissions|               |                   |
|    |  attributeTypeName  | String         | Optional         |
|    |  permission         | String         | Optional         |

Notice that: 
***ForceUpdate:** The default value of “forceUpdate” is “false”. This means if the role is granted to other users, updating a role is not allowed. But if its “true” it will update the role for all granted users.
****name:** The user role name in the device scope must be unique.


**Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        |  Required         |
| 3  |  data                |               |                   | 
|    |  id                  | String        | Required          |  

**Exceptions**

| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Role has already granted to users |
| 4  |     Time Out   |
| 5  |   Access Denied           | 
