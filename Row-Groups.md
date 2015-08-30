You can use **row_groups.sql** script or as an alternative a stored procedure **cstore_GetRowGroups** for getting detailed information on the Columnstore Row Groups.

***

## Parameters:
		
**@indexType** _char(2)_ = NULL						
Allows to filter Columnstore Indexes by their type, with possible values (CC for 'Clustered', NC for 'Nonclustered' or NULL for both)

**@compressionType** _varchar(15)_ = NULL			
Allows to filter by the compression type with following values 'ARCHIVE', 'COLUMNSTORE' or NULL for both.

**@minTotalRows** _bigint_ = 000000					
Minimum number of rows for a table to be included into the results. The default value is 0 rows.

**@minSizeInGB** _Decimal(16,3)_ = 0.00				
Minimum size in GB for a table to be included. The default value is 0.00 GB :).

**@tableNamePattern** _nvarchar(256)_ = NULL			
Allows to show data filtered down to the specified table name pattern.

**@schemaName** _nvarchar(256)_ = NULL				
Allows to show data filtered down to the specified schema.

***

## Examples: 
