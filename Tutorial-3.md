### Name:Sowmya Yalamanchili

### class id:30

***

# CS5560 Knowledge Discovery Management

***

## TUTORIAL 3

***

**Environment Used**:IntelliJ

**languages used**:Java,Scala

***

**Description:**

**TF-IDF**

In information retrieval, tf–idf, short for term frequency–inverse document frequency, is a numerical statistic that is intended to reflect how important a word is to a document in a collection or corpus.[1] It is often used as a weighting factor in information retrieval, text mining, and user modeling. The tf-idf value increases proportionally to the number of times a word appears in the document, but is often offset by the frequency of the word in the corpus, which helps to adjust for the fact that some words appear more frequently in general.

**N-GRAM**

n-gram is a contiguous sequence of n items from a given sequence of text or speech. The items can be phonemes, syllables, letters, words or base pairs according to the application. The n-grams typically are collected from a text or speech corpus. When the items are words, n-grams may also be called shingles

**Word2vec**

Word2vec is a group of related models that are used to produce word embeddings. These models are shallow, two-layer neural networks that are trained to reconstruct linguistic contexts of words. Word2vec takes as its input a large corpus of text and produces a vector space, typically of several hundred dimensions, with each unique word in the corpus being assigned a corresponding vector in the space.


***


**1.In Class Question**

**Generate the output (changes or transformations in the data) manually when the following tasks are applied on the input text. Show your output in details.**

**Input:**

Doc#1: The dog saw John in the park

Doc#2: The little bear saw the fine fat trout in the rocky brook.

Doc#3: The dog started chasing John.

Doc#4: The little bear caught a fish in the rocky brook.

**Tasks:**

**a.Find out the top TF-IDF words for the above input.**

**b.Find out the top TF-IDF words for the lemmatized input.**

**c.Find out the top TF-IDF words for the n-gram based input.**

***

**Draw Map-Reduce Diagram for the TF-IDF and W2V (similar to Lab2)**

***

**2.In Class Question**

**Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words.**

**a.Try without NLP**

**b.Try with Lemmatization**

**c.Try with NGrams**

Compare the results from (a) , (b) and (c) 

***

**3.Take home Question**

**Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial2. Question Answering system should be able to enrich the questionsand answers based TF-**
**IDF, W2V and N-Gram approaches. Use the diagram to guide you.**



