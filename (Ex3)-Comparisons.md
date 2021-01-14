Here, we will compare the performance of our code in python(Ex3), [Our code in java (Ex2)](https://github.com/kolron/OOP/tree/main/Ex2/src/api), and the NetworkX python package.
We will compare the runtime on 6 graphs with (10, 100, 1000, 10000, 20000, 30000) Nodes and (80,800,8000,80000,160000,240000) Edges, respectively, on 3 methods:
* Shortest_Path
* Connected_Components
* Connected_Component (Not present in NetworkX)

Graphs were taken from [here](https://github.com/kolron/OOP/tree/main/Ex3/circle_data)

Here is one of the graphs that we measures on, plotted:

![](https://user-images.githubusercontent.com/74140353/104588270-cb2d4680-5670-11eb-9d8e-40c88e5145f4.png)

All measurements were taken using an AMD Ryzen 5 1600X Six-cores @3.60 GHz, and 16GB of Ram @2133Mhz
***


## Graph Chart
![](https://user-images.githubusercontent.com/74140353/104588278-cd8fa080-5670-11eb-8836-e4254eafbacf.png)

***
## Table Chart
All times are presented in seconds
| Graph|Method|Python|NetworkX|Java Ex2|
|--- |--------- | ---- | ------ | ------ |
|G_10_80_1|connected_component()|0|--|0.0015676|
||connected_components()|0|0|0.0003056|
||shortestPath()|0.000|0|0.0006238|
||||||
|G_100_800_1|connected_component()|0.0010005|--|0.0048334|
||connected_components()|0.0010090|0|0.0017843|
||shortestPath()|0.0015|0|0.0024172|
||||||
|G_1000_8000_1|connected_component()|0.0380089|--|0.0273584|
||connected_components()|0.0380086|0|0.0257292|
||shortestPath()|0.0310058|0.0220051|0.0123484|
||||||
|G_10000_80000_1|connected_component()|2.981764|--|0.1132447|
||connected_components()|2.9956805|0|0.1360544|
||shortestPath()|10.9824747|0.0600133|0.1143213|
||||||
|G_20000_160000_1|connected_component()|14.0575912|--|0.2016633|
||connected_components()|14.5226342|0|0.1741493|
||shortestPath()|36.2473049|0.1010037|0.1528228|
||||||
|G_30000_240000_1|connected_component()|82.666329|--|0.3416005|
||connected_components()|82.9318892|0.001|0.1235191|
||shortestPath()|75.0517752|0.2580583|0.2417316|

***
We can see that networkX is the fastest among the 3, followed (closely) by our Java code, and coming in last by a LARGE margin is our Python code. 
This is expected as python is slower than Java and is less effective on programs with high runtime.
This is expressed by the large increase in runtime as the graphs become larger.
While increased runtime is exepcted as there are physically more nodes and edges to traverse, we can see that NetworkX and Java handle the increase in graph size while python becomes much slower in relative to the other two implementaions. 
