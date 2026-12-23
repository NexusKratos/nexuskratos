# Nexus Kratos — Distributed Orchestration Architecture Notes

Date: 2026-12-16  
Status: Working architecture; proposed subsystem boundaries, not approved implementation specification.

## Product goal
A largely autonomous software delivery platform usable by nontechnical end users, with deeper architectural controls for technical operators. Design for up to 10,000 distributed builders without requiring that scale at launch.

## Architectural separation
**Global orchestration coordinates the workforce and delivery; local orchestration executes assigned work.** Task Orc is strongest at the builder level and remains an independent project. Reuse or embed it locally where suitable, without forcing it to become a multi-tenant global control plane.

### Logical subsystems
1. **Kratos Architect** — requirements, architecture, planning, task decomposition, acceptance criteria, cross-provider architectural challenge.
2. **Kratos Command** — global scheduling, tenant/project coordination, dependency management, assignment, delivery tracking, independent duplicate execution where warranted.
3. **Kratos Registry** — builder identity, capabilities, availability, authorization, trust signals, capacity and limits.
4. **Kratos Continuity** — durable project/task context, execution history, checkpoints, decisions and resumable handoffs; no critical session state exclusively on a builder.
5. **Kratos Builder** — local agent on participant machines; receives bounded assignments, runs Task Orc for local task/model orchestration and Hex where appropriate, returns artifacts and evidence.
6. **Kratos Gate** — independent code review, tests, security checks, PR validation and controlled merge/integration policy.
7. **Kratos Ops** — role-aware observability, human intervention, fleet health, automated recovery and operational policy.

These are **logical modules**, not a mandate for seven microservices. Start modular and extract deployable services when justified.

## Workforce and session continuity
- Every assignment carries tenant, project, task, attempt and builder identities.
- Command tracks ownership, leases, heartbeats, deadlines, task dependencies, retries and reassignment.
- Builder-local sessions periodically checkpoint progress and artifacts; Continuity stores durable state so another builder can resume.
- Distinguish task state from execution attempts. Support deliberate redundant execution and independent verification without accidental duplicate merges.
- Use controlled Git branches/PRs and artifact provenance to avoid conflicting code writes.
- Candidate infrastructure: PostgreSQL for durable transactional state, Redis Streams for coordination, object storage for checkpoints and large artifacts. These are proposals pending detailed design.

## Cross-provider review policy
Architectural decisions and critical changes may require independent review by a different model family; routine tasks can follow a lean path. Reviewer context should remain independent, review cycles bounded, and unresolved material disagreements escalated to a human. Track cost per successful delivery, not merely token price.

## Kratos Ops
**Observability:** OpenTelemetry traces, metrics and logs correlated by tenant/project/task/attempt/builder; dashboard for progress, queues, failures, health and costs.

**Human operations:** RBAC/tenant-scoped views; pause/resume projects, inspect decisions, reassign work, approve critical actions, investigate incidents and stop unsafe execution.

**Automated operations:** detect missed heartbeats, expire leases safely, trigger recovery from checkpoints, quarantine suspect output and escalate unrecoverable situations.

**Outcome metrics:** time from request to merged PR, successful delivery rate, review rejection/regression rates, human intervention minutes, builder utilization, and cost per successful task.

## Scalability and security principles
- Logically centralized control plane with horizontally scalable workers; partition or shard by tenant/project as necessary.
- Tenant isolation must cover data, credentials, logs, artifacts, authorization and budgets.
- Builder is untrusted for global state changes; verify claims and evidence before accepting results.
- Autonomous by default, observable by design, recoverable by architecture; humans retain override authority.

## Open design questions
- Centralized versus per-project orchestrator processes; preferred direction is a shared control plane with project-scoped execution coordination.
- Precise interfaces between Command, Continuity, Gate and builder.
- Lease semantics, idempotency, fencing and failover consistency.
- Artifact storage, context checkpoint format, and session privacy boundaries.
- Scheduling optimization, reputation signals and fairness across tenants.
- Task Orc embedding versus process/API integration.

## Session decision record
Discussion concluded that Task Orc is best positioned **inside the builder**, while Nexus Kratos requires a separate global distributed workforce and session orchestration layer. Kratos Ops was accepted as the name for the seventh logical subsystem. Other details above remain design proposals.
