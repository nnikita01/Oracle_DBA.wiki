### SQL Assignments 1. 

1. Select all columns from the EMPLOYEES table.

`select * from employees;`

<img width="1440" height="859" alt="Screenshot 2025-08-07 at 10 52 46 PM" src="https://github.com/user-attachments/assets/9fbed8e5-f64e-4fb0-9158-62948bc04145" />

<img width="1440" height="859" alt="Screenshot 2025-08-07 at 10 53 02 PM" src="https://github.com/user-attachments/assets/ae16a24f-9160-4326-9796-5297d905077f" />

<img width="1440" height="859" alt="Screenshot 2025-08-07 at 10 53 21 PM" src="https://github.com/user-attachments/assets/62e096e5-4ea1-439b-9270-9a078ca8eaf1" />

2. Retrieve the first and last names of all employees.

`select first_name, last_name from employees;`

<img width="1440" height="859" alt="Screenshot 2025-08-07 at 10 55 41 PM" src="https://github.com/user-attachments/assets/88d3ea80-964c-4aa1-a757-b37d84818353" />

<img width="1440" height="859" alt="Screenshot 2025-08-07 at 10 55 58 PM" src="https://github.com/user-attachments/assets/1ff83ae3-6f83-4856-ac6f-b2c058f8682c" />

3. Show all employees whose salary greater then 4000 or less then 14000.

`select * from employees where salary >4000 and salary <14000;`

<img width="1440" height="841" alt="Screenshot 2025-08-23 at 10 50 12 PM" src="https://github.com/user-attachments/assets/cd4f79d9-2e86-46b5-bbbf-a08ea282429f" />

<img width="1440" height="841" alt="Screenshot 2025-08-23 at 10 50 40 PM" src="https://github.com/user-attachments/assets/c40fba85-814d-4c04-b39e-98bdbd02cc46" />

<img width="1440" height="856" alt="Screenshot 2025-08-23 at 10 51 10 PM" src="https://github.com/user-attachments/assets/81318344-ece5-41b8-8b4d-37ea653c5536" />

4. List employees whose salary is greater than 5000.

`select employee_id, first_name, salary from employees where salary >5000;`

<img width="1440" height="856" alt="Screenshot 2025-08-23 at 10 53 50 PM" src="https://github.com/user-attachments/assets/7a337086-7032-4736-8121-d17613272da6" />

<img width="1440" height="856" alt="Screenshot 2025-08-23 at 10 54 00 PM" src="https://github.com/user-attachments/assets/7f97351b-b3cd-4ab5-bbbd-75e269c8f6e0" />


5. Find employees who work in department 90.

`select employee_id, first_name, salary, department_id from employees where department_id =90;`

<img width="1071" height="165" alt="Screenshot 2025-08-23 at 10 55 29 PM" src="https://github.com/user-attachments/assets/90d414d7-5c5b-43e8-8e67-603fa6c7c483" />

6. Display employees whose job_id is 'MAN'. 

` select employee_id,first_name,salary,department_id,job_id from employees where job_id like '%MAN%';`

<img width="1166" height="408" alt="Screenshot 2025-08-23 at 11 00 04 PM" src="https://github.com/user-attachments/assets/1b198e9c-b546-4f50-968f-b6a9f20f262b" />

7. List employees without department .
`select employee_id, first_name, department_id from employees where department_id is null;`

<img width="1319" height="140" alt="Screenshot 2025-08-23 at 11 02 33 PM" src="https://github.com/user-attachments/assets/8cd8cdd2-74d1-4b1c-8ef6-1df7563ae0bc" />

8. Show employees with a commission percentage.

` select employee_id,first_name, commission_pct from employees where commission_pct is not null;`

<img width="1440" height="856" alt="Screenshot 2025-08-23 at 11 04 17 PM" src="https://github.com/user-attachments/assets/5248cc08-1ddc-4dab-9f7a-78c5674f7446" />

<img width="1440" height="856" alt="Screenshot 2025-08-23 at 11 04 28 PM" src="https://github.com/user-attachments/assets/dd2c31fb-6234-4b1a-800d-a4d56eb27862" />

9. Get employees without a manager.

`select employee_id,first_name,manager_id from employees where manager_id is null;`

<img width="1440" height="143" alt="Screenshot 2025-08-23 at 11 05 52 PM" src="https://github.com/user-attachments/assets/faa0e86a-0691-4e40-b053-dd4b3b450d22" />


