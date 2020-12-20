The Arena class is used to store the update information coming from the server
regarding the game in real time.
Which contains the game graph, a list of Pokemon and a list of agents and their location and more.

**setPokemons(List<Pokemon> f)**
Defines a list of Object Pokemon.

**getPokemons()**
Gets a list of Object Pokemon.

**setAgents(List<Agent> f)**
Defines a list of Object Agent.

**getAgents()**
Gets a list of Object Agent.

**setTimeToEnd(long time)**
Defines the time to end of the game.

**getTimeToEnd()**
Gets the time to end of the game.

**setGraph(directed_weighted_graph g)**
Defines the graph of the game.

**getGraph()**
Gets the the graph of the game.

**set_info(String _info)**
Defines the the info of the game: moves, grade and game level.

**get_info()**
Gets the the info of the game: moves, grade and game level.

**getAgents(String aa, directed_weighted_graph gg)**
 Gets information about the agents from the json file and converts them to
a list of Agent objects.

**json2Pokemons(String fs)**
Gets Pokemon information from the Json file and converts it to a list of Pokemon objects.

**updateEdge(Pokemon fr, directed_weighted_graph g)**
Updates the position of the Pokemon on a edge of the graph.

**GraphRange(directed_weighted_graph g)**
Calculate the range of the graph by x, y.

**w2f(directed_weighted_graph g, Range2D frame)**
Converts the graph according to the position of the nodes and edges to the frame window (Used for GUI).







