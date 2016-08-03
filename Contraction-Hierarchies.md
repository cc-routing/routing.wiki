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

# References
* R. Geisberger, P. Sanders, D. Schultes, D. Delling. Contraction Hierarchies: Faster and Simpler
Hierarchical Routing in Road Networks. Universit ̈at Karlsruhe (TH), 76128 Karlsruhe, Germany. http://algo2.iti.kit.edu/schultes/hwy/contract.pdf