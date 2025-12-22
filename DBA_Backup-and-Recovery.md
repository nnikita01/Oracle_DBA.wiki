## Backup & Recovery – Day 1
### 1. What is a Backup?

A backup is a copy of important database files used to restore and recover data when loss or corruption happens.

For a DBA, **backup** is the **most important responsibility.**

Oracle supports two major backup types:

### 2. Types of Backups
**A. Logical Backup**
* Backup of database objects (tables, users, schemas)
* Performed using EXPDP/IMPDP
* Good for data movement and migration
* Not suitable for disaster recovery

**B. Physical Backup**
* Backup of physical Oracle files:
  * Datafiles
  * Control files
  * Redo logs
  * Spfile
  * Archivelogs
* Performed using:
  * RMAN (recommended)
  * Manual OS copy (old method)

### 3. HOT Backup (Online Backup)
also known as **Inconsistent Backup.**

> **Database is UP and RUNNING.**

* Requirements:
```
ARCHIVELOG mode must be enabled.
```

* Characteristics:
  * Backup taken while DB is active
  * Changes are recorded in archive logs
* Can perform:
  * Restore
  * Recover
  * Gives full recovery capability

**Example:**
* Backup taken at 7 AM → 20 rows
* Between 7–8 AM → 10 new rows
* During restore:
* Restore backup = 20 rows
* Apply archivelogs = adds 10 rows
* Final result = 30 rows

### 4. COLD Backup (Offline Backup)
also known as **Consistent backup.**

> **Database must be DOWN.**

* Requirements:
```
NOARCHIVELOG mode recommended.
```

* Characteristics:
  * DB is cleanly shutdown
  * Copy all physical files manually
  * Called **consistent backup**
  * Recovery is NOT possible, **only restore**

**Example:**
* Backup at 7 AM = 20 rows
* Insert 10 more rows afterwards
* After restore → only 20 rows, remaining 10 rows permanently lost

### 5. Why Manual Hot/Cold Backup is NOT Used Today
Because Oracle provides professional backups using:

✔ RMAN (Recovery Manager)

✔ EXPDP / IMPDP (Logical)

Hot/cold backups are old, slow, and error-prone.

### 6. Steps for Manual Cold Backup
1. Check current datafile, controlfile, spfile locations
```
SELECT name FROM v$datafile;
SELECT name FROM v$controlfile;
SHOW PARAMETER spfile;
```
2. Confirm NOARCHIVELOG
```
SELECT log_mode FROM v$database;
```
3. Shut the database
```
SHUTDOWN IMMEDIATE;
```
4. Create backup directory (OS level)
```
mkdir -p /u02/cold_bkp/
chown -R oracle:oinstall /u02
chmod -R 775 /u02

$ cd /u01/app/oracle/oradata/PROD/
```
5. Copy all important files
```
# Datafiles
cp *.dbf /u02/cold_bkp/

# Controlfiles
cp control01.ctl /u02/cold_bkp/
cp control02.ctl /u02/cold_bkp/

# Redo log files
cp *.log /u02/cold_bkp/

# SPFILE or PFILE
cp spfile* /u02/cold_bkp/
```
6. Start database again
```
STARTUP;
```
> Cold backup = restore only, no recovery.

> Because database was shut down → data consistent → no need for redo/archivelog recovery.

### 7. Steps for Manual Hot Backup
1. Check file locations
```
SELECT name FROM v$datafile;
SELECT name FROM v$controlfile;
SHOW PARAMETER spfile;
```
2. Switch database to ARCHIVELOG mode
```
SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE ARCHIVELOG;
ALTER DATABASE OPEN;
```
3. Create backup directory
```
mkdir -p /u02/hot_bkp/
chown -R oracle:oinstall /u02
chmod -R 775 /u02
```
4. Put database in hot backup mode
```
alter database begin backup; 
```
5. Copy all files while DB is running
```
cd /u01/app/oracle/oradata/PROD/

cp *.dbf /u02/hot_bkp/
cp control01.ctl /u02/hot_bkp/
cp *.log /u02/hot_bkp/

cd $ORACLE_HOME/dbs/
cp spfile* /u02/hot_bkp/

cd /u01/app/oracle/fast_recovery_area/PROD/
cp control02.ctl /u02/hot_bkp/

cd archivelog/
cp -r . /u02/hot_bkp/
```
6. End hot backup mode
```
alter database end backup; 
```
* Hot backup is taken **when DB is running**.
* Every tablespace enters backup mode internally.
* Archive logs + redo logs needed for **recovery**.

> Hot Backup = Restore + Recover (because DB is online → data changes continue).

