# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-11-30

### Added
- Initial n8n workflow (`workflow.json`) supporting point-in-time snapshot resolution and rollback across `contacts`, `companies`, and `deals` via HubSpot's `propertiesWithHistory` API.
- Input validation and normalization node enforcing ISO-8601 `targetTimestamp` parsing, `dryRun: true` default safety, and explicit `allowLiveWrite: true` gating for live `PATCH` mutations.
- Point-in-time diff engine that resolves the latest property history value at or before `targetTimestamp`, skips system read-only fields, and records properties lacking historical entries before `targetTimestamp`.
- Exponential backoff with jitter and `Retry-After` header support for HubSpot `GET` and `PATCH` calls on HTTP `429` and `5xx` responses.
- Audit summary generator producing structured JSON counts and a human-readable Markdown diff/rollback report.
- Complete documentation (`README.md`, `DISCLAIMER.md`, `LICENSE`, `.env.example`, `.gitignore`, and `examples/sample-output.md`).