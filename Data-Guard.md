## D2. Network Configuration (UTM – Single Adapter Setup)
**Environment Overview**
* Platform: macOS (Apple Silicon – M1)
* Virtualization Tool: UTM (QEMU backend)
* OS inside VM: Oracle Linux 8.9 (ARM64)
* Oracle Version: Oracle Database 19c (ARM64)
* Databases:
  * Primary VM → ORCL (database exists)
  * Standby VM → No database yet (software only)

In class, VirtualBox was used, where:
* Adapter 1 = Bridged (Dynamic IP)
* Adapter 2 = Internal Network (Static IP)
But UTM does not support multiple network adapters like VirtualBox.

**Solution in UTM**

We use **one network adapter only**, and:
* Assign **static IPs** on the same subnet
* Ensure Primary and Standby can communicate directly

**Network Design Used (UTM)**
1. **Primary VM Role**
  * Hostname= primary
  * IP Address= 192.168.64.10
  * Purpose= Primary DB

2. **Standby VM Role**
  * Hostname= standby
  * IP Address= 192.168.64.11
  * Purpose= Standby DB

> * Subnet: 192.168.64.0/24
> * Gateway: 192.168.64.1
> * DNS: 8.8.8.8

> Both VMs are **on the same subnet**, which is mandatory for Data Guard communication.

### Step 1: Check Current Network Interface
Run on **both VMs**:
```
ifconfig
ip addr
nmcli con show
```
> Observed interface:
>   * Network device: enp0s1
>   * Initially assigned a dynamic IP

### Step 2: Configure Static IP (Primary VM)
Run as **oracle (or root)**:
```
nmcli con mod enp0s1 ipv4.addresses 192.168.64.10/24
nmcli con mod enp0s1 ipv4.gateway 192.168.64.1
nmcli con mod enp0s1 ipv4.dns 8.8.8.8
nmcli con mod enp0s1 ipv4.method manual
nmcli con down enp0s1
nmcli con up enp0s1
```
Verify:
```
ip addr show enp0s1
```
> ✅IP is now permanently set to 192.168.64.10.

### Step 3: Configure Static IP (Standby VM)
Run on **standby VM**:
```
nmcli con mod enp0s1 ipv4.addresses 192.168.64.11/24
nmcli con mod enp0s1 ipv4.gateway 192.168.64.1
nmcli con mod enp0s1 ipv4.dns 8.8.8.8
nmcli con mod enp0s1 ipv4.method manual
nmcli con down enp0s1
nmcli con up enp0s1
```
Verify:
```
ip addr show enp0s1
```
> ✅IP is now 192.168.64.11.

### Step 4: Verify Network Connectivity
* **From Primary → Standby**
```
ping 192.168.64.11
```
* **From Standby → Primary**
```
ping 192.168.64.10
```
> ✅ Ping successful both ways.

> This confirms **network-level communication**, which is required before Data Guard setup.

### Step 5: Listener Configuration (Primary)
Listener is bound to **Primary IP**.

* Create a Listener and start it.

Check listener status:
```
lsnrctl status listener_name
```
Listener details:
  * Host: 192.168.64.10
  * Port: 1521
  * Service: orcl

Listener is running and reachable.
### Step 6: Listener Configuration (Standby) 
Listener details:
  * Host: 192.168.64.11
  * Port: 1521
  * Service: orcl

Listener is running and reachable.

### Step 7: TNS Configuration (Primary)
Edit by tool(netmgr) or manually:
```
vi $ORACLE_HOME/network/admin/tnsnames.ora
```
Add:
```
ORCL_PRIMARY =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.64.10)(PORT = 1521))
    (CONNECT_DATA =
      (SERVICE_NAME = orcl)
    )
  )

ORCL_STANDBY =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.64.11)(PORT = 1521))
    (CONNECT_DATA =
      (SERVICE_NAME = orcl)
    )
  )
```
Test:
```
tnsping orcl_standby
```
> ✅ Successful.

