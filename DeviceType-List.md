This service shows a list of all deviceTypes in your sandbox. You can also find a certain deviceType by searching its name. This service also has pagination ability. 

###### **JSON Structure**

```javascript
url: ../devicetype
method:GET
header: {userToken , timeStamp}

Parameters:
	"name":"",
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
		"[deviceTypes]":[{
			"id":"",
			"name":""
		}]
	}
}
```

**Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  name               | String        |  Optional         |
| 2  |  sortBy             | String        |  Optional         |
| 3  |  pageNumber         | Number        |  Optional - Default Value: 0    |
| 4  |  pageSize           | Number        |  Optional - Default Value: 20     |



**Output Parameters**

| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        | Required          |
| 3  |  devicetypes         |               |                   | 
|    |  id                  | String        | Required          |  
|    |  name                | String        | Required          | 


**Exceptions**

| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Numbers Exceeded |
| 4  |     Time Out   |
| 5  |   Access Denied           | 