10. Retrieve employee names and salaries, PF 10% of salary, HRA 12% of Salary and Total Salary = Salary +HRA-PF.

` select employee_id,first_name,salary, salary * 0.1 "PF", salary * .12 "HRA", (salary + (salary * .12) - (salary * 0.1)) "Total Salary" from employees;`

<img width="1440" height="856" alt="Screenshot 2025-08-23 at 11 13 26 PM" src="https://github.com/user-attachments/assets/e60f82bf-af20-48e3-aebb-bf5ee39e5e2a" />

<img width="1440" height="856" alt="Screenshot 2025-08-23 at 11 14 09 PM" src="https://github.com/user-attachments/assets/086b93fc-c78f-454d-a198-32098356681e" />

Explaination:
	•	PF = 10% of salary → salary * 0.10
	•	HRA = 12% of salary → salary * 0.12
	•	Total Salary = salary + HRA - PF

11. Select the employees whose last name start with ‘L’

` select employee_id, first_name, last_name from employees where last_name like 'L%';`

<img width="1440" height="245" alt="Screenshot 2025-08-23 at 11 17 17 PM" src="https://github.com/user-attachments/assets/7ea291d0-f04c-4a2b-81b7-2b1c1a61da5d" />

12. Select job IDs from employees table.

`select job_id from employees;`

<img width="1440" height="857" alt="Screenshot 2025-08-23 at 11 19 35 PM" src="https://github.com/user-attachments/assets/644775ad-e30f-48be-b976-b93cef3d41ca" />

<img width="1440" height="857" alt="Screenshot 2025-08-23 at 11 19 51 PM" src="https://github.com/user-attachments/assets/e75bfec5-22ba-4e77-b00e-f6dda098e37b" />

13. Find the employees in department 50.

`select employee_id,first_name,salary,department_id from employees where department_id =50;`

<img width="1440" height="857" alt="Screenshot 2025-08-23 at 11 21 34 PM" src="https://github.com/user-attachments/assets/df96a2c1-d7fa-4d65-8da1-016091724767" />

14. List employees with first names starting with 'A'.

`select employee_id,first_name from employees where first_name like 'A%';`

<img width="1440" height="351" alt="Screenshot 2025-08-23 at 11 23 05 PM" src="https://github.com/user-attachments/assets/313b5759-2b01-4fe1-a306-fc957e4756bf" />

15. Find employees whose names contain the letter 'e'. 

`select employee_id, first_name || ' ' || last_name "Full Name" from employees where first_name like '%e%' or last_name like '%e%';`

<img width="1440" height="856" alt="Screenshot 2025-08-23 at 11 26 58 PM" src="https://github.com/user-attachments/assets/541a0ea4-f753-470b-92c2-494a0e565b6a" />

16. Display employees having First Name start with ‘P’ and working in department 80.

`select employee_id,first_name,department_id from employees where first_name like 'P%' and department_id =80;`

<img width="1173" height="184" alt="Screenshot 2025-08-23 at 11 30 12 PM" src="https://github.com/user-attachments/assets/68c9110b-e3ea-4b6e-8179-7a2af2a7b5e0" />

17. Show the full name (first + last name) of each employee.

` select first_name || ' ' || last_name "Full Name" from employees;`

<img width="1440" height="856" alt="Screenshot 2025-08-23 at 11 32 24 PM" src="https://github.com/user-attachments/assets/363f2f21-1098-49ea-822d-1a63e0d15c18" />

<img width="1440" height="856" alt="Screenshot 2025-08-23 at 11 33 04 PM" src="https://github.com/user-attachments/assets/4c26c676-2a9d-450b-b0a0-1421bedb3bae" />

18. List employees where the salary is between 3000 and 6000.

`select employee_id,first_name,salary from employees where salary >3000 and salary <6000;`

<img width="1440" height="856" alt="Screenshot 2025-08-23 at 11 41 03 PM" src="https://github.com/user-attachments/assets/6fd03303-1d31-4f15-a723-4d128eb73a01" />

19. Show the employee’s first name who receive a commission.

`select employee_id,first_name "Employee First Name", commission_pct from employees where commission_pct is not null;`

<img width="1440" height="856" alt="Screenshot 2025-08-23 at 11 46 29 PM" src="https://github.com/user-attachments/assets/f6e2d3b6-e0fc-41c3-bf89-a17bd974dc3d" />

