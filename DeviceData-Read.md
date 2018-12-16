This service enables you to read the data of a device (based on your role and its permissions)
  
**JSON Structure**

```javascript
url: ../deviceData/{deviceId}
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
		"[attributes]":[{
			"name":"",
			"value":""
		}]
	}
}
```

**Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  deviceId           | String        | Required          |


 ###### **Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        | Required          |
| 2  |  message             |               |                   |
|    | statusCode           | String        | Required          |
|    |  statusText          | String        | Required          |
| 3  |  data                | Array         | Required          | 
|    |  attributes         |               |                    |
|    |  name               |String         | Required           |
|    |  value              |String         | Required           |

**Exceptions**

| #  |                    Description                |
| -- | ----------------------------------------------| 
| 1  |  Syntax Error   								 |
| 2  | Parameter Error                               |
| 3  |     Time Out                                  |
| 4  |   Access Denied                               | 

