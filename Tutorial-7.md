### Name:Sowmya Yalamanchili

### class id:30

***


# CS5560 Knowledge Discovery Management

***


## TUTORIAL 7

***


**Environment Used:** Protege

***

**Ontology**

Ontology is the philosophical study of the nature of being, becoming, existence and/or reality, as well as the basic categories of being and their relations.[1] Traditionally listed as a part of the major branch of philosophy known as metaphysics, ontology often deals with questions concerning what entities exist or may be said to exist and how such entities may be grouped, related within a hierarchy, and subdivided according to similarities and differences. Although ontology as a philosophical enterprise is highly hypothetical, it also has practical application in information science and technology, such as ontology engineering.

**OWL**

The W3C Web Ontology Language (OWL) is a Semantic Web language designed to represent rich and complex knowledge about things, groups of things, and relations between things. OWL is a computational logic-based language such that knowledge expressed in OWL can be exploited by computer programs, e.g., to verify the consistency of that knowledge or to make implicit knowledge explicit. OWL documents, known as ontologies, can be published in the World Wide Web and may refer to or be referred from other OWL ontologies. OWL is part of the W3C’s Semantic Web technology stack, which includes RDF, RDFS, SPARQL, etc. 

**RDF Schema**

RDF Schema (Resource Description Framework Schema, variously abbreviated as RDFS, RDF(S), RDF-S, or RDF/S) is a set of classes with certain properties using the RDF extensible knowledge representation data model, providing basic elements for the description of ontologies, otherwise called RDF vocabularies, intended to structure RDF resources. These resources can be saved in a triplestore to reach them with the query language SPARQL.

The first version[1][2] was published by the World-Wide Web Consortium (W3C) in April 1998, and the final[3] W3C recommendation was released in February 2004. Many RDFS components are included in the more expressive Web Ontology Language (OWL).

**SPARQL**

SPARQL (pronounced "sparkle", a recursive acronym[2] for SPARQL Protocol and RDF Query Language) is an RDF query language, that is, a semantic query language for databases, able to retrieve and manipulate data stored in Resource Description Framework (RDF) format.[3][4] It was made a standard by the RDF Data Access Working Group (DAWG) of the World Wide Web Consortium, and is recognized as one of the key technologies of the semantic web.[citation needed] On 15 January 2008, SPARQL 1.0 became an official W3C Recommendation,[5][6] and SPARQL 1.1 in March, 2013.[7]

SPARQL allows for a query to consist of triple patterns, conjunctions, disjunctions, and optional patterns.


**DL**

The DL Query tab provides a powerful and easy-to-use feature for searching a classified ontology. It comes with the standard distribution of Protégé Desktop (versions 4, 5 and above), both as a tab and also as a view widget that can be positioned into any other tab. The query language (class expression) supported by the plugin is based on the Manchester OWL syntax, a user-friendly syntax for OWL DL that is fundamentally based on collecting all information about a particular class, property, or individual into a single construct, called a frame.


***

## 1.In Class Question

**Generate a knowledge graph (ontology learning) as explained in tutorial in the following manner.**

### i.Create  a class hierarchy (classes) for a given domain (e.g., Food, Family) containing atleast 5 classes

I have taken my dataset regarding the superbowl football game and then I have passed the dataset and generated the triplets using openie and the wordnet and then created the classes based on the rules.The below screenshot will depicts the same.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/71.png)

***

### ii.Create properties by specifying domains (subjects) and ranges (objects) (at least 5 properties)

I have created the data and object properties and the below screenshots will show the result of the output of the various properties and individuals.

**Object Properties:**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/73.png)


**Data Properties:**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/74.png)


**Individuals:**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/75.png)

***

### iii.Prepare a paragraph (in the same domain with your ontology) containing at least 5 sentences (containing at least 10 instances)

