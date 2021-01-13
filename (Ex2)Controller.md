The Controller class acts as a control center for the agents.
 Each game only 1 Controller is made. the run() method in this class creates each agent in the game, and creates a thread for each agent, places them on the graph, and starts the thread for each agent This method also controlls the game.move() method, and calls it less than 10 times per second.

to construct a Controller use the Controller(game_service game) construcor, and it in turn will do the rest in terms of loading all required data from the game.
