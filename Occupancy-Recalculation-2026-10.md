The occupancy remainder draw changed in October 2026 (DiGi.GIS#13). This page records the national re-run that followed (DiGi.GIS.PostgreSQL#108) so that later work can cite the figures.

## What changed

* The remainder is drawn over **every** building of a subdivision (`random.Next(n)`), not over all but the last.
* Buildings are ordered by `Reference` before the seeded draw (`Query.Building2DOccupancies`), so the result no longer depends on storage order.
* Subdivision figures are unchanged. Per-building occupancies change wherever a subdivision has at least two buildings and a non-zero remainder.

## Runs

| Step | Where | Result |
|---|---|---|
| Deploy `DiGi.GIS` 0.8.8, `DiGi.GIS.PostgreSQL` 0.8.11, `DiGi.GIS.WebAPI` 0.8.9 | database server | 2026-10-27 |
| Before snapshot | `occupancydata/building2d/snapshotbycountyid` | 2026-10-27 19:20 UTC |
| Update occupancy from database (all counties) | tray application | finished 2026-10-27, after snapshot 20:09 UTC |
| Update building data, `Occupancy` only | tray application | 2026-10-28 07:13 to 14:00 (6 h 47 min) |
| Reproducibility re-run of county part 57692 | tray application | 2026-10-28 |

The building data run covered 100 354 subdivisions and all 406 county parts and wrote 15 822 187 rows: 98 916 subdivisions, 970 unassigned buildings and 130 cross-county buildings, with 0 failed, 0 skipped and 0 update types unfulfilled.

## Before and after, national

| | Before | After |
|---|---|---|
| County parts with occupancy rows | 391 | 391 |
| Occupancy rows | 7 380 388 | 7 380 388 |
| Occupancy sum | 36 066 024 | 36 065 163 |
| Figured subdivisions (n >= 2 buildings) | 93 072 | 93 072 |

* Row counts and figured-subdivision counts are identical in every county part.
* The `(reference, occupancy)` checksum changed in 388 of 391 county parts. The three that did not (75348, 80374, 97360) hold 1, 2 and 1 rows.
* The number and distribution of **changed buildings were not captured**: no per-building values were saved before the run, and the checksum only says which county parts changed. The figure cannot be reconstructed from the stored data.

## The county sum is not conserved, by design

The occupancy sum differs in 359 of 391 county parts and is 861 lower nationally (0.0024 %). A subdivision that contains figured child subdivisions spreads its figure over all buildings inside it, but only the buildings outside the figured children keep that share. The retained part of such a container figure moves when the draw changes. Leaf subdivisions do conserve their figure exactly.

Checked per subdivision with `occupancydata/building2d/subdivisionsnapshotbycountyid`, where a leaf is a subdivision with no other subdivision of the same municipality whose bounding box lies within it (an over-approximation of nesting):

| County part | Subdivisions | Figured leaves | Leaves storing exactly their figure | Containers | Containers storing less | Containers storing more |
|---|---|---|---|---|---|---|
| 55417 | 195 | 147 | 147 | 37 | 35 | 0 |
| 27253 | 401 | 305 | 305 | 96 | 74 | 0 |

Wording to cite: leaf subdivision and administrative sums are unchanged; county-level building sums may move by a few residents.

## Reproducibility

County part 57692 (bieszczadzki, code 1801, a single part) was cleared and recomputed. Row count (4 406), sum (20 859), figured subdivisions (92) and the checksum `4d85cb901ddae2f9130ab5bcce56be4d0d2175e3cba7c262288806d9928bd2cb` are identical to the national run.

## Typology

No `typology_model` table exists on the production server and no typology using occupancy had been created, so no stored counts were built from the old values. Typologies solved from now on read the refreshed `building_data`. The 2026-01 definitions in `Typology.xlsx` predate the change and must be re-solved before citing.

## Reading the snapshot endpoints

* `GET gis/occupancydata/building2d/snapshotbycountyid` (optional `countyid`): per county part, the row count, the occupancy sum, the checksum and the figured-subdivision count. The whole estate takes about 60 s.
* `GET gis/occupancydata/building2d/subdivisionsnapshotbycountyid` (required `countyid`): per subdivision, the figure, the stored sum and the number of subdivisions whose bounding box lies within it.
* County parts, not county codes, key both: 18 counties have disconnected territory, so a code names several parts.
