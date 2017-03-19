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
