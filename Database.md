These instructions need to be followed in order to setup the database correctly.  
Pre-requirements: You'll need to install [SMSS](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16)  
You will also need to setup the SQL Server during install. Make sure you leave the default settings, or you'll have to change your connection strings within the source code. This will need to be installed on your development PC, as well as your production server.  

1. Install .bak files on SQL Server (Zolian, ZolianAbilities, ZolianMaps, ZolianMonsters, ZolianMundanes, ZolianPlayers) 
 > Right click "Databases", and click "Restore Database". This will allow you to install the .bak files mentioned above.
2. ZolianPlayers will need to be populated; Run: https://github.com/FallenDev/Zolian/blob/master/Server.Configurations/ZolianPlayers/PlayersDatabaseBuild.sql
3. Passwords need to be encrypted at rest, and the column will need to be encrypted with a local key.
   - Open "ZolianPlayers", Open Tables, Right click "dbo.Players", Click Encrypt Columns.
   - Click Column Selection, Click next to dbo.Players, Click Password.
   - Under Encryption Type, Select "Deterministic", Click Next, leave "Master Key Configuration" as-is, Select "Proceed to finish now", Click Next.
   - Click Finished, and wait until the column is encrypted. Click Close.
4. If the above was done successfully, you will now be able to create a character, and login. Encryption is handled within the SQL Server, you will not need to deal with any encrypting and decrypting through the server itself. 
> Also, if you don't wish to encrypt passwords-at-rest, you can do that as well. Just make sure you enable it in your production environment to protect your users.
**-- Note: ZolianPlayers cannot simply be created due to the stored procedures the server is expecting within the .bak file.**

If you receive the error in your logs "The parameter \"@Pass\" does not have the same encryption information" upon login. It will still log you in, however, your encryption is not setup correctly. You'll need to delete your local keys, and try step 3 & 4 again. 
* First decrypt the column by following the steps above, but instead choose "Plaintext" under Encryption Type.
  - **This is important to prevent locking yourself out of the player table**
* Under "Security" Click "Always Encrypted Keys", then delete your Encryption Keys followed by your Master Keys. (You will create new ones)
* Replay steps 3 & 4
* Open a new Query window and run the command:  
`USE [ZolianPlayers]`   
`GO`    
`EXEC sp_refresh_parameter_encryption [PasswordSave];`    
`GO`
* This will update the stored procedure to use the new Encryption key created. For further explanation, see: https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-refresh-parameter-encryption-transact-sql?view=sql-server-ver16 