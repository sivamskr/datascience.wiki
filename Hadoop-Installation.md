
* Install Java
* Install Hadoop
* Start daemon services (StartAll.sh)  - Name Node and Data Node
  - every time you start Name Node
    it will read fsimage and edits and applies fsimage to edits. Now this is updated and fsimage is freshly created and the old one is truncated. [Only when name node start]

Secondary Name Node/Check point server:
This reads the edits and updates the fsimage periodically to switch as a Name Node quickly in case of Name Node failure.

Edge Node : Client access Name Node  through edge node

Client : machine with Hadoop software.


stores data in terms of files and developed for batch processing and then now developed to real time as well -rack awareness.


# Hadoop on Linux


Operation Modes of Hadoop 
1. Stand alone mode (map-reduce job runner ) : No Hadoop daemons launched
2. Pseudo distributed mode           : Single machine will run all daemon process in separate jvms
3. Fully distributed mode (actual prod impl) : More than one node is used.

Configuration Files

hadoop-env.sh    : Java Home path
core-site.xml    : Common lib properties
hdfs-site.xml    : Properties relaated to hdfs (like block size, replication factor)
mapred-site.xml  : Choose the framework for map reduce
yarn.xml         : 


* Install Java >= JDK1.7
* Download tar file
* Untar the file
* Update .bashrc file in your system.
* update the configuration files - (based on the mode of operation )
* Configure SSH  so that master can communicate with slaves without any password.
* Start daemons - StartAll.sh
* hadoop namenode -format







To configure multiple data nodes, you need to modify the slaves file