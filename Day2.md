NoSQL can be used in place of HDFS  


********************************

     Map-Reduce /Spark/Tez
      (Processing data)
********************************

      YARN (compute layer)

********************************
     HDFS /NoSQL (Storage)
********************************


Yarn: Cluster management system.


Map-Reduce : Programming model used to process data already present in HDFS.

Map Phase : Directly works with input data and implement logic of program.
Reduce Phase : Aggregation/Collate results into final result.


Data Locality : Code running on data


If not defined explicitly  input split size = block size.

No of input splits = No of mappers

Input split: Unit of data taken by mapper




MR understands only key -value pairs.

#How Map Reduce Works.

Input | Map | Sort and Shuffle | Reduce | Output.




Job : entire MR is called Job
Task : Each thing of MR is called Task.



Daemon Process:
Job Tracker    : Job submission, Job Initiation, Job co-ordination , Job Monitoring , Job Scheduling
Task Tracker   : Job execution ; It is not executed on all nodes but






