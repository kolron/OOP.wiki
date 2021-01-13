Here, we will compare the performance of our code in python(Ex3), [Our code in java (Ex2)](https://github.com/kolron/OOP/tree/main/Ex2/src/api), and the NetworkX python package.
We will compare the runtime on 6 graphs with (10, 100, 1000, 10000, 20000, 30000) Nodes and (80,800,8000,80000,160000,240000) Edges, respectively, on 3 methods:
* Shortest_Path
* Connected_Components
* Connected_Component (Not present in NetworkX)

All measurements were taken using an AMD Ryzen 5 1600X Six-cores @3.60 GHz, and 16GB of Ram @2133Mhz
***


## Graph Chart
<a href="https://ibb.co/cTNgzDj"><img src="https://i.ibb.co/XJz2mSq/matplotlib.png" alt="matplotlib" border="0"></a><br/>

***

## Comparison Chart
<a href="https://ibb.co/zXNbLPB"><img src="https://i.ibb.co/wSYCbpP/Screenshot-43.png" alt="Screenshot-43" border="0"></a>

| G_10_80_0 in Seconds |Python|NetworkX|Java Ex2|
| --------- | ---- | ------ | ------ |
|connected_component()|0|--|0.00148|
|connected_components()|0|0|0.0012808|
|shortestPath()|0.0010017|0|0.000814|
