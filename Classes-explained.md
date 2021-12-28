# OOP-Task-3
This is the task 3 of the OOP course, and it is about Directed Weighted Graph
we have a simulator that we build for ourselfves

## UML
first we show you the UML of the Project
![UML](https://github.com/giladliv/OOP-Task-3/blob/main/Ex3/pics/UML.png)

### Explenatin about the classes
each class has its own porpuse:
- GraphInterface.py - the interface of the directed wheighted Graph
- GraphAlgoInterface.py - the interface ot the algoritms that can be performed on the graph
- DiGraph.py - the implementation of GraphInterface.py, this is the usable directed graph, includes adding removeing of nodes and edges
- GraphAlgo.py - the implementation of GraphAlgoInterface.py, this is the usable the class alows to load and save directed wheighted graphs, perform of them the following algorithms: TSP, Shortest path between 2 nodes, Find the center of a graph
- EnterWindow.py - lets us to enter data according to our needs, remember to set the lebels for the inputs, you can also guide with it the user on what is needed to be done
- SimulatorGraph.py - the beating heart of the simulator - this is the the GUI that the user can enjoy its powers and to anlyise the behavoiurs of some graphs