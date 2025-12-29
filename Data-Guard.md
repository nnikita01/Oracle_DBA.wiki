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