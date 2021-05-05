# Lesson 14
# Apache Spark MLIB
## Initial setup:
Install pyspark, findspark and initialize the findspark.
![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2014/Documentation/1.png)

## 1. Classification:
## Algorithms
### a. Naïve Bayes
1.Importing the dataset and creating the dataframe.
![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2014/Documentation/2.png)

2. Required columns changed into integer data type.
![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2014/Documentation/3.png)

3. We get accuracy using Naive Bayes algorithm.
![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2014/Documentation/4.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2014/Documentation/5.png)

### b. Decision Tree

Decision tree algorithm is applied on the train and test data from the input data frame.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2014/Documentation/6.png)

### c. Random Forest

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2014/Documentation/7.png)

Random forest algorithm with change in the value of input number Trees

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2014/Documentation/8.png)

## 2. Clustering:

### a. KMeans

Created spark data frame using the data set diabetes and applied Kmeans algorithm

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2014/Documentation/9.png)

## 3. Regression:

### a. Linear Regression

Using the given data a dataframe is created and linear regression algorithm is applied.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2014/Documentation/10.png)

### b. Logistic Regression

Logistic regression algorithm in applied on the same dataframe created for linear regression.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2014/Documentation/11.png)



