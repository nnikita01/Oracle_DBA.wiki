**Environment Details**

* Hypervisor: UTM (ARM64 – Apple Silicon)
* OS: Oracle Linux 8.9 (UEK Kernel)
* Architecture: aarch64
* Deployment Type: Oracle Restart (Standalone Server)
* Storage: ASM (External Redundancy)
* Disk Layout:
  * /dev/vda → OS
  * /dev/vdb → ASM disks

### 1. VM Creation & OS Verification
**Initial Disk Allocation**

* Initially assigned: 20 GB
* Later increased to: 30 GB
* Reason: Database installation required more usable ASM storage space.

OS Verification
```
cat /etc/os-release
uname -r
lscpu
free -h
```
### 2. Pre-Requisites Installation
```
dnf update -y
dnf install -y oracle-database-preinstall-19c
```
This:
* Creates required groups
* Sets kernel parameters
* Configures limits

### 3. Installing ASM Library (ASMLib)
Since this is OL 8.9 (lab), ASMLib was used.
```
dnf install -y oracleasm-support
```
Downloaded manually via: _https://www.oracle.com/linux/downloads/linux-asmlib-v8-downloads.html#_
```
dnf localinstall oracleasmlib-3.1.1-1.el8.aarch64.rpm
```
Verify:
```
rpm -qa | grep oracleasm
```
### 4. User & Group Configuration
```
groupadd -g 54327 asmdba
groupadd -g 54328 asmoper
groupadd -g 54329 asmadmin
```
Add users:
```
usermod -a -G asmdba oracle
usermod -u 54331 -g oinstall -G dba, asmdba, asmoper, asmadmin, racdba grid
```
Set password:
```
passwd oracle
passwd grid
```
### 5. Directory Structure
```
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1
mkdir -p /u01/app/grid/product/19.0.0/grid_home

chown -R oracle:oinstall /u01
chown -R grid:oinstall /u01/app/grid
chmod -R 775 /u01
```
### 6. ASM Disk Configuration
Check added disks:
```
lsblk
```
**Partitioning Disk**
```
fdisk /dev/vdb
```
Created:
* /dev/vdb1 → DATA
* /dev/vdb2 → FRA

**Configure ASMLib**
```
oracleasm configure -i
```
Options selected:
* Default user: grid
* Default group: oinstall
* Start on boot: y
* Scan on boot: y

Oracle asked to Start service:
```
systemctl restart oracleasm
oracleasm status
```
Create ASM Disks:
```
oracleasm createdisk DATA /dev/vdb1
oracleasm createdisk FRA  /dev/vdb2
```
Verify:
```
oracleasm listdisks
```
Output:
```
DATA
FRA
```
### 7. Grid Infrastructure Installation
**Unzipped as grid user don't switch instead login as grid (Important — avoids GUI issues).**

```
./gridSetup.sh
```
Selected:
  * Configure Grid Infrastructure for a Standalone Server (Oracle Restart)
  * External redundancy
  * Disk discovery path: ORCL:*

**Important:**

If discovery path is changed to:
```
/dev/oracleasm/disks/*
```
**Disks did NOT appear in this ARM environment.**

**Correct path used:**
```
ORCL:*
```
### 8. ERRORS faced during installation

**Error 1 — MEMORY_TARGET Not Supported**
```
ORA-00845: MEMORY_TARGET not supported on this system
```
**Root Cause**

Linux requires /dev/shm size ≥ MEMORY_TARGET.

By default, /dev/shm was too small.

**Fix**
```
sudo mount -o remount,size=4G /dev/shm
df -h /dev/shm
```
Why this works:
  * MEMORY_TARGET uses shared memory
  * /dev/shm must be large enough
  * Remounting increases available shared memory

**ERROR 2 — ASM Disk Not Visible in v$asm_disk**

Problem:
```
select path from v$asm_disk;
-- no rows selected
```
**Root Cause:**

asm_diskstring was not set.

**Fix:**
```
ALTER SYSTEM SET asm_diskstring='ORCL:*' SCOPE=MEMORY;
```
After that(or via gui)
```
CREATE DISKGROUP DATA EXTERNAL REDUNDANCY DISK 'ORCL:DATA';
CREATE DISKGROUP FRA  EXTERNAL REDUNDANCY DISK 'ORCL:FRA';
```
**ERROR 3 — SPFILE Not Found**
```
ORA-32001: write to SPFILE requested but no SPFILE is in use
```
**Meaning:**
ASM was running with PFILE only.

**Solution:**
Created SPFILE properly after ASM diskgroup mount.

Later verified:
```
SHOW PARAMETER spfile;
```
Output example:
```
+DATA/ASM/PARAMETERFILE/spfile.x.x
```
**ERROR 4 — CSS Not Running**

Command:
```
crsctl check css
```
Output showed failure.

Fix:
```
crsctl start resource ora.cssd -init
crsctl check css
```
Then:

`CSS is online`

