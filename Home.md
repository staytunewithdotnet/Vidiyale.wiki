https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/intro?view=aspnetcore-2.1
 
https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/migrations?view=aspnetcore-2.1
Entity Framework Core NuGet packages for migrations:
You can edit the .csproj file by right-clicking the project name in Solution Explorer and selecting Edit ContosoUniversity.csproj.
**<ItemGroup>**
  **<DotNetCliToolReference Include="Microsoft.EntityFrameworkCore.Tools.DotNet" Version="2.0.0" />**
  **<DotNetCliToolReference Include="Microsoft.VisualStudio.Web.CodeGeneration.Tools" Version="2.0.0" />**
**</ItemGroup>**

Change the connection string:
In the appsettings.json file, change the name of the database in the connection string to ContosoUniversity2 or some other name that you haven't used on the computer you're using.
**{**
  **"ConnectionStrings": {**
    **"DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=ContosoUniversity2;Trusted_Connection=True;MultipleActiveResultSets=true"**
  **},**

This change sets up the project so that the first migration will create a new database.
As an alternative to changing the database name, you can delete the database.
**dotnet ef database drop**

Create an initial migration
In Solution Explorer, right-click the project and choose Open in File Explorer from the context menu.
Enter "cmd" in the address bar and press Enter.

Enter the following command in the command window:
**dotnet ef migrations add InitialCreate**

When deleting a migration, use the dotnet ef migrations remove command.Deletes the migration and ensures the snapshot is correctly reset. 
**dotnet ef migrations remove** 

In the command window, enter the following command to create the database and tables in it.
**dotnet ef database update**