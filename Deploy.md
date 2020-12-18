# Dev Env
When the project is built and started in the development environment, the lagom framework takes care of starting service locator, service gateway, cassandra and kafka as embedded services besides starting all other user defined services. This includes automcatic creation of keyspaces and column families in cassandra. Kafka topics are created by the broker, as per default broker configuration, when the producer tries to write a message to a topic for the first time.

## Setup Mysql
Setting up mysql in dev env is a rather involved process. We need to create a user and schemas manually. The tables are however created by services themselves when found missing.
1. Create User
```
$ sudo mysql -u root -p
mysql> CREATE USER 'iamsmkr'@'localhost' IDENTIFIED BY 'iamsmkr';
mysql> GRANT ALL PRIVILEGES ON * . * TO 'iamsmkr'@'localhost';
```

You may need to check/update the password validation policies in mysql
```
mysql> CREATE USER 'iamsmkr'@'localhost' IDENTIFIED BY 'iamsmkr';
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements

mysql> SHOW VARIABLES LIKE 'validate_password%';
+--------------------------------------+--------+
| Variable_name                        | Value  |
+--------------------------------------+--------+
| validate_password.check_user_name    | ON     |
| validate_password.dictionary_file    |        |
| validate_password.length             | 8      |
| validate_password.mixed_case_count   | 1      |
| validate_password.number_count       | 1      |
| validate_password.policy             | MEDIUM |
| validate_password.special_char_count | 1      |
+--------------------------------------+--------+

mysql> SET GLOBAL validate_password.policy=LOW;
Query OK, 0 rows affected (0.00 sec)

mysql> SET GLOBAL validate_password.length=7;
Query OK, 0 rows affected (0.00 sec)

mysql> CREATE USER 'iamsmkr'@'localhost' IDENTIFIED BY 'iamsmkr';
Query OK, 0 rows affected (0.01 sec)

mysql> GRANT ALL PRIVILEGES ON * . * TO 'iamsmkr'@'localhost';
Query OK, 0 rows affected (0.01 sec)
```

<br/>

2. Create Schemas
```
mysql> CREATE DATABASE intimations_employee_schema;
mysql> CREATE DATABASE intimations_holiday_schema;
mysql> CREATE DATABASE intimations_notifier_schema;
mysql> CREATE DATABASE intimations_passwordless_schema;
```

<br/>

## Configure Nginx
The purpose of a nginx in our environment is to:
1. Reverse proxy all the requests from front-end, at a single and unique interface and port, to all the lagom services.
2. Serve static contents, such as, list of holidays & wfh/leaves policies.

Configuration involves following steps:
1. Configure a new site `intimations.glassbeam.com` under `/etc/nginx/sites-available` with the following configurations:
```
server {
    listen 80;
  
    location ^~ /assets {
        root  /var/www/intimations;
    }

      location ^~ /api/employees {
          proxy_pass http://localhost:53823;
      }

    location ^~ /api/holidays {
        proxy_pass http://localhost:53358;
    }

    location ^~ /api/passwordless {
	proxy_pass http://localhost:60926;
    }

    location ^~ /api/notifier {
        proxy_pass http://localhost:49785;
    }
}
```

