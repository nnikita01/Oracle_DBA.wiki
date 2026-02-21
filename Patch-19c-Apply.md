### Step 1. Download Software 
* Patch and Opatch from the myoraclesupport.com

`Patch: p37952354_190000_Linux-ARM-64.zip`
`Opatch: p6880880_190000_LINUX.zip`

### Step 2. Check opatch version 

```
cd /u01/app/oracle/product/19.0.0/dbhome_1/OPatch
ls -ltrh
```
```
./opatch version
./opatch lsinventory
```
<img width="1258" height="669" alt="Screenshot 2026-02-21 at 12 01 39 PM" src="https://github.com/user-attachments/assets/09497577-b648-4707-bbcd-7359ac7c013b" />

### Step 3. Keep a backup of old_opatch in $ORACLE_HOME

<img width="861" height="219" alt="Screenshot 2026-02-21 at 12 09 46 PM" src="https://github.com/user-attachments/assets/98a676c9-dbc9-417c-bd59-99a4dd09ddfe" />

### Step 4. Unzip Patch into /u01 location

<img width="861" height="303" alt="Screenshot 2026-02-21 at 12 17 13 PM" src="https://github.com/user-attachments/assets/09b76821-6040-41ac-8ca2-21d42df18bf8" />

### Step 5. 

<img width="861" height="194" alt="Screenshot 2026-02-21 at 12 20 54 PM" src="https://github.com/user-attachments/assets/82b3cc9f-f7e4-4e42-a568-74774d79a956" />

### Step 6. Unzip opatch utility into $ORACLE_HOME 

<img width="992" height="123" alt="Screenshot 2026-02-21 at 12 28 56 PM" src="https://github.com/user-attachments/assets/57a9a411-4c9c-497e-90a8-7c9a1e8b90b4" />

### Step 7. 

<img width="683" height="123" alt="Screenshot 2026-02-21 at 12 30 38 PM" src="https://github.com/user-attachments/assets/37463101-bb06-4f77-b3ae-a11b20a82fea" />

> Mind the ownership if its not oracle:oinstall, and change the ownership with chown -R oracle:oinstall 

### Step 8. cd OPatch/ and check the opatch file and version

<img width="757" height="178" alt="Screenshot 2026-02-21 at 12 43 01 PM" src="https://github.com/user-attachments/assets/836a74f7-f871-4d42-a745-bb16a6431b00" />

**Cause for error with `./opatch version`** : The OPatch shell script failed to automatically detect the ARM64-native JDK path within the environment.

**Resolution:** Explicitly defined the JDK path using the -jdk flag.
**Command**: `./opatch version -jdk $ORACLE_HOME/jdk`

**Result: OPatch Version 12.2.0.1.49 detected successfully.**

### Step 9. Prerequisites

**> The -jdk Flag: Because my standard opatch execution failed without it previously, i need to add `-jdk $ORACLE_HOME/jdk` to every OPatch command i run (prereq, apply, etc.) to avoid the "Java could not be located" error.**

```
$ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u01/37952354/37847857 -jdk $ORACLE_HOME/jdk
```
<img width="1382" height="431" alt="Screenshot 2026-02-21 at 1 57 38 PM" src="https://github.com/user-attachments/assets/2edcfd30-ef35-4284-b995-f2548ca72703" />

```
$ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u01/37952354/37960098 -jdk $ORACLE_HOME/jdk
```
<img width="1382" height="342" alt="Screenshot 2026-02-21 at 2 00 08 PM" src="https://github.com/user-attachments/assets/ddcf681f-157c-41d5-89fb-d8c8befc7f24" />

### Step 10. We will check system space
1. Create a file `/tmp/patch_list_dbhome.txt`

<img width="905" height="122" alt="Screenshot 2026-02-21 at 2 12 51 PM" src="https://github.com/user-attachments/assets/c5f9494c-1de1-4451-bcac-79414ee6b2c8" />

2. Execute the Space Check
```
$ORACLE_HOME/OPatch/opatch prereq CheckSystemSpace -phBaseFile /tmp/patch_list_dbhome.txt -jdk $ORACLE_HOME/jdk
```
<img width="1302" height="342" alt="Screenshot 2026-02-21 at 2 15 45 PM" src="https://github.com/user-attachments/assets/8aadfdd1-cb5e-448c-a314-8f97cf5b72ce" />

> It succeeded means no action is required.
> but if, It fails means required amount of space is not available. So either we can cleanup space or we add more more space.

### Step 11. Before applying patch, the DBs and listener should be down (in a standalone system)
```
crsctl status resource -t
srvctl config database
```
<img width="1302" height="790" alt="Screenshot 2026-02-21 at 2 28 32 PM" src="https://github.com/user-attachments/assets/ad926d1a-d097-416a-b8ef-c49ee46ff39f" />

