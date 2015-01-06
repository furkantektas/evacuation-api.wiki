Service defines the properties of an assembly area. An assembly area can specify 0 to many services. Also users can specify services according to their needs, for example, a disabled person may need "Accessible for disabled" service while a mother would need "Baby Care" service. 

#Services List
```
http://domain.com/services
```
Make a `GET` request to get list of all services. Output will be a JSON object containing all the services with their `name`, `icons` and `id`s. 
```json
[
    {
        "id": 1,
        "name": "Health Care",
        "icons": {
            "default": "http://domain.com/service-icons/1.png",
            "hi-res": "http://domain.com/service-icons/1-hi.png"
        }
    },
    {
        "id": 2,
        "name": "Accessible for disabled",
        "icons": {
            "default": "http://domain.com/service-icons/2.png",
            "hi-res": "http://domain.com/service-icons/2-hi.png"
        }
    }
]
```

#Service Icon
```
http://domain.com/api/services/icon/1
```
Make a GET request to get the icons for the service with an ID of 1. There are at least two icons for each service. One is for default resolution and the other is for high resolution. Default resolution is usually 48x48px and high resolution is 96x96px. 

Sample Output:
```json
{
    "default": "http://domain.com/service-icons/1.png",
    "hi-res": "http://domain.com/service-icons/1-hi.png"
}
```