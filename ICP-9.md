# Lesson 9- Apache Spark II
### Introduction:
Perform kmeans clustering algorithm ,merge sort and DFS using spark and scala.

### 1. K-Means Clustering Algorithm.
K-means clustering is one of the simplest and popular unsupervised machine learning algorithms.

You’ll define a target number k, which refers to the number of centroids you need in the dataset. A centroid is the imaginary or real location representing the center of the cluster.


1.We use the 'Crimedata' dataset over here, no.of clusters are selected randomly.

2.No.of inputs range is also randomly selected.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%209/Documentation/1.png)

3. Remove all the headers.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%209/Documentation/2.png)

4.Cluster the given data into into 2 classes using kmeans.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%209/Documentation/3.png)

5. Calculate the MSE(Mean Square Error) and classify the observations into clusters.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%209/Documentation/4.png)

6. Calculate the Centroids.

7. Output.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%209/Documentation/5.png)

###  2. Merge Sort Algorithm.

1.Create a method called merge sort which takes a list as input and then it splits the list to the center until the center element is equal to 0.

2.n= (length of list)/2.

3. The input becomes 2 sets of lists after split, right list and left list. The output of 2 merge sort methods will become a single list.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%209/Documentation/6.png)

4. Input:

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%209/Documentation/7.png)

5. Output:

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%209/Documentation/8.png)

### 3. Depth First Search.

Depth-first search (DFS) is an algorithm for traversing or searching tree or graph data structures. The algorithm starts at the root node (selecting some arbitrary node as the root node in the case of a graph) and explores as far as possible along each branch before backtracking.

1. Input.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%209/Documentation/9.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%209/Documentation/10.png)

2. Initially we start with 1 which is passed into DFS method. There is a DFS0 method inside DFS which is recursive function.

3. The function only visits the node once and keeps moving to other node if it has already visited the node.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%209/Documentation/12.png)

4. Output.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%209/Documentation/13.png)







