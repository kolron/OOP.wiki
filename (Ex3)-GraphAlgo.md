### **GraphAlgo** 
  This class implements the GraphAlgoInterface interface  
  This class is a black box to which you insert a graph and preform several methods on.
***
## **Methods in the class GraphAlgo:**
1. Standard Methods:  
    _1.getGraph()_: Return the weighted graph that is currently in this black box.
    
    _2.init(weighted_graph g)_: Initialize a new weighted graph to the black box - essentially changes the graph we are working on.  
      
    _3.weighted_graph copy()_: Creates a deep copy of the graph inside the black box  
    
 2. Other Methods:  
  _1. connected_component(int num1)_: Finds the Strongly Connected Component(SCC) that node num1 is a part of. SCC meaning that by traversing only on edges you can reach every node from every other node in the same SCC, using a variation of Tarjan algorithm. returns it as a list.
   
    _2.connected_components()_: Finds all the Strongly Connected Component(SCC) in the graph and returns them as a list of lists.
    
    _3.shortestPath(int src, int dest)_: Finds the shortest path (smallest weight) between node src and dest, returns the path itself and it's length(weight)
    
    _4.save_to_json(String name)_: This method saves the graph inside the black box to a file called name, it saves the graph in JSON format. 
    
    _5.load_from_json(String name)_: This method load the graph from a file called name, in JSON format, to the black box.
    
    _6.plot_graph()_: This method plots (Draws) the graph using matplotlib.
    
   ***
### **Plotting!**
Lets take the graph we created in [DiGraph's Wiki page](https://github.com/kolron/OOP/wiki/(Ex3)DiGraph), after deletions.
to plot the graph we first need to create a GraphAlgo.
* _ga = GraphAlgo(g)_
* _ga.plot_graph()_

Lets see what we plotted:

![](https://user-images.githubusercontent.com/74140353/104471134-29035500-55c3-11eb-8318-38ce14378fe6.png)

