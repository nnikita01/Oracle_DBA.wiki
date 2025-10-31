## Listener and TNS (Transparent Network Substrate)

In Oracle Database, Connectivity refers to how a client system communicates with the Oracle database server over a network.
This connection is established and managed through two key components:
* Listener – operates on the server side.
* TNS (Transparent Network Substrate) – operates on the client side.

Together, they ensure secure and verified connections between users and the database.

### 1. Listener

**What is a Listener?**

A Listener is a background process that runs on the server. It listens for incoming client connection requests and, upon verification, starts a dedicated server process for each user connection.

Once the connection is handed over, the Listener steps back, and the client communicates directly with the database server process.

**Location of Listener File**

```
$ORACLE_HOME/network/admin/listener.ora
```

**Contents of listener.ora**

The listener.ora file typically contains:

* Server IP Address
* Database SID or Service Name
* Port Number (default: 1521)
* ORACLE_HOME path
* ORACLE_BASE path

**Example:**

```
LISTENER =
  (DESCRIPTION_LIST =
    (DESCRIPTION =
      (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.1.200)(PORT = 1521))
    )
  )
```

**Configuring the Listener**

We can configure the Listener in two ways:

A. Manually
> By directly editing the listener.ora file.

B. Using Tools
> * Net Manager (netmgr)
> * Net Configuration Assistant (netca)

**Steps to Configure Using netmgr**

1. Set the Oracle environment:

```
. oraenv
```
> (Select SID, e.g., prod)

2. Run the command:
```
netmgr
```

3. Inside Net Manager:
* Listener name: LISTENER
* Host/IP: 192.168.1.200
* Database: prod
* Port: 1521
* SID: prod

4. Save the configuration.
The new listener configuration will appear in the listener.ora file.

**Listener Control Commands**

* lsnrctl start <listener_name>  : Start the listener
* lsnrctl stop <listener_name>  : Stop the listener
* lsnrctl status <listener_name>  : Check listener status
* lsnrctl reload <listener_name>  : Reload listener configuration
* lsnrctl services <listener_name>  : View registered services

**If our environment is already set (using oraenv), just type:**
```
lsnrctl
```
> to open the listener control prompt.

**Checking Listener from OS**

We can verify the listener process using:
```
ps -ef | grep tns
```
```
ps -ef | grep inherit
```

### 2. TNS (Transparent Network Substrate)

**What is TNS?**

TNS defines how a client connects to the Oracle database over a network.
It uses a configuration file called tnsnames.ora which stores network aliases and connection details.

**Location of tnsnames.ora**
```
$ORACLE_HOME/network/admin/tnsnames.ora
```

**Example tnsnames.ora Entry**
```
ORCL =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.1.220)(PORT = 1526))
    (CONNECT_DATA =
      (SERVICE_NAME = orcl)
    )
  )
```

**Configuring TNS using netmgr**

1. Set environment:
```
. oraenv
```

2. Run:
```
netmgr
```

3. Add a new service name:
* TNS name: orcl
* Host/IP: 192.168.1.220
* Port: 1526
* Service name: orcl

4. Save configuration.
The entry will be written into the tnsnames.ora file.

**Testing the TNS Connection**

We can verify your TNS setup using:
```
tnsping orcl
```
> If successful, Oracle will display connection status and response time.

### 3. How a Connection is Established

1. Client Request

The client initiates the connection using:
```
sqlplus username/password@orcl
```
> Oracle looks for the alias (orcl) inside the tnsnames.ora file.

2. TNS Resolution

The client-side tnsnames.ora defines how to reach the database server (IP, port, service name).

3. Listener Verification

The Listener receives the request on the specified IP and port.
It validates:
* IP Address
* Port Number
* Database SID/Service Name

4. Server Process Creation

After validation, the Listener spawns a dedicated server process for the user.
A PGA (Program Global Area) is allocated to the session.

5. User Authentication

The server process checks the Data Dictionary to verify username and password.

6. Session Creation

Once authentication succeeds, a new session is created.
The user gets SQL prompt access, and a unique Session ID (SID) is generated.

**At this point, the connection is successfully established and the user can interact with the database.**

***

