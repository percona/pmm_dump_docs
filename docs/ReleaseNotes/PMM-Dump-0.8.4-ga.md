# PMM Dump 0.8.4-ga

* **Date**

    December 15, 2026

* **Installation**

    [Installing PMM Dump](../installation.md)

## Release Highlights

* This is the General Availability release of PMM Dump. This release keeps credentials out of the dump metadata and logs, fixes the node name lookup for PMM 3.10.0 and later, bumps Go version to 1.27.5, and updates dependencies. It addresses security vulnerabilities CVE-2026-111943 (Go) and CVE-2026-111497 (`andybalholm/brotli`).

## Improvements

* [PMM-15927](https://perconadev.atlassian.net/browse/PMM-15927) Keep credentials out of dump meta and logs

    The arguments recorded in the `meta.json` file now hide the values of the options `--pmm-token`, `--pmm-cookie`, and `--pass`, along with `--pmm-user` and `--pmm-pass`. The PMM, ClickHouse, and VictoriaMetrics URLs are stored without passwords. URLs written to the `log.json` file in the PMM Dump archive at debug level, including VictoriaMetrics request URLs, are logged with passwords masked as well. This is especially important for PMM HA setups, where VictoriaMetrics requires a password.

* [PMM-15761](https://perconadev.atlassian.net/browse/PMM-15761) Bump Go version to 1.27.3

## Bugs Fixed

* [PR-433](https://github.com/percona/pmm-dump/pull/433) PMM-7 Fix node name lookup for `--export-services-info`. Since PMM 3.10.0, PMM Server's own node is a container node. PMM Dump now looks nodes up by ID.

* [PR-432](https://github.com/percona/pmm-dump/pull/432) PMM-7 Bump `andybalholm/brotli` to v1.2.7 to fix CVE-2026-111497 (GO-2026-6888)

## Dependency updates

- `github.com/valyala/fasthttp` from 1.75.0 to 1.82.0 (#425, #438)
- `go.mongodb.org/mongo-driver/v2` from 2.9.2 to 2.11.0 (#426, #435)
- `github.com/ClickHouse/clickhouse-go/v2` from 2.48.0 to 2.52.0 (#424, #436)
- `github.com/VictoriaMetrics/metricsql` from 0.87.5 to 0.87.6 (#427)
- `go.opentelemetry.io/otel/sdk` from 1.45.0 to 1.47.0 (#428)
- `github.com/andybalholm/brotli` from 1.2.6 to 1.2.7 (#432)
- `golang.org/x/tools` from 0.52.0 to 0.54.0 (#431, #437)
- `github.com/reviewdog/reviewdog` from 0.21.2 to 0.21.3 (#430)
