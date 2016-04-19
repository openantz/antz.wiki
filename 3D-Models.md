3D Models geometry (3DS, OBJ, STL, PLY, COLLADA...) is imported using the ASSIMP library:
 
http://assimp.sourceforge.net/main_features_formats.html

Models placed in the '**usr/global/models**' folder are added to the **geometry_id** ('O' key) list at startup. You can also use the File Dialog ('L' key) to load a model and auto-assign it to the current node(s).

- **np_models** table stores geometry attributes.
- Models **geometry_id** starts at **1001**, (lower id's are reserved for primitives).
- **scale** is normalized to fit into a 2 unit cube.
- **center** is set using a bounding box
- **rotate** XYZ (KML orientation) can be manually set in the **np_models** table.

Tip: You can re-generate the (bounding box) **scale** and (geometric) **center** by setting the x/y/z **scale** to zero (in the **np_models** table). If scale isn't zero then it uses the table values for both scale and center. Note that the grid scales its objects up to fit the grid, (and it assumes the geometry is normalized).

Texture Loading:
- **np_texture** table keeps track of the image files.
- **opacity** default = 1.0 for fully opaque, 0.5 is 50% transparency.
- **tile** default = 1 tiles XY, 2 for X only, 3 for Y only and 0 for none.
- **crop_min** and **crop_max** XY will trim the texture edges.
- **translate** XYZ will position the texture.
- **rotate** XYZ (KML coords) will orient the texture.
- **scale** XYZ will set the size.
- Only one texture map per 3D models file (at this time).

Texture Loading File Search Order:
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