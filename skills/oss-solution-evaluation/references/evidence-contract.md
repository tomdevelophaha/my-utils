# Evidence and decision contract

## Evidence ledger

For each material claim preserve candidate identity, exact version/commit, claimed capability, source URL or local fixture/source handle, publication/collection date, evidence type, observed result, uncertainty and scope. Distinguish repository popularity from component adoption; release age from active maintenance; upstream/vendor claims from independent reports. Do not manufacture ratings or transfer one implementation's outcomes to another.

Missing licence or unclear commercial/redistribution terms are unresolved policy gates. Report source-available versus OSS accurately; include relevant subcomponent/dependency licences and hosted-service dependence. Security signals and maintenance activity inform risk, not a guarantee. Do not apply universal star-count thresholds to niche projects.

## Compatibility checklist

- Required feature exists in the checked RELEASE, not only docs for main or a legacy pre-rewrite version.
- Language/runtime/platform/ABI, dependency/peer versions, deployment limits and transport direction fit.
- Data/credential/telemetry egress, tenant/auth boundaries, persistence and failure/cancellation semantics fit.
- Integration delta names the actual seam, glue code, new services, licences, operations, migration, exit path and rollback. An SDK bearing the right framework name is not proof that its adapter works in the needed direction.
- Protected behaviour is exercised, not merely protected file bytes. Unchanged files can still be bypassed by configuration, prompts or adapters.
- Source review yields a conditional verdict; distinguish technical blockers, policy blockers and evidence gaps.

## Proof labels

| Label | Establishes | Does not establish |
|---|---|---|
| Proposal | Plausible approach | API availability or fit |
| Released-source review | Inspected interfaces/constraints | Actual execution |
| Mocked contract smoke | Wiring/serialization on fixtures | Real feature or quality improvement |
| Real isolated integration | Named version works for exercised contract | Whole application/production reliability |
| Measured benefit | Declared baseline comparison on representative tests | Universal or future benefit |

Attach a proof label to each important claim; don't collapse them into one inflated badge. A fake candidate function passing is not testing the real library. Never substitute generated plausible output for execution. A subprocess exit0 does not prove assertions, effective query coverage or all callbacks succeeded.

## Reproducible experiment receipt

Record hypothesis, frozen baseline, pinned artifact/hash, environment and necessary setup, allowed scope, synthetic input provenance, actual commands/output, positive and failure-case assertions, mocks and exclusions, observed changes, costs/unknowns, artifact paths and verdict. Public read-only research does not authorize package execution. Isolated environments/prompts are not automatic OS/network sandboxes. Use synthetic data and reviewed dependencies; check inherited endpoints/credentials and lifecycle hooks. Budget research, execution and model inference separately.

The verifier does not edit the candidate or reinterpret missing results as success. Parent verification means read artifact/run safe reproducer or independently check a material claim, not repeat the worker's summary. If final checks cannot run, describe the actual evidence tier and approval required.

## Example: popular package, wrong release

Project needs Node20 serverless distributed cancellation and prohibits new persistent services. Package A's stable1.4 is single-process; distributed support exists only in unreleased2.0 requiring Node24. Verdict: reject for this contract regardless of stars. Package B's released0.8 supports Node20 but requires Redis: conditional on an explicit architecture change, not drop-in. Compare a current-DB cancellation flag as an unimplemented alternative. A mock cancellation demo and unchanged-file hashes do not establish real cancellation, tenant isolation or billing correctness. Report no qualified drop-in if appropriate; propose a bounded authorized test, not a forced winner.

## Stopping and delivery

Stop when a qualified recommendation is supported at the agreed proof level, explicit budget is exhausted, or a prerequisite/permission blocks progress. At a deadline provide current decision and limitations. A blocked source is not zero results; no relevant retrieved candidate is not proof none exists. Snapshot the correct run before mutable caches change; disclose noisy/effective queries and omissions. Use a concise user summary plus evidence artifacts, not transcripts. Keep project-specific decisions and incident logs out of this reusable skill.
