  # Fanap IoT Core Platform

  ## Overview
Fanap IoT Core platform is an open-source IoT platform that is designed to manage hardwares and devices which are connected to IoT ecosystem. 

Fanap IoT Core Platform main features are:
 ##### 1- Device Management
Device management functionality makes it easy to define and register devices and remotely manage  devices at scale.
 ##### 2- Data Management
Data management functionality Provides data storage, data transfer between devices and managing communications.
 ##### 3- Access Management
Access management functionality defines different access patterns for users and manage them.

  ## How to Use
   ![N|Solid](http://s9.picofile.com/file/8345524968/process.PNG)
   
   
**If you are the owner of the sandbox:**
1- First you should define a deviceType. 
2- Then a device role which indicates the access pattern to data fields of the real device should be defined. 
3- You should register the real device in Fanap IoT Core Platform by creating the device module.
4- After device definition, data transfer between the real device and the platform will be available through mqtt broker. 

**If a non-owner of a device wants to access it:**
1- A user role should be defined for a deviceType.
2- Then the defined role for a device can be granted to a user. (You grant the device-role pair to a user)
3- The user can transfer data to device based on the role that was granted to him.

  ## Definitions
  
  - **Sandbox :** Each user has their own isolated environment that can define their intended modules (including “deviceType”, “device” or “role”) there and do CRUD functions (Create, Read, Update, Delete) on them. 
  - **Device Twin :** Device twin is a JSON document used to store and retrieve current state information for a device. This information is divided to two parts; “data” and “metadata”. The difference between data and metadata is the device accessibility to them. Those information which "device role" has RW (Read/Write) permission on them are “data” and those which the device has N (None) permission on them are “metadata”. User can only write on the metadata in device shadow. If he wants to change the device shadow information, he should first send his desired data to the real device and then the real device will update the device shadow.
  - **DeviceType :** DeviceType is a template for a device structure. It identifies the data structure of a device and encryption ability of data transfer in a device. 
  - **Role :** We have two kinds of role:
    ###### **- User Role**
    User role identifies the access pattern of a user to a device. It has been created based on the attributeTypes which were defined in the deviceType. (Permissions are R, W, RW and N)
    ###### **- Device Role**
    Device role identifies the accessibility of a real device to the information in device twin. The attributeType with RW permission is a data. Which means that the device with this role has RW access on it. 
   The “Device Role” is created when a deviceType is defined; but at first all the attributeTypes has N (None) access. In order to change these permissions you have to update the “Device role”.

  - **Device :**
Device is a virtual entity of a real device and it should be created based on the deviceType.
  - **Role Granting :** 
 In Role granting a specific role of a specific device is granted to a user. This means that the user access the device with the defined permissions in the role. In other words, the pair of device-role can granted to a user that is not the owner of the device. We let the user to access the device (device twin) based on the defined pattern in the role. 
- **DeviceData :**
It refers to data transfer between the user and the device. Each user who owns a sandbox or access a device based on a specific role on a device, can transfer data to device. 

## Services

### 1-DeviceType
 
DeviceType is a device template that defines the data structure and encryption ability for a device.
You can List (and find), Show, Add and Delete deviceTypes in IoT platform. 

**1.1. DeviceType Add**
This service add a new deviceType.
###### **JSON Structure**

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

###### **Input Parameters**

| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  name               | String        |  Required         |
| 2  |  encryptionEnabled  | Boolean       |  Required         |
| 3  | description         | String        |   Optional        |
| 4  |  attributeTypes     |Array          | Required          |


###### **Output Parameters**

| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        | Required          |
| 3  |  data                |               |                   | 
|    |  id                  | String        | Required          |  


###### **Exceptions**


| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | DeviceType already exists |
| 4  |     Time Out   |
| 5  |   Access Denied           | 


**1.2. DeviceType Show**
This service shows a deviceType specifications. 
###### **JSON Structure**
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


###### **Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  id               | String        |  Required         |




 ###### **Output Parameters**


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

###### **Exceptions**


| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | DeviceType not Found |
| 4  |     Time Out   |
| 5  |   Access Denied           | 



**1.3. DeviceType List** 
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

 ###### **Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  name               | String        |  Optional         |
| 2  |  sortBy             | String        |  Optional         |
| 3  |  pageNumber         | Number        |  Optional - Default Value: 0    |
| 4  |  pageSize           | Number        |  Optional - Default Value: 20     |



 ###### **Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        | Required          |
| 3  |  devicetypes         |               |                   | 
|    |  id                  | String        | Required          |  
|    |  name                | String        | Required          | 


###### **Exceptions**


| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Numbers Exceeded |
| 4  |     Time Out   |
| 5  |   Access Denied           | 




 
**1.3. DeviceType Delete** 
By using this service, you can delete a deviceType. You can delete a deviceType only if there is no device created based on it. Otherwise, it will gives you an exception.(Device is in use)

###### **JSON Structure**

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

 ###### **Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  id               | String        |  Required         |



 ###### **Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        | Required          |
| 3  |  data                |               |                   | 
|    |  id                  | String        | Required          |  


###### **Exceptions**


| #  | Description  |     
| -- | ------------  | 
| 1  |  Syntax Error        | 
| 2  |     Parameter Error    | 
| 3  |   DeviceType not Found   | 
| 4  |  Device is in use    | 
| 5  |   Time Out   |    
| 6  |    Access Denied   |     




### 2. Device
  Each device is a virtual entity of a real device and it should be created based on the deviceType. 
 
**2.1. Device Add**
You can add a new device by using this service. (As mentioned before, after creating a deviceType, you have to add a "device role", then you can create a new device from that deviceType.)
Before adding a new device, be sure that you have created the device role. [Role Add](**3.1.-Role-Add**)

###### **JSON Structure**

```javascript
url: ../device
method: POST
header: {userToken , timeStamp}

Parameters:
        "name":"",
        "label":"",
        "deviceTypeId":"",
        "serialNumber":"",
        "pushURL":"",
        "[attributeValues]":[
		{
			"name":"",
			"value":""
		}
	]

Response:
{
	"timeStamp":"",
	"message":{
		"statusCode":"",
		"statusText":""
	},
	"data":{
		"id":"",
		"encryptionKey":"",
		"deviceToken":"",
	}
}
```
 ###### **Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  name               | String        |  Required         |
| 2  |  label              | String        |  Optional         |
| 3  | deviceTypeId        | String        |   Required        |
| 4  |  serialNumber       |String         | Optional-Duplicate value is allowed          |
| 5  |  pushURL            |url            | Optional          |



 ###### **Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        | Required          |
|    |  statusText          | String        | Required          |
| 3  |  data                |               |                   | 
|    |  id                  | String        | Required          |  
|    |  encryptionKey       | String        | Required          |  
|    |  deviceToken         | String        | Required          |  


###### **Exceptions**


| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Device is already available |
| 4  |     Time Out   |
| 5  |   Access Denied           | 





**2.2. Device Show**
You can show a device specifications with this service.
###### **JSON Structure**

```javascript
url: ../device/{deviceId}
method: GET (show)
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
		"deviceTypeId":"",
		"deviceTypeName":"",
		"serialNumber":"",
		"encryptionKey":"",
		"deviceToken":"",
		"pushURL":""
	}
}
```
###### **Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  id               | String        |  Required         |




 ###### **Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        | Required          |
| 3  |  data                |               |                   | 
|    |  id                  | String        | Required          |  
|    |  name                | String        | Required          |  
|    |  deviceTypeId        | String        | Required          |  
|    |  deviceTypeName      | String        | Required          |  
|    |  serialNumber        | String        | Required          |  
|    |  encryptionKey       | String        | Required          |  
|    |  deviceToken         | String        | Required          |  


###### **Exceptions**


| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Device Not Found |
| 4  |     Time Out   |
| 5  |   Access Denied           | 




**2.3. Device List** 

This service lists both the devices in your sandbox and the devices which are granted to you based on a specific role. You can filter these two kinds of devices with “isOwned” parameter. If it’s "true", it shows only the devices in your sandbox, but if it is initialized with "false" value, it shows only the devices that are granted to you. By default it shows all devices.
 
###### **JSON Structure**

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

 ###### **Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  name               | String        |  Optional         |
| 2  |  sortBy             | String        |  Optional         |
| 3  |  pageNumber         | Number        |  Optional - Default Value: 0    |
| 4  |  pageSize           | Number        |  Optional - Default Value: 20     |
| 5  |  isOwned           | Boolean        |   Optional     |


 ###### **Output Parameters**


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


###### **Exceptions**


| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Numbers Exceeded |
| 4  |     Time Out   |
| 5  |   Access Denied         | 



**2.4. Device Edit**  
By using this service you can edit a device specifications.

###### **JSON Structure**

```javascript
url: ../device/{deviceId}
method: PUT
header: {userToken , timeStamp}
parameters:
       "name":"",
	   "serialNumber":""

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


###### **Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  name               | String        |  Optional         |
| 2  |  serialNumber       | String       |  Optional         |




 ###### **Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        | Required          |
| 3  |  data                |               |                   | 
|    |  id                  | String        | Required          |  



###### **Exceptions**


| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Device Not Found |
| 4  |     Time Out   |
| 5  |   Access Denied           | 


**2.5. Device Delete** 
You can delete a device with this service. 
 
###### **JSON Structure**

```javascript
url: ../device/{deviceId}
method: DELETE 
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
	}
}
```


###### **Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  id               | String        |  Required         |




 ###### **Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        | Required          |
| 3  |  data                |               |                   | 
|    |  id                  | String        | Required          |  


###### **Exceptions**


| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Device Not Found |
| 4  |     Time Out   |
| 5  |   Access Denied           | 


### 3-Role

Role is created based on the deviceType. We have two kinds of roles in IoT Platform; "User Role" and "Device Role". 

**User Role** is the accessibility pattern of each user to a device. Permissions for a user includes R (Read), W (Write), RW (Read/Write) and N (None).
You can "Add", "Show", "List (and Find)", "Update", "Delete", "Grant" ,"List the granted" and "Take" a **User Role** in IoT platform.

**Device Role** is the accessibility pattern of each device to the real device. After creating a deviceType, you have to create a **Device Role** from it. There are two points here. First, to create a device role, you are allowed to name it only “device”. In that way the device role can be recognizable among the roles. Second, you can only give RW or N permissions to the attributeTypes. Those attributes that has RW permissions are "data" and those with N permission are "metadata". Services provided for device role are "Role Add", "Role Show", "Role Update" and "Role List".

**3.1. Role Add**
This service add both a user role and a device role. Notice that in adding a device role you have to name it only “device” and attributes can have RW or N permissions.
 
###### **JSON Structure**

```javascript
url: ../role
method: POST
header: {userToken , timeStamp}