### Step 8: TNS Configuration (Standby)
Edit on standby VM(manually):
```
vi $ORACLE_HOME/network/admin/tnsnames.ora
```
Add:
```

ORCL_STANDBY =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.64.11)(PORT = 1521))
    (CONNECT_DATA =
      (SERVICE_NAME = orcl)
    )
  )

ORCL_PRIMARY =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.64.10)(PORT = 1521))
    (CONNECT_DATA =
      (SERVICE_NAME = orcl)
    )
  )
```
Test:
```
tnsping orcl_primary
```
> ✅ Successful.

### Step 9: About /etc/oratab on Standby
* Standby VM does not have a database yet
* Hence /etc/oratab is empty
* We will add:
```
orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N
```

## D3. Physical Standby | Parameter set for Dataguard | Maximum Performance
### 1. Environment Overview

**Virtual Machines**

  * Primary Role → orcl_primary → 192.168.64.10
  * Standby Role → orcl_standby → 192.168.64.11

### 2. Listener Configuration (Both VMs)

**Primary – listener.ora**
```
LISTENER =
 (DESCRIPTION =
  (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.64.10)(PORT = 1521))
 )

SID_LIST_LISTENER =
 (SID_LIST =
  (SID_DESC =
   (GLOBAL_DBNAME = orcl)
   (ORACLE_HOME = /u01/app/oracle/product/19.0.0/dbhome_1)
   (SID_NAME = orcl)
  )
 )
```
**Standby – listener.ora**
```
LISTENER =
 (DESCRIPTION =
  (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.64.11)(PORT = 1521))
 )

SID_LIST_LISTENER =
 (SID_LIST =
  (SID_DESC =
   (GLOBAL_DBNAME = orcls)
   (ORACLE_HOME = /u01/app/oracle/product/19.0.0/dbhome_1)
   (SID_NAME = orcls)
  )
 )
```
**Listener Commands**
```
lsnrctl reload listener
lsnrctl stop listener
lsnrctl start listener
```
### 3. TNS Configuration (Both VMs)

**tnsnames.ora**
```
ORCL_PRIMARY =
 (DESCRIPTION =
  (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.64.10)(PORT = 1521))
  (CONNECT_DATA = (SERVICE_NAME = orcl))
 )

ORCL_STANDBY =
 (DESCRIPTION =
  (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.64.11)(PORT = 1521))
  (CONNECT_DATA = (SERVICE_NAME = orcls))
 )
```
**Validation**
```
tnsping orcl_primary
tnsping orcl_standby
```
### 4. Primary Database Preparation

**Start DB**
```
sqlplus / as sysdba
startup;
```
**Enable Archive Log**
```
archive log list;
```
**FRA Configuration** (if rman backup giving space error)
```
show parameter reco;
alter system set db_recovery_file_dest_size=10G;
```
**RMAN Backup (MANDATORY)**
```
rman target /
backup database plus archivelog;
```

### 5. Standby OS Preparation
```
mkdir -p /u01/app/oracle/admin/orcl/adump
mkdir -p /u01/app/oracle/oradata/ORCL
mkdir -p /u01/app/oracle/fast_recovery_area/ORCLS
```
### 6. Password File Handling
**On Primary**
```
cd $ORACLE_HOME/dbs
rm orapworcl 
orapwd file=orapworcl password=oracle entries=5
```
```
(sql)
sqlplus / as sysdba
alter user sys identified by oracle;
```
**Copy to Standby**
```
scp orapworcl oracle@192.168.64.11:/u01/app/oracle/product/19.0.0/dbhome_1/dbs/
```
### 7. Standby Initialization File

**vi initorcls.ora**
```
*.db_name='orcl'
```
**vi /etc/oratab**
```
orcls:/u01/app/oracle/product/19.0.0/dbhome_1:N
```
**Set ORACLE_SID**
```
. oraenv
ORACLE_SID=orcls
```
**Start Standby**
```
sqlplus / as sysdba
startup nomount;
```

