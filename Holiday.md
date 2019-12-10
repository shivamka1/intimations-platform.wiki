## Create Table
```
CREATE TABLE `holiday` (
  `ID` bigint(20) NOT NULL AUTO_INCREMENT,
  `DATE` date NOT NULL,
  `OCCASION` text NOT NULL,
  PRIMARY KEY (`ID`)
);
```