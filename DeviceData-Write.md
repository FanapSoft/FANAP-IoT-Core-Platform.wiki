By using this service you can write on the data fields of a device (only the metadata). If you are the owner of the sandbox (the device creator), you can write on all the metadata of the device. Those users who have RW permission on a field can also write on the field. 
  
**JSON Structure**

```javascript
url: ../deviceData/{deviceId}
method: POST 
header: {userToken , timeStamp}

parameters: 
     "[attributes]":[{
         "name":"",
         "value":""
     }]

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
| 1  |  deviceId           | String        | Required          |
| 2  |  attributes         |               |                   |
|    |  name               |String         | Required          |
|    |  value              |String         | Required          |

**Output Parameters**

| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        | Required          |
| 2  |  message             |               |                   |
|    | statusCode           | String        | Required          |
|    |  statusText          | String        | Required          |
| 3  |  data                | Array         | Required          | 

 **Exceptions**

| #  |                    Description                  |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  |     Time Out   |
| 4  |   Access Denied           | 

