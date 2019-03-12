## Basic Concepts
### What is spark?
Spark is a unified computing engine for parallel data process, it tries to tackle big data process problem.

### Spark Session
The sparksession is the way that spark executes user-defined data manipulations across the cluster. one application has an exactly on sparksession.

### DataFrame
DataFrame is a distributed spreadsheet with named columns.

### Partition
Spark breaks up the data into small chunks -- partitions, data frame API does not manipulate the partition manually.

### Transformation narrow dependency
During the transformation, if one partition only contributes to one output partition; it is called narrow dependency.
Spark will perform the pipelining which means spark transform the data in memory.

### Wide dependency
If one partition contributes to more than one partition; Spark will perform shuffling, the results will write to disks.

### Lazy Evaluation
Spark will wait until the last moment to execute the graph of computation instructions; spark can do some optimization with the lazy evaluation.


### Action
An action operation will trigger the spark to compute the result from the series of transformations: count; collect the data to native objects; save the data external data source.
