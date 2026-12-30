# Experimental diabetes data specification — draft 0.1

Status: proposal only, not a released normative schema. The specification and future runtime will be Apache-2.0. JSON Schema and TypeScript types must be kept consistent with automated checks; published versions will define semantics, examples and compatibility.

First implemented type: glucose reading (CGM and capillary). Proposed other domains: insulin, nutrition, medication, activity, device and contextual events; these are intentionally not operational in 0.1.

Canonical envelope requirements to design: event ID/version/type; source and provenance; observed time and optional received/import time; original and normalized value/unit; measurement source and quality; explicit synthetic marker. Define subject scoping and time zone ambiguity; no generated missing values; transparent rejection and conflict behavior.

FHIR R4 is the primary external standard; define mappings and tests for supported CGM and capillary observations, preserving provenance and reporting loss. Other domains and actual machine-readable schemas need RFC review. No implementation or clinical conformance claim is made here.
