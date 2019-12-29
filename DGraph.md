# This class represent a single Weighted Directed Graph.
***
## this class contains the following attributes:
### - HashMap<Integer,node_data> Nodes:
* this a list of all vertices in this WD Graph, where every vertex stored by his id as key and the vertex itself as value.
### - private HashMap<Integer,HashMap<Integer,edge_data>> srcMap:
* this is a list of all vertices in this graph that are source vertices of at least one edge.
* the src vertices stored by their id as key and a inner hashMap as value that contains all edges going out from this vertex.
* the inner hashMap key is the dst vertex id and the value is the edge between src and dst.
### int EdgesSize.
* contains the number of edges in this graph.
## this class contains the following methods:
### - public node_data getNode(int key).
* returns the vertex with id equals to key.
### - public edge_data getEdge(int src, int dest).
* returns the edge between src vertex and dest vertex, null if edge does not exists.
### - public void addNode(node_data n).
* add a new vertex to this graph, duplicates vertex id's are not allowed.
### - public void connect(int src, int dest, double w).
* the option to add new edge with weight w between src vertex and dest vertex .
* duplicates edges are not allowed.
* @ throws new RuntimeException if weight is negative number



