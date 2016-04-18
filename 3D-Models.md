3D Model geometry (3DS, OBJ, STL, PLY, COLLADA...) is imported using the ASSIMP library:
 
http://assimp.sourceforge.net/main_features_formats.html

Models placed in the '**usr/global/models**' folder are added to the **geometry_id** ('O' key) list at startup. You can also use the File Dialog ('L' key) to load a model and auto-assign it to the current node(s).

- Model attributes are stored in the '**np_models**' and '**np_texture**' CSV tables.
- Model **geometry_id** starts at 1001, (id's below 1001 are reserved for primitives).
- Models Scale is normalized to fit into a 2 unit cube.
- Models are auto-centered
- Rotate XYZ orientation can be manually set in the **np_models** table.
- Only one texture map per 3D model file.

Texture Loading Search Order:
- First it tries the path specified in the 3D model file.
- Then it checks if the texture is in the same folder as the model file.
- Lastly, it searches the default '**usr/global/images**' texture folder.

Note that the '**np_models**' table will override the auto-generated **scale** and (geometric) **center**. Also, that models assigned to grids are scaled up at draw time to fit a 360 length cube.

*Future feature to export entire scene to a COLLADA file.

-----------------
--- RESOURCES ---

If your 3D data is in another format or has difficulty loading, then try a converter such as: 

http://3doc.i3dconverter.com (shareware)

Free (and paid) models links:

*Future features may include support for model files with multiple objects.