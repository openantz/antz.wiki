3D models placed in the 'usr/global/models' folder are automatically loaded at startup.

By default, the texture will be loaded from the path location specified by the 3D model file. If the texture is not found at the specified location, then it will look for the file in the same folder as the model followed by the default 'usr/global/images/' folder.

You can also use the File Dialog ('L' key) to manually load.

The 'np_models' and 'np_texture' tables store file paths when a scene is saved.

Model formats (3DS, OBJ, STL, PLY...) are imported using the ASSIMP library:
 
http://assimp.sourceforge.net/main_features_formats.html

At this time we only support one model and one texture map per 3D model file.

If your 3D data is in another format or has difficulty loading, then try a converter such as: 

http://3doc.i3dconverter.com (shareware)

*Future features may include support for model files with multiple objects.