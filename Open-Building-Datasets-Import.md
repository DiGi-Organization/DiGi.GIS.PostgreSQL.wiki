# Open Building Datasets Import

> **Status: pilot run done.** All six datasets were imported on the database server on 2026-11-24 and 2026-11-25
> (DiGi-Organization/DiGi.GIS.PostgreSQL#126); the results below are measured. Matching to BDOT10k ran on 2026-11-25
> for the five footprint datasets (DiGi-Organization/DiGi.GIS.PostgreSQL#174), see the matching section below.
> Sections marked *pending* wait for a
> later step: the rejection reasons of five datasets (a re-run on a build carrying DiGi-Organization/DiGi.GIS.PostgreSQL#172; `overture` is done) and the
> roll-out decision.

Six open building datasets imported into the **Storage** database (`gis_storage`, tablespace on its own volume, not the
Main database `gis_main`) for comparison with BDOT10k, with the release, the download and the provenance of every row
recorded (tracking issue DiGi-Organization/DiGi.GIS.PostgreSQL#121; code DiGi-Organization/DiGi.GIS.PostgreSQL#125, tray
rows DiGi-Organization/DiGi.GIS.PostgreSQL.UI#38). The tables are large, so they live on Storage; the run reads the county
parts it files against from Main once and hands them over, because no query joins the two databases
(DiGi-Organization/DiGi.GIS.PostgreSQL#168).

## Purpose and scope

The pilot imports each dataset **once**, for the whole county parts that contain the 18 T30 pilot areas of the joint
validation pilot (decision D-01-7 of paper 01). The scope is a county list, not a bounding box.

- 15 county-part ids; the task widens `krakowski` (29866) to its sibling part 29861, so the evidence covers **16 county parts**.
- A county `code` is not a key (406 parts for 380 counties), so the scope is given by part `id`.
- Every figure produced by the run describes **whole county parts**, not the T30 boxes. Outputs that use the boxes
  (DiGi-Organization/DiGi.GIS.PostgreSQL#127, #128) state whether a figure is per box or per county.

### How the scope was chosen

1. **The 18 T30 areas.** Each is a 1 x 1 km box in EPSG:2180 (DiGi-Organization/DiGi.GIS.WebAPI.UI#83). Six strata with
   three areas each: large city, suburban zone, small town, compact village, dispersed village, and an area with documented
   demolitions or rebuilding. Three regions with early orthophotos (Warszawa, Kraków, Górny Śląsk) hold one area per
   stratum, chosen with the orthophoto availability matrix and the earliest-date table (DiGi-Organization/DiGi.GIS#17), so
   that paper 03 has early epochs (8 to 25 epochs per area, earliest imagery 1958 to 2004). The Warszawa region has no
   dispersed-village area; P18 (Lubelskie) takes that place.
2. **From areas to counties (decision D-01-7, 2026-11-06).** The import takes one scope per run and clears the partitions
   of that scope, so the scope is the whole county parts that contain the areas, not the boxes.

The areas are listed in `data/Pilotaz_T30_obszary.tsv` of the publication project (area id, stratum, box, county id).

| Region | County part id | County | T30 areas |
|---|---|---|---|
| Warszawa | 55417 | m. st. Warszawa | P01 large city, P05 demolitions |
| Warszawa | 48500 | piaseczyński | P02 suburban zone |
| Warszawa | 55077 | żyrardowski | P03 small town |
| Warszawa | 49773 | pruszkowski | P04 compact village |
| Kraków | 42348 | Kraków | P06 large city, P11 demolitions |
| Kraków | 29866 (+ sibling part 29861) | krakowski | P07 suburban zone |
| Kraków | 38194 | proszowicki | P08 small town, P09 compact village |
| Kraków | 34127 | nowosądecki | P10 dispersed village |
| Górny Śląsk | 80146 | m. Katowice | P12 large city |
| Górny Śląsk | 77716 | mikołowski | P13 suburban zone |
| Górny Śląsk | 78635 | zawierciański | P14 small town |
| Górny Śląsk | 77775 | myszkowski | P15 compact village |
| Górny Śląsk | 77124 | kłobucki | P16 dispersed village |
| Górny Śląsk | 79909 | m. Bytom | P17 demolitions |
| Lubelskie | 14305 | łukowski | P18 dispersed village |

The sample is chosen on purpose, not drawn at random: it covers four regions with good early imagery. It serves the
validation of the comparison method and says nothing about national coverage. The five EUBUCCO files (`PL91`, `PL92`,
`PL21`, `PL22`, `PL81`) are the regions of these areas.

## Pinned releases

| Dataset key | Release | Source file(s) | Licence | Table |
|---|---|---|---|---|
| `microsoft` | `2026-02-03` (catalog last modified 2026-02-25) | 26 level-9 `quadkey=<digits>/part-….csv.gz` files | `CDLA-Permissive-2.0` | `microsoft_building_2d` |
| `overture` | `2026-10-21.0` | GeoParquet bbox extract of the pilot counties' envelopes, de-duplicated on `id` | `ODbL-1.0` | `overture_building_2d` |
| `osm` | `poland-261106` (Geofabrik, replication timestamp `2026-11-06T21:21:21Z`) | `poland-261106.osm.pbf` | `ODbL-1.0` | `osm_building_2d` |
| `ghs_obat` | `R2024A` | the GeoPackage only, never the CSV | `CC-BY-4.0` | `ghs_obat_building` |
| `eubucco` | `v0.2` | `PL21`, `PL22`, `PL81`, `PL91`, `PL92` `.gpkg` (EPSG:3035) | `ODbL-1.0` | `eubucco_building_2d` |
| `dbsm` | `R2025` | `dbsm-poland-R2025.gpkg` (EPSG:3035) | `ODbL-1.0` | `dbsm_building_2d` |

Download date of every file: 2026-11-07. URL, download time, `Last-Modified`, size and SHA-256 of all 43 files are in the
download manifest; the task computes the SHA-256 again from the source files at run time and stores it in the register
(`building_dataset`).

Corrections to the originally pinned values: the Microsoft `dataset-links.csv` 2026-08-13 does not exist (the data release
is `2026-02-03`); EUBUCCO v0.2 is taken from `s3.eubucco.com`, because the Zenodo DOI holds v0.1 only.

What the register (`building_dataset`) holds after the pilot, read through `GET gis/openbuilding/datasets`:

| Register id | Dataset key | Version | Rows | Source URL (register) | Observation date (register) | SHA-256 |
|---|---|---|---|---|---|---|
| 1 | `microsoft` | `2026-02-03` | 1,188,729 | `https://minedbuildings.z5.web.core.windows.net/global-buildings/2026-02-03/global-buildings.geojsonl/RegionName=Poland/` (since the re-import of 2026-11-26) | empty | 26 lines, one per file |
| 2 | `overture` | `2026-10-21.0` | 1,545,878 | empty | `2026-10-21` | 1 |
| 3 | `osm` | `poland-261106` | 1,284,307 | `https://download.geofabrik.de/europe/poland-latest.osm.pbf` | `2026-11-06T21:21:21Z` | 1 |
| 4 | `ghs_obat` | `R2024A` | 1,557,860 | the GeoPackage zip on `jeodpp.jrc.ec.europa.eu` (see the manifest) | empty | 1 |
| 5 | `eubucco` | `v0.2` | 1,507,836 | `https://s3.eubucco.com/eubucco/v0.2/buildings/gpkg/` | empty | 5 lines, one per file |
| 6 | `dbsm` | `R2025` | 1,538,007 | `https://jeodpp.jrc.ec.europa.eu/ftp/jrc-opendata/DBSM/DBSM_Europe_R2025/per-country/dbsm-poland-R2025.gpkg` | empty | 1 |

The first two runs were started without a source URL. The `microsoft` row got its URL when the release was re-imported
on 2026-11-26 (DiGi-Organization/DiGi.GIS.PostgreSQL#171; rows, hashes and counts unchanged); the `overture` row still has
none, and its URL is pinned here and in the download manifest instead. Overture: `s3://overturemaps-us-west-2/release/2026-10-21.0/theme=buildings/type=building/*`, cut by a DuckDB bounding-box
extract. The Microsoft register lines carry the file name only, and the same part names recur in several quadkey folders,
so a line is told apart by its hash, not by its name. Every release has exactly one register row; a re-run replaces it.

## Runbook

Written from the pilot run of 2026-11-24 and 2026-11-25. The settings of every run (files, version, licence, URL,
observation date) are in `OpenBuilding_Import_Settings.md` beside the run reports on the server.

1. Deploy the API host and the tray to the database server; verify the build stamps through `/information/version`.
   Do not redeploy while a run is open: the run is one transaction, and an interrupted run rolls back completely.
2. Pre-flight on the server: input path, free disk space (the Storage volume held more than 5 TB), the six `Import …`
   rows on the **Server** tab. The tray sees the input as drive `F:` (`F:\Data\GIS\Input\<dataset>\<release>\`).
3. Run order, smallest first: `microsoft`, `overture`, `osm`, `ghs_obat`, `eubucco`, `dbsm`; one dataset at a time. This was
   the order of the pilot.
4. Options common to every run: `CountyIds` (the 15 ids above, widened to 16 parts), `DownloadDate` 2026-11-07, licence
   per dataset; `SourceObservationDate` for `osm` (and `overture`, from the release date). Release files that come as a
   tree or as several files are added with **Add folder** (`microsoft`: 26 files; `eubucco`: 5 files); `ghs_obat` takes
   the GeoPackage only, never the CSV beside it, because the two hold the same rows. The options window can save all of
   this with **Export settings...** and fill it again with **Import settings...** (DiGi-Organization/DiGi.GIS.PostgreSQL.UI#58,
   a JSON file per dataset, SHA-256 left out); after an import, check the county parts and the file count before OK.
5. Re-run semantics: a run truncates the partitions in its scope first, so a failed or cancelled run is re-run as is.
   The register row appears only when the transaction starts, after the SHA-256 of the source files has been computed
   (6 to 11 minutes for 0.4 to 11 GB in the pilot); until the commit nothing about the run is visible through the API,
   and `gis/openbuilding/sizes` of that dataset answers 503 while the `TRUNCATE` holds its lock.
6. The run report `OpenBuilding_Import_Report_<datasetKey>.txt`, written beside the tray's logs: release, SHA-256, scope, rows written, out of scope,
   rejections (load path and readers) broken down per reason - one indented line per `UpdateRejectionReason` in enum order
   with zeros omitted, each followed by up to the first ten sample source ids of that reason, so a rejected footprint can be
   looked up in the source file (DiGi-Organization/DiGi.GIS.PostgreSQL#172) - register row id.
7. Reading a run while it is open (DiGi-Organization/DiGi.GIS.PostgreSQL#169): for a tray running a build that carries
   #169, the import logs one `Information` line every 1,000,000 footprints read **or** 5 minutes, whichever comes
   first, in the shape
   `ImportAsync: <datasetKey>/<version> - <ReadCount> read, <KeptCount> kept (<RowCount> written), <FilteredCount> out of scope, <RejectionCount> rejected, <path of file> (<SourceIndex> of <SourceCount>), <ElapsedSeconds> s elapsed, <ReadPerSecond> footprints/s`.
   * `read = kept + out of scope + rejected` on every line: `kept` is what the run filed (written plus still buffered),
     `written` is only what the buffer has already pushed through `COPY` — it flushes every 100,000 kept rows, so
     `written` trails `kept` and never runs ahead of it.
   * the file is the one being read now, 1-based, of the run's source files; `(starting) (0 of 0)` is what a line
     would show before the first file starts.
   * `footprints/s` is the average over the run so far. Two lines in a row say whether the run is alive and how fast
     it moves — `pg_stat_activity` is no longer needed to answer "is it still running?".
   * the closing line
     `Open building import of … finished: <ReadCount> read, <RowCount> rows stored, <FilteredCount> out of scope, <RejectionCount> rejected, over <n> county parts`
     repeats the same counters, so it equals the last progress line plus everything read after it.
   * the rejection tally line (DiGi-Organization/DiGi.GIS.PostgreSQL#172) follows the closing line as one more
     `Information` line
     `Open building import of <datasetKey>/<version> rejected before the database by reason: <reason>: <count>, …`
     - the reasons in enum order, zeros omitted, the counts summing to the `rejected` figure above; no such line when
     nothing was rejected. The closing line, the progress line and their counters are unchanged; a run started before the
     build carrying #172 logs neither this line nor the breakdown in its report.
   * a run started before the build carrying #169 logs only its start and its closing line; nothing about what is
     written changes either way.
8. Files left unread (DiGi-Organization/DiGi.GIS.PostgreSQL#170, option `SkipSourcesOutOfScope`, on by default): before
   anything is truncated the task asks every source file for its own extent and leaves unread the files that cannot
   reach the scope.
   * the extent is what the file states without being read row by row: the tile of a Microsoft `quadkey=<digits>`
     folder, the root of a GeoPackage R-tree (only while `gpkg_extensions` registers `gpkg_rtree_index` for that very
     column; the informative `gpkg_contents` extent is never used), the `bbox` a GeoParquet column declares. CSV and PBF
     state none and are always read; so is any file whose extent cannot be read or reprojected.
   * the extent is reprojected to EPSG:2180 (sampled along its edges) and compared with the stored envelope of every
     county part in scope (or the scope box), grown by 1000 m - a building filed under a tile may reach beyond its edge.
   * the rows stored are the same either way. The footprints of a file left unread are counted nowhere: `out of scope`
     and `rejected` then describe only the files read, so a border tile's rejections disappear with it.
   * the start line says `from <read> of <all> file(s)`, a separate line lists the files left unread, and so do the
     register row (`building_dataset.skipped_file_names`, relative to the folder the release's files share), the run
     report and the task's `SkippedSourcePaths`. The release's `file_name` and `sha256` still describe the whole release.
   * for an audit run that reads every file, clear the option in the dialog.
9. Parallel conversion (DiGi-Organization/DiGi.GIS.PostgreSQL#170, option `MaxDegreeOfParallelism`, default `0` = half the
   processors, `1` = one thread): the stream is read in batches of 2,000 footprints, each batch is reprojected, filed
   and serialized by a worker, and the batches are consumed strictly in read order by the run's own thread, which alone
   counts, logs, buffers and writes the `COPY` on the run's one connection and transaction. A run therefore stores,
   counts, samples rejections and logs the same at any degree; at most twice the degree of batches are held at once. A
   failing worker fails the run and a stop cancels the workers; either way nothing is committed.
   **Use the default `0`** (8 workers on the database server, 16 logical processors). It was never slower than `1` on
   the server, and the memory stays well within the host (see **Production re-import of `microsoft`** below).

## Results

Measured on the database server on 2026-11-24 and 2026-11-25 for the 16 county parts. Rows, out of scope, rejections and
run time are from the run reports; disk use is the sum of `gis/openbuilding/sizes` (tables with their indexes).
The run time is the report's *Started* to *Finished*, so it includes the SHA-256 of the source files and the setup
before the transaction (6 to 11 minutes).

| Dataset | Rows written | Out of scope | Rejections (load path / readers) | Rejections by reason (load path) | Run time | Disk use |
|---|---|---|---|---|---|---|
| `microsoft` | 1,188,729 | 4,085,371 | 441 / 0 | County Unresolved 441 (re-import of 2026-11-26) | 8 h 0 min (one conversion thread, build before #170) | 1.79 GB, 16 parts |
| `overture` | 1,545,878 | 2,692,722 | 53,360 / 0 | County Unresolved 53,360 (re-run of 2026-11-25) | 18 min (re-run 17 min) | 2.98 GB, 16 parts |
| `osm` | 1,284,307 | 16,434,737 | 102,821 / 340 | — (report predates #172) | 58 min | 2.45 GB, 16 parts |
| `ghs_obat` | 1,557,860 | 21,092,126 | 28 / 0 | — (report predates #172) | 18 min | 1.42 GB, one table |
| `eubucco` | 1,507,836 | 7,192,977 | 419 / 0 | — (report predates #172) | 26 min | 2.93 GB, 16 parts |
| `dbsm` | 1,538,007 | 21,042,868 | 36 / 0 | — (report predates #172) | 58 min | 3.23 GB, 16 parts |
| **All six** | **8,622,617** | | | | | **14.80 GB** |

Footprints read, the share kept, and the rate of the import phase (from the transaction start to the finish; the
`microsoft` figure is the whole run, on a build without the parallel conversion):

| Dataset | Footprints read | Kept | Import phase | Footprints per second |
|---|---|---|---|---|
| `microsoft` | 5,274,541 | 22.5 % | 7 h 54 min (re-import of 2026-11-26: 6 min 32 s to 20 min 16 s, see below) | about 185 (re-import: 4,300 to 13,500) |
| `overture` | 4,291,960 | 36.0 % | 7 min 41 s | about 9,300 |
| `osm` | 17,821,865 | 7.2 % | 51 min | about 5,800 |
| `ghs_obat` | 22,650,014 | 6.9 % | 11 min 32 s | about 32,700 |
| `eubucco` | 8,701,232 | 17.3 % | 18 min 34 s | about 7,800 |
| `dbsm` | 22,580,911 | 6.8 % | 47 min | about 8,000 |

Rejection rates, rejections over footprints read: `microsoft` 0.008 %, `overture` 1.24 %, `osm` 0.58 % (and 340 refused by
the reader), `ghs_obat` 0.0001 %, `eubucco` 0.005 %, `dbsm` 0.0002 %.

The last column of the results table is the per-reason tally of the run report (DiGi-Organization/DiGi.GIS.PostgreSQL#172):
one entry per `UpdateRejectionReason` the run raised, summing to the load-path rejections in the column beside it. All
six pilot runs were made by builds that counted the rejections only in total. `overture` was re-run on 2026-11-25 with
a build carrying #172 (09:06 to 09:22, 16 min 49 s): it wrote 1,545,878 rows, left 2,692,722 out of scope and rejected
53,360, the same three totals as the first run, so the conversion is repeatable at the default degree of parallelism; and
**all 53,360 rejections are `County Unresolved`**, none is a geometry rejection. The `microsoft` re-import of 2026-11-26
gives the same: all 441 are `County Unresolved`. The tallies of the other four datasets are pending a re-run, which for
`osm`, the other dataset with a high rate, takes about 58 minutes.

Rows by `primary_source` per dataset (the data of figure R1) and the disk use per table and county partition are read
through the API only (`gis/openbuilding/datasets`, `summariesbycountyids`, `sizes`); those API figures stay aggregates.
Since DiGi-Organization/DiGi.GIS.PostgreSQL#172 the task itself accounts the load-path rejections per reason: the tally
travels on the import result (`RejectionCounts`), the run report lists it with up to the first ten sample source ids per
reason, and the import logs one closing `Information` line with it. Those sample ids are drawn from the capped sample -
the first 1000 rejections in read order - so a reason raised only after the cap shows its count with no ids beneath it;
the tally itself is complete. Rejections refused by the readers raise no `UpdateRejectionReason` and stay the single
`Refused by the readers` aggregate.

### Production re-import of `microsoft`

2026-11-26, DiGi-Organization/DiGi.GIS.PostgreSQL#171: the same release, files and 16 county parts as the pilot, on the
database server (AMD Ryzen 7 5825U, 16 logical processors, 32 GB), with a build carrying the parallel conversion and the
indexed county filing of DiGi-Organization/DiGi.GIS.PostgreSQL#170 and `SkipSourcesOutOfScope` on. The time is the log's
start line to its closing line, so unlike the table above it leaves out the dialog and the SHA-256; on that interval the
pilot run took 28,444 s.

| Run | Degree | GC | Time | Footprints per second | Peak working set | Working set after | Lowest free memory |
|---|---|---|---|---|---|---|---|
| pilot (2026-11-24) | 1 | server, build before #170 | 7 h 54 min | about 185 | | | |
| 1 | `0` (8) | server | 17 min 19 s | about 5,080 | 8.8 GB | 7.2 GB | 16.4 GB |
| 2 | `1` | server | 20 min 16 s | about 4,340 | 6.5 GB | 6.2 GB | 18.9 GB |
| 3b | `0` (8) | server | 6 min 32 s | about 13,470 | 8.3 GB | 7.5 GB | 17.6 GB |
| 4 | `0` (8) | workstation | 17 min 4 s | about 5,150 | 9.3 GB | 7.5 GB | 16.3 GB |

- Every run stored the same 1,188,729 rows per county part as the pilot, left 4,085,371 out of scope and rejected 441,
  with the same 26 SHA-256 lines; the re-match afterwards reproduced the stored match summaries (see **The production
  run** under matching).
- **The time varies between runs with the same settings**: runs 1 and 3b differ 2.65x. The slow runs keep about 3 of 16
  processors busy and the disks nearly idle; run 3b kept about 70 % busy. The cause is not established. One run per
  setting therefore does not decide degree `0` against `1` or the server GC against the workstation GC; the tray keeps
  the server GC.
- Idle, the tray holds 130 to 210 MB. After an import it keeps 6 to 7.5 GB until it is restarted; at least 16 GB stayed
  free throughout.
- A run 3 with one county part left unselected is not in the table. Its scope error is why the options window now saves
  and loads its settings (runbook item 4).

## Matching to BDOT10k

The footprints of the five footprint datasets are matched to BDOT10k `building_2d` and stored as links in
`building_dataset_match` on Storage (rule and code DiGi-Organization/DiGi.GIS.PostgreSQL#127, tray row
DiGi-Organization/DiGi.GIS.PostgreSQL.UI#57, E4 reads DiGi-Organization/DiGi.GIS.WebAPI#108, production run
DiGi-Organization/DiGi.GIS.PostgreSQL#174).

### The rule

Agreed with the paper 01 co-author on 2026-11-25 and implemented as written (`Query.OpenBuildingMatches`,
DiGi.GIS.PostgreSQL `6a5d9f8`; the full agreed text is `## Matching rule` in #127). Every threshold is a parameter
(`OpenBuildingMatchParameters`), so changing a value needs no code; the structural choices marked *(G…)* would.
The steps, in order:

1. **Candidates.** A dataset footprint *d* and a BDOT10k footprint *b* are candidates when their envelopes intersect
   (an STR tree over the BDOT10k envelopes).
2. **Edges (G1).** A candidate pair is joined when `area(d ∩ b) > 0` and
   `area(d ∩ b) / min(area(d), area(b)) ≥ MinOverlapShare` (default **0.3**; sensitivity 0.1 and 0.5 - 0.5 is the
   per-object overlap of the ISPRS urban object detection benchmark, Rottensteiner et al., 2014; lower thresholds
   absorb small misalignments better, Huber et al., 2026).
3. **Centroid distance (G3).** A measure only by default. With `MaxCentroidDistance > 0` (default **0** = off) a
   non-overlapping pair whose centroids are that close is also joined - a sensitivity variant for shifted traces,
   run at **10 m** (rural OSM outlines are shifted by up to 9 m, Vargas-Muñoz et al., 2019).
4. **Classes** - the connected components of the edges:
   - 1 *d* + 1 *b*: **one-to-one** when IoU ≥ `IoUThreshold` (default **0.5**); below it **one-to-one weak** *(G2)* -
     counted as matched for completeness, excluded from the geometry measures;
   - 1 *d* + n *b*: **one-to-many** (the dataset merges buildings the register keeps apart); n *d* + 1 *b*:
     **many-to-one** (the dataset splits a building the register keeps whole); n *d* + m *b*: **many-to-many**;
   - a lone *b*: **omission**; a lone *d*: **commission**.
   The classes are stored as explicit integers in `building_dataset_match.match_class` (1:1 = 1, 1:1 weak = 2,
   1:n = 3, n:1 = 4, n:m = 5, omission = 6, commission = 7, excluded = 8) and are never renumbered.
5. **Minimum area (G4).** Footprints below `MinArea` (default **0** m²; sensitivity 10, 25 and **50** m² - 50 m² is
   where the benchmark finds detection reliable) are left out on both sides and stored as **excluded**, so the
   snapshot still accounts for them.
6. **Unusable geometry.** An invalid ring is repaired (NTS `GeometryFixer`) and counted as repaired; a footprint with
   no usable polygon is counted as rejected and is never an omission or a commission.
7. **County boundaries and ownership.** The run works per county group (every sibling part of a code) and reads both
   sides `BoundaryMargin` (default **100 m**) beyond the group's envelope. A component belongs to the county part of
   its smallest BDOT10k key (county id, then reference, ordinal), or of its smallest dataset key when it has no
   BDOT10k member; only the owning group stores it, so nothing is counted twice. Components touching the edge of the
   read window are counted per group (`MarginReachCount`) - a non-zero count says the margin should grow.
8. **Measures per pair** (every edge row): IoU, area ratio `area(d)/area(b)`, centroid distance, dx/dy (centroid of
   *d* − centroid of *b*). The aggregates use the **one-to-one** rows only: mean / median / p10 IoU, median area ratio,
   median centroid distance, mean and median dx/dy - the systematic offset where the ETRS89 vs WGS84 residual of
   DiGi-Organization/DiGi.GIS#21 is reported. Also reported: RMS of dx, dy and of the centroid distance (RMSXY);
   object-level **completeness** (1 − omission rate), **correctness** (1 − commission rate) and **quality**
   C·R / (C + R − C·R) (ISPRS); **area-based** completeness and correctness from the covered area every link row
   stores; and omission and commission per **size class** (< 10, 10–50, ≥ 50 m²), reported rather than excluded.
9. **Box scope (G6).** A component is in a box when its representative point - the centroid of its owning footprint -
   lies in the box (boundary included), so a component is counted whole or not at all and two adjacent boxes never
   share one.
10. **Per primary source (G7).** Per-source rows carry the dataset-side figures only. An omission is a BDOT10k
    footprint no dataset footprint reached, so it has no source: omission count and rate are on the dataset's total
    row only; BDOT-side figures are null (unknown, never zero) on per-source rows.
11. **Snapshot (G5).** One stored snapshot per (dataset, county part), replaced per county group by a `DELETE`
    filtered by dataset (never `TRUNCATE` - every dataset shares a county's partition). A sensitivity run uses
    `Persist = false`: it returns its summaries and writes nothing. Re-importing a dataset deletes its links in the
    import's own transaction.

### The parameters

| Parameter | Default | Sensitivity (paper 01 §4.9) | What it does |
|---|---|---|---|
| `IoUThreshold` | 0.5 | 0.4, 0.6 | splits one-to-one from one-to-one weak (step 4) |
| `MinOverlapShare` | 0.3 | 0.1, 0.5 | the overlap share of the smaller footprint an edge needs (step 2) |
| `MinArea` | 0 m² | 10, 25, 50 | footprints below it are excluded on both sides (step 5) |
| `MaxCentroidDistance` | 0 m (off) | 10 m variant | joins non-overlapping pairs by centroid distance (step 3) |
| `BoundaryMargin` | 100 m | escalated only if `MarginReachCount > 0` | how far beyond the county group footprints are read (step 7) |

The production run used exactly these defaults; the eight sensitivity runs (see **Sensitivity runs** below) vary one
parameter at a time with **Store links** unchecked, so the stored snapshot stays the one the paper cites.

### The production run

2026-11-25, the 16 county parts, one dataset at a time, smallest first, links stored; deploy stamps, pre-flight counts
and the per-T30-area E4 evidence are on #174:

| Dataset | Run time | Link rows | Failed groups | Margin components | Omission | Commission | 1:1 | 1:1 weak | 1:n | n:1 | n:m | Median IoU | Mean dx | Mean dy |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `microsoft` | 8 m 43 s | 1,533,700 | 0 | 0 | 0.1383 | 0.3526 | 375,603 | 230,580 | 111,962 | 18,097 | 5,673 | 0.6821 | 0.0884 | 0.1446 |
| `osm` | 6 m 10 s | 1,341,614 | 0 | 0 | 0.0226 | 0.1565 | 943,150 | 26,998 | 24,446 | 32,580 | 1,694 | 0.9913 | 0.0045 | 0.0074 |
| `eubucco` | 6 m 18 s | 1,547,176 | 0 | 0 | 0.0230 | 0.2928 | 1,000,756 | 19,728 | 10,486 | 14,324 | 1,527 | 0.9886 | 0.0068 | -0.0017 |
| `dbsm` | 6 m 17 s | 1,577,053 | 0 | 0 | 0.0226 | 0.3060 | 1,000,379 | 19,671 | 10,544 | 14,981 | 1,538 | 0.9973 | 0.0072 | -0.0008 |
| `overture` | 8 m 37 s | 1,599,799 | 0 | 0 | 0.0193 | 0.2965 | 944,287 | 28,474 | 24,519 | 33,234 | 1,744 | 0.9913 | 0.0049 | 0.0077 |
| **All five** | **35 m 55 s** | **7,599,342** | **0** | **0** | | | | | | | | | | |

### Sensitivity runs

Eight variants of paper 01 section 4.9, one parameter at a time, each over all five datasets and the 16 county parts,
with **Store links** unchecked (`Persist = false`), so the stored snapshot above stays the one the paper cites. Six ran
on 2026-11-25 and 2026-11-26 under #174; `MinArea` 50 m² (2026-11-26, 21:30 to 21:50) and `MaxCentroidDistance` 10 m
(2026-11-27, 07:47 to 08:10) ran after it closed, from settings files loaded through the window's **Import settings**
(DiGi-Organization/DiGi.GIS.PostgreSQL.UI#60). `FailedGroupCount` and `MarginReachCount` were 0 in every group of
every run. Totals per variant and the per-dataset figures of the last two are on #174.

Omission rate / commission rate against BDOT10k (the `IoUThreshold` variants leave both unchanged):

| Variant | `microsoft` | `osm` | `eubucco` | `dbsm` | `overture` |
|---|---|---|---|---|---|
| stored (defaults) | 0.1383 / 0.3526 | 0.0226 / 0.1565 | 0.0230 / 0.2928 | 0.0226 / 0.3060 | 0.0193 / 0.2965 |
| `MinOverlapShare` 0.1 | 0.1083 / 0.3263 | 0.0204 / 0.1545 | 0.0208 / 0.2909 | 0.0202 / 0.3039 | 0.0169 / 0.2942 |
| `MinOverlapShare` 0.5 | 0.2000 / 0.4030 | 0.0255 / 0.1590 | 0.0257 / 0.2950 | 0.0255 / 0.3084 | 0.0227 / 0.2991 |
| `MinArea` 10 m² | 0.1389 / 0.3366 | 0.0227 / 0.1448 | 0.0231 / 0.2752 | 0.0226 / 0.2883 | 0.0194 / 0.2891 |
| `MinArea` 25 m² | 0.1440 / 0.2371 | 0.0262 / 0.1016 | 0.0237 / 0.1800 | 0.0234 / 0.1880 | 0.0232 / 0.1926 |
| `MinArea` 50 m² | 0.1424 / 0.1475 | 0.0326 / 0.0618 | 0.0273 / 0.0917 | 0.0277 / 0.0944 | 0.0303 / 0.0972 |
| `MaxCentroidDistance` 10 m | 0.1299 / 0.3244 | 0.0211 / 0.1394 | 0.0199 / 0.2751 | 0.0203 / 0.2783 | 0.0176 / 0.2698 |

- **`IoUThreshold` 0.4 / 0.6** only moves pairs between one-to-one and one-to-one weak; the sum stays and every other
  class is unchanged (`microsoft` one-to-one 456,672 / 375,603 / 283,102 at 0.4 / 0.5 / 0.6).
- **`MinOverlapShare` 0.1 / 0.5** changes the edges and so everything. For `microsoft` omission moves by -3.0 / +6.2
  points and commission by -2.6 / +5.0; for the other four datasets both move by less than 0.6 points.
  Many-to-many grows 2.8 to 4.2 times at 0.1 and falls to 26 to 43 % of the stored count at 0.5.
- **`MinArea`** (both sides): commission falls by 0.7 to 1.8 points at 10 m², by 5.5 to 11.8 at 25 m² (5.5 for `osm`,
  10.4 to 11.8 for the others) and by 9.5 to 21.2 at 50 m², while omission rises by at most 0.1, 0.6 and 1.1 points -
  much of what the datasets hold beyond BDOT10k is under 50 m².
- **`MaxCentroidDistance` 10 m** lowers omission by 0.2 to 0.8 points and commission by 1.7 to 2.8, but the extra edge
  joins neighbouring buildings into large components: many-to-many grows 30 to 41 times (3.3 times for `microsoft`,
  for example `dbsm` 1,538 → 63,693) and 5 to 17 % of the one-to-one pairs are lost. The rule keeps the centroid
  distance as a measure only.

### Notes on the figures

- `FailedGroupCount` 0 and `MarginReachCount` 0 on every group of every run: the 100 m boundary margin was never
  reached, so no escalation was needed and no summary changed after the fact.
- The largest group was krakowski (29866 plus its sibling part 29861) in every run; the per-group dataset counts sum to
  the register `RowCount` of each dataset exactly (cross-checked against `gis/openbuilding/datasets`).
- The geometry measures (IoU, dx, dy) are over the one-to-one rows only, the weak ones left out. The offsets dx/dy
  include the ETRS89 versus WGS84 residual (DiGi-Organization/DiGi.GIS#21, about 0.9 m, not corrected at import) -
  see **Limits 2** below.
- Read the agreement per `primary_source`, never in total: EUBUCCO's `register` source is BDOT10k-derived and its
  agreement is high by construction - see **Limits 1**. ODbL-derived geometry stays ODbL and only aggregates are
  published - see **Limits 6**.
- Every link row carries the rule parameters and `ComputedAt`: a BDOT10k re-import on Main does not invalidate the
  links on Storage, and `ComputedAt` on a summary row dates the snapshot that produced it.
- `microsoft` was re-matched on 2026-11-26 after its re-import (DiGi-Organization/DiGi.GIS.PostgreSQL#171), with the
  same parameters: 1,533,700 link rows in 5 min 32 s, and the summaries of the 16 county parts and the 18 T30 areas equal
  the ones above (3,114 values, differences at most 1.6e-15). Only `ComputedAt` changed, to 2026-11-26 16:34 to 16:38 UTC.
- The figures per T30 area (box scope, E4 `gis/openbuilding/matchsummary`) are posted on #174; the sensitivity runs
  are summarised above under **Sensitivity runs**.

## Limits

1. **The datasets are not independent.** `geometry_source` in EUBUCCO v0.2 for the five Polish NUTS-2 regions is 64–71 %
   `gov-poland` (Budynki3D GUGiK, derived from BDOT10k), 20–22 % `msft` and 9–14 % `osm`. Comparing EUBUCCO with BDOT10k is
   therefore partly circular, and EUBUCCO overlaps the Microsoft and OSM imports. DBSM is derived from EUBUCCO, OSM and
   Microsoft; Overture takes OSM first. Agreement between datasets is not evidence of correctness.
2. **Datum.** Sources in EPSG:4326 are treated as ETRS89 with no datum shift (DiGi-Organization/DiGi.GIS#21); the offset is
   measured in DiGi-Organization/DiGi.GIS.PostgreSQL#127.
3. **Missing temporal metadata.** Only OSM carries an observation timestamp (the PBF replication timestamp); GHS-OBAT
   describes epoch 2020. The other datasets carry a release date, not a date of observation.
4. **GHS-OBAT identifiers** are Overture 2024-07-22.0 ids and do not join Overture 2026-10-21.0 (UUIDs).
5. **County resolution.** A footprint outside every county part is rejected, so the border buffer of the Geofabrik extract
   does not enter the tables.
6. **Licences.** ODbL share-alike applies to derived data (`osm`, `overture`, `eubucco`, `dbsm`); Microsoft is
   `CDLA-Permissive-2.0` and GHS-OBAT `CC-BY-4.0` (DiGi-Organization/DiGi.Maintenance#18); only aggregates are published.
7. **Scope.** Whole county parts, not the T30 boxes (see above).

8. **Rejections are footprints that fall in no county part, not bad geometry** (measured for `overture`). `overture` (1.24 %)
   and `osm` (0.58 %) reject far more footprints than the others (0.0001 % to 0.008 %). The `overture` re-run shows all
   53,360 as `County Unresolved`: the footprint was reprojected and then lies in no county part. The ten sample ids of
   that run are one cluster at about 20.85 E, 49.34 N, near the Slovak border. The pattern fits the extent of the files:
   the Overture file is a bounding-box extract that reaches across the border, and the Geofabrik extract carries a border
   buffer, while the national `ghs_obat`, `eubucco` and `dbsm` files and the `RegionName=Poland` Microsoft release have
   almost no foreign footprints. That the rejected footprints are foreign (or lie on a generalised county boundary) is
   likely but **not verified** beyond the ten samples; the per-reason tally of `osm` is pending.
9. **The Overture file was cut by a bounding box**, not by county: 63 % of its footprints are out of scope. The
   out-of-scope figure of `overture` therefore says nothing about quality.

## Roll-out estimate

*The decision and the follow-up issue are recorded on DiGi-Organization/DiGi.GIS.PostgreSQL#126; this is the measured
basis.*

The pilot tables hold 8.62 million rows in 14.80 GB with their indexes. The size of a row hardly depends on the county,
it depends on the attributes a dataset carries, so the estimate multiplies the bytes per row of each dataset by the
number of rows a nationwide run would store:

| Dataset | Bytes per row | Rows read from the nationwide file | Estimate for all 406 county parts |
|---|---|---|---|
| `microsoft` | 1,506 | 5,274,541 (the whole `RegionName=Poland` release) | about 7.9 GB |
| `osm` | 1,908 | 17,821,865 (the Geofabrik Poland extract) | about 34 GB |
| `ghs_obat` | 910 | 22,650,014 (the whole Polish GeoPackage) | about 20.6 GB |
| `dbsm` | 2,101 | 22,580,911 (the whole Polish GeoPackage) | about 47.5 GB |
| `overture` | 1,926 | not read nationwide (the file is a pilot extract) | pending a national row count |
| `eubucco` | 1,942 | not read nationwide (five NUTS-2 regions; the files of the others are not downloaded) | pending a national row count |

The four datasets with a nationwide file come to about 110 GB, 2 % of the more than 5 TB the Storage volume held at the
pre-flight. The figure is an upper bound on the rows (it counts rows rejected or outside every county part, such as the
Geofabrik border buffer) and a lower bound on the size where a nationwide set holds more attribute-rich rows than the
pilot. Not measured: the run time when a run keeps every row instead of 7 to 36 %, because the writing then dominates the
reading.
