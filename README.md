# GeoServer Cookbook — publish and validate OGC services from PostGIS

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)


## Purpose and scope

A **GeoServer cookbook** for publishing, styling, federating, and securing OGC services with GeoServer and PostGIS. It is intended for GIS engineers and geospatial platform builders; validate each pattern against your own data, software versions, and operating environment before adopting it.

Geospatial developers and platform engineers who publish vector and raster data as WMS, WFS, and WMTS services, and who run more than one GeoServer that must share layers.

## Status

**Status:** Active, public — pattern 01 implemented with contract tests and a disposable GeoServer 2.28.6/PostGIS 16 integration workflow. Patterns 02–07 remain design-only drafts pending runtime validation. The integration test verifies synthetic-feature publication and retrieval through WFS, feature geometry/properties, native CRS and extent, and denial of anonymous access to the administrative REST API. It is not production certification.

**What this repository is:** GeoServer patterns — publishing PostGIS layers, SLD styling, workspace/datastore setup, OGC service configuration, and multi-node federation.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- Java 17 or Java 21 (OpenJDK/Temurin) for GeoServer 2.28.x
- GeoServer 2.28.6 to reproduce the current integration target; current production stable is a separate version decision
- PostgreSQL with PostGIS enabled and an existing table (see [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook))
- Python 3.11+ (standard library only) for the publisher and tests
- Bash for local operations

## Quickstart

Pattern 01 is the only implemented pattern in this repository. It publishes an **existing** PostGIS table; it does not create or modify the table or its source data. First review [the pattern runbook](examples/01-publish-postgis/README.md), provision a disposable or otherwise approved GeoServer/PostGIS environment, and set the required connection and REST credentials in environment variables or a secret manager. Then run from the repository root:

```bash
python examples/01-publish-postgis/publish.py
```

Expected result: the script creates only missing workspace, datastore, and feature-type resources, or reports existing resources. It fails on unexpected API errors and does not overwrite existing resources. Cleanup is environment-specific; remove only disposable resources you created after confirming no other service depends on them. Patterns 02–07 remain design-only and are not part of this quickstart.

## Examples / Patterns

### Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | [01-publish-postgis](examples/01-publish-postgis/README.md) | Implemented | Create or reuse a workspace and PostGIS datastore, then publish an existing table through the REST API without overwriting existing resources. |
| 02 | [02-sld-styling](examples/02-sld-styling/README.md) | Written — design-only, gate 1 target | SLD styles for points, lines, and polygons, with scale-dependent rules |
| 03 | [03-federation-virtual-service](examples/03-federation-virtual-service/README.md) | Written — design-only, gate 1 target | Virtual-service federation across two nodes |
| 04 | [04-federation-layer-group](examples/04-federation-layer-group/README.md) | Written — design-only, gate 1 target | Layer-group federation |
| 05 | [05-importer-extension](examples/05-importer-extension/README.md) | Written — design-only, gate 1 target | GeoServer Importer workflows for bulk ingest |
| 06 | [06-wps-extension](examples/06-wps-extension/README.md) | Written — design-only, gate 1 target | WPS extension setup and a first process |
| 07 | [07-security-basics](examples/07-security-basics/README.md) | Written — design-only, gate 1 target | Admin credential handling and service-level access rules |

### Repository layout

```text
geoserver-cookbook/
├── examples/
│   ├── 01-publish-postgis/  # REST API publication pattern and runbook
│   ├── 02-sld-styling/
│   ├── 03-federation-virtual-service/
│   ├── 04-federation-layer-group/
│   ├── 05-importer-extension/
│   ├── 06-wps-extension/
│   └── 07-security-basics/
├── tests/                   # contract tests and disposable integration test
├── .github/workflows/       # contract and integration jobs
├── README.md
└── LICENSE
```

## Validation

### Validation

Run the local contract tests with `python -m unittest discover -s tests -v`. These tests cover XML escaping, PostGIS connection-parameter serialization, explicit native CRS configuration, and missing-setting rejection.

