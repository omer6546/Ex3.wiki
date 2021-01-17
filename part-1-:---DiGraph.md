# Data Structure
i used Dictionaries to contain the graph data:
* nodes in a {node id: node} dictionary - node id contains the node id/key, node contains a pointer to the node object.

* edges in a {src id: {dest id: weight}} dictionary - src id the source node id/key, {dest id: weight} contains the the destination node id/key and the weight of the edge.


i implemented the DS using the following Classes:
* Node - support all the data needed for a node in a directed weighted graph. also contains an inner GeoLocation class that  supportד all the data needed for a location in a directed weighted graph.

* DiGraph- implements GraphInterface interface to support all the methods needed for creating and changing a directed weighted graph.

