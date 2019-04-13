# Example for using platform

Define and using AC controller device. 

1. Login and get token from `HOST/user/token` in browser. Use the token as value for `userToken` key for all API calls
1. Define a new devicetype `HOST/devicetype`
```javascript
{
"name":"AC Ctrl Device",
"encryptionEnabled":false, // Enable encryption here
"description":"Fictional Cool AC Controller!",
"attributeTypes": 
[
    {"name":"target_temperature", "type":"Number"},
    {"name":"current_temperature", "type":"Number"},
    {"name":"fan", "type":["OFF", "LOW", "MEDIUM", "HIGH"]},
    {"name":"set_state", "type":["OFF","COOLING","HEATING"]},
    {"name":"state", "type":["OFF","COOLING","HEATING"]},
    {"name":"location", "type":"STRING"}, // Device attribute
    {"name":"brand", "type":"STRING"}     // Device attribute
]}
```