### 8. RMAN (Recovery Manager)
> Oracle’s official tool for physical backup, restore, and recovery.

**RMAN backs up:**
* Datafiles
* Control files
* Archive logs
* Spfile
* Incremental backups
* Auto backup of CF + SPFILE

> RMAN stores backups in FRA (Fast Recovery Area).

**RMAN Prerequisites**
1. Database must be open
2. Database must be in ARCHIVELOG mode

### 9. Basic RMAN Commands
* Start RMAN
```
rman target /
```
* Full Database Backup
```
BACKUP DATABASE;
```
* Backup database + archivelogs
```
BACKUP DATABASE PLUS ARCHIVELOG;
```
* Backup a specific datafile
```
BACKUP DATAFILE 7;
```
* Backup spfile and controlfile
```
BACKUP SPFILE;
BACKUP CURRENT CONTROLFILE;
```
* Show RMAN configuration
```
SHOW ALL;
```

### 10. RESTORE vs RECOVER
**RESTORE**
* Brings back backup files
* Copies backup pieces to datafile locations

**RECOVER**
* Applies redo/archivelogs to make DB consistent

Both steps will be practiced later.

## Backup & Recovery – Day 2
### 1. Restore vs Recover
* Restore → Bring back files from backup (datafiles, spfile, controlfile, archivelogs).
* Recover → Apply redo + archivelogs to make the database consistent by reaching the correct SCN.

### 2. Restore SPFILE
Used when spfile is deleted or corrupted.

```
. oraenv
prod
rman target /
```
```
_rman>_

startup nomount;
restore spfile from 'autobackup_location';
shutdown immediate;
startup;
```
### 3. Restore CONTROLFILE
Required when controlfile is lost → database cannot mount.

```
. oraenv
prod
rman target /
```
```
_rman>_

startup nomount;
restore controlfile from 'backup_location';
alter database mount;
restore database;
recover database;
alter database open resetlogs;
```

### 4. Restore Full Database
(When a datafile is lost or corrupted)

* Pre-req backup:
```
_rman>_ backup database plus archivelog;
```
* Steps:
```
_rman>_

startup nomount;
alter database mount;
restore database;
recover database;
alter database open resetlogs;
```

**5. Why RESETLOGS?**

* Controlfile restored
* New SCN & redo sequence created
* Must open database with resetlogs

**6. Archive Logs Role**

During recovery, RMAN applies:
* Online redo
* Archived logs
  >To bring database forward from the backup time to the latest possible SCN.

## Backup & Recovery – Day 3
### 1. Level 0 Backup

**Level 0 = Full Backup + Tag mark**

* This is the base backup.
* RMAN stores all blocks required to rebuild the database.
* Future incremental backups (Level 1) use this as the baseline.

* Command:
```
BACKUP INCREMENTAL LEVEL 0 DATABASE;
```
### 2. Incremental Backup
RMAN supports two types of incremental backups:

**2.1 Differential Incremental**

* Backs up only the blocks changed since the last Level 0 OR last Level 1
* This is space-efficient but has multiple dependency chains.

* Command:
```
BACKUP INCREMENTAL LEVEL 1 DATABASE;
```

* Differential Backup Example (Mon–Sat)
  * Sun⇒    Level 0 (full backup)
  * Mon⇒    L1 → changes from Sun to Mon
  * Tue⇒    L1 → changes from Mon to Tue
  * Wed⇒    L1 → changes from Tue to Wed
  * Thu⇒    L1 → changes from Wed to Thu
  * Fri⇒    L1 → changes from Thu to Fri
  * Sat⇒    L1 → changes from Fri to Sat
  * Sun⇒    New L0

> **Dependency**: If Monday’s backup is missing, Tuesday cannot be recovered.
> **Advantage**: Takes less space.

**2.2 Cumulative Incremental**

Backs up all blocks changed since the last Level 0 only.

* Command:
```
BACKUP INCREMENTAL LEVEL 1 CUMULATIVE DATABASE;
```

* Cumulative Example (Mon–Sat)
  * Sun⇒    Level 0
  * Mon⇒    L1 (Sun → Mon)
  * Tue⇒    L1 (Sun → Tue)
  * Wed⇒    L1 (Sun → Wed)
  * Thu⇒    L1 (Sun → Thu)
  * Fri⇒    L1 (Sun → Fri)
  * Sat⇒    L1 (Sun → Sat)
  * Sun⇒    New L0

> **Advantage**: If a Tue/Thu backup is missing → recovery still possible using Sat backup.
Reliable & easier recovery.
> **Disadvantage**: Takes more storage.

### RMAN Parameters 
* When we run:
```
SHOW ALL;
```
  * 1. RETENTION POLICY
