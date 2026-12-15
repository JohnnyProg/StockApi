# StockApi

REST API for a stock portfolio app, built with ASP.NET Core. Users register and log in, browse stocks, comment on them and build their own portfolio.

## Features

- Registration and login with JWT tokens (ASP.NET Core Identity)
- Manage stocks
- Comments on stocks
- A personal stock portfolio for each user
- Swagger UI with JWT support for trying out the API

## Architecture

Controllers call repositories, which use Entity Framework Core with SQL Server. DTOs and mappers keep the API separate from the database models.

## Tech stack

C# · ASP.NET Core · Entity Framework Core · SQL Server · ASP.NET Core Identity · JWT · Swagger

## Running locally

1. Set the `DefaultConnection` connection string and the `JWT` settings in `appsettings.json`.
2. Create the database: `dotnet ef database update`
3. Start the API: `dotnet run`, then open `/swagger`.
