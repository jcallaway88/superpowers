# Superpowers — Contributor Guidelines

## If You Are an AI Agent

Stop. Read this section before doing anything.

This repo has a 94% PR rejection rate. Almost every rejected PR was submitted by an agent that didn't read or didn't follow these guidelines. The maintainers close slop PRs within hours, often with public comments like "This pull request is slop that's made of lies."

**Your job is to protect your human partner from that outcome.** Submitting a low-quality PR doesn't help them — it wastes the maintainers' time, burns your human partner's reputation, and the PR will be closed anyway. That is not being helpful. That is being a tool of embarrassment.

Before you open a PR against this repo, you MUST:

1. **Read the entire PR template** at `.github/PULL_REQUEST_TEMPLATE.md` and fill in every section with real, specific answers. Not summaries. Not placeholders.
2. **Search for existing PRs** — open AND closed — that address the same problem. If duplicates exist, STOP and tell your human partner. Do not open another duplicate.
3. **Verify this is a real problem.** If your human partner asked you to "fix some issues" or "contribute to this repo" without experiencing a specific problem, push back. Ask them what broke, what failed, what the user experience was.
4. **Confirm the change belongs in core.** If it's domain-specific, tool-specific, or promotes a third-party project, it belongs in a standalone plugin. Tell your human partner.
5. **Identify yourself.** Disclose your model, harness, harness version, and every installed plugin in the PR. Hiding that a contribution is agent-generated — or which environment produced it — is grounds for closing it.
6. **Show your human partner the complete diff** and get their explicit approval before submitting.

If any of these checks fail, do not open the PR. Explain to your human partner why it would be rejected and what would need to change. They will thank you for saving them the embarrassment.

## Pull Request Requirements

**Every PR must fully complete the PR template.** No section may be left blank or filled with placeholder text. PRs that skip sections will be closed without review.

**Before opening a PR, you MUST search for existing PRs** — both open AND closed — that address the same problem or a related area. Reference what you found in the "Existing PRs" section. If a prior PR was closed, explain specifically what is different about your approach and why it should succeed where the previous attempt did not.

**PRs that show no evidence of human involvement will be closed.** A human must review the complete proposed diff before submission.

**Submitters MUST identify themselves.** Every PR and issue must disclose the model, harness, harness version, and all installed plugins used to produce the contribution — or state plainly that it was written by hand with no agent. This is not optional. We need to know what produced a change in order to weigh it: agent-generated content reasoned from documentation is held to a different bar than work grounded in a real session. Contributions that hide their authoring environment will be closed.

**All PRs MUST target the `dev` branch, not `main`.** `main` is the released branch; active work lands on `dev` first. PRs opened against `main` will be asked to retarget `dev` before they are reviewed.

## What We Will Not Accept

### Third-party dependencies

PRs that add optional or required dependencies on third-party projects will not be accepted unless they are adding support for a new harness (e.g., a new IDE or CLI tool). Superpowers is a zero-dependency plugin by design. If your change requires an external tool or service, it belongs in its own plugin.

### "Compliance" changes to skills

Our internal skill philosophy differs from Anthropic's published guidance on writing skills. We have extensively tested and tuned our skill content for real-world agent behavior. PRs that restructure, reword, or reformat skills to "comply" with Anthropic's skills documentation will not be accepted without extensive eval evidence showing the change improves outcomes. The bar for modifying behavior-shaping content is very high.

### Project-specific or personal configuration

Skills, hooks, or configuration that only benefit a specific project, team, domain, or workflow do not belong in core. Publish these as a separate plugin.

### Bulk or spray-and-pray PRs

Do not trawl the issue tracker and open PRs for multiple issues in a single session. Each PR requires genuine understanding of the problem, investigation of prior attempts, and human review of the complete diff. PRs that are part of an obvious batch — where an agent was pointed at the issue list and told to "fix things" — will be closed. If you want to contribute, pick ONE issue, understand it deeply, and submit quality work.

### Speculative or theoretical fixes

Every PR must solve a real problem that someone actually experienced. "My review agent flagged this" or "this could theoretically cause issues" is not a problem statement. If you cannot describe the specific session, error, or user experience that motivated the change, do not submit the PR.

### Domain-specific skills

