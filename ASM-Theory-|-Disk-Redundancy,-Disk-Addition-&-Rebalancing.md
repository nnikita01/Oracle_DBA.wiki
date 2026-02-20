## ASM Theory

### What is Oracle ASM?

Oracle ASM (Automatic Storage Management) is Oracle’s recommended storage management solution.

Earlier, databases were stored in traditional file systems like:
```
/u01/app/oracle/oradata/PROD
```
We used `df -h` to monitor file system utilization.

If `/u01` became 100% full:
* No more transactions
* No archive logs
* No backups
* Database may hang

We either:
* Increased filesystem size
* Or deleted old/stale files

**That was manual storage management.**

### Why ASM?

ASM replaces traditional filesystem storage for database files.

Instead of storing files like:
```
/u01/app/oracle/oradata
```
We store files in **Disk Groups** like:
```
+DATA
+FRA
```
ASM is:
* Oracle-managed
* Fully supported by Oracle
* Performance optimized
* Shared-storage ready (for RAC)

It automatically:
* Distributes data
* Balances I/O
* Handles mirroring (if configured)
* Rebalances data when disks are added/dropped

**What is an Instance?**

An Instance = Memory (SGA) + Background Processes.

Single Instance DB:
  * 1 instance
  * 1 database
  * 1 control file set
  * 1 redo log set

RAC:
  * Multiple instances
  * Same database
  * Shared storage
  * Same datafiles
  * Same redo log structure (thread based)

In RAC:
  * SID1
  * SID2
  * SID3

**All using same shared storage (ASM).**

### What is ASM Instance?

ASM itself runs as a separate instance.

It has:
  * Its own SID → +ASM
  * Its own SGA
  * Its own background processes
  * Its own SPFILE
  * Its own alert log

Check ASM:
```
ps -ef | grep pmon
```
We’ll see:
```
asm_pmon_+ASM
```
Switch to grid:
```
su - grid
. oraenv
+ASM
sqlplus / as sysasm
```
ASM parameters:
```
show parameter spfile;
```
ASM has its own alert log:
```
/u01/app/grid/diag/asm/+asm/+ASM/trace/alert_+ASM.log
```
**ASM and Database are completely separate instances.**

### What is a Disk?

A disk is a physical or logical storage device.

On OL 8.9 (Mac ARM), disks appear as:
```
vda
vdb
vdc
```
Check disks:
```
lsblk
```
Partition disk:
```
fdisk /dev/vdb
```

### What is a Diskgroup?

A Diskgroup is a logical collection of disks in ASM.

Example:
```
+DATA
+FRA
```
> Diskgroup is like tablespace.
> Disk is like datafile.

Diskgroup stores:
  * Datafiles
  * Control files
  * Redo logs
  * Tempfiles
  * SPFILE
  * Backups 

### ASM Disk Monitoring

From grid user:

```
asmcmd lsdg
```
or, 
```
SELECT name, state, type,
ROUND(total_mb/1024,2) AS size_gb,
ROUND(free_mb/1024,2) AS free_gb,
ROUND((total_mb-free_mb)/total_mb*100,2) AS used_percent
FROM v$asm_diskgroup;
```
> This shows:
> * Size
> * Free space
> * Usage %

> If usage crosses 80–85%:
> * we must plan disk addition
> * Or can do cleanup of unnecessary files (like obsolete backup)

<img width="1440" height="369" alt="Screenshot 2026-02-20 at 10 18 34 PM" src="https://github.com/user-attachments/assets/17f0b708-8582-41eb-a554-9538b5729f23" />

### FRA Monitoring

Check FRA usage:
```
SELECT name,
       space_limit/1024/1024/1024 AS total_gb,
       space_used/1024/1024/1024 AS used_gb,
       space_reclaimable/1024/1024/1024 AS reclaimable_gb
FROM v$recovery_file_dest;
```
If FRA gets full:

* Archiver stops
* Database hangs
* Backups fail

We can clean using:(rman)
```
rman target /
DELETE ARCHIVELOG UNTIL TIME 'SYSDATE-1';
```

### ASM Power Limit

Power limit helps to reduce the time while adding and dropping of disk.
Power limit controls speed of rebalancing.

Higher power:

* Faster disk addition/drop
* More CPU usage

Best practice:
**Power limit ≤ CPU cores**

* No downtime required.

## Disk Redundancy, Disk Addition & Rebalancing

### What is Rebalancing?

Rebalancing is ASM’s internal mechanism to distribute data evenly across disks.

Example:

We have:

* Disk1 → 15GB

It becomes 90% full.

We add Disk2 → 15GB.

**ASM automatically redistributes data:**

* Disk1 → 45%

* Disk2 → 45%

This is called **Rebalancing**.

Unlike tablespace datafiles:
Adding a new datafile does NOT redistribute old data.

> ASM does automatic redistribution.

### Best Practice When Dropping Disk

**Never directly drop a disk if full.**

Correct approach:
1. Add a new disk
2. Let rebalancing complete
3. Drop old disk

> This prevents data loss.

### Types of Redundancy

1. **External Redundancy**

* No mirroring
* Only one copy of data
* High risk of data corruption
* Storage handles redundancy

2. **Normal Redundancy**

* Two copies of data
* Safer than External
* Balanced approach

3. **High Redundancy**

* Three copies of data
* Highest safety
* and the Highest storage cost

4. **Flex Redundancy**

> Available in newer versions.
> ASM internally decides mirroring based on file type priority.

### How Data is Distributed

Suppose:

* Disk1 → 15GB
* Disk2 → 15GB
* Disk3 → 15GB

**ASM stripes and distributes data uniformly.**

If Disk1 fails:

* In Normal redundancy, Disk2 has mirror.
* In High redundancy, two copies exist.

### Disk Addition Process

Check disk:
```
lsblk
```
Create ASM disk:
```
oracleasm createdisk DATA /dev/vdb1
```
Add disk:
```
ALTER DISKGROUP DATA ADD DISK 'ORCL:DATA2';
```
> ASM automatically rebalances.

### Disk Drop

```
ALTER DISKGROUP DATA DROP DISK DATA1;
```
Force drop:
```
ALTER DISKGROUP DATA DROP DISK DATA1 FORCE;
```

### Mount & Dismount

Mount:
```
ALTER DISKGROUP DATA MOUNT;
```
Dismount:
```
ALTER DISKGROUP DATA DISMOUNT;
```
Mount all:
```
ALTER DISKGROUP ALL MOUNT;
```

### Shutdown Best Practice

**For Standalone (Oracle Restart):**

Stop ASM:
```
shutdown immediate;
```
Stop HAS:
```
crsctl stop has
```
To disable auto-start:
```
crsctl disable has
```