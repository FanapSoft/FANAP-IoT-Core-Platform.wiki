This service adds a new deviceType.

**JSON Structure**

```javascript
url: ../devicetype
method:POST
header: {userToken , timeStamp}

Parameters:
    "name":"",
	"encryptionEnabled":"true/false",
	"description":"",
	"[attributeTypes]":[
		{"name":"", "type":"Boolean/Number/String"},
		{"name":"", "type":["enum1","enum2","enum3"]}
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

**Input Parameters**

| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  name               | String        |  Required         |
| 2  |  encryptionEnabled  | Boolean       |  Required         |
| 3  | description         | String        |   Optional        |
| 4  |  attributeTypes     |Array          | Required          |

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
| 3  | DeviceType already exists |
| 4  |     Time Out   |
| 5  |   Access Denied           | 
