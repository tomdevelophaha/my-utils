# linus-taste — design note

## Why a second Torvalds-voiced skill exists

The vendored bare-named review skill answers one question: *given this code,
what is wrong with it?* It is wired into all four work tiers as the review step
of the spine (verification → review → closeout). Its scope rule is deliberately
narrow — review exactly what you were handed, do not speculate about the rest of
the diff.

That leaves a gap the tiers never cover: judging a **request** before any code
exists. "We should add a caching layer." "This needs a plugin system." "Let's
make the config polymorphic." By the time such a proposal reaches the review
step it is already implemented, and a review that says *the data structure is
wrong* arrives a day late.

`linus-taste` fills that gap. It runs the three gate questions and a five-layer
decomposition against a proposal, and terminates in a Worth Doing / Not Worth
Doing verdict. It also accepts code, but grades it as *taste* — one rating, one
fatal flaw, one direction — rather than producing the severity-ranked
`file:line` finding list the review skill owns.

## Why not merge the two

Three reasons:

1. **The spine would change silently.** Editing the vendored skill alters the
   review step of `super-quick`, `bugfix`, `new-feature` and
   `long-running-job` on every machine that has run `setup.sh`. A proposal-
   judging preamble is wrong there — at the review step the code is already
   written, and the answer "this was not worth building" is not actionable.
2. **Different output contracts.** Fan-out review needs severity labels and
   `file:line` so a caller can merge and rank findings it did not watch being
   produced. A design verdict needs the opposite: one judgment, not a list.
3. **Different failure modes.** The review skill guards against vague findings
   ("could be fragile"). This one guards against agreeable design help — the
   failure is enthusiastically planning something that should not be built.

## Naming

The directory cannot be `linus`. `setup.sh` links `skills/*/` and then
`vendor/skills/*/` by basename into one flat target directory; a `skills/linus/`
is created first and then relinked away by the vendor entry, so it would never
load. Bare directory `linus-taste`, namespaced frontmatter
`my-utils:linus-taste`, invoked `/my-utils:linus-taste`.

## Fallback-guard interaction

`tests/test-fallbacks.sh` treats a lowercase `\blinus\b` token in a skill *body*
as an external dependency needing a declared fallback. The word boundary means
`linus-taste` would match too. The body therefore never writes the slug in
lowercase and never names the review skill — it has no cross-skill dependency,
so it correctly needs no `## Fallbacks` table. Frontmatter is exempt from the
guard, so the description and triggers may say it freely.

## Deliberately not included

- **No Fallbacks table.** It depends on nothing. Adding a row for a dependency
  it does not have would be a lie the guard cannot detect.
- **No tier integration.** It is not in the escalation chain and no tier calls
  it. It is invoked directly, by a human, on a proposal.
- **No board interaction.** Judging a proposal is not work; there is no card.
