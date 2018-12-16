By using this service, you can delete a deviceType. You can delete a deviceType only if there is no device created based on it. Otherwise, it will give you an exception. (Device is in use)

**JSON Structure**

```javascript
url: ../devicetype/{devicetypeId} 
method:DELETE 
header: {userToken , timeStamp}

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


**Exceptions**


| #  | Description  |     
| -- | ------------  | 
| 1  |  Syntax Error        | 
| 2  |     Parameter Error    | 
| 3  |   DeviceType not Found   | 
| 4  |  Device is in use    | 
| 5  |   Time Out   |    
| 6  |    Access Denied   |     