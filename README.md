# GlukoFacet

**Every facet of diabetes data.**

GlukoFacet is an independent, open-source developer toolkit and experimental specification for portable, interoperable diabetes data. It aims to make historical glucose records from diverse sources easier to import, normalize, validate, and exchange.

**Status: discovery complete; pre-implementation.** There is no installable SDK or CLI yet. Development, design discussion and roadmap are intended to be public from the first commit.

## Initial scope

- CGM and capillary glucose records.
- Canonical data model, source provenance, units, timestamps, validation and deduplication.
- TypeScript SDK for Node.js with a browser-compatible core; Node CLI.
- Historical adapters: LibreView, mySugr, Nightscout and Apple Health, delivered incrementally.
- JSON/CSV export, scoped FHIR R4 import and export, synthetic data and basic descriptive analytics.
- In-memory processing and storage interfaces; no database or hosted service required.

GlukoFacet is a FacetRoot project. Glukoscope is the first reference consumer and remains a separate project. GlukoFacet is independently developed, versioned and governed; any application may consume its public contracts.

## Documentation

- [Discovery](docs/discovery.md)
- [Original discovery artifacts](docs/discovery-artifacts/)
- [Agent instructions](AGENTS.md)
- [Architecture](docs/architecture.md)
- [Experimental specification](specification/README.md)
- [Roadmap](ROADMAP.md)
- [Governance](GOVERNANCE.md)
- [Contributing](CONTRIBUTING.md)
- [Privacy](PRIVACY.md)
- [Security](SECURITY.md)
- [Intended use](DISCLAIMER.md)

Open issues and RFCs are welcome once the repository is public. Do not attach personal health records; use synthetic or appropriately anonymized and authorized examples.

Licensed under Apache-2.0, including the specification. FHIR and third-party artifacts have their own applicable terms. No affiliation with or endorsement by a device manufacturer or standards organization is implied.
