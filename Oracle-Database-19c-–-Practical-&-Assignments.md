### PARAMETER & PASSWORDFILE:
1. Create pfile from spfile to location '/home/oracle/init<sid.ora>'
```
SQL> startup nomount;
SQL> create pfile='/home/oracle/initorcl.ora' from spfile;
```

<img width="728" height="362" alt="Screenshot 2026-01-31 at 2 06 01 PM" src="https://github.com/user-attachments/assets/ed5b3a08-793b-40b6-946f-ec2e943ed29f" />

2. Create password file with sys password as oracle1

```
$ orapwd file=orapworcl entries=10
Password: oracle1
```
<img width="881" height="94" alt="Screenshot 2026-01-31 at 2 32 27 PM" src="https://github.com/user-attachments/assets/7dbf29ca-99a2-4146-999a-e0495f2d633c" />

> While creating the password file, Oracle enforces strict password complexity.
Simple passwords like oracle1 are rejected, so I used a compliant strong password.

```
$ orapwd file=orapworcl password=PwdDba_19c entries=10
```
<img width="897" height="185" alt="Screenshot 2026-01-31 at 2 33 31 PM" src="https://github.com/user-attachments/assets/63c413a0-6563-4c1d-bd26-3951342982de" />

3. Create parameterfile in different location /u01 & start the DB to up and running condition.
```
SQL> startup nomount;
SQL> create pfile='/u01/initorcl.ora' from spfile;
SQL> shut immediate;
SQL> startup pfile='/u01/initorcl.ora';
SQL> select name, open_mode from v$database;
SQL> show parameter spfile;
```
<img width="780" height="574" alt="Screenshot 2026-01-31 at 2 45 12 PM" src="https://github.com/user-attachments/assets/f2ea5cbf-063f-4702-9d52-87847708de6c" />

> Database was started explicitly using a PFILE located in /u01.
Since the instance is running with a PFILE, show parameter spfile returns null,
indicating that no SPFILE is in use.

4. How to check all parameters associated with database?
```
SQL> show parameter;
or
SQL> desc v$parameter;
SQL> select name, value from v$parameter;
```
5. How to change specific parameters with Scope=both/spfile/memory?
```
SQL> alter system set parameter_name = new_value SCOPE = [SPFILE / MEMORY / BOTH];
```
> SCOPE=SPFILE applies changes permanently after restart, SCOPE=MEMORY applies changes temporarily, and SCOPE=BOTH applies changes immediately and permanently.

6. How to check which parameter files required DB bounce for the changes to get reflected?

> To check which parameters require a database bounce (restart) for changes to take effect, we query the V$PARAMETER view and look for ISSYS_MODIFIABLE column, where it shows False then DB bounce is required.

```
SQL> select NAME, VALUE, ISSYS_MODIFIABLE from v$parameter where ISSYS_MODIFIABLE= 'FALSE' order by name;
```
<img width="1012" height="832" alt="Screenshot 2026-01-31 at 3 18 49 PM" src="https://github.com/user-attachments/assets/aa2e895c-c563-4c35-a090-8788e247622e" />

> when ISSYS_MODIFIABLE shows:

> * IMMEDIATE → No restart needed
> * DEFERRED → Takes effect for new sessions only
> * FALSE → Database restart (bounce) required

7. How to check which parameter files which can be change dynamically ?
> It simply means which parameter requires `No DB bounce`.

* Immediate: Changes apply immediately to all sessions.
* Deferred: Changes apply only to new sessions.
```
SQL> select NAME, VALUE, ISSYS_MODIFIABLE from v$parameter where ISSYS_MODIFIABLE= 'IMMEDIATE' order by name;
SQL> select NAME, VALUE, ISSYS_MODIFIABLE from v$parameter where ISSYS_MODIFIABLE= 'DEFERRED' order by name;
```

<img width="1012" height="796" alt="Screenshot 2026-01-31 at 3 31 54 PM" src="https://github.com/user-attachments/assets/bbb487f4-5a83-4ebe-9bba-fa1826735495" />

<img width="1012" height="436" alt="Screenshot 2026-01-31 at 3 32 24 PM" src="https://github.com/user-attachments/assets/c3418064-5ed1-4e32-8b67-782eae07d6c9" />

8. How to check which parameter files cannot be changed?

