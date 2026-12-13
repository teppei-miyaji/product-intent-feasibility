# Prior-art map — M00 screening, not a novelty determination
M01 must compare versions, concept mappings, loss at boundaries, and executable interoperability only where warranted. The initial hypothesis is a reproducible contract for product intent and feasibility assessment, not a new CAD, PLM, equation language, manufacturing ontology or solver.

| Target | Reuse candidate / key question |
|---|---|
| [ISO STEP AP242](https://www.iso.org/standard/84300.html) and [AP239 PLCS](https://www.iso.org/standard/78832.html) | Reference product geometry/PMI and lifecycle data; distinguish intent from released definitions. |
| [OMG SysML v2](https://www.omg.org/spec/SysML/2.0/) | Requirements, constraint/verification traceability; compare a profile against a new semantic core. |
| [Modelica](https://specification.modelica.org/) | Link equation-based physical simulation and verified output, not a replacement solver. |
| [AutomationML](https://www.automationml.org/about-automationml/specifications/) | Engineering and production system data as an adapter, not core intent. |
| [3MF](https://3mf.io/spec/) | Reference mesh/material/build artifacts. |
| [JSON Schema](https://json-schema.org/draft/2020-12/) | Structural validation for the binding; cannot decide practical feasibility alone. |
| [SMT-LIB](https://smt-lib.org/language.shtml) | Optional satisfiability adapter with explicit solver result and proof scope. |
| [MiniZinc](https://docs.minizinc.dev/en/stable/spec.html) | Candidate constraint/optimization adapter; compare expressiveness and rounding. |
| [QUDT](https://www.qudt.org/) | Quantity kinds, dimensions, conversion metadata. |
| [UCUM](https://unitsofmeasure.org/) | Stable unit code interchange; dimension equality alone is not kind equality. |
| [RDF](https://www.w3.org/RDF/) / [OWL](https://www.w3.org/OWL/) | Catalog relationships and provenance with open-world unknown; define closed search boundaries separately. |
| [SPDX](https://spdx.github.io/spdx-spec/) | Artifact provenance and license metadata, not physical feasibility. |
| [CycloneDX](https://ecma-international.org/publications-and-standards/standards/ecma-424/) | Investigate BOM interoperability for realized results, not mandatory authoring format. |
| [Generative Design](https://www.autodesk.com/solutions/generative-design/manufacturing) | Candidate-generation backend; measure whether intent survives export. |
| [Computational Design](https://www.csail.mit.edu/research/computational-design-and-fabrication-group) | Parameterized synthesis and fabrication constraints, not a serialization choice. |
| [Mass Customization](https://repository.hkust.edu.hk/ir/Record/1783.1-2130) | Compare design families and customization beyond component assembly. |
| [Design for Additive Manufacturing](https://www.iso.org/standard/67289.html) | General design guidance; process/material limitations need separately supported evidence. |
| [Digital Thread](https://www.nist.gov/programs-projects/digital-thread-manufacturing) | Trace intent, design, test and release; evaluate W3C PROV mappings. |
| [Digital Twin](https://www.iso.org/standard/75066.html) | Verification evidence/runtime integration; keep operational state outside core. |
| [Printed electronics](https://webstore.iec.ch/en/publication/26388) | Candidate capability profile; represent quality test envelope. |
| [Multi-material additive manufacturing](https://www.nist.gov/programs-projects/multifunctional-3d-printable-polymer-metal-composites) | Candidate capability profile; represent material, interface and process evidence independently. |

## Closest alternatives and decision
- [NISTIR 7626](https://www.nist.gov/publications/formal-representation-product-design-specifications-validating-product-designs): formal requirements linked to candidate design and validation; compare the Core Product Model and assembly model before designing referenced objects.
- [IDTA Asset Administration Shell submodels](https://industrialdigitaltwin.org/en/content-hub/submodels): Capability Description already relates required product/process capabilities to resource capabilities. Do not invent a parallel capability vocabulary before testing this adapter.
- [NIST Manufacturing Capability Definition](https://www.nist.gov/programs-projects/model-based-manufacturing-capability-definition): existing capability modeling; matchmaking alone is not a claimed differentiation.
- [OSLC RM](https://www.oasis-open.org/2021/07/06/requirements-management-v2-1-oasis-standard-from-the-oslc-open-project-is-published/): linking and requirements interoperability; compare before inventing traceability identifiers and mappings.
- [ISO 18629](https://www.iso.org/standard/35431.html): process descriptions for discrete manufacturing; adjacent downstream representation and the original acronym collision. [IEEE 1850](https://standards.ieee.org/ieee/1850/4383/) is electronic property verification, not product-intent specification.

M01-01 must compare adopt-as-is, thin SysML/AAS profile with adapters, and a standalone semantic core on an apparel and electronics case. Test version-pinned evidence and diagnostics for incomplete search, economic rejection and re-evaluation. Choose a new core only if the comparison shows a meaningful gap.
