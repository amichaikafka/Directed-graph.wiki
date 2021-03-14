# plot 
* The program support in graphic display of the graph
* If the nodes in the graph has location the graph will be display according to those locations.
* If there is no location to the nodes for each node the program will set a random location and the graph will be display with those locations. 

### A graphic display of a graph that loaded from json file with locations.
![](https://raw.githubusercontent.com/omerMichael/ex3/main/data/g.png)

### A graphic display of a graph without locations:
* The graph:
```
    g = DiGraph.DiGraph()
        for i in range(11):
            g.add_node(i)
        g.add_edge(0, 2, 1)
        g.add_edge(1, 2, 1)
        g.add_edge(1, 5, 1)
        g.add_edge(1, 6, 1)
        g.add_edge(2, 0, 1)
        g.add_edge(2, 3, 1)
        g.add_edge(3, 1, 1)
        g.add_edge(3, 4, 1)
        g.add_edge(3, 5, 1)
        g.add_edge(4, 8, 5)
        g.add_edge(6, 4, 0.5)
        g.add_edge(6, 7, 1)
        g.add_edge(7, 8, 1)
        g.add_edge(7, 9, 1)
        g.add_edge(8, 9, 1)
        g.add_edge(9, 8, 1)
        g.add_edge(9, 10, 1)
        g.add_edge(9, 7, 1)
```
* Graphic display:
![](https://raw.githubusercontent.com/omerMichael/ex3/main/data/random.png)

