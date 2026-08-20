## User and Schema

### Create a schema: shaadmin

<img width="1440" height="79" alt="Screenshot 2026-08-14 at 4 24 31 PM" src="https://github.com/user-attachments/assets/228c1813-b484-4ab4-8236-9f5b1d1466eb" />

### Create 4 tables in shaadmin schema 

<img width="1440" height="571" alt="Screenshot 2026-08-14 at 4 27 40 PM" src="https://github.com/user-attachments/assets/54917b73-803e-4b6f-a995-ba00ee2863ce" />

### Create public synonyms for those tables

<img width="1440" height="290" alt="Screenshot 2026-08-14 at 4 28 24 PM" src="https://github.com/user-attachments/assets/6a5498b4-2593-4e03-a047-79f9a9f4c7d6" />

### Create user: shauser and grant select, insert, update, delete on those 4 tables.

<img width="1440" height="170" alt="Screenshot 2026-08-14 at 4 30 15 PM" src="https://github.com/user-attachments/assets/1fd91004-ce25-406d-8cce-0bc3c055a851" />
<img width="1440" height="224" alt="Screenshot 2026-08-14 at 4 30 37 PM" src="https://github.com/user-attachments/assets/5838a06b-c8d0-40d9-b350-a5d649354e54" />

### Create user: pwcuser and grant select, insert, update on 3 tables using roles. 

<img width="1440" height="175" alt="Screenshot 2026-08-14 at 4 31 43 PM" src="https://github.com/user-attachments/assets/f0c5fac7-b616-478b-9bfb-946077f2bb29" />

<img width="1440" height="226" alt="Screenshot 2026-08-14 at 4 32 03 PM" src="https://github.com/user-attachments/assets/1e973d9e-1fc4-4d63-a166-9d63881b4228" />

<img width="1440" height="126" alt="Screenshot 2026-08-14 at 4 32 31 PM" src="https://github.com/user-attachments/assets/2d802d88-7d55-460a-b0a8-870a57dc3f54" />


***

## COA Application Data Migration & Schema Import Report: Oracle 19c Data Pump (impdp)

1. Project Overview & Objective

* Activity: Logical Database Migration using Oracle Data Pump (impdp).
* Source Artifact: Full database export binary dump file (FULL3.DMP).
* Target Environment: Oracle Database 19c Enterprise Edition (19.19.0.0.0) on Oracle Linux 8.
* Storage Layer: Oracle Automatic Storage Management (Oracle ASM) on +DATA.
* Objective: Restore and validate multi-schema transactional and reference datasets (COAINTGR, COARFRN, COATRXN).

2. Staging and Directory Object Setup

**Step 2.1: Linux OS Directory Creation**

(Create filesystem staging area for dump transfer, and Placed FULL3.DMP inside it)
```
mkdir -p /u01/app/oracle/migration_dir

ls -ltrh /u01/app/oracle/migration_dir/
```
<img width="1440" height="75" alt="Screenshot 2026-08-17 at 12 47 18 AM" src="https://github.com/user-attachments/assets/633c39ba-e6b2-4e61-a707-4c39b0f4f8dd" />

**Step 2.2: Oracle Database Directory Pointer Creation**

(connect as sysdba)
```
CREATE OR REPLACE DIRECTORY MIGRATION_DIR AS '/u01/app/oracle/migration_dir';
GRANT READ, WRITE ON DIRECTORY MIGRATION_DIR TO SYSTEM;
```
<img width="1440" height="395" alt="Screenshot 2026-08-17 at 12 49 08 AM" src="https://github.com/user-attachments/assets/b972ed39-e6cc-4d1f-9331-050ca6b3d9c6" />

3. Execution History, Errors Encountered & Root Cause Analysis

**Attempt 1: Baseline Execution (2,266 Errors)**
```
impdp system/oracle DIRECTORY=MIGRATION_DIR DUMPFILE=FULL3.DMP LOGFILE=migration_imp.log
```
**Observed Errors:**

> ORA-00959: tablespace 'COAINTGRDATA' does not exist

> ORA-00959: tablespace 'COARFRNDATA' does not exist

> ORA-00959: tablespace 'COATRXNDATA' does not exist

> ORA-01918: user 'COAINTGR' does not exist (Cascaded due to missing default tablespaces)

> ORA-39083: Object type TABLE/INDEX/PACKAGE failed to create

**Root Cause Analysis: The target database lacked the custom application data tablespaces defined in the source system DDL. Without them, user provisioning and subsequent table allocations failed completely.**

