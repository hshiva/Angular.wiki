## Table script

Create Table student
(
id int ,name char(50),updatedBy char(100),lastUpdate datetime ,startDate DateTime
) WITH (MEMROY_OPTIMIZED =ON , DURABILITY= SCHEMA_AND_DATA)
Go
##histo Table 

Create Table Student_Histo
(
id identity (1,1) not null ,
name, ......
)
WITH (MEMROY_OPTIMIZED =ON , DURABILITY= SCHEMA_AND_DATA)

## TRIGGER

Create TRIGGER [TRGA_student]
ON [student]
WITH NATIVE_COMPILATION,SCHEMABINDING
AFTER INSERT,UPDATE,DELETE
AS BEGING ATOMIC WITH
(
TRANSACTION ISOLATION LEVEL =SNAPSHOT,LANGUAGE= N'us_English'
)
declare @idInserted int
declare @startDateTime datetime
declare @lastDateTime datetime

declare @existInserted BIT=0
declare @existDelted BIT=0

--Inserted
If(@existInserted=1) and (@existDeleted=0)
BEGIN 
select @idInsert = id ,@startDateTime =startDate,
@lastDateTime= GetDate() from inserted
INSERT  Student_Histo(
id,name,
)select id ,name,.... from inserted
--action "i"
END

--Updated

If(@existInserted=1) and (@existDeleted=1)
BEGIN 
select @idInsert = id ,@startDateTime =startDate,
@lastDateTime= GetDate() from inserted
INSERT  Student_Histo(
id,name,
)select id ,name,.... from inserted
--action "i"
END

--Deleted 
If(@existInserted=0) and (@existDeleted=1)
BEGIN 
select @idInsert = id ,@startDateTime =startDate,
@lastDateTime= GetDate() from deleted
INSERT  Student_Histo(
id,name,
)select id ,name,.... from deleted
--action "i"
END
