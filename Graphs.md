# Graphs
* A graph is a non-linear data structure that can be looked at as a collection of vertices (or nodes) potentially connected by line segments named edges
* Vertex - A vertex, also called a “node”, is a data object that can have zero or more adjacent vertices
* Edge - An edge is a connection between two nodes
* Neighbor - The neighbors of a node are its adjacent nodes, i.e., are connected via an edge
* Degree - The degree of a vertex is the number of edges connected to that vertex
* An Undirected Graph is a graph where each edge is undirected or bi-directional. This means that the undirected graph does not move in any direction
* A Directed Graph also called a Digraph is a graph where every edge is directed
* Digraph has direction
* Each node is directed at another node with a specific requirement of what node should be referenced next
* A complete graph is when all nodes are connected to all other nodes
* A connected graph is graph that has all of vertices/nodes have at least one edge
* A Tree is a form of a connected graph
* A disconnected graph is a graph where some vertices may not have edges
* An acyclic graph is a graph without cycles. A cycle is when a node can be traversed through and potentially end up back at itself
* An acyclic connected graph is what we know as a tree
* A cycle is defined as a path of a positive length that starts and ends at the same vertex
* A Cyclic graph is a graph that has cycles
* An Adjacency matrix is represented through a 2-dimensional array. If there are n vertices, then we are looking at an n x n Boolean matrix
* a sparse graph is when there are very few connections. a dense graph is when there are many connections
* An adjacency list is the most common way to represent graphs. An adjacency list is a collection of linked lists or array that lists all of the other vertices that are connected
* A weighted graph is a graph with numbers assigned to its edges. These numbers are called weights
* Within adjacency lists, you must include both the weight and the name of the adjacent vertex
* In a breadth first traversal, you are starting at a specific vertex/node
