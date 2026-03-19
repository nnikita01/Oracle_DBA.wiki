## 01. Oracle Optimizer

The Oracle Optimizer is a built-in component of the database that decides how a SQL query should be executed.  
It evaluates different possible execution paths and selects the most efficient one to return the result.

The performance of any SQL query mainly depends on the execution plan chosen by the optimizer.

SQL (Structured Query Language) is used to communicate with the database.

Types of SQL:

- DQL → SELECT  
- DDL → CREATE, DROP, TRUNCATE  
- DML → INSERT, UPDATE, DELETE  
- DCL → GRANT, REVOKE  
- TCL → COMMIT, ROLLBACK, SAVEPOINT  

### Why Optimizer is Important

Even if system resources like CPU, memory, and I/O are sufficient, a query can still perform poorly if the optimizer selects a bad execution plan.

Example:

A query that should run in seconds may take minutes if the optimizer is working with incorrect assumptions.

### How Optimizer Works

When a SQL query is executed:

1. Query is sent by user process  
2. Server process receives the query  
3. Oracle performs:
   - Syntax check  
   - Semantic check  
   - Privilege check  
4. Query is searched in Shared Pool  
5. Parsing happens  
6. Optimizer generates execution plans  
7. Best plan is selected and executed  

**Parsing**

Parsing is the process of analyzing and preparing the query for execution.

* Hard Parse
  * New execution plan is created  
  * Expensive operation  

* Soft Parse
  * Existing execution plan is reused  
  * Faster and efficient  

To reduce hard parsing, bind variables should be used:

```
SELECT * FROM employees WHERE emp_id = :id;
```
### Components of Optimizer
The optimizer internally works in three stages:

1. Query Transformer

The optimizer may rewrite the query into a more efficient form.

Example:
```
SELECT * FROM sales WHERE region_id = 10 OR prod_id = 11;
```
May be transformed into:
```
SELECT * FROM sales WHERE region_id = 10
UNION ALL
SELECT * FROM sales WHERE prod_id = 11;
```
2. Estimator

The estimator evaluates data using:
* Selectivity → how many rows match the condition
* Cardinality → number of rows returned
* Cost → resource usage estimation

Based on these values, the optimizer predicts the efficiency of each plan.

3. Plan Generator

The optimizer generates multiple execution plans and selects the one with the lowest cost.

### Why Queries Perform Bad

Even though the optimizer is intelligent, it can still generate inefficient plans due to:
* Incorrect or stale statistics
* Initialization parameters
* SQL plan management
* Hints
* SQL profiles
* Session or user-level differences

### Optimizer Statistics

Statistics are information about database objects that help the optimizer make decisions.

They include details such as:
* Number of rows
* Data distribution
* Index information

**Why Optimizer Needs Statistics**

Statistics help the optimizer:
* Generate better execution plans
* Improve query performance
* Reduce execution cost
* Provide accurate cardinality

**Example (Understanding Statistics Impact)**

If a table actually contains 40,000 rows, but statistics show only 10,000 rows:
* Optimizer assumes less data
* Chooses inefficient execution plan
* Query performance degrades

After gathering correct statistics:
* Optimizer gets accurate data
* Generates better plan

**Types of Optimizer Statistics**
* Table statistics
* Column statistics
* Index statistics
* System statistics
* Extended statistics

**Where to Check Statistics**

Common views:
```
DBA_TAB_STATISTICS
DBA_TAB_COL_STATISTICS
DBA_IND_STATISTICS
```
### Gathering Statistics

Best practice is to use the DBMS_STATS package.

Example:
```
EXEC DBMS_STATS.GATHER_TABLE_STATS(
  ownname => 'SCOTT',
  tabname => 'EMP'
);
```
Statistics can be gathered at:
* Table level
* Index level
* Schema level
* Database level

Important Parameters
* CASCADE
* DEGREE
* ESTIMATE_PERCENT
* METHOD_OPT

> **Optimizer is the brain of query execution, and its decisions are directly influenced by the accuracy of statistics.**

## 02. Explain Plan & Execution Plan

Understanding how a query is executed is essential for performance tuning.

### Explain Plan

Explain plan is a prediction of how the optimizer will execute a query.  
It helps us understand the expected behavior of the optimizer before the query actually runs.

It is mainly used for analysis and tuning.

### Execution Plan

Execution plan represents the actual steps followed when the query is executed.  
It shows what really happened during execution.

Although we don’t directly “see” it like explain plan, it can be viewed using autotrace or DBMS_XPLAN.

**Key Difference**

- Explain Plan → predicted behavior  
- Execution Plan → actual behavior  

**Why We Use Explain Plan**

- To anticipate how the optimizer will execute a query  
- To check if full table scan is happening  
- To verify index usage  
- To analyze query performance  

**To Generate Explain Plan**

