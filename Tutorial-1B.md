## Name:Sowmya Yalamanchili

## class id:30

***


# CS5560 Knowledge Discovery Management

***

## TUTORIAL 1B

***
## 1. Generate the following NLP tasks for the following sentence manually

**Input:**

### a. The dog saw John in the park

**NLP Tasks:**

**a. Part-of-speech (POS) tagger** 

output:

(The,DT),(dog,NN),(saw,VB),(John,NN),(in,IN),(the,DT),(park,NN)

**b. Named entity recognizer (NER)** 

park--Location
John--Person
dog--Animal

**c. Co-reference resolution system**

saw--park were coreferential entities.


The following screenshots shows the various NLP operations that were performed for the first string.


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial1B/documentation/documentationNLP/Screenshot%20(328).png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial1B/documentation/documentationNLP/Screenshot%20(326).png)


**Input:**


### b. The little bear saw the fine fat trout in the rocky brook.


**NLP Tasks:**

**a. Part-of-speech (POS) tagger **

(the,DT),(little,ADJ),(bear,NNP),(saw,VBD),(the,DT),(fine,JJ),(fat,JJ),(trout,NNS),(in,IN),(the,DT),(rocky,JJ),(brook,NN)

**b. Named entity recognizer (NER)** 

bear--Animal
brook--Place

**c. Co-reference resolution system**

saw--trout

The following screenshots shows the various NLP operations that were performed for the second string.


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial1B/documentation/documentationNLP/Screenshot%20(329).png)



![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial1B/documentation/documentationNLP/Screenshot%20(331).png)



![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial1B/documentation/documentationNLP/Screenshot%20(332).png)


***


## 2. Create a NLP project for the following tasks using CoreNLP Input: Choose Dataset from the sheets

**NLP Tasks:**

a. Part-of-speech (POS) tagger 

b. Named entity recognizer (NER) 

c. Co-reference resolution system

d. Sentiment Analysis 

I have taken a sample data set from the business domain and applied the basic NLP operations on that data.The output will be as the sample screenshots below.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial1B/documentation/documentationNLP/Screenshot%20(324).png)

The data set is read using the FileInputStream and each and performed NLP on every line in the data set.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial1B/documentation/documentationNLP/Screenshot%20(325).png)


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial1B/documentation/documentationNLP/Screenshot%20(323).png)

Sentiment analysis is also done on the data present in the dataset.File is being read and each and every sentence is analysed and calculated the sentiment for every sentence as shown in the below screenshots.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial1B/documentation/documentationsentimentanalysis/Screenshot%20(319).png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial1B/documentation/documentationsentimentanalysis/Screenshot%20(320).png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial1B/documentation/documentationsentimentanalysis/Screenshot%20(321).png)



## 3. Create a simple question answering system as an extension of the dataset and tasks done in (2). (Take home assignment)

I Have developed a question answering system where I can get the answers based on the questions that were posed.First we need to store the perform the NLP operations and based on that the questions were posed and corresponding answers were retieved.The following screenshot will depicts the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial1B/documentation/documentationNLP/ques1.jpeg)



![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial1B/documentation/documentationNLP/ques2.jpeg)
