## Structure of Oracle Architecture

![structure of oracle architecture](https://github.com/user-attachments/assets/0fd7e36a-9a73-4315-bec2-636d7edfcfe2)


***
## How a Query Works in Oracle Database
### User Process and Server Process

**User Process**: This is the program that sends your SQL query (e.g., SELECT * FROM emp WHERE empno = 100;) to the database. 
It cannot directly talk to the database instance.

**Server Process**: The process created by Oracle to handle the user’s request. It does the actual work inside the database.
Each server process has its own memory area called PGA (Program Global Area).

Types of server processes:
* Dedicated → One user = one server process = one PGA.
* Shared → Multiple users can share server processes (saves resources).

### Step-by-Step Execution of a Query
Example 1: SELECT * FROM emp WHERE empno = 100;

![select query](https://github.com/user-attachments/assets/bff7971b-fb10-48ad-9def-ab6b14c2924c)
1. User sends query → User Process forwards it to Server Process.

2. Parsing happens:
  * Syntax check
  * Semantic check
  * Privileges check

3. Parsing type:
  * Hard Parsing → First time query runs, Oracle builds everything from scratch.
  * Soft Parsing → Query already exists in cache, Oracle can reuse it.

4. Optimizer → Makes n number of plans and chooses the best execution plan (how to fetch the data efficiently).

5. Execution:
  * Oracle looks for data in Database Buffer Cache (memory).
    * If found → Cache Hit.
    * If not found → Reads from Datafiles (disk) and stores in Buffer Cache.

6. Result is sent back to the user.

Example 2: UPDATE emp SET ename = 'SMITH' WHERE empno = 500;

![update query](https://github.com/user-attachments/assets/2e911466-ad4e-433f-8a10-80a11a6b3351)
1. User sends query → User Process forwards it to Server Process.

2. Parsing happens:
  * Syntax check
  * Semantic check
  * Privileges check

3. Parsing type:
  * Hard Parsing → First time query runs, Oracle builds everything from scratch.
  * Soft Parsing → Query already exists in cache, Oracle can reuse it.

4. Statement goes into Redo Buffer Cache (to record changes in case of crash).

5. Oracle fetches the block where empno=500 is stored:
  * Old value (SMITH) is copied into Undo (for rollback if needed).
  * New value (SMITH1) is written into Buffer Cache.
  * That block in memory is now called a Dirty Buffer (changed but not yet written to disk).

6. If user issues:
  * COMMIT → Changes are written from Redo Buffer → Redo Log File and later the Dirty Buffer is eventually flushed to the Datafile.
  * ROLLBACK → The Undo copy restores the old value.

### Important Memory Areas
* PGA (Program Global Area) → Private memory for each server process.
* SGA (System Global Area) → Shared memory, contains:
  * Shared Pool → Holds parsed SQL (for soft parses).
  * Database Buffer Cache → Holds copies of data blocks.
  * Redo Buffer → Stores change records before writing to log files.
  