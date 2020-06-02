## WebApp Publish specialities
* Publish via Visual Studio, right CLick - Publish : [Microsoft Doc Publish WebApp with Visual Studio](https://docs.microsoft.com/en-us/aspnet/core/tutorials/publish-to-azure-webapp-using-vs?view=aspnetcore-3.1)
* In .Net Core 3.1 no special Dbconnect Settings in Startup.cs
* .net Core 3.1 SDK in Europe WEST OK. See [WorldMap for .net core Availability](https://aspnetcoreon.azurewebsites.net/#ASP.NET%20Core%20Module) 


Initial Publish to Azure:
https://docs.microsoft.com/en-us/azure/app-service/app-service-web-tutorial-dotnet-sqldatabase

	1) Publish to Azure gemäss tutorial.
	2) Variable Setzen für google und Development. (siehe AppManager Configure)
	3) In Google Manager URL neu setzen. 
	Google Authentication Management BloodLevelManager:
	https://console.cloud.google.com/apis/credentials?orgonly=true&project=bloodlevelmanage-1574630933095&supportedpurview=organizationId
	
	
	Aktueller Bug in DotNet Core 3.1.1
	Entweder noch nicht in Europa Published
	Oder Bug.
	Error mit "FileNotFoundException: Could not load file or assembly 'Microsoft.AspNetCore.Razor.Runtime, Version=3.1.1.0, Culture=neutral, PublicKeyToken=adb9793829ddae60'. The system cannot find the file specified."
	
	Workaround: Use Nuget tools von 3.1.0 für Azure Publish
	
	
Wenn Error: "InvalidOperationException: There is already an open DataReader associated with this Command which must be closed first." in Azure SQL DB. Bei Z.B. Change Group in Admin Section.

Lösung: Enable MARS in Default ConnectionString.
In BLoodLEvelManagerV2 AppService
Unter Settings: Configuration : Application Settings
Connection Strings: Edit.
Attach at the Ende of the Line: 
Data Source=tcp:bloodlevelmanagerv2dbserver.database.windows.net,1433;Initial Catalog=BloodLevelManagerV2_db;User Id=sqladmin@bloodlevelmanagerv2dbserver;Password=Neptun01$$$;MultipleActiveResultSets=True


