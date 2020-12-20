This implement dw_graph_algorithms that represents a Directed (positive) Weighted Graph Theory Algorithms including:
0. clone (); (copy)
1. init (graph);
2. isConnected (); // strongly (all ordered pais connected)
3. double shortestPathDist (int src, int dest);
4. List <node_data> shortestPath (int src, int dest);
5. Save (file); // JSON file
6. Load (file); // JSON file

graph-Is an abstract representation of a set of nodes and edge,
each edge has a weight,
It is possible to have a route from node to another node.

init(directed_weighted_graph g)
Init the graph on which this set of algorithms operates on.

getGraph()
Return the underlying graph of which this class works.

copy()
Compute a deep copy of this weighted graph,
By going through all the nodes in the graph using an iterator.
and creating a list of neighbors and sides corresponding to each node using iterator