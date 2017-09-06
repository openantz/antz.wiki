We use a <a href="https://en.wikipedia.org/wiki/Force-directed_graph_drawing">force-based layout</a> network visualization based on topologies governed by a <a href="http://neuralphysics.org">Neural Physics Engine (NPE)</a>.

*Insert image of topo tree with links (both directed and not).

The Native Scene Graph is a collection of trees with LINKS. Our topologies are similar to joint based <a href="https://www.khronos.org/files/collada_spec_1_5.pdf">COLLADA kinematics (ch 10)</a> using a parent child link. The tree structure is NOT constrained to a <a href="https://en.wikipedia.org/wiki/Tree_(graph_theory)">traditonal tree graph</a> and instead allows creating closed loops with a link. 

We use a table of nodes, edges and links. Effectively the links are edges that are not part of the tree structure, and hence do not effect the tree in the same manor. Hence, links may be drawn between a pair of nodes belonging to the same tree which causes a closed loop. You may also link nodes from two seperate trees.



