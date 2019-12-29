## This class contains the following methods which can be preformed on a given graph.
### 1. public void init(graph g).
* **a must do method**, this function initialize a new graph from the given graph.
* the following algorithms of this class will be preformed on this graph.
* creates a deep copy with same attributes as DGraph class.
### 2. public void init(String file_name).
* initialize new graph from given serializable file.
* the following algorithms of this class will be preformed on this graph.
### 3. public void save(String file_name)
* save the current graph to serializable file.
### 4. public boolean isConnected()
* returns true if the current graph is strongly connected, false otherwise.
* this method uses DFS algorithm to check whether we can reach every vertex in the graph from the current vertex, 
if this is true for every vertex in the graph i.e the graph is strongly connected.
* this method uses two auxiliary functions:
* **private void isConnected_Recursive(Collection<edge_data> edge)** :
for marking every vertex we've reached in this iteration.
* **private boolean checkTag()** : 
to check whether we reached every vertex in this iteration.
### 5. public double shortestPathDist(int src, int dest)
* this methos uses Dijkstra algorithm to find the shortest Path from src vertex to dest vertex, in terms of edges weight.
### 6. public List<node_data> shortestPath(int src, int dest) 
* This method uses shortestPathDist method to return a list contains all vertices we`ve past through on the shortest path from src to dest.
### 7. public List<node_data> TSP(List<Integer> targets)
* computes a relatively short path which visit each vertex in the targets List. 
* the path can visit a vertex more than once, and there is no need to return to source node - 
just a path going through all vertices in the list.
### 8. public graph copy()
* creates a deep copy of the current graph.




