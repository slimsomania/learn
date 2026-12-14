# Progress

Tracks the phases in [ROADMAP.md](ROADMAP.md). For each topic: study -> explain the knowledge check -> follow the selected SDK example -> apply it to a real task. Tick items only after doing them; editing this roadmap does not complete the learning. Log §10 task metrics so single-agent and team setups can be compared on evidence.

## Current phase

**Phase 0: Safety and access** (ROADMAP §1.1; existing VPS audit in §5.1; access/budget questions below). Started: 2026-11-06. Security precedes tool grants; pending optional CLI/cloud/VPS work does not prevent approved IDE study in A.

Recommended core order: **0 -> A -> B -> E -> D**; D can run alongside E after B is repeatable. C and F are optional. No fixed weekly calendar or mandatory extra harness/certificate.

**Next moves (2026-12-09):**
1. Run one exact-SHA, fresh-context review on an approved ticket. Give the reviewer the spec, the pinned base..candidate diff and the check results, not the implementer's narrative. This closes the §3.3 pinning gap and the §3.6 practice gap.
2. Start E1 for the support capstone with a labeled synthetic batch and a non-AI (rules-and-template) baseline. Measure quality and reviewer time before adding tools, retrieval or more agents.

## Phase status

| Phase | Machine | Status | Started | Exit criterion met |
|---|---|---|---|---|
| 0. Safety and access | both + existing VPS | in progress (§1.1 reading done) | 2026-11-06 | |
| A. Single-agent mastery | both | not started formally; customization evidenced in game-flipper (CLAUDE.md, role prompts) | | no single-agent §10 baseline yet |
| B. Coding-agent team | both | in progress: §3.1–3.6 studied, harness evidence (see §3 table) | 2026-11-13 | partial: test gate and required CI check on `main` evidenced; isolated review partial (see §3 table); candidate pinning and matched comparison open |
| E. Building AI applications | both; approved APIs | not started; E1 may start now, alongside A's baseline and B's matched runs (ROADMAP §1, revised 2026-12-09) | | |
| D. Scripted orchestration | home; work if approved | early prototype ahead of order (game-flipper harness, home) | 2026-11-16 | partial: bounded retries, timeouts, persisted state, human escalation; not yet run on a second repo |
| C. Local inference (optional) | home | not started | | |
| F. Model adaptation / internals (optional) | home + cloud GPU | not started | | |

### Phase 0 study and application (ROADMAP §1.1)

Reading reported complete by the learner (2026-11-06). Knowledge checks and practice outputs are not yet done.

| Item | Read | Knowledge check explained | Practice output | Status |
|---|---|---|---|---|
| (work) VS Code security + Copilot policy surfaces | [x] 2026-11-06 | [ ] trust, approvals, sandboxing, model-policy scope | [ ] permitted tools/models recorded; denied mutation demonstrated in a disposable session | reading done |
| (home) Claude permissions | [x] 2026-11-06 | [ ] prompt guidance vs enforced capability | [ ] tools restricted before shell/network access granted | reading done |
| (both) OWASP LLM01 / LLM02 / LLM06 | [x] 2026-11-06 | [ ] trace untrusted data to privileged actions | [ ] synthetic injection/secret test; no production credentials in worker context | reading done |
| (VPS) Hermes security + updates/backups | [x] 2026-11-06 | [ ] backend, credential and update boundaries | [ ] §5.1 audit (see VPS checklist below) | reading done |

### Section 3 study and application (ROADMAP §3.1–3.6; Phase B, early D)

Studied by the learner through §3.6 (§3.6 learner-reported 2026-12-09). Evidence: [game-flipper](https://github.com/slimsomania/game-flipper), checked against its git history on 2026-11-30. Notes: [notes/section-3-agent-team-harness.md](notes/section-3-agent-team-harness.md).

| Item | Status | Evidence / gap |
|---|---|---|
| §3.1 Roles | done | Planner (Opus, high effort), builder (Sonnet), reviewer (Opus, high effort), maintainer (Sonnet, every 8 sessions) |
| §3.2 Communication | done | Mechanism 3 (repo artifacts): `feature_list.json`, `progress.md`, commits. Each session gets a fresh context. Agent teams not used |
| §3.3 Handoffs | partial | Review range `<base>..HEAD` records the base only; the candidate is not pinned. **The reviewer prompt also reads the builder's notes and progress entry**, so it is not spec + diff only (learner believed it was) |
| B: isolated review | partial | Per-feature harness reviewer reads the builder's notes (not narrative-free). Milestone reviews by Copilot and Antigravity (Google models): fresh context, other model families, scoped by the list of features done, with context CLAUDE.md, src, GAME_DESIGN.md, ARCHITECTURE.md and `feature_list.json` (`progress.md` not in the prompt, learner-checked). Still not narrative-free: each feature's `notes` field holds the builder's account and the harness reviewer's "Reviewed:" verdict (checked in the repo 2026-12-07). Fix: pass only id/title/description/acceptance. Each found ≥1 bug the harness missed. Fixes were made outside the harness, checked by a separate Claude session, exit criterion: full test run passes. No commit range recorded per milestone review |
| §3.4 Orchestration levels | done | Level 1: manual multi-agent research and verification. Level 3: scripted harness (`harness/run.ts`) that spawns headless `claude -p` sessions; it does not use the Claude Agent SDK. Level 2 (subagents/teams in one session): not separately evidenced |
| §3.4 Gates are code | done | `npm run verify` (unit + Playwright e2e) runs before review. Checked via GitHub API 2026-12-07: active ruleset "Protect main" requires a PR, required status check `verify` (GitHub Actions), no force-push or deletion. `ci.yml` runs on PRs to `main` (dev → main releases). Real red run: CI run 204 failed on PR #4 (`8ffb37e`, 2026-11-29); PR #4 merged only after run 206 passed. Bypass list not visible without auth; "require branch up to date" is off |
| §3.5 Materials | studied (2026-12-07) | Learner-reported, all rows: Copilot vs Claude harness, Copilot and Claude cloud agents, Claude Code local practice, git worktrees, CLAUDE.md / Copilot instructions / AGENTS.md loading. Notes: [claude-code-skills](notes/claude-code-skills.md), [copilot-instructions](notes/copilot-instructions.md), [copilot-custom-agents](notes/copilot-custom-agents.md). Row practice outputs (skill demo in a real repo, loaded-instructions check in a fresh session, worktree port/DB isolation, failing check blocks merge) not yet evidenced |
| §3.5 Knowledge check | 5/5 (2026-12-07) | All five explained. Base vs candidate and worktree limits passed on 2026-12-07 with gaps noted in [section-3 notes](notes/section-3-agent-team-harness.md#knowledge-check-35): DBs/containers, RAM cap, shared Git refs/config/hooks |
| §3.5 Work row practice (Copilot roles) | done (2026-12-07) | Learner built the [MS Learn customization lab](https://microsoftlearning.github.io/mslearn-github-copilot-dev/Instructions/Labs/LAB_AK_15_configure_customize_github_copilot_vscode.html) (ContosoInventory Product feature): planner, implementer, read/search-only reviewer, review → fix loop via `handoffs`. Doesn't count for §3.6: handoffs share one conversation |
| §3.5 Home row practice (memory + skills) | done (2026-12-07) | Repo configuration: game-flipper CLAUDE.md and role prompts. Skills: [hermes-skills](https://github.com/slimsomania/hermes-skills) (private; read 2026-12-07), 5 Hermes skills over an LLM wiki: `document-capture`, `learning-plan` (triggered by description, with do/don't-use clauses), `visa-watch` and `ai-digest` (daily cron → Telegram), `e39-listing-watch` (manual). Strong: failed fetch ≠ "nothing new", commit-per-run evidence, verification sections. Open: add a completion footer to `document-capture` (it once failed silently) and confirm it fires without being named; web-reading skills also commit/push, so untrusted content shares a session with shell/git credentials → Phase 0 LLM01 and §5.1 audit |
| B: >=5 matched tasks vs single agent | open | No single-agent baseline to compare against |
| §3.6 Work-side team (Copilot only) | studied (2026-12-09); practice partial | Learner-reported study. Practice (work PC, 2026-12-09, learner-reported): on the Copilot customization starter app (the §3.5 lab app), planner, implementer and reviewer run as separate roles (learner: "separate engine"); then a second reviewer in a separate session, outside the original context, given the spec originally handed to the planner. That is the fresh-context review §3.5's `handoffs` lab lacked. Surface: VS Code Copilot extension; model: GPT-6.2 Luna for this task (learner-reported 2026-12-09; not in the Dec 7 picker list, which had GPT-6.2 Sol, so confirm the name). Team policy: every change reaches a branch through a PR, with Copilot code review as one reviewer. Gaps: a lab app, not a real work ticket; whether this task itself went through a PR not recorded; no deterministic test run or required CI check recorded (Copilot review isn't a deterministic gate); whether the second reviewer saw the exact base..candidate diff not recorded. Full exit: one real work ticket through separate approved implementer and reviewer sessions (fresh reviewer context, not `handoffs`), with deterministic tests and PR checks; record models and surface used. Earlier evidence: platform "brain" built with multiple Copilot agents: check requirements, compare against existing code, implement, open PR, review, commit (learner-confirmed Copilot only, 2026-11-30). Models, surfaces and gates not recorded |

### Section 4 study and application (ROADMAP §4: working with different models together)

Studied by the learner (learner-reported 2026-12-10).

| Item | Status | Evidence / gap |
|---|---|---|
| §4 reading + [AI Coding Workflows: From Cloud to Local](https://www.deeplearning.ai/courses/ai-coding-workflows-from-cloud-to-local) (DLAI + JetBrains) | studied (2026-12-10) | Learner takeaway: OpenCode is a vendor-independent harness that works with hosted models (via OpenRouter) and local ones (LM Studio). Not installed or used on a real task yet |
| Existing multi-model setup (Hermes, VPS) | in use (config.yaml v52 supplied 2026-12-10) | OpenRouter (`https://openrouter.ai/api/v1`, chat_completions). Primary `poolside/laguna-s-2.1:free`; fallbacks in order `nvidia/nemotron-3-ultra-550b-a55b:free` → `thinkingmachines/inkling:free` → `cohere/north-mini-code:free`. Exception: `visa-watch` cron uses paid `google/gemini-3.7-flash`; `e39-listing-watch` and everything else use the free chain. Toolsets on both CLI and Telegram include terminal, code_execution, file, browser, web, memory, delegation, cronjob. Gaps: (1) is the model that actually answered logged per run (§4 "resolved provider")? (2) OpenRouter privacy/data-policy settings not checked for the four free models, which see every non-visa task, including memory and file contents; (3) free models + web/browser input + terminal/file/git in one session: untrusted page text can reach privileged tools (Phase 0 LLM01/LLM06, §5.1 audit); (4) free-tier rate limits and model removals make the chain's behaviour change without a config change |
| §4 knowledge check | open | Explain the variable being changed, resolved provider, context/effort settings and billing identity, using the Hermes fallback chain as the example |
| §4 practice: matched comparison | open | Same base commit and acceptance criteria. (a) fresh-context review by the same model vs (b) a review by a different model; record §10 metrics. Candidates at home: Claude Code vs `agy`, or OpenCode + OpenRouter |

### Phase E study and application

Use the assigned sources in ROADMAP §6. Do not mark a live API/cloud criterion complete from a stub-only exercise.

| Slice | Study / knowledge check | Application evidence | Status |
|---|---|---|---|
| E1 (§6.1) | Agent/workflow choice, tool contracts, success/risk boundaries | Bounded user workflow, baseline and initial labeled examples | not started |
| E2 (§6.2) | Native API, schemas, refusal/tool continuation, bounded state | One validated API/tool loop with failure and limit checks | not started |
| E3 (§6.3) | Error analysis, held-out data, judge calibration, traces | Failing CI regression, retained report and visible request/tool trace | not started |
| E4 (§6.4) | General MCP before C# SDK; framework state and approval | Two read-only tools, compatible host, real denial and restart recovery | not started |
| E5 (§6.5) | Retrieval/reranking, authorization, freshness/deletion | Comparison and document/permission checks if RAG is included; literacy required | not started |
| E6 (§6.6) | Reliability, Python packaging, containers, identity and release operations | Fault checks, small Python component, hosted release/rollback and runbook | not started |

## Courses and resources completed

| Date | Item | Hours | Notes / practice evidence | Notes |
|---|---|---|---|---|
| 2026-11-05 | §2 Read first: Building effective agents (Anthropic) | | [notes/section-2-core-concepts.md](notes/section-2-core-concepts.md) | Five patterns; skip the tooling section |
| 2026-11-05 | §2 Read first: A practical guide to building AI agents (OpenAI, web) | | same | Single / manager / decentralized; guardrails |
| 2026-11-05 | §2 Read first: Effective context engineering for AI agents (Anthropic) | | same | Source of the prompt-structure checklist |
| | **§2 total** | ~2–3 h (roadmap estimate) | Exit criterion met | Follow-ups: A2A (optional §6.7) and evals (§6.3/§10) flagged for deeper study; completed readings need not be repeated |
| 2026-11-06 | §1.1 Phase 0 security reading (VS Code/Copilot policy, Claude permissions, OWASP LLM01/02/06, Hermes security/updates) | ~4 h (roadmap estimate) | Learner-reported reading only | Knowledge checks and practice outputs open; see Phase 0 table |
| 2026-11-13 → 11-29 | §3.1–3.5 coding-agent team: roles, communication, handoffs, orchestration levels, materials | learner-reported; 2–3 days of active work | [game-flipper](https://github.com/slimsomania/game-flipper) harness: 65 features, 11 milestones, all done; see §3 table | Section studied; Phase B exit criterion only partly met |
| 2026-12-07 | §3.5 materials (both machines): memory/instructions, skills, Copilot custom agents, AGENTS.md, worktrees, cloud agents | learner-reported | notes listed in the §3 table | Knowledge check 5/5; practice outputs open |
| 2026-12-09 | §3.6 work-side Copilot team: surfaces, role files, CLI `/fleet`, model selection and Claude defaults, PR review, gates, Fusion | learner-reported | — | Studied |
| 2026-12-09 | §3.6 work practice: plan → implement → review on the Copilot customization starter app, plus a second fresh-context reviewer given the planner's spec | learner-reported | see §3 table | Partial: VS Code, GPT-6.2 Luna; lab app, not a real ticket; tests and required checks not recorded |
| 2026-12-10 | §4 working with different models + DLAI "AI Coding Workflows: From Cloud to Local" (Claude Code ↔ OpenCode, OpenRouter, LM Studio) | learner-reported; course ~1.5 h (roadmap estimate) | see §4 table | Studied; knowledge check and matched comparison open |

## Task metrics (ROADMAP §10)

| Date | Task | Setup (single / team / models) | Time to accepted change | Human minutes | Defects found later | Useful vs false review findings | Cost |
|---|---|---|---|---|---|---|---|
| 2026-11-13 → 11-29 | game-flipper: full game, 65 features / 11 milestones (home) | Team, scripted: Claude Agent SDK; planner + reviewer Opus, builder + maintainer Sonnet; ad-hoc extra reviews by Copilot and Antigravity | 191 harness sessions over ~2 weeks of calendar time; learner reports 2–3 days active | Learner wrote the game design and resolved blocked features; reports writing no code | No blockers; UI polish open | Harness reviewer: 9 rejections (sent back to builder) out of 76 reviews; learner estimates ~5 useful findings. Copilot/Antigravity: 1–2 issues per manual pass | Claude Pro subscription, no extra spend; ~$205 API-equivalent (harness estimate summed from commit messages) |

## Open questions / decisions

API/deployment preparation can be arranged when needed (learner-reported, 2026-11-06). No immediate answer is required; actual access, work approval and a spending cap still need to be established before paid/live exercises. This is not authorization to provision resources or incur charges.

- Work, check yourself first (ROADMAP §3.6), then ask the admin about what's missing:
  - [x] Work-account screenshots show a selectable Cloud execution target (2026-11-05); successful execution, issue assignment and policy approval remain unconfirmed
  - [x] Work-account model picker shows GPT-6.1 Sol, GPT-5.6 Sol and GPT-5.6 Luna (2026-11-05); this is not a complete model inventory or proof of policy coverage
  - [x] Copilot CLI installs and signs in (learner-confirmed, 2026-11-05)
  - [x] Copilot CLI v1.0.123 answers prompts on GPT-6.1 Sol in a work repo; the session consumed AI Credits. Org policy disables third-party MCP servers and the built-in GitHub MCP server in the CLI; `gh` not installed (screenshot, 2026-12-07)
  - [x] Copilot app model picker: GPT-6.2 Sol, GPT-6.1 Sol, GPT-6 Sol, GPT-6 Luna, GPT-5.6 Sol, GPT-5.6 Luna, GPT-5.3-Codex; all OpenAI, no GPT-6.1 Terra or Astra in this picker (screenshot, 2026-12-07)
  - [ ] Ask which Copilot Fusion tiers are allowed and whether any include Anthropic models (Fusion Max includes Claude Sonnet 5.5); keep Fusion off until then
  - [ ] Successful Cloud task and "Copilot" issue assignment: learner thinks both are available (2026-11-05); verify on an approved repository
  - Current work scope is GitHub Copilot only (learner-confirmed, 2026-11-05); separate Agent HQ Codex/Claude partner agents are out of scope, not an outstanding access question
  - [ ] Confirm allowed models and whether any non-OpenAI models are enabled; vendor diversity is not required. The Dec 7 picker shows OpenAI only, but that is one surface, not the policy
  - [ ] Confirm policy coverage for delegated/built-in/fallback, PR review, permission-approval and background model paths; learner thinks coverage exists (2026-11-05), but enforcement remains unconfirmed and main-model selection alone does not establish no-Anthropic compliance. Several built-in CLI agents default to Claude models (ROADMAP §3.6); ask whether org policy blocks them
  - [ ] Ask whether the enterprise sets `strictPluginOnlyCustomization` (can block repo `.github/agents`) or `vscode.temporaryAllowLocalHarness`
  - [ ] After 2027-01-12 (org model-targeting rules removed), recheck which models are enabled at work
  - [ ] Confirm approved application-model endpoints, authentication, quota/budget and telemetry/data handling; Copilot access does not establish Azure API entitlement
  - [x] Actions, repository protection and workplace Docker use are available (learner-confirmed, 2026-11-05)
  - [ ] Confirm Azure access and workplace Docker licensing before the corresponding practice; Docker availability alone does not establish licensing
  - [x] Work platform "brain" (LLM wiki approach, multiple agents checking requirements → implement → PR → review) was built with Copilot only (learner-confirmed, 2026-11-30); recorded in the §3 table as early §3.6 evidence. The exact models and Copilot surfaces used (IDE, CLI, cloud agent) were not recorded
- VPS (Hermes, ROADMAP §5.1):
  - [x] Note the exact Hetzner plan: CX23, 2 vCPU / 4 GB / 40 GB (2026-11-02)
  - [ ] Inspect/back up the source build and data, preserve local patches, and check applicable release/security fixes against the reported build below
  - [x] Hermes update reported complete (2026-11-06); whether the installed build is the latest applicable release remains unverified
  - [x] Exact Hermes version supplied: `v0.22.0+119.g0e427d7` (2026-09-24 as reported; upstream commit `0e427d7` is dated 2026-10-13), stable, local build (learner-reported, 2026-11-06)
  - [ ] Verify the running gateway matches the reported build and check applicable releases/fixes. Latest upstream is v1.0.0 (2026-12-08), so the reported build is behind. Four advisories probably apply depending on the features in use, and v1.0.0 has breaking changes to check before updating (ROADMAP §5.1)
  - [ ] Set container limits that fit 4 GB/40 GB, then check host RAM headroom with `free -m` and `docker stats` during a light job
  - [ ] Check §5.1 authorization, approvals, backend/mount/network isolation, credential passthrough, hooks/plugins and secret protection
- Home, when selecting API/extra-reviewer practice:
  - [x] Claude Pro used with Claude Code (learner-confirmed, 2026-11-06; roughly $20/month as reported, not a verified pricing quote)
  - [x] Current Codex access: unavailable; learner is willing to add it if needed (2026-11-06), not a purchase commitment or required setup
  - [ ] Check available API access and credit/budget privately; do not put keys in notes/chat (application API billing is separate from consumer subscriptions)
  - [ ] If choosing codex-plugin-cc, check existing ChatGPT/Codex authentication and limits or API access; a paid ChatGPT plan is not inherently required
  - [ ] Choose a small inference/evaluation budget before E2/E3; check separate cloud/Search/telemetry costs before E5/E6
  - [ ] Optional F only: assess §8.1 readiness and confirm actual cloud GPU availability/VRAM/cost before training; no fixed free quota assumed

## Revision note

2026-11-05: synchronized phase order and study/application checkpoints with the validated roadmap revision. Existing completion records and the checked VPS specification were preserved. No new learner progress, account approval, live deployment or successful lab is claimed.

2026-11-05: recorded screenshots confirmed by the learner as coming from the company-managed work account: Cloud is selectable and three OpenAI models are visible. No successful cloud run, CLI access, issue assignment or delegated/background model-policy enforcement was demonstrated.

2026-11-05: learner confirmed work Copilot CLI installation/sign-in and availability of Actions, repository protection and workplace Docker use. Cloud execution/issue assignment and no-Anthropic policy coverage were reported tentatively ("I think so"), so remain open. Azure/API access, budgets and Docker licensing were not confirmed.

2026-11-06: learner confirmed Claude Pro with Claude Code, reported no current Codex access but willingness to add it if needed, and reported Hermes updated to the latest version. Exact running Hermes version, backups, security and resource checks remain unverified.

2026-11-30: learner reported §3.1–3.5 done, with the game-flipper harness as evidence. Checked against the repo's git history: 191 sessions, 65/65 features done, 10 features blocked and escalated to the human, 9 review rejections, ~$205 API-equivalent. Two corrections: the reviewer also reads the builder's notes (the learner believed it saw spec + diff only), and the candidate commit is not pinned. Phase B is partial and Phase D has an early prototype. No single-agent baseline exists yet.

2026-11-06: learner supplied Hermes `v0.22.0+119.g0e427d7` (2026-09-24), stable, local build. Exact-version reporting is complete; latest-release status and running gateway verification remain open, as do backups and security/resource checks. The supplied version shares the base/date of the earlier report.

2026-12-07: learner reported §3.5 materials studied: harness differences, cloud agents, local Claude Code practice, worktrees, and how CLAUDE.md, Copilot instructions and AGENTS.md load. Recorded as study only. The rows' practice outputs are not yet evidenced. Same day: learner explained base vs candidate and worktree resource limits; knowledge check now 5/5 (gaps recorded in notes).

2026-12-07: learner described the game-flipper release flow (dev → main PR, CI required). Checked via the public GitHub API: ruleset "Protect main" is active with a required `verify` check; PR #4 had a failing run (204) before a passing one (206) and merge. Recorded "failing CI blocks merge" as evidenced, with bypass settings unverified.

2026-12-07: learner reported building the MS Learn Copilot customization lab (planner/implementer/reviewer). Recorded as the §3.5 work-row practice output.

2026-12-07: learner described milestone cross-model reviews (Copilot, Antigravity) of game-flipper: feature-list scope, context incl. `feature_list.json`, whose `notes` carry builder and reviewer narrative (`progress.md` not included), ≥1 bug found each time, fixes checked by a separate Claude session with a full test run. Recorded isolated review as partial; corrected the Phase B status line, which had listed isolated review as evidenced.

2026-12-07: learner reported Hermes skills in regular use; read the private hermes-skills repo (5 skills). Recorded as the §3.5 home-row practice output together with the game-flipper CLAUDE.md.

2026-12-09: learner reported §3.6 (work-side Copilot team) finished. Recorded as study only. The §3.6 work practice (one real ticket through separate implementer and reviewer sessions with tests and PR checks) and the admin questions above remain open.

2026-12-09: learner reported §3.6 work practice on the Copilot customization starter app: separate planner, implementer and reviewer roles, then a second reviewer in a separate session given only the planner's original spec. Recorded as partial. The fresh-context second review is new compared with the §3.5 `handoffs` lab, but it ran on a lab app, and models, surface, tests, PR checks and the review's diff scope weren't reported.

2026-12-09: learner added: VS Code Copilot extension, GPT-6.2 Luna (not in the Dec 7 picker list; name to confirm), and a team policy that all changes go through PRs with Copilot code review as a reviewer. §3.6 practice stays partial: lab app, no deterministic tests or required CI check recorded, and the review's diff scope isn't known.

2026-12-09: roadmap revised after an independent relevance audit (GitHub Copilot, GPT-6.2 Sol). E1 may now start alongside A's baseline and B's matched runs; two next moves added above. Hermes build date annotated (upstream commit dated 2026-10-13) and latest upstream release noted. No learner progress is claimed.

2026-12-10: learner reported §4 studied, including the DLAI "AI Coding Workflows: From Cloud to Local" course (OpenCode with OpenRouter or LM Studio). Learner also described Hermes model routing: OpenRouter, a Gemini model pinned for one web-scraping task, and a ranked free-model fallback chain for other tasks. Recorded as study plus existing setup. The §4 knowledge check and matched comparison remain open. Data policy and per-run model logging for the free models remain unchecked.

2026-12-10: learner supplied Hermes model config (config.yaml v52): four-model free OpenRouter chain, paid `google/gemini-3.7-flash` only for `visa-watch`, full toolsets on CLI and Telegram. Recorded in the §4 table with four open checks: per-run model logging, free-model data policy, untrusted web input reaching terminal/file tools, and free-tier churn.

2026-12-13: learner pointed out that §5 describes the game-flipper harness pattern. Re-read `harness/README.md`, `run.ts`, `lib/claude.ts` and `lib/shell.ts`: headless `claude -p` with stream-json, scoped permissions with prompts disabled, per-role models, feature/session IDs, outcome classes, session and gate timeouts, process-tree kill, attempt limits separate from transient retries, harness-run gate, base..HEAD review range, WIP checkpoints, lock file and human escalation are all present. §5 gaps: full `process.env` passed to workers, same-vendor in-loop review, one tree and one run (no worktrees or parallel workers), no hard aggregate cost cap, no deliberate failure injection, no second repo, no Copilot work route. Corrected the §3.4 line: the harness spawns `claude -p`, not the Agent SDK. Added a reading note to ROADMAP §5.
