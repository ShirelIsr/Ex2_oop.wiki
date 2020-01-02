_**The class holds a single graph and you can perform algorithm on those graphs.**_

_parameters:_
***


* **graph** - holds the graph.

_Constructors:_
***


* **Graph_Algo()** - inits an empty graph.

_Methods:_
***


* **init(graph g)** - Init this set of algorithms on the parameter - graph.
* **init(String file_name)** - Init a graph from file.
* **save(String file_name)** - Saves the graph to a file.
* **isConnected()** - Returns true if and only if (iff) there is a valid path from EVREY node to each other node. NOTE: assume directional graph - a valid path (a-->b) does NOT imply a valid path (b-->a).
* **shortestPathDist(int src, int dest)** - Returns the length of the shortest path between src to dest
* **shortestPath(int src, int dest)** - returns the the shortest path between src to dest - as an ordered List of nodes: src--> n1-->n2-->...dest (dijkstra).
* **TSP(List targets)** - computes a relatively short path which visit each node in the targets List. Note: this is NOT the classical traveling salesman problem, as you can visit a node more than once, and there is no need to return to source node - just a simple path going over all nodes in the list.
* **copy()** - Compute a deep copy of this graph.

![](![גרף 2](https://user-images.githubusercontent.com/57761478/71671912-02d69280-2d7d-11ea-8db4-027761a13018.jpg))