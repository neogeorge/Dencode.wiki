Welcome to the Dencode wiki!
USE [VBank]
GO
/****** Object:  UserDefinedFunction [dbo].[base64_decode]    Script Date: 08/27/2015 17:08:53 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO

ALTER FUNCTION [dbo].[base64_decode]
(
  @source varchar(max)
)
returns nvarchar(max)
as  
Begin
  declare @source_binary varbinary(max)
  declare @decoded nvarchar(max)
  set @source_binary = cast('' as xml).value('xs:base64Binary(sql:variable("@source"))', 'varbinary(max)')
  set @decoded = convert(nvarchar(max), @source_binary)
  return @decoded 
END

USE [VBank]
GO
/****** Object:  UserDefinedFunction [dbo].[base64_encode]    Script Date: 08/27/2015 17:10:05 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO

ALTER FUNCTION [dbo].[base64_encode]
(
  @source nvarchar(max)
)
returns varchar(max)
as  
Begin
  declare @source_binary varbinary(max)
  declare @encoded varchar(max)
  set @source_binary = convert(varbinary(max), @source)
  set @encoded = cast('' as xml).value('xs:base64Binary(sql:variable("@source_binary"))', 'varchar(max)')
  return @encoded 
END

