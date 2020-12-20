The GamePanel class is used for drawing the components on the frame of the game
Contains: drawing information about the game, graph, Pokemon, agents, and refreshing
the components each time.

**drawHeader(Graphics g)**
Drawing information about the game that contains:
Time to finish the game, number of moves, game score, stage number and score of each agent.

**updateFrame()**
Refresh the drawings with each reading during the game.

**drawGraph(Graphics g)*8
Drawing the graph - which includes nodes and edges.

**drawPokemons(Graphics g)**
Drawing the Pokemon on the graph.

**drawAgants(Graphics g)**
Drawing the agents on the graph.

**drawNode(node_data n, int r, Graphics g)**
Drawing a vertex on the graph.

**drawEdge(edge_data e, Graphics g)**
Drawing a edge on the graph.

