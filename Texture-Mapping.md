
Texture Table:
- **np_texture** table keeps track of the image files.
- **parent_id** specifies the multi-texturing hierarchy (think maps).
- **meta_id** external metadata (such as color space,) default is 0.
- **opacity** default = 1.0 for fully opaque, 0.5 is 50% transparency.
- **crop_min** and **crop_max** XY will trim the texture edges.
- **translate** XYZ will position the texture.
- **rotate** XYZ (KML coords) will orient the texture.
- **scale** XYZ will set the size.
- **tiling** default = 1 repeats XY, 2 for X only, 3 for Y only and 0 for none.
- Only one texture map per 3D models file (at this time).

3D Models Texture File Search Order:
- First it tries the path specified in the 3D models file.
- Then it checks if the texture is in the same folder as the models file.
- Lastly, it searches the default '**usr/global/images**' texture folder.
