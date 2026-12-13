# Work breakdown and release plan

Provisional dates; M00 target assumes timely naming decision. Release is contingent on M13 and owner approval. Reserve Sep 13–30 for integration and editorial corrections.

| ID | Work package | Dependencies | Deliverable | Exit evidence | Target |
|---|---|---|---|---|---|
| M00 | Launch | — | Charter, named repo, baseline WBS, license decision log | Owner approves public name; publication exposure reviewed; first commit and issues/milestones read back | 2026-12-20 |
| M01 | Prior art | M00 | Comparison matrix, AD decision reuse/profile/new core | 20 requested topics + closest projects sourced; overlap, losses and interoperability tested on 2 examples | 2027-01-31 |
| M02 | Requirements | M01 | Traceable baseline and acceptance fixtures | Each requirement has owner, source, method and acceptance; estimates rebaselined | 2027-02-21 |
| M03 | Concept model | M02 | Domain model and evaluation boundaries | Independent walkthrough covers 3 domains with one core | 2027-03-21 |
| M04 | Syntax/semantics | M03 | Normative draft, YAML profile and model mapping | Round-trip test cases including duplicate keys, ambiguous literals and unsupported inputs | 2027-04-25 |
| M05 | Quantities | M03 | Quantity and unit profile | Exact and tolerant conversion, kind/dimension mismatch and offset units tested | 2027-04-25 |
| M06 | External objects | M03 | Asset reference, catalog and capability model | Four object classes resolve at pinned versions; missing/stale records diagnosed | 2027-05-16 |
| M07 | Constraints | M04/05/06 | Selection and constraint semantics | Conflicts, dependencies and hard physical rules externally traceable in fixtures | 2027-06-06 |
| M08 | Optimization | M07 | Objective and ranking semantics | Lexicographic and Pareto fixtures distinguish hard requirements; ties and non-determinism modeled | 2027-06-27 |
| M09 | Diagnostics | M07 | Reason codes and evidence output | Proof scope, catalog gap, insufficient evidence and budget failure distinguished | 2027-06-27 |
| M10 | Feasibility frontier | M06/08/09 | Versioned frontier definition and test cases | Frozen replay, prospective re-evaluation and R&D-gap extraction independently demonstrated | 2027-07-18 |
| M11 | Design IR | M04/05/06/08/09 | Versioned IR, adapters and replay manifest | Round-trip preservation/loss report; no vendor dependency; semantic/IR gate before implementation | 2027-07-18 |
| M12 | Reference | M04–M11 | Offline reference validator and tests | Pinned/runtime reproducible; conformance fixtures pass and artifact readback matches | 2027-08-22 |
| M13 | Cross-domain | M12 | [Smartphone, ultralight backpack, and coordinated upper/lower garment acceptance reports](OWNER-ACCEPTANCE.md) | Each owner case has a qualifying and an explainable diagnostic case, a replay manifest, and a recorded owner result; no manufacturing or certification implied | 2027-09-12 |
| M14 | v0.1 Draft | M13 + owner approval | Tagged draft, changelog, evidence, release notes | Clean release review, decisions/licensing recorded, owner accepts and remote tag verified | 2027-09-30 |
## Baseline measurement
Every package has three acceptance checkpoints: .1 artifact committed (30%), .2 listed exit evidence linked and reviewed (40%), .3 package accepted and read back (30%); no partial credit inside a checkpoint. Explicitly track blocked checkpoints. Baseline weighting across packages: M00–M14 = 5,10,7,8,9,6,7,8,5,6,7,7,7,5,3 percent; weighted sum of accepted checkpoints is overall progress. Prep work and local drafts do not count as committed. Work-in-progress percent is not conformance or implementation percent. PM proposes any baseline change with archived before/after totals; owner approves scope/date changes.

## Milestones to create in GitHub
1. M00 launch — 2026-12-20.
2. M01–02 research / requirements baseline — 2027-02-21.
3. M03–07 semantic core — 2027-06-06.
4. M08–11 optimization, diagnostics, frontier and IR freeze — 2027-07-18.
5. M12–13 validator and cross-domain evidence — 2027-09-12.
6. M14 v0.1 Draft — 2027-09-30.
