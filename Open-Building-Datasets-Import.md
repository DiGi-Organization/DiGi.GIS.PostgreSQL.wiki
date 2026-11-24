# Open Building Datasets Import

> **Status: skeleton.** Sections marked *pending* are filled from the pilot run of
> DiGi-Organization/DiGi.GIS.PostgreSQL#126. Nothing here describes a measured result yet.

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

*Pending:* source URLs and the register row count per dataset.

## Runbook

*Pending — written from the actual run.* Planned content:

1. Deploy the API host and the tray to the database server; verify the build stamps through `/information/version`.
2. Pre-flight on the server: input path, free disk space, the six `Import …` rows on the **Server** tab.
3. Run order, smallest first: `microsoft`, `overture`, `osm`, `ghs_obat`, `eubucco`, `dbsm`; one dataset at a time.
4. Options common to every run: `CountyIds`, `DownloadDate`, licence per dataset; `SourceObservationDate` for `osm`.
5. Re-run semantics: a run truncates the partitions in its scope first, so a failed or cancelled run is re-run as is.
6. The run report `<datasetKey>_OpenBuilding_Import_Report.txt`: release, SHA-256, scope, rows written, out of scope,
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

## Results

*Pending — filled from the evidence comment on DiGi-Organization/DiGi.GIS.PostgreSQL#126.*

| Dataset | Rows written | Out of scope | Rejections (load path / readers) | Rejections by reason (load path) | Run time | Disk use |
|---|---|---|---|---|---|---|
| `microsoft` | | | | — (report predates #172) | | |
| `overture` | | | | — (report predates #172) | | |
| `osm` | | | | | | |
| `ghs_obat` | | | | | | |
| `eubucco` | | | | | | |
| `dbsm` | | | | | | |

The last column is the per-reason tally of the run report (DiGi-Organization/DiGi.GIS.PostgreSQL#172): one entry per
`UpdateRejectionReason` the run raised, summing to the load-path rejections in the column beside it. The first two runs
were made by a build that only counted them in total, so their tally stays pending until a re-run; every later run fills
it from its own report.

Rows by `primary_source` per dataset (the data of figure R1) and the disk use per table and county partition are read
through the API only (`gis/openbuilding/datasets`, `summariesbycountyids`, `sizes`); those API figures stay aggregates.
Since DiGi-Organization/DiGi.GIS.PostgreSQL#172 the task itself accounts the load-path rejections per reason: the tally
travels on the import result (`RejectionCounts`), the run report lists it with up to the first ten sample source ids per
reason, and the import logs one closing `Information` line with it. Those sample ids are drawn from the capped sample -
the first 1000 rejections in read order - so a reason raised only after the cap shows its count with no ids beneath it;
the tally itself is complete. Rejections refused by the readers raise no `UpdateRejectionReason` and stay the single
`Refused by the readers` aggregate.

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

*Pending:* the share of rejected border footprints, from the run.

## Roll-out estimate

*Pending — from the per-partition sizes of the pilot.* Planned method: bytes per county part per dataset, extrapolated to
all 406 county parts as a minimum–maximum range (the pilot mixes large cities with rural counties), compared with the free
space measured on the database server. The decision and the follow-up issue are recorded on
DiGi-Organization/DiGi.GIS.PostgreSQL#126.
