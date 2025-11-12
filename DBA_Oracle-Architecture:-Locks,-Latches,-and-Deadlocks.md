Oracle manages concurrent transactions using Locks and Latches to maintain data consistency and system integrity.
While Locks protect data in the database, Latches protect memory structures in the SGA (System Global Area).

* **Locks** → Protect data objects (rows, tables)
* **Latches** → Protect memory structures (SGA, buffer cache)

## Locks

A Lock prevents other sessions from accessing the same resource in a way that could cause inconsistencies.

**When Locks Are Applied**
* During DML (UPDATE, DELETE, INSERT)
* During DDL (ALTER, DROP, TRUNCATE)
* During SELECT with FOR UPDATE

### Shared Lock

When any user runs a DML command on a table, Oracle automatically creates two types of locks:

1. **Exclusive Lock (Row-Level)** – on the row being modified.
2. **Shared Lock (Table-Level)** – on the table to prevent structural changes (DDL).

This ensures:
* Data integrity during transactions.
* Protection from DDL modifications until commit or rollback.

**Example:**

* Session 1:
```
UPDATE scott.t1 SET ename='AA' WHERE id=100;
-- Not yet committed
```
* Session 2:
```
UPDATE scott.t1 SET sal=3000 WHERE id=100;
-- Will wait until Session 1 commits or rolls back
```
> Oracle enforces row-level locking but the table remains accessible for other rows.

* **If the waiting persists, the DBA can end Session 1 using:**
```
ALTER SYSTEM KILL SESSION '<sid>,<serial#>';
```

* Session 3:
```
UPDATE scott.t1 SET sal = 5000 WHERE id = 200;
-- Works fine (different row)
```

So:
* Other users can perform DML on different rows.
* But DDL (like ALTER, DROP, TRUNCATE) will be blocked.

## LATCHES

A Latch is a short-term, lightweight lock used internally by Oracle to serialize access to in-memory structures (like Shared Pool, Redo Buffer Cache, etc.).

### Deadlocks

A **Deadlock** occurs when two sessions hold locks that the other needs — causing a circular wait.
Oracle detects and resolves deadlocks automatically.

**Example:**

* Session 1:
```
UPDATE emp SET ename='AAA' WHERE id=100;
UPDATE emp SET sal=4000 WHERE id=101;
```
* Session 2:
```
UPDATE emp SET loc='KOL' WHERE id=101;
UPDATE emp SET ename='BBB' WHERE id=100;
```

** Both sessions are waiting on each other.**

* Error generated:
```
**ORA-00060**: deadlock detected while waiting for resource
```
We can check this in:
> * Alert Log: /u01/app/oracle/diag/rdbms/<db_name>/<sid>/trace/alert_<sid>.log
> * Trace File: /trace directory.