# Spike #52 - User Regitration or Identity with ASP.NET Core

>*Nhi Van Nguyen - 28/03/2019*

## Goals / Deliverables

Research on how user registration are achieved using ASP.NET Core.

## Technologies, Tools and Resources Used

* [Microsoft Docs](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/identity?view=aspnetcore-2.2&tabs=visual-studio) ("Security and Identity" section of ASP.NET Core 2.2)
* [Microsoft ASP.NET Docs Sample](https://github.com/aspnet/AspNetCore.Docs/tree/master/aspnetcore/security/authentication/identity/sample/src/ASPNETCore-IdentityDemoComplete) (sample demo code of Identity)

## Tasks undertaken

*Before attempting to do the tasks, open your Visual Studio Installer to ensure everything is up-to-date. Then, make sure you have .NET Core 2.2 SDK installed.*

### Try the sample provided by Microsoft
1. Clone the [sample code](https://github.com/aspnet/AspNetCore.Docs/tree/master/aspnetcore/security/authentication/identity/sample/src/ASPNETCore-IdentityDemoComplete) to your computer
2. Open the project with Visual Studio

### Try to use Identity in a new project
*This is only a test project to get familiar with Identity and see what it can do. Following this will not show you how to deploy the ASP.NET application to AWS.*
1. Open Visual Studio
1. Create a new .NET Core Web application
2. Select "Web Application" and note the "Authentication" section on the right hand side
3. Select "Change Authentication"
4. Select "Individual User Accounts"
5. Keep the option in the dropdown to be "Store user in-app"
6. Select OK for the rest
7. Once the solution is created, right click the project name
8. Select "Add"
9. Select "New Scaffolded Item"
10. Select "Identity", then "Add"
11. You should be shown a list of pages Identity will generated

## What we found out

### Identity in ASP.NET Core

According to Microsoft:
> "ASP.NET Core Identity is a membership system that adds login functionality to ASP.NET Core apps."

Using Identity, users can register, log in and log out using either the details they themselves created or external providers such as Facebook, Google, Microsoft and Twitter.

Identity can provide the application which includes it, generated source code for common user interface and data management. In "[Scaffold Identity]()", Microsoft shows us how to initally set up Identity for applications that don't include authentication.

*Note: The generated code is essential and basic; therefore, effort is still requirement to maintain this.*

If we want to extend on the schema that ASP.NET Identity gives us, we will need to create a new model which inherits from `IdentityUser`.

## Open issues/risks

* Integrating Identity with AWS services can be more complicated than using Azure
