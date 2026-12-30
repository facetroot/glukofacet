# GlukoFacet — Product & Engineering Discovery

**Version:** 0.1.1 · **Status:** consolidated discovery, pre-implementation · **Date:** 2026-12-30

## 1. Vision

GlukoFacet is an independent, open-source developer toolkit and experimental data specification for making diabetes data portable, interoperable, and easy to work with across sources. Its working tagline is **Every facet of diabetes data.**

Glukoscope is the first reference consumer, not a prerequisite or privileged client. The long-term scope includes diabetes data broadly; the first implementation focuses on historical glucose data (CGM and capillary measurements). The project is not intended to diagnose, prescribe, forecast clinical outcomes, guide treatment, or control medical devices.

## 2. Problem and audience

Developers repeatedly solve source-specific import, transformation, validation, timestamp, unit, and identity problems. Users may struggle to retain a consistent historical record when changing systems. The initial audience is independent developers and the DIY diabetes community; researchers and health-data applications are secondary audiences. The problem is supported by existing ecosystem work but demand for this particular toolkit has not yet been validated externally.

| Reference | Lesson |
| --- | --- |
| Nightscout and nightscout-connect | A mature ecosystem and source integration patterns; support interoperability without requiring a Nightscout deployment. |
| Tidepool | Rich diabetes-event semantics and practical ingestion experience. |
| xDrip+ / Nocturne | Existing device/data ecosystems; avoid duplicating full monitoring dashboards. |
| OGIS / OGT (OpenGlucose) | Existing schemas and telemetry runtime; study interoperability without making this independent project dependent on them. |
| HL7 FHIR CGM | Primary external interoperability target; use R4 and the CGM implementation guide where applicable. |

The project differentiates through an embeddable, storage-agnostic SDK, a CLI, historical import, documented semantics, developer-friendly testing, and an independent specification. These are positioning hypotheses, not proof of uniqueness.

## 3. Confirmed decisions

- Project name: GlukoFacet. The exact name had zero public GitHub and PyPI search results; npm registry returned not found; .com, .org and .dev were available at the registrar when checked. No domains or packages were reserved. Formal trademark clearance remains pending. GlukoForge was set aside because of the similar GlycoForge scientific Python package.
- Independence from OpenGlucose and Glukoscope; primary external standard HL7 FHIR.
- Broad diabetes domain. First release processes only CGM and capillary glucose. Other domains are scoped in the experimental specification, not operational.
- Historical import first; no continuous monitoring in 0.1.
- TypeScript first, Node.js and browser-compatible core; Python after TypeScript stabilizes.
- pnpm Workspaces monorepo; SDK and CLI as initial public packages, internal modularity.
- Hybrid canonical model: JSON Schema plus TypeScript types and a consistency gate, with separate semantic rules where schema cannot express them.
- In-memory processing and a storage port; no specific database required.
- Separate basic descriptive analytics module from 0.1; no clinical recommendations.
- Four prioritized adapters: LibreView, mySugr, Nightscout, and Apple Health. First public release requires two working adapters; remaining adapters follow incrementally.
- FHIR R4 import AND export in 0.1, restricted to documented supported glucose profiles/mappings.
- Apache-2.0 for code and specification, DCO for contributions.
- Public development from first commit, shared governance from day one, GitHub repository under the FacetRoot organization (facetroot/glukofacet).
- English primary documentation. Validate with Glukoscope first, external developers second. Roadmap by milestones, no fixed dates.
- Anonymous technical telemetry strictly opt-in; not required for release 0.1. Enable only after privacy design and verification; core has no automatic outbound telemetry. Testing uses synthetic or properly anonymized and authorized datasets; never publish personal exports.

## 4. Architecture

Source adapters read and parse explicit inputs, map source semantics, normalize units/timestamps, validate, detect duplicates/conflicts, and deliver canonical records plus an import report. The core is runtime-portable and does not know Glukoscope, filesystem, credentials, databases or vendor networking. The Node CLI handles files and process I/O. Remote connectors, e.g. Nightscout, use explicitly supplied credentials and transport outside the pure core. The SDK provides orchestration and public contracts.

Proposed internal modules: core, SDK, adapters, analytics, interoperability, simulator, testing and CLI; public packaging initially SDK and CLI only. Specification is versioned independently of runtime. Use consistent schemas/types, conformance fixtures, explicit supported version and migration policies.

The canonical envelope should identify event type/version, measurement time, source lineage, original value/unit, normalized value/unit, modality, quality and uncertainty. Keep measurement time separate from ingestion time. Preserve original provided values; no inferred readings, invented units or silent timestamp assumptions. For duplicate detection, prefer stable source IDs scoped to source/subject, distinguish replay duplicates from probable matches and conflicts across sources, and never silently merge ambiguous records.

FHIR mapping: begin with glucose observations on FHIR R4, using relevant CGM guide profiles and documented capillary mapping. Validate imports and exports; explicitly report unsupported fields, unknown codes, missing subject references, lossy mappings and rejected records. Do not claim complete FHIR conformance or clinical certification. Review terminologies and licensing independently.

Analytics: count, coverage, gaps, distribution, mean/median and variation where valid. Specify estimators and weighting, distinguish per-sample statistics from time-based measures. Do not combine intermittent capillary and CGM readings into time-in-range metrics; do not fill gaps or create clinical interpretations. Synthetic data must be labeled.

## 5. Integration feasibility and initial selection

