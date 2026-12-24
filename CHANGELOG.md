# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.1] - 2026-12-24

### Security

- Require certifi 2026.10.19 and opentelemetry-api 1.45.2 or newer in the package metadata, not only in the lock, so wheel installs exclude versions with published advisories.
- Refresh certifi, opentelemetry-api and Black in the committed locks.

### Changed

- Pin CI actions to verified upstream releases.
- Introduce the README with a permeability example.

No tool, schema or provider contract changes.

## [0.2.0] - 2026-10-02

- Add stable MCP SDK 2.2.0 and modern 2026-07-28 HTTP dispatch while retaining the released custom legacy handler and aliases.
- Add optional stdio with both protocol generations and stderr-only logging.
- Retain the four tool input contracts, upstream batching/rate limits, source labels and visible provider-outage errors. Modern catalog metadata carries existing batch/rate information under `org.toxmcp/toolMetadata`.
- Add explicit modern Host/Origin allowlists and a configurable complete request-body bound before either parser.
- Update Uvicorn to meet SDK2 requirements while keeping Python 3.10 support; add installed-wheel real-client compatibility gates.


## [0.1.3] - 2026-10-01

### Fixed

- Reuse the HTTP upstream client for the application lifespan and share a process-wide request-start budget across client instances, concurrent tool calls, and retries.
- Apply the same submitted-array SMILES cap to washing and prediction, and expose it in both input schemas.
- Require patched AnyIO and Pydantic Settings versions in package metadata, refresh the targeted lock entries, and reconcile the lock's stale local-project version.
- Run CI against the checked lockfile rather than an independent latest-dependency resolution.
- Honor bounded `Retry-After` on 429/503 with a process-wide cooldown that also covers exhausted retries; cap backoff at 30 seconds and validate finite retry configuration.

### Added

- Weekly/manual technical prediction canary: one bounded ethanol request, zero retries, no credentials or provider-body output, with explicit rate-limit/outage status and no scientific qualification claim.

## [0.1.2] - 2026-07-22

### Changed

- Send one string-valued `SMILES` request per molecule to the live `/api/single/admet` contract.
- Keep `uncertain` as a deprecated compatibility input while omitting it from upstream requests.
- Add source labels, read-only MCP annotations, and prediction availability to `/readyz`.
- Bind local quickstarts to `127.0.0.1` without development reload processes.

### Fixed

- Stop calling the nonexistent `/api/admet` endpoint with a list payload.
- Return prediction outages and upstream validation failures as actionable MCP tool errors instead of reconnect-triggering JSON-RPC errors.
- Keep molecule washing and rendering available while prediction readiness is degraded.

## [0.1.1] - 2026-07-21

### Added

- Open-source governance and release docs (`SECURITY.md`, `CODE_OF_CONDUCT.md`, issue/PR templates, release checklist).
- MCP transport regression coverage for initialize capability negotiation, initialized notifications, and successful tool-call responses.

### Changed

- Improved JSON-RPC validation/error handling and settings parsing.
- Cleaned package metadata and project environment template.

### Fixed

- Advertised the MCP `tools` capability as an object instead of a boolean so strict clients such as Claude Desktop through `mcp-remote` can complete initialization.
- Accepted the standard `notifications/initialized` method and acknowledged HTTP notifications with `202 Accepted` and no response body.
- Returned successful tool calls as MCP content blocks with matching `structuredContent` instead of placing a raw object in `content`.

## [0.1.0] - 2026-02-06

### Added

- Initial ADMETlab MCP HTTP server implementation.
- Tools: `wash_molecule`, `render_molecule_svg`, `predict_admet`, `fetch_admet_csv`.
