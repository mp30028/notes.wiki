1. `SELECT user FROM mysql.user;`
2. `SHOW COLUMNS FROM mysql.user;`

```sql
SELECT
	Host,
	User,
	password_expired,
	User_attributes
FROM
	mysql.user;
```

### To connect to MySql instance with imega/mysql-client
1. Start a container from the image with the client `docker run --rm -it --name=sql-cli imega/mysql-client /bin/sh`
2. In the container shell execute the client  `mysql --host=<ip_address_of_the_docker_host. for example 172.29.80.1> --user=root --password=<the_root_password>`

### User Management
 [Some useful stuff](https://www.prisma.io/dataguide/mysql/authentication-and-authorization/privilege-management#:~:text=If%20the%20user%20account%20you,privileges%20of%20the%20provided%20account.)