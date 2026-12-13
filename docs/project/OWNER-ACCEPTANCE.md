# M13 owner acceptance: three product cases

These are the three products selected for hands-on owner evaluation of the PIFL specification workflow. UL means ultralight. The acceptance result is a review of the language, candidate and explanation, not evidence of manufacture, fit on a real person or regulatory compliance. Use synthetic measurements and an evidence catalog only; never commit actual body measurements, personal usage data or identities.

| Case | Intent to author and change | What the owner should be able to inspect | Diagnostic exercise |
|---|---|---|---|
| UAT-01 Smartphone | Set weight and battery life with a stated use profile. Mark an unwanted function forbidden. Change the relative priority of runtime and weight without fixing an enclosure or layout. | Compare two generated candidate descriptions for enclosure/internal arrangement, mass and runtime. Trace why the function, part or design option was included or excluded. | Remove the thermal or ingress evidence for a candidate and verify the resulting unknown is distinguishable from a model-proven constraint violation. |
| UAT-02 Ultralight backpack | Set usable capacity, expected load, torso-fit range and empty pack mass. Choose which among durability, rain protection and repairability are hard requirements or preferences. | Compare fabric, seams, harness and reinforcement choices, their evidence bounds, and the trade-off between empty mass and load capability. | Tighten the mass target until no qualified candidate remains in the pinned catalog, and verify the explanation does not claim physical impossibility. |
| UAT-03 Coordinated upper and lower garments | Author one set with separately sized top and bottom, synthetic fit ranges and shared use conditions. Set mobility, material exclusions and desired warmth or breathability. | Inspect each garment's fit and material choices and shared constraints, such as overlapping layers or mobility across the waist during a defined movement. | Introduce a conflicting fit or material rule for one garment; verify that the diagnostic identifies the garment and requirement, without rejecting unrelated choices. |

For each case:
1. Author a baseline and one variation with the same semantic core and no vendor-specific binding.
2. Compare normalized intent, selected references, objective trade-offs, and requirement-to-evidence links.
3. Run both a qualifying and a diagnostic fixture. Preserve a replay manifest with input, profile, catalog and rules versions and expected outcomes. Missing evidence must not silently pass.
4. Record owner result as pass, fail or blocked, with the exact requirement and observed versus expected behavior.

Parameter values for synthetic fixtures are set during M02 and versioned; this document assigns no real product targets. The mechanical fixture may remain an internal regression test, but cannot substitute for any of the three owner cases. M01 may start with the smartphone and garment examples; M13 covers all three.
