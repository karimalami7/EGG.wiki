We have studied the time reachibility problem presented in **TimeReach: Historical Reachability Queries on Evolving Graphs**, which consists of asking whether it exists a path between two nodes in a specified interval of time.

We have implemented two solutions for this problem:

1.  based on the work done in the article, called Disjunctive BFS, which returns yes, if there is at least one snapshot of the specified interval where the nodes are connected. The input graph is in version graph format. This algorithm moves from a node to its successors with testing each time if the path between the two nodes is valid during the specified interval, if not, this path is pruned.

2. querying our rdf output by **SPARQL** script with apache JENA. As our rdf output is constitued of named graphs which describes the triples valid in a one snapshot. We specify then the named graphs of the interval, the source subject, the target object and the predicate.

NB: we use limited recursion i.e., "a{,10}" instead of "a*" because of the limited performance of the SPARQL in handling regular path queries.



