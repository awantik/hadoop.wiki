### Highlights of MapReduce
* Hadoop MapReduce is a software framework for easily writing applications which process vast amounts of data (multi-terabyte data-sets) in-parallel on large clusters (thousands of nodes) of commodity hardware in a reliable, fault-tolerant manner.
* A MapReduce job usually splits the input data-set into independent chunks which are processed by the map tasks in a completely parallel manner. 
* The framework sorts the outputs of the maps, which are then input to the reduce tasks. 
* Typically both the input and the output of the job are stored in a file-system. 
* The framework takes care of scheduling tasks, monitoring them and re-executes the failed tasks.
* Typically the compute nodes and the storage nodes are the same, that is, the MapReduce framework and the Hadoop Distributed File System are running on the same set of nodes. 
* This configuration allows the framework to effectively schedule tasks on the nodes where data is already present, resulting in very high aggregate bandwidth across the cluster.
* The MapReduce framework consists of a single master ResourceManager, one worker NodeManager per cluster-node, and MRAppMaster per application.
* Minimally, applications specify the input/output locations and supply map and reduce functions via implementations of appropriate interfaces and/or abstract-classes. These, and other job parameters, comprise the job configuration.
* The Hadoop job client then submits the job (jar/executable etc.) and configuration to the ResourceManager which then assumes the responsibility of distributing the software/configuration to the workers, scheduling tasks and monitoring them, providing status and diagnostic information to the job-client.

### Inputs and Outputs

* The MapReduce framework operates exclusively on <key, value> pairs, that is, the framework views the input to the job as a set of <key, value> pairs and produces a set of <key, value> pairs as the output of the job, conceivably of different types.
* The key and value classes have to be serializable by the framework and hence need to implement the Writable interface. 
* Additionally, the key classes have to implement the WritableComparable interface to facilitate sorting by the framework.

**Input and Output types of a MapReduce job:**

(input) <k1, v1> -> map -> <k2, v2> -> combine -> <k2, v2> -> reduce -> <k3, v3> (output)

### MapReduce - User Interfaces
Let us first take the Mapper and Reducer interfaces. Applications typically implement them to provide the map and reduce methods.
Other interfaces - Job, Partitioner, InputFormat, OutputFormat, DistributedCache, IsolationRunner

#### Mapper

* Mapper maps input key/value pairs to a set of intermediate key/value pairs.
* Maps are the individual tasks that transform input records into intermediate records. The transformed intermediate records do not need to be of the same type as the input records. A given input pair may map to zero or many output pairs.
* Mapper implementations are passed to the job via Job.setMapperClass(Class) method. The framework then calls map(WritableComparable, Writable, Context) for each key/value pair in the InputSplit for that task. Applications can then override the cleanup(Context) method to perform any required cleanup.
* Output pairs do not need to be of the same types as input pairs. A given input pair may map to zero or many output pairs. * Output pairs are collected with calls to context.write(WritableComparable, Writable).

* Applications can use the Counter to report its statistics.

All intermediate values associated with a given output key are subsequently grouped by the framework, and passed to the Reducer(s) to determine the final output. Users can control the grouping by specifying a Comparator via Job.setGroupingComparatorClass(Class).

The Mapper outputs are sorted and then partitioned per Reducer. The total number of partitions is the same as the number of reduce tasks for the job. Users can control which keys (and hence records) go to which Reducer by implementing a custom Partitioner.

Users can optionally specify a combiner, via Job.setCombinerClass(Class), to perform local aggregation of the intermediate outputs, which helps to cut down the amount of data transferred from the Mapper to the Reducer.

##### How Many Maps?
* The number of maps is usually driven by the total size of the inputs, that is, the total number of blocks of the input files.
* The right level of parallelism for maps seems to be around 10-100 maps per-node, although it has been set up to 300 maps for very cpu-light map tasks. Task setup takes a while, so it is best if the maps take at least a minute to execute.
* Thus, if you expect 10TB of input data and have a blocksize of 128MB, you’ll end up with 82,000 maps, unless Configuration.set(MRJobConfig.NUM_MAPS, int) (which only provides a hint to the framework) is used to set it even higher.

#### Reducer

* Reducer reduces a set of intermediate values which share a key to a smaller set of values.
* The number of reduces for the job is set by the user via Job.setNumReduceTasks(int).

Overall, Reducer implementations are passed the Job for the job via the Job.setReducerClass(Class) method and can override it to initialize themselves. The framework then calls reduce(WritableComparable, Iterable<Writable>, Context) method for each <key, (list of values)> pair in the grouped inputs. Applications can then override the cleanup(Context) method to perform any required cleanup.

Reducer has 3 primary phases: shuffle, sort and reduce.

##### Shuffle
* Input to the Reducer is the sorted output of the mappers. 
* In this phase the framework fetches the relevant partition of the output of all the mappers, via HTTP.

##### Sort
* The framework groups Reducer inputs by keys (since different mappers may have output the same key) in this stage.
* The shuffle and sort phases occur simultaneously; while map-outputs are being fetched they are merged.

##### Reduce

* In this phase the reduce(WritableComparable, Iterable<Writable>, Context) method is called for each <key, (list of values)> pair in the grouped inputs.
* The output of the reduce task is typically written to the FileSystem via Context.write(WritableComparable, Writable).
* Applications can use the Counter to report its statistics.
* The output of the Reducer is not sorted.

