---
name: my-utils:feature-e2e-uat
description: "Use when building a feature, changing observable behavior or generating E2E/UAT tests. Map requirements to cases, author tests in the existing harness, verify safe regressions and report real acceptance separately. Explicit trigger: /my-utils:feature-e2e-uat."
---

# Feature → E2E/UAT

Generate requirement-linked acceptance cases and executable tests during the existing feature workflow. Reuse the project's language, runner, fixtures and CI. This procedure has **no agent SDK, model vendor, tool name, web framework or test-runner dependency**. This repository copy is Markdown-only; it requires no validator runtime. Agent installation/activation belongs in [references/agent-integration.md](references/agent-integration.md), not in the testing procedure.

## When to use

Use for new features, user-visible changes and acceptance-test generation. Resume the existing pack on iteration; update only impacted cases. For docs/internal changes with no observable behavior, record why E2E is not applicable in the existing plan/PR instead of creating empty files. Backend and CLI changes require API/CLI acceptance, not artificial UI tests.

This skill owns acceptance coverage—not feature design, a second review pipeline, deployment or production permission. Generation-only requests stop after authoring and safe validation/collection. Never interpret skill invocation as permission to install dependencies, bypass authentication, mutate shared data, deploy or spend on providers.

## Deliverables

- Acceptance matrix: **requirement → case → actual test file/title → surface/lane → status/evidence**.
- Real runnable tests with concrete actions and assertions, using existing helpers.
- Smallest useful regression set and an explicit plan for any permission-gated tests.
- Closeout: tested, failed, blocked and remaining; exact target/revision and evidence.

Use the project's existing test-plan format if sufficient; avoid a parallel tracker. Otherwise use `docs/testing/<feature>/acceptance.json` and `.md`. [templates/acceptance.example.json](templates/acceptance.example.json) is a web example; [templates/acceptance.cli-api.example.json](templates/acceptance.cli-api.example.json) shows non-UI cases. Both are examples, never execution evidence.

## 1. Discover once

Batch-read the requirement/spec, changed scope, nearest relevant test, its fixture and selected runner/CI config. Expand only for an unresolved dependency; reuse and recheck the project's known harness map on later features. Do not request information already retrievable or expose secrets. Identify the actual consumer entry point and supported execution capabilities. Missing access/harness is a specific blocker, not permission to invent APIs or infrastructure.

## 2. Generate the minimum meaningful cases before coding

Give requirements stable IDs (`R1`) and cases stable IDs (`E2E-01`). Each case names preconditions, actual actions/requests/commands, externally observable assertions, test path/title, surface, lane and relevant execution variants.

**Surface** is `web`, `api`, `cli`, `native` or `library`. A public library integration test is not a claim of UI UAT; where a higher consumer boundary exists, test it too. **Lane** is `deterministic` (controlled dependencies) or `real` (actual entry point and dependencies under acceptance). They are independent: a browser test can be mocked, a CLI test can be real. Existing matrices using `real_ui` can be interpreted as real/web; preserve their existing project tooling.

Use [references/coverage-recipes.md](references/coverage-recipes.md) selectively. Classify primary, failure/recovery, state/persistence, auth/isolation, locale/device/accessibility and external/AI dimensions as **required with cases** or **not_applicable with reason**. Every requirement needs coverage, including reused cases whose assertions were checked. Include a primary journey and a realistic failure/recovery path where relevant. Avoid generic page-load/HTTP200/exit0-only assertions and tautologies.

Do not generate a Cartesian product. Start with a representative journey; add language, browser, OS, runtime, protocol, role or device variants only when behavior differs. Non-UI cases need no locale/device fields; omit `variants` for one default run. Synthetic imports can reduce paid setup but cannot prove a generated/exported roundtrip.

## 3. Implement alongside the feature

Verify that every imported helper, selector, endpoint and command actually exists. Extend the existing runner/fixtures; don't force Playwright, pytest, a particular language or the bundled example JSON format on the project. No pseudocode, unconditional skips or TODO tests represented as completed automation. Missing infrastructure: add only the smallest authorized harness or report the blocker.

