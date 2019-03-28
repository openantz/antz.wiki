The entire Scene Graph is stored as a set of tables, a snapshot in time, plus animated tracks.  
Some tables reference external resources (ie: tag URL's, as well as images & models files.)

CSV is the default data table format, typically the most fully implemented.
- Default location is '../usr/csv'
- Future plans to create file sets (ie: '../usr/my-scene/'

MySQL tables are intended to be equivalent.

JSON is similar but with more defined structure.

*We do have plans to unify the table format handler so that all formats will be in sync, but this is not currently the case (2019-03-28).