# ConsumeRESTApi (EmployeeDetails)

An ASP.NET Core MVC app that consumes a public REST API, the employee list from `dummy.restapiexample.com`, and shows it in a table with some simple analysis.

## What it does

- Downloads the employee list from `http://dummy.restapiexample.com/api/v1/employees`
- Deserializes the JSON with Newtonsoft.Json into `EmployeeModel` objects
- Calculates the average age and average salary
- Marks each employee as above or below the average age and the average salary
- Renders the result in the `Employee/Index` view (the app's default page)

## Tech stack

- ASP.NET Core MVC (.NET Core 3.1)
- Newtonsoft.Json
- Razor views with Bootstrap

## Running it

Requirements: the .NET Core 3.1 SDK (or retarget `EmployeeDetails.csproj` to a newer version of .NET).

```
dotnet run
```

Then open the URL shown in the console. Note that the demo API is a free public service and is sometimes rate-limited or unavailable.

## Project structure

```
Controllers/EmployeeController.cs   Calls the API and computes the averages
Models/EmployeeModel.cs             Employee data plus the above/below-average flags
Views/Employee/Index.cshtml         Results table
```
