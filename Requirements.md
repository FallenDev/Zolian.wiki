## Visual Studio   
[Download - Community Edition x64](https://visualstudio.microsoft.com/vs/)
- While installing, ensure these two modules are selected   

![image](https://user-images.githubusercontent.com/12104989/209752205-1ace627a-4d69-4942-ac5f-c9f30276b68b.png)   

## .NET 11 
This is updated monthly for patches and security concerns. Use the latest, as the repository maintains the latest .NET build  
[Download - .NET 11 x64 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/11.0)

- .NET 11 x64 SDK and Hosting bundle (Older photo shown of .NET 8)

![image](https://github.com/FallenDev/Zolian/assets/12104989/1d44e9d7-05b7-4f82-8d80-1c948336a987)

## SQL SERVER 2022
[Download - SQL Server 2022](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)

- Download the Developer or Express Edition (either will work)  
** If using Express Edition, make sure you set the Instance as "MSSQLSERVER" or you will run into issues. 
* Walk through the installation process, leave defaults as the server is written to support that, in a later step you will be building out databases which create MDF files at a location of your choice, but for now. Just install SQL SERVER  
![image](https://user-images.githubusercontent.com/12104989/209753037-0e7bc342-f917-415e-be67-812088347e3e.png)

## Chaos Networking Layer
Zolian requires a nuget package found here: https://github.com/FallenDev/Chaos-Network/releases/ 
* To install this nuget package in Visual Studio, on your menu bar click "Tools" then "Options"  
* Scroll to "NuGet Package Manager", open and click "Package Sources"  
* Add a new source, pointing to the folder where you downloaded the nuget package, click "Update" to add it
* Exit Options, click the "Tools" on the menu bar and this time click "NuGet Package Manager" then "Manage Nuget Packages for Solution"  
** Make sure the source on the upper right states "All"
* Search for "Chaos-Networking" and install it for "Zolian.GameServer" and "Zolian.Server.Base"