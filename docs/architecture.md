# Proposed architecture (pre-implementation)

TypeScript-first pnpm workspace, public SDK and CLI, internal modules: core, adapters, analytics, interoperability, simulator and conformance testing. Pure core must be portable to a browser and Node.js. Node-specific file and transport logic stays outside core. Python after TypeScript stabilizes. No mandatory database.

Pipeline: read -> parse -> map -> normalize -> validate -> classify duplicates/conflicts -> deliver canonical events + report. A storage port may be supplied by the consumer; in-memory is the reference implementation. Errors include safe codes and counts; no raw sensitive payload by default. Preserve original values, timestamps and provenance. Do not silently infer unknown units/time zones or impute readings. Source ID and subject scope determine stable identity; ambiguous cross-source candidates are reported rather than merged.

Model uses a hybrid JSON Schema/TypeScript approach: define consistent contracts, test parity in CI, record semantic rules that are not schema-expressible. Version public schema and runtime; define migration policy before stable API.

FHIR R4 import/export is required in 0.1 for explicitly supported glucose mappings. Validate relevant CGM profiles and capillary observations; report loss, unsupported fields, missing references and ambiguity. No claim of complete FHIR coverage.

Analytics is separate and descriptive. Document sample vs time weighting, denominators and gaps; do not silently extrapolate sparse capillary readings or mix them with continuous sampling. Simulated events are clearly labeled and reproducible. Client applications, including Glukoscope, use the same public SDK.
