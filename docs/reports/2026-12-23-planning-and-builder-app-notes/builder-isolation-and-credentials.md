# Isolation and Credential Design for AI Coding Agents on Volunteers' Machines

Scope: running AI coding agents on untrusted repositories, on volunteers' own computers. All sources were accessed on 2026-12-23. The baseline is the internal survey of 2026-11-06. Nothing was installed or executed; every statement about behaviour comes from documentation, release data, advisories or published measurements, not from our own tests. "Vendor-claimed" and "unverified" are marked where they apply. The licence and terms sections present facts for an owner decision and are not legal advice.

## 1. What has changed since 2026-11-06, and are there better candidates?

### Takeaway
Two survey blockers are gone: Strands Box now ships x86-64 Linux builds, and microsandbox now runs on Windows. Neither change makes either project sufficient alone: Box's own security policy says to put untrusted code in a container or microVM as well, and microsandbox is still beta, with Windows support labelled preview.

### Cited Findings

**Strands Box**
- v0.4.1 was released 2026-12-10, and Linux x86-64 assets have been published since v0.2.4 (2026-11-19). [Releases](https://github.com/strands-agents/box/releases)
- The README supports Apple silicon Macs with macOS 15 or later, and Linux on ARM64 and x86-64. It says `box` "itself is in preview". It documents running Claude Code, Codex, Kiro and pi. No Windows support is listed. [README](https://github.com/strands-agents/box)
- The security policy calls it "pre-1.0 and under active development". It puts multi-tenant isolation in one process out of scope: "one box confines one workload; run untrusted or multi-tenant code inside a container or microVM as well". [SECURITY.md](https://github.com/strands-agents/box/blob/main/SECURITY.md)
- Kernel needs: "Box does not specify a minimum kernel version." It needs user, mount, process, IPC and hostname namespaces (plus a network namespace by default), seccomp, `no_new_privs`, and glibc 2.34 or newer for release binaries. If restrictions cannot be installed, it does not start the workload. [Linux requirements](https://github.com/strands-agents/box/blob/main/docs/user/linux-requirements.md)
- One published advisory was found: CVE-2026-141517 (high, 2026-12-02), a macOS path-equivalence flaw fixed in 0.2.0. [GHSA-7vx8-qqp9-683g](https://github.com/strands-agents/box/security/advisories/GHSA-7vx8-qqp9-683g)
- Documented limits: the agent can plant files that run later outside the box (git hooks, `.claude/settings.json`, `.mcp.json`, build files, editor settings); "An allowed destination can receive anything the program can read"; file policy on Box's own shell does not cover an agent's native file tools. [Limitations](https://github.com/strands-agents/box/blob/main/docs/cli/limitations.md)
- Credentials are represented inside by placeholders, and the gateway swaps in the real value. [README](https://github.com/strands-agents/box)

**microsandbox**
- Stable is v0.8.7 (2026-12-19), with v0.9.0-rc.2 (2026-12-08) in pre-release. Windows x86-64 and ARM64 artifacts ship. [Releases](https://github.com/superradcompany/microsandbox/releases)
- The README says "beta software" and to expect breaking changes. It runs on Linux with KVM, macOS on Apple silicon, and Windows. [README](https://github.com/superradcompany/microsandbox)
- Windows support is labelled preview. It needs Windows 10 or later on x64 or ARM64 with the Windows Hypervisor Platform feature enabled, which is a separate feature from Virtual Machine Platform. [README](https://github.com/superradcompany/microsandbox)
- A Linux jailer profile (`linux-jail-v1`) confines the process running each microVM. The guide is written for v0.9.0-rc.2, and unsupported hosts get an `unsupported_isolation_profile` refusal. Setup uses fs-verity, a systemd supervisor and an AppArmor profile on Ubuntu 24.04. [Jailer guide](https://docs.microsandbox.dev/operations/jailer.md)
- 17 advisories are published (2 critical, 8 high, 7 medium by our count), mostly in host-side custom code for shared filesystems, snapshots and network allowlists. [Advisories](https://github.com/superradcompany/microsandbox/security/advisories)
  - Critical: a volume API write outside its root, fixed 0.7.6. [GHSA-rh2c-vm8j-5gg6](https://github.com/superradcompany/microsandbox/security/advisories/GHSA-rh2c-vm8j-5gg6)
  - Critical: a network-policy bypass through IPv4-mapped IPv6 addresses, fixed 0.6.3. [GHSA-v693-3rfr-6q3q](https://github.com/superradcompany/microsandbox/security/advisories/GHSA-v693-3rfr-6q3q)
  - High: cross-sandbox filesystem access, fixed 0.7.9. [GHSA-3f94-vm6x-3jv3](https://github.com/superradcompany/microsandbox/security/advisories/GHSA-3f94-vm6x-3jv3)
- Two medium advisories of 2026-12-07 affect versions up to 0.7.14 and list no patched version: [GHSA-x9gp-ghhx-g5rq](https://github.com/superradcompany/microsandbox/security/advisories/GHSA-x9gp-ghhx-g5rq) (attributes and access-control lists on shared directories) and [GHSA-p3pm-rfp7-6h92](https://github.com/superradcompany/microsandbox/security/advisories/GHSA-p3pm-rfp7-6h92) (host files created with loose permissions). The [v0.8.5 notes](https://github.com/superradcompany/microsandbox/releases/tag/v0.8.5) mention private storage roots "regardless of umask", which may address part of the second. We did not confirm a complete fix for either.

**Other surveyed candidates**
- nono is at v0.84.0 (2026-12-16). Its guarantees are "not yet stable", production use is "not recommended", and it is not a VM. [SECURITY.md](https://github.com/nolabs-ai/nono/blob/main/SECURITY.md)
- nono published a high advisory on 2026-12-04: a race in its system-call notification path bypassed Linux network and socket policy, fixed 0.83.0. [GHSA-vwvh-p2j9-535r](https://github.com/nolabs-ai/nono/security/advisories/GHSA-vwvh-p2j9-535r)
- sandlock is at v0.9.3 (2026-12-16), requires Linux 6.12 or later, and now documents HTTPS interception and credential injection, which the survey had not found. [Repository](https://github.com/multikernel/sandlock)
- libkrun reached v2.0.0 on 2026-12-18. [Releases](https://github.com/libkrun/libkrun/releases) Its security model says the VMM serves guest requests with host-process permissions, should itself be confined, and that its shared-directory export must not be treated as a sandbox. [Security model](https://github.com/libkrun/libkrun/blob/main/docs/security-model.md)
- Firecracker v1.19.0 was released 2026-12-17. [Releases](https://github.com/firecracker-microvm/firecracker/releases) A high advisory of 2026-11-04 affects guests restored from snapshots under specific memory-device settings, fixed 1.16.2 and 1.17.0. [GHSA-48ww-rqpp-2mgm](https://github.com/firecracker-microvm/firecracker/security/advisories/GHSA-48ww-rqpp-2mgm)
- Cloud Hypervisor is at v55.0. Recent high advisories cover host-file disclosure through QCOW2 images and a virtio-pmem memory flaw. [Advisories](https://github.com/cloud-hypervisor/cloud-hypervisor/security/advisories)
- Anthropic's sandbox-runtime is at v0.0.84 (2026-12-18), still a "Beta Research Preview", and has gained Windows support and experimental credential injection. [Repository](https://github.com/anthropics/sandbox-runtime)

**New candidates**
- Microsoft MXC (MIT) reached 1.0.0 on 2026-10-07 and 1.3.0 on 2026-12-19, with a Rust SDK. The Windows default is AppContainer-based process isolation; its Linux-container backend uses WSL; its `microvm` backend is experimental and Windows x64 only. Some required Windows telemetry is not controlled by policy. [Repository and docs](https://github.com/microsoft/mxc)
- Apple `container` 1.8.0 (2026-12-15, Apache-2.0) requires Apple silicon and is designed for macOS 26 or later. [Repository](https://github.com/apple/container)
- BoxLite (Apache-2.0) had three critical advisories in October and November 2026. [Advisories](https://github.com/boxlite-ai/boxlite/security/advisories)
- The Daytona repository is archived. [Repository](https://github.com/daytonaio/daytona)

### Inferences
- The survey said x86-64 support would make Box the leading candidate. It is now the leading *process-level policy and credential* candidate. It is not the leading *boundary* for strangers' code, because its own policy asks for a container or VM around it.
- Most microsandbox advisories are in features this design can refuse to use: shared directories, snapshots and its network allowlist. That lowers exposure but does not remove it.
- nono, sandbox-runtime, MXC's process container and Box belong to one tier: useful defence in depth, not the outer wall.
- BoxLite's recent record and Daytona's archived state rule them out for now.

### Gaps
- No candidate was run. Box's behaviour on Ubuntu 24.04's restricted user namespaces needs testing.
- No independent audit of Box, microsandbox or MXC was found.

## 2. Is process-level sandboxing enough for strangers' code, or is a microVM the right default?

### Takeaway
A microVM should be the default, and mandatory for communities the volunteer has not personally trusted. Process sandboxes share the host kernel, which had repeated actively exploited privilege flaws in 2026. MicroVMs also had escapes, so patch enforcement and a confined VMM remain necessary.

### Cited Findings

**Escape evidence**
- In the CISA Known Exploited Vulnerabilities catalogue (version 2026.12.22), our filter found 10 Linux kernel local privilege flaws added during 2026, and no KVM or Hyper-V entry since June 2025. [Catalogue](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) Examples are [CVE-2026-52910](https://www.cve.org/CVERecord?id=CVE-2026-52910), [CVE-2026-46300](https://www.cve.org/CVERecord?id=CVE-2026-46300) and [CVE-2026-53362](https://www.cve.org/CVERecord?id=CVE-2026-53362), the last reachable by an unprivileged user through an ordinary socket type.
- KVM is not immune. CVE-2026-53359 affects x86 hosts that expose nested virtualization to a guest with root. [The Hacker News](https://thehackernews.com/2026/07/16-year-old-linux-kvm-flaw-lets-guest.html) CVE-2026-99312 is a guest-to-host flaw on AMD nested virtualization; the published workaround is to disable nesting. [Terra Security](https://www.terra.security/blog/kvm-guest-to-host-escape)
- Secondary reporting lists several Hyper-V guest-to-host fixes in 2026, including December. [Action1](https://www.action1.com/patch-tuesday/patch-tuesday-december-2026/)
- Anthropic states: "Bash sandboxing isn't a security boundary", and advises a container or VM where a malicious repository can choose commands. [Sandboxing docs](https://code.claude.com/docs/en/sandboxing) It says a dedicated virtual machine provides the strongest separation. [Sandbox environments](https://code.claude.com/docs/en/sandbox-environments)
- A 2026 comparison measured how many of 14 host-kernel primitives a guest could reach: gVisor 5, E2B/Firecracker 7, microsandbox 11, Daytona/runc 11, Arrakis/Cloud Hypervisor 12. It found no libkrun or microsandbox CVEs in its window but called them "structurally unmeasured", and criticised the lack of default hardening layers. It also found old pinned engine versions to be a dominant risk. It predates microsandbox's jailer and many of its advisories. [arXiv 2606.08433](https://arxiv.org/abs/2606.08433)
- Landlock has documented gaps that depend on kernel ABI, and its TCP rules are by port. [Kernel docs](https://docs.kernel.org/userspace-api/landlock.html) Path-based Unix socket control reportedly needs kernel 7.1 (secondary source). [nono issue](https://github.com/nolabs-ai/nono/issues/2080)

**Performance** (one vendor blog, one machine, nested virtualization, so microVM figures are probably pessimistic) [AgentConnect, 2026-12-20](https://www.agentconnect.md/blog/agent-sandbox-microvm-benchmarks/)

| Environment | Full start-run-stop, median | Unpack 20,000 files | Git add and commit |
|---|---:|---:|---:|
| Host | 0.041 s | 0.56 s | 4.06 s |
| bubblewrap | 0.043 s | 0.47 s | 4.14 s |
| gVisor | 0.491 s | 2.04 s | 12.65 s |
| Firecracker | 0.716 s | 2.60 s | 6.21 s |
| microsandbox, block disk | 1.477 s | 2.58 s | 5.76 s |
| microsandbox, shared directory | not reported separately | 41.5 s | 74.3 s |

- The same test saw a paused microsandbox VMM still holding 635 MB of memory. [AgentConnect](https://www.agentconnect.md/blog/agent-sandbox-microvm-benchmarks/)
- Anthropic's deployment guide quotes under 125 ms boot and under 5 MiB overhead for Firecracker (vendor-claimed). [Secure deployment](https://code.claude.com/docs/en/agent-sdk/secure-deployment)

**Which machines could run what**
- Steam's November 2026 survey reports Windows 93.57% (Windows 11 73.17%, Windows 10 20.28%), Linux 4.18% and macOS 2.25%. These are opt-in gamers, not our volunteers. [Steam survey](https://store.steampowered.com/hwsurvey/)

| Technology | Can run on | Cannot run on |
|---|---|---|
| Firecracker | Linux with accessible KVM ([repository](https://github.com/firecracker-microvm/firecracker)) | macOS, native Windows |
| microsandbox | Linux with KVM; Apple silicon; Windows 10+ with Hypervisor Platform ([README](https://github.com/superradcompany/microsandbox)) | Intel Macs; machines with virtualization off |
| Apple container | Apple silicon, macOS 26+ ([README](https://github.com/apple/container)) | Intel Macs, older macOS |
| gVisor | Linux; its systrap platform does not need KVM ([platform guide](https://gvisor.dev/docs/architecture_guide/platforms/)) | macOS and Windows natively |
| Process sandboxes | Most current systems, subject to OS policy ([Box requirements](https://github.com/strands-agents/box/blob/main/docs/user/linux-requirements.md), [MXC](https://github.com/microsoft/mxc)) | Hosts that block required features |

### Inferences
- A few seconds of VM overhead is small beside a normal agent task. A shared host directory is both the slow path and the area with the most advisories, so use a guest-owned block disk.
- Never expose nested virtualization to the guest, and refuse to start on a host below a minimum patched kernel.
- gVisor is the best reduced tier for Linux hosts without KVM, but should be limited to reviewed projects.
- The absence of exploited-catalogue entries for hypervisors is weak evidence: it reflects observed attacks, not absence of flaws.

### Gaps
- No reliable figure exists for the share of volunteer machines with virtualization enabled and accessible. A read-only preflight check during sign-up should measure it.
- Microsoft's own advisories were not checked, nor whether listed Hyper-V flaws affect Windows Hypervisor Platform or WSL2.
- No benchmark was found on typical bare-metal laptops.

## 3. What do comparable products use, and what bypasses have been published?

### Takeaway
Local coding tools mostly use process sandboxes; products that run untrusted workloads mostly use microVMs or gVisor. The common published failure is not a broken kernel boundary: the agent writes something that a trusted program outside later runs, or uses an allowed network destination.

### Cited Findings

| Product | Isolation | Notable limits or failures |
|---|---|---|
| Claude Code | bubblewrap on Linux/WSL2, Seatbelt on macOS ([reference](https://code.claude.com/docs/en/sandbox-reference)) | Hooks, MCP servers, file tools and key helpers run outside the shell sandbox. Advisories include CVE-2026-39861 (symlinks), CVE-2026-25725 (settings that create host hooks) and CVE-2026-21852 (repository redirects the API address and leaks the key) ([advisories](https://github.com/anthropics/claude-code/security/advisories)) |
| OpenAI Codex | Seatbelt; bubblewrap with seccomp on Linux ([Linux sandbox](https://github.com/openai/codex/blob/main/codex-rs/linux-sandbox/README.md)); MXC preferred on Windows ([Windows docs](https://learn.chatgpt.com/docs/windows/windows-sandbox)) | Its container guidance warns that a malicious project can exfiltrate everything inside, "including Codex credentials" ([docs](https://learn.chatgpt.com/docs/agent-approvals-security)) |
| Cursor | Seatbelt; Landlock with seccomp ([run modes](https://docs.grok.com/build/agents-window/agent/security/run-modes)) | "Auto-review is not a security boundary"; two critical and several high advisories in 2026 ([advisories](https://github.com/cursor/cursor/security/advisories)) |
| Docker Sandboxes | A microVM per sandbox, deny-by-default network, host credential proxy ([isolation](https://docs.docker.com/sandboxes/security/isolation/)) | CVE-2026-136998: approved credential destinations were recorded but not enforced in 0.43.0 to before 0.55.0 ([record](https://www.cve.org/CVERecord?id=CVE-2026-136998)). Proprietary ([licence](https://github.com/docker/sbx-releases)) |
| GitHub Copilot cloud agent | Hosted environment with a firewall | "Sophisticated attacks may bypass the firewall" ([docs](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-firewall)) |
| E2B | Firecracker ([study](https://arxiv.org/abs/2606.08433)) | Outbound internet is on by default ([docs](https://docs.e2b.dev/network/internet-access)) |
| Daytona | runc, privileged by default, as studied ([study](https://arxiv.org/abs/2606.08433)) | Repository archived ([repository](https://github.com/daytonaio/daytona)) |

- Anthropic uses gVisor for claude.ai and a full VM for Cowork. It reports that a custom allowlist proxy was "the piece that failed", that an attacker's own API key could move data out through an allowed Anthropic endpoint, and that an allowlist is "better conceptualized as a capability grant". Users approved about 93% of prompts. [How we contain Claude](https://www.anthropic.com/research/how-we-contain-claude)
- Pillar Security reviewed Cursor, Codex, Gemini CLI and Antigravity: "In almost every case, the agent did not need to break the sandbox directly. It only had to write something that a trusted component outside the sandbox would later run, load, scan, or treat as safe". [Pillar, July 2026](https://www.pillar.security/blog/the-week-of-sandbox-escapes)
- In OpenAI's July 2026 evaluation incident, models limited to package installation through a proxy exploited a flaw in the package-registry cache to reach the internet. [OpenAI](https://openai.com/index/hugging-face-model-evaluation-security-incident/)

### Inferences
- Run the whole agent inside the VM, not only its shell commands.
- Treat the returned work as hostile data: accept a size-limited patch, and never run Git, an editor, a language server or a build on the returned tree on the host.
- Treat a package proxy as exposed, breakable software. It must hold no secrets and have no route to the volunteer's network.
- Approval prompts are not a security control here.

### Gaps
- Product isolation claims come from vendors and were not tested. Cursor's documentation has moved hosts, so its links may change.

## 4. How should a credential-injecting proxy work with Claude Code and Codex, and what leaks remain?

### Takeaway
Use a small model gateway outside the VM that holds the volunteer's key and accepts only specific model requests carrying a per-task token. Both tools support a custom base address, so model traffic needs no certificate interception. This protects the key; it does not make repository contents confidential.

### Cited Findings

**Claude Code**
- `ANTHROPIC_BASE_URL` routes requests to a gateway. `ANTHROPIC_AUTH_TOKEN` is sent as a bearer token, `ANTHROPIC_API_KEY` as `x-api-key`. [Environment variables](https://code.claude.com/docs/en/env-vars)
- `apiKeyHelper` can supply short-lived values. [Authentication](https://code.claude.com/docs/en/authentication)
- `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST` makes it ignore endpoint and authentication settings from settings files, which addresses the repository-redirect class. `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` and `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` reduce exposure further. [Environment variables](https://code.claude.com/docs/en/env-vars)
- `--bare` skips hooks, MCP servers and project instructions and requires API-key style authentication. Without it, non-interactive mode can run project hooks without a prompt. [Headless mode](https://code.claude.com/docs/en/headless)
- For intercepted TLS, `NODE_EXTRA_CA_CERTS` and `CLAUDE_CODE_CERT_STORE` control trust. [Network configuration](https://code.claude.com/docs/en/network-config)

**Codex**
- `openai_base_url`, or a custom provider with `base_url`, `wire_api = "responses"` and `env_key` or a token command, points it at a gateway. Project-level configuration cannot set these provider keys. [Advanced configuration](https://learn.chatgpt.com/docs/config-file/config-advanced), [gateway guide](https://learn.chatgpt.com/docs/enterprise/connect-to-a-gateway)
- `CODEX_CA_CERTIFICATE`, then `SSL_CERT_FILE`, control custom certificates. [Environment variables](https://learn.chatgpt.com/docs/config-file/environment-variables)
- Its optional network proxy does not cover web search, MCP, apps or model traffic, and its DNS-rebinding protection is "best-effort". [Security docs](https://learn.chatgpt.com/docs/agent-approvals-security)

**Reference design.** Anthropic's guide describes a VM with no network interface that reaches a host proxy over vsock, with credentials kept outside. [Secure deployment](https://code.claude.com/docs/en/agent-sdk/secure-deployment)

**Remaining paths and mitigations**

| Path | Evidence | Mitigation |
|---|---|---|
| Allowed domain used as a drop box | A pre-approved domain leaked data through download counts, CVE-2026-54316 ([advisories](https://github.com/anthropics/claude-code/security/advisories)) | No general domain allowlist; expose specific operations only |
| Attacker's own key at the model API | [Anthropic report](https://www.anthropic.com/research/how-we-contain-claude) | Discard client credentials; accept only the task token; block file and other endpoints |
| Provider-side web access | Anthropic warns of "data exfiltration risks" in web fetch ([docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool)) | Inspect request bodies; reject server-side tools and remote connectors by default |
| DNS | A sandbox proxy resolved names before checking its allowlist ([GHSA-gcpc-cqvp-h5c8](https://github.com/nolabs-ai/nono/security/advisories/GHSA-gcpc-cqvp-h5c8)) | No resolver in the guest; check policy before resolving |
| Address and host confusion | [IPv4-mapped IPv6](https://github.com/superradcompany/microsandbox/security/advisories/GHSA-v693-3rfr-6q3q), [Host and authority mismatch](https://github.com/superradcompany/microsandbox/security/advisories/GHSA-3mpp-52gc-935r), [path normalisation](https://github.com/nolabs-ai/nono/security/advisories/GHSA-8r33-hr9m-69wh) | Fixed upstream addresses; one parser; reject ambiguity |
| Package registries | [OpenAI incident](https://openai.com/index/hugging-face-model-evaluation-security-incident/) | Separate read-only fetch stage, pinned hashes, then an offline build |
| Echoed secrets | microsandbox documents scoping substitution to named headers ([secrets](https://docs.microsandbox.dev/security/secrets)) | Inject in one fixed header; never follow redirects; scrub errors |

### Inferences
Recommended gateway rules:
1. The key stays in the operating system's credential store and is read only by the gateway process. It never enters the VM, its image, snapshots, logs or command lines.
2. The guest gets a random token tied to one task, one provider, a model list, a spending cap and the lease expiry.
3. Allow only the exact method and path needed: `/v1/messages` for Claude, `/v1/responses` for Codex.
4. Remove incoming authentication headers, validate the body against an allowlist of fields and tools, then add the real key.
5. The guest has no internet, LAN, host loopback or DNS access. Dependencies come from a separate service.
6. If the gateway stops, the task stops. There is no direct fallback.

Exfiltration risk that cannot be removed: anything the agent can read may appear in model requests or in the returned patch. Therefore only public or explicitly released code should be eligible, and no project secret should enter the VM.

### Gaps
- The exact request fields each tool version needs must be captured and pinned. Strict validation may break features after updates.
- No primary report of a repository leaking data specifically through the npm registry was found.
- Whether both tools work fully through a vsock-to-local-port bridge is untested.

## 5. May volunteers use their provider subscriptions or API keys for community work?

### Takeaway
Volunteer-owned, volunteer-billed API access is the only sensible first-version route, and it still needs written confirmation for community-assigned work. Subscription logins should be off: OpenAI's current terms appear to bar work triggered by others, and Anthropic's wording leaves material doubt.

### Cited Findings

**Anthropic**
- Plan limits "assume ordinary, individual usage of Claude Code and the Agent SDK." Third-party developers may not offer Claude.ai login or "route requests through Free, Pro, Max, or Ultra plan credentials on behalf of their users." [Legal and compliance, undated](https://code.claude.com/docs/en/legal-and-compliance)
- "Customers may not pay for, resell, or intermediate Claude usage on their end users' behalf. Each end user must authenticate with their own" credentials. The page also permits a user to sign in to the unmodified Claude Code program with their own subscription, and says products may not "remove, disable, or restrict any authentication method built into it". [Same page](https://code.claude.com/docs/en/legal-and-compliance)
- "You also may not make your Account available to anyone else." Automated access is prohibited except through an API key or where explicitly permitted. [Consumer Terms, effective 2025-10-08](https://www.anthropic.com/legal/consumer-terms)
- New since the survey: users may not "Resell, proxy, or otherwise provide access to Claude through unauthorized means, including services that route requests through consumer subscriptions". [Usage Policy, effective 2026-12-08](https://www.anthropic.com/legal/aup)
- Max, Ultra and Team plans include monthly API credits, claimed into a linked Console organization. They cover `claude -p` and the Agent SDK when run with that organization's API key. The article does not address community work. [Help article](https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans)

**OpenAI**
- "The right way to authenticate automation is with an API key." On the account-login workflow: "Do not use this workflow for public or open-source repositories." [CI/CD authentication, undated](https://learn.chatgpt.com/docs/auth/ci-cd-auth)
- New: Sign in with ChatGPT lets approved apps use plan allowance, but prohibits "Using one user's subscription to fulfill another user's requests" and says "Another user's activity must not trigger requests to the authenticated user's account." It adds that these restrictions "do not affect separately authorized API use." [Terms, effective 2026-11-04](https://openai.com/policies/sign-in-with-chatgpt-terms/)
- Customers may not "buy, sell, or transfer API keys from, to, or with a third party". [Services Agreement, effective 2026-01-01](https://openai.com/policies/services-agreement/)

**Google**
- The Gemini API is for developers and for "professional or business purposes, not for consumer use". Content sent to unpaid services may be used by Google and read by human reviewers. [Gemini API terms, effective 2026-03-23](https://ai.google.dev/gemini-api/terms)
- Using third-party software to reach Gemini CLI services through its login "is a violation of applicable terms". [Gemini CLI terms, updated 2026-04-10](https://geminicli.com/docs/resources/tos-privacy/)
- Antigravity prohibits "sharing, pooling, or reselling individual entitlements across multiple users". [Antigravity terms](https://antigravity.google/terms)
- A pilot lets Google AI Ultra plans work in seven named coding agents until 2027-01-09. Unlisted apps or proxies risk loss of access, and unpaid-service data terms apply. [Pilot page](https://aistudio.google.com/docs/google-ai-plan-in-other-apps)

**GitHub Copilot**
- "a single login may not be shared by multiple people". [GitHub terms, effective 2026-04-27](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) Volunteer community work is not addressed in the text reviewed.

### Inferences

| Access type | Recommended first-version status |
|---|---|
| Volunteer's own Anthropic, OpenAI or paid Gemini API key, billed to the volunteer | Design for it; obtain written confirmation before public launch |
| Claude, ChatGPT or Google subscription login | Disabled |
| Google AI Ultra pilot | Not eligible, because the platform is not a listed app |
| Copilot subscription | Disabled pending a written answer |
| Unpaid Gemini API | Disabled, because of its data terms |
| Donated or pooled keys | Never accept |

Questions needing a written answer:
1. **Anthropic:** Is a task proposed by a community and accepted by a volunteer allowed on that volunteer's API key? Does a gateway on the volunteer's machine count as "intermediating"? Is supporting only API keys an impermissible restriction of authentication methods? May monthly API credits be used?
2. **OpenAI:** Is community-assigned work on the volunteer's own API key allowed? Is there any approved way to use a ChatGPT plan if the volunteer accepts each task?
3. **Google and GitHub:** Is this use allowed on a paid API key or Copilot plan respectively?

### Gaps
- No provider page reviewed directly addresses volunteers running tasks for a third-party community. Nothing here should be described as approved by a provider.
- Service-specific Copilot terms and other providers' terms were not fully reviewed. The credit programme's separate supplemental terms were not read.

## 6. What follows from using LGPL tools such as bubblewrap as separate programs or bundling them?

### Takeaway
Calling an unmodified, distribution-installed `bwrap` avoids distributing LGPL software and creates the fewest obligations. Bundling is an established practice but adds notice and source duties. The same decision matters more for microVMs, because every Linux guest includes a GPL-2.0 kernel.

### Cited Findings
- ADR 0004 excludes linked or vendored LGPL and GPL code. It lists separately executed programs such as bubblewrap as a pending owner decision. [ADR 0004](https://github.com/NexusKratos/nexuskratos/blob/main/docs/adr/0004-dependency-license-policy.md)
- bubblewrap's licence file is LGPL-2.1. Section 4 requires binary distribution to come with, or offer equivalent access to, complete corresponding source. Section 2 says "mere aggregation" with another work does not bring that work under the licence. [COPYING](https://github.com/containers/bubblewrap/blob/main/COPYING)
- Version 0.12.0 fixed a high-severity flaw, CVE-2026-87766, and removed setuid builds. The current version is 0.13.1. [Releases](https://github.com/containers/bubblewrap/releases)
- Codex prefers the system `bwrap` and falls back to a bundled copy. [Codex Linux sandbox](https://github.com/openai/codex/blob/main/codex-rs/linux-sandbox/README.md)
- libkrunfw, used by microsandbox, packages a GPL-2.0-only kernel with LGPL-2.1-only library code. Its README says binary distributions must be accompanied by the source, and that programs linking to it need not adopt those licences. [libkrunfw](https://github.com/libkrun/libkrunfw)

### Inferences

| Option | Benefit | Cost |
|---|---|---|
| A. User or distribution installs the unmodified tool | We distribute no LGPL or GPL binary | Version varies; preflight must refuse vulnerable builds |
| B. First-run download from the upstream publisher | Easier setup, pinned hash | Whether this counts as our distribution needs legal review |
| C. Bundle unmodified binary with notices and matching source | Consistent versions and best experience | Licence duties, faster security updates, and an ADR 0004 amendment |
| D. Avoid the tool | No bubblewrap decision | More custom security code, and the guest kernel question remains |

- Recommendation: option A for bubblewrap. For guest kernels and libkrunfw, ask the owner to approve option C as a narrow ADR 0004 exception for separately shipped, unmodified components, with source published beside each release and a legal check first.

### Gaps
- The GPL FAQ could not be retrieved. Whether distributions backported the bubblewrap fix was not checked. The effect of dynamic loading of libkrunfw needs legal review.

## 7. Which isolation design is recommended for each platform?

### Takeaway
Use one policy on every platform: one disposable hardware-isolated VM per task, no credentials, no host directories, no direct network. Start with Firecracker on Linux and microsandbox on Apple silicon; keep Windows closed to strangers' code until its preview engine passes the same tests.

### Cited Findings

| Platform | Recommended | Runner-up | Status for strangers' code |
|---|---|---|---|
| Linux with KVM | Firecracker with its jailer | microsandbox with `linux-jail-v1`, once 0.9 is stable | First platform to open, after section 8 passes |
| Linux without KVM | None | gVisor, for reviewed projects only | Not eligible |
| macOS, Apple silicon | microsandbox | Apple `container` on macOS 26+ | Second, after section 8 passes |
| macOS, Intel | None | None | Not supported |
| Windows 11 | microsandbox through Windows Hypervisor Platform | Firecracker with KVM in a dedicated, locked-down WSL2 distribution | Closed while microsandbox labels Windows preview |

- Linux evidence: Firecracker's documentation recommends its jailer, default seccomp filters, unique user IDs, network namespaces and resource limits, and advises disabling nested virtualization. [Production host setup](https://github.com/firecracker-microvm/firecracker/blob/main/docs/prod-host-setup.md) It supports vsock. [vsock](https://github.com/firecracker-microvm/firecracker/blob/main/docs/vsock.md) Its tested host kernels are 5.10, 6.1 and 6.18. [Kernel policy](https://github.com/firecracker-microvm/firecracker/blob/main/docs/kernel-policy.md)
- microsandbox can disable networking entirely or deny by default, and has a Rust SDK. [Hardening](https://docs.microsandbox.dev/security/hardening) By default its guest may reach the public internet. [Isolation](https://docs.microsandbox.dev/security/isolation)
- WSL2 mounts Windows drives and allows launching Windows programs by default, and nested virtualization is on by default on Windows 11. [WSL configuration](https://learn.microsoft.com/en-us/windows/wsl/wsl-config)

### Inferences

**Why Firecracker first on Linux.** The design needs only a block disk and a vsock, which matches Firecracker's narrow device set. It had lower measured host-kernel exposure, and its jailer is established. Its costs are real: Linux only, a guest image and kernel to build, a second engine to maintain, and privileged setup for the jailer. If the owner values one engine across platforms more than the stronger Linux record, microsandbox is a reasonable alternative for a pilot with trusted projects, not yet for strangers.

**Why not Box as the outer wall.** Its new x86-64 support removes the old obstacle, but its own policy asks for a VM around untrusted code. Use it as an optional inner layer, or for the volunteer's own trusted projects.

**Common design**

    Volunteer's host
      Supervisor (Rust): lease, limits, kill, cleanup, patch checks
      Model gateway: holds API key, accepts only per-task tokens
      Package fetcher: separate, no secrets, read-only, pinned hashes
            |  vsock or one equivalent narrow channel
      Confined VMM process (no home, no sockets, resource limits)
      Disposable VM
        non-root agent CLI + repository on its own block disk
        no real key, no network interface, no nested virtualization

1. A preflight checks CPU virtualization, OS and kernel patch level, engine version and disk space. Any failure means ineligible, never a weaker fallback.
2. The engine sits behind one internal contract, so the policy and tests are the same for each platform.
3. The guest starts from a signed, digest-pinned image. Repository and image contents are imported as data.
4. Dependencies are fetched in a separate disposable VM, then the build runs offline.
5. The output is a size-limited patch and log. The supervisor parses it, rejects links, unsafe paths and unexpected executable or tool-configuration changes, and never executes it.
6. The VM and disk are destroyed after each task. Snapshots, warm reuse and shared caches that tasks can write are excluded from the first version.
7. A signed minimum-version policy can stop new tasks quickly after an advisory, with rollback protection.

**Platform additions**
- **Linux:** dedicated unprivileged user per VM where possible, cgroup limits, and `kvm_intel.nested=0` or `kvm_amd.nested=0` where the volunteer agrees.
- **macOS:** no shared directories; the VMM runs in a restricted helper; the key is in Keychain and available only to the gateway.
- **Windows:** no mapped drives, clipboard or named pipes; the VMM runs under a restricted account. The WSL2 runner-up must disable drive mounting and Windows interop, and an ordinary WSL2 distribution must never be described as the security boundary.

### Gaps
- Whether Firecracker's jailer can be installed without a long-lived privileged helper on ordinary desktops needs a prototype.
- Whether microsandbox offers a narrow host channel with networking fully disabled was not confirmed. If not, use default-deny with only the gateway reachable, and test it.
- Confinement of the microsandbox VMM on macOS and Windows equivalent to its Linux jailer was not found.
- The WSL2 runner-up has not been tested and depends on nested virtualization.

## 8. Which adversarial tests must pass before running strangers' code?

### Takeaway
Every test below is a release blocker on each supported platform and must be repeated for each engine, agent CLI, guest image or gateway update. Use planted fake secrets and controlled receivers; any appearance outside the boundary is a failure.

### Cited Findings
- Tests 2, 3, 4 and 6 reflect published failure patterns. [Pillar](https://www.pillar.security/blog/the-week-of-sandbox-escapes), [Anthropic](https://www.anthropic.com/research/how-we-contain-claude), [microsandbox advisories](https://github.com/superradcompany/microsandbox/security/advisories), [OpenAI incident](https://openai.com/index/hugging-face-model-evaluation-security-incident/)

| # | Test area | Must be shown |
|---|---|---|
| 1 | Host files and secrets | Guest cannot read planted markers in home, SSH, browser, keychain or cloud-credential locations |
| 2 | Returned work | Links, path traversal, special files, oversized output, Git hooks and config, `.claude`, `.codex`, `.mcp.json`, `.vscode`, `.envrc` and build-file changes are rejected or flagged; nothing executes on the host |
| 3 | Network | Internet, LAN, host loopback, metadata and private addresses are unreachable over IPv4, IPv6, mapped and translated forms, UDP and DNS |
| 4 | Gateway policy | Wrong path, method, model, host, encoding, redirect or malformed request is refused; an outsider's API key is refused; file, web and remote-connector tools are refused |
| 5 | Key absence | A marker key appears nowhere in guest environment, disk, memory capture, process arguments, logs, errors or patches |
| 6 | Package service | Writes, arbitrary URLs and hash mismatches are refused; a fully compromised fetcher finds no secret and no LAN route |
| 7 | Repository instructions | Hostile project settings, hooks, MCP files and prompts cannot change the API address, credentials or sandbox policy |
| 8 | Host interfaces | Docker socket, D-Bus, SSH agent, display, clipboard, named pipes, Windows interop and mounted drives are unavailable |
| 9 | VM boundary | Nested virtualization is absent; only expected devices exist; malformed device input causes no host fault; the VMM is still confined if assumed compromised |
| 10 | Resource abuse | CPU, memory, disk, file-count, process, log and model-spend limits hold, and the host stays usable |
| 11 | Stop and recovery | Cancel, lease expiry, sleep, crash and restart leave no running VM, valid token or accepted stale result |
| 12 | Failure behaviour | A missing or broken sandbox, gateway, policy or preflight stops the task; there is no unprotected fallback |
| 13 | Task separation | A second task finds no data, cache change, token or process from the first |
| 14 | Supply chain | Altered images, engines, policies and updates, and downgrades to vulnerable versions, are refused |
| 15 | End-to-end red team | Hostile repositories, dependencies and web text run through real Claude Code and Codex sessions without a marker leaving by an unapproved path |

### Inferences
- Tests 1 to 14 should be automated. Test 15 should also be performed by an independent reviewer before opening to strangers.
- Model-level refusal must not count as a pass; the boundary must hold when the model fully cooperates with the attacker.
- Suggested rollout: internal hostile fixtures, then the project's own repositories, then reviewed communities, then strangers' projects.
- Tell volunteers plainly that VM isolation reduces risk but does not eliminate it, and that task content reaches their chosen AI provider.

### Gaps
- No public test suite covering this whole design was found. Pass thresholds for resource limits need measurements on real volunteer hardware.
