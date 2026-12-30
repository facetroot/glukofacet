# Threat model (initial)

Assets: sensitive health records, provenance, consumer credentials, import integrity and code distribution. Trust boundaries: untrusted user files and vendor responses; adapter plugins; SDK outputs; optional consumer persistence; package registry.

| Threat | Initial mitigation |
| --- | --- |
| Malformed or huge CSV/XML/JSON/ZIP | Streaming, input budgets, schema checks, disable external entities, safe archive paths. |
| Formula injection | Safe CSV export policy; document representation. |
| Credential or personal data leaks | Redaction, explicit credentials outside core, no raw payload logging, no default telemetry. |
| Incorrect unit/time or provenance | Deterministic validation, reference fixtures, reject ambiguity, import reports. |
| Cross-subject collision / false duplicate | Scoped identity, ambiguity reporting, no silent cross-source merge. |
| Dependency compromise | Lockfile, review, vulnerability checks, least-privilege CI. |
| Untrusted adapters | Explicit installation, no implicit code fetching, document trust and required permissions. |

This is a starting model, not a completed penetration test. Update after actual implementation.
