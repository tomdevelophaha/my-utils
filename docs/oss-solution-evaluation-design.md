# OSS solution evaluation utility

## Purpose

Add a reusable research/selection utility, not a fifth implementation tier.
It supports an existing codebase or an explicit greenfield target architecture.
The output is an evidence-backed next-stage decision, including no qualifying
candidate or insufficient evidence, rather than a forced adoption.

## Design

The sequence is project contract → bounded discovery/adoption/native-alternative
review → aggregated shortlist → fresh compatibility review → authorized isolated
experiment → independent evidence verification → recommendation. Small tasks may
run serially; missing required independent coverage stays visible.

Keep the entry point short and namespaced. Two lazy references carry agent work
orders and evidence/proof contracts. Research-engine and platform-router skills
are optional host capabilities, not vendored code or installation dependencies.
Each has a fallback; explicit user requirements cannot be silently substituted.
The existing installer links the entire directory, including references.

No package downloads/execution, paid services, private-data transmission, project
changes or deployment are authorized by merely asking for research. Do not
interpret a public README as permission. Released-source inspection, mock smoke,
real isolated integration and measured benefit are distinct proof levels.

## Alternatives

- A tool-specific optimizer audit is too narrow for arbitrary project needs.
- Another research engine duplicates existing acquisition tools.
- A hard dependency on one agent runtime prevents reuse on other machines.

The selected approach is portable orchestration guidance with honest fallbacks.
The repository copy uses its established namespace and discovery-description
convention; upstream runtime-specific installations need not be changed.

## Verification

The original authoring used Superpowers writing-skills behavioural controls:
fictional scenarios identified inconsistent separation of discovery and
compatibility, and skill-present decisions followed the ordered stages. These
are simulated planning checks, not live research or production compatibility
claims; no benchmark scores or private session artifacts are published here.

Repository acceptance: installer exercised with a disposable home/target;
all five shell suites; fallback-guard regression for the four new optional skill
names; both supporting links resolve; valid namespaced frontmatter; focused
review. Behavioural portability check must disclose absent required engines,
retain no-execution boundaries and avoid unsupported compatibility claims.
