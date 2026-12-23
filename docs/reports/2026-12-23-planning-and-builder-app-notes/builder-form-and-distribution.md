# Builder application: form factor, user experience and distribution

**Status:** research notes, not an adoption decision. Nothing was installed, built or run.

**Access date:** every web source below was accessed on 2026-12-23.

**How far each source was checked**

- No tag: the page was opened and read, in most cases through a tool that extracts answers from the page text. Re-check exact wording before quoting.
- **[extract]**: seen only as a search-result extract. Confirm on the page before relying on it.
- **[vendor]**: a vendor's claim about its own product.
- **[secondary]**: not the original source of the fact.

**Short answer:** keep the Rust daemon and drop the always-listening localhost web UI. Run one per-user daemon that is controlled over a local socket rather than a TCP port. Give it a complete command line, plus a graphical page that opens on demand and closes itself. Ship Linux first. The last section has the full recommendation.

## 1. Which form factor fits best?

### Takeaway

A separate headless daemon is the one part every option needs. The weak part of the current proposal is a permanently open localhost web server, a design that has repeatedly led to serious vulnerabilities in comparable tools. Tauri is a good later addition, but its memory advantage over Electron is unproven and it cannot replace the daemon.

### Cited findings

**Localhost web servers have a poor security record**

- **OpenCode, CVE-2026-22812 (CVSS 8.8).** The tool started an unauthenticated local HTTP server with permissive cross-origin rules. Any local process could run shell commands, and so could a website. The reporter confirmed the attack in Firefox and noted that Chrome 142+ may prompt first. Fixed in 1.0.216. — [GitHub advisory](https://github.com/advisories/GHSA-vxw4-wv6m-9hhh)
- **Ollama, CVE-2024-28224.** DNS rebinding let a web page reach the local API in versions before 0.1.29. NCC Group recommends three controls: authentication on any listening interface, an allowlist for the `Host` header, and TLS where feasible, even on localhost. — [NCC Group](https://www.nccgroup.com/research/technical-advisory-ollama-dns-rebinding-attack-cve-2024-28224/)
- **Tailscale on Windows, 2022.** The local API used a TCP socket and talked to the GUI "in cleartext with no Host header verification". A malicious site could rebind DNS and point the node at an attacker's coordination server. Fixed in 1.32.3. — [Tailscale](https://tailscale.com/blog/windows-security-vulnerabilities)
  - It was rated critical, with a path to remote code execution. The user check did not help, because the victim's own browser passed it. **[extract]** — [Tailscale bulletins](https://tailscale.com/security-bulletins), [researcher write-up](https://cra.sh/public_html/strlcpy3/cve-2022-41924-rce-in-tailscale-dns-rebinding-and-you)
- **Docker Desktop, CVE-2025-9074 (CVSS 9.3).** Containers could reach an unauthenticated Engine API on an internal subnet and take over the host. Fixed in 4.44.3. **[extract, secondary]** — [CVE Focus](https://cvefocus.com/cve/CVE-2025-9074), [technical write-up](https://blog.own.sh/blog/2025-9-4-cve-2025-9074-when-docker-desktops-internal-api-goes-rogue/)
- **Syncthing shows the pattern can be made safer.** Its GUI listens on `127.0.0.1:8384` and has checked for a localhost `Host` since v0.14.6 to stop DNS rebinding. — [Syncthing FAQ](https://docs.syncthing.net/users/faq.html)

**Browsers now restrict public sites that call localhost**

- Chrome and Edge 145 (February 2026) split the permission into `local-network` and `loopback-network`. The checks apply when a request moves from a less private address space to a more private one. Requests that start on localhost are exempt by default. — [GoogleChrome guidance](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/security/local-network-access.md)
- The first Chrome prompt shipped in 142, and WebSockets came under the rules in 147. **[extract, secondary]** — [Localtonet](https://localtonet.com/blog/chrome-local-network-access-apis-websockets), [OpenReplay](https://blog.openreplay.com/chrome-local-network-access-lna-permission/)
- Firefox 151 (19 May 2026) says: "Local network access restrictions are now rolling out to all users." — [Mozilla release notes](https://www.firefox.com/en-US/firefox/151.0/releasenotes/)
  - Source conflict: Google's guidance still lists Firefox as unsupported. Mozilla's own notes are the better authority.
- Safari blocks the connection outright for Folding@home, which tells macOS users to open its page in another browser. — [Folding@home v8.5 guide](https://foldingathome.org/guides/v8-5)

**Memory and size**

- The only benchmark found with a published method covers Windows 11 and one window (10 December 2026). — [Dawloom](https://dawloom.com/blog/tauri-vs-electron-vs-wpf-benchmark/)

| Measure | Tauri 2.12.7 | Electron 45.4.1 |
| --- | --- | --- |
| Installer | 1.07 MB | 115.60 MB |
| Size on disk | 3.03 MB | 356.94 MB |
| Idle private memory, median of 5 | 141.6 MB | 143.3 MB |

- On Linux, one project moved its tray into a separate 1.75 MB binary so that GTK and WebKitGTK stay out of the idle process. It reported 364 MB resident for its popover after tuning. This is one project's figure, not a benchmark. **[extract]** — [tunlion PR 857](https://github.com/Abdk4Moura/tunlion/pull/857)

**Tray and notifications**

- Upstream GNOME has no full tray host. Most users need an extension, which Ubuntu usually enables. **[extract, secondary]** — [setup guide](https://freedom251.com/how-to-enable-system-tray-icons-in-gnome/), [TeamCraft PR 2771](https://github.com/Zeitgleich/TeamCraft/pull/2771)
- Tauri's tray on Linux does not deliver click events, only the right-click menu. **[extract]** — [Tauri tray reference](https://v2.tauri.app/reference/javascript/api/namespacetray/)
- Windows services cannot show a user interface. The documented workaround is a separate process in the user's session that talks to the service. **[extract, secondary]** — [comcomponent guide](https://comcomponent.com/en/blog/windows-service-worker-service-guide/)

**Container-only**

- Docker Desktop is free for personal use, for non-commercial open-source projects, and for businesses under 250 employees and $10 million revenue. Larger organisations and government bodies must pay. — [Docker licence page](https://docs.docker.com/subscription/desktop-license/)

### Inferences

| Option | For | Against | Verdict |
| --- | --- | --- | --- |
| Daemon plus always-on local web UI | One codebase; works on every OS | Permanent attack surface; needs login, `Host`, origin and CSRF defences forever; no tray | Change it |
| **Daemon plus CLI plus on-demand local page** | Works headless; smallest exposure; same frontend can move to Tauri later | No tray in the first version; user must run a command or click a launcher | **Recommended** |
| Tauri 2 plus separate daemon | Best consumer feel; tray and notifications; no TCP port needed | Three webviews to test; signing needed on day one; no use on servers | Runner-up |
| Electron | One rendering engine everywhere | Over 350 MB on disk; still needs the daemon | Reject |
| CLI or terminal UI only | Cheapest and safest | Fails the non-technical volunteer the project targets | Keep as a layer |
| Container only | Easy for homelabs | Isolation inside a container usually needs the host Docker socket or extra privileges, which the threat model forbids; no keychain, idle or battery signals | Reject as primary |

- **A public web page should never control the daemon through localhost.** Folding@home does this and lost Safari. The Chrome and Firefox prompts now add friction as well.
- **An on-demand page still needs full defences.** Bind to a random loopback port, open it with a one-time token, then use a strict same-site cookie. Check `Host` and `Origin` on every request, allow no cross-origin access, and exit when idle.
- **The sandbox must not reach the control channel.** Docker Desktop's flaw is the exact scenario: untrusted code inside the isolation reaching the manager outside it. Deny the sandbox loopback, the host gateway address and the control socket, and test that denial.
- **A local socket removes the browser from the threat model, not local malware.** Any process running as the same user can still connect.

### Gaps

- No memory benchmark with a published method was found for Tauri on macOS or Linux.
- The licence of `libayatana-appindicator`, traditionally used for Tauri's Linux tray, was not confirmed. Check it against the allowed list. A December 2026 downstream change reports that Tauri 2.13 can use a pure-Rust backend instead. **[extract]** — [TeamCraft PR 2771](https://github.com/Zeitgleich/TeamCraft/pull/2771)
- The claim about nested isolation inside containers is reasoning, not a cited test. The sandbox researcher should confirm it.

## 2. What do comparable products teach?

### Takeaway

Volunteers join for a cause and stay when they see results. They leave when the software disturbs their machine or gives them no work. For trust, the strongest lesson is that public untrusted code on a persistent personal machine is the case vendors warn against, and it is exactly what this product does.

### Cited findings

**Volunteer computing**

- BOINC's lead author reported in 2019 that the volunteer base "has shrunk to 200K or so" from about one million in 1999–2001. Branded clients from Intel, HTC and Samsung produced no significant long-term increase. — [Anderson, BOINC paper, sections 10.1 and 10.6](https://arxiv.org/pdf/1903.01699)
- He attributes the decline to the model itself. Each project was a separate brand, and volunteers stayed with the projects they knew. The answer was Science United, where people choose **areas** and a coordinator assigns vetted projects. — [same paper, section 10.1](https://arxiv.org/pdf/1903.01699)
- Documented annoyances include loud fans, jobs starting during a film because the machine looked idle, and many large jobs starting at once. — [same paper, section 10](https://arxiv.org/pdf/1903.01699)
- BOINC separates a core client, a GUI and a command-line tool. Its Windows and macOS installers create an unprivileged account to run jobs. — [same paper, sections 3.6 and 5](https://arxiv.org/pdf/1903.01699)
- Projects are told to sign application files on a computer that is never networked, so that a breached server cannot push malware to volunteers. — [same paper, storage section](https://arxiv.org/pdf/1903.01699)
- A survey of 1,505 volunteers, run around 2009, found:
  - Solidarity was the top motive (4.45 of 5 for MalariaControl.net). Credits scored 2.03.
  - 82.9% stayed for personal satisfaction and 13.7% for a good credit rating.
  - Complaints covered too little work, too few progress reports, and slowdowns or crashes.
  - Source: [Krebs, First Monday 2010](https://firstmonday.org/ojs/index.php/fm/article/download/2783/2452)
- One measurement put mean host lifetime at 91 days. It counts machines, not people, and is biased low. **[extract]** — [Anderson and Fedak](https://arxiv.org/pdf/cs/0602061)
- Folding@home v8 is the closest existing product shape. — [v8.5 guide](https://foldingathome.org/guides/v8-5)
  - It has a background client, a browser-based control page and an optional account that links many machines.
  - It offers "Only When Idle", "While On Battery" and "Keep Awake" switches.
  - On Linux it runs as a systemd service, configured by file on headless machines.
  - After headless machines are linked, users should generate a new account token so a leaked copy cannot add hardware.

**Self-hosted CI runners**

- GitHub says self-hosted runners "should almost never be used for public repositories", because anyone can open a pull request that compromises the machine. Untrusted code can compromise them persistently. Just-in-time runners take at most one job. — [GitHub secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)
- In November 2025 the Shai-Hulud 2.0 worm installed GitHub's genuine runner on compromised developer machines and used it as a backdoor. Its traffic went to github.com and blended in. — [Sysdig](https://www.sysdig.com/blog/how-threat-actors-are-using-self-hosted-github-actions-runners-as-backdoors)
- GitLab advises using the shell executor only for trusted builds, and warns that a cloned runner token can be used to "steal" jobs. — [GitLab Runner security](https://docs.gitlab.com/runner/security/)
- Buildkite lets the machine owner enforce local policy against its own control plane. `no-command-eval` protects against a compromised Buildkite sending commands. A local hook can reject repositories that are not on a list. — [Buildkite agent security](https://buildkite.com/docs/agent/self-hosted/security)
  - Signed pipelines let the agent refuse a job whose signature fails. **[extract]** — [Buildkite signed pipelines](https://buildkite.com/docs/agent/self-hosted/security/signed-pipelines)

**2026 AI agent workers**

- **Cursor "My Machines".** The documentation address now redirects to a Grok Build site. — [My Machines](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/my-machines) **[vendor]**
  - The agent loop runs in the vendor's cloud, and tool calls run on the user's machine with that machine's own tools, credentials and network.
  - The worker is one CLI command that opens an outbound connection only. The page describes no service installation and no dedicated revocation procedure.
- **Claude Code self-hosted environments** (public beta, Team and Enterprise plans). — [documentation](https://code.claude.com/docs/en/self-hosted-environments) **[vendor]**
  - Runners poll outbound over HTTPS and hold a lease that lapses after about 60 seconds without contact.
  - A runner locks to one owner. By default it exits when its sessions finish, so that a fresh disk can replace it.
- **Claude Code Remote Control.** A local process is steered from the vendor's web or mobile app. It opens no inbound ports, reconnects after sleep, and goes offline if the process stops. An optional trusted-device check revokes a removed device immediately. — [documentation](https://code.claude.com/docs/en/remote-control) **[vendor]**
- **OpenHands** documents a local agent server bound to `127.0.0.1`, with an optional session key. **[extract]** — [OpenHands docs](https://docs.openhands.dev/sdk/guides/agent-server/local-server)
- **OpenAI Codex** pairs a local terminal with a remote app server. A third-party blog described it as alpha in April 2026. **[extract, secondary]** — [Codex remote connections](https://codex.danielvaughan.com/2026/04/21/codex-cli-remote-connections-ssh-websocket-secure-tunnels/)

**Update attacks**

- Notepad++'s hosting was compromised in 2025, and selected users were sent malicious updates because the updater did not verify what it downloaded. Signing the installer in v8.8.7 did not help until v8.8.9 enforced the check. **[extract]** — [project notice](https://notepad-plus-plus.org/news/hijacked-incident-info-update/), [v8.8.9 release](https://notepad-plus-plus.org/news/v889-released/), [CVE write-up](https://cvereports.com/reports/CVE-2025-15556)

### Inferences

**Sign-up and retention**

- Ask people to choose **causes or areas** first, then show the vetted projects that match. Requiring approval per project protects consent but repeats BOINC's stickiness problem. Offer "also accept new projects in this area, after I confirm each one".
- Show concrete results: the merged change, who it helped, and a short weekly summary. Points should be secondary.
- "No work available" is a reason to leave. Say so plainly and state when work is expected.
- Defaults should be quiet: one task at a time, no battery use, a slow start after boot, and a pause when the user returns.

**Trust**

- "Outbound only, no inbound ports" is now the common pattern and should be a headline promise.
- Owner policy must be enforced on the device, as Buildkite does. The coordinator may lower limits, never raise them.
- Every task should run in a fresh workspace that is destroyed afterwards.
- The installed builder should be easy to notice and remove, so that it makes a poor hidden backdoor. Show a visible device name, a local activity log and a clean uninstall.

### Gaps

- No study was found of why volunteers quit. The Krebs survey reports dissatisfaction, not exit reasons, and is about 17 years old.
- No current official count of active Folding@home donors was found.
- Coder's documentation was not reached. Its worker model is not covered here.
- Ollama's and Docker Desktop's retention or churn data are not public as far as this search showed.

## 3. How should it run as a service?

### Takeaway

Run per user, not as root or a system-wide service, and let the operating system supervise it. Linux is straightforward. WSL2 is the trap: background services do not keep it alive.

### Cited findings

**Linux**

- Enabling linger starts a user's service manager at boot and keeps it after logout, so "users who are not logged in [can] run long-running services". — [loginctl manual](https://www.freedesktop.org/software/systemd/man/latest/loginctl.html)
- `KillMode=` defaults to `control-group`: stopping the unit kills every remaining process in its group. The manual advises against `process` and `none`, which let processes escape. — [systemd.kill manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.kill.html)
- logind exposes an idle hint, inhibitor locks and a `PrepareForSleep` signal. The recommended pattern is to hold a delay lock, save state when the signal arrives, then release it. The sample limit is 5 seconds. **[extract]** — [systemd inhibitor locks](https://systemd.io/INHIBITOR_LOCKS/)

**WSL2**

- Microsoft states that "systemd services will NOT keep your WSL instance alive" (page updated 2 June 2026). — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/wsl/systemd)
- Users report two separate timers. `instanceIdleTimeout` stops an idle distribution after about 15 seconds, and `vmIdleTimeout` stops the virtual machine. Setting both to `-1` is the suggested fix. **[extract, secondary]** — [WSL discussion 9245](https://github.com/microsoft/WSL/discussions/9245), [hy2k](https://hy2k.dev/en/blog/2026/10-28-wsl-runtime-dir-revisited/)

**macOS**

- Work that needs the user's session belongs in a LaunchAgent. Machine-wide work belongs in a LaunchDaemon, which cannot show a UI. **[extract]** — [Apple archive](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/DesigningDaemons.html)
- On macOS 13 and later, a new background item triggers a system notice and can be switched off in System Settings. **[extract, secondary]** — [Inventive HQ](https://inventivehq.com/knowledge-base/macos/how-to-manage-launchagents-launchdaemons-macos)

**Windows**

- Per-user services last only as long as the user is signed in. **[extract]** — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/application-management/per-user-services-in-windows)
- Microsoft steers deferrable work to automatic maintenance, which waits for an idle machine on mains power. **[extract]** — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/services/about-services)

**Battery and idle in practice**

- Folding@home needed fixes to Linux battery detection in v8.3.15 and v8.3.16. **[extract]** — [changelog](https://github.com/FoldingAtHome/fah-client-bastet/blob/master/CHANGELOG.md)

### Inferences

**Kill switch: three layers, none needing the network or the GUI**

1. `pause` stops new work and lets the current step finish.
2. `stop now` kills the whole process group of every task, then reports what died.
3. If the daemon is hung, the operating system's own stop command must still kill everything. This works on Linux only if every task stays inside the service's control group. Print the command in the UI and the docs.

**Crash and restart**

- Write each state change to a local journal before acting on it. After a restart, kill leftovers, mark the attempt "uncertain" and ask the coordinator whether the lease still holds. Never resume silently.

**Sleep and wake**

- Do not prevent sleep by default. After waking, check the lease before doing anything else, because a 60-second style lease will have expired.

**Idle and battery**

- Idle detection cannot work from a headless service on every desktop. Treat a missing signal as "unknown", and fall back to scheduled hours and CPU limits.
- Default to off on battery.

**User account trade-off**

- A per-user service can reach the keychain and the desktop, but shares the user's file permissions. BOINC's separate low-privilege account protects user files better. Recommended: a per-user daemon, with the task sandbox providing the separation. Offer a dedicated account for servers.

### Gaps

- Which cgroup limits a non-root user service can set on each distribution was not checked. CPU, memory and I/O delegation must be tested.
- No primary Apple page on sleep assertions or on current background-item APIs was reached.
- Whether `instanceIdleTimeout` appears in Microsoft's current configuration reference was not confirmed.

## 4. How should devices pair?

### Takeaway

Use the normal browser sign-in with a loopback redirect when the machine has a browser, and keep the device code for headless machines. Bind the device to a key created on it. Device-code phishing is now a mass-market attack, so it should not be the default path.

### Cited findings

**Standards**

- RFC 8628 names remote phishing as a risk. It recommends telling the user they are authorising a device, showing device details, and rate-limiting code attempts. When the link carries the code, the device must still show it so the user can compare. — [RFC 8628, sections 3.3.1 and 5](https://www.rfc-editor.org/rfc/rfc8628)
- RFC 8252 requires native apps to use an external browser and PKCE, and requires servers to accept any port on a loopback redirect. — [RFC 8252](https://www.rfc-editor.org/rfc/rfc8252)
- RFC 9449 (DPoP) binds tokens to a key pair. Refresh tokens for public clients must be bound to the key. An attacker running code on the device can still use the key while online. — [RFC 9449](https://www.rfc-editor.org/rfc/rfc9449)

**Attack trend**

- Device-code phishing was reported up more than 37 times in early 2026 as ready-made kits spread. **[extract]** — [BleepingComputer](https://www.bleepingcomputer.com/news/security/device-code-phishing-attacks-surge-37x-as-new-kits-spread-online/), [Push Security](https://pushsecurity.com/blog/device-code-phishing) **[vendor]**
- Okta and Trend Micro favour blocking the flow where it is not needed. **[extract, vendor]** — [Okta](https://www.okta.com/blog/threat-intelligence/device-code-phishing--it-s-phishing-with-dynamite/), [Trend Micro](https://www.trendmicro.com/en_us/research/26/g/device-code-phishing.html)

**Key storage**

- The Rust `keyring` crate reached stable 4.0.0 on 26 April 2026 and is MIT or Apache-2.0. It now splits macOS, Windows, Secret Service and kernel keyring support into separate crates. **[extract]** — [lib.rs](https://lib.rs/crates/keyring), [crates.io beta page](https://crates.io/crates/keyring/4.0.0-beta.1)

### Inferences

**Phishing cuts both ways in this product**

1. *The victim approves the attacker's device.* The attacker's machine then acts as the victim: it earns reputation, submits work and can poison reviews.
2. *The victim's machine joins the attacker's account.* If account settings can grant projects or raise limits, the attacker now directs someone else's computer. This is the worse case. The fix is structural: approvals and limits live on the device and need local confirmation.

**Proposed flow**

1. The daemon creates a key pair on the device. The private key never leaves it.
2. With a browser present, use the system browser, a loopback redirect and PKCE.
3. On a headless machine, show a short code that lasts a few minutes and works once. The approval page shows device name, platform, rough location and key fingerprint, with "Did you start this just now on a machine you can see?"
4. The device then shows **which account it joined** and waits for a local yes before it can accept work.
5. The new device starts with no projects and no reputation-bearing roles. Every existing device and the account email get a notice.
6. Tokens are short-lived and bound to the key.

**Revocation**

- Revoke per device from the portal, effective on the next request. A local `unpair` deletes the key even when offline. A stolen device should be revocable without affecting the others.

**Storage**

- Use the OS keychain on desktops. On servers without one, use a file readable only by the service user, and say plainly that this is weaker.
- Never offer a copy-paste account token that can enrol unlimited machines. If fleets need one, make it single-use or capped, and expiring.

### Gaps

- Hardware-backed keys (TPM, Secure Enclave) from Rust under allowed licences were not researched.
- What `keyring` 4.x does on Linux with no Secret Service running is unclear and needs a test.

## 5. How should updates and signing work?

### Takeaway

Enforce verification inside the client, and sign the update information as well as the binary. Use The Update Framework (TUF) before unattended updates are switched on. Budget about $99 a year for Apple. Windows signing can be free or about $120 a year, but depends on eligibility.

### Cited findings

**Update frameworks**

- TUF 1.0.37 (8 October 2026) defends against rollback, freeze and mix-and-match attacks. It splits roles, requires signature thresholds, and says root keys should be kept offline. — [TUF specification](https://theupdateframework.github.io/specification/latest/)
- `tough` is a Rust TUF client from AWS Labs. — [README](https://github.com/awslabs/tough/blob/develop/tough/README.md)
  - It is MIT or Apache-2.0, and the latest version seen is 0.24.0 (10 July 2026). Its documentation lists exceptions to the specification that were not reviewed. **[extract]** — [lib.rs](https://lib.rs/crates/tough)
- `sigstore/sigstore-rust` (Apache-2.0) is pre-1.0, with breaking TUF changes as recently as v0.16.0. Rollback fixes landed in v0.12.0. **[extract]** — [releases](https://github.com/sigstore/sigstore-rust/releases)
- Tauri's updater requires a signature, and "this cannot be disabled". It installs only newer versions by default. Losing the key means existing users can no longer be updated. The page lists AppImage, macOS app bundles, MSI and NSIS, and does not mention deb or rpm. — [Tauri updater](https://v2.tauri.app/plugin/updater/)
- cargo-dist is still active: 0.34.0 shipped about seven weeks ago. It builds installers and can add GitHub attestations as an opt-in. **[extract]** — [changelog](https://github.com/axodotdev/cargo-dist/blob/main/CHANGELOG.md)
- GitHub immutable releases freeze a release's files and tag. Build attestations separately show which workflow built a file. **[extract]** — [GitHub changelog](https://blog.github.com/changelog/2025-08-26-releases-now-support-immutability-in-public-preview/), [comparison](https://masutaka.net/en/2026-10-12-1/)

**Rollout practice**

- Tailscale waits several days before offering a release to auto-update, and most machines update about a week later. Updates go through whichever mechanism installed the client. Auto-update can be turned off per device. — [Tailscale updates](https://tailscale.com/kb/1067/update)

**Apple**

- Membership costs 99 USD a year. The waiver covers recognised nonprofits, accredited schools and government bodies. It excludes individuals and single-person businesses. The page does not say whether Developer ID is covered under a waiver. — [Apple fee waivers](https://developer.apple.com/help/account/membership/fee-waivers)
- Homebrew's main cask repository requires apps to pass its Gatekeeper checks and forbids bypassing them. — [Homebrew acceptable casks](https://docs.brew.sh/Acceptable-Casks)
  - Casks that fail have been disabled since 1 September 2026. Third-party taps are outside the rule. **[extract]** — [Homebrew issue 20755](https://github.com/Homebrew/brew/issues/20755), [CopyQ example](https://github.com/hluk/CopyQ/issues/3498)

**Windows** — [Microsoft code signing options](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options), updated 10 November 2026, unless noted

| Option | Cost | Who can use it | SmartScreen |
| --- | --- | --- | --- |
| Microsoft Store, MSIX package | Free | Worldwide | No warnings |
| Azure Artifact Signing | About $9.99 a month | Organisations in the USA, Canada, EU and UK; individuals in the USA and Canada only | Warnings until reputation builds |
| Standard (OV) certificate | $150–300 a year, hardware key required | Worldwide | Same as above |
| Extended (EV) certificate | $400+ a year | Worldwide | No longer bypasses warnings since 2024 |
| SignPath Foundation | Free for accepted open-source projects | By application | Not stated for this option |

- SignPath's terms require an OSI-approved licence with no commercial dual-licensing, an existing release, verifiable CI builds, multi-factor login and manual approval of each release. — [SignPath terms](https://signpath.org/terms.html)
  - The certificate names SignPath Foundation as publisher.
  - Software that finds or exploits vulnerabilities in its environment is excluded.
  - The page describes its code of conduct as a draft.
- winget requires a SHA-256 hash for every installer. One project's notes say it does not insist on signed EXE or MSI files. **[extract; second part secondary]** — [winget schema](https://github.com/microsoft/winget-pkgs/blob/master/doc/manifest/schema/1.12.0/installer.md), [distribution notes](https://raw.githubusercontent.com/gorodulin/prj/main/docs/windows-distribution.md)

### Inferences

**Recommended path**

1. **First version: notify, do not self-replace.** Ship signed release files with checksums and attestations. The daemon checks a signed version file and tells the user. The package manager or one command does the update.
2. **Before unattended updates: TUF.** Use offline root keys held by at least two people, with a threshold of two. A single update key is a single point of total compromise, because this software runs code on every volunteer's machine.
3. **Then staged rollout.** Update a small share first, wait days, then widen. Security fixes may move faster.

**Update behaviour**

- Finish or checkpoint the current task, swap the binary, start it, run a health check, and return to the previous version if it fails. An intentional rollback must be a newly signed release so that rollback protection stays intact.
- Verification must fail closed and pin the expected signer, not accept any valid signature. That is the Notepad++ lesson.
- If a package manager installed the builder, the built-in updater must stay off.
- The coordinator may refuse work to an outdated version. It must never be able to push code.
- Keep update keys separate from task-signing and registry keys, as the project's threat model already asks.

**Windows signing**

- SignPath fits an Apache-2.0 project, but needs a published release first and would show another organisation as publisher. Its "hacking tools" exclusion should be raised early, because tasks may include security scanning.

### Gaps

- No confirmation that Apple's waiver covers Developer ID signing.
- SignPath acceptance rates and waiting times are not published.
- Minisign was not researched separately. It offers a simple signature but none of TUF's freeze, threshold or rotation protections (general knowledge, not checked here).
- `tough`'s specification exceptions and any security audit still need review.
- Hosting costs and terms for apt and rpm repositories were not covered.

## 6. Which platform should come first?

### Takeaway

Linux first, because isolation and unattended operation are strongest there. Reach points the other way: Windows is the most used developer system. WSL2 bridges the two, but only as a clearly labelled preview until its shutdown behaviour is solved.

### Cited findings

- Stack Overflow 2025 survey, professional use, multiple answers allowed, 31,569 responses. **[extract, secondary]** — [xTom](https://xtom.com/blog/linux-market-share-statistics/), [CompSci Central](https://compscicentral.com/mac-vs-windows-vs-linux-for-computer-science-students/), [sample size](https://www.aboutchromebooks.com/linux-distribution-popularity-statistics/)

| System | Share |
| --- | --- |
| Windows | 49.5% |
| macOS | 32.9% |
| Ubuntu | 27.7% |
| WSL | 16.8% |
| Other Linux | 16.7% |
| Debian | 10.4% |

- The 2026 survey's technology page is live but showed no operating system figures in the text retrieved. — [Stack Overflow 2026](https://survey.stackoverflow.co/2026/technology)
- Among volunteer-computing desktops and laptops, 85% ran Windows, 7% macOS and 7% Linux. The paper dates from 2019, so treat this as historical. — [BOINC paper](https://arxiv.org/pdf/1903.01699)
- The project's own November survey of permissively licensed Rust sandboxes found candidates for Linux, macOS and WSL2, and none listed for native Windows. **Outdated:** microsandbox now ships Windows builds, labelled preview; see the [verification note](coordinator-verification.md). — [building blocks survey](../2026-11-06-open-source-building-blocks.md)

### Inferences

- The two audiences differ. The BOINC figures describe general volunteers, and the survey describes developers. Early builders need AI tool accounts, so they will look more like the developer group.
- Linux rows overlap and cannot be added together.
- Linux also covers the best early machines: spare desktops, homelabs and small servers that are always on.
- Linux needs no paid signing to start, so it carries the lowest launch cost.
- Native Windows should wait for a proven isolation method. Shipping it with weaker isolation would break the core promise.

**Proposed order**

1. **Linux x86-64 with systemd**, desktop and headless. Add Linux ARM64 once the sandbox passes there.
2. **WSL2 as a preview**, using the same Linux build. It detects WSL, warns about idle shutdown and never claims to be always on.
3. **macOS on Apple silicon**, signed and notarized, as a per-user agent.
4. **Windows app**: a native tray and installer that manages a dedicated WSL2 environment. Fully native execution comes only after isolation is proven.

### Gaps

- The primary Stack Overflow operating system table could not be read directly.
- No data was found on which systems AI command-line tool users run.
- The minimum Linux kernel and distribution list depends on the sandbox choice.

## 7. Recommendation

### Takeaway

**Build one per-user Rust daemon with a complete command line and an on-demand local page. Do not ship a permanently open localhost server.** Confidence is high on the daemon and on avoiding the open port, and moderate on delaying the desktop app.

### Recommended form factor

- **Daemon (`Rust`, per user).** Holds the device key, policy, limits, journal and supervision. Makes outbound connections only.
- **Control channel.** A Unix socket on Linux and macOS and a named pipe on Windows, restricted to the owner. No TCP port.
- **Command line.** Can do everything, including pair, approve, limit, pause, stop, unpair and update.
- **On-demand local page.** `builder ui` starts a short-lived page for setup, approvals and live status. It closes after inactivity.
- **Hosted portal.** Used to browse projects, see results and revoke devices. It can ask the device to do less, never more. New projects and higher limits need a local yes.

**How this changes the current proposal**

| Current proposal | Suggested change | Reason |
| --- | --- | --- |
| Rust daemon | Keep | Every option needs it |
| Local web UI, always available | Open on demand only | OpenCode, Ollama and Tailscale incidents |
| Browser talks to the daemon | Local socket is the real interface; the page is a thin client of it | Removes the browser from normal operation |
| "Install signed daemon" as step one | Keep, and add a verified update path from the start | Notepad++ incident |

### Runner-up

**Tauri 2 desktop app with the same separate daemon.** It gives the best experience for non-technical volunteers, and it becomes the better first choice if they are the launch audience. It is second because it needs signing on every platform, testing on three web engines, and a tray that GNOME does not show by default. Building the on-demand page first is not wasted work: the same frontend can move into Tauri and talk to the same socket.

**Switch to it when** macOS or Windows support begins, or when user tests show people failing at the terminal step.

### Smallest useful first version

**Scope:** Linux x86-64, one device, one task at a time, one AI tool, a short list of approved projects.

1. Install from a signed package or a verified script, with a clean uninstall.
2. A self-check that tests isolation and refuses to continue if it fails.
3. Pairing by browser, with a device code for headless machines, and a local "you joined this account" confirmation.
4. Browse projects and approve one, with a plain permission summary.
5. Limits for CPU, RAM, disk, run time and hours. Model spend is shown as measured, estimated or unknown, and never called a hard cap unless the provider enforces it.
6. A safe simulated task that runs before any real one.
7. Pause, stop now, and an operating-system fallback command.
8. Restart recovery that marks uncertain work and reconciles it.
9. A local activity log and a result page linking to the merged change.
10. Update notices with a one-command verified update.

**Left out on purpose:** tray, mobile alerts, unattended updates, several AI tools at once, leaderboards, and native Windows.

### Checks that should gate the first release

- A hostile web page cannot reach the local page or the socket, including through DNS rebinding, in Chrome, Firefox and Safari.
- Code inside the sandbox cannot reach the socket, the page, loopback or the host gateway.
- `stop now` leaves no process running, including with a hung daemon and with processes that try to detach.
- Pulling the power, sleeping for an hour, and restarting mid-task never produce a duplicate or silently resumed task.
- A tampered, expired or older update is refused.
- A revoked device is refused on its next request.
- Five people who have never seen the product can pair, approve a project and stop it without help.

### Open decisions for the owner

1. **Who is the launch audience?** Developers favour this recommendation. Non-technical volunteers favour the runner-up.
2. **Which legal entity will sign releases?** This decides Apple waiver eligibility and access to Azure Artifact Signing.
3. **Who holds the update keys?** Unattended updates should wait until at least two people do.
