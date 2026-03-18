# Experiment 1

## Aim
To create tables (EMPLOYEE and DEPARTMENT) with given constraints, insert records, and perform basic DDL and DML operations.

---

## Theory
A Database Management System (DBMS) allows users to define, create, maintain, and control access to databases. 

In this experiment:
- **DDL (Data Definition Language)** commands like CREATE, ALTER, DROP are used to define and modify database structure.
- **DML (Data Manipulation Language)** commands like INSERT, UPDATE, DELETE are used to manipulate data.
- Constraints such as **Primary Key, Foreign Key, and NOT NULL** ensure data integrity.

---

## Question

1. Create EMPLOYEE and DEPARTMENT tables with given constraints.
2. Insert the given records into both tables.
3. Perform the following operations:
   - Create `EMPLOYEE_MASTER` table using EMPLOYEE table.
   - Delete records where DeptNo = 10.
   - Update salary by 10% for DeptNo = 20.
   - Alter SAL column size.
   - Drop EMPLOYEE_MASTER table.

---

## Query

### 1. Create Tables

```sql
CREATE TABLE DEPARTMENT (
    DEPTNO NUMBER(2) PRIMARY KEY,
    DNAME VARCHAR2(15) NOT NULL
);

CREATE TABLE EMPLOYEE (
    EMPNO NUMBER(4) PRIMARY KEY,
    ENAME VARCHAR2(20) NOT NULL,
    JOB VARCHAR2(20),
    MGR NUMBER(4),
    HIREDATE DATE,
    SAL NUMBER(10),
    COMM NUMBER(7),
    DEPTNO NUMBER(2),
    FOREIGN KEY (DEPTNO) REFERENCES DEPARTMENT(DEPTNO)
);