Follow the project's TDD authority. Observe meaningful failure before implementation when feasible, or document the negative control that demonstrates detection. Typecheck/compile and collect/list/discover the cases through the real runner; zero selected cases is not success. Check CI selects the correct config without widening a destructive/shared suite.

## 4. Execute by capability and permission

**Safe regressions:** inspect setup/teardown, environment loading, data deletes and network access before calling a test safe. Use disposable state and the relevant subset plus affected regressions. Canned responses establish only the paths genuinely exercised, not real provider behavior, persistence or recovery elsewhere.

**Real acceptance:** exercise the actual consumer boundary and verify outputs plus side effects: visible UI, response payloads, command stdout/stderr/exit codes, public API results and durable state as applicable. Do not mock the behavior being accepted. Exact target/revision and the tested variants belong in evidence. For web/native use the host's authorized automation capabilities; for API/CLI/library use its available runner/process tools. Respect host-specific GUI policies and locked/unavailable sessions; never bypass them. Tool unavailability is a blocker, not an excuse to substitute unrelated evidence.

AI/streaming cases add actual incremental consumer-visible output, semantic review and saved/wire equality where relevant. Regexes or model judges are supporting evidence, not blanket semantic proof. Ordinary features require no AI provider calls.

Before paid, shared-state or external-effect execution, require approved scope/target, isolated data/identity, timeout, cleanup and enforceable aggregate limits. Count setup, workers, repeats, variants, SDK retries and failed attempts. For paid APIs, enforce stable run allowance and call/token ceilings below retries, zero automatic retries and revocation/receipts. For other side effects, use the project's corresponding approval/idempotency/audit limits. A JSON ceiling is an authored estimate, **not enforcement**; missing enforceable guards blocks that lane. Don't change IDs to replenish exhausted approval.

Reuse approved remaining allowance without repeated questions, but never expand it silently. On failure inspect evidence before further spend. Verify cleanup and durable usage where applicable, remove temporary approval, preserve audit rows. Runner termination may prevent cleanup; verify state instead of promising cancellation guarantees.

## 5. Keep iteration fast and honest

Update only changed requirements/cases. Reuse unaffected evidence with its original revision; don't claim old evidence covers changed behavior. Run the smallest relevant safe subset first. Fold acceptance review into the existing review, not a separate ceremony.

Validate the matrix using the project's existing tooling or the checklist in [references/manifest-format.md](references/manifest-format.md). This skill ships no runner or validator. Resolve supporting files from the loaded skill directory, not the project's working directory; do not assume a machine-specific installation path.

## Fallbacks

| Dependency | Absent or unavailable |
|---|---|
| Existing test runner / fixtures | Discover the project's actual commands and public entry points. Add only the smallest authorized harness; otherwise report the exact blocker. Never invent test APIs or count zero collected cases as success. |
| Browser / native automation | Use host-authorized capabilities for the required surface; if unavailable, mark that coverage blocked. API/mock evidence cannot replace required UI acceptance. |
| Matrix validator | Check requirement mapping, case metadata, paths, applicable variants and evidence using the linked checklist. Do not install a service or silently skip coverage. |
| Cross-agent skill discovery | Load this SKILL.md by its repository-relative path through the host's file reader and merge the supplied policy into existing project rules. Discovery instructions are not a hard CI gate. |

## Closeout gate

Report implemented separately from accepted. Acceptance requires all required cases passed in the correct lane with real evidence; otherwise name the failed/blocked/untested cases. Unit/mock counts are not real UAT. Keep first-attempt failures visible. State target/revision, passed scenarios, remaining scenarios, external usage if any and evidence links. Production release remains a separate authorization.

This is an agent-guided workflow, not a watcher or mandatory CI gate. Loading/discovery and automatic invocation are agent-specific; a repository rule can request use, but cannot force every agent. Never claim installation or live verification in an agent that was not tested.
