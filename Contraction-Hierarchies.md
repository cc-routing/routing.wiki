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

# References
* R. Geisberger, P. Sanders, D. Schultes, D. Delling. Contraction Hierarchies: Faster and Simpler
Hierarchical Routing in Road Networks. Universit ̈at Karlsruhe (TH), 76128 Karlsruhe, Germany. http://algo2.iti.kit.edu/schultes/hwy/contract.pdf