| Source | Access route | Validation required |
| --- | --- | --- |
| LibreView | User-exported file | Actual regional CSV header variants, units, event meanings, locale/time zone. |
| mySugr | User-exported CSV | Confirm complete individual SmartGuide CGM readings and capillary records; do not assume report includes all samples. |
| Nightscout | Documented read-only authorized API / historical JSON | API version, pagination, token scopes, provenance and dates. |
| Apple Health | User-exported XML | Glucose type and metadata, large files, safe XML/ZIP streaming, duplicate downstream readings. |
| Dexcom | Official partner program | Production authorization, regions, terms, latency; deferred. |
| LibreLinkUp | Sharing service | Explicit authorization and terms; no dependency on undocumented endpoints. |
| Sibionics / Medlevensohn | Export mechanisms to investigate | Exact file coverage and authorized access; no direct connector promised. |

Recommendation: LibreView and mySugr first if sample coverage is confirmed; otherwise Nightscout replaces mySugr. This is not a final source-support claim. Begin with user-controlled historical exports, synthetic samples and documented read-only sources.

## 6. Security, privacy and regulatory boundary

Local processing by default; no account, hosting, database or telemetry service required. Use explicit data transfer, least privilege, redacted errors, safe parser configurations, input limits, streaming, archive path checks, CSV export safeguards, dependency scanning, and reproducibility tests. Privacy requirements must be implemented and verified, not treated as a disclaimer. LGPD/GDPR health data restrictions are relevant to deployments; controller/operator duties depend on actual processing. Ensure dataset authorization and defensible anonymization before public fixtures. Glukoscope remains responsible for its own processing.

Do not provide treatment recommendations, dose calculations, clinical predictions, emergency alerts, device calibration or control. Descriptive statistics must remain non-prescriptive, with transparent methodology. ANVISA RDC 657/2022 and FDA MDDS guidance provide context, but classification depends on intended use and actual functionality; this is not a regulatory opinion or certification. Revisit the boundary when adding analytics, connectivity, or healthcare-facing use cases.

## 7. Milestones and release gates

Public repository exists first: docs, issues, roadmap, RFCs, no implementation implied.

- Foundation: canonical schema/types, core validation, unit/time semantics, import report, in-memory storage, adapter contract, deterministic synthetic tooling.
- First usable 0.1: two verified historical adapters, SDK and CLI, JSON/CSV export, FHIR import/export scoped to supported glucose records, basic analytics and conformance tests. Glukoscope tested in parallel; no automatic migration. Additional two prioritized adapters delivered incrementally.
- 0.2 direction: expand interoperability and storage adapters, schema migration and cross-source reconciliation.
- 0.3 direction: implement additional diabetes domains (insulin, nutrition, medication, device events).
- 0.4 direction: authorized remote synchronization when demand and access justify it.
- 0.5 direction: expand developer ecosystem, including Python after TypeScript stability.
- 1.0 aspiration: stable public API/spec, migration compatibility, conformance and independent consumers.

Release gates: no unresolved critical known vulnerabilities, documented compatibility, explicit rejection/partial-import behavior, deterministic fixtures, no default data transmission, tests for conversions/timestamps/deduplication, adapter coverage and FHIR mapping. Target 90% core test coverage is proposed, not a safety certification. Validate Glukoscope in a controlled environment; then recruit at least three external developers as a proposed validation goal. No calendar commitments.

## 8. Governance and open questions

Shared governance by design: public proposals, transparent decisions, consensus of active maintainers, clear criteria for contributor-to-maintainer progression. Initially there may be only one maintainer; no fictitious committee. Publish governance and conflict resolution. Use FacetRoot for repository administration, with project-specific shared governance and progressive maintainer access. DCO sign-off required; use Apache-2.0 for code and specification. No privileged Glukoscope API.

Outstanding work: name trademark clearance before significant brand investment; verify sample exports and first adapters; FHIR profile/terminology mapping; canonical field definitions and version rules; security threat model; cross-source identity and time-zone policy; analytics weighting and scope; opt-in telemetry design; release package names and supported Node version. No code implemented during discovery.

## 9. Evidence and reference links

- https://nightscout.github.io/
- https://github.com/nightscout/nightscout-connect
- https://github.com/nightscout/nocturne
- https://github.com/NightscoutFoundation/xDrip
- https://dev-docs.tidepool.org/docs/device-data
- https://openglucose.org/projects.html
- https://hl7.org/fhir/uv/cgm/
- https://hl7.org/fhir/R4/license.html
- https://json-schema.org/draft/2020-12
- https://www.freestyle.abbott/en-us/support/faq/apps/downloading-glucose-data-from-the-freestyle-libre-3-app.html
- https://www.mysugr.com/support/br/posso-importar-e-exportar-dados
- https://support.apple.com/en-ca/guide/iphone/iph5ede58c3d/27/ios/27
- https://github.com/nightscout/cgm-remote-monitor/blob/master/lib/api3/swagger.yaml
- https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm
- https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng
- https://www.in.gov.br/en/web/dou/-/resolucao-de-diretoria-colegiada-rdc-n-657-de-24-de-marco-de-2022-389603457
- https://www.gov.br/anvisa/pt-br/assuntos/noticias-anvisa/2026/anvisa-publica-nova-versao-de-perguntas-e-respostas-sobre-software-como-dispositivo-medico
- https://www.fda.gov/medical-devices/general-hospital-devices-and-supplies/medical-device-data-systems
- https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet
- https://opensource.org/license/apache-2-0
- https://github.com/BojarLab/GlycoForge
