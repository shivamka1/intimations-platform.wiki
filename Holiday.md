## Create Table
```
CREATE TABLE `holiday` (
  `DATE` date NOT NULL,
  `OCCASION` text NOT NULL,
  PRIMARY KEY (`DATE`)
);
```

## APIs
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
// HTTP
GET /api/holidays?start={"month":12,"year":2019}&amp; end={"month":12,"year":2019} HTTP/1.1

// CURL
curl -X GET \
  'http://localhost:9000/api/holidays?start={%22month%22:12,%22year%22:2019}&end={%22month%22:12,%22year%22:2019}'
```

#### Response
```
200 OK

[
    {
        "date": "2019-12-25",
        "occasion": "Christmas"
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