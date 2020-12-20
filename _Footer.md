

<p align="center">
<img src="https://licensinginternational.org/wp-content/uploads/2019/11/Pokemon.jpg" width="900" height="400">
</p>    

                                            
# Welcome to the Pokemon game

## little about the game:
The game has a server that manages it and defines 23 different game stages.
The game is built from:<br>
<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQomLc61qIjwYvlfH3NwFWGE-sI5U6NmSPSXQ&usqp=CAU" width="25" height="25">    **Game board** - a graph is displayed according to the stage.<br>
<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQomLc61qIjwYvlfH3NwFWGE-sI5U6NmSPSXQ&usqp=CAU" width="25" height="25">    **Pokemon** - Pokemon that are on the graph by eating get a score.<br>
<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQomLc61qIjwYvlfH3NwFWGE-sI5U6NmSPSXQ&usqp=CAU" width="25" height="25">    **Agents** - The players who run on the graph and eat the Pokemon.<br>

## Goal of the game:
Collect as many Pokemon as possible with the help of the agents in the allotted time for the game stage.

## How the game is run:
The more Pokemon you collect with the help of the agents, the higher the score, depending on the specific value of the Pokemon.
In order to reach the maximum score, a victory strategy was built in the department: MainGame
Which uses the shortestPath function - which returns a list of nodes of the shortest route (defined in the DWGraph_Algo class).
This is how the shortest route to each Pokemon in the game to which the agent is sent is calculated.
The agent goes through a list of nodes until he reaches Pokemon. When the agent has eaten the Pokemon he gets a new route to a new Pokemon
when a situation arises where an agent in a game is stuck at the edge we will make a low break and a high number of moves so that he can eat the Pokmon and advance to the next edge.


