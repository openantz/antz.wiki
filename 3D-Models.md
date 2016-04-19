3D Models geometry (3DS, OBJ, STL, PLY, COLLADA...) is imported using the ASSIMP library:
 
http://assimp.sourceforge.net/main_features_formats.html

Models placed in the '**usr/global/models**' folder are added to the **geometry_id** ('O' key) list at startup. You can also use the File Dialog ('L' key) to load a model and auto-assign it to the current node(s).

- Models are kept track of using '**np_models**' and '**np_texture**' CSV tables.
- Models **geometry_id** starts at **1001**, (the first thousand id's are reserved for primitives).
- Models Scale is normalized to fit into a 2 unit cube.
- Models are auto-centered
- Rotate XYZ orientation can be manually set in the **np_models** table.
- Only one texture map per 3D models file.

Tip: You can re-generate the (bounding box) **scale** and (geometric) **center** by setting the x/y/z **scale** to zero (in the **np_models** table). If the scale is not zero, then it will use the values specified in the table. Note that the grid scales its objects up to fit the grid, (and it assumes the geometry normalized).

Texture Loading Search Order:
- First it tries the path specified in the 3D model file.
- Then it checks if the texture is in the same folder as the models file.
- Lastly, it searches the default '**usr/global/images**' texture folder.

*Future feature to export entire scene to a COLLADA file.

-----------------
--- RESOURCES ---

If your 3D data is in another format or has difficulty loading, then try a converter such as: 

http://3doc.i3dconverter.com (shareware)

Free (and paid) models links:

*Future features may include support for models files with multiple objects.