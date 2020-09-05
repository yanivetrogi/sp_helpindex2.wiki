Welcome to the sp_helpindex2 wiki!

sp_helpindex2 is an improvement over the Microsoft tradisional sp_helpindex.

The main benefits of sp_helpindex2 is presenting more data for a wider view of table and it's indexes.
The first table presents the indexes information ordered by the index keys and lots more data such as the include columns list and indexes size
The second table presents the missing indexes information along with the stats such as the number of Seeks, Scans etc.
The third table presents the tables columns using sp_columns.
There is an optional input parameter @IndexExtendedInfo that when set true returns more data from sys.dm_db_index_physical_stats such as the avg_fragmentation_in_percent etc.


-- Sample execution

EXEC dbo.sp_helpindex2 
  @Table = NULL              -- sysname                      
 ,@Schema = NULL             -- sysname                      
 ,@IndexExtendedInfo = NULL  -- bit                      
 ,@MissingIndexesInfo = NULL -- bit                      
 ,@ColumnsInfo = NULL        -- bit
	



![sp_helpindex2](https://user-images.githubusercontent.com/25765615/92313481-cf679a00-efd4-11ea-8b54-5a5e9ae89932.png)
