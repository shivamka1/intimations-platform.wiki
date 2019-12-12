## Create Table
```
CREATE TABLE `holiday` (
  `DATE` int(11) NOT NULL,
  `MONTH` int(11) NOT NULL,
  `YEAR` int(11) NOT NULL,
  `OCCASION` text NOT NULL,
  PRIMARY KEY (`DATE`,`MONTH`,`YEAR`)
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

#### Response

### Delete Holiday
#### Privilege
All

#### Request

#### Response
