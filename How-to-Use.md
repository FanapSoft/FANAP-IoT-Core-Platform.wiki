   ![N|Solid](http://s9.picofile.com/file/8345524968/process.PNG)
   
   
**If you are the owner of the sandbox:**

1. First, you should define a deviceType.
 
2. Then a device role which indicates the access pattern to data fields of the real device should be defined. 

3. You should register the real device in Fanap IoT Core Platform by creating the device module.

4. After device definition, data transfer between the real device and the platform will be available through MQTT broker. 

**If a non-owner of a device wants to access it:**

1. A user role should be defined for a deviceType.

2. Then the defined role for a device can be granted to a user. (You grant the device-role pair to a user)

3. The user can transfer data to the device based on the role that was granted to him.