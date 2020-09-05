Welcome to the sp_helpindex2 wiki!

sp_helpindex2 is an improvement over the Microsoft tradisional sp_helpindex.

The main benefits of sp_helpindex2 is presenting more data for a wider view of table and it's indexes



EXEC dbo.sp_helpindex2 @Table = NULL              -- sysname
                      ,@Schema = NULL             -- sysname
                      ,@IndexExtendedInfo = NULL  -- bit
                      ,@MissingIndexesInfo = NULL -- bit
                      ,@ColumnsInfo = NULL        -- bit

	

