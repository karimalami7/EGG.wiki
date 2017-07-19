# Scalability

In order to evaluate the [scalability](https://github.com/karimalami7/EGG/tree/master/demo/scalability), we have run **EGG** with several use cases and different sizes.

We evaluate scalability with respect to two parameters: size of the static graph in **gMark** and number of snapshots in **EGG** configuration. 
Hence, for every use case, we have two types of scalability experiments:

* fix the number of snapshots in **EGG** configuration and vary the size of the static graph in **gMark** configuration;

* fix the size of the static graph in **gMark** configuration and vary the number of snapshots in **EGG** configuration.

Next plots show the scalability results for the [social](https://github.com/karimalami7/EGG/tree/master/demo/social), [dblp](https://github.com/karimalami7/EGG/tree/master/demo/dblp), and [trip](https://github.com/karimalami7/EGG/tree/master/demo/trip) use cases.

In all cases, we observe that **EGG** has a **linear time** behavior with respect to the studied parameters.

#### (i) Fix the number of snapshots in **EGG** configuration to 100 and vary the size of the static graph in **gMark** from 100 to 10M nodes

![](https://github.com/karimalami7/EGG/blob/master/demo/scalability/interval_social.png)

![](https://github.com/karimalami7/EGG/blob/master/demo/scalability/interval_dblp.png)

![](https://github.com/karimalami7/EGG/blob/master/demo/scalability/interval_trip.png)

#### (ii) Fix the size of the static graph in **gMark** configuration to 100K nodes and vary the number of snapshots in **EGG** configuration from 10 to 1000

![social](https://github.com/karimalami7/EGG/blob/master/demo/scalability/size_social.png)

![dblp](https://github.com/karimalami7/EGG/blob/master/demo/scalability/size_dblp.png)

![trip](https://github.com/karimalami7/EGG/blob/master/demo/scalability/size_trip.png)

We provide the possibility to reproduce our scalability results by running the [scalability script](https://github.com/karimalami7/EGG/blob/master/demo/scalability/scalcalc.pl).