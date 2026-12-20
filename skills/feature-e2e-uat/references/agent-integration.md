# Agent integration

The workflow body requires no agent SDK, named host tool, paid API or particular test framework. Use the host's authorized file/process/browser capabilities. This repository copy contains Markdown and JSON only; it has no Python helper dependency.

## In this library

The repository's installer links the entire skill directory, including references and templates. Run its existing setup command from the library checkout. The library convention is frontmatter `name: my-utils:feature-e2e-uat`; its explicit Claude invocation is `/my-utils:feature-e2e-uat`.

Installing the skill only makes it discoverable. It does **not** modify the feature tiers or automatically invoke it for every project. To request default use, merge the project policy below into the project's existing active instruction file. Never overwrite rules, create a higher-priority file that hides them, or change global agent settings without permission.

## One project-owned portable copy

Copy this complete skill directory into the target repository at `.agents/skills/feature-e2e-uat/`. The source is `skills/feature-e2e-uat/` in this library checkout. No absolute checkout or home path belongs in the rule.

Merge [../templates/project-policy.md](../templates/project-policy.md) into the existing AGENTS.md, CLAUDE.md or the host's other supported project-rule mechanism. The snippet gives an explicit repository-relative path, so native skill discovery is optional. If placed elsewhere, update that path.

The repository uses namespaced frontmatter, which is not the strict portable Agent Skills name format. **For a standalone copy in a host requiring strict Agent Skills metadata, change only `name:` to `feature-e2e-uat`** (matching the directory). Keep the complete body/references/templates. Do not modify the namespaced source in this library to configure another host.

## Host-specific discovery

- Claude Code supports project skills in `.claude/skills/feature-e2e-uat/`; use that location or the existing library setup and adjust the project rule as appropriate.
- Codex and other AGENTS.md readers can use the common `.agents/skills/` location where supported. When native discovery is absent, the explicit SKILL.md path still works through ordinary file reads.
- Hermes or any agent that reads Markdown can load the same standalone procedure from a supported skill location or explicit project path. Host tool policies remain authoritative.
- An agent without skills can be asked: "Read `.agents/skills/feature-e2e-uat/SKILL.md` and apply it to this feature using this repository's existing test harness."

Resolve linked files relative to the loaded skill directory; don't execute relative helper commands from the user's unrelated project directory. Actual generated tests run using the target project's runner, not this skill library.

## Verification boundary

Repository installation checks prove the directory is linked and files resolve. They do not prove live discovery/model compliance in another agent or product UAT. Automatic invocation is instruction-driven, not a watcher or mandatory CI gate. If a host cannot read a required rule or run the required test surface, report the blocker. No browser/provider test is authorized by installation.
