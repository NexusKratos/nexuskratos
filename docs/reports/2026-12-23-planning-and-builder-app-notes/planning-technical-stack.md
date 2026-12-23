# Technical architecture and stack for the planning application and control service

Research notes, not an approved decision. All sources accessed 2026-12-23. Nothing was installed, run or benchmarked. Versions come from the npm and crates.io registries or GitHub releases. Where this file says a license was checked, the repository's root license file was opened; transitive dependencies were not audited.

**Reading guide.** "Cited Findings" are sourced. "Inferences" are this researcher's judgment or arithmetic. "Vendor" marks a figure published by the party selling or maintaining the product.

## 1. Recommended stack, runner-up, and what would change the choice

### Takeaway
Keep the proposed Rust, PostgreSQL and TypeScript shape, but for a narrower reason than speed: the contributor daemon is already planned in Rust, so a Rust control service keeps the project at two languages and lets both sides share the lease and revision code. The runner-up is a TypeScript control service on Node.js with the Rust daemon unchanged. It is the better choice if product iteration on the planning screens, not coordination correctness, proves to be the bottleneck.

### Cited Findings

**Recommended stack**

| Layer | Choice | Version seen | License |
| --- | --- | --- | --- |
| Control service | One modular Rust service: axum, sqlx | [axum 0.8.9](https://crates.io/crates/axum), [sqlx 0.9.1](https://crates.io/crates/sqlx) | MIT; MIT OR Apache-2.0 |
| Database | PostgreSQL only | [18.7 and 19.0 are the current minors](https://www.postgresql.org/support/versioning/) | PostgreSQL |
| Web interface | React single-page app built with Vite, served by the Rust service | [React 19.3.1](https://www.npmjs.com/package/react), [Vite 8.4.5](https://www.npmjs.com/package/vite) | MIT |
| Static file embedding | rust-embed | [8.14.0](https://crates.io/crates/rust-embed) | MIT |
| Graph editor | React Flow, dagre for layout | [@xyflow/react 13.1.0](https://www.npmjs.com/package/@xyflow/react), [@dagrejs/dagre 3.1.5](https://www.npmjs.com/package/@dagrejs/dagre) | MIT |
| Text editor | CodeMirror 6 on Markdown source, with preview | [@codemirror/view 6.44.4](https://www.npmjs.com/package/@codemirror/view) | MIT |
| Collaboration | Section-level drafts with version checks; no CRDT | not applicable | not applicable |
| Revision digest | RFC 8785 canonical JSON, SHA-256 | [serde_json_canonicalizer 0.4.1](https://crates.io/crates/serde_json_canonicalizer) | MIT |
| Jobs and leases | Project-owned PostgreSQL tables with lease epochs | not applicable | not applicable |
| HTTP contract | OpenAPI 3.1 generated from Rust, TypeScript client from Orval | [utoipa 6.0.0](https://crates.io/crates/utoipa), [Orval 8.55.0](https://www.npmjs.com/package/orval) | MIT OR Apache-2.0; MIT |
| Stored document contract | JSON Schema generated from Rust types, plus test fixtures | [schemars 1.2.3](https://crates.io/crates/schemars) | MIT |
| Worker transport | HTTPS long-poll and plain POST | not applicable | not applicable |
| Browser updates | Server-Sent Events | not applicable | not applicable |
| Sign-in | Local passkeys plus optional OpenID Connect | [webauthn-rs 0.6.3](https://crates.io/crates/webauthn-rs), [openidconnect 4.1.0](https://crates.io/crates/openidconnect) | MPL-2.0 (unmodified only); MIT |

**Precedents for the overall shape**
- Windmill describes its backend as Rust, with stateless API servers and workers pulling jobs from a PostgreSQL queue, and a Svelte 5 frontend. Its remote agent workers go through the API servers rather than the database — [Windmill README](https://github.com/windmill-labs/windmill). Windmill is AGPL, so it is a design precedent only.
- Hatchet, a Go engine on PostgreSQL, is MIT — [Hatchet license](https://github.com/hatchet-dev/hatchet/blob/main/LICENSE). Woodpecker CI, mainly Go with a Vue frontend, is Apache-2.0 — [Woodpecker repository](https://github.com/woodpecker-ci/woodpecker).

### Inferences

**Where the existing proposal holds up**
- One modular service on PostgreSQL is well supported by the load arithmetic in section 5.
- Rust is justified by the shared daemon code and by one binary that serves both the API and the web files. It is not justified by throughput, because PostgreSQL is the limit long before the service language is.

**Where the existing proposal should change**
1. **Drop Redis Streams from the candidate list.** The 2026-12-16 architecture note proposes it. The load does not need it, and Redis 8 is offered only under RSALv2, SSPLv1 or AGPLv3, all outside project policy. If a stream is ever needed, use NATS or Valkey.
2. **Treat AI drafting and review as leased tasks, not a separate workflow system.** The design already has volunteers' daemons running Architect, Planner and Reviewer roles with provider secrets kept local. The lease protocol therefore has to carry these jobs anyway. A second durable engine in the control service would duplicate it.
3. **Define two contracts, not one "protocol package".** The HTTP interface may evolve. The stored revision format must stay readable and re-hashable for years.
4. **Avoid elkjs.** It is the common upgrade from dagre, but it is licensed EPL-2.0 OR GPL-3.0-or-later, neither of which is allowed.

**Runner-up: TypeScript control service**
- Node.js, [Fastify 5.12.10](https://www.npmjs.com/package/fastify) (MIT), PostgreSQL, the same React app, and either project-owned lease tables or [pg-boss 12.43.0](https://www.npmjs.com/package/pg-boss) (MIT) for peripheral jobs. The Rust daemon stays.
- It also totals two languages. It gives faster interface-to-server iteration, shared types with the browser, and the widest set of AI libraries.
- It loses shared lease, digest and validation code with the daemon, so conformance fixtures become essential. It ships as a container, not one small binary.

**Third: Go.** It has the strongest direct precedents, but adds a third language beside Rust and TypeScript. It would lead only if the daemon were also written in Go.

**Evidence that would change the choice**

| Evidence | New choice |
| --- | --- |
| A two-week vertical slice (draft, freeze, review, publish, claim, expire) built in both Rust and TypeScript shows Rust needing materially more agent cost, review time or defect repair | TypeScript control service |
| The daemon is not written in Rust | TypeScript or Go, matching the daemon |
| Usability tests show target users cannot work with Markdown source plus preview | Milkdown or Tiptap, with round-trip tests |
| Users regularly edit the same paragraph at once, or conflict prompts are frequent | Yjs on that field only |
| Workflows grow long multi-step branches, timers and child jobs, and DBOS for Rust reaches 1.0 | DBOS inside the Rust service |
| A soak test on operator-class hardware misses its claim-latency target because of PostgreSQL | NATS for wake-ups and telemetry; PostgreSQL stays the source of truth |

### Gaps
- No side-by-side build of this product in the candidate languages exists. The recommendation rests on reasoning, not measurement.
- PostgreSQL 19 was first released on 2026-11-19, about a month before this research. Starting on 18 and testing 19 in continuous integration is the cautious path.

## 2. Control service: Rust, TypeScript or Go

### Takeaway
Current evidence does not show that AI agents build better software in any one of these three languages. Choose on shared code, failure safety and packaging instead.

### Cited Findings

**AI agent results by language**
- Evil Martians analyzed SWE-bench Multilingual (300 issues, 41 repositories, nine languages, 13 models, February 2026) and found Rust issues solved at 72% and Go at 53%. At matched difficulty, typed and dynamic languages both landed at about 65% — [Evil Martians](https://evilmartians.com/chronicles/type-errors-cost-our-coding-agents-under-one-percent-of-their-time). The Rust and Go figures are raw, not difficulty-adjusted.
- The same analysis found TypeScript did not beat plain JavaScript in any of three public benchmarks — [Evil Martians](https://evilmartians.com/chronicles/type-errors-cost-our-coding-agents-under-one-percent-of-their-time).
- A small greenfield test with Claude Code (Opus 4.6), 20 trials per language over two phases, gave: Go 40/40 passed at $0.50 average; Rust 38/40 at $0.54; TypeScript 40/40 at $0.62 — [ai-coding-lang-bench](https://github.com/mame/ai-coding-lang-bench). The author limits the conclusion to prototype-scale tasks.
- Kogen Bench, using GPT-6 Luna and hidden tests, reports Rust 15/18, TypeScript 15/18, Go 12/18. It warns of small samples and one model, and a later comparison favored Go — [Kogen Bench](https://bench.kogen.dev/languages/).

**Ecosystem state**
- axum 0.8.9 dates from 2026-04-14, sqlx 0.9.1 from 2026-11-18 — [axum](https://crates.io/crates/axum), [sqlx](https://crates.io/crates/sqlx). Both remain below 1.0.
- River, a Go and PostgreSQL job queue, is MPL-2.0, so usable only unmodified — [River license](https://github.com/riverqueue/river/blob/master/LICENSE).
- Bun is MIT itself but statically links JavaScriptCore, which is LGPL-2 — [Bun license](https://github.com/oven-sh/bun/blob/main/LICENSE.md). Bun 1.5 was published on [2026-12-18](https://www.npmjs.com/package/bun).

### Inferences

| Criterion | Rust | TypeScript on Node | Go |
| --- | --- | --- | --- |
| Shares code with a Rust daemon | Yes | No, schemas only | No, schemas only |
| Languages in the project | 2 | 2 | 3 |
| Compile-time help with states and missing cases | Strongest | Good, but erased at run time | Moderate |
| Speed of product change | Slowest compile loop | Fastest | Fast |
| Packaging | One binary | Container is the natural form | One binary |
| Contributor pool for web features | Smallest | Largest | Middle |
| AI library breadth | Thin | Widest | Middle |

- **The lease rules live in SQL, not in the language.** Fencing depends on checking the epoch in the same transaction as each write. Rust does not prevent a wrong query, so concurrency tests against real PostgreSQL are required in any language.
- **Bun is a poor fit for a shipped binary under current policy.** ADR 0004 disallows linked LGPL code. Use Node.js if TypeScript is chosen.
- To limit Rust's cost, keep the service a plain modular monolith: ordinary SQL, few generics, no custom macros and no internal framework.

### Gaps
- No reliable 2026 hiring data for a small open-source team was found. The contributor-pool row is judgment.
- No benchmark covers long-lived maintenance of a mid-sized service by agents.
- Rust compile times for a service of this size were not measured.

## 3. Web interface, graph editor and text editor

### Takeaway
Use a static React and Vite app. React Flow covers the dependency graph. CodeMirror 6 on Markdown source is the safest default because the reviewed and hashed text is exactly what the user typed.

### Cited Findings

**Framework**
- Next.js static export does not support features that need a Node.js server, including Server Actions, Proxy, cookies, rewrites and incremental static regeneration — [Next.js static exports](https://nextjs.org/docs/app/guides/static-exports).
- Self-hosted Next.js keeps its server cache on the local filesystem by default. Multiple instances or ephemeral storage need extra cache configuration — [Next.js self-hosting](https://nextjs.org/docs/app/guides/self-hosting).
- React Server Components had an unauthenticated remote code execution flaw, CVE-2025-55182, rated CVSS 10.0. Apps whose React code does not use a server were not affected — [React security notice](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components).
- Alternatives are active and MIT: [SvelteKit 3.7.0](https://www.npmjs.com/package/@sveltejs/kit) (2026-12-22), [Solid 2.0.6](https://www.npmjs.com/package/solid-js) (2026-12-20). [Next.js 16.5.3](https://www.npmjs.com/package/next) is also MIT.

**Graph editor**
- React Flow is MIT — [xyflow license](https://github.com/xyflow/xyflow/blob/main/LICENSE). Its documentation includes an example that rejects connections that would create a cycle — [prevent cycles](https://reactflow.dev/examples/interaction/prevent-cycles).
- The xyflow project also provides Svelte Flow and Vue Flow — [xyflow repository](https://github.com/xyflow/xyflow). A graph editor alone does not force React.
- React Flow's layout guide says dagre does not route edges, and has an open issue laying out sub-flows whose nodes connect outside the sub-flow. ELK supports both — [React Flow layouting](https://reactflow.dev/learn/layouting/layouting).
- elkjs 0.12.2 is licensed EPL-2.0 OR GPL-3.0-or-later — [elkjs on npm](https://www.npmjs.com/package/elkjs), [license file](https://github.com/kieler/elkjs/blob/master/LICENSE.md).
- [d3-dag 2.0.0](https://www.npmjs.com/package/d3-dag) (2026-11-23) is an MIT layout alternative.

**Text editors**

| Editor | Version | License | Fit |
| --- | --- | --- | --- |
| [CodeMirror 6](https://www.npmjs.com/package/@codemirror/view) | 6.44.4, 2026-12-22 | MIT | Edits Markdown source directly |
| [Milkdown](https://github.com/Milkdown/milkdown/blob/main/LICENSE) | 7.26.1, 2026-12-20 | MIT | Visual editor built around Markdown |
| [MDXEditor](https://github.com/mdx-editor/editor/blob/main/LICENSE) | 4.6.5, 2026-12-19 | MIT | Ready-made React component |
| [Tiptap core](https://github.com/ueberdosis/tiptap/blob/main/LICENSE.md) | 3.35.3, 2026-12-18 | MIT | Polished rich text, own document model |
| [Lexical](https://github.com/facebook/lexical/blob/main/LICENSE) | 0.54.0, 2026-12-02 | MIT | Framework to build an editor |

- Tiptap calls its Markdown extension an early release. Comments are not supported in Markdown, and table cells may hold only one child node — [Tiptap Markdown docs](https://github.com/ueberdosis/tiptap-docs/blob/main/content/docs/editor/markdown/index.mdx). Content not handled by a registered extension may be lost — Tiptap "basic usage" page, read through the Context7 documentation tool for [tiptap-docs](https://github.com/ueberdosis/tiptap-docs); the direct file link did not resolve.
- The old CodeMirror development repository on GitHub is [archived](https://github.com/codemirror/dev). Published packages now point to [the maintainer's own code host](https://code.haverbeke.berlin/codemirror/view) and were still being released on 2026-12-22.

### Inferences
- The app sits behind sign-in and gains little from server rendering. A static build removes a Node.js server process and one class of server-side risk.
- React is preferred over Svelte or Solid for its larger component ecosystem and training data, not for any proven quality advantage. SvelteKit in static mode would also work.
- Give the graph a full table and form alternative. It makes dependencies editable by keyboard and screen reader, and it scales better than a canvas for hundreds of tasks.
- Browser cycle checks are only for convenience. The server must validate the graph again before freezing.
- Requirements should be structured records (identifier, statement, rationale, acceptance criteria) with Markdown only inside text fields. A single large document would make reviews and change impact harder to bind.
- Treat rendered Markdown as untrusted: disable raw HTML and apply a strict content security policy, because AI output and other users' text both reach the page.

### Gaps
- React Flow's behavior with this product's node design at 500 or more nodes was not measured.
- Milkdown and MDXEditor round-trip fidelity was not verified in documentation or by test.
- [Svelte Flow 2.1.0](https://www.npmjs.com/package/@xyflow/svelte) is MIT, but its feature parity with React Flow was not checked.

## 4. Collaboration, immutable revisions and digests

### Takeaway
Real-time co-editing is not needed at launch. Use section-level drafts with version checks, then freeze an exact canonical byte sequence and hash it once on the server.

### Cited Findings

**Co-editing libraries, if needed later**
- All three main options are MIT: [Yjs 13.6.33](https://github.com/yjs/yjs/blob/main/LICENSE), [Automerge 3.6.0](https://github.com/automerge/automerge/blob/main/LICENSE), [Loro 1.21.2](https://github.com/loro-dev/loro/blob/main/LICENSE). Rust implementations exist, including [yrs 0.28.2](https://crates.io/crates/yrs) (MIT) and [loro 1.21.2](https://crates.io/crates/loro) (MIT).
- [Hocuspocus 4.11.0](https://github.com/ueberdosis/hocuspocus/blob/main/LICENSE.md), a Yjs server, is MIT.
- One comparison of contention strategies places discrete records such as settings with optimistic concurrency, and rates it low in complexity but without offline support — [Tyler Crosse](https://www.tylercrosse.com/ideas/2026/real-time-collaboration-contention/). Read from a search extract.
- Moment's engineers argue against Yjs for their product, citing performance, permissions and debugging. Commenters dispute some of the claims — [discussion](https://news.ycombinator.com/item?id=47359712). Contested, and read from search extracts.

**Canonical JSON (RFC 8785)**
- RFC 8785 is an Informational, Independent Submission document, not an Internet Standard — [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785.txt).
- It forbids duplicate property names. Numbers must fit IEEE 754 double precision, and it recommends strings for longer integers or higher precision — [RFC 8785, section 3.1](https://www.rfc-editor.org/rfc/rfc8785.txt).
- It performs no Unicode normalization, and sorts property names by UTF-16 code units — [RFC 8785, sections 3.1 and 3.2.3](https://www.rfc-editor.org/rfc/rfc8785.txt).
- serde_json_canonicalizer aims for full RFC compatibility and warns about arbitrary-precision numbers. Its documentation calls serde_jcs apparently abandoned — [crate docs](https://docs.rs/serde_json_canonicalizer/latest/serde_json_canonicalizer/). That claim is out of date: [serde_jcs 1.0.0](https://crates.io/crates/serde_jcs) was published on 2026-12-17.
- For JavaScript, [canonicalize 5.1.0](https://www.npmjs.com/package/canonicalize) is Apache-2.0.

### Inferences

**Draft editing**
- Store each requirement, decision and task as a row with a version number. A save must state the version it was based on. A mismatch shows both texts and never overwrites silently.
- Add "who is viewing this" indicators, comments and suggested changes before considering co-editing. AI edits should arrive as suggestions against a named version.
- Co-editing would also complicate approval, since a merged state is one that no single person wrote or reviewed.

**Freezing a revision**
1. Lock the draft row and check its version, schema, graph and permissions in one transaction.
2. Build a complete snapshot, including the schema version, project, parent revision digest and digests of attached files.
3. Exclude presentation data such as node positions. Store it separately, so moving a box does not invalidate approvals.
4. Produce RFC 8785 bytes, compute SHA-256, and store **both the exact bytes and the digest**. Never recompute from database JSON columns.
5. Write `sha256:<hex>` along with the canonicalization name and version. Prefix the hashed input with a document-type label so one document type cannot pass as another.
6. Block updates and deletes on revision rows through database permissions and a trigger.

- Allow only integers in the safe range, or strings, in hashed documents. Avoid floating-point fields entirely. Sort set-like arrays by identifier before hashing.
- Reviews and approvals must reference the digest, not a revision number alone. A changed draft makes a new revision, and old approvals never carry over automatically.
- A digest proves the content is unchanged, not who approved it. Signatures are a separate decision.
- Require identical digests from the Rust and JavaScript implementations on a shared fixture set, including non-ASCII keys and edge-case numbers.

### Gaps
- No usage data shows how often this product's users would edit the same section at once. Conflict rate should be measured from the first release.
- Neither Rust crate was tested against the RFC's test vectors here.

## 5. PostgreSQL capacity for about 10,000 workers

### Takeaway
On published figures and simple arithmetic, PostgreSQL alone should handle leases, heartbeats, outbox and events for 10,000 workers with a wide margin. No published test was found for exactly that workload, so it must be proven with a soak test.

### Cited Findings

| Test | Result | Setup | Source |
| --- | --- | --- | --- |
| Raw single-row inserts | 144,000 writes/s | 96 vCPU, 384 GB, 120K IOPS | [DBOS, vendor](https://www.dbos.dev/blog/benchmarking-workflow-execution-scalability-on-postgres) |
| Queued workflows, one server | 12,100/s, rising to 30,600/s when partitioned | Same server class | [DBOS, vendor](https://www.dbos.dev/blog/benchmarking-workflow-execution-scalability-on-postgres) |
| Hatchet runs | 2,000/s at 83% database CPU | 8 CPU database, engine v0.55.26 | [Hatchet, vendor](https://docs.hatchet.run/self-hosting/benchmarking) |
| River no-op jobs | About 46,000/s | 8-core laptop, 2,000 goroutines | [River, vendor](https://riverqueue.com/docs/benchmarks) |
| Hand-written `SKIP LOCKED`, one job per fetch | 12,588/s | 8 vCPU VM, PostgreSQL 18.6, 10 workers, loopback | [Independent blog](https://fabwaseem.com/blog/postgres-job-queue-pg-boss-vs-bullmq) |
| Hand-written `SKIP LOCKED`, pooled | About 650 jobs/s | **1 CPU, 1 GB**, 128 workers, 20 pooled connections | [Independent blog](https://garbagecollected.io/posts/postgres-task-queue-where-it-breaks/) |

- **Conflicting figure:** Cockroach Labs measured about 117 DBOS workflows/s on a 96 vCPU PostgreSQL server. It attributes this to sequential step commits — [Cockroach Labs](https://www.cockroachlabs.com/blog/embedded-durable-execution-dbos-cockroachdb/). It sells a competing database. The result is several hundred times below DBOS's, and the difference is unexplained.
- In the 1 CPU test, throughput without a pool peaked near 375 jobs/s at 64 workers, then fell to about 200 at 128. The author calls it a single, indicative run — [garbagecollected.io](https://garbagecollected.io/posts/postgres-task-queue-where-it-breaks/).
- DBOS reported heavy contention when dequeuing beyond about 1,000 workflows/s, before optimizing — [DBOS queues, vendor](https://www.dbos.dev/blog/making-postgres-queues-scale).
- Recall.ai had three outages in March 2025 because `NOTIFY` takes a database-wide lock at commit, under tens of thousands of simultaneous writers — [Recall.ai](https://www.recall.ai/blog/postgres-listen-notify-does-not-scale). Its later update says a core commit removed the bottleneck.
- The PostgreSQL 19 notes describe that work more narrowly: `NOTIFY` now wakes only the backends listening to that notification — [PostgreSQL 19 release notes](https://www.postgresql.org/docs/19/release-19.html). The [commit message](https://github.com/postgres/postgres/commit/282b1cde9dedf456ecf02eb27caf086023a7bb71) also describes fewer wake-ups and does not say the commit lock is gone. Treat full removal of the bottleneck as unverified.
- Buildkite reports hundreds of thousands of connected agents, and warns that synchronized loops after an outage create load spikes. It adds jitter — [Buildkite engineering](https://buildkite.engineering/sleeping-at-scale/).

**Alternatives and licenses**
- Redis 8 and later: RSALv2, SSPLv1 or AGPLv3 — [Redis license](https://github.com/redis/redis/blob/unstable/LICENSE.txt). Not allowed.
- [Valkey 9.2.2](https://github.com/valkey-io/valkey/blob/unstable/COPYING): BSD-3-Clause. [NATS server 2.15.4](https://github.com/nats-io/nats-server/blob/main/LICENSE): Apache-2.0.
- A 2025 proposal to relicense future NATS versions ended with the project staying in the CNCF under Apache-2.0 — [The New Stack](https://thenewstack.io/cncf-and-synadia-reach-an-agreement-on-nats/). Read from a search extract; the current license file above was checked directly.

### Inferences

**Load estimate for 10,000 busy workers** (assumptions, not measurements)

| Activity | Assumption | Rate |
| --- | --- | --- |
| Heartbeats | Every 30 s | 333 writes/s |
| Long-poll renewals | All idle, 50 s hold | 200 requests/s |
| Task completions | 10 minutes per task | 17/s |
| Lease, result, outbox and audit transactions | About 6 per task | 100/s |

- Busy workers total roughly 430 write transactions/s. Heartbeats every 10 s would raise that to about 1,100. Workers are either idle or busy, so the rows do not all peak together.
- The small 1 CPU test already sustained about 650 jobs/s with two updates each, or roughly 1,300 updates/s. This suggests headroom on modest hardware, though its rows and transactions were much simpler.
- Workers must never hold database connections. A small pool in the service fronts all of them.

**Design rules**
- Keep the claim transaction short, and check the lease epoch in every authoritative write.
- Put heartbeats in a narrow, separate table without extra indexes. Use server time only.
- Add random jitter to heartbeats, polls and reconnections, plus server-controlled retry delays.
- Write outbox rows in the same transaction as the state change. Consumers must tolerate repeats.
- Use `NOTIFY` only as a wake-up hint carrying no data, with a one-second poll as backup. Issue one signal per batch, not per row.
- Keep raw agent logs and token streams out of the transactional tables. Store chunks as files or objects and record their digests.

**When to add another system**
- **NATS:** several control-service instances need high-volume fan-out or live telemetry, and measurement shows PostgreSQL is the limit.
- **Valkey:** a disposable cache or shared rate limiter is needed.
- Neither should hold lease authority. Moving it outside PostgreSQL breaks the single transaction that covers epoch, state and outbox.

### Gaps
- No published test was found for 10,000 remote workers with leases, heartbeats and an outbox on one PostgreSQL server.
- Long-run table growth and vacuum behavior are not covered by the short benchmarks above.
- Suggested acceptance test: 10,000 simulated workers for 24 hours or more on 4 vCPU, including a full simultaneous reconnect, a database restart and slow clients. Record claim latency, table growth and stale-write rejections.

## 6. Long-running AI jobs, streaming and cost control

### Takeaway
Use the project's own PostgreSQL lease tables for AI jobs too. A separate workflow engine is not justified yet; DBOS for Rust is the one to watch.

### Cited Findings

| Engine | Current state | License | Fit |
| --- | --- | --- | --- |
| [DBOS for Rust](https://github.com/dbos-inc/dbos-transact-rust) | 0.7.0, 2026-12-17, described as the expected last release before 1.0 | [MIT](https://github.com/dbos-inc/dbos-transact-rust/blob/main/LICENSE) | Library on PostgreSQL, no extra service |
| [DBOS for TypeScript](https://www.npmjs.com/package/@dbos-inc/dbos-sdk) | 5.9.0, 2026-12-18 | [MIT](https://github.com/dbos-inc/dbos-transact-ts/blob/main/LICENSE) | Same, for the runner-up stack |
| [Temporal](https://github.com/temporalio/temporal) | Server 1.33.0; [Rust SDK generally available 2026-09-04](https://temporal.io/changelog/type/feature), now 1.4.0 | [MIT](https://github.com/temporalio/temporal/blob/main/LICENSE) | Mature, separate server |
| [Hatchet](https://github.com/hatchet-dev/hatchet) | 0.123.4, 2026-12-07 | [MIT](https://github.com/hatchet-dev/hatchet/blob/main/LICENSE) | Separate engine on PostgreSQL |
| [apalis](https://crates.io/crates/apalis) | 1.5.0, 2026-12-19 | MIT OR Apache-2.0 | Rust job library |
| [Restate](https://github.com/restatedev/restate/blob/main/LICENSE) | 1.8.2, 2026-12-17 | BUSL-1.1 | Excluded |

**Updates to section 5 of the 2026-11-06 survey:** that section does not list DBOS, which now has a Rust library. apalis has moved from 1.0 to 1.5.0. Temporal's Rust SDK was already generally available when the survey was written. Restate remains excluded.

- DBOS for Rust offers queues with global rate limits and concurrency limits — [DBOS Rust queues](https://docs.dbos.dev/rust/tutorials/queue-tutorial) — and workflow cancellation and readable streams — [DBOS Rust guide](https://docs.dbos.dev/rust/prompting).
- Without DBOS Conductor, an executor recovers its own work on restart. Work from a permanently lost executor must be recovered by an explicit call — [DBOS recovery](https://docs.dbos.dev/production/workflow-recovery). Conductor automates this.
- Changing DBOS workflow code while work is in flight needs patching or version control — [DBOS Rust upgrades](https://docs.dbos.dev/rust/tutorials/upgrading-workflows).
- Self-hosting Temporal requires a database such as Cassandra, MySQL or PostgreSQL. Elasticsearch is optional, and hosts should not be exposed to the open internet — [Temporal deployment guide](https://docs.temporal.io/self-hosted-guide/deployment).
- Without HTTP/2, browsers allow only six Server-Sent Events connections per domain across all tabs — [MDN](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events).

### Inferences

**Job model**
- Use tables for jobs, attempts, results and budget entries. Each job names the exact revision digest, role, prompt version, model policy, output schema and budget.
- A drafting run plus several parallel reviews is a shallow graph. The product already needs a graph scheduler for build tasks, so the same readiness logic can serve both.
- Reviews must run as separate jobs with no access to one another's output until all are submitted. That enforces independence in the data model, not in the prompt.

**Idempotency**
- A unique key on revision, role, review slot and policy version prevents duplicate jobs. An explicit rerun creates a new attempt.
- A crash after a provider accepts a request but before the result is saved can still cause a repeated charge. No engine removes this. Mark such attempts "outcome unknown", count their reserved cost, and accept only one result.

**Cost limits**
1. Reserve a worst-case amount before each call, from the input size and maximum output.
2. Refuse the call if the reservation would exceed the job, project or time-period limit.
3. Replace the reservation with reported usage afterwards, labeled actual, estimated or unknown.
4. Bound retries and review rounds as well as money.
- Subscription-based volunteer tools may not report usage, so limits there must use time, turns and concurrency. This matches the project's existing rule against false hard caps.

**Streaming**
- Server-Sent Events suit this one-way flow. User commands remain ordinary POST requests.
- Give events increasing identifiers so a reconnecting browser can catch up. Durable events hold status and section completion. Token text is temporary, and the saved result is authoritative.
- Require HTTP/2 at the reverse proxy and use one stream per browser tab. Document disabling proxy buffering.
- WebSocket becomes worthwhile only if co-editing or another two-way live feature is added.

### Gaps
- DBOS Conductor's self-hosting terms were not confirmed from a license file. Treat it as unapproved.
- Whether DBOS could provide the lease-epoch fencing needed for untrusted remote workers was not established. It appears aimed at trusted application processes.
- apalis's fencing behavior remains unverified, as in the earlier survey.

## 7. Shared contracts and worker transport

### Takeaway
Generate OpenAPI and JSON Schema from Rust types, check the output into the repository, and generate the browser client from it. Use HTTPS long-polling for workers: it passes through home networks and proxies easily and is proven in comparable systems.

### Cited Findings

**Contract options**

| Option | Status | Assessment |
| --- | --- | --- |
| OpenAPI from Rust | [utoipa 6.0.0](https://crates.io/crates/utoipa), MIT OR Apache-2.0. [utoipa-axum](https://docs.rs/utoipa-axum/latest/utoipa_axum/) builds the router and specification from the same handlers | Recommended for HTTP |
| JSON Schema from Rust | [schemars 1.2.3](https://crates.io/crates/schemars), MIT | Recommended for stored documents and AI output |
| Protobuf with Connect | [connect-es 2.4.2](https://www.npmjs.com/package/@connectrpc/connect), Apache-2.0. [connect-rust 0.10.0](https://github.com/connectrpc/connect-rust), Apache-2.0, pre-1.0, reports passing the full conformance suite | Strong alternative |
| TypeSpec | [1.19.0](https://www.npmjs.com/package/@typespec/compiler), MIT. No Rust emitter appears in the [packages directory](https://github.com/microsoft/typespec/tree/main/packages) | Extra language and an extra step |
| ts-rs | [12.0.1](https://crates.io/crates/ts-rs), MIT | Types only, no HTTP contract or validation |
| specta | [2.0.0-rc.29](https://crates.io/crates/specta); last stable release is 1.0.5 from 2023 | Not recommended while in release-candidate state |

- **`openapi-typescript` is now in maintenance mode** and will receive no future updates — [project README](https://github.com/openapi-ts/openapi-typescript). The notice was added on [2026-11-29](https://github.com/openapi-ts/openapi-typescript/commits/main).
- Orval 8.55.0 (2026-12-21) is MIT, active, and generates TypeScript clients from OpenAPI 3 — [Orval repository](https://github.com/orval-labs/orval). Hey API is MIT, but its latest release was [0.99.0 on 2026-06-22](https://www.npmjs.com/package/@hey-api/openapi-ts).
- progenitor, a Rust client generator for OpenAPI, is [MPL-2.0](https://github.com/oxidecomputer/progenitor/blob/main/LICENSE), usable unmodified.

**Transport precedents**
- GitLab recommends long polling for servers with many runners. Its example setting is 50 seconds — [GitLab long polling](https://docs.gitlab.com/ci/runners/long_polling/). It uses Redis to signal waiting requests.
- An open Gitea proposal holds runner requests for up to 50 s and keeps the database as the only source of truth. One watcher per process checks for changes from other nodes each second — [Gitea pull request 37482](https://github.com/go-gitea/gitea/pull/37482). It was **not merged** when checked.
- tonic, the Rust gRPC library, is [0.14.11](https://crates.io/crates/tonic), MIT.

### Inferences

| Transport | For | Against |
| --- | --- | --- |
| **HTTPS long-poll** | Works through most firewalls, simple recovery, any instance can answer | About 10,000 open requests; pickup delay of up to a second across instances |
| WebSocket | Instant push and cancellation | Connection state, custom acknowledgements, harder load balancing |
| gRPC streaming | Strong schemas, flow control | HTTP/2 and proxy requirements burden volunteers and self-hosters |

- Suggested worker calls: `enroll`, `claim` (held up to about 50 s), `heartbeat`, `events`, `artifact upload`, `complete` and `release`. Each authoritative write carries device, attempt, lease epoch and idempotency key.
- The heartbeat reply should carry cancel, drain and lease-extension instructions. That covers server-to-worker control without a permanent socket, with delay bounded by the heartbeat interval.
- The daemon should link the same Rust protocol crate as the server. The browser gets a generated client.
- Continuous integration should fail when generated files are stale or a change breaks the previous daemon version. Volunteers will update at different times, so support at least the previous protocol version.
- If contracts later need several more languages, reconsider Connect. Stored revisions should stay canonical JSON, not Protobuf bytes.

### Gaps
- Compatibility between utoipa 6 output and Orval 8, especially for tagged unions, was not tested. This is a cheap early spike.
- Memory use for 10,000 idle requests in axum was not measured.

## 8. Language-model access

### Takeaway
Define a small provider-neutral interface in the project, with direct adapters behind it. Validate every response on the server. Do not make a gateway a required part of the installation.

### Cited Findings

**Structured output support differs by provider**
- **Anthropic:** objects must set `additionalProperties` to false. Recursive schemas, `oneOf` and numerical constraints are listed as unsupported, and `minLength` and `maxLength` are accepted but not enforced — [Claude schema rules](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules). Some limits differ for models after Claude 5.5.
- **Anthropic:** output may not match the schema when the stop reason is `refusal`, `max_tokens` or `schema_enforcement_failed` — [Claude structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs).
- **OpenAI:** schemas support up to 10 levels of nesting and 5,000 object properties for the root and each definition. Applications must still handle refusals and incomplete responses, and validate their own business rules — [OpenAI structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs).
- **Google:** Gemini supports a subset of JSON Schema and rejects schemas that exceed its complexity limits — [Gemini structured output](https://ai.google.dev/gemini-api/docs/structured-output).

**Libraries and gateways**

| Component | Version | License | Note |
| --- | --- | --- | --- |
| [genai](https://crates.io/crates/genai) (Rust) | 0.7.7 | MIT OR Apache-2.0 | Multi-provider client, pre-1.0 |
| [rig-core](https://crates.io/crates/rig-core) (Rust) | 0.47.2 | MIT | Agent framework, broader than needed |
| [Vercel AI SDK](https://github.com/vercel/ai/blob/main/LICENSE) (TypeScript) | 7.1.18 | Apache-2.0 | Option for the runner-up stack |
| [LiteLLM](https://github.com/BerriAI/litellm/blob/main/LICENSE) | 1.115.0 | MIT, except the `enterprise/` directory | Optional external gateway |
| [Bifrost](https://github.com/maximhq/bifrost/blob/dev/LICENSE) | not pinned | Apache-2.0 | Optional external gateway |
| [Portkey gateway](https://github.com/Portkey-AI/gateway/blob/main/LICENSE) | 1.15.2, 2026-01-12 | MIT | Optional external gateway; no newer release found |

- LiteLLM had two supply-chain compromises in 2026. The first was in [March](https://docs.litellm.ai/blog/security-update-march-2026). The second, on October 21, shipped a malicious 1.107.0 through PyPI and official container images — [Microsoft Security](https://www.microsoft.com/en-us/security/blog/2026/10/23/inside-the-litellm-1-107-0-supply-chain-compromise-credential-theft-through-python-startup-hooks/).

### Inferences
- **Where calls run:** by default, in the contributor's daemon, since provider credentials must stay local. An operator who pays for AI can run the same daemon role on a server. The control service then never holds provider keys, a clear security gain over a conventional AI web app.
- **Interface size:** submit, stream, cancel and report usage, plus declared capabilities. Save provider, exact model, settings, prompt version, usage source and finish reason with every result.
- **Schema rule:** write schemas for the common subset. Require every field, use nullable instead of optional, set `additionalProperties` to false, and avoid recursion, `oneOf` and numeric limits. Do not send schemas generated from Rust enums unchanged, since tagged unions are commonly expressed with `oneOf`; keep a separate, simpler model-output type. Express graphs as a flat task list with identifiers.
- **Validation:** parse, check the schema, then check business rules such as unknown identifiers and cycles. Allow one or two bounded repair attempts, then return the result to a person.
- Support an operator-configured compatible endpoint, so an organization can use its own gateway or local model without the project bundling one.
- Model text may propose a plan, but only validated data can create tasks. Approval remains a human action.

### Gaps
- The Rust adapters' support for each provider's current structured output, usage reporting and cancellation was not verified. Expect to write thin direct adapters if genai falls short.
- Provider terms on automated and subscription use are covered elsewhere and were not re-examined.

## 9. Authentication and self-hosted packaging

### Takeaway
Ship simple built-in sign-in that works offline, with OpenID Connect as an option. Package it as one container plus PostgreSQL, with the same binary offered separately.

### Cited Findings

**Building blocks**
- [webauthn-rs 0.6.3](https://crates.io/crates/webauthn-rs), for passkeys, is MPL-2.0. [openidconnect 4.1.0](https://crates.io/crates/openidconnect), [tower-sessions 0.15.0](https://crates.io/crates/tower-sessions) and [axum-login 0.19.0](https://crates.io/crates/axum-login) are MIT.
- OAuth's device authorization grant is designed for devices without a browser or with limited input — [RFC 8628](https://www.rfc-editor.org/rfc/rfc8628.txt).
- For the runner-up stack, [Better Auth 1.7.31](https://github.com/better-auth/better-auth/blob/main/LICENSE.md) is MIT.

**Identity providers an operator might connect**

| Provider | Version | License |
| --- | --- | --- |
| [Keycloak](https://github.com/keycloak/keycloak/blob/main/LICENSE.txt) | 26.8.4 | Apache-2.0 |
| [Dex](https://github.com/dexidp/dex/blob/master/LICENSE) | 2.46.1 | Apache-2.0 |
| [Pocket ID](https://github.com/pocket-id/pocket-id/blob/main/LICENSE) | 3.3.0 | BSD-2-Clause |
| [authentik](https://github.com/goauthentik/authentik/blob/main/LICENSE) | 2026.11.1 | MIT core, separate enterprise license |
| [ZITADEL](https://github.com/zitadel/zitadel/blob/main/LICENSE) | 4.23.2 | AGPL-3.0; do not bundle |

### Inferences

**People**
- First start prints a one-time setup code to create the owner account. Use passkeys with recovery codes, and invitations for others.
- Use server-side sessions in secure, HTTP-only cookies with cross-site request protection. Browser tokens add risk without benefit here.
- Passkeys need a stable HTTPS domain name, except on localhost. The installer must explain this, and the design needs a fallback such as OpenID Connect.
- Do not bundle an identity provider. Connecting over the standard protocol to an AGPL one that the operator runs is a separate matter from shipping it.

**Builder devices**
- Keep device identity separate from human sessions. A signed-in person approves a short code, and the daemon registers its own public key. The platform issues narrow, short-lived, revocable credentials.
- The device flow suits this step, but the server must implement it or obtain it from the operator's provider.

**Packaging**
- Offer one container image and a Compose file with the service and PostgreSQL. Release the same binary with checksums and signatures. Kubernetes files can wait for demand.
- Run database migrations as an explicit command, with a compatibility check at startup. Automatic migration on every start is risky with several instances.
- Provide health checks, documented backup and restore, and a storage setting for local files or S3-compatible storage.
- A restored backup must advance a server incarnation number, so leases issued before the restore are rejected. This applies the existing fencing design to operator recovery.
- Do not add SQLite as a second control-service database. It would double testing of the most sensitive code. The daemon can still use an embedded journal.

### Gaps
- No Rust library providing a complete, well-reviewed device-flow **server** was identified.
- Accessibility and recovery of passkey-first sign-in for nontechnical users needs user testing.

## 10. Suggested order of proof

### Takeaway
Four short experiments would settle most of the uncertainty before large-scale building starts.

### Cited Findings
- The existing decision record states that exact library versions and backend choices require follow-on decision evidence — [ADR 0003](../../adr/0003-platform-planning-boundaries.md).
- New direct dependencies must have their license read from the actual file for the adopted version — [ADR 0004](../../adr/0004-dependency-license-policy.md).

### Inferences
1. **Contract spike:** generate OpenAPI from a few Rust types with tagged unions, build the Orval client, and compare digests from Rust and JavaScript on shared fixtures.
2. **Lease soak:** run 10,000 simulated workers with expiry, stale writes, mass reconnection and a database restart.
3. **Editor test:** have five to eight nontechnical users edit requirements and a 50-task graph with the Markdown and table designs.
4. **Language check:** build the same narrow slice in Rust and TypeScript with the same agents and reviewers. Compare total cost, defects found and time to change a feature afterwards.

- The soak and editor tests, and the digest half of the first, are needed whichever language wins. The fourth can be skipped if the owner already accepts Rust for its fit with the daemon.

### Gaps
- Effort for these experiments is not estimated, because no code or team velocity exists.
- No candidate was installed, so all compatibility statements remain to be verified.
