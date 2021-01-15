### Directed weighted graph Interface

### Methods:
* v_size(self) -> int: returns the numbers of vertices in the graph.

* e_size(self) -> int: returns the number of edges in the graph.

* get_mc(self) -> int: returns the Mode count – for testing changes in the graph.

* add_node(self, node_id: int, pos: tuple = None) -> bool: adds a node to the graph with the given node_data.

* add_edge(self, id1: int, id2: int, weight: float) -> bool: connects an edge with weight w, between node src to node dest.

* get_all_v(self) -> dict: Return a dictionary of all the vertices in the Graph

* all_in_edges_of_node(self, id1: int) -> dict: Return a dictionary of all the nodes that all connected vertices to id1 and id1 is the dest

* all_out_edges_of_node(self, id1: int) -> dict: Return a dictionary of all the nodes that all connected vertices to id1 and id1 is the src

* remove_node(self, node_id: int) -> bool: deletes the node from the graph and removes all edges which starts or ends at this node.

* remove_edge(self, node_id1: int, node_id2: int) -> bool: deletes the edge from the graph.
