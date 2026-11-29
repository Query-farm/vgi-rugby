# Changelog

All notable changes to this project are documented here.

## 0.3.1 (2026-11-29)

- Docker image: the `vgi` user gets a writable home (`/home/vgi`, `HOME` set explicitly) instead of
  the root-owned `/app`. The worker writes state under `$HOME/.local`, so every query in the
  published image failed with `PermissionError: '/app/.local'` (Orchard hosted mode included).
  The image still runs as the non-root `vgi` user.

## [0.3.0] - 2026-11-25

- Speaks VGI protocol 3.4: require vgi-python `>=0.55.1,<0.56`; uv.lock re-locked. This release
  needs Haybarn 2.0.1 (or stock DuckDB 2.0 with `INSTALL vgi FROM query_farm`): Haybarn 2.0.0
  loads a 3.3 `vgi` extension that cannot attach it.
- SQL tests run on haybarn-unittest 2.0.1rc3 (CI and Makefile).
- `serve` extra includes `vgi-python[http,oauth]`; the Docker image installs it, so the image runs in
  Orchard hosted mode (`VGI_ORCHARD_HOSTED=1` with VGI_JWT_ISSUER, VGI_JWT_AUDIENCE,
  VGI_JWT_JWKS_URI and VGI_SIGNING_KEY). The Docker HEALTHCHECK uses `HEAD /health`, which
  stays anonymous in hosted mode.

## [Unreleased]

## 0.2.2 (2026-11-16)

- Bump vgi-python to 0.52.2.
- Requires Python 3.14 (CI, Docker image and tooling moved to 3.14).
- CI runs the SQL tests over stdio, launch and HTTP transports.

## [0.2.1]

- Docs link to upstream sources (VGI183): the catalog documentation now links the data providers it reads.

## [0.2.0]

- Port to VGI protocol 3.3 (vgi-python 0.51); requires the current VGI DuckDB
  extension, 3.2 extensions are incompatible. CI lints with vgi-lint 2.5.0.

## [0.1.0]

- Initial release on VGI protocol 3.2 (vgi-python 0.50) with vgi-lint 2.2.0.
- World Rugby (official) tables: `current_world_rankings`, `world_rankings()`
  with historical `as_of`, `current_matches`, `matches()`, `match_stats()`,
  `match_squads()` and `match_timeline()`.
- ESPN tables: `current_standings`, `standings()`, `fixtures()`, `results()`,
  `scoreboard()`, `match_team_stats()`, `match_player_stats()`,
  `match_lineups()`, `teams()` and the static `competitions` registry of 25
  league keys.
- Typed Arrow schemas with column comments, primary-key constraints on the
  current tables, executable examples and check_sql-graded agent tasks.
- Polite HTTP client: timeouts, bounded retries honoring `Retry-After`,
  per-source request ceilings, World Rugby quota headers, an in-process TTL
  cache and an honest User-Agent.
- Hermetic Haybarn end-to-end test, opt-in live tests, container image and
  release workflows.
