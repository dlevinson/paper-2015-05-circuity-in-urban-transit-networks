# Circuity in Urban Transit Networks

## Contribution

This paper establishes circuity as a measure of transit-network directness and connects it to accessibility and mode choice. Evidence from Minneapolis–Saint Paul and 35 other U.S. metropolitan areas shows that transit trips are more circuitous than road trips, that circuity declines with trip length, and that indirectness helps explain automobile mode share.

## Bibliographic Information

- Row ID: `paper-2015-05`
- Citation: Huang, Jie; Levinson, David M. (2015). Circuity in urban transit networks. Journal of Transport Geography, 48, 145-153. https://doi.org/10.1016/j.jtrangeo.2015.09.004

## Package Status

This is a public-ready aggregate-data package. The underlying raw sources named in the paper are public or repository-governed sources, including GTFS schedules, OpenStreetMap road networks, accessibility/mode-share data, and Travel Behavior Inventory trip records. This package includes only small derived aggregate/model-result workbooks found in the local project folder; it does not include raw TBI trip records, raw GTFS feeds, raw OSM extracts, ArcGIS network datasets, drafts, reviewer letters, or submission files.

Current intended pipeline state after refresh: `UPLOADED`.

## Contents

- `paper/TransitCircuity.pdf`: local reference copy of the published paper used for audit validation.
- `data/aggregate_model_workbooks/`: aggregate regression/model-output workbooks.
- `data/csv_exports/`: CSV exports of nonempty workbook sheets.
- `metadata/WORKBOOK_PROFILE.json`: workbook sheet inventory and export map.
- `metadata/SOURCE_FILE_DECISIONS.csv`: source-by-source inclusion and exclusion decisions.
- `documentation/PUBLIC_PACKAGE_NOTES.md`: notes on raw sources, excluded files, and remaining reproducibility limits.

## Public Source Pointers

- University Digital Conservancy record: https://hdl.handle.net/11299/180057
- DOI: https://doi.org/10.1016/j.jtrangeo.2015.09.004
- GTFS overview: https://gtfs.org/documentation/overview/
- OpenStreetMap copyright and license: https://www.openstreetmap.org/copyright/en

Last updated: 2026-05-17 19:55:42 AEST

<!-- package-hardening-status:start -->
## Package Hardening Status

Generated: 2026-05-20 15:23:47 AEST

- Pipeline: `UPLOADED`
- Sidecars added/updated: `PACKAGE_STATUS.md`, `PACKAGE_MANIFEST.csv`, `LICENSE_STATUS.md`.
- Paper reference copies are for local audit convenience and are not public-upload assets without rights review.
- Final GitHub upload should use the manifest include statuses and the license-status note.
<!-- package-hardening-status:end -->