parameters:
    "name":"",
	"deviceTypeId":"",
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


 ###### **Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  name               | String        |  Required         |
| 2  |  deviceTypeId       | String        |  Required         |
| 3  | description        | String        |   Optional        |
| 4  |  attributePermissions  |               |                |
| 4  |  attributeTypeName |String         | Optional          |
| 4  |  permission        |String         | Optional          |


 ###### **Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        | Required         |
|    |  statusText          | String        | Required          |
| 3  |  data                |               |                   | 
|    |  id                  | String        | Required          |  


###### **Exceptions**


| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | RoleName for DeviceType already exists|
| 4  |     Time Out   |
| 5  |   Access Denied           | 




**3.2. Role Show**
This service shows the role specifications. It's provided for both user role and device role.
 
###### **JSON Structure**

```javascript
url: ../role/{roleId}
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
		"name":"",
		"description":"",
		"deviceTypeId":"",
		"[attributePermissions]":[{
			"attributeTypeName":"",
			"permission":""
		}]
	}
}
```


###### **Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  id               | String        |  Required         |




 ###### **Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        | Required          |
| 3  |  data                |               |                   |   
|    |  name                | String        | Required          |  
|    |  description         | String        | Required          |  
|    |  deviceTypeId        | String        | Required          |  
|    |  attributePermissions|               |                   |  
|    |  attributeTypeName   | String        | Required          |  
|    |  permission          | String        | Required          |  