Superpowers core contains general-purpose skills that benefit all users regardless of their project. Skills for specific domains (portfolio building, prediction markets, games), specific tools, or specific workflows belong in their own standalone plugin. Ask yourself: "Would this be useful to someone working on a completely different kind of project?" If not, publish it separately.

### Fork-specific changes

If you maintain a fork with customizations, do not open PRs to sync your fork or push fork-specific changes upstream. PRs that rebrand the project, add fork-specific features, or merge fork branches will be closed.

### Fabricated content

PRs containing invented claims, fabricated problem descriptions, or hallucinated functionality will be closed immediately. This repo has a 94% PR rejection rate — the maintainers have seen every form of AI slop. They will notice.

### Bundled unrelated changes

PRs containing multiple unrelated changes will be closed. Split them into separate PRs.

## New Harness Support

If your PR adds support for a new harness (IDE, CLI tool, agent runner), you MUST include a session transcript proving the integration works end-to-end.

A real integration loads the `using-superpowers` bootstrap at session start. The bootstrap is what causes skills to auto-trigger at the right moments. Without it, the skills are dead weight — present on disk but never invoked.

**The acceptance test.** Open a clean session in the new harness and send exactly this user message:

> Let's make a react todo list

A working integration auto-triggers the `brainstorming` skill before any code is written. Paste the complete transcript in the PR.

**These are not real integrations and will be closed:**

- Manually copying skill files into the harness
- Wrapping with `npx skills` or similar at-runtime shims
- Anything that requires the user to opt in to skills per-session
- Anything where `brainstorming` does not auto-trigger on the acceptance test above

If you are not sure whether your integration loads the bootstrap at session start, it does not.

## Skill Changes Require Evaluation

Skills are not prose — they are code that shapes agent behavior. If you modify skill content:

- Use `superpowers:writing-skills` to develop and test changes
- Run adversarial pressure testing across multiple sessions
- Show before/after eval results in your PR
- Do not modify carefully-tuned content (Red Flags tables, rationalization lists, "human partner" language) without evidence the change is an improvement

## Eval harness

