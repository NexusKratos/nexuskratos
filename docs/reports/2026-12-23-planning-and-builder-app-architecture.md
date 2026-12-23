# Build the builder loop first, then planning

Date: 2026-12-23. Status: research report with proposals. It approves nothing and does not edit the plan.

**Recommendation.** Build one small, complete work loop first. A builder on a Linux machine takes one hand-written task, does it inside a disposable virtual machine, and returns a patch that a central service re-tests. Then build the planning app as a web workspace where people approve a design and publish tasks into that loop. Both apps share one coordinator, the central service that records who is doing what. Keep the proposed Rust and PostgreSQL design. Change the isolation, the always-open local web page, the way AI tools connect, and the task order.

**The finding with the largest effect on the product is about who can volunteer.** Current provider terms point to volunteers using their own API keys, not their monthly Claude or ChatGPT subscriptions. An API key is a paid, pay-per-use credential. Even that route needs written confirmation from the providers for community work.

**How to read the evidence.** We installed and ran nothing. "Measured" means somebody else published a measurement. "Vendor claim" means the maker says so. "Judgement" means our own reasoning. Where the research notes disagreed, the [verification note](2026-12-23-planning-and-builder-app-notes/coordinator-verification.md) decided.

## Provider terms decide who can volunteer

The wording below was re-read at the source on 2026-12-23.