<img width="1437" height="145" alt="Screenshot 2025-08-23 at 11 47 26 PM" src="https://github.com/user-attachments/assets/83b7c057-d262-4544-9894-d6436e327330" />

20. List employees who don’t receive a commission.

` select employee_id,first_name,commission_pct from employees where commission_pct is null;`

<img width="1440" height="856" alt="Screenshot 2025-08-23 at 11 49 23 PM" src="https://github.com/user-attachments/assets/63d68c86-0ee1-42c6-ad30-2a785635f4d7" />

<img width="1440" height="856" alt="Screenshot 2025-08-23 at 11 49 38 PM" src="https://github.com/user-attachments/assets/8e999cc9-0554-48b7-a885-a0905013d4d4" />

***

### SQL Assignments 2.1.

1. Display the first name in uppercase for all employees.

`select employee_id, upper(first_name) from employees;`

<img width="1440" height="856" alt="Screenshot 2025-08-23 at 11 53 34 PM" src="https://github.com/user-attachments/assets/f8589f95-1374-46b1-b0cf-55f351990abd" />

2.Show the last name in lowercase for all employees whose salary is greater than 10000.

`select employee_id, last_name, lower(last_name), salary from employees where salary >10000;`

<img width="1440" height="503" alt="Screenshot 2025-08-23 at 11 56 05 PM" src="https://github.com/user-attachments/assets/d5ba2ccf-649f-4dc6-b8a6-b63403b4d060" />

3.Display employee full names in the format LAST_NAME, First_Name.

`select employee_id, last_name || ' ' || first_name "Full Name" from employees;`

<img width="1440" height="856" alt="Screenshot 2025-08-23 at 11 58 38 PM" src="https://github.com/user-attachments/assets/c232eb48-5c28-44f4-9824-ccd788e00328" />

<img width="1440" height="856" alt="Screenshot 2025-08-23 at 11 59 17 PM" src="https://github.com/user-attachments/assets/684a446d-1cf1-427f-a654-e8782fd27c21" />

4.Extract the first 4 characters of each employee's first name.

`select employee_id, first_name, substr(first_name,1,4) from employees;`

<img width="1440" height="856" alt="Screenshot 2025-08-24 at 12 07 49 AM" src="https://github.com/user-attachments/assets/3d95f9b0-c721-4dfe-867d-888eb40dbd8f" />

<img width="1440" height="856" alt="Screenshot 2025-08-24 at 12 08 01 AM" src="https://github.com/user-attachments/assets/f58ad1f1-86ba-4fb8-aebc-50ddf256e9f1" />


5.Show the length of each employee's email address.

`select employee_id,first_name,email,length(email) from employees;`

<img width="1440" height="856" alt="Screenshot 2025-08-24 at 12 09 39 AM" src="https://github.com/user-attachments/assets/8e8e3ce1-abd6-4a22-aceb-095f943c89b6" />

<img width="1440" height="856" alt="Screenshot 2025-08-24 at 12 10 24 AM" src="https://github.com/user-attachments/assets/e30044f5-e402-461f-94f6-003e9fd31829" />

6.Find employees whose first name ends with ‘n’.

`select employee_id, first_name from employees where first_name like '_%n';`

<img width="1440" height="599" alt="Screenshot 2025-08-24 at 12 11 59 AM" src="https://github.com/user-attachments/assets/fe5fc3af-cd4d-42fb-a50e-188774c1b633" />

7.Find the total number of employees in the Employee Table.

`select count(employee_id) from employees;`

<img width="1440" height="166" alt="Screenshot 2025-08-24 at 12 14 14 AM" src="https://github.com/user-attachments/assets/dc8fc375-34c1-4475-92aa-eefd65731091" />

8.Find the highest salary in the Employee Table.

`select max(salary) from employees;`

<img width="1440" height="166" alt="Screenshot 2025-08-24 at 12 15 41 AM" src="https://github.com/user-attachments/assets/470f8412-0234-489d-aa4a-94f8a65987ab" />

9.Find the lowest salary in the Employee Table.

`select min(salary) from employees;`

<img width="1440" height="166" alt="Screenshot 2025-08-24 at 12 16 54 AM" src="https://github.com/user-attachments/assets/b83880bd-89be-4270-af86-e3ebb6bd413f" />

