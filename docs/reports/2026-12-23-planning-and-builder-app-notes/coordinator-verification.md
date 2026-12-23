# Coordinator checks on researcher claims

Independent re-checks at the original source, 2026-12-23.

| Claim | Result | Source |
| --- | --- | --- |
| OpenCode ran an unauthenticated local HTTP server that any website could use to run commands (CVE-2026-22812) | Confirmed. Fixed in 1.0.216. CVSS 8.8 | NVD API record |
| Tailscale's Windows client could be taken over by a website through DNS rebinding (CVE-2022-41924) | Confirmed. Fixed in 1.32.3. CVSS 9.6 | NVD API record |
| Notepad++ updater did not verify downloads before 8.8.9 (CVE-2025-15556) | Confirmed | NVD API record |
| WSL: "systemd services will NOT keep your WSL instance alive" | Confirmed, quoted verbatim | https://learn.microsoft.com/en-us/windows/wsl/systemd |
| cargo-dist is active, latest 0.34.0 | Confirmed, published 2026-11-02 | GitHub releases API |
| Device-code phishing up more than 37 times | Not confirmed: the page refused access. Attribute it as reported | BleepingComputer |
| Stack Overflow 2025 professional-use OS shares (Windows 49.5%, macOS 32.9%, Ubuntu 27.7%, WSL 16.8%, other Linux 16.7%, Debian 10.4%; n = 31,569) | Confirmed at the primary source; multiple answers allowed, so shares overlap | https://survey.stackoverflow.co/2025/technology |
| Claim Plane: pre-write scope checks raised integration success from 65.6% to 96.7% and pair success from 23.3% to 50.0% | Confirmed from the abstract. 96.7% of executions were serialized, 30 feature pairs. The more selective dynamic variant was worse: pair pass fell to 22.2% and 46 of 90 runs were blocked. Authors claim no speedup | arXiv:2608.00947 |
| Nine Judges: about two effective votes | Confirmed from the abstract. Scope: natural-language-inference and preference tasks, not architecture review; transfer is an inference. The best single judge matched or beat the panel | arXiv:2605.29800 |
| ESEM 2026: specs did not reduce defects in about 88,000 pull requests | Confirmed. "Specs" were mostly issue and ticket links; spec-driven tools themselves remain untested | doi:10.4230/LIPIcs.ESEM.2026.84 |
| Spec Kit v1.5.1, Backlog.md v2.0.5, OpenSpec v2.4.2 (MIT); Symphony v0.0.3 (Apache-2.0); xyflow (MIT) | Confirmed licenses and releases | GitHub API |
| Redis 8 and later is RSALv2 / SSPLv1 / AGPLv3 only | Confirmed in the license file; 7.2 and earlier stay BSD | redis/redis LICENSE.txt |
| openapi-typescript is in maintenance mode | Confirmed in its README | GitHub |
| Bun statically links LGPL-2 JavaScriptCore | Confirmed | https://bun.sh/docs/project/license |
| dagre, Orval and DBOS for Rust are MIT | Confirmed | GitHub API |
| LiteLLM supply-chain compromises (March and October 2026) | Not re-read here. GitHub lists at least a dozen separate LiteLLM vulnerability advisories from June to October 2026, one critical | GitHub advisories API |

## Coordinator notes for synthesis

- **Bootstrapping gap.** Running AI drafting and reviews as leased builder tasks is elegant, but it means the planning app has no AI until a builder exists. The product notes ask for one optional model connection in the first version. The report must state which comes first and how one becomes the other.
- **10,000 workers on PostgreSQL** is arithmetic from published figures, not a test. Say so.
- **Evidence transfer.** Judge-panel results come from language tasks, not architecture review. Specification results come mostly from ticket links, not spec tools.
- **Terminology.** Define technical terms at first use. The reader is the project owner, who wants plain words, a clear recommendation first, a runner-up, and what would change the decision.

## Execution and protocol track

