--- DRAFT IN PROGRESS ---

## World Space - Main Grid

Our native 3D World [Cartesian coordinates](https://en.wikipedia.org/wiki/Cartesian_coordinate_system#Orientation_and_handedness) are derived from the [(GIS) KML standard](), with a notable exception, our coordinates are a [normalized orthagonal basis]() (versus KML which uses degrees of Latitude, Longitude and Altitude in meters). Our **Y-axis** (Latitude) and **Z-axis** (Altitude) are **normalized with Longitude** at the equator. Hence, our units differ from the KML standard, but can be converted. Earth's circumference around the poles is 40007.863km and around the equator is 40075.017km. 
- All coordinates (position & orientation) follow the [Right-hand rule](https://en.wikipedia.org/wiki/Right-hand_rule).
  - `translate_x ...y ..z` position units:
    - X-axis = 1.0 = a degree of Longitude = 111319.49m (ONLY) at the equator.
    - Y-axis = 1.0 = a degree of Latitude = 111329.53m on average. 
    - 1 unit on the Z-axis is normalized with Longitude, eg. `translate_z = 1.0 = 111319.46m altitude (KML)`
      - Earth is approximately an oblate spheroid, hence the length of a degree of Latitude varies.

http://www.csgnetwork.com/degreelenllavcalc.html

## Hyperglyphs Tree of Topologies

[Topological space](https://en.wikipedia.org/wiki/Topological_space) is the most general notion of a [mathematical space](https://en.wikipedia.org/wiki/Space_(mathematics)).

Each **glyph** in a **hyperglyph tree** defines a child **Embedded Space** basis which is akin to a subspace. But is NOT a [subspace]() in the strict definition of the term, as the Embedded Space is not necessarily a subset (subspace) of the parents basis. That is to say the embedded space can be defined as any other type of space. Topo-Topo offsets and child to parent scaling relationships.

### Hyperglyphs Inherit a Compound of Spaces

Each glyph in a hyperglyph tree has a local space (basis) that is a compound basis of all its ancestors, as well as its own topology.
A glyph becomes a hyperglyph when it has a family, either an attached parent glyph or any number of children (of any type). Each glyph has it's own space (basis), which is a combination of their own topo type and their parents (ancestrial) compound basis (tree of topos) and this determines the attributes of their space.  In compute terms this is model space matrix stack. That is each node transforms the model matrix to position, orient and scale (non-uniform XYZ)
*OpenGL uses a modelview matrix which is the model matrix multiplied by a (virtual camera) view matrix.

### Cube with Subspace Topologies

Our cube '`np_topo_id = 1`' has an independent '`subspace`' topology for each of the six facets. Each `subspace` has a Cartesian coordinate system whose origin projects orthogonally from the center of its facet, (+Z away from the surface),

Cube facet subspace orientations are as follows: The sides of the cube all have their North edge touching the top of the cube with subspace = 1 on the East (+X), 2 facing West(-X), 3 facing North(+Y), 4 facing South(-Y), 5 is the top(+Z) and 6 is the bottom(-Z). Note that the top and bottom are both oriented such that their North(+Y) edge touches the North facet (subspace 3), this keeps them oriented in the same direction as the cubes parent glyph.

The face of the facet is bound to KML coordinates, which means that while it appears square, it has +/- 180 on the X-axis (longitude) and +/- 90 on the Y-axis (latitude) (note that it does not squish it's children, ie. the subspace children are given a uniform scale (if the cube scale is uniform). So a worldmap will appear square and so will its children!

## Link Space

**Links** are **NOT** a "child **Embedded Space**", but they are an "Embedded Space". They are positioned in **World Space** such that they link (connect) any two glyphs and they have their own space. The default **Link Space** is a kind of cylindrical space whose Z-axis is scaled to fit between its two endpoint glyphs and has the additional property of '`ratio`' which sets the XY scale, (the topologies radius in World Space). Link end-A is its parent and link end-B is its first child, so links are directional graphs, (but may be traversed bi-directionaly).

## Spacetime Topology and Scope

The Universe is misunderstood, suffice 
https://en.wikipedia.org/wiki/Spacetime_topology

## Eigenbasis for Any Space

[_"Showing that eigenbasis makes for good coordinate systems"_](https://www.khanacademy.org/math/linear-algebra/alternate-bases/eigen-everything/v/linear-algebra-showing-that-an-eigenbasis-makes-for-good-coordinate-systems) - video by Sal Khan

Eigenvectors with eigenvalues and matrix operations can (and are) used to transform the basis (space) of any n-Dimensional space to any other basis, eg. your screen is (typically) a 2D plane, the illusion of 3D is (in part) a projection of 3D model space (basis) onto a 2D basis (screen space) space is a projection This rather convient for computing (especially GPU's) which are rather good at matrices.
Scale Relativity

Showing that an eigenbasis makes for good coordinate systems

###

- [Topological space](https://en.wikipedia.org/wiki/Topological_space) and coordinates:
  - Model coordinates vs camera view.
    - Default model coordinates are an 
  - Local vs World coordinates for nodes

  - Non-3D Euclidean spaces
  - Our default main `grid` topology is a 

[Euclidean Space](https://en.wikipedia.org/wiki/Euclidean_space)
[Eigenspaces & Egienbasis](https://en.wikipedia.org/wiki/Eigenvalues_and_eigenvectors#Eigenspaces,_geometric_multiplicity,_and_the_eigenbasis)

*Note that the **Right-hand rule** is also the international standard for a laws of physics and math.

as (32bit) decimal floats 

Further details about KML coordinates can be found here:
- [Google KML coordinates - World Position]()
- [

Our World Space position coordinates (Translate XYZ) are based on a Right-Handed Coordinates, with Z-axis up. Orientation (Rotate XYZ) is defined using (yaw, pitch and roll) in degrees. Neither is restricted in the range (+/- infinity), but our topologies can wrap the coordinates within the topo's unique range (eg. A cube facet has a translate X range of -90 to +90, but a toroid has an X range of -180 to +180 with > 90 corresponding to the inner side of the tube.
- Precision is limited to the 32bit float (native to the GPU).
  - At the equator 1 deg longitude = 111.320km and a 32bit float is going to give you roughly +/- 3m, for details see:
    - [stackoverflow topic on 32bit precision for -360.0 to +360](https://stackoverflow.com/questions/7934623/what-is-the-approximate-resolution-of-a-single-precision-floating-point-number-w)
  - If you need greater precision, you can create a parent node (eg. sub-grid), scale it down and the child nodes precision will be relative to their sub-coordinates. For example, you could create a sub-grid that is a map of a city, but scale it such that the units are in meters and then attach the people, buildings, vehicles, etc. to (parent) sub-grid. Then you have 7 digits of precision in meters, so at 10km (10000.00m) from local origin (map center) you get +/- 1cm.
- Translate XYZ (eg. translate_x):
  - KML coordinates can be converted
    - Altitude (Z) is normalized with longitude, eg: Translate Z = 1.0 is 111.320km from the surface.
  - https://en.wikipedia.org/wiki/Longitude
  - The main root grid scale will affect the (visually drawn) world position of child objects (eg. glyphs). But their relative coordinates will 
    - This means that objects coordinates
  - 
- Rotate XYZ orientation follows the (Google) KML object standard:
  - X = Heading (yaw) in CW degrees range is 0 to 360
    - North = 0.0 or 360.0, West = 
  - Y = Tilt (pitch).
- Scale is independent for each axis (`scale_x ..y ..z`)
  - Scaling a affects the world position of child nodes:
    - Local node coordinates remain the same, regardless of scale (at any level in the tree).
    - Note that scaling a grid affects world position but not the shape of the grids children.
- Topology (`np_topo_id`)
  - Plane, Sphere, Cylinder, Cube, Torus and more.
    - Cube has 6 facets each facet is a `subspace` topology :
      - https://en.wikipedia.org/wiki/Subspace_topology

Orientation is designed to be in accordance with (Google) KML standard for objects relative to the surface.
Rotate X =
Rotate Y = 
Rotate Z =

----
### GUI Compass Indicator

The compass default mode is to display 'World' coordinates for the current node. You can click on the compass heading (top menu bar item) to change the display mode to 'Local' coordinates, which are relative to their parents topo space, ('translate_x/y/z' is local coordinates). 

Note that the World coordinates of a node are the topo (offset) origin for it's child nodes. So the coordinates are not always identical to Local coordinates even for a root node, (it depends on the topo).