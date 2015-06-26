# OOM Killer

When running the Mammoth application on a cluster such as ETH's DCO, you might encounter mysterious failures with nothing more than an ExecutorLost error message. If the logs of the executor and the driver do not specify anything or indicate that the process was killed with exit code 137, you might have run into the OOM Killer.

## What is the OOM Killer?
The OOM Killer is a part of the linux kernel that decides to kill processes when the system runs low on memory. Linux overcommits memory and allows any application to allocate more memory, even when the system's memory is completely full. When such an overcommital happens, the kernel picks the "least harmfull" process to kill (e.g. something that is not system-critical but is using a lot of memory). Typically this will be the JVM running the large spark executor as it is not a critical system process that is using a lot of memory.

You can check if a process has been killed by the oom-killer by running `cat /var/log/messages* | grep "kill"`. This should show you the OOM-Killer's invocations. Look for when it kills a java process and compare the date/time to when you lost an executor.

## Why is the server running out of memory?
During the setup of the spark system on the cluster you will typically give your executors a fixed amount of memory (e.g. 100GB). If something in your program tries to allocate more memory than the allocated 100GB, the JVM will gracefully throw an out-of-memory exception. Because the JVM will never allow itself to grow beyond the specified 100GB, it can not be the cause of the memory problems that trigger the OOM-Killer.

A more indepth look seems to indicate that the `/tmp` directory might be the culprit. You can create an arbitrarily large file in the `/tmp` directory by running `fallocate -l 20G /tmp/testfile`. Check the amount of available memory before and after creating this file using the `free -lhm` command. You will notice that the created file is stored in RAM as cache. Since Spark will typically spill to disk in the `/tmp` folder, it might be causing the out of memory errors.

## How to solve this problem
I have not yet found a proper way to deal with these problems. One solution is [to exclude the java executor from the OOM Killer](http://backdrift.org/oom-killer-how-to-create-oom-exclusions-in-linux), but then it might just kill another critical process. Another solution is to decrease the size of the JVM, but that is far from ideal.