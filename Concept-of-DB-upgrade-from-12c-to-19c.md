### Why Do We Upgrade a Database?

We might think:

**“If database is working fine, why upgrade?”**

The answer is **Oracle Support** and **Stability**.

Just like a mobile phone gets bugs (slow performance, heating issue, security issue, app crash), Oracle Database also gets:
* Performance bugs
* Security vulnerabilities
* Memory leaks
* Internal errors
* Feature limitations

Oracle’s internal engineering team fixes these issues and releases:
* New patches
* New Release Updates (RU)
* New major versions (18c, 19c, 23ai etc.)

If we are using an older version (for example 12c) and Oracle has ended support for it, then:
* No security fixes
* No bug fixes
* No production support from Oracle
* No help in P1 / P2 incidents

So the major reason for upgrade is:

**`To continue receiving Oracle Support.`**

Oracle Support is available via:
1. MOS (My Oracle Support)
2. Oracle Support contact channels

_Companies pay annual support cost, and for that Oracle provides assistance._

### What Happens If We Don’t Upgrade?

Suppose:
* Database crashes
* Datafile gets corrupted
* Control file missing
* Instance not starting

If the database version is out of support, Oracle may not provide fixes or patches.

So before support expiry, **companies plan upgrades.**

Example:

If 12c support ends in 2026,
then before 2026 we must move to 19c.

### What is Upgradation?
Upgradation means:

Upgrading the software version only.

Example:
* OS remains same (Linux 7.9)
* Storage remains same
* Server remains same
* Only database version changes from 12c → 19c

**That is called Software Upgradation.**

### What is Migration?

Migration means:

Hardware + Software both change.

Example:
* Linux 7  → Linux 9.5
* Oracle   → PostgreSQL
* HDD      → Advanced SSD
* Server 1 → Server 2

**That is Migration.**

#  Database Upgrade from 12c to 19c (Precheck, Upgrade Execution and Post-Upgrade Validation)

### 1. Overview

This document describes the structured approach followed to upgrade an Oracle Database from 12c to 19c using the AutoUpgrade utility.

The upgrade was performed on a standalone environment where:
* Source database version: 12c
* Target database version: 19c
* OS remained unchanged
* Only database software version was upgraded

The upgrade process is divided into three major phases:
1. Pre-Upgrade Checks
2. Upgrade Execution
3. Post-Upgrade Validation

##  2. Pre-Upgrade Phase

Pre-upgrade validation ensures that the database is technically ready for upgrade and avoids failures during execution.

### 2.1 Verify Current Database Version

```
SELECT banner FROM v$version;
```
> Confirm that the database is running on 12c and note the exact release version.

### 2.2 Validate Invalid Objects

Invalid objects may cause upgrade issues, especially system-owned objects.

Recompile:
```
@?/rdbms/admin/utlrp.sql
```
> Oracle recommends to run utlrp.sql twice. 

Check invalid object count:
```
SELECT owner, COUNT(*) 
FROM dba_objects 
WHERE status='INVALID'
GROUP BY owner;
```
> Special attention must be given to:
> * SYS
> * SYSTEM

> Application schema invalid objects are usually acceptable but should still be reviewed.

### 2.3 Purge Recyclebin

Objects in recyclebin may interfere with upgrade validation.

```
PURGE DBA_RECYCLEBIN;
```
> Recommended to execute twice to ensure complete cleanup.

### 2.4 Confirm Source and Target Oracle Homes

Source Home (12c):
```
SHOW PARAMETER spfile;
```
Target Home (19c) must already be installed prior to upgrade.

Example:
* 12c: /u02/app/oracle/product/12.2.0/dbhome_1
* 19c: /u01/app/oracle/product/19.0.0/dbhome_1

Upgrade cannot proceed unless 19c binaries are installed.

### 2.5 Verify Operating System Compatibility
```
cat /etc/os-release
```
> Oracle 19c requires minimum supported OS version (e.g., Linux 7.7+).

### 2.6 Create Upgrade Log Directory

To track logs separately:
```
cd /u02
mkdir upgrade_to_19c
cd upgrade_to_19c
```

