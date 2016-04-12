3D models placed in 'usr/global/models' folder are added to the geometry list ('O' key) at startup. The 'np_models' and 'np_texture' tables keep track of the model attributes.

- Model geometry_id's start at 1000, the lower thousand id's are reserved for primitives.
- Models are pre-scaled to fit into a 2 unit cube.
- Models local origin is auto-centered.

*Note that the 'np_models' table can override the scale and local origin.

Textures are loaded from the path specified in the 3D model file. If not found, it searches the same folder as the model file, followed by the default 'usr/global/images/' folder.

You can also use the File Dialog ('L' key) to manually load files. The model will be assigned to the currently active node.

Model formats (such as 3DS, OBJ, STL, PLY...) are imported using the ASSIMP library:
 
http://assimp.sourceforge.net/main_features_formats.html

As of 2016-04-12 we only support one texture map per 3D model file.

-----------------
--- RESOURCES ---

If your 3D data is in another format or has difficulty loading, then try a converter such as: 

http://3doc.i3dconverter.com (shareware)

Free (and paid) models links:

*Future features may include support for model files with multiple objects.