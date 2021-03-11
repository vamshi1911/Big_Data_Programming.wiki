# Lesson 7- Cassandra 
### Installation of Cassandra.
1. Download and Install apache-cassandra version 3.11.10.
2. Download and Install Python 2.7.X.
3. Extract to the local system.
4. Now type "cassandra.bat -f" to start the server.
5. Wait for the server.

### To create a Keyspace.
1. First create a key space with the name "icp7" using below command:

    CREATE KEYSPACE icp7 WITH REPLICATION={'class':'SimpleStrategy','replication_factor':3};

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%207/Documentation/1.png)

2. In this simple strategy is used when we use simple datasets and Replication factor to make it fault tolerant.

3. Check whether the keyspace is created or not by listing all the keyspaces.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%207/Documentation/2.png)

4. Now create a table called "employee" using below command:

create table employee(employee_id int primary key,department text,lastname text,years_with_company int,hiredate date,jobtitle text,salary int,managerid int);

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%207/Documentation/3.png)

5. Now load the csv file data into the employee table using below command:

Copy employee(employee_id,department,lastname,years_with_company,hiredate,jobtitle,salary,managerid) from 'D:\Downloads\employee_entries.csv' with HEADER=true;

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%207/Documentation/4.png)

## Question 1:

List the empID,ename,jobtitle,and hiredate of employee from the employee table.

select * from employee;

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%207/Documentation/5.png)

## Question 2:

List the name,salary of the employees who are clerks.

Insert into icp7.employee(employee_id, department,lastname,years_with_company,hiredate,jobtitle,salary,managerid) values (9, 'Engineering', 'Paul',3,'2018-08-23','clerk',50000,3);

Now check the name and salary of the employee whose jobtitle is clerk

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%207/Documentation/6.png)

## Question 3:

List the name,job,salary of every employee joined on ‘february18,2000’

select lastname,jobtitle,salary from employee where hiredate='2000-02-18'allow filtering;

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%207/Documentation/7.png)

## Question 4:

List name and annual salary of all the employees.

select lastname,salary from employee;

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%207/Documentation/8.png)

## Question 5:

Display employees’ names, salary and manager values of those employees whose salary is 45000 from EMP table using SELECT statement.

select lastname,salary,managerid from employee where salary=45000 allow filtering;

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%207/Documentation/9.png)

## BONUS QUESTION

1. Write a query that displays last names with first letter capitalized and all other letters in
lowercase and length of lastnames whose lastnames start with J, G or S.

CREATE FUNCTION IF NOT EXISTS capitalfirstletter (column TEXT) ... RETURNS NULL ON NULL INPUT ... RETURNS text ... LANGUAGE javascript AS ... $$ column.charAt(0).toUpperCase() + column.slice(1) $$;

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%207/Documentation/10.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%207/Documentation/12.png)

Now display the data by:

select capitalfirstletter(lastname) from employee;

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%207/Documentation/13.png)

select displayname (lastname) from employee where lastname like 's%';

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%207/Documentation/14.png)















