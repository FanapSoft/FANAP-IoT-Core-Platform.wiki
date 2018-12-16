**Sandbox:** Each user has their own isolated environment that can define their intended modules (including “deviceType”, “device” or “role”) there and do CRUD functions (Create, Read, Update, Delete) on them. 
Device Twin: Device twin is a JSON document used to store and retrieve current state information for a device. This information is divided into two parts; “data” and “metadata”. The difference between data and metadata is the device accessibility to them. That information which "device role" has RW (Read/Write) permission on them are “data” and those which the device has N (None) permission on them are “metadata”. A user can only write on the metadata in device shadow. If he wants to change the device shadow information, he should first send his desired data to the real device and then the real device will update the device shadow.

**DeviceType:** DeviceType is a template for a device structure. It identifies the data structure of a device and the encryption ability of data transfer in a device. 

**Role:** We have two kinds of roles:

* **User Role:**
    User role identifies the access pattern of a user to a device. It has been created based on the attributeTypes which were defined in the deviceType. (Permissions are R, W, RW, and N)
* **Device Role:**
    Device role identifies the accessibility of a real device to the information in device twin. The attributeType with RW permission is a data. Which means that the device with this role has RW access on it. 
   The “Device Role” is created when a deviceType is defined, but at first, all the attributeTypes has N (None) access. In order to change these permissions, you have to update the “Device role”.

**Device:**
A device is a virtual entity of a real device and it should be created based on the deviceType.

**Role Granting:** 
 In Role granting a specific role of a specific device is granted to a user. This means that the user accesses the device with the defined permissions in the role. In other words, the pair of device-role can granted to a user that is not the owner of the device. We let the user access the device (device twin) based on the defined pattern in the role. 

**DeviceData:**
It refers to data transfer between the user and the device. Each user who owns a sandbox or accesses a device based on a specific role on a device can transfer data to a device. 