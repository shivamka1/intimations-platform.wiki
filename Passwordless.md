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

