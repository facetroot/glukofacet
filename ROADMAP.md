# Roadmap

Milestones are outcome-driven, not calendar commitments. This is a proposal for public review, not a guarantee of features.

| Milestone | Exit criteria |
| --- | --- |
| Foundation | Canonical envelope and glucose schema/types, semantic validation, deterministic normalization, deduplication, import report, in-memory port, safe parser strategy and conformance fixtures. |
| 0.1 public release | SDK/CLI, two verified historical importers (LibreView + mySugr if coverage confirmed, otherwise Nightscout), JSON/CSV export, scoped FHIR R4 import/export, basic descriptive analytics and deterministic simulation. Glukoscope validation and documented limitations. |
| Incremental adapters | Finish the remaining two of LibreView, mySugr, Nightscout, Apple Health. No claim of coverage until validated. |
| 0.2 direction | Interoperability breadth, optional external storage adapters, migrations, reconciliation. |
| 0.3 direction | Implement additional diabetes events: insulin, food, medications, device/contextual events. |
| 0.4 direction | Authorized remote synchronization, subject to feasibility and regulatory review. |
| 0.5 direction | Python SDK after stable TypeScript interfaces, contributor tools, adapter catalog. |
| 1.0 aspiration | Stable contracts, conformance tests, migration support and independently validated consumers. |

Release gates: supported inputs documented, known failures surfaced, deterministic fixtures, provenance, tested time/unit conversion, no default telemetry, no unresolved critical known vulnerabilities, scoped FHIR mapping tests. Use Glukoscope in a controlled parallel flow first, then external developer feedback. Targets: at least three external developers and a first external contribution; not prerequisites for early public development.
