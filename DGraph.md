# This class represent a single Weighted Directed Graph.
***
## this class contains the following attributes:
### - HashMap<Integer,node_data> Nodes:
* this a list of all vertices in this WD Graph, where every vertex stored by his id as key and the vertex itself as value.
### - private HashMap<Integer,HashMap<Integer,edge_data>> srcMap:
* this is a list of all vertices in the graph that are source vertices of at least one edge.
* the src vertices stored by their id as key and a inner hashMap as value that contains all edges going out from this vertex.
* the inner hashMap key is the dst vertex id and the value is the edge between src and dst.
### int EdgesSize.
* contains the number of edges in the graph.
### int changes.
* contains the number of changes commited in the graph.
***
## this class contains the following methods:
### - public node_data getNode(int key).
* returns the vertex with id equals to key.
### - public edge_data getEdge(int src, int dest).
* returns the edge between src vertex and dest vertex, null if edge does not exists.
### - public void addNode(node_data n).
* add a new vertex to the graph, duplicates vertex id's are not allowed.
### - public void connect(int src, int dest, double w).
* the option to add new edge with weight w between src vertex and dest vertex .
* duplicates edges are not allowed.
* @ throws new RuntimeException if weight is negative number
### - public Collection<node_data> getV().
* returns a collection of all vertices in this graph.
### - public Collection<edge_data> getE(int node_id).
* returns a collection of all edges going out from vertex node_id, null if no edges going out from vertex node_id.
### - public node_data removeNode(int key).
* the option to remove a vertex from the graph.
### - public edge_data removeEdge(int src, int dest).
* the option to remove the edge between src vertex and dest vertex from the graph. returns null if this edge doesnt exist.
### - public int nodeSize().
* returns the number of vertices in the graph.
### - public int edgeSize().
* returns the number of edges in the graph.
### - public int getMC()
* returns the nuber of changes commited in the graph.





