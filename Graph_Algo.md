## This class contains the following methods which can be preformed on a given graph.
### 1. public void init(graph g).
* **a must do method**, this function initialize a new graph from the given graph.
* the following algorithms of this class will be preformed on this graph.
* creates a deep copy with same attributes as DGraph class.
### 2. public void init(String file_name).
* initialize new graph from given serializable file.
* the following algorithms of this class will be preformed on this graph.
### public void save(String file_name)
* save the current graph to serializable file.
### public boolean isConnected()
* returns true if the current graph is strongly connected, false otherwise.
* this method uses