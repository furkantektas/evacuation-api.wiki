People stands for the user of evacuation API. Users can `login`, `register`, `check-in` at an assembly area and `update` their profile. 

#Login/Register
Authentication and registration processes may vary and won't be covered in this proposal.

#Profile Update
Profile update also vary but user's should be able to update the services they need.

#Check In
```
http://domain.com/people/checkin/area/16
```
This request will check-in user at assembly area with an ID of 16. User should send it's credentials/authorization keys to authorize himself/herself. When a user check in at an assembly area, assembly area's people count should be decreased by 1, if user check ins in another assembly area after he/she checked in at an assembly area, former assembly area's people count should be increased by 1.
After user successfully check in at an assembly area, API returns the details of that assembly area.

Sample output:
```json
{
    "type": "Feature",
    "geometry": {
        "type": "Polygon",
        "coordinates": [
            [
                [
                    29.348623752594,
                    40.818908385795
                ],
                [
                    29.350855350494,
                    40.818486177634
                ],
                [
                    29.354202747344,
                    40.819720317013
                ],
                [
                    29.354031085968,
                    40.81767423131
                ],
                [
                    29.350726604462,
                    40.810398748805
                ],
                [
                    29.344890117645,
                    40.811080859182
                ],
                [
                    29.345619678497,
                    40.813386989955
                ],
                [
                    29.34716463089,
                    40.813224589003
                ],
                [
                    29.348623752594,
                    40.818908385795
                ]
            ]
        ]
    },
    "properties": {
        "id": 14,
        "name": "Hünkar Çayırı",
        "capacity": 750,
        "count": 454,
        "status": "Active",
        "location": {
            "type": "Point",
            "coordinates": [
                29.350254535675,
                40.814653703737
            ]
        },
        "services": [
            {
                "id": 1,
                "name": "Health Care",
                "icons": {
                    "default": "http://domain.com/service-icons/1.png",
                    "hi-res": "http://domain.com/service-icons/1-hi.png"
                }
            }
        ],
        "people": [
            {
                "id": 16,
                "name": "John",
                "surname": "Doe"
            }
        ]
    }
}
```
[Demo](http://geojson.io/#data=data:application/json,%7B%22type%22%3A%22Feature%22%2C%22geometry%22%3A%7B%22type%22%3A%22Polygon%22%2C%22coordinates%22%3A%5B%5B%5B29.348623752594%2C40.818908385795%5D%2C%5B29.350855350494%2C40.818486177634%5D%2C%5B29.354202747344%2C40.819720317013%5D%2C%5B29.354031085968%2C40.81767423131%5D%2C%5B29.350726604462%2C40.810398748805%5D%2C%5B29.344890117645%2C40.811080859182%5D%2C%5B29.345619678497%2C40.813386989955%5D%2C%5B29.34716463089%2C40.813224589003%5D%2C%5B29.348623752594%2C40.818908385795%5D%5D%5D%7D%2C%22properties%22%3A%7B%22id%22%3A14%2C%22name%22%3A%22H%C3%BCnkar%20%C3%87ay%C4%B1r%C4%B1%22%2C%22capacity%22%3A750%2C%22count%22%3A454%2C%22status%22%3A%22Active%22%2C%22location%22%3A%7B%22type%22%3A%22Point%22%2C%22coordinates%22%3A%5B29.350254535675%2C40.814653703737%5D%7D%2C%22services%22%3A%5B%7B%22id%22%3A1%2C%22name%22%3A%22Health%20Care%22%2C%22icons%22%3A%7B%22default%22%3A%22http%3A%2F%2Fdomain.com%2Fservice-icons%2F1.png%22%2C%22hi-res%22%3A%22http%3A%2F%2Fdomain.com%2Fservice-icons%2F1-hi.png%22%7D%7D%5D%2C%22people%22%3A%5B%7B%22id%22%3A16%2C%22name%22%3A%22John%22%2C%22surname%22%3A%22Doe%22%7D%5D%7D%7D)