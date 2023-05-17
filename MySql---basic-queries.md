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