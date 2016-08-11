# Data structures
## Array
* n<sup>2</sup> complexity

## Fibonacci heap
* n*log(n) complexity (100x faster for simple Prague query)

## Binomial heap
# Routing algorithms
## Dijkstra
### Description
* Base algorithm, optimal

### Computation
```
for each node in G
node.distance = infinity
source_node.distance = 0
while (node N = data_structure.extract_min() != target)
    for each neighbour T of node N
        distance = N.distance + <N,T>.length
        if Distance < T.distance
            T.distance = Distance
            T.predecessor = N
```

## A*
### Description
* Simple heuristic with straight line lower bound

### Computation
```
for each node in G
    node.estimated_dist = min_dist(node, target)
    node.distance = node.distance + node.estimated_dist (always)
… Dijkstra…
```

## A* landmarks
### Description
* Uses set of landmarks (precomputed nodes with one-to-all and all-to-one results)
* Computes heuristic function based on them

### Preprocessing
```
for each node_l in L
    for each node_u in G
        node_l.distance_to[u] = shortest_distance(l,u)
        node_l.distance_from[u] = shortest_distance(u,l)
```

### Computation
```
for each u in G
u.estimated_dist = max of (max(dist(u,l)-dist(t,l),dist(l,t)-dist(l,u))) of all l
u.distance = u.distance + u.estimated_dist (always)
… Dijkstra…
```

## Arc flags
### Description
* Divides map into certain distinct areas (with overlapping borders)
* Directs based on those areas
* Each edge has a flag for a certain area (does it lead there or not?)
* At the beginning of search, it is pretty straight-forward, usually just one edge leads there
* As the algorithm gets closer to the area, more edges lead there (to various points of the area) - now comes the Dijkstra to find the minimum of those, simply consider only these edges

### Preprocessing
`// foreach arc in area A compute if it leads to area B...Z and write 0 or 1`
### Computation
`// ignore edges with 0 according to the target area, the rest is Dijkstra`
## Bidirectional Dijkstra
### Description
* Dijkstra from source (regular) and target (reversed)

### Preprocessing
### Computation
`Do Dijkstra until a node is closed by both Dijkstras and any other solution would be worse (hold current min as an upper bound)`

