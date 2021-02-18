# Lesson 4- Hadoop Dependent Query Based NoSQL Database Hive
### Part-1 (Petrol Use Case)
1) Initiate Hive in the terminal.
![Hive Creation](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/hive_creation.PNG)

2) Create a table with the name 'Petrol'.
![Petrol table](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/petrol_table.PNG)

3) Load the data from petrol.txt to petrol table.
![Load data into table](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/load_petrol.PNG)

4) Display the data.
![Display data](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/display_petrol_data.PNG)

5) Q(1) In real life what is the total amount  of petrol in volume  sold by every distributor?
![First output petrol](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/C1_petrol.PNG)

6) Q(2) Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?
![2nd o/p petrol](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/C2_petrol.PNG)

7) Q(3) Find real life 10 distributor name who sold petrol in the least amount.
![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/C3_petrol.PNG)

Using CLUSTER by:

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/C31_petrol.PNG)

Using DISTRIBUTE by:

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/C32_petrol.PNG)

Using SORT by:

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/C33_petrol.PNG)

8) Q(4) List all distributors who have this difference, along with the year and the difference which they have in that year.
![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/C4_petrol.PNG)

### Part-2 (OLYMPICS)
1) Create a table with name 'Olympics'.
![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/olympics_table.PNG)

2) Load data into the table.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/load_olympic.PNG)

3) Q(1) Using the dataset list the total number of medals won by each country in swimming.
![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/oly_swimming.PNG)

4) Q(2) Display real life number of medals India won year wise.
![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/oly_india.PNG)

5) Q(3) Find the total number of medals each country won display the name along with total medals.
![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/oly_medals.PNG)

6) Q(4) Find the real life number of gold medals each country won.
![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/oly_gold.PNG)

7) Q(5) Which country got medals for Shooting, year wise classification?
![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/oly_shooting.PNG)

### Part-3 (MovieLens)
1) Create 3 Tables named 'Movies, Ratings, Users'.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/table_movies.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/table_rating.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/table_users.png)

2) Load data into the respective tables.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/load_movies.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/load_ratings.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/load_users.png)

3) Q(1) List all movies with genre of movie is “Action” and “Drama”.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/C1_movies.png)

4) Q(2) List movie ids of all movies with rating equal to 5.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/movie1.jpeg)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/C21_movies.png)

5) Q(3) Find top 11 average rated "Action" movies with descending order of rating.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/movie2.jpeg)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%204/Documentation/movie3.jpeg)





