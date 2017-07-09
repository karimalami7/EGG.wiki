We have studied the time reachibility problem presented in **TimeReach: Historical Reachability Queries on Evolving Graphs**, which consists of asking whether it exists a path between two nodes in a specified interval of time.

We have implemented two solutions for this problem:

1.  based on the work done in the article, called Disjunctive BFS, which returns yes, if there is at least one snapshot of the specified interval where the nodes are connected. The input graph is in version graph format. This algorithm moves from a node to its successors with testing each time if the path between the two nodes is valid during the specified interval, if not, this path is pruned.

2. querying our rdf output by **SPARQL** script with apache JENA. As our rdf output is constitued of named graphs which describes the triples valid in a one snapshot. We specify then the named graphs of the interval, the source subject, the target object and the predicate.

NB: we use limited recursion i.e., "a{,10}" instead of "a*" because of the limited performance of the SPARQL in handling regular path queries.

We have run two experiments that we have found relevant as they express difference between the two approaches: 

1. we fix size of static graph output of gMark (100K nodes, 500K edges), fix interval size in the disjunctive historical reachability query (10 snapshots) and vary the number of snapshots.
![](https://github.com/karimalami7/EGG/blob/master/demo/system_evaluation/exp1.png)

2. we fix size of static graph output of gMark as above, fix number of snapshots to 100 and vary the interval size in the disjunctive historical reachability query: 1, 10, 50, 100.
![](https://github.com/karimalami7/EGG/blob/master/demo/system_evaluation/exp2.pdf)

