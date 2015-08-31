You can use **alignment.sql** script or as an alternative a stored procedure **cstore_GetAlignment** for getting information about the content of the Columnstore Object Pool.

***

## Parameters:

**@showColumnDetails** _bit_ = 1					
Drills down into each of the columns inside the memory.

**@showObjectTypeDetails** _bit_ = 1				
Shows details about the type of the object that is located in memory.

**@minMemoryInMb** _Decimal(8,2)_ = 0.0			
Filters the minimum amount of memory that the Columnstore object should occupy. The default value is 0.0 MB.

**@tableName** _nvarchar(256)_ = NULL		        
Allows to show data filtered down to 1 particular table

**@columnName** _nvarchar(256)_ = NULL		
Allows to show data filtered down to 1 particular column name.

**@objectType** _nvarchar(50)_ = NULL			
Allows to filter a specific type of the memory object. Possible values are 'Segment','Global Dictionary','Local Dictionary','Primary Dictionary Bulk','Deleted Bitmap'.

***

## Examples: 