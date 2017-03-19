### Assumptions & Goals of HDFS
* Hardware Failure
Detection of failure, quick & automatic recovery are core goal of HDFS

* Streaming Data Access
HDFS is more designed for batch processing rather than interactive use by users. Spark is more suited for interactive use of users. Less suited for low latency operations & more for high throughput operation

* Large Data sets
Capability of holding large datasets - GB or PB.

* Simple Coherency Model
Write-Once-Ready-Many access model for files stored in HDFS. File once created, written & closed need not be changed except for appends & truncates.
 
* Moving computation is cheaper than moving Data
Computation is faster when the computation is happening in same datanode where your data is living. This minimized network congestion

##### How to change replication factor for a file
This will change replication factor of a file aalready in HDFS.
Master Node periodically checks if replication factor of a block is sufficient. If not, it will create few blocks.
hadoop fs -setrep -R -w 12 file_in_hdfs

### Namenode & DataNode
* HDFS has master/slave architecture
* HDFS cluster consists of single Namenode/Master & multiple datanodes/salve nodes
* Namenode & Datanode are pieces of software running on commodity machines.
* These machines will be running Linux OS -Free.
* HDFS is built using Java. So, they on anything where Java can run.
* A typical deployment will have dedicated machine for namenode.

### File System Namespace
* HDFS supports traditional hierarchical file org - folders & sub folders
* HDFS does not support hard link or soft link

### Data Replication
* HDFS is designed to store large files across different machines.
* Stores file as sequence of blocks
* HDFS replicates the blocks for fault tolerance.
* Block size & replication factor are configurable per file.
* All blocks except the last block will be of same size
* Replication factor can be specified at file creation time & can be changed later.
* Files in HDFS are write-once( except for append & truncate ) & have strictly one writer.
* Namenode takes all decisions regarding replication of blocks.
* Namenode periodically receives a Hearbeat (Datanode is functioning properly) & Blockreport (Contains list of all blocks o  n datanode)   

Namenode ( Filename, numReplicas, block-ids, ... )
Filename - /users/awantik/data/part-0, r:2 {1,3},
Filename - /users/awantik/data/part-1, r:3 {2,4,5},

### Replica Placement
* Placement of replica very import & distinguishes from other distributed system