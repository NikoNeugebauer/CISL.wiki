You can use **suggested_tables.sql** script or as an alternative a stored procedure **cstore_GetSuggestedTables** for listing tables which potentially can be interesting for implementing Columnstore Indexes.

The script scans through all available tables in the current database and analyses them for being compatible with possible types of Columnstore Indexes (Clustered & Nonclustered) and returns information on them.

### Known Issues & Limitations:  
		- @showTSQLDropCommands parameter is in alpha version and not pretending to be complete any time soon. This output is provided as a basic help & guide convertion to Columnstore Indexes.  
		- CLR support is not included or tested    
		- Output [Min RowGroups] is not taking present partitions into calculations yet :)    

***

## Parameters:

**@minRowsToConsider** _bigint_ = 500000   		
Defines the minimum number of rows for a table to be considered for the suggestion inclusion. The current default value is 500.000 rows.

**@minSizeToConsiderInGB** _Decimal(16,3)_ = 0.00   		
Defines the minimum size in GB for a table to be considered for the suggestion inclusion. The current default value is 0.00, which means that no table shall be filtered by default.

**@ schemaName** _nvarchar(256)_ = NULL		
Allows to show data filtered down to the specified schema.

**@tableNamePattern** _nvarchar(256)_ = NULL		        
Allows to show data filtered down to the specified table name pattern.

**@considerColumnsOver8K** _bit_ = 1								 
Include in the results tables, which columns sum extends over 8000 bytes (and thus not supported in Columnstore Indexes in SQL Server 2014)

**@showReadyTablesOnly** _bit_ = 0								
Shows only those Rowstore tables that can already get Columnstore Index without any additional work.

**@showUnsupportedColumnsDetails** _bit_ = 0						
Shows a list of all Unsupported from the listed tables.

**@showTSQLDropCommands** _bit_ = 0								
Shows a list with Commands for dropping the objects that prevent Columnstore Index creation.

**@columnstoreIndexTypeForTSQL** _varchar(20)_ = 'Clustered'		
Allows to define the type of Columnstore Index to be created eith possible values of 'Clustered' and 'Nonclustered'

***

## Examples: 

