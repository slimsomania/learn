# Section 3: coding-agent team, game-flipper harness

ROADMAP §3.1–3.5. Machine: home. Repo: [game-flipper](https://github.com/slimsomania/game-flipper). Facts below were checked against the repo on 2026-11-30.

## What I built

A Node/TypeScript harness (`harness/run.ts`) that drives the Claude Agent SDK in a loop:

| Role | Model | When it runs | Writes |
|---|---|---|---|
| Planner | Opus, high effort | Once per planning round (4 sessions) | `feature_list.json` (features + acceptance criteria, grouped into milestones) |
| Builder | Sonnet | One feature per session | Code + tests, progress entry, status `needs_review` |
| Reviewer | Opus, high effort | After a green `npm run verify` | Pass → `done`; fail → `todo` + numbered `review_feedback` |
| Maintainer | Sonnet | Every 8 sessions | Cleanup |

- **Memory between sessions:** `feature_list.json`, `progress.md`, git commits. Every session starts with a fresh context. This is §3.2 mechanism 3 and the "effective harnesses for long-running agents" pattern.
- **Gates in code:** `npm run verify` (unit + Playwright e2e) runs before review; `ci.yml` runs it again on PRs `dev → main`.
- **Limits:** 3 attempts per feature, then `blocked` and stop for the human. Also 3 consecutive failures, 75 min per session, 45 min per gate, and a pause at 85 % of the usage limit.
- **Tool rules:** `permissionMode: acceptEdits` plus a deny list in `claude-settings.json`. The harness reverts reviewer edits outside its allowed fields.
- My input: the game design document, rules, and deciding what to do with blocked features. I wrote no code.

## Numbers (from git history)

- 191 sessions, 13–29 Nov 2026 (I estimate 2–3 days of my active time); 65/65 features done across 11 milestones. The first plan had 29 features in 7 milestones, and later planner rounds expanded it.
- 76 reviews: 66 passed, 9 sent back, 1 inconclusive.
- 27 builder sessions ended without reaching review (failed gate or timeout); 10 times a feature hit the 3-attempt limit and was blocked.
- Hardest features: F025 (7 builder sessions), F024 (5), F031 (4).
- ~$205 API-equivalent; actually paid through Claude Pro.
- Outside the loop: I ran manual Copilot and Antigravity reviews of milestones, which found 1–2 issues each time.

## Corrections found when checking the repo

1. **The reviewer is not narrative-free.** `prompts/reviewer.md` step 1 tells it to read "the builder's notes, and the builder's latest entry in `progress.md`" before the diff. §3.3 says the reviewer should get requirements, the diff, surrounding code and check results, but not the implementer's persuasive narrative. Fix: give the reviewer the acceptance criteria, the diff and the verify result, and hide the builder's notes. Then compare rejection rates with and without them.
2. **The candidate commit isn't pinned.** The review range is `<base>..HEAD`. If anything commits between the end of the build and the review, the reviewer judges a different candidate. Fix: record `candidate = git rev-parse HEAD` when the builder finishes, review `<base>..<candidate>`, and treat the review as void if `HEAD` moved.

## Knowledge check (§3.5)

- **Instructions vs permissions:** right. The sharper point is *enforcement*. Instructions are text the model can ignore, misread or have overridden by injected content. Permissions are enforced by the harness or OS, whatever the model decides. My harness does both: the prompt says "don't fix code", and the harness reverts the change if it does.
- **Fresh vs inherited context:** close. Inherited means the child gets the parent's *conversation* (a fork or a resumed session), so it shares the parent's assumptions. A new session that only gets a task brief from the orchestrator is still *fresh*. All my sessions are fresh.
- **Base vs candidate (restated 2026-12-07, pass):** my answer caught the drift risk: without a pinned candidate, unrelated commits get reviewed as part of the feature. Tightened: the base is only the commit the diff is measured from, not a guarantee that it works. The worse failure is tests on X, review on Y, merge of Z, so check the pinned SHA again before merging. With "require up to date" branch protection, CI tests base + candidate, which is what actually merges. Reference answer: base = the exact commit the work started from (say `main` at `a1b2c3`). Candidate = the exact commit that contains the proposed change (`d4e5f6`). A review or test result is valid only for that pair. If the candidate changes, rerun it.
- **Worktree resource limits (explained 2026-12-07, pass):** I covered git-ignored files (`node_modules`, `.env`) needing setup per worktree, port clashes and shared home-dir caches. Missed: DBs/containers/temp paths, RAM limits on 16 GB, and what Git shares (objects, refs, config, hooks, stash). Port mechanism, concretely: `PORT=5173+N` per worktree `.env.local`, or port 0 + pass the real port to Playwright `baseURL`. Reference answer: a worktree isolates *files and branch*, nothing else. Example: two builders in two worktrees of game-flipper each run `npm run dev` and both try port 5173. Both Playwright runs launch Chromium, and on 16 GB RAM they become slow or flaky. Each worktree needs its own `node_modules` (disk, install time). If tests used a DB file or a fixed temp path, they would overwrite each other. Git config, refs and hooks are shared, and one branch can't be checked out in two worktrees at once. So with parallel writers, give each worktree its own port, its own data dir and a cap on parallel e2e runs.
- **Tests vs review:** right. Tests are deterministic and repeatable. They check only what someone encoded, and they make the authoritative gate. Review is probabilistic: it catches missing requirements, design, security and test weakening that tests don't encode, but it can produce false findings. So a review finding is evidence, not a gate.

## What surprised me

The finished result: a complete, playable game with no blocking bugs, and I wrote none of it.

## Lesson: where the test gate runs matters more as the suite grows

- **Problem:** at first the builder ran the full test suite after every implementation step. As the suite grew, one full run (unit + Playwright e2e) took ~30 min. Running it on each step stretched a single feature to a couple of hours.
- **Fix:** the harness, not the builder, runs the full `npm run verify` once, after the builder's session ends. If it passes and no code has changed since, the reviewer doesn't rerun the full suite. It runs only `npm test` and the e2e specs for that feature. The reviewer prompt checks "no code changed since" with `git diff --stat <verify commit> HEAD`.
- **Why it's valid:** a test result is only valid for the exact commit it ran on. Reusing it is safe only while the candidate hasn't moved, which is the same rule as base/candidate pinning. The `git diff` check enforces that. CI reruns the full suite on the PR to `main` as a final check.
- **Flakiness (added 2026-12-07):** some e2e runs failed intermittently and had to be restarted. Restarting until green can hide real races. Better: Playwright `retries: 1` with a trace on failure, treat "flaky" (passed only on retry) tests as a list to fix, and log reruns per candidate.
- **Harness gate ≠ merge gate:** the harness blocks the *next harness step* until verify passes. Only a required status check on `main` blocks a *merge* by anyone (agent, script, me). game-flipper has both: the ruleset "Protect main" requires a PR and the `verify` check, and `ci.yml` runs on every dev → main PR. PR #4 went red (run 204) before it went green (run 206) and merged. Earlier, CI ran on every push to dev; it moved to the release PR because the harness already runs verify before pushing.
- **General rule:** while the agent works, it runs fast checks scoped to the change; the full gate runs once per candidate. Later options: run tests in parallel, run only the tests affected by the change, and use a time budget per gate (already `gateTimeoutMinutes: 45`).

## Next steps

1. Fix the two corrections above, then run a few features to see whether the rejection rate changes.
2. Phase B comparison: pick ≥5 small features (UI polish backlog) and do half with one agent plus my review, and half through the harness. Log both in PROGRESS §10.
3. Demonstrate "failing CI blocks merge": confirm branch protection on `main` requires `CI / verify`, then open a PR with a deliberately failing test.
4. Parallel builders in worktrees only after the resource limits above are handled.
