3D Models (3DS, OBJ, STL, PLY, COLLADA...) are IMPORTED using the ASSIMP library:

http://assimp.sourceforge.net/main_features_formats.html

Models placed in the '**usr/global/models**' folder are added to the **geometry_id** ('O' key) list at startup. You can also use the File Dialog ('L' key) to load models and auto-assign to the current node(s). At this time we support basic geometry mesh hierarchies and a single texture map per models file.

**np_models** table fields:
- **np_models_id** row id is referenced by parent_id.
- **parent_id** specifies the **models_id** object hierarchy, 0 for root objects.
- **geometry_id** per object, starts at **1001** (lower id's are reserved for primitives).
- **topo_id** defines topology and (if missing vertex normals) type of texture coords.
- **texture_id** links texture map files using the [**np_texture** table](Texture-Mapping).
- **center** XYZ is auto-calculated using a bounding box.
- **rotate** XYZ is manually set in the **np_models** table using [KML Model Orientation](https://developers.google.com/kml/documentation/models).
- **scale** XYZ is auto-normalized to fit into a 2 unit cube.
- **flags** set the import filter, ie: "GTXXXXXXXXXX" will load (only) geometry and textures.
- **object** name in the models scene file.
- **file** name.
- **path** location.

Tip: You can re-generate the (bounding box) **scale** and (geometric) **center** by setting the x/y/z **scale** to zero (in **np_models** table). Note that at draw time, grid objects are scaled to fit the grid extents (and it is assumed the geometry is normalized).

Texture Loading File Search Order:
- First it tries the path specified in the 3D models file.
- Then it checks if the texture is in the same folder as the models file.
- Lastly, it searches the default '**usr/global/images**' texture folder.

See [**np_texture** table](Texture-Mapping) for image processing: crop, scale, rotate....

Future planned import **flags** are "GTKSNMPGLCAT" for: Geometry, Textures, Kinematics, Shading, Nurbs, Morphing, Particles, Geolocation, Lights, Cameras, (track) Animation and Tags. At this time, we only import geometry and its texture map, so "GTXXXXXXXXXX" are the current default flags. 

*Future feature* to **EXPORT** entire scene to a [COLLADA](https://www.khronos.org/collada) file. Initial version will transcode each node to a simple mesh object (by converting mesh verti from model space to world space to create a flattened world coord scene.) Later, we plan to map our **topo** hierarchies to COLLADA **kinematics** tree structures with closed (**link**) loops. Eventually, add track animation, morphing, nurbs, particles, shaders, geolocation, tags, etc.... COLLADA files can be edited with 3D modeling programs or loaded into realtime GIS systems (such as [GeoFusion](http://www.geofusion.com)) or viewed in a standard web browser using [WebGL](https://www.khronos.org/webgl).

-----------------
--- RESOURCES ---

- https://www.khronos.org/collada
- https://www.khronos.org/webgl
- https://developers.google.com/kml/documentation/kmlreference
- http://3doc.i3dconverter.com  (paid 3D converter)

You can search the web for free 3D models, there are lots of paid and free models available.