```
CONFIGURE RETENTION POLICY TO REDUNDANCY 1;
```
> How long RMAN keeps backups before marking them “OBSOLETE”.

Two options:

a) Redundancy
```
CONFIGURE RETENTION POLICY TO REDUNDANCY 2;
```
> Keep 2 copies of backups. Older ones become obsolete.

b) Recovery window
```
CONFIGURE RETENTION POLICY TO RECOVERY WINDOW OF 7 DAYS;
```
> RMAN ensures DB can be recovered to any time in the last 7 days.

  * 2. BACKUP OPTIMIZATION
```
CONFIGURE BACKUP OPTIMIZATION ON;
```
> If the file is already backed up and unchanged → RMAN skips it.
> Default: OFF.

  * 3. DEFAULT DEVICE TYPE
```
CONFIGURE DEFAULT DEVICE TYPE TO DISK;
```
> RMAN will write backups to DISK unless specified otherwise.
Other option → SBT (tape backup via vendor).

  * 4. CONTROLFILE AUTOBACKUP
```
CONFIGURE CONTROLFILE AUTOBACKUP ON;
```
>  After every backup or DB structural change,
>  RMAN automatically backs up:
>  * Controlfile
>  * SPFILE

>  Very important in real-world scenarios.

  * 5. CHANNEL SETTINGS
```
CONFIGURE CHANNEL DEVICE TYPE DISK FORMAT '/u02/rman_bkp/%U.bkp';
```
> Defines:
> * Where backups will be stored
> * Number of channels (parallelism)
> * Formats of backup files
```
CONFIGURE DEVICE TYPE DISK PARALLELISM 2 BACKUP TYPE TO BACKUPSET;
```
> Two channels, and backup format = backupset.

  * 6. ARCHIVELOG DELETION POLICY
```
CONFIGURE ARCHIVELOG DELETION POLICY TO APPLIED ON ALL STANDBY;
```
Options:
* NONE (default)
* APPLIED ON ALL STANDBY
* BACKED UP n TIMES

> Controls when archived logs can be deleted.

  * 7. ENCRYPTION SETTINGS
```
CONFIGURE ENCRYPTION FOR DATABASE OFF;
CONFIGURE ENCRYPTION ALGORITHM 'AES128';
```
> If backup encryption is ON, RMAN encrypts all backup pieces.
Useful in secure environments.

  * 8. COMPRESSION SETTINGS
```
CONFIGURE COMPRESSION ALGORITHM 'BASIC';
CONFIGURE BACKUP OPTIMIZATION ON;
```
> Backups use compression → reduces file size.

  * 9. SNAPSHOT CONTROLFILE NAME
```
CONFIGURE SNAPSHOT CONTROLFILE NAME TO '/u01/app/oracle/.../snapcf_PROD.f';
```
> RMAN uses a temporary controlfile during backup operations.
> This parameter defines its location.

  * 10. AUXILIARY CHANNEL
(Only seen when configured)
```
CONFIGURE AUXNAME FOR DATAFILE 5 TO '/u02/aux_datafile_05.dbf';
```
> Used during duplicate database, tablespace point-in-time recovery, etc.

  * 11. MAXSETSIZE
```
CONFIGURE MAXSETSIZE TO 5G;
```
> Defines the maximum size of a single backupset.

  * 12. DELETE OBSOLETE BEHAVIOR
(Shows based on retention policy)
```
CONFIGURE RETENTION POLICY TO REDUNDANCY 1;
```
> Control when backups automatically get marked obsolete.

  * 13. BACKUP TYPE
```
CONFIGURE DEVICE TYPE DISK BACKUP TYPE TO BACKUPSET;
```
> Backup will be taken in backupset format (default).
> Alternative is image copy.

  * 14. CONTROLFILE AUTOBACKUP FORMAT
```
CONFIGURE CONTROLFILE AUTOBACKUP FORMAT FOR DEVICE TYPE DISK TO '%F';
``` 
> Defines naming pattern for controlfile autobackups.

  * 15. DB_UNIQUE_NAME (Indirect RMAN related)
> RMAN shows it because backups are tagged automatically using DB name.


## Backup & Recovery – Day 4
> **When a datafile becomes missing, corrupted, or accidentally deleted, a DBA should restore only that affected file while keeping the database running as much as possible.**

### 1. SYSTEM Datafile (system01.dbf)
> SYSTEM tablespace contains data dictionary.
> It cannot go offline, and we cannot restore it while DB is open.

* **If SYSTEM datafile is missing**

