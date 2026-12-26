# Changelog

## 0.0.16 — 2026-12-26

- Clarify that provider permission for volunteer account use is unresolved. Correct the README’s delivery section and link to the current 35-task plan.

## 0.0.15 — 2026-12-26

- Add a [session handoff](docs/handoffs/2026-12-26-provider-letters-drafted.md) and repoint `HANDOFF.md`.

## 0.0.14 — 2026-12-26

- Add [draft letters](docs/letters/2026-12-26-provider-questions.md) asking Anthropic, OpenAI, Google and GitHub whether volunteers may use their own accounts for community work. They have not been sent.

## 0.0.13 — 2026-12-26

- Refresh the current handoff: Claude sessions without a running task orchestrate only and dispatch work to Ari through hexe, replacing the 2026-12-23 order.

## 0.0.12 — 2026-12-24

- Add a [session handoff](docs/handoffs/2026-12-24-app-research-merged.md) recording the merged app research, the open owner decisions and the next steps; repoint `HANDOFF.md`.

## 0.0.11 — 2026-12-23

- Add a [research report](docs/reports/2026-12-23-planning-and-builder-app-architecture.md) on how to build the architecture and planning app and the builder app, with five sets of source notes and a verification record. It recommends proving one builder loop first, a disposable virtual machine per task, volunteer-owned API keys, and a guided planning workspace with two human approvals.
- Record the report's owner decisions and proposed task-order changes. The existing plan and accepted decisions are unchanged.

## 0.0.10 — 2026-12-23

- Add the proposed [distributed orchestration and Kratos Ops architecture note](docs/architecture/2026-12-16-distributed-orchestration-and-ops.md): seven logical subsystems, a global workforce orchestrator separate from builder-local Task Orc, durable session continuity, and operational controls. Design proposal only; the 35-task plan is unchanged.
- Reference the note from README, ARCHITECTURE, PLAN, BACKLOG and PROGRESS, and refresh `HANDOFF.md` now that the dependency license policy (PR #8) is merged.

## 0.0.9 — 2026-12-06

- Mark the hexe-orc start line in the 2026-12-01 handoff as suspended by the owner's 2026-12-06 order (no new hexe-oai or hexe-orc runs), and record the no-Astra-on-hexe-oai order.

## 0.0.8 — 2026-12-01

- Add a session handoff recording the Ari-only development order, the supported hexe review pattern, the hygiene passes and a hexe-orc start line; repoint `HANDOFF.md`.

## 0.0.7 — 2026-11-12

- Add a session handoff covering the license policy, building-blocks research, the Opengrep assessment and open owner decisions; repoint `HANDOFF.md`.

## 0.0.6 — 2026-11-07

- Extend the dependency license policy (ADR 0004) by owner decision: allow `Unicode-3.0`, `Zlib` and `CDLA-Permissive-2.0`; allow `MPL-2.0` only for dependencies used unmodified, with source locations listed in shipped license inventories.

## 0.0.5 — 2026-11-06

- Accept a dependency license policy (ADR 0004): MIT, Apache-2.0 and BSD-style permissive licenses (BSD-2/3-Clause, 0BSD, ISC, PostgreSQL); copyleft, source-available and proprietary code excluded; separately executed GPL/LGPL tools, other permissive licenses and model-weight licenses pending owner decision.
- Record a survey of open-source building blocks for agent memory, sandboxing, headless CLI execution and orchestration, including publisher terms that make API keys the first-class provider path.
- Point T01's future decision record at the next free ADR number, since 0004 is now taken.

## 0.0.4 — 2026-11-05

- Reconcile the technical implementation plan against the merged marketplace, framework/project-repository and Community Manager design.
- Extend the plan from 19 to 25 dependency-ordered tasks, adding scanner gating, per-project GitHub authorization, project catalog, GitHub-free onboarding, notifications/reputation and signed daemon distribution.
- Preserve existing protected workflow, separate website and optional Warboard; no executable platform, provider integration or deployment added.

## 0.0.3 — 2026-11-04

- Configure public repository security, protected branches/tags, private reporting, scanning, and restricted Actions permissions.

## 0.0.2 — 2026-11-04

- Record the live website and verified canonical-domain forwarding; platform implementation remains future work.

## 0.0.1 — 2026-11-04

- Establish the public NexusKratos project foundation and Apache-2.0 license.
- Record community contribution goals, four roles, multi-repository direction, and Warboard's planned relationship.
- Add contributor and private security-reporting guidance.
