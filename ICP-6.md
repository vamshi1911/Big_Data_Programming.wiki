# Lesson 6- Solr & Lucene
### 1. Film/Music Dataset.
i) Create an instance.

solrctl instancedir --generate /tmp/musicdata

ii) Edit the schema accordingly to data set.

gedit /tmp/musicdata/conf/schema.xml

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/1solr.png)

iii) Create instance directory.

solrctl instancedir --create musicdata /tmp/musicdata

iv) Create a collection.

solrctl collection --create musicdata

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/2solrinit.png)

v) Change document type to csv in documents section.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/3browser.png)

**KEYWORD MATCHING**

1. To search for "michael" keyword in dataset.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/4music.png)

2. To search for a phase.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/5musickey.png)

3. Using the "And" operation.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/6and.png)

4. And & Or operation together.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/7andor.png)

**WildCard Matching**
1. To search all the instances with keyword "Michael".

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/8wild.png)

2. Gives out every instance where the text starts with "Not" and ends with "Vibration".

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/9wildcard.png)

**Proximity Matching**
1. Every record with a good in the range of 4.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/10proxy.png)

**Boost**
1. The boosting factor taken in this case is 1.5.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/11boost.png)

**Range Searches**
1. Overall rating between 3 to 4 with 3 and 4 included.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/12range.png)

2. Overall rating with 4 or greater.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/13rangequeries.png)

3. Rating less than or equal to 4.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/14.png)

4. Overall rating not equal to 5.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/15.png)

5. Data that contains the overall field.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/16.png)

**Fuzzy logic**
1. Reviewer name with "keood"

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/17.png)

### Book Data Set

Create an instance and schema.

solrctl instancedir --generate /tmp/stock

gedit /tmp/stock/conf/schema.xml

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/18.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/19.png)

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/20.png)

**Sort**

Gives the results of all the records with category book and bookprice in the descending order.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/21.png)

**Filter**

Gives out data of book with name and price.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/22.png)

**Fuzzy Logic**

Identifies books in stock.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/24.png)

Books with author name 'George'

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/25.png)

**Proximity Match**

Books with A and Thrones within proximity 3.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/27.png)

**Range**

Prices of books within 3 to 8.

![](https://github.com/vamshi1911/Big_Data_Programming/blob/master/ICP%206/Documentation/30.png)





