# Notifier

## Notifications

## Scope
1. To send push notifications to the devices registered to https://github.com/codingkapoor/intimations as well as mail notifications to users mentioned in intimations-platform/notifier/src/config/mailConfig.js.

## Description
The notification service listens to the kafka events that are being generated from https://github.com/codingkapoor/intimations-platform. Based on these events, the notification service sends push notification to the registered devices and mail notification.

Follow the steps in README.md of https://github.com/codingkapoor/intimations-platform to create a user in mysql.

## Setup mysql for notifier

### Create database
```
$ mysql -u codingkapoor -p
mysql> CREATE DATABASE notifier;
```

### Create Table
```
mysql> CREATE TABLE tokens (
    empId int NOT NULL,
    token varchar(50) NULL,
    name varchar(255) NOT NULL,
    PRIMARY KEY (empId)
);
```
## Dev
### Clone Repo
```
$ git clone git@github.com:codingkapoor/intimations-platform.git
```

### Start All Services
```
$ cd intimations-platform
$ sbt
sbt> runAll
```

### Start push notification service
1. Navigate to /initimations-platform/notifier

```
$ npm install
$ npm start

Server Online on Port 3000
```
Follow the steps in https://github.com/codingkapoor/intimations-platform/wiki/API-Documentation, to create users and to create intimations.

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

There is a known issue [#32](https://github.com/codingkapoor/intimations-platform/issues/32). Please refer [the problem](https://stackoverflow.com/a/56509065) and the solution for this [here].(https://stackoverflow.com/a/51918364/1879109)