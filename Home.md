
To distribute the execution of tasks using infinispan, change the execution engine to InfinispanExecutionEngine, to do that follow this steps

#### Step 1: Add dexecutor-infinispan dependency
```xml
  <dependency>
	<groupId>com.github.dexecutor</groupId>
	<artifactId>dexecutor-infinispan</artifactId>
	<version>LATEST_RELEASE</version>
  </dependency>
```
#### Step 2: Build the cache manager

#### Step 3: Create the distributed Executor service using the cache manager

#### Step 4: Use that Distributed Executor Service to construct Distributed execution engine.

#### Step 5: Execution
![](https://reachmnadeem.files.wordpress.com/2016/09/dexecutor-multi-node-infinispan-single-machine.png)

Refer this [example](https://github.com/dexecutor/dexecutor-infinispan/blob/master/src/test/java/com/github/dexecutor/infinispan/Node.java) for more detail

Refer this [Stackoverflow thread](http://stackoverflow.com/questions/39332737/infinispan-distributed-task-execution/) for more insight

Refer this [blog](https://reachmnadeem.wordpress.com/2016/09/10/multi-node-distributed-execution-using-infinispan-and-dexecutor/) for more detail

