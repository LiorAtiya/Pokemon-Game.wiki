<p align="center">
<img src="https://licensinginternational.org/wp-content/uploads/2019/11/Pokemon.jpg" width="800" height="300">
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

## How to start playing:
**When you run the game you will see the current entry game
In it you will be required to fill in 2 fields:**

1) ID- in which the personal ID must be entered.
2) Choose level- here you need to enter the stage number where you want to play (between 0-23)
<p align="center">
<img src="https://user-images.githubusercontent.com/22147116/212735609-c3e7c69c-0080-40dd-8843-9f21a4b3faf7.png" width="250" height="400">
</p>

**You will then be taken to the game window<br>
It will display the game board with the Pokemon and Agents graph according to the stage.**<br> <br>

Time to finish the game.<br>
stage.<br>
General score.<br>
moves.<br>
And a score for each agent.<br>

<p align="center">

<img src="https://user-images.githubusercontent.com/22147116/212735864-e5717b80-ce22-454f-ba2e-6d4a71c3aa13.png" width="500" height="300">
</p>

When the time limit expires the game stops running

***In the table you can see scores according to the game strategy we built***

| Level | Grade | moves | Level | Grade | moves |  
| :---: | :---: | :---: | :---: | :---: | :---: |
|   0   |  147  |  241  |  12   |   79  |  241  |
|   1   |  578  |  517  |  13   |  275  |  511  |
|   2   |  269  |  248  |  14   |  119  |  241  |
|   3   |  844  |  547  |  15   |  403  |  575  |
|   4   |  250  |  254  |  16   |  240  |  264  |
|   5   |  598  |  574  |  17   | 1181  |  590  |
|   6   |   86  |  243  |  18   |   40  |  239  |
|   7   |  396  |  568  |  19   |  259  |  526  |
|   8   |   73  |  241  |  20   |  169  |  242  |
|   9   |  511  |  530  |  21   |  179  |  580  |
|  10   |  511  |  530  |  22   |  248  |  270  |
|  11   | 1523  |  587  |  23   |  507  |  593  |

# are you ready? <img src="https://secure.img1-fg.wfcdn.com/im/02238154/compr-r85/8470/84707680/pokemon-pikachu-wall-decal.jpg" width="100" height="100">