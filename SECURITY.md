# Security Policy

Pre-implementation: no supported software versions yet. Before publishing a functional release, enable GitHub private vulnerability reporting or provide a verified private security contact.

Report suspected vulnerabilities through that private channel, not public issues. Provide minimal synthetic reproduction, affected version and expected vs actual behavior; never share health records or credentials. Maintainers should acknowledge, assess severity, coordinate a fix, and publish advisories when appropriate. No guaranteed response SLA is promised at this stage.

Design priorities: secure parsers; resource/size limits; no XML external entity resolution; safe archive extraction; CSV formula safeguards; scoped remote credentials; scrubbed errors; dependency audit; least privilege and deterministic validation. Do not assume the software is audited or suitable for clinical or emergency decisions.
