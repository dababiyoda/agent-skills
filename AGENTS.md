<!-- UNIIMENTE-DEC24-CANONICAL-ALIGNMENT:START -->
# UNIIMENTE / GREG — Fleet Agent Entry Contract (`agent-skills`)

**Layer:** Skill Supply Chain  
**Canonical Role:** Production-grade engineering skills qualified into GREG's Capability Genome registry.

> **Controlling Alignment (December 24, 2026)** — Supersedes conflicting legacy notes without deleting history.  
> Full public alignment: [`docs/FOUNDER_CANONICAL_ALIGNMENT.md`](https://github.com/dababiyoda/uniimente-kernel/blob/factory/wave1-alignment-and-ci/docs/FOUNDER_CANONICAL_ALIGNMENT.md)  
> 6-Station Production-Line SOP: [`docs/collaboration/PRODUCTION_LINE_SOP.md`](https://github.com/dababiyoda/uniimente-kernel/blob/factory/wave1-alignment-and-ci/docs/collaboration/PRODUCTION_LINE_SOP.md)  
> Private cross-model context (authorized workspaces only): `dababiyoda/uniimente-context`

## 60-Second Boot Protocol (Every Human & AI Session)

1. **Align to Dec 24 truth:**
   - Destination: **Turnkey downloadable GREG App ("Press Turn On")** on a dedicated, plugged-in, always-on machine with GREG's own accounts and governed Computer Use.
   - Autonomy: **Graduated Taste-Calibrated Autonomy (8 weeks → 8 months)** — dry runs → founder grading → Founder Quality Floor → 100% autonomous digital businesses + morphogenetic funnel expansion + user-feedback loops.
   - Metabolism: **Shared Regenerative Treasury + Per-Organ Metabolic Homeostasis** (`THRIVING → CONSERVING → HIBERNATING → APOPTOSIS`). Master `STOP` always wins.
   - **Hard Scope Boundary:** The **5 Enterprise Organs + 100% autonomous digital businesses** only. Founder's personal offline businesses are strictly separate and out of scope.
   - **Zero Deletion:** Never delete branches, experiments, or negative results. Permanently tag (`archive/lineage/*`) and index into `docs/alchemy/MECHANISM_ALCHEMY_CATALOG.json`.
2. **Coordinate via Git-Native 6-Station Factory** (in `uniimente-kernel`):
   ```bash
   python3 scripts/factory_boot.py --status
   python3 scripts/factory_boot.py --next-task --station S2
   python3 scripts/alchemy_search.py "<topic>"
   ```
3. **Parallelism Rules:**
   - Claim ONE Work Order (`work_orders/WO-XXXX.yaml`) on branch `wo/<id>-<slug>`.
   - Never edit paths locked by another active `S2` Work Order.
   - Station independence is enforced by CI: `author_session (S2) != red_team_session (S3) != verifier_session (S4)` for `Standard` and `Constitutional` work.
   - Search existing code & the Alchemy Catalog before inventing.
4. **Founder-Only Locks:** Never modify or merge `constitution/*`, `policy/consequence_gate.py`, set `LIVE=true`, commit secrets/credentials, spend real money, or publish externally without Alfonso's explicit authorization.

<!-- UNIIMENTE-DEC24-CANONICAL-ALIGNMENT:END -->
---

# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Cursor, Copilot, Antigravity, etc.) when working with code in this repository.

> **Scope:** This file configures agents working on the [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills) repository itself. It is not meant to be copied into other projects or into a global agent configuration; the reusable assets are the skills in `skills/`, not this file.

## Repository Overview

A collection of skills for Claude.ai and Claude Code for senior software engineers. Skills are packaged instructions and scripts that extend Claude and your coding agents capabilities.

## OpenCode Integration

OpenCode uses a **skill-driven execution model** powered by the `skill` tool and this repository's `/skills` directory.

### Core Rules

- If a task matches a skill, you MUST invoke it
- Skills are located in `skills/<skill-name>/SKILL.md`
- Never implement directly if a skill applies
- Always follow the skill instructions exactly (do not partially apply them)

### Intent → Skill Mapping

The agent should automatically map user intent to skills:

- Feature / new functionality → `spec-driven-development`, then `incremental-implementation`, `test-driven-development`
- Planning / breakdown → `planning-and-task-breakdown`
- Bug / failure / unexpected behavior → `debugging-and-error-recovery`
- Code review → `code-review-and-quality`
- Refactoring / simplification → `code-simplification`
- API or interface design → `api-and-interface-design`
- UI work → `frontend-ui-engineering`

### Lifecycle Mapping (Implicit Commands)

OpenCode does not support slash commands like `/spec` or `/plan`.

Instead, the agent must internally follow this lifecycle:

- DEFINE → `spec-driven-development`
- PLAN → `planning-and-task-breakdown`
- BUILD → `incremental-implementation` + `test-driven-development`
- VERIFY → `debugging-and-error-recovery`
- REVIEW → `code-review-and-quality`
- SHIP → `shipping-and-launch`

### Execution Model

For every request:

1. Determine if any skill applies (even 1% chance)
2. Invoke the appropriate skill using the `skill` tool
3. Follow the skill workflow strictly
4. Only proceed to implementation after required steps (spec, plan, etc.) are complete

### Anti-Rationalization

The following thoughts are incorrect and must be ignored:

- "This is too small for a skill"
- "I can just quickly implement this"
- "I’ll gather context first"

Correct behavior:

- Always check for and use skills first

This ensures OpenCode behaves similarly to Claude Code with full workflow enforcement.

## Orchestration: Personas, Skills, and Commands

This repo has three composable layers. They have different jobs and should not be confused:

- **Skills** (`skills/<name>/SKILL.md`) — workflows with steps and exit criteria. The *how*. Mandatory hops when an intent matches.
- **Personas** (`agents/<role>.md`) — roles with a perspective and an output format. The *who*.
- **Slash commands** (`.claude/commands/*.md`) — user-facing entry points. The *when*. The orchestration layer.

Composition rule: **the user (or a slash command) is the orchestrator. Personas do not invoke other personas.** A persona may invoke skills.

The only multi-persona orchestration pattern this repo endorses is **parallel fan-out with a merge step** — used by `/ship` to run `code-reviewer`, `security-auditor`, and `test-engineer` concurrently and synthesize their reports. Do not build a "router" persona that decides which other persona to call; that's the job of slash commands and intent mapping.

See [docs/agents.md](docs/agents.md) for the decision matrix and [references/orchestration-patterns.md](references/orchestration-patterns.md) for the full pattern catalog.

**Claude Code interop:** the personas in `agents/` work as Claude Code subagents (auto-discovered from this plugin's `agents/` directory) and as Agent Teams teammates (referenced by name when spawning). Two platform constraints align with our rules: subagents cannot spawn other subagents, and teams cannot nest. Plugin agents silently ignore the `hooks`, `mcpServers`, and `permissionMode` frontmatter fields.

## Creating a New Skill

> **Before you start:** run the pre-flight checks in [CONTRIBUTING.md](CONTRIBUTING.md#before-proposing-a-new-skill), search the catalog, check open PRs (`gh pr list --state open`), confirm the idea fits [docs/skill-anatomy.md](docs/skill-anatomy.md), and justify the gap in your PR description. Most new-skill ideas overlap an existing skill or an open PR; prefer extending an existing skill over adding a near-duplicate. CONTRIBUTING.md is the single source of truth for this workflow.

Skills in this repo are markdown-first: each lives at `skills/<kebab-case-name>/SKILL.md` with YAML frontmatter (`name`, `description`) and follows the section anatomy (Overview, When to Use, Process, Common Rationalizations, Red Flags, Verification). Add a `scripts/` directory only when the skill ships runnable helpers; most skills are markdown only, and there are no per-skill zip packages.

For the full format, naming conventions, frontmatter rules, supporting-file thresholds, and writing principles, see [docs/skill-anatomy.md](docs/skill-anatomy.md), the single source of truth for skill structure. Do not restate that guidance here, link to it.
