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

# agent-skills

This is the agent-skills project — a collection of production-grade engineering skills for AI coding agents.

> **Scope:** This file configures agents working on the [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills) repository itself, not other projects. Don't copy it into another project or a global agent configuration; the reusable assets are the skills in `skills/`.

## Project Structure

```
skills/       → Core skills (SKILL.md per directory)
agents/       → Reusable agent personas (code-reviewer, test-engineer, security-auditor, web-performance-auditor)
hooks/        → Session lifecycle hooks
.claude/commands/ → Slash commands (/spec, /plan, /build, /test, /review, /code-simplify, /ship; plus /webperf specialist audit)
references/   → Supplementary checklists (testing, performance, security, accessibility, observability)
evals/        → Skill eval cases + framework (see evals/README.md)
docs/         → Setup guides for different tools
```

## Skills by Phase

**Define:** interview-me, idea-refine, spec-driven-development
**Plan:** planning-and-task-breakdown
**Build:** incremental-implementation, test-driven-development, context-engineering, source-driven-development, doubt-driven-development, frontend-ui-engineering, api-and-interface-design
**Verify:** browser-testing-with-devtools, debugging-and-error-recovery
**Review:** code-review-and-quality, code-simplification, security-and-hardening, performance-optimization
**Ship:** git-workflow-and-versioning, ci-cd-and-automation, deprecation-and-migration, documentation-and-adrs, observability-and-instrumentation, shipping-and-launch

## Conventions

- Every skill lives in `skills/<name>/SKILL.md`
- YAML frontmatter with `name` and `description` fields
- Description starts with what the skill does (third person), followed by trigger conditions ("Use when...")
- Every skill has: Overview, When to Use, Process, Common Rationalizations, Red Flags, Verification
- Shared references are in the root `references/` directory; the emerging convention for self-contained, distributable skills keeps a skill's own references inside `skills/<name>/references/`
- Supporting files only created when content exceeds 100 lines

## Contributing

Before adding a new skill or significantly reworking an existing one, run the pre-flight checks in [CONTRIBUTING.md](CONTRIBUTING.md#before-proposing-a-new-skill): search the catalog, check open PRs, confirm the idea fits [docs/skill-anatomy.md](docs/skill-anatomy.md), and justify the gap. Prefer extending an existing skill over adding a near-duplicate. CONTRIBUTING.md is the single source of truth for this workflow; do not restate its checklist here or elsewhere, link to it.

## Commands

- `npm test` — Not applicable (this is a documentation project)
- Validate: Check that all SKILL.md files have valid YAML frontmatter with name and description
- Evals: `node scripts/run-evals.js` — trigger/routing evals for every skill (CI); `--behavioral <skill>` for graded runs

## Pull Requests

PRs target the upstream repository's default branch. In a typical fork setup the upstream remote is `upstream` and your fork is `origin`, but the exact remote names are not what matters here.

- Before opening a PR, search the upstream repository's open PRs and issues for work that touches the same files or rules. If any overlaps, coordinate (build on it, align your rules with it, or rebase after it merges) instead of opening a conflicting PR.
- Prefer small, focused PRs over large refactors of widely shared files (for example, files under `scripts/`), which are more likely to collide with in-flight work.

## Boundaries

- Always: Run the CONTRIBUTING.md pre-flight checks before creating a new skill directory
- Always: Follow the skill-anatomy.md format for new skills
- Always: Check the upstream repo's open PRs and issues for overlap before opening a new PR
- Never: Add skills that are vague advice instead of actionable processes
- Never: Duplicate content between skills — reference other skills instead
