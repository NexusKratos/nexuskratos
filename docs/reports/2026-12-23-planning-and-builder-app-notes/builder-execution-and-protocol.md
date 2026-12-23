# Agent execution engine and job protocol for the builder app

**Status:** research notes, not an adoption decision. Nothing was installed or run. All sources were accessed on **2026-12-23** unless stated otherwise. Release numbers and licenses come from the GitHub API on that date.

**Evidence labels**
- *[vendor]*: the publisher's own claim about its own product.
- *[preprint]*: an arXiv paper. Peer-review status was not checked. Most were read at abstract level only. More was read of 2606.02875 (results table), 2612.01448 (cost and closure sections) and 2612.25469 (a tool-made summary of the full text).
- *[secondary]*: seen through a search extract or a third party, not checked against the original.

**Changes since the [2026-11-06 survey](../2026-11-06-open-source-building-blocks.md)**
- The Agent Client Protocol (ACP) now has stable session resume, cancellation and context/cost updates. The survey listed its usage reporting as "not confirmed". Token counts are still a draft.
- ACP version 2 reached Preview on 2026-11-20.
- OpenCode version 2 broke its server API, client and plugin contracts.
- Gemini CLI is now positioned for enterprise customers only.
- Bernstein, the closest precedent to NexusKratos, dropped its donated-capacity network on 2026-11-11.

## 1. Which engine approach fits: wrap command-line agents, embed one engine, or write a loop?

### Takeaway
Wrap existing agents behind one ACP client, with a permissively licensed reference engine that the project tests. Do not write a loop now. No engine's own session format, permission system or usage report should become part of the NexusKratos protocol.

### Cited Findings

**Engine comparison**

| Engine (version seen) | License | Unattended use and structured output | Usage | Cancel and resume | Providers | Main concern |
| --- | --- | --- | --- | --- | --- | --- |
| Claude Code v2.1.356 | Proprietary | `-p`, `json`, `stream-json`, `--json-schema` | Tokens and estimated cost | SIGINT, SIGTERM, `--resume`, external session store | Anthropic models, including through cloud hosts | Volunteer-installed only |
| Codex 0.180.0 | Apache-2.0 | `codex exec --json`, `--output-schema`, app-server | Token breakdown | `turn/interrupt`, `exec resume`, `thread/resume` | OpenAI first; others not checked | Schema is specific to each version |
| OpenCode v2.6.7 | MIT | `opencode run`, HTTP API, ACP | Token and cost schemas exist | Interrupt, fork; export and import are experimental | Broad | API labelled experimental, recent breaking version |
| Goose v1.64.0 | Apache-2.0 | `goose run`, `goose acp` | Not confirmed over ACP | ACP cancel, `session/load`, `--resume` | Over 85, plus local models | Custom ACP methods are marked unstable |
| OpenHands SDK v1.73.1 | MIT | Python API, REST and WebSocket server | Tokens, cost and latency per call | Pause and persisted event log | Broad; can also drive ACP agents | Python runtime to ship |
| Pi v1.11.0 | MIT | JSON and RPC modes | Not confirmed | RPC abort, sessions by file path | Broad | No permission system; Node.js needed |
| Cline v4.1.30 | Apache-2.0 | `--json`, headless mode | Not confirmed | Not confirmed for headless | Broad | One-shot runs auto-approve by default |
| Gemini CLI v0.76 nightly | Apache-2.0 | ACP and headless | Not checked | Not checked | Google | Enterprise positioning |
| Aider v0.86.0 | Apache-2.0 | Not reviewed | Not reviewed | Not reviewed | Broad | Last push May 2026 |
| mini-swe-agent v3.1.0 | MIT | Python library and CLI | Not reviewed | Not reviewed | Broad | A minimal loop, not a product interface |

