**Database Name: NIKITA**

### 1. Login to VM as oracle user
```
login: oracle
password: <your oracle password>
```

### 2. Go to ORACLE_HOME/dbs directory
```
cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
ls -ltr
```

### 3. Copy the sample init.ora and create your own init file

**View the sample:**
```
cat init.ora
```

**Create your new init file:**
```
vi initnikita.ora
```
> Paste the content of init.ora into this file and modify the following:

**Modify parameters:**
```
modify <oracle_base> to /u01/app/oracle

*.db_name='nikita'
*.db_domain='nikita'
*.db_recovery_file_dest_size=4G
*.db_recovery_file_dest='/u01/app/oracle/fast_recovery_area'
*.compatible='19.0.0'
```
**Modify controlfiles:**
```
*.control_files=('/u01/app/oracle/oradata/NIKITA/control01.ctl',
                 '/u01/app/oracle/fast_recovery_area/NIKITA/control02.ctl')
```
**and Remove the two lines that start with #:**

**Save the file:**
`:wq!`

### 4. Verify your new init file
```
cat initnikita.ora
```

### 5. Create required directory structure
```
mkdir -p /u01/app/oracle/admin/orcl/adump
mkdir -p /u01/app/oracle/oradata/NIKITA
mkdir -p /u01/app/oracle/fast_recovery_area/NIKITA
```

### 6. Add new SID in /etc/oratab
```
sudo vi /etc/oratab
```

**Add this line at the bottom:**
```
nikita:/u01/app/oracle/product/19.0.0/dbhome_1:N
```
**Save & exit:**
`:wq!`

### 7. Set environment for new database
```
. oraenv
ORACLE_SID = [oracle] ? nikita
```

### 8. Connect to SQLPlus
```
sqlplus / as sysdba
```

### 9. Start up in NOMOUNT stage
```
startup nomount;
```

### 10. Prepare the CREATE DATABASE script

**Open second terminal → go to same DBS directory:**
```
cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
vi createdbnikita.sql
```

**Paste this:**
```
CREATE DATABASE nikita
   USER SYS IDENTIFIED BY sys_password
   USER SYSTEM IDENTIFIED BY system_password
   LOGFILE GROUP 1 ('/u01/app/oracle/oradata/NIKITA/redo01.log') SIZE 100M,
           GROUP 2 ('/u01/app/oracle/oradata/NIKITA/redo02.log') SIZE 100M,
           GROUP 3 ('/u01/app/oracle/oradata/NIKITA/redo03.log') SIZE 100M
   MAXLOGFILES 5
   MAXLOGMEMBERS 5
   MAXLOGHISTORY 1
   MAXDATAFILES 100
   CHARACTER SET US7ASCII
   NATIONAL CHARACTER SET AL16UTF16
   EXTENT MANAGEMENT LOCAL
   DATAFILE '/u01/app/oracle/oradata/NIKITA/system01.dbf' SIZE 325M REUSE
   SYSAUX DATAFILE '/u01/app/oracle/oradata/NIKITA/sysaux01.dbf' SIZE 325M REUSE
   DEFAULT TABLESPACE users
      DATAFILE '/u01/app/oracle/oradata/NIKITA/users01.dbf'
      SIZE 500M REUSE AUTOEXTEND ON MAXSIZE UNLIMITED
   DEFAULT TEMPORARY TABLESPACE tempts1
      TEMPFILE '/u01/app/oracle/oradata/NIKITA/temp01.dbf'
      SIZE 20M REUSE
   UNDO TABLESPACE UNDOTBS1
      DATAFILE '/u01/app/oracle/oradata/NIKITA/undotbs01.dbf'
      SIZE 200M REUSE AUTOEXTEND ON MAXSIZE UNLIMITED;
```

**Save file:**
```
:wq!
```

### 11. Change permissions
```
chmod 775 createdbnikita.sql
```

### 12. Run the script

**Ensure SQL*Plus session is still in NOMOUNT:**
```
@createdbnikita.sql

or, 

@/u01/app/oracle/product/19.0.0/dbhome_1/dbs/createdbnikita.sql
```

**If successful:**
```
Database created.
```

### 13. Open the database
```
alter database mount;
alter database open;
```

### 14. Run dictionary creation scripts

**Load data dictionary objects**

```
@?/rdbms/admin/catalog.sql
```

**Load PL/SQL packages**

```
@?/rdbms/admin/catproc.sql
```