Methods in the class WGraph_DS:

Standard Methods:
1.node_data getNode(int num): Returns the node_info of node with key num.

2.edge_data getEdge(int num1, int num2): return the edge between node with key num1, and num2.

3.void addNode(node_data nod): add the node nod to the graph. Cannot add if key already exists.

4.Collection<node_data> getV(): Returns a shallow copy of all the nodes in the graph.

5.Collection<edge_data> getV(int num): Returns a collection containing all edges that oringinated from the node with key num.

6.int nodeSize(): Returns the amount of nodes currently in the graph.

7.int edgeSize(): Returns the amount of edges in the graph.

8.int getMC(): Returns the amount of modifications made on the graph.

Other Methods:
1.void connect(int src, int dest, double w): Connect node src to node dest (directed), and give their edge the weight w. Weight cannot be a negative number.

_2.void connect(edge_data e)_: connect via edge_data e. This method connects according to the src, dest, and weight values in the edge_data e.
 
_3.node_data removeNode(int num)_: Removes the node with key num from the graph.  
   
_4.void removeEdge(int src, int dest)_: Removes the edge originating from node with key src to node with key dest. 


this was taken from the readme, there's nothing else to be said as everything here is pretty standard