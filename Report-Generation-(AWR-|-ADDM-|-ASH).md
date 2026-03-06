## 1. To Generate the AWR Report

We'll change the directory to ORACLE_HOME/rdbms/admin:
```
cd $ORACLE_HOME/rdbms/admin

ls -ltrh awr*.sql
```
the script for generating awr report is: `awrrpt.sql`

<img width="1440" height="602" alt="Screenshot 2026-03-07 at 12 06 38 AM" src="https://github.com/user-attachments/assets/4f5d8de5-0e57-4da1-b8c6-81336adcae94" />

then connect to sqlplus & Run :
```
@awrrpt.sql
```
Choose:
```
report type: html
```
I Used:
```
begin_snap = 3
end_snap   = 4
```
<img width="1440" height="342" alt="Screenshot 2026-03-07 at 1 24 10 AM" src="https://github.com/user-attachments/assets/c1fffb46-1d7c-4d3e-8cfd-866d9b24f3a2" />

I used the default report file name:
```
awrrpt_1_3_4.html.
```

<img width="1440" height="429" alt="Screenshot 2026-03-07 at 1 27 42 AM" src="https://github.com/user-attachments/assets/4aca4fbc-d067-42b8-8a9b-1fb373021642" />

Once report is generated, it will be stored in the location from where we connected to sqlplus:

<img width="1440" height="137" alt="Screenshot 2026-03-07 at 1 34 24 AM" src="https://github.com/user-attachments/assets/dcf49cef-0c7d-4125-8d79-1634da0aa9b6" />

Now to read the report i can use scp on mac terminal or using firefox in my vm:

<img width="1440" height="900" alt="Screenshot 2026-03-07 at 1 43 19 AM" src="https://github.com/user-attachments/assets/0cb64922-7013-4ae6-94e3-179dba68d363" />

## 2. To generate ADDM Report

current directory is $ORACLE_HOME/rdbms/admin

```
cd $ORACLE_HOME/rdbms/admin
ls -ltrh addm*.sql
```
<img width="1440" height="169" alt="Screenshot 2026-03-07 at 1 47 16 AM" src="https://github.com/user-attachments/assets/ba72f7bc-5336-4fdb-aa6e-f6c7154f1081" />

Run:
```
sqlplus / as sysdba
@addmrpt.sql
```
<img width="1440" height="672" alt="Screenshot 2026-03-07 at 1 53 56 AM" src="https://github.com/user-attachments/assets/42ef492b-3504-4086-98ad-f5dde6d42772" />

<img width="1440" height="301" alt="Screenshot 2026-03-07 at 1 59 18 AM" src="https://github.com/user-attachments/assets/00fb40dd-4542-4524-a87a-dbd97960d446" />

<img width="1440" height="301" alt="Screenshot 2026-03-07 at 2 00 00 AM" src="https://github.com/user-attachments/assets/7c134271-dfad-4016-a4a2-94668b18ba23" />

Since its text format, we dont need a browser to see, we can do:
```
cat addmrpt_1_3_4.txt
```

## 3. To Generate ASH Report

current directory is $ORACLE_HOME/rdbms/admin
```
cd $ORACLE_HOME/rdbms/admin
ls -ltrh ash*.sql
```
<img width="1440" height="135" alt="Screenshot 2026-03-07 at 2 05 42 AM" src="https://github.com/user-attachments/assets/e889fdad-6792-4457-99bd-7b813478976d" />

```
sqlplus / as sysdba
show pdbs;
show con_name;
```
Run:
```
@ashrpt.sql
```
and specify the report type:
```
html
```
<img width="1440" height="135" alt="Screenshot 2026-03-07 at 2 06 51 AM" src="https://github.com/user-attachments/assets/bba97238-00f3-4ab0-9465-1ad93c8dd3d9" />

Specify the location of AWR Data:
```
AWR_PDB
```
<img width="1440" height="135" alt="Screenshot 2026-03-07 at 2 10 22 AM" src="https://github.com/user-attachments/assets/1b161e84-2f12-4d6a-a6a4-e12d22a4b5f5" />
