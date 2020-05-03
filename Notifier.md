## Scope
1. To send push notifications to the devices registered to https://github.com/codingkapoor/intimations as well as mail notifications to users mentioned in intimations-platform/notifier/src/config/mailConfig.js.

## Description
The notification service listens to the kafka events that are being generated from https://github.com/codingkapoor/intimations-platform. Based on these events, the notification service sends push notification to the registered devices and mail notification.

Follow the steps in README.md of https://github.com/codingkapoor/intimations-platform to create a user in mysql.

<br/>

## Setup Mysql

### Create database
```
CREATE DATABASE intimations_notifier_schema;
```

### Create Table
```
CREATE TABLE `employees` (
  `EMP_ID` bigint NOT NULL,
  `EMP_NAME` text NOT NULL,
  `EXPO_TOKEN` text,
  PRIMARY KEY (`EMP_ID`)
);
```

<br/>

## Configurations

### Databases
```
db.default {
  driver = "com.mysql.cj.jdbc.Driver"
  url = "jdbc:mysql://localhost/intimations_notifier_schema"
  username = "codingkapoor"
  password = "codingkapoor"
}

jdbc-defaults.slick.profile = "slick.jdbc.MySQLProfile$"
```

### Mailer
```
mail {
    smtp {
        interface = "mymail.myoutlookonline.com"
        port = 587
    }
    email = "intimations@glassbeam.com"
    password = "password"
    receivers = "shivam.kapoor@glassbeam.com,mailtoshivamk@gmail.com"
}
```

### Authentication Keys
```
pac4j.lagom.jwt.authenticator {
  signatures = [
    {
      algorithm = "RS256"
      jwk = {"kty":"RSA","e":"AQAB","n":"ghhDZxuUo6TaSvAlD23mLP6n_T9pQuJsFY4JWdBYTjtcp_8Q3QeR477jou4cScPGczWw2JMGnx-Ao_b7ewagSl7VHpECBFHgcnlAgs5j6jfnd3M9ADKD2Yc756iXlIMT9xKDblIcXQQYlXalqxGvnLRLv1KAgVVVpVWzQd6Iz8WdTnexVrh7L9N87QQbOWcAVWGHCWCLCBsVE7JbC-XDt9h9P1g1sMqMV-qp7HjSXUKWuF2NwOnL2VeFSED7gdefs2Za1UYqhfwxdGl7aaPDXhjib0cfg4NvbcXMzxDEVkeJqhdDfD82wHOs4qFvnFMVxq9n6VVExSxsJq8gBJ7Z2AmfoXpmZC1L1ZwULB2KKpFXDCzgBELPLrfyIf8mNnk2nuuLT-aaMsqy2uB-ea3du4lyWo9MLk6x-L5g-n1oADKFKBY9aP2QQwruCG92XSd7jA9yLtbgr9OGVCYezxIxFp4vW6KcmPwJQjozWtwkZjeo4hv-zhRac73WDox2hDkif7WPTuEvC21fRy3GvyPIUPKPJA8pJjb2TXT7DXknR97CTnOWicuh3HMoRlVIwUzM5SVLGSXex0VjHZKgLYwQYukg5O2rab_4NxpD6LqLHx1bbPssC7BedCIfWX1Vcae40tlfvJAM09MiwQPZjWRahW_fK_9X5F5_rtUhCznm32M"}
    },
    {
      algorithm = "RS256"
      jwk = {"kty":"RSA","e":"AQAB","n":"u0TRU7AzGnh_hIIOLQwV_pi27xvoMVrIQr42wJsVyVRJeovUYT7hWmN-8LLieTbZ1uNJO88WqFkByP6uadU2oTEBh7TLwH4eKOyFERzURozc3gWyjhPfDWCQYBcYlC18L2bQul1kTzMVvfmCpIWyhSqDmlv4uLXZGJK0iF0Dzukn7ewAAM0qFrDq6GhYbsf2yo2Gq0tMLhPCwvn8BgjVuoRwq454B3GDyZXwGndRlr0o502otVzKRsd7I7Xvk0jgz9Nuu2S5dgsDgUCcKnUrWnitRwNKpnkfBYdY5ZU5O9YTmM20jVu0W6l63o2iibaAMGSkqzN3-i_v7LLMXkvWYpFoOtTE6s3s1x8sikK5DQ3uAzShC65iSj3YGbgjZ5fNU4wT1NS-QkGiMUz2O7Lt3rX9LrnF85CZP2HnX24v4pZNxklWxCvM2CUdvGKav1gIz_cqbgj8wsPAUohE2nDvHWXD6x7WoJJPDm3z03qEFXUVyZLnhJ7YPSv6WS5QyDYLUXs-nD3QEsFjVDlCBOxL4SvUTanfckljhEvIxy7XcSIh7oWy6_6CSGnNvHr572rUVWBaSVtYLarbueKwpAwwWy1YB7JZElc0HT6v7fmuREENBjJWO0MSQe_lRn_0JlCcYXEdg0dy8ozYyywQAAM6IPvEn2OiSnIH06ftd5Fz-48"}
    }
  ]
}
```

<br/>

## Rest APIs
https://documenter.getpostman.com/view/9327132/SzmZe1KQ?version=latest#9bef0599-4c16-42a0-b03a-d681ffc7aa27

<br/>

## Known Issue

There is a known issue [#32](https://github.com/codingkapoor/intimations-platform/issues/32). Please refer [the problem](https://stackoverflow.com/a/56509065) and the solution for this [here](https://stackoverflow.com/a/51918364/1879109).

<br/>

## EmployeeAddedKafkaEvent

### Verify mysql
```
$ mysql -u sneharamnath -p 
mysql> use notifier;
mysql> select * from tokens;

+-------+-------+---------------+
| empId | token | name          |
+-------+-------+---------------+
|   132 | NULL  | Sneha Ramnath |
+-------+-------+---------------+

```

## Register the device token to push notification service
### Request
```
curl -X POST \
  http://localhost:3000/token/register/132 \
  -H 'Accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
	"token": "ExponentPushToken[Z7YaajCd3Oyp1LQLnTMmAK]"
}'
```
### Response
```
200 OK
```
### Verify mysql
```
mysql> select * from tokens;

+-------+-------------------------------------------+---------------+
| empId | token                                     | name          |
+-------+-------------------------------------------+---------------+
|   132 | ExponentPushToken[Z7YaajCd3Oyp1LQLnTMmAK] | Sneha Ramnath |
+-------+-------------------------------------------+---------------+

```
## IntimationCreatedKafkaEvent, IntimationUpdatedKafkaEvent and IntimationCancelledKafkaEvent

1. When the push-notification service listens to **IntimationCreatedKafkaEvent** or **IntimationUpdatedKafkaEvent**, it sends notifications to all registered devices stating which employee in the organization is WFH/Leave and has any planned intimations.
2. When the push-notification service listens to **IntimationCancelledKafkaEvent**, it sends notifications to all registed devices stating the employee has cancelled the intimation they had previously created.

## Unregister the device token from receiving push notifications

### Request
```
curl -X POST \
  http://localhost:3000/token/deregister/132 \
  -H 'Accept: */*' \
  -H 'Content-Type: application/json' \
  -d ''
```
### Response
```
200 OK
```
### Verify mysql
```
mysql> select * from tokens;

+-------+-------+---------------+
| empId | token | name          |
+-------+-------+---------------+
|   132 | NULL  | Sneha Ramnath |
+-------+-------+---------------+
```
