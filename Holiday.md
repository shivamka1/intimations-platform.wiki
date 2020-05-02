## Setup Mysql
### Create Database
```
CREATE DATABASE intimations_holiday_schema;
```

### Create Table
```
CREATE TABLE `holiday` (
  `DATE` date NOT NULL,
  `OCCASION` text NOT NULL,
  PRIMARY KEY (`DATE`)
);
```

<br/>

## Rest APIs
### Add Holiday
#### Privilege
All

#### Request
```
curl -X POST \
  http://localhost:9000/api/holidays \
  -H 'Content-Type: application/json' \
  -d '{
	"date": "2019-12-25",
	"occasion": "Christmas"
}'
```

#### Response
```
200 Ok
```

### Get Holidays
#### Privilege
All

#### Request
```
curl -X GET \
  'http://localhost:9000/api/holidays?start=2019-10-01&end=2019-10-31'
```

#### Response
```
200 OK

[
    {
        "date": "2019-10-02",
        "occasion": "Gandhi Jayanti"
    },
    {
        "date": "2019-10-27",
        "occasion": "Deepawali"
    }
]
```

### Delete Holiday
#### Privilege
All

#### Request
```
curl -X DELETE \
  http://localhost:9000/api/holidays/2019-12-25
```

#### Response
```
200 OK
```