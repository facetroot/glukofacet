# AGENTS.md — GlukoFacet

## Project mandate

GlukoFacet is an independent, open-source developer toolkit and experimental specification for interoperable diabetes data, maintained under FacetRoot. Glukoscope is a reference consumer, not an architectural dependency or privileged integration.

- Public development and English documentation from inception.
- Apache-2.0 for software and specification; DCO for contributions.
- Shared, transparent governance. Record substantive decisions in ADRs or RFCs.
- The project is currently in discovery/foundation. Do not begin implementation without explicit maintainer approval. Do not treat proposals or roadmap items as completed capabilities.

## Before changing anything

- Read README.md, ROADMAP.md, docs/discovery.md, docs/architecture.md, the relevant ADRs/RFCs and specification.
- Inspect existing files and Git status. Preserve unrelated user changes.
- Distinguish confirmed decisions, proposals, assumptions and unresolved questions.
- Prefer small, reversible changes. Ask before changing scope, public contracts, governance, privacy policy or dependencies with substantial implications.
- Do not commit, push, publish packages, deploy or change remote settings unless explicitly requested. Follow DCO sign-off for authorized contributions.

## Architecture and engineering

- TypeScript first; pnpm Workspaces monorepo. Python comes after the TypeScript API stabilizes.
- Keep core browser-compatible and free of Node-only modules, filesystem, network, credentials or specific database dependencies. Node CLI handles process and filesystem I/O.
- Distribute SDK and CLI initially; keep internal responsibilities modular. Use in-memory processing and a storage interface; do not mandate a database or cloud service.
- Keep an independently versioned experimental canonical model with JSON Schema and TypeScript types and automated consistency checks.
- The initial operational domain is historical CGM and capillary glucose. Other diabetes domains are specification-only until explicitly approved.
- FHIR R4 is the primary external interoperability target. Implement documented glucose import/export mappings only; report unsupported fields, ambiguity and mapping loss. Never claim full conformance or certification without evidence.
- Keep analytics in a separate module, descriptive only. Document statistical methods. Distinguish CGM time-weighted and capillary per-sample measures.

## Data integrity and adapters

- Preserve source provenance, provided measurement values/units, modality, timestamps and quality metadata where available. Distinguish acquisition time from ingestion time.
- Do not invent missing readings, infer undocumented units or silently assume time zones. Report invalid, ambiguous and rejected records explicitly.
- Distinguish repeat imports, probable duplicates and cross-source conflicts; never silently merge ambiguous values.
- Prioritize LibreView and mySugr when sample coverage is verified; use Nightscout as the alternative. Apple Health follows incrementally.
- Use user-provided exports and explicitly authorized documented access. Respect source terms and licensing. Do not bypass authentication, implement unauthorized scraping or depend on undocumented APIs without a new reviewed decision.
- Keep source-specific behavior behind adapter contracts. Report partial imports, mapping loss, unsupported variants and validation failures.

## Privacy, security and clinical boundaries

- Local processing by default. No automatic outbound requests or telemetry in core. Anonymous technical telemetry must be explicitly opt-in and reviewed before implementation.
- Never commit credentials, environment secrets, raw diabetes exports or identifiable health records. Use synthetic fixtures or demonstrably authorized and appropriately anonymized datasets. Label synthetic data.
- Sanitize errors and logs; avoid raw records and identifying metadata in diagnostics. Do not send health data to external services without explicit authorization.
- Treat input as untrusted: enforce size and resource limits, safe archive paths, safe XML parsing without external entities, and safe CSV export. Prefer streaming for large imports.
- No diagnosis, dose calculations, recommendations, predictions for treatment, urgent alerts, device calibration or control. Do not claim regulatory clearance or medical-device status.

## Quality and documentation

- Keep units, timestamps, deduplication, import reports and FHIR mappings deterministic and covered by tests, including malformed inputs and boundary cases.
- When implementation starts, run the repository's available lint, formatting, type-check, tests and build commands before handing off changes. Report checks that could not run; do not invent successful results.
- Maintain documented semantics, compatibility notes, examples, security posture and migration guidance alongside code. Use synthetic examples.
- The proposed core coverage target is 90%, not proof of safety. Review dependency licenses, security and necessity before adding packages.
- Update the appropriate ADR/RFC before implementing significant public behavior changes.
- Keep Glukoscope integration optional and based on the same public SDK contracts available to independent consumers.

## Initial release

The public repository may exist before any code. Release 0.1 requires the core, SDK/CLI, two verified historical adapters, scoped FHIR import/export, descriptive analytics, deterministic synthetic data and documented validation. Validate with Glukoscope first and then independent developers. Use milestones, not fixed dates.
