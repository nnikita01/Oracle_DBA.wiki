**Fast Recovery Area (FRA) is a storage location** (filesystem or ASM) used by Oracle to store:

* Archived Redo Logs
* RMAN Backups
* Controlfile Autobackups

In ASM environment, FRA is usually assigned to a diskgroup (e.g., +FRA or +DATA).

### How Oracle Knows Where FRA Is?

* By this parameter:
```
show parameter db_recovery_file_dest;
```
<img width="762" height="171" alt="Screenshot 2026-02-13 at 3 10 20 PM" src="https://github.com/user-attachments/assets/5a5ec10f-221c-42d9-9a1a-1c7b41bbc638" />

> This means FRA files are currently stored inside +DATA diskgroup.

### How to Check FRA Utilization

**Step 1: Check Alert Log**

As a DBA, **first place to check is the alert log** to understand:

* Which process failed
* Why it failed (space exhausted)

**Step 2: Check FRA Usage**

Using v$recovery_file_dest and v$flash_recovery_area_usage.

```
SQL> SELECT name,
       space_limit/1024/1024/1024 AS total_gb,
       space_used/1024/1024/1024 AS used_gb,
       space_reclaimable/1024/1024/1024 AS reclaimable_gb,
       number_of_files
FROM v$recovery_file_dest;
```
```
SELECT file_type,
       percent_space_used,
       percent_space_reclaimable,
       number_of_files
FROM v$flash_recovery_area_usage;
```
This tells:

* Which file type is using most space
* How much can be reclaimed

**Step 3: Free Space Using RMAN**

```
rman target /
```
```
delete archivelog until time 'SYSDATE - 7';
```
This deletes old archive logs safely.

**Step 4: Re-check FRA Usage**

Run those SQL queries again to confirm space is freed.

**Other Possible DBA Actions**

* Increase archive destination size
* Add new disk to ASM diskgroup (via Storage team)