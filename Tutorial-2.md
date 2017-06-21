## Name:Sowmya Yalamanchili

## class id:30


***

# CS5560 Knowledge Discovery Management

***

### TUTORIAL 2

***
### 1.In Class Question

**Generate the output (changes or transformations in the data) manually when the following Spark tasks are applied on the input text. Show your output in details.**

**Input**

The dog saw John in the park.
The little bear saw the fine fat trout in the rocky brook.

**Spark Tasks:**

### a.Map vs FlatMap

**Map**:It returns a new RDD by applying a function to each element of the RDD.   Function in map can return only one item.

**FlatMap**: Similar to map, it returns a new RDD by applying  a function to each element of the RDD, but output is flattened.Also, function in flatMap can return a list of elements (0 or more)

**Example:-**

sc.parallelize([3,4,5]).map(lambda x: range(1,x)).collect()

**Output:**

 [1, 2], [1, 2, 3], [1, 2, 3, 4]

sc.parallelize([3,4,5]).flatMap(lambda x: range(1,x)).collect()

Output:  notice o/p is flattened out in a single list

 [1, 2, 1, 2, 3, 1, 2, 3, 4] 

The below screenshot depicts the output of the map and flatmap functions for the given input.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/3.jpg)

### b.Map Reduce

MapReduce is a core component of the Apache Hadoop software framework.

Hadoop enables resilient, distributed processing of massive unstructured data sets across commodity computer clusters, in which each node of the cluster includes its own storage. MapReduce serves two essential functions: It parcels out work to various nodes within the cluster or map, and it organizes and reduces the results from each node into a cohesive answer to a query.


The below screenshot depicts the output of the mapreduce functions for the given input.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/2.jpg)

### c.Group by Starting Letter (Draw diagram how the spark methods used changes the data similar wordcount diagram as shown below)



The below screenshot depicts the output of the mapreduce functions for the given input which are group by the starting letter.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/1.jpg)


***

**2.In Class Question**

**Write a simple spark program to read a dataset and group each word by the starting letter of its lemmatized word (in this exercise, we assume case-not-sensitive).**

a.Write a function Fin Java using CoreNLP to extract Lemmatized Words 

Below function shows the output of the lemmatized function which was applied to the text mentioned as input.



![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/tutorial21.png)


b.Call the function F from a SparkTransformationfunction


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/tutorial21.png)



c.Use 1 (c) diagram to guide the rest of the task.An example of this task is shown below:

Input:
This is a question answering system. The question is from Quora.

Output:
T=> This, The

A => a, answer

I => is

Q => question, Quora

S => system

F => from

Note that the lemmatized word of answering is answer.

Below screeshot depicts the usage of the grouby keyword in the spark to group the words based on the starting letter.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/tutorial22.png)


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/tutorial21.png)






***

**3.Take home Question**

**Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 1B. Make sure to use at least two Spark Transformations and two Spark Actions.**

Spark Implementation for Step III in the above diagram (How to process the Data)

i.For Step III, Part 1 Reading Dataset: Use spark methods to read the dataset. (Hint: 
Check Tutorial 2B ppt)

I have taken the dataset from the BBC business domain and read the dataset using the spark method as shown below.I have written code in the java and converted the file to RDD and read each line in the RDD.The below screenshot depicts the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/tutorial24.png)



ii.For Step III, Part 2 Processing Dataset:Use the spark’s transformation and actions to call the coreNLP function.

I have applied the NLP operations on the data set and used the spark functions.The below screenshot depicts the result of the NLP operations.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/tutorial25.png)

I have used the two spark actions as shown in the screenshot.The two actions are groupby and collect.Groupby will group the words based on its starting letter and the collect will print the pairs.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/tutorial26.png)


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/tutorial27.png)

I have taken the output of the lemma words and saved it in a text file and passed that text file as input to the word count program which implements map,flatmap and reduce and the number of words appeared came as an output.Hence 2 spark Transformations are also used.The below screnshots will indicate those.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/tutorial31.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/tutorial32.png)


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/tutorial33.png)


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/tutorial34.png)












I have taken the output of the text which was after the NLP and used that for the question and answering part.The below screenshot shows the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/tutorial28.png)


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/tutorial29.png)



***

**Draw a process diagram for spark methods used (similar to the word count diagram) to guide you through the coding process. Include your diagram in your report.**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/pic.jpg)

