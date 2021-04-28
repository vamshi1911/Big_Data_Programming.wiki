# Spark: Lesson Plan-6
## Part-1
**1. Import the dataset as a csv file and create data frames directly on import
than create graph out of the data frame created.**

Import the csv files.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2013/Documentation/1.png)

Given Station data frame

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2013/Documentation/2.png)

Creating vertices from Stations data frame

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2013/Documentation/3.png)

Next we create edges from Trips data frame

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2013/Documentation/4.png)

Then create graph frame using vertices and edges created.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2013/Documentation/5.png)

**2. Triangle Count**

Triangle count on the created graphframe.
Triangle count computes the number of triangles passing through each vertex.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2013/Documentation/6.png)

**3. Find Shortest Paths w.r.t. Landmarks**

Here we compute the shortest path to the given landmark vertices. The names of the landmarks will be specified by vertex id column.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2013/Documentation/7.png)

**4. Apply Page Rank algorithm on the dataset.**

It identifies the important vertices on the graph based on connections.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2013/Documentation/8.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2013/Documentation/9.png)

**5. Save graphs generated to a file.**

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2013/Documentation/10.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2013/Documentation/11.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2013/Documentation/12.png)

### BONUS QUESTION:

**1. Apply Label Propagation Algorithm**

LPA(Label propagation algorithm) assigns labels to previously unlabeled nodes in a graph at the start of algorithm and then updates their state at every step.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2013/Documentation/13.png)

**2.BFS Algorithm**

Search from Japan Town to MLK library

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2013/Documentation/14.png)



