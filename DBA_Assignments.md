## Assignment 01. PARAMETER & PASSWORDFILE:

1. Create pfile from spfile to location '/home/oracle/init<sid.ora>'

```
SQL> CREATE PFILE='/home/oracle/initORCL.ora' FROM SPFILE;
```
<img width="725" height="64" alt="Screenshot 2025-10-31 at 9 35 06 PM" src="https://github.com/user-attachments/assets/c8e1fb4c-71e6-419a-8ee8-de6d033ccc4a" />

2. Create password file with sys password as oracle1

3. Create parameterfile in different location /u01 & start the DB to up and running condition.

```
SQL> startup;

SQL> create pfile='/u01/initprod.ora' from spfile;

SQL> shut immediate;

SQL> startup pfile='/u01/initprod.ora';
```

<img width="1056" height="854" alt="Screenshot 2025-10-31 at 9 45 51 PM" src="https://github.com/user-attachments/assets/8e01984d-7bb6-4aa1-9269-9fc3ac688cdc" />

4. How to check all parameters associated with database?

```
SQL> desc v$parameter;

SQL> select NAME, VALUE, ISSYS_MODIFIABLE from v$parameter order by name;

SQL> col name for a40
SQL> col value for a60
SQL> col issys_modifiable for a20

SQL> set line 200 
SQL> set pagesize 100

SQL> **/** _( to re-run the statment )_

```

<img width="1440" height="811" alt="Screenshot 2025-10-31 at 10 06 24 PM" src="https://github.com/user-attachments/assets/6ad8a122-cbb3-46ca-aa82-0c21dbf21a4e" />

5. How to change specific parameters with Scope=both/spfile/memory?

```
ALTER SYSTEM SET parameter_name = new_value SCOPE = MEMORY/SPFILE/BOTH;
```

> SCOPE=MEMORY applies temporarily, SCOPE=SPFILE applies permanently after restart, and SCOPE=BOTH applies immediately and permanently.

6. How to check which parameter files required DB bounce for the changes to get reflected?

> To check which parameters require a database bounce (restart) for changes to take effect, 
we query the V$PARAMETER view and look for ISSYS_MODIFIABLE column, if it shows False then DB bounce is required.

```
select NAME, VALUE, ISSYS_MODIFIABLE 
from V$PARAMETER 
order by NAME;
```
> when ISSYS_MODIFIABLE shows:
> * IMMEDIATE → No restart needed
> * DEFERRED → Takes effect for new sessions only
> * FALSE → Database restart (bounce) required

7. How to check which parameter files which can be change dynamically ?

8. How to check which parameter files cannot be changed?

***

## Assignment 02. User & Privileges
### User Administration:

1. Create a user named as SHAUSR
```
create user shausr identified by sha;
```
2. How to check number of user and their account status at DB level?
```
desc dba_users;

select count(*) from dba_users;

select username, account_status from dba_users;
```
<img width="1090" height="702" alt="Screenshot 2025-11-17 at 10 41 28 PM" src="https://github.com/user-attachments/assets/1d19d593-dd5d-429a-850c-260e25e6450e" />
<img width="1090" height="834" alt="Screenshot 2025-11-17 at 10 42 20 PM" src="https://github.com/user-attachments/assets/3f669d46-2b4e-4c53-9713-4f0e7812a084" />

3. How to lock user account?
```
alter user shausr account lock;
```
<img width="1090" height="183" alt="Screenshot 2025-11-17 at 10 48 03 PM" src="https://github.com/user-attachments/assets/3495f2b9-ecc0-4c18-b9ad-75a256f2188f" />

4. How to unlock user account?
```
alter user shausr account unlock;
```
<img width="1090" height="183" alt="Screenshot 2025-11-17 at 10 49 05 PM" src="https://github.com/user-attachments/assets/347bc142-bcc0-45ad-848b-f030fa968175" />

5. How to identify the default tablespace allocated to particular user?
```
select username, default_tablespace from dba_users where username='SHAUSR';
```
<img width="1090" height="142" alt="Screenshot 2025-11-17 at 10 53 07 PM" src="https://github.com/user-attachments/assets/62869faf-19fb-4ae3-91d6-20b4ea8330f6" />

