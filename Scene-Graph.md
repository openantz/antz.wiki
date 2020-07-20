## - DRAFT in progress -

*Insert image of topo tree with links (both directed and not).

The Native Scene Graph is a collection of topological trees with LINKS. Our topologies are similar to joint based <a href="https://www.khronos.org/files/collada_spec_1_5.pdf">COLLADA Kinematics (ch 10)</a> using a parent child link. The tree structure is NOT constrained to a <a href="https://en.wikipedia.org/wiki/Tree_(graph_theory)">traditonal tree graph</a> and instead allows creating closed loops using a link. Our topologies are similar to various joints that rotate and slide. You can 'limit' specific axes movements to create a variety of kinematic systems.

We use a table of nodes, edges and links. Effectively the links are edges that are not part of the tree structure, and do not effect the tree in the same manor. Hence, links may be drawn between a pair of nodes belonging to the same tree which causes a closed loop. You may also link nodes from two seperate trees.

Our Native Scene Graph is a multi-dimensional visualization based on topologies governed by a <a href="http://neuralphysics.org">Neural Physics Engine (NPE)</a>.

 <a href="https://en.wikipedia.org/wiki/Force-directed_graph_drawing">Force-directed graph</a> 