### 8. RMAN Active Duplicate (RUN FROM STANDBY VM)

**RMAN Connection**
```
rman target sys/oracle@orcl_primary auxiliary sys/oracle@orcl_standby
```
**RMAN Duplicate Script**
```
run {
DUPLICATE TARGET DATABASE FOR STANDBY FROM ACTIVE DATABASE
SPFILE
PARAMETER_VALUE_CONVERT='orcl','orcls'
SET DB_NAME='orcl'
SET DB_UNIQUE_NAME='orcls'
SET STANDBY_FILE_MANAGEMENT='AUTO'
SET audit_file_dest='/u01/app/oracle/admin/orcl/adump'
SET db_recovery_file_dest='/u01/app/oracle/fast_recovery_area'
SET fal_server='orcl'
SET control_files=
'/u01/app/oracle/oradata/ORCL/control01.ctl',
'/u01/app/oracle/fast_recovery_area/ORCLS/control02.ctl'
NOFILENAMECHECK;
}
```
### 9. Verify Standby Database
```
select name, open_mode, database_role, protection_mode from v$database;
```
  * Expected:
`
ORCL | MOUNTED | PHYSICAL STANDBY | MAXIMUM PERFORMANCE
`
### 10. Start Managed Recovery
```
recover managed standby database disconnect from session;

recover managed  standby database cancel;
```
**Open Read Only**
```
alter database open;
```
```
recover managed standby database disconnect from session;
```
**Final state:**
```
READ ONLY WITH APPLY
```

### 11. Data Guard Parameters (Primary)
> These are set AFTER RMAN duplicate succeeds
```
alter system set LOG_ARCHIVE_CONFIG='DG_CONFIG=(orcl,orcls)';
alter system set LOG_ARCHIVE_DEST_2=
 'SERVICE=orcls ASYNC NOAFFIRM VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=orcls';
alter system set log_archive_dest_state_2=ENABLE;
alter system set LOG_ARCHIVE_MAX_PROCESSES=30;
alter system set REMOTE_LOGIN_PASSWORDFILE=EXCLUSIVE scope=spfile;
alter system set FAL_CLIENT=orcl;
alter system set FAL_SERVER=orcls;
```
### 12. Validation Queries
```
select max(sequence#) from v$archived_log;
select * from v$archive_gap;
select message from v$dataguard_status;
```
## D5. Maximum Availability | Maximum Protection
### Maximum Availability

1. Primary vm
```
sql> ALTER SYSTEM SET LOG_ARCHIVE_DEST_2='SERVICE=orcls AFFIRM SYNC VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=orcls';
sql> shut immediate;
sql> STARTUP MOUNT;
sql> ALTER DATABASE SET STANDBY DATABASE TO MAXIMIZE AVAILABILITY;
sql> ALTER DATABASE OPEN;
sql> SELECT protection_mode FROM v$database;
sql> select thread#,max(sequence#) from v$archived_log group by thread#;
```
2. Standby vm
```
sql> ALTER SYSTEM SET LOG_ARCHIVE_DEST_2=' ';
sql> shut immediate;
sql> STARTUP MOUNT;
sql> ALTER DATABASE SET STANDBY DATABASE TO MAXIMIZE AVAILABILITY;
sql> ALTER DATABASE OPEN;
sql> SELECT protection_mode FROM v$database;
sql> recover managed  standby database disconnect from session;
sql> select thread#,max(sequence#) from v$archived_log group by thread#;
```
### Maximum Protection
1. Primary vm
```
sql> ALTER SYSTEM SET LOG_ARCHIVE_DEST_2='SERVICE=orcls AFFIRM SYNC VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=orcls';
sql> shut immediate;
sql> startup mount;
sql> ALTER DATABASE SET STANDBY DATABASE TO MAXIMIZE PROTECTION;
sql> ALTER DATABASE OPEN;
sql> select name, open_mode, database_role, protection_mode from v$database;
sql> select thread#,max(sequence#) from v$archived_log group by thread#;
```
2. Standby vm
```
sql> ALTER SYSTEM SET LOG_ARCHIVE_DEST_2=' ';
sql> shut immediate;
sql> startup mount;
sql> ALTER DATABASE SET STANDBY DATABASE TO MAXIMIZE PROTECTION;
sql> ALTER DATABASE OPEN;
sql> select name, open_mode, database_role, protection_mode from v$database;
sql> recover managed  standby database disconnect from session;
sql> select thread#,max(sequence#) from v$archived_log group by thread#;
```
## D6. DGMGRL | Intro of Switchover & Failover
**IMPORTANT CONTEXT** 

