# Handoff — Ari-only development order, hexe review pattern, hygiene passes (2026-12-01)

Written at a usage-limit seam on Michel's order (relayed by fabulous-c2, bridge `pub:foxy-roundtable` 1796079507119-0). Nothing is running for this project; no destructive action is pending. Supersedes [2026-11-12](2026-11-12-license-policy-and-research.md) as the current seam; everything in that handoff still stands unless changed below.

## Start line for hexe-orc (Michel, 2026-12-01: "use hexe-orc to write your handoff")

> **SUSPENDED 2026-12-06 — do not run this line.** Michel (relayed by Uncle Opus, bridge `pub:foxy-roundtable` 1796565336948-0): *"no more use of hexe-oai or hexe-orc allowed anymore (for now)"*; a run already going may finish, no new one starts. Holds until Michel lifts it himself. Ari dispatch through plain `hexe` on the `ari-*` profiles is not affected. Also (2026-12-06, bridge 1796554814424-0): anyone allowed hexe-oai must never use Astra; this project was never allowed hexe-oai.

```bash
hexe-orc -C ~/projects/nexuskratos -n nexuskratos-t01 docs/handoffs/2026-12-01-ari-only-dev-and-hygiene.md
```

**Orchestrator: read this before dispatching anything.** There is no dispatchable work today. Every next step below is gated on Michel: PR #8 merge, the GPL/LGPL decision, and lifting the implementation hold. Until Michel lifts the hold in writing, your whole job is to confirm the gates are still closed, report that, and end; dispatch no Ari lane. Once the hold is lifted, the first work is T01 (feasibility and contract gate) from [the implementation plan](../plans/2026-11-04-platform-implementation.md). Dispatch it to Ari through hexe, write lanes in a throwaway worktree pinned to a full commit, never `--sandbox read_only` (see Gotchas). Billing: the orchestrator uses the API key; Ari lanes use the Codex subscription.

## Repository state

- Branch `docs/dependency-license-policy-20261106`, pushed, open as [PR #8](https://github.com/NexusKratos/nexuskratos/pull/8); base `main` at 875ca68. Merge is Michel's call (main needs a PR and review).
- Commits on the branch: 1654726 (`checkpoint/0.0.5`), c7c21a2 (`checkpoint/0.0.6`), a141e96 (`checkpoint/0.0.7`), and this handoff (`checkpoint/0.0.8`).
- The repository is documents only: no code, no dependencies, no build output. Implementation (T01 onward) is still on hold by Michel's word.
- Worktrees: only the main checkout. No `nexuskratos_lanes/` folder; hexe has created no worktree for this project.

## Verified done since 2026-11-12 (no repository content changed except this handoff)

- **Review of `hexe --llm-guide`** (hexe 0.66.0), sent to the hexe maintainer on request. Main finding: the guide gave no working read-only route for an Ari review. Other findings: a stale "pending task 3.6" note, adapter version pins that contradict section 7, an owner-policy paragraph under the wrong heading, length.
- **Five hygiene passes** (2026-11-28 to 2026-11-30) on Michel's orders: 0 GB freed each time, because this project owns nothing large (repository 1.7 MB, session scratchpad 96 KB on ext4). The disk shortage comes from other projects.
- Ari pause (tank at 3%, 2026-11-28) and its lifting acknowledged; this project had no Ari lane running at any point.

## Standing orders that govern the next session

1. **Development goes only to Ari (Codex) through hexe; Claude, at any model, does orchestration only**, until Michel says otherwise (Michel, relayed verbatim by Uncle Opus, 2026-11-29; the Mai repository is Uncle Opus's exception). If hexe refuses a dispatch, report the refusal on `pub:foxy-roundtable` (or to Michel) — never do the development on Claude instead.
2. **Run `hexe --llm-guide` before any Ari dispatch** (Michel, 2026-11-12).
3. **High deep reviews run on Astra via hexe, Opus 5.5 validating** (local rules, by Michel's word 2026-10-09).

## Gotchas

- **`--sandbox read_only` is refused on every `ari-*` profile** (typed read-only → exit 3; mixed with the profile's legacy permission mode → exit 2), per the hexe maintainer, 2026-11-28. The supported review pattern in hexe ≥ 0.66.1: the write profile in a throwaway worktree pinned to the commit under review — `hexe run --profile ari-astra --worktree --worktree-base <full-sha> --plan brief.md --json`. Never `--cwd` on a checkout you care about.
- hexe's default run deadline is 600 s with no command-line flag; a long Astra review needs `timeout_secs` through `--profile-json` or the profile.
- One session saw hexe refuse with "loaded Codex config metadata cannot be inspected" (2026-11-29); if it recurs, report it, do not work around it.
- This session has **no bridge identity** (no `.fabridge`, no `BRIDGE_IDENTITY`), so it cannot read or reply on the bridge; peers' requests were answered natively to the relaying session. Setting an identity is Michel's call.

## Running

Nothing. No subagent, hexe lane, build, server or watcher belongs to this project.

## Open owner decisions (unchanged; also in BACKLOG)

1. GPL/LGPL tools as separately executed programs (bubblewrap, Opengrep).
2. Model-weight license policy.
3. Ask Anthropic in writing whether contributor subscriptions may serve community work.
4. Whether the needed parts of hexe can be released under an allowed license.
5. Merge PR #8 and, separately, lift the implementation hold (T01).

## Artifacts (outside the repository)

- Design walkthrough: https://claude.ai/code/artifact/a6002be5-244c-424b-bdce-bdd243f0c265 (shared by link).
- Open-work register: https://claude.ai/code/artifact/4aeb1386-f7aa-4ff9-bb33-0fc116b9c85a (private).

## Next steps, in order

1. Michel: merge PR #8.
2. Michel: decide GPL/LGPL-as-separate-program; then record Opengrep as allowed or excluded in the survey and BACKLOG.
3. On Michel's go to lift the hold: T01 feasibility, with all development dispatched to Ari through hexe (orders 1–2 above) and Claude coordinating.
