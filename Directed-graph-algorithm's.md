### Directed weighted graph Interface

### Methods:
* def get_graph(self) -> GraphInterface: return the directed graph on which the algorithm works on.
* def load_from_json(self, file_name: str) -> bool: Loads a graph from a json file.
* def save_to_json(self, file_name: str) -> bool: Saves the graph in JSON format to a file
* def shortest_path(self, id1: int, id2: int) -> (float, list): Returns the shortest path and the distance from node id1 to node id2 using Dijkstra's Algorithm,
in order to find shortest path we do dijkstra:

a.Mark all nodes unvisited.
 Create a set of all the unvisited nodes called the unvisited set.

b.Assign to every node a tentative distance value: set it to zero for our initial node and to infinity for all other nodes. Set the initial node as current.

c.For the current node, consider all of its unvisited neighbours and calculate their tentative distances through the current node. Compare the newly calculated tentative distance to the current assigned value and assign the smaller one

d.When we are done considering all of the unvisited neighbours of the current node, mark the current node as visited and remove it from the unvisited set. A visited node will never be checked again.

e.If the destination node has been marked visited (when planning a route between two specific nodes) or if the smallest tentative distance among the nodes in the unvisited set is infinity (when planning a complete traversal; occurs when there is no connection between the initial node and remaining unvisited nodes), then stop. The algorithm has finished.

f.Otherwise, select the unvisited node that is marked with the smallest tentative distance, set it as the new "current node", and go back to step e.

* def connected_component(self, id1: int) -> list: Finds the Strongly Connected Component(SCC) that node id1 is a part of.
using bfs algorithms on the vertex v1 and add all black nodes(visited) to list after that doing on reverse graph also add visited nodes to list after that we do union and removee duplicated and return the list that represent SCC

* def connected_components(self) -> List[list]: Finds all the Strongly Connected Component(SCC) in the graph.
by doing connected_component(self, id1: int) -> list function of all nodes in graph and delete duplicated lists

* def plot_graph(self) -> None: for drawing the graph
