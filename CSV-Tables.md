UNDER CONSTRUCTION!!!

Please see the user manual:
http://openantz.com/docs/antz_user_manual_2012_01_23.pdf

And (legacy) sourceforge wiki:
- https://sourceforge.net/p/openantz/wiki/File_Types/
- https://sourceforge.net/p/openantz/wiki/ANTz000x.csv/

*Note that the structure of tables has stayed mostly the same,
but you will find minor differences from that of the docs.

------
2017-06-01

np_node ver 0.3.33
- Changed 'id' field to 'np_node_id' for easier table identification.
- Changed 'format_id' to 'tag_id' to allow multiple unique tags per record.
- Implemented 'shader' column for two-sided rendering option with backwards compatibility.
- shader = 0 for single-sided rendering (default)
- shader = 1 for two-sided rendering (default for sub-grids only)