###### **Exceptions**


| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Role not found|
| 4  |     Time Out   |
| 5  |   Access Denied           | 



**3.3. Role List**  
This service shows a list of roles in your sandbox. It includes both user roles and device roles.
 
###### **JSON Structure**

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


 ###### **Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  name               | String        |  Optional         |
| 2  |  sortBy             | String        |  Optional         |
| 3  |  deviceTypeId       | String        |  Optional        |
| 4  |  pageNumber         | Number        |  Optional - Default Value: 0   |
| 5  |  pageSize           | Number        |  Optional - Default Value: 20    |



 ###### **Output Parameters**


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

###### **Exceptions**


| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Numbers Exceeded |
| 4  |     Time Out   |
| 5  |   Access Denied     | 


**3.4. Role Update**  
This service updates the role fields. It is provided for both user role and device role. Their difference is that in device role, you're not allowed to change the name of the role. 


 
###### **JSON Structure**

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


###### **Input parameters**
 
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


 ###### **Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        |  Required         |
| 3  |  data                |               |                   | 
|    |  id                  | String        | Required          |  


###### **Exceptions**


| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Role has already granted to users |
| 4  |     Time Out   |
| 5  |   Access Denied           | 




**3.5. Role Delete**
This service delete a role. It’s been provided only for user role and device role can’t be deleted. 

