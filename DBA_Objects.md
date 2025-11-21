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

## Indexes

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