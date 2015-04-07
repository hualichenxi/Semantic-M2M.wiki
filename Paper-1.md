# Basic Info
### Candidate Titles:
1. Semantic Web of Things: Elastic semantic  engine for OneM2M applications(A、B、C)  
2. An efficient semantic spatial-temporal processing engine for IOT applications(D、E、F、G)  
ISWC: Towards Semantic Web of Things: An Efficient Semantic Processing Engine for M2M/IoT applications. 

IoT: What does Semantic means to M2M: An Elastic Semantic Engine for OneM2M applications.

### Publishing Targets:
A. IEEE International Conference on Internet of Things（5月4日）    
B. IEEE World Forum on Internet of Things(6月15日)  
C. International Conference on Information Processing in Sensor Networks（10月）  
D. Journal of Web Semantics      
E. International Journal on Semantic Web and Information Systems      
F. International Journal of Web and Grid Services    
G. Knowledge and Information Systems     

# Overview
## Motivation

With the advances in sensor data collection and communication technologies, such as pervasive and embedded devices, RFID Technology and M2M paradigm have lead to a large number of connected smart devices along with the web and continuously transmit their data over time.  It is estimated that there will be around 25 billion devices connected to the Internet by 2015 and 50 billion by 2020 (Evans, 2011). Such a stunning number of highly distributed and heterogeneous devices will generate massive, dynamic, various, and highly-heterogeneous data. Besides, other large-scale background data also needs to be used to support all kinds of applications. This poses great challenges to the integration, process and analysis of data.  

Several Challenges for IOT: Big, streaming, spatial, variety.  The Semantic Web technologies are viewed as a key for the development of IOT. In specific, it serves as the following three purposes: First, it provide us with a good way to resolve the problems of inter-operability and integration within this heterogeneous world of IOT resources and devices by defining and reusing some standard semantic concepts. Much efforts have been put on the area. For example, ontologies such as the W3C’s SSN ontology (Lefort et al., 2011; Compton et al., 2012) have been developed, which offers a number of constructs to formally describe not only the sensor resources but also the sensor observation and measurement data. Thus, the Internet of Things will become a Semantic Web of Things(SWT) after encapsulating the semantically enriched descriptions to IOT data.

Secondly, the Semantic Web provides a seamless interface to facilitate the interactions of SWT and other existing non-IOT knowledge or services such as Linked Data, DBpedia, LinkedGeodata, various kinds of Web Services and so on. So the SWT, along with the background knowledge, will create a more widely connected world-Semantic Web of Everything(SWeT), which have billions of people, sensors, objects and ‘things’ connecting each other is changing the way organizations and consumers interact with each other and the environment around them.

At last, applying the semantic query and reasoning technologies can help us analyze and mine the SWeT data to have a better understanding about our physical world.

However, considering the another two characteristics of IOT data: dynamics and scale, current Semantic Web still exists many limitations:   

In fact, the overall architecture of SWeT can be summarized in figure 1, which including machine layer, communication layer, semantic 

## Major Contributions
### 1. We propose a elastic and scalable framework for processing large-scale real-time spatial-temporal data.
### 2. We give corresponding formal definitions and identify several typical application scenarios
### 3. We evaluate our system.
# Problems Specification
<Describe the problem using formal definitions>
Given a background knowledge B and a set of real-time sensor data that comes from the heterogeneous environment, denoted as D(st)k, s represents the spatial location, t is the temporal notation, k represents the ids of the different sensors in a certain spatial location.   

![data model from the semantic perspective](https://raw.githubusercontent.com/wiki/hualichenxi/ST-RDF/images/data%20model%20from%20the%20semantic%20perspective.png)

Other definitions:

Window:

Sliding Window:

Valid Window:

Computing Window:


# Approach & Solution
## General Description
## Methods or Models
![logical schema for the M2M applications](https://raw.githubusercontent.com/wiki/hualichenxi/ST-RDF/images/logical%20schema.png)

# Experiment Design


## Experiment 1
We evaluate the throughout for different basic operators in the ST-RDF with varied nodes.

### Goal
1. show the throughout of operators
2. show the scalability of operators

### Design 1: operators
1. triple matching operator with 10k,100k... concurrent triple patterns: this is the basic function for streaming query
2. spatial range query operator with 10k, 100k... concurrent spatial within queries: this is the basic function for spatial query.
3. binary join: streaming+static(should specify the number of mappings)
4. spatial binary join: streaming+static(Q4)
5. spatial binary join: streaming1+streaming2(Q3)
6. Aggregation 

### Queries  
Q1: Given someone's id, query his GPS  
Q2: Given a region, query the people within the region    
Q3: Query buses's GPS and their driver     
Q4: Given a people, query his nearby restaurants    
Q5: Given a people, query his nearby taxies    
Q6: Given a sensor, query the average value for the sensor    

### Results


## Experiment 2  
In the experiment, we give some common application scenarios of ST-RDF in the M2M background. 

### Goal
1. show the functionality and generality of ST-RDF by using some common examples in the M2M background   

### Design 2  
### Queries

1. query the people(bus、taxis) within a region  
2. query the average of AQI/PM2.5 within a region  
3. query the taxies/friends near a people   
4. query the parks/res near a people   
5. query the parking lots/available bikes near a car/people  


Query1:

Select ?t where {

?t type "taxi(bus、people、friends)"

Stream: ?t hasGeo ?g[T1]

Filter Within(?g, Polygon)

}


Query2:

Select Average(?t) where {

?t hasGeo ?g

?t type "PM2.5/AQI"

Stream: ?t hasValue ?v[T1]

Filter Within(?g, Polygon)

}


Query3:

Select ?t where {

?p name "Jack"

?t type "taxi"

Stream1: ?p hasGeo ?g1[T1]

Stream2: ?t hasGeo ?g2[T2]

Filter Distance(?g1, ?g2)<"2km"

}


Query4:

Select ?park where {

?people name "Jack"

?park type "park"

?park hasGeo ?g1

Stream: ?people hasGeo ?g2[T1]

Filter Distance(?g1, ?g2)<"1km"

}


Query5:

Select ?p where {

?car hasID "001"  

?p type "park"

?p hasGeo ?g1

Stream1: ?car hasGeo ?g2[T1]

Stream2: ?p hasSpots ?num 

Filter Distance(?g1, ?g2)<"1km"

Filter ?num>10

}


# Literature Survey & Related Work
1. A Native and Adaptive Approach for Unified Processing of Linked Streams and Linked Data
2. C-SPARQL: A CONTINUOUS QUERY LANGUAGE FOR RDF DATA STREAMS
3. Strabon: A Semantic Geospatial DBMS
4. Deep integration of spatial query processing into native RDF triple stores
Andreas

## (Sub domain 1)
1. (Article title): what has been done? what's the difference between their work and yours? 
2. 
## (Sub domain 2)