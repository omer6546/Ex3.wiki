# Data Structure
i used Dictionaries to contain the graph data:
* nodes in a {node id: node} dictionary - node id contains the node id/key, node contains a pointer to the node object.

* edges in a {src id: {dest id: weight}} dictionary - src id the source node id/key, {dest id: weight} contains the the destination node id/key and the weight of the edge.


i implemented the DS using the following Classes:
* Node - support all the data needed for a node in a directed weighted graph. also contains an inner GeoLocation class that implements geo_location interface to support all the data needed for a location in a directed weighted graph.

* DiGraph- implements GraphInterface interface to support all the methods needed for creating and changing a directed weighted graph.

# Algorithms
 i creaeted GraphAlgo class to implement GraphAlgoInterfaceinterface, using the following methods:
> * bfs(node_id: int, graph: DiGraph) - this method gets a src node and a graph and prepares the graph (by using Breadth First Search Algorithm) for the connected_component() method
> * isConnected() - this method returns true if and only if there is a valid path from every node to each other.
> * shortestPathDist(int src, int dest) - this method gets a src node and a dest node and returns (by using Dijkstra method) the length of the shortest
 path between src to dest.
> * shortestPath(int src, int dest) - this method gets a src node and a dest node and returns (by using Dijkstra method)  a list of the shortest path between the two given nodes.
> * save/load (String file) - this methods save/load a directed weighted graph in JSON format. 