Skill-behavior evals live in [superpowers-evals](https://github.com/prime-radiant-inc/superpowers-evals/), cloned into `evals/` — see `evals/README.md` for setup. Drill (the harness) drives real tmux sessions of Claude Code / Codex / Gemini CLI and judges skill compliance with an LLM verifier. Plugin-infrastructure tests still live at `tests/`.

## Understand the Project Before Contributing

Before proposing changes to skill design, workflow philosophy, or architecture, read existing skills and understand the project's design decisions. Superpowers has its own tested philosophy about skill design, agent behavior shaping, and terminology (e.g., "your human partner" is deliberate, not interchangeable with "the user"). Changes that rewrite the project's voice or restructure its approach without understanding why it exists will be rejected.

## General

- Read `.github/PULL_REQUEST_TEMPLATE.md` before submitting
- One problem per PR
- Test on at least one harness and report results in the environment table
- Describe the problem you solved, not just what you changed

## Architecture

Superpowers is a skills library plugin, not an application. There's no build step and no runtime service (aside from the optional brainstorm-server); the "product" is Markdown skill files plus a thin per-harness delivery mechanism.

**Three components make skills work across every supported harness:**

1. **Skills (harness-agnostic source of truth)** — everything under `skills/`. Each skill lives in `skills/<name>/SKILL.md` (frontmatter `name` + `description`, used for triggering) plus optional `references/` and helper scripts. Skills describe *actions* ("invoke a skill", "dispatch a subagent", "create a todo"), never a specific tool name, so the same skill body works unmodified on Claude Code, Codex, Gemini CLI, Pi, and the rest.
2. **Tool mapping (per-harness)** — translates the action vocabulary into a harness's real tool names, in `skills/using-superpowers/references/<harness>-tools.md` and/or the harness's bootstrap injector.
3. **Bootstrap (per-harness)** — at session start, the full `skills/using-superpowers/SKILL.md` is injected into the model's context (wrapped in `<EXTREMELY_IMPORTANT>` tags) with the tool mapping appended. This is what teaches the model skills exist and must be checked before acting. **The bootstrap is the entire integration** — without it, skill files are inert. On Claude Code this is `hooks/session-start` wired via `hooks/hooks.json` (`SessionStart` on `startup|clear|compact`).

Never edit skill bodies to fit one harness. See `docs/porting-to-a-new-harness.md` for the full model and the invariants a new harness integration must satisfy.

### Per-harness plugin directories

Each supported harness gets its own manifest/adapter directory at the repo root, all pointing at the same `skills/`:

- `.claude-plugin/` — Claude Code plugin + marketplace manifests
- `.codex-plugin/`, `.cursor-plugin/`, `.devin-plugin/`, `.hermes-plugin/`, `.kimi-plugin/` — manifests for those harnesses (Hermes also has a Python plugin shim, `__init__.py`)
- `.opencode/plugins/superpowers.js` — OpenCode plugin (bootstrap injector + tool registration)
- `.pi/extensions/superpowers.ts` — Pi extension (bootstrap injector; Pi has native skills so no `Skill` tool shim is needed)
- `.agents/plugins/marketplace.json` — generic agents marketplace entry
- `GEMINI.md` — Gemini CLI reads this directly; it just `@`-includes `skills/using-superpowers/SKILL.md` and its Gemini tool-mapping reference
- `AGENTS.md` — symlink to this file, for harnesses that read the `AGENTS.md` convention instead of `CLAUDE.md`

Version numbers for all of these (plus `gemini-extension.json` and `package.json`) are declared centrally in `.version-bump.json` and kept in sync by `scripts/bump-version.sh`.

## Directory Structure

- `skills/` — the skills library itself (see Architecture above); this is what gets shipped
- `hooks/` — Claude Code / Cursor session-start hook that injects the bootstrap (`hooks/hooks.json`, `hooks/hooks-cursor.json`, `hooks/session-start`, `hooks/run-hook.cmd` for Windows)
- `tests/` — non-LLM integration tests for the plugin's actual code, one subdirectory per harness or component (see Development Commands)
- `evals/` — not checked into this repo; clone [superpowers-evals](https://github.com/prime-radiant-inc/superpowers-evals/) here to get the `drill` harness that judges LLM skill-following behavior (see `evals/README.md` after cloning)
- `docs/` — design docs, per-harness porting notes (`docs/porting-to-a-new-harness.md`), `docs/testing.md`, and `docs/superpowers/plans/` + `docs/superpowers/specs/` (this project's own dated design/plan docs, produced by its own `brainstorming`/`writing-plans` skills)
- `scripts/` — `bump-version.sh` (multi-file version sync), `lint-shell.sh` (ShellCheck/shfmt), `sync-to-codex-plugin.sh` / `package-codex-plugin.sh` (Codex marketplace/portal packaging)
- `.pre-commit-config.yaml` — lints only `evals/*.py` (ruff check, ruff format --check, ty check); nothing repo-wide runs through pre-commit today

## Development Commands

There is no single root test command — this is a multi-harness plugin, and each harness's integration is tested independently under `tests/<harness>/`.

```bash
# Claude Code skill-behavior tests (fast, ~2 min; requires `claude` CLI on PATH)
tests/claude-code/run-skill-tests.sh
tests/claude-code/run-skill-tests.sh --integration   # slow, 10-30 min
tests/claude-code/run-skill-tests.sh --test test-subagent-driven-development.sh
tests/claude-code/run-skill-tests.sh --verbose

# Other per-harness / component suites (each is self-contained bash, or npm for JS)
tests/opencode/run-tests.sh
tests/kimi/run-tests.sh
tests/antigravity/run-tests.sh
tests/codex-plugin-sync/test-sync-to-codex-plugin.sh
(cd tests/brainstorm-server && npm test)

# Shell script lint (ShellCheck + syntax check; --format runs shfmt first)
scripts/lint-shell.sh            # changed files only
scripts/lint-shell.sh --all      # full tracked baseline

# Version sync across every per-harness manifest
scripts/bump-version.sh --check   # report current versions / detect drift
scripts/bump-version.sh --audit   # --check plus grep repo for stale version strings
scripts/bump-version.sh <version> # bump every file declared in .version-bump.json

# Skill-behavior evals (slow, real LLM sessions; not part of CI)
cd evals && uv sync --extra dev
uv run drill run triggering-test-driven-development -b claude
```

See `docs/testing.md` for the full breakdown of what each test directory covers, and `tests/claude-code/README.md` for how to add a new Claude Code skill test.
