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

## Roles and Profiles
### 1. Role

> A **role** is a group of privileges (both **system** and **object** privileges).
Instead of granting multiple privileges individually to each user, we can bundle them into a role and then grant that role to users.

* Creating a User
```
CREATE USER sha IDENTIFIED BY sha;
```

* **Creating Roles**

**Syntax:**
```
CREATE ROLE <role_name>;
```

**Examples:**
```
SQL> CREATE ROLE role1;
SQL> CREATE ROLE role_select;
```

* **Granting Privileges to Roles**

**System Privilege Example:**
```
GRANT CREATE SESSION TO role1;
```

**Object Privilege Example:**
```
GRANT SELECT, UPDATE ON scott.emp TO role_select;
```

* **Assigning Roles to Users**
```
GRANT role1 TO sha;
```
> Now the user sha will have all the privileges included in role1.

### Important Views
* DBA_ROLES = Shows all roles created in the database
* ROLE_TAB_PRIVS = Displays object privileges granted to a role
* ROLE_SYS_PRIVS = Displays system privileges granted to a role
* DBA_ROLE_PRIVS = Shows which users have which roles

* **Nested Roles**

> A role can be granted to another role:
```
GRANT role1 TO role2;
```

* **Revoking a Role**
```
REVOKE role1 FROM user1, user2;
```

### Creating Roles With and Without Passwords

* **Without Password:**
```
CREATE ROLE role10;
GRANT SELECT ON scott.emp TO role10;
GRANT role10 TO nikita;
```

* **With Password:**
```
CREATE ROLE role11 IDENTIFIED BY role11;
GRANT SELECT ON scott.emp TO role11;
GRANT role11 TO nikita;
```
**To use the password-protected role:**
```
SET ROLE role11 IDENTIFIED BY role11;
SELECT * FROM scott.emp;
```

### Role Behavior
* A role can contain both system and object privileges.
* When you modify (add/remove) privileges in an existing role, the changes automatically apply to all users who have that role.
* If a role is password-protected, users need to enable it using the correct password in each new session.

**Example Question:**

> If we add new privileges (e.g., INSERT, DELETE) to an existing role that’s already granted to a user, will the user automatically get those new privileges?
> **Yes, the privileges are updated automatically for all users having that role.**

### 2. Profile

> A **profile** is used to manage and restrict **resource usage** and **password policies** for users. Each user is assigned a profile (by default it’s called **DEFAULT**).

**Types of Resources**

1. Kernel Resources: CPU time, session limits, etc.

2. Password Resources: Password life, complexity, lock time, etc.

**Default Profile**

> When a new user is created and no profile is mentioned, the **DEFAULT profile** is assigned automatically. By default, it allows **unlimited** resource usage. To prevent misuse (like unlimited CPU or memory use), DBAs create custom profiles with specific limits.

* **View to See Profile Details**

```
SELECT PROFILE, RESOURCE_NAME, LIMIT
FROM DBA_PROFILES
WHERE PROFILE = 'DEFAULT';
```
