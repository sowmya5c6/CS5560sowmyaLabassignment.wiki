### Name:Sowmya Yalamanchili

### class id:30

***


# CS5560 Knowledge Discovery Management

***


## TUTORIAL 5

***


**Environment Used:** IntelliJ

**languages used:** Java,Scala

***

## Supervised learning

Supervised learning is the machine learning task of inferring a function from labeled training data.[1] The training data consist of a set of training examples. In supervised learning, each example is a pair consisting of an input object (typically a vector) and a desired output value (also called the supervisory signal). A supervised learning algorithm analyzes the training data and produces an inferred function, which can be used for mapping new examples.

***

## Unsupervised learning

Unsupervised machine learning is the machine learning task of inferring a function to describe hidden structure from "unlabeled" data (a classification or categorization is not included in the observations). Since the examples given to the learner are unlabeled, there is no evaluation of the accuracy of the structure that is output by the relevant algorithm—which is one way of distinguishing unsupervised learning from supervised learning and reinforcement learning.

### Clustering

***
Clustering is the task of dividing the population or data points into a number of groups such that data points in the same groups are more similar to other data points in the same group than those in other groups. In simple words, the aim is to segregate groups with similar traits and assign them into clusters.

**K-Means Algoritm:**

k-means clustering is a method of vector quantization, originally from signal processing, that is popular for cluster analysis in data mining. k-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster. This results in a partitioning of the data space into Voronoi cells.

***

## Classification

In machine learning and statistics, classification is the problem of identifying to which of a set of categories (sub-populations) a new observation belongs, on the basis of a training set of data containing observations (or instances) whose category membership is known. An example would be assigning a given email into "spam" or "non-spam" classes or assigning a diagnosis to a given patient as described by observed characteristics of the patient (gender, blood pressure, presence or absence of certain symptoms, etc.). Classification is an example of pattern recognition.

**Naive Bayes**

Naive Bayes is a simple technique for constructing classifiers: models that assign class labels to problem instances, represented as vectors of feature values, where the class labels are drawn from some finite set. It is not a single algorithm for training such classifiers, but a family of algorithms based on a common principle: all naive Bayes classifiers assume that the value of a particular feature is independent of the value of any other feature, given the class variable. 

**Decision Tree**

Decision tree learning uses a decision tree (as a predictive model) to go from observations about an item (represented in the branches) to conclusions about the item's target value (represented in the leaves). It is one of the predictive modelling approaches used in statistics, data mining and machine learning. 

**Random Forest**

Random forests or random decision forests[1][2] are an ensemble learning method for classification, regression and other tasks, that operate by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees. Random decision forests correct for decision trees' habit of overfitting to their training set.

***

## 1.In Class Question

**Write a simple spark program to conduct clustering and classification techniques with the datasets (questions and answers) as part of your question answering system.**

**a.Dataset:Your own dataset**

I have taken my own dataset regarding the news and made it into different folders and inside each folder kept the data regarding in the form of the text files and then passed as input to various algorithms.

**b.Conduct  and compare K-Means vs LDA**

I have passed the input as my dataset and then had the below screenshot as the output from the K-Means algorithm

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/kmean1.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/kmean2.png)

I have passed the input as my dataset and then had the below screenshot as the output from the LDA algorithm

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/ldatut5.png)*
 
**Comparision**

The training time for the kmeans algorithm is pretty less than lda while as the processing time is more when compared to lda and here in kmeans it calculates the mean of the cluster and asigns the various points which are closer to the mean which makes the processing time high.

**1)FV1: Data => NLP => TF => Feature Vector**

I have passed the input as my dataset and passed that to the naivebias algorithm after applying the NLP on the dataset and then TF to it.The below screenshot will depict the feature vector for it.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/tf.png)


**2)FV2: Data => NLP => TFIDF => Feature Vector**

I have passed the input as my dataset and passed that to the naivebias algorithm after applying the NLP on the dataset and then TFIDF to it.The below screenshot will depict the feature vector for it.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/nlptfidf.png)


**3)FV3: Data => TFIDF  => Feature Vector**

I have passed the input as my dataset and passed that to the naivebias algorithm after applying the the TFIDF to it.The below screenshot will depict the feature vector for it.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/nonlp.png)



**d.Conduct and compare the followingClassification Algorithms using different feature vectors (FV1, FV2, FV3)**

**1)Naive Bayes**

 **1)FV1: Data => NLP => TF==> Feature Vector**

Passed my dataset to the Naive Bayes classification algorithm after applying the NLP and TF on it the below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/nb21.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/nb22.png)

 **2)FV2: Data => NLP => TFIDF => Feature Vector**

Passed my dataset to the Naive Bayes classification algorithm after applying the NLP and TF and then IDF on it the below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/nb11.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/nb12.png)

 **3)FV3: Data => TFIDF  => Feature Vector**

