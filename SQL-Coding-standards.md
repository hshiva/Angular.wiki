- Any Scripts should have 
  - SET ANSI_NULLS ON
     GO

  - SET QUOTED_IDENTIFIER ON
   GO
- Check for Exists 
  - IF EXISTS ( SELECT  *
            FROM    dbo.sysobjects
            WHERE   id = OBJECT_ID(N'[dbo].SpName]') )
     BEGIN
        DROP  PROCEDURE  [dbo].[SpName]
     END
    GO



- GRANT EXECUTE ON [dbo].[SpName] To [tct_execsp]