Super Bowl 50 was an American football game to determine the champion of the National Football League (NFL) for the 2015 season.
The American Football Conference (AFC) champion Denver Broncos defeated the National Football Conference (NFC) champion Carolina Panthers 24–10 to earn their third Super Bowl title.
The game was played on February 7, 2016, at Levi's Stadium in the San Francisco Bay Area at Santa Clara, California.
As this was the 50th Super Bowl, the league emphasized the "golden anniversary" with various gold-themed initiatives, as well as temporarily suspending the tradition of naming each Super Bowl game with Roman numerals (under which the game would have been known as "Super Bowl L"), so that the logo could prominently feature the Arabic numerals 50.
The Panthers finished the regular season with a 15–1 record, and quarterback Cam Newton was named the NFL Most Valuable Player (MVP). They defeated the Arizona Cardinals 49–15 in the NFC Championship Game and advanced to their second Super Bowl appearance since the franchise was founded in 1995. The Broncos finished the regular season with a 12–4 record, and denied the New England Patriots a chance to defend their title from Super Bowl XLIX by defeating them 20–18 in the AFC Championship Game. They joined the Patriots, Dallas Cowboys, and Pittsburgh Steelers as one of four teams that have made eight appearances in the Super Bowl.

***

### iv.Generate a knowledge graph including new Individuals and new Triplets by the execution of the knowledge graph generation program.

I have visualized my ontology using the Webowl pulgin and the below screenshots will also depicts the triplets generated for the dataset.

**Triplets:**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/72.png)

**Knowledge Graph Generation**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/7.png)


***

### v.Design at least 5 questions and  execute the DL queries with your new knowledge graph

The below mentioned screenshots will depict the questions and answering system that was performed on the ontology that was generated


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/76.png)


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/77.png)


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/78.png)


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/79.png)


![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/80.png)


### vi.Visualize ontologies and report about your results/observations from the steps 1-5

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/8.png)

***

## 2.Take Home Question

### i.Design your own ontology (classes, hierarchy, object and data properties) based on two datasets from the following datasets

**a.Your own data**

**b.Stanford data https://rajpurkar.github.io/SQuAD-explorer/**

**c.Yahoo! Answer data (The training datacontains 2,698 questions, already labeled with one of the following 7 categories. The test data contains 1,874 questions that are unlabeled).**

I have taken the 2 datasets from the domain schools one from stanford data and the other from the Yahoo data and combined them into the single dataset and created the ontology for that.

**Stanford Data representing the Private Schools:**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/squad.png)

**Yahoo Dataset Representing the Education domain:**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/yahoodata.png)



***

### ii.Automatically create a set of individuals and  triplets from your dataset based on classes and properties in your ontology

The below screenshots will depicts the creation of the object properties,data properties,individuals and triplets for the dataset specified.

**Object Properties:**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/22.png)

**Data Properties:**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/33.png)

**Individuals:**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/44.png)


**Triplets:**

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/11.png)


***

### iii.Formulate at least 10 valid and informative queries, implement them using DL queries, and execute them by mapping questions to DL queries. Report the results

The following screenshots will depicts the 10 DL queries that were applied to our dataset.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/111.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/222.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/333.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/444.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/555.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/666.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/777.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/888.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/999.png)

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/last.png)


***

### iv.Conduct Machine Learning Tasks with the Yahoo Questions/Answers datasets at https://umkc.box.com/s/4cvpv05cxets8jb2t5qf5vqvwoyrgxe3(at least 3 categories)

The below screenshots will depicts the output of the machine learning tasks

Naive Bayes:

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/naivenlp1.png)


Random Forest:

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/rf.png)



Decision tree: 

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial5/documentation/dt1.png)



***



### Visualize ontologies and report your results and observations on  (i), (ii), (iii), (iv) questions

The below screenshot will depcits the ontology that was visualized using the webowl plugin.

![](https://github.com/sowmya5c6/CS5560sowmyaLabassignment/blob/master/Tutorial7/documentation/eduowl.png)



***
