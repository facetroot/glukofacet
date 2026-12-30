# Privacy by design

GlukoFacet is a library, CLI and specification, not a central health-data service. Default operation is local, with no mandatory account, backend, database or outbound telemetry. Remote data sources are explicitly configured by the consumer. The core must not automatically transmit records.

Technical telemetry is a future, strictly opt-in feature. Before implementation, publish an event schema, review reidentification risk and data flows, allow disabling and avoid health records, file paths, tokens, stable identifiers or payloads. Do not describe telemetry as anonymous until verified. No telemetry is required for 0.1.

Use purpose limitation, minimization, redaction, safe disposal and consumer-controlled storage. Real data should be processed locally; public examples must be synthetic or properly anonymized and authorized. Consumers are responsible for applicable laws and their actual controller/operator roles. No blanket compliance claim is made. Glukoscope has separate data responsibilities.
