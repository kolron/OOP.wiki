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

| |Seconds|Python|NetworkX|Java Ex2|
|--- |--------- | ---- | ------ | ------ |
||connected_component()|0|--|0.00148|
|G_10_80_0|connected_components()|0|0|0.0012808|
||shortestPath()|0.0010017|0|0.000814|
||connected_component()|0.0020008|--|0.0038721|
|G_100_800_0|connected_components()|0.0010006|0|0.0039732|
||shortestPath()|0.0019911|0|0.0019781|
||connected_component()|0.0370088|--|0.0170732|
|G_1000_8000_0|connected_components()|0.0390177|0|0.0313071|
||shortestPath()|0.0690155|0.0220051|0.0296043|
||connected_component()|2.9586726|--|0.0770646|
|G_10000_80000_0|connected_components()|2.9446731|0|0.0843375|
||shortestPath()|2.5685007|0.0600133|0.0745548|
||connected_component()|15.3958541|--|0.1351419|
|G_20000_160000_0|connected_components()|13.560579|0|0.1693308|
||shortestPath()|9.0633776|0.1010037|0.1517097|
||connected_component()|43.927522|--|0.3074093|
|G_30000_240000_0|connected_components()|49.86155677|0.001|0.3018902|
||shortestPath()|11.7013178|0.2580583|0.2991646|
