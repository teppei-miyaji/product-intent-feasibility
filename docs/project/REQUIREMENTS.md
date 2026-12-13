# Initial requirements baseline (proposed)

| ID | Requirement | Acceptance evidence |
|---|---|---|
| R-01 | Declarative product intent. A product states desired behavior without invoking a tool or process. | Equivalent inputs give equivalent normalized results. |
| R-02 | Domain-neutral core. Domain-specific rules belong to profiles. | One core handles the [smartphone, ultralight backpack and coordinated upper/lower garment cases](OWNER-ACCEPTANCE.md). |
| R-03 | Vendor-neutral core. Named providers are optional bindings. | Swap synthetic providers without editing intent. |
| R-04 | External objects. Geometry, parts, materials and process capabilities have typed versioned references. | Resolve all types and report missing references. |
| R-05 | Selection policies. Represent required, optional, forbidden and automatic selection separately. | All four cases produce distinct expected outcomes. |
| R-06 | Quantities. Type dimensions/quantity kinds, value precision and unit conversions. | Compatible quantities normalize; incompatible units fail. |
| R-07 | Constraints. Represent dependency, exclusion and physical checks separately. | Contradictions are diagnosed with stable requirement IDs. |
| R-08 | Optimization. Separate hard requirements from objectives, ranking, priorities and ties. | Fixture distinguishes Pareto trade-off, priority and hard violation. |
| R-09 | Diagnostics. Return structured reasoning with source IDs and provenance. | Versioned diagnostic exposes reason and implicated constraints. |
| R-10 | Catalog evolution. New verified capabilities can be registered without rewriting the language. | New snapshot enables prospective re-evaluation of the same input. |
| R-11 | Replay and provenance. Pin semantic version, input digests, catalogs, profiles and backend identity/options. | A replay manifest identifies all influential inputs and tolerance. |
| R-12 | Backend boundary. No machine or vendor operations in core documents. | Two stub backends consume one versioned IR. |
| R-13 | Interoperability. Reuse standards where semantics can be preserved. | Mapping report identifies preserved and lossy fields. |
| R-14 | Neutral governance. No mandatory organization-specific service or IP assumption. | Offline validation uses open specifications without service credentials. |
| R-15 | Safety and quality. Express jurisdiction, date, evidence needs and authority; never imply certification. | Missing evidence or failed safety gate prevents approval classification. |
| R-16 | Lifecycle. Represent repairability, end-of-life and recovery targets. | Backpack example states independent repair and recycling requirements. |
| R-17 | Cover whole-product redesign beyond fixed module selection. | Under changed requirements, show electronics enclosure and layout, backpack fabric and load-path choices, and fit/material choices across the garment set. |
| R-18 | Keep parsing, reference resolution, synthesis, validation, optimization and downstream manufacture distinct. | Trace one input through each defined interface; no production actions. |
| R-19 | Keep YAML separate from the versioned model. | Compare normalized model/IR for semantically equal inputs. |
| R-20 | Publish stable governance, WBS, risks and evidence with decisions. | Repository readback, conformance reports and release notes linked by case/requirement ID. |

## Independent research requirements
- F-01: Define the feasible envelope relative to catalog, assumptions, date, scope and jurisdiction.
- F-02: Provide disputed/conflicting requirements and evidence behind exclusions.
- F-03: Separate economic infeasibility from technical infeasibility by evaluating budget as a named policy.
- F-04: Distinguish a proved physical contradiction from an exhaustive finite-catalog failure, and neither from an incomplete search.
- F-05: Return distinct missing evidence, missing capability data, unsupported model, and timeout/unknown reasons.
- F-06: Generate a human-reviewable R&D gap report with target capability, blockers and an evidence request; do not promote it to proven technology.
- F-07: Version capability registration and require evidence, applicable ranges and sign-off status.
- F-08: Replay a frozen evaluation and separately re-evaluate against a new snapshot; report differences and retain history.

Acceptance: one fixture per F item, including exactly the same intent moving from catalog gap to candidate-feasible after a new profile, without changing the historical run. Frontier study: [initial model](../research/FEASIBILITY-FRONTIER.md).
