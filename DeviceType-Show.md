This service shows a deviceType specifications. 

**JSON Structure**

```javascript
url: ../devicetype/{devicetypeId}
method:GET
header: {userToken , timeStamp}

Response:
{
	"timeStamp":"",
	"message":{
		"statusCode":"",
		"statusText":""
	},
	"data":{
		"id":"",
		"name":"",
		"encrypted":"true/false",
		"description":"",
		"[attributeTypes]":[
			{"name":"", "type":"Boolean/Number/String"},
			{"name":"", "type":["enum1","enum2","enum3"]}
		]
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
|    |  statusCode          | String        |  Required         |
|    |  statusText          | String        |  Required         |
| 3  |  data                |               |                   | 
|    |  id                  | String        | Required          |
|    |  name                | String        | Required          |   
|    |  encrypted           | boolean       | Required          | 
|    |  description         | String        | Required          | 
|    |  attributeTypes      | Array         | Required          | 

**Exceptions**

| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | DeviceType not Found |
| 4  |     Time Out   |
| 5  |   Access Denied           | 
