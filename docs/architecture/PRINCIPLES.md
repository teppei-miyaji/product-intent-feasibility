# Design principles

1. **Declarative product intent.** A product states desired behavior without invoking a tool or process.
2. **Domain-neutral core.** Domain-specific rules belong to profiles.
3. **Vendor-neutral core.** Named providers are optional bindings.
4. **External objects.** Geometry, parts, materials and process capabilities have typed versioned references.
5. **Selection policies.** Represent required, optional, forbidden and automatic selection separately.
6. **Quantities.** Type dimensions/quantity kinds, value precision and unit conversions.
7. **Constraints.** Represent dependency, exclusion and physical checks separately.
8. **Optimization.** Separate hard requirements from objectives, ranking, priorities and ties.
9. **Diagnostics.** Return structured reasoning with source IDs and provenance.
10. **Catalog evolution.** New verified capabilities can be registered without rewriting the language.
11. **Replay and provenance.** Pin semantic version, input digests, catalogs, profiles and backend identity/options.
12. **Backend boundary.** No machine or vendor operations in core documents.
13. **Interoperability.** Reuse standards where semantics can be preserved.
14. **Neutral governance.** No mandatory organization-specific service or IP assumption.
15. **Safety and quality.** Express jurisdiction, date, evidence needs and authority; never imply certification.
16. **Lifecycle.** Represent repairability, end-of-life and recovery targets.

Serialization is not the semantic model. YAML is a candidate binding; normalize into a versioned typed model. Do not silently coerce units, duplicate keys, or conflicting references. JSON Schema can check structure, not feasibility.
