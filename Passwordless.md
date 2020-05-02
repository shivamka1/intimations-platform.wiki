## Scope
1. Creates fresh one time password (OTP) on every user request provided the request includes email id user is registered with as an employee in the platform. The auto-generated OTP is then mailed to the email id received in the request for the user to log in.
2. Creates a fresh access and refresh token pair on every user request provided the request includes an OTP that has not already expired.
3. Creates fresh access token on every user request provided the request includes valid refresh token.
4. Besides exposing APIs to create OTP, access and refresh tokens, passwordless service also responds to kafka events from the employee service in order to maintain it's list of employees.
    - **EmployeeAddedKafkaEvent** - Adds an employee to it's employee list
    - **EmployeeUpdatedKafkaEvent** - Updates email and roles information of an employee
    - **EmployeeReleasedKafkaEvent**/**EmployeeDeletedKafkaEvent** - Deletes an employee from it's employee list and also deletes any pertaining OTP or refresh token so as to invalidate requests from users not registered an employee in the platform anymore

<br/>

## Setup Mysql
### Create Database
```
CREATE DATABASE intimations_passwordless_schema
```

### Create Tables
```
CREATE TABLE `employees` (
  `ID` bigint NOT NULL,
  `NAME` text NOT NULL,
  `EMAIL` text NOT NULL,
  `ROLES` text NOT NULL,
  PRIMARY KEY (`ID`)
) ;

CREATE TABLE `otps` (
  `OTP` int NOT NULL,
  `EMP_ID` bigint NOT NULL,
  `EMAIL` varchar(254) NOT NULL,
  `ROLES` text NOT NULL,
  `CREATED_AT` text NOT NULL,
  PRIMARY KEY (`EMAIL`)
);

CREATE TABLE `refresh_tokens` (
  `REFRESH_TOKEN` text NOT NULL,
  `EMP_ID` bigint NOT NULL,
  `EMAIL` varchar(254) NOT NULL,
  `CREATED_AT` text NOT NULL,
  PRIMARY KEY (`EMAIL`)
);
```

