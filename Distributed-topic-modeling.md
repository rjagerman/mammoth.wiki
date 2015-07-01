# Distributed topic modeling

In this section we will outline the details of how Mammoth does topic modeling in a distributed way. At a very high level, the principle of a distributed topic model is relatively simple. We split the data set up into manageable partitions. Starting from a topic model β^(t) we compute a topic model on each partition separately. These topic models are then merged into a topic model β^(t+1) using the following formula:

![](images/formula.png)

This entire routine is then repeated, but starting from topic model β^(t+1). The initial topic model β^(0) is typically a randomly generated topic model. The algorithm can be illustrated as follows:

![](images/topic-models.png)

This distributed topic model is very flexible as we can use any existing topic model solver and use it to solve the local topic models. The distributed model is not dependent on the specific implementation of the topic model that you wish to use. A drawback is that we assume that the topic model itself fits into memory. In other words, it is not very scalable in the number of topics or vocabulary size.