| Claim | Result | Source |
| --- | --- | --- |
| $7.54 and $9.18 per merged agent request, human time excluded | Confirmed in the full text. One project, one pipeline, 151 days, 81 merged requests. Review cost 0.94 to 1.60 times implementation | arXiv:2612.01448 |
| 10 of 91 agent requests closed unmerged, none because the code was wrong | Confirmed, with one nuance: nine trace to duplicate work or dependency order, one closed after the repair loop gave up | arXiv:2612.01448, section V-E |
| Handing over context cuts prompt tokens by 42 to 63% | Confirmed from the abstract. The effect on solved rate is "smaller and model-dependent": this supports lower cost, not better results | arXiv:2606.02875 |
| About half of test-passing benchmark patches would not be merged | Confirmed. 296 patches, 4 maintainers, 3 projects, models up to late 2025, no revision allowed | METR, 2026-03-10 |
| Bernstein closed its donated-capacity network as not planned on 2026-11-11 | Confirmed; the stated reason is scope only | sipyourdrink-ltd/bernstein issue 3863 |
| Goose v1.64.0 and ACP (Apache-2.0), OpenHands SDK v1.73.1 (MIT) are active | Confirmed. Goose now lives at aaif-goose/goose | GitHub API |

## Isolation and provider terms

| Claim | Result | Source |
| --- | --- | --- |
| Strands Box had no x86-64 Linux build (November survey) | **Changed.** v0.4.1 (2026-12-10) ships x86-64 Linux, ARM64 Linux and Apple silicon builds | GitHub releases, strands-agents/box |
| No permissive sandbox candidate for native Windows (November survey, repeated in the form-factor notes) | **Changed.** microsandbox v0.8.7 (2026-12-19) ships Windows x86-64 and ARM64 artifacts. Maturity not established here | GitHub releases, superradcompany/microsandbox |
| Anthropic: third-party developers may not route requests through subscription plan credentials on behalf of users, or collect, store or intermediate them | Confirmed on 2026-12-23 | https://code.claude.com/docs/en/legal-and-compliance |
| Anthropic: a platform that preinstalls or runs Claude Code must accept the Commercial Terms, keep the binary unmodified, leave every sign-in method available, and not pay for, resell or intermediate usage | Confirmed on 2026-12-23. The November survey did not record these conditions in full | same page |
| Anthropic: subscription limits "assume ordinary, individual usage" | Confirmed. Whether donated community work qualifies is not stated; needs written confirmation | same page |
| OpenAI: "Do not use this workflow for public or open-source repositories" and "The right way to authenticate automation is with an API key" | Confirmed on 2026-12-23 | https://learn.chatgpt.com/docs/auth/ci-cd-auth |
| OpenAI Sign in with ChatGPT terms, effective 2026-11-04: "Another user's activity must not trigger requests to the authenticated user's account"; separately authorized API use is unaffected | Confirmed | https://openai.com/policies/sign-in-with-chatgpt-terms/ |
| Anthropic Usage Policy, effective 2026-12-08, bars "services that route requests through consumer subscriptions" | Confirmed | https://www.anthropic.com/legal/aup |
| Strands Box asks for untrusted code to run "inside a container or microVM as well" | Confirmed, in the context of multi-tenant isolation within one process | strands-agents/box SECURITY.md |

## Final report checks

| Claim | Result | Source |
| --- | --- | --- |
| Host-kernel primitives reachable, of 14: gVisor 5, E2B/Firecracker 7, microsandbox 11, Daytona 11, Arrakis 12 | Confirmed in the full text. The authors note that reachable is not the same as exploitable, and that microsandbox's engine had no upstream vulnerability history to read | arXiv:2606.08433, section 2.1.5 |
| 10 Linux kernel flaws added to the CISA exploited list in 2026 | Confirmed by filtering catalogue version 2026.12.22. Three of the ten are older flaws (2018 and 2022) added in 2026 | cisagov/kev-data |
| Engine swaps bounded at 2 to 5 points, with pair effects of 8 to 14 points | Confirmed from the abstract | arXiv:2610.04433 |
| Repository context files do not generally improve success and add over 20% cost | Confirmed from the abstract | arXiv:2602.11988 |
