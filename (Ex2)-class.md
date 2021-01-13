This class is the class that executes the game, it starts all the needed objects(GUI's, Controller) and loads a graph, agents, pokemons etc via the Level entered in credentials, and starts all the required threads for each object.

It creates a new Ex2 object and for this object does the following:
First - check for credentials(ID and level) given as program arguments, if none are given open a login screen, where the user will enter his credentials.
After credentials were entered, create a new game with the given level.
create the controller, which in his turn will place the agents.
create the GUI, which operates in the double buffer technique (and creates the panel which we see).
create a Thread for each of the elements listed above and start them.
set the panel to visiable so the user can see what's happening.
and start the game.
as long as the game is running, this Class also is responsible for updating and than repainting the gui.

In order to run the game, either run the Ex2.jar or clone the project and run the Ex2.java class! You will need to enter a Level number and an ID to start the game, you can do so either by passing (id level) as program arguments or you will be prompted to do so in the login screen! The ID you enter doesn't have to be real, just put any number there. Please Choose a level between 1 - 23!
