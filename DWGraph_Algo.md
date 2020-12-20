**This implement dw_graph_algorithms that represents a Directed (positive) Weighted Graph Theory Algorithms including:**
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

**init(directed_weighted_graph g)**
Init the graph on which this set of algorithms operates on.

**getGraph()**
Return the underlying graph of which this class works.

**copy()**
Compute a deep copy of this weighted graph,
By going through all the nodes in the graph using an iterator.
and creating a list of neighbors and sides corresponding to each node using iterator

**isConnected()**
Returns true if and only if (iff) there is a valid path from the EVREY node to each,
by checking if there is a node in the graph
that the method did not reach him from all the other nodes.

The test is done by scan on all the nodes using an iterator
this method checks if there is a proper route from the src to the rest of the nodes by marking
all the nodes that have a suitable route from the src using the Dijkstra algorithm.
Then by switching with an iterator, check if there is a node in the graph whose weight value is Double.MAX_VALUE.
there is no path from all node to any nodes and the graph is not linked.

**shortestPathDist(int src, int dest)**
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

**shortestPath(int src, int dest)**
returns the the shortest path between src to dest - as an ordered List of nodes:
src--> n1-->n2-->...dest.
By pass the shortest path from the end to the beginning.
If no such path exists return null.
The method sends the given values of src and dest to the shortestPathDist method (),
and adds to the ArrayList the nodes of the corresponding path by value of info
add to the list the dest and then the parent vertex (defined in the info of each node) until you reach the src.
and the method will return this list.

**save(String file)**
Saves this weighted (directed) graph to the given
file name - in JSON format

**load(String file)**
This method load a graph to this graph algorithm.
if the file was successfully loaded - the underlying graph
of this class will be changed (to the loaded one), in case the
graph was not loaded the original graph should remain "as is".

**Dijkstra(directed_weighted_graph g, node_data src)**
Application of dijkstra algorithm.
The algorithm gets the start and value and first goes through all the nodes in the graph using an iterator
And updates the tag value to Double.Max_Value and sets the information to null.
Then insert the source node into the PriorityQueue structure that allows you to say priority (this priority has been set
By the comparator in this class) and thus arrange the node with the shortest route at the top of the queue.
The algorithm then passes over neighbors using an iterator of each vertex starting from src and removing
From the queue with the shortest route and marked  for it the distance and the parent node.
Which ensures that we will not be able to reach every junction with a shorter route.

**BFS(node_data n)**
Bfs algorithm
Algorithm that checks whether an unweighted graph is linked.
The algorithm goes through the collection of all the nodes in the graph and sets them a value of 0.
And to the source node defines a tag1.
It then sets a queue to insert the source node and when it enters the loop it takes out the source node.
He then goes through the neighbors' collection of the node that was removed from the queue and sets it a tag 1 value and adds it to the queue in a loop.
Eventually we will be able to check if there is a node that has not been tagged and as a result we will know that the graph is not a link.