#### How Many Reduces?

The right number of reduces seems to be 0.95 or 1.75 multiplied by (<no. of nodes> * <no. of maximum containers per node>).

With 0.95 all of the reduces can launch immediately and start transferring map outputs as the maps finish. With 1.75 the faster nodes will finish their first round of reduces and launch a second wave of reduces doing a much better job of load balancing.

Increasing the number of reduces increases the framework overhead, but increases load balancing and lowers the cost of failures.

The scaling factors above are slightly less than whole numbers to reserve a few reduce slots in the framework for speculative-tasks and failed tasks.

Reducer NONE

It is legal to set the number of reduce-tasks to zero if no reduction is desired.

In this case the outputs of the map-tasks go directly to the FileSystem, into the output path set by FileOutputFormat.setOutputPath(Job, Path). The framework does not sort the map-outputs before writing them out to the FileSystem.

##### Partitioner
* Partitioner partitions the key space.
* Partitioner controls the partitioning of the keys of the intermediate map-outputs. The key (or a subset of the key) is used to derive the partition, typically by a hash function. 
* The total number of partitions is the same as the number of reduce tasks for the job. Hence this controls which of the m reduce tasks the intermediate key (and hence the record) is sent to for reduction.
* HashPartitioner is the default Partitioner.

##### Counter
* Counter is a facility for MapReduce applications to report its statistics.
* Mapper and Reducer implementations can use the Counter to report statistics.

### Job Submission and Monitoring
* Job is the primary interface by which user-job interacts with the ResourceManager.
* Job provides facilities to submit jobs, track their progress, access component-tasks’ reports and logs, get the MapReduce cluster’s status information and so on.
The job submission process involves:
   1. Checking the input and output specifications of the job.
   2. Computing the InputSplit values for the job.
   3. Setting up the requisite accounting information for the DistributedCache of the job, if necessary.
   4. Copying the job’s jar and configuration to the MapReduce system directory on the FileSystem.
   5. Submitting the job to the ResourceManager and optionally monitoring it’s status.

* Job.submit() : Submit the job to the cluster and return immediately.
* Job.waitForCompletion(boolean) : Submit the job to the cluster and wait for it to finish.

### Job Input
* InputFormat describes the input-specification for a MapReduce job.
The MapReduce framework relies on the InputFormat of the job to:
   1. Validate the input-specification of the job.
   2. Split-up the input file(s) into logical InputSplit instances, each of which is then assigned to an individual Mapper.

The default behavior of file-based InputFormat implementations, typically sub-classes of FileInputFormat, is to split the input into logical InputSplit instances based on the total size, in bytes, of the input files. However, the FileSystem blocksize of the input files is treated as an upper bound for input splits. 
* A lower bound on the split size can be set via mapreduce.input.fileinputformat.split.minsize.

Clearly, logical splits based on input-size is insufficient for many applications since record boundaries must be respected. In such cases, the application should implement a RecordReader, who is responsible for respecting record-boundaries and presents a record-oriented view of the logical InputSplit to the individual task.

* TextInputFormat is the default InputFormat.

If TextInputFormat is the InputFormat for a given job, the framework detects input-files with the .gz extensions and automatically decompresses them using the appropriate CompressionCodec. However, it must be noted that compressed files with the above extensions cannot be split and each compressed file is processed in its entirety by a single mapper.

InputSplit

InputSplit represents the data to be processed by an individual Mapper.

Typically InputSplit presents a byte-oriented view of the input, and it is the responsibility of RecordReader to process and present a record-oriented view.

FileSplit is the default InputSplit. It sets mapreduce.map.input.file to the path of the input file for the logical split.

RecordReader

RecordReader reads <key, value> pairs from an InputSplit.

Typically the RecordReader converts the byte-oriented view of the input, provided by the InputSplit, and presents a record-oriented to the Mapper implementations for processing. RecordReader thus assumes the responsibility of processing record boundaries and presents the tasks with keys and values.


### Job Output 
* OutputFormat describes the output-specification for a MapReduce job.
* The MapReduce framework relies on the OutputFormat of the job to:
* Validate the output-specification of the job; for example, check that the output directory doesn’t already exist.
* Provide the RecordWriter implementation used to write the output files of the job. Output files are stored in a FileSystem.
* TextOutputFormat is the default OutputFormat.

##### OutputCommitter
* OutputCommitter describes the commit of task output for a MapReduce job.
* The MapReduce framework relies on the OutputCommitter of the job to: Setup the job during initialization. For example, create the temporary output directory for the job during the initialization of the job. Job setup is done by a separate task when the job is in PREP state and after initializing tasks. Once the setup task completes, the job will be moved to RUNNING state.
* Cleanup the job after the job completion. For example, remove the temporary output directory after the job completion. Job cleanup is done by a separate task at the end of the job. Job is declared SUCCEDED/FAILED/KILLED after the cleanup task completes.
* Setup the task temporary output. Task setup is done as part of the same task, during task initialization.
* Check whether a task needs a commit. This is to avoid the commit procedure if a task does not need commit.
* Commit of the task output. Once task is done, the task will commit it’s output if required.
* Discard the task commit. If the task has been failed/killed, the output will be cleaned-up. If task could not cleanup (in exception block), a separate task will be launched with same attempt-id to do the cleanup.