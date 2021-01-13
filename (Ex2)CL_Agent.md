This class as said - represents our agents which travel on the edges of the graph in search of pokemons to eat. once they get close enough the pokemon is eaten and score is gained.
The 5th pokemon eaten gives the Agent a speed boost, making it move faster on the graph.

The one noteworthy thing to be said about this class is the run() method.
Since the controller creates a Thread for each pokemon, an explanition is to be said for what the run() method does.
This method is essentialy the algorithm that decides to which node each agent will go to next.

We use the setNextPokemon method that updates a priority queue of pokemons at the agent according to their distance from it.
once updated, and the edge the pokemon is standing on is found, we use shortestPath method, in the api package to find the shortest path to the source node of that edge, and than add the destination node of that edge, and this will be the path the agent takes.
all these updates only happen when the agent isn't moving and doesn't have a pokemon to follow, otherwise it will mess up the current route, and it won't work.

while the correctness of this algorithm undenyable there are still imporvments to be made such as not making 2 agents follow the same pokemon, giving a certain area of the graph a higher priority if pokemons there are closer together, rather than blindly following the cloest ONE pokemon etc.. due to time constraints we didn't have the option to implement this yet.

Another issue we have found is the performence of the game changes pretty drastically, and different computer at different states can cause some bugs with the pathing. The proposed reason for this is the implementaion of threads. since threads at times can have a slightly erratic behaviour in terms of queuing, a call that is slightly too early can cause an agent to retrace his steps, or an untimly call to game.move() causes the agent to miss the pokemon just passed.