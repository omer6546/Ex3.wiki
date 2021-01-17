# Algorithms
 i creaeted GraphAlgo class to implement GraphAlgoInterface interface, using the following methods:
> * save/load (String file) - this methods save/load a directed weighted graph in JSON format. 
> * bfs(node_id: int, graph: DiGraph) - this method gets a src node and a graph and prepares the graph (by using Breadth First Search Algorithm) for the connected_component() method.
> * reversed_copy() - this method reverses the edges of the graph (switcihg src with dest) in order to prepares the graph for the connected_component() method.
> * is_in_q(q, key) -  this method gets a queue and a node_id and returns true if a node is in the shortest path method's priority queue.
> * shortest_path(id1, id2) - this method gets a src node and a dest node and returns (by using Dijkstra method)  a tuple of the length of the shortest path between src to dest and a list of nodes which that path is made of.
> * connected_component(id1) - Finds the Strongly Connected Component that node id1 is a part of using Breadth First Search Algorithm.
> * connected_components() - returns a list of lists of all the Strongly Connected Component in the graph, using connected_component method on every node in the graph.
> * plot_graph() - plots the graph.
