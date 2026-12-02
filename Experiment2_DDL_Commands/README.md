# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--
Create a new table named item with the following specifications and constraints:

```sql
CREATE TABLE item (
    item_id TEXT PRIMARY KEY,
 item_desc TEXT NOT NULL,
    rate INTEGER NOT NULL,
icom_id TEXT(4) CHECK (LENGTH(icom_id)=4),
    FOREIGN KEY (icom_id) REFERENCES company(com_id)
 ON UPDATE CASCADE
        ON DELETE CASCADE



```

**Output:**

<img width="1267" height="747" alt="Screenshot 2026-12-02 233223" src="https://github.com/user-attachments/assets/7be4845a-5788-4bb3-aa3d-6fbdb75cf3ef" />


**Question 2**
---
Insert the following products into the Products table:
```sql
insert into Products(Name,Category,Price,Stock)
Values ('Smartphone', 'Electronics','800','150');
insert into Products(Name,Category,Price,Stock)
Values('Headphones','Accessories','200','300');

```

**Output:**

<img width="1190" height="733" alt="Screenshot 2026-12-02 234510" src="https://github.com/user-attachments/assets/1a529608-5fb4-4850-a133-3a3a0b22f926" />


**Question 3**
---
create a table named jobs including columns job_id, job_title, min_salary and max_salary, and make sure that, the default value for job_title is blank and min_salary is 8000 and max_salary is NULL will be entered automatically at the time of insertion if no value assigned for the specified columns.

```sql
CREATE TABLE jobs(
job_id int PRIMARY KEY,
job_title varchar(225) default'',
min_salary int default 8000,
max_salary int default null
);

```

**Output:**

<img width="1273" height="737" alt="Screenshot 2026-12-02 234851" src="https://github.com/user-attachments/assets/f1435b00-c4eb-4d90-95a6-153919248910" />


**Question 4**
---
Insert all students from Archived_students table into the Student_details table.
```sql
INSERT INTO Student_details
SELECT *
FROM Archived_students

```

**Output:**

<img width="1232" height="691" alt="Screenshot 2026-12-02 235030" src="https://github.com/user-attachments/assets/e356012c-1ca1-42e8-97b6-32b13d6d15d5" />


**Question 5**
---
Insert a record with EmployeeID 001, Name Sarah Parker, Position Manager, Department HR, and Salary 60000 into the Employee table.

```sql
insert into Employee (EmployeeID,Name,Position,Department,Salary)
values (001,'Sarah Parker','Manager','HR',60000)
```

**Output:**

<img width="1253" height="646" alt="Screenshot 2026-12-02 235204" src="https://github.com/user-attachments/assets/b4bd20fb-bf38-4ed9-ab2f-4c9e62af164f" />


**Question 6**
---
Create a new table named orders with the following specifications:

```sql
CREATE TABLE orders(
ord_id TEXT CHECK (LENGTH(ord_id)=4) NOT NULL,1
item_id TEXT NOT NULL,
ord_date DATE ,
ord_qty INTEGER,
cost INTEGER,
PRIMARY KEY (item_id,ord_date)
);




```

**Output:**

<img width="1267" height="731" alt="Screenshot 2026-12-03 004756" src="https://github.com/user-attachments/assets/20e1a13f-9230-469c-b662-5011a42c82e5" />


**Question 7**
---
Write an SQL command can to add a column named email of type TEXT to the customers table

```sql
ALTER TABLE customers
ADD COLUMN email TEXT;
```

**Output:**

<img width="1285" height="697" alt="Screenshot 2026-12-03 005011" src="https://github.com/user-attachments/assets/d657859b-1f53-4f49-8381-b49fb45f1acc" />


**Question 8**
---
Create a table named Orders with the following columns:

```sql
create table Orders(
OrderID INTEGER,
OrderDate TEXT,
CustomerID INTEGER
);


```

**Output:**

<img width="1283" height="777" alt="Screenshot 2026-12-03 005152" src="https://github.com/user-attachments/assets/52318ae0-a75e-44f1-836d-6890f6b0ec0f" />


**Question 9**
---
Write a SQL query to add a column named Date_of_birth as Date in the Student_details table.

```sql
ALTER TABLE Student_details
ADD COLUMN Date_of_birth Date;
```

**Output:**

<img width="1286" height="762" alt="Screenshot 2026-12-03 005313" src="https://github.com/user-attachments/assets/c3458470-ab21-42aa-a9ea-1dd47c9456f9" />

**Question 10**
---
Create a table named Employees with the following constraints:

```sql
CREATE TABLE Employees(
EmployeeID integer PRIMARY KEY,
FirstName varchar(100) not null,
LastName varchar(100) not null,
Email varchar(100) unique,
Salary decimal check(Salary>0),
DepartmentID integer,
foreign key (DepartmentID) references Departments(DepartmentID)
);





```

**Output:**

<img width="1281" height="810" alt="Screenshot 2026-12-03 005721" src="https://github.com/user-attachments/assets/37f19edf-3e1b-46c2-b0ef-079d68c16894" />


## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