###### **JSON Structure**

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


###### **Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  id               | String        |  Required         |
| 2  |  forceDelete*      | Boolean       |  Optional         |

***forceDelete:** The default value of “forceDelete” is “false”. This means if the role is granted to other users, deleting a role is not allowed. But if its “true” it will be deleted anyway.

 ###### **Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        | Required          |
| 3  |  data                |               |                   | 
|    |  id                  | String        | Required          |  



###### **Exceptions**


| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Role has already granted to users |
| 4  |     Time Out   |
| 5  |   Access Denied           | 


**3.6. Role Grant**
In Role granting, a specific role of a specific device is granted to a user. This means that the user access the device with the defined permissions in the role. In other words, the pair of device-role can granted to a user that is not the owner of the device. We let the user to access the device (device twin) based on the defined pattern in his role. 
This service is only provided for user role.

 
###### **JSON Structure**

```javascript
url: ../role/grant
method: POST
header: {userToken , timeStamp}

parameters:
    "roleId":"",
	"username":"",
	"deviceId":""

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

###### **Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  roleId               | String        |  Required         |
| 2  |  username             | String        |  Required         |
| 3  |  deviceId             | String        |  Required         |


 ###### **Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        | Required          |
| 3  |  data                |               |                   | 


###### **Exceptions**


| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | User not found |
| 3  | Role for Device not found|
| 3  | DeviceID not found |
| 4  |     Time Out   |
| 5  |   Access Denied           | 






**3.7. RoleGrant List**
This service shows a list of granted roles. You can also find a granted role by its name. Pagination is available in this service. 
 
###### **JSON Structure**

```javascript
url: ../role/grant
method: GET
header: {userToken , timeStamp}

parameters:
        "deviceId":"",
        "username":"",
        "roleId":"",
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
               "deviceTypeName": "",
               "deviceTypeId": "",
               "deviceName":"",
               "deviceId":"",
               "roleName":"",
               "roleId":"",
               "username":"",  
               "userid":""
            }]
	}
}
```



###### **Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  deviceId           | String        |  Optional         |
| 2  |  username           | String        |  Optional         |
| 3  |  sortBy             | String        |  Optional         |
| 4  |  deviceTypeId       | String        |  Optional        |
| 5  |  pageNumber         | Number        |  Optional - Default Value: 0   |
| 6  |  pageSize           | Number        |  Optional - Default Value: 20    |



 ###### **Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    |  statusCode          | String        |  Required         |
|    |  statusText          | String        | Required          |
|  3 |  data                |               |                   |
|    |  roles                |               |                   | 
|    |  deviceTypeName      | String        | Required          |  
|    |  deviceTypeId        | String        | Required          |  
|    |  deviceName          | String        | Required          |  
|    |  deviceId            | String        | Required          |  
|    |  roleName            | String        | Required          |  
|    |  roleId              | String        | Required          |  
|    |  username            | String        | Required          |  
|    |  userid              | String        | Required          |  


###### **Exceptions**


| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | Numbers Exceeded |
| 4  |     Time Out   |
| 5  |   Access Denied           | 





**3.8. Role Take**
This service take a role from a user on a specific device.
 
###### **JSON Structure**

```javascript
url: ../role/take
method: POST
header: {userToken , timeStamp}