10.Display the total salary paid to all employees.

`select sum(salary) from employees;`

<img width="1440" height="166" alt="Screenshot 2025-08-24 at 12 18 47 AM" src="https://github.com/user-attachments/assets/5b7a50ab-ed01-413b-a433-c67fb88d2f27" />

11. Find the average salary in the Employees table

`select avg(salary) from employees;`

<img width="1440" height="166" alt="Screenshot 2025-08-24 at 12 19 33 AM" src="https://github.com/user-attachments/assets/a6ce5328-b6c5-41f8-a0df-0576bcf77901" />

12. Count how many employees have commission percentages recorded.

` select count(commission_pct) from employees;`

<img width="819" height="479" alt="Screenshot 2025-08-11 at 6 54 48 AM" src="https://github.com/user-attachments/assets/26a40a55-8e26-40cc-ad91-02d0c7581bd6" />

13.Find the number of distinct job IDs in the Employees table.

` select count(commission_pct) from employees;`

<img width="1163" height="851" alt="Screenshot 2025-08-12 at 5 24 32 PM" src="https://github.com/user-attachments/assets/3a6af7f9-5610-48a7-955b-62c93c06f14a" />

14. Display the total number of departments in the Departments table.

`select count(department_id) from departments;`

<img width="1435" height="184" alt="Screenshot 2025-08-24 at 12 24 33 AM" src="https://github.com/user-attachments/assets/b143d40f-247b-4651-8dd0-ab5088dd5aa0" />

15.Find the sum of all salaries for department 50.

` select sum(salary) from employees where department_id =50;`

<img width="819" height="479" alt="Screenshot 2025-08-11 at 6 59 28 AM" src="https://github.com/user-attachments/assets/0091808e-4d33-4ab3-ae82-70a55d6c479e" />

***
### SQL Assignments 2.2.

1. Count the total number of employees.

`select count(employee_id) from employees;`

<img width="1440" height="166" alt="Screenshot 2025-08-24 at 2 50 23 PM" src="https://github.com/user-attachments/assets/3d4d2651-2dff-4db7-be20-1957dff15d33" />

2. Get the average salary of all employees.

`select avg(salary) from employees;`

<img width="1440" height="166" alt="Screenshot 2025-08-24 at 2 51 29 PM" src="https://github.com/user-attachments/assets/b92bafab-d671-4aa1-9c9b-87c3be1cdcd2" />

3. Find the maximum salary in the company.

`select max(salary) from employees;`

<img width="1440" height="166" alt="Screenshot 2025-08-24 at 2 52 44 PM" src="https://github.com/user-attachments/assets/b009e451-f8e7-46b8-b8e1-6329db0923b4" />

4. Get the minimum salary in department 80.

`select min(salary) from employees where department_id =80;`

<img width="1440" height="166" alt="Screenshot 2025-08-24 at 2 56 47 PM" src="https://github.com/user-attachments/assets/eab8bc43-a677-4fff-b9b8-be1ce070b836" />

5. Get total salary paid by each departments.

`select sum(salary), department_id from employees group by department_id;`

<img width="1440" height="455" alt="Screenshot 2025-08-24 at 2 58 45 PM" src="https://github.com/user-attachments/assets/bb2205d8-ae77-45c2-915d-39815fa793e0" />

6. Find number of employees per job title.

`select count(employee_id), job_id from employees group by job_id;`

<img width="1440" height="556" alt="Screenshot 2025-08-24 at 3 02 28 PM" src="https://github.com/user-attachments/assets/c474c3d4-fd07-4693-847d-871232174921" />

7. Get average salary per department.

`select avg(salary), department_id from employees group by department_id order by department_id asc;`

<img width="1440" height="482" alt="Screenshot 2025-08-24 at 3 05 40 PM" src="https://github.com/user-attachments/assets/0e2fd293-f7b3-442c-8e3e-6d19e8b81d5d" />

8. Show departments with more than 5 employees.

`select count(employee_id), department_id from employees group by department_id having count(employee_id) >5;`

<img width="1440" height="219" alt="Screenshot 2025-08-24 at 3 08 52 PM" src="https://github.com/user-attachments/assets/1dff2c44-9e42-483b-be4e-4d6eb7912d51" />

9. Count how many managers exist.

`select count(distinct(manager_id)) from employees where manager_id is not null;`

