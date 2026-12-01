<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-rugby</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-rugby/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-rugby/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-rugby/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-rugby?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/rugby/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-rugby</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Rugby union world rankings, fixtures, results, league tables and match statistics as ordinary
DuckDB tables. `vgi-rugby` fetches data on demand from two keyless sources: World Rugby's official
data service (rankings and a match feed covering every sanctioned competition) and ESPN's rugby
site API (league tables, fixtures, results and box scores). It needs no credentials, does not
rehost or store any dataset, and is not affiliated with World Rugby, ESPN, or any league or union.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/rugby/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'rugby' AS rugby (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-rugby@v0.3.1 vgi-rugby'
);

-- The current rankings table carries both the men's and women's tables.
SELECT count(DISTINCT gender) = 2 AND count(*) > 100 AS populated
FROM rugby.main.current_world_rankings;

-- France won the 2026 Six Nations with 21 table points.
SELECT team_name, table_points
FROM rugby.main.standings(league := 'six_nations', season := 2026)
WHERE rank = 1;

-- A Six Nations championship is fifteen matches.
SELECT count(*) AS matches
FROM rugby.main.results(league := 'six_nations', season := 2026);
```

## Documentation

- **[Orchard: vgi-rugby](https://query.farm/products/orchard/connectors/rugby/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/rugby/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
