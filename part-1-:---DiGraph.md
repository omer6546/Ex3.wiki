# Data Structure
i used Dictionaries to contain the graph data:
* nodes in a {node id: node} dictionary - node id contains the node id/key, node contains a pointer to the node object.

* edges in a {src id: {dest id: weight}} dictionary - src id the source node id/key, {dest id: weight} contains the the destination node id/key and the weight of the edge.


i implemented the DS using the following Classes:
* Node - support all the data needed for a node in a directed weighted graph. also contains an inner GeoLocation class that  supportד all the data needed for a location in a directed weighted graph.

* DiGraph- implements GraphInterface interface to support all the methods needed for creating and changing a directed weighted graph:

> * v_size() - this methods returns the number of vertices in this graph.
> * e_size() - this methods returns the number of edges in this graph.
> * get_all_v() - this methods returns a dictionary of all the nodes in the Graph.
> * all_in_edges_of_node() - this methods returns  a dictionary of all the edges going in a certain node in the graph.
> * all_out_edges_of_node() - this methods returns  a dictionary of all the edges going out of a certain node in the graph.
> * get_mc() - this methods returns the current version of this graph(mode count).
> * add_edge(id1, id2, weight) - this methods adds a edge to the graph.
> * add_node(id1, id2, pos) - this methods adds a node to the graph.
> * remove_node(node_id) - this methods removes a node to from the graph.
> * remove_edge(id1, id2) - this methods removes an edge to from the graph.


