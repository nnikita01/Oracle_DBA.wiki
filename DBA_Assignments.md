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