The CI integration job provisions disposable PostGIS and GeoServer containers, creates a synthetic point feature, runs the publisher, then queries the published layer through WFS and asserts the feature properties, point coordinates, GeoServer native CRS, and native bounding box. It also verifies that an anonymous request to the administrative REST API is denied. It uses the official GeoServer 2.28.6 image and a pinned psycopg test dependency. The job does not use production data or credentials.

The integration test proves the exercised publication path only. It does not establish production TLS, least-privilege database access, service-level authorization, performance under load, backup readiness, or compatibility with every GeoServer release. Before production use, verify native CRS, extent, attributes, intended service endpoints, access rules, and data publication rights.

## Coordinate reference systems and spatial semantics

### Coordinate reference systems and spatial semantics

Pattern 01 defaults `POSTGIS_NATIVE_CRS` to `EPSG:4326`, but the runbook explicitly requires setting it to the table's actual CRS when different. Do not treat the default as evidence of the source table's CRS. Verify the datastore's native CRS and published layer extent against the source table; the disposable integration test checks the exercised synthetic point's native CRS and bounding box. Reproject data deliberately before publication when the target service requires another CRS, and document units and axis-order assumptions for each layer.

## Data provenance and licensing

### Data provenance and licensing

The integration workflow uses a synthetic point fixture in disposable PostGIS. Local runs operate on an existing table supplied by the operator and should use synthetic or explicitly approved data. Record source, license, acquisition/version date, CRS, and processing lineage for any real dataset. Repository code is MIT-licensed; GeoServer, PostGIS, client libraries, and source datasets retain their own licenses and terms.

## Performance and operational limits

### Performance and operational limits

The implemented path publishes one existing table and validates a bounded WFS retrieval. It does not measure tile throughput, concurrent request capacity, large-table publication, database query plans, cache behavior, backup/restore, or production availability. Patterns 02–07 are design-only. Size indexes, database roles, service limits, and caching for the actual deployment; do not infer scale from the integration test.

## Security

### Security

Use a dedicated GeoServer account with only the REST permissions required to create intended resources and a least-privilege PostGIS role restricted to the source schema/table. The publisher's non-loopback HTTPS requirement does not configure server TLS or establish certificate policy. Keep REST/database credentials out of source control, URLs, logs, and shell history. Review exposed attributes, location sensitivity, service-level authorization, network reachability, and publication rights before making a layer public. The CI denial check covers anonymous administrative REST access only, not complete service authorization.

## Relationships

### Relationships

- **Data-source dependency:** [PostGIS cookbook](https://github.com/ZQM-Computing/postgis-cookbook) documents the database layer; GeoServer connects to an operator-managed PostGIS instance.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the geospatial examples; it is not a runtime dependency.
- **Adjacent service patterns:** [STAC cookbook](https://github.com/ZQM-Computing/stac-cookbook) and [COG cookbook](https://github.com/ZQM-Computing/cog-cookbook) cover related catalog and raster workflows; no automatic data flow is implied.

### More from this series

- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — PostGIS SQL examples: spatial indexing, joins & KNN, SRID management, vector tiles, data quality, partitioning
- [stac-cookbook](https://github.com/ZQM-Computing/stac-cookbook) — STAC catalog creation, item validation, search API, bulk ops
- [cog-cookbook](https://github.com/ZQM-Computing/cog-cookbook) — Cloud Optimized GeoTIFF creation, validation, TiTiler serving, xarray integration

## Maintenance

### Maintenance

Maintained independently by ZQM Computing. The implemented integration target is GeoServer 2.28.6 with PostGIS 16 / PostGIS 3.5 in the configured workflow and Python 3.11 for tests. Recheck version-specific REST behavior before changing those versions. The workflow exercises only the documented publication path; use the current commit's Actions run for execution evidence.

### Roadmap

- Add SLD styling (02) with schema validation and rendering evidence
- Add federation patterns (03, 04) with explicit node/version assumptions
- Add security checks (07) for least privilege and service-level access
- Extend integration coverage to verify denied access for an unauthorized service role

## Contributing

Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE). Third-party software and datasets retain their own terms.
