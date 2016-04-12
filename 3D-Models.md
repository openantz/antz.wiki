Model formats (3DS, OBJ, STL, PLY, COLLADA...) are imported using the ASSIMP library:
 
http://assimp.sourceforge.net/main_features_formats.html

Use the File Dialog ('L' key) to manually load files. The model will be assigned to the currently active node.

3D models placed in '**usr/global/models**' folder at startup are added to the geometry list ('O' key).

- Model attributes are stored in the '**np_models**' and '**np_texture**' tables.
- Model **geometry_id** starts at 1000, the lower thousand id's are reserved for primitives.
- Models are pre-scaled to fit into a 2 unit cube.
- Models local origin is auto-centered.
- One texture map per 3D model file.

*Note that the '**np_models**' table can override the scale and local origin.

Textures are loaded from the path specified in the 3D model file. If not found, it searches the same folder as the model file, followed by the default '**usr/global/images/**' folder.

*Future feature to export entire scene to a COLLADA file.

-----------------
--- RESOURCES ---

If your 3D data is in another format or has difficulty loading, then try a converter such as: 

http://3doc.i3dconverter.com (shareware)

Free (and paid) models links:

*Future features may include support for model files with multiple objects.