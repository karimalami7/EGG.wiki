We have studied the time reachibility problem presented in **TimeReach: Historical Reachability Queries on Evolving Graphs**, which consists of asking whether it exists a path between two nodes in a specified interval of time.

We have implemented two solutions for this problem:

1.  based on the work done in the article, called Disjunctive BFS, which returns yes, if there is at least one snapshot of the specified interval where the nodes are connected. The input graph is in version graph format. This algorithm is a Breadth First Search that tests each time if the path between two nodes is valid during the specified interval, if not, this path is pruned.

2. querying our rdf output by **SPARQL** script with apache JENA.

