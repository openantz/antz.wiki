Our World Space position coordinates (Translate XYZ) are based on a Right-Handed Coordinates, with Z-axis up. Orientation (Rotate XYZ) is defined using (yaw, pitch and roll) in degrees. Neither is restricted in the range (+/- infinity), but our topologies can wrap the coordinates within the topo's unique range (eg. A cube facet has a translate X range of -90 to +90, but a toroid has an X range of -180 to +180 with > 90 corresponding to the inner side of the tube.
- Precision is limited to the 32bit float (native to the GPU).
  - At the equator 1 deg longitude = 111.320km and a 32bit float is going to give you roughly +/- 3m, for details see:
    - [stackoverflowdiscussion on precision for -360.0 to +360](https://stackoverflow.com/questions/7934623/what-is-the-approximate-resolution-of-a-single-precision-floating-point-number-w)
  - If you need greater precision, you can create a parent node (eg. sub-grid), scale it down and the child nodes precision will be relative to their sub-coordinates. For example, you could create a sub-grid that is a map of a city, but scale it such that the units are in meters and then attach the people, buildings, vehicles, etc. to (parent) sub-grid. Then you have 7 digits of precision in meters, so at 10km (10000.00m) from local origin (map center) you get +/- 1cm.
- Translate XYZ (eg. translate_x):
  - KML coordinates can be converted
    - Altitude (Z) is normalized with longitude, eg: Translate Z = 1.0 is 111.320km from the surface.
  - https://en.wikipedia.org/wiki/Longitude
  - The main root grid scal the position of child objects (eg. glyphs).
    - This means that objects coordinates
  - 
- Rotate XYZ
- Scale


Orientation is designed to be in accordance with (Google) KML standard for objects relative to the surface.
Rotate X =
Rotate Y = 
Rotate Z =


