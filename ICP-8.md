# Lesson8- Apache Spark
## To perform operations of wordcount and secondary sort in scala and spark
## IMPLEMENTATION:
i) First, Create a new project in intellij and select scala and sbt

ii)Create a new package inside the scala folder

iii)Now create a new scala class to execute the codes given.

iv)Add the dependencies inside the build.sbt folder

libraryDependencies ++= Seq(

"org.apache.spark" %% "spark-core" % "2.1.0",

"org.apache.spark" %% "spark-sql" % "2.1.0" )

iv) Add run configuration with main class as packagename.objectname and set the program arguments as input output and select the default jdk.

### Creation of project in Intellij

1.Create a new project in intellij and select scala and sbt

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/1.PNG)

2.Now click next and give the project name

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/2.PNG)

3.Now create a new package inside the scala folder and create a scala object called wordcount.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/3.PNG)

### Question1 -WordCount
 create an input folder inside the project and give the input as

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/4.PNG)

spark wordcount takes place in three phases like the map,flat map,reduce

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/5.png)

The flow of the program is as follows.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/21.png)

The input file is splitted into lines using the flat map

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/8.PNG)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/9.PNG)

After map phase

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/10.PNG)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/11.PNG)

 output after reduce phase

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/12.PNG)

## Two Spark Transformations and Actions

1.The spark transformations involved here are map and flatmap.

2.And the actions are count() , map() and take()

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/13.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/14.png)

take() function helps to take the first fixed number of values in the input.

Hello I am Vamshi

Hello This is Vamshi

This is BDP class

where

Hello I am Vamshi

Hello This is Vamshi

is the output.

### Question 2 - Secondary Sort:

1.Input File

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/15.png)

2.  map the inputs of k1-k2,k4.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/16.png)

3.Grouping the data 

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/17.png)

4.The output 

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/18.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/19.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%208/20.png)