&nbsp;&nbsp;&nbsp;&nbsp;**Note**: Notice the ports in the `proxy_pass` settings. These are the ports on which lagom services are always started. You can read how services are assigned consistent ports [here](https://www.lagomframework.com/documentation/1.5.x/scala/ConfiguringServicesInDevelopment.html#How-are-ports-assigned-to-services?).

<br/>

2. Create a `default` soft link under `/etc/nginx/sites-enabled` like so:
```
$ ln -s /etc/nginx/sites-available/intimations.glassbeam.com default
```

<br/>

3. Copy static content to `/var/www/intimations/assets`
```
$ pwd
/var/www/intimations/assets

$ ls
holidays.pdf  wfh-policy.pdf  leave-policy.pdf
```

<br/>

4. Restart nginx
```
sudo systemctl restart nginx
```

<br/>

5. See if the resources are accessible at `http://localhost/assets/holidays.pdf`, etc.

<br/>

## Clone Repo
We are good to clone the repo now.
```
$ git clone git@github.com:iamsmkr/intimations-platform.git
```

<br/>

## Configure All Services
Each service requires to be configured before being started. These may involve configuring databases, authorization keys, mailer, etc.

[Employee](https://github.com/iamsmkr/intimations-platform/wiki/Employee#configurations), [Holiday](https://github.com/iamsmkr/intimations-platform/wiki/Holiday#configurations), [Notifier](https://github.com/iamsmkr/intimations-platform/wiki/Notifier#configurations) & [Passwordless](https://github.com/iamsmkr/intimations-platform/wiki/Passwordless#configurations)

<br/>

## Start All Services
1. We can now start all the services with a single `runAll` sbt command

```
$ cd intimations-platform
$ sbt
sbt> runAll
```

&nbsp;&nbsp;&nbsp;&nbsp;We can also start the services in the debug mode, like so:
```
// To start in debug mode
$ sbt -jvm-debug 5005 runAll
```

2. Verify if all the services are available & running at the service gateway url
```
$ curl http://localhost:9008/services
[
   {
      "name":"notifier",
      "url":"http://127.0.0.1:49785",
      "portName":null
   },
   {
      "name":"passwordless",
      "url":"http://127.0.0.1:60926",
      "portName":null
   },
   {
      "name":"employee",
      "url":"http://127.0.0.1:53823",
      "portName":"http"
   },
   {
      "name":"holiday",
      "url":"http://127.0.0.1:53358",
      "portName":null
   },
   {
      "name":"holiday",
      "url":"http://127.0.0.1:53358",
      "portName":"http"
   },
   {
      "name":"cas_native",
      "url":"tcp://127.0.0.1:4000/cas_native",
      "portName":null
   },
   {
      "name":"audit",
      "url":"http://127.0.0.1:51496",
      "portName":null
   },
   {
      "name":"audit",
      "url":"http://127.0.0.1:51496",
      "portName":"http"
   },
   {
      "name":"notifier",
      "url":"http://127.0.0.1:49785",
      "portName":"http"
   },
   {
      "name":"employee",
      "url":"http://127.0.0.1:53823",
      "portName":null
   },
   {
      "name":"passwordless",
      "url":"http://127.0.0.1:60926",
      "portName":"http"
   },
   {
      "name":"kafka_native",
      "url":"tcp://localhost:9092/kafka_native",
      "portName":null
   }
]
```

<br/>

## Final Step
Before we can start making [API requests](https://documenter.getpostman.com/view/9327132/SzmZe1KQ?version=latest) to our services, we need to first [create the first admin employee](https://github.com/iamsmkr/intimations-platform/wiki/Deploy#create-first-admin-employee) in our system which is a more involved process. This step however is common to both development and production environment.

<br/>

# Prod Env
Deployment in production environment is intended for minikube kubernetes cluster as of now assuming we could be k8s manifest ready by the time we have EKS account available at our disposal.

## Setup Databases
In the prod env, databases *(mysql & casssandra)* are required to be set up as an unmanaged *(unlike embedded cassandra instance in lagom dev env)* external service *(outside kubernetes cluster)*, involving manual creation of *keyspaces*, *column families*, *schema* and *tables*. Also, cassandra is provisioned as a single node cluster instance. This could easily be changed if the required resources are available.

#### Cassandra 
Create [Keyspaces/Column Families](https://github.com/iamsmkr/intimations-platform/blob/master/deploy/sqls/cass.sql)

#### Mysql
1. Create User
```
$ mysql -u root -p
mysql> CREATE USER 'iamsmkr'@'localhost' IDENTIFIED BY 'iamsmkr';
mysql> GRANT ALL PRIVILEGES ON * . * TO 'iamsmkr'@'localhost';
```

2. Create Schema/Tables: [Employee](https://github.com/iamsmkr/intimations-platform/blob/master/deploy/sqls/mysql.sql#L1), [Holiday](https://github.com/iamsmkr/intimations-platform/blob/master/deploy/sqls/mysql.sql#L76), [Notifier](https://github.com/iamsmkr/intimations-platform/blob/master/deploy/sqls/mysql.sql#L106) and [Passwordless](https://github.com/iamsmkr/intimations-platform/blob/master/deploy/sqls/mysql.sql#L137)
```
mysql -u iamsmkr -p < deploy/sqls/mysql.sql
```

<br/>

## Setup Middleware
In the prod env, kafka broker is required to be set up as an unmanaged *(unlike embedded kafka instance in lagom dev env)* external service *(outside kubernetes cluster)*, involving manual configuration. Also, kafka and zookeeper are provisioned as a single node cluster instance. This could easily be changed if required resources are available. The kafka topic however is still expected to be created by the broker when the producer tries to write message to the topic for the first time. This could be configured otherwise, if desired.

Since the services from inside the kubernetes cluster will try to reach out to the kafka instance installed on the host node and we may also need to follow messages written to the kafka topics locally, we would need to provision two separate listeners, *INTERNAL* & *EXTERNAL*, for internal kafka consumer and external kafka producer, respectively.

```
listeners=INTERNAL://0.0.0.0:9093,EXTERNAL://0.0.0.0:9092
listener.security.protocol.map=INTERNAL:PLAINTEXT,EXTERNAL:PLAINTEXT
advertised.listeners=INTERNAL://localhost:9093,EXTERNAL://10.0.2.2:9092
inter.broker.listener.name=INTERNAL
```

The ip address for the external listerner mentioned against the `advertised.listeners` setting is the ip address of the host machine identified from inside the cluster which could be grabbed with the following command:
```
minikube ssh "route -n | grep ^0.0.0.0 | awk '{ print \$2 }'"
```

Following which we can start zookeeper and kafka instances, like so:
```
nohup bin/zookeeper-server-start.sh config/zookeeper.properties &
nohup bin/kafka-server-start.sh config/server.properties &
```

<br/>

## Setup Reverse Proxies
In the prod env that involves setting up minikube cluster on a host machine, we would need to provision two separate reverse proxy instances, one to reverse proxy requests coming into the kubernetes cluster and one to reverse proxy requests coming onto the host interface and port.

Setting up reverse proxy inside the kubernetes cluster is done as part of provisioning [ingress controller](https://github.com/iamsmkr/intimations-platform/blob/master/deploy/k8s/ingress-service.yaml) while setting up reverse proxy on the host machine requires manually configuration with the following steps:

1. Configure a new site `intimations.glassbeam.com` under `/etc/nginx/sites-available` with the following configurations:
```
server {
    listen 80;
  
    location / {
        proxy_pass http://192.168.99.103:80;
    }
}
```

The ip address mentioned against the `proxy_pass` setting is the ip address of the minikube cluster on the host machine.

<br/>

2. Create a `default` soft link under `/etc/nginx/sites-enabled` like so:
```
$ ln -s /etc/nginx/sites-available/intimations.glassbeam.com default
```

<br/>

3. Copy static content to `/var/www/intimations/assets`
```
$ pwd
/var/www/intimations/assets

$ ls
holidays.pdf  wfh-policy.pdf  leave-policy.pdf
```

<br/>

4. Restart nginx
```
sudo systemctl restart nginx
```

<br/>

5. See if the resources are accessible at `http://localhost/assets/holidays.pdf`, etc.

<br/>

## Configure Services
Our platform services could be configured via following kubernetes manifests:
1. Deployment [k8s manifests](https://github.com/iamsmkr/intimations-platform/blob/master/deploy/k8s)
2. Secrets i.e., [Mailer](https://github.com/iamsmkr/intimations-platform/blob/master/deploy/secrets/mailer.conf), [Mysql](https://github.com/iamsmkr/intimations-platform/blob/master/deploy/secrets/mysql.conf), [Public Authorization Key](https://github.com/iamsmkr/intimations-platform/blob/master/deploy/secrets/signature-public-jwks.conf), [Private Authorization Key](https://github.com/iamsmkr/intimations-platform/blob/master/deploy/secrets/signature-private-jwks.conf)

<br/>

## Create K8S objects

1. Start minikube cluster
```
$ minikube --vm-driver=virtualbox start
```

<br/>

2. Enable ingress on minikube
```
$ minikube addons enable ingress
```

<br/>

3. Connect docker api to minikube docker instance. This will allow the publish docker images to appear inside the kubernetes cluster. Also, all other the docker commands will apply to the kubernetes cluster.
```
$ eval $(minikube -p minikube docker-env)
```

<br/>

4. Publish docker images
```
$ sbt docker:publishLocal -Ddocker.username=codingkapoor -Ddocker.registry=index.docker.io
```

<br/>

5. Create secrets
```
$ kubectl create secret generic application-secret --from-literal=secret="$(openssl rand -base64 48)"

$ kubectl create secret generic mailer-secret --from-file=./deploy/secrets/mailer.conf
$ kubectl create secret generic mysql-secret --from-file=./deploy/secrets/mysql.conf

// Create authorization keys @https://mkjwk.org/
$ kubectl create secret generic signature-private-secret --from-file=./deploy/secrets/signature-private-jwks.conf
$ kubectl create secret generic signature-public-secret --from-file=./deploy/secrets/signature-public-jwks.conf
```

<br/>

6. Create config map
```
$ kubectl apply -f deploy/k8s/common-config-map.yaml
```

<br/>

7. Create roles and role bindings
```
$ kubectl apply -f deploy/k8s/rbac.yaml
```

<br/>

8. Create cassandra endpoints and cluster ip service
```
$ kubectl apply -f deploy/k8s/cassandra-endpoints.yaml
$ kubectl apply -f deploy/k8s/cassandra-cluster-ip-service.yaml
```

<br/>

9. Create kafka endpoints and cluster ip service
```
$ kubectl apply -f deploy/k8s/kafka-endpoints.yaml
$ kubectl apply -f deploy/k8s/kafka-cluster-ip-service.yaml
```

<br/>

10. Create mysql endpoints and cluster ip service
```
$ kubectl apply -f deploy/k8s/mysql-endpoints.yaml
$ kubectl apply -f deploy/k8s/mysql-cluster-ip-service.yaml
```

<br/>

11. Create service deployements and pertaining cluster ip services
```
$ kubectl apply -f deploy/k8s/employee-deployment.yaml
$ kubectl apply -f deploy/k8s/employee-cluster-ip-service.yaml

$ kubectl apply -f deploy/k8s/passwordless-deployment.yaml
$ kubectl apply -f deploy/k8s/passwordless-cluster-ip-service.yaml

$ kubectl apply -f deploy/k8s/notifier-deployment.yaml
$ kubectl apply -f deploy/k8s/notifier-cluster-ip-service.yaml

$ kubectl apply -f deploy/k8s/holiday-deployment.yaml
$ kubectl apply -f deploy/k8s/holiday-cluster-ip-service.yaml
```

<br/>

12. Create ingress service
```
$ kubectl apply -f deploy/k8s/ingress-service.yaml
```

<br/>

## Create First Admin Employee

All platform APIs are authenticated and authorized. Adding any employee in the platform would require an already existing employee with an admin role. This brings us to the chicken-egg problem where we would need an employee to create an employee. The solution to overcome this problem and setup our first admin employee in the system is a hack that includes following steps:
  1. Create temporary entries for a temporary employee with an admin role in the `employees` tables in both `intimations_employee_schema` and `intimations_passwordless_schema` databases, like so:

	$ mysql -u iamsmkr -p
	mysql> USE intimations_employee_schema;
	mysql> INSERT INTO `employees` (`ID`, `NAME`, `GENDER`, `DOJ`, `DOR`, `DESIGNATION`, `PFN`, `PHONE`, `EMAIL`, `CITY`, `STATE`, `COUNTRY`, `EARNED_LEAVES`, `CURRENT_YEAR_EARNED_LEAVES`, `SICK_LEAVES`, `EXTRA_LEAVES`, `ROLES`) VALUES (129, 'Admin Kapoor', 'M', '2010-07-19', NULL, 'VP & Operations Director', 'PYKRP00452140000000085', '+91-9987657682', 'admin.kapoor@gmail.com', 'Bangalore', 'Karnataka', 'India', 21, 12, 0, 0, 'Admin');

	mysql> USE intimations_passwordless_schema;
	mysql> INSERT INTO `employees` (`ID`, `NAME`, `EMAIL`, `ROLES`) VALUES (129, 'Admin Kapoor', 'admin.kapoor@gmail.com', 'Admin');

<br/>

  2. Create a temporary access token to this newly added admin employee using json web keys (jwk) using an online utility such as https://jwt.io/ or via some command line tool with the following info. Make sure to modify the `exp` access token attribute to make it valid for usage.

#### Header
	{
	  "alg": "RS256"
	}

<br/>

#### Payload
	{
	  "sub": "129",
	  "roles": [
		"Admin"
	  ],
	  "type": "Access",
	  "exp": 1596069515,
	  "iat": 1582309515,
	  "jti": "0b3e6d6d-1a21-486c-aca0-8b4c23d58fad"
	}
		
<br/>

  3. Use the generated JWT to create a new admin via create employee API, like so:

#### Create Employee
		
	curl --location --request POST 'http://localhost:9000/api/employees' \
	--header 'Content-Type: application/json' \
	--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJzdWIiOiIxMjkiLCJyb2xlcyI6WyJBZG1pbiJdLCJ0eXBlIjoiQWNjZXNzIiwiZXhwIjoxNTk2MDY5NTE1LCJpYXQiOjE1ODIzMDk1MTUsImp0aSI6IjBiM2U2ZDZkLTFhMjEtNDg2Yy1hY2EwLThiNGMyM2Q1OGZhZCJ9.Yr9MUXvDvVIYcM3FBlOuYPNOw7geq8AEkQDLamaA2fuoO-5OngQquVWXVgniofsHuoAvEZtQ7IZOhawQyeFayYui_THvMlWN0c8JniPl4EEKtCUmCM2t-h7Qai7Gee2ttjDn44Uyk5Ror1C_GmeCwmgi2MyRUuynlsML6Yelfr3_K2lEHbV_G1ErcUw5CALEIE5PHej8WqRNz0077pXw6NPu9E_8f4_0Rfhdg0245iYas7BmPs1MCcI6jxCe_9Wq2_BZ2uHmSM1JiucqsbxHXxhSewTEpCqZFIQDoKIE6ICLjirbYAYhN-pL47dhiE0HsLtA-fP0GN6_cbIqsuw_A3keuSydOiweiFZ7zo-t4O5KlkdQhsGF4HkPZ1f1YmHtTOjsr0l3I-uL0I_lH7PtZQ--9RNX6BX93SA5LLhztbFKPe0_DS2gYq_RmMGITIxDLPnI3GTVghMpYwzYELGCKiG3MI3riEJkDG1okRm-vFT4JT3NsApK_RAQr0-Iz4Gf_xqFlMgzjGotapuinxYM2sXacIxRsN2e1s9Bm-C4HNA5GG65dhz6Bk2sfSevlWE3A_dvVTCoJfFxkLTVBqWMZC-g3CZ_oEZ1X-o4VXzqd8oC3ZRi8YHQ1_vIbpgYoOw0-wxWCQ64uy25yFpdHQoXzVHR135wVaoMrwJZHiysBRs' \
	--header 'Content-Type: text/plain' \
	--data-raw '{
		"id": 128,
		"name": "Shivam Kapoor",
		"gender": "M",
		"doj": "2017-11-16",
		"designation": "Sr. Big Data Developer",
		"pfn": "PYKRP00452140000000087",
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
			"earned": 9.5,
			"currentYearEarned": 6.5,
			"sick": 0.5,
			"extra": 0
		},
		"roles": ["Employee","Admin"]
	}'

<br/>

#### Verify Cassandra

	$ cqlsh localhost 4000
	cqlsh> USE intimations;
	cqlsh:intimations> select * from messages ;

	 persistence_id                                 | partition_nr | sequence_nr | timestamp                            | timebucket | used | event                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | event_manifest | message | meta | meta_ser_id | meta_ser_manifest | ser_id  | ser_manifest                                                          | tag1                                                                  | tag2 | tag3 | writer_uuid
	------------------------------------------------+--------------+-------------+--------------------------------------+------------+------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+----------------+---------+------+-------------+-------------------+---------+-----------------------------------------------------------------------+-----------------------------------------------------------------------+------+------+--------------------------------------
					  EmployeePersistenceEntity|128 |            0 |           1 | d3bbfec0-8c65-11ea-8ac5-e9648a2405e2 |   20200502 | True | 0x7b226964223a3132382c226e616d65223a2253686976616d204b61706f6f72222c2267656e646572223a224d222c22646f6a223a22323031372d31312d3136222c2264657369676e6174696f6e223a2253722e20426967204461746120446576656c6f706572222c2270666e223a2250594b52503030343532313430303030303030303837222c22636f6e74616374496e666f223a7b2270686f6e65223a222b39312d39363633303036353534222c22656d61696c223a226d61696c4073686976616d6b61706f6f722e636f6d227d2c226c6f636174696f6e223a7b2263697479223a2242616e67616c6f7265222c227374617465223a224b61726e6174616b61222c22636f756e747279223a22496e646961227d2c226c6561766573223a7b226561726e6564223a392e352c2263757272656e74596561724561726e6564223a362e352c227369636b223a302e352c226578747261223a307d2c22726f6c6573223a5b22456d706c6f796565222c2241646d696e225d7d |                |    null | null |        null |              null | 1000004 | com.iamsmkr.employee.impl.persistence.write.models.EmployeeAdded | com.iamsmkr.employee.impl.persistence.write.models.EmployeeEvent | null | null | 7978b6cf-f8e7-46e9-8995-2ea233a249bc
		/sharding/kafkaProducer-employeeCoordinator |            0 |           1 | 0e693010-8c48-11ea-8ac5-e9648a2405e2 |   20200502 | True |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 0x0a66616b6b612e7463703a2f2f656d706c6f7965652d696d706c2d6170706c69636174696f6e403132372e302e302e313a33333637352f73797374656d2f7368617264696e672f6b61666b6150726f64756365722d656d706c6f7965652331373134373039313233 |                |    null | null |        null |              null |      13 |                                                                    AB |                                                                  null | null | null | 428acb52-5820-49c5-b043-f4abcc80c5ce
		/sharding/kafkaProducer-employeeCoordinator |            0 |           2 | 0e6fe6d0-8c48-11ea-8ac5-e9648a2405e2 |   20200502 | True |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           0x0a0973696e676c65746f6e1266616b6b612e7463703a2f2f656d706c6f7965652d696d706c2d6170706c69636174696f6e403132372e302e302e313a33333637352f73797374656d2f7368617264696e672f6b61666b6150726f64756365722d656d706c6f7965652331373134373039313233 |                |    null | null |        null |              null |      13 |                                                                    AF |                                                                  null | null | null | 428acb52-5820-49c5-b043-f4abcc80c5ce
		/sharding/kafkaProducer-employeeCoordinator |            0 |           3 | ee47b700-8c49-11ea-8ac5-e9648a2405e2 |   20200502 | True |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           0x0a0973696e676c65746f6e |                |    null | null |        null |              null |      13 |                                                                    AG |                                                                  null | null | null | 428acb52-5820-49c5-b043-f4abcc80c5ce
		/sharding/kafkaProducer-employeeCoordinator |            0 |           4 | ee493da0-8c49-11ea-8ac5-e9648a2405e2 |   20200502 | True 

<br/>

#### Verify Kafka

	$ kafka-topics.sh --zookeeper localhost:2181 --list
	__consumer_offsets
	employee

	$ kafka-console-consumer.sh --topic employee --bootstrap-server localhost:9093 --from-beginning
	{"leaves":{"earned":9.5,"currentYearEarned":6.5,"sick":0.5,"extra":0},"contactInfo":{"phone":"+91-9663006554","email":"mail@shivamkapoor.com"},"gender":"M","roles":["Employee","Admin"],"name":"Shivam Kapoor","pfn":"PYKRP00452140000000087","location":{"city":"Bangalore","state":"Karnataka","country":"India"},"designation":"Sr. Big Data Developer","id":128,"type":"EmployeeAddedKafkaEvent","doj":"2017-11-16"}

<br/>

#### Verify Mysql

	$ mysql -u iamsmkr -p
	mysql> USE intimations_employee_schema;
	mysql> SELECT * FROM employee;

	+-----+---------------+------------------------+----------------+
	| ID  | NAME          | EMAIL                  | ROLES          |
	+-----+---------------+------------------------+----------------+
	| 128 | Shivam Kapoor | mail@shivamkapoor.com  | Employee,Admin |
	| 129 | Admin Kapoor  | admin.kapoor@gmail.com | Admin          |
	+-----+---------------+------------------------+----------------+
	2 rows in set (0.00 sec)

<br/>

  4. Delete the temporary admin employee created at step 2

	$ mysql -u iamsmkr -p
	mysql> USE intimations_employee_schema;
	mysql> DELETE FROM employees WHERE ID = 129;
	Query OK, 1 row affected (0.02 sec)

	mysql> USE intimations_passwordless_schema;
	mysql> DELETE FROM employees WHERE ID = 129;
	Query OK, 1 row affected (0.02 sec)