1. Shut down database
```
SHUTDOWN IMMEDIATE;
or,
SHUTDOWN ABORT;
```
2. Mount database
```
STARTUP MOUNT;
```
3. Restore the SYSTEM datafile
```
RMAN TARGET /
RESTORE DATAFILE 1;
RECOVER DATAFILE 1;
```
4. Open database
```
ALTER DATABASE OPEN;
```

### 2. SYSAUX Datafile (sysaux01.dbf)
> SYSAUX is always online but can be taken offline, unlike SYSTEM.

* **If SYSAUX is missing**

1. Take SYSAUX datafile offline
```
ALTER DATABASE DATAFILE '/u01/app/oracle/oradata/PROD/sysaux01.dbf' OFFLINE;
```
2. Restore using RMAN
```
RMAN TARGET /
RESTORE DATAFILE '/u01/app/oracle/oradata/PROD/sysaux01.dbf';
RECOVER DATAFILE '/u01/app/oracle/oradata/PROD/sysaux01.dbf';
```
3. Bring it online
```
ALTER DATABASE DATAFILE '/u01/app/oracle/oradata/PROD/sysaux01.dbf' ONLINE;
```

### 3. UNDO Datafile (undotbs01.dbf)
> UNDO is **critical** and **cannot be taken offline when DB is open**.

* **If UNDO datafile is missing**

1. Shut down
```
SHUTDOWN IMMEDIATE;
or,
SHUTDOWN ABORT;
```
2. Mount
```
STARTUP MOUNT;
```
3. Restore the UNDO datafile
```
RMAN TARGET /
RESTORE DATAFILE '/u01/app/oracle/oradata/PROD/undotbs01.dbf';
RECOVER DATAFILE '/u01/app/oracle/oradata/PROD/undotbs01.dbf';
```
4. Open database
```
ALTER DATABASE OPEN;
```

* **If UNDO is severely damaged and cannot be recovered**

Create a new UNDO tablespace:
```
CREATE UNDO TABLESPACE undotbs2 
DATAFILE '/u01/app/oracle/oradata/PROD/undotbs02.dbf' SIZE 50M;
```
Switch DB to use the new UNDO:
```
ALTER SYSTEM SET undo_tablespace=undotbs2;
```

### 4. TEMP Datafile (temp01.dbf)
> TEMP is not backed up, and cannot be restored.

* **If TEMP is missing**

1. Drop TEMP tablespace
```
DROP TABLESPACE temp INCLUDING CONTENTS AND DATAFILES;
```
2. Re-create a new TEMP tablespace
```
CREATE TEMPORARY TABLESPACE temp
TEMPFILE '/u01/app/oracle/oradata/PROD/temp01.dbf' SIZE 50M;
```
3. Set default
```
ALTER DATABASE DEFAULT TEMPORARY TABLESPACE temp;
```

### 5. USER Datafiles (Example: users01.dbf)
> These can be taken offline while DB is running.

* **If USERS datafile is missing**

1. Offline the datafile (DB stays open)
```
ALTER DATABASE DATAFILE <id> OFFLINE;
```
or with full path
```
ALTER DATABASE DATAFILE '/path/users01.dbf' OFFLINE;
```
2. Restore with RMAN
```
RMAN TARGET /
RESTORE DATAFILE <id>;
RECOVER DATAFILE <id>;
```
3. Bring online
```
ALTER DATABASE DATAFILE <id> ONLINE;
```
**_This allows all other users & sessions to continue working._**

### 6. CONTROL FILE Missing
1. Startup NOMOUNT
```
STARTUP NOMOUNT;
```
2. Restore from autobackup
```
RMAN TARGET /
RESTORE CONTROLFILE FROM AUTOBACKUP;
```
3. Mount
```
ALTER DATABASE MOUNT;
```
4. Restore & recover database
```
RESTORE DATABASE;
RECOVER DATABASE;
```
5. Open with resetlogs
```
ALTER DATABASE OPEN RESETLOGS;
```

## Backup & Recovery – Day 5
### 1. Database Restore/Refresh from One Server to Another

A _refresh_ means restoring a production database (PROD) backup taken from Server-1 onto Server-2.

**1.1 Environment Setup**

Server-1 (VM1)
* IP: 192.168.1.10
* DB Name: PROD

On this server we perform:
```
RMAN> backup database plus archivelog;
```
> This backup must then be transferred to Server-2.

**1.2 Transferring Backups to Server-2**

Ways to transfer:
* SCP (secure copy)
* Shared folder
* Pen drive
* Google Drive / cloud

* Example using SCP:
```
scp <filename> <username>@<ip>:<destination>
scp <filename> oracle@192.168.1.11:/u02/backup
```
**1.3 Server-2 (VM2) Setup**

