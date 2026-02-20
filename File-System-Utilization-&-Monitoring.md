### **What is file system utilization?**

It tells:

* How much disk is used
* How much disk is free

To check file system usage in Linux:
```
df -h
```
<img width="1440" height="202" alt="Screenshot 2026-02-20 at 11 15 50 PM" src="https://github.com/user-attachments/assets/8e7db2b2-359f-4b58-8243-127f58a1c779" />

### What Happens if a File System Reaches 100%?

If a file system becomes completely full:
* Database cannot write new datafiles or redo logs
* Archive log generation may fail (ORA-00257)
* Backups may fail
* Applications may hang
* Database may become unresponsive

### Two possible approaches can be followed

1. Increase disk size (requires storage team approval and takes lot of time.)
2. Clear old / unnecessary data (immediate action)
  * Obsolete backups
  * Old trace files
  * Audit files
  * Unused logs

> Installation zip files were occupying disk space in the server after successful software installation. Since these files were no longer required, they were safely removed to reclaim storage. Only removing them after i have the confirmation that those .zip file is unzipped and software is installed succesfully. 

Step 1 — Check Space Before
```
df -h
```
Step 2 - I find the zip file path
```
find /u01 -name LINUX*
```
Step 3 — Check File Size
```
cd /u01/app/oracle/product/19.0.0/dbhome_1/
du -sh LINUX*.zip

cd /u01/app/grid/product/19.0.0/grid_home/
du -sh LINUX*.zip
```
Step 4 — Remove Files
```
rm -f LINUX*.zip  (for linux.zip)
rm -f LINUX*.zip  (for grid.zip)
```
Step 5 — Check Space again
```
df -h
```

> Earlier the available space was 20GB now its increased to 24GB.

<img width="754" height="651" alt="Screenshot 2026-02-20 at 11 38 40 PM" src="https://github.com/user-attachments/assets/1dffcd8c-f17d-45ce-b46b-1cf4c8c20413" />
