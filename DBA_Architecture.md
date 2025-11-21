## Day 01. Structure of Oracle Architecture

![structure of oracle architecture](https://github.com/user-attachments/assets/0fd7e36a-9a73-4315-bec2-636d7edfcfe2)


***
## Day 02. How a Query Works in Oracle Database
### User Process and Server Process

**User Process**: This is the program that sends your SQL query (e.g., SELECT * FROM emp WHERE empno = 100;) to the database. 
It cannot directly talk to the database instance.

**Server Process**: The process created by Oracle to handle the user’s request. It does the actual work inside the database.
Each server process has its own memory area called PGA (Program Global Area).

Types of server processes:
* Dedicated → One user = one server process = one PGA.
* Shared → Multiple users can share server processes (saves resources).

### Step-by-Step Execution of a Query
Example 1: SELECT * FROM emp WHERE empno = 100;

![select query](https://github.com/user-attachments/assets/bff7971b-fb10-48ad-9def-ab6b14c2924c)
1. User sends query → User Process forwards it to Server Process.

2. Parsing happens:
  * Syntax check
  * Semantic check
  * Privileges check

3. Parsing type:
  * Hard Parsing → First time query runs, Oracle builds everything from scratch.
  * Soft Parsing → Query already exists in cache, Oracle can reuse it.

4. Optimizer → Makes n number of plans and chooses the best execution plan (how to fetch the data efficiently).

5. Execution:
  * Oracle looks for data in Database Buffer Cache (memory).
    * If found → Cache Hit.
    * If not found → Reads from Datafiles (disk) and stores in Buffer Cache.

6. Result is sent back to the user.

Example 2: UPDATE emp SET ename = 'SMITH' WHERE empno = 500;

![update query](https://github.com/user-attachments/assets/2e911466-ad4e-433f-8a10-80a11a6b3351)
1. User sends query → User Process forwards it to Server Process.

2. Parsing happens:
  * Syntax check
  * Semantic check
  * Privileges check

3. Parsing type:
  * Hard Parsing → First time query runs, Oracle builds everything from scratch.
  * Soft Parsing → Query already exists in cache, Oracle can reuse it.

4. Statement goes into Redo Buffer Cache (to record changes in case of crash).

5. Oracle fetches the block where empno=500 is stored:
  * Old value (SMITH) is copied into Undo (for rollback if needed).
  * New value (SMITH1) is written into Buffer Cache.
  * That block in memory is now called a Dirty Buffer (changed but not yet written to disk).

6. If user issues:
  * COMMIT → Changes are written from Redo Buffer → Redo Log File and later the Dirty Buffer is eventually flushed to the Datafile.
  * ROLLBACK → The Undo copy restores the old value.

### Important Memory Areas
* PGA (Program Global Area) → Private memory for each server process.
* SGA (System Global Area) → Shared memory, contains:
  * Shared Pool → Holds parsed SQL (for soft parses).
  * Database Buffer Cache → Holds copies of data blocks.
  * Redo Buffer → Stores change records before writing to log files.
  
***
## Day 03. Understanding Connection, Logs, Buffer Cache & Startup
### How connection is established

When we connect to Oracle using a command like

`sqlplus username/password@tns`

the **User Process** starts first and sends this connection request to the **Listener**.

The **Listener** checks:

- Is the IP address correct?
- Is the port number correct?
- Is the database name valid?

Then, the listener decides what type of **Server Process** to create:

- **Dedicated Server** → one user = one server process (default)
- **Shared Server** → many users share a single server process

Once the connection is approved, the listener hands control to the **Server Process**, and we get the SQL prompt:

`SQL>`

### Redo buffer cache | LGWr | RedoLog file

Redo logs record all database changes. 
Store all committed transactions for recovery purposes.
There are multiple groups:

- Group 1 (G1)
- Group 2 (G2)
- Group 3 (G3)

**When does LGWR write to redo log files?**

- When user **commits**
- When **1/3rd of redo buffer is full**
- when **1mb is full**
- **Every 3 seconds** automatically
- Before **DBWn** writes data to disk

> After Group 1 is full, writing shifts to Group 2 — this is called a Log Switch.
> When one redo log file group becomes full, LGWR switches to the next group automatically.

### Data Buffer Cache | DBWn | Datafile

a. Data Block Read into Memory

b. Old Value Copied to Undo Tablespace

c. Modification Happens in Buffer Cache

d. DBWR Writes to Disk (Later)

> The Database Writer Process (DBWR) is responsible for writing these modified (dirty) blocks from Data Buffer Cache to the Data Files on disk. 
It doesn’t do this immediately — only during certain events like:

- A **Checkpoint** occurs
- **Tablespace** goes offline or becomes read-only
- **Database shutdown**
- **DROP TABLE** or **TRUNCATE TABLE** commands

So the actual disk gets updated *later*, not instantly.

### Checkpoint Process (CKPT)

CKPT’s responsibility:

- Update **Control File** and **Datafile headers** with the latest checkpoint info.

**Types of Checkpoints:**

1. **Full Checkpoint** → happens during shutdown or manually using
    
    ALTER SYSTEM CHECKPOINT;
    
    (updates both Control File and Datafile headers)
    
2. **Incremental Checkpoint** → happens automatically every 3 seconds
    
    (updates only Control File)
    

Checkpoint info includes:

- SCN (System Change Number)
- Log Switch number
- Checkpoint position
- RBA (Redo Byte Address)

### Database Startup Stages

When a DBA starts the database, it happens in **3 stages**:

1. **NOMOUNT** →
    - Reads spfile
    - Allocates SGA and starts background processes
    - Command: `STARTUP NOMOUNT;`
    - Check running processes using: `ps -ef | grep prod`
2. **MOUNT** →
    - Reads **Control File**
    - Command: `ALTER DATABASE MOUNT;`
    - Output: Database altered (means control file read successfully)
3. **OPEN** →
    - Reads **Datafiles** 
    - Database becomes fully accessible to users
    - Command: `ALTER DATABASE OPEN;`
> If the database was not closed properly earlier, a short recovery process runs automatically before opening.

***

## Day 04. Listener, PMON, ARCH, SPFILE, PFILE, Startup Process
### 1. Listener Process

The Listener establishes communication between the user process and the database instance.

Flow: `USER → LISTENER → DATABASE (Instance)`

Once the session is connected, if the Listener process fails, existing users continue to work.
However, new connections cannot be established until the Listener restarts.

> After the connection is made, PMON (Process Monitor) registers the instance with the listener, so even if the listener fails, current sessions are safe.

### 2. PMON (Process Monitor)

Responsibilities:

* a. PMON monitors processes and handles cleanup.

     It also helps the listener know which services (databases) are available.

     If any user process fails or is idle, PMON releases that process’s memory 
     (CPU, RAM usage) so system performance improves.
* b. After the connection is made, PMON (Process Monitor) registers the instance with the listener, so even if the listener fails, current sessions are safe.

### 3. ARCn (Archiver Process)

> When a log switch occurs (e.g., from Redo Log Group 1 → Group 2), ARCH copies the contents of the filled redo log into an Archive Log File.

> Purpose: Enables Media Recovery in case of system failure.

> Command to check mode: `ARCHIVE LOG LIST;`
If archive mode = enabled → old redo logs are saved safely.
If disabled → redo logs are overwritten (no recovery possible).

### 4. Database Startup Stages

1. NOMOUNT -> reads SPFILE/PFILE -> Memory allocated (SGA + background processes start)

2. MOUNT -> reads Control File -> Control file read; database structure known

3. OPEN -> reads all the Datafiles -> Datafiles verified, consistency checked

> Commands:
`STARTUP NOMOUNT;
ALTER DATABASE MOUNT;
ALTER DATABASE OPEN;`

### 5. Parameter Files

1. SPFILE (Server Parameter File)

Q1. When SPfile is created?

- → when we did ( **./dbca** )
- → it gets created when we created Database

Q2. What’s the location of SPfile?

- SQL> show parameter spfile;
- the location is: **$ORACLE_HOME/dbs**
- Example: /u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileprod.ora

Q3. What information is stored in SPfile?

- SPfile stores many parameters in it, here are few of them:
    - size of sga
    - size of pga
    - controlfile location
    - database_name = prod
    - db_block_size = 8kb (by default)
    - adumpfile location
    - FRA location
    - undo_tablespace = undotbs01
        
        and many more…
        

Q4. Whats the default name for spfile?

- → spfilesid.ora   ,i.e,
- **→ spfileprod.ora**
- Example: /u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileprod.ora

SPfile is a binary file (can’t be edited directly) and dynamic file.

*Check if instance started with SPFILE:*

```sql
SHOW PARAMETER spfile;
```
> If path is shown → started with SPFILE.
If blank → started with PFILE.

*Modify SPFILE parameters using:*

```sql
ALTER SYSTEM SET parameter_name = value 
SCOPE = SPFILE;
```
> scope could be = spfile or memory or both

2. Pfile ( Parameter File )

- We can create a Pfile from SPfile, we create it manually.
- Pfile is a text file, editable manually.
- the default name for Pfile:
    - initsid.ora    i.e.,
    - **initprod.ora**
- Location is same as SPfile: **$ORACLE_HOME/dbs**
- We can view or edit it:

```sql
cat initprod.ora
vi initprod.ora
```

**SPfile and Pfile:**

Convert between them:

```sql
CREATE PFILE FROM SPFILE;
CREATE SPFILE FROM PFILE;
```

If both exist in $ORACLE_HOME/dbs, the instance starts with **SPFILE by default**.

If SPFILE not found → starts with PFILE.

If neither found → instance won’t start.

### 6. Control File

Contains:
	•	Database name
	•	Locations of datafiles & redo log files
	•	Checkpoint info
	•	Log switch numbers
	•	Recovery details

During Mount Stage: Control file is read to identify all physical datafile locations.

### 7. Datafile and Checkpoint Relation (in OPEN stage)

At open mode, Oracle verifies that checkpoint data (from control file and datafile header) match.
If consistent → database opens successfully.

***
## Day 05. Oracle Parameters, Scopes & Storage Structure
### 1. ALTER SYSTEM and Parameter Scopes

* Syntax:

``` 
ALTER SYSTEM SET parameter_name = new_value SCOPE = [SPFILE | MEMORY | BOTH]; 
```
Meaning of SCOPE:

1. **SPFILE**

_meaning_: Changes will be written only to the server parameter file (spfile).

_effect_: The change takes effect after restarting the instance.

_example_: scope = spfile

```
ALTER SYSTEM SET control_files = '/u01/app/oracle/oradata/PROD/control01.ctl' SCOPE = SPFILE;
```
> This change will take effect only after instance restart (a “bounce”).

2. **MEMORY**

_meaning_: Changes apply immediately to the running instance (in memory only).

_effect_: The change is temporary, lost after restart.

_example_: scope = memory

```
ALTER SYSTEM SET sql_trace = TRUE SCOPE = MEMORY;
SHOW PARAMETER sql_trace;
```
> The parameter value changes immediately (from FALSE → TRUE),
but after restarting the instance, it will revert — because it was not saved in the spfile.
This means it was only a temporary change in memory.

3. **BOTH**

_meaning_: Changes are applied in memory and also saved in spfile.

_effect_: The change takes effect immediately and remains permanent even after restart.

_example_: scope = both

```
ALTER SYSTEM SET undo_tablespace = undo02 SCOPE = BOTH;
```
> The change happens now and also gets saved permanently in spfile.

**SUMMARY:**

* SPFILE or BOTH → Permanent changes
* MEMORY → Temporary changes

### 2. When SPFILE is not available

If Oracle doesn’t find an spfile, it automatically looks for a PFILE (initprod.ora) to start the instance.

* We can manually edit PFILE using:

```vi initPROD.ora```

* Example:

```processes = 350```

> After saving this change, we must restart the instance for the new value to take effect.

### 3. Parameters and Instance Restart

There are types of parameters based on how they take effect:

a. **Immediate**

_Description_: Take effect instantly

_Restart Required_: No

b. **Deferred**

_Description_: Take effect only after restart

_Restart Required_: Yes

c. **False**

_Description_: Not modifiable dynamically

_Restart Required_: Yes

### 4. Oracle Storage Architecture

Oracle divides storage into two main parts:

1. Logical Storage : Tablespaces — how data is logically organized

2. Physical Storage : Datafiles — how data is physically stored on disk

Example Structure:

<img width="886" height="291" alt="Screenshot 2025-10-06 at 8 08 21 PM" src="https://github.com/user-attachments/assets/9d93de54-a545-4be0-8772-a1e5a931d148" />

Visualization:

<img width="1600" height="1210" alt="image" src="https://github.com/user-attachments/assets/1a3d71b8-c90a-4ab6-adc6-8f0753048d97" />

```Database```
 ```└── Tablespace```
      ```└── Segment (e.g., a table)```
           ```└── Extent (group of blocks)```
                ```└── Block (smallest storage unit)```


***

## Day 06. Tablespace and Datafile

### 1. Logical and Physical Storage

When data is stored in Oracle:
* It’s logically stored inside tables (the user’s view).
* It’s physically stored in datafiles on the disk.

Each tablespace (logical storage) is connected to one or more datafiles (physical storage).

Example:

* SYSTEM(Tablespace) -> system01.dbf(Datafile)
* SYSAUX(Tablespace) -> sysaux01.dbf(Datafile)
* USERS(Tablespace) -> users01.dbf(Datafile)

> The logical name (like SYSTEM) and its physical file (system01.dbf) are linked.

### 2. Why do Datafiles end with 01, 02, 03…?

> If the first datafile (e.g., users01.dbf) becomes full, Oracle allows us to add another datafile to the same tablespace (e.g., users02.dbf, users03.dbf, and so on).
> That’s why the numbering helps track multiple files under the same tablespace.

### 3. Number of Datafiles Allowed

* By default, Oracle allows up to 200 datafiles per database.
* However, depending on configuration (and Oracle edition), this can go up to 1022 datafiles.

This limit is stored inside the control file, which keeps information about how many datafiles can exist and where they are located.

### 4. Datafile Size Calculation

**The maximum size of a datafile depends on the database block size (db_block_size).**

If one block = 8KB (default), and there are approximately 4 million blocks,
then:

> Maximum datafile size = 8KB × 4 million = 32GB

a. 2 KB = 2kb × 4 million = 8GB (Max Datafile Size)
b. 4 KB = 4kb × 4 million = 16GB (Max Datafile Size)
c. 8 KB = 8kb × 4 million = 32GB (Max Datafile Size)

So, if you need more storage than that, you’ll either:
* Add another datafile, or
* Use a bigfile tablespace.

### 5. Tablespace Types: Smallfile vs Bigfile

1. Smallfile Tablespace = Default type. Can have up to 200 datafiles, each up to ~32GB (depending on block size. Example: users01.dbf, users02.dbf, users03.dbf.

2. Bigfile Tablespace = Can have only one datafile, but that single file can be very large (up to TBs). Example: users01.dbf (only one file, huge size)

> Example (8KB block size):
> * Smallfile = upto 32GB 
> * BigFile = upto 32TB 

### 6. Can We Change the Default Block Size?

> No.
We cannot change the default block size of a database after creation.
To change it, we must recreate the database with a different DB_BLOCK_SIZE value.

### 7. Segments, Extents, and Blocks

When we create a table, e.g.:

```
CREATE TABLE t1 (id NUMBER, name VARCHAR2(20));
```

That table (T1) is stored as a segment inside the tablespace.

* Segment = The table’s data storage area.
* Extent = A group of blocks inside that segment.
* Block = The smallest unit of data (like 8KB).

> When we insert data (e.g., INSERT INTO T1 VALUES (1, 'A');),
Oracle fills one block after another. Once all 8 blocks in an extent are full, Oracle automatically allocates a new extent.
This continues until the datafile becomes full — then we'll need to add a new datafile.

### 8. Tablespace Operations

We can do several actions on a tablespace:

* Create a tablespace
* Add or drop datafiles
* Take tablespace offline/online
* Make tablespace read-only
* Resize datafiles
* Backup or drop tablespace

### 9. SQL Commands

1. Create a Tablespace

```
CREATE TABLESPACE nikita
DATAFILE '/u01/app/oracle/oradata/PROD/nikita01.dbf'
SIZE 50M AUTOEXTEND ON;
```

2. View Tablespaces and Datafiles

```
SELECT file_id, tablespace_name, file_name
FROM dba_data_files;
```

3. Add a New Datafile

```
ALTER TABLESPACE nikita
ADD DATAFILE '/u01/app/oracle/oradata/PROD/nikita02.dbf'
SIZE 50M AUTOEXTEND ON;
```

4. Create a Bigfile Tablespace

```
CREATE BIGFILE TABLESPACE abhishek
DATAFILE '/u01/app/oracle/oradata/PROD/abhishek01.dbf'
SIZE 100M AUTOEXTEND ON;
```

5. Check Tablespace Type

```
SELECT tablespace_name, status, bigfile
FROM dba_tablespaces;
```

6. Resize a Datafile

```
ALTER DATABASE DATAFILE '/u01/app/oracle/oradata/PROD/nikita01.dbf'
RESIZE 100M;
```

7. Offline a Tablespace

```
ALTER TABLESPACE nikita OFFLINE;
```

8. Bring Tablespace Online

```
ALTER TABLESPACE nikita ONLINE;
```

9. Offline a Datafile

```
ALTER DATABASE DATAFILE '/u01/app/oracle/oradata/PROD/nikita01.dbf' OFFLINE;
```

### Difference Between: Offline Tablespace vs Offline Datafile vs Read-Only Tablespace

* Offline Tablespace = Makes the entire tablespace unavailable to users (all datafiles inside it).
* Offline Datafile = Only one datafile becomes unavailable, while others in the tablespace stay active.
* Read-Only Tablespace = Users can query data but cannot modify it. 

### Useful DBA Views

* to check all Datafiles = **DBA_DATA_FILES**    => _SELECT * FROM dba_data_files;_
* to check temp files = **DBA_TEMP_FILES**    => _SELECT * FROM dba_temp_files;_
* Tablespace details = **DBA_TABLESPACES**    => _DESC dba_tablespaces;_
* Tablespace usage = **DBA_TABLESPACE_USAGE_METRICS**    => _SELECT * FROM dba_tablespace_usage_metrics;_
* Threshold info = **DBA_TABLESPACE_THRESHOLDS**    => _SELECT * FROM dba_tablespace_thresholds;_

### Check Block Size

```
SHOW PARAMETER db_block_size;
```

**Block usage example**

Block = 8kb

* 1KB for Information
* 3KB for Updates
* 4KB for Row Data

***

## Day 07. Tablespace & Datafile (Part 2) | Undo, Temporary & Control Files

### 1. Undo Tablespace

What is Undo?

The Undo tablespace is used to store old values of data before they are modified.
It helps in two major operations:
* Read Consistency
* Rollback

**📍a. Read Consistency**

Imagine this:

- **Nikita** runs an UPDATE query but hasn’t committed yet.
- **Abhishek** runs a SELECT query on the same table at the same time.

What value will Abhishek see?

He’ll still see the **old (uncommitted)** value — the consistent state of the database before Nikita’s update.

This is called **Read Consistency**, and it is provided by the **Undo Tablespace**.

Even if Nikita opens a *new terminal session*, she will see the old value until her changes are committed.

**📍b. Rollback**

If Nikita realizes her change was wrong and runs:

```
ROLLBACK;
```

> Oracle uses the Undo tablespace to restore the previous value (the old image).

**What if Undo Tablespace is Missing?**

If someone accidentally deletes or loses the Undo tablespace file, Oracle will try to manage read consistency internally, but it won’t be able to maintain it for long.

Metadata can still be handled, but Undo-related operations will suffer.

**📍c. Creating and Managing Undo Tablespace**

* To check Undo settings:
```
SHOW PARAMETER undo;
```

* Example output:
```
undo_tablespace = UNDOTBS01
undo_retention  = 900
```

* To check existing datafiles:
```
SELECT file_id, tablespace_name, file_name FROM dba_data_files;
```

* Example output shows files like:
```
SYSTEM, SYSAUX, USERS, UNDOTBS01
```

1. Create a New Undo Tablespace

```
CREATE UNDO TABLESPACE undotbs02 
DATAFILE '/u01/app/oracle/oradata/PROD/undotbs02.dbf' 
SIZE 50M AUTOEXTEND ON;
```

2. Check again:

```
SELECT file_id, tablespace_name, file_name FROM dba_data_files;
```

> If the previous undo file was deleted, Oracle will still show its logical entry even if the physical file is missing.

3. Set New Undo Tablespace as Default

```
ALTER SYSTEM SET undo_tablespace = undotbs02 SCOPE = BOTH;
```

If this throws:

> ORA-32001: write to SPFILE requested but no SPFILE specified

That means our database is running from a PFILE (not SPFILE).
To fix:

```
CREATE SPFILE FROM PFILE;
SHUTDOWN IMMEDIATE;
STARTUP;
```

> **Now re-run the alter statement.**

**Undo Retention**

> The undo retention period determines how long old data is kept in Undo before being overwritten.

```
ALTER SYSTEM SET undo_retention = 1800;
SHOW PARAMETER undo;
```
_If not specified, it defaults to both memory and spfile._

**d. ❗ ORA-01555: Snapshot Too Old Error**

> Occurs when a long-running query tries to access Undo data that has already expired.

Example:
* User A runs:

```
SELECT * FROM employees ORDER BY emp_id;
```
_(takes ~1 hour)_

* User B runs:

```
DELETE FROM employees WHERE salary > 20000;
COMMIT;
```

> Undo keeps the old data for a limited time (say 15 minutes).
If User A’s query runs longer than that, Oracle can’t fetch the old version →
ORA-01555 (Snapshot too old) error.

**Solution:
Increase Undo retention or size of Undo tablespace.**

```
ALTER SYSTEM SET undo_retention = 3600;
```

_Once expired, those records are gone permanently; they can’t be fetched again._

### 2. Temporary Tablespace

What is Temporary Tablespace?

When you connect to the database, Oracle assigns PGA (Program Global Area).
Inside PGA, there’s a sorting area used for operations like:
* GROUP BY
* ORDER BY

If sorting data exceeds the available PGA memory, Oracle temporarily uses the Temporary Tablespace.

So Temporary Tablespace = Overflow area for sorting and grouping.

**a. Create a New Temporary Tablespace**

```
CREATE TEMPORARY TABLESPACE temp2 
TEMPFILE '/u01/app/oracle/oradata/PROD/temp02.dbf'
SIZE 100M AUTOEXTEND ON;
```

**b. To view properties:**

```
SELECT * FROM database_properties;
```

**c. Make it Default**

```
ALTER DATABASE DEFAULT TEMPORARY TABLESPACE temp2;
```

**d. Check:**

```
SELECT property_name, property_value FROM database_properties;
```

**e. View Temporary Files**

```
SELECT file_id, tablespace_name, file_name FROM dba_temp_files;
```

### 3. Control Files

What are Control Files?

Control files record the structure and status of the entire database.

Usually, Oracle maintains two control files in different locations for redundancy.

**a. To check control file locations: In Nomount mode**

```
SHOW PARAMETER control_files;
```

or, **b. To check control file locations: In Mount mode**

```
SELECT name FROM v$controlfile;
```

**Typical Locations**

```
*  /u01/app/oracle/oradata/PROD/control01.ctl
*  /u01/app/oracle/fast_recovery_area/PROD/control02.ctl
```

What Control Files Contain

All control files have identical information:
1. Datafile information and locations
2. Redo log file info
3. Archive log details
4. Backup info
5. Checkpoint information:
	•	SCN number (System Change Number)
	•	RBA (Redo Byte Address)
	•	Checkpoint position
	•	Log switch number

Database Stages & Control Files
	•	Nomount: Oracle reads control file locations.
	•	Mount: Oracle opens and reads control files.
	•	If any control file is missing, DB won’t open.

***
## Day 08. Control File, Multiplexing & Intro to Alert Log Files

### Database Architecture Overview

* Instance = SGA (Memory Structure) + Background Processes (Process Structure)
* Database = Datafiles on Hard Disk (Storage Structure)

When a database is created, **five datafiles** are automatically created 
* SYSTEM
* SYSAUX
* UNDO
* USERS
* TEMP

Along with two control files — both created in different locations.

* To check their locations:
```
SQL> show parameter control_files;
```

* Example output:
```
control01.ctl
control02.ctl
```

### Control File

What It Contains: A control file stores crucial information about the database, such as:
* Datafile information
* Redo log file information
* Checkpoint information
* Archive log info
* Backup and recovery information

> If a control file is missing, the mount phase of database startup fails because Oracle can’t locate or read the datafile details.

### Control File Multiplexing

**Why do we multiplex control files?**

> To protect against corruption or accidental deletion of a single control file.
All control files contain identical information, but they’re placed in different locations for redundancy.

* Check existing control files:
```
SQL> SELECT name FROM v$controlfile;
```

* Example output:
```
/u01/app/oracle/oradata/PROD/control01.ctl
/u01/app/oracle/fast_recovery_area/PROD/control02.ctl
```

### Steps to Create a Third Control File

1. Check current control files
```
SQL> SELECT name FROM v$controlfile;
```

2. Shutdown the database
```
SQL> SHUTDOWN IMMEDIATE;
```

3. Create a new directory (as root user)
```
# mkdir /u02
# chown -R oracle:oinstall /u02
# chmod -R 775 /u02
```

4. Copy one of the existing control files to the new location
```
$ cd /u01/app/oracle/oradata/PROD
$ cp control01.ctl /u02/control03.ctl
```

5. Start database in NOMOUNT mode
```
SQL> STARTUP NOMOUNT;
```

6. Add the new control file location to SPFILE
```
SQL> ALTER SYSTEM SET control_files =
  '/u01/app/oracle/oradata/PROD/control01.ctl',
  '/u01/app/oracle/fast_recovery_area/PROD/control02.ctl',
  '/u02/control03.ctl'
  SCOPE=SPFILE;
```

7. Restart the database
```
SQL> SHUTDOWN IMMEDIATE;
SQL> STARTUP;
```

8. Verify
```
SQL> SELECT name FROM v$controlfile;
```

> **Now all three control files contain identical data.**

**Scenario 1 — Control File Deleted, Recreate It by Copying**

* Steps:
```
$ cd /u01/app/oracle/oradata/ORCL
$ cp control01.ctl control03.ctl
$ mv control03.ctl /u02/
```
* Then start SQL*Plus and verify:
```
SQL> STARTUP;
SQL> SELECT name FROM v$controlfile;
```
> The database mounts and opens successfully, and all three control files are again synchronized.

**Scenario 2 - Control File Deleted, Use Only Remaining Two**

> If you don’t want to recreate the deleted one,
you can update the SPFILE to tell Oracle to use only the two available control files.

```
SQL> STARTUP NOMOUNT;

SQL> ALTER SYSTEM SET control_files =
'/u01/app/oracle/oradata/ORCL/control01.ctl',
'/u01/app/oracle/fast_recovery_area/ORCL/control02.ctl'
SCOPE=SPFILE;

SQL> SHUTDOWN IMMEDIATE;
SQL> STARTUP;
```

> Database will open normally using the remaining two control files.

### Alert Log & Trace Files

> Alert log records every major event, such as:
* Database startup / shutdown
* Tablespace creation
* Tablespace offline/online/read-only
* Add/drop datafiles
* Drop tablespace
* Alter datafile or redo log
* Backup, restore, recover
* Errors (ORA-XXXX)

* To Check Alert Log Path:
```
SQL> SHOW PARAMETER dump;
```

* Example path:
```
/u01/app/oracle/diag/rdbms/orcl/orcl/trace
```

* To View the Alert Log File:
```
$ cd /u01/app/oracle/diag/rdbms/orcl/orcl/trace
$ ls -ltr alert_orcl.log
$ tail -100 alert_orcl.log       # last 100 lines
$ tail -f alert_orcl.log         # live updates
```

* Example: Creating a Tablespace & Checking Alert Log
```
SQL> CREATE TABLESPACE sha_sha 
     DATAFILE '/u01/app/oracle/oradata/ORCL/sha_sha01.dbf' 
     SIZE 50M AUTOEXTEND ON;
```

* Now watch the alert log:
```
$ tail -f alert_orcl.log
```
> We'll see an entry confirming the creation of sha_sha tablespace.

***
## Day 09. Redo Log Files & Archive Log

### Purpose of Redo Log Files

> Redo Log Files record all changes made to the database.
They are crucial for instance recovery — if the database crashes, Oracle can replay these logs to restore committed transactions.
* LGWR (Log Writer) process writes data from Redo Buffer Cache (in SGA) → to Redo Log Files.
* These files ensure no committed transaction is lost during failure.

### Viewing Redo Log Information

* See Redo Log Files and their locations:
```
SELECT * FROM v$logfile;
```
* Check Redo Log Groups and their status:
```
SELECT * FROM v$log;
```
> Each group can have multiple members, and each member is typically around 200 MB in size.

**Common Statuses:**
1. CURRENT → currently being written by LGWR
2. ACTIVE → required for instance recovery
3. INACTIVE → not needed for recovery, safe to drop

### Redo Log Structure

By default, Oracle provides 3 groups, each with one or more members:
```
redo01.log
redo02.log
redo03.log
```
> We can add new groups or members if needed.

### Queries for Redo Log Details

* See current database log mode:
```
SELECT name FROM v$database;
```
* Check Redo Log size and members:
```
SELECT group#, members, status,
       SUM(bytes/1024/1024) AS size_MB
FROM v$log
GROUP BY group#, members, status;
```

### Adding & Dropping Redo Log Files

* Add a new Redo Log Group:
```
ALTER DATABASE ADD LOGFILE GROUP 4
('/u01/app/oracle/oradata/ORCL/redo04.log') SIZE 400M;
```
* Drop a Redo Log Group:
```
ALTER DATABASE DROP LOGFILE GROUP 1;
```
> Only drop a group if its status is INACTIVE and not CURRENT or ACTIVE.

### Adding & Dropping Redo Log Members

* Add a member to a group:
```
ALTER DATABASE ADD LOGFILE MEMBER
'/u01/app/oracle/oradata/ORCL/redo07.log' TO GROUP 3;
```
* Drop a member from a group:
```
ALTER DATABASE DROP LOGFILE MEMBER
'/u01/app/oracle/oradata/ORCL/redo07.log';
```
## Archive Log 

> Archive Log mode means Oracle keeps a copy of filled Redo Log Files before reusing them.
It allows point-in-time recovery and is essential for backup strategies.

* Check Archive Log Mode:
```
ARCHIVE LOG LIST;
SELECT log_mode FROM v$database;
```
* Switch to Archive Log Mode:
```
SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE ARCHIVELOG;
ALTER DATABASE OPEN;
```
* Switch back to NoArchive Mode:
```
SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE NOARCHIVELOG;
ALTER DATABASE OPEN;
```
### View Archive Log Destinations

```
DESC v$archive_dest;
SELECT dest_id, destination, status FROM v$archive_dest;
```
> * There can be up to 31 archive destinations,
but by default, Oracle uses destination 1 (FRA — Fast Recovery Area).

* To check where the archives are stored:
```
SHOW PARAMETER recovery;
```
* Default path:
` /u01/app/oracle/fast-recovery-area/ORCL/ARCHIVELOG `

* we can check files using:
```
$ cd /u01/app/oracle/fast-recovery-area/ORCL/ARCHIVELOG
$ ls -ltr
```

## Password File

* Used for remote login of SYS or privileged users.
* Only DBAs or higher-authority users can access via password authentication.

***

## Day 10. Password File, Alert Log & Trace File
### Password File

**Location**

* Password file is stored outside the database storage structure (unlike datafiles, redo logs, or control files).
* It’s located under:
```
$ORACLE_HOME/dbs
```

* Example Path
```
/u01/app/oracle/product/19.0.0/dbhome_1/dbs/orapworcl
```

**Why not under /oradata?**

> Because it behaves like SPFILE or PFILE, not like data storage files.
It’s part of the instance configuration, not the database itself.

**Purpose**

* The password file is used for remote login authentication (for privileged users like SYSDBA, SYSOPER).
* Only higher-authority DBAs can use this file to log in remotely.
* It stores usernames and encrypted passwords for administrative users.

### Creating a Password File

**Method 1: Copy an Existing Password File**

```
$ cd $ORACLE_HOME/dbs
$ ls -ltr
# shows existing password file (e.g., orapwprod)
$ cp orapwprod orapworcl
```
> This duplicates the existing password file for another database.

**Method 2: Create a New Password File Manually**

```
$ orapwd file=orapwsha entries=5
Password: ORAsha$123
```

* orapwd file → defines the name of the new password file
* entries=5 → allows up to 5 users to connect remotely using this password file
* The system will prompt you to enter a password

* Example:
```
$ orapwd file=orapwaishi entries=5
Password: ORAsha$123
```
### ALERT LOG & TRACE FILES

**Location**

* Alert log and trace files are stored under:
```
/u01/app/oracle/diag/rdbms/<DB_NAME>/<INSTANCE_NAME>/trace
```
* Example:
```
/u01/app/oracle/diag/rdbms/orcl/orcl/trace
```

* Default alert log name:
```
alert_<SID>.log
# e.g. alert_orcl.log or alert_prod.log
```

**What They Contain**

**Alert Log**

* Database activity (startup, shutdown)
* Tablespace creation
* Datafile operations (add/drop/alter)
* Archive log switches
* Backup/recovery actions
* ORA- errors (summary)

**Trace Files**

* Detailed technical explanation of ORA errors
(why it occurred, where, and what process was involved)

**Viewing Alert Log Manually**

* To check last 100 lines:
```
$ tail -100 alert_orcl.log
```
* To monitor in real-time:
```
$ tail -f alert_orcl.log
```
* To find its location via SQL:
```
SHOW PARAMETER dump;
```

**Viewing via Tool (ADRCI)**

* Step 1: Set environment

```
$ . oraenv
ORACLE_SID = orcl
```
* Step 2: Start ADRCI
```
$ adrci
adrci>
```
* Step 3: Commands inside ADRCI
```
adrci> show alert
adrci> show home
adrci> set home diag/rdbms/orcl/orcl/trace
adrci> show alert
```

**Shortcuts inside ADRCI:**
* :1 → jump to top
* :$ → jump to last line
* ?ORA → find all ORA-related errors

**Managing Alert Logs**

* To Backup Alert Log File:
```
$ cd /u01/app/oracle/diag/rdbms/orcl/orcl/trace
$ cp alert_orcl.log alert_orcl_bkp_07Oct25.log
```

* To Delete Alert Log File:
```
$ cd /u01/app/oracle/diag/rdbms/orcl/orcl/trace
$ rm alert_orcl.log
```

> **If deleted, Oracle automatically creates a new alert log when the database starts again.
Only previous entries (history) are lost.**

* **Purging Trace Files (Using ADRCI)**

```
$ adrci
adrci> show home
adrci> set home diag/rdbms/orcl/orcl
adrci> purge -age 60
```
> This removes trace and log files older than 60 days.

***
## Day 11. Dynamic Performance Views (V$ Views)

> These views provide real-time information about the database, instance, control files, redo logs, and datafiles.

* To See Database Status

```
SELECT name, open_mode, log_mode FROM v$database;
```
* To See Instance Information
```
DESC v$instance;

SELECT instance_number, instance_name, host_name,
       TO_CHAR(startup_time, 'DD-MON-YYYY HH24:MI:SS') AS startup_time,
       status
FROM v$instance;
```
* To See Control File Information
```
DESC v$controlfile;
SELECT * FROM v$controlfile;
```
* To See Redo Log Information
```
DESC v$log;
SELECT * FROM v$log;
```
* To See Log File Information
```
DESC v$logfile;
SELECT * FROM v$logfile;
```
* To See Datafile Information
```
DESC v$datafile;
SELECT * FROM v$datafile;
```
`All these are called “Dynamic Performance Views”
They provide live performance and configuration info about the database at runtime.`

***
## Lock, Latches and Deadlocks

Oracle manages concurrent transactions using Locks and Latches to maintain data consistency and system integrity.
While Locks protect data in the database, Latches protect memory structures in the SGA (System Global Area).

* **Locks** → Protect data objects (rows, tables)
* **Latches** → Protect memory structures (SGA, buffer cache)

### Locks

A Lock prevents other sessions from accessing the same resource in a way that could cause inconsistencies.

**When Locks Are Applied**
* During DML (UPDATE, DELETE, INSERT)
* During DDL (ALTER, DROP, TRUNCATE)
* During SELECT with FOR UPDATE

### Shared Lock

When any user runs a DML command on a table, Oracle automatically creates two types of locks:

1. **Exclusive Lock (Row-Level)** – on the row being modified.
2. **Shared Lock (Table-Level)** – on the table to prevent structural changes (DDL).

This ensures:
* Data integrity during transactions.
* Protection from DDL modifications until commit or rollback.

**Example:**

* Session 1:
```
UPDATE scott.t1 SET ename='AA' WHERE id=100;
-- Not yet committed
```
* Session 2:
```
UPDATE scott.t1 SET sal=3000 WHERE id=100;
-- Will wait until Session 1 commits or rolls back
```
> Oracle enforces row-level locking but the table remains accessible for other rows.

* **If the waiting persists, the DBA can end Session 1 using:**
```
ALTER SYSTEM KILL SESSION '<sid>,<serial#>';
```

* Session 3:
```
UPDATE scott.t1 SET sal = 5000 WHERE id = 200;
-- Works fine (different row)
```

So:
* Other users can perform DML on different rows.
* But DDL (like ALTER, DROP, TRUNCATE) will be blocked.

## LATCHES

A Latch is a short-term, lightweight lock used internally by Oracle to serialize access to in-memory structures (like Shared Pool, Redo Buffer Cache, etc.).

### Deadlocks

A **Deadlock** occurs when two sessions hold locks that the other needs — causing a circular wait.
Oracle detects and resolves deadlocks automatically.

**Example:**

* Session 1:
```
UPDATE emp SET ename='AAA' WHERE id=100;
UPDATE emp SET sal=4000 WHERE id=101;
```
* Session 2:
```
UPDATE emp SET loc='KOL' WHERE id=101;
UPDATE emp SET ename='BBB' WHERE id=100;
```

** Both sessions are waiting on each other.**

* Error generated:
```
**ORA-00060**: deadlock detected while waiting for resource
```
We can check this in:
> * Alert Log: /u01/app/oracle/diag/rdbms/<db_name>/<sid>/trace/alert_<sid>.log
> * Trace File: /trace directory.

***
## Instance Shutdown
### Instance Shutdown Modes

Oracle provides 4 shutdown modes for managing database instances.

<img width="1056" height="790" alt="image" src="https://github.com/user-attachments/assets/873cc355-746a-47e3-a7bf-04332be1a969" />

**1.1 Shutdown Normal**

```
SHUTDOWN;
```
> This is the safest but slowest shutdown.

**1.2 Shutdown Transactional**

```
SHUTDOWN TRANSACTIONAL;
```
> Waits only for active transactions.

Used when:

* We want all **running transactions** to finish safely.
* But don’t want to wait for idle sessions.

**1.3 Shutdown Immediate**

```
SHUTDOWN IMMEDIATE;
```
> Most commonly used.
Rolls back active transactions and shuts down quickly.
> This is the most preferred mode by DBAs.

**1.4 Shutdown Abort**

```
SHUTDOWN ABORT;
```
> Crash shutdown. Used during hang situations.

Used only when:

* Database is stuck.
* IMMEDIATE is not working.
* Server is hanging.

**Recommended Pre-Shutdown Steps**

**Before shutdown, switch logfiles 2–3 times**

To avoid data loss:
```
ALTER SYSTEM SWITCH LOGFILE;
ALTER SYSTEM SWITCH LOGFILE;
ALTER SYSTEM SWITCH LOGFILE;

ALTER SYSTEM CHECKPOINT;
```
**Shutdown Sequence**

1. Database Closed
2. Database Dismounted
3. Instance Shutdown (SGA + background processes die)

This is EXACT opposite of startup.

