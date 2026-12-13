# Decision 0001: Licensing by artifact class
**Draft; no license selected or granted by this document.**

| Artifact | Option | Trade-off |
|---|---|---|
| Specification prose, diagrams | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode) (recommended) | Attribution and change notices; sharing and adaptation allowed, including commercial use; no patent or trademark license. |
| Specification prose, diagrams | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/legalcode) | Similar permissions plus compatible share-alike on distributed adaptations; may complicate reuse in standards with different licensing. |
| Reference code and test harness | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) (recommended) | Explicit contributor patent grant within its scope and termination terms; retain notices and mark modified files as required. It does not clear third-party patents or all implementations of the prose. |
| Reference code and test harness | [MIT](https://opensource.org/license/mit) | Short permissive license and notice retention; no express patent grant in the text. |

If approved, use separate LICENSE files and clear per-path notices. Decide explicitly whether machine-processable schemas, reusable examples and fixtures follow code terms or document terms; recommendation: Apache-2.0 for runnable/consumable artifacts, CC BY 4.0 for prose/diagrams. Keep external standards under their original terms, link rather than copying protected text, and audit third-party notices. A separate inbound contribution and standards-related patent policy must be approved before accepting contributions. Public GitHub visibility does not itself grant a general open-source license or patent clearance.
