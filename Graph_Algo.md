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
for marking every vertex we've reached on current iteration.
* **private boolean checkTag()** : 
to check whether we reached every vertex in this iteration.
### 5. public double shortestPathDist(int src, int dest)