During initial setup, **persistent TNS resolution errors (ORA-12154)** caused confusion while using aliases:

- `orcl_primary`
- `orcl_standby`

To eliminate ambiguity and simplify Data Guard + Broker behavior, I **standardized aliases on BOTH VMs**:

- **Primary DB alias** → **orcl**
- **Standby DB alias** → **orcls**

This change was done in **tnsnames.ora** **on BOTH VMs** *before proceeding further*.

> ⚠️ RMAN duplicate was already completed earlier; changing aliases did NOT break RMAN.
> 
1. **Primary Role**

Host: 192.168.64.10

DB_NAME: orcl 

DB_UNIQUE_NAME: orcl 

ORACLE_SID: orcl

2. **Standby Role**

Host: 192.168.64.11

DB_NAME: orcl 

DB_UNIQUE_NAME: orcls

ORACLE_SID: orcls

**TNS Configuration**

  * Primary & Standby – tnsnames.ora
```
orcl =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.64.10)(PORT = 1521))
    (CONNECT_DATA = (SERVICE_NAME = orcl))
  )

orcls =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.64.11)(PORT = 1521))
    (CONNECT_DATA = (SERVICE_NAME = orcls))
  )
```
  * Verification
```
tnsping orcl
tnsping orcls
```
### Startup
**On BOTH VMs**
```
. oraenv
lsnrctl start listener
tnsping orcl
tnsping orcls
```
**Database Startup**
  * Bring the protection_mode to Maximum Performance before opening the database in both vms 
```
startup mount;
alter ALTER SYSTEM SET LOG_ARCHIVE_DEST_2='SERVICE=orcls NOAFFIRM ASYNC VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=orcls';
alter database set standby database to maximize performance;
alter database open;
select max(sequence#) from v$archived_log;
select open_mode, database_role, protection_mode from v$database;
```
  * Current status
> * Primary in Read, Write. Protection mode is Maximum Performance.
> * Standby in Read only mode. Protection mode is Maximum Performance. 

### Set Parameters
**In Primary and In Standby**
```
alter system set LOG_ARCHIVE_DEST_2='';
show parameter DG_BROKER_START;
alter system set dg_broker_start=true;
show parameter DG_BROKER_START;
```
**In primary**

  * Go to OS level
```
$ vi /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora

(Change the Global DB Name from orcl to **orcl_DGMGRL**)
$ lsnrctl reload listener
$ lsnrctl service listener
```
  * In sql prompt
```
SQL> alter system set local_listener='(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.64.10)(PORT=1521))' SCOPE=BOTH;
```
**In standby**

  * Go to OS level
```
$ vi /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora

(Change the Global DB Name from orcls to **orcls_DGMGRL**)
$ lsnrctl reload listener
$ lsnrctl service listener
```
  * In sql prompt
```
SQL> alter system set local_listener='(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.64.11)(PORT=1521))' SCOPE=BOTH;
```
### DGMGRL Configuration
**From PRIMARY**
```
$ dgmgrl sys/oracle@orcl
_dgmgrl>_ create configuration orcl as primary database is orcl connect identifier is orcl;
_dgmgrl>_ add database orcls as connect identifier is orcls maintained as physical;
```
```
_dgmgrl>_ show configuration;
_dgmgrl>_ enable configuration;
_dgmgrl>_ show configuration;
```
> Configuration Status: SUCCESS

