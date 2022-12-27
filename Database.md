These instructions need to be followed in order to setup the database correctly.

1. Install .bak files on SQL Server (Zolian, ZolianAbilities, ZolianMaps, ZolianMonsters, ZolianMundanes, ZolianPlayers)
2. ZolianPlayers will need to be populated; Run: https://github.com/FallenDev/Zolian/blob/master/Server.Configurations/PlayersDatabaseBuild.sql
3. Passwords need to be encrypted at rest, and the column will need to be encrypted with a local key.
   - Open ZolianPlayers, Open Tables, Right click dbo.Players, Click Encrypt Columns.
   - Click Column Selection, Click next to dbo.Players, Click Password.
   - Under Encryption Type, Select "Deterministic", Click Next, Bypass "Master Key Configuration", Select "Proceed to finish now", Click Next.
   - Click Finished, and wait until the column is encrypted. Click Close.
4. If the above was done successfully, you will now be able to create a character, and login.

**-- Note: ZolianPlayers cannot simply be created due to the stored procedures the server is expecting within the .bak file.**
