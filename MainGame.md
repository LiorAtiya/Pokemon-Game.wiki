This class presents an entire course of the game.
1. Call the server for game information using Json files.
2. Use functions to advance the game automatically using the information from the server.
3. Use functions for victory strategies automatically.
4. Create a user-friendly interface using a GUI.

**run()**
Run the game.

**moveAgents(game_service game, directed_weighted_graph gg)**
Moves each of the agents along the edge,
The next node is selected according to the neighbors of the same
node a target of the edge on which the agent is located.

**nextNode(directed_weighted_graph g, int src)**
Selecting the next node of the agent according to strategy.

**strategy2(directed_weighted_graph g, int src)**
Victory Strategy Number 2 - The agent goes through a loop on the entire Pokemon list
in the game and calculates the path from the node it is to each source node of each
Pokemon in the list, and at the end the agent selects the minimum path from all
the paths he has calculated.

**init(game_service game, directed_weighted_graph graph)**
Initialize the game - create the agents, store the game information in the Arena and create the GUI.


