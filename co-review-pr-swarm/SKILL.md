---
description: Use when you want a high-confidence multi-agent PR review — N parallel orchestrators reach independent verdicts and a Leader consolidates. Good for large or risky PRs, pre-merge gates, or following an interactive /co-review-pr when you want a second unbiased pass. Review-only.
argument-hint: [spec.md] [PR# | URL] [--scaffold-only] (all optional)
---

Run an N-orchestrator independent review of a PR/branch and consolidate the results. Review-only — no code edits, no `git push`, no test/lint runs at any level.

## Input parsing

Parse `$ARGUMENTS`. Any combination may appear:

- **Spec markdown** — a local `.md` path. Treat verbatim as primary spec context.
- **PR scope** — PR id, PR URL, or nothing (= current branch vs `main`). Resolve to changed files via `gh` or `git diff main`.
- **`--scaffold-only`** — write task artifacts and stop; the user (or another agent) will run the swarm later. Default is scaffold + execute end-to-end as Leader.

## Pure-Move deferral check (do this first)

After resolving the file list, compute the file-type mix. If ≥80% of changed files are `.move` or `Move.toml`, **stop and hand off** — invoke `sui-pilot:move-pr-review` with the same PR/branch reference and exit this skill. That skill is a purpose-built multi-agent Move PR review; running our generic swarm alongside would duplicate work and likely produce conflicting verdicts.

Mixed PRs (Move + TS, Move + frontend, etc.) continue below — the Move surface area gets handled by a dedicated focus area inside our swarm, not as a full handoff.

## Context gathering (best-effort, in order)

Same chain as `/co-review-pr` — accumulate everything you find:

1. **User-passed `.md`** — verbatim.
2. **PR description** — `gh pr view <ref> --json title,body` if a PR is in scope.
3. **Branch + commits** — `git rev-parse --abbrev-ref HEAD` and `git log <base>..HEAD --oneline`.

**If the accumulated context is insufficient to articulate what the PR is trying to do, STOP and ask the user to provide more** before proceeding. The swarm's value depends on a real spec to ground citations against — severity ≥ Major findings need a primary source, and a vacuum produces nothing citable.

## Task directory

Set up `.claude/tasks/co_review_<slug>/` (slug from PR number or branch name) containing:

- `spec.md` — accumulated context, verbatim. Quote sources; do not summarize.
- `prompt.md` — the orchestration prompt below, tailored to this PR's surface area.
- `pr.diff` and `pr.meta.json` — produced via `gh pr diff … > pr.diff` and `gh pr view … --json … > pr.meta.json` (or `git diff main` equivalents).
- `context.md` — a self-contained, **descriptive** briefing every orchestrator can work from with no prior repo memory. See anti-bias rules below.
- `reviews/` — empty dir for orchestrator outputs.

If invoked with `--scaffold-only`, stop here.

## Anti-bias rules (CRITICAL — independence is what makes consolidation worth doing)

The whole point of the swarm is that N orchestrators reach conclusions independently and Phase 3 surfaces convergence. If the Leader's framing channels them toward the same answer, you've built an expensive echo chamber. Therefore:

1. **`context.md` is descriptive, not evaluative.** Copy primary sources verbatim — spec markdown, PR body, design-doc paragraphs, CLAUDE.md rules. List changed files with a **neutral one-line purpose** (what the file _is_, not how well it does its job). Identify entrypoints by `file:line` only — never label them as "the cap-check function" or "the suspicious path"; that pre-judges. If you need to point at code, quote it, do not characterize it.
2. **Any prior interactive-review findings (from `/co-review-pr` or elsewhere) stay out of `context.md`, out of `prompt.md`, and out of every orchestrator brief.** No exceptions. Those findings live in the parent conversation and are compared against the swarm's output _after_ Phase 3. Orchestrators must rediscover independently — that's what gives Phase 3's convergence/divergence signal any meaning.
3. **No "what to look for" hints, no "critical context" warnings, no "make sure to check X".** Channeling attention destroys independence.
4. **Focus areas are questions to investigate, not answers to verify.** Phrase each as a scope ("Walk every AC and locate implementing code + test; flag any AC missing, partial, or UI-only"), not a hypothesis ("AC#3 looks UI-only — confirm").
5. **Identical baseline.** Every orchestrator receives the same `context.md`, `pr.diff`, `spec.md`. No orchestrator-specific hints or "you should pay attention to…" lines. The only thing that differs per orchestrator is its focus area definition.
6. **No severity or verdict priors.** Don't tell orchestrators "this is a risky PR" or "should be straightforward". Let them decide.
7. **If a piece of context is load-bearing (e.g. a clarification from a PR comment thread that changed an AC), include it as a verbatim quote attributed to the source — not as a Leader summary.** Summaries smuggle in framing; quotes don't.

## Orchestration template (Leader Consolidator → parallel orchestrators → consolidation)

The `prompt.md` you generate should run in three phases:

**Phase 1 — Exploration (Leader, sequential).** Produce `pr.diff`, `pr.meta.json`, and `context.md` under the anti-bias rules above. Do not begin Phase 2 until `context.md` is complete enough that an orchestrator with no repo memory could work from it.

**Phase 2 — Parallel independent review.** Spawn N orchestrators (typically 4–8, disjoint focus areas tailored to this PR) in a **single message** with `subagent_type: "general-purpose"`. Each orchestrator:

- Reads `pr.diff`, `context.md`, `spec.md` first.
- Spawns 2–4 subagents in parallel (`subagent_type: "Explore"` for read-only mapping; `general-purpose` for deeper analysis).
- Stays strictly inside its focus area — cross-cutting issues are the Leader's job to merge.
- Writes one report to `reviews/<focus-slug>.md` using this schema:

  ```markdown
  # Review: <Focus Area>

  ## Summary

  ## Findings

  ### [SEVERITY] <Short title>

  - **File**: `path/to/file.ts:LINE`
  - **Category**: <correctness | security | concurrency | data-integrity | api-contract | testing | observability | code-quality>
  - **Evidence**: <quoted code or observed behavior>
  - **Spec/doc reference**: <AC#, design doc section, repo file:line — REQUIRED for severity ≥ Major>
  - **Suggested fix**:

  ## Spec compliance checklist (if in scope)

  ## Subagent log

  ## Confidence
  ```

  Severity: **Critical** (blocks merge) · **Major** (must fix) · **Minor** (should fix) · **NiceToHave (can defer)**.

**Phase 3 — Consolidation (Leader).** Read all reports and produce **two outputs**:

- `FINAL_REVIEW.md` — canonical markdown. Used by downstream agents and by the post-Phase-3 comparison block below. Write this first.
- `FINAL_REVIEW.html` — visual rendering of the same content for the human reviewer. Render *from* the markdown so the two stay in sync; never let them drift.

Consolidation rules (apply to the markdown; the HTML renders the result):

1. Dedup by `(file:line, category)` — keep highest severity, merge evidence. **Note the dedup count** (how many orchestrators independently raised it) — that's signal.
2. Conflict resolution: put disagreements in a "Disputed" subsection with your tie-break and the primary source that decides it.
3. Promote cross-cutting patterns: if ≥3 orchestrators independently flag the same root cause, promote to "Systemic Issues".
4. Demote unsupported claims: Major/Critical without a primary-source citation → Minor or dropped; list demotions in "Excluded findings".
5. One consolidated AC checklist drawn from the strongest evidence per item.

Final structure (applies to both outputs): Executive summary · Verdict · Spec compliance · Critical · Major · Minor · Systemic issues · Disputed/tie-broken · Strengths · Excluded findings · Per-reviewer source map.

### HTML rendering rules (`FINAL_REVIEW.html`)

**Self-contained.** Single `.html` file with an inline `<style>` block. No external CSS, JS, fonts, or images — must render correctly when opened from a `file://` URL with no internet.

**Executive summary card** at the top: verdict (Block / Approve-with-fixes / Approve), counts by severity, spec-compliance score (`N/M ACs verified`), PR ref, branch, reviewer count, changed-file count.

**Section nav** below the summary: anchor links for `Verdict · Spec · Critical · Major · Minor · Systemic · Disputed · Strengths · Excluded · Source map`.

**Each finding renders as a card** containing, in this order:

- **Severity badge** — colored pill. Critical `#dc2626` (red) · Major `#ea580c` (orange) · Minor `#ca8a04` (amber) · NiceToHave `#6b7280` (gray). White text, rounded corners (~12px), uppercase label.
- **Dedup-count badge** — small pill next to severity: `3× reviewers flagged` when count ≥ 2; omit when count = 1.
- **File:line reference** — `path/to/file.ts:42`. If a PR URL is known (stored in `pr.meta.json`), wrap in an `<a href="…">` deep-linking to the exact line on GitHub (`https://github.com/<owner>/<repo>/blob/<sha>/<path>#L<line>`, using the head SHA from `pr.meta.json`). Without a PR URL, render as plain monospace text.
- **Category** — one of `correctness · security · concurrency · data-integrity · api-contract · testing · observability · code-quality`.
- **Evidence** — quoted code or observed behavior in a `<pre>` block.
- **Spec/doc reference** — verbatim quote from the cited source.
- **Suggested fix**.

All sections render expanded — no collapsibility. The anchor nav handles navigation; scrolling handles reading.

**Styling budget.** System font stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`), max-width container (~960px), readable on light backgrounds, `<pre>` blocks with monospace + soft background, subtle card borders. Keep total CSS under ~150 lines. No JavaScript.

## Post-Phase-3 comparison (only when chained from /co-review-pr)

If the user is invoking this swarm after a manual co-review and references their Phase A findings, **after** producing both consolidation files, diff the swarm's verdict (read `FINAL_REVIEW.md` — the canonical form is easier to scan than the HTML) against those findings:

- **Convergence** (both caught it): high confidence.
- **Swarm caught, manual missed**: real value-add of the swarm.
- **Manual caught, swarm missed**: likely needed deeper repo familiarity than orchestrators built up — surface to user.

Present the diff. **Do not retroactively edit `FINAL_REVIEW.md` or `FINAL_REVIEW.html` to match the manual findings** — keep them as the swarm's independent verdict.

## Determinism contract (non-negotiable)

- Each orchestrator stays inside its focus.
- Severity ≥ Major requires a primary-source citation; otherwise demote.
- All file references are `path:line`. "Somewhere in the upload code" is rejected.
- No invented conventions — cite the repo file or doc that establishes the rule.
- Orchestrators are spawned in **one message, in parallel**.
- Each orchestrator spawns ≥2 subagents (or documents in `Subagent log` why a single sweep sufficed).
- No code edits, no `git push`, no test runs, no lint runs at any level.

## Tailoring focus areas

Pick 4–8 disjoint focus areas based on what the PR actually touches. Don't reuse a fixed list. Typical menu to draw from: Spec/AC compliance · domain-specific idioms (Effect-TS, Move 2024, etc.) · security & authorization · concurrency & races · data integrity & migrations · API contract & error UX · testing · observability/ops/rollout · performance · upgrade & backwards compat.

### Domain-aware focus areas

When the diff touches a domain that has its own review skill, define a focus area for that domain and instruct that orchestrator to invoke the skill via the `Skill` tool as part of its analysis. Detection signals match `/co-review-pr`:

| Signal | Focus area & skill(s) to invoke inside it |
|---|---|
| `.move` files (mixed PRs only — pure-Move PRs deferred above) | "Move security, idioms & 2024 compliance" → `sui-pilot:move-code-review` · `sui-pilot:move-code-quality` |
| TS uses `@mysten/sui` or `@mysten/dapp-kit*` | "Sui SDK & dApp Kit usage" → `sui-pilot:sui-sdks` (+ `sui-pilot:frontend-apps` if dApp Kit) |
| `.tsx`/`.jsx`, `next.config.*`, or `app/`/`pages/` | "React/Next.js performance & patterns" → `vercel:react-best-practices` (+ `vercel:nextjs` if Next.js confirmed) |

The skill invocation is a tool call inside the orchestrator's run, **not framing inside its brief**. Anti-bias rule #5 (identical baseline) still holds: every orchestrator receives the same `context.md` / `spec.md` / `pr.diff`. The only thing that differs per orchestrator is its focus-area scope (and, for domain orchestrators, which skill(s) it loads).

The Leader notes which domain skills apply in `context.md` under a neutral "Domain skills relevant to this PR" subsection — names only, no commentary on expected findings. The orchestrators decide what to do with them.

$ARGUMENTS
