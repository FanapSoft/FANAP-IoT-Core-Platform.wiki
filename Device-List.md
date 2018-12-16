This service lists both the devices in your sandbox and the devices which are granted to you based on a specific role. You can filter these two kinds of devices with “isOwned” parameter. If it’s "true", it shows only the devices in your sandbox, but if it is initialized with "false" value, it shows only the devices that are granted to you. By default, it shows all devices.
 
**JSON Structure**

```javascript
url: ../device
method:GET
header: {userToken , timeStamp}

Parameters:
	"name":"",
	"sortBy":"",
	"pageNumber":"",
	"pageSize":"",
    "isOwned":""
    
Response:
{
	"timeStamp":"",
	"message":{
		"statusCode":"",
		"statusText":""
	},
	"data":{
            "[devices]":[{
		"id":"",
        "name": "",
        "isOwned": ""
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
| 5  |  isOwned           | Boolean        |   Optional     |


**Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        | Required          |
|  3 |  data                |               |                   |
|    |  devicetypes         |               |                   | 
|    |  id                  | String        | Required          |  
|    |  name                | String        | Required          | 
|    |  isOwned             | Boolean        | Required        |


**Exceptions**

| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Numbers Exceeded |
| 4  |     Time Out   |
| 5  |   Access Denied         | 