<img width="1440" height="866" alt="Screenshot 2026-08-17 at 12 55 35 AM" src="https://github.com/user-attachments/assets/86e242be-3507-4360-b5a4-3dda7b08a9b3" />

**Resolution Phase 1: Data Tablespace Creation**

(Tablespace Creation on ASM Diskgroup)
```
CREATE TABLESPACE COAINTGRDATA DATAFILE '+DATA' SIZE 100M AUTOEXTEND ON NEXT 50M MAXSIZE 10G;
CREATE TABLESPACE COARFRNDATA DATAFILE '+DATA' SIZE 100M AUTOEXTEND ON NEXT 50M MAXSIZE 10G;
CREATE TABLESPACE COATRXNDATA DATAFILE '+DATA' SIZE 100M AUTOEXTEND ON NEXT 50M MAXSIZE 10G;
```
<img width="1440" height="282" alt="Screenshot 2026-08-17 at 1 03 29 AM" src="https://github.com/user-attachments/assets/375d7f65-3b32-4cbd-8899-a18245078494" />

**Attempt 2: Post-Data Tablespace Execution (435 Errors)**

**Observed Errors:**

> ORA-00959: tablespace 'COAINTGRINDX' / 'COARFRNINDX' / 'COATRXNINDX' does not exist

> ORA-01917: user or role 'COA' / 'COAEXTSYS' / 'TSRTEST' does not exist

> ORA-12899: value too large for column MAVPASSWD

**Root Cause Analysis:**

> The schema architecture segregated data and indexes into separate storage tiers (*DATA vs *INDX).

> Object-level grant operations required security roles that did not exist on the target instance.

> Character set differences (WE8MSWIN1252 source to AL32UTF8 target) caused encrypted/multibyte string expansion on MAVPASSWD.

<img width="1440" height="866" alt="Screenshot 2026-08-17 at 1 07 15 AM" src="https://github.com/user-attachments/assets/7ea1d340-4221-4ef3-a1a2-68cb36848aad" />

**Resolution Phase 2: Index Tablespaces & Role Provisioning**
```
-- 1. Create Dedicated Index Tablespaces on ASM
CREATE TABLESPACE COAINTGRINDX DATAFILE '+DATA' SIZE 100M AUTOEXTEND ON NEXT 50M MAXSIZE 10G;
CREATE TABLESPACE COARFRNINDX DATAFILE '+DATA' SIZE 100M AUTOEXTEND ON NEXT 50M MAXSIZE 10G;
CREATE TABLESPACE COATRXNINDX DATAFILE '+DATA' SIZE 100M AUTOEXTEND ON NEXT 50M MAXSIZE 10G;

-- 2. Create Placeholder Security Roles
CREATE ROLE COA;
CREATE ROLE COAEXTSYS;
CREATE ROLE TSRTEST;
```
<img width="1440" height="477" alt="Screenshot 2026-08-17 at 1 09 45 AM" src="https://github.com/user-attachments/assets/f07135de-3723-41d5-96bf-56aaf7977135" />

4. Final Successful Execution

**Step 4.1: Execution**
```
impdp system/oracle DIRECTORY=MIGRATION_DIR DUMPFILE=FULL3.DMP LOGFILE=migration_imp_final.log
```
<img width="1440" height="867" alt="Screenshot 2026-08-17 at 1 13 11 AM" src="https://github.com/user-attachments/assets/a39028d9-fdbd-408d-9ff8-ec62d5c3ef57" />

**Step 4.2: Automated Recompilation**

