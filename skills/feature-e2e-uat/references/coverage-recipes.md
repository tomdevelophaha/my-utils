# Generate the smallest meaningful feature acceptance set

These are prompts for case design, not a requirement to run every combination. Do not add unrelated feature requirements. Where behavior is unspecified, record the assumption or clarify consequential ambiguity.

## Baseline

- Primary: enter through the actual consumer surface (screen, endpoint, command or public API), perform the new action, observe the intended result.
- Negative/recovery: invalid input or realistic failure gives actionable feedback; deliberate correction/retry succeeds without duplicate effects.
- Existing behavior: the adjacent journey touched by the change still works.
- Every assertion should fail if its named requirement is broken. Avoid screenshot existence, page loads, status200 or prompt-substring-only acceptance.

## Stateful features

- Create/edit → verify durable payload and owner-scoped index → reload/reopen → same state.
- Export → parse downloaded actual file → compare full content/metadata → import through UI → continue → reload; original remains unchanged.
- Anonymous/ephemeral state versus signed-in persistence, where supported.
- Cancellation/deletion while saving does not resurrect data. Multi-user boundaries use separate disposable identities.
- Imported/synthetic preconditions may reduce paid calls, but do not claim a generated-then-exported roundtrip was tested by importing a fixture alone.

## Surface-specific checks

- Web: actual UI actions, accessible selectors, rendered results and backend state if relevant; existing browser runner, not a mandated framework.
- API: real server/handler boundary, method/path, status plus schema/content, auth, error/recovery, durable effects and idempotency. A handler unit mock alone is not deployed acceptance.
- CLI: actual executable/subprocess, argv/stdin, stdout/stderr and exit codes, files/state, invalid arguments and correction, interrupted operation if relevant. Test sandbox paths, not a real home.
- Native: supported app automation, OS permissions, actual windows/controls and durable state; simulator/device/desktop differences explicit. Follow host tool/GUI restrictions.
- Library: actual installed/public interface with realistic consumer inputs, errors and side effects. Label as library acceptance; do not claim UI journeys or deployed integration.
- Parameterize only real differences: runtime/OS/protocol/role for non-UI, locale/browser/device for UI when relevant. No required artificial locale/device values.

## AI/chat features

- Answer actual question first, obey requested brevity, retain known context, ask only material missing context.
- Corrections retract unsupported claims, accept user evidence, no hindsight credit.
- Unavailable history/data → acknowledge limit, no invented memory or facts.
- Explicit-consent behavior stays inactive until requested; review form → structured feedback → normal chat, preserving feedback through save/export/import.
- Render incremental answer prose, not only reasoning/spinner; require complete finish, no hidden stream errors, original turns plus exact saved answer.
- Unicode: actual non-ASCII content (curly apostrophe, em dash, CJK, emoji) across wire/browser/storage. An ASCII real answer is not Unicode coverage. Prefer deterministic Unicode capture regression plus real evidence only when budgeted.
- Semantic rubric: list concrete desirable/forbidden outcomes and inspect actual response; don't force exact generated prose unless the feature promises it. Phrase regexes alone do not establish all semantic claims.
- Count provider calls in setup, first answer, feedback, post-import continuation, failure/retry and every locale/device. Budget must include each; local browser POST count does not bound server retries.

## Access and side effects

- Signed out, expired permission and different-owner attempts; no cross-owner reads/writes or widening test login.
- External action: verify exactly-once intended effect, safe duplicate submit, refused unapproved action and cleanup.
- Mock third-party failures for deterministic recovery; real external acceptance only when authorized and isolated.

## Locale/device/accessibility

- Choose supported primary desktop+locale first; additional cases for changed layout/input/translation.
- Mobile viewport is not a physical phone/native share-sheet test. Browser upload is not an OS file-picker test.
- Keyboard focus, Enter/Shift+Enter, accessible control name, validation announcement, touch sizes where affected.
- Preserve locale and Unicode after reload/export/import. Use real dictionary/test IDs, not guessed translated selectors.

## Keep the distinction

Plan generated ≠ test implemented ≠ test collected ≠ test executed ≠ feature accepted. Pass only the exact assertions/lane/revision executed. A helper/file-title match cannot prove any of those transitions. Failed runs stay failed; diagnose, fix, then run under remaining/newly approved bounded allowance—no retries until green.
