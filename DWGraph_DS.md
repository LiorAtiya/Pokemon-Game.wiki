This implement directed_weighted_graph that represents a directional weighted graph.
The interface has a routing system or communication network at the top -
And must support a large number of nodes (over 100,000) ..
Which is really different methods of operation in the chart itself and at the vertices in the chart
Vertices - contains all the nodes in the graph using HashMap.
Neighbors - Contains a hashap of nodes that have a path from a given node using HashMap within HashMap.
countMC- Represents the number of changes made to the graph (adding a vertex and more ..).
edgeSize- Contains the number of edges in the graph.

 This implement edge_data that represents the set of operations applicable on a
 directional edge(src,dest) in a (directional) weighted graph.

**DWGraph_DS()**
A constructor that sets default values for a graph.

**addNode(node_data n)**
this method add a new node to the graph with the given node_data.
If such a node exists, nothing will be done.

**getNode(int key)**
Return the node_data by the node_id.

**connect(int src, int dest, double w)**
Connecting an edge from node 1 to node 2 by their key.
(if there is a edge between them nothing is done).
And the weight for the edge.

**getEdge(int src, int dest)**
returns the data of the edge (src,dest), null if none.

**getV()**
This method returns a pointer (shallow copy) for the
collection representing all the nodes in the graph.

**getE(int node_id)**
This method returns a pointer (shallow copy) for the
collection representing all the edges getting out of
the given node (all the edges starting (source) at the given node).

**removeNode(int key)**
 Deletes the node (with the given ID) from the graph -
 and removes all edges which starts or ends at this node.

**removeEdge(int src, int dest)**
Deletes the edge from the graph that connects the two given nodes.

**nodeSize()**
Returns the number of vertices (nodes) in the graph.

**edgeSize()**
Returns the number of edges (assume directional graph).

**getMC()**
Returns the Mode Count - for testing changes in the graph.

## *Private class - Edge*
This implement edge_data that represents the set of operations applicable on a directional edge(src,dest) in a (directional) weighted graph.

**Edge(int src, int des, double w)** A constructor method that defines default values for edge.

**getSrc()** Return the id of the source node of this edge.

**getDest()** Return the id of the destination node of this edge.

**getWeight()** Return the weight of this edge (positive value).

**getInfo()** Returns the remark (meta data) associated with this edge.

**setInfo(String s)** Defines a new value (meta data) associated with this edge.

**getTag()** Returns the tag value associated with this edge (used for color definition).

**setTag(int t)** This method allows setting the "tag" value for temporal marking an edge - common practice for marking by algorithms.

**toString()** The method returns a string that represents the values of a edge in the graph.






