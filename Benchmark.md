# Benchmark

Measured figures of this repository's long-running paths. Every number comes from a committed fact in
`DiGi.Test/DiGi.GIS.PostgreSQL.xUnit`, run in isolation (`--filter` on the one fact), Release, one warm-up and three timed
runs; a range is the three runs, a rate is the median run's.

## Test machine spec

| Item | Value |
|---|---|
| CPU | AMD Ryzen 9 9950X, 16 cores / 32 logical (`Environment.ProcessorCount` = 32) |
| RAM | 61 GB |
| OS | Windows 11 Pro 10.0.26300 |
| .NET SDK | 11.0.100 (target `net10.0`) |
| PostgreSQL | 18.1, throwaway Storage test database on the same machine |
| Build | `DiGi.GIS.PostgreSQL` and the test assembly Release; `HintPath` libraries (`DiGi.GIS.IO`, `DiGi.Geometry`, `DiGi.GIS`) as last built (Debug), the same on both sides of every comparison |

Numbers are machine-specific — re-run on your own hardware before drawing comparative conclusions.

## Open building import — `OpenBuildingImport_StageSplit`

**File:** `Facts/OpenBuildingImport_StageSplit.cs` (DiGi-Organization/DiGi.GIS.PostgreSQL#170)

Methods measured:
- `DiGi.GIS.IO.Query.Footprints_GeoJsonSequenceAsync(string, BuildingDataset, string, BoundingBox2D, CancellationToken)` and
  `DiGi.GIS.IO.Query.Footprints_GeoPackageAsync(string, BuildingDataset, BoundingBox2D, string, CancellationToken)` — (a) read
- `DiGi.GIS.PostgreSQL.Classes.OpenBuildingPostgreSQLConverter.CreateRow(Footprint, ICoordinateTransformation, IDictionary<int, IPolygonal2D>, IDictionary<int, CountyFilingGeometry>, IDictionary<int, BoundingBox2D>, IDictionary<int, PolygonalFace2D>, ISet<int>, BoundingBox2D, double, out UpdateRejectionReason?)` — (b) read + convert
- `DiGi.GIS.PostgreSQL.Classes.OpenBuildingPostgreSQLConverter.ImportAsync(IAsyncEnumerable<Footprint>, BuildingDatasetRelease, IEnumerable<int>, IReadOnlyList<AdministrativeAreal2D>, BoundingBox2D, IProgress<long>, OpenBuildingSourcePosition, double, int, int, CancellationToken)` — (c) degree 1, (d) degree 0 = half the processors (16)
- `DiGi.GIS.PostgreSQL.Query.SourcePathsOutOfScopeAsync(IEnumerable<string>, BuildingDataset, IEnumerable<BoundingBox2D?>, double, CancellationToken)` — the files a run leaves unread

The same capped prefix of each input is read in every pass; the county parts are the 408 county rows of the development Main database
(exported read-only to a git-ignored file), the scope the 16 pilot county parts of DiGi-Organization/DiGi.GIS.PostgreSQL#126.
Write cost is (c) − (b), convert cost (b) − (a).

Editable knobs (`user files/DiGi.GIS.PostgreSQL_OpenBuildingStageSplit.conf`): `Inputs`, `MaxFootprints`, `CountyIds`,
`Releases`; in the fact, `count_StageSplit_Runs`.

### Results — 50,000 footprints per input, 2026-11-24

Stage split, the code before #170 (Release, workstation GC — the tray's GC at the time):

| Input | (a) read | (b) read + convert | (c) whole import | read / convert / write |
|---|---:|---:|---:|---:|
| Microsoft `quadkey=120213101` (`.csv.gz`, EPSG:4326; 24,092 kept) | 0.29–0.35 s (144,227 /s) | 57.74–58.57 s (857 /s) | 53.82–57.90 s (922 /s) | 1 % / ~100 % / ~0 % |
| EUBUCCO `PL21.gpkg` (EPSG:3035; 42,932 kept) | 0.51–0.52 s (98,033 /s) | 396.99–425.32 s (125 /s) | 363.16–369.69 s (135 /s) | 0 % / ~100 % / ~0 % |

Whole import (c) runs no slower than read + convert (b): the write cost is below the noise. Reading is not the
bottleneck, so parallel readers (option 3 of #170) would gain nothing.

Parallel conversion, the code after #170 (Release; the per-run time of the whole import, median in bold):

| Input | GC | (c) degree 1 | (d) degree 16 | Speed-up |
|---|---|---:|---:|---:|
| Microsoft | workstation, code before #170 | 53.82–57.90 s, **54.22 s** | — | 1.00x |
| Microsoft | workstation | — | 40.0–40.2 s, **40.1 s** | 1.35x |
| Microsoft | server | 51.78–52.00 s, **51.82 s** | 7.00–7.29 s, **7.28 s** | **7.12x** (7.45x over the code before #170) |
| EUBUCCO | workstation, code before #170 | 363.16–369.69 s, **369.22 s** | — | 1.00x |
| EUBUCCO | server | — | 50.09–51.05 s, **50.87 s** | **7.26x** over the code before #170 |

The Microsoft workstation-GC run of (d) is read from the import's closing log lines of an interrupted run (three timed
imports of 40.0–40.2 s); every other row is the fact's own report.

File skipping (`Releases`), the 16 pilot county parts: Microsoft 2026-02-03 — **26 of 26** files reach the scope (the
download is the pilot's own tiles), decided in 0.07 s; EUBUCCO v0.2 — **5 of 5** regions reach it, decided in 1.82 s.

Analysis:
- **The conversion was the import** before the indexed county filing below: about 99 % of the time was `CreateRow`,
  spent in county filing — `Polygon2D.InRange(ISegmentable2D, double)` converts both outlines to NetTopologySuite on
  every call once either has more than 16 points, so each footprint rebuilt the candidate counties' outlines (thousands
  of vertices each).
- **Parallel conversion needs the server GC.** Under the workstation GC sixteen workers reach 1.35x: the conversion
  allocates so heavily that the workers queue on the one heap. Under the server GC the same build reaches 7.1–7.3x. The
  tray (`DiGi.GIS.PostgreSQL.UI.Application`) runs the server GC since #170.
- **The speed-up stopped near 7x on 16 workers** while the run's own thread reads, consumes and writes; that thread and the
  remaining allocation pressure are the next limit.
- **File skipping saves nothing on the pilot** (its files were already chosen for it); it pays off for a nationwide
  download read for a few counties.

### Results — indexed county filing, 50,000 footprints per input, 2026-11-24

The county rings are converted to NetTopologySuite and indexed once per run
(`DiGi.GIS.PostgreSQL.Query.CountyFilingGeometriesByCountyId(IDictionary<int, IPolygonal2D>)`: a `PreparedPolygon` and an
`IndexedFacetDistance` per county part, 397 of the 408 parts, built in about 1 s), and each footprint is filed against
them through `DiGi.GIS.PostgreSQL.Query.InRange(CountyFilingGeometry, LinearRing, double)` instead of
`Polygon2D.InRange(ISegmentable2D, double)`. The filing decision is unchanged: `OpenBuildingImport_FilingParity` gets
0 mismatches over both 50,000-footprint streams (below). Release, server GC, all four passes:

| Input | (a) read | (b) read + convert | (c) whole import, degree 1 | (d) whole import, degree 16 | read / convert / write |
|---|---:|---:|---:|---:|---:|
| Microsoft (24,092 kept) | 0.28–0.50 s (170,858 /s) | 1.01–1.03 s (48,948 /s) | 3.58–3.94 s, **3.64 s** (13,720 /s) | 2.51–2.97 s, **2.74 s** (18,276 /s) | 8 % / 20 % / 72 % |
| EUBUCCO (42,932 kept) | 0.45–0.60 s (101,589 /s) | 1.58–1.63 s (31,550 /s) | 5.59–6.53 s, **6.07 s** (8,244 /s) | 4.40–5.49 s, **4.57 s** (10,937 /s) | 8 % / 18 % / 74 % |

Speed-up of the whole import, medians:

| Input | Code before #170, degree 1 | #170, degree 16 (server GC) | Indexed filing, degree 1 | Indexed filing, degree 16 |
|---|---:|---:|---:|---:|
| Microsoft | 54.22 s, 1.00x | 7.28 s, 7.45x | 3.64 s, **14.9x** | 2.74 s, **19.8x** |
| EUBUCCO | 369.22 s, 1.00x | 50.87 s, 7.26x | 6.07 s, **60.8x** | 4.57 s, **80.8x** |

Analysis:
- **Converting a footprint is now 80–370x cheaper.** The convert cost (b) − (a) fell from 58.0 s to 0.73 s per
  50,000 Microsoft footprints (857 → about 68,000 /s) and from 400.3 s to 1.09 s for EUBUCCO (125 → about 46,000 /s).
  The 7x per-footprint gap between EUBUCCO and Microsoft shrank to 1.5x, so it came from the outline conversion.
- **The write is now the import.** About three quarters of a degree-1 run is the binary COPY and the run's own thread;
  the parallel conversion adds only 1.33x because conversion is now about a fifth of the run. A faster import from here
  means a faster write, not more workers.
- **The workstation GC was not re-measured.** The allocation that made workers queue on one heap was mostly the
  per-footprint outline conversion, so the server GC should matter less now; the tray keeps it.

### Filing parity — `OpenBuildingImport_FilingParity`

**File:** `Facts/OpenBuildingImport_FilingParity.cs`

Methods compared: `DiGi.GIS.PostgreSQL.Classes.OpenBuildingPostgreSQLConverter.CreateRow(…)` with
`IDictionary<int, CountyFilingGeometry>` null (filing against the rings, as before) and with
`Query.CountyFilingGeometriesByCountyId(IDictionary<int, IPolygonal2D>)`, footprint by footprint: the same county part,
or the same filtered or rejected outcome and reason. Both sides convert in parallel on 32 workers (one transformation
pair per worker); the indexed side reads the shared indexes concurrently, the way the import's workers do. Inputs and
knobs are those of `OpenBuildingImport_StageSplit`.

| Input | Footprints | Filed / out of scope / rejected | Rings (legacy) | Indexed | Mismatches |
|---|---:|---:|---:|---:|---:|
| Microsoft | 50,000 | 24,092 / 25,908 / 0 | 6.63 s | 0.14 s | **0** |
| EUBUCCO | 50,000 | 42,932 / 7,068 / 0 | 42.03 s | 0.29 s | **0** |

One run, timed once each (no warm-up) — the times show the order of magnitude, the mismatch count is the result. The
streams hold no rejection; `OpenBuildingCountyId_IndexedParity` (a short fact) covers rejected, filtered, straddling,
nested, island-inside-footprint, near-tolerance and unconvertible footprints, the indexed side again in parallel.

Re-run: `user files/DiGi.GIS.PostgreSQL_OpenBuildingStageSplit.conf` (`Passes=cd` or `Passes=d` to time only the
import), then
`$env:DIGI_TEST_MAX_DURATION='Long'; $env:DOTNET_gcServer='1'; dotnet test DiGi.GIS.PostgreSQL.xUnit -c Release --filter "FullyQualifiedName~OpenBuildingImport_StageSplit"`;
the report is `user files/reports/OpenBuildingImport_StageSplit.txt`. The parity fact runs the same way with
`--filter "FullyQualifiedName~OpenBuildingImport_FilingParity"`; its report is
`user files/reports/OpenBuildingImport_FilingParity.txt`.

## Adding a new benchmark

Checklist: `[Fact]`/`[LongFact]` under `Facts/` · sweep size as `const`/`static readonly` or a conf key · warm-up ·
agreement asserts before timing · Release, filtered to the one fact, three runs, machine spec captured · page section
updated · committed and pushed to the wiki's `master`, linked from `Home.md`.
