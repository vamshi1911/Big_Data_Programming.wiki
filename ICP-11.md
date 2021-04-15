# Apache Spark Streaming

### 1. Spark Streaming using Log File Generator:

1.Taken a text file called lorem.txt to generate log files.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2011/Documentation/1.png)

2. Generate log files by running the file.py file. 

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2011/Documentation/2.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2011/Documentation/3.png)

3. Run streaming.py file to take the generated log files and split each line with delimiter space and then map.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2011/Documentation/5.png)

Example:

Say if the line is

hi this is vamshi hi

Then the output at the mapper is

(hi,1) (this,1) (is,1) (vamshi,1) (hi,1)

Then the output at the reducer is

(hi,2) (this,1) (is,1) (vamshi,1)

So the output after streaming is

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2011/Documentation/6.png)

### 2. Spark Streaming for TCP Socket:

**Write a spark word count program of Spark Streaming received from a data server listening
on a TCP socket.**

1.Install the netcat package from the link provided below and give nc as password while extracting.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2011/Documentation/7.png)

2.Put all the files extracted into a folder and set the path of the folder in the path of the environment variable.

3.Now open the command prompt and type nc -l -p 8090 ( the port number can be any port of our choice)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2011/Documentation/8.png)

4. The same port number is used for socketProgram.py. Provide path inside the file of the spark home.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2011/Documentation/9.png)

**OUTPUT:-**

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2011/Documentation/10.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2011/Documentation/11.png)

### 3. Spark Streaming for Character Frequency using TCP Socket:

1. Stream the data from tcp socket created in the port 6090.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2011/Documentation/12.png)

2. Now open the command prompt and provide the input as follows.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2011/Documentation/13.png)

Example:

If the input is given as

hi i am vamshi

Output at the mapper is

(2,hi) //here is 2 the length of the word hi (1,i) (2,am) (6,vamshi)

The output at the reducer is

(2, hi,am) //here hi and am has the same length (1,i) (6,vamshi)

Therefore the output is as follows.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2011/Documentation/14.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%2011/Documentation/15.png)








