 Welcome to the Ex2 wiki!
A little about the runtimes of the various functions in the project:
methods of DWGraph_DS Class: getNode-O(1) getEdge-O(1) addNode-O(1) connect-O(1) getV-O(1) getE(key)-O(1) removeNode-O(n). We loop all neighbors of the removal node to update the remove=O(n) removeEdge-O(1). getMC-O(1) edgeSize-O(1) nodeSize-O(1) 
methods of DWGraph_Algo Class: init-O(1) getGraph-O(1) copy-O(n). This method call to method that contain loop on all nodes in graph to copy deeply. isConnected-O(n^2)-we loop all nodes and in the worst case run about node that has n-1 neighbors. shortestPathDist-like the runtime of shortestPath method, couse we call to it shortestPath-O(n^2) similar to isConnected. save-O(n) load-O(n), because we should loop on all edges and nodes in order to restore the graph.
Our systemic solution to the Pokemon game:
First, in the initial placement of the agents we decided to sort the Pokemon in ascending order by the side weights on which the Pokemon are and then place the agents on the source vertices of the sides on which the Pokemon are sorted by ascending weights. In that way we can be close enough to the Pokemon and also we are sure that the Pokemon is not located on heavy edge.
After the initial stage of the game, we have to make sure that each agent goes to the Pokemon that is closest to him and does so in the path that is considered the shortest so that he can get the Pokemon as fast as possible. So to implement this we used in dijkstra algorithm that return the shortest path between to nodes in the graph.
Scenarios summary in Table(from 0 to 23):
| senario number| grade         | moves   |
| ------------- | ------------- |-------- |
| 0  | 115  |278|
| 1  | 442  |599  |
| 2  | 236 |288|
| 3  | 645  |613 |
| 4  | 210  |290|
| 5  | 474 |597  |
| 6  | 79  |271|
| 7  | 300  |588  |
| 8  | 73  |270|
| 9  | 383  |590 |
| 10  | 159  |282|
| 11  | 1464  |633  |
| 12  | 52 |278|
| 13  | 218  |573  |
| 14  | 119 |288|
| 15  | 269  |596  |
| 16  | 193  |287|
| 17  | 926 |633  |
| 18  | 40  |272|
| 19  | 262  |585 |
| 20  | 157  |279|
| 21  | 259  |579  |
| 22 | 157 |278|
| 23  | 232  |548 |
![game](https://github.com/omerRabin/Ex2/blob/master/pics%20for%20ex2/game.png)
![login](https://github.com/omerRabin/Ex2/blob/master/pics%20for%20ex2/login.png)

