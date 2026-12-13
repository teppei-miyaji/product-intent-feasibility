# Product Intent and Feasibility Language (PIFL)
**Status: Draft / Pre-standard.** This is not an ISO, IEC or IEEE standard and does not claim conformance or affiliation.

The project aims to describe what a physical product should do and how candidate designs can be evaluated, independent of the vendor or machine used to make it. It targets whole-product redesign for small-batch, rapid production, not just selecting prebuilt modules. The [owner acceptance cases](docs/project/OWNER-ACCEPTANCE.md) are a smartphone, an ultralight backpack, and a coordinated upper-and-lower garment set.

A specification declares requirements, permitted or prohibited components, quantities, constraints, objectives and evidence needs. Geometry, parts, materials and process capabilities are referenced rather than embedded. A downstream system can resolve references, generate candidates, check constraints, and produce a versioned design IR or structured explanation. The language does not run a factory, issue machine instructions, or certify safety.

Start with the [Charter](docs/project/CHARTER.md), [principles](docs/architecture/PRINCIPLES.md), [requirements](docs/project/REQUIREMENTS.md), [WBS](docs/project/WBS.md) and [prior art map](docs/research/PRIOR-ART.md). Work-in-progress documents and examples are not implementation requirements unless explicitly marked normative.

Specification prose and diagrams use CC BY 4.0. The reference implementation, machine-readable schemas and executable conformance tests use Apache-2.0. See [Licensing](LICENSE.md) for exact scope. Outside contributions are not yet open.
