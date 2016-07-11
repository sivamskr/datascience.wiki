Big Data is modeled by 4 Vs

* Volume   : Scale of data
* Velocity : Speed of Data
* Variety  : Structured - semi structured - Unstructured
* Veracity : Uncertainty.

Now what is the problem with this?

# RDBMS systems:
-----------------
Data ----> ETL(Data Preparation) ---> (organised data)  ---> Data Warehouse

* RDBMS can work with only Structured data.Cannot work with semi structured - Unstructured
* RDBMS has scale up architecture. Operations become complex with this.(Views/Joins) So they are not fit in big data scenarios.
* Most optional for OLTP because of index. But when it comes to OLAP,



# Big Data Technologies

* NoSQL Database : Non relational - Distributed(data across machines) - horizontally scalable - schema free(no need to define the data model)
  They don't have the concept of joins.
    +Key value (index is the key) : ex Amazon shopping cart       : Redis , Amazon S3     : Quick Login
    +Column family                : Data stored in columns.       : Cassandra, HBase      : Sentiment Analysis
    +Document                     : JSON data model               : MongoDB, CouchBase      
    +Graph                        : stores data in nodes,edges    : Google Maps

* Hadoop
  open source distributed framework that can store and process big data.


# Hadoop

Approaches:
* Distributes data on storage
* Implemented on commodity hardware
* Brings code to data. Normally we bring data to the code and run the code.

Components
* HDFS
* Map Reduce (Programming model for processing data in HDFS)

Big Data Analytics :Analyzing the data and providing insights for a better decision on B2B, B2C 

Batch Processing : Working on the existing data.



Data Storage : HBase
Data Integration : Sqoop, Flume
Data Analysis   : Pig , Hive Mahout
Data Orchestration : Zookeper


Flume : Data Collection system used to move large files( log files) to Hadoop
Sqoop : Data Collection system used RDBMS to Hadoop





