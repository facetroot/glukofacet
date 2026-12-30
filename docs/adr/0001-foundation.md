# ADR 0001 — Foundation decisions

Status: accepted discovery decisions, subject to future public RFC changes.

Use TypeScript-first, pnpm Workspaces, Node.js with browser-compatible core, SDK and CLI distribution, hybrid specification model, in-memory storage and a storage port, independent analytics module, Apache-2.0, and FHIR R4 as primary external interoperability standard. Keep the library independent of Glukoscope. Python follows stable TypeScript contracts. Trade-offs: avoid maintaining two initial SDKs; hybrid specs require parity checks; no mandatory persistence simplifies adoption but leaves durability to consumers.

Do not implement until canonical models, source fixtures, supported mappings and safety boundaries are reviewed.
