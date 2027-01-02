# Changelog

[Release plan](RELEASES.md) · [Published releases](https://github.com/ipto-ai/dmt-cli/releases)

## Unreleased

- Added shared CSV cases for quoting, blank records and line endings, and documented how files with mixed line endings differ from the desktop app.

## [v0.1.0-alpha.2](https://github.com/ipto-ai/dmt-cli/releases/tag/v0.1.0-alpha.2) — 2026-12-29

- Added IPTO Network device sign-in and supplier commands. Preview listing drafts, submissions and responses locally before sending reviewed metadata with `--confirm`. Connected operations await deployment of the v1 supplier API.
- Added `storage` commands for the shared DMT desktop library: usage, profile import, local offers, backups, recovery and previewable restore and cleanup. MCP remains read-only.
- Added an opt-in MCP Inspector test and pinned cross-app verification. Documented installation through the GitHub-hosted Cargo index and mobile delivery checks.
- Offer and metadata files accept equivalent spellings of a whole `usdCents` value, such as `1200.0` and `1.2e3`, and export the same integer. Fractional cents are rejected without rounding. Thanks to [@Ojas2095](https://github.com/ipto-ai/dmt-cli/pull/45).

## [v0.1.0-alpha.1](https://github.com/ipto-ai/dmt-cli/releases/tag/v0.1.0-alpha.1) — 2026-12-26

First public preview. Local Rust file profiles, DMT v1 offer validation and
drafting, delivery checks, a read-only stdio MCP server, generated configuration
and an embedded Agent Skill. Includes synthetic desktop interoperability fixtures.
No network publishing, settlement or personal-data transfers.
