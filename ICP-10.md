# Data Frame and SQL

## Part – 1

### 1. Import the dataset and create data frames directly on import. 
Here survey.csv is imported and dataframes are created.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2010/documentation/1.png)

View the dataframes.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2010/documentation/2.png)

### 2. Save data to file.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2010/documentation/3.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2010/documentation/4.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2010/documentation/5.png)

### 3. Check for Duplicate records in the dataset.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2010/documentation/6.png)

Verification.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2010/documentation/7.png)

### 4. Apply Union operation on the dataset and order the output by Country Name alphabetically. 

Male and Female tables are created.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2010/documentation/8.png)

Output:

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2010/documentation/9.png)

### 5. Use Groupby Query based on treatment.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2010/documentation/10.png)

## Part – 2

### 1. Apply the basic queries related to Joins and aggregate functions (at least 2)

Join Query:

Use the following command-
"select m.age,m.Country,m.Gender, m.treatment,f.Gender,f.treatment from Table_Male m join Table_Female f on m.Country = f.Country"

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2010/documentation/11.png)

Aggregate Function:

Use the following command-
"select sum(Age),count(Gender) from Survey"

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2010/documentation/12.png)

### 2.Write a query to fetch 13th Row in the dataset.

13th row in the file.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2010/documentation/13.png)

Output:

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2010/documentation/14.png)







