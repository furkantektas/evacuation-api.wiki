#Assembly Areas
Assembly areas are the core of API. Each assembly area has at least `services`, `capacity`, `name`, `center` coordinates and `shape` properties. List of assembly areas is represented as [FeatureCollection](http://geojson.org/geojson-spec.html#feature-collection-objects) and single assembly area is represented as [Feature](http://geojson.org/geojson-spec.html#feature-objects).

## Assembly Area Details
```
http://domain.com/areas/get/123
```

This request will return the details of an assembly area with an ID of `123` as a `Feature` object. Feature object will contain assembly areas' services and the people list who are currently in this area. 
Example result will be like that:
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

## Nearby Assembly Areas
```
http://domain.com/areas/listaround/center/40.8307209,29.3192265/distance/5000/limit/20/services/1,2
```

For 3rd party services and non-members, nearby assembly areas list can be got by specifying required `services` list, `center` locations and maximum `distance` from center. `center` coordinates should be sent as latitude, longitude and separated by comma. Metric of `distance` is meter and service ID's should be separated by comma. Default value of `limit` is 20 and it can be between 1 and 20. Service ID's can be acquired from services list endpoint.
This request will return a FeatureCollection object that contains several assembly areas and their details.
```json
{
    "type": "FeatureCollection",
    "features": [
        {
            "type": "Feature",
            "geometry": {
                "type": "Polygon",
                "coordinates": [
                    [
                        [
                            29.302752614021,
                            40.814580624753
                        ],
                        [
                            29.303407073021,
                            40.815254572331
                        ],
                        [
                            29.304093718529,
                            40.815019097449
                        ],
                        [
                            29.304168820381,
                            40.814913539472
                        ],
                        [
                            29.304469227791,
                            40.814905419621
                        ],
                        [
                            29.306625723839,
                            40.814158389048
                        ],
                        [
                            29.307269454002,
                            40.813557510527
                        ],
                        [
                            29.306357502937,
                            40.812924146194
                        ],
                        [
                            29.305284619331,
                            40.813565630543
                        ],
                        [
                            29.30365383625,
                            40.814166508991
                        ],
                        [
                            29.302752614021,
                            40.814580624753
                        ]
                    ]
                ]
            },
            "properties": {
                "id": 15,
                "name": "Tuzla Sahil",
                "capacity": 2000,
                "count": 0,
                "status": "Active",
                "location": {
                    "type": "Point",
                    "coordinates": [
                        29.304909110069,
                        40.81420710869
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
                ]
            }
        }
    ]
}
```
[Demo](http://geojson.io/#data=data:application/json,%7B%22type%22%3A%22FeatureCollection%22%2C%22features%22%3A%5B%7B%22type%22%3A%22Feature%22%2C%22geometry%22%3A%7B%22type%22%3A%22Polygon%22%2C%22coordinates%22%3A%5B%5B%5B29.302752614021%2C40.814580624753%5D%2C%5B29.303407073021%2C40.815254572331%5D%2C%5B29.304093718529%2C40.815019097449%5D%2C%5B29.304168820381%2C40.814913539472%5D%2C%5B29.304469227791%2C40.814905419621%5D%2C%5B29.306625723839%2C40.814158389048%5D%2C%5B29.307269454002%2C40.813557510527%5D%2C%5B29.306357502937%2C40.812924146194%5D%2C%5B29.305284619331%2C40.813565630543%5D%2C%5B29.30365383625%2C40.814166508991%5D%2C%5B29.302752614021%2C40.814580624753%5D%5D%5D%7D%2C%22properties%22%3A%7B%22id%22%3A15%2C%22name%22%3A%22Tuzla%20Sahil%22%2C%22capacity%22%3A2000%2C%22count%22%3A0%2C%22status%22%3A%22Active%22%2C%22location%22%3A%7B%22type%22%3A%22Point%22%2C%22coordinates%22%3A%5B29.304909110069%2C40.81420710869%5D%7D%2C%22services%22%3A%5B%7B%22id%22%3A1%2C%22name%22%3A%22Health%20Care%22%2C%22icons%22%3A%7B%22default%22%3A%22http%3A%2F%2Fdomain.com%2Fservice-icons%2F1.png%22%2C%22hi-res%22%3A%22http%3A%2F%2Fdomain.com%2Fservice-icons%2F1-hi.png%22%7D%7D%5D%7D%7D%5D%7D)

###Nearby Assembly Areas for authenticated users
Authenticated users can omit the `service` ids. When they do so, API request will return the list of assembly areas based on their service preferences. Request URL and output is the same as above.