## Contraction Hierarchies
### Description
* Prioritizes significant nodes over insignificant
* Computes over simplified graph via bidirectional Dijkstra algorithm
* Brief description of the principles follow, for more detailed information see [page](https://github.com/blahami2/routing/wiki/Contraction-Hierarchies) dedicated only to CH algorithm

### Preprocessing
#### Contract all nodes until the graph is empty
* Create ordering counter OC = 1
* Remove the node, set its order number R (rank) to OC, increment OC
* Preserve shortest paths (create shortcuts for every shortest path leading through that node)
    * For every shortcut add information about removed node for later path construction

#### Node ordering
* Priority queue based on attractivity - the less shortcuts need to be created on removal, the better
* Edge difference (ED) = S (#shortcuts) - E (#edges)
    * ED … Priority value

#### Heuristics for ED maintenance
* Straightforward approach
    * Recompute after every contraction
    * n<sup>2</sup>
* Lazy update heuristic
    * “Update ED on demand”
    * Compute ED for all the nodes
    * Before contracting node with the smallest ED and see if it’s still smallest
    * If not, repeat for the next smallest
* Neighbours only heuristic
    * After each contraction recompute only the neighbours of the contracted node
* Periodic update heuristic
    * Full recomputation every X rounds
* **Spatial diversity heuristic** - ALWAYS ADD TO ONE OF THE ABOVE
    * For each node maintain the number of neighbours, that have already been contracted
    * Add this number to ED

### Preprocessing with turn-tables
* In addition to the text above
* Very inefficient, memory and time consuming
    * CH is not easily suitable for turn-tables representation of turn-restrictions

#### Precompute loops
* For each turn-restriction find the shortest path from the incoming edge to the outgoing (restricted) edge with the turn-restrictions in mind
* Create a shorcut for this path (recursively join every 2 edges)
* **Must be performed before the actual preprocessing begins!**
* A lot more shortcuts get created

#### Contract node
* Add turntables to the Dijkstra’s (compute with them in mind)
* Add turntable for each shortcut, which contains an edge, which is in some turntable already
    * Only for start/end edge, inner edges cannot contain a full turn restriction
    * Build from bottom-up, this way only the two edges/shortcuts, which is the new shortcut created from, have to be checked (without recursion)
    * Might have to check all the adjacent edges/shortcuts for the turn restrictions

#### Query
* Do not allow u-turns
    * forbidden by the algorithm itself (otherwise it would create extreme amount of shortcuts)
    * incoming edge must be checked against the outgoing edge, if they are not identical (only opposite)
    * watch out for shortcuts

### Computation
* Perform Dijkstra from the source, consider only edges from lower R to higher R
* Perform Dijkstra from the target with opposite directions, consider only edges from higher R to lower R (or lower to higher on the modified - opposite graph)
* Select the minimal sum from all the nodes visited by both, that is the shortest path

### Efficiency
* When searching for shortcuts, all pairs (from-to) must be examined - perform one-to-all Dijkstra for each FROM, not one-to-one for each pair
* Compute the Dijkstra only up to the longest possible shortcut from the FROM node instead of a constant distance
* Initial ED computation can be performed in parallel, and so can be the computation of neighbours divided into sets and performed in parallel

### Postcomputation
## Comparison

| Algorithm               | Time                                    | Memory                                               | Notes |
|-------------------------|-----------------------------------------|------------------------------------------------------|-------|
| Dijkstra                | full search                             | graph, queue                                         |       |
| A*                      | full search with heuristic              | graph, queue, distances                              |       |
| Arc-flags               | straight search based on areas, then A* | graph, queue, distances, N bit per edge (N = #areas) |       |
| Bidirectional Dijkstra  | half search                             | graph, 2x queue                                      |       |
| Contraction Hierarchies | monotone search                         | graph, 2x queue, 2x distances                        |       |

# Non-routing algorithms
## Data structures
### K-means clustering
* Hierarchy clustering structure with constant level and node size etc.

# Turn restriction representations
## Expanded graph (Fully blown)
* Two vertices per directed arc
* Fully represented turns

[[https://github.com/blahami2/routing/blob/images/images/algorithms/expansion.png|alt=full crossroad expansion]]

## Expanded graph (Arc-based)
* Only tail vertices of each intersection

[[https://github.com/blahami2/routing/blob/images/images/algorithms/arcbased.png|alt=arc-based crossroad expansion]]

## Turn-tables
* Each intersection is associated with a turntable T
* T[i][j] represents the cost of turning from the i-th incoming arc into the j-th outgoing arc
* Shared tables among vertices
* Possible alternative
    * Turn tables [nodes][sequences][edges]
    * For each node (the node before the last node of the sequence), there is an array of sequences, for each sequence, there is an array of edges
    * The way is forbidden if and only if it matches any sequence
    * The predecessor array + the outgoing edge match any sequence
* Note
    * Algorithms must be modified to allow loops (visiting a node twice or more)
    * In addition to node as a state representation, also incoming edge is a part of the state (TODO)

[[https://github.com/blahami2/routing/blob/images/images/algorithms/turntable.png|alt=turn-table crossroad representation]]

# Long-distance routing
## Segmentation
* Separate into segments
* Requires
    * Loading segment graph into memory
    * Calculate distances to border nodes
    * Load adjacent segments
    * Calculate distances to border nodes in addition to the previously calculated values
    * Repeat until hitting the target node
* Infeasible 

## Flash memory-based routing
* Do not load the graph into memory, load nodes on demand instead
    * Load the starting nodes and its neighbours, calculate
    * Repeat until the target is reached
* Requires small amount of examined nodes
    * Optimized algorithms (CH, CRP)
    * The I/O is the bottleneck

### Database
* Support for all the other operations (node search, path load, etc.)
* SQL query per each node
    * Possible optimization
    * Measure performance for K-neighbourhood (multiple joins) vs. database access (more I/O)
        * Eg. load node and its neighbours up distance 100 means fewer loads but more join operations
        * Eg. load a single node means more loads and fewer joins

### Binary file
* Optimized data structure
* Each block contains certain set of nodes and edges, also an array of adjacent blocks
    * Array of blocks (4kb per block)
    * Each block contains list of adjacent blocks (references)
    * Each block contains list of nodes (references to first edge in the list)
    * Each block contains list of edges (references to edge structures - internal or external)
* Topology sorting inside the memory
* Blocks of a certain size
    * Requires measuring the optimum
    * 4KB in the article

[[https://github.com/blahami2/routing/blob/images/images/algorithms/discbased.png|alt=data (block) representation]]

## State separation
* How to separate countries into separated files while preserving routability amongst them?

### Simple (requires further analysis)
* Precompute all the data (preprocess) for CH -> shortcuts
* When downloading a state, add a shortcut if and only if it is tagged only by this state
* When downloading another state, add also shortcut if it passes only through this state and the states already downloaded

# Common routing-related issues

## Routing from edge instead of node

### Description
* In real world scenarios it is usually necessary to start from an edge (or a set of nodes) instead of a single crossroad (for example due to turn-restrictions or something)

### Solution
* (Edge) for starting point, take target node of the edge, for ending point, take source node of the edge
* (Edge) for two-way edges (not one-way) you can decide to take both ends (nodes)
* Calculate necessary distances to the nodes (for example distance from clicked coordinates)
* Add nodes into the priority queue with the calculated distances
* When checking whether the final node was found, compare the current note with all the ending nodes (simply map/set.contains), take the additional distance and create an upper bound
* End algorithm when upper bound is lower than current distance

## Routing between two points on the same edge

### Description
* Two points on the same edge do not necessarily mean that the edge is the best possible route
* Routing must be performed
* But mapping (see above) of source/target nodes might result in ignoring the route via edge

### Solution
* Use distance of the nodes on the edge as an upper bound
* Consider it a special case when creating route

# References
1. https://ad-wiki.informatik.uni-freiburg.de/teaching/EfficientRoutePlanningSS2012 
1. P. Sanders, D. Schultes, Ch. Vetter. Mobile Route Planning. Universit ̈at Karlsruhe (TH), 76128 Karlsruhe, Germany. http://algo2.iti.kit.edu/schultes/hwy/mobileSubmit2.pdf
1. D. Delling, A. V. Goldberg, T. Pajor, R. F. Werneck. Customizable Route Planning in Road Networks. Microsoft Researcg Sillicon Valley, Karlsruhe Institute of Technology. 2013. https://www.microsoft.com/en-us/research/wp-content/uploads/2013/01/crp_web_130724.pdf
