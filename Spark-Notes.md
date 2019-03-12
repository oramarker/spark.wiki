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

### Wide dependency
If one partition contributes to more than one partition.
