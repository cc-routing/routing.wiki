# Introduction
* Published in 2008, it is currently one of the most time-efficient known routing algorithms, considering a simple task of routing from A to B on a given graph without turn-restrictions or partitioning or dynamic changes
* For implementation of turn-restrictions, there are multiple possible options, see [this](https://github.com/blahami2/routing/wiki/Algorithms#turn-restriction-representations) for more details, we will consider the following
    * Expanded graph
        * Expansion happens before the actual preprocessing
        * Does not require any modifications to the algorithm
    * Turn-tables representation
        * Should me more memory-efficient
        * Require multiple modifications
        * CH is not suited well for turn-tables, we will discuss it later [here](https://github.com/blahami2/routing/wiki/Contraction-Hierarchies#turn-tables)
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
          queue.update(nb, nb.distance);  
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
          queue.update(nb, nb.distance);  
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

### Further optimizations
#### Spatial diversity heuristic
* Maintain the number of contracted neighbors for each node
* Add this number to ED (in relation to priority queue)
    * This should help in minimizing the amount of shortcuts (logarithmic instead of linear) in some extreme cases

# Query
* Query uses [bidirectional Dijkstra](https://github.com/blahami2/routing/wiki/Algorithms#bidirectional-dijkstra)
* Routes only to nodes with ranks higher than the current rank, which extremely limits the searched space
* Note: consider shortcut as a regular valid edge, the difference is important only during the route unpacking

## Modified bidirectional Dijkstra
1. Run Dijkstra from source and target (in opposite direction)
    * source
```java
while(running){
  if(sourceQueue.notEmpty()){
    Node node = sourceQueue.extractMin();
    setSourceClosed(node, node.distance);
    if(node.distance > getUpperBound(){
      queue.clear();
    } else 
      if(isTargetClosed(node) && node + targetDistance(node) < getUpperBound()){
        setUpperBound(node + targetDistance(node));
      }
      for(Node neighbor : getNeighbors(n)){ // outgoing edges
        if(node.distance + getDistanceFromTo(node, neighbor) < neighbor.distance && node.rank < neighbor.rank){
          neighbor.distance = node.distance + getDistanceFromTo(node, neighbor);
          neighbor.predecessor = getEdgeFromTo(node, neighbor);
          sourceQueue.update(neighbor, neighbor.distance);  
        }
      }
    }
  }
  if(targetQueue.notEmpty()){
    Node node = targetQueue.extractMin();
    setTargetClosed(node, node.distance);
    if(node.distance > getUpperBound(){
      queue.clear();
    } else 
      if(isSourceClosed(node) && node + sourceDistance(node) < getUpperBound()){
        setUpperBound(node + sourceDistance(node));
      }
      for(Node neighbor : getNeighbors(n)){ // incoming edges
        if(node.distance + getDistanceFromTo(neighbor, node) < neighbor.distance && node.rank < neighbor.rank){ // caution, opposite!
          neighbor.distance = node.distance + getDistanceFromTo(neighbor, node);
          neighbor.predecessor = getEdgeFromTo(neighbor, node);
          targetQueue.update(neighbor, neighbor.distance);  
        }
      }
    }
  }
}
```

## Route unpacking
```java
LinkedList<Edge> route;
Node node = finalNode;
while(isValidPredecessor(predecessor = getSourcePredecessor(node))){
  node = addFirst(route, node, predecessor);
}
node = finalNode;
while(isValidPredecessor(predecessor = getTargetPredecessor(node))){
  node = addLast(route, node, predecessor);
}
```

### Unpacking methods
* Note: Considers shortcut representation by two edges: first and second, while any of these edges can be another shortcut

```java
Node addFirst(Route route, Node node, Edge edge){
  if(isShortcut(edge)){
    addFirst(route, node, getSecondEdge(edge));
    addFirst(route, node, getFirstEdge(edge));
    return getSource(edge)
  } else {
    route.addFirst(edge);
    return getSource(edge);
  }
}
```


```java
Node addLast(Route route, Node node, Edge edge){
  if(isShortcut(edge)){
    addLast(route, node, getFirstEdge(edge));
    addLast(route, node, getSecondEdge(edge));
    return getTarget(edge)
  } else {
    route.addLast(edge);
    return getTarget(edge);
  }
}
```

# Turn-tables
## Preprocessing

### Ranks
#### Issue description
* No shortcut gets created (as shown on the picture)
* There is no way to go via node with rank 2 (which is the correct way) because of its low rank

![CH, turn-tables and ranks](https://github.com/blahami2/routing/blob/images/images/contraction_hierarchies/CH_TT_ranks.png)

#### Possible solution
* Modify node contraction/shortcut calculation as follows
* Mark every witness path containing a relevant turn-restriction as invalid
    * witness path is a path found by Dijkstra's algorithm during preprocessing, which is shorter than a possible shortcut (see preprocessing - contract node)

#### Disadvantages
* Creates a lot more shortcuts (a LOT)
* These newly created shortcuts should hold information about the restrictions as well
    * Can multiply restrictions as well (depends on the implementation)

### Loops
#### Issue description
* Cannot turn via loop - node with the small rank inside the loop is unreachable from the outside

![CH, turn-tables and turning loops](https://github.com/blahami2/routing/blob/images/images/contraction_hierarchies/CH_TT_loops.png)

#### Possible solution
* For each turn-restriction find the shortest path from the incoming edge to the outgoing (restricted)
* Create a shortcut for this path (recursively join every two edges)
* Perform before the ordering phase

#### Disadvantages
* Creates a lot more shortcuts (a LOT)
* These newly created shortcuts should hold information about the restrictions as well
    * Can multiply restrictions as well (depends on the implementation)

### U-turns
#### Description
* Depending on the implementation, there may be two ways of making u-turns forbidden (there may be more, unknown to me at the moment)
    * Create turn-restriction
        * A lot more turn-restrictions and a lot more shortcuts (based on the previous issues)
    * Ban at runtime
* Banning at runtime brings the issue if recognizing that the outgoing edge is in fact the same as incoming edge
    * Shortcut does not hold information about the actual edges, it is recursively defined

#### Possible solution
1. Unpack shortcut and check the edges every time it is checked
    * Very time-consuming
1. Save information about the first and the last edge to each shortcut
    * Slightly more memory-consuming

## Conclusion
* Contraction Hierarchies algorithm is not very pleasant to use with turn-tables
* It brings a lot more issues, making the implementation a lot more complex and the result is not very great
* For example, for Czech Republic, it double the amount of shortcuts (in comparison to expanded graph) and it created 3500000 new turn-restrictions (based on shortcuts). The query then takes 1000x more time
* Certain notes over the internet claim much better results, but still much worse than for expanded graph

# References
* R. Geisberger, P. Sanders, D. Schultes, D. Delling. Contraction Hierarchies: Faster and Simpler
Hierarchical Routing in Road Networks. Universit ̈at Karlsruhe (TH), 76128 Karlsruhe, Germany. http://algo2.iti.kit.edu/schultes/hwy/contract.pdf