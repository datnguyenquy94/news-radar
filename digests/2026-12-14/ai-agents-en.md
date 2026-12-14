# OpenClaw Ecosystem Digest 2026-12-14

> Issues: 207 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-14 13:39 UTC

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

# OpenClaw Project Digest
**Generated:** 2026-12-14

## 1. Today's Overview
OpenClaw (github.com/openclaw/openclaw) exhibits extremely high daily activity with 207 issues and 500 PRs updated in the last 24 hours. The project is currently in active development with 3 new releases pushed today (v2026.12.12-beta.3, v2026.12.11, and v2026.11.33). The merge rate is robust with 233 PRs merged/closed, though 267 remain open. Newcomer contributions are steady, with 5 PRs merged today alone. The "clawsweeper" triage workflow is heavily utilized, tagging issues for needs-maintainer-review, needs-security-review, and product decisions. Overall project health appears strong given the volume of contributions, though the sheer number of open issues (191 active) suggests sustained development pressure.

## 2. Releases
Three new releases were published today:

*   **v2026.12.12-beta.3**: Focuses on persistent reasoning stability. Highlights include keeping GPT-6.3 Astra chats responsive when switching Persistent reasoning on/off, restoring deadlines when reopening compacted conversations, and delivering completed tool results to original responses after compaction. This is a beta release.
*   **v2026.12.11**: A stable release featuring group tool and media permission fixes that follow the requester for the current turn, voice-note delivery improvements for WhatsApp and Discord, and gateway restart resilience to preserve working state.
*   **v2026.11.33**: Described as a gateway-only `extended-stable` release (equivalent to LTS), incorporating critical security updates, reliability fixes, performance improvements, and new model support from the end of November 2026.

## 3. Project Progress
A significant wave of PRs were merged/closed today (233 total). Key advances include:
*   **Compaction & Summarization**: PR #214648 persists the compaction summarizer usage and includes it in cost rollups, ensuring summary model tokens are accurately costed.
*   **Session Stability**: PR #219705 allows lean Gateways to recover from timed-out tasks without restart; PR #218051 fixes `/usage cost` counting for older records.
*   **Platform Specifics**: PR #217788 keeps queued WhatsApp group context after restart; PR #220225 adds ClawHub plugin recommendations to the iOS app.
*   **Infrastructure & Security**: PR #221976 patches vulnerable Vercel CLI dependencies; PR #219424 keeps npm locks available for Nix stable builds.
*   **UI/UX**: PR #222432 reduces freezes when scrolling long chats; PR #222431 reports queued chat input counts in session history.

## 4. Community Hot Topics
The most active discussions today center on session state and delivery reliability:

*   **Issue #116201** (59 comments): "Realtime voice work can retain unbounded provider and consult state." A P2 bug regarding resource limits in realtime voice sessions retaining superseded consult work and large frames.
*   **Issue #185111** (24 comments): "Large-session context reads scan full transcript before applying model-context limits." A P1 behavior bug causing 19-25 second snapshot reads on large Telegram sessions.
*   **PR #222424** (0 comments, new): "fix: tell WebChat senders to remove stray clawhub instead of dropping the destination." Addresses a placeholder field issue in WebChat messaging.
*   **PR #219351** (0 comments): "fix: stop requesting Claude CLI Fast after Anthropic declines it." Handles Fast-mode rejection when usage credits are turned off.

## 5. Bugs & Stability
Today saw numerous bug fixes and ongoing stability concerns:

*   **Critical/Crashes**: PR #219705 fixes a crash-loop issue on low-memory Gateways where timed-out tasks leave the Gateway unable to read state.
*   **Session State/P2**: Issue #217697 reports "Repeated models.list RPC calls and session-row projection stall the Gateway main thread" (5 stalls, 1,048s total). Issue #203134 describes a session wedged on "SQLite session entry changed before lifecycle upsert" requiring a Gateway restart to clear.
*   **Permission/Routing**: Issue #46786 (9 comments) persists regarding `tools.elevated.enabled: true` breaking exec routing logic, routing all `exec` calls to the gateway host instead of sandbox.
*   **Delivery/Compaction**: Issue #218623 fixes returning the final answer when a follow-up waits for a command; PR #222408 ensures manual compaction finishes when a delivery message separates a tool call from its result.

## 6. Feature Requests & Roadmap Signals
Feature requests indicate a focus on search, integration, and platform coverage:

*   **Issue #206611**: Opt-in semantic search for Knowledge, reusing memory embeddings and falling back to keyword search.
*   **Issue #217103**: "Knowledge: Learn from Mail" expansion to accept any Gmail-shaped reader, not just Composio-integrated ones.
*   **Issue #10687**: "Fully dynamic model discovery" for providers with fast-moving catalogs (OpenRouter), moving beyond static model lists.
*   **Issue #128153**: Request for zero-config fallback for Web Search and OS File System skills when using free LLM provider keys.

