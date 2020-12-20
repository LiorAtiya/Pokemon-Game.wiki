This implement edge_data that represents the set of operations applicable on a
directional edge(src,dest) in a (directional) weighted graph.

**Edge(int src, int des, double w)**
A constructor method that defines default values for edge.

**getSrc()**
Return the id of the source node of this edge.
    
**getDest()**
Return the id of the destination node of this edge.

**getWeight()**
Return the weight of this edge (positive value).

**getInfo()**
Returns the remark (meta data) associated with this edge.

**setInfo(String s)**
Defines a new value (meta data) associated with this edge.

**getTag()**
Returns the tag value associated with this edge (used for color definition).

**setTag(int t)**
This method allows setting the "tag" value for temporal marking an edge - common
practice for marking by algorithms.

**toString()**
The method returns a string that represents the values of a edge in the graph.
 