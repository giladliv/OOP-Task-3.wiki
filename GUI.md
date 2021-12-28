## Simulator
there you can enjoy multipule graphs, and also upload your graphs as well
the graphs is presentes in when the function 'plot_graph' is activated

example of the Simulator:
![simWind](https://github.com/giladliv/OOP-Task-3/blob/main/Ex3/pics/graphExm.png)

### GUI window
the window has the options below:
 - Load graph from existing json file
 - Save Graph to json file
 - Find the shortest path between 2 nodes
 - Presenting the center of the graph
 - Perform TSP on several nodes in graph (find the shortest path, thet contains all of the requested nodes)
 - Refresh the Graph

#### Load graph
after pressing the button, select the json file that presents the Graph
after opening it the graph will be updated


#### Shortest path
enter to the window that presented to you the src and dest nodes,
after done choosing click on the button to perform the shortest path,
Then only the nodes and edges that involved will be shown, to the user.
Pressing on any button will refresh the graph to the origins
this is applied by the Dijiakstra algorithm

*Runtime = O(|V|+|E|)*


#### Center of graph
the center of the graph will be shown.

*Runtime = O(|V|x(|V|+|E|))*

#### TSP
similar to selecting the Shortest path, after done selecting it will show only the nodes and edges that involved.

*Runtime = O(|V| x (|V|+|E|)^2)*

#### Refresh
when pressing on this button the graph will be refreshed and prersented before any other algorithms preformed