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

### PROCESS & SESSION:
1. How to check total/active/inactive session?


```
select count(*) as total_sessions from v$session;

select count(*) as active_sessions from v$session where status = 'ACTIVE';

select count(*) as inactive_session from v$session where status = 'INACTIVE';

select status, count(*) as all_sessions from v$session group by status;
```

<img width="822" height="479" alt="Screenshot 2026-02-14 at 5 46 36 PM" src="https://github.com/user-attachments/assets/922f0624-8341-4c36-807c-1151b458fba0" />

2. How to identify and kill inactive session?

* to identify inactive session
```
select SID, SERIAL#, USER, USERNAME, STATUS from v$session where status = 'INACTIVE';
```
* to kill an inactive session
```
alter system kill session <'SID','SERIAL'>;
```
<img width="850" height="135" alt="Screenshot 2026-02-14 at 6 05 11 PM" src="https://github.com/user-attachments/assets/8e0b73f6-06f6-484a-a6c1-9da5c49cf73f" />

3. How to kill multiple inactive session via script?
4. Commands to check blocking session?
```
SQL> select  SID, SERIAL#,BLOCKING_SESSION from v$session where blocking_session is not null;

no rows selected

```

5. How to increase process parameters?
```
SQL> show parameter processes;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
aq_tm_processes 		     integer	 1
db_writer_processes		     integer	 1
gcs_server_processes		     integer	 0
global_txn_processes		     integer	 1
job_queue_processes		     integer	 40
log_archive_max_processes	     integer	 4
processes			     integer	 300
SQL> select name, value, issys_modifiable from v$parameter where name = 'processes';

NAME		VALUE		ISSYS_MODIFIABLE
--------------- --------------- --------------------
processes	300		FALSE

SQL> alter system set processes=400 scope=spfile;

System altered.
SQL> shut immediate;
Database closed.
Database dismounted.
ORACLE instance shut down.

SQL> startup;
ORACLE instance started.

Total System Global Area 1157627144 bytes
Fixed Size		    8924424 bytes
Variable Size		  301989888 bytes
Database Buffers	  838860800 bytes
Redo Buffers		    7852032 bytes
Database mounted.
Database opened.
SQL> select name, value, issys_modifiable from v$parameter where name = 'processes';

NAME		VALUE		ISSYS_MODIFIABLE
--------------- --------------- --------------------
processes	400		FALSE

SQL> 

```
> To Know If Restart Is Required? If issys_modifiable is False then DB Restart is required. 

### ARCHIVELOG:
1. How to set recovery file destination to '/u01/app/oracle/FRA'

<img width="1440" height="508" alt="Screenshot 2026-02-28 at 11 16 55 PM" src="https://github.com/user-attachments/assets/499c4483-1063-4051-a789-85d15d0775b1" />

2. How to set recovery file destination Size to 8900MB.

<img width="1440" height="382" alt="Screenshot 2026-02-28 at 11 20 20 PM" src="https://github.com/user-attachments/assets/d0f7dbbe-91e0-434a-ab56-f98ea30aa7dd" />

3. How to enable archivelog?

<img width="1440" height="382" alt="Screenshot 2026-02-28 at 11 28 03 PM" src="https://github.com/user-attachments/assets/1414be95-8abe-47ac-9132-ea636222e1b4" />

4. How to disable archivelog?

<img width="1440" height="466" alt="Screenshot 2026-02-28 at 11 35 20 PM" src="https://github.com/user-attachments/assets/3d393c36-ce2b-4d10-a014-2bf6e7b5d679" />

5. How to Check size of archive generation per day ?

6. How to check FRA Usage?

<img width="1440" height="466" alt="Screenshot 2026-03-01 at 12 42 57 AM" src="https://github.com/user-attachments/assets/3840d11c-b89d-4351-a7a5-3a49ce7d60b9" />



