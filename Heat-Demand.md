# Heat Demand

> **End-to-end map:** [Heat Demand Calculation](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Heat-Demand-Calculation) traces every heat-demand value through each step to its code, data source, assumptions and provenance, and defines the identity of a result (method, method version, input variant).

The monthly heat demand of every stored building, calculated in batches and kept on the **Storage** database
(DiGi-Organization/DiGi.GIS.PostgreSQL#143, part of DiGi-Organization/DiGi.Analytical#10). The engine is
`DiGi.Analytical.Building.Energy` (monthly method, [DiGi.Analytical wiki](https://github.com/DiGi-Organization/DiGi.Analytical/wiki));
the per-building assembly — party walls, openings, internal conditions, climate — is
`DiGi.GIS.Analytical.Energy.Create.BuildingHeatDemandResult`
([Heat demand assembly](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Heat-Demand-Assembly)).

Everything here lives in the **`DiGi.GIS.PostgreSQL.Energy`** assembly, kept apart from `DiGi.GIS.PostgreSQL` so that the
energy engine and the solar stack reach only the hosts that run it.

## The `building_heat_demand` table

One row per building model, **method, method version and input variant**, list-partitioned by `county_id` (one partition per
county part, created on the first write to it). The method and the input variant are the identity of a result next to its
version ([Heat Demand Calculation: Identity](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Heat-Demand-Calculation#identity-method-method-version-input-variant),
DiGi-Organization/DiGi.GIS.PostgreSQL#152): results of another method or input variant are stored beside each other, never over.

| Column | Meaning |
|---|---|
| `county_id` | The county part the building is filed under — a part `id`, never a county code. |
| `building_model_id`, `reference` | The stored building model and the building's reference. |
| `method` | `SMALLINT`: the integer of the result's `HeatDemandResult.HeatDemandMethod` (1 = `Monthly`). |
| `method_version` | The revision within the method; for `Monthly`, `DiGi.Analytical.Building.Energy.Constants.Default.HeatDemandMethodVersion` at calculation time. |
| `input_variant` | `SMALLINT`: the integer of the result's `BuildingHeatDemandResult.HeatDemandInputVariant` (1 = `Generated`). |
| `weather_source_type`, `weather_source_id` | The weather the climate came from (an EPW id). |
| `solar_source`, `solar_solver_version`, `solar_radius` | Whether the stored solar result was used (`Stored`) or the irradiation is unshaded (`Unshaded`), and which result. |
| `construction_flavour`, `construction_library_version` | `TypicalAsBuilt` or `Regulation`, and the construction library version. |
| `heating_energy_need` | Annual energy need for space heating, kWh. |
| `heating_energy_need_per_area` | The same per reference floor area, kWh/m². |
| `design_heat_load` | Design heat load, W. |
| `object` | The whole `BuildingHeatDemandResult` as JSON — monthly values, coefficients, provenance. |
| `created_at` | When the row was written. |

The key `(county_id, building_model_id, method, method_version, input_variant)` is unique (index
`idx_building_heat_demand_identity`); a write for an existing key replaces the row, so a new method, method version or input
variant adds rows beside the old ones rather than overwriting them. A non-finite value is stored as `NULL`.

**Migration.** `Create.TableAsync_BuildingHeatDemand` - called before every write - migrates a table created before the
two columns. It adds them with the default 1 (`Monthly`, `Generated`, the only ones there were), which fills every existing
row, then drops the default so every write names both, and replaces the old key `idx_building_heat_demand_key
(county_id, building_model_id, method_version)` with the new one. The `ALTER`s run only while a column is missing, so once a
table is migrated the writes take no table lock. A result stored before carries neither value in its JSON either, and reads
back as `Monthly` and `Generated`.

### `BuildingHeatDemandPostgreSQLConverter`

| Method | What it does |
|---|---|
| `UpdateAsync(countyId, results)` | Writes 1000 rows per statement in one transaction; creates the table and partition when missing. |
| `GetItemsByReferencesAsync(references, countyId, methodVersion, fallbackByReference, heatDemandMethod, heatDemandInputVariant)` | Reads one result per reference **of one method and input variant** (default `Monthly`, `Generated`) — the highest method version within them unless one is given. With `fallbackByReference`, a reference missing under `countyId` is looked for under every part (a building of a multi-part county may be filed under a sibling part). |
| `GetReferencesAsync(countyId, methodVersion, heatDemandMethod, heatDemandInputVariant)` | The references with a stored result of that method and input variant — what a resumed run steps over. |
| `GetAllItemsByReferencesAsync(references, countyId, fallbackByReference)` | **The comparison read**: every stored result of each reference — every method, method version and input variant — each labelled by the key it is stored under, ordered by reference, method, version and input variant. The only read that mixes them. It is `Query.BuildingHeatDemandObjectsAsync` of the main assembly made into results. |
| `GetSummariesByCountyIdsAsync(countyIds, methodVersion, yearBuiltBounds, heatDemandMethod, heatDemandInputVariant)` | The county summary below, of one method and input variant; delegates to the main assembly. |

The converter is not registered by `GISPostgreSQLConverterManager` itself (the main assembly cannot reference this one); a
host calls `manager.AddBuildingHeatDemandPostgreSQLConverter()`, and the solve task does so when the host has not.

## The county summary

`Query.BuildingHeatDemandCountyResultsAsync(npgsqlConnection, countyIds, methodVersion, yearBuiltBounds, method, inputVariant)` in the **main**
`DiGi.GIS.PostgreSQL` assembly (DiGi-Organization/DiGi.GIS.PostgreSQL#146) — plain SQL over the columns and the `object`
JSONB, so the API host can serve it without the energy engine. It summarises **one method and one input variant**, given as
their integers because the main assembly references no energy assembly (`method = 1` Monthly and `inputVariant = 1`
Generated by default); results of another never enter it. One `BuildingHeatDemandCountyResult` per **county part, method
version, building type and year-built band**, carrying `Method`, `MethodVersion` and `InputVariant`:

| Member | Meaning |
|---|---|
| `BuildingType`, `YearBuiltBandIndex`, `YearBuiltMin`, `YearBuiltMax` | the type and year the calculation used; the band's first and last year, both inclusive (null at an open end) |
| `BuildingCount`, `ShadedCount`, `UnshadedCount` | buildings; with a stored solar result; calculated unshaded |
| `HeatingEnergyNeed`, `HeatingEnergyNeedPerArea`, `HeatingEnergyNeedPerArea_P10/_P50/_P90` | total kWh/a; mean and quantiles of kWh/(m²·a) |
| `DesignHeatLoad` | total W |
| `ExcludedComponentBuildingCount`, `ExcludedComponentCount` | components and openings left out for an unknown U (NaN-U) |
| `GlazingFallbackBuildingCount`, `GlazingFallbackCount` | glazed areas taken from the frame fraction |
| `MissingIrradiationBuildingCount` | buildings with a surface without irradiation |
| `FirstCreatedAt`, `LastCreatedAt` | write times |

`yearBuiltBounds` are sorted and de-duplicated: bounds `1946, 1967, 1986` give the bands `< 1946`, `1946–1966`,
`1967–1985` and `≥ 1986`; without bounds every year is band 0. A building without a year built is its own band (index
null, listed last). A missing or JSON-null quality count counts as 0. The Energy converter's `GetSummariesByCountyIdsAsync`
returns the same rows; the route that serves them is `GET /gis/buildingheatdemand/summariesbycountyids` (DiGi-Organization/DiGi.GIS.WebAPI#101), whose `method` and `inputvariant` select the method and input variant (DiGi-Organization/DiGi.GIS.WebAPI#104).

## The comparison read

`Query.BuildingHeatDemandObjectsAsync(npgsqlConnection, references, countyId, fallbackByReference)` in the **main**
assembly (DiGi-Organization/DiGi.GIS.WebAPI#104) returns every stored result of the given references as JSON objects, so
the API host serves it without the engine. Each object is labelled by its row's key: the `method`, `method_version` and
`input_variant` columns are written into it (`jsonb_set`) as `HeatDemandResult.HeatDemandMethod`,
`HeatDemandResult.MethodVersion` and `HeatDemandInputVariant`, so the label is the key even where the stored JSON predates
them. `GET /gis/buildingheatdemand/byreferences?countyid=…&references=…[&fallbackbyreference=true]` serves it (at most 1000
references; 400 without a county part or a reference).

## The `building_data` columns

`Modify.Update_HeatDemand(table, results)` fills six columns of a `building_data` table per county part and reference:
`HeatingEnergyNeed`, `HeatingEnergyNeedPerArea`, `DesignHeatLoad`, `HeatDemandMethodVersion`, and the integers of
`HeatDemandMethod` and `HeatDemandInputVariant` (DiGi-Organization/DiGi.GIS.IO#21). The solve task writes them after each
batch, so `building_data` holds **one primary result** per building — the run's method and input variant, named beside the
values; `building_heat_demand` keeps every result, and comparisons read it, never `building_data`.

## The batch run: `PostgreSQLBuildingHeatDemandSolveTask`

Walks every county part (or `CountyIds`) by part `id`, in square tiles by building centroid, `BatchSize` buildings at a
time. Per batch it reads the models, 2D buildings, year built, occupancy, address points, stored solar results and every
neighbour within `NeighbourRadius`, calculates the buildings in parallel and writes them in one call. The construction
library, opening-size library and climate-zone map are read once per run.

For each building:

- **Weather** — the EPW of its stored solar result, else of the nearest station.
- **Solar** — the stored result of `SolarRadius`, else the latest of any radius, else none: the irradiation is then
  unshaded and the building is counted as unshaded.
- **Year built** — the user's year, else the predicted one, from `building_data`; a prediction that only bounds the year
  takes the census year built of the building's area, else 1976 (`GIS.Analytical.Query.CalculationYearBuilt`). It selects
  the construction set.
- **Neighbours** — walls shared with a neighbour are split off as adiabatic party walls.

### Options (`PostgreSQLBuildingHeatDemandSolveOptions`)

| Option | Default | Meaning |
|---|---|---|
| `CountyIds` | all | County part ids to process. |
| `SkipCompleted` | `true` | Step over buildings already stored with the run's method, method version and input variant (`Monthly`, `HeatDemandMethodVersion`, `Generated`); a result differing in any of them does not count. |
| `ConstructionFlavour` | `TypicalAsBuilt` | The TABULA constructions of the year built, or (`Regulation`) the regulated limits of its regime; the typology data is the `TypicalAsBuilt` set's either way. |
| `HeatDemandOptions` | engine defaults | Passed to the engine (e.g. `IncludeSkyRadiation`). |
| `SolarRadius` | 100 m | The solar result to prefer. |
| `NeighbourRadius` | opening generator's obstruction distance | Neighbours read around each batch. |
| `TileSize` | 250 m | Tile edge. |
| `BatchSize` | 100 | Buildings per batch. |
| `BuildingCountMax` | none | Stop each county part's walk after this many buildings (pilot runs). |
| `MaxDegreeOfParallelism` | 0 (half the processors) | Buildings calculated at once. |
| `CommandTimeout` | 600 s | Per command. |

### Counts after a run

`ProcessedCountyCount`, `FailedCountyCount`, `ProcessedBuildingCount`, `SolvedCount`, `SkippedCompletedCount`,
`UnshadedBuildingCount`, `NotSolvableCount` (no model, no 2D building, no location, no weather, or a null result) and
`FailedCount` (the calculation threw), plus up to 50 `FailureSamples`. A county part whose reads or write fail is counted,
logged and stepped over; the run then reports itself as not successful. A requested cancellation ends the run.

`BuildingHeatDemandSolveTask` is the abstract run with every read and the write as a protected hook — the facts drive it in
memory, and another transport can implement it the same way.

## From the tray

The GIS tray application offers the run as **Solve building heat demand** (server mode;
[DiGi.GIS.PostgreSQL.UI](https://github.com/DiGi-Organization/DiGi.GIS.PostgreSQL.UI/wiki), DiGi-Organization/DiGi.GIS.PostgreSQL.UI#49).
Its dialog asks for the county parts (one entry per part, shown with its `id`; OK refuses an empty selection), the
constructions (typical as built or regulation), whether buildings already calculated are skipped, the solar radius, the
batch size, the buildings per part (empty = all; a number gives a pilot run), the parallel buildings (0 = automatic) and the
command timeout. The engine options, the neighbour radius and the tile size keep their values. Cancelling the dialog
leaves the previous settings as they were.

Before the first run: stored building models, EPW files and the year built in `building_data`. *Solve building solar
radiation* is optional — without a stored solar result a building is calculated unshaded and counted as such.
