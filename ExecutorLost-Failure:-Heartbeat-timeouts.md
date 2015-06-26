# Heartbeat timeouts
When running the Mammoth application, you might notice LostExecutor failures which are described in the error log of the driver as "WARN BlockManagerMasterActor: ... with no recent heart beats: 132228ms exceeds 120000ms"

## Garbage collection
The JVM use garbage collection to manage its memory. There are two types of garbage collection:

1. A short garbage collection (typically in a few milliseconds for small applications)
2. A full "stop-the-world" garbage collection in the full heap (typically in less than a second for small applications)

When your the JVM has much more memory and a lot of objects, the time it takes for garbage collection to run can be quite long. I have noticed full "stop-the-world" garbage collection routines of up to 4 minutes on some DCO nodes.

## Spark heartbeats
Spark periodically checks if workers are still active and running through heartbeat messages send from the workers. These messages also update the status you will see in the Spark UI. By default these heartbeats occur every 10 second and Spark allows for a 120 second timeout before it considers a worker as lost. When a full garbage collection routine hits one of your workers, it can take more than 120 second before it will send the next heartbeat. Although the worker is still active and running, the Spark driver will consider it as lost and restart the tasks.

## How to solve this problem
There are two ways to deal with this problem:

1. Set a larger time out for heartbeats (e.g. 300 seconds). You can specify this in the Spark configuration by setting `spark.network.timeout=300s`.
2. Use less objects in your program. The time it takes for the garbage collection to run is proportional to the amount of objects you have. I recommend using more primitives (Long, Double, Int, etc.) instead of objects. For example: having a very large Array[Double] is relatively harmless as the values are stored as primitives and not objects. This technically counts as 1 object. However, having a very large Array[(Int, Int)] can be very expensive since every Pair in the array counts as an object.