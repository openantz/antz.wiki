3D Model geometry (3DS, OBJ, STL, PLY, COLLADA...) is imported using the ASSIMP library:
 
http://assimp.sourceforge.net/main_features_formats.html

Models placed in the '**usr/global/models**' folder are loaded at startup. The imported models are appended to the geometry list ('O' key). Also, you can use the File Dialog ('L' key) to load a model and auto-assign it to the current node(s).

- Model attributes are stored in the '**np_models**' and '**np_texture**' tables.
- Model **geometry_id** starts at 1000, (id's below 1000 are reserved for primitives).
- Models are auto-scaled to fit into a 2 unit cube.
- Models are auto-centered.
- Only one texture map per 3D model file supported.

Textures are loaded from the path specified in the 3D model file. If not found, it searches the same folder as the model file, followed by the default '**usr/global/images/**' folder.

Note that the '**np_models**' table will override the auto-generated **scale** and (local origin) **center**.

*Future feature to export entire scene to a COLLADA file.

-----------------
--- RESOURCES ---

If your 3D data is in another format or has difficulty loading, then try a converter such as: 

http://3doc.i3dconverter.com (shareware)

Free (and paid) models links:

*Future features may include support for model files with multiple objects.