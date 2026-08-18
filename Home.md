# Manus Prompt Engineering Skill

The **Manus Prompt Engineering Skill** helps Claude design and audit high-reliability prompts for Manus AI performing engineering, release, production, security, documentation, and operational work.

It is built for tasks where authorization boundaries, exact state, evidence quality, or irreversible actions matter. The skill turns those concerns into explicit gates, stop conditions, controlled status language, validation steps, and auditable final reports.

## What the skill does

Use the skill to:

- write or improve a Manus prompt;
- audit a Manus execution or screen recording against its prompt;
- distinguish operational success from authorization compliance;
- prevent hidden writes during read-only investigations;
- separate repository, runtime, checkpoint, deployment, and rollback identity;
- design safe OAuth or sensitive-entry user handoffs;
- gate merge, checkpoint, publish, deploy, restore, and rollback actions;
- investigate whether a platform capability is proven, unsupported, or simply unverified;
- reconcile Manus's final claims with the actions and evidence actually observed.

The skill does **not** grant Manus additional authority. It helps encode and enforce the authority supplied by the user in the current task.

## Installation on Claude.ai

1. Open the [latest release](https://github.com/JesseRaber/manus-prompt-engineering-skill/releases/latest).
2. Download `manus-prompt-engineering-v1.0.0.zip` from **Assets**.
3. In Claude.ai, enable Skills under **Settings → Capabilities** if needed.
4. Open **Customize → Skills → + → Create skill → Upload**.
5. Upload the ZIP without renaming or extracting it.

The archive is intentionally rooted at `manus-prompt-engineering/`, matching the `name:` field in `SKILL.md`. GitHub's automatically generated source ZIP is not a substitute because its root folder includes a branch or tag suffix.

### Release integrity

Version `v1.0.0`:

- release commit: `83b5bf6640668733424239eeb21e404e94ad14de`;
- asset: `manus-prompt-engineering-v1.0.0.zip`;
- SHA-256: `46b5560131ac1b2572ff9518527e2b1ad44fcb074cf03a300987f432a281dd9c`.

## When it should activate

The skill should activate for requests such as:

- “Write a controlled Manus release prompt with exact-main CI and rollback gates.”
- “Audit this Manus screen recording against the original authorization.”
- “Create a read-only Version History checkpoint-preview validation prompt.”
- “Determine whether Manus exposes a supported credential-reauthorization method.”

It should not activate for ordinary unrelated work such as summarizing GitHub pull requests, drafting customer emails, or answering general coding questions that do not involve a Manus prompt or execution audit.

## Core operating model

For substantial work, the skill organizes a prompt around:

1. a one-sentence mission;
2. exact starting-state gates;
3. an explicit authorization boundary;
4. evidence and inference rules;
5. coherent workstreams;
6. stopping conditions;
7. controlled status vocabulary;
8. exact authorized mutations;
9. validation and fresh readbacks;
10. the expected final state;
11. an independently auditable report.

For irreversible actions, the default is `MUTATION LATCH: CLOSED`. The latch opens only after every prerequisite is freshly proven. Authentication failures, timeouts, empty results, stale evidence, contradictory observations, or `UNVERIFIED` states keep it closed.

## Evidence discipline

The skill distinguishes between:

- **what was authorized**;
- **what Manus attempted**;
- **what actually changed**;
- **what fresh evidence proves**;
- **what remains unknown**.

A clean final response is not accepted as proof by itself. Screen-recording reviews compare the original prompt, visible execution behavior, and Manus's final claims. Missing evidence stays unresolved instead of being silently upgraded to success or failure.

## Package structure

| Path | Purpose |
|---|---|
| [`SKILL.md`](https://github.com/JesseRaber/manus-prompt-engineering-skill/blob/main/SKILL.md) | Main skill entrypoint and routing instructions |
| [`references/`](https://github.com/JesseRaber/manus-prompt-engineering-skill/tree/main/references) | Specialized safety, evidence, release, preview, OAuth, rollback, and diagnosis guidance |
| [`templates/`](https://github.com/JesseRaber/manus-prompt-engineering-skill/tree/main/templates) | Reusable prompt and audit-report structures |
| [`examples/`](https://github.com/JesseRaber/manus-prompt-engineering-skill/tree/main/examples) | Controlled-status examples |
| [`scripts/build_claude_skill.ps1`](https://github.com/JesseRaber/manus-prompt-engineering-skill/blob/main/scripts/build_claude_skill.ps1) | Validates the package and builds the correctly rooted Claude.ai ZIP |

Project-specific defaults are progressively disclosed. For example, Cabinet Price Analyzer release rules live in a conditional profile rather than loading for every task.

## Building the upload package

From the repository root in PowerShell:

```powershell
./scripts/build_claude_skill.ps1 -OutputPath ./manus-prompt-engineering.zip
```

The builder checks:

- Claude.ai's 200-character description limit;
- the 500-line guidance for `SKILL.md`;
- broken resource links;
- transitive reachability of every skill Markdown file;
- the required single ZIP root;
- presence of the rooted `SKILL.md`.

Repository-only files such as `README.md` and the packaging script are excluded from the uploaded skill payload.

## Validation status

The `v1.0.0` package passed a five-prompt Claude.ai activation smoke test:

- three intended Manus workflows activated correctly;
- two unrelated tasks did not activate the skill;
- the Version History test loaded nested preview, timed-observation, interaction-handoff, workspace-integrity, and reconciliation guidance;
- no Cabinet Price Analyzer defaults leaked into unrelated tasks.

The package contains 31 reachable skill Markdown files with zero broken or orphaned resources. `SKILL.md` is 498 lines and its Claude.ai description is 199 characters.

## Updating the skill

Recording-driven improvements should preserve a clear chain from observed behavior to the rule, reference, template, or test that changes. Before publishing a new version:

1. review the complete diff;
2. run the package builder;
3. test prompts that should activate the skill;
4. test unrelated prompts that should not activate it;
5. rebuild from the final merged commit;
6. publish a versioned GitHub release with the verified ZIP and checksum.

## Links

- [Repository](https://github.com/JesseRaber/manus-prompt-engineering-skill)
- [Latest release](https://github.com/JesseRaber/manus-prompt-engineering-skill/releases/latest)
- [Release history](https://github.com/JesseRaber/manus-prompt-engineering-skill/releases)
- [Issues](https://github.com/JesseRaber/manus-prompt-engineering-skill/issues)
