## Database Link (DBLINK)

A **Database Link** enables connectivity between two separate Oracle Databases.
It allows SQL statements on one database to access objects in another.

**Components Required**
* Listener configured on remote DB
* TNS entry configured on local DB
* User credentials on remote DB

**Types of DB Links**

1. **Private DB Link**

> Accessible only by creator.
```
CREATE DATABASE LINK <dblinkname>
CONNECT TO <username> IDENTIFIED BY <password>
USING 'tnsname';
```

2. **Public DB Link**

> Accessible by all users.
```
CREATE PUBLIC DATABASE LINK <dblinkname>
CONNECT TO <username> IDENTIFIED BY <password>
USING 'tnsname';
```

**Testing DBLINK**

```
SELECT SYSDATE FROM dual;

SELECT SYSDATE FROM dual@dblink;

SELECT * FROM scott.emp@dblink;
```