* IP: 192.168.1.11
* Fresh OS Linux installed
* Oracle 19c software installed

* Steps on Server-2

**Step 1: Create backup directory**
```
# mkdir -p /u02/backup
# chown -R oracle:oinstall /u02
# chmod -R 775 /u02
```
> Copy all backup pieces into /u02/backup.
  
**Step 2: Configure Oracle environment**
  * vi /etc/oratab
```
prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
```
  * or temporary setup via exports:
```
export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export ORACLE_SID=prod
export PATH=$PATH:$ORACLE_HOME/bin
```

**Step 3: Set environment & start RMAN**
```
. oraenv
prod
```
```
$ rman target /
```

**Step 4: Startup NOMOUNT using temporary RMAN instance**
```
RMAN> startup nomount;
```
> we will get a warning because there is no spfile or pfile, but RMAN creates a temporary instance so restore can happen.

**Step 5: Restore spfile from backup**
```
RMAN> restore spfile from 'autobackup_location';
```

**Step 6: Create pfile from restored spfile**
  * Open a new terminal
```
. oraenv
prod
sqlplus / as sysdba
SQL> create pfile from spfile;
```
> Why this step?
> * Because the pfile must be edited to create required directories such as:
> * adump
> * controlfile locations
> * diagnostic locations

  * Check pfile:
```
! cd $ORACLE_HOME/dbs
! cat initprod.ora
```
  * Create required directories:
```
mkdir -p /u01/app/oracle/admin/prod/adump
mkdir -p /u01/app/oracle/oradata/PROD
mkdir -p /u01/app/oracle/fast_recovery_area/PROD
```
**Step 7: Restart instance NOMOUNT using restored spfile**
  
  * Back to RMAN terminal:
```
RMAN> shutdown immediate;
RMAN> startup nomount;
```
> Now instance reads the restored spfile correctly.

**Step 8: Restore controlfile**
```
RMAN> restore controlfile from 'autobackup_location';
```

**Step 9: Mount the database**
```
RMAN> alter database mount;
```

**Step 10: Catalog the backup location**

Important step:
```
RMAN> catalog start with '/u02/backup';
```

> Reason:
> * The restored controlfile still contains old FRA paths from Server-1.
> * Catalog updates the controlfile with new backup locations from Server-2.

**Step 11: Restore the database**
```
RMAN> restore database;
```
**Step 12: Recover the database**
```
RMAN> recover database;
```
**Step 13: Open with RESETLOGS**
```
RMAN> alter database open resetlogs;
```

> Why resetlogs?
> * SCN changes after restore.
> * New online redo log sequence starts from 1.

## Backup & Recovery – Day 6

### 1. Clone Database (Duplicate Database)
Purpose is to Create an identical copy of PROD for:
* Testing
* Upgrades
* Development
* Troubleshooting

**Source Server (VM1)**

DB Name: PROD
IP: 192.168.56.10
Port: 1521

*** Steps on Server 1 (VM1)**

**1. Configure Listener**

Already present for PROD.

**2. Copy password file to Server 2**
```
scp $ORACLE_HOME/dbs/orapwprod oracle@192.168.56.11:/u01/app/oracle/product/19.0.0/dbhome_1/dbs/
```

**3. Take a full backup**
```
rman target /
RMAN> backup database plus archivelog;
```

*** Steps on Server 2 (VM2) — Clone DB (PRODC)**

**Pre-requirements**
* OS Linux installed
* Oracle 19c software installed
* New SID = prodc

**1. Edit oratab**
```
vi /etc/oratab
prodc:/u01/app/oracle/product/19.0.0/dbhome_1:N
:wq!
```
**2. Password File**

  * (Copy received file:)
```
cd $ORACLE_HOME/dbs
cp orapwprod orapwprodc
```
**3. Create parameter file for clone DB**
```
cd $ORACLE_HOME/dbs
vi initprodc.ora
```
  * Add:
```
db_name='prod'
```
  > (SID is prodc but cloned DB name must match source DB name.)

  * Save:
```
:wq!
```
**4. Configure TNS Entry**

  * Using netmgr:
```
$ netmgr
```
Create entry:
* Net service name: prodc
* Host: 192.168.56.10
* Port: 1521
* Service name: prod

  * Verify:
```
tnsping prodc
```

**5. Startup instance in NOMOUNT**
```
. oraenv
prodc

sqlplus / as sysdba
SQL> startup nomount;
```
**6. Create required admin directories**
```
mkdir -p /u01/app/oracle/admin/prodc/adump
mkdir -p /u01/app/oracle/oradata/PRODC
mkdir -p /u01/app/oracle/fast_recovery_area/PRODC
```
**7. Connect RMAN for duplicate**
```
rman target sys/oracle@prodc

rman> connect auxiliary sys/oracle
```
  * RMAN shows:
