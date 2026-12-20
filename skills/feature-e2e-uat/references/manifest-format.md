# Acceptance matrix contract and manual validation

Use the project's existing format if it carries the fields below. This skill ships examples, not a schema validator, runner or execution evidence.

## Minimum contract

- Stable requirements with an observable behavior for each ID.
- Cases with ID, requirement IDs, title, preconditions, concrete steps and assertions.
- Actual repo-relative test path and test identifier/title.
- Independent lane (`deterministic` or `real`) and surface (`web`, `api`, `cli`, `native`, `library`). A mocked browser test is deterministic; a real CLI needs no browser.
- Status: planned, implemented, passed, failed or blocked; blocked requires a reason.
- Primary, failure/recovery, state/persistence, auth/isolation, locale/device/accessibility and external/AI dimensions: required with case IDs, or not applicable with a reason.
- Optional relevant execution variants. No variants means one default run, conventionally `[{}]`, not every runtime/device. Do not force locale/device onto non-UI cases.
- Explicit provider call ceilings when paid calls are needed; otherwise zero. Count every setup/retry/worker/variant externally, not just the number of case rows.

## Checklist before calling a pack complete

1. IDs are nonempty/unique; every requirement has at least one case and every referenced ID exists. No silently unmapped requirement or unclassified dimension.
2. Each assertion would fail when the requirement breaks. Check a meaningful pre-fix failure or negative control where feasible. A canned answer cannot establish model correctness.
3. Planned paths may not exist yet. Implemented cases require an actual file and test identifier; compile/typecheck and real runner collection verify more than file presence. Zero selected cases is a failure.
4. Paths stay inside the project, including symlinks. Supporting skill references resolve relative to the skill, not the project working directory. Do not expose credentials or machine-specific paths in shareable matrices.
5. Executed cases record target, exact revision, command, artifact, matching result and exact tested variants. Split partially executed matrices. Retrieve actual artifacts before relying on a reported pass.
6. Real acceptance has no response mocks for the behavior under test. Real web/UI evidence is not interchangeable with mocked transport, handler units, simulator-only checks or library tests.
7. A no-provider case reports zero calls. Positive ceilings require actual attempts within the aggregate allowance and durable usage/approval receipts. Failed pre-provider execution can use zero attempts; a successful provider-dependent case cannot.
8. The matrix does not enforce spend or authorize external writes. Require underlying caps, isolated identity/state, timeouts and cleanup appropriate to actual side effects before executing.
9. Historical results retain their original revision. Generation, implementation, collection, execution and acceptance are separate states. Failed first attempts remain visible.

## JSON examples

The templates retain `schema_version: 1` for optional project tooling. The web example uses legacy `real_ui`, meaning real/web; new cases should separate lane and surface as in the CLI/API example. No helper is included or implied. If the project already has a validator, adapt the examples to it; otherwise check the same invariants manually in Markdown or JSON. Do not build a new validation framework just to use this skill.
