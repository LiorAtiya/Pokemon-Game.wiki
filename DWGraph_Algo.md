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

isConnected()
Returns true if and only if (iff) there is a valid path from the EVREY node to each,
by checking if there is a node in the graph
that the method did not reach him from all the other nodes.

The test is done by scan on all the nodes using an iterator
this method checks if there is a proper route from the src to the rest of the nodes by marking
all the nodes that have a suitable route from the src using the Dijkstra algorithm.
Then by switching with an iterator, check if there is a node in the graph whose weight value is Double.MAX_VALUE.
there is no path from all node to any nodes and the graph is not linked.

shortestPathDist(int src, int dest)
Returns the shortest path length between src and dest
by implementing a dijkstra algorithm.
if there is no such path -> returns -1.
  
The algorithm gets the start and destination value and first goes over all the nodes in the graph using an iterator
and updates the tag value to Double.Max_Value.
Then insert the source node into the PriorityQueue structure which allows to say priority (this priority was set
by the comperator in class) and thus arrange the node with the shortest route at the top of the queue.
The algorithm then passes over neighbors by using iterator of each vertex starting from src and removes
from the queue the neighbor with the shortest route.
Which ensures that we will not be able to reach every junction with a shorter route.
Will finally return the tag value of the destination node.