> dbid = xxxxxxxx

**8. Run Duplicate Script**
```
RUN {
  DUPLICATE DATABASE TO prodc
  FROM ACTIVE DATABASE
  SPFILE
    PARAMETER_VALUE_CONVERT('prod','prodc')
    SET db_name='prodc'
    SET control_files='/u01/app/oracle/oradata/PRODC/control01.ctl','/u01/app/oracle/fast_recovery_area/PRODC/control02.ctl'
    SET db_file_name_convert='/u01/app/oracle/oradata/PROD/','/u01/app/oracle/oradata/PRODC/'
    SET log_file_name_convert='/u01/app/oracle/oradata/PROD/','/u01/app/oracle/oradata/PRODC/'
  NOFILENAMECHECK;
}
```

  * After duplicate completes, test the DB:
```
sqlplus / as sysdba
SQL> select name, open_mode from v$database;
```
  * Check datafiles
```
select file#, name from v$datafile;
```
  * Check controlfiles
```
select name from v$controlfile;
```
  * Check spfile
```
show parameter spfile;
```

### 2. Block Corruption (Concept)
Block corruption means when a portion of the datafile becomes unreadable — similar to a scratched CD.
Even if the datafile exists, the database may not open or queries may fail.

### 3. Catalog Recovery (RMAN Catalog Database)
A recovery catalog is a separate database that stores backup metadata for many other databases.

**Why use Catalog?**
* Controlfile only stores limited backup history.
* For multiple DBs (PROD, ORCL, ORCLC, ORCLD), it becomes difficult to check FRA for each.
* Catalog centralizes all backup information in one place.

* **Steps (Conceptual)**
1. Create a tablespace in catalog DB.
2. Create a user with necessary privileges.
3. Register databases:

Once registered, all backup metadata becomes visible from the catalog DB.

Note: In modern environments this is optional, not mandatory.

## Backup & Recovery – Day 7

### 1. Physical and Logical Backup

**Physical Backup**

Backup taken block-by-block from the database. It includes:
* Spfile
* Control file
* Datafiles
* Full database
* Tablespace
* Level 0
* Level 1

Physical backup is managed by RMAN and stored as autobackup files or backupset files.

**Logical Backup**

Backs up only SQL statements required to re-create data. It includes:
* Full database logical backup
* SCN-based backup
* Tablespace
* Timestamp-based backup
* Schema
* Individual table
* Rows (specific rows using queries)
* Tables via dblink

Tools used:
* expdp (for export / logical backup)
* impdp (for import / logical restore)

Logical backup file is called a dump file. It does not use RMAN, It generates `.dmp` files.

### 2. Important Difference

In RMAN, backup automatically goes to FRA location as:
* Autobackup
* Backupset

For EXPDP, we must manually create:
* Physical directory (OS level)
* Logical directory (Database level)
* Grant permissions

### 3. Steps to Perform Logical Backup (EXPDP)

Step 1. Create physical directory at OS level
```
mkdir -p /u02/expdp
chown -R oracle:oinstall /u02
chmod -R 775 /u02
```
Step 2. Create logical directory inside database
```
SQL> create directory sha as '/u02/expdp';
```
If it says already exists:
```
SQL> create or replace directory sha as '/u02/expdp';
```
> This location is the physical path where dump files will be stored.

Step 3. Grant required permissions
```
SQL> grant read, write on directory sha to system;
SQL> grant read, write on directory sha to scott;
SQL> grant read, write on directory sha to hr;
```

Step 4. Take the logical backup
* Example:
```
expdp username/password directory=sha dumpfile=full_orcl.dmp logfile=full_orcl.log
```
Dumpfile contains the actual backup. Logfile is optional.

### 4. Important EXPDP Parameters

* Examples:

**Full backup**
```
full=y
dumpfile=full_orcl.dmp
```

**Tablespace backup**
```
tablespaces=users
dumpfile=users_orcl.dmp
```

**Table backup**
```
tables=emp
dumpfile=emp_orcl.dmp
```

**Schema backup**
```
schemas=scott
dumpfile=scott_orcl.dmp
```

### 5. Commands to View Datapump Help
```
. oraenv
orcl
expdp help=y
impdp help=y
```

### 6. Check if any datapump job is running
```
ps -ef | grep expdp
```
or check datapump views:
```
select * from dba_datapump_jobs;
```
## Backup & Recovery – Day 8

