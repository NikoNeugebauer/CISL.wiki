![CISL](http://www.nikoport.com/wp-content/uploads/2015/07/CISL-logo-300x108.png)  
Welcome to **CISL** - Columnstore Indexes Scripts Library for SQL Server.

The library is launched with the very first release on 1st of September 2015.
The first release is targeting SQL Server 2014 only, but in the following months I am expecting to launch SQL Server 2012 & SQL Server 2016 compatible version.  
If you are willing to contribute, please do not be shy.

At the moment, the CISL consists from 7 scripts, but soon (in 2015) I expect to expand this library with more complex stuff such as maintenance solution.  
Every CISL script comes in 2 variants: a simple executable script & stored procedure.  
Stored Procedures are here so that you can store them inside your database and use more commonly and include them into your own solutions.  

**CISL** consists from the following scripts:  
1. [SQL Info](https://github.com/NikoNeugebauer/CISL/wiki/SQL-Info) (sqlserver_instance_info.sql) - Provides with the list of the known SQL Server versions that have bugfixes or improvements over your current version + lists currently enabled trace flags on the instance & session.  
2. [Suggested Tables](https://github.com/NikoNeugebauer/CISL/wiki/Suggested-Tables) (suggested_tables.sql) - Lists tables which potentially can be interesting for implementing Columnstore Indexes.  
3. [Row Groups](https://github.com/NikoNeugebauer/CISL/wiki/Row-Groups) (row_groups.sql) - Shows detailed information on the Columnstore Row Groups.  
4. [Segment Alignment](https://github.com/NikoNeugebauer/CISL/wiki/Segment-Alignment) (alignment.sql) - Shows the alignment (ordering) between the different Columnstore Segments.  
5. [Fragmentation](https://github.com/NikoNeugebauer/CISL/wiki/Fragmentation) (fragmentation.sql) - Shows the different types of Columnstore Indexes Fragmentation.  
6. [Dictionaries](https://github.com/NikoNeugebauer/CISL/wiki/Dictionaries-Analysis) (dictionaries.sql) - Shows detailed information about the Columnstore Dictionaries.  
7. [Memory](https://github.com/NikoNeugebauer/CISL/wiki/Memory) (memory.sql) - Shows the content of the Columnstore Object Pool.