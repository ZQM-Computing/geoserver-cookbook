# Installation and runtime prerequisites

## Version and runtime matrix

The repository's automated integration target is GeoServer 2.28.6 with PostgreSQL 16 / PostGIS 3.5. That is a reproducibility target for the current test, not a production-version recommendation: as of 2026-12-29, GeoServer lists 3.0.3 as its current stable production release and 2.28.6 as a maintenance release for existing installations.

GeoServer 2.28.x requires Java 17 or Java 21. Use an OpenJDK/Temurin LTS runtime and verify it before installing GeoServer:

```bash
java -version
```

Official compatibility reference: [GeoServer Java considerations](https://docs.geoserver.org/2.28.x/en/user/production/java/).

## Install GeoServer

For exact reproduction of the cookbook's current integration test, install **GeoServer 2.28.6** using the [2.28.x installation guide](https://docs.geoserver.org/2.28.x/en/user/installation/index.html) and the release-specific binary/installer for your OS. The guide covers Linux, Windows, web archive, and Docker installation.

- Linux/Windows standalone: use the official GeoServer binary or installer and its bundled servlet container.
- Docker: use the official GeoServer 2.28.6 image only for a disposable local test; persist the data directory deliberately and bind management access to loopback.
- WAR deployment: GeoServer 2.28.x uses the GeoServer 2 servlet stack; follow the 2.28.x guide's supported servlet-container matrix rather than deploying to an arbitrary Tomcat/Jetty version.

Do not copy an old data directory into a new GeoServer version or install extensions from a different GeoServer release. Extensions must match the exact GeoServer version. Do not upgrade a production data directory as part of cookbook installation.

For a new production deployment, evaluate the currently recommended stable GeoServer release separately and validate the cookbook's REST behavior and extensions against that exact release before adoption.

## Install PostgreSQL/PostGIS

GeoServer connects to PostGIS from the GeoServer host/container. Installing PostGIS only on the workstation running the publisher is insufficient unless the GeoServer process can reach that database host and port.

Install PostgreSQL and the PostGIS extension using the official [PostGIS installation guidance](https://postgis.net/documentation/getting_started/). For a disposable test, create a dedicated database and enable PostGIS in that database:

```sql
CREATE EXTENSION postgis;
SELECT version();
SELECT postgis_full_version();
```

Use PostgreSQL 16 / PostGIS 3.5 to reproduce the currently documented integration matrix. The cookbook does not provision the database or create the source table. The source table must already exist, have a geometry column, and use the actual CRS recorded in its metadata.

## Python publisher and tests

The publisher uses Python 3.11+ standard-library modules only; no third-party Python packages are required. From a clean checkout:

```bash
python3 --version
python3 -m unittest discover -s tests -v
```

On Windows, use Python 3.11+ and run the same unittest command with `py -3.11 -m unittest discover -s tests -v`. Bash is needed only for shell-based local operations; the publisher itself is Python.

## Credentials and execution

Review [pattern 01 runbook](../examples/01-publish-postgis/README.md). Required environment variables:

- GeoServer: `GEOSERVER_URL`, `GEOSERVER_USER`, `GEOSERVER_PASSWORD`, `GEOSERVER_WORKSPACE`, `GEOSERVER_STORE`.
- PostGIS: `POSTGIS_HOST`, `POSTGIS_DATABASE`, `POSTGIS_USER`, `POSTGIS_PASSWORD`, `POSTGIS_TABLE`.
- Optional: `POSTGIS_PORT` (default 5432), `POSTGIS_SCHEMA` (default public), `POSTGIS_NATIVE_CRS` (default EPSG:4326; must be changed to the table's actual CRS when different).

The PostGIS host is resolved by the GeoServer server/container, not by the Python publisher. Use a dedicated least-privilege database role and a GeoServer account limited to the resources being created. Use HTTPS for non-loopback GeoServer endpoints; HTTP is permitted only for localhost/loopback development. Supply credentials through a secret manager or process environment, never source files, URLs, shell history, or logs.

The publisher may create missing workspace, datastore, and feature-type resources. It does not delete or overwrite existing resources. Run first against a disposable GeoServer/PostGIS pair with synthetic data; verify created resources, native CRS, extent, WFS output, and service access rules. Cleanup must be explicit and limited to resources created in that disposable environment.

**Status: Java 17/21, GeoServer/PostGIS version matrix, platform install route, Python requirements, and secret inputs documented; no local installation or live publication performed.**
