# Suko Enterprise 360

After-sales service for equipment of a fictional company: clients open tickets through a .NET API and agents handle
them in Dynamics 365 Customer Service. A study project for .NET, Azure and Dynamics 365. All data is fictional.

## Current state

Foundation: a solution with an API that has no features yet, and a test project. Database, integrations, Dataverse
and Azure haven't been started. Details in [LEARNING-PROGRESS.md](LEARNING-PROGRESS.md).

## Planned architecture

```
Client -> ASP.NET Core API -> SQL -> Service Bus -> Azure Function -> Dataverse
Agent -> Customer Service -> Dataverse -> Service Bus -> Azure Function -> SQL
```

## Running it

Requires the .NET 10 SDK (the version is in [global.json](global.json)).

```powershell
dotnet build
dotnet test
dotnet run --project src/SukoEnterprise360.Api
```

## Structure

| Folder | Content |
|---|---|
| `src/` | Application code |
| `tests/` | Tests |
| `docs/` | Planning, decisions and study guide |

## Documentation

- [Planning and roadmap](docs/PLANNING.md)
- [Architecture decisions](docs/adr/)
- [Study guide](docs/study-guide/)
