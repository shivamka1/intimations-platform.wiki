# Notifier

## Push Notifications

## Scope
1. To send push notifications to the devices registered to https://github.com/codingkapoor/intimations.

## Description
The push notification service listens to the kafka events that are being generated from https://github.com/codingkapoor/intimations-platform. Based on these events, the push notification services sends push notification to the registered devices.

Follow the steps in README.md of https://github.com/codingkapoor/intimations-platform to create a user in mysql.

## Setup mysql for notifier

### Create database
```
$ mysql -u codingkapoor -p
mysql> CREATE DATABASE notifier;
```

### Create Table
```
mysql> CREATE TABLE `tokens` (
  `id` int(11) NOT NULL,
  `token` varchar(50) NOT NULL,
  `name` varchar(50) NOT NULL,
  PRIMARY KEY (`id`)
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
1. Navigate to /initimations-platform/push-notifications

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

+-----+-------+
| id  | token |
+-----+-------+
| 132 |       |
+-----+-------+
```

## Register the device token to push notification service
### Request
```
curl -X POST \
  http://localhost:3000/token/register/132 \
  -H 'Accept: */*' \
  -H 'Accept-Encoding: gzip, deflate' \
  -H 'Cache-Control: no-cache' \
  -H 'Connection: keep-alive' \
  -H 'Content-Length: 152' \
  -H 'Content-Type: application/json' \
  -H 'cache-control: no-cache' \
  -d '{
	"token": "ExponentPushToken[3b31gGHFrPKEohsGE3XhUM]"
}'
```
### Response
```
200 OK
```
### Verify mysql
```
mysql> select * from tokens;

+-----+-------------------------------------------+
| id  | token                                     |
+-----+-------------------------------------------+
| 132 | ExponentPushToken[3b31gGHFrPKEohsGE3XhUM] |
+-----+-------------------------------------------+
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
  -H 'Accept-Encoding: gzip, deflate' \
  -H 'Cache-Control: no-cache' \
  -H 'Connection: keep-alive' \
  -H 'Content-Length: 152' \
  -H 'Content-Type: application/json' \
  -H 'cache-control: no-cache' \
  -d ''
```
### Response
```
200 OK
```
### Verify mysql
```
mysql> select * from tokens;

+-----+-------+---------------------+
| id  | token | name                |
+-----+-------+---------------------+
| 128 |       | Shivam Kapoor       |
+-----+-------+---------------------+

```