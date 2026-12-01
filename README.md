<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query HCP Terraform Runs, Workspaces, State and Plans in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-terraform/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-terraform/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-terraform/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-terraform?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/terraform/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-terraform</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

[HCP Terraform](https://developer.hashicorp.com/terraform/cloud-docs) (formerly Terraform Cloud)
and Terraform Enterprise hold every workspace, run, plan, apply, policy result, cost estimate,
state version and drift-detection result of your infrastructure behind a JSON:API. This worker
turns them into SQL tables in DuckDB, so "which workspaces errored this week", "which runs
destroy the most resources", "which teams have admin on production" or "what drifted" are a
`GROUP BY` away.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/terraform/">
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

ATTACH 'terraform' AS terraform (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-terraform'
);

-- Resource types in a state file
SELECT type, count(*) AS instances
FROM terraform.files.read_state('sample:basic.tfstate')
GROUP BY type
ORDER BY type;

-- Instances that hold sensitive attributes
SELECT address, sensitive_attributes
FROM terraform.files.read_state('/path/to/terraform.tfstate')
WHERE len(sensitive_attributes) > 0
ORDER BY address;

-- Non-sensitive outputs
SELECT name, value
FROM terraform.files.state_outputs('sample:basic.tfstate')
WHERE NOT sensitive
ORDER BY name;
```

## Secrets and configuration

```sql
CREATE SECRET (TYPE terraform, TOKEN '<user, team or organization token>', ORGANIZATION 'acme');
CREATE SECRET (TYPE terraform, TOKEN '...', HOSTNAME 'tfe.example.com', ORGANIZATION 'acme');
```

| field | meaning |
|---|---|
| `TOKEN` | API token (user, team or organization token), sent as `Authorization: Bearer`. Required. |
| `HOSTNAME` | API host; default `app.terraform.io`. Set it for Terraform Enterprise. |
| `ORGANIZATION` | Default organization for the `organization :=` argument and the `unified` tables. |
| `BASE_URL` | Full base URL overriding `HOSTNAME` (e.g. a TFE on a custom port or a local mirror); `/api/v2` is appended. |

The token is read on every call and never stored in scan state, logs or error messages. Only
schema `main` and `unified` need a secret; schema `files` works without one.

## Documentation

- **[Orchard: Query HCP Terraform Runs, Workspaces, State and Plans](https://query.farm/products/orchard/connectors/terraform/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/terraform/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # Go unit tests (masking, pushdown, status mapping, client retries)
make test-sql                  # test/sql/*.test through Haybarn (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