<img width="1440" height="159" alt="Screenshot 2025-08-24 at 3 18 43 PM" src="https://github.com/user-attachments/assets/e892fd50-f650-47ca-9f22-144aae741c9f" />

10. Get average commission percentage (excluding NULLs).

`select avg(commission_pct) from employees where commission_pct is not null;`

<img width="1440" height="159" alt="Screenshot 2025-08-24 at 3 21 05 PM" src="https://github.com/user-attachments/assets/f08d5803-0737-4a7a-b4ff-fc125d7a403d" />

11. Find job ID with highest average salary.

`select avg(salary), job_id from employees group by job_id order by avg(salary) desc;`
`because we need job_id with highest average salary we will use **order by desc** at the end of the query`

<img width="1440" height="598" alt="Screenshot 2025-08-24 at 3 26 53 PM" src="https://github.com/user-attachments/assets/bc236cc7-3a82-46af-b218-d37e89c3653d" />

12. Show job IDs with more than 3 employees.

`select count(employee_id), job_id from employees group by job_id having count(employee_id) >3;`

<img width="1440" height="329" alt="Screenshot 2025-08-24 at 3 31 32 PM" src="https://github.com/user-attachments/assets/a74fa421-fc88-4e4c-8a4d-a2466ee10d21" />

13. Display department-wise minimum and maximum salaries.

`select max(salary) "Max Salary", min(salary) "Min Salary", department_id from employees group by department_id order by department_id asc;`

<img width="1440" height="468" alt="Screenshot 2025-08-24 at 4 33 56 PM" src="https://github.com/user-attachments/assets/43b88524-1e62-4be0-a29e-21fa26a3bc9e" />

14. List the total number of departments.

`select count(distinct(department_id)) from employees;`

<img width="1440" height="161" alt="Screenshot 2025-08-24 at 4 36 34 PM" src="https://github.com/user-attachments/assets/c6a233d9-4c25-43a9-9521-138daa857d83" />

15. Find department with highest total salary paid.

`select sum(salary), department_id from employees group by department_id order by sum(salary) desc;`

<img width="1440" height="462" alt="Screenshot 2025-08-24 at 4 38 38 PM" src="https://github.com/user-attachments/assets/de7442a0-fde1-4e36-b7f9-31b93339cbbc" />

16. Get number of employees hired each year.



17. List departments where average salary > 5000.

`select avg(salary), department_id from employees group by department_id having avg(salary) >5000;`

<img width="1440" height="331" alt="Screenshot 2025-08-24 at 4 45 13 PM" src="https://github.com/user-attachments/assets/ca23d4ec-743f-4ffc-b6c4-c1f0557d05b3" />

18. Count employees with and without managers.



19. Find number of employees hired in each month.



20. Show employee count grouped by first letter of their last name.




***

### SQL Assignments 3.

1. Join EMPLOYEES with DEPARTMENTS to show department names.

`select e.employee_id, e.first_name, e.department_id, d.department_name from employees e inner join departments d on e.department_id = d.department_id`

<img width="1440" height="863" alt="Screenshot 2025-08-19 at 12 07 29 AM" src="https://github.com/user-attachments/assets/162bd6fe-5363-4040-b3a6-72ce4e080e08" />

<img width="1440" height="863" alt="Screenshot 2025-08-19 at 12 07 57 AM" src="https://github.com/user-attachments/assets/be15fdaa-c24e-4a6a-89a7-37327c662084" />


2. Display employees with their manager’s full name.

`select e.employee_id, e.first_name || ' ' || e.last_name "Employee Full Name", m.first_name || ' ' || m.last_name "Manager Full Name" from employees e inner join employees m on e.manager_id = m.employee_id;`

<img width="1440" height="874" alt="Screenshot 2025-08-24 at 5 49 15 PM" src="https://github.com/user-attachments/assets/61148458-ac73-46e9-a7cc-b30edaf26aaf" />

<img width="1440" height="874" alt="Screenshot 2025-08-24 at 5 50 07 PM" src="https://github.com/user-attachments/assets/ac536b75-33de-459b-8e70-46f334dfbf1f" />

3. Show employee names along with job titles from JOBS table.

`select e.employee_id, e.first_name || ' ' || e.last_name "Employee Names", e.job_id, j.job_title from employees e inner join jobs j
  on e.job_id = j.job_id`

