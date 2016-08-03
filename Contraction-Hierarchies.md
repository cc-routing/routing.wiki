# Introduction
* Published in 2008, it is currently one of the most time-efficient known routing algorithms, considering a simple task of routing from A to B on a given graph without turn-restrictions or partitioning or dynamic changes
* For implementation of turn-restrictions, there are multiple possible options, see [this](https://github.com/blahami2/routing/wiki/Algorithms#turn-restriction-representations) for more details, we will consider the following
    * Expanded graph
        * Expansion happens before the actual preprocessing
        * Does not require any modifications to the algorithm
    * Turn-tables representation
        * Should me more memory-efficient
        * Require multiple modifications
        * CH is not suited well for turn-tables, we will discuss it later
* The following text focuses on describing the implementation procedure and all the related issues

# Preprocessing
* Each node gets contracted in some order
* Node contraction stands for removal of the node, while preserving all the shortest paths
* The order, in which the nodes are contracted, is a plain optimization issue - it can be as well random, but usually some heuristic is used

## Ordering
* Usually, there is an indicator called edge difference (ED)
* ED is calculated as follows: ED = node_degree - number_of_shortcuts
    * node_degree is the amount of edges connected to the node
    * number_of_shortcuts is the amount of shortcuts that has to be created, should the node be removed
* Priority queue should be used, where ED is the value and node is the element
```java
Queue queue = new PriorityQueue<Integer,Node>();
for(Node node : nodes){
  int numberOfShortcuts = calculateShortcuts(node);
  int nodeDegree = getNodeDegree(node);
  int ed = nodeDegree - numberOfShortcuts;  
  queue.add(node, ed);
}
```
### Calculate number of shortcuts
1. Obtain node's neighbors
1. Calculate distances between each two neighbors via given node (from NeighborA to node and from node to NeighborB)
1. For each neighbor 
  1. Perform Dijkstra's one-to-all search
    * Use maximal distance calculated before related to given node as an upper bound 
  1. Compare distances computed by Dijkstra with distances calculated before
  1. Create new shortcut where the original distance is smaller
    * Remove shortcuts after finishing the function, they must not influence the rest of the process, they only serve to see what would happen, should the node be contracted now
1. Count created shortcuts

```java
int calculateShortcuts(Node node){
  int shortcutCounter = 0;
  List<Node> neighbors = getNeighbors(node);
  Map<NeighborPair,Distance> neighborPairDistances = calculateMinimalDistanceBetweenNeighborsViaNode(graph, neighbors, node);
  for(Node neighbor : neighbors){
    Queue queue = new PriorityQueue<Distance,Node>();
    queue.add(neighbor, 0);
    while(queue.notEmpty()){
      Node n = queue.extractMin();
      if(n.distance > getUpperBound(neighborPairs, neighbor){
        break;
      }
      for(Node nb : getNeighbors(n)){
        if(n.distance + getDistanceFromTo(n, nb) < nb.distance){
          nb.distance = n.distance + getDistanceFromTo(n, nb);
        }
      }
    }
    for(Node n : neighbors){
      NeighborPair neighborPair = new NeighborPair(neighbor, n);
      if(n.distance > neighborPairDistances.get(neighborPair)){
        shortcutCounter++;
        addTemporaryShortcut(neigborPair);
      }
    }
  }
  return shortcutCounter;
}
```

## Contracting
1. One by one, take each node from the queue and contract it
1. After contracting a node, update its neighbors' EDs
    * There are multiple options for ED maintenance, see [here](https://github.com/blahami2/routing/wiki/Algorithms#heuristics-for-ed-maintenance)
    * **Caution!** Do not forget to mark contracted nodes as inactive, do not update them again.

```java
while(queue.notEmpty()){
  Node node = queue.extractMin();
  contractNode(node);
  for(Node neighbor : getNeighbors(node)){
    int numberOfShortcuts = calculateShortcuts(neighbor );
    int nodeDegree = getNodeDegree(neighbor );
    int ed = nodeDegree - numberOfShortcuts;
    queue.update(node, ed);  
  }
}
```

### Contract node
1. Obtain node's neighbors
1. Calculate distances between each two neighbors via given node (from NeighborA to node and from node to NeighborB)
1. For each neighbor 
  1. Perform Dijkstra's one-to-all search
    * Use maximal distance calculated before related to given node as an upper bound 
  1. Compare distances computed by Dijkstra with distances calculated before
  1. Create new shortcut where the original distance is smaller
1. Count created shortcuts

### Further optimizations
#### Spatial diversity heuristic
* Maintain the number of contracted neighbors for each node
* Add this number to ED (in relation to priority queue)
    * This should help in minimizing the amount of shortcuts (logarithmic instead of linear) in some extreme cases

```java
void contractNode(Node node){
  List<Node> neighbors = getNeighbors(node);
  Map<NeighborPair,Distance> neighborPairDistances = calculateMinimalDistanceBetweenNeighborsViaNode(graph, neighbors, node);
  for(Node neighbor : neighbors){
    Queue queue = new PriorityQueue<Distance,Node>();
    queue.add(neighbor, 0);
    while(queue.notEmpty()){
      Node n = queue.extractMin();
      if(n.distance > getUpperBound(neighborPairs, neighbor){
        break;
      }
      for(Node nb : getNeighbors(n)){
        if(n.distance + getDistanceFromTo(n, nb) < nb.distance){
          nb.distance = n.distance + getDistanceFromTo(n, nb);
        }
      }
    }
    for(Node n : neighbors){
      NeighborPair neighborPair = new NeighborPair(neighbor, n);
      if(n.distance > neighborPairDistances.get(neighborPair)){
        addShortcut(neigborPair);
      }
    }
  }
}
```

# References
* R. Geisberger, P. Sanders, D. Schultes, D. Delling. Contraction Hierarchies: Faster and Simpler
Hierarchical Routing in Road Networks. Universit ̈at Karlsruhe (TH), 76128 Karlsruhe, Germany. http://algo2.iti.kit.edu/schultes/hwy/contract.pdf