* My prod db is up, so i will shut it down using `srvctl`
```
srvctl stop database -d prod
srvctl status database -d prod
```
<img width="976" height="123" alt="Screenshot 2026-02-21 at 2 33 24 PM" src="https://github.com/user-attachments/assets/96e9fca4-b151-438f-a8e4-d4ef4ba0ca53" />

* My listener is running in grid, we can stop that too
```
lsnrctl stop
```
<img width="976" height="214" alt="Screenshot 2026-02-21 at 2 35 48 PM" src="https://github.com/user-attachments/assets/29811c60-4956-4824-aaea-ed3aed53b22f" />

### Step 12. Now we apply Patch
1. Apply the OJVM Release Update (37847857)
```
cd /u01/37952354/37847857
$ORACLE_HOME/OPatch/opatch apply -jdk $ORACLE_HOME/jdk
```
<img width="1142" height="828" alt="Screenshot 2026-02-21 at 2 44 18 PM" src="https://github.com/user-attachments/assets/0c5c96d0-8dba-4799-b04c-97b877e07f6f" />

2. Apply the Database Release Update (37960098)
```
cd /u01/37952354/37960098
$ORACLE_HOME/OPatch/opatch apply -jdk $ORACLE_HOME/jdk
```
<img width="1071" height="122" alt="Screenshot 2026-02-21 at 3 02 04 PM" src="https://github.com/user-attachments/assets/359d9551-45e1-4864-992b-3dcf93037771" />

* Now verification:
```
$ORACLE_HOME/OPatch/opatch lsinventory -jdk $ORACLE_HOME/jdk
```
<img width="1266" height="720" alt="Screenshot 2026-02-21 at 3 05 47 PM" src="https://github.com/user-attachments/assets/8ed9a9cc-c6c4-4584-9781-52cdaef8f130" />

<img width="1266" height="605" alt="Screenshot 2026-02-21 at 3 06 15 PM" src="https://github.com/user-attachments/assets/ac936fa4-b6b6-4f99-9275-096205e1e322" />

<img width="1266" height="95" alt="Screenshot 2026-02-21 at 3 08 04 PM" src="https://github.com/user-attachments/assets/45c9e562-7ac0-4db6-81a3-378ec3d77bff" />

### Step 13. Now we have to start the DB and listener
```
srvctl start database -d prod
srvctl start database -d lab01
```
<img width="1266" height="233" alt="Screenshot 2026-02-21 at 3 13 15 PM" src="https://github.com/user-attachments/assets/41a45f5c-1ffb-4482-aa66-0c0a5d8df78d" />

```
. oraenv
sqlplus / as sysdba
```
*** So this DB has been patched, and the year is July 2025**. 

<img width="1266" height="307" alt="Screenshot 2026-02-21 at 3 14 35 PM" src="https://github.com/user-attachments/assets/a3c43442-dd08-4f86-8f87-560e532b1aa0" />

### Step 14. Datapatch verbose
```
SQL> select patch_id, patch_type, action, action_time, source_version, target_version, description from dba_registry_sqlpatch order by action_time;

no rows selected

SQL> 

```
first it shows no row means its hasn't been updated here, so we need to run `./datapatch -verbose`

```
cd $ORACLE_HOME/OPatch
ll
```
```
./datapatch -verbose
```
<img width="1266" height="703" alt="Screenshot 2026-02-21 at 3 51 24 PM" src="https://github.com/user-attachments/assets/694632cc-81c2-4042-89d0-f0abded7d44b" />

### Step 15. We'll trigger `utlrp.sql` to validate the invalid objects
```
sqlplus / as sysdba
@?/rdbms/admin/utlrp.sql
```
<img width="1266" height="777" alt="Screenshot 2026-02-21 at 3 55 46 PM" src="https://github.com/user-attachments/assets/d1d49a08-fd49-4bcf-a7f6-639aa659046e" />

### Step 16. Final we can validate with `dba_registry_sqlpatch`
```
select patch_id, patch_type, action, action_time, source_version, target_version, description from dba_registry_sqlpatch order by action_time;
```

<img width="1440" height="199" alt="Screenshot 2026-02-21 at 4 01 24 PM" src="https://github.com/user-attachments/assets/635ed581-287a-4386-a1f5-efc838d730db" />
<img width="1440" height="398" alt="Screenshot 2026-02-21 at 4 02 24 PM" src="https://github.com/user-attachments/assets/735f6594-34d0-49b0-97de-5d4b7fde2db7" />
