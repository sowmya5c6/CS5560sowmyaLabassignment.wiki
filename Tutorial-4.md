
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

**b.Extract Semantic Meaning using ConceptNet**

**c.Extract Synonyms using WordNet**

**d.Group the Data into LDA in below given pipeline and compare results**

**i.Data=>LDA**

**ii.Data=> NLP =>LDA**

**iii.Data=>NLP=>StopWord=>LDA**

**iv.Data=>NLP=>StopWord=>TFIDF=>LDA**

**Report your insights on each of the task.**

***

## 2.Take home Question

**Create a simple question answering system as an extension of the dataset and tasks done in (1).Continuation from Tutorial3.**

**a.Use OpenIE for triplet extraction**
 
**b.Use ConceptNet to enhance the semantic meaning of entities**

**c.Use WordNet and LDA to enhance the answers and reformulate or group questions**

**Question Answering system should be able to enrich the questions and answers based OpenIE,WordNet and LDA approaches. Use the diagram to guide you.**