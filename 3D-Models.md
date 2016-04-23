3D Models (3DS, OBJ, STL, PLY, COLLADA...) are imported using the ASSIMP library:
 
http://assimp.sourceforge.net/main_features_formats.html

Models placed in the '**usr/global/models**' folder are added to the **geometry_id** ('O' key) list at startup. You can also use the File Dialog ('L' key) to load models and auto-assign to the current node(s). At this time we support basic geometry mesh hierarchies and a single texture map per models file.

**np_models_id** table overview:
- **parent_id** specifies the models file object hierarchy, 0 for root objects.
- **geometry_id** per object, starts at **1001** (lower id's are reserved for primitives).
- **topo_id** defines topology and (if missing vertex normals) type of texture coords.
- **texture_id** links texture map files using the [**np_texture** table](Texture-Mapping).
- **center** is auto-calculated using a bounding box.
- **rotate** XYZ (KML orientation) is manually set in the **np_models** table.
- **scale** is auto-normalized to fit into a 2 unit cube.
- **flags** import flags, ie: "GXTXXXXX" will import (only) the geometry and textures.
- **file** models file name.
- **path** models file location.

Note that the grid scales its objects to fit the grid, (and it assumes the geometry is normalized).

Tip: You can re-generate the (bounding box) **scale** and (geometric) **center** by setting the x/y/z **scale** to zero (iny **np_models** table). If scale isn't zero then it uses the table values for both scale and center.

*At this time we only import geometry and its texture map, so "GXTXXXXX" is the default import flags. Future flags to planned are "GLCPMTTT" for: Geometry, Particles, Textures, Materials, Lights, Cameras, Tags and Tracks.

Texture Loading File Search Order:
- First it tries the path specified in the 3D models file.
- Then it checks if the texture is in the same folder as the models file.
- Lastly, it searches the default '**usr/global/images**' texture folder.

See [**np_texture** table](Texture-Mapping) for image processing: crop, scale, rotate....

**Future feature to export entire scene to a COLLADA file. Initial version will transcode each node to a simple mesh object. The file could be edited with 3D modeling programs or viewed in the web browser using WebGL.

-----------------
--- RESOURCES ---

If your 3D data is in another format or has difficulty loading, then try a converter such as: 

http://3doc.i3dconverter.com (shareware)

Free (and paid) models links:

*Future features may include support for models files with multiple objects.