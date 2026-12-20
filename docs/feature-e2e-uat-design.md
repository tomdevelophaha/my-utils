# Feature E2E/UAT utility

## Purpose

Speed feature iteration by generating requirement-linked acceptance cases and real repository-grounded tests during the existing feature plan. Reuse the project's language, fixtures, test runner and CI; update only impacted cases on later changes. This is an acceptance-coverage utility, not a fifth work tier or independent TDD authority.

## Design

The flow is scoped discovery → requirements/cases → actual tests alongside implementation → safe regressions → permission-gated real acceptance → honest closeout. Surface (web/API/CLI/native/library) and evidence lane (deterministic/real) are independent. Non-UI features need no artificial locale/device fields. Missing harness or automation capability stays an explicit blocker.

Keep the namespaced entry point short. Lazy references contain surface-specific recipes, manual matrix invariants and agent integration. JSON examples cover web and CLI/API; they are plans, not evidence. This library copy is Markdown/JSON only, deliberately excluding an optional matrix-validation runtime so that installation needs no packages, SDK or network.

Preserve the existing tier plan, TDD authority, verification/review and release gates. Adding the utility does not rewrite tier flows. A project may request automatic use by merging the supplied policy into its existing active rules. Installing a skill is not automatic invocation or a mandatory CI check.

Cross-agent use keeps repository-relative paths and uses ordinary host file/process/browser capabilities. The library follows its established namespaced frontmatter; a standalone copy for strict Agent Skills hosts uses the bare directory-matching name, as documented. No agent-specific tool name is required by the core procedure.

Generation does not permit paid calls, dependency installation, shared-data mutation, authentication bypasses or deployment. Real acceptance requires the actual consumer boundary and dependencies under test. Declared budgets do not enforce spending; enforceable aggregate caps, isolated state, cleanup and evidence remain prerequisites. Mocked tests never substitute for required real UAT.

## Scope

Add one skill directory, references/templates, this note and README discovery documentation. No installer, helper, work-tier or dependency-family changes are needed. The generic project runner and host capabilities are declared with degraded/manual/blocking fallbacks; no new external skill family is invoked.

## Acceptance checks

| Requirement | Check | Limit |
|---|---|---|
| Discoverable within the library | Namespaced frontmatter plus README entry; existing setup in disposable home links the directory | No live model loading claim |
| All materials travel with the skill | Resolve Markdown links and JSON examples through installed directory; no scripts, private details or machine paths | JSON validity is not test execution |
| Framework/agent neutral procedure | Review web/API/CLI/native/library cases and explicit-path fallback; no mandatory agent APIs | Host integration still required |
| Honest evidence and permissions | Review generation-only, missing-harness and exhausted-budget scenarios against skill | Simulated rule review is not product UAT |
| Existing library unaffected | All five existing shell suites pass; no work-tier edits | No production or provider actions |
| Focused review before commit | Read changed materials against vendored review criteria and inspect exact staged diff | Review findings must name concrete breakage |

The utility itself has no application UI, backend or executable feature. Product E2E is not applicable to this Markdown-only addition. Verification covers installation, portability structure, repository regressions and rule conformance; actual generated test execution belongs to the consuming project.
