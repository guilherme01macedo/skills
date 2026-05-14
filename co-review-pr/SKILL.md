---
description: Co-review a PR or branch interactively with the user, file-by-file. The user drives questioning per file; you supplement findings only after each file. Review-only — no edits, tests, or pushes. Offers a handoff to /co-review-pr-swarm at the end.
argument-hint: [spec.md] [PR# | URL] (both optional)
---

Co-review a PR/branch with the user. The user drives the review pace and questions; you are the meaningful assistant who supplements after each file. Do **not** edit code, run tests, or push during this skill — review-only.

## Input parsing

Parse `$ARGUMENTS`. Any combination may appear; auto-detect by shape:

- **Spec markdown** — a local `.md` path. Treat its content as the spec/context (design notes, acceptance criteria, scratch doc — any shape). Do not require a specific format.
- **PR scope** — one of: a PR id (e.g. `120`), a PR URL, or nothing (= current branch vs `main`). Resolve to changed files via `gh pr view` + `gh pr diff --name-only` for a PR, or `git diff main --name-only` for a branch.

## Context gathering (best-effort, in order)

Try each step, accumulate everything you find — this is the spec/intent you'll ground the review against.

1. **User-passed `.md`** — if present, read it verbatim. Strongest signal.
2. **PR description** — if a PR is in scope, run `gh pr view <ref> --json title,body` and read the body.
3. **Branch + commits** — `git rev-parse --abbrev-ref HEAD` and `git log <base>..HEAD --oneline` (default `<base>` = `main`).

After all three steps, judge whether the accumulated context is sufficient to ground the review — i.e. you can articulate *what the PR is trying to do* and *what it would mean for it to be correct*.

**If context is insufficient or absent, STOP and ask the user to provide more** — point at a doc, paste a description, or describe the intent in chat. Do not silently proceed on the diff alone. Quote what you did find and say explicitly what's missing.

## Domain detection & skill loading (once, up-front)

After computing the file list, scan it for domain signals. For each domain detected, invoke its primary skills via the `Skill` tool **once** so their guidance is loaded into context for the rest of the review.

| Signal | Primary skills to load |
|---|---|
| `.move` files or `Move.toml` | `sui-pilot:move-code-review` · `sui-pilot:move-code-quality` |
| TS imports from `@mysten/sui` or `@mysten/dapp-kit*`, or `@mysten/*` in `package.json` | `sui-pilot:sui-sdks`; add `sui-pilot:frontend-apps` if `@mysten/dapp-kit*` is in use |
| `.tsx`/`.jsx` files, `next.config.*`, or `app/`/`pages/` directory in repo | `vercel:react-best-practices`; add `vercel:nextjs` if Next.js confirmed |

Adjacent skills — load by judgment, only when the PR clearly exercises them:

- Move tests touched → `sui-pilot:move-tests`
- DeFi / arithmetic-heavy Move → `sui-pilot:oz-math`
- Object model / dynamic fields prominent → `sui-pilot:object-model`
- Security-sensitive Move (capabilities, UpgradeCap, TreasuryCap) → `move-security-review`
- Sui PTB construction visible → `sui-pilot:ptbs`
- Next.js Cache Components or `use cache` directive → `vercel:next-cache-components`
- Middleware / routing changes → `vercel:routing-middleware`
- shadcn/ui composition → `vercel:shadcn`

If a detected domain has no matching skill in your available-skills list, skip it — do not invent skill names. Tell the user in one short line which domains you detected and which skills you loaded before starting Phase A.

## Phase A — File-by-file co-review (user drives)

1. Read all gathered context end-to-end before doing anything else.
2. Compute the changed file list and present it **ordered for maximum understanding** of the PR — highest-level files first (entry points, public APIs, top-level types, schema/migrations) down to internals (helpers, tests). Briefly justify the ordering in one line.
3. While doing the above, silently form your own findings. **Do not reveal them yet** — that would bias the user.
4. The user reads each file in order and questions you on it. Answer accurately, concisely, and only what was asked. They may follow a reference into a different file — that's fine, answer it, but the current file does not change until they say so.
5. When the user signals they're done with the current file, do a more careful pass yourself, drawing on the loaded domain skills where applicable, and surface:
   - Things they missed (correctness, security, edge cases, contract violations).
   - Places where their recommendation is suboptimal — say why.
   - Cross-file implications worth flagging now rather than later.
   - Domain-specific concerns the loaded skills flag (Move idioms / 2024 compliance, React/Next best practices, dApp Kit pitfalls, etc.) that the user didn't address.
6. Continue to the next file. Repeat 4–5 until every file in the list has been reviewed.

## Phase B — Handoff to swarm review (optional)

After Phase A, ask the user whether to follow up with a multi-agent swarm pass. If yes, hand off to the sibling skill:

> "Invoke `/co-review-pr-swarm` with the same arguments (`<spec.md if any> <PR ref>`). Your Phase A findings stay in this conversation and will be diffed against the swarm's `FINAL_REVIEW.md` when you return — do **not** paste them into the swarm's brief, that would bias the orchestrators."

This skill does not scaffold or run the swarm itself. The split is intentional: keeping Phase A findings out of the swarm's context is the rule that makes the swarm's independent verdict worth anything.

$ARGUMENTS
