## API Documentation
### Add Employee
#### Privilege
Administrator
#### Request
```
curl -X POST \
  http://localhost:9000/api/employees \
  -H 'Accept: */*' \
  -H 'Accept-Encoding: gzip, deflate' \
  -H 'Cache-Control: no-cache' \
  -H 'Connection: keep-alive' \
  -H 'Content-Length: 427' \
  -H 'Content-Type: application/json' \
  -H 'cache-control: no-cache' \
  -d '{
    "id": 128,
    "name": "Shivam Kapoor",
    "gender": "M",
    "doj": "2017-01-16",
    "designation": "Sr. Big Data Developer",
    "pfn": "PYKRP00452140000000084",
    "contactInfo": {
    	"phone": "+91-9663006554",
    	"email": "mail@shivamkapoor.com"
    },
    "location": {
    	"city": "Bangalore",
    	"state": "Karnataka",
    	"country": "India"
    },
    "leaves": {
    	"earned": 11,
    	"sick": 2
    }
}'
```
#### Response
`200 OK`

<br/>

### Get Employee
#### Privilege
Employee
#### Request
```
curl -X GET \
  http://localhost:9000/api/employees/128 
```
#### Response
```
200 OK

{
    "id": 128,
    "name": "Shivam Kapoor",
    "gender": "M",
    "doj": "2019-11-16",
    "designation": "Sr. Big Data Developer",
    "pfn": "PYKRP00452140000000084",
    "isActive": true,
    "contactInfo": {
        "phone": "+91-9663006554",
        "email": "mail@shivamkapoor.com"
    },
    "location": {
        "city": "Bangalore",
        "state": "Karnataka",
        "country": "India"
    },
    "leaves": {
        "earned": 11,
        "sick": 2
    }
}
```

<br/>

### Get Employees
#### Privilege
Administrator
#### Request
```
curl -X GET \
  http://localhost:9000/api/employees 
```
#### Response
```
200 OK

[
    {
        "id": 128,
        "name": "Shivam Kapoor",
        "gender": "M",
        "doj": "2017-11-16",
        "designation": "Sr. Big Data Developer",
        "pfn": "PYKRP00452140000000084",
        "isActive": true,
        "contactInfo": {
            "phone": "+91-9663006554",
            "email": "mail@shivamkapoor.com"
        },
        "location": {
            "city": "Bangalore",
            "state": "Karnataka",
            "country": "India"
        },
        "leaves": {
            "earned": 11,
            "sick": 2
        }
    }
]
```

<br/>

### Terminate Employee
#### Privilege
Administrator
#### Request
```
curl -X PUT \
  http://localhost:9000/api/employees/128/terminate \
```
#### Response
```
200 OK
```

A terminated employee is not an active member of an organization. Hence, `isActive` is set to `false`.

```
curl -X GET \
  http://localhost:9000/api/employees \
  
[
    {
        "id": 128,
        "name": "Shivam Kapoor",
        "gender": "M",
        "doj": "2017-11-16",
        "designation": "Sr. Big Data Developer",
        "pfn": "PYKRP00452140000000084",
        "isActive": false,
        "contactInfo": {
            "phone": "+91-9663006554",
            "email": "mail@shivamkapoor.com"
        },
        "location": {
            "city": "Bangalore",
            "state": "Karnataka",
            "country": "India"
        },
        "leaves": {
            "earned": 11,
            "sick": 2
        }
    }
]
```

<br/>

### Delete Employee
This also deletes all the intimations and requests as a cascading delete effect.
#### Privilege
Administrator
#### Request
```
curl -X DELETE \
  http://localhost:9000/api/employees/128 \
```
#### Response
```
200 OK
```

<br/>

### Create Intimation
#### Privilege
Employee
#### Request
```
curl -X POST \
  http://localhost:9000/api/employees/128/intimations \
  -H 'Accept: */*' \
  -H 'Accept-Encoding: gzip, deflate' \
  -H 'Cache-Control: no-cache' \
  -H 'Connection: keep-alive' \
  -H 'Content-Length: 152' \
  -H 'Content-Type: application/json' \
  -H 'cache-control: no-cache' \
  -d '{
	"reason": "Need to attend to some personal work. Will be available across all channels.",
	"requests": [
		{
			"date": "2019-11-20",
			"firstHalf": "WFO",
			"secondHalf": "WFH"
		}
	]
}'
```
#### Response
```
200 OK
```

<br/>

### Get Intimations By Month
This returns both active as well as inactive intimations for a given month for an employee.
#### Privilege
Employee
#### Request
```
curl -X GET \
  'http://localhost:9000/api/employees/128/intimations?month=10&year=2019' \
```
#### Response
```
200 OK

[
    {
        "empId": 128,
        "reason": "Need to attend to some personal work. Will be available across all channels.",
        "requests": [
            {
                "date": "2019-11-20",
                "firstHalf": "WFO",
                "secondHalf": "WFH"
            }
        ]
    }
]
```

<br/>

### Get Active Intimations
This returns all active intimations from all employees.
#### Privilege
Employee
#### Request
```
curl -X GET \
  http://localhost:9000/api/employees/intimations \
```
#### Response
```
200 OK

[
    {
        "empId": 128,
        "empName": "Shivam Kapoor",
        "reason": "Need to attend to some personal work.",
        "lastModified": "2019-11-19T09:14:41.713",
        "requests": [
            {
                "date": "2019-11-20",
                "firstHalf": "WFO",
                "secondHalf": "WFH"
            }
        ]
    }
]
```

<br/>

### Update Intimation
Only requests in the future can be modified.
#### Privilege
Employee
#### Request
```
curl -X PUT \
  http://localhost:9000/api/employees/128/intimations \
  -H 'Accept: */*' \
  -H 'Accept-Encoding: gzip, deflate' \
  -H 'Cache-Control: no-cache' \
  -H 'Connection: keep-alive' \
  -H 'Content-Length: 154' \
  -H 'Content-Type: application/json' \
  -H 'cache-control: no-cache' \
  -d '{
	"reason": "Not feeling well.",
	"requests": [
		{
			"date": "2019-11-20",
			"firstHalf": "WFO",
			"secondHalf": "Leave"
		}
	]
}'
```
#### Response
```
200 OK
```

<br/>

### Cancel Intimation
Requests in the past don't get cancelled.
#### Privilege
Employee
#### Request
```
curl -X PUT \
  http://localhost:9000/api/employees/129/intimations/cancel \
```
#### Response
```
200 OK
```

<br/>

### Get Leaves
#### Privilege
Employee
#### Request
```
curl -X GET \
  http://localhost:9000/api/employees/128/leaves \
```
#### Response
```
{
    "earned": 12,
    "sick": 8
}
```
