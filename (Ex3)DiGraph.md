## _**DiGraph**_
 This class implements the GraphInterface, The class represents our graph using a dictionary that hold all the nodes.
 In addition to said dictionary, the graph holds 3 other Dictionaries - srcOf and destOf, these dictionaries hold each node's neighbors (according to the dictionary's name). 
 The positions dictionary holds each node's position as a string of "x,y,z".
 
 
 ***
 
**Methods in the class DiGraph:**    
 1. Standard Methods:  
    _1.getNode(int num)_: Returns the node_info of node with key num.     
  
    _2.all_in_edges_of_node(int num1)_: return a dictionary of all the nodes connected to node with key num1
   
    _3.all_out_edges_of_node(int num1)_: return a dictionary of all the nodes connected from node with key num1    
    
    _4.addNode(int num, tuple pos)_:  Add a node with key num and tuple(x,y,z) which represents a position in the graph Cannot add if key already exists.
A position is not a must, since it is used only for drawing, if no position is entered, a random one will be given when drawing (plotting) the graph.  
    
    _5.get_all_v()_: return a dictionary of all the nodes in the Graph
    
    _7.v_size()_: Returns the amount of nodes currently in the graph.
    
    _7.e_size()_: Returns the amount of edges in the graph.
    
    _8.get_mc()_: Returns the amount of modifications made on the graph.
    
  
  2. Other Methods:   
    _1.add_edge(int num1, int num2, double w)_: Connects 2 nodes in the graph, num1 being the src and num2 being the dest, and give their edge the weight w. Weight cannot be a negative number. 
     
      _2.remove_node(int num)_: Removes the node with key num from the graph.  
      
      _3.remove_edge(int num1, int num2)_: Removes the edge between node with key num1 and key num2.
    
   ***
### Creating a Graph:
In order to create a graph:
* Create a new graph g: _g = DiGraph()_
* Add nodes to the graph and make sure you don't enter a key that doesn't exist, You can add a position but you don't have to : _g.add_node(int key, pos tuple)_ 
* Connect edges: _g.add_edge(int src, int dest, double w)_
And that's it.
Suppose we create the following graph:
* _g = DiGraph()_
* _g.add_node(0)_
* _g.add_node(1)_
* _g.add_node(2)_
* _g.add_node(3)_
* _g.add_node(4)_
* _g.add_edge(0, 1, 1)_
* _g.add_edge(1, 2, 0.5)_
* _g.add_edge(0, 2, 3)_
* _g.add_edge(2, 3, 1.147)_

And we wish to remove the edge between node 2 and 3, and delete node 4, we will do it by writing:

* _g.remove_edge(2, 3)_
* _g.remove_node(4)_

 