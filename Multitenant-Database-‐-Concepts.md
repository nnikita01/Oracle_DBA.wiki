## User Management in Multitenant Database

In Oracle 19c Multitenant architecture:
* CDB (Container Database) → Root container
* PDB (Pluggable Database) → User databases inside CDB

> CDB$ROOT acts as the main container.

> All user-level transactions happen inside PDBs.

### Types of Users in Multitenant

There are two types of users:

**1. Common User**

* Created in CDB$ROOT
* Exists in all PDBs
* Must start with C##

```
create user C##U1 identified by oracle;
```
  * to verify: 
```
select con_id, username, common from cdb_users where username='C##U1';
```
> If COMMON = YES → It is a common user.

<img width="695" height="72" alt="Screenshot 2026-02-20 at 8 03 08 PM" src="https://github.com/user-attachments/assets/4e9ecdaf-aa00-4e61-8cf6-4045d5ad4436" />

<img width="793" height="162" alt="Screenshot 2026-02-20 at 8 03 46 PM" src="https://github.com/user-attachments/assets/fa158862-e833-4081-b66d-7796396d686b" />

**2. Local User**

* Created inside a specific PDB
* Exists only in that PDB
* Does not require C## prefix

  * Switch to PDB:
```
alter session set container=lab01pdb;
```
  * Create local user:
```
create user U2 identified by oracle;
```
  * Verification:
```
select username, common from dba_users where username='U2';
```
> Local user will not appear in other PDBs.

<img width="793" height="67" alt="Screenshot 2026-02-20 at 8 10 36 PM" src="https://github.com/user-attachments/assets/e059dc6d-1332-4a25-9765-e55a21982441" />

<img width="793" height="158" alt="Screenshot 2026-02-20 at 8 10 04 PM" src="https://github.com/user-attachments/assets/d2922d8b-3847-463f-bbc1-af2c0edfda5b" />

> * Common user → Visible everywhere
> * Local user → Isolated to one PDB
> * Creation of common user is done only in CDB
> * Creation of local user is done inside PDB

## Role & Privilege Management in Multitenant DB

Privileges are of two types:
* System Privileges (CREATE SESSION, CREATE TABLE)
* Object Privileges (SELECT, INSERT on table)

In Multitenant, privileges can be:
* Common Grant
* Local Grant

  * Granting Privilege to Common User:
```
grant create session to C##U1;
```
  * Granting Privilege to Common User (Across All PDBs):
```
grant create session to C##U1 container=all;
```
   * to verify:
```
select con_id, grantee, privilege, admin_option, common from cdb_sys_privs where Grantee like 'C##U1';
```
> If COMMON = YES → privilege granted across all PDBs.

<img width="1427" height="610" alt="Screenshot 2026-02-20 at 8 25 54 PM" src="https://github.com/user-attachments/assets/da692148-18e5-42c0-89b0-6f1deeb8f7be" />

* Local Grant Example
```
alter session set container=lab01pdb;
grant create session to u2;
select grantee, privilege, admin_option, common from dba_sys_privs where grantee like 'U2';
```

<img width="1427" height="283" alt="Screenshot 2026-02-20 at 8 29 57 PM" src="https://github.com/user-attachments/assets/294271ec-dc2f-42c8-9d41-5ea48249bc1c" />

* Revoke Privileges

  * Local revoke:
```
revoke create session from u2;
```

  * Revoke from all containers:
```
revoke create session from C##U1 container=all;
```

> * Creating a common user does not automatically mean it has privileges in all PDBs.
> * Privileges must be granted with CONTAINER=ALL if required globally.

## Lockdown Profile in Multitenant DB

Lockdown profiles restrict operations inside PDBs.

Used for:
* Security
* Controlled environment
* Preventing dangerous commands

  * Create Lockdown Profile:
```
create lockdown profile app_dev_profile;
```
  * Check:
```
select profile_name, status from dba_lockdown_profiles;
```

**Disable Specific Statement**

* Example: Disable ALTER SYSTEM except KILL SESSION
```
alter lockdown profile app_dev_profile disable statement =('ALTER SYSTEM') clause all except =('KILL SESSION');
```

> Meaning:
Users in that PDB cannot perform ALTER SYSTEM, they can only do Kill session, but right now it's Disabled. 

> Lockdown profiles control what statements are allowed inside PDB. CDB remains unaffected.

<img width="1427" height="521" alt="Screenshot 2026-02-20 at 8 44 38 PM" src="https://github.com/user-attachments/assets/25c6ed75-6562-4641-936f-cb24f1adab3c" />

## Connection, Startup & Shutdown in Multitenant DB (CDB & PDB) 

* Identify Running Instances
```
ps -ef | grep pmon
```
Example output:
  * ora_pmon_prod
  * ora_pmon_lab01
  * asm_pmon_+ASM

**Connect to CDB**
```
. oraenv
```
then:
```
sqlplus / as sysdba
```
Check container:
```
show con_name;
```
> If it shows:
CDB$ROOT → you are in root container.

<img width="801" height="128" alt="Screenshot 2026-02-20 at 8 51 10 PM" src="https://github.com/user-attachments/assets/137240dc-eeb8-44ba-a66c-9706b1f85a11" />

**Check PDB Status**
```
show pdbs;
```
> It shows: * PDB$SEED * LAB01PDB

<img width="801" height="128" alt="Screenshot 2026-02-20 at 8 53 23 PM" src="https://github.com/user-attachments/assets/eed72772-0e9e-42e6-a20d-a33ad711eb7b" />

**To Close a PDB**
```
alter pluggable database lab01pdb close;
```

<img width="801" height="309" alt="Screenshot 2026-02-20 at 8 55 02 PM" src="https://github.com/user-attachments/assets/9960df31-2272-479d-a9ac-860137a87aef" />

**To Open a PDB**
```
alter pluggable database lab01pdb open;
```

<img width="801" height="311" alt="Screenshot 2026-02-20 at 8 56 40 PM" src="https://github.com/user-attachments/assets/543dc013-ef69-4b57-8581-98991ea5eb31" />

**Shutdown Entire CDB**
```
shutdown immediate;
```
> This will shutdown:
* CDB
* All PDBs

<img width="801" height="234" alt="Screenshot 2026-02-20 at 8 58 48 PM" src="https://github.com/user-attachments/assets/03dd7982-acf7-4ab8-a056-ed4dee03be9e" />

**Startup CDB**
```
startup;
```
* verify pdb state:
```
show pdbs;
```
* we can manually open all pdbs at once:
```
alter pluggable database all open;
```

<img width="801" height="489" alt="Screenshot 2026-02-20 at 9 01 48 PM" src="https://github.com/user-attachments/assets/2a4d3ca9-0183-4797-a960-13c2326f2cc3" />
