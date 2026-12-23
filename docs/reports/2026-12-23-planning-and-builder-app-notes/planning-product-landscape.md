# Product design for an AI-assisted architecture and planning application

Research date and access date for every link: **2026-12-23**. Nothing was installed or run.

How to read the evidence labels:

- **[primary]**: read directly on the official page, repository, licence file or paper.
- **[abstract]**: only the paper's abstract was read. Methods and effect sizes were not checked in the full text.
- **[excerpt]**: only a search excerpt was seen. Confirm before quoting.
- **[vendor]**: a claim by the product's own maker, not independently tested.

**Short answer.** Build a guided, structured planning record with two human decisions (approve the architecture, publish the task graph). Do not build a Markdown document generator or a chat tool. Keep the working record in the database, and write each approved revision to Git as an immutable, readable export. Use models to ask questions, draft and criticise. Use ordinary code for validation, readiness and scheduling. The evidence supports clear intent, checkable contracts and controlled concurrency. It does not support long specifications, large reviewer panels or parallelism for its own sake.

## How do current tools structure idea to requirements to design to tasks?

### Takeaway
Tools have converged on requirements, design and tasks as separate artifacts, then diverge on gates. The 2026 direction is lighter planning sized to the work, questions asked up front, and deterministic code around the agents. Most are developer tools driven from a coding agent; none examined was shown to combine nontechnical intake, independent architecture review, an immutable approval record and a published task graph.

### Cited Findings

**Open-source tools: licence and activity**

GitHub metadata was read through the GitHub API on 2026-12-23. Stars show attention, not quality. "Reusable" means the root licence fits the project's allowlist; dependencies were not audited.

