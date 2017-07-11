To emphasize the ease of realizing empirical evaluations on top of EGG, we will present a performance comparison
of approaches for answering historical reachability queries, a problem introduced in the article [**TimeReach: Historical Reachability Queries on Evolving Graphs**](http://openproceedings.org/2015/conf/edbt/paper-89.pdf).

We focus on the _disjunctive semantics_ of historical reachability queries, which asks whether there exists a path between two nodes in a specified interval of time.

We have implemented and evaluated the performance of two approaches for solving the aforementioned problem:

1.  based on the work done in the article, called Disjunctive-BFS, which returns yes, if there is at least one snapshot of the specified interval where the nodes are connected. The input graph is in version graph format. This algorithm moves from a node to its successors with testing each time if the path between the two nodes is valid during the specified interval, if not, this path is pruned.

2. querying our RDF output by **SPARQL** script with [Apache Jena](https://jena.apache.org/). As our RDF output consists of named graphs which describes the triples valid in a one snapshot. We specify then the named graphs of the interval, the source subject, the target object and the predicate.

NB: we use limited recursion i.e., "a{,10}" instead of "a*" because of the limited performance of the SPARQL in handling regular path queries.

We have run two experiments that we have found relevant as they express difference between the two approaches: 

1. we fix size of static graph output of gMark (100K nodes, 500K edges), fix interval size in the disjunctive historical reachability query (10 snapshots) and vary the number of snapshots.
![](https://github.com/karimalami7/EGG/blob/master/demo/system_evaluation/exp1.png)

*  Small \# of snapshots (10): SPARQL is on average better than D-BFS for small graphs and has less variance. 
On the other hand, D-BFS has an important variance: its time depends on the how close are the input nodes.

* Medium \# of snapshots (100): D-BFS still has more variance, but on average is better than SPARQL.

* Large \# of snapshots (1000): D-BFS returns in reasonable time, whereas SPARQL gives a java exception (out of memory).

2. we fix size of static graph output of gMark as above, fix number of snapshots to 100 and vary the interval size in the disjunctive historical reachability query: 1, 10, 50, 100.
![](https://github.com/karimalami7/EGG/blob/master/demo/system_evaluation/exp2.png)

* SPARQL needs almost constant time (i.e., has less variance) in the sense that its performance is not affected by the size of the query interval.

* D-BFS tends to give a better time for the queries with large intervals since if two nodes are historically-reachable, there are more chances that this is discovered and output earlier in the algorithm's execution.