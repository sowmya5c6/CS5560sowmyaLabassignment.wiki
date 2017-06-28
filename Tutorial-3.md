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

The below screenshot shows the top tf-idf words for the input above.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/new%20doc%202017-06-26%2007.36.49_1.jpg) 


**b.Find out the top TF-IDF words for the lemmatized input.**

The below screenshot depicts the top tf-idf words for the lemmatized input.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/new%20doc%202017-06-26%2007.36.49_2.jpg)

**c.Find out the top TF-IDF words for the n-gram based input.**

The below screenshot depicts the top tf-idf words for the N-Gram input.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/new%20doc%202017-06-26%2007.36.49_3.jpg)

***

**Draw Map-Reduce Diagram for the TF-IDF and W2V (similar to Lab2)**

Map-Reduce Diagram for the W2V

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/map1.jpg)

Map-Reduce diagram for TF-IDF

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/map2.jpg)

***

**2.In Class Question**

**Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words.**

**a.Try without NLP**

The below screenshots will depicts the tf-idf words with out Nlp which were given as input to the word2vec.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/wnlp1.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/wnlp2.png)



**b.Try with Lemmatization**

Below is the screenshots for the implementation of tf-idf words which were given as input to the word2vec.I have taken my dataset and generated the results.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/tf-idf1.png)

The below screenshot shows that I have applied the lemmatization to the input dataset and then for those applied the tf-idf and word2vec

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/tf-idf2.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/tf-idf3.png)

I have taken the output of the top tf-idf words into the file and gave those to the word2vec input.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/tf-idf4.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/tf-idf5.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/tfidf6.png)


**c.Try with NGrams**

In this I have taken the dataset and passed as input to NGRAM and made the entire file in bigram and the bigram input is passed to the tf-idf and from them found the top words and those were passed to the w2vec.The following screenshots will depict the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/ngram1.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/ngram2.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/ngram3.png)



![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/ngram4.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial3/documentation/ngram5.png)

Performing NGRAM on the input data and and that output was given to tf-idf and then the tf-idf output to the input of word2vec is the optimal solution and it will retrieve the best answers for the questions.

***

**3.Take home Question**

**Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial2. Question Answering system should be able to enrich the questionsand answers based TF-**
**IDF, W2V and N-Gram approaches. Use the diagram to guide you.**

I have taken the output of the text which was after the NLP and used that for the question and answering part.The below screenshot shows the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/tutorial28.png)


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial2/documentation/tutorial29.png)




