
***

### Name:Sowmya Yalamanchili

### class id:30

***

# CS5560 Knowledge Discovery Management

***

## TUTORIAL 4

***

**Environment Used:** IntelliJ

**languages used:** Java,Scala

***


**OPENIE**

Open information extraction (open IE) refers to the extraction of relation tuples, typically binary relations, from plain text. The central difference is that the schema for these relations does not need to be specified in advance; typically the relation name is just the text linking two arguments. For example, Barack Obama was born in Hawaii would create a triple (Barack Obama; was born in; Hawaii), corresponding to the open domain relation was-born-in(Barack-Obama, Hawaii)

***

**ConceptNet**

ConceptNet is a semantic network containing lots of things computers should know about the world, especially when understanding text written by people.

It is built from nodes representing words or short phrases of natural language, and labeled relationships between them. (We call the nodes "concepts" for tradition, but they'd be better known as "terms".) These are the kinds of relationships computers need to know to search for information better, answer questions, and understand people's goals.

***

**WordNet**

WordNet is a lexical database for the English language.[1] It groups English words into sets of synonyms called synsets, provides short definitions and usage examples, and records a number of relations among these synonym sets or their members. WordNet can thus be seen as a combination of dictionary and thesaurus. While it is accessible to human users via a web browser,[2] its primary use is in automatic text analysis and artificial intelligence applications. The database and software tools have been released under a BSD style license and are freely available for download from the WordNet website. Both the lexicographic data (lexicographer files) and the compiler (called grind) for producing the distributed database are available.

***

**LDA**

In natural language processing, latent Dirichlet allocation (LDA) is a generative statistical model that allows sets of observations to be explained by unobserved groups that explain why some parts of the data are similar. For example, if observations are words collected into documents, it posits that each document is a mixture of a small number of topics and that each word's creation is attributable to one of the document's topics. LDA is an example of a topic model and was first presented as a graphical model for topic discovery by David Blei, Andrew Ng, and Michael I. Jordan in 2003.

***

### 1.In Class Question

**Write a simple spark program to read a dataset and do the following tasks**

**a.Extract Triplets using OpenIE**

I have taken my dataset regarding the wiki and passed as input to the openIE program and extracted the triplets for my dataset.The below screenshots will depict the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/openie1.png)


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/openie2.png)


**b.Extract Semantic Meaning using ConceptNet**

I have taken my dataset and applied NLP on my dataset and extracted the lemmatized words and passed it as input to the conceptnet program and the below screenshot will depict the output from the program.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/concept1.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/concept2.png)





**c.Extract Synonyms using WordNet**

Applied the NLP operation on the dataset I have choosen regarding the wiki domain and found the synonyms of all the lemmatized words.Please find the screenshot below which shows the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/syn1.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/syn2.png)



![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/syn3.png)


**d.Group the Data into LDA in below given pipeline and compare results**

**i.Data=>LDA**

Choosed the dataset regarding the wiki domain and applied the LDA opeartion on the dataset and extracted the topics.The below screenshot will depicts the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/Selection_013.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/lda22.png)


**ii.Data=> NLP =>LDA**

Applied the Lemmatized NLP operation on the dataset and further LDA is applied on top of it and extracted the topics for the dataset.The below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/Selection_012.png)


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/lda23.png)


**iii.Data=>NLP=>StopWord=>LDA**

Applied the Lemmatized operation on the dataset and further removed the stopwords from the output was which was given as input to the LDA function and extracted the topics and words relevant to those topics as shown in the screenshot below.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/Selection_012.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/lda12.png)

**iV.Data=>NLP=>StopWord=>TFIDF=>LDA**

Applied the Lemmatized operation on the dataset and further removed the stopwords from the output and performed the TFIDF operation and which was given as input to the LDA function and extracted the topics and words relevant to those topics as shown in the screenshot below.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/lda1.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/lda2.png)

The output is stored in the output file as shown below.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/lda3.png)



### 2.Take home Question


**Create a simple question answering system as an extension of the dataset and tasks done in (1).Continuation from Tutorial3.**

**a.Use OpenIE for triplet extraction**
 
**b.Use ConceptNet to enhance the semantic meaning of entities**

**c.Use WordNet and LDA to enhance the answers and reformulate or group questions**

**Question Answering system should be able to enrich the questions and answers based OpenIE,WordNet and LDA approaches. Use the diagram to guide you.**

Applied the openIE on the dataset and taken questions from the command line and applied the NLP on the questions and then extracted the relevant answers according to the openIE triplets.The below screenshots will depict the same.

**Question1:**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/ques1.png)

**Answer1:**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/ans1.png)

**Question2:**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/ques2.png)

**Answer2:**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/ans2.png)


**Question3:**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/ques3.png)

**Answer3:**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial4/documentation/ans3.png)