### 2.7 Flashback and FRA Validation (For GRP Creation)

AutoUpgrade creates a Guaranteed Restore Point (GRP).

Verify:
```
SELECT flashback_on FROM v$database;
SELECT space_limit, space_used FROM v$recovery_file_dest;
```
Requirements:
* Flashback must be ON
* FRA must have sufficient free space

## 3. Upgrade Execution Phase

Upgrade was performed using Oracle AutoUpgrade utility.

Utility location:
```
$ORACLE_HOME/rdbms/admin/autoupgrade.jar
```
Java requirement:
```
java -version
```
> Java 1.8.x must be available.

### 3.1 Configuration File Creation

Generate sample configuration:
```
java -jar autoupgrade.jar -create_sample_file config
```
Rename and edit:
```
mv sample_config.cfg migrateprod.cfg
```
Key configuration parameters:
```
global.autoupg_log_dir=/u02/upgrade_to_19c/global_logs

upg1.log_dir=/u02/upgrade_to_19c/migrateprod_logs
upg1.sid=migrateprod
upg1.source_home=/u02/app/oracle/product/12.2.0/dbhome_1
upg1.target_home=/u01/app/oracle/product/19.0.0/dbhome_1
upg1.start_time=NOW
upg1.upgrade_node=localhost
```
### 3.2 AutoUpgrade Modes

Upgrade execution consists of the following modes:

**1. ANALYZE**

```
java -jar $ORACLE_HOME/rdbms/admin/autoupgrade.jar -config migrateprod.cfg -mode ANALYZE
```
Purpose:
* Performs readiness checks
* Identifies blocking issues
* Generates diagnostic logs

Check jobs:
```
lsj
```
or, 
```
status -job <jobid>
```
Review logs before proceeding.
```
tail -100f autoupgrade.err.log
```
> If errors exist → fix manually → rerun ANALYZE.

**2. FIXUPS**

```
java -jar $ORACLE_HOME/rdbms/admin/autoupgrade.jar -config migrateprod.cfg -mode FIXUPS
```
Purpose:
* Applies automated corrective actions
* Fixes configuration and parameter issues

Logs must be reviewed again.

**3. DEPLOY (Actual Upgrade)**

```
java -jar $ORACLE_HOME/rdbms/admin/autoupgrade.jar -config migrateprod.cfg -mode DEPLOY
```
> This initiates the real database upgrade.

### 3.3 Internal Upgrade Stages

> Stages:
* GRP = Guaranteed Restore Point creation
* PRECHECKS = Final validation before execution
* PREFIXUPS = Parameter adjustments
* DRAIN = Controlled database shutdown/restart
* DBUPGRADE = Data dictionary upgrade in migrate mode

* Database opens in: `ALTER DATABASE OPEN MIGRATE;`

Upgrade progress can be monitored through:
* AutoUpgrade logs
* Database alert log

## 4. Post-Upgrade Validation Phase

After upgrade completion, several validations must be performed.

### 4.1 Confirm Database Version

```
SELECT banner FROM v$version;
```
Database should now display 19c version.

### 4.2 Recompile Invalid Objects
```
@?/rdbms/admin/utlrp.sql
```
> Confirm no critical invalid objects remain.

### 4.3 Gather Dictionary Statistics
```
EXEC DBMS_STATS.GATHER_DICTIONARY_STATS;
```
> This ensures optimizer stability.

### 4.4 Update COMPATIBLE Parameter

Verify:
```
SHOW PARAMETER compatible;
```
> It should be 19.0.0 

If still set to 12.x:
```
ALTER SYSTEM SET compatible='19.0.0' SCOPE=SPFILE;
```
> Restart database to apply change.

### 4.5 Validate Timezone Version
```
SELECT * FROM v$timezone_file;
```

> If outdated, perform timezone upgrade as per Oracle documentation, i.e., its should be 32 or 35. 

### 4.6 Drop Guaranteed Restore Point

After full validation confirmation:
```
DROP RESTORE POINT <restore_point_name>;
```
> Failure to drop GRP may result in FRA space exhaustion.