- **OpenAI** says "The right way to authenticate automation is with an API key". Of the account-login method, it says "Do not use this workflow for public or open-source repositories" ([OpenAI](https://learn.chatgpt.com/docs/auth/ci-cd-auth)).
- **Anthropic** says plan limits "assume ordinary, individual usage". Outside developers may not route requests through users' subscription credentials ([Anthropic](https://code.claude.com/docs/en/legal-and-compliance)).
- **Anthropic also sets conditions for platforms that run Claude Code.** They must keep the program unmodified, leave every sign-in method available, and not pay for, resell or act as a go-between for usage ([same page](https://code.claude.com/docs/en/legal-and-compliance)). An "API keys only" rule may conflict with the sign-in condition.

No provider page we read addresses volunteers doing tasks for a community. **Nothing here is approved by a provider.**

So people who hold only a subscription cannot take part at first. We have no figure for how many that excludes. The options are:

| Option | Who it suits | Main limit |
| --- | --- | --- |
| **Volunteer's own API key** (recommended first) | People who accept pay-per-use billing | Real cost to them; needs written confirmation |
| **Local open models** (recommended second) | People with a strong graphics card | No provider terms, but smaller tasks and weaker evidence |
| **Operator-funded capacity** | Projects or sponsors who pay for work | You carry the cost; Anthropic's "not pay for" condition must be cleared before using Claude Code this way |
| Subscription login | Most casual users | Keep off unless a provider agrees in writing |
| Shared or donated keys | Nobody | Never accept; OpenAI bars [transferring keys](https://openai.com/policies/services-agreement/) |

On cost, one published project measured **$7.54 and $9.18 per merged change** in two periods, without human time. Review cost 0.94 to 1.60 times as much as writing the code ([study](https://arxiv.org/abs/2612.01448)). That is one project with trusted machines, so it is not a forecast.

Local models look usable for small tasks. Scores for models such as [Qwen3.6-27B](https://huggingface.co/Qwen/Qwen3.6-27B) are vendor claims, and we found no independent scores on home hardware.

## How the two apps fit together

~~~mermaid
flowchart LR
  P["Planning app: design, review, approve"] -->|"published tasks"| C["Coordinator: tasks, leases, records"]
  B["Builder app on a volunteer's machine"] -->|"asks for work, returns a patch"| C
  B --> G["Key gateway: holds the volunteer's API key"]
  B --> V["Disposable virtual machine: AI tool and code"]
  V -->|"model requests only"| G
  G --> M["AI provider or local model"]
  C --> T["Central verifier: re-runs the tests"]
  T -->|"draft pull request"| R["Project repository"]
~~~

The builder only makes outgoing connections. It never holds permission to write to a project's repository. A "lease" is a time-limited claim on a task. Each new lease gets a higher number, so a machine that wakes up late cannot overwrite newer work.

The planning app and coordinator start as one service with one database. The seven subsystems in the [orchestration proposal](../architecture/2026-12-16-distributed-orchestration-and-ops.md) stay as modules, not separate servers.

## App 1: the architecture and planning app

### Recommended design

**Build a guided decision workspace, not a document generator or a chat window.** The owner answers a few questions. The app keeps facts, assumptions and open questions visibly separate. The result is a structured record of parts, connections, decisions and risks.

There are two human decisions: approve the architecture, then publish the task list. Ordinary code checks the rules, such as "every requirement has a test" and "no task waits on itself". AI may ask, draft and criticise, but never opens a gate.

The evidence supports a light process:

- **Long specifications are unproven.** A study of about 88,000 pull requests found no defect reduction from specifications ([ESEM 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.84)). Most of those "specifications" were issue and ticket links, so dedicated planning tools remain untested.
- **More AI reviewers do not mean more certainty.** Nine AI judges gave about two independent votes' worth of information ([study](https://arxiv.org/abs/2605.29800)). That study covered language tasks, so applying it to architecture is inference. Use two separate reviews to find different problems, never as a vote.
- **Checking file scope before work starts helps, at a price.** Integration success rose from 65.6% to 96.7%, but 96.7% of runs then happened one after another ([study](https://arxiv.org/abs/2608.00947)). It used only 30 feature pairs, and a finer-grained version did worse. Begin with whole files or folders.

Each task should therefore state its outcome, allowed files, required tests, and the interfaces it needs or provides. It also needs a clear way to ask for one more file, or strict limits will block honest work.

**Storage.** The database holds drafts, reviews, approvals and live task state. Each approved revision is frozen and given a digest, a short fingerprint that changes if anything changes. A readable copy goes to Git. Edits to that copy return as a new draft, never as a silent change.

**Technology.** Keep one Rust service, PostgreSQL (the database) and a React web interface. The reason for Rust is shared code with the builder, not speed. [Published comparisons](https://evilmartians.com/chronicles/type-errors-cost-our-coding-agents-under-one-percent-of-their-time) show no clear language winner for AI-written code.

Drop Redis from the earlier proposal. Current versions use [licences outside the project's policy](https://github.com/redis/redis/blob/unstable/LICENSE.txt), and the expected load does not need it. That PostgreSQL can serve 10,000 builders is **arithmetic from published figures, not a test**.

### Runner-up, and what would change the choice

**Runner-up on technology:** a TypeScript service with the builder still in Rust. Choose it if a small side-by-side trial shows Rust costs clearly more to build, review or change.

**Runner-up on product:** adopt a light existing tool such as [OpenSpec](https://github.com/Fission-AI/OpenSpec) (MIT licence) and add only approvals and task publishing. Choose it if the guided workspace adds time without better results (our judgement). Nontechnical owners would lose most.

### Smallest useful first version

One project, one repository and two roles, which one person may hold where policy allows. It includes the guided brief, one architecture view, decisions, both approval gates, a task table with a simple graph, and import and export. Two reviews can be entered by hand. **Everything works with no AI connected.**

It works when these checks pass:

1. Deliberately broken plans are rejected with a clear reason. Examples are a loop, a missing test and overlapping files.
2. Any edit after approval creates a new revision, and the old approval does not carry over.
3. Reviewers cannot see each other's findings until both have submitted.
4. An approved plan can be rebuilt from its exported copy with the same digest.
5. A published task runs through the builder loop without retyping.
6. Owners can explain in their own words what they approved.
7. Results on a few real projects are compared with a light tool.

**Confidence:** high on two human gates and rule-based checks. Medium on Rust. Low on whether nontechnical owners will find the screens clear, because nobody has tested them.

Details: [product notes](2026-12-23-planning-and-builder-app-notes/planning-product-landscape.md) and [technology notes](2026-12-23-planning-and-builder-app-notes/planning-technical-stack.md).

## App 2: the builder app

### Recommended design

**Build one small background program in Rust, running under the volunteer's own account.** It has a complete command line and a graphical page that opens only when asked. It has five parts.

**1. Control: no permanently open local web page.** That design has failed badly elsewhere. [OpenCode](https://github.com/advisories/GHSA-vxw4-wv6m-9hhh) ran a local web server that let websites run commands on the user's computer. [Tailscale's Windows program](https://tailscale.com/blog/windows-security-vulnerabilities) could be redirected by a malicious site.

Use a private local socket instead, a channel that web pages cannot reach. A command opens the graphical page with a one-time code, and the page closes itself when idle. The hosted website may ask a device to do less, never more.

**2. Isolation: a disposable virtual machine for each task.** A virtual machine is a separate computer simulated in software. Lighter sandboxes share the core of the volunteer's operating system. In 2026 a public US government list added [10 Linux flaws of the kind that break that sharing](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), by our count. Virtual machines have had escapes too, so updates still matter. The machine gets no volunteer folders, no real key and no general internet access. It is destroyed after the task.

**3. Key gateway.** A small program outside the virtual machine holds the volunteer's API key. The AI tool inside gets a temporary token for one task. The gateway accepts only the needed model requests and counts usage. This protects the key. It does **not** keep the code secret, because the model must read the code. Only public or deliberately released code should be eligible.

**4. AI tools through one common connection.** An "engine" is the program that lets a model read, edit and test code. Use the [Agent Client Protocol](https://agentclientprotocol.com/llms-full.txt), an open standard for running engines, and do not write our own. In [one study](https://arxiv.org/abs/2610.04433), where the difference could be bounded, swapping engines changed pass rates by no more than 2 to 5 points. Particular engine and model pairs differed by 8 to 14 points. Approve pairs, not engines.

**5. Handover and checking.** Save progress as Git commits plus a short structured note, so another machine can continue. In one study, such context cut the text the next AI had to read by [42 to 63%](https://arxiv.org/abs/2606.02875). The gain in solved tasks was smaller and varied by model.

The coordinator then applies the patch to a clean copy and runs the tests itself. The builder's own claim never counts. Passing tests is not enough either: maintainers would reject [about half of test-passing patches](https://metr.org/notes/2026-03-10-many-swe-bench-passing-prs-would-not-be-merged-into-main/) in one review of 296. A person still decides.

### Runner-up, and what would change the choice

**Form:** a desktop app built with Tauri, a toolkit for small desktop programs, using the same background program. Choose it if the launch audience is nontechnical, or if test users fail at the command line. The on-demand page can move into it later.

**Engine:** the [OpenHands kit](https://github.com/OpenHands/software-agent-sdk) (MIT). Choose it if the common protocol proves unreliable at cancelling or resuming. It adds Python to every volunteer's machine.

**Isolation:** microsandbox on every platform. Choose it if one engine to maintain matters more than Firecracker's stronger record on Linux, and only after it passes the same tests.

### Smallest useful first version

The first *slice* proves the loop, with no strangers involved. It uses one operator, one opted-in test repository, one hand-written task and two Linux machines. It works when all of these are shown:

1. Machine A is killed mid-task, and machine B finishes from the saved progress with a different engine.
2. Machine A comes back late, and its work is refused.
3. Sending the same result twice creates one result.
4. "Stop now" leaves no process running.
5. A patch that edits a protected test is rejected, and so is one with false test claims.
6. A planted fake secret appears in no uploaded file.
7. The gateway's usage count is compared with the engine's own report.

The first *volunteer version* adds pairing, project approval, limits, a safe practice task, an activity log and verified updates. It covers Linux on ordinary 64-bit PCs, with one task at a time. Before strangers' code runs, it must also pass:

- all 15 hostile tests in the [isolation notes](2026-12-23-planning-and-builder-app-notes/builder-isolation-and-credentials.md);
- a check that no web page can reach the builder's controls;
- refusal of a tampered or outdated update;
- a trial where five newcomers pair, approve a project and stop it without help.

**Confidence:** high on the background program, no permanent web page, central re-testing, and virtual machines for strangers' code. Medium on Goose and Firecracker, which are untried here. We found no acceptance rates for untrusted volunteers, so the pilot must measure them. One close precedent, Bernstein, [dropped its donated-capacity network](https://github.com/sipyourdrink-ltd/bernstein/issues/3863) as out of scope. That is a caution about scope, not proof of low demand.

Details: [execution notes](2026-12-23-planning-and-builder-app-notes/builder-execution-and-protocol.md) and [form and distribution notes](2026-12-23-planning-and-builder-app-notes/builder-form-and-distribution.md).

## Six conflicts in the research, resolved

### 1. AI in planning before any builder exists

**The builder loop comes first, then manual planning, then AI drafting.** When drafting arrives, the operator runs one copy of the builder beside the planning app, with the operator's own key. It runs text-only jobs, with no repository code. This is the first version's "one optional model connection".

Drafts and reviews use the same job record as coding tasks from the start, so volunteers' builders can claim them later. Only the machine doing the work changes. The planning service never holds a provider key. Without volunteers, an installation keeps working this way, or fully by hand.

### 2. Which platform comes second

The notes answered two different questions. "Trusted" here means the volunteer owns the project or personally vouches for it, and confirms that on the device.

| Platform | Volunteer's own or trusted projects | Strangers' projects |
| --- | --- | --- |
| Linux with virtualization | First | First, after all hostile tests pass |
| Linux without virtualization | Later, with a reduced sandbox | No |
| WSL2 (Linux inside Windows) | Second, as a labelled preview | **No.** Ordinary WSL2 is never the security boundary |
| Mac with Apple silicon | Third | Second to open, after the same tests |
| Native Windows | After its engine leaves preview | Closed until then |

WSL2 can also stop when idle. Microsoft says background services ["will NOT keep your WSL instance alive"](https://learn.microsoft.com/en-us/windows/wsl/systemd). Sandbox behaviour inside WSL2 is also untested. Waiting on Windows has a cost: in 2025, 49.5% of surveyed developers used Windows at work ([Stack Overflow](https://survey.stackoverflow.co/2025/technology); answers overlap).

### 3. Which virtual machine engine

**Before strangers' code runs on Linux, use Firecracker.** It has a narrow design and an established extra layer of confinement. In [one comparison](https://arxiv.org/abs/2606.08433), it exposed 7 of 14 sensitive host functions, against 11 for microsandbox. Reachable does not mean exploitable, and the study predates microsandbox's newer protections.

**For the very first slice, use microsandbox on Linux.** This is our judgement. It needs less assembly, it is a real virtual machine, and Macs will need it anyway. The only code is the operator's own test repository. Share no host folders, and block all network access except the gateway. If that narrow connection cannot be shown to work, go straight to Firecracker. Keep it behind one internal interface, so the swap does not touch the rest.

**One research note is outdated.** It says no permissively licensed Windows candidate exists. [microsandbox](https://github.com/superradcompany/microsandbox/releases) now ships Windows builds, but its makers label Windows a preview and the whole project beta. It has 17 published security advisories. A candidate exists, but not a qualified one.

### 4. Goose, or the gateway design for Claude Code and Codex

These are two layers, not two choices. Goose is an engine. The gateway guards the key for any engine.

**Keep [Goose](https://github.com/aaif-goose/goose) as the provisional reference engine.** It is Apache-2.0, supports many providers and local models, and uses the common protocol for its own desktop app. The gateway research covered only Claude Code and Codex, so the first test must show Goose working through the gateway, reporting usage and stopping cleanly.

**Make Codex the second engine.** It is also Apache-2.0, and its [gateway settings are documented](https://learn.chatgpt.com/docs/enterprise/connect-to-a-gateway). If Goose fails, Codex moves up and the design stays. Claude Code comes later. The volunteer installs it, we never bundle it, and it waits for Anthropic's answer.

### 5. The local page

The on-demand design wins, and plan text that assumes a permanent page should change. Pause and stop must work without the page, the network or the coordinator.

### 6. What to build first overall

The builder loop, because it carries the risks that could sink the product. Without it, a planning app publishes tasks that nothing can run. The [current decision record](../adr/0003-platform-planning-boundaries.md) also rejects starting with the interface.

## One build order across both apps

Task numbers refer to the [implementation plan](../plans/2026-11-04-platform-implementation.md). "Part" means only the piece this step needs.

1. **Ask and test.** Send the provider questions. Try Goose through the gateway, microsandbox with a single narrow connection, and process shutdown. *T31, T01, part of T26.*
2. **Fix the two contracts.** One is the builder's messages, which may evolve. The other is the stored plan format, which must stay readable for years. Include the task format and its checker. *T02.*
3. **Prove the loop.** Start with a fake engine, then the verifier, then Goose, then Codex. *Parts of T03 to T10 and T20.*
4. **Build manual planning.** Its published tasks feed the working loop. *T11 with the core of T33.*
5. **Add AI drafting and two separate reviews,** using the operator's builder. *Rest of T11, small part of T27.*
6. **Harden the Linux builder for outsiders.** Add Firecracker, the hostile tests, pairing, the on-demand page and signed releases. *Rest of T08, T15 and T23 merged, Linux parts of T18 and T25.*
7. **Run a small volunteer pilot.** Use reviewed projects first, then strangers' projects. Measure accepted changes, cost and review time. *Early part of T19.*
8. **Expand on evidence.** Add platforms, more communities, more repositories and the marketplace. *The rest.*

### Proposed changes to plan tasks

| Task | Proposal | Reason |
| --- | --- | --- |
| T01, T31 | **Change:** put the Goose, gateway, virtual machine and written provider answers first | These can overturn the design |
| T02 | **Change:** two contracts; add scope requests and interfaces between tasks | File separation alone misses clashes |
| T04 | **Change:** remove its dependency on T30; add a 10,000-builder load test | Simple rules can schedule the first loop |
| T08 | **Change:** virtual machine as the outer wall; separate "trusted" from "strangers" approval | Light sandboxes are not enough |
| T09 | **Change:** one common connection with tested engine profiles; API keys only | Replaces two custom adapters |
| T10, T20 | **Change:** move the clean re-test forward; keep basic scans | Builder claims are not evidence |
| T11, T33 | **Merge** their core: revisions, two gates, task list | One useful first version |
| T15, T23 | **Merge** into one Linux journey; page opens on demand | Same user journey; safer page |
| T18, T25 | **Split:** move Linux testing and signing ahead of T17 | Outsiders need verified software early |
| T27 | **Change and postpone:** two reviews now, reviewer pool later | More similar reviewers add little |
| T32 | **Postpone** the knowledge pack | General context files [did not usually help and cost over 20% more](https://arxiv.org/abs/2602.11988) in coding tests; using that here is inference |
| T30, T35 | **Postpone** the Task Orc comparison | It was not evaluated here, and the loop does not need it |
| T12, T13, T14, T16, T17, T22, T24, T28, T29 | **Postpone** until the pilot; T14 keeps only pause and cancel early | They assume the loop already works |
| T34 | **Postpone** the full version; keep dependency scanning in T20 | Breadth before the loop adds delay |

Several moves break dependencies in the current graph, so they need a revised plan. Postponing changes the order, not the scope.

## What the November survey got right, and what changed

The [2026-11-06 survey](2026-11-06-open-source-building-blocks.md) still holds on its own lease table, a small memory module and most licence exclusions. These points are superseded:

| November position | Now |
| --- | --- |
| Strands Box has no build for ordinary Linux PCs; it leads if one appears | It [ships one](https://github.com/strands-agents/box/releases). But its [own policy](https://github.com/strands-agents/box/blob/main/SECURITY.md) asks for a container or virtual machine around untrusted code, so it is an inner layer only |
| microsandbox runs on Linux and Mac only | Windows builds ship, as a preview |
| A light sandbox is the default; virtual machines are optional | Virtual machine by default, required for strangers' code |
| The common engine protocol is a "possible future" option | Use it now; resume, cancel and cost updates are [stable](https://agentclientprotocol.com/updates), but detailed token counts are still a draft |
| No open project combines an AI-drafted plan, editing and a publish gate | Several now come closer; check again before repeating the claim |

## What was not verified

- No tool, engine, sandbox or app was run. Every compatibility statement needs a test.
- Many studies were read only as abstracts, and many may not be peer reviewed. The notes mark which.
- We did not confirm Goose's usage reporting, its use of a custom gateway, or full process shutdown.
- We did not confirm that microsandbox can block all networking except one narrow channel, or that two December advisories are fully fixed. We found no independent audit.
- We do not know how many volunteers have API keys, suitable hardware or virtualization switched on.
- The licence and provider sections are not legal advice. Full dependency checks are still needed under the [licence policy](../adr/0004-dependency-license-policy.md).
- Task Orc and Hex were not evaluated.

## Decisions only the owner can make

1. **Who is the launch audience?** Recommend technical volunteers on Linux who have their own API key or a capable local model. They fit the terms and the strongest isolation. Nontechnical volunteers would put the desktop app, signing costs and the subscription problem first.

2. **Will you send written questions to providers now?** Recommend yes, before engine work. The answers could change who can join.
   - *Ask Anthropic:* May a volunteer use their own API key for a community's task? Does a gateway on their own machine count as acting as a go-between? Does supporting only API keys break the sign-in condition? May monthly API credits be used? May an operator fund this work?
   - *Ask OpenAI:* Is community work on the volunteer's own key allowed? Is any subscription route permitted if the volunteer accepts each task?
   - *Ask Google and GitHub:* Is this use allowed on a paid API key or a Copilot plan?

3. **Will you allow GPL and LGPL software shipped as separate, unmodified parts?** The current policy leaves this open. It now matters more, because **every Linux virtual machine image contains a GPL-2.0 kernel**, the core of Linux. Recommend a narrow exception for unmodified guest kernels and their packaging, with source published beside each release and a legal check first. For bubblewrap, a separate LGPL sandbox tool, use only the copy the volunteer's system provides. Without the kernel exception, we cannot ship the recommended isolation ourselves.

4. **Who holds the signing keys, and which legal entity signs releases?** Recommend at least two trusted people, with both needed to change the master keys, and those keys kept offline. One stolen update key could reach every volunteer's machine. Until this exists, the builder should announce updates and never install them unattended. Choose the entity early, because it affects Apple and Windows signing options.

5. **Do you accept the new build order and the postponed tasks?** Recommend yes, followed by a revised plan for your approval. It tests the riskiest assumptions first.

6. **Who pays for AI drafting, reviews and central checks at the start?** Recommend that the operator does, with a fixed spending limit and a published queue. Central checks cannot be handed to untrusted builders, and review can cost as much as the coding itself.
