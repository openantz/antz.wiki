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

Note that the World coordinates of a node are the topo (offset) origin for it's child nodes. So the coordinates are not always identical to Local coordinates even with a root object, (it depends on the topo).