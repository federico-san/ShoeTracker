# ShoeTracker

C# console app for tracking mileage of running shoes across multiple pairs and knowing when to replace them. Started as a learning project for switching from interpreted languages ​​(JS, Python) to C# and .NET ecosystem.

## Stack

- **.NET 10**
- **EF Core 10** (SQLite provider) - data persistence
- Pure console app (no web interface, see "next step" at the bottom)

## Requirements

- [.NET SDK](https://dotnet.microsoft.com/download)
- Tool `dotnet-ef`: `dotnet tool install --global dotnet-ef` (one time per machine)

## Setup

```bash
git clone <url>
cd ShoeTracker
dotnet restore

# Only if Migrations/ folder is not already in the repo:
dotnet ef migrations add InitialCreate

dotnet run
```

Upon first launch, `dotnet run` automatically applies the schema to the SQLite database (creating `shoetracker.db`) and, if it finds an old `shoetracker-data.json` (Level 2, pre-EF Core save, see "project steps" below), imports the one-time run history from there.

## Project structure

| File | Description |
|---|---|  
| `Program.cs` | Entry point. Interactive console menu (`while` + `switch` loop) and local functions that handle every user action (e.g. adding shoes, recording/editing runs). Contains robust parsing of decimal numbers and dates from user input, independent of system culture. |
| `ShoeTracker.csproj` | Project file: target framework (`net10.0`), compiler settings (nullable reference types enabled), and EF Core NuGet dependencies. |
| `Models/Shoe.cs` | **Shoe** entity: brand, model, drop, mileage, recommended replacement threshold. Includes calculated properties (`RemainingKm`, `ShoeReplace`, marked `[NotMapped]`, not saved to DB) and the `Runs` navigation property to linked runs. |
| `Models/Run.cs` | **Run** entity + enum `RunType` (Easy, Tempo, LongRun, etc.), linked to a shoe via the `ShoeId` foreign key and the `Shoe` navigation property. |
| `Models/TrackerData.cs` | Simple data container used only to (de)serialize the old JSON format — now only used for one-time migration to the database. |
| `Data/ShoeTrackerContext.cs` | EF Core `DbContext`: exposes the tables (`DbSet<Shoe>`, `DbSet<Run>`), configures the SQLite connection, and the Fluent API for details conventions don't cover (e.g. the `RunType` enum being saved as readable text instead of a number). |
| `Services/TrackerService.cs` | Business logic layer, separate from the UI. Each method is `async` and queries the database via LINQ queries translated into SQL by EF Core (add shoes/runs, aggregate by total/monthly mileage, edit a run with mileage recalculation). |

## How it works

At launch, the menu has the following options:

1. **Shoes List** > list of registered shoes, with mileage and a warning if one has exceeded the recommended threshold
2. **Add/Delete Shoes** > adds/removes a pair of shoes to the list (with explicit confirm if it has linked runs - deleting also deletes all the runs history of that shoe)
3. **Km/Month** > aggregate monthly mileage for a specific pair of shoes
4. **Runs List** > read-only list of all recorded runs, sorted from most recent
5. **Register/Edit Run** > register a new run (shoe, distance, date, training type) or edit a previously recorded one with automatic recalculation of the mileage of the pair involved
6. **Exit**

## Project steps

- **Level 1** — Basic console app: classes, LINQ, robust input parsing
- **Level 2** — persistence on JSON file (`System.Text.Json`)
- **Level 2+** — migration to **SQLite + EF Core** (current state): change tracking, query to SQL, versioned migrations
- **Level 3** (next step) — implementing logic as **ASP.NET Core Web API** REST
