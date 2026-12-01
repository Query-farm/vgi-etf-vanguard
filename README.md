<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-etf-vanguard</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-etf-vanguard/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-etf-vanguard/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-etf-vanguard/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-etf-vanguard?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/etf-vanguard/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-etf-vanguard</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker that exposes **Vanguard** US ETF data as DuckDB tables and
table functions — the ETF product catalog, a fund-partitioned holdings table, a wide per-fund
characteristics snapshot, and per-fund distribution and NAV/price history.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/etf-vanguard/">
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

ATTACH 'vanguard' AS vanguard (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-etf-vanguard'
);

-- The cheapest Vanguard ETFs by expense ratio
SELECT ticker, long_name, expense_ratio_percent
FROM vanguard.main.products
ORDER BY expense_ratio_percent
LIMIT 5;

-- The top holdings of the Vanguard S&P 500 ETF
SELECT ticker, name, weight_percent
FROM vanguard.main.holdings
WHERE fund_ticker = 'VOO'
ORDER BY weight_percent DESC
LIMIT 5;
```

## Documentation

- **[Orchard: vgi-etf-vanguard](https://query.farm/products/orchard/connectors/etf-vanguard/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/etf-vanguard/#catalog): the full list of functions and tables with their arguments and columns.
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