(To resolve standard dependency ordering warnings (ORA-39082), executed Oracle's built-in recompilation utility)
```
@?/rdbms/admin/utlrp.sql
```
<img width="1440" height="867" alt="Screenshot 2026-08-17 at 1 15 54 AM" src="https://github.com/user-attachments/assets/e5ca2c1a-1b8f-48f5-802c-592f0b9e0816" />

5. Post-Migration Verification & Data Integrity Metrics

**Database Objects Summary**
```
SELECT owner, object_type, status, COUNT(*)
FROM dba_objects
WHERE owner IN ('COAINTGR', 'COARFRN', 'COATRXN')
GROUP BY owner, object_type, status
ORDER BY owner, object_type;
```
<img width="1440" height="577" alt="Screenshot 2026-08-17 at 1 17 51 AM" src="https://github.com/user-attachments/assets/e690da51-0205-4340-bd97-117c8d2cbea1" />

**Key Production Table Row Counts**
```
SELECT 'CCETTRAINPIPELINE' AS tab, COUNT(*) FROM COATRXN.CCETTRAINPIPELINE
UNION ALL
SELECT 'CCETTRAINAUTOMVMT', COUNT(*) FROM COATRXN.CCETTRAINAUTOMVMT
UNION ALL
SELECT 'CCEISGPSMVMT', COUNT(*) FROM COAINTGR.CCEISGPSMVMT;
```
<img width="1440" height="230" alt="Screenshot 2026-08-17 at 1 19 57 AM" src="https://github.com/user-attachments/assets/48e29077-d221-4316-b28b-502ed69e59d0" />


***
## Database Provisioning & Dump File Migration Lab Report

1. Executive Summary
* **Source Artifact:** Logical binary export dump file (`FULL3.DMP`).
* **Target Instance:** Brand new standalone database `mig_traindb` (Oracle 19c Enterprise Edition).
* **Storage Engine:** Oracle Automatic Storage Management (ASM) on `+DATA` / `+FRA`.
* **Application Dataset:** Indian Railways Control Office Application (COA) comprising `COAINTGR`, `COARFRN`, and `COATRXN` schemas.

2. Target Database Creation (DBCA Silent Mode)

To isolate the application from existing environments, a dedicated database was provisioned via DBCA:
```
dbca -silent -createDatabase \
  -gdbName mig_traindb \
  -sid mig_traindb \
  -createAsContainerDatabase false \
  -templateName General_Purpose.dbc \
  -emConfiguration NONE \
  -datafileDestination '+DATA' \
  -recoveryAreaDestination '+FRA' \
  -storageType ASM \
  -diskGroupName '+DATA' \
  -recoveryGroupName '+FRA' \
  -characterSet AL32UTF8 \
  -nationalCharacterSet AL16UTF16 \
  -totalMemory 800 \
  -sysPassword oracle \
  -systemPassword oracle
```
<img width="1440" height="770" alt="Screenshot 2026-08-17 at 2 35 58 PM" src="https://github.com/user-attachments/assets/1f99c9fe-742f-45e5-bbd3-7d3a637ffd95" />
<img width="1440" height="437" alt="Screenshot 2026-08-17 at 2 37 37 PM" src="https://github.com/user-attachments/assets/f1e5ad32-c7f2-43bc-b978-5d787283581b" />
<img width="1440" height="181" alt="Screenshot 2026-08-17 at 2 38 09 PM" src="https://github.com/user-attachments/assets/f778564b-bf72-445c-8c4f-5b2f52dc65d2" />

3. Dump File Discovery & Metadata Inspection

> a. Oracle Data Pump's `SQLFILE` parameter and stream filtering were used to extract prerequisite DDL:
```
impdp system/oracle DIRECTORY=MIGRATION_DIR DUMPFILE=FULL3.DMP SQLFILE=extract_metadata.sql
```
<img width="1440" height="662" alt="Screenshot 2026-08-17 at 2 40 42 PM" src="https://github.com/user-attachments/assets/6f0c0b72-ecd1-409b-9e95-41690ce4f2e4" />

> b. Programmatically identify all target tablespaces
```
awk -F'"' '/TABLESPACE "/ {print $2}' extract_metadata.sql | sort -u
```
<img width="1440" height="185" alt="Screenshot 2026-08-17 at 2 42 10 PM" src="https://github.com/user-attachments/assets/a6dcb6e3-9bb6-42de-a07d-a2383c0f2b0c" />

> Discovered Prerequisites:
> Tablespaces: `COAINTGRDATA`, `COARFRNDATA`, `COATRXNDATA`, `COAINTGRINDX`, `COARFRNINDX`, `COATRXNINDX`.
> Roles: `COA`, `COAEXTSYS`, `TSRTEST`.

4. Storage & Security Layer Provisioning

> Executed inside mig_traindb:
```
-- ASM Data Tablespaces
CREATE TABLESPACE COAINTGRDATA DATAFILE '+DATA' SIZE 100M AUTOEXTEND ON NEXT 50M MAXSIZE 10G;
CREATE TABLESPACE COARFRNDATA DATAFILE '+DATA' SIZE 100M AUTOEXTEND ON NEXT 50M MAXSIZE 10G;
CREATE TABLESPACE COATRXNDATA DATAFILE '+DATA' SIZE 100M AUTOEXTEND ON NEXT 50M MAXSIZE 10G;

-- ASM Index Tablespaces
CREATE TABLESPACE COAINTGRINDX DATAFILE '+DATA' SIZE 100M AUTOEXTEND ON NEXT 50M MAXSIZE 10G;
CREATE TABLESPACE COARFRNINDX DATAFILE '+DATA' SIZE 100M AUTOEXTEND ON NEXT 50M MAXSIZE 10G;
CREATE TABLESPACE COATRXNINDX DATAFILE '+DATA' SIZE 100M AUTOEXTEND ON NEXT 50M MAXSIZE 10G;

-- Application Roles
CREATE ROLE COA;
CREATE ROLE COAEXTSYS;
CREATE ROLE TSRTEST;
```
<img width="1440" height="866" alt="Screenshot 2026-08-17 at 2 47 13 PM" src="https://github.com/user-attachments/assets/65448fcf-856a-4d5d-9271-e87ae521978d" />
<img width="1440" height="315" alt="Screenshot 2026-08-17 at 2 47 35 PM" src="https://github.com/user-attachments/assets/ebe664cf-f65a-4a56-b47a-854f4dac4258" />

5. Execution & Data Pump Import
```
impdp system/oracle DIRECTORY=MIGRATION_DIR DUMPFILE=FULL3.DMP LOGFILE=mig_traindb_imp.log
```
<img width="1440" height="859" alt="Screenshot 2026-08-17 at 2 49 00 PM" src="https://github.com/user-attachments/assets/0faffcd7-c727-4da4-9b7f-56379f87c0af" />
<img width="1440" height="383" alt="Screenshot 2026-08-17 at 2 50 33 PM" src="https://github.com/user-attachments/assets/8527ea64-8ed7-41b9-ac81-ad15fbf0b1f2" />

6. Post-Migration Verification & Health Audit
```
 @?/rdbms/admin/utlrp.sql
```
> -- Result: ERRORS DURING RECOMPILATION = 0
<img width="1440" height="542" alt="Screenshot 2026-08-17 at 2 52 25 PM" src="https://github.com/user-attachments/assets/4ba9190f-f69b-4eae-bb09-01281ed4bcce" />

**Schema Object Validation**
<img width="1440" height="515" alt="Screenshot 2026-08-17 at 2 53 39 PM" src="https://github.com/user-attachments/assets/e2a89ef0-7c80-4d6a-9062-1959ec2fb1bb" />

**Record Volume Verification**
<img width="1440" height="361" alt="Screenshot 2026-08-17 at 2 54 22 PM" src="https://github.com/user-attachments/assets/61dac8c8-ec14-43d3-8418-8f99a3ae7a89" />

**ASM Storage Consumption**
<img width="1440" height="361" alt="Screenshot 2026-08-17 at 2 55 04 PM" src="https://github.com/user-attachments/assets/ae68ea35-a433-46e9-84ab-760c0551d079" />


***
## Schema Object & Privilege Replication

### 1. **What was the Assignment?**

In our database, we had an existing main schema named `ISM_ADMIN` with several business tables. Multiple users (FIN_APPUSER, HR_REPORTUSER, AUDIT_OPSUSER) had specific object privileges (SELECT, INSERT, UPDATE, DELETE) on those tables.

**The Goal:**

1. Create a new duplicate schema named `SHA_ADMIN` with the exact same table structures.

2. Ensure that all the existing users get the exact same permissions on the new SHA_ADMIN tables that they previously had on ISM_ADMIN.

3. In enterprise environments with dozens of tables and hundreds of users, granting permissions manually is impossible. The requirement was to do this dynamically using SQL script generation.

### a: ISM_ADMIN schema objects with users and their privilege.

<img width="1440" height="630" alt="Screenshot 2026-08-18 at 11 02 18 PM" src="https://github.com/user-attachments/assets/dd7ae3ad-4e0b-4dba-844d-b30ce5a61594" />

### b: Created SHA_ADMIN schema and Cloned Table

<img width="1440" height="220" alt="Screenshot 2026-08-18 at 11 06 03 PM" src="https://github.com/user-attachments/assets/64d3cb7e-a7c0-4b18-baea-a1126838318f" />
<img width="773" height="730" alt="Screenshot 2026-08-18 at 11 08 33 PM" src="https://github.com/user-attachments/assets/beeb785c-d513-48b1-9fca-a2e61a790ceb" />

### c: Dynamic Script Generation & Execution

<img width="1440" height="900" alt="Screenshot 2026-08-18 at 11 11 56 PM" src="https://github.com/user-attachments/assets/4602bf9f-40e9-4ba4-9672-b91b8f203d4d" />

### d: Verification & Comparison

<img width="1440" height="900" alt="Screenshot 2026-08-18 at 11 15 08 PM" src="https://github.com/user-attachments/assets/51e3b9a2-c5c6-4ab6-9e8a-e1a38df7d74f" />
<img width="1440" height="900" alt="Screenshot 2026-08-18 at 11 15 25 PM" src="https://github.com/user-attachments/assets/b11930f8-f9c8-461a-9b04-f16921bdbe32" />


***
## Truncating a table with Foreign Key | Create Public Synonyms for 10 tables | Connect sqlplus without `. oraenv`

### Truncating a Parent Table with Foreign Key Dependencies

* Step 1: Attempting to direct truncate and observe the error

<img width="1440" height="261" alt="Screenshot 2026-08-21 at 12 58 59 AM" src="https://github.com/user-attachments/assets/ac09a402-428f-4861-a05d-7e105a49e54d" />

> Why it failed: Oracle does not allow deleting all rows from a parent table while another table is actively watching/referencing its Primary Key.

* Step 2: Find the Primary Key Name on DEPT

<img width="1440" height="111" alt="Screenshot 2026-08-21 at 1 03 16 AM" src="https://github.com/user-attachments/assets/af3a4b49-d359-4d61-83df-95f60bee36ec" />

* Step 3: Find the Dependent Foreign Key

<img width="1440" height="111" alt="Screenshot 2026-08-21 at 1 05 20 AM" src="https://github.com/user-attachments/assets/fa085ed5-cc56-4b42-b5e5-4d10f4148239" />

> Output:
> Child Table: `EMP`
> Foreign Key Constraint Name: `FK_DEPTNO`
> Key Concept: The Foreign Key rule physically lives on the child table `EMP`, which is why we have to alter EMP to disable it.

* Step 4: Disable the Foreign Key on EMP

<img width="1440" height="72" alt="Screenshot 2026-08-21 at 1 08 25 AM" src="https://github.com/user-attachments/assets/92b3deef-98ed-4e7a-8cba-3319e7431b9c" />

* Step 5: Truncate the Parent Table (DEPT)

<img width="1440" height="208" alt="Screenshot 2026-08-21 at 1 09 14 AM" src="https://github.com/user-attachments/assets/b52c0b4b-bb24-4615-8652-6628dd47423e" />

### Create Public Synonyms for 10 tables at once

* Step 1: connected as sysdba and generated a script using `spool`

<img width="1440" height="435" alt="Screenshot 2026-08-21 at 2 13 27 AM" src="https://github.com/user-attachments/assets/3f773089-7084-4f43-9af3-deb81ea3cbec" />

* Step 2: Executed the file

<img width="1440" height="628" alt="Screenshot 2026-08-21 at 2 14 57 AM" src="https://github.com/user-attachments/assets/55580782-fdd5-4512-b017-496ccbedfb17" />

* Step 3: Verified

<img width="1440" height="713" alt="Screenshot 2026-08-21 at 2 19 37 AM" src="https://github.com/user-attachments/assets/6c7a3c40-1b87-4496-a411-929f079daade" />

### Without setting environment how to connect to sqlplus 

* Step 1: Find Current Environment Values First and notes down their values 

<img width="1440" height="148" alt="Screenshot 2026-08-21 at 2 31 39 AM" src="https://github.com/user-attachments/assets/fb1b1274-76fd-406d-8523-e209bc9ae7e2" />

* Step 2: Edit the `~/.bash_profile` File

<img width="1440" height="639" alt="Screenshot 2026-08-21 at 2 32 52 AM" src="https://github.com/user-attachments/assets/bc98780d-1227-4faf-85a5-691cd3227e64" />

* Step 3: Add the Oracle Environment Variables at the Bottom and alias sqlplus

<img width="1440" height="639" alt="Screenshot 2026-08-21 at 2 34 13 AM" src="https://github.com/user-attachments/assets/9fb1300b-259c-4cd1-b050-9678d3f7b806" />

* Step 4: Reload the Profile and Reconnect and Test It Without `. oraenv`

<img width="1440" height="383" alt="Screenshot 2026-08-21 at 2 35 29 AM" src="https://github.com/user-attachments/assets/de02b85a-52f5-43fc-b9c5-71f057183414" />

***
