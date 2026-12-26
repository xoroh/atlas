# AGENTS.md — Xoroh Atlas

Atlas is the reusable documentation engine and platform for the Xoroh
ecosystem. Skill: `.agents/skills/atlas/SKILL.md` (mandatory — read it before any task).

1. Work in this repository only; Kern, Axis, and other projects are separate — never access or modify them.
2. Never publish, release, tag, deploy, merge, push to `main` or `development`, change remote settings, or run destructive Git operations without explicit authorization.
3. No secrets in files, logs, or prompts. Never bypass failing checks.
4. Read the relevant skill and procedure before any consequential action; human approval is required before irreversible steps.
5. Preserve unrelated work; verify against `docs/adr/` and [the adopted baseline](ADOPTED_STANDARDS.md); report commands, results, failures, and approval requirements.

## Project guidance

[Docs map](docs/README.md) · [Local governance](GOVERNANCE.md) · [Xoroh public standards](https://github.com/xoroh/xoroh/tree/main/docs/standards)

Use local rules for implementation and releases. Keep work scoped to this project,
preserve unrelated changes, update affected docs and report checks and gaps.

## Follow-up during scoped work

Update affected local docs and checks with behavior changes. For unrelated actionable findings,
return a concise sanitized note to the operator for central triage with repository, path, impact
and a verification step. Stay in this checkout. Never publish a report automatically. Follow
the project's private reporting process for security issues.

[Skill index](.agents/skills/README.md) · [Governance guide](docs/governance-guide.md)

Follow the [documentation rule](docs/governance-guide.md#write-decisions-and-generate-reference-material). Explain decisions and operations. Generate code and API references from their source.
