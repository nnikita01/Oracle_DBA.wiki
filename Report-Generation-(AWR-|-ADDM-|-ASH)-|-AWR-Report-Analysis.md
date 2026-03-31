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

## AWR Report Analysis and Wait Events

### 1. Introduction to AWR

Automatic Workload Repository (AWR) is an Oracle performance monitoring tool that captures and stores database performance statistics at regular intervals. It is primarily used for historical performance analysis, root cause identification, and workload understanding.

AWR reports are generated using system snapshots and provide a consolidated view of database behavior over a defined time period.

### 2. AWR Infrastructure

**2.1 Snapshot Mechanism**

* Snapshots are automatically generated every 60 minutes by default.
* These snapshots are stored in the SYSAUX tablespace.
* Default retention period is 8 days.

**2.2 Checking Snapshot Configuration**
```
select snap_interval, retention 
from dba_hist_wr_control;
```
**2.3 Modifying Snapshot Settings**
```
begin
  dbms_workload_repository.modify_snapshot_settings(
    interval  => 15,
    retention => 11520
  );
end;
/
```
* Interval is in minutes.
* Retention is also in minutes (11520 minutes = 8 days).

**2.4 Manual Snapshot Creation**
```
exec dbms_workload_repository.create_snapshot;
```
### 3. AWR Report Generation

AWR reports are generated using:
```
@?/rdbms/admin/awrrpt.sql
```
The report requires:
* Begin Snapshot ID
* End Snapshot ID

**The selected time window must include the period during which the issue occurred.**

### 4. Key Sections of AWR Report

**4.1 Database Overview Section**

This section provides high-level metadata:
* Database name and DBID
* Instance details
* CPU count
* Snapshot begin and end time
* Elapsed time
* DB time

**4.2 Elapsed Time**

Elapsed time represents the total wall-clock time between the selected snapshots.

Example:
If snapshots span 1 hour, elapsed time = 60 minutes.

**4.3 DB Time**

DB time is the total time spent by all active user sessions in the database during the elapsed time.

Important characteristics:
* It excludes background processes.
* It includes CPU time and wait time.

**4.4 Average Active Sessions (AAS)**

AAS is a key performance indicator.

Formula:
`AAS = DB Time / Elapsed Time`

Interpretation:
* AAS < CPU count: System is healthy
* AAS ≈ CPU count: CPU is fully utilized
* AAS > CPU count: System is overloaded and experiencing contention

### 5. ADDM Findings

Automatic Database Diagnostic Monitor (ADDM) analyzes AWR data and provides recommendations.

Typical findings include:
* High load SQL statements
* CPU bottlenecks
* I/O contention
* Memory pressure
* Undersized SGA or PGA

ADDM findings should be reviewed before manual tuning.

### 6. SQL Analysis in AWR

**6.1 SQL Ordered by Elapsed Time**

This section identifies the most time-consuming SQL statements.

Key metrics:
* Elapsed time
* CPU time
* Buffer gets
* Executions

These SQL statements are primary candidates for tuning.

**6.2 SQL Ordered by CPU Time**

Identifies CPU-intensive queries.

**6.3 SQL Ordered by Gets**

Identifies queries causing excessive logical I/O.

### 7. Segment and Object Analysis

**7.1 Top Segments**

Shows objects with high I/O activity.

Useful for identifying:
* Hot tables
* Frequently accessed indexes

**7.2 Top DB Objects**

Helps identify objects contributing to performance load.

### 8. Session Analysis

**8.1 Top Sessions**

Identifies sessions consuming maximum resources.

**8.2 Blocking Sessions**

Shows sessions causing lock contention.

To terminate a blocking session:
`alter system kill session 'sid,serial#';`

### 9. Wait Events Analysis

Wait events indicate where database time is spent when sessions are not on CPU.

They are critical for diagnosing performance issues.

**Important Wait Events**

**1. Log File Sync**

Meaning:
Occurs when a user session commits a transaction and waits for redo to be written to disk.

Causes:
* Small redo log file size
* High commit frequency
* Slow disk I/O

Resolution:
* Increase redo log file size
* Add more redo log groups

Check log switch frequency: 
`select * from v$log_history;`
> If log switches are frequent (more than 10–15 per hour), resizing is recommended.

**2. DB File Sequential Read**

Meaning:
Single block read operation.

Occurs during:
* Index access
* Row retrieval using index

Indicates:
* Index usage
* Potential disk latency if wait time is high

**3. DB File Scattered Read**

Meaning:
Multi-block read operation.

Occurs during:
* Full table scans

Indicates:
* Large table scans
* Missing or inefficient indexing

**4. Log File Parallel Write**

Meaning:
Redo is being written to disk by background processes.

Indicates:
* Disk I/O bottleneck if wait time is high

### 11. Resource Utilization Analysis

**11.1 CPU Utilization**

Check if CPU is saturated using AAS and CPU metrics.

**11.2 Memory Utilization**

Analyze:
* SGA usage
* PGA usage

**11.3 Disk I/O Utilization**

Identify:
* High read/write latency
* I/O bottlenecks

### 12. Good Time vs Bad Time Analysis

A recommended approach is to compare:
* AWR report from normal workload (good time)
* AWR report from problematic period (bad time)

Comparison helps identify:
* Changes in wait events
* Changes in SQL behavior
* Resource spikes

### 13. When to Use AWR

Use AWR when:
* Issue occurred in the past
* Detailed performance analysis is required
* Root cause identification is needed

Avoid AWR when:
* Immediate troubleshooting is required
* Database is currently down

In such cases, use ASH or real-time monitoring.

### 14. Conclusion

AWR report is a comprehensive performance diagnostic tool that provides insights into database workload, resource utilization, SQL performance, and wait events.

Effective analysis involves:
* Understanding DB Time and AAS
* Identifying top SQL statements
* Analyzing wait events
* Reviewing ADDM recommendations

A structured approach to AWR analysis enables accurate identification of performance bottlenecks and supports efficient database tuning.
:::

***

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
