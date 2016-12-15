# Getting started

This project runs on ASP.NET MVC web app running on .NET core. The project was setup on a windows machine with visual studio. But since it's a .NET core app, you can still run it on any platform that can run .NET core. 

### Setting up project
***

Once you've cloned and opened this project in Visual Studio. You've got to ensure Entity Framework core is installed. If it isn't open already, open the `Package Manager Console`. In the console, run this command `Install-Package Microsoft.EntityFrameworkCore.Tools -Pre`. This should install the EF core in your project. If you get an error about "not finding the Context", make sure it's being ran in the context of the `wama.core` project. Since that's were the `DbContext` resides.

Afterwards, run `Update-Database`. This should create your database if it doesn't exist already. If it does, it performs the proper updates if any.

### Learning Resources

These aren't the only materials out there, but they're the official resources from Microsoft.

- [ASP.Net MVC docs](https://docs.microsoft.com/en-us/aspnet/core/mvc/overview)
- [Learning Entity Framework](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/intro)

- [x-Unit unit testing framework](https://xunit.github.io/docs/getting-started-dotnet-core.html)
- [Integration test sample](https://docs.microsoft.com/en-us/aspnet/core/testing/integration-testing)


### Useful links

- [Rolling back EF](https://github.com/aspnet/EntityFramework/issues/1465)