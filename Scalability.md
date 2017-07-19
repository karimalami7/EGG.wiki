# Scalability

In order to evaluate the [scalability](https://github.com/karimalami7/EGG/tree/master/demo/scalability), we have run **EGG** with several use cases and different sizes.

We evaluate scalability with respect to two parameters: (i) size of the static graph in **gMark** and (ii) number of snapshots in **EGG** configuration. 
Hence, for every use case, we have two types of scalability experiments:

* fix the size of the static graph in **gMark** configuration and vary the number of snapshots in **EGG** configuration

* fix the number of snapshots in **EGG** configuration and vary the size of the static graph in **gMark** configuration.

Next plots show the scalability informations by running [social](https://github.com/karimalami7/EGG/tree/master/demo/social), [dblp](https://github.com/karimalami7/EGG/tree/master/demo/dblp) and [trip](https://github.com/karimalami7/EGG/tree/master/demo/trip) use cases, 

First evaluation, we fix the number of snapshots to 100, and vary size of static graph from 100 to 10000000.

![](https://github.com/karimalami7/EGG/blob/master/demo/scalability/interval_social.png)

![](https://github.com/karimalami7/EGG/blob/master/demo/scalability/interval_dblp.png)

![](https://github.com/karimalami7/EGG/blob/master/demo/scalability/interval_trip.png)

Second evaluation, we fix the size of the static graph to 100000 nodes, and vary the number of snapshots from 10 to 1000.

![social](https://github.com/karimalami7/EGG/blob/master/demo/scalability/size_social.png)

![dblp](https://github.com/karimalami7/EGG/blob/master/demo/scalability/size_dblp.png)

![trip](https://github.com/karimalami7/EGG/blob/master/demo/scalability/size_trip.png)

We can see that the running time is linear compared to the size of static graph or number of snapshots.

We provide for the user, the possibility to evaluate scalability with other use cases by running the [scalability script](https://github.com/karimalami7/EGG/blob/master/demo/scalability/scalcalc.pl) 