parameters:
    "roleId":"",
	"username":"",
	"deviceId":""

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
###### **Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  roleId               | String        |  Required         |
| 1  |  username             | String        |  Required         |
| 1  |  deviceId             | String        |  Required         |


 ###### **Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        |  Required         |
| 2  |  message             |               |                   |
|    | statusCode           | String        |  Required         |
|    |  statusText          | String        | Required          |
| 3  |  data                |               |                   | 



###### **Exceptions**


| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  | User not found |
| 3  | Role for Device not found|
| 3  | DeviceID not found |
| 3  | Role is not granted to user |
| 4  |     Time Out   |
| 5  |   Access Denied           | 


  ##### 4-DeviceData

  It refers to data transfer between user and device. Each user who is the owner of a device or has an access to the device based on a role, and every real device outside the platform can transfer data to device data fields.
  
**4.1. DeviceData Write**
By using this service you can write on the data fields of a device (only the metadata). If your are the owner of the sandbox (the device creator), you can write on all the metadata of the device. Those users who has RW permission on a field can also write on the field. 
  
###### **JSON Structure**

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


 ###### **Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  deviceId           | String        | Required          |
| 2  |  attributes         |               |                   |
|    |  name               |String         | Required          |
|    |  value              |String         | Required          |


 ###### **Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        | Required          |
| 2  |  message             |               |                   |
|    | statusCode           | String        | Required          |
|    |  statusText          | String        | Required          |
| 3  |  data                | Array         | Required          | 

 
 ###### **Exceptions**


| #  |                    Description                  |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  |     Time Out   |
| 4  |   Access Denied           | 



**4.2. DeviceData Read**
This service enables you to read the data of a device (based on your role and its permissions)
  
###### **JSON Structure**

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

 ###### **Input parameters**
 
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

 
 
  ###### **Exceptions**


| #  |                    Description                |
| -- | ----------------------------------------------| 
| 1  |  Syntax Error   								 |
| 2  | Parameter Error                               |
| 3  |     Time Out                                  |
| 4  |   Access Denied                               | 



**4.3. DeviceData Send**
By using this service, you can send data to the real device. The fields that can be sent in this request are those which in the device role they have RW permission. If the device has the "RW" role on a datafield it can send data to the real device. Also, if the user has a RW or W permission on a data field, it can send the data to the real device.
  
###### **JSON Structure**

```javascript
url: ../deviceData/todevice/{deviceId}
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


  ###### **Input parameters**
 
| #  | Field Name          |  Data Type    |   Validation Rule |
| -- | -------------       | ------------- |  ---------------- |
| 1  |  deviceId           | String        | Required          |
| 2  |  attributes         |               |                   |
|    |  name               |String         | Required          |
|    |  value              |String         | Required          |


 ###### **Output Parameters**


| #  | Field Name           |  Data Type    |   Validation Rule |
| -- | -------------        | ------------- |  ---------------- |
| 1  |  timeStamp           | Number        | Required          |
| 2  |  message             |               |                   |
|    | statusCode           | String        | Required          |
|    |  statusText          | String        | Required          |
| 3  |  data                | Array         | Required          | 

 ###### **Exceptions**


| #  |                    Description                |
| -- | ------------------------------------------------| 
| 1  |  Syntax Error    |
| 2  | Parameter Error |
| 3  |     Time Out   |
| 4  |   Access Denied           | 
