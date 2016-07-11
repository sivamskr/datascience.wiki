

Replicate data : Availability

Default replication factor: 3

It is a journalising file system

Streaming access pattern (WORA) - immutable

Hadoop Cluster : Group of machine connected 
* Master - Slave architecture      (Total No of nodes : Master nodes + Slave nodes)
* HDFS block size 128 MB (vs 4 KB in NTFS) . This also reduces the meta size information.
If block size was set to less than 64, there would be a huge number of blocks throughout the cluster, which causes        Name Node to manage an enormous amount of metadata.



* Whenever file stored on Hadoop, it is split into chunks and How code works on part of data as the machine has only part of data?
* How will the retrieval happen when we store some other data in the same block(separation)?



# Meta Data Vs Data

                                  Deamon 
Master Node : Meta Data        :  Name Node
Slave Node  : Actual Data      :  Data Node

Every slave sends "heart beat" and "block reports" periodically to master node to tell that it is alive

File to block mapping:
Mapping of details of each file --->  blocks ---> data node details


FSImage : read only file : snapshot of entire file system at a given point of time.
edits : transaction log - changes that happen in file system meta data

