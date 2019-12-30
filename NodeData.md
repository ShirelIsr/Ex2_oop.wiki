_**This class will hold a nodes in the graph, implements node_data.**_

_Parameters:_
***
* **key **- The ID of the node.
* **location **- The location of the code.
* **weight** - the weight between 2 given nodes.
* **tag **- Integer useful for algorithems.
* **info **- a matadata String useful for algorithems.

_Constructors:_
***
* **NodeData(int key,Point3D Location)** - gets key and location.
* **NodeData(int key,Point3D Location,double weight,int tag)** - gets key, location, weightand tag.
* **NodeData(node_data node)** - gets node_data.

_Methods:_
***
* **getKey()** - Return the key (id) associated with this node.
* **getLocation()** - Return the location (of applicable) of this node, if none return null.
* **setLocation(Point3D p)** - Allows changing this node's location.
* **getWeight()** - Return the weight associated with this node.
* **setWeight(double w)** - Allows changing this node's weight.
* **getInfo()** - return the remark (meta data) associated with this node.
* **setInfo(String s)** - Allows changing the remark (meta data) associated with this node.
* **getTag()** - Temporal data (aka color: e,g, white, gray, black) which can be used be algorithms.
* **setTag(int t)** - Allow setting the "tag" value for temporal marking an node - common practice for marking by algorithms.