<img width="1440" height="863" alt="Screenshot 2025-08-19 at 12 17 13 AM" src="https://github.com/user-attachments/assets/a2ee8f67-868f-4f74-831a-7e8252045c14" />

<img width="1440" height="863" alt="Screenshot 2025-08-19 at 12 17 28 AM" src="https://github.com/user-attachments/assets/fcdfc2f9-089f-4627-86d4-9f2bb1b2c30a" />

4. List employees along with department name and location.

`select e.employee_id,e.first_name,d.department_name,l.city from employees e left join departments d on e.department_id = d.department_id
 left join locations l on d.location_id = l.location_id order by employee_id`

<img width="1440" height="863" alt="Screenshot 2025-08-19 at 12 52 47 AM" src="https://github.com/user-attachments/assets/10114395-d92e-4b12-b53b-740816051271" />

<img width="1440" height="863" alt="Screenshot 2025-08-19 at 12 57 48 AM" src="https://github.com/user-attachments/assets/f84e8e43-067f-464a-b578-8acd00329add" />

5. Show employees and the names of their managers {self-join}.



6. Show employees in departments located in 'New York'.

`select e.employee_id,e.first_name,d.department_name,l.city from employees e inner join departments d on e.department_id = d.department_id
 inner join locations l on d.location_id = l.location_id where l.city like 'New York';`

<img width="1440" height="140" alt="Screenshot 2025-08-19 at 1 17 54 AM" src="https://github.com/user-attachments/assets/7d261a6c-89e3-4e6b-acf6-39a09659b296" />

7. List job title, employee name, and salary.

`select j.job_title, e.first_name || ' ' || e.last_name "Employee Name", e.salary from jobs j inner join employees e on j.job_id = e.job_id;`

<img width="1440" height="863" alt="Screenshot 2025-08-19 at 1 29 54 AM" src="https://github.com/user-attachments/assets/0481e3c0-74f3-4b1f-83b1-c32594d8b3be" />

<img width="1440" height="863" alt="Screenshot 2025-08-19 at 1 30 05 AM" src="https://github.com/user-attachments/assets/dfd89252-629b-4bc1-8c4b-bdb02b5fc0fd" />

8. Display departments with no employees.

`select e.employee_id, e.first_name "Employee Name", d.department_id, d.department_name from employees e full join departments d on         e.department_id = d.department_id where e.employee_id is null and e.first_name is null;`

<img width="1440" height="548" alt="Screenshot 2025-08-19 at 10 36 32 AM" src="https://github.com/user-attachments/assets/51ac2e17-f204-4756-b83b-0ad172932138" />

9. List all employees and their managers, including employees without managers.


10. Find the total salary by department and job title.

` select d.department_id, d.department_name, j.job_title, sum(e.salary) "Total Salary"
  from employees e inner join departments d on e.department_id = d.department_id
  inner join jobs j on e.job_id = j.job_id
  group by d.department_id, d.department_name, j.job_title
  order by d.department_id,j.job_title;`

<img width="1440" height="858" alt="Screenshot 2025-08-19 at 11 19 20 AM" src="https://github.com/user-attachments/assets/3c6d2a43-80b5-4306-8e84-5cc3bbdce29e" />

11. Get employees who work in the same department as 'Steven King'.

`select employee_id, first_name || ' ' || last_name "Full Name", department_id from employees where department_id
 = (select department_id from employees where first_name = 'Steven' and last_name = 'King');`

<img width="1439" height="231" alt="Screenshot 2025-08-19 at 1 30 48 PM" src="https://github.com/user-attachments/assets/c3869c3a-13a3-4994-926b-c174b595fe46" />


12. Find employees who have the same job title as their manager.

13. Show employees whose salary is more than their manager's.

` select e.employee_id, e.first_name, e.salary, e.manager_id, m.first_name "Manager Name", m.salary "Manager Salary" from employees e
  inner join employees m on e.manager_id = m.employee_id where e.salary > m.salary;`

<img width="1433" height="180" alt="Screenshot 2025-08-19 at 2 03 43 PM" src="https://github.com/user-attachments/assets/d823bd86-5201-47d8-8453-0795c9b30583" />

14. List employees who share the same hire date.

15. Show employees who don’t belong to any department.

`select e.employee_id, e.first_name "Employee Name", e.department_id, d.department_name from employees e left join departments d on e.department_id = d.department_id where d.department_id is null;`

