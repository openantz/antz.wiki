3D models placed in the 'usr/global/models' folder are loaded at startup. The models are added to the geometery list ('O' key).

Texture are loaded from the path specified in the 3D model file. If not found, it searches the same folder as the model file, followed by the default 'usr/global/images/' folder.

You can also use the File Dialog ('L' key) to manually load. The model will be assigned to the currently active node.

The 'np_models' and 'np_texture' tables store file paths when a scene is saved.
Models geometry_id's start at 1000, (the lower thousand id's are reserved for primitives.)

Model formats (such as 3DS, OBJ, STL, PLY...) are imported using the ASSIMP library:
 
http://assimp.sourceforge.net/main_features_formats.html

At this time we only support one model and one texture map per 3D model file.

-----------------
--- RESOURCES ---

If your 3D data is in another format or has difficulty loading, then try a converter such as: 

http://3doc.i3dconverter.com (shareware)

Free (and paid) models links:

*Future features may include support for model files with multiple objects.