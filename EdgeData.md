_**The class hold a edge from Source node to edge node.**_

_parameters:_
***
* **src** - The source of the edge.
* **dest** - The destination of the edge.
* **weight** - The weight of the edge.
* **tag** - Integer value that helps with algorithems.
* **info** - String matadata that helps with algorithems.

_Constructors:_
***
* **EdgeData(node_data src,node_data dest)** - initiate src and dest.
* **EdgeData(node_data src,node_data dest,double weight)** - initiate src, dest and weight.

_Methods:_
***
* **getSrc()** - Returns the id of the source node of this edge.
* **getDest()** - Returns the id of the destination node of this edge.
* **getWeight()** - Returns the weight of this edge (positive value).
* **getInfo()** - return the remark (meta data) associated with this edge.
* **setInfo(String s)** - Allows changing the remark (meta data) associated with this edge.
* **getTag()** - Temporal data (aka color: e,g, white, gray, black) which can be used be algorithms.
* **setTag(int t)** - Allow setting the "tag" value for temporal marking an edge - common practice for marking by algorithms.