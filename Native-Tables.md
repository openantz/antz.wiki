- [**Overview**](Native-Tables#overview)
- [**Tables**](Native-Tables#tables)
- [**Table Constants**](Native-Tables#table-constants)
- [**Field Details**](Native-Tables#table-constants)
  - [Tree Hierarchy](Native-Tables#tree-hierarchy)
  - [Coordinates](Native-Tables#coordinates)
- [**CSV Conventions**](Native-Tables#our-csv-conventions)
- [**Changelog**](Native-Tables#changelog)

Note that **DB tables** use the underscore naming convention (**np_node**), where as the CSV files do NOT have underscores (**npnodeXXXX.csv**).

_*We may add support for storing native data using **JSON**._

----
## Overview

Our **Native [Scene Graph](Scene-Graph)** can be stored and loaded as a set of files located in the '**usr**' sub-folders (relative to the app). The primary table is the '**np_node**' table, which defines node attributes and tree hierarchy. Auxiliary (file) content such as **texture maps** and **3D models** are referenced by the **np_node** table using ID's (**texture_id, geometry_id**).  Metadata tables (**np_textures, np_models**) store the pathname and format info. There is also a **np_globals** table that stores the user environment and network connections (ie: **MySQL, OSC**).  Animation channel is set per node (**ch_input_id**) and is mapped to a combo of tracks (**np_track**) using a channel map table (**np_ch**).

One of the easiest way to get familiar with the table structure is to create a simple scene with one or two nodes, save it (press 'K' key) and then manually modify the '**npnodeXXXX.csv**' (where 'XXXX' designates the timestamp) using a spreadsheet program.  You can use the file open dialog ('L' key) to load your edited file.  The node table also contains the (default) cameras and grids in the first few rows.

*_Legacy_ CSV format (mostly the same) is documented here: [2012 ANTz User Manual](http://openantz.com/docs/antz_user_manual_2012_01_23.pdf)

----
## Tables

Our [Scene Graph](Scene-Graph) data and user environment is stored using either MySQL DB tables or CSV files.

- [**np_globals**](Native-Tables#np_globals) - User environment (fullscreen, menu mode, etc.) & network configs (MySQL, OSC).
- [**np_node**](Native-Tables#np_node) - Node parameters (hierarchy, color, topology, etc.), cameras and grids.
- [**np_tag**](Native-Tables#np_tag) - Node text tags (referenced in the node table using '**tag_id**').
- [**np_ch**](Native-Tables#np_ch) - Node animation by mapping raw track data to node attributes ('**ch_in**').
- [**np_track**](Native-Tables#np_track) - Raw track data.

Planned Tables (not yet implemented):
- **np_log** - To record console output.
- [**np_models**](Native-Tables#np_models) - File paths for loading 3D models ('**geometry_id**') with textures & metadata.
- [**np_textures**](Native-Tables#np_textures) - File paths of texture map images ('**texture_id**').
- **np_palette** - To allow for loading custom color palettes.
- **np_topo** - To describe built-in and custom topologies.
- **np_tables** - To list all tables belonging to a dataset (and where they are).
- **np_format** - To convert between glyphs and external records (perhaps a set of tables).

----
### np_globals

| Field | Type | Description |
| ----- | ---- | :---------- |
| **np_globals_id** | int | The **primary key** (row id) for this table. |
| **map_path** | char | Root data type (ie: np_gl, np_mouse, np_mouse). |
| **item_id** | int | Data instance (which window, mouse, DB, etc.) |
| **element** | char | The data item's (sub-member) element. |
| **type** | char | The **value** data type (using OSC syntax). |
| **permisions** | int | Reserved. |
| **name** | char | UI name. |
| **desc** | char | UI description. |
| **value** | char | The elements value formatted as a CSV string (set). |

Example globals table (default as of 2020-07-18):

```np_globals_id,map_path,item_id,element,type,permisions,name,desc,value
1,"np_gl",1,"alpha_mode","i",0,"","","1"
2,"np_gl",1,"background_rgba","ffff",0,"","","0.000000,0.000000,0.000000,0.000000"
3,"np_gl",1,"fullscreen","i",0,"","","0"
4,"np_gl",1,"window_size_xy","ii",0,"","","964,565"
5,"np_gl",1,"position_xy","ii",0,"","","312,324"
6,"np_gl",1,"hud_level","i",0,"","","4"
7,"np_gl",1,"subsample","i",0,"","","1"
8,"np_mouse",1,"tool","i",0,"","","6"
9,"np_mouse",1,"cam_mode","i",0,"","","0"
10,"np_mouse",1,"pick_mode","i",0,"","","3"
11,"np_db",1,"host_ip","s",0,"","","127.0.0.1"
12,"np_db",1,"user","s",0,"","","root"
13,"np_db",1,"password","s",0,"","","admin"
14,"np_db",1,"db_type","s",0,"","","mysql"
15,"np_osc",1,"tx_ip","s",0,"","","127.0.0.1"
16,"np_osc",1,"rx_ip","s",0,"","","127.0.0.1"
17,"np_osc",1,"tx_port","i",0,"","","8000"
18,"np_osc",1,"rx_port","i",0,"","","9000"
19,"np_browser",1,"url","s",0,"","","http://openantz.com/docs/id.html?id="
20,"np_git",1,"repo","s",0,"","","openantz/antz"
21,"np_key",1,"layout","i",0,"","","0"
22,"np_globals",1,"item_count","i",1,"","","22"
```

----
### np_node

| field_name | type | description |
| ----- | ---- | :---------- |
| **np_node_id** | int | The **primary key** (row id) for this table. Used by 'parent_id' and 'child_id' for graph relationships. |
| **type** | int | Node type - camera, grid, pin, etc... (see key table). |
| **data** | int | Auxillary node specific data, defined by the node type. |
| **selected** | int | Selection set status, 1 if part of active set, 0 if not. |
| **parent_id** | int | This nodes parent np_node_id, 0 for root nodes. |
| **branch_level** | int | All grids start at level = 0 and attached root nodes have level = 1 and child nodes increase 1 level with each branch. |
| **child_id** | int | same as nodeID. |
| **child_index** | int | currently selected child node also used for link node end B. |
| **np_palette_id** | int | Color palette **foreign key** to (**np_palette** table](Native-Table#np_palette). |
| **ch_input_id** | int | Channel input (tracks) **foreign key** to (**np_ch** table](Native-Table#np_ch). |
| **ch_output_id** | int | Channel output (tracks) **foreign key** to (**np_ch** table](Native-Table#np_ch). |
| **ch_last_updated** | int | Last track row read by channel input. |
| **average** | int | Type of averaging to apply to track data. |
| **samples** | int | Sample size used for averaging. |
| **aux_a_x** | float | Node auxillary (custom) data, used for grid spacing. |
| **aux_a_y** | float | Node auxillary (custom) data, used for grid spacing. |
| **aux_a_z** | float | Node auxillary (custom) data, used for grid spacing. |
| **aux_b_x** | float | Node auxillary (custom) data. |
| **aux_b_y** | float | Node auxillary (custom) data. |
| **aux_b_z** | float | Node auxillary (custom) data. |
| **color_shift** | float | Shifts the nodes color hue. |
| **rotate_vec_x** | float | Reserved. |
| **rotate_vec_y** | float | Reserved. |
| **rotate_vec_z** | float | Reserved. |
| **rotate_vec_s** | float | Reserved. |
| **scale_x** | float | Node scale x-axis, (negative value will invert geometry). |
| **scale_y** | float | Node scale y-axis. |
| **scale_z** | float | Node scale z-axis. |
| **translate_x** | float | Local longitude position relative to parent topo (KML coordinates). |
| **translate_y** | float | Local latitude position relative to parent topo (KML coordinates). |
| **translate_z** | float | Local height position relative to parent topo (normalized with lat/long). |
| **tag_offset_x** | float | Offsets tag position relative to it's node. |
| **tag_offset_y** | float | ... |
| **tag_offset_z** | float | ... |
| **rotate_rate_x** | float | Rotate rate (spins objects). |
| **rotate_rate_y** | float | ... |
| **rotate_rate_z** | float | ... |
| **rotate_x** | float | Local orientation using KML coordinates. |
| **rotate_y** | float | ... |
| **rotate_z** | float | ... |
| **scale_rate_x** | float | Scaling rate (careful). |
| **scale_rate_y** | float | ... |
| **scale_rate_z** | float | ... |
| **translate_rate_x** | float | Translate (position) velocity. |
| **translate_rate_y** | float | ... |
| **translate_rate_z** | float | ... |
| **translate_vec_x** | float | Reserved. |
| **translate_vec_y** | float | Reserved. |
| **translate_vec_z** | float | Reserved. |
| **shader** | int | Shading type: phong =  0, flat = 1... |
| **geometry** | int | Geometry type. |
| **line_width** | float | Wireframe thickness. |
| **point_size** | float | Point size. |
| **ratio** | float | Ration of torus (inner/outer radius) and rod (thickness). |
| **color_index** | int | Color index **foreign key** to (**np_palette** table](Native-Table#np_palette). |
| **color_r** | ubyte | Red (RGBA) color componet. |
| **color_g** | ubyte| Green (RGBA) color componet. |
| **color_b** | ubyte | Blue (RGBA) color componet. |
| **color_a** | ubyte | Alpha transparency (RGBA) component. |
| **color_fade** | int | Reserved. |
| **np_texture_id** | int | Texture map **foreign key** to (**np_texture** table](Native-Table#np_texture). |
| **hide** | int | Hides the node. |
| **freeze** | int | Freezes node animation and locks editing. |
| **topo** | int | Topology applied to nodes children. |
| **facet** | int | Topology sub-space (ie: facet of a cube). |
| **auto_zoom_x** | float | Reserved. |
| **auto_zoom_y** | float | Reserved. |
| **auto_zoom_z** | float | Reserved. |
| **trigger_hi_x** | float | Reserved. |
| **trigger_hi_y** | float | Reserved. |
| **trigger_hi_z** | float | Reserved. |
| **trigger_lo_x** | float | Reserved. |
| **trigger_lo_y** | float | Reserved. |
| **trigger_lo_z** | float | Reserved. |
| **set_hi_x** | float | Upper limit for translate_x.  |
| **set_hi_y** | float | Upper limit for translate_y.  |
| **set_hi_z** | float | Upper limit for translate_z.  |
| **set_lo_x** | float | Lower limit for translate_x. |
| **set_lo_y** | float | Lower limit for translate_y. |
| **set_lo_z** | float | Lower limit for translate_z. |
| **proximity_x** | float | Reserved. |
| **proximity_y** | float | Reserved. |
| **proximity_z** | float | Reserved. |
| **proximity_mode_x** | int | Reserved. |
| **proximity_mode_y** | int | Reserved. |
| **proximity_mode_z** | int | Reserved. |
| **segments_x** | int | Geometries (grid or wireframe) segment count. |
| **segments_y** | int | ... |
| **segments_z** | int | Vertical segments and grid layers. |
| **tag_mode** | int | Text tag color and size display mode: 1, 2, 3, etc... and 0 is off. |
| **np_format_id** | int | External record format conversion **foreign key** to (**np_format** map](Native-Table#np_format). |
| **np_table_id** | int | External table map **foreign key** to (**np_table** map](Native-Table#np_table). |
| **record_id** | int64 | External record (row) identifier used with (**np_table** map](Native-Table#np_table). |
| **size** | int | Size in bytes of the node C-struct, does not include auxillary data (currently 420). |

Related Issues:
- [#197 - Add 'tag_id' to node table, so that unique tags can share a record](../issues/197)

----
### np_tag

| Field | Type | Description |
| ----- | ---- | :---------- |
| **np_tag_id** | int | The **primary key** (row id) for this table. |
| **record_id** | int | An **alternate key** refering to the external record. |
| **table_id** | int | An **alternate key** refering to the external records table (set). |
| **title** | cahr | Tag title, can be [plain text or an HTML hyperlink](Text-Tags). |
| **description** | char | *Reserved for future use (record abstract). |

For usage and (title) formatting see [Text Tags](Text-Tags).

Related Issues:
- [#287 - Set groups of tags](../issues/287)
- [#197 - Add 'tag_id' to node table, so that unique tags can share a record](../issues/197)

----
### np_models

| Field | Type | Description |
| ----- | ---- | :---------- |
| **np_models_id** | int | The **primary key** (row id) for this table. |
| **parent_id** | int | Is a **foreign key** to this tables **primary key** (**np_models_id** ) that designates object hierarchy, the root object is 0. |
| **geometry_id** | int | An **alternate key** referenced by the '**geometry**' field  in the [np_node](Native-Tables#np_node) table.  || Starts at **1001** (lower id's are reserved for primitives). |
| **topo_id** | int | A **foreign key** to the [np_topo](Native-Tables#np_topo) table. |
| **texture_id** | int | A **foreign key** to the [**np_texture**](Texture-Mapping) table. |
| **tex_coords_id** | int | A **foreign key** to the [np_tex_coords](Native-Tables#np_tex_coords) table, 0 to use vertex normals in the models file. |
| **center_x/y/z** | float | Center XYZ is auto-calculated using a bounding box. |
| **rotate_x/y/z** | float | Orienation is manually set using [KML Model Orientation](https://developers.google.com/kml/documentation/models). |
| **scale_x/y/z** | float | Uniform scale is auto-normalized to fit into a 2 unit cube. |
| **flags** | char | Import filter flags, ie: "GTXXXXXXXXXX" will load (only) **G**eometry and **T**extures (details below). |
| **object** | char |  name in the models scene file. |
| **file** | char | File name. |
| **path** | char | File folder location. |

----
### np_texture

| Field | Type | Description |
| ----- | ---- | :---------- |
| **np_texture_id** | int | The **primary key** (row id) for this table. |

----
### np_ch

| Field | Type | Description |
| ----- | ---- | :---------- |
| **np_ch_id** | int | The **primary key** (row id) for this table. |

----
### np_track

| Field | Type | Description |
| ----- | ---- | :---------- |
| **np_track_id** | int | The **primary key** (row id) for this table. |

----
----
## Table Constants

- np_node table
  - type
  - topo
  - geometry
- np_globals
- np_ch

----
## Our CSV Conventions

- **CRLF** line endings (DOS style, which works with Linux, OSX & MSW).
- First **row** is the field names (for readability and used by DB's).
- First **cell** (upper-left) is the '**id**' column (and table name), ie: **np_node_id**.
- Records start on the 2nd row.
- Numbers do NOT need to be quoted (ie: 42,0.1,777,3.14).
- Most numbers are natively stored with **32bit** precision (signed) **int** or **float**.
- Some exceptions to **32bit** are color (**8bit uchar**) and **record_id** (**64bit double**).
- Each record must terminate with a line ending (**CRLF**).
- Comma (,) is used as the field deliminator.
- Double quotes designate (**ASCII**) text strings (ie: 42,"My Text",...).
- A quote within a text string must use **two double quotes**.
  - example: "My ""quoted text""" -> My "quoted text"
- Fields containing a line-break, double-quote and/or commas must be quoted. 

*Reading is tolerant to different line endings CRLF(MSW), CR(OSX) and LF(Linux). Writes using CRLF.

For a general discussion on CSV formats see "Towards standardization" on wikipedia CSV page:

http://en.wikipedia.org/wiki/Comma-separated_values

----
## Changelog

2020-06-25

np_node table:
- New (Glyph) Grid **topo** = 8 (kNPtopoGrid):
  - This allows a grid anywhere in a hyperglyph tree.
  - New grids are now node **type** = 5 (kNPnodeGlyph) with **topo** = 8 (kNPtopoGrid).
    - Currently, one exception is the main **root grid** which is still **type** = 6 (*may change to 5 soon).
  - Grid spacing is stored using **aux_a_x/y/z**.

*Near Future plan is to have all grids (including sub-grids) have branch_level = 0 and the attached glyphs will have a (root) branch_level = 1.  This will allow compositing multiple datasets in a hierarchy (of grids) that retain their original branch_level.

2017-06-01

np_node table:
- *Changed field name 'id' to 'np_node_id' for better table identification.
- *Replaced 'format_id' with 'np_tag_id' to allow multiple unique tags per record.
- Implemented 'shader' column for two-sided rendering option:
  - shader = 0 for single-sided rendering (default for nodes).
  - shader = 1 for two-sided rendering (default for sub-grids).

*Not yet implemented (as of 2020-06-25).

----
----
----
----
----------------
### Texture Mapping

We use the [FreeImage](http://freeimage.sourceforge.net) library to load textures, which [supports a large variety of image formats](http://freeimage.sourceforge.net/features.html). The file loading routine first scans the folder 'usr/images' for files named antzXXXX.jpg and then loads files (in the same folder) with any other name. It will also load textures when loading a 3D model (as specified in the model file) and any files specified in a '**np_texture**' table.

-----------
<b>!!! Below is copied from the legacy user guide !!!</b>

---------------------------------
Section 7:  File Types

This section is designed to be an overview of the file types supported by the application. Please see the appendix on information on how CSV files are formatted. The 'Commands' section explains how to Load and Save the CSV files. Texture Maps are loaded at application launch.

The primary file type is the State File, it is used to store and retrieve the entire state of the current scene. 

The secondary data file type is the Channels file which allows for data that changes over time, such as audio, EEG, position, etc.... It is used to animate object parameters.

Additionally, various image formats are supported for texture mapping.

File Name Conventions:

State			antz000x.CSV
Channels		TNG00001.CSV
*Event Log		log0000x.CSV
Texture Maps	map0000x.JPG
*3DS			geo0000x.3DS


*An Event Log file is planned.

*Support for 3DS files to load custom 3D models is planned.

-------
7.1    State - .CSV

**image of dataset loaded in from a CSV file.

The antz000x.CSV is a snapshot of the entire scene.  It contains all information needed to represent the spatial characteristics of the scene at the specific moment the file is generated.  However, some global parameters are not stored in the file, such as window position, Alpha Mode (transparency type), and grid spacing....

The State File also stores velocity rates that result in animation. However, the data that changes over time (per cycle) is stored in the Channels file.

It is possible to merge scenes from multiple files.  This can be done by the user at runtime or at launch by passing in multiple file names.

See the 'Commands – State File' section on how to Load and Save files. Also 'Commands – Command Line' on how to load files upon application launch.

See the Appendix for file formatting and parameter descriptions.

-------
7.2    Channels - .CSV

The 'antzch000x.CSV' contains time based channel information.  The channels can be used to modulate (animate) objects position, scale and color.  Each object has up to 3 channels assigned to it.  To change the assigned channel use the '<' and '>' keys, applies the currently active axes, ('X' key.)

Channels effect different parameters based on the object type.  For root pins the X and Y channels effect the X and Y position and Z effects the color.  For children, X is rotation around the parent, Y is scale, and Z is color.

See the 'Command' section on how to Load the Channels file or the appendix on how to format the file.

*Future support to include mapping channels to more parameters.

-------
7.3    *Event Log

*Event log records all user commands and other specified triggers.

-------
7.4    Texture Map - .JPG, .TGA...

Up to 256 textures can be loaded for use in the scene.  The textures are located in a sub-folder of the main application named "maps\".  The texture maps need to be sequentially numbered to be properly organized, starting with 'map00001.jpg' on up to 'map00256.jpg'.

By default the grid uses 'map00001.jpg', this can be changed. See the 'Commands - Keyboard - Texture Maps' section for information on how to assign the textures to objects.

Be aware that non-sequential texture names can be used, but there numbers will not correspond to the textureID stored in the CSV State file.  (Also they must be named with the ".JPG" extension, but do NOT need to be a JPEG format...  A variety of image types can be read in, but they must have the names specified.  Yes it's strange to rename a PNG image to 'map00008.jpg', but it will work.)

The textures are automatically loaded at launch and may cause a significant delay if they are numerous and large.  Note that the application will appear to not be responding until all textures are loaded (can be minutes.)

The GPU memory determines the total size of the textures loaded.  Maximum texture size depends on GPU hardware, however the user does not need to be concerned as the loading routine will down-convert large textures (if required by the hardware.)  A typical GPU today will support maximum size of either 1024x1024 or 2048x2048, some support 4096x4096.  Power of 2 sizes are also no longer required in most hardware, the texture loader will handle any necessary scaling.  

All textures are converted to 8-bits per channel.  Both RGB and RGBA with alpha channel is supported.

Readable Image Formats:

	BMP - non-1bpp, non-RLE (from stb_image documentation)
	PNG - non-interlaced (from stb_image documentation)
	JPG - JPEG baseline (from stb_image documentation)
	TGA - greyscale or RGB or RGBA or indexed, uncompressed or RLE
	DDS - DXT1/2/3/4/5, uncompressed, cubemaps (can't read 3D DDS)
	PSD - (from stb_image documentation)
	HDR - converted to LDR, unless loaded with *HDR* functions (RGBE or
		RGBdivA or RGBdivA2)


*Future Feature - Allow for selecting a specific texture map with any name and file path. The path will be stored in the CSV Table Map file and/or DB.

*Future Feature – Use an image sequence for video playback.

-------
7.5    *3DS Models

*Future support for 3DS models will allow for adding custom geometry to the scene for use as root pin, child node objects, or grid geometry.

[Home] - [User_Manual] - [File_Types] - hosted at [openANTz.com](http://openantz.com/)

Also see:
[Table_B.2] for node Field Descriptions.

---------------------------------
Appendix B	Node State File - .CSV

---
B.1  Node State File Overview

The scene 'State' file is written in CSV format (Comma Separated Values). The first line contains the field names for the columns. Individual node records start on the second line and continue with one node per line until the last node is reached. The file is terminated with an extra line return at the end, (the last line is blank.) All values are either 32bit signed integers or 32bit signed floats.

----
## Tree Hierarchy

CSV files are written such that the nodes are grouped by root tree, child nodes are sorted using a recursive algorithm.  It is not usually necessary to understand (or retain) the node ordering in the CSV file.  However, for those who want to know....  The file write process iterates through all root nodes sequentially. First writes the root-node, then recursively calls itself for all child nodes. The parent node is always written before its child nodes. After the last child branch is traversed, the process starts over on the next root-node.

The CSV Read process is agnostic to node ordering within the file, the only parameter that defines the hierarchy is the 'parent_id'. Orphan nodes that are out of order in the file are sorted and attached to there parents after reading the entire file.

----
id (node ID)

The 'id' field is used to build the topo tree hierarchy and link to additional node type specific data. The node ID is only unique within the file. Whenever a file is opened (or imported,) a new set of IDs are generated. This allows for merging multiple files that contain overlapping node IDs without any contention. 

An exception is the primary Root-Camera and Root-Grid which are always overwritten. This is also true for the first 4 child cams at branch level 1. All others nodes are created as 'New' and are assigned session unique IDs.

Note that if you save a file, then read it back in, delete and/or add some nodes, then re-save, you will get a different set of IDs. Use the 'record_id' to keep track of nodes over time (throughout multiple sessions.)

---
parent_id

The parent ID determines the tree hierarchy.  Root-Nodes are set to zero, all child nodes must specify the 'parent_id', which is the only parameter used to build the hierarchy. 

---
branch_level

Root-Nodes have 'branch_level' = 0. The first child, such as a primary torus is set to 1, each additional sub-child adds one. So a child of a primary torus is 'branch_level' = 2, and so on.... The 'branch_level' is automatically set during the node creation process and the CSV value ignored. It is included in the CSV file for convenience of 3rd party analysis.

---
record_id

Because the node 'id' is subject to automatic re-assignment by the app, the 'record_id' is provided for the user to keep track of the record that the node represents. It is retained by the node and is not modified by the application. This may be used to reference the original DB record that the node was based on.

---
child_count - the number of child nodes directly attached to the node at the current 'branch_level'. Does not count the sub-children of the attached child nodes. The 'child_count' is automatically set during node creation and is provided for convenience of 3rd party analysis.

---
child_index - Specifies which child node that is actively selected, used mostly for keyboard navigation of the tree topology. Basically this allows the application to remember which child branch was last active.

----
## Coordinates

Position is based on translation, rotation and scale (of the parent.) Root nodes are relative to the global origin. Child node coordinates are relative to (or inherent) there parents position and topo type.

'topo' types include default, cube, sphere, torus, surface, pin and grid. Each defines a coordinate system with a unique set of operations that transform the position, orientation and scale of any attached child nodes.

Some topo types, (such as a 'cube') have multiple local coordinate systems. The child node 'facet' value tracks which system, (or cube side to use.)
See 'Cube - Key Table' appendix and 'Coordinates & Topologies' section.

Radial offset is 'translate_z' for a torus.

Translational velocity is set by 'translate_rate_x/y/z' and is the delta distance applied per cycle, (typically 60 cycles per second.) Nodes may be restricted (or wrapped) by both local node limits imposed and/or the parent topo type limits.

Typically you do not assign a 'translate_rate' to a root-node as it will continue to move until it disappears by leaving the scene boundaries, (at the clipping planes.) However, child nodes will typically limit or wrap there coordinates when boundaries are hit, (depends on parent topo type.)

The following table describes the coordinate system for a KML based Sphere in comparison to a Torus. The range for the two are the same, except for translate_y where the Torus has a range of -180 to 180 latitude vs KML -90 to +90 deg. Cube and Grid topo coordinates are the same as a Torus. Latitude values greater then +/- 90 degrees are wrapped onto the Sphere, (causes upside down object.) For detail see 'Topologies & Coordinates' section.

<table width="720" border="1" cellspacing="0" cellpadding="0">
  <tr>
    <td><div align="center"><span class="style1">order</span></div></td>
    <td><div align="center"><span class="style1">field_name</span></div></td>
    <td><div align="center"><span class="style1">kml_name</span></div></td>
    <td><div align="center"><span class="style1">kml_lo</span></div></td>
    <td><div align="center"><span class="style1">kml_hi</span></div></td>
    <td><div align="center"><span class="style1">torus_lo</span></div></td>
    <td><div align="center"><span class="style1">torus_hi</span></div></td>
  </tr>
  <tr>
    <td><div align="center"><span class="style1">1</span></div></td>
    <td><div align="center"><span class="style1">translate_x</span></div></td>
    <td><div align="center"><span class="style1">longitude</span></div></td>
    <td><div align="center"><span class="style1">-180</span></div></td>
    <td><div align="center"><span class="style1">180</span></div></td>
    <td><div align="center"><span class="style1">-180</span></div></td>
    <td><div align="center"><span class="style1">180</span></div></td>
  </tr>
  <tr>
    <td><div align="center"><span class="style1">2</span></div></td>
    <td><div align="center"><span class="style1">translate_y</span></div></td>
    <td><div align="center"><span class="style1">latitude</span></div></td>
    <td><div align="center"><span class="style1">-90</span></div></td>
    <td><div align="center"><span class="style1">90</span></div></td>
    <td><div align="center"><span class="style1">-180</span></div></td>
    <td><div align="center"><span class="style1">180</span></div></td>
  </tr>
  <tr>
    <td><div align="center"><span class="style1">3</span></div></td>
    <td><div align="center"><span class="style1">translate_z</span></div></td>
    <td><div align="center"><span class="style1">altitude</span></div></td>
    <td><div align="center"><span class="style1">0</span></div></td>
    <td><div align="center"><span class="style1">none</span></div></td>
    <td><div align="center"><span class="style1">none</span></div></td>
    <td><div align="center"><span class="style1">none</span></div></td>
  </tr>
  <tr>
    <td><div align="center"><span class="style1">4</span></div></td>
    <td><div align="center"><span class="style1">rotate_y</span></div></td>
    <td><div align="center"><span class="style1">heading</span></div></td>
    <td><div align="center"><span class="style1">0</span></div></td>
    <td><div align="center"><span class="style1">360</span></div></td>
    <td><div align="center"><span class="style1">0</span></div></td>
    <td><div align="center"><span class="style1">360</span></div></td>
  </tr>
  <tr>
    <td><div align="center"><span class="style1">5</span></div></td>
    <td><div align="center"><span class="style1">rotate_x</span></div></td>
    <td><div align="center"><span class="style1">tilt</span></div></td>
    <td><div align="center"><span class="style1">0</span></div></td>
    <td><div align="center"><span class="style1">180</span></div></td>
    <td><div align="center"><span class="style1">0</span></div></td>
    <td><div align="center"><span class="style1">180</span></div></td>
  </tr>
  <tr>
    <td><div align="center"><span class="style1">6</span></div></td>
    <td><div align="center"><span class="style1">rotate_z</span></div></td>
    <td><div align="center"><span class="style1">roll</span></div></td>
    <td><div align="center"><span class="style1">-180</span></div></td>
    <td><div align="center"><span class="style1">180</span></div></td>
    <td><div align="center"><span class="style1">-180</span></div></td>
    <td><div align="center"><span class="style1">180</span></div></td>
  </tr>
</table>

---
Rotation

The 'rotate_x/y/z' sets the node orientation with units in degrees. Order of operation is:

1st rotate about z-axis by the Heading, rotate_y
2nd rotate about x-axis by the Tilt, rotate_x
3rd rotate about z-axis(again) Roll, rotate_z

Camera 'Tilt' differs from all other objects in that the 'rotate_x' axis is inverted. A value of 0 results in a view looking straight down the -z axis, basically looking straight down on a map.  At x = 90 deg the cam will rotate CCW about the x-axis and look at the horizon towards North (with Heading rotate_y = 0.) Effectively this is a 'Right-Handed' coordinate system for rotation, (with an inverted up vector.) Translation is still a 'Left-Handed' coordinate system. Compatible with the google KML '<Camera>' standard.

Objects (other then the camera) use a 'Left-Handed' coordinate system for rotation (and translation.) An object with zero Tilt will be upright. At rotate_x = 45 deg the object will lean towards North, (with Heading = 0).

rotate_y Heading range is 0 to 360 deg, North = 0, E=90, S=180, W=270.
rotate_z Roll range is -180 to +180 deg.

'x' axis of a child node can be used to set the spacing of toroids around there parent. 'y' axis will spin the torus, not very noticeable unless it has a texture map or is assigned a different primitive.

Rotational velocity is set by 'rotate_rate_x/y/z' and is applied (added) to the 'rotate' orientation every cycle.

Orientation and position of nodes, (other then the camera,) are compatible with the google KML '<Model>' specification. The altitude units are not the same. Instead of feet (or meters) altitude is specified relative to the circumference, altitude units are 1 to 1 with translate_x at the equator.

Cameras use the '<Camera>' KML coordinate system which differs in that the 'Tilt' x-axis is inverted, (and camera up vector.) See 'Camera Position” in this appendix for further detail.

---
Camera Position

Position is set using 'translate_x/y/z' and 'rotate_x/y/z' for orientation.

Tilt is 'rotate_x', straight down is 0.0 deg, horizon is 90 deg, up is 180.
Heading is 'rotate_y', North is 0.0 deg, E 90, S 180, W 270.
Roll is 'rotate_z', CW is 0 to 180 deg and CCW is 0 to -180.0 deg.  

Note that the x-axis 'tilt' is essentially a flipped axis, and is therefore a right-handed coordinate system. This is an exception, the rest of the coordinates are all left-handed systems.

Note that the 'rotateVec_x/y/z/s' parameter should be ignored, it is a unit vector calculated from 'rotate' and is automatically updated.

There are multiple cameras available to the user. There is a single root camera that all other cameras are attached to as child nodes. New child camera's may be created or existing child cams may be deleted. The Root-Camera is locked and cannot be deleted. By default there are four child cams attached to the Root-Camera.

The coordinate system is designed to be compatible with the Google KML standard for a '<Camera>', not to be confused with '<LookAt>'. For detail see 'Topology & Coordinates' section in this document.

Also see the '<Camera>' specification in the Google KML docs:

http://code.google.com/apis/kml/documentation/kmlreference.html

*At this time, all cameras coordinates are relative to the World Origin, which is flat cartesian space, (non-spherical coordinates.) Future updates will allow for attaching a camera to any node. Attaching a camera to a parent with a Sphere topo type would result in polar coordinates.

---
Scaling

Object size is set by 'scale_x/y/z'. A scale value of 0.5 is equivalent to a 50% reduction, default is 1.0 which results in no change in size. Valid scale values can be very small or large. A negative value results in an inversion of the geometry, including all child nodes of the current node. For uniform scaling the x, y and z values must be identical. Individual axes may have different scale values. This results in non-uniform scaling which causes an object to appear stretched or squished.

In general 'scale_rate_x/y/z' is used internally by the application but is not practical if set to a value other then zero.  Otherwise continuos scaling will occur and an object will typically become far too large.

---
Ratio (torus inner radius)

The 'ratio' sets the inner radius of a torus relative to its size. Range is between 0.01 and 1.0, where 1.0 is a donut with no hole and 0.01 is a very thin donut. The default ratio is 0.1 which is equivalent to 10% of the outer radius. Nodes attached to a parent of Torus topo type are positioned relative to the surface, so scale and ratio (inner radius) effect the position.

*Ratio may effect other characteristics depending on geometry and topo type.

---
B.1.3 Texture Maps & Color

'texture_id' specifies which texture map to apply. When texture_id = 0 the texture map is disabled, zero is the default for most objects. The root-grid has a default textureID = 1 that is loaded from 'map00001.jpg'. For detail see 'File - Texture Maps' section.

'color_r/g/b/a' sets the RGBA of a node and is usually based on the 'color_index' that maps to a palette of colors, default palette has 20 colors, larger index numbers are mapped into the palette range. T

'color_a' sets the alpha transparency and is not set by the 'color_index'. Texture maps can be RGBA with per pixel alpha values.

Note that you may set the color to any custom RGBA you choose, but if the user changes the color, the custom color will be lost. In general, match the RGB values to the 'color_index - key table' in the appendix.

[Home] - [User_Manual] - [File_Types] - hosted at [openANTz.com](http://openantz.com/)

ANTzChMeta000x.csv will be updated soon....

-----

Under consideration is using a simplified form of the [DPX](http://en.wikipedia.org/wiki/Digital_Picture_Exchange) format. With a notes field where you can stuff whatever extra info you want/need.

Fields:

duration
start_time
end_time
resolution
color_space
frame_size
audio_tracks
text_tracks
cam_position_tracks
....

-----
*Log File

*The 'ANTzLog000x.csv' file is designed to capture all user actions, status events and errors generated by the app. Essentially the same information that is currently displayed in the system console. Includes a time_stamp with each entry.

-----
ANTzTag000x.csv

Fields:
id - numbered sequentially in the file.
channel_id - the channel number used referenced (and stored) by the node.
track_id - corresponds to the track column in ANTzCh000x.csv file.
table_id - maps which track table/file the track_id refers to.
record_id - stores original 'id' field for when multiple Tag files merged.