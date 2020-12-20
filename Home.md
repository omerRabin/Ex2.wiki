### ** Welcome to the Ex2 wiki!**
A little about the runtimes of the various functions in the project:
methods of DWGraph_DS Class: getNode-O(1) getEdge-O(1) addNode-O(1) connect-O(1) getV-O(1) getE(key)-O(1) removeNode-O(n). We loop all neighbors of the removal node to update the remove=O(n) removeEdge-O(1). getMC-O(1) edgeSize-O(1) nodeSize-O(1) 
methods of DWGraph_Algo Class: init-O(1) getGraph-O(1) copy-O(n). This method call to method that contain loop on all nodes in graph to copy deeply. isConnected-O(n^2)-we loop all nodes and in the worst case run about node that has n-1 neighbors. shortestPathDist-like the runtime of shortestPath method, couse we call to it shortestPath-O(n^2) similar to isConnected. save-O(n) load-O(n), because we should loop on all edges and nodes in order to restore the graph.
Our systemic solution to the Pokemon game:
First, in the initial placement of the agents we decided to sort the Pokemon in ascending order by the side weights on which the Pokemon are and then place the agents on the source vertices of the sides on which the Pokemon are sorted by ascending weights. In that way we can be close enough to the Pokemon and also we are sure that the Pokemon is not located on heavy edge.
After the initial stage of the game, we have to make sure that each agent goes to the Pokemon that is closest to him and does so in the path that is considered the shortest so that he can get the Pokemon as fast as possible. So to implement this we used in dijkstra algorithm that return the shortest path between to nodes in the graph.
Scenarios summary in Table(from 0 to 23):
| senario number| grade         | moves   |
| ------------- | ------------- |-------- |
| 0  | Content Cell  |----- ---|
| 1  | Content Cell  |-------  |
| 0  | Content Cell  |----- ---|
| 1  | Content Cell  |-------  |
| 0  | Content Cell  |----- ---|
| 1  | Content Cell  |-------  |
| 0  | Content Cell  |----- ---|
| 1  | Content Cell  |-------  |