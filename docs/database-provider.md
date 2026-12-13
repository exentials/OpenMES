# Database provider configuration

## Default: Microsoft SQL Server

This branch configures OpenMES to use Microsoft SQL Server by default.

When running the solution through .NET Aspire:

- `OpenMES.AppHost` starts a SQL Server container.
- The SQL Server host port is `14333`.
- Aspire creates the `openmes` and `openmes-identity` databases and passes their connection strings to the services.
- `OpenMES.MigrationService` applies the SQL Server Entity Framework Core migrations and seeds the MES database.
- `OpenMES.WebApi` uses the SQL Server EF Core provider for both MES and Identity contexts.

No database password or connection string is committed to source control. Use the connection information provided by the Aspire dashboard for local SQL Server administration.

## Existing SQL Server migrations

The SQL Server provider project is `src/OpenMES.Data.SqlServer`. It contains separate EF Core migration sets for the MES database and the ASP.NET Core Identity database.

## PostgreSQL remains supported

The PostgreSQL provider project is retained. To use it instead:

1. Set `DB_PROVIDER` in `src/OpenMES.AppHost/AppHost.cs` to `Pgsql`.
2. When running WebAPI or MigrationService outside Aspire, set `DbProvider` to `Pgsql` in their appsettings or environment configuration.

## Important: changing providers is not data conversion

Selecting SQL Server causes the migration worker to create or update the SQL Server schema. It does not copy existing PostgreSQL records into SQL Server. If you have existing PostgreSQL data that must be retained, perform a separate, validated data migration before switching production traffic.\n\nThe migration workers use Entity Framework Core `MigrateAsync()` and do not call `EnsureDeleted()`. Existing SQL Server databases and their records should therefore be preserved when the service starts; only pending migrations are applied. Always take a database backup before applying schema changes.\n\nThe current development seeding code creates a default administrator account (`admin@localhost.local`, password `Admin@123`) when the Identity database has no users. Change or remove these development credentials before exposing an installation to a network or using it in production.
