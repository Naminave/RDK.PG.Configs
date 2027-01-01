# RDK.PG.Configs

Declarative `rdk-playground-config/v3` (`schema_version` 3) profiles describing build metadata and asset layouts.

## Index and profile documents

- Machine-readable index: [`configs-index.json`](./configs-index.json)
- The index records profile metadata and routes disc boot IDs through an exact `by_exe` map.
- Profile-specific facts belong in the `README.md` beside the corresponding `config.json`.

## Fetch and exact lookup

`configs-index.json` is a static JSON catalog. Runtime disc identification reads the ISO9660 boot ID and performs an exact `by_exe[BOOT_ID]` lookup; it does not fuzzy-search titles or download every profile.

The exporter generates uppercase `by_exe` keys from disc profile regions and rejects duplicate IDs. A match points to the one profile JSON to fetch.

## Scope

This bundle contains profile JSON and optional profile documentation, not game assets or executable code.