6. How to drop a user normally and with cascade option?
* to drop a user normally
```
drop user shausr; 
```
* to drop a user with cascade option
```
drop user shausr cascade;
```

7. How to check system privileges assigned to a user?
```
select grantee, privilege from dba_sys_privs;
```
8. How to check object privileges assigned to a user?
```
select grantee, privilege from dba_tab_privs;
```
9. How to check what roles is assigned to a user?
```
select grantee, granted_role from dba_role_privs;
```
10. Create a script to kill all session of a specific user?

### Privileges:

1. Grant system privs(create session, create tablespace) to user SHAUSR.
```
grant create session to shausr;

grant create tablespace to shausr;
```
2. Grant system privs(create session, create tablespace) to user SHAUSR1 with admin option.
```
create user shausr1 identified by sha;

grant create session to shausr1 with admin option;

grant create tablespace to shausr1 with admin option;
```
3. How to check which user had admin privs?
```
select grantee, privilege from dba_sys_privs where admin_option='YES';
```
<img width="1440" height="900" alt="Screenshot 2025-11-17 at 11 26 59 PM" src="https://github.com/user-attachments/assets/a1a5b99f-df9a-484e-96cd-a5d0ebf8fecd" />

4. Grant object privs (Select, Insert) to user SHAUSR to access and insert HR.Employees table.
```
grant select, insert on hr.employees to shausr;
```
5. Grant object privs (Select, Update) to user SHAUSR1 to access and append HR.Employees tables with Grant option. 
```
grant select, update on hr.employees to shausr1 with grant option;
```
6. Create a read user "SHA_READ" and grant Select privs to access all HR schemas database objects. (with script) 

7. Revoke system privs (Create Session, Create Tablespace) from user SHAUSR.
```
revoke create session, create tablespace from shausr;
```
8. Revoke object privs (Select, Insert) from user SHAUSR to restrict access HR.Employees tables.
```
revoke select, insert on hr.employees from shausr;
```

***

## Assignment 03. Role and Profile
### Role:

1. Create a role named as SHAR1.
```
create role shar1;
```
2. Grant create session, create tablespace privs to role SHAR1.
```
grant create session, create tablespace to shar1;
```
3. Grant role SHAR1 to user SHAUSR.
```
grant shar1 to shausr;
```
4. Revoke role SHAR1 to user SHAUSR.
```
revoke shar1 from shausr;
```
5. How to check what privs is present in specific roles?
```
desc dba_sys_privs;

select role, privilege
from dba_sys_privs
where role = '<ROLE_NAME>';


desc dba_tab_privs;

select role, owner, table_name, privilege
from dba_tab_privs
where role = '<ROLE_NAME>';
```
6. How to check how many roles are created at DB level?

> view is: dba_roles
```
select COUNT(*)
from dba_roles;
```

### Profile:
1. How to check what is the default profile associated with Database?
```
select profile, resource_name, limit
from dba_profiles
where profile = 'DEFAULT';
```
2. How to create profile SHA_PR?
```
create profile sha_pr limit
SESSIONS_PER_USER 4
IDLE_TIME 30
FAILED_LOGIN_ATTEMPTS 3;
```
3. Create a profile with password limits: PASSWORD GRACE TIME 10.
```
create profile sha_gt limit
PASSWORD_GRACE_TIME 10;
```
4. Create a profile with resource limits: SESSIONS PER USER UNLIMITED.
```
create profile sha_spu limit
SESSIONS_PER_USER unlimited;
```
5. How to assign a profile SHA_PR to user SHAUSR.
```
alter user shausr profile sha_pr;
```

***
## Assignment 04. Listener & Tnsnames
1. Create listener with port 1721 via netmgr.

<img width="1364" height="815" alt="Screenshot 2025-11-18 at 6 48 20 AM" src="https://github.com/user-attachments/assets/a55c0b44-844f-4ac0-b122-0e31f24b56ef" />

2. Create Tnsnames file with manual method

<img width="1440" height="898" alt="Screenshot 2025-11-18 at 6 53 56 AM" src="https://github.com/user-attachments/assets/71d82a25-6ef8-4c49-a487-44f769a2a344" />

3. 