```
EXPLAIN PLAN FOR
select count(*) from employees;

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);
```
```
SQL> explain plan for select count(*) from employees;

Explained.

SQL> select * from table(DBMS_XPLAN.DISPLAY);

9 rows selected.

**Execution Plan**

Plan hash value: 2137789089

---

| Id | Operation | Name | Rows | Bytes | Cost (%CPU)| Time |

| 0 | SELECT STATEMENT | | 8168 | 32672 | 29 (0)| 00:00:01 |
| 1 | COLLECTION ITERATOR PICKLER FETCH| DISPLAY | 8168 | 32672 | 29 (0)| 00:00:01 |

**Statistics**
61  recursive calls
  0  db block gets
125  consistent gets
  0  physical reads
  0  redo size
   1183  bytes sent via SQL*Net to client
401  bytes received via SQL*Net from client
  2  SQL*Net roundtrips to/from client
  1  sorts (memory)
  0  sorts (disk)
  9  rows processed
```
**Using AUTOTRACE**
```
SET AUTOTRACE ON;
SELECT * FROM employees WHERE emp_id = 49;
```
Options:
```
SET AUTOTRACE ON EXPLAIN;
SET AUTOTRACE TRACEONLY;
```
> **Explain plan is used to anticipate how a query will run,
while execution plan reflects how it actually ran.**

## 03. Concept of Stale Stats and Gather Stats 

The optimizer depends on statistics to decide how a query should be executed.  
If these statistics are not accurate, the optimizer may choose a poor execution plan.

### What are Statistics

Statistics are information about database objects such as tables and indexes.

They include details like:

- number of rows  
- data distribution  
- storage information  

This data helps the optimizer understand how much data it is working with.

### What are Stale Statistics

Statistics become stale when the data in a table changes but the statistics are not updated.

In such cases, the optimizer still uses old information, which can lead to incorrect decisions.

**Why Stale Stats are a Problem**

If statistics are outdated:

- optimizer gets wrong data assumptions  
- execution plan becomes inefficient  
- query performance degrades  

Example:

If actual rows = 40,000 but stats show 10,000,  
optimizer will generate a plan based on incorrect data.

For Checking Statistics:
```
SELECT owner, table_name, num_rows, last_analyzed, stale_stats
FROM dba_tab_statistics
WHERE owner = 'DANIEL'
AND table_name = 'EMPLOYEES';
```
### Gathering Statistics:
```
EXEC DBMS_STATS.GATHER_TABLE_STATS(
  ownname => 'DANIEL',
  tabname => 'EMPLOYEES'
);
```
**This updates the statistics so the optimizer can make better decisions.**

### Practical Understanding

After inserting data into a table, statistics may not be updated automatically.
This can cause the optimizer to generate inefficient execution plans.

After gathering statistics, values like num_rows and last_analyzed get updated,
and performance improves.

### Practical steps: 
> Stale statistics mislead the optimizer and cause slow queries.
> Regularly gathering statistics ensures optimal query performance.

```
USERNAME	     ACCOUNT_STATUS		      PROFILE

---

DANIEL		     OPEN			      DEFAULT

SQL> conn daniel/oracle;
Connected.
SQL>
SQL> show user;
USER is "DANIEL"
SQL>
SQL> CREATE TABLE employees (
emp_id NUMBER,
emp_name VARCHAR2(50),
salary NUMBER,
department VARCHAR2(30)
);  2    3    4    5    6

Table created.

SQL> INSERT INTO employees
SELECT
LEVEL,
'Employee_' || LEVEL,
ROUND(DBMS_RANDOM.VALUE(20000,50000)),
CASE MOD(LEVEL,3)
WHEN 0 THEN 'HR'
WHEN 1 THEN 'IT'
ELSE 'Finance'
END
FROM dual
CONNECT BY LEVEL <= 100;

COMMIT;  2    3    4    5    6    7    8    9   10   11   12

100 rows created.

SQL>
SQL> select count(*) from employees;

**COUNT(*)**

   100

SQL> col owner for a20
SQL> col table_name for a30
SQL> SELECT owner,
table_name,
num_rows,
blocks,
last_analyzed
FROM dba_tab_statistics
WHERE owner = 'DANIEL'
AND table_name = 'EMPLOYEES';  2    3    4    5    6    7    8

OWNER		     TABLE_NAME 		      NUM_ROWS	   BLOCKS LAST_ANAL

---

DANIEL		     EMPLOYEES

SQL> exec DBMS_STATS.GATHER_TABLE_STATS (ownname=> 'DANIEL' , tabname=> 'EMPLOYEES') ;

PL/SQL procedure successfully completed.

SQL> SELECT owner,
table_name,
num_rows,
blocks,
last_analyzed,
stale_stats
FROM dba_tab_statistics
WHERE owner = 'DANIEL'
AND table_name = 'EMPLOYEES';  2    3    4    5    6    7    8    9

OWNER		     TABLE_NAME 		      NUM_ROWS	   BLOCKS LAST_ANAL STALE_S

---

DANIEL		     EMPLOYEES				   100		5 15-MAR-26 NO
```