**From Standby**
```
$ dgmgrl sys/oracle@orcls
```
  * Verification
```
_dgmgrl>_ show configuration;
_dgmgrl>_ enable configuration;
_dgmgrl>_ show configuration;
```
  * Database Status (in both vms)
```
_dgmgrl>_ show database orcl;
_dgmgrl>_ show database orcls;
```
### Final Checks (in both vms)
```
sql> select max(sequence#) from v$managed_standby;
```
### Switchover & Failover
1. **Switchover**

A switchover is a planned and controlled role exchange between a Primary database and a Physical Standby database.

**When do we perform a Switchover?**
* Planned maintenance (OS / DB patching)
* Hardware upgrades
* Power or network work
* Disaster Recovery (DR) drills and testing

**Real Concept (Important):**
* Primary database is UP and healthy
* Standby database is fully synchronized
* No data loss occurs
* Roles are exchanged smoothly

**After switchover:**
* Primary ➜ becomes Standby
* Standby ➜ becomes Primary
* Applications are redirected to the new Primary

**Why we test Standby regularly, If the standby has:**
* Internet issues
* Power issues
* Redo apply stopped
* Disk problems

Then switchover will fail.
That’s why we always keep standby in APPLY-ON state.

  * Command (Manual Switchover using Data Guard Broker):
```
switchover to standby;
switchover to orcls;
```
2. **Failover**

A failover happens during an unexpected disaster when the Primary database is completely down.

**Examples:**
* Cyclone / earthquake
* Fire in data center
* Disk corruption
* Primary VM destroyed

**Real Concept (Important):**
* Primary database is not reachable
* No graceful role change is possible
* Standby is forcefully promoted to Primary
* Some data loss may occur

Failover is not planned and usually happens under pressure.

  * Command (Manual Failover using Data Guard Broker):
```
failover to standby;
failover to orcls;
```
> After failover:
> * Old Primary cannot be reused
> * It must be rebuilt as a new standby

## D7. Fast-Start Failover (FSFO)
* Prerequisites (Both DBs)
```
ALTER DATABASE FLASHBACK ON;
```
> (Standby required recover managed standby database cancel; before this)

* FSFO Properties
```
EDIT CONFIGURATION SET PROPERTY FastStartFailoverThreshold = 30;
EDIT CONFIGURATION SET PROPERTY ObserverReconnect = 60;
EDIT CONFIGURATION SET PROPERTY FastStartFailoverAutoReinstate = TRUE;
```
* ENABLE FSFO
```
ENABLE FAST_START FAILOVER;
```
* Check FSFO
```
SHOW FAST_START FAILOVER;
```
* Observer
```
START OBSERVER;
```
* Verify FSFO Status
```
SHOW CONFIGURATION;
SHOW DATABASE primdb;
SHOW DATABASE stbydb;
```
* FSFO Test – Real Failover

**Action**

Primary DB was shut down.

**Result**

  * Standby (orcls) became NEW PRIMARY

  * Old Primary (orcl) restarted in MOUNT mode

  * Split-brain was prevented

* Auto-Reinstate

After failover, old Primary showed:

`ORA-16661: the standby database needs to be reinstated`

* Fix it
```
REINSTATE DATABASE orcl;
```
> After reinstate:
> * Old Primary → Physical Standby
> * Redo Apply resumed

* Observer Duplicate Error Debug

`ORA-16814: duplicate name specified for observer`

**Cause**

Observer was already running from old terminal.

Fix it:
```
STOP OBSERVER;
START OBSERVER;
```
* Final Verified State
```
SHOW CONFIGURATION;
```
**Roles**

* orcls → PRIMARY (READ WRITE)
* orcl → PHYSICAL STANDBY (READ ONLY WITH APPLY)

**FSFO**

* Enabled
* Observer Running
* Auto-reinstate ON