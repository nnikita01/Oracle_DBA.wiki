SQL Tuning Advisor is used to analyze slow-running or resource-intensive SQL queries and provide recommendations to improve performance.

It helps resolve:
* Application slowness
* Long-running queries
* Inefficient execution plans

The advisor suggests improvements like:
* Statistics gathering
* Index creation
* SQL Profiles
* SQL Plan Baselines

**Script Location**

The SQL Tuning Advisor report script is available at:
`$ORACLE_HOME/rdbms/admin/sqltrpt.sql`

<img width="1440" height="144" alt="Screenshot 2026-03-25 at 4 43 29 PM" src="https://github.com/user-attachments/assets/d3de418d-4c34-426d-a1b6-dbc3f5f8d953" />

### Running Automatic SQL Tuning Report
**Step 1: Connect to Database**

**Step 2: Run Script**

<img width="1440" height="763" alt="Screenshot 2026-03-25 at 4 49 18 PM" src="https://github.com/user-attachments/assets/d98917f9-d5d2-4db7-8b1c-c6d2a97f174a" />

> It will:
> * Ask for SQL_ID
> * Analyze query from cursor cache
> * Generate tuning report

**Limitation of Automatic Approach**

* Only analyzes top expensive queries
* Problematic query may not appear in top list
* Sometimes no recommendations generated

> **Hence, we use Manual SQL Tuning Advisor**

### Manual SQL Tuning Advisor (Practical Approach)

**Step 1: Create a Scenario**

<img width="1440" height="566" alt="Screenshot 2026-03-25 at 5 01 46 PM" src="https://github.com/user-attachments/assets/a46da2ef-ffdc-46f1-ada7-cfdbc920f028" />

**Step 2: Ran a Query**

<img width="1440" height="186" alt="Screenshot 2026-03-25 at 5 03 56 PM" src="https://github.com/user-attachments/assets/a1e1f5f2-16c3-402e-b37a-7869dbe3f078" />

**Step 3: Get SQL_ID**

<img width="1440" height="186" alt="Screenshot 2026-03-25 at 5 05 04 PM" src="https://github.com/user-attachments/assets/190191dc-9e0b-453c-b602-5237264176a3" />

<img width="1440" height="465" alt="Screenshot 2026-03-25 at 5 06 34 PM" src="https://github.com/user-attachments/assets/487f2d83-8112-46f1-87d1-76ba041c5295" />

**Step 4: Create Tuning Task**

<img width="1440" height="255" alt="Screenshot 2026-03-25 at 5 18 06 PM" src="https://github.com/user-attachments/assets/7b93f530-9eae-4eb9-aaa9-01260a139beb" />

**Step 5: Check Task Status**

<img width="1440" height="292" alt="Screenshot 2026-03-25 at 5 22 25 PM" src="https://github.com/user-attachments/assets/74199748-1b1a-4d62-9638-18b769cf511b" />

> * It says **INITIAL**.

**Step 6: Execute Tuning Task**

<img width="1440" height="131" alt="Screenshot 2026-03-25 at 5 29 13 PM" src="https://github.com/user-attachments/assets/eaf9cd73-0b1c-45a8-bda2-a2dd66a10950" />

**Step 7: Validate Execution**

<img width="1440" height="295" alt="Screenshot 2026-03-25 at 5 30 17 PM" src="https://github.com/user-attachments/assets/0dadf81c-e191-45cc-a943-7cda59e1cea7" />

> * Now the status says **COMPLETED**.

**Step 8: Generate SQL Tuning Report**

<img width="1440" height="869" alt="Screenshot 2026-03-25 at 5 34 57 PM" src="https://github.com/user-attachments/assets/b6c62d38-a79b-47a8-aa03-78e7b34e5ffd" />

<img width="1440" height="869" alt="Screenshot 2026-03-25 at 5 35 32 PM" src="https://github.com/user-attachments/assets/c1383ae4-5904-4791-b5af-c478f5f572ce" />

<img width="1440" height="869" alt="Screenshot 2026-03-25 at 5 36 46 PM" src="https://github.com/user-attachments/assets/75091acc-2f33-45a1-a908-d2a0cfd55219" />

### 1. Statistics Finding

**Issue:**

* Table DANNY.SHA_TABLE was not analyzed

**Recommendation:**
```
execute dbms_stats.gather_table_stats(ownname => 'DANNY', tabname => 'SHA_TABLE', estimate_percent => DBMS_STATS.AUTO_SAMPLE_SIZE, method_opt => 'FOR ALL COLUMNS SIZE AUTO');
```
### 2. Index Finding