Passed my dataset to the Naive Bayes classification algorithm after applying  TFIDF on it the below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/naivenlp.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/naivenlp1.png)


**2)Random Forest**

 **1)FV1: Data => NLP => TF==> Feature Vector**

Passed my dataset to the randomforest classification algorithm after applying  TFIDF on it the below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/rf21.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/rf22.png)



 **2)FV2: Data => NLP => TFIDF => Feature Vector**

Passed my dataset to the randomforest classification algorithm after applying  TFIDF on it the below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/rf1.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/rf12.png)


 **3)FV3: Data => TFIDF  => Feature Vector**

Passed my dataset to the randomforest classification algorithm after applying  TFIDF on it the below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/randomnlp.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/randomnlp1.png)

**3)Decision Tree**


 **1)FV1: Data => NLP => TF==> Feature Vector**

Passed my dataset to the decision tree classification algorithm after applying  TFIDF on it the below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/dt22.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/dt23.png)


**2)FV2: Data => NLP => TFIDF => Feature Vector**

Passed my dataset to the decision tree classification algorithm after applying  TFIDF on it the below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/dt2.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/dt21.png)


**3)FV3: Data => TFIDF  => Feature Vector**

Passed my dataset to the decision tree classification algorithm after applying  TFIDF on it the below screenshot will show the same.**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/decisionnlp.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/decisionnlp1.png)



**Report your insights on each of the task.**

By the above screenshots it is observed that for any classification algorithm used the accuracy is high in case of nlp and tf applied to it.When we apply nlp and tfidf when compared to data and tfidf the accuracy is low.

***

## 2.Take home Question

**Enhance your question answering system (from lab 4) using the classification/clustering techniques with your datasets (questions and answers) by following steps in task(1).**

**a.Using two datasets** 

**1)Your own data**

**2)Yahoo! Answer data (The training datacontains 2,698 questions, already labeled with one of the following 7 categories.The test datacontains 1,874 questions that are unlabeled). Questions into one of the following 7 categories:**

**1)Business&Finance**

**2)Computers&Internet**

**3)Entertainment&Music**

**4)Family&Relationships**

**5)Education&Reference**

**6)Health**

**7)Science&Mathematics**

I have taken my dataset regarding the science in one folder and the yahoo data set for the science and kept in another folder and performed the clustering and clasification algorithms.


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/data.png)



***

**b.Report on the results on clustering your questions/answers datasets:  K-Means vs LDA**

**Using yahoo dataset**

The below screenshot depicts the kmean output.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/kmean.png)

The below screenshot depicts the lda output.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/lda.png)

**1)FV1: Data => NLP => TF==> Feature Vector**

The screenshot shows the implementation of the above feature vector.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/nlp123.png)


**2)FV2: Data => NLP => TFIDF => Feature Vector**

The screenshot shows the implementation of the above feature vector.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/tf.png)


**3)FV3: Data => TFIDF  => Feature Vector**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/yahoonnlp.png)

comparative evaluation on the following Classification algorithms using different feature vectors (FV1, FV2, FV3)**

**1)Random Forest**


**Using yahoo dataset**

**1)FV1: Data => NLP => TF==> Feature Vector**

Passed my dataset to the random forest classification algorithm after applying the NLP and TF on it the below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/randomtf.png)

**2)FV1: Data => NLP => TFIDF=> Feature Vector**

Passed my dataset to the random forest classificatiolgorithm after applying the NLP and TF on it the below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/rf.png)

**3)FV3: Data => TFIDF  => Feature Vector**

Passed my dataset to the random forest classification algorithm after applying the NLP and TF on it the below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/rf.png)

**2)Naïve Bayes**

**Using yahoo dataset**

**1)FV1: Data => NLP => TF==> Feature Vector**

Passed my dataset to the naive bayes classification algorithm after applying the NLP and TF on it the below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/yahoonaivetf.png)

**2)FV2: Data => NLP => TFIDF => Feature Vector**

Passed my dataset to the random forest classification algorithm after applying the NLP and TF on it the below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/yahoonaive.png)

**3)FV3: Data => TFIDF  => Feature Vector**

Passed my dataset to the random forest classification algorithm after applying the NLP and TF on it the below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/yahoonaive.png)

**3)Decision Tree**

**Using yahoo dataset**

**1)FV1: Data => NLP => TF==> Feature Vector**

Passed my dataset to the decision tree classification algorithm after applying the NLP and TF on it the below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/dtt2.png)

**2)FV2: Data => NLP => TFIDF => Feature Vector**

Passed my dataset to the decision tree classification algorithm after applying the NLP and TF on it the below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/dt3.png)


**3)FV3: Data => TFIDF  => Feature Vector**

Passed my dataset to the decision tree classification algorithm after applying the NLP and TF on it the below screenshot will show the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/dt3.png)

**e.Report your insights on each of the task.**

Using the dataset with NLP and then TF and then applying any algorithm will improve the accuracy.

***

**Question and Answering**

***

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