### 9. Verifying ASM
```
ps -ef | grep pmon
```
Output:
```
asm_pmon_+ASM
```
Inside ASM:
```
SELECT name, state FROM v$asm_diskgroup;
```
### 10. Database Software Installation
**Unzipped oracle software in ORACLE_HOME location and not switched instead logged in as oracle for gui to work**

Logged in as oracle user:
```
./runInstaller
```
Created database:
> PROD → Non-CDB

### 11. CDB/PDB Database Creation (DBCA)
Selected:

* Create a Container Database : lab01
* Number of PDBs: 1
* PDB Name: lab01pdb

Verification:
```
select name, open_mode, cdb from v$database;
```
Output:
```
LAB01  READ WRITE  YES
```
Check PDBs:
```
select name, open_mode from v$pdbs;
```
Output:
```
PDB$SEED  READ ONLY
LAB01PDB  READ WRITE
```
### 12. Shutdown Sequence
**Shutdown Order**

1. Shutdown databases first:
```
shutdown immediate;
```
2. Then stop ASM (as grid):
```
crsctl stop has
```
## Multitenant Database Creation in ASM

* Launched dbca
```
dbca
```
* STEP 1- Create a Database

<img width="1440" height="858" alt="Screenshot 2026-02-12 at 9 47 23 AM" src="https://github.com/user-attachments/assets/570ff249-76fb-434a-a300-00a918a750e8" />

* STEP 2- Advanced configuration

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 48 06 AM" src="https://github.com/user-attachments/assets/42ad91e7-b638-4015-9544-dbf925a52148" />

* STEP 3- Template_name : General Purpose or Transaction Processing

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 48 19 AM" src="https://github.com/user-attachments/assets/bf523a01-0448-4143-9061-f2a41c73ed67" />

* STEP 4- Create as container database

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 49 37 AM" src="https://github.com/user-attachments/assets/a2aa0d30-c98d-4c48-84df-88ab1d084735" />

* STEP 5- Datafiles location(browse) and enable OMF 

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 50 20 AM" src="https://github.com/user-attachments/assets/c8eaaa28-5d0a-465d-9127-b2efef3de8f1" />

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 50 47 AM" src="https://github.com/user-attachments/assets/4d2167d5-722b-413f-ab24-238b0dd392ae" />

* STEP 6- specify fast_recovery_area(browse) and enable archiving

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 51 20 AM" src="https://github.com/user-attachments/assets/548ec5b3-5333-4d63-b808-df1017fd53fb" />

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 51 29 AM" src="https://github.com/user-attachments/assets/e2459471-e3f6-4b86-85c5-bec5a174804c" />

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 51 58 AM" src="https://github.com/user-attachments/assets/a1bc7ae5-4ecd-4cc1-8ee8-1eba82364fe1" />

* STEP 7- Listener selection

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 54 58 AM" src="https://github.com/user-attachments/assets/356b61b7-0074-4f90-9d14-d90d04420235" />

* STEP 8- Data Vault config option : Skip

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 55 12 AM" src="https://github.com/user-attachments/assets/fc81ec75-617b-4b55-a09a-0585421be899" />

* STEP 9- Configuration options

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 55 48 AM" src="https://github.com/user-attachments/assets/cb8ac766-8ad9-42b4-86d7-f519d1677299" />

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 55 55 AM" src="https://github.com/user-attachments/assets/3d3d7fbf-4f6b-4d19-9cff-dcd203a630cb" />

* STEP 10- Management options : Skip

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 56 17 AM" src="https://github.com/user-attachments/assets/0b01ea91-b97c-4b8d-83da-763d3916f922" />

* STEP 11- User Credentials

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 56 42 AM" src="https://github.com/user-attachments/assets/87e8694d-0ec2-4ae9-87cf-d7562e640d9c" />

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 56 50 AM" src="https://github.com/user-attachments/assets/cb79dcd9-94a1-4523-b2f2-861db9d6a389" />

* STEP 12- Create a database and click Next 

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 57 12 AM" src="https://github.com/user-attachments/assets/8cc5a0c3-1496-4d46-b82f-f1e4baeca155" />

* STEP 13- Summary

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 57 57 AM" src="https://github.com/user-attachments/assets/0112a3c3-c339-4cec-a6b0-03e6a33ec3ea" />

* STEP 14- Progress page

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 9 58 58 AM" src="https://github.com/user-attachments/assets/9a9e10d2-b7d5-4988-97db-df63628e4b3f" />

* STEP 15- Finish then click on close 

<img width="1440" height="870" alt="Screenshot 2026-02-12 at 10 06 08 AM" src="https://github.com/user-attachments/assets/a07081d6-fc95-4a73-994b-e13d3f297d36" />

<img width="1437" height="637" alt="Screenshot 2026-02-12 at 10 08 55 AM" src="https://github.com/user-attachments/assets/da0929d2-e8e7-4040-a4b7-31160a945b3c" />
