# Project charter
## Mission
Define a neutral, declarative language for translating individual product intent into evaluable design requirements. External design, verification and manufacturing systems may consume results; the project itself standardizes neither equipment nor general design AI.

## Boundaries
v0.1 covers semantics, one restricted YAML binding, a versioned IR, a conformance model and an offline reference validator. It will illustrate apparel, electronics and mechanical objects with synthetic/public data. Full CAD, arbitrary physical prediction, production deployment, factory control, real regulatory certification and live manufacturing are out of scope. Printed electronics and multimaterial processes are research/profile inputs, not promises of one-piece manufacturing. Distinct candidate domains catalog supply, qualified manufacturing, and evidence coverage.

## Governance and releases
Owner approves name, licenses, phase gates affecting scope, and public draft release. PM maintains requirements, decision records, risks, milestones, issues, interoperability and evidence. English for canonical materials; Japanese for owner reporting. Codex is reserved for the reference/test stage after semantic and IR gates. Version normative statements, schemas, examples and evidence together. No protected or unrelated private records in public commits. Before adding technical contributions, adopt approved contribution/IP terms. See [Governance](../../GOVERNANCE.md).

## Success
Three contrasting examples use one semantic core and can be independently re-evaluated against pinned inputs. Each includes a feasible case and an explainable non-feasible or unknown case. A v0.1 release is a reviewable draft, not a certification. Target 2027-09-30 subject to M02 re-estimation and decisions. See [WBS](WBS.md).
