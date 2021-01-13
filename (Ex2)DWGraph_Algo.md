Methods in the class WGraph_Algo:

Standard Methods:
1.getGraph(): Return the directed weighted graph that is currently in this Black Box.

2.init(directed_weighted_graph g): Initialize a new weighted graph to the Black Box - essentially changes the graph we are working on.

3.directed_weighted_graph copy(): Creates a deep copy of the graph inside the Black Box

Other Methods:
1. boolean isConnected(): Returns true if the graph is strongly connected - meaning you can reach each node, you can reach all other nodes in the graph by traversing on the edges.
This method works by calling the helper function DFS(that implements Depth-First Search) two times, once on the regular graph and another on a reversed copy of the graph (reversed copy is essentially a HashMap that represents the graph, but all the edges are connected backwards).
should any node NOT be reached by the dfs method, the graph isn't strongly connected. 
The reverse_graph method uses the connect(EdgeData e) to connect the corrosponding edge in the regular graph but backwards(by passing the src as dest, and dest as src).

2.double shortestPathDist(int src, int dest): This Method uses the Djikstra's algorithm for weighted graphs, to find the shortest distance (=Smallest Weight) between 2 nodes src and dest. it returns the weight of that path.

3.List<node_data> shortestPath(int src, int dest): This method too uses Djikstra's algorithm but now instead of returning the weight of the path from node src to node dest, it now returns an ArrayList containing the route itself.
for both methods 2 and 3, we implemented Djikstra method, which simply performs Djikstra's algorithem on the graph.

4.boolean save(String name): This method saves the graph as a JSON object, returns true if we managed to save.
It uses the jsonGraph method, which in turn calls the jsonNodes and jsonEdges methods, which are used to save both Nodes and Edges (respectively) as JSONArrays into the JSONObject that jsonGraph creates.

5.boolean load(String name): This method load the graph from a file, written in JSON formatting, otherwise we won't be able to load. returns true if we managed to load the graph.
In order to load the graph it had to be deserilaized, which took some work as I had to write my GraphDeserializer class that has the deserialize method, that takes as JSON str and turns into a graph.
it essentialy does the opposite of what save does - uses loadJsonNodes and loadJsonEdges to turn create all nodes in the JSONArray nodes, and than create and connect all Nodes according to the JSONArray edges.

6.connected_components(): This method finds all the Strongly Connected components in the graph, returns them as a array of arrays

The JSON that is eventually produced by save and loaded by load is in the following format:
{"Edges":[{"src":num0,"w":num1,"dest":num2},..,{...}},{"Nodes":[{"pos":"numx,numy,numz","id":numkey},..,{...}]}
"
