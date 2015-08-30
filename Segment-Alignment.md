You can use alignment.sql script or as an alternative a stored procedure cstore_GetAlignment for getting information on the Columnstore Indexes Column Segments Alignment.
This technique guarantees that your queries agains Columnstore Structure will perform much better, by reading only those Segments that potentially contain interesting information.
Segment Alignment is also being called as Segment Ordering, meaning that it is simply an operation of ordering Columnstore Indexes Segments on one particular column.

Parameters:

**@showPartitionStats** bit = 1			-- Shows alignment statistics based on the partition
**@showUnsupportedSegments** bit = 1		-- Shows unsupported Segments in the result set
**@tableName** nvarchar(256) = NULL		        -- Allows to show data filtered down to 1 particular table
**@columnName** nvarchar(256) = NULL		-- Allows to show data filtered down to 1 particular column name
**@columnId** int = NULL					-- Allows to filter one specific column Id