### 1. Logical Backup
Logical backup is taken using Oracle Data Pump utilities:
* EXPDP → Export Data Pump (backup)
* IMPDP → Import Data Pump (restore)

Logical backup exports database objects as SQL metadata and data, not physical blocks.

Examples of logical backups:
* Full database
* Schema
* Tablespace
* Table
* Rows (using filters)
* SCN / Timestamp based

Logical backup does not require recovery like RMAN.

### 2. Pre-Requisites for EXPDP

2.1 Create Physical Directory (OS level)
```
mkdir -p /u02/expdp
chown -R oracle:oinstall /u02
chmod -R 775 /u02
```
2.2 Create Logical Directory (Database level)
```
CREATE DIRECTORY sha AS '/u02/expdp';
```
  * If directory already exists:
```
CREATE OR REPLACE DIRECTORY sha AS '/u02/expdp';
```
2.3 Grant Permission on Directory
```
GRANT READ, WRITE ON DIRECTORY sha TO system;
-- or
GRANT READ, WRITE ON DIRECTORY sha TO scott;
```
### 3. Full Database Export (EXPDP)
3.1 Command
```
expdp system/oracle
directory=sha
dumpfile=full_orcl.dmp
logfile=full_orcl.log
full=y
```
  > This starts a full logical backup.
### 4. Check Running EXPDP Job
4.1 From OS
```
ps -ef | grep expdp
```
4.2 From Database
```
SELECT owner_name,
       job_name,
       operation,
       job_mode,
       state
FROM dba_datapump_jobs;
```
  Example output:
* OPERATION → EXPORT
* JOB_MODE → FULL
* STATE → EXECUTING
* JOB_NAME → SYS_EXPORT_FULL_01

### 5. Stop a Running EXPDP Job
**5.1 Stop from Same Terminal**

  * Press:
```
Ctrl + C
```
  * we will get the EXPORT> prompt.
```
EXPORT> STOP
```
  * Confirm with:
```
YES
```
  > Now the job state becomes NOT RUNNING.

### 6. Resume a Stopped EXPDP Job (ATTACH)
6.1 Attach to Existing Job
```
expdp system/oracle attach=SYS_EXPORT_FULL_01
```
  > we will get the EXPORT> prompt.

6.2 Resume the Job
```
EXPORT> START
```

### 7. Stop EXPDP Job from Another User Session
**If another user is asked to stop the job:**

7.1 Identify Job Name
```
SELECT owner_name,
       job_name,
       operation,
       job_mode,
       state
FROM dba_datapump_jobs;
```
7.2 Attach to Job
```
expdp system/oracle attach=SYS_EXPORT_FULL_01
```
7.3 Stop the Job
```
EXPORT> STOP
YES
```
### 8. Parameter File (PARFILE)
8.1 What is a **PARFILE**?

A parameter file `.par` stores EXPDP parameters in a file instead of typing a long command.

This is recommended in real projects.

8.2 Create PARFILE
```
cd /u02/expdp
vi full_exp.par
```
  * Add the following:
```
directory=sha
dumpfile=full_orcl.dmp
logfile=full_orcl.log
full=y
job_name=full_exp_1
```
  * Save and exit.
```
chmod 775 full_exp.par
```
8.3 Run EXPDP Using PARFILE
```
. oraenv
ORACLE_SID=orcl

expdp system/oracle parfile=/u02/expdp/full_exp.par
```
### 9. Useful Views for Data Pump
9.1 Check Data Pump Jobs
```
SELECT owner_name,
       job_name,
       operation,
       job_mode,
       state
FROM dba_datapump_jobs;
```
9.2 Check Directories
```
DESC dba_directories;

SELECT owner,
       directory_name,
       directory_path
FROM dba_directories;
```

## Backup & Recovery – Day 9
### Logical Restore using Data Pump (IMPDP)
IMPDP (Import Data Pump) is used to restore logical backups created using EXPDP.
It restores schemas, tables, tablespaces, metadata, and data using .dmp files.

Logical restore does not use media recovery or archived logs.

### Scenario: Restore Full Database Dump on Another Server
**Server-1 (Source Server)**

* IP: 192.168.1.20
* Database: ORCL
* Backup taken using:
```
expdp system/oracle directory=sha dumpfile=full_orcl.dmp full=y
```
  > Dump file transferred to Server-2 using SCP or any file transfer method.

**Server-2 (Target Server)**

  * Step 1: OS & Oracle Software

* Linux OS installed
* Oracle 19c software installed
* Create Database (ORCL)

  * Step 2: Create OS Directory for Import
```
mkdir -p /u02/impdp
chown -R oracle:oinstall /u02
chmod -R 775 /u02
```
  * Step 3: Create Logical Directory in Database
