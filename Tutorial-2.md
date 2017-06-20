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

b.Call the function F from a SparkTransformationfunction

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


***

**3.Take home Question**

**Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 1B. Make sure to use at least two Spark Transformations and two Spark Actions.**

Spark Implementation for Step III in the above diagram (How to process the Data)

i.For Step III, Part 1 Reading Dataset: Use spark methods to read the dataset. (Hint: 
Check Tutorial 2B ppt)

ii.For Step III, Part 2 Processing Dataset:Use the spark’s transformation and actions to call the coreNLP function.

***

**Draw a process diagram for spark methods used (similar to the word count diagram) to guide you through the coding process. Include your diagram in your report.**
