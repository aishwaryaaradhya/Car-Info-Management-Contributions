# Car Info Management: my contributions

This repository holds my own contributions to a group college project, a **Car Information Management System** built with ASP.NET (Web Forms and MVC), C# and SQL Server.

## Credit

The full group project lives in my classmate's repository, **EALISHAWJOHNY/Car-Info-Management**: https://github.com/EALISHAWJOHNY/Car-Info-Management

All other code in that project belongs to the rest of the group and is not included here. This repository only collects the parts I wrote.

## What's here

| File | What it is |
| --- | --- |
| `sql/car-insert-scripts.sql` | SQL insert template for the `CarInfo` table, with seven sample cars |
| `webforms/Customer.aspx` | Customer page: search cars by model, manufacturer or type, with results in a sortable GridView backed by the `ListAllCars` stored procedure |
| `mvc/Edit.cshtml` | ASP.NET Core MVC view for editing a car record, with dropdowns and validation |
| `mvc/delete-controller-view-and-entity.md` | The delete feature: MVC controller actions, Web API action, Razor view and the `CarInfo` entity |

## Not included

- `Customer.aspx` reads its database connection by name (`CIMSPROJECTConnectionString2`) from `Web.config`. The config file is not included, so no connection details or credentials are stored here. Add your own connection string under that name to run it.
- The code-behind files, master page and the rest of the application are part of the group project and are not copied here.
- The project presentation is not included.

## Tech

C#, ASP.NET Web Forms, ASP.NET MVC and Web API, Entity Framework, SQL Server.
