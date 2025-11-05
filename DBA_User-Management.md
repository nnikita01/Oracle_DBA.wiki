## Schema & User
* A schema is a logical collection of database objects — like tables, indexes, views, synonyms, and database links — all owned by a specific user.
* Whenever you create a user, a schema with the same name is automatically created.

**Example:**

`User: NIKITA  
Schema: NIKITA`

**Difference between User and Schema:**

* User: Used to connect to the database.
* Schema: The collection of objects owned by that user, accessible to others based on permissions.

### Tablespace & Quota
* A tablespace is a logical storage area where database objects (tables, indexes, etc.) are stored.
* It is linked to one or more datafiles (the physical storage).
* Each user has a default tablespace assigned, and must be given a quota (space limit) to store data.

**Creating a User**

```
CREATE USER sha IDENTIFIED BY sha;
```
> If we don’t specify a tablespace, it goes to the default tablespace.

**Creating a User with Tablespace and Quota**

```
CREATE USER sha1 IDENTIFIED BY sha
DEFAULT TABLESPACE xyz
QUOTA 20M ON xyz;
```
**Assigning quota to an existing user**

```
ALTER USER sha1 QUOTA 20M ON xyz;
```

**Changing default tablespace**

```
ALTER USER sha1 DEFAULT TABLESPACE users;
```

**Unlocking a user account**

```
ALTER USER sha1 ACCOUNT UNLOCK;
```

**Changing user password**

```
ALTER USER sha1 IDENTIFIED BY new_password;
```

**Dropping a user**

```
DROP USER sha1;
```

## Privileges

There are two types of privileges in Oracle:

1. System Privileges – Allow performing actions on the entire database.

2. Object Privileges – Allow performing actions on specific objects (like tables, views).

### System Privileges Examples

* CREATE SESSION
* CREATE TABLE
* CREATE VIEW
* CREATE INDEX
* CREATE SYNONYM
* CREATE DATABASE LINK

**Granting System Privileges**

```
GRANT CREATE SESSION TO sha1;
GRANT CREATE TABLE TO sha1;
```

**Revoking System Privileges**

```
REVOKE CREATE SESSION FROM sha1;
```

### Object Privileges Examples

* SELECT
* INSERT
* UPDATE
* DELETE

**Granting Object Privileges**

```
GRANT SELECT ON scott.emp TO sha1;
GRANT SELECT, UPDATE ON sha2.t1 TO sha3;
```

**Revoking Object Privileges**

```
REVOKE SELECT ON scott.emp FROM sha1;
```

### Viewing Privileges

1. DBA_SYS_PRIVS = Shows system privileges
2. DBA_TAB_PRIVS = Shows object privileges

**Example:**

```
SELECT * FROM DBA_SYS_PRIVS;
SELECT * FROM DBA_TAB_PRIVS;
```

## Admin & Grant Options

### With Admin Option

* Used with system privileges.
* Allows the grantee to grant that privilege to other users.

**Example:**
```
GRANT CREATE SESSION TO nikita WITH ADMIN OPTION;
```
> Now Nikita can give CREATE SESSION privilege to others.

> **If Nikita’s privilege is later revoked,**
**→ the privileges she gave to others remain unaffected (system privileges are not auto-revoked).**

### With Grant Option

* Used with object privileges.
* Allows the grantee to grant object privileges (like SELECT, INSERT, UPDATE, DELETE) to others.

**Example:**
```
GRANT SELECT ON sha3.t1 TO nikita WITH GRANT OPTION;
```

> **If Nikita’s object privilege is revoked,**
**→ the privileges she gave to others will also be revoked (object privileges are auto-revoked).**





