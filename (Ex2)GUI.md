This class creates the gui which we use to show the graph and our game on.
This class have the following fields:

1. Panel panel which the gui use. We use the panel to show the graph and the agents moves as well as the agents score.
2. The graph which we work on. we get the graph from the server after the user input the level and his ID.
3. An ArrayList of all the agents in this level. the class creates the agents by the number of agents in the wanted level in the graph on the panel.
4. An ArrayList of all the pokemons. the class show the starting pokemons in the level on their location in the graph on the panel. 
5. game which is from game_server type. game represnt us the all game which we take data from. from the game we take the graph that we want to operate on 