## 7. User Feedback Summary
Users are experiencing significant friction around session management and platform-specific delivery:
*   **Session "Bloat" and Staleness**: Multiple issues (#116201, #185111, #203134) describe sessions growing unbounded, incurring severe latency (25s reads), or becoming wedged in SQLite, requiring restarts.
*   **WhatsApp & Group Context**: Issues #196512 and #217788 highlight E2EE crypto state failures on reload/restart and the need to preserve group context across restarts.
*   **Permission Confusion**: Persistent confusion around `tools.elevated.enabled` and `tools.exec.mode=auto` where auto-reviewers are bypassed or all commands route unexpectedly.
*   **Platform Deltas**: iOS users report missing plugin recommendations and collapsed code blocks; Android users face TLS pin mismatch loops; Linux users deal with uninstall service remnants.

## 8. Backlog Watch
Several important items require maintainer attention:

*   **Issue #116201** (59 comments, last updated today): High-comment bug on realtime voice state retention. Needs a live reproduction or definitive fix.
*   **Issue #185111** (24 comments): Large-session context read performance. A beta-blocker impacting long-lived Telegram sessions.
*   **PR #218623** (0 comments, opened Dec 11): Fix for returning final answers during command waits. Still "waiting on author" or pending review despite being created 3 days ago.
*   **PR #219705** (0 comments, opened Dec 12): Fix for lean Gateway recovery. Ready for maintainer look but no activity recorded today beyond the creation.
*   **Issue #10687** (11 comments, opened Feb 2026): Feature request for dynamic model discovery. Long-standing request with community interest (4👍) but no apparent progress in the last year of data.

---

## Cross-Ecosystem Comparison

### 1. Ecosystem Overview

The 2026-12-14 digest reveals a fragmented but highly active open-source ecosystem for personal AI agents and assistants. Projects range from large, core infrastructure efforts like **OpenClaw** (averaging 700 daily activities) to specialized, lower-volume tools like **NullClaw** and **IronClaw** (focused on security hardening). The landscape is characterized by a tension between rapid feature development and security stability, with most projects in active development sprints preparing for year-end releases. While core platforms prioritize session management, cross-platform compatibility, and provider integration, security-focused sub-projects are responding to a surge in reported policy bypasses and sandbox escapes, indicating a maturing concern for "safety by design" across the stack.

### 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Release Status | Health Score* |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 207 | 500 | 3 releases (1 beta, 1 stable, 1 LTS) | **Extreme** (High velocity, active maintenance) |
| **CoPaw** | 26 | 30 | Beta v2.3.1 (in verification) | **High** (Active sprint, focused bugs) |
| **NanoBot** | 18 | 26 | 0 releases (dev sprint) | **Moderate** (High PR merge rate, stabilizing) |
| **NanoClaw** | 11 | 13 | v2026.11.0 (mature) | **Moderate** (Focused on dependency upgrades) |
| **LobsterAI** | ~5 (est.) | 24 | 0 releases (patches) | **Moderate-High** (Rapid UI/login fixes) |
| **PicoClaw** | 9 | 2 | 0 releases (security bugs) | **Critical** (3 critical bugs introduced) |
| **Hermes Agent** | 13 | 50 | Canary v1.0.3 | **High** (Rapid feature velocity) |
| **Moltis** | 0 | 6 | 0 releases (active dev) | **Stable** (Polish & relay integration) |
| **ZeroClaw** | 19 | 50 | v0.9.1 (major release) | **High** (Feature-rich, security focus) |
| **IronClaw** | 3 | 0 | Current version | **Critical** (3 new security issues) |
| **NullClaw** | 5 | 1 | v2026.5.29 | **Critical** (Security bypass surge) |
| **OpenClaw (sub)** | - | - | - | - |

*Health Score is a qualitative assessment based on activity volume, release stability, and issue severity distribution.

### 3. OpenClaw's Position

OpenClaw dominates the ecosystem as the primary reference point, exhibiting extreme daily activity (707 total updates) and a robust release cadence of three versions in 24 hours. **Advantages vs. Peers:** Its sheer volume of contributions dwarfs competitors, indicating a large, mature contributor base. **Technical Approach:** Unlike peers focusing on specific channels (Telegram, WhatsApp) or UI skins, OpenClaw operates as a "core reference," integrating persistent reasoning, gateway resilience, and compaction summarization across diverse models and platforms. **Community Size:** It is the clear outlier; projects like NullClaw (5 issues) and IronClaw (3 issues) represent niche security audits, whereas OpenClaw functions as a full-platform ecosystem with 191 active issues and steady newcomer contributions (5 PRs merged daily).

### 4. Shared Technical Focus Areas

Several critical requirements emerge across the landscape, suggesting shared pain points:
*   **Session State & Stability:** OpenClaw, CoPaw, Hermes Agent, and ZeroClaw all report issues regarding session "bloat," staleness, or wedging in SQLite, requiring restarts or risking data loss.
*   **Cross-Platform & Gateway Resilience:** OpenClaw, NanoClaw, and Hermes Agent prioritize "gateway restart resilience" and "lean gateway" recovery, indicating a distributed architecture challenge.
*   **Security Hardening & Policy Enforcement:** IronClaw, NullClaw, and PicoClaw are currently experiencing acute security crises involving sandbox escapes, policy bypasses, and command injection vulnerabilities, highlighting a cross-project need for robust tool invocation guards.
*   **Provider & Model Integration:** OpenClaw, ZeroClaw, and CoPaw focus on dynamic model discovery, fallback clamping, and provider aliasing, reflecting the complexity of managing diverse LLM back-ends.

### 5. Differentiation Analysis

*   **Feature Focus:** The ecosystem splits between **Platform Coverage** (OpenClaw, CoPaw, LobsterAI focusing on WhatsApp, Telegram, iOS/Android integration) and **Core Infrastructure/Security** (IronClaw, NullClaw, PicoClaw focusing on sandbox integrity and policy enforcement).
*   **Target Users:** 
    *   **OpenClaw/CoPaw/ZeroClaw:** Generalist AI agent builders and power users requiring multi-platform control and complex workflows.
    *   **NanoBot/Hermes Agent:** Developers and advanced users seeking specific channel integrations (Telegram) or desktop productivity tools.
    *   **IronClaw/NullClaw/PicoClaw:** Security researchers and constrained-device operators where safety and low-level control are paramount.
*   **Technical Architecture:** 
    *   **OpenClaw** employs a "clawsweeper" triage workflow and persistent reasoning stacks.
    *   **LobsterAI/NanoBot** emphasize WebUI and mobile PWA refinements.
    *   **IronCull/NullClaw** utilize crate-level kernel isolation (`shell_core.rs`, `auto_approve.rs`) for granular policy control.

### 6. Community Momentum & Maturity

**Rapidly Iterating (High Velocity):** OpenClaw (700+ daily activities), ZeroClaw (v0.9.1 release sprint), Hermes Agent (50 PRs merged), and CoPaw (30 PRs updated) are in intense development sprints, pushing frequent updates and beta releases.
**Stabilizing/Maintenance Mode:** NanoClaw (focused on OneCLI upgrades), Moltis (polish and relay integration), and to an extent NanoBot are maturing, focusing on bug fixes, dependency upgrades, and UI stabilization rather than major new features.
**Critical/Urgent:** IronClaw and NullClaw are in "fix-it" mode, driven by newly discovered vulnerabilities, representing the most acute but least feature-rich segment of the ecosystem.

### 7. Trend Signals

*   **Security-First Regressions:** A notable trend is the re-emergence of "fail-open" and "bypass" bugs (PicoClaw, NullClaw, IronClaw) following feature releases, suggesting that velocity is outpacing safety audits. The concentration of CWEs (636, 862, 863) across projects indicates a systemic need for better input sanitization and sandbox enforcement patterns.
*   **Internationalization & Login Barriers:** LobsterAI's struggle with non-China phone number logins highlights a growing pains issue as projects scale globally. The "walled garden" effect of region-locked authentication is a significant friction point for open-source projects aiming for universal adoption.
*   **Gateway & Session Decoupling:** There is a clear industry shift toward decoupling the "gateway" (the runtime state holder) from the "client" (the UI), driven by the need for session stability across restarts and low-memory devices (OpenClaw, NanoClaw, Hermes Agent). This architecture is becoming a differentiator for production-grade deployments.
*   **Beta-to-Stable Pipelines:** Projects like CoPaw and ZeroClaw are actively managing "release-duty verification" phases, indicating a professionalization of the open-source release cycle, with betas undergoing rigorous bug hunting before stable tags are applied.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

**NanoBot Project Digest - 2026-12-14**

### **1. Today's Overview**
NanoBot shows healthy development momentum with 44 total activities in the last 24 hours (18 issues + 26 PRs). The project is in an active release cycle, with significant UI and WebUI refinements merging today. However, the issue queue is dominated by Telegram and WebUI bugs, alongside configuration challenges for proxy and fallback models. The lack of new releases (0) suggests the team is focusing on stabilizing the current main branch rather than tagging versions.

### **2. Releases**
No new releases were published today. The project appears to be in a development sprint focused on merging a high volume of PRs (26 in 24h) into the main branch. Users should expect the next release to incorporate the bug fixes and features currently under review.

### **3. Project Progress**
A significant wave of WebUI and agent fixes merged today, totaling over 2,000 lines of code changed.
*   **WebUI Polish:** PRs #7299 and #7298 resolved mobile language menu clipping and Android rotation lock issues, improving the mobile PWA experience.
*   **Agent Stability:** PRs #7305 and #7309 addressed shell environment stability (exporting PATH and handling repetitive commands) and prompt behavior.
*   **Session Management:** PR #7306 represents a major refactor, rebuilding subagents as promotable background sessions, reducing code complexity while improving architecture.

### **4. Community Hot Topics**
*   **Telegram Feature Gap (High Activity):** A cluster of open issues (#7290, #7289, #7294, #7291, #7292) revolve around the Telegram channel. Core gaps include the inability to deliver reasoning, coalesce tool hints, preserve quote context, and auto-generate topic titles. The community is actively requesting parity with other channels (WebSocket/Linear).
*   **WebUI Mobile UX:** Issues #7283 and #7285 (both closed today) highlighted mobile language menu clipping and PWA rotation lock problems, indicating a strong focus on mobile-first improvements.

### **5. Bugs & Stability**
*   **Critical Regression:** Issue #7311 reports that `bot.sessions.clear()` leaves stale idle summaries in the next system prompt, risking context confusion.
*   **Model-to-Tool Boundary:** Issue #7284 (closed today via PR #7288) addressed a regression where uploaded images were visible to the model but lacked file paths for forwarding—a significant workflow breakage.
*   **Execution Guard Bypass:** Issue #7293 is a security-relevant bug where `exec` deny/allow lists only apply when `restrictToWorkspace` is true, potentially leaving systems unsafe with default settings.

### **6. Feature Requests & Roadmap Signals**
*   **File Management:** Issue #6822 (open since November) requests a built-in file manager for Docker deployments, highlighting a common pain point for self-hosted users.
*   **A2A Protocol:** PR #216 is a long-standing open feature adding A2A Protocol support for agent-to-agent communication, indicating a roadmap focus on interoperability.
*   **Fallback Model Clamping:** Issue #7313 warns that adding fallback models silently clamps the context window, a technical debt issue that needs developer attention before the feature stabilizes.

### **7. User Feedback Summary**
Users are experiencing a mix of frustration and refinement needs. The removal of the "unified session" feature (Issue #7184) caused significant user dissatisfaction, described as a "disappointment" breaking months of workflow. Conversely, the development team is actively resolving mobile usability bugs (#7283, #7285) and image forwarding issues (#7284), suggesting a push to improve the production readiness and daily usability of the WebUI.

### **8. Backlog Watch**
*   **#7313 (Fallback Models):** Open since today. Maintainers need to address the silent context window clamping to prevent user sessions from becoming uncompactable unexpectedly.
*   **#6822 (File Manager):** Open since November 27th. This is a high-priority "p2" request for basic file upload/download capabilities, essential for Docker deployment usability.
*   **#216 (A2A Protocol):** Open since February. While mature in design, this requires maintainer review to merge and integrate into the core channel layer.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent Project Digest
**Date:** 2026-12-14

## 1. Today's Overview
Hermes Agent is experiencing a highly active development day, with 50 pull requests merged or closed and 13 issues updated in the last 24 hours. The project released canary.20261214T070524Z-v1.0.3, marking a stable v1.0.3+canary build. A significant portion of today’s activity centers on desktop session management, kanban dispatch caps, and Telegram profile integration, indicating a push toward stability and cross-platform reliability ahead of the new year.

## 2. Releases
*   **New Release:** `canary.20261214T070524Z-v1.0.3` (v1.0.3+canary, December 14, 2026).
*   **Changes:** This canary build includes numerous bug fixes and feature additions merged throughout the day. While the official release notes are sparse in the provided data, the volume of merged PRs suggests this release consolidates significant backend and desktop fixes.
*   **Breaking Changes/Migration:** None flagged in the release metadata; however, users should be aware of the kanban dispatch cap fixes (see Bugs & Stability) which may alter the behavior of the dashboard's "nudge dispatch" functionality.

## 3. Project Progress
Today saw a massive influx of merged contributions (17 PRs closed, 33 still open but active), focusing on three main areas:
*   **Desktop Session Stability:** PR #169824 addresses a critical memory leak/performance issue where the renderer accumulated `$sessionStates` entries indefinitely. PR #169831 fixes config snapshot issues on the Agent page.
*   **Gateway & Session Management:** PR #169834 ensures pending goal continuations are processed correctly, and PR #168069 (merged recently) deals with session compression and revision fencing.
*   **Telemetry & Provider Support:** PR #169827 routes GPT-6.3 Astra on Bedrock, and PR #169725 introduces usage routing features so users can see which account pays for each route.

## 4. Community Hot Topics
The most discussed issues today revolve around **Windows usability** and **Kanban enforcement**:

*   **#169584 (Windows Cron Flash):** A P3 bug where every cron tick spawns a black console window on Windows. With "watchdog-style jobs," users report ~850 flashes per day. This is a top complaint for Windows power users.
*   **#143222 / #143222 (Kanban Cap Bypass):** Despite PR #143223 being merged to fix the dispatch endpoint, the issue remains highly relevant. Users report the Kanban dashboard's "nudge dispatch" bypasses `max_in_progress` caps, leading to system overload. This is the most-upvoted open issue (👍: 1) regarding configuration integrity.
*   **#169408 (Desktop Model Switch):** A P2 blocker where switching models on a running session fails with `revision_conflict` or `stale_generation` errors, locking users into their current model.

## 5. Bugs & Stability
Severity ranking based on user impact and recurrence:

1.  **Kanban Dispatch Cap Bypass (Critical/High):** Issue #143222 details how the dashboard `POST /dispatch` endpoint ignores `kanban.max_in_progress` config. While PR #143223 fixes the CLI path, the dashboard bypass persists as a recurring theme (also seen in #81381). **Fix PR #143223 exists.**
2.  **Desktop Session Locking (High):** Issue #169408 describes the inability to switch models on running/wedged sessions, forcing users to abandon sessions or work around the error. No merge yet.
3.  **Telegram Profile Errors (Medium):** Issue #169820 reports that switching models in Telegram sessions fails with profile-scope errors on multiplexed gateways.
4.  **Windows Cron Spam (Medium/Low):** Issue #169584 is an annoyance affecting daily usability on Windows but not a crash.

## 6. Feature Requests & Roadmap Signals
Several P3 features were merged or opened today, signaling near-term roadmap direction:
*   **Usage Transparency:** PR #169725 (`hermes usage --routes`) is a highly requested feature allowing users to see which account pays for each route before dispatching.
*   **Telephony Improvements:** PR #169833 improves the telephony skill by requiring user approval before dialing and fixing voicemail reporting.
*   **Desktop Polish:** PR #169828 adds "word ripple" effects to chat overlays, and PR #169818 requests SDK enhancements for tool-panel plugins.
*   **Maintenance Pause:** Issue #147005 requests a temporary `hermes pause` mechanism distinct from the global emergency stop, a likely candidate for future v1.x releases.

## 7. User Feedback Summary
*   **Satisfaction:** The community is highly active, with 50 PRs merged today indicating rapid development velocity. The new release is well-received in terms of feature velocity.
*   **Dissatisfaction/Pain Points:** The primary friction is **cross-platform consistency**. Windows users suffer from cron console flashes; Linux/macOS users face session model-switching blockers; and all users contend with the Kanban dashboard ignoring safety caps. There is a strong demand for better "maintenance modes" and **config respect** across all UIs (Dashboard vs. CLI).

## 8. Backlog Watch
These long-standing or recently reopened issues require maintainer triage:
*   **#169829 (Stale Pin Entry):** Open since today. A webapp reconciler bug where unpinned chats get re-pinned on every open. No comments yet, but high impact on UI state.
*   **#169818 (Plugin SDK):** Open since today. A feature request for the tool-panel "Open in this panel" menu; low comments but reflects developer tooling needs.
*   **#147377 (Bot Chat Adoption):** Closed today after being updated, but was a persistent P2 bug regarding "Bot Chat" rows that couldn't be adopted. Its closure suggests the maintainer successfully tackled a backlog of session state inconsistencies.
*   **#169584 (Windows Cron):** Open since today. High volume of reports (~850/day); a maintainer fix prioritizing the `conhost.exe` spawn logic would significantly improve the Windows user experience.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw Project Digest**
**Date:** 2026-12-14
**Repository:** [github.com/sipeed/picoclaw](https://github.com/sipeed/picoclaw)

### 1. Today's Overview
The PicoClaw project shows signs of heightened security urgency alongside steady feature development. In the last 24 hours, 9 issues were updated, including three critical security bugs reported today that involve "fail-open" behaviors and command injection vulnerabilities. Meanwhile, 2 PRs were merged/closed, focusing on WebSocket authentication and adding a new LLM provider. The project remains active, with a clear trend toward stabilizing permissions guards and expanding provider compatibility, though the recent spate of security issues suggests a need for rigorous testing in the upcoming release cycle.

### 2. Releases
No new releases were published today. The latest commit (`bbf6893c`) introduced the security bugs tracked in Issues #3493, #3494, and #3495, indicating that the current development state (v0.3.1) contains significant unresolved safety concerns.

### 3. Project Progress
Two PRs were merged/closed in the last 24 hours:
*   **[PR #2363](https://github.com/sipeed/picoclaw/pull/2363):** Closed a WebSocket authentication bug and standardized header casing. This improves the reliability of channel connections.
*   **[PR #3471](https://github.com/sipeed/picoclaw/pull/3471):** Added `llmtr` as a named OpenAI-compatible provider. This allows users to integrate LLMTR services without conflicting with existing provider configurations, expanding the project's flexibility for developers.

### 4. Community Hot Topics
The most discussed items center on security and feature gaps:
*   **Issue #3495** ([Security/Bug: Fail-Open HookManager.BeforeTool](https://github.com/sipeed/picoclaw/issues/3495)): Reported today, this is a critical vulnerability where hook crashes are ignored, allowing policy interceptors to be bypassed.
*   **Issue #3494** ([Security/Bug: ExecTool PTY write/send-keys Bypass](https://github.com/sipeed/picoclaw/issues/3494)): Also reported today, this details a PTY bypass that allows arbitrary command injection and ignores remote execution guards.
*   **Issue #3484** ([Feature] Add AI/ML API as a named OpenAI-compatible provider): High user interest (AIMlAPI team) in integrating a new aggregator API, reflecting the project's role as an LLM routing layer.
*   **Issue #3481** (Closed): Resolution of deferred MCP tool naming, beneficial for voice assistant use cases.

### 5. Bugs & Stability
Three critical security bugs were introduced or identified in the most recent commit:
1.  **#3495 (Critical):** Fail-open hook behavior (`CWE-636, CWE-863`). Hook errors are treated as "continue," disabling BeforeTool policy checks.
2.  **#3494 (High):** ExecTool PTY bypass (`CWE-863`). `write`/`send-keys` can inject commands, and `allowRemote`/`guardCommand` are not enforced for these actions.
3.  **#3493 (High):** Model-controlled `command_confirm` bypass (`CWE-862`). LLM-supplied flags can override `allow_command = false`.

No fix PRs exist yet for these; they require immediate maintainer attention.

### 6. Feature Requests & Roadmap Signals
Feature requests highlight a push toward broader AI ecosystem integration and improved usability:
*   **#3484:** Request to add AIMlAPI as a named OpenAI-compatible provider, signaling demand for aggregated model access.
*   **#3487:** Request for official WhatsApp Business Cloud API support, moving beyond unofficial bridges.
*   **#3471 (Merged):** Addition of LLMTR provider, indicating an ongoing effort to standardize and catalog diverse LLM back-ends.

### 7. User Feedback Summary
Users are actively reporting critical security flaws that break the "safety by design" contract of the tool. There is a strong demand for more comprehensive API provider support (AIMlAPI, LLMTR) and official channel integrations (WhatsApp Business). Conversely, users running voice assistants on constrained devices (Issue #3481) appreciate the refined control over MCP tools, though they are encountering the newly discovered guard vulnerabilities.

### 8. Backlog Watch
*   **Issue #3492** (Created 2026-12-13): Lists six settings that "do not hold" in v0.3.1, including workspace path leaks via symlinks and timed-out hook bypasses. This serves as a comprehensive summary of the current stability landscape.
*   **Issue #3480** (Created 2026-11-29): Details guard bypasses regarding workspace restrictions and exec quoting. This older issue remains relevant as the recent #3494 and #3495 bugs seem to corroborate the patterns described here.
*   **Pull Request #3471** was recently merged but may need follow-up to ensure catalog model pinning documentation is clear for new users.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

### 1. Today's Overview
As of December 14, 2026, the NanoClaw project remains in a high-activity state with 11 open issues and 13 open PRs addressed within the last 24 hours. The community is actively engaged in stabilizing the platform following the recent v2026.11.0 release, with significant effort devoted to dependency management, bug fixes for the OneCLI gateway, and refining the cutover update process. Activity is balanced between maintenance tasks (dependency bumps) and feature/critical bug fixes, indicating a mature project preparing for the next stable cycle.

### 2. Releases
No new releases were published today. The latest tagged version remains `v2026.11.0`. Development is currently focused on upgrading the pinned OneCLI gateway from 1.42.0/1.45 to the current 3.x series, as evidenced by recent PRs #4674 and #4682, which prepare hardened agent images and upgrade paths for the next iteration.

### 3. Project Progress
Six PRs were merged or closed today, representing significant progress in stability and infrastructure:
*   **PR #4484**: A critical fix for the update cutover process. It now checks snapshot disk space **before** stopping the service and killing agents, preventing downtime on systems with limited storage.
*   **PR #4660**: Fixed a bug where a OneCLI safeguard refusal would permanently break a Claude chat session, requiring a `/clear` command to recover.
*   **PR #4680**: Resolved a WhatsApp relink issue, restoring connectivity for users integrating the agent with WhatsApp.
*   **PRs #4675 and #4682**: Image refreshes for the `v2026.11.0` hardened agent, updating the container base and image tags.
*   **PR #4678**: A dependency bump updating dev tools across the project.

### 4. Community Hot Topics
The most discussed items center on the transition to OneCLI 2.x and 3.x gateways:
*   **Issue #4068** (4 comments): The community is pinning OneCLI at 1.42.0, which limits Google Docs edit scope to `drive.file`/`drive.readonly`. Users are requesting support for the newer 2.x gateway to enable full Google Docs editing capabilities.
*   **PR #4674** (Open): This PR proposes upgrading `/add-onecli` from OneCLI gateway 1.45 to the current 3.3.1, providing an upgrade path for existing installs. It is the direct response to the capability gaps highlighted in Issue #4068.
*   **Issue #4681** (0 comments, just created): A recent UI/UX bug on Microsoft Teams where the owner's click on an approval card is refused because ID prefixes lack the `teams:` namespace, preventing self-approval.

### 5. Bugs & Stability
Today saw two critical stability bugs resolved and several open ones requiring attention:
*   **Resolved**: 
    *   **PR #4660**: "One safeguard refusal breaks a Claude chat until someone sends /clear" – fixed to prevent session fallback model lock-in.
    *   **PR #4484**: "update cutover checks snapshot disk space only after stopping the service" – fixed to check space preemptively.
*   **Open & High Severity**:
    *   **Issue #4642**: "onecli error handling/propagation has some issues" – errors from OneCLI during first launch are incorrectly default-password errors, masking actual API errors. This poses a significant onboarding risk.
    *   **Issue #4410**: "add-onecli setup: a failed `onecli` read is treated as 'no gateway'" – if the initial gateway read fails, the setup falls through to the installer, potentially leaving users without credentials.
    *   **Issue #4409**: "add-onecli: reusing an existing gateway never writes ONECLI_API_KEY" – the approval client sends an empty bearer token when reusing an existing gateway, breaking authentication.

### 6. Feature Requests & Roadmap Signals
The roadmap is heavily influenced by the OneCLI migration:
*   **Persistent Group-Scoped Secrets** (Issue #3205): A long-standing design fork exists regarding which vault secrets agents receive at spawn. Users are looking for a persistent per-group model, which would resolve the contradictions between current spawn-time assignments.
*   **OneCLI 2.x Gateway Support** (Issue #4068): The demand for Google Docs edit scope is driving the upgrade to OneCLI 2.x/3.x, as seen in PR #4674.
*   **Agent Group Scoping** (Issue #3532): Issues persist where `/add-dial-tool` scoping only covers existing agent groups, missing agents created later.

### 7. User Feedback Summary
User feedback today highlights a mix of frustration with the update process and demand for modern integrations:
*   **Pain Points**: Users report that the update cutover process was previously precarious, risking data loss if disk space ran low (now fixed in #4484). There are also reports of safeguard refusals (Opus 5.5) causing permanent chat breaks (#4625, #4660), leading to dissatisfaction with the "cyber safeguard" behavior.
*   **Satisfaction**: The WhatsApp relink fix (#4680) and the cutover space-check improvement are viewed positively by the community.
*   **Dissatisfaction**: The OneCLI gateway pinning is a recurring pain point; the current 1.42.0 version lacks modern Google Docs scopes and proper error reporting, forcing users into workaround scenarios.

### 8. Backlog Watch
Several long-standing or critical items require maintainer triage:
*   **Issue #3205** (Created 2026-08-08, 1 comment): The "persistent group-scoped OneCLI secret assignment" design fork has been open for months. This is a foundational multi-user architecture question that needs a decision to unify how agents acquire credentials.
*   **Issue #4642** (Created 2026-12-06, 1 comment): The recent error propagation bug in OneCLI is critical for new installations and should be prioritized for the next patch.
*   **PR #4674** (Open since 2026-12-13): The OneCLI upgrade PR is the most urgent "in-flight" item, directly addressing the Google Docs and capability limitations of the current pin.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw Project Digest
**Date:** 2026-12-14

## 1. Today's Overview
NullClaw (github.com/nullclaw/nullclaw) shows **high urgency** today with 5 issues updated in the last 24 hours, all classified as open/security bugs. The project is experiencing a security hardening surge, with three new issues (#1100–#1102) filed on 2026-12-14 alone, all highlighting policy bypasses and sandbox escapes. Despite the lack of new releases since 2026-11-29, activity is intense, driven by community-discovered vulnerabilities in tool execution and scheduling policies. Overall project health is **critical but responsive**, with maintainers likely addressing a backlog of security-critical fixes.

## 2. Releases
No new releases were published today. The latest release remains **v2026.5.29** (2026-11-29). No breaking changes or migration notes are associated with today's updates, as all changes are confined to issue tracking and dependency bumps.

## 3. Project Progress
- **Merged/Closed PRs:** 0
- **Active PRs:** 1 (PR #1099: dependency bump of Alpine Linux from 3.24 to 3.25 in docker-images group, opened 2026-12-14).
- **Feature Advancement:** No new features merged today. Progress is solely dependency-related, ensuring the CI environment uses a newer, potentially more secure base image.

## 4. Community Hot Topics
The most discussed items are the four security bugs filed today:
- **#1102** (Unbound ScheduleTool / CronScheduler Policy & Missing Sandbox) – 0 comments, 0 upvotes.
- **#1101** (Asymmetric Tool-Name Trim Bypass) – 0 comments, 0 upvotes.
- **#1100** (Input Redirection Basename Spoofing) – 0 comments, 0 upvotes.
- **#1096** (Subagent shells skip the sandbox, medium-risk command gate checks only first word) – 1 comment, 0 upvotes (created 2026-11-29).
All four issues originate from the same author (Tardfyou) and share a common theme: bypasses of security policies and sandbox escapes. The underlying need is a comprehensive overhaul of tool invocation guards and sandbox enforcement. Links: #1102, #1101, #1100, #1096.

## 5. Bugs & Stability
Five bugs were updated in the last 24 hours, all **open and active**. Severity is uniformly high, focusing on security escapes:
- **#1102, #1101, #1100:** Newly filed; involve policy bypasses in scheduling and tool-name handling.
- **#1096:** Subagent shells bypassing sandbox; `workspace_only` not covering shell or MCP tools.
- **#1098:** Bootstrap files following links out of workspace; empty `allow_from` treated as allow-all in IRC.
No fix PRs exist yet; all are in the "unaddressed" state. The concentration of sandbox/shell bypass bugs suggests a systemic issue in the command execution layer.

## 6. Feature Requests & Roadmap Signals
No feature requests or roadmap signals are evident today; the issue stream is entirely bug/security-focused. Given the recent exploit-style reports, the roadmap likely shifts toward **security hardening** (sandbox integrity, policy enforcement) rather than new capabilities in the near term. Users should expect patches addressing the current bypass vectors.

## 7. User Feedback Summary
User feedback, as reflected in the issue titles, centers on **insecurity and unpredictability** of agent tool usage. Key pain points:
- Subagents escaping designated sandboxes.
- Command gates failing to inspect full commands (only first word checked).
- Policy configurations (`workspace_only`) not applying to shells or tool subsets.
- Scheduling tools operating without proper sandbox bindings.
The community appears to be acting in good faith, filing defensive reports after private vulnerability reporting failed (HTTP 403 per SECURITY.md).

## 8. Backlog Watch
- **#1096** (created 2026-11-29, updated 2026-12-13): Oldest active issue; addresses foundational shell/sandbox problems.
- **#1098** (created/updated 2026-12-13): Related workspace-escape bug.
- **#1099** (PR, opened 2026-12-14): Low-priority dependency update; should merge quickly.
- **#1100–#1102** (opened 2026-12-14): Immediate attention needed; no maintainer response yet.
Maintainers should prioritize #1096 and the trio of 2026-12-14 issues to prevent escalation.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest
**Generated on:** 2026-12-14
**Source:** [github.com/nearai/ironclaw](https://github.com/nearai/ironclaw)

## 1. Today's Overview
IronClaw is experiencing a focused security review day, with three critical issues opened and updated within the last 24 hours. All activity stems from a single commit (`b0b999d96781516ee05e6ba961d6f3ead900da96`), indicating a targeted effort to address fundamental safety mechanisms. The project currently has zero merged pull requests and no new releases, suggesting the team is prioritizing stability and security over feature delivery. The absence of community contributions (0 PRs) combined with the high severity of today’s bugs points to a maintainer-driven sprint to close security gaps before the year's end.

## 2. Releases
No new releases were published today. The project remains on its current version, with development activity concentrated in the issue tracker rather than versioned milestones.

## 3. Project Progress
Zero pull requests were merged or closed today. All development effort is currently directed toward resolving the three open security issues. No new features were merged; the git history reflects a maintenance-focused update cycle.

## 4. Community Hot Topics
The most significant activity centers on three open issues, each attracting zero comments but carrying high severity labels and CWE identifiers. The volume of reports suggests a systemic review of the codebase's safety properties.

- **#8181**: Security/Bug: Single-Quote Backslash Escape Mismatch in `shell_core.rs` — [Link](https://github.com/nearai/ironclaw/issues/8181)
- **#8180**: Security/Bug: Default-Enabled global_auto_approve Overrides ApprovalPolicy & OrgPolicyConstraints — [Link](https://github.com/nearai/ironclaw/issues/8180)
- **#8179**: Security/Bug: builtin.trace_commons.onboard Exempted from Approval Gate — [Link](https://github.com/nearai/ironclaw/issues/8179)

## 5. Bugs & Stability
Three bugs were reported today, all categorized as Security issues with associated CWEs. No fix PRs exist yet, as the issues were just created.

| Issue | severity | CWE | Location |
| :--- | :--- | :--- | :--- |
| #8181 | High | CWE-636, CWE-863 | `crates/kernel/ironclaw_host_runtime/src/first_party_tools/shell_core.rs:306-314,418,448` |
| #8180 | High | CWE-636, CWE-863 | `crates/kernel/ironclaw_approvals/src/auto_approve.rs:43,96-102` and `profile_gate.rs:391-399` |
| #8179 | Medium | CWE-862 | `crates/app/ironclaw_composition/src/builtin_capability_policy.toml:50-60` and `trace_commons.rs:81-109,516-563` |

**Analysis**: Issues #8181 and #8180 both reference the same commit and address escape policy and approval bypass risks, suggesting a systemic vulnerability in input handling and permission logic. Issue #8179 deals with an onboard capability incorrectly bypassing governance checks. The concentration of CWEs related to escape handling (636) and security bypass (863/862) indicates a need for comprehensive audit of policy enforcement paths.

## 6. Feature Requests & Roadmap Signals
No feature requests or roadmap signals are evident today. The issue queue is entirely occupied by bug fixes and security patches. Given the current focus, it is unlikely that new user-facing features will be merged before the maintainers resolve the reported stability risks. Future roadmap signals will likely reappear once the security backlog is cleared.

## 7. User Feedback Summary
User feedback, as captured through issue reports, centers on two core concerns: **input sanitization** and **permission governance**. The backslash escape mismatch (#8181) poses a risk of command injection via shell interpretation, while the auto-approve default (#8180) undermines organizational policy controls. The onboard exemption (#8179) suggests a misalignment between declared capability permissions and actual enforcement. These reports indicate that users and automation depend on ironclaw to enforce strict boundaries, and the current regressions threaten that trust.

## 8. Backlog Watch
The following long-term items require maintainer attention to unblock the project:

| ID | Title | Created | Status | Blocking |
| :--- | :--- | :--- | :--- | :--- |
| #8181 | Security/Bug: Single-Quote Backslash Escape Mismatch | 2026-12-14 | OPEN | Critical — affects shell escape handling |
| #8180 | Security/Bug: global_auto_overrides policies | 2026-12-14 | OPEN | High — bypasses approval gates |
| #8179 | Security/Bug: onboard exempt from approval gate | 2026-12-14 | OPEN | Medium — policy enforcement gap |

**Maintainer Note**: All three backlog items were created today and are directly linked to commit `b0b999d96781516ee05e6ba961d6f3ead900da96`. Immediate triage is recommended to determine if the commit introduced regressions or uncovered pre-existing vulnerabilities.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI Project Digest
**Date:** 2026-12-14

## 1. Today's Overview
LobsterAI (netease-youdao/LobsterAI) shows signs of active maintenance today, with **24 PRs merged or closed** and **2 new issues opened**. The project is currently in a release cycle, focusing on mobile login stability, desktop feature expansion, and cross-platform polish. However, a critical user-facing issue persists: non-China mobile numbers cannot complete initial login, blocking remote control features for international users. The maintainer team appears to be addressing this through incremental UI fixes and region support expansion.

- **Activity Assessment:** High — a burst of 24 PRs merged in a single day indicates intense development velocity, likely targeting a minor version release or preparing for the new year.

## 2. Releases
No new releases were published today. The latest activity consists of internal patches and feature toggles merged into the default branch.

## 3. Project Progress
Today’s merged PRs (top 20) span mobile login, desktop authoring, and backend reliability:
- **Mobile Login (PR #3411, #3413, #3409):** Expanded SMS sign-in to six international regions (+86, +886, +852, +853, +60, +65), fixed keyboard dismissal on region selection, and enforced explicit consent for Huawei App Store compliance.
- **Desktop & Browser (PR #3408, #3400, #3406):** Added native PPT authoring with versioned templates, introduced a dedicated Chrome sign-in flow for x.com, and hardened WebContents lifecycle management to prevent crashes from destroyed browser contexts.
- **Infrastructure (PR #3399, #3392):** Automated DSH runtime checks during development and improved iOS authorized history backfill and sync progress reporting.
- **Shortcuts (PR #3407, #3394):** Fixed plus-key preservation in recorded bindings and resolved window zoom conflicts.

**Feature Advancement:** The mobile login UI is becoming genuinely international, and the desktop now supports creating and versioning PPT presentations from scratch—signaling a shift toward a full-office-automation suite.

## 4. Community Hot Topics
| Issue/PR | Type | Comments/Reactions | Link | Analysis |
|----------|------|-------------------|------|----------|
| **#3395** | Open Issue | 1 👍 | [netease-youdao/LobsterAI Issue #3395](https://github.com/netease-youdao/LobsterAI/issues/3395) | Asks whether an open-source enterprise management panel exists. Reflects demand for self-hosted admin tools, a gap in the current offering. |
| **#3389** | Open Issue | 1 👍 | [netease-youdao/LobsterAI Issue #3389](https://github.com/netease-youdao/LobsterAI/issues/3389) | **Most critical:** Reports that mobile app login is locked to +86, preventing non-China users from completing setup and accessing remote control. |
| **#3414** | Closed PR | 0 | [netease-youdao/LobsterAI PR #3414](https://github.com/netease-youdao/LobsterAI/pull/3414) | Android versionCode bump; routine housekeeping. |
| **#3413** | Closed PR | 0 | [netease-youdao/LobsterAI PR #3413](https://github.com/netease-youdao/LobsterAI/pull/3413) | Keyboard dismiss on region picker—directly addresses #3389’s UI friction. |
| **#3411** | Closed PR | 0 | [netease-youdao/LobsterAI PR #3411](https://github.com/netease-youdao/LobsterAI/pull/3411) | Added six phone regions for SMS sign-in; the primary fix for #3389. |

**Underlying Need:** International users want to sign up and use remote control without being forced onto a Chinese phone number. The community is actively discussing this barrier, and the recent PRs suggest the maintainers are responding with region-expanded UI components.

## 5. Bugs & Stability
**Reported Today:**
- **#3389** (Critical): Non-China numbers cannot complete first-time login, entirely blocking remote control features (sessions, tool execution, approvals, downloads). *Fix exists in PR #3411.*
- **#3395** (Low): Query about enterprise management panel open-source status; no bug, but a feature gap inquiry.

**Stability Observations:** The PR volume today is heavy on UI and login fixes. No crashes or regressions were reported in the merged PRs; rather, several stability improvements landed (keyboard handling, WebContents lifecycle, consent enforcement). The DSH runtime auto-check (PR #3399) also prevents build-time runtime mismatches.

## 6. Feature Requests & Roadmap Signals
- **Enterprise Management Panel:** Issue #3395 explicitly asks for an open-source management endpoint. If the roadmap includes a self-hosted admin UI, this could be a future milestone.
- **Internationalization:** The addition of +886, +852, +853, +60, +65 (PR #3411) suggests the product is targeting Asia-Pacific and Southeast Asia markets. Expect further region expansions and possibly localized consent/terms pages.
- **PPT Authoring (PR #3408):** Native presentation creation from briefs or templates is a new capability. This may graduate to a beta release soon, especially if paired with the existing remote-control-and-download workflow.
- **Chrome Sign-in for x.com (PR #3400):** A niche but useful flow for users accessing X/Twitter via the in-app browser; likely to remain a specialized feature.

**Predicted Next Version:** A minor release (e.g., 1.1.0 or 1.2.0) focusing on international login stability, PPT authoring polish, and possibly an admin dashboard prototype.

## 7. User Feedback Summary
**Pain Points:**
- **Login Barrier for Non-China Users:** The most vocal dissatisfaction. Users outside mainland China hit a brick wall on first launch; without a +86 number, they cannot connect to the desktop, render remote sessions, or download artifacts. The app is open-source, but the login wall effectively locks out international contributors.
- **Lack of Enterprise Admin UI:** Users seeking self-hosted management capabilities (Issue #3395) feel the current offering is purely user-facing.

**Satisfaction/Dissatisfaction:**
- Positive: The rapid pace of PR merges (24 today) demonstrates responsiveness. The region-expansion PRs are appreciated by the international subset.
- Negative: The +86-only login remains the top complaint. Until that is fully resolved (UI selector, "other ways login" entry), remote control will remain unusable for a significant user base.

## 8. Backlog Watch
| Issue/PR | Age | Status | Maintainer Action Needed |
|----------|-----|--------|-------------------------|
| **#3395** [OPEN] | Created today | Open | Acknowledge the enterprise management panel query; roadmap clarification on admin UI. |
| **#3389** [OPEN] | Created yesterday | Open (but fix PR #3411 merged) | Monitor that the region-select fix actually resolves the login flow for all tested regions; ensure "other ways login" entry exists per the issue description. |
| **#3394** [CLOSED] | Merged today | Closed | Plus-key shortcut preservation—verify no regressions in recorded bindings across OSes. |
| **#3392** [CLOSED] | Merged yesterday | Closed | iOS history backfill—confirm sync progress UI is visible and accurate for long-authorized sessions. |

**Maintainer Attention Items:** The team should verify the region-select fix (#3413, #3411) against the exact reproduction steps in #3389, particularly the "no country selector, no other login entry" complaint. Additionally, a brief response to #3395 would clarify the project's stance on enterprise tooling.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

### Moltis Project Digest
**Date:** 2026-12-14

#### 1. Today's Overview
Moltis is currently in a state of active, focused development. The project maintains a healthy rhythm with 6 pull requests merged or closed in the last 24 hours, indicating significant momentum. There are no open issues or new releases today, suggesting the team is actively coding rather than triaging bugs. The overall activity level is high, with development concentrated on the desktop experience and relay integration features.

#### 2. Releases
No new releases were published today. The latest activity consists of pull requests targeting the `main` branch, meaning the next stable release will likely incorporate the changes from the 6 merged PRs.

#### 3. Project Progress
The development focus for the day was heavily centered on the "Moonframe" / desktop interface. Five closed PRs and one open PR drove progress:
*   **Settings Redesign (PR #1394):** A major UI overhaul was merged, redesigning the native Settings window with OS-native styles and a "Sheprd-inspired" deep search capability across all 16 management pages.
*   **New Chat Button (PR #1392):** A `+` button was added beside "Recents" in the desktop sidebar to facilitate starting new chats, matching the existing Projects button layout.
*   **Retry/Fork/Voice Actions (PR #1393):** Merged to add interactive buttons beside the "Copy" action on completed desktop replies, enhancing user control over agent outputs.
*   **Relay Pairing (PR #1391):** Merged experimental Sheprd Relay functionality, allowing iPhone pairing via QR code and PIN for remote access.

#### 4. Community Hot Topics
The most significant community interaction today surrounds the newly merged desktop features. **PR #1393** ("add retry, fork, voice and feedback actions to chat replies") is the current open hot topic, as it directly impacts the conversational flow of the desktop agent. Additionally, **PR #1391** ("pair iPhones with Moltis over Sheprd Relay") generated considerable interest as it bridges the gap between mobile and desktop ecosystems. These items highlight a community eager for more interactive and cross-device capabilities.

#### 5. Bugs & Stability
No bugs or crashes were reported in the last 24 hours, as indicated by the "0 issues updated" metric. The merged PRs, particularly #1394 (Settings UI) and #1390 (CI/beta publishing), suggest a focus on stabilizing the release process and ensuring the new UI components are robust enough for beta distribution.

#### 6. Feature Requests & Roadmap Signals
Analysis of today's merged PRs reveals the current roadmap signals:
*   **Convenience & Control:** The addition of "Retry" and "Fork" buttons (PR #1393) signals a push toward giving users more agency over AI outputs.
*   **Platform Integration:** The Sheprd Relay integration (PR #1391) and the OS-native Settings redesign (PR #1394) indicate a roadmap focused on seamless cross-device functionality and native macOS/Linux integration.
*   **Usability:** The new chat button (PR #1392) reflects a focus on improving the "New Chat" user journey.

#### 7. User Feedback Summary
User feedback, as inferred from the PR summaries, is positive regarding UI polish and feature expansion. The "Sheprd-inspired" design language seems to be a unifying aesthetic theme. Users appear to value the ability to manage AI replies more effectively (via Retry/Fork) and the convenience of mobile integration (iPhone pairing). There is no indication of dissatisfaction in the closed PRs; rather, the closed status reflects the successful implementation of requested features.

#### 8. Backlog Watch
*   **PR #1393 (Open):** This is the primary item needing maintainer attention. It is currently open and may require final review or merging discussions to unlock the new reply actions for users.
*   **Issue Backlog:** With 0 open issues, the backlog is currently clear, allowing the team to focus entirely on the merged PRs and upcoming releases.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

### CoPaw Project Digest
**Date:** 2026-12-14

#### 1. Today's Overview
CoPaw (agentscope-ai/CoPaw) shows sustained high activity with 26 issues and 30 PRs updated in the last 24 hours. The project is in an active development phase leading toward the v2.3.1-beta.3 release, with a steady stream of bug fixes, UI refinements, and backend optimizations. The issue queue is dominated by user-reported desktop bugs and channel-specific problems, while PR activity indicates a focus on performance, compatibility, and stability improvements. No new major releases were published today, but the beta cycle is progressing with multiple critical patches merged or in review.

#### 2. Releases
No new releases were published today. The latest version remains **v2.3.1-beta.3** (released 2026-12-11), which is currently in the release-duty verification phase (Issue #9208). This beta focuses on stabilizing the desktop and console experience ahead of a stable v2.3.1 launch.

#### 3. Project Progress
Thirty PRs were updated in the last 24 hours, reflecting a busy merge cycle. Notable merged closures include:
*   **PR #9262**: Release notes updated for v2.3.1.
*   **PR #9263**: Fixed session usability after a persisted hint block breaks message validation (related to the 100-iteration cap issue).
*   **PR #9261**: Resolved memory model picker re-loading loops.
*   **PR #9260**: Fixed console input clearing issues without losing drafts.
*   **PR #9255 & #9254**: Critical Windows sandbox and hub fixes addressing AppContainer subprocess stdio and network isolation path decoding.
*   **PR #9228**: Avoided duplicate Date headers on WebSocket upgrades.
*   **PR #9197**: Fixed Windows file delivery and history replay failures involving verbatim paths and legacy URLs.
*   **PR #8804**: Began work on speeding up the first chat reply after launch via SDK lazy loading.

#### 4. Community Hot Topics
The most discussed issues today center on stability and platform-specific bugs:
*   **Issue #9259**: [Bug][Desktop] v2.3.1-beta.3 composer keeps submitted text after sending (regression). High impact on user experience.
*   **Issue #9257**: [Bug] Session permanently stuck after the 100-iteration cap, causing persistent `UNKNOWN_AGENT_ERROR`.
*   **Issue #9253**: [Bug] SiliconFlow providers reject official `pk-` API keys due to hard-coded `sk-` prefix.
*   **Issue #9243 & #9244**: [Bug] Security settings (cron jobs, `denied_tools`, policy.yaml) reportedly lose effect, allowing tool calls that should be denied.
*   **Issue #9172**: [Bug] QQ channel image download fails silently, resulting in empty messages.
*   **PR #9171**: [size/XXXL] Fix for channel config reloads and relaxed runtime SHA checks, addressing the root causes behind stalled channel configurations.

#### 5. Bugs & Stability
A significant cluster of stability bugs was reported or addressed today:
*   **Critical**: Issue #9257 describes a session becoming permanently unusable after hitting the 100-iteration ReAct cap, with a hint block corrupting message validation.
*   **Critical**: Issue #9243 and #9244 report that security governance rules (`denied_tools`, policy.yaml, cron jobs) are effectively bypassed or overridden.
*   **High**: Issue #9259 (composer text retention) and #9256 (model picker looping) degrade the desktop and console UI responsiveness.
*   **Medium**: Issue #9265 (plugin reinstall failure with `DEPENDENCY_ORIGIN_INVALID`) and #9255 (Windows AppContainer subprocess stdio) affect plugin management and engine launching.
*   **Note**: Fix PRs exist for several of these (#9263 for the iteration cap, #9255/#9254 for Windows sandboxing), indicating active resolution.

#### 6. Feature Requests & Roadmap Signals
Feature activity today is sparse but telling:
*   **Issue #9267**: [Feature] Requests per-session model selection for harness (Codex) agents, allowing model changes without affecting all sessions.
*   **PR #9154**: [size/XXXL] Adds pluggable, workspace-scoped session storage, a significant architectural enhancement for session persistence and provider switching.
*   **Historical Signal**: Issue #6380 (slow updates on HDDs) and #8804 (startup speed) suggest ongoing concern for performance and installation efficiency.

#### 7. User Feedback Summary
User feedback today highlights a mix of frustration and technical hurdles:
*   **Satisfaction**: The v2.3.1-beta.3 release is undergoing active verification, with users testing new features and reporting regressions (e.g., the composer text bug in #9259).
*   **Dissatisfaction**: Persistent bugs around security governance (#9243, #9244) and the 100-iteration cap (#9257) cause sessions to break or become unsafe. The SiliconFlow key prefix issue (#9253) blocks users with official API keys from using built-in providers.
*   **Pain Points**: Desktop usability issues (always-on-top window #8560, macOS Whisper ffmpeg #6831, icon sizing #4412) and channel-specific failures (QQ image download #9172, Windows verbatim paths #9197) recur frequently, indicating areas needing architectural refinements.

#### 8. Backlog Watch
Several important items require maintainer attention:
*   **Issue #9257** (Session stuck after 100-iteration cap): Despite PR #9263, the core issue of message validation corruption persists and needs confirmation.
*   **Issues #9243 & #9244** (Security rules ineffective): These critical governance failures have no merged fixes yet and represent a security risk.
*   **Issue #9253** (SiliconFlow `pk-` keys): A simple config fix that is blocking provider adoption; maintainers should review the `api_key_prefix` setting.
*   **PR #9154** (Pluggable session storage): A large feature PR under review that could significantly improve workspace flexibility but has been in review for several days.
*   **Issue #9172** (QQ channel silent media failure): A recurring bug affecting a major channel; the root cause in `media.py` silent returns needs a permanent fix.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

Here is the structured digest for the ZeroClaw project as of 2026-12-14.

### 1. Today's Overview
ZeroClaw is currently in a high-velocity release cycle. The project released v0.9.1, a major update featuring "turn steering" in ZeroCode and eight new model/web search providers, along with 533 commits from 77 contributors. Activity remains intense, with 19 open issues and 50 open PRs updated in the last 24 hours. The team is actively addressing critical security advisories and infrastructure refinements, indicating a focus on stabilizing the new v0.9.1 features while cleaning up technical debt.

### 2. Releases
*   **v0.9.1 (Released):** This release is the most significant activity today. It introduces turn steering in ZeroCode, Telegram group trust mechanisms, and eight new model and web search providers. Critically, it addresses a security advisory (GHSA-c465-588p-7gpc) regarding a shell path check vulnerability. There are migration notes regarding the transition from unmaintained `chrono` and `chrono-tz` dependencies. **Breaking changes** are not explicitly detailed in the release summary but are implied by the dependency replacements and the emergency-stop enforcement updates.

### 3. Project Progress
*   **Merged/Closed Activity:** A single PR was merged/closed in the last 24h. Highlights include PR #13286, which binds device OIDC grants to provider incarnations (Security, High Risk), and PR #10407, which adds persistent session prompt attachments.
*   **Feature Advancement:** Significant work is ongoing in provider reliability (fixing timeout_secs for OpenAI, Bedrock, and Azure OpenAI) and channel integration (folding message text into captions for Telegram/WhatsApp).
*   **Infrastructure:** PRs #13364 and #13360 focus on removing dead code (`SessionStore::insert_for_prompt`) and fixing memory autosave logic to prevent recall slot displacement.

### 4. Community Hot Topics
*   **Most Active Issue:** **[#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331)** ("OTP `gated_actions`, emergency-stop `tool-freeze`... have no effect; the shell path check can be raced") has 1 comment and is marked S2 severity. It highlights a critical gap in the security model where documented controls are failing.
*   **Most Active PR:** **[#13336](https://github.com/zeroclaw-labs/zeroclaw/pull/13336)** ("switch V4 agent models between turns") is a candidate for v0.9.2 and addresses a long-standing provider lock issue during long replies.
*   **Underlying Need:** The community is heavily focused on **security enforcement** (emergency stops, OTP gating) and **provider configuration** (timeouts, aliases). There is also a strong push for **channel reliability** (Telegram/WhatsApp message formatting) and **memory management** (autosave vs. recall limits).

### 5. Bugs & Stability
*   **Critical:** **[#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331)** - Emergency stop and OTP gated actions are reportedly non-functional due to a race condition in the shell path check. This is a severe regression of security controls.
*   **High:** **[#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143)** - MCP stdio servers inherit the daemon's entire environment, including provider keys and audit signing keys. This is an S1 severity bug (workflow blocked/credential disclosure), though no fix PR is currently visible in the top 20 list.
*   **Stability:** **[#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333)** and **[#13332](https://github.com/zeroclaw-labs/zeroclaw/issues/13332)** relate to release CI pipelines publishing incomplete notes or rejecting archives.

### 6. Feature Requests & Roadmap Signals
*   **Memory Control:** **[#12891](https://github.com/zeroclaw-labs/zeroclaw/issues/12891)** requests a per-agent switch to turn off automatic memory recall, addressing user fatigue from constant context injection.
*   **WebUI Credentials:** **[#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)** seeks write-only WebUI credential management and scoped secret references, indicating a push for better UI-integrated security.
*   **Provider Aliasing:** **[#13361](https://github.com/zeroclaw-labs/zeroclaw/issues/13361)** reveals friction in using custom URIs with provider aliases, a roadmap signal for improving the "models refresh" workflow.

### 7. User Feedback Summary
Users are reporting a mix of excitement and frustration regarding the v0.9.1 release. While the new providers and steering features are welcomed, there is significant concern over **security stability**. The emergency-stop bug (#13331) and the MCP environment leak (#12143) represent critical pain points where the tool's power conflicts with user safety and credential privacy. There is also visible fatigue regarding the complexity of managing dependencies (chrono) and provider aliases.

### 8. Backlog Watch
*   **[#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390)** (Created 2026-07-26): An "emergency stop is a CLI-only state file" bug that has been open for months. Despite being flagged as high risk and having a related PR (#9440), it remains open, suggesting a disconnect between the runtime fix and the CLI state management.
*   **[#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802)** (Created 2026-08-07): RFC for "Complete emergency-stop enforcement." This is the parent issue to the current stability crisis and has seen limited progress despite being labeled "blocked."
*   **[#13368](https://github.com/zeroclaw-labs/zeroclaw/issues/13368)** (Created 2026-12-14): A brand-new issue requesting GitHub App tokens be reused for local git push/pull authentication, highlighting immediate infrastructure gaps.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*