# Backend Deployment Guide

## Local Development Setup
1. Clone the backend repository.
2. Install dependencies using `dotnet restore`.
3. Set up **SQL Server** locally or use a cloud database.
4. Configure **appsettings.json** with database connection strings and JWT secrets.

## Running the Application
- Run the backend using Visual Studio or the `dotnet run` command.

## Deployment Steps
1. Publish the project with `dotnet publish`.
2. Deploy to **Azure App Service**, **AWS**, or another hosting provider.
3. Set up environment variables (database connection, JWT secret) in the deployment environment.