```
CREATE DIRECTORY sha AS '/u02/impdp';
GRANT READ, WRITE ON DIRECTORY sha TO system;
```
> Logical directory maps the database to the physical OS path.

  * Step 4: Copy Dump File to Target Server

  Dump file location:
```
/u02/impdp/full_orcl.dmp
```
  * Step 5: Run Import (IMPDP)
```
impdp system/oracle directory=sha dumpfile=full_orcl.dmp logfile=full_orcl_imp.log
```
* logfile is optional but recommended
* IMPDP restores objects into existing database

### Object Validation Check (Before & After Import)
  * Before Import
```
SELECT COUNT(*) FROM dba_objects;
SELECT COUNT(*) FROM dba_objects WHERE status = 'VALID';
SELECT COUNT(*) FROM dba_objects WHERE status = 'INVALID';
```
  * After Import

Run the same queries again to confirm:
* Objects are created
* Invalid objects (if any) can be recompiled

### Remap Schema
Used when restoring schema under a different username.

  * Example:
```
impdp system/oracle directory=sha dumpfile=scott.dmp remap_schema=scott:daniel logfile=remap.log
```
  * Objects of SCOTT will be created under user DANIEL
  * Target user must exist before import

## Backup & Recovery – Day 10
**Server 1 (Source)**

* IP: 192.168.1.10
* Database: PROD
* Logical backup taken using EXPDP (Full Database)

**Server 2 (Target)**

* IP: 192.168.1.20
* Oracle 19c installed
* New database created: PROD
* Backup restored using IMPDP

### Part 1: Source Server – Logical Backup (EXPDP)

1. Take Full Logical Backup
```
expdp system/oracle directory=sha dumpfile=full_prod.dmp full=y logfile=full_prod.log
```
2. Record Object Status (Before Transfer)
```
SELECT COUNT(*) FROM dba_objects;
SELECT COUNT(*) FROM dba_objects WHERE status='VALID';
SELECT COUNT(*) FROM dba_objects WHERE status='INVALID';
```
3. Transfer Dump File to Server 2

Backup can be transferred using:
  * scp
  * shared folder
  * pen drive
  * mail

  * Example:
```
scp full_prod.dmp oracle@192.168.1.20:/u02/impdp
```

### Part 2: Target Server – Environment Preparation
1. Install Oracle 19c Software
* OS Linux installed
* Oracle binaries installed
* Environment verified

2. Create Database
```
startup
-- database PROD created using DBCA or manual method
```

3. Create Physical Directory
```
mkdir -p /u02/impdp
chown -R oracle:oinstall /u02
chmod -R 775 /u02
```
4. Create Logical Directory
```
CREATE DIRECTORY sha AS '/u02/impdp';
GRANT READ, WRITE ON DIRECTORY sha TO system;
```

### Part 3: Logical Restore (IMPDP)
1. Full Database Import
```
impdp system/oracle
directory=sha
dumpfile=full_prod.dmp
logfile=full_prod.log
```
2. Validate Object Status (After Import)
```
SELECT COUNT(*) FROM dba_objects;
SELECT COUNT(*) FROM dba_objects WHERE status='VALID';
SELECT COUNT(*) FROM dba_objects WHERE status='INVALID';
```
### Important Concept: Tablespaces & Datafiles (11g vs 19c)
In EXPDP/IMPDP, Oracle does not backup datafiles
* It backs up metadata + data (logical)
* On target server:
  * Default tablespaces (SYSTEM, SYSAUX, UNDO, USERS) already exist
  * Additional tablespaces (example: nikita, aishi, abhishek) are created automatically during import
 * IMPDP reads the dump file and recreates objects logically

### Part 4: Schema Level Restore with Remap
**Scenario**
* Source DB has user SCOTT
* Target DB should restore SCOTT data into user AISHI

1. Schema Backup (Source)
```
expdp system/oracle
directory=sha
dumpfile=scott.dmp 
schemas=scott 
logfile=scott.log
```
2. Schema Restore with Remap (Target)
```
impdp system/oracle 
directory=sha 
dumpfile=scott.dmp 
remap_schema=scott:aishi 
logfile=scott_imp.log
```
  * Table Remap
```
impdp system/oracle 
directory=sha 
dumpfile=scott.dmp 
remap_table=scott.emp:emp_new
```
### Part 5: Invalid Objects Handling
After import, some objects may be INVALID.

**Recompile All Invalid Objects**
```
@?/rdbms/admin/utlrp.sql
```
**Verify**
```
SELECT owner, object_name, status
FROM dba_objects
WHERE status='INVALID';
```
