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