# OpenClaw Ecosystem Digest 2027-01-01

> Issues: 143 | PRs: 500 | Projects covered: 12 | Generated: 2027-01-01 06:21 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [NanoBot](https://github.com/HKUDS/nanobot)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [NanoClaw](https://github.com/qwibitai/nanoclaw)
- [NullClaw](https://github.com/nullclaw/nullclaw)
- [IronClaw](https://github.com/nearai/ironclaw)
- [LobsterAI](https://github.com/netease-youdao/LobsterAI)
- [Moltis](https://github.com/moltis-org/moltis)
- [CoPaw](https://github.com/agentscope-ai/CoPaw)
- [ZeptoClaw](https://github.com/qhkm/zeptoclaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

Here is the OpenClaw project digest for 2027-01-01.

### **Today's Overview**
The OpenClaw project concludes 2026 with a high volume of activity. With 500 PRs and 143 issues updated in the last 24 hours, the project maintains a steady release cadence, shipping the v2026.12.26 stable release. However, this activity is accompanied by significant stability concerns on Windows and SQLite-related crashes, indicating a push to stabilize the platform ahead of a major version transition.

### **Releases**
*   **v2026.12.26:** The latest stable release. Highlights include chat resets preserving saved session settings (disabled tools/restrictions) and follow-up messages remaining queued during turn switches. This version also serves as the current "extended-stable" LTS equivalent.
*   **v2026.12.25:** A gateway-only "extended-stable" release focusing on critical security updates, reliability fixes, and new model support.

### **Project Progress**
*   **Merged Activity:** 200 PRs were merged/closed in the last 24 hours. Key merges include fixes for Telegram answer delivery (`#237006`), preventing false startup CLI warnings (`#218208`), and stabilizing ACP mid-turn disconnects (`#234350`).
*   **Feature Advancement:** Significant work continues on migration tools and plugin management, including fixes for model profile settings and migration next steps (`#237992`, `#238183`).

### **Community Hot Topics**
*   **Windows Stability Crisis:** Issue `#238210` reports the MSIX Gateway is unstable, taking 137-152s to ready and forcing agent restarts with `SessionMutationFactsUnavailableError`.
*   **Plugin Management Friction:** Issue `#193529` highlights that uninstalling plugins leaves home-relative (`~/...`) load paths, causing uninstalled plugins to remain "discovered."
*   **PR Focus:** PR `#238274` choreographs closing out the 2026.12.26 release on main, while `#238076` introduces linting to prevent new model profile debt.

### **Bugs & Stability**
*   **Critical Crashes:** Issue `#237449` reports a recurring `Too many shell commands` error on native Windows, and `#238210` details the MSIX Gateway timeout issue.
*   **Data Loss/Corruption:** Issue `#232689` is a P0 bug where the `extended-stable` release still drops the state DB lock at startup, leading to WAL unlinking and database corruption. Issue `#232011` notes that updates leave a full state database copy that cleanup processes protect indefinitely.
*   **Fixes Exist:** Several high-impact bugs have corresponding PRs, including `#233347` (stop asking for approved commands) and `#234014` (optimizing gateway event publication performance).

### **Feature Requests & Roadmap Signals**
*   **Idle Compaction:** Feature request `#229844` seeks to extend idle compaction to `claude-cli` sessions, keeping warm sessions active before prompt cache expiration.
*   **Subscription Modeling:** Issue `#195187` proposes traversing eligible profiles after subscription exhaustion before model fallback, indicating a need for more granular account management.
*   **Tool Traversal:** The community is actively discussing how agents handle tool permissions and "no-reply" states during tool loops (Issues `#195397`, `#192688`).

### **User Feedback Summary**
Users are reporting significant friction on specific platforms. The iOS app (`#222458`) continues to show stale lock-screen question cards even after Gateways disconnect. On Android, users cannot save or share assistant-sent images in chat (`#197353`). Additionally, the Windows command execution failure when paths contain semicolons (`#194337`) remains a persistent annoyance for power users.

### **Backlog Watch**
*   **Awaiting Maintainer Review:** Issue `#195397` (Gateway-started runs declaring optional replies) and `#196248` (Claude Fable 5.2 unsupported) have persisted comments and are marked "waiting on maintainer."
*   **Stale but Active:** Issue `#237449` (Too many shell commands on Windows) and `#238262` (verify Windows release integrity) are high-priority items with recent activity but require maintainer triage to unblock the release cycle.

---

## Cross-Ecosystem Comparison

### 1. Ecosystem Overview
The personal AI assistant and agent open-source ecosystem in early 2027 is characterized by a bifurcation between "core infrastructure" projects and "integration-focused" platforms. A subset of mature, high-velocity projects (OpenClaw, NanoClaw) dominate development activity, stabilizing core agents, tool execution, and platform compatibility (Windows, SQLite, mobile adapters). Concurrently, a parallel track of smaller, specialized projects (PicoClaw, Moltis, NullClaw) focuses on niche integration, security hardening, and specific protocol support (Feishu, A2A). The landscape reflects a transition from rapid feature expansion to reliability, security hardening, and cross-platform consistency, with significant community investment in sandboxing and session management.

### 2. Activity Comparison
| Project | Issues Updated (24h) | PRs Updated (24h) | Release Status | Health Score |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 143 | 500 | v2026.12.26 (LTS) | ⭐⭐⭐⭐ (High activity, stability concerns) |
| **NanoClaw** | N/A | 37 | v2026.11.0 (Active) | ⭐⭐⭐⭐ (High velocity, infrastructure focus) |
| **NanoBot** | 14 | 18 | v0.5.1 (Dev) | ⭐⭐⭐⭐ (Healthy, stabilizing 0.5.x) |
| **Hermes Agent** | 12 | 50 | v1.1.2+canary (Canary) | ⭐⭐⭐ (Active, balanced feature/stability) |
| **LobsterAI** | 1 | 3 | Unreleased (Main) | ⭐⭐⭐ (Low velocity, architectural focus) |
| **CoPaw** | 10 | 17 | Unreleased (Main) | ⭐⭐⭐⭐ (High velocity, rapid iteration) |
| **PicoClaw** | 3 | 4 | v0.3.1 (Maintenance) | ⭐⭐⭐ (Stable, security-focused fixes) |
| **Moltis** | 0 | 1 | N/A | ⭐⭐ (Quiet, single pending PR) |
| **ZeroClaw** | 16 | 50 | v0.8.5 (Sprint) | ⭐⭐⭐⭐ (High volume, backlog clearing) |

### 3. OpenClaw's Position
OpenClaw occupies the "core reference" position in the ecosystem, distinguished by its massive scale and "extended-stable" LTS strategy. Its primary advantage over peers is the sheer volume of merged activity (500 PRs/24h), which serves as a stress-test for platform stability, though this currently invites Windows/SQLite crash risks. Technically, OpenClaw differentiates itself through a plugin management system and ACP (Agent Control Protocol) focus, positioning it as a general-purpose agent framework rather than a specialized tool. Community size is the largest by volume, but this correlates with higher "noise" and a broader surface area for bugs compared to the more focused NanoClaw or ZeroClaw.

### 4. Shared Technical Focus Areas
*   **Session & State Management:** OpenClaw, NanoClaw, and ZeroClaw all prioritize session integrity, specifically addressing lock-db issues, state compaction, and fork_session policy preservation.
*   **Cross-Platform Stability:** Windows stability (OpenClaw, CoPaw, LobsterAI), SQLite concurrency (OpenClaw), and mobile adapter reliability (NanoClaw WhatsApp, NanoBot Android) are universal pain points.
*   **Sandboxing & Security:** PicoClaw, NanoClaw, and OpenClaw are actively closing guard-bypass vulnerabilities (symlink escapes, exec quoting) and refining `restrict_to_workspace` logic.
*   **Integration & Protocol Support:** Hermes Agent and LobsterAI are pushing PDF backends and A2A remote agent support, respectively, indicating a move toward specialized skill expansion and cross-agent interoperability.

### 5. Differentiation Analysis
*   **Feature Focus:** OpenClaw and Hermes Agent lead in comprehensive feature sets (model profiles, gateway LCD, PDF backends), while PicoClaw, Moltis, and LobsterAI focus on niche integrations (Feishu, Lumen harness, A2A).
*   **Target Users:** OpenClaw targets power users and self-hosters needing robust, extensible agents. NanoClaw and ZeroClaw cater to developers building specific deployment pipelines or channel integrations. CoPaw and LobsterAI appear to target a developer/early-adopter audience comfortable with rapid API changes.
*   **Technical Architecture:** OpenClaw utilizes a plugin-centric, CLI-focused architecture. NanoClaw employs a channel-adapter model. CoPaw and LobsterAI are investing heavily in Rust sidecars and IPC protocols (LobsterAI) to improve performance and stability, signaling a industry-wide shift toward memory-safe systems languages for critical agent pathways.

### 6. Community Momentum & Maturity
*   **Rapidly Iterating:** CoPaw (27 activities/24h) and NanoClaw (37 PRs/24h) are in a "sprint" mode, pushing high volumes of changes toward year-end stabilization. ZeroClaw (50 PRs) is actively clearing its backlog for a v0.8.5 release.
*   **Stabilizing:** OpenClaw, while active, is transitioning toward an LTS model (v2026.12.26), prioritizing bug fixes over new features. NanoBot and Hermes Agent are maturing their 0.5.x and 1.1.x series, respectively, with a focus on reliability and UI polish.
*   **Maintenance/Low Activity:** PicoClaw, Moltis, and NullClaw/IronClaw represent the "mature/maintenance" tier, focusing on security patches and dependency updates rather than architectural changes.

### 7. Trend Signals
*   **Security-First Refinement:** There is a decisive shift from "adding capabilities" to "hardening boundaries." The volume of guard-bypass fixes across PicoClaw, NanoClaw, and OpenClaw indicates that sandbox escape is the primary technical debt being addressed.
*   **Infrastructure as Feature:** Projects like LobsterAI and NanoClaw are treating Rust sidecars and IPC protocol upgrades as primary deliverables, recognizing that main-thread blocking and process stability are bottlenecks to user adoption.
*   **Platform Parity as a Differentiator:** The consistent focus on Windows (OpenClaw, CoPaw), Android WebViews (NanoBot), and SQLite (OpenClaw) suggests that "works on Linux/Mac" is no longer sufficient; cross-platform reliability is the key competitive differentiator in 2027.
*   **Session Economics:** The widespread discussion of "idle compaction," "context compression," and "token-budget-driven" features reflects the industry's move toward cost-aware agent operation, driven by the rising expense of LLM token usage.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

### NanoBot Project Digest
**Date:** 2027-01-01

#### 1. Today's Overview
NanoBot entered the new year with a burst of activity, recording 14 issue updates and 18 PR modifications in the last 24 hours. The project demonstrates robust maintenance velocity, with a healthy balance of bug fixes (11 merged/closed PRs) and ongoing development (7 open PRs). A notable trend today is the resolution of long-standing Android and WebUI compatibility issues alongside critical session management bugs, suggesting a focus on stabilizing the platform across diverse deployment environments before scaling new features.

#### 2. Releases
No new releases were published today. The latest commit (`e3cf538`) represents the current development head, with version `0.5.1` appearing in several issue references.

#### 3. Project Progress
Significant progress was made in three key areas today:
*   **Session Integrity:** PR #7780 successfully resolved the "fork_session" policy drop bug, ensuring that `disabled_tools`, `persist`, and `log_content` settings are preserved when forking restricted or temporary sessions.
*   **Exec Tool Safety:** PR #7775 fixed a critical regression where the ExecTool's safety guard incorrectly blocked POSIX commands (like `date`) on Linux when `restrictToWorkspace` was enabled, by skipping Windows drive/UNC matching on non-Windows platforms.
*   **Idle Compaction Stability:** PR #7781 implemented exponential backoff for idle compaction retries, preventing the system from hammering unavailable chats every minute after a failure.

#### 4. Community Hot Topics
The most discussed issue today is **#7787** ("fix(cron): jobs created from the CLI run on time but the result is silently dropped"), which highlights a synchronization gap between the CLI job scheduler and the notification gateway. Users report that reminders are created but never delivered, with the root cause traced to an "Unknown channel: cli" error in the gateway logs.
Another high-traffic thread is **#7765** ("Optional WebUI build target for older Android WebViews"), driven by developers porting NanoBot to Android AI-Lamp devices stuck on legacy WebView versions.

*   **#7787** (1 comment): [GitHub Link](https://github.com/HKUDS/nanobot/issues/7787)
*   **#7765** (4 comments): [GitHub Link](https://github.com/HKUDS/nanobot/issues/7765)
*   **#7773** (3 comments): [GitHub Link](https://github.com/HKUDS/nanobot/issues/7773) — *Policy loss during session fork*

#### 5. Bugs & Stability
Today saw the resolution of two critical stability bugs:
*   **ExecTool Path Guard (Fixed):** PR #7775 fixed the `date +%H:%M` blocking issue on Linux (#7767).
*   **Session Fork Policy (Fixed):** PR #7780 fixed the dropping of `policy` (disabled_tools, persist, log_content) during `fork_session()` (#7773).

Remaining high-severity open bugs include:
*   **#7621:** Idle compaction retries failing sessions without backoff, causing full tracebacks every minute.
*   **#4307:** Post-turn consolidation wiping the agent's own delivery messages, losing user follow-up references.
*   **#7771:** Chat Completion adapters incorrectly adding a `name` field to tool messages, causing 400 errors on strict gateways.

#### 6. Feature Requests & Roadmap Signals
Several feature PRs were merged or opened today, indicating active roadmap development:
*   **SimpleX Channel Support:** PR #7779 closed the long-requested #240, adding a decentralized, encrypted chat channel that does not require a phone number.
*   **Android Native Client:** PR #7562 (WIP) continues work on a native Kotlin & Jetpack Compose Android client, stacked on mobile LAN pairing work.
*   **WebUI Enhancements:** PR #7785 added vertical alignment and project/shared skill grouping to the WebUI catalog, improving the mobile UX for narrow portrait screens.

#### 7. User Feedback Summary
Users are actively addressing deployment friction points. The dominant pain points today are:
*   **Cross-Platform Consistency:** Ensuring the WebUI language and tray interface match across Windows, Android (via AI-Lamp), and Linux.
*   **Reliability of Background Tasks:** The CLI cron job silence issue (#7787) represents a critical UX failure where automation appears to work but fails silently.
*   **Android Longevity:** Support for older system WebViews is a blocker for deploying NanoBot as a persistent AI assistant on older hardware.

#### 8. Backlog Watch
Several important items require maintainer triage or decision:
*   **#7783:** A community member has volunteered a Linux desktop client (`nanobot-desktop`), but it has not yet been integrated or assessed by maintainers.
*   **#7719:** An optional Cloudflare Tunnel integration for the WebUI is open, which would significantly lower the barrier to remote access for self-hosted users.
*   **#6112:** A "carry request-scoped tool restrictions into child sessions" fix is open and linked to a linear issue, critical for multi-turn tool safety but currently pending merge.

**Project Health Assessment:** Healthy. High commit velocity, active bug fixing, and meaningful feature delivery (SimpleX channel) balance against a growing backlog of platform-specific compatibility issues (Android/WebUI) and reliability concerns (cron jobs). The team appears focused on stabilizing the 0.5.x series before major architectural shifts.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

Here is the Hermes Agent project digest for 2027-01-01.

### 1. Today's Overview
Hermes Agent entered 2027 with a surge of activity, recording 12 issue updates and 50 PR updates in the last 24 hours. The project is in an active development phase, balancing new feature delivery with significant stability work. The merge rate remains healthy, with 13 PRs closed against 37 still open, indicating a push toward stabilizing the v1.1.x series ahead of potential future milestones.

### 2. Releases
A single new canary release was published on December 31, 2026: **v1.1.2+canary.20261231T064742Z**.
*   **Changes:** This canary build likely contains the final set of fixes and features slated for the v1.1.2 stable release, focusing on backend refinements and platform compatibility.
*   **Breaking Changes/Migration:** As a canary build, it serves as a testing ground for the main branch; no specific migration notes were listed, but users on previous canaries should verify compatibility with their current Hermes Desktop configurations.

### 3. Project Progress
The most significant progress today was in the Desktop and Gateway sectors. On the Desktop side, **PR #181295** merged five fixes addressing the status bar rendering issue where every graphics card was being displayed, alongside other window lifecycle improvements. In the Gateway layer, **PR #173532** addressed sandbox preservation and window quit guards during update restarts, directly improving the stability and security of the Desktop application during patch cycles.

### 4. Community Hot Topics
The most discussed issue today is **#181382** ("Long agentic turns re-append the pending user message to model context on every intermediate tool round"). With 0 comments but created and updated today, it highlights a core architectural bug affecting long-running agent workflows. 
*   **#181380** is also trending, requesting an optional native `pdfc` backend for the PDF skill, promising a 7.8x–43.9x speedup over the current Python-based implementation.
*   On the PR side, **#181379** ("fix(desktop): Stop keeps a reply quiet before its first audio") received attention for its user-experience focused fix regarding voice chat silence handling.

### 5. Bugs & Stability
Stability is a major focus, with several high-severity bugs resolved or active:
*   **Critical:** **PR #173532** fixes sandbox escape risks on update restart.
*   **High:** **PR #69489** addresses the detection of native Windows destructive commands in the terminal tool, preventing accidental system harm.
*   **Active Bug:** **#141873** reports a critical "sweeper" bug where directly firing a cron job from a kanban-fenced worker lineage silently fails downstream; the issue argues the system should "refuse early or flag the execution" rather than running in the wrong process lineage.
*   **Regression:** **#100322** describes a Windows UI bug where chat transcripts fail to update until the user scrolls or refocuses, attributed to `rAF-stranded view publish`.

### 6. Feature Requests & Roadmap Signals
Feature development is robust, with several "destination-core" features merging or nearing completion:
*   **i18n/Localization:** **#37543** remains open, requesting configurable UI language support (including Chinese). This is a long-standing request likely to appear in a future v2.0 or major release.
*   **PDF Backend:** **#181381** merges the optional `pdfc` native Rust backend, signaling a major performance optimization for the productivity skills module.
*   **Matrix Gateway:** **#37553** adds a configurable inviter allowlist for the Matrix platform, moving the gateway from a "join anything" mode to a more secure, moderated state.

### 7. User Feedback Summary
Users are experiencing a mix of high performance and UI friction. The integration of the new `pdfc` backend (**#181381**) suggests a demand for speed in document processing. However, the "session contamination" bug in **#98390** (where memory tools render another session's content) and the "chat transcript stagnation" in **#100322** indicate that multi-user and long-session workflows are currently unstable, leading to frustration regarding data isolation and UI responsiveness.

### 8. Backlog Watch
Several important items require maintainer triage:
*   **#37582 (Closed):** A bug where pinned search results disappear if the session is hidden—this was closed today, but similar session-state issues remain open.
*   **#181382:** The context re-append bug needs investigation to prevent context window bloat in long agentic flows.
*   **#37543:** The i18n feature request has been open since June 2026 with no progress; it is a candidate for the backlog watchlist if translation support is a priority for the roadmap.
*   **#81120:** A "destructive loop" bug in memory mutations where successful writes bypass the loop guard; this requires a maintainer review of the degradation guard logic.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Date:** 2027-01-01
**Source:** sipeed/picoclaw @ 2026-12-31

---

## 1. Today's Overview
PicoClaw shows minimal development activity on 2027-01-01, with 3 issues and 4 PRs updated in the last 24 hours but no new releases. The project appears to be in maintenance mode, addressing critical security and stability bugs. Activity is concentrated in the core safety-guards subsystem (issues #3480, #3479) and Feishu integration (issues #3512, #3513), suggesting ongoing refinements to the agent's operational boundaries rather than feature expansion. The overall health assessment is **stable but requires attention**, with several high-severity security boundary bugs recently closed or pending.

**GitHub:** [sipeed/picoclaw](https://github.com/sipeed/picoclaw)

---

## 2. Releases
No new releases were published in the observed period. The latest tagged version remains **v0.3.1** (commit `2cf030d`), released prior to the current activity window. No breaking changes or migration notes are applicable at this time, as the project maintains its current feature set pending the resolution of outstanding bugs.

---

## 3. Project Progress
Four PRs were updated in the last 24 hours:
- **#3502 [CLOSED]** — Fixes a race condition in the channel worker queue, preventing enqueue operations during shutdown. This is a stability fix for the core messaging infrastructure.
- **#1555 [CLOSED]** — A meta-PR merging four earlier fixes (#1390, #1389, #1383, #1381) into the main branch, consolidating prior contributions.
- **#3514 [OPEN]** — Dependabot update of the golangci-lint-action from v9 to v10, a routine dependency maintenance task.
- **#3513 [OPEN]** — Fix for Feishu rich-text posts, implementing download of the top-level `files` array (previously skipped), directly addressing the user-reported attachment issue.

Progress this period is **infra- and integration-focused**, with one critical race-condition fix and one user-facing integration improvement.

---

## 4. Community Hot Topics
The most active discussions center on **safety-guard bypasses** and **Feishu integration**:

| Item | Type | Comments | Reaction | Analysis |
|------|------|----------|----------|----------|
| #3480 | Issue (Closed) | 5 | 👍: 0 | Three critical guard bypasses: workspace restriction fails for MCP tools, `edit_file`/`append_file` ignore subprocess isolation, and exec deny patterns fail when commands are quoted. Underlying need: robust path/execution sandboxing for multi-tenant or shared-agent deployments. |
| #3479 | Issue (Closed) | 5 | 👍: 0 | Workspace and path checks can be circumvented via symlinked directories, `.git` pointers, and allow-path sibling traversal. Underlying need: stricter path canonicalization and preflight validation. |
| #3513 | PR (Open) | 0 | 👍: 0 | Downloads top-level file attachments in Feishu rich-text posts. Underlying need: parity between text and file payload handling in external platform integrations. |
| #3512 | Issue (Open) | 0 | 👍: 0 | Feishu skips attachments in the top-level files array of rich-text posts. User reports agent receives file metadata but no local file. Underlying need: reliable file attachment processing for cross-platform messaging. |
| #3502 | PR (Closed) | undefined | 👍: 0 | Prevents enqueue race with worker queue closure. Infrastructure stability. |

**Key insight:** The community is actively surfacing and fixing boundary-condition security bugs. The Feishu integration issues represent the most visible user-facing pain point, while the guard-bypass issues (#3480, #3479) indicate a need for deeper sandbox hardening.

---

## 5. Bugs & Stability
**Ranked by severity (most critical first):**

1. **#3480** — [CLOSED] Guard bypasses allowing actions outside workspace/restrict_to_workspace.  
   *Severity: Critical — sandbox evasion.*  
   *Status:* Closed on 2026-12-31 after 5 comments. Fix likely merged; no open PR referenced directly, but the closure suggests resolution.

2. **#3479** — [CLOSED] Workspace/path checks circumventable via symlinks/.git pointers.  
   *Severity: High — path-escape vector.*  
   *Status:* Closed on 2026-12-31 after 5 comments. Similar critical security fix.

3. **#3512** — [OPEN] Feishu skips attachments in top-level files array.  
   *Severity: Medium — data loss/missing files.*  
   *Status:* Open since 2026-12-31. No fix PR yet; however, #3513 addresses the same integration area.

4. **#3513** — [OPEN] Fix(feishu): download file attachments in rich text posts.  
   *Severity: Medium — feature gap.*  
   *Status:* Open since 2026-12-31. PR ready for merge; may resolve #3512 upon acceptance.

**Note:** No crash reports or regressions were reported in the 24h window; the bug tally is dominated by security-boundary and integration issues.

---

## 6. Feature Requests & Roadmap Signals
No explicit feature requests were noted in the 24h activity. However, the following signals suggest near-term roadmap direction:

- **Feishurich-text attachment handling** — PR #3513 and open issue #3512 indicate the roadmap includes stabilizing external platform integrations. The next minor version (likely post-v0.3.1) may ship with full Feishu file parity.
- **Sandbox hardening** — The volume of guard-bypass fixes (#3480, #3479) suggests a roadmap priority on refining `restrict_to_workspace` and exec isolation. Future releases may introduce stricter canonicalization or configuration defaults.
- **Dependency hygiene** — PR #3514’s golangci-lint-action bump reflects an ongoing commitment to tooling and code-quality maintenance.

**Predicted next version:** If the current PRs merge cleanly, a v0.3.2 or v0.4.0 release addressing the Feishu and guard-bypass items is plausible within the next quarter.

---

## 7. User Feedback Summary
**Real user pain points and use cases:**

- **Feishu rich-text workflow:** Users sending Excel workbooks (or other files) alongside text in Feishu direct messages find the agent receives only the file name/key, with no local file available for opening. Sending the file alone works correctly. This breaks multimodal workflows that depend on concurrent text-and-file messages.
- **Workspace restriction edge cases:** Even with `restrict_to_workspace: true` (the default), advanced path-exploitation techniques (symlinks, `.git` pointers, allow-path siblings) allow access outside the intended directory. This is a concern for users deploying agents in shared or untrusted environments.
- **Exec quoting bypass:** Deny patterns for exec commands fail when the forbidden command word is quoted (e.g., `"ls"`), suggesting a parsing or validation gap that could allow unintended command execution.

**Satisfaction/Dissatisfaction:** The recent flurry of security-related closures (#3480, #3479) is likely viewed positively by power users and self-hosters, who value a tightened sandbox. The Feishu attachment gap (#3512/#3513) is a moderate dissatisfaction point for users relying on that platform, but the existence of an open PR (#3513) signals active remediation.

---

## 8. Backlog Watch
| Item | Age | Status | Maintainer Action Needed |
|------|-----|--------|--------------------------|
| **#3480** | ~2 days (created 2026-11-29, updated 2026-12-31) | Closed | Verify fix completeness; ensure tests cover the quoted-command and MCP-tool scenarios. |
| **#3479** | ~2 days (created 2026-11-29, updated 2026-12-31) | Closed | Verify symlink/.git-pointer edge cases are covered; consider hardening default config. |
| **#3513** | <1 day (created 2026-12-31) | Open (PR) | Merge the PR to close the Feishu attachment gap; update changelog. |
| **#3512** | <1 day (created 2026-12-31) | Open (Issue) | Track; confirm resolution via #3513 merge. |
| **#3502** | <1 day (created 2026-12-16) | Closed | Review test coverage for the channel-queue race condition; ensure no regression in worker shutdown paths. |

**Long-unanswered backlog:** No issues or PRs older than the 24h window were flagged as neglected; all recent activity has been addressed or is in flight.

---

*End of Digest*

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

### 1. Today's Overview
As of January 1st, 2027, NanoClaw shows signs of a healthy but transitioning project following a quiet holiday period. The system processed a significant burst of 37 Pull Requests in the last 24 hours, indicating a strong push toward year-end stabilization. While no new releases were published, the volume of merged code suggests the maintainers are finalizing the `v2026.11.0` cycle. Activity is currently elevated, driven by critical infrastructure fixes and image refreshes, rather than new ground-up features.

### 2. Releases
No new releases were tagged today. The project remains on the `v2026.11.0` release line. Users should note that the latest hardened agent images are being refreshed continuously (see "Project Progress"), but no formal version bumps or changelogs were triggered today.

### 3. Project Progress
A massive 37 PRs were merged or closed in the last 24 hours, reflecting a "sprint to the finish" mentality. Key advancements include:
*   **Channel Stability:** Significant work on the WhatsApp and iMessage adapters (`#4812`, `#4811`, `#4648`, `#4815`) to prevent queue stalls and message duplication.
*   **Infrastructure Hardening:** PR `#4814` introduced a critical timeout (`NANOCLAW_CHANNEL_SETUP_TIMEOUT_MS`) to prevent the host from hanging during boot if a channel adapter fails to initialize.
*   **Agent Runners:** PR `#4797` fixed a timing issue where answers arriving after a question expired were being dropped.
*   **Security:** PR `#2349` improved mount security by tolerating allowlist entries missing a path field.

### 4. Community Hot Topics
The most active discussion centers on the **WhatsApp adapter** (`#4812`, `#4811`, `#4815`), where three PRs were merged/developed simultaneously to solve queuing and media handling bugs. The high volume of WhatsApp activity suggests this is a primary integration pain point for the community.
Additionally, **Issue `#4809`** stands out as the most requested feature, proposing a hook to convert voice message attachments into text. This highlights a gap in the current skill-based architecture where core modifications are currently required for basic media processing.

### 5. Bugs & Stability
Stability is the dominant theme today. Several "blocker" bugs were resolved:
*   **Critical:** PR `#4814` fixes a boot hang caused by unbounded `setup()` awaiting in channel adapters.
*   **High:** PR `#4264` resolves a stranded outbound journal issue that prevented sessions from waking after a container kill.
*   **Medium:** PR `#4815` fixes HD photo handling in WhatsApp, preventing duplicate captions.
No critical crashes were reported in the last 24h, but the merging of `#4814` is essential for production stability.

### 6. Feature Requests & Roadmap Signals
The most significant roadmap signal is **Issue `#4809`** ([feature request for voice-to-text hook](https://github.com/nanocoai/nanoclaw/issues/4809)). With zero comments but high relevance to the "voice message" use case, this suggests a demand for non-destructive skill integration. Furthermore, the continuous refreshing of `agent-images` (`#4813`, `#4816`) indicates the roadmap prioritizes container security and base image updates over visible user-facing features at this time.

### 7. User Feedback Summary
User feedback, as reflected in the PR merge queue, paints a picture of an infrastructure-heavy update cycle. The community is actively resolving "quality of life" issues for integrations like iMessage and WhatsApp, where reliability varies based on local daemon status. The lack of new feature PRs (compared to bug fixes) suggests users are currently more concerned with getting existing integrations stable than adding new capabilities.

### 8. Backlog Watch
*   **Issue `#4552` (Closed Dec 31):** This issue regarding `channels` package.json drifting from skill pins was recently closed, likely resolved by the CI check introduced in PR `#4559`. It is worth monitoring to ensure the automated check prevents future drift.
*   **PR `#4814` (Merged Jan 1):** This is the critical fix for channel setup timeouts. It recently merged and represents the maintainer's immediate attention to infrastructure robustness.
*   **Issue `#4809`:** Requires maintainer triage to determine if a new hook system is the right architectural path versus skill modifications.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI Project Digest
**Generated at: 2027-01-01**
**Source: GitHub - netease-youdao/LobsterAI**

---

## 1. Today's Overview
LobsterAI exhibits minimal daily activity on 2027-01-01, with 1 issue and 3 pull requests updated in the last 24 hours. The project appears to be in a maintenance and consolidation phase rather than aggressive feature development. The single open issue (#3644) concerns A2A (Agent-to-Agent) remote agent support, while the PR activity centers on Rust infrastructure hardening and tooling unification. Overall project health is stable, with recent focus on improving underlying architecture (Rust sidecars, IPC protocols) and consolidating scheduling tools, suggesting a maturing codebase focused on reliability over rapid feature expansion.

**Activity Assessment**: Low velocity, high architectural focus.

- [GitHub Repository](https://github.com/netease-youdao/LobsterAI)

## 2. Releases
No new releases were published today. The latest releases section remains empty, indicating the project may be in a development cycle without a tagged stable release, or development occurs on the `main` branch without formal version tags.

**Release Note**: N/A

## 3. Project Progress
Three pull requests were updated in the last 24 hours, all merged or closed on 2026-12-31:

- **#3643 [CLOSED]**: Retired the legacy `lobster_schedule` and unified scheduling on DSH (Dynamic Scheduling Helper) tools. This advances conversation and panel view polish, reducing technical debt and unifying the scheduling API across the codebase.
- **#3645 [OPEN]**: Introduces a hardened Rust sidecar workspace with a 4-crate structure (`lobster-ipc`, `lobster-file-snapshot`, `lobster-remote-net`, `lobster-companion-native`), a framed binary payload IPC protocol (supporting up to 16 MiB), and main-thread stall fixes. This represents a significant infrastructure upgrade for performance and stability.
- **#3257 [OPEN]**: Adds MiniMax M3.1 Flash to the built-in MiniMax provider defaults, including image and thinking support with a 1M context window.

**Progress Summary**: Focus on Rust infrastructure hardening, tooling unification, and provider expansion.

- [PR #3645](https://github.com/netease-youdao/LobsterAI/pull/3645) - Rust sidecar & IPC hardening
- [PR #3643](https://github.com/netease-youdao/LobsterAI/pull/3643) - Schedule tools unification
- [PR #3257](https://github.com/netease-youdao/LobsterAI/pull/3257) - MiniMax provider expansion

## 4. Community Hot Topics
The most active discussion today centers on **Issue #3644** ("会支持A2A远端agent吗" - Will A2A remote agent be supported?), created and updated on 2026-12-31 with 1 comment and 0 likes. A2A is a emerging protocol for agent interoperability; the community is actively questioning support for remote agents, indicating a need for standardized cross-agent communication.

Additionally, **PR #3645** and **PR #3643** are the most interacted pull requests, though comments are marked "undefined," suggesting automated or minimal human interaction.

**Hot Topic Analysis**: The A2A support question reflects a broader industry trend toward agent ecosystems and interoperability. Users are looking for LobsterAI to integrate with or support standard agent communication protocols, which could be a differentiator in the AI assistant landscape.

- [Issue #3644](https://github.com/netease-youdao/LobsterAI/issues/3644)
- [PR #3645](https://github.com/netease-youdao/LobsterAI/pull/3645)
- [PR #3643](https://github.com/netease-youdao/LobsterAI/pull/3643)

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported in the last 24 hours. The closed PR #3643 ("unify schedule tools and polish conversation and panel views") likely addresses stability and UI consistency improvements, though no explicit bug reports were logged today. The new Rust sidecar in PR #3645 introduces a hardened IPC protocol, which proactively addresses potential stability concerns in inter-process communication.

**Stability Status**: No critical bugs reported; recent PRs focus on preventive hardening and polish.

## 6. Feature Requests & Roadmap Signals
User-requested features and roadmap signals today are dominated by the A2A remote agent inquiry in Issue #3644. The addition of MiniMax M3.1 Flash in PR #3257 signals the project's commitment to supporting diverse LLM providers with advanced capabilities (multimodal, thinking, large context). The unifying of schedule tools in PR #3643 suggests a roadmap focused on improving task automation and agent scheduling workflows.

**Predicted Next Version Features**: Based on current activity, the next release may include enhanced A2A compatibility, further Rust sidecar refinements, and expanded provider support following the MiniMax pattern.

## 7. User Feedback Summary
Real user pain points today center on **inter-agent communication and protocol support**. The question about A2A support indicates users want LobsterAI to participate in broader agent networks, not just function as an isolated assistant. There is also implicit demand for improved scheduling stability (addressed in PR #3643) and high-performance Rust-based sidecars (PR #3645) for handling complex tasks without main-thread blocking.

**Satisfaction Signals**: The focus on "polish" and "hardened" infrastructure suggests maintainers are responding to power-user needs for reliability and performance, while the A2A question reveals a desire for ecosystem integration.

## 8. Backlog Watch
- **Issue #3644** (2026-12-31): Open for 1 day. Requires a maintainer response regarding A2A protocol support plans. This is the most urgent backlog item, as it touches on the project's long-term architecture and interoperability strategy.
- **PR #3257** (2026-12-01): Open for ~31 days. Adds MiniMax M3.1 Flash to defaults. Lacks comments but requires maintainer review/merging to complete the provider expansion.
- **PR #3645** (2026-12-31): Open since yesterday. Represents a major infrastructure change; maintainer attention needed to validate the Rust workspace integration and IPC protocol.

**Maintainer Action Items**: Prioritize a design decision or roadmap update for Issue #3644 (A2A support), and review/merge PR #3257 to close the MiniMax provider gap.

---
*Data snapshot captured from GitHub API. All links point to netease-youdao/LobsterAI.*

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis Project Digest
**Generated on:** 2027-01-01
**Source:** [github.com/moltis-org/moltis](https://github.com/moltis-org/moltis)

---

### 1. Today's Overview
Moltis shows minimal activity as we begin 2027. The project recorded zero issues or pull requests updated in the last 24 hours, with one newly opened PR currently pending review. No new releases were published. The overall status suggests a quiet period, likely due to the holiday season or a stabilization phase following recent development. The lone open PR indicates ongoing work on integrating the Lumen harness, but without recent merges or issue activity, the project appears to be in a low-traffic maintenance mode rather than an active development sprint.

### 2. Releases
No new releases were published today. The project has no tagged versions available in the latest release data. Users should rely on the main branch or the most recent stable build available in the repository's release section. No breaking changes or migration notes are applicable at this time.

### 3. Project Progress
The most significant development today is the opening of **PR #1434**, which proposes adding **Lumen** as an opt-in harness for Moltis. This feature leverages Moonkit's model contracts, catalog, and setup helpers, requiring integration with `moltis-gateway/moonkit-runner`. The PR description notes that Moltis can be built with this runner to opt into Lumen for eligible streams and callback-free operations. No other PRs were merged or closed today, meaning the codebase remains at its pre-PR state with this contribution awaiting maintainer review.

### 4. Community Hot Topics
The only community activity is the newly opened **PR #1434** referenced above. With zero comments and no 👍 reactions recorded, the PR has not yet garnered community attention or feedback. As the newest item in the feed, it represents the current focal point for maintainers and interested contributors. No open issues exist to drive discussion, so this PR serves as the primary indicator of community interest at this moment.

### 5. Bugs & Stability
No bugs, crashes, or regressions were reported today. The issue tracker shows zero open items, and the lack of new activity suggests the project is currently stable with no outstanding defects in the reporting pipeline. The single open PR does not appear to address bug fixes based on its feature-focused summary. Users can expect a stable experience, though the long-term impact of the Lumen integration on existing functionality remains to be seen.

### 6. Feature Requests & Roadmap Signals
The primary roadmap signal today is the **Lumen harness integration** proposed in PR #1434. This feature represents a strategic expansion of Moltis' agent capabilities by adopting Moonkit's architecture. While no explicit user feature requests are documented in the absence of issues, the opt-in nature of this harness suggests it targets developers seeking callback-free stream processing and enhanced contract management. If merged, this could pave the way for future Moonkit-aligned capabilities, though no timeline for subsequent versions is indicated.

### 7. User Feedback Summary
With no user-reported issues or feedback captured today, it is difficult to extract concrete pain points or satisfaction trends. The zero activity across all metrics may indicate a satisfied user base with no pressing problems, or simply a lull in engagement. The single PR's focus on opt-in harness integration implies the project is positioning itself for extensibility rather than addressing immediate user complaints. Prospective users should monitor the PR's progression for clues on how this affects the core experience.

### 8. Backlog Watch
The project maintains a clean backlog with zero open issues and zero closed issues from today, meaning there are no long-unanswered items demanding maintainer attention at this time. The open PR #1434 is the primary item requiring review; however, its recent creation (today) suggests it has not yet accumulated neglect. Maintainers have a clear runway with no pressing backlog, though they should ensure the Lumen PR receives timely feedback to keep the project moving forward.

---

**Project Health Assessment:** ✅ **Healthy** - Minimal but positive activity; no critical issues; single focused development PR.

**Key Links:**
- [PR #1434: feat(agents): add Lumen as an opt-in harness for Moltis](https://github.com/moltis-org/moltis/pull/1434)
- [GitHub Repository](https://github.com/moltis-org/moltis)
- [Issues Page](https://github.com/moltis-org/moltis/issues)
- [Pull Requests Page](https://github.com/moltis-org/moltis/pulls)

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

**CoPaw Project Digest**
**Date: 2027-01-01**
**Project: agentscope-ai/QwenPaw**

### 1. Today's Overview
CoPaw continues its rapid development cycle, recording 27 total activities (10 Issues, 17 PRs) in the last 24 hours. The project exhibits high velocity with a mix of critical bug fixes, infrastructure improvements, and experimental features. The ratio of open Issues to merged PRs remains balanced, indicating active maintenance. However, the presence of several "first-time-contributor" labels suggests a healthy onboarding pipeline, though the volume of updates may strain reviewer capacity.

### 2. Releases
No new releases were published today. The latest codebase sits at commit `f1489f0d`, reflecting the state of the `main` branch. Users are advised to track the `main` branch for the latest fixes, as the project appears to be in a continuous delivery model rather than versioned point releases.

### 3. Project Progress
Significant progress was made in developer experience and runtime efficiency. The most impactful merged change is **PR #9583**, which optimizes chat history fork capability lookups, eliminating N+1 SQLite round trips that were causing session switch latency (5–13s on network-backed workspaces). Infrastructure improvements include **PR #9558**, which decouples worker startup from platform connectivity to prevent termination on slower machines, and **PR #9595**, which fixes shared Anthropic client lifecycle bugs. On the frontend, **PR #9417** adds full-duplex voice chat with agent handoffs, expanding natural interaction modalities.

### 4. Community Hot Topics
The most discussed Issue is **#9596** ([Bug] QwenPaw Console fails to start — ChunkLoadError), with 3 comments. This critical frontend bug prevents users from accessing the Console UI, blocking the entire workflow. On the feature front, **#9527** explores "task- and phase-driven ephemeral Agent Teams," signaling a shift away from static organizational charts toward dynamic, task-specific collaboration. Active PRs include **#9597** (loading `run_tool_batch` on demand) and **#9594** (fixing shell output encoding), both marked as size/M and focused on performance and reliability.

### 5. Bugs & Stability
Today saw a surge in bug reports, primarily concerning Windows compatibility and output handling.
*   **#9586**: `execute_shell_command` mis-decodes mixed UTF-8/CP936 output on Windows (2.3.1.post1). **Fix PR #9594** is open and addresses the root cause.
*   **#9579**: Read-only mount ACE on user home breaks Chromium/Electron apps. **Fix PR #9591** is open, validating targets to prevent inheritable AppContainer grants.
*   **#9592**: `run_tool_batch(last_only=True)` returns intermediate text incorrectly. **Fix PR #9593** is open.
*   **#9596**: Console ChunkLoadError (404 on assets) renders the UI non-functional.

### 6. Feature Requests & Roadmap Signals
User requests highlight a trend toward modularity and provider flexibility.
*   **#9584**: Request to load tool schemas on demand for delegated tasks, reducing unnecessary context.
*   **#9588**: Addition of `aiapi.network` as a built-in provider, indicating demand for diverse API gateways.
*   **#9589**: Addition of `Voight` provider for Qwen, GLM, Mistral, and Muse models.
*   **#9527**: The exploration of ephemeral agent teams suggests a roadmap move toward dynamic, task-focused agent orchestration.

### 7. User Feedback Summary
Users are experiencing tangible performance and compatibility issues. The most prominent pain point is the **Console startup failure** (#9596), which prevents any UI-based troubleshooting. On Windows, **encoding errors** (#9586, #9579) are causing "mojibake" and breaking related desktop applications. There is also frustration regarding **session switch latency** (#9582) on network workspaces, where CPU remains idle while threads block on catalog operations. Conversely, users are enthusiastic about the new **voice chat** capabilities (#9417) and the potential for **dynamic team structures** (#9527).

### 8. Backlog Watch
Several long-standing or critical items require maintainer triage:
*   **#9596** (Console ChunkLoadError): Open since today; blocking the primary user interface.
*   **#9582** (Session switch performance): Open since today; impacts hosted platform usability.
*   **#9527** (Ephemeral Agent Teams): Open since 2026-12-28; a significant architectural proposal needing discussion.
*   **#9585** (Runtime session messaging routing): Open since today; marked XXXL size, indicating a major architectural feature WIP.
*   **#9590** (Session deletion retention): Open since today; a policy refinement request for session cleanup logic.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

### **ZeroClaw Project Digest - 2027-01-01**

**1. Today's Overview**
ZeroClaw is currently in a high-intensity development sprint, with 16 open issues and 50 open pull requests updated in the last 24 hours. The project is actively addressing critical infrastructure gaps and refining core agent capabilities. Activity is dominated by configuration stability, provider reliability, and WhatsApp/Web channel enhancements. Despite the high volume of open items, the sheer volume of merged activity (indicated by the 50 PRs updated today) suggests a focused effort to clear the backlog and stabilize the v0.8.5 release cycle.

**2. Releases**
No new releases were published today. The latest stable version remains v0.8.5, which is currently the subject of active bug fixing and configuration cleanup. The team is prioritizing the resolution of "inert" config keys and runtime bugs before a subsequent patch release.

**3. Project Progress**
A significant portion of today's 50 PR updates focused on infrastructure and developer experience. Key advancements include the implementation of session-scoped prompt attachments (#13909) and the integration of the final approval and recovery stack for session management (#13861). Additionally, PR #13921 addressed a critical umask security issue by making the config folder private, preventing configuration file edits from failing under standard Linux umask settings.

**4. Community Hot Topics**
The most discussed issue is **#10780**, which addresses the lack of proactive token-budget-driven context compaction, a feature removed in v0.8.5. This has spawned follow-up **#10781**, regarding inert configuration keys. On the PR side, **#13907** is highly active, introducing a `/compact` command for interactive history management. The WhatsApp Web channel remains a focal point, with **#10976** (mentions broken) and **#12598** (replied as quoted) being the most relevant feature/bug items.

**5. Bugs & Stability**
Critical stability bugs are concentrated in the runtime and config layers. **#9859** reports that distroless release images are missing `/bin/sh`, breaking the `runtime.shell` webhook—a blocker for automation. **#13898** details a failure to reload the daemon upon remote config changes. **#12396** confirms that `history_pruning.keep_recent` and `collapse_tool_results` are "dead config knobs," leaving users with non-functional settings. Fix PRs exist for the umask issue (#13921) and the shell webhook (#9859 is the tracker, awaiting implementation).

**6. Feature Requests & Roadmap Signals**
Feature requests signal a move toward better session persistence and cross-platform compatibility. **#13266** requests file attachment support for Mattermost, while **#13477** adds provider selection capabilities for ZeroCode sessions. The "[Tracker]" issues (#10339, #10570, #10405) indicate a coordinated effort to implement shell approval policies and memory continuity, suggesting these will likely define the next major version's core value proposition.

**7. User Feedback Summary**
Users are experiencing friction from "silent" configuration failures. The most cited pain point is the inert nature of `history_pruning` settings, where users adjust `keep_recent` or `collapse_tool_results` expecting token savings but see no effect. Another major dissatisfaction is the broken mention functionality in WhatsApp Web (#10976), which hinders group coordination. There is also a clear demand for better tooling to manage context limits, as evidenced by the high engagement on context compression issues.

**8. Backlog Watch**
Several "tracker" issues require immediate maintainer attention to unblock implementation. **#10339** (Shell V1 Approval Policy) and **#10570** (Memory Continuity for ACP sessions) are coordination trackers that link to numerous dependent PRs. **#13898** (Remote config reload) is a usability blocker affecting operational workflows. Additionally, **#13906** (warn about ignored history pruning) is a low-effort PR that would immediately improve user trust in the configuration system.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*