<img width="1440" height="173" alt="Screenshot 2025-08-19 at 2 37 27 PM" src="https://github.com/user-attachments/assets/449b4735-3505-4d24-8db4-784ec00cff7d" />

16. Get job titles with no employees.

`select j.job_id, j.job_title, e.employee_id, e.first_name "Employee Name" from jobs j left join employees e on j.job_id = e.job_id
 where e.employee_id is null;`

<img width="1440" height="133" alt="Screenshot 2025-08-19 at 2 42 16 PM" src="https://github.com/user-attachments/assets/91fe63c6-ced1-44e5-af4c-193802d25fef" />

17. Display a list of departments and their employee count.

`select d.department_id,d.department_name,count(e.employee_id) from departments d left join employees e on d.department_id
  =e.department_id group by d.department_id,d.department_name order by d.department_id;`

<img width="1440" height="873" alt="Screenshot 2025-08-19 at 3 10 57 PM" src="https://github.com/user-attachments/assets/79aa391a-721f-46ac-a6ba-47afbab55cd9" />

18. List employees along with department name and job title.

`select e.employee_id,e.first_name,e.department_id,d.department_name,j.job_title from employees e inner join departments d on
 e.department_id=d.department_id
 inner join jobs j on e.job_id = j.job_id order by e.employee_id;`

<img width="1440" height="865" alt="Screenshot 2025-08-19 at 3 18 22 PM" src="https://github.com/user-attachments/assets/8308be61-e6bb-418f-8296-cfad0e21b9e6" />

<img width="1440" height="859" alt="Screenshot 2025-08-19 at 3 19 48 PM" src="https://github.com/user-attachments/assets/ce5d4946-99b7-44e9-b81e-1a7646a7eb9e" />

19. Display the name of the department for each employee.

`select e.employee_id, e.first_name, e.department_id, d.department_name from employees e left join departments d on e.department_id =       d.department_id;`

<img width="1440" height="859" alt="Screenshot 2025-08-19 at 3 33 00 PM" src="https://github.com/user-attachments/assets/837cdbfd-d4f9-4770-9851-00cfa5b617ef" />

<img width="1440" height="859" alt="Screenshot 2025-08-19 at 3 33 10 PM" src="https://github.com/user-attachments/assets/e80fb484-b345-405b-a371-4da9042dca50" />

20. Find employees who earn more than the average salary.

`select employee_id,first_name || ' ' || last_name "Employee Full Name", salary from employees where salary > (select avg(salary) from employees);`

<img width="1440" height="859" alt="Screenshot 2025-08-19 at 3 41 21 PM" src="https://github.com/user-attachments/assets/3286806b-aa6d-4e78-a105-96281b7255c2" />

<img width="1440" height="711" alt="Screenshot 2025-08-19 at 3 41 48 PM" src="https://github.com/user-attachments/assets/2f98cc6d-0095-4dac-9c5c-09ad9526fa57" />

21. Show employee(s) with the second highest salary.

`select employee_id, first_name, salary, department_id from employees where salary = (select max(salary) from employees where salary < (select max(salary) from employees));`

<img width="1440" height="194" alt="Screenshot 2025-08-19 at 3 45 12 PM" src="https://github.com/user-attachments/assets/67f71ff1-660e-42ee-bfcb-bdac051df49f" />

22.  List employees in the same department as ‘Neena Kochhar’.

`select employee_id,first_name,last_name,department_id from employees where department_id = (select department_id from employees where      first_name ='Neena' and last_name ='Kochhar');`

<img width="1440" height="208" alt="Screenshot 2025-08-19 at 3 57 46 PM" src="https://github.com/user-attachments/assets/52923a48-3f34-4154-9376-431ca55d5698" />

23. Get employees with the same job as employee_id = 101.

24. Show employees whose salary is above average in their department.

`select employee_id, first_name, salary, department_id
from employees ,(select department_id deptno, avg(salary) sal from employees group by department_id) where department_id = deptno and salary > sal;`

<img width="1440" height="602" alt="Screenshot 2025-08-19 at 4 06 40 PM" src="https://github.com/user-attachments/assets/06209157-49ae-4b5d-8cdb-126d24b17daa" />

<img width="1440" height="770" alt="Screenshot 2025-08-19 at 4 06 58 PM" src="https://github.com/user-attachments/assets/3a0731aa-56f3-44cc-b7f6-bf466877f467" />
