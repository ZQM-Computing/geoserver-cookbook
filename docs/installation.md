# Installation and runtime prerequisites

## Required software

The implemented pattern targets:

- GeoServer 2.28.6.
- PostgreSQL/PostGIS with an existing table to publish.
- Python 3.11+.
- Bash for local operations.
- A private/local GeoServer REST endpoint and credentials for the publishing operation.

Install GeoServer 2.28.6 using the official [GeoServer installation documentation](https://docs.geoserver.org/2.28.x/en/user/installation/index.html) and the release-specific package/binary for the target OS. Record the exact Java/runtime and package versions required by that release. Install PostgreSQL/PostGIS separately using its vendor-matched package set; do not assume this cookbook provisions either service.

## Python environment

Create an isolated environment for the publishing script and tests, then install the repository's declared requirements if present. The README requires Python 3.11+; inspect the dependency manifest at the selected commit and pin the resolved environment before promoting the script.

## Credentials and execution

Review [pattern 01 runbook](../examples/01-publish-postgis/README.md). Supply the REST/database connection values through environment variables or a secret manager; never commit them. The script publishes an existing table and may create missing GeoServer workspace/datastore/feature-type resources. Use a disposable GeoServer/PostGIS environment first, bind management interfaces privately, and confirm exact resource names before execution. Cleanup is environment-specific and must not remove resources used by other services.

**Status: GeoServer 2.28.6/PostGIS prerequisites documented; exact dependency lock and clean install are not validated by this guide.**
