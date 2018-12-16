This service deletes a role. It’s been provided only for user role and device role can’t be deleted. 

**JSON Structure**

```javascript
url: ../role/{roleId}
method: DELETE
header: {userToken , timeStamp}

Parameters:
       "forceDelete":"", 
Response:
{
	"timeStamp":"",
	"message":{
		"statusCode":"",
		"statusText":""
	},
	"data":{
		"id":"",
	}
}
```

**Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  id               | String        |  Required         |
| 2  |  forceDelete*      | Boolean       |  Optional         |

***forceDelete:** The default value of “forceDelete” is “false”. This means if the role is granted to other users, deleting a role is not allowed. But if its “true” it will be deleted anyway.

**Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        | Required          |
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
