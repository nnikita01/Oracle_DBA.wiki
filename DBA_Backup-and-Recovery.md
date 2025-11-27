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
