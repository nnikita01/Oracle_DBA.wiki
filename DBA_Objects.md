## Database Link (DBLINK)

A **Database Link** enables connectivity between two separate Oracle Databases.
It allows SQL statements on one database to access objects in another.

**Components Required**
* Listener configured on remote DB
* TNS entry configured on local DB
* User credentials on remote DB

**Types of DB Links**

1. **Private DB Link**

> Accessible only by creator.
```
CREATE DATABASE LINK <dblinkname>
CONNECT TO <username> IDENTIFIED BY <password>
USING 'tnsname';
```

2. **Public DB Link**

> Accessible by all users.
```
CREATE PUBLIC DATABASE LINK <dblinkname>
CONNECT TO <username> IDENTIFIED BY <password>
USING 'tnsname';
```

**Testing DBLINK**

```
SELECT SYSDATE FROM dual;

SELECT SYSDATE FROM dual@dblink;

SELECT * FROM scott.emp@dblink;
```
## Synonym

A synonym is an alias name given to a database object.
It helps simplify object names and hide schema details from users.

**Purpose**
* Easy access to objects
* Hides owner name
* Security abstraction
* Required in applications and DBLINK usage
* Avoid writing long schema names

**Types of Synonyms**

**1. Private Synonym**
* Exists only in the creator’s schema
* Only that user can access it directly
* Others must use: owner_name.synonym_name

**Syntax with Example:**
```
CREATE SYNONYM emp1 FOR scott.emp;
```

* other who uses can:
```
select * from scott.emp1;
```

**2. Public Synonym**
* Accessible by all users
* Created by a privileged user (SYS/DBA)

**Syntax with Example:**
```
CREATE PUBLIC SYNONYM emp FOR scott.emp;
```

* to use:
```
SELECT * FROM emp;
```

**View for Synonyms** 
`dba_synonyms`

## Views

A view is a **virtual table** that displays data from one or more base tables.
A view does not store data, it only stores the query.

**Syntax with Example:**
```
CREATE VIEW emp_v AS
SELECT empno, ename, sal FROM emp;
```

**Characteristics**
* Depends on base table
* Does not store data
* If base table changes → view changes
* DML (insert/update/delete) on view affects the base table
* Dropping base table → view becomes INVALID

**Check View Definition**
```
SELECT owner, view_name, text 
FROM dba_views 
WHERE view_name='EMP_V';
```

**Check View Status**
```
SELECT object_name, status 
FROM dba_objects 
WHERE object_name='EMP_V';
```
**How View Becomes INVALID**

> Any structural change in base table:
```
ALTER TABLE emp MODIFY ename VARCHAR2(20);
```
_View status becomes INVALID._

**Fix Invalid Views**

> Run recompilation script:
```
@?/rdbms/admin/utlrp.sql
```
_Check again → status becomes VALID._

## Indexes - Part 1

Indexes make searching faster.

Just like an index page in a book.

_Without index_ → full table scan

_With index_ → fast lookup

**Why Index Needed?**

* Speed up SELECT queries
* Reduce disk I/O
* Avoid scanning the whole table
* Improve performance of WHERE, JOIN, ORDER BY queries

**When Does Index Get Created Automatically?**

When we create:
```
PRIMARY KEY  
UNIQUE KEY  
```
* Oracle automatically creates a UNIQUE index.
* Otherwise, we must create it manually.

**Types of Indexes**

**1. B-Tree Index (Balanced Tree Index)**

Best for:

* Highly unique columns
* Low repetition
* Examples:
  * Emp ID
  * Aadhaar number
  * Roll numbers
  * Phone numbers

Properties:
* Fast for equality searches
* Fast for range searches

**2. Bitmap Index**

Best for:

* Low cardinality (high repetition)
* Examples:
  * Gender (M/F)
  * Age groups
  * Status (Active/Inactive)
  * YES/NO columns

Properties:

* Used in Data Warehousing
* Not good for OLTP (lots of DML)

**Check ROWID (Internal Address)**
```
SELECT ROWID, empno FROM emp;
```
> ROWID helps Oracle locate rows directly → index points to ROWID.

## Indexes - Part 2

**1. What's B-Tree Index?**

A **B-Tree (Balanced Tree)** index is the most commonly used index in Oracle.
It works best when the column has unique or almost unique values.

Examples:

Roll number, employee ID, Aadhaar number, mobile number, invoice number etc.

> How it works:
> B-Tree index arranges values like a balanced tree:
> * If the searched value is less → goes to left branch
> * If it is greater → goes to right branch
> * Oracle avoids scanning all rows — it jumps directly to the value

> So searching becomes FAST.

* **Creating a B-Tree Index**
```
create index <index_name>
on table_name (column_name);
```
**Example:**
```
create index ind_sha100_roll
on sha100(roll);
```
**2. What's Bitmap Index?**

**Bitmap index** is used when a column has very few (repeated) values.

Examples:

•Gender (M/F)

•Department (HR, IT, SALES)

•Marital status

•Boolean columns (Y/N)

> Bitmap indexes store values in the form of bits (0/1).
> They are great for read-heavy data warehouses.

* **Creating a Bitmap Index**
```
create bitmap index ind_sha100_gender
on sha100(gender);
```
**3. Index Scan vs Full Table Scan**

**Index Scan**

Oracle uses this when the WHERE condition matches the indexed column.

**Example:**
```
SELECT * FROM sha100 WHERE roll = 52;
```
_If roll has an index → Oracle performs Index Scan._

> This is fast because Oracle directly jumps to the row using the index → fewer blocks read → less CPU & I/O.

**Full Table Scan**

When Oracle reads every row in the table.

Happens when:
* No index exists
* The column in WHERE clause is not indexed
* Query returns a large % of the table
* Bitmap index not suitable for that condition

**Example:**
```
SELECT * FROM sha100 WHERE gender = 'M';
```
_If only roll has index → Oracle will Full Scan because gender is not indexed._

**4. How to check if Oracle used Index Scan or Full Scan**

Enable autotrace:
```
SET AUTOTRACE ON;
SET TIME ON;
SET TIMING ON;
```
Then run queries. Oracle will show:
* INDEX RANGE SCAN
* TABLE FULL SCAN
* INDEX UNIQUE SCAN
Based on your query.

**5. Who can create Indexes?**

Indexes are created on tables inside a schema.
So:
* SYS cannot create index on SCOTT tables
* Only the owner of the table or a user with privileges can create it.

> Example:
> SCOTT can create index on SCOTT table.

**6. Example(as SCOTT user)**

* Create table
```
CREATE TABLE sha100(
    roll NUMBER(6),
    ename VARCHAR2(6),
    sal NUMBER(10),
    gender VARCHAR2(4)
);
```
* Insert data
```
INSERT INTO sha100 VALUES (&roll, '&ename', &sal, '&gender');
COMMIT;
```
* Create B-Tree index
```
CREATE INDEX ind_sha100_roll
ON sha100(roll);
```
* Query using index:
```
SELECT * FROM sha100 WHERE roll = 52;
```
_Oracle will do index scan._

* Create Bitmap index
```
CREATE BITMAP INDEX ind_sha100_m
ON sha100(gender);
```
* Query:
```
SELECT * FROM sha100 WHERE gender = 'M';
```
_Oracle will use bitmap index._

**7. View to check Indexes**

```
SELECT * FROM **dba_indexes** WHERE table_name = 'SHA100';
```