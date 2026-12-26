# Handoff — app research merged, owner decisions open (2026-12-24)

Written at a usage-limit seam on Michel's order of 2026-12-24 11:02 (relayed by Foxy, bridge `pub:foxy-roundtable` 1798103016757-0). No work was in progress. Refreshed 2026-12-26 at 0.0.13 for Michel's new order on who does the work (see Standing orders); nothing else changed. Supersedes [2026-12-01](2026-12-01-ari-only-dev-and-hygiene.md) as the current seam; that handoff's repository state and next steps are out of date.

## Repository state

- `NexusKratos/nexuskratos`, `main` at `a277d3628af11b8f8ef3018aeef6e9cd8d888e74`, `VERSION` 0.0.11, equal to `origin/main`.
- This handoff is on branch `docs/2026-12-24-handoff` (written at 0.0.12, refreshed at 0.0.13), delivered by [PR #11](https://github.com/NexusKratos/nexuskratos/pull/11). Merging it is Michel's call.
- Documents only: no code, dependencies, build output or CI workflows. One checkout, no extra worktrees, no stashes.

## Verified done since 2026-12-01

- PR #8 (dependency license policy and building-blocks survey) merged 2026-12-23, merge commit `b2010d0`.
- PR #9 (distributed orchestration and Kratos Ops note, proposal only) merged 2026-12-23, merge commit `54c48b3`.
- PR #10 (planning-app and builder-app research) merged 2026-12-23, merge commit `a277d36`. Start with the [report](../reports/2026-12-23-planning-and-builder-app-architecture.md); the evidence and what was not verified are in the [verification record](../reports/2026-12-23-planning-and-builder-app-notes/coordinator-verification.md).
- All three merges were on Michel's word and used the documented solo-maintainer admin exception. **Nobody has independently reviewed the report**, and nothing in it was installed or run.
- Two WSL crashes on 2026-12-23 cost this project nothing: Git connectivity checks were clean afterwards.

## In progress

Nothing. The letters to the AI providers were offered to Michel and have not been started.

## Open owner decisions

1. **Provider questions:** ask Anthropic, OpenAI, Google and GitHub in writing whether volunteers may use their own API keys for community work. Recommended first, because the volunteer model depends on the answers.
2. **Build order:** prove one complete builder run before the planning app. Recommended yes. Merging the report did not approve this.
3. **Launch audience:** recommended a few trusted people on trusted projects.
4. **License exception** for unmodified GPL Linux kernels inside the isolated virtual machines. Recommended a narrow yes.
5. **Release signing:** who holds the keys, and which legal entity stands behind releases.
6. **Funding** for early AI drafting, reviews and central checks.

Older decisions that remain open (GPL/LGPL tools as separate programs, model-weight licenses, releasing parts of hexe) are in [BACKLOG](../../BACKLOG.md).

## Next steps, in order

1. Michel: merge this handoff's pull request.
2. When Michel says "draft the provider questions": write the letters for Michel to send. Do not send them.
3. If Michel accepts the build order: revise the [35-task plan](../plans/2026-11-04-platform-implementation.md) and its decision records, then present the revision for approval.
4. Only when Michel lifts the implementation hold: start with the feasibility and contract gate (T01), dispatched to Ari through hexe with Claude coordinating.
5. Small open defect: the README delivery section still says PR #2 is unmerged and describes 19 tasks; it is merged and the plan has 35.

## Standing orders

- **The implementation hold stands** until Michel lifts it.
- **Claude orchestrates only; Ari does the work through hexe** (Michel, 2026-12-26 01:58, relayed by Uncle Opus: Ari's tank is full, and a session with no running task acts "as orchestrator only"). This session had no running task. It replaces the 2026-12-23 order that Claude sessions do development themselves.
- The `agy` hand with the neon model is available through hexe for code reviews (same order). It has not been used in this project; run `hexe --llm-guide` before the first dispatch to either.
- No Fable model without Michel's consent. `hexe-orc` and `hexe-oai` need Michel's approval for each use.
- Heavy steps start only when a fresh 1-minute load is below 25. This project has none today.

## Gotchas

- `main` requires a pull request and a review, so a solo merge needs the admin exception and Michel's word. Merge with a merge commit, never a squash.
- The repository has no `.fabridge` file. Bridge replies use `BRIDGE_IDENTITY=claude@nexuskratos` per command; that name is subscribed to `pub:foxy-roundtable`.
- Hygiene and status reminders arrive about every four hours and require a one-line reply.

## Running

Nothing. No subagent, hexe run, build, container, server or watcher belongs to this project, so there is nothing to stop.