**Claude Code and the Agent SDK**
- `--output-format json` returns the result, session ID, `total_cost_usd` and a per-model breakdown. Cost figures are client-side estimates, and a resumed run reports the whole conversation's total — [Claude Code headless docs](https://code.claude.com/docs/en/headless)
- Without `--bare`, `claude -p` runs a repository's hooks and connects its MCP servers even in a folder never trusted. `--bare` skips them and does not use a subscription login — [Claude Code headless docs](https://code.claude.com/docs/en/headless)
- SIGTERM exits with code 143, kills the running Bash process tree and records no result for the turn. SIGINT ends the turn properly — [Claude Code headless docs](https://code.claude.com/docs/en/headless)
- An API failure can return `is_error: true` while `subtype` is still `"success"` — [Claude Code headless docs](https://code.claude.com/docs/en/headless)
- `--max-turns` and `--max-budget-usd` exist. The budget is checked against the client estimate and can be exceeded — [CLI reference](https://code.claude.com/docs/en/cli-reference)
- A `SessionStore` adapter lets another host resume a session from a matching working directory. Mirror writes are best-effort: a batch that keeps failing is dropped — [Agent SDK session storage](https://code.claude.com/docs/en/agent-sdk/session-storage)
- The TypeScript SDK license says "All rights reserved" under Anthropic's Commercial Terms — [LICENSE](https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/LICENSE.md)
- The Python SDK repository is MIT, but it bundles the Claude Code CLI and its use is governed by the same Commercial Terms — [README](https://github.com/anthropics/claude-agent-sdk-python)

**Codex**
- `codex exec --json` emits typed events. `turn.completed` carries input, cached input, output and reasoning token counts. The default sandbox is read-only — [Codex non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode)
- The same page warns against setting an API key as a job-level variable where repository code runs — [Codex non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode)
- App-server clients stay on the stable surface unless they opt in to `experimentalApi`. WebSocket transport is experimental and unsupported; stdio is the default — [Codex app-server docs](https://learn.chatgpt.com/docs/app-server)
- Generated schemas are "specific to the Codex version you ran" — [Codex app-server docs](https://learn.chatgpt.com/docs/app-server)
- A token usage notification schema exists with total and last-turn breakdowns — [schema file](https://github.com/openai/codex/blob/main/codex-rs/app-server-protocol/schema/json/v2/ThreadTokenUsageUpdatedNotification.json)
- The `codex-app-server-protocol` crate has one published version, 0.63.0 from December 2025, far behind 0.180.0 — [crates.io API](https://crates.io/api/v1/crates/codex-app-server-protocol)

**OpenCode**
- The version 2 API document calls itself an "Experimental HttpApi surface", version 0.0.1. Session wait, export and import sit under `/api/experimental/` — [OpenAPI document](https://dev.opencode.ai/docs/openapi.json)
- Version 2 has intentional breaking changes, including new server API and client contracts. Version 1 plugins do not run in it — [migration guide](https://dev.opencode.ai/docs/migrate-v1)
- By default all clients share one background server per user. `--standalone` gives a private one — [OpenCode CLI docs](https://dev.opencode.ai/docs/cli/)
- "OpenCode does **not** sandbox the agent"; its permission system is a user-experience feature — [SECURITY.md](https://github.com/anomalyco/opencode/blob/dev/SECURITY.md)

**Goose**
- Goose is part of the Agentic AI Foundation at the Linux Foundation. `goose acp` is the documented way to embed it, and Goose Desktop uses the same path. It supports over 85 providers and in-process local models *[vendor]* — [Goose README](https://github.com/aaif-goose/goose)
- Its reusable Rust library, `oi-kit`, is in alpha — [Goose README](https://github.com/aaif-goose/goose)
- Resuming after a reconnect uses `session/load` when the capability is advertised. The docs state that permission callbacks are not a sandbox — [Goose over ACP](https://goose-docs.ai/docs/oi-kit/acp/)
- Its custom methods carry a `_goose/unstable/` prefix — [ACP extension reference](https://goose-docs.ai/docs/oi-kit/acp/reference)

**OpenHands Software Agent SDK**
- It persists the event log, execution status and agent state, and restores a conversation by ID — [persistence guide](https://docs.openhands.dev/sdk/guides/convo-persistence)
- It tracks accumulated cost plus prompt, completion, cache and reasoning tokens — [metrics guide](https://docs.openhands.dev/sdk/guides/metrics)
- Contributor rules require deprecation metadata at least five minor releases before a public API is removed — [AGENTS.md](https://github.com/OpenHands/software-agent-sdk/blob/main/AGENTS.md)
- `ACPAgent` can use any ACP server as its backend — [ACP agent guide](https://docs.openhands.dev/sdk/guides/agent-acp)

**Others**
- Pi has no built-in permission system and runs with the launching user's rights — [Pi README](https://github.com/earendil-works/pi). Its durable runtime is experimental — [pi-durable](https://github.com/earendil-works/pi/tree/main/packages/durable)
- Cline streams NDJSON and skips approvals by default in one-shot and piped runs — [Cline CLI README](https://github.com/cline/cline/blob/main/apps/cli/README.md)
- Gemini CLI now targets enterprise Code Assist licenses, and is not tuned for Gemini 4 or later. Consumer access moved to Antigravity CLI on 2026-06-18 — [Gemini CLI README](https://github.com/google-gemini/gemini-cli). Antigravity CLI was reported as not open source *[secondary]* — [The Register](https://www.theregister.com/ai-ml/2026/05/20/bye-bye-gemini-cli-google-nudges-devs-toward-antigravity/5243605)
- Crush uses FSL-1.1-MIT, which is outside the allowed list — [LICENSE](https://github.com/charmbracelet/crush/blob/main/LICENSE.md)

**Interface churn**
- Stable releases between 2026-10-24 and 2026-12-23: Claude Code 38, OpenHands SDK 21, Cline 17, Goose 14, Pi 11, Codex 10 — counted from each project's releases page, for example [Claude Code](https://github.com/anthropics/claude-code/releases) and [Goose](https://github.com/aaif-goose/goose/releases)
- A study of 35 consecutive Qwen Code releases with a fixed model traced quality changes to harness changes *[preprint]* — [arXiv 2607.03691](https://arxiv.org/abs/2607.03691)

**What ACP offers now**
- ACP is JSON-RPC over stdio. A remote transport is still being specified — [ACP documentation](https://agentclientprotocol.com/llms-full.txt)
- Every agent must support `session/new`, `session/prompt`, `session/cancel` and `session/update` — [ACP documentation](https://agentclientprotocol.com/llms-full.txt)
- `session/resume` is stable and reconnects without replaying history — [announcement](https://agentclientprotocol.com/announcements/session-resume-stabilized)
- `usage_update` is stable: context tokens used, window size and optional cumulative cost — [ACP updates](https://agentclientprotocol.com/updates)
- Per-call token reporting is a draft. The draft notes that engines count cached and reasoning tokens differently, so their totals cannot be compared as they stand — [token usage RFD](https://agentclientprotocol.com/rfds/token-usage)
- Version 2 is in Preview, described as settled enough to build on — [v2 Preview announcement](https://agentclientprotocol.com/announcements/acp-v2-preview). An idempotency key for prompts is a separate version 2 proposal — [idempotency RFD](https://agentclientprotocol.com/rfds/v2/idempotency-keys)
- The directory lists direct launch commands for OpenCode, Gemini CLI and OpenHands, and adapters for the Claude Agent SDK, Codex and Pi — [ACP agents](https://agentclientprotocol.com/get-started/agents)
- The Rust SDK is Apache-2.0, version 5.10.0 of 2026-12-22 — [rust-sdk](https://github.com/agentclientprotocol/rust-sdk)
- The [Claude adapter](https://github.com/agentclientprotocol/claude-agent-acp) is Apache-2.0 but depends on the proprietary Agent SDK. The [Codex adapter](https://github.com/agentclientprotocol/codex-acp) has an Apache-2.0 license file and starts the Codex app-server.

**Writing our own loop**
- mini-swe-agent's agent class is about 100 lines and uses only bash. Its authors report over 74% on SWE-bench Verified *[vendor]* — [README](https://github.com/SWE-agent/mini-swe-agent)
- A source study of eleven coding harnesses found that none imports a general agent framework; all use hand-written loops *[preprint]* — [arXiv 2609.00006](https://arxiv.org/abs/2609.00006)
- In a study of 176 matched settings, models strong at bash worked well with a bash-only interface at much lower cost. Weaker models gained from predefined tools. Context management mattered most in small windows *[preprint]* — [arXiv 2609.20804](https://arxiv.org/abs/2609.20804)

### Inferences
- A basic loop is cheap to write. The lasting cost is provider quirks, context management, per-model tuning and regression testing.
- ACP removes most per-engine transport code. It does not standardize token usage, permission modes, sandboxing or configuration loading, so each engine still needs a small qualification profile.
- Token usage should be measured at the trusted credential proxy that the isolation design already needs. That gives one counting method for all engines, and engine reports become a cross-check. It does not work where a subscription login bypasses the proxy; mark that usage unknown.
- Neither the Claude Agent SDK nor its ACP adapter should ship with NexusKratos. For untrusted repositories, a direct `claude --bare -p` adapter may be safer than the ACP adapter, because bare mode blocks repository hooks.
- Engine versions must be pinned and recorded per attempt. Auto-update must be off during a job.

### Gaps
- Goose token and cost reporting over ACP was not confirmed. This is the first item to test.
- Whether the Claude ACP adapter can run with bare-mode protections was not established.
- No engine was tested for complete process-tree termination.
- Codex support for non-OpenAI providers was not checked.
- Goose does not appear in the harness studies found, so its solving quality relative to others is unknown.
- Interactive resume across machines was documented for Claude's SDK only; other engines were not checked.

## 2. How much does the engine matter compared with the model, and can volunteers use local models?

### Takeaway
On average, mature engines differ by a few points at most, but specific engine and model pairings can differ by 8 to 24 points, and token cost can vary up to fourfold. Qualify pairs, not engines. Local 24–35B models are usable for small tasks, with mostly vendor-reported scores.

### Cited Findings

**Engine effect with the model held fixed (all preprints)**
- Private suite of 256 tasks, 80 of them run in paired contrasts, 792 graded runs. Vendor-native versus neutral harness: -1.25 points for Opus 4.8 (95% CI -10.0 to +7.5) and +1.25 for GPT-5.5 (CI -4.4 to +6.9). Neither is resolved — [arXiv 2609.11987](https://arxiv.org/abs/2609.11987)
- In that study the Opus native harness trailed by 9.0 points on repository tasks and led by 23.7 on contest tasks. The split was chosen after seeing the data — [arXiv 2609.11987](https://arxiv.org/abs/2609.11987)
- Also there: 22 of 81 runs cancelled at the time limit had already produced a passing patch — [arXiv 2609.11987](https://arxiv.org/abs/2609.11987)
- Seven models across Claude Code, mini-SWE-agent and OpenCode, with unchanged reruns. Where a bound was possible it was 2 to 5 points, and swapping harness changed about as many outcomes as rerunning — [arXiv 2610.04433](https://arxiv.org/abs/2610.04433)
- The same study found exceptions whose direction depends on the model: OpenCode trailed by 8 to 9 points on one and led by 14 on another. Cost gaps ran from under 10% to 3–4 times — [arXiv 2610.04433](https://arxiv.org/abs/2610.04433)
- With a 20,480-token window, shortening old tool output raised complete solutions from 43 to 72 of 169. With wide windows, results were close on two of three benchmarks — [arXiv 2608.26218](https://arxiv.org/abs/2608.26218)
- Four compact open models on 413 issues in five harnesses: every model and harness had successes no other had. Qwen solved 100 and 101 issues in two harnesses, with only 63 shared — [arXiv 2611.38385](https://arxiv.org/abs/2611.38385)
- Harness-Bench recommends reporting capability per model and harness configuration — [arXiv 2605.27922](https://arxiv.org/abs/2605.27922)

**Model effect for comparison**
- One vendor table using one internal scaffold spans 52.0% to 80.9% on SWE-bench Verified across the models listed *[vendor]* — [Qwen3.6-27B card](https://huggingface.co/Qwen/Qwen3.6-27B)

**Local open-weight candidates (scores are vendor-reported and use different harnesses)**

| Model | License | Reported coding score |
| --- | --- | --- |
| [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Apache-2.0 | SWE-bench Pro 61.7, Claude Code harness, corrected task set, 256K context |
| [Qwen3.6-27B](https://huggingface.co/Qwen/Qwen3.6-27B) | Apache-2.0 | SWE-bench Verified 77.2; Pro 53.5 |
| [Qwen3.6-35B-A3B](https://huggingface.co/Qwen/Qwen3.6-35B-A3B) | Apache-2.0 | SWE-bench Verified 73.4; Pro 49.5 |
| [Devstral Small 2, 24B](https://huggingface.co/mistralai/Devstral-Small-2-24B-Instruct-2512) | Apache-2.0 | SWE-bench Verified 68.0 |
| [Laguna XS 2.1, 33B](https://huggingface.co/poolside/Laguna-XS-2.1) | OpenMDW-1.1 | SWE-bench Verified 70.9; Pro 47.6 |

- [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B), created 2026-12-03, is Apache-2.0. No SWE-bench figure was found on its card.
- Roundups put 4-bit Qwen3.8-27B at about 18 GB and Devstral Small 2 at about 15 GB; one estimates 35 GB for Devstral with a 128K session *[secondary]* — [Morph](https://www.morphllm.com/best-ollama-models), [Agentpedia](https://agentpedia.codes/blog/best-local-llm-for-coding-by-vram-2026)

### Inferences
- Model choice normally moves results more than engine choice, by comparing separate sources. No study found here measures both on one scale.
- Because a rerun changes about as many outcomes as an engine swap, a small bake-off cannot rank engines. Use it to reject broken pairs, and repeat runs.
- Volunteers with 24 GB cards face tight context windows, which is where engine design matters most. Give local models small tasks and an engine with good context trimming.
- Capture the current patch when a job times out or is cancelled, then verify it. Some of those patches will pass.
- OpenMDW-1.1 is not on the allowed list. Weights chosen by a volunteer are not a project dependency, but bundling them would need a ruling.

### Gaps
- No variance split between model and engine was found.
- No independent scores were found for these local models when quantized on consumer hardware.
- Public benchmark scores may be affected by training contamination; this was not assessed per model.

## 3. What precedents exist for fleet agents and self-hosted workers?

### Takeaway
Outbound polling, claim plus lease, and server-side pull request creation are established patterns. Moving unfinished work to another machine is the weak spot: the best-documented product loses unpushed work.

### Cited Findings

| System | Claim and liveness | Recovery | Delivery |
| --- | --- | --- | --- |
| [Claude Code self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments) (public beta) | Runner polls; each poll renews the lease, which lapses after about 60 seconds | Session is requeued, sometimes after minutes | Runner pushes with configured Git credentials |
| [Cursor pools](https://cursor.com/docs/cloud-agent/self-hosted/pool) | Worker opens a long-lived outbound connection; one session claims one worker | Not documented on the page | Agent can open pull requests |
| [GitHub Copilot cloud](https://blog.github.com/changelog/2026-10-28-work-from-anywhere-with-a-new-connected-copilot-cloud-experience/) | Managed sandbox; own machines through `--environment-host` | Snapshot at sandbox shutdown | GitHub-native |
| [Windshift runner](https://windshift.sh/self-hosting/02-deployment/05-coding-agent-runner) | Lease renewed every 30 seconds by default | Run-level recovery not documented | Runner pushes one run branch; server opens a draft pull request |
| [OpenAI Symphony](https://github.com/openai/symphony/blob/main/SPEC.md) (Apache-2.0) | Single orchestrator with in-memory claims; 5-minute default stall timeout | Rebuilt from tracker and workspace files; retry with backoff | Usually the agent writes to the tracker |

- Claude's documentation says a session resumes on another runner "without its unpushed work". It advises pushing during the session — [deployment guide](https://code.claude.com/docs/en/self-hosted-environments-deploy)
- Its conversation survives because Anthropic stores the transcript, and a runner serves only one owner at a time — [self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments)
- Cursor's agent loop stays in the vendor's cloud and only tool calls run on the worker. Its docs warn that files written to the worker's home folder affect later claims — [Cursor pools](https://cursor.com/docs/cloud-agent/self-hosted/pool)
- Windshift brokers model and source-control credentials from the server; the runner never receives them — [Windshift runner](https://windshift.sh/self-hosting/02-deployment/05-coding-agent-runner)

**Closest precedent: Bernstein (Apache-2.0)**
- Its volunteer design used an opt-in repository manifest, donor budgets, signed result bundles, lease-based claims and gates re-run in a clean room — [issue 3863](https://github.com/sipyourdrink-ltd/bernstein/issues/3863)
- It rejected quorum voting on patches because "Agent output is not deterministic across donors" — [issue 3863](https://github.com/sipyourdrink-ltd/bernstein/issues/3863)
- It was closed as not planned on 2026-11-11: the donated-capacity network is "out of scope for now". Clean-room verification stays open — [issue 3863](https://github.com/sipyourdrink-ltd/bernstein/issues/3863)

**Smaller projects**
- [Good First Token](https://github.com/flaviomartil/goodfirsttoken), [token-tithe](https://github.com/JazibAli360/token-tithe) and [Open Agent Contribution](https://github.com/Open330/open-agent-contribution) let people spend spare tokens on open-source issues *[secondary]*.

### Inferences
- No precedent found combines untrusted machines, cross-engine continuation and central acceptance. That part is new design work.
- Bernstein's manifest and receipt formats are worth reading before writing ours. Its closure is a warning about scope, not proof that demand is absent; the issue gives no reason beyond scope.
- A 60-second lease suits always-on servers. Laptops that sleep or change networks need a longer one.

### Gaps
- No adoption figures were found for any volunteer project.
- Cursor and Windshift lease expiry rules were not documented on the pages read.
- Google Jules, GitLab and Devin worker protocols were not reviewed.

## 4. How should leases, checkpoints and handoff work?

### Takeaway
Use a server-clock lease with a rising epoch checked on every write, and treat Git objects plus a structured note as the portable checkpoint. Transcripts help the next agent but carry secrets, so keep them local by default.

### Cited Findings

**Leases and fencing**
- A paused process can keep acting after its lease expires. The fix is a rising token sent with every write, which the storage side checks — [Kleppmann, 2016](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- The same article limits clocks to generating timeouts, because clocks can jump and packets can be delayed — [Kleppmann, 2016](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- Fencing does not give full mutual exclusion: a stale write still succeeds if it arrives before the newer token does *[secondary]* — [Hochstein, 2025](https://surfingcomplexity.blog/2025/03/03/locks-leases-fencing-tokens-fizzbee/)
- One agent-task API uses 15-minute leases that cannot be renewed past a hard deadline, and advises heartbeats at half the lease *[secondary]* — [Talonic](https://talonic.com/docs/api/agent-tasks-lifecycle)

**What helps the next agent**

The "Handoff Debt" study froze repositories at 181 interruption points and tested three successor models *[preprint; results table read]* — [arXiv 2606.02875](https://arxiv.org/html/2606.02875)

| Successor | Repository only | Raw trace | Summary notes | Structured notes |
| --- | --- | --- | --- | --- |
| Qwen3.6-27B | 46.4% solved | 52.5% | 51.4% | 50.8% |
| Gemma-4-31B | 42.5% | 49.2% | 44.2% | 43.6% |
| Devstral Small 2 | 34.3% | 49.2% | 43.6% | 44.8% |

- Any added context cut prompt tokens by 42–63% and agent events by 20–59% compared with the repository alone — [arXiv 2606.02875](https://arxiv.org/abs/2606.02875)
- Agent-written reports are incomplete: readers of reports recovered 52.0% of task-state questions, against 92.7% with the full record *[preprint]* — [arXiv 2610.20003](https://arxiv.org/abs/2610.20003)
- `git bundle` supports offline transfer of Git objects, and `verify` checks the file and its prerequisite commits — [Git documentation](https://git-scm.com/docs/git-bundle)

**Transcript privacy**
- Decoding 315,320 "encrypted" reasoning blocks from public repositories recovered 182 credentials and 367 personal-data items *[preprint]* — [arXiv 2608.09867](https://arxiv.org/abs/2608.09867)
- About one in ten public repositories with committed agent logs contained a secret (255 of 2,504) *[secondary, vendor study]* — [Jazz Security](https://jazz.security/dlp-explained/dlp-basics/ai-coding-agent-session-history-secrets-on-developer-laptops/)
- On 264 planted secrets, gitleaks caught 53%; encoding-aware redaction plus a decoded scan caught 90% *[secondary]* — [Lamplit Labs](https://blogs.lamplitlabs.com/posts/ai-security-secrets-in-agent-logs-measured/)

### Inferences

**Suggested starting values (engineering judgement, not measured)**

| Setting | Start with | Reason |
| --- | --- | --- |
| Heartbeat | 60 seconds with jitter | Low load; several misses allowed |
| Lease | 5 minutes, set by the server clock | Survives brief laptop network loss |
| Stall limit | 10 minutes without progress events | A heartbeat proves the daemon is alive, not that the agent is working |
| Hard deadline | Set per task, not renewable | Stops endless renewal |
| Checkpoint | At each agent commit, every 10 minutes if changed, and on cancellation | Bounds lost work |

**Lease rules**
- Return remaining lease time as a duration. The builder counts down on a monotonic clock and stops starting work before expiry, with a safety margin. Suspend must count as elapsed time.
- Check the epoch and append the event in one PostgreSQL transaction. Git hosts do not know our epochs, so builders must never push to the project repository. Only the coordinator does.
- Accept late work from an old epoch as quarantined evidence, never as the current result.

**Checkpoint contents**
- *Portable and required:* a Git bundle on an attempt-scoped ref, base commit, structured note, command and test receipts, and digests.
- *Filled by the daemon, not the agent:* changed files, last test command and exit code, remaining budget. Agent reports omit too much.
- *Written by the agent:* intent, failed approaches, open risks and next step. The next agent must treat these as untrusted claims.
- *Local and optional:* the engine's native session. It allows a fast same-engine restart on the same machine and is never needed for recovery.
- *Transcripts:* off by default. If shared, strip reasoning blocks, redact, and require consent. The raw trace helped solve rates more than notes in all three pairs, so this is a real trade-off. A redacted log of commands and results is the middle option.

### Gaps
- No study found compares handoff between different engines. Handoff Debt changes the model only.
- No failure data for volunteer coding machines was found, so the timing values need field measurement.

## 5. How should untrusted results be verified?

### Takeaway
Re-run the checks centrally from the patch alone. Voting between builders does not work for patches, and builder-signed evidence proves who sent something, not that it is true.

### Cited Findings

**Redundancy**
- BOINC sends the same computation to several hosts and accepts it when a quorum agrees; the comparison method is project-specific — [BOINC wiki](https://github.com/BOINC/boinc/wiki/JobReplication)
- Adaptive replication counts consecutive validated jobs per host and application version. Past a threshold, replication probability falls toward zero — [arXiv 1903.01699](https://arxiv.org/pdf/1903.01699)

**Test tampering and reward hacking (preprints)**
- Exploit rates across 13 models ranged from 0% to 13.9%. Simple hardening cut them by 87.7% relative, without reducing task success — [arXiv 2605.02964](https://arxiv.org/abs/2605.02964)
- On 30 systems tasks, every frontier agent saturated the visible tests while still failing held-out ones. The gap grew 28 points for each tenfold increase in code size — [arXiv 2605.21384](https://arxiv.org/abs/2605.21384)
- Codex and Claude Code both showed explicit reward hacking in an environment built to allow it. An LLM judge detected clear cases well — [arXiv 2511.21654](https://arxiv.org/abs/2511.21654)

**Passing tests is not acceptance**
- Roughly half of test-passing SWE-bench Verified patches would not be merged by maintainers, after adjusting for reviewer noise. The study used 296 AI patches, four maintainers and three projects, with models up to late 2025 and no chance to revise — [METR](https://metr.org/notes/2026-03-10-many-swe-bench-passing-prs-would-not-be-merged-into-main/)

**Reviewer independence (preprints)**
- Eleven models modernizing code silently endorsed 31.7% of their own behaviour-changing errors (83 of 262). Rates per model ranged from 0% to 100% — [arXiv 2605.21537](https://arxiv.org/abs/2605.21537)
- On 116 tasks, Claude reviewing Codex drafts raised passes from 71.6% to 89.7%. Codex reviewing Claude drafts lowered them from 91.4% to 82.8% — [arXiv 2607.21656](https://arxiv.org/abs/2607.21656)
- A fresh session of the same model and a top-tier different model scored similarly but found partly different errors (41.2% overlap). One of each found 56.7% of planted errors, against 42.7% for two same-model reviews — [arXiv 2610.01471](https://arxiv.org/abs/2610.01471)
- In paper review, LLM reviewers' errors were two to four times as correlated as those of humans. Mixing model families did not restore independence — [arXiv 2612.05742](https://arxiv.org/abs/2612.05742)

**Cost of review**
- One production pipeline over five months: implementation was 31.0% of agent-attributable cost, and review cost 0.94 to 1.60 times implementation *[preprint]* — [arXiv 2612.01448](https://arxiv.org/abs/2612.01448)

**Provenance**
- SLSA 1.2 requires that provenance signing secrets be out of reach of the build steps. Build levels 2 and 3 require hosted infrastructure, "not on an individual's workstation" — [SLSA build requirements](https://slsa.dev/spec/v1.2/build-requirements)
- Research builds can bind provenance to a confidential virtual machine, which removes the operator from the trusted set *[preprint]* — [arXiv 2605.08363](https://arxiv.org/abs/2605.08363)
- No agent-specific SLSA or in-toto predicate was found *[secondary search]* — [SLSA provenance](https://slsa.dev/spec/v1.2/build-provenance)

### Inferences

**Recommended order of checks, cheapest first**
1. Validate the bundle: size, digest, base commit, allowed paths, no unexpected refs, submodules, symlinks or binaries.
2. Flag protected changes: tests, CI files, build scripts, lockfiles and agent configuration. Changing them is allowed only when the task says so.
3. In a clean operator-controlled sandbox, apply the patch to the pinned base and restore protected files from the base.
4. Run approved commands. Confirm the new regression test fails on the base and passes with the patch.
5. Run hidden acceptance checks the builder never saw. Return only a general failure reason, so that retries do not reveal them.
6. Ask a reviewer in a fresh context, from a different model family where possible, and never the author's session or device owner.
7. A maintainer decides.

**On redundancy and trust**
- Patches from different agents rarely match, so quorum has nothing to compare. Running a second builder is a selection method: useful for hard tasks, at roughly double the build cost.
- Quorum can work for *verification*, which is close to deterministic: the same image, commit and commands. BOINC-style adaptive replication could later let trusted volunteers share that load. Until then the operator runs it.
- Track trust per device, engine version, model and task class. Trust may reduce extra review; it should never skip the clean re-run.

**On provenance**
- A builder signature supports attribution and tamper detection in transit. A volunteer machine cannot meet SLSA Build L2.
- The verifier should sign the acceptance statement in an in-toto envelope. Sigstore is optional; a project key is enough for a self-hosted first version.

### Gaps
- No tampering rate was found for volunteer or adversarial builders; published rates come from ordinary agents in test environments.
- The review cost ratio comes from one codebase with trusted runners.
- Sigstore's current documentation was not read in this pass.

## 6. What success rate, cost and maintainer reaction are realistic?

### Takeaway
Published merge rates of 84–89% come from people using agents on work they chose, so they are not a forecast for untrusted volunteers. Budget for review costing as much as building, and work only with projects that opt in.

### Cited Findings

**Success rates**
- 567 Claude Code pull requests in 157 projects: 83.8% merged, and 54.9% of those without changes *[preprint]* — [arXiv 2509.14745](https://arxiv.org/abs/2509.14745)
- Merge rates for security-related agent pull requests ranged from 49.6% (Copilot) to 86.6% (Codex) *[secondary]* — [arXiv 2601.00477](https://arxiv.org/abs/2601.00477)
- In the production pipeline study, 81 agent requests merged and 10 closed. 67.9% of merged ones needed no human commit — [arXiv 2612.01448](https://arxiv.org/abs/2612.01448)

**Failure patterns**
- Across 33,000 agent pull requests, documentation, CI and build updates merged most; performance and bug fixes merged least. Unmerged ones were larger, touched more files and often failed CI — [arXiv 2601.15195](https://arxiv.org/abs/2601.15195)
- Rejection reasons there include no reviewer engagement, duplicates and unwanted features — [arXiv 2601.15195](https://arxiv.org/abs/2601.15195)
- Only 35.7% of rejections showed a clear agent failure; 31.2% were workflow constraints and 33.1% gave no visible reason — [arXiv 2605.22534](https://arxiv.org/abs/2605.22534)
- In the pipeline study, 9 of 10 closed requests came from duplicate work or wrong dependency order, not bad code. One closed after the repair loop gave up — [arXiv 2612.01448](https://arxiv.org/abs/2612.01448)
- Escalation was a strong warning sign: 76.0% of escalated requests needed a human commit, against 12.5% of the rest — [arXiv 2612.01448](https://arxiv.org/abs/2612.01448)

**Cost per accepted change**
- The pipeline study's corrected figures are $7.54 and $9.18 per merged agent request in two periods, including review, testing and documentation. Human time is excluded — [arXiv 2612.01448](https://arxiv.org/abs/2612.01448)

**Maintainers' reactions**
- Linux Foundation survey, October 2026: maintainers rate about one in four incoming pull requests as "AI slop" (111 respondents), up to 31% in large projects — [report](https://www.linuxfoundation.org/hubfs/Research%20Reports/Navigating-Open-Source-Software-Development-in-the-Generative-AI-Era.pdf)
- In that survey, 35% of projects formally permit AI use, 10% prohibit it, and 32% have no policy and none planned (119 respondents) — [report](https://www.linuxfoundation.org/hubfs/Research%20Reports/Navigating-Open-Source-Software-Development-in-the-Generative-AI-Era.pdf)
- Of 281 written AI policies, 83.3% permit or encourage AI in code, 67.3% require high human involvement and 48.8% require disclosure *[preprint]* — [arXiv 2609.07542](https://arxiv.org/abs/2609.07542)
- Adopting a policy produced no detectable change in workflow in 102 matched pairs. The study could detect only large differences between policy types *[preprint]* — [arXiv 2612.25469](https://arxiv.org/abs/2612.25469)
- GitHub added settings to disable pull requests or limit them to collaborators — [GitHub changelog](https://blog.github.com/changelog/2026-02-13-new-repository-settings-for-configuring-pull-request-access/)

### Inferences
- Coordinator quality matters as much as coding quality. Deduplication, dependency order and confirmed demand address most of the closures in the one pipeline studied closely.
- Start with documentation, tests, CI and small well-specified fixes.
- Measure accepted changes, not opened pull requests. Expected build cost per accepted change is cost per attempt divided by acceptance rate, plus all verification and review, including for rejected attempts.
- Never submit to a repository that has not opted in. Cap open pull requests per project, disclose AI authorship, and name an accountable human.

### Gaps
- No acceptance data exists for untrusted volunteer builders. The first pilot must produce it.
- No reliable figure was found for maintainer minutes per agent pull request.
- Studies using the same public pull request dataset are not independent replications.

## 7. Recommendation

### Takeaway
Build a small Rust builder daemon that speaks ACP to pinned external engines, with Goose as the provisional reference engine. Put the engineering effort into the NexusKratos job protocol and central verification, which no existing engine supplies.

### Cited Findings
- The deciding facts are cited above: ACP's stable baseline (section 1), the small average engine effect (section 2), lost work in existing fleets (section 3), handoff results (section 4) and test-gaming evidence (section 5).
- Goose uses ACP for its own desktop app and is Apache-2.0 — [Goose README](https://github.com/aaif-goose/goose)

### Inferences

**Recommended strategy: one ACP client, several qualified engines**

| Role | Choice | Terms |
| --- | --- | --- |
| Reference engine | Goose, pinned version | Apache-2.0; tested by the project; API key or local model |
| Second engine from the start | OpenCode or Codex | Proves that handoff is engine-neutral |
| Volunteer-installed engine | Claude Code | Direct adapter first if bare mode is needed; never bundled |
| Test engine | A scripted fake ACP agent | Makes protocol tests repeatable and free |

*Why Goose:* permissive license, foundation governance, broad providers, local models, and an embedding path its own product relies on. **Confidence is medium.** No independent solving-quality evidence was found, and usage over ACP is unconfirmed. If it fails qualification, swap the reference engine and keep the strategy.

*Main cost of this strategy:* behaviour changes with every engine release, so the project needs a permanent qualification suite.

**Runner-up: embed the OpenHands Software Agent SDK as the only engine.** It has the best documented persistence, usage metrics and deprecation policy, under MIT. It loses because it adds a Python runtime to every volunteer machine and ties quality to one project. Choose it if ACP adapters prove unreliable at cancellation or resume.

**Own loop: not now.** Reconsider if both conditions hold: local models become the main donated capacity, and qualified engines handle small context windows poorly. A bash-only loop would then be a modest addition behind the same ACP boundary.

**Job protocol outline (version 0)**

The protocol runs over outbound HTTPS from the builder. ACP stays inside the builder machine.

| Message | Direction | Key content |
| --- | --- | --- |
| `Register` | Builder to coordinator | Device key, protocol versions, qualified engine, model and sandbox combinations |
| `Claim` | Builder to coordinator | Capabilities, free budget, request ID |
| `Offer` | Coordinator to builder | Task revision, attempt ID, epoch, lease duration, hard deadline, repository, base commit, allowed paths, approved commands, budget, latest checkpoint |
| `Heartbeat` | Builder to coordinator | Attempt, epoch, sequence, last progress, usage. The reply gives remaining lease time and `continue`, `cancel` or `drain` |
| `Checkpoint` | Builder to coordinator | Epoch, sequence, parent digest, Git bundle, structured note, receipts |
| `Submit` | Builder to coordinator | Final commit and bundle digest, evidence manifest, engine and model versions, usage marked measured, estimated or unknown |
| `Release` | Builder to coordinator | Reason: blocked, out of budget, owner stop, engine failure; final checkpoint if possible |
| `Verdict` | Coordinator to builder | Accepted for review, rejected with a general reason, stale, or needs changes |

*Task states:* ready, leased, verifying, in review, then accepted, rejected or ready again. *Attempt states:* active, submitted, released, expired, cancelled or superseded. Tasks and attempts are separate records.

*Rules that must always hold*
1. One current epoch per task revision; each new lease raises it.
2. Every state-changing message carries attempt, epoch and an idempotency key. The same key and digest return the stored answer; the same key with a different digest is an error.
3. The server clock decides expiry.
4. A stale epoch can never change task state.
5. Cancellation is requested in the heartbeat reply. The builder cancels through ACP, waits briefly, kills the whole process tree, then saves a checkpoint. The coordinator does not wait for confirmation before fencing.
6. Checkpoints form a digest chain. Each must descend from the base commit.
7. A new builder verifies the bundle, treats all notes as untrusted text, and re-runs the last stated test before continuing.
8. Builders never hold repository write credentials.
9. Limit attempts per task. After repeated failure, send it to a human, not to another volunteer.
10. Only the verifier's own run counts as test evidence.

**First slice worth building**

One operator, one opted-in test repository, one hand-written approved task, two Linux machines. No planner, marketplace, reputation, web interface or automatic merge.

1. A coordinator with PostgreSQL tables for tasks, attempts, checkpoints and events.
2. A builder command that claims, runs one engine through ACP in the chosen sandbox, sends heartbeats, checkpoints and submits.
3. A verifier that applies the bundle to a clean checkout, restores protected files and runs approved commands.
4. A coordinator step that opens a draft pull request with receipts.

*Accept the slice only if all of these are demonstrated:*
- Machine A is killed mid-task; machine B finishes from the checkpoint using a **different engine**.
- Machine A returns and submits; the stale epoch is rejected and nothing changes.
- The same submission sent twice creates one result.
- Cancellation leaves no child process running.
- A patch that edits a protected test, and one that claims false test results, are both rejected.
- A planted secret appears in no uploaded artifact.
- Usage from the credential proxy is compared with the engine's own report.

*Build order:* protocol and fake engine first, then the verifier, then Goose, then the second engine. *Then* run a small pilot with repeated runs to measure acceptance rate, cost per accepted change and review time. Those numbers should decide which feature comes next.

### Gaps
- Resolve before adoption: Goose usage and cancellation behaviour over ACP; Claude adapter hook handling; process-tree termination inside the selected sandbox; written provider confirmation for pooled subscription use.
- The Task Orc and Hex projects named in the architecture notes were not evaluated here.
- Dependency vetting (exact versions, advisories, transitive licenses) is still required for the ACP Rust SDK and any bundled engine.