| Tool | Root licence | Latest release | Last push | Stars | Reusable? |
| --- | --- | --- | --- | --- | --- |
| [GitHub Spec Kit](https://github.com/github/spec-kit) | MIT | v1.5.1, 2026-12-15 | 2026-12-22 | 156,594 | Yes |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | MIT | v2.4.2, 2026-12-21 | 2026-12-23 | 77,648 | Yes |
| [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD) | MIT text plus a trademark notice | v7.2.1, 2026-12-07 | 2026-12-23 | 57,218 | Yes, but not the name |
| [bmad-loop](https://github.com/bmad-code-org/bmad-loop) | MIT text (GitHub could not classify it) | v0.13.2, 2026-10-10 | 2026-12-15 | 215 | Yes, but not the name |
| [Beads](https://github.com/gastownhall/beads) (moved from `steveyegge/beads`) | MIT | v1.4.2, 2026-12-21 | 2026-12-22 | 29,789 | Yes |
| [Backlog.md](https://github.com/MrLesk/Backlog.md) | MIT | v2.0.5, 2026-12-21 | 2026-12-22 | 7,849 | Yes |
| [Traycer](https://github.com/traycerai/traycer) | MIT | desktop v1.5.4, 2026-11-13 | 2026-12-23 | 1,917 | Yes |
| [Spec Kitty](https://github.com/open-kitty/spec-kitty) | MIT | v3.2.7, 2026-09-09 | 2026-12-23 | 1,795 | Yes |
| [OpenAI Symphony](https://github.com/openai/symphony) | Apache-2.0 | v0.0.3, 2026-09-15 | 2026-09-15 | 28,585 | Yes; labelled an engineering preview |
| [cc-sdd](https://github.com/gotalab/cc-sdd) | MIT | v3.1.0, 2026-09-23 | 2026-10-22 | 3,817 | Yes |
| [Vibe Kanban](https://github.com/BloopAI/vibe-kanban) | Apache-2.0 | v0.1.48, 2026-12-05 | 2026-12-05 | 29,076 | Yes, but its README says it is sunsetting |
| [Get Shit Done](https://github.com/gsd-build/get-shit-done) | MIT | v1.42.3, 2026-05-16 | 2026-05-31 | 64,013 | Repository archived |
| [Task Master](https://github.com/eyaltoledano/claude-task-master/blob/main/LICENSE) | MIT **with Commons Clause** | 0.43.1, 2026-03-31 | 2026-12-15 | 28,647 | **No: pattern reference only** |
| [spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp) | GPL-3.0 | none found | 2026-07-03 | 4,302 | **No: pattern reference only** |

**What each one does**

- **Spec Kit** [primary]: the flow is constitution, specify, plan, tasks, implement, converge. Users are told to run the skills "one at a time, reviewing each result before continuing". — [README](https://github.com/github/spec-kit)
  - Only the specification is strictly required before planning. `clarify` asks up to five questions, `analyze` is a read-only consistency check, and `converge` compares code with the artifacts and appends missing work as tasks. — [Command reference](https://github.github.io/spec-kit/reference/agentic-sdd.html)
  - A separate idea-assessment extension ends in `go`, `needs-clarification` or `kill`. It needs no source code. — [README](https://github.com/github/spec-kit)
- **Kiro (AWS, proprietary)** [primary]: every spec has `requirements.md` (or `bugfix.md`), `design.md` and `tasks.md`. Requirements-first and design-first variants exist. — [Kiro specs, updated 2026-12-15](https://kiro.dev/docs/specs/)
  - Quick Spec produces all three in one pass "without approval gates". The May 2026 release asked its scope, constraint and edge-case questions first. — [Specs docs](https://kiro.dev/docs/specs/), [IDE 0.12, 2026-05-06](https://kiro.dev/changelog/ide/0-12/)
  - Requirements analysis has a model translate requirements into logic several times. Disagreement between translations signals ambiguity. A solver then finds conflicts and gaps, which the user sees as two-option questions. — [Kiro engineering post, 2026-05-12](https://kiro.dev/blog/deep-spec-analysis/) [vendor]. The post gives no accuracy figures for Kiro's own system.
- **OpenSpec** [primary]: each change has a folder holding `proposal.md`, `specs/`, `design.md` and `tasks.md`. Completed changes are archived and merged into the living specs. It advertises "no rigid phase gates". "Stores" (beta) put planning in its own Git repository, shared across code repositories. — [README](https://github.com/Fission-AI/OpenSpec)
- **BMAD v7** [primary]: small changes go straight to build; larger work expands into specs, user experience, architecture and tickets. — [README](https://github.com/bmad-code-org/BMAD-METHOD)
  - The companion bmad-loop states "No LLM in the control loop": story selection, retry budgets, gates and completion checks are plain Python. Review uses a fresh session, optionally on another model. It is labelled early open beta. — [bmad-loop README](https://github.com/bmad-code-org/bmad-loop)
- **Backlog.md 2.0** [primary]: three human review points (spec, plan, code). It has a "Waiting for you" inbox for agent questions, a dependency Flow view, a Ready filter, answers that can be promoted to decision records, and a C4 map linked to tasks. Data is Markdown with YAML front matter in Git. — [README](https://github.com/MrLesk/Backlog.md)
- **Beads** [primary]: a dependency graph for agents. `bd ready` lists unblocked work and `--claim` takes a task atomically. IDs are hash-based so branches do not collide. — [README](https://github.com/gastownhall/beads)
- **Traycer** [excerpt]: now an MIT desktop workspace. Its Epic mode uses specs, tickets, stories and reviews, with skills for a brief, a technical plan and dependency-linked tickets. Sync is paid. — [Comparison page](https://traycer.ai/compare/traycer-vs-orca), [repository](https://github.com/traycerai/traycer). The mode and skill details came from a search excerpt of its documentation, whose modes page returned 404 when fetched directly.
- **Spec Kitty** [primary]: keeps specs, plans, work packages, review state and merge decisions in Git. Work packages move through planned, in progress, for review, approved and done, in isolated worktrees, with review, accept and merge gates. — [README](https://github.com/open-kitty/spec-kitty)
- **Tessl** [excerpt]: reported to have moved toward an agent-skills registry in January 2026, with spec-driven development surviving as one package. Sources conflict on the original framework's status. — [Registry package](https://tessl.io/registry/tessl-labs/spec-driven-development), [competitor review](https://codemyspec.com/blog/tessl-review)
- **Symphony** [primary]: reads issues from a tracker and dispatches by explicit rules: eligibility, free slots, then priority, age and identifier. This is a published example of scheduling without a model. — [SPEC.md section 8.2](https://github.com/openai/symphony/blob/main/SPEC.md)

**Commercial planning modes**

- **Cursor** [primary]: asks questions, researches the codebase, then writes an editable Markdown plan. The user clicks to build. In the terminal interface, "always approve" settings do not skip plan approval. Its documentation now redirects to a Grok Build domain. — [Plan mode](https://docs.grok.com/build/agents-window/agent/plan-mode)
- **Factory Missions** [vendor]: writes a validation contract of testable behaviours **before** defining features. Each feature claims the assertions it will satisfy, and fresh validators check each milestone without fixing anything. — [How Missions Work, 2026-04-10](https://factory.com/news/missions-architecture)
- **Devin** [primary, 2025 notes]: an ignored plan proceeds after 30 seconds, but yellow or red confidence forces a wait for approval. — [2025 release notes](https://docs.devin.ai/release-notes/2025). Current 2026 behaviour was not confirmed.
- **Linear**: people hold the assignee role and agents the delegate role. — [Linear engineering post](https://linear.app/now/our-approach-to-building-the-agent-interaction-sdk) [excerpt]. Delegated issues stay in the person's own list. — [Agents docs](https://linear.app/docs/agents-in-linear) [primary]
- **Jira**: agents can be assigned, mentioned or triggered by status. Built-in agents include a planner and a readiness checker. Atlassian marks the feature generally available on Jira Cloud. — [Atlassian post](https://community.atlassian.com/forums/discussion/3194583/introducing-agents-in-jira) [excerpt]

**Commercial warning**

- Vibe Kanban's company closed on 2026-04-10 because most users were free and it found no business model it liked. The post also says engineers now spend more time planning and reviewing. — [Shutdown post](https://www.vibekanban.com/blog/shutdown) [primary]

### Inferences
- The most reusable ideas are Spec Kit's `analyze` and `converge` split, OpenSpec's separation of living specs from change records, Backlog.md's question inbox, Factory's contract-before-features order, and Linear's human-owner rule.
- The 2026-11-06 survey found no open project combining an AI-drafted graph, human editing and a publish gate. Backlog.md 2.0, Traycer and Spec Kitty now come closer. Recheck that statement before repeating it.
- Two gates fit this product better than four. Kiro, OpenSpec and BMAD have all added or advertise lighter paths, which suggests per-document gates are too heavy for small work.
- A gate that expires into "proceed" is wrong here, because volunteers' machines carry out the plan.

### Gaps
- No tool was run, so workflow quality and enforcement are unverified.
- Current official Devin, Factory approval and Rovo Dev planning documentation was not found.

## What evidence shows that spec-first planning, decomposition and multi-model review help, and where do they fail?

### Takeaway
Evidence for specs is mostly self-reported, and the largest defect study found no benefit from linked issues and tickets while leaving spec tools untested. A second, different reviewer can find different errors, but model panels share mistakes, so agreement must never count as proof.

### Cited Findings

**Spec-first planning**

- The broadest practice study covers 21 practitioners, 266 repositories and a corpus of 470,795 spec files. It reports more reliable agent behaviour alongside higher planning and review cost. — [Spec-Driven Development as Prescribed and as Practiced, v5, 2026-11-16](https://arxiv.org/html/2608.25202) [primary]. The same paper reports:
  - Participants could not separate the benefit from improving models. One team said it "couldn't prove it improved the code".
  - One team measured two to three times the tokens and about twice the time compared with direct prompting. This is a single anecdote.
  - Most tool users read specs only partially or delegated the reading to other agents.
  - 77.6% of spec files contain implementation detail, although tool makers advise keeping it out.
  - 81.5% of spec files have a single recorded commit, and 98.3% of those with history have a single author.
  - Collaboration benefits came mainly where specs passed between developers and other roles, such as product owners.
- An ESEM 2026 study of 88,052 pull requests in 119 repositories supported none of five vendor-derived claims. Matched defect difference was -0.6 percentage points (p = 0.133), and spec quality predicted neither defects nor rework. — [ESEM 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.84) [abstract]
  - **Important limit:** the "specifications" were overwhelmingly links to issues and tickets. The author states that spec-tool adoption "remains untested".
- Repository context files such as AGENTS.md did not generally improve task success and raised inference cost by over 20% on average. — [Evaluating AGENTS.md, v3](https://arxiv.org/abs/2602.11988) [abstract]
- Specification format matters most for weaker models. Across 90 trials and six models, quality spread was 0.17 to 0.92 for the strongest models and 0.83 to 2.42 points for weaker ones. Typed contracts and OpenAPI recovered most of the gap. — [Architecture as Capability Equalizer](https://arxiv.org/abs/2608.21747) [abstract]

**Failure modes**

- **Overhead:** a hands-on review saw Kiro turn a small bug into 4 user stories and 16 acceptance criteria, and said "I'd rather review code than all these markdown files". — [Exploring Gen AI, 2025-10-15](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) [primary; tools tested September 2025]
- **Drift:** practitioners describe agents leaving the spec during implementation, and specs going stale afterwards. Checks can show disagreement but not which side is wrong. — [Practice study](https://arxiv.org/html/2608.25202) [primary]
- **Passing checks, unusable product:** after 47 completed issues in five days, one author's checks passed but the author could not sign in. — [Everything but the Software](https://arxiv.org/abs/2611.38898) [abstract; exploratory, single task]
- **Self-policed gates:** in nine features run by the study's own authors, executors mostly respected their declared files. The weak point was the orchestrator model judging its own checks: it recorded undeclared changes in 11 of 247 checks and stopped in only four. — [Gated Spec-Driven Workflow](https://arxiv.org/html/2611.05094v1) [primary]
- **Reviewers that never stop:** in the same study, 15 of 20 artifacts had a blocking finding at first review. Re-reviews after a report with no blocking finding used 49.8% of reviewer tokens in three projects, yet 6 of them still found blockers. — [same paper](https://arxiv.org/html/2611.05094v1) [primary]

**Multi-model and multi-agent review**

- In a controlled test with 150 planted errors, a different-model reviewer was not significantly better than a fresh session of the same model. The two found partly different errors (Jaccard overlap 41.2%). One of each matched 56.7% of errors, against 42.7% for two same-model reviews. Reviewer strength and model difference were not separated. — [When Does a Second Model Help?](https://arxiv.org/abs/2610.01471) [abstract]
- Pair order mattered on 116 programming tasks. Claude review raised Codex drafts from 71.6% to 89.7%, while Codex review lowered Claude drafts from 91.4% to 82.8%. — [Cross-Model LLM Code Review](https://arxiv.org/abs/2607.21656) [abstract; model-specific and will age]
- Nine judges from seven model families gave only about **two** independent votes' worth of information. The best single judge matched or beat the panel. — [Nine Judges, Two Effective Votes](https://arxiv.org/abs/2605.29800) [abstract; language-inference tasks]
- Panels of up to eight models reviewing research papers missed 33 to 47% of weaknesses raised by humans. Their scoring errors were two to four times as correlated as human reviewers', and discussion did not fix it. — [Second Opinions or Echoes?](https://arxiv.org/abs/2612.05742) [abstract]
- Closest to architecture: a study of 980 decision records in 109 repositories found strong accuracy for explicit decisions visible in code, and weaker results for implicit, deployment or organisational decisions. — [Detecting Architectural Decision Violations](https://arxiv.org/abs/2602.07609) [abstract]

### Inferences
- **Multi-model review is justified as a search for different problems, not as a vote.** Store each finding separately. Never show "3 of 3 models approve" as a confidence measure.
- The proposed minimum of two independent reviews is reasonable. Adding a third or fourth similar model is weakly supported; for high-risk designs, add a qualified human or a specialist brief instead.
- Provider diversity and contributor independence are different properties. Policy should record both and should not claim either proves independent judgement.
- Reviewers should submit before seeing one another's findings. The coordinator, not a model, must enforce gates and review limits.
- A short record with hard-to-misread fields should serve both owners and low-cost builder models better than long prose.

### Gaps
- No controlled study was found comparing the same agents with and without a full requirements-design-tasks workflow in production.
- No study was found that measures models finding flaws in a proposed architecture before code exists. This product would be extrapolating from code, papers and language tasks.
- No measured threshold for approval fatigue was found.

## What task granularity and contract work best for parallel agents, and how are file conflicts prevented?

### Takeaway
No source establishes an ideal task size. The best-supported approach is one independently verifiable outcome per task, with declared write scope and named interfaces, serial execution wherever scopes overlap, and tests on the combined result.

### Cited Findings

- Parallel subagents raised hidden-test pass rates by only about 1 to 5 percentage points, at up to 3.8 times the cost. Gains were larger on hard tasks. — [When Are Parallel Subagents Effective for Coding?](https://arxiv.org/abs/2611.33893) [abstract]
- Two cooperating agents averaged 30% lower success than having both tasks performed individually. Causes included poor messages and broken commitments. — [CooperBench](https://arxiv.org/abs/2601.13295) [abstract]
- Merge simulation on more than 107,000 agent pull requests found textual conflicts in 27.67%. — [AgenticFlict](https://arxiv.org/abs/2604.03551) [abstract]
- **Checking declared scope before writing works, at the cost of speed.** Pair success rose from 23.3% to 50.0% and integration success from 65.6% to 96.7%. However, 96.7% of executions were serialised. — [Claim Plane](https://arxiv.org/abs/2608.00947) [abstract; 30 pairs, three seeds]
  - Finer-grained dynamic admission did worse (22.2%), because 46 of 90 runs were blocked for undeclared scope. In 45 of those 46, the file had been declared but the region had not.
- **File separation does not prevent interface conflicts.** On constructed tasks, changes that passed alone failed together in 97% of runs. A message describing the completed concurrent change recovered 82%. Among 834 runs on real merged pull-request pairs, only one showed interference, so the constructed rate is not a real-world frequency. — [Passes Alone, Fails Together](https://arxiv.org/abs/2609.25396) [abstract]

**What tools do**

- Spec Kit's task format is `[ID] [P?] [Story] Description`, where `[P]` means different files and no dependencies. Exact file paths are required, and tasks are grouped by user story. — [Task template](https://github.com/github/spec-kit/blob/main/templates/tasks-template.md) [primary]
- Kiro groups tasks into dependency waves: waves run in order, tasks inside a wave run together. Its "up to 4x" speed claim is [vendor], and the release note does not mention file conflicts. — [Specs](https://kiro.dev/docs/specs/), [release note](https://kiro.dev/changelog/ide/0-12/)
- Backlog.md advises "one task = one context window = one PR". — [README](https://github.com/MrLesk/Backlog.md) [primary]
- Replit runs tasks in isolated copies, holds dependent tasks until prerequisites finish, and applies results after review. — [Task system](https://docs.replit.com/core-concepts/agent/task-system) [primary]
- In Factory's published example, 21 of 61 implementation features (34.4%) were fixes created after validation, and validation took 37.2% of 16.5 hours. — [How Missions Work](https://factory.com/news/missions-architecture) [vendor; one self-selected project]

### Inferences

**Recommended task contract.** Items marked * extend the existing planning contract.

| Field | Why |
| --- | --- |
| Stable ID, plan revision, architecture revision and digest | Prevents work against an outdated design |
| Outcome in one sentence, plus non-goals | Keeps the task coherent and readable |
| Requirement and acceptance-assertion IDs it satisfies* | Exposes requirements nobody is building |
| Dependencies **with a reason***: needs output, needs interface, shares files | Lets a person judge whether an edge is real |
| Repository, base commit, write paths, read-only context paths | Input to deterministic overlap checks |
| Interfaces produced and consumed, by version* | Covers the failure file ownership misses |
| Exact verification commands and required evidence | Completion never rests on a model's statement |
| Risk tier, model capability, review floor, limits | Existing policy requirements |
| Scope-amendment rule* | A needed extra file pauses for an amendment instead of failing or silently expanding |

**Conflict policy, in order:**

1. Split along component and interface boundaries, not by technical layer or token count.
2. Settle shared interfaces in an earlier task.
3. Reject or serialise overlapping write paths. Start at file or directory level; region-level claims are unproven.
4. Treat lockfiles, migrations, generated files and shared configuration as exclusive resources.
5. Revalidate each result against the current integration base, then test the combination.
6. When an interface changes, notify dependants with a structured change record.

- Show owners the critical path and the reason for serial work. Do not present maximum parallelism as the goal.
- Every milestone needs at least one end-to-end acceptance check, such as "a new user can sign in".

### Gaps
- No controlled comparison of file, directory and module ownership was found.
- No defensible number of lines, files or minutes per task was found. Measure it on real projects.

## How do tools serve nontechnical users, and how should architecture be represented?

### Takeaway
Ask a few consequential questions, show a preview, and let owners approve outcomes in plain language. Store architecture as schema-validated structured data, and generate diagrams, decision records and prose from it.

### Cited Findings

**Nontechnical users**

- Lovable asks about goals and constraints, then opens a structured plan with decisions, components, data models and optional diagrams. Users can highlight a section to revise only that part. Approved plans become dated files. The conversation may end without a plan if the change is not worthwhile. — [Plan mode](https://docs.lovable.dev/features/plan-mode) [primary]
- Replit gives each proposed task a plan that says what "done" looks like. Users review the work log, test results and a live preview before applying it. — [Task system](https://docs.replit.com/core-concepts/agent/task-system) [primary]
- **Model interviews are incomplete.** Across 101 website scenarios, seven models elicited less than half of users' implicit requirements. Useful questions often came late, and style needs were consistently missed. — [ReqElicitGym](https://arxiv.org/abs/2602.18306) [abstract; simulated users]
- **Rewriting helps people express needs.** 26 participants rated model revisions of their own requirements higher on intent, readability, reasoning and unambiguity. — [Stakeholder revisions study](https://arxiv.org/abs/2601.16699) [abstract; perceived quality]
- A survey of 162 users found broad awareness of risk, but the ability to evaluate and verify generated software remained dependent on experience. — [From Prompting to Verification](https://arxiv.org/abs/2605.24521) [abstract]
- Linking readable documentation to code and highlighting suspicious lines improved first-pass code correctness from 28.7-73.2% to 65.4-93.5%. — [Verifiable literate programming](https://arxiv.org/abs/2607.02333) [abstract]

**Architecture formats**

| Format | Licence and version (GitHub, 2026-12-23) | Good for | Limit here |
| --- | --- | --- | --- |
| [Structurizr](https://github.com/structurizr/structurizr) | Apache-2.0, v2026.10.26 | C4 reference implementation; many views from one model; [Markdown decision records](https://docs.structurizr.com/dsl/adrs) | Java tool; its language is a second syntax to teach |
| [LikeC4](https://github.com/likec4/likec4) | MIT, v1.62.0 | C4-inspired model with custom element types; TypeScript | Another language; less strict C4 |
| [FINOS CALM](https://github.com/finos/architecture-as-code) | Apache-2.0, CalmHub v0.12.0 | JSON architecture; [CLI validates against a schema and patterns, and compares versions](https://github.com/finos/architecture-as-code/blob/main/cli/README.md) | Enterprise vocabulary; fit untested |
| [Mermaid](https://github.com/mermaid-js/mermaid) | MIT, 13.0.0 | Readable diagrams in Markdown | A drawing format, not an authoritative model |
| [MADR](https://github.com/adr/madr) | MIT or CC0-1.0, 4.0.0 | Decision record template | Prose needs structured links |
| [arc42](https://github.com/arc42/arc42-template) | **CC BY-SA 4.0**, 2026.11.28 | Completeness checklist | **Outside the allowlist: pattern reference only** |
| [D2](https://github.com/d2lang/d2) | MPL-2.0, v0.12.0 | Diagram export | Unmodified use only |

- C4 generated from work items was stable for elements but less stable for **relationships**, with variation compounding across steps. Practitioners still found it useful. — [Architecture recovery case study](https://arxiv.org/abs/2608.28403) [abstract; two projects]
- An agent workflow for C4 generation used deterministic checks for structure, syntax and C4 rules, plus model scoring for meaning. — [C4 design automation](https://arxiv.org/abs/2510.22787) [abstract; five briefs]
- Giving a model the three to five most recent decision records was the best balance for drafting the next one. — [Context strategies for ADR generation](https://arxiv.org/abs/2604.03826) [abstract]
- Open models could suggest unstated premises behind decisions with precision of 0.68 to 0.78, which could support change-impact suggestions. — [Premise Recovery in Software Design](https://arxiv.org/abs/2611.21367) [abstract]

**Interface building blocks (root licences checked; dependencies not audited)**

- Allowed: [React Flow/xyflow](https://github.com/xyflow/xyflow) (MIT), [dagre](https://github.com/dagrejs/dagre) (MIT, v2.0.0), [Ajv](https://github.com/ajv-validator/ajv) (MIT, v8.20.0), [Tiptap](https://github.com/ueberdosis/tiptap) (MIT, v3.35.3), [Milkdown](https://github.com/Milkdown/milkdown) (MIT, v7.26.1), [Yjs](https://github.com/yjs/yjs) (MIT text, v13.6.33), [Excalidraw](https://github.com/excalidraw/excalidraw) (MIT, v0.18.1).
- Not allowed: [elkjs](https://github.com/kieler/elkjs/blob/master/LICENSE.md) (EPL-2.0), [tldraw](https://github.com/tldraw/tldraw/blob/main/LICENSE.md) (proprietary terms), [PlantUML](https://github.com/plantuml/plantuml) (GitHub reports LGPL-3.0).

### Inferences
- **The structured model should be the source of truth.** A small project-owned JSON Schema should cover components, responsibilities, relationships, interfaces, data classes, trust boundaries, quality requirements, decisions, risks and assumptions, each with a stable ID.
- Offer three editing surfaces over the same record: forms and tables, a diagram with a synchronised accessible list, and raw JSON for experts. Generate Mermaid and MADR-style Markdown. Test exports to Structurizr or CALM later.
- Do not make freehand canvas shapes authoritative. A line on a drawing does not say what crosses it.
- Relationships deserve explicit confirmation, because they were the unstable part of generated C4.
- The interview should separate **facts stated by the owner**, **assumptions proposed by AI** and **open questions**. An unanswered question must remain visible, never silently become a requirement.
- Ask about look and feel through visual examples or a disposable prototype, since interviews missed style needs. Label the prototype as not the architecture.
- Owners should approve purpose, scope, visible behaviour, data use, cost and accepted risks. Technical approval belongs to the project's architects. One "approve" button for both would record consent the owner cannot meaningfully give.

### Gaps
- No study was found testing whether nontechnical owners understand C4 diagrams or make better approval decisions with them.
- No controlled study of clarification interviews in a commercial app builder was found.
- CALM and Structurizr schemas were not tested against this project's needs.

## Should plans live in Git, in a database, or both?

### Takeaway
Use both, with one authority for each kind of data: the database for drafts, reviews, approvals and live task state; Git for immutable exports of approved revisions. Avoid two-way synchronisation of the same mutable record.

### Cited Findings

- **Git files:** Spec Kit, Kiro, OpenSpec and Backlog.md keep planning artifacts as files. Backlog.md cites readable history and no lock-in. — [Backlog.md](https://github.com/MrLesk/Backlog.md), [OpenSpec](https://github.com/Fission-AI/OpenSpec) [primary]
- **Planning apart from code:** OpenSpec Stores (beta) address features that span repositories and planning that starts before code exists. — [README](https://github.com/Fission-AI/OpenSpec) [primary]
- **Beads moved its authority into a database.** Its docs say plain SQLite suffers binary merge conflicts and JSONL has slow queries. It now uses Dolt, a versioned SQL database, and `issues.jsonl` is only a passive export. — [Architecture](https://beads.gascity.com/architecture/index) [primary]
- **The move was painful.** Users reported lock problems, conflicting servers, lost data and 51 issues silently missing from listings. Version 1.0 (2026-04-03) made an embedded database the default. — [Issue 2573](https://github.com/gastownhall/beads/issues/2573) [user reports]
- **An export left under version control still caused conflicts.** One team reported conflicts in half of the pull requests that touched it, and stopped tracking it. — [Pull request 760](https://github.com/salish-sea/salishsea-io/pull/760) [excerpt]
- Beads' own docs say it is a poor fit for non-developers, real-time collaboration and teams of 10 or more. — [Architecture](https://beads.gascity.com/architecture/index) [primary]
- Cursor saves plans outside the repository by default, with an explicit "Save to workspace". — [Plan mode](https://docs.grok.com/build/agents-window/agent/plan-mode) [primary]

### Inferences

| Data | Authority | Other copy |
| --- | --- | --- |
| Drafts, comments, interview answers | Database | Optional download |
| Approved requirements, architecture and plan revisions | Immutable database row with digest | Generated JSON and Markdown in Git, carrying the same digest |
| Review receipts, findings, approvals | Append-only database records | Summary in the Git export |
| Task readiness, leases, attempts | Database only | None: live state in Git creates noise and races |
| Source code and code-level decisions | Git | Linked by commit |

- Edits made to the exported files should return as a **new draft proposal**, never as a change to an approved revision.
- Publish the export to a planning repository or by pull request. Do not require write access to a project's main branch.
- Self-hosters should be able to rebuild approved plans from the export. Test that restore path.
- PostgreSQL remains a proposal in the existing architecture notes. Nothing here needs a specialised versioned database.

### Gaps
- No comparative measurement of Git-based and database-based planning was found. This rests on tool experience.

## What should the product be, and what is the smallest useful first version?

### Takeaway
Build a web-based decision workspace that turns an owner's answers into a small structured design, collects independent challenges, and publishes a validated task graph. The first version should prove one complete path for one repository before any autonomous dispatch.

### Cited Findings
This section is a recommendation drawn from the sources above. The main supports are:

- Selective, size-based use of specs and partial reading of long ones — [practice study](https://arxiv.org/html/2608.25202)
- Contract before features — [Factory](https://factory.com/news/missions-architecture) [vendor]
- Correlated reviewer errors — [Nine Judges](https://arxiv.org/abs/2605.29800)
- Declared scope checked before writing — [Claim Plane](https://arxiv.org/abs/2608.00947)
- Scheduling by explicit rules — [Symphony](https://github.com/openai/symphony/blob/main/SPEC.md)

### Inferences

**Product principles**

1. The product is a sequence of decisions, not a set of documents.
2. AI output is always a proposal, shown with its source and its assumptions.
3. Every requirement has a check, and every task traces to a requirement.
4. Rigor scales with risk, but project eligibility and safety floors never disappear.
5. Everything works manually. With no model connected, a person can still write, validate, review, approve and publish.

**Workflow**

~~~mermaid
flowchart LR
  I["Idea and guided questions"] --> B["Brief: goals, limits, checks"]
  B --> D["Architecture draft"]
  D --> V1["Automatic checks"]
  V1 --> F["Frozen revision"]
  F --> R["Independent reviews, hidden from each other"]
  R --> O{"Blocking findings?"}
  O -->|"Yes"| D
  O -->|"No"| G1["Gate 1: project approves architecture"]
  G1 --> P["Task graph draft"]
  P --> V2["Automatic checks and plan review"]
  V2 --> G2["Gate 2: project publishes plan"]
  G2 --> C["Coordinator selects ready tasks by rule"]
~~~

**Core screens**

| Screen | Main job | Key design choice |
| --- | --- | --- |
| 1. Project home | Show the current stage, blockers and the next decision | One "Waiting for you" inbox |
| 2. Guided brief | Capture goals, users, limits, data and success checks | A few questions at a time; "I don't know" is valid; facts and assumptions look different |
| 3. Architecture workspace | Edit components, relationships and decisions | Diagram, list and structured data share one record; the owner sees a plain-language view |
| 4. Review room | Compare independent findings | Grouped by affected component; disagreement preserved; no vote score |
| 5. Decision and approval | Record who approved what and why | Shows changes since the last approval, unresolved risks and the exact revision |
| 6. Plan graph | Edit tasks, dependencies and scope | Graph and table views; explains why each task is blocked or serial |
| 7. Revision history | Compare versions and see change impact | Marks affected tasks; unaffected work continues |

**What ordinary code checks**

- Schema validity, unique IDs, valid references and no dependency cycles.
- Every requirement has an acceptance check and is covered by a task or explicitly deferred.
- Every task has an outcome, write scope, verification command and architecture reference.
- Overlapping write scopes are ordered, and consumed interfaces have a producer.
- Reviews match the exact revision, meet the count and independence policy, and have no unresolved blocker.
- Any edit after approval creates a new revision.

Models may suggest missing requirements, vague wording, risks and dependencies. Those suggestions never change a gate directly.

**Smallest useful first version**

*Include:*

- One project, one repository, and two roles (owner and architect), which one person may hold where policy allows.
- The guided brief, one container-level architecture view, structured decisions, and import of an existing Markdown plan as a draft.
- Freeze, digest, compare and export to JSON and Markdown with Mermaid.
- Two independent review submissions against a frozen revision, entered manually or from a structured file. This proves the process before provider integration.
- Finding resolution, both approval gates, the task graph editor and all deterministic checks above.
- A read-only "ready tasks" output that a person or a later coordinator can use.
- One optional model connection for drafting. The manual path stays complete.

*Leave for later, as a proposed sequence:*

- Automatic dispatch, reviewer marketplace and paid review.
- Multiple repositories, real-time co-editing and automatic code-to-architecture sync.
- Formal logic analysis, region-level file claims and prototype generation.

**Order of construction**

1. Schemas and the validator, with deliberately broken examples.
2. Revision, review and approval records.
3. The editing screens and the Git export.
4. The model-assisted interview and drafting.
5. A pilot connecting ready tasks to one builder.

**How to tell whether it works**

Compare it on a small set of real projects with direct prompting and with an existing light tool such as OpenSpec. Measure:

- accepted end-to-end outcomes, rework and defects found after approval;
- human minutes and model cost per accepted outcome;
- unique valid findings per extra reviewer, and the false-positive rate;
- scope amendments, merge failures and combined-test failures;
- whether owners can correctly explain what they approved.

Simplify the workflow if it adds time without improving outcomes. Drop an extra reviewer that adds few unique valid findings, unless policy requires it.

**Points where the evidence challenges the current proposals**

- "Diversify provider" should not be described as producing independent judgement. It produces partly different findings.
- Path-overlap checks are necessary but not sufficient. Add interface dependencies and combined testing.
- The current task contract has no explicit scope-amendment path. Without one, strict enforcement is likely to block legitimate work.
- Architecture review by models is promising but unmeasured at this stage of design. Publish the platform's own results before making claims for it.

### Gaps
- The recommended screens and two-gate flow have not been tested with users.
- Interview length, reviewer count above two, and task size limits need measurement.
- Authentication, tenancy and hosting were outside this research scope.
- Root licences were checked for the listed tools. A full dependency and security review is still required before adoption.