**Issue:**

* Query is doing FULL TABLE SCAN

**Recommendation:**
```
create index DANNY.IDX$$_00370001 on DANNY.SHA_TABLE("ID");
```
<img width="1440" height="235" alt="Screenshot 2026-03-25 at 5 53 10 PM" src="https://github.com/user-attachments/assets/c3e0c80c-5ace-4703-9147-b6a219d1f0bd" />

**Step 9: Re-run Process**

<img width="1440" height="865" alt="Screenshot 2026-03-25 at 5 57 29 PM" src="https://github.com/user-attachments/assets/244c0ad4-899c-4094-a865-216d5a02ba76" />

Important:
* Old tuning task uses old data
* Must recreate task after stats gathering, and creating index

**Step 9.1: Drop Old Tuning Task**

<img width="1440" height="116" alt="Screenshot 2026-03-25 at 6 01 49 PM" src="https://github.com/user-attachments/assets/c5e590aa-99d1-4e4f-b7da-650dd8e43026" />

**Step 9.2: Recreate Tuning Task**

<img width="1440" height="259" alt="Screenshot 2026-03-25 at 6 02 33 PM" src="https://github.com/user-attachments/assets/468ed176-de94-4bee-ab41-3f026d4b0e0a" />

**Step 9.3: Execute Tuning Task**

<img width="1440" height="114" alt="Screenshot 2026-03-25 at 6 05 28 PM" src="https://github.com/user-attachments/assets/9b02158e-c07e-4795-809f-ee50139b4939" />

**Validate:**

<img width="1440" height="284" alt="Screenshot 2026-03-25 at 6 06 58 PM" src="https://github.com/user-attachments/assets/f4750e38-9d7e-4259-917d-975c0d8844e5" />

**Step 9.4: Generate Updated Report**

<img width="1440" height="862" alt="Screenshot 2026-03-25 at 6 08 54 PM" src="https://github.com/user-attachments/assets/4a21783b-cb44-4aec-9add-67f376d4d105" />
<img width="1440" height="862" alt="Screenshot 2026-03-25 at 6 09 08 PM" src="https://github.com/user-attachments/assets/f07ec0b7-c035-47a1-ac3f-f90ce7dbaa23" />
<img width="1440" height="862" alt="Screenshot 2026-03-25 at 6 09 26 PM" src="https://github.com/user-attachments/assets/69ef5b0b-b4f2-4d88-9c3c-a623d8df518f" />

### Findings
1. Statistics Issue Resolved
2. Index Successfully Used

Alternative Plan Finding
* Advisor found multiple execution plans
* Current plan is already optimized
* Suggests possibility of creating SQL Plan Baseline

<img width="1440" height="96" alt="Screenshot 2026-03-25 at 6 20 01 PM" src="https://github.com/user-attachments/assets/e24987a1-6044-4cb4-ace6-36d9e4d1a25e" />

1. again drop
2. create tuning task
3. execute
4. generate report

<img width="1440" height="853" alt="Screenshot 2026-03-25 at 6 30 52 PM" src="https://github.com/user-attachments/assets/275240c0-7da1-48da-8d1d-e09190d7af39" />

### Findings

1. Statistics Issue Resolved
2. Index Successfully Used
3. Created a Plan Baseline

Another Finding is:
* Create a SQL Profile 

<img width="1440" height="116" alt="Screenshot 2026-03-25 at 6 33 35 PM" src="https://github.com/user-attachments/assets/eafb060a-e721-4cd7-8ce8-665f9a84f80d" />

<img width="1440" height="817" alt="Screenshot 2026-03-25 at 6 35 56 PM" src="https://github.com/user-attachments/assets/37452651-51c9-4cda-ba4e-5eca8c94d326" />

**Agian its asking to create Plan baseline**
<img width="1440" height="817" alt="Screenshot 2026-03-25 at 6 36 35 PM" src="https://github.com/user-attachments/assets/1b0de3d0-8a80-4bf6-a08a-77d290738967" />

Why because query has been ran for a single time, we need to run it two to three times then only the optimizer will know abput the actual stats, so:
* Drop the tuning task
* Run the query
* Create the tuning task again
* Execute it 
* then Generate the Report

<img width="1440" height="520" alt="Screenshot 2026-03-25 at 6 48 43 PM" src="https://github.com/user-attachments/assets/d387961e-37dd-4fe6-9a79-049f203f0c98" />

> **Now,SQL Tuning Advisor has NO CRITICAL FINDINGS**

