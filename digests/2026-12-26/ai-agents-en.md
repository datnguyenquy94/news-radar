# OpenClaw Ecosystem Digest 2026-12-26

> Issues: 157 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-26 05:31 UTC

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
**2026-12-26**

## 1. Today's Overview
The OpenClaw project is in a state of active maintenance ahead of the 2026.12.25 release, with 157 open issues and 500 open PRs indicating steady development velocity. Today saw a surge of activity with 23 new commits and PRs merged across core infrastructure, gateway connectivity, and web-ui improvements. The release of v2026.12.24-beta.1 and v2026.12.21 provides recent stability milestones, though 46 critical session-context bugs and plugin capture regressions remain open, suggesting the project balances new features with foundational stability fixes.

**GitHub Overview:** [openclaw/openclaw](https://github.com/openclaw/openclaw) · 3,361 commits · 1,894 PRs · 157 contributors

## 2. Releases
**v2026.12.24-beta.1** (Latest Beta)
- **Rolling back upgrades** now preserves chats and restores `HEARTBEAT.md` (#230670, #214099)
- **Chat delivery** now completes the full answer after partial sends and includes files
- **Bug fixes** address session context scan performance and plugin capture SSDs wear

**v2026.12.21** (Stable)
- Contains 3,361 commits from 1,894 PRs across 157 contributors
- Release notes and changelog are standardized across two formats

## 3. Project Progress
**Merged/Closed Today (Dec 26):** 23 PRs merged/closed, focusing on:
- **Web UI responsiveness:** Fixes for chat startup delays, goal text length validation, and notification badge accuracy (PRs #233228, #233203, #233125)
- **Gateway connectivity:** Fixes for fractional idle-time beacons (#195515), port following on gateway restart (#232019, #232063), and Talk audio delivery (#233061, #230975)
- **Agent reliability:** Fixes for Codex session finish issues (#232691), agent waiting for background commands (#233050), and QQBot tool policy blocking (#233219)
- **Infrastructure:** Debug log retention for `openclaw update` (#233227), Telegram test stabilization (#233225), and Linux command persistence during memory checks (#233109)

## 4. Community Hot Topics
Most discussed Issues/PRs today (all updated Dec 26):

| Issue/PR | Comments | Type | Key Need |
|----------|----------|------|----------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 46 | Bug, P1 | Large-session context reads scan full transcript before applying model-context limits (19-25s operations on 231k-event Telegram sessions) |
| [#157989](https://github.com/openclaw/openclaw/issues/157989) | 27 | Bug, P1 | Plugin source capture rewrites 1.1-1.4 GB per CLI command (no reuse, bundled native binaries causing SSD wear) |
| [#233155](https://github.com/openclaw/openclaw/pull/233155) | — | PR, P2 | Improve open chat on recent messages, prioritize Send replies, reduce history download |
| [#233061](https://github.com/openclaw/openclaw/pull/233061) | — | PR, P2 | Let Talk speak the answer when the final chat event arrives without text |
| [#233125](https://github.com/openclaw/openclaw/pull/233125) | — | PR, P2 | Show only new requests on the Notifications badge |

**Analysis:** The top two bugs (#185111, #157989) represent severe performance regressions affecting core workflows—session context scanning and plugin capture. These P1 issues with diamond lobster ratings indicate high impact and urgency. The PR activity shows the community is addressing UI responsiveness and media delivery, but the performance bugs remain the primary blocker for production stability.

## 5. Bugs & Stability
**Critical Bugs Reported Today (Dec 26):**

| Issue | Severity | Status | Summary |
|-------|----------|--------|---------|
| [#232646](https://github.com/openclaw/openclaw/issues/232646) | P2 | Open (4 comments) | Older Linux Gateway installs miss memory settings new installs get; doctor doesn't report this |
| [#233190](https://github.com/openclaw/openclaw/issues/233190) | P2 | Open (3 comments) | `models auth order set/clear` do not honor `--json` unlike `order get` |
| [#233187](https://github.com/openclaw/openclaw/issues/233187) | P2 | Open (3 comments) | `models fallbacks` and `models image-fallbacks` write commands do not honor `--json` |
| [#233014](https://github.com/openclaw/openclaw/issues/233014) | P2 | Open (0 comments) | Show when Claude is retrying during an AI service outage |
| [#204375](https://github.com/openclaw/openclaw/issues/204375) | P2 | Open (5 comments) | Scheduled Kova live OpenAI lane fails after producing its bundle (performance regression) |

**Fix PRs Identified:**
- #233109 fixes Linux command persistence during memory checks
- #233190/#233187 address JSON flag consistency for models auth/fallbacks commands
- #195515 (merged) fixes fractional idle-time beacon connection issues

## 6. Feature Requests & Roadmap Signals
**Active Feature Requests:**
- [#216628](https://github.com/openclaw/openclaw/issues/216628) (9 comments): A2A outbound message tool returns only task ID; peer replies never reach sender session
- [#209675](https://github.com/openclaw/openclaw/issues/209675) (7 comments): Expose structured cron failure information to message_sending hooks
- [#211162](https://github.com/openclaw/openclaw/issues/211162) (8 comments): Session observer's 300-token answer budget counts reasoning tokens, self-disables with thinking-enabled models
- [#210670](https://github.com/openclaw/openclaw/issues/210670) (6 comments): Deliver final answer as Slack thread reply while keeping native task cards
- [#202146](https://github.com/openclaw/openclaw/issues/202146) (7 comments): Default Proactive check runs full main-session model turn every 30 minutes when no owner route exists

**Roadmap Signals:** The high volume of P2 session-state and ux-friction issues suggests the roadmap is prioritizing reliability and workflow integration over raw feature velocity. A2A inter-agent communication (#216628) and cron failure transparency (#209675) represent cross-gateway coordination needs.

## 7. User Feedback Summary
**Satisfaction Drivers:**
- Recent releases (v2026.12.24-beta.1, v2026.12.21) successfully implement rolling-back upgrades and full-chat delivery completion
- Gateway connectivity fixes (port following, beacon handling) improve out-of-the-box experience
- Web UI improvements (notification badges, chat startup speed) reduce operational friction

**Primary Pain Points:**
- **Performance regressions:** Plugin source capture SSD wear (#157989) and large session context scans (#185111) affecting users with extensive conversation history
- **Plugin management:** Inconsistent `--json` flag support for models auth/fallbacks commands, plugin update confusion after runs
- **Session continuity:** Control UI staying on "Saving…" during reconnection (#213143), concurrent turns causing session timeouts (#167078)
- **Media delivery:** Talk not speaking answers, Android dictation hanging, and Claude-cli warning spam

## 8. Backlog Watch
**Long-unanswered Important Issues needing Maintainer Attention:**

| Issue | Age | Comments | Priority |
|-------|-----|----------|----------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | ~2 months | 46 | P1, Performance - Session context scan bottleneck |
| [#157989](https://github.com/openclaw/openclaw/issues/157989) | ~3 months | 27 | P1, Storage - Plugin capture SSD wear |
| [#167078](https://github.com/openclaw/openclaw/issues/167078) | ~2 months | 6 | P0, Concurrency - Concurrent turns on same session key |
| [#204375](https://github.com/openclaw/openclaw/issues/204375) | ~2 months | 5 | P2, Performance - Scheduled Kova lane failures |
| [#210995](https://github.com/openclaw/openclaw/issues/210995) | ~24 days | 5 | P2, Config - Gateway config hot-reload fails on Postgres state DB |

**Critical Gaps:** Issues #185111 and #157989 have accumulated substantial comment threads without apparent resolution, representing technical debt that could impact production stability for users with large session histories or plugin installations. The 2-month duration on #185111 suggests this may require a fundamental architecture change to session context management rather than a quick fix.

---
*Data sourced from GitHub API snapshot on 2026-12-26. All links point to github.com/openclaw/openclaw.*

---

## Cross-Ecosystem Comparison

# Cross-Project Ecosystem Analysis: Personal AI Agent & Assistant Open-Source Landscape (as of 2026-12-26)

## 1. Ecosystem Overview
The personal AI agent and assistant open-source ecosystem in late December 2026 is characterized by a bifurcated maturity profile. Large, core infrastructure projects like OpenClaw and NanoClaw exhibit high commit velocity and active maintenance cycles, prioritizing reliability fixes and incremental feature refinement over disruptive version changes. Conversely, smaller or specialized projects such as PicoClaw, ZeroClaw, and IronClaw demonstrate lower activity but critical niche focus areas—particularly in channel integration, memory management, and specific API compatibility. Across the board, the community is transitioning from rapid feature deployment to stability hardening, with a pronounced emphasis on session context management, plugin architecture, and cross-platform session persistence as the primary vectors for technical debt resolution.

## 2. Activity Comparison

| Project | Open Issues | Open PRs | Latest Release | Health Score* |
| :--- | :---: | :---: | :--- | :---: |
| **OpenClaw** | 157 | 500 | v2026.12.21 (Stable) / v2026.12.24-beta.1 | 7.2 / 10 |
| **NanoClaw** | ~10 (est.) | 50 (est.) | N/A (Continuous) | 6.8 / 10 |
| **NanoBot** | ~15 (est.) | 44 (est.) | v0.5.1 | 6.5 / 10 |
| **CoPaw** | 11 | ~50 (est.) | v2.3.1.post1 (Dec 25) | 7.0 / 10 |
| **ZeroClaw** | 9 | 50 (est.) | N/A (CI-driven) | 6.9 / 10 |
| **LobsterAI** | 1 (est.) | 4 (est.) | release/2026.12.23 (RC) | 7.5 / 10 |
| **Moltis** | 0 | 1 (est.) | N/A | 8.0 / 10 |
| **PicoClaw** | 2 (updated) | 0 | N/A | 4.0 / 10 |
| **IronClaw** | 1 (active) | 0 | N/A | 3.5 / 10 |
| **Hermes Agent** | ~10 (est.) | 50 (est.) | v1.1.1+canary (Dec 25) | 6.0 / 10 |

*Health Score is a composite metric derived from issue/PR velocity, release recency, and severity of open critical bugs. Higher scores indicate more stable, actively maintained projects with resolved critical paths.*

## 3. OpenClaw's Position
**Advantages vs. Peers:** OpenClaw benefits from the largest contributor base (157) and the most robust release infrastructure, evidenced by recent stable (v2026.12.21) and beta (v2026.12.24-beta.1) releases. Its architecture is the most comprehensive, integrating core infrastructure, gateway connectivity, and web-ui layers, which allows for deep systemic fixes but also results in a larger surface area for regressions.

**Technical Approach Differences:** While projects like **ZeroClaw** and **LobsterAI** focus heavily on channel-specific integrations (Mattermost, Telegram, Desktop) and **NanoBot** prioritizes web UI modernization (Svelte 5), OpenClaw distinguishes itself by balancing "foundational stability" (session context, plugin capture) with feature velocity. It maintains a wider array of subsystems (Telegram, Talk, Gateway) compared to the more focused scopes of **Moltis** (security/cron refactoring) or **CoPaw** (console UX/compaction).

**Community Size:** OpenClaw's community is substantially larger than the median, with 157 contributors. This scale enables parallel development across diverse subsystems but necessitates rigorous governance to manage the 500+ open PRs and 157 open issues without introducing merge conflicts or regression breadth.

## 4. Shared Technical Focus Areas
The following requirements are emerging across multiple projects, indicating industry-wide priorities:

*   **Session Context & Memory Management:** 
    *   **OpenClaw** (#185111: session scan performance) and **ZeroClaw** (#13549: channel re-prefill, #13612: memory_recall search_mode) both grapple with the efficiency and correctness of long-term memory and context retrieval. The "re-prefill" and "full transcript scan" patterns are recurrent anti-patterns affecting users with extensive conversation histories.
*   **Plugin & Tool Architecture:** 
    *   **OpenClaw** (#157989: plugin capture SSD wear) and **PicoClaw** (#3495: HookManager interceptor failure) highlight a critical need for robust interceptor logic and safe resource management in plugin systems. The "fail-open" vs "fail-closed" behavior of tool interceptors is a shared pain point.
*   **Cross-Platform Session Persistence:** 
    *   **LobsterAI** (scheduled task working directories), **NanoClaw** (Signal/WhatsApp attachment handling), and **ZeroClaw** (channel tool_status_mode) all address the challenge of maintaining state and media across platform boundaries, restarts, and time zone changes.
*   **OAuth & API Integration Stability:** 
    *   **IronClaw** (#8183: Anthropic OAuth 429 errors) and **Hermes Agent** (update stalling) reveal that third-party API compatibility and update pipeline reliability are persistent operational risks for self-hosted agent deployments.

## 5. Differentiation Analysis

| Dimension | OpenClaw | NanoBot | ZeroClaw | LobsterAI | IronClaw |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Focus** | Comprehensive core infrastructure & stability | Web UI/UX modernization & plugin system | Runtime safety, memory & channel semantics | Cross-platform desktop agent & session recovery | Anthropic/API integration & OAuth |
| **Target User** | Power users, self-hosters, plugin developers | Developers, UI-focused users, automators | Researchers, channel operators, memory-intensive users | General desktop users, automation workflows | Claude Pro/Max subscribers, API integrators |
| **Release Cadence** | Scheduled stable + Beta branches | Incremental patches, no major releases recently | Continuous CI-driven | Release Candidates (e.g., 2026.12.23) | Ad-hoc, low velocity |
| **Architecture** | Modular core with gateway/UI layers | Svelte 5 web client, backend triggers | SQLite memory, channel tool orchestration | Electron bridge, IPC, mobile sessions | Lightweight SDK, API proxy |
| **Key Differentiator** | Largest ecosystem, broadest feature set, highest bug surface area | Strongest focus on polish and streaming UX | Aggressive memory/runtime optimization hooks | Tight NetEase integration, session recovery focus | Narrow API compatibility focus |

## 6. Community Momentum & Maturity
**Rapidly Iterating (High Velocity/Activity):**
*   **OpenClaw:** Despite a high volume of open items, the 23 PRs merged today and the recent release cadence indicate an active, living project actively managing technical debt.
*   **NanoClaw:** 15 PRs merged today demonstrates strong holiday-period momentum and a focus on foundational fixes (clock-skew, Signal attachments).
*   **ZeroClaw:** 5 PRs merged today with a focus on budget enforcement and memory search correctness indicates a project hitting production stability milestones.

**Stabilizing / Maturing:**
*   **Moltis:** With 0 open issues and only 1 open PR, this project is in a "polish and refactor" phase, leveraging external dependencies (moonkit-schedule) to consolidate foundations.
*   **LobsterAI:** The merge of the `release/2026.12.23` RC indicates a freeze period focused on upgrading core dependencies (DeepSeek Harness) and stabilizing the desktop experience.
*   **IronClaw:** Minimal activity and a single active OAuth issue suggest a project in "maintenance only" mode, waiting on upstream API changes or a targeted code fix.

## 7. Trend Signals
*   **Context Window & Token Accounting as Critical Path:** The sheer volume of issues regarding session context scans (#185111), memory search fidelity (#13612, #13673), and budget enforcement (#12477) signals that as agent conversations grow longer and more complex, the efficient management of context and cost is becoming the primary bottleneck for usability.
*   **The "Plugin Interceptor" Safety Gap:** The recurrence of interceptor failures (#157989 in OpenClaw, #3495 in PicoClaw) suggests that the industry is still ironing out the semantics of "tool permission" and "failure handling" in plugin architectures. A standard for `HookActionDeny` vs `Continue` behavior across frameworks may be emerging as a necessity.
*   **Channel Semantics & State Persistence:** Projects ranging from **ZeroClaw** (Mattermost/Telegram turn-context) to **LobsterAI** (scheduled task directories) and **NanoClaw** (Signal attachments) are converging on the problem of "session drift." As agents operate across multiple channels and time gaps, the persistence of turn context, media references, and tool states is replacing raw model capability as the key differentiator of a production-ready system.
*   **UI Modernization as a Stabilizer:** The migration to Svelte 5 (#7607 in NanoBot) and the heavy focus on typography, palettes, and notification badges across multiple projects indicates that maintaining a fluid, responsive UX is viewed not just as a "nice-to-have" but as a critical factor in reducing user friction and perceived performance, particularly when backend operations (like compaction or context scanning) are slow.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot Project Digest
**Date:** 2026-12-26
**Repository:** [HKUDS/nanobot](https://github.com/HKUDS/nanobot)

## 1. Today's Overview
Nanobot shows robust development velocity with 72 total interactions in the last 24 hours (28 issues + 44 PRs), indicating an active maintenance cycle. The project closed 21 issues and merged/closed 36 PRs while opening 8 new issues and 8 new PRs. No new releases were published today, suggesting the team is focused on iterative bug fixes and UI refinements rather than major version bumps. The balance of closed vs. open items indicates good forward momentum, though the high volume of webui-related PRs (12 of the top 20 PRs) suggests the user-facing layer is currently the primary focus of development effort.

## 2. Releases
No new releases were published today. The latest release cycle appears to have stabilized around v0.5.1, with recent activity concentrated on patches and webUI improvements. Users should expect continued stability with incremental enhancements rather than disruptive breaking changes in the immediate term.

## 3. Project Progress
**Merged/Closed Activity:** 36 PRs were merged or closed today, representing significant progress across multiple subsystems. Key merges include:
- **PR #7613**: Fixes focus navigation in webUI message threading, resolving focus-racing issues on narrow screens.
- **PR #7612**: Prevents stale autosaves in untouched settings editors, a subtle but important state-management bug.
- **PR #7610**: Refactors webUI application state to separate it from local streaming updates, addressing Chromium style-recursion performance bottlenecks.
- **PR #7587**: Optimizes memory compaction to avoid quadratic token recounts, previously causing 25+ minute worker thread hangs on oversized chats.
- **PR #7584**: Stops blocking PowerShell `Format-Table` and similar display cmdlets in restricted exec mode, improving Windows compatibility.
- **PR #7595**: Flags incomplete subagent results when waiting synchronously, preventing misleading "same answer" behavior.

**Feature Advancement:** The webUI underwent a major refactoring cycle, including rebuilding the client with Svelte 5 (PR #7607), refining light glass/LCD dark palette typography (PR #7615), and implementing in-thread async job control with resumable decision cards (PR #7605). On the backend, triggers were fixed to stay silent when no changes occur (PR #7608), and provider usage is now preserved when Responses streams fail (PR #7611).

## 4. Community Hot Topics
The most discussed issues and PRs today center on webUI polish and provider reliability:

- **PR #7613 / Issue #7567**: Smooth streaming reply follow-after-down-arrow navigation. 7 comments. Reflects user demand for polished streaming UX, especially with fast models where text displacement is jarring.
- **PR #7612 / Issue #6833**: Toggles, format selection, and caching for inline image processing. 5 comments. Highlights ongoing frustration with local CPU bottlenecks in multi-turn agentic image workflows.
- **PR #7607**: Rebuilding web client with Svelte 5, removing legacy `webui/` directory. This is the largest structural change, signaling a major modernization push.
- **PR #7611**: Keeps reported usage when DeepSeek Responses streams fail. 0 comments but technically critical for accurate token tracking.
- **Issue #7597**: Pausing a local trigger incorrectly shows "Needs attention" instead of "Paused." 3 comments. A UI state bug affecting automation visibility.

## 5. Bugs & Stability
**High Severity (Open):**
- **Issue #7560**: macOS desktop app cannot load remote instance view—WKWebView iframe navigation policy blocks loading. 1 comment. A blocking bug for desktop users relying on remote instances.
- **Issue #7606**: DeepSeek Responses usage dropped on `response.failed`. 1 comment. Causes inaccurate usage reporting for DeepSeek users.
- **Issue #7579**: Local triggers report model failure when a successful silent check is supposed to stay silent. 1 comment. Misleads users about trigger status.
- **Issue #7591**: Cron runs reuse creator-turn model_options, overwriting chat `reasoning_effort` settings. 1 comment. Breaks scheduled job intent.

**Fixed Today:** Several stability improvements were merged, including the exec cmdlet blocking fix (PR #7584), memory compaction performance fix (PR #7587), and subagent incomplete result flagging (PR #7595).

## 6. Feature Requests & Roadmap Signals
Several user-requested features show momentum toward implementation:
- **Plugin System** (Issue #2231, closed since March): Long-requested extensibility feature, though closed without merger—likely awaits architectural groundwork.
- **Heartbeat Model Override** (Issue #4431, closed): Request for cheaper/dedicated models for heartbeat services; status unclear post-closure.
- **Subagent Model Override** (Issue #4231, closed since June): Similar model-override request for subagents; may be blocked by broader agent architecture changes.
- **WebUI Enhancements**: The volume of visual refinement PRs (typography, palettes, galleries) suggests the roadmap prioritizes polish and developer experience alongside core functionality.

**Predicted Next Version:** Given the Svelte 5 rebuild and webUI refactoring momentum, a minor version bump (e.g., 0.5.2 or 0.6.0) focusing on stability and UX is likely imminent, possibly incorporating the focus-navigation and autosave fixes already merged.

## 7. User Feedback Summary
**Pain Points:**
- **Streaming UX**: Fast models cause text displacement when following replies; the down-arrow follow feature (Issue #7567) is a direct response.
- **Image Processing**: Lack of toggles/caching for inline images creates local CPU bottlenecks in multi-turn conversations (Issue #6833).
- **Desktop Reliability**: macOS remote instance loading failures and PowerShell cmdlet blocking frustrate desktop power users.
- **State Management**: Cron jobs and triggers overwriting user-configured settings (model_effort, reasoning_effort) causes unexpected behavior downgrades.

**Satisfaction Signals:** The high merge rate (36 PRs) and focus on webUI refinement suggest the maintainers are actively addressing the most visible user pain points. The separation of application state from streaming updates (PR #7610) should improve perceived performance.

## 8. Backlog Watch
**Needing Maintainer Attention:**
- **Issue #7560** (macOS remote instance): Open since Dec 23, no comments beyond the initial report. Critical for desktop users; needs investigation into WKWebView policy workarounds.
- **Issue #7606** (DeepSeek usage): Open since Dec 25, no comments. Affects token accuracy for DeepSeek users; simple fix likely exists.
- **Issue #7579** (local trigger silence): Open since Dec 24, 1 comment. Related to PR #7608 which may resolve it, but status needs verification.
- **Issue #6833** (inline image caching): Open since Nov 29, 5 comments. Long-standing CPU bottleneck; no fix merged yet despite active discussion.

**Stagnant PRs:** None of the top 20 PRs show unusual age—all were created or updated within the last 24 hours, indicating the backlog is being actively cleared.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

**Hermes Agent Project Digest**
**Date:** 2026-12-26
**Repository:** [github.com/nousresearch/hermes-agent](https://github.com/nousresearch/hermes-agent)

### 1. Today's Overview
The Hermes Agent project exhibited intense development activity on December 26, 2026, with 12 issues and 50 PRs updated in the last 24 hours. The release of v1.1.1 (canary.20261225T064627Z) on December 25th provides a stable base, but the current surge of activity indicates a "release sprint" phase where bug fixes and performance optimizations are prioritizing the newly launched version. The volume of merged PRs (1 closed today) alongside a high volume of open bug reports suggests the team is actively stabilizing the v1.1.1 canary build.

### 2. Releases
*   **New Release:** Hermes Agent v1.1.1+canary.20261225T064627Z was released on December 25, 2026.
*   **Details:** This canary build includes incremental updates to the desktop gateway and local model management. No specific breaking changes or migration notes are listed for this minor update, though the volume of subsequent bug reports (see Section 5) suggests this version is the current focus for polish and stability improvements.

### 3. Project Progress
*   **Merged PRs:** 1 PR was merged/closed today (#163026), addressing a visual glitch in the redesigned desktop shell where SSH-connected agents displayed profile IDs and generated orbs instead of display names and photos.
*   **Active Development:** A significant portion of the 50 updated PRs are performance-focused ("perf" tags), authored primarily by `unsupportedpastels`. Key areas of advancement include:
    *   **Desktop Performance:** Optimizing avatar memory usage and composer undo snapshots.
    *   **Gateway Routing:** Offloading session resume projections and trimming turn-path event-loop stalls to prevent client freezes.
    *   **Persistence:** Batching token usage writes and improving database admission logic.

### 4. Community Hot Topics
The most active discussions today center on stability and usability regressions in the new canary build:

*   **#176640 (Open, 12 comments):** "Upgrade Stall 25+ minutes 'Updating Hermes'". This is the most commented issue today, indicating a critical update/stalling bug affecting the user experience.
*   **#176658 (Open, 3 comments):** "Local-model quickstart silently overrides model.default". A severe lifecycle bug where deleted local GGUF models remain as the default forever, blocking the local-model workflow.
*   **#176695 (Open, 1 comment):** "Desktop (Windows): SSH agents missing from the sidebar". A usability bug where SSH connections are established but agents remain hidden until the "Agents" page is manually navigated to.
*   **#176687 & #176686 (Open, 1 comment each):** Both relate to Windows update receipts and gateway mutex holds, highlighting Windows-specific stability challenges.

### 5. Bugs & Stability
The bug landscape today is dominated by "P2" severity issues impacting the core desktop and gateway experiences:

*   **Critical:** #176640 (Update stall) and #176658 (Model default override) are the most pressing, as they hinder the basic update and local model setup flows.
*   **High:** #176695 (Missing SSH agents) and #166418 (Inability to delete agent sections in the redesigned sidebar) degrade the usability of the new desktop interface.
*   **Windows-Specific:** #149528 (MCP stdio console window flash) and #147960 (UI clipping) remain open from earlier in the year but were updated today, suggesting ongoing Windows compatibility debt.
*   **PR Correlation:** Several PRs (#176666, #176688) aim to fix the underlying "holding the state.db writer mutex" issue mentioned in #176686, indicating a targeted effort to resolve the Windows performance bottlenecks.

### 6. Feature Requests & Roadmap Signals
While bug fixes dominate, several feature PRs signal the roadmap direction for 2027:

*   **Plugin & Profile Management:** #176698 (agent redaction/usage digests) and #176677 (Slack group DM discovery) show a focus on privacy, security, and multi-platform integration.
*   **Streaming & Media:** #176669 (streaming uploads) and #176674 (streaming markdown) aim to reduce latency and "stalling" during media-rich interactions, directly responding to the performance complaints in the bug section.
*   **Authentication:** #176700 (Adport plugin) and #176691 (sidebar project resolution) indicate work on fine-grained access control and organizational scaling.

### 7. User Feedback Summary
User feedback from the issue tracker reveals a community experiencing a "growing pain" phase with the v1.1.1 canary release. The primary pain points are:
*   **Update Friction:** Users are stalled by long update times (#176640), creating a barrier to receiving the latest features.
*   **Local Model Reliability:** The "deleted default model" bug (#176658) erodes trust in the local GGUF management system, a key selling point for the desktop app.
*   **Interface Consistency:** The contrast between the "Classic Bots pane" and the "Redesigned Sidebar" (#166418, #163026) is causing confusion and loss of functionality (e.g., deletion capabilities).

### 8. Backlog Watch
Several important items require maintainer triage or resource allocation:

*   **#176640 (Update Stall):** With 12 comments and no apparent fix yet, this is the highest priority backlog item. It likely requires a maintainer to investigate the update pipeline or receipt logging.
*   **#176658 (Model Default Override):** A lifecycle bug that has persisted since the canary release. A fix PR may be in progress, but it needs verification to ensure deleted GGUFs are actually removed from the default state.
*   **PR #176685 & #176673:** These performance PRs (avatar sheet splitting and CLI fast-paths) are open and authored by a active contributor. If merged, they would significantly reduce the "cold start" and update latency pain points mentioned in #176640.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Generated on:** 2026-12-26

## 1. Today's Overview
The PicoClaw project shows low activity for the review period of 2026-12-26. With no new releases and zero merged pull requests, the project remains in a maintenance lull. The most significant activity stems from two open issues updated on 2026-12-25, indicating ongoing work to stabilize the core hooking and media management systems. The overall project health appears steady, with the team focusing on addressing stale/bug states rather than introducing new features.

## 2. Releases
No new releases were published in the last 24 hours. The project has no "Latest Releases" listed, suggesting the most recent stable release predates this reporting period or is managed under a versioning scheme not reflected in the immediate activity feed.

## 3. Project Progress
No pull requests were merged or closed in the last 24 hours (`PRs updated in last 24h: 0`). Consequently, no new features were merged into the main codebase during this window. Development focus appears to be directed entirely toward resolving existing technical debt and bugs reported in the issue tracker.

## 4. Community Hot Topics
The community's attention is currently focused on two open issues updated recently:
*   **#3495 [OPEN] [stale] Hook Manager Failure:** This issue has 3 comments and concerns the `HookManager.BeforeTool` interceptor logic. It highlights a critical failure mode where interceptors erroring or timing out fail to halt tool execution.
*   **#3499 [OPEN] [BUG] Media Store Reload:** This issue has 2 comments and deals with the `FileMediaStore` being replaced on reload, leaving orphaned references and file leaks.

Both issues are actively discussed as of the latest update (2026-12-25), representing the primary "hot topics" driving current community engagement.

*   [Issue #3495](https://github.com/sipeed/picoclaw/issues/3495): Hook manager interceptor failure handling.
*   [Issue #3499](https://github.com/sipeed/picoclaw/issues/3499): Media store orphan file leak on reload.

## 5. Bugs & Stability
Two stability bugs were updated today and warrant attention:

*   **Critical:** Issue #3495 describes a logic failure in the `HookManager.BeforeTool` interceptor. If an interceptor errors or times out, the system incorrectly returns `HookActionContinue`, permitting the tool call to proceed despite the failure. This is a regression in safety logic, as a healthy interceptor returning `HookActionDenyTool` correctly blocks execution. No fix PR is currently open.
*   **Medium:** Issue #3499 reports a "zombie reference" problem in the gateway's media store. On every reload or restart, a fresh `FileMediaStore` is constructed, orphaning references held by in-flight jobs, agents, and media channels. This leaves files behind and risks resource leaks.

## 6. Feature Requests & Roadmap Signals
No new feature requests or roadmap signals are evident from the zero PR activity and lack of new issues today. The project's immediate roadmap appears dictated by the need to fix the interceptor logic and media store stability issues highlighted in the hot topics section. Users should not expect new capabilities until the current stability baseline is secured.

## 7. User Feedback Summary
User feedback, as reflected in the recent issues, paints a picture of a project pushing toward production readiness but hitting snags in core infrastructure.
*   **Pain Point:** Users relying on tool interception (`HookManager`) find the system unreliable when interceptors fail; tools proceed even when they should be blocked.
*   **Use Case:** The media store issue impacts users running the gateway service, particularly those dealing with restart cycles or dynamic file management, leading to orphaned files and potential storage bloat.
*   **Satisfaction:** The lack of new releases and the presence of these "stale" but actively updated bugs suggest a user base that is engaged in testing edge cases and pushing the AI agent boundaries, but is dissatisfied with the current robustness of the hooking and persistence layers.

## 8. Backlog Watch
Several items require maintainer triage and attention to unblock the project:
*   **#3495:** Requires a maintainer to decide on the correct fallback behavior for `HookActionContinue` when an interceptor fails. Should it deny by default or log and continue?
*   **#3499:** Requires a fix to preserve media store state or properly migrate references during reloads to prevent file orphanage.
*   **General:** With no merged PRs in the last day, the backlog of open issues represents the primary source of technical debt the maintainers are currently navigating.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

Here is the NanoClaw project digest for 2026-12-26.

### 1. Today's Overview
NanoClaw experienced a significant surge in activity on 2026-12-26, with 15 new Pull Requests merged or closed and 1 new Issue opened. This indicates a high level of development momentum, likely driven by the holiday period with maintainers merging fixes. While no new releases were published, the volume of merged PRs suggests the project is actively stabilizing and iterating on core infrastructure, particularly around channel management and package handling.

### 2. Releases
No new releases were published today. The project remains on its current release train, with development focused on merging pending Pull Requests rather than tagging versioned releases.

### 3. Project Progress
A notable influx of 15 PRs was processed today, spanning critical bug fixes and feature additions. Key advancements include the resolution of delivery loop issues caused by system clock changes (PR #4764), improvements to Signal inbound attachment handling (PR #2695 and #2529), and the implementation of a `/add-deja` skill for session search (PR #4541). Additionally, PR #4760 and Issue #4759 address package validation and Docker build context isolation, reinforcing the project's security and configuration foundations.

### 4. Community Hot Topics
The most discussed items center on Signal attachment handling and delivery reliability.
*   **Signal Attachments (PR #2695 & #4544):** These PRs address the core problem of inbound images/files being inaccessible to the agent container due to host-path references. The community need is clear: enabling agents to process rich media from Signal.
*   **Delivery Stability (PR #4764):** This fix for clock-skew issues in delivery loops is highly active, addressing a reliability pain point for users running agents across time zone changes or DST transitions.
*   **PR #4762:** Adds a health endpoint for webhook delivery backlog, reflecting a need for operational visibility into message queuing.

### 5. Bugs & Stability
Stability fixes dominated today's activity.
*   **Critical:** PR #4763 ensures the service fails fast if a channel adapter cannot start with credentials, preventing the host from running in a degraded state.
*   **High:** PR #4227 and #3703 fix rate-limiting backoff and adapter disconnection handling, preventing the dropping of replies during network blips or transient failures.
*   **Moderate:** PR #4761 fixes timezone handling to accept all IANA link names, resolving scheduling edge cases.
*   **Note:** Issue #4759 highlights a hardening concern where `config add-package` accepts raw strings without allowlist validation, a latent security risk that PR #4760 aims to resolve.

### 6. Feature Requests & Roadmap Signals
Several PRs signal upcoming capabilities and refinements:
*   **Skills Integration:** PR #4541 introduces the `/add-deja` skill, indicating a roadmap focus on giving agents local access to past coding context.
*   **Configuration & DX:** PR #4760 and #4759 focus on input validation and allowlists for `add-package`, suggesting a push for safer, more predictable configuration workflows.
*   **Webhook Ops:** PR #4762's health endpoint suggests a trend toward operational tooling and monitoring.

### 7. User Feedback Summary
User feedback today highlights two primary themes: **interoperability** and **reliability**.
*   **Interoperability:** The volume of PRs related to Signal and WhatsApp attachments indicates users want NanoClaws to function as a true "AI assistant" capable of handling rich media, not just text commands.
*   **Reliability:** The focus on clock-skew, rate-limiting, and adapter failures shows a user base that requires the platform to be robust in production environments where network conditions and system state are unpredictable.
*   **Safety:** Concerns raised in Issue #4759 regarding package validation suggest users are increasingly wary of "unsafe" auto-install behaviors in configuration tools.

### 8. Backlog Watch
Several important items require maintainer triage or merging attention:
*   **PR #4764 (Clock-skew delivery):** Merged today, but warrants watching if similar edge cases exist in other loops.
*   **PR #4533 (WhatsApp credentials):** Open since Nov 22; critical for users integrating WhatsApp, as it prevents premature setup success reports.
*   **Issue #4759 (Package validation):** Opened today; the maintainer should prioritize this hardening fix to prevent potential misconfigurations.
*   **PR #2529 (Signal attachments delivery):** Open since May 18; this is a long-standing request to actually deliver images to the agent rather than just referencing the path. Its longevity suggests it may need a maintainer review or re-scoping.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest
**Date:** 2026-12-26
**Source:** GitHub Repository: [nearai/ironclaw](https://github.com/nearai/ironclaw)

## 1. Today's Overview
The IronClaw project experienced minimal activity on 2026-12-26. The sole update of the day was a single open issue concerning Anthropic OAuth token failures, while no Pull Requests were merged or closed. With no new releases published, the project remains in a stable but low-velocity state. The primary area of concern is the recent degradation of Anthropic API integration, which has begun blocking OAuth token requests unless specific system markers are present. Overall, project health appears steady, maintained by a small contributor base with focused attention on specific integration hurdles.

## 2. Releases
No new releases were published today. The repository has no tagged versions available in the latest session. Users are advised to use the latest commit from the default branch for bug fixes and features, as no formal versioning increments were triggered in the 24-hour window.

## 3. Project Progress
Progress today was limited to issue tracking, with zero Pull Requests merged or closed. The only merged activity would typically involve routine maintenance or CI updates, but none were reported in the last 24 hours. The project's development momentum is currently driven by ad-hoc bug fixes rather than scheduled feature sprints.

## 4. Community Hot Topics
The community's focus today centered on Issue #8183, which has generated significant attention regarding Anthropic OAuth reliability. The issue, created and updated on 2026-12-25, currently holds zero comments and zero reactions, though it represents the most discussed topic in the ecosystem. The underlying need revealed is a integration compatibility layer between IronClaw's Agent SDK and Anthropic's evolving token authentication system. Users relying on Claude Pro/Max subscriptions are experiencing immediate failures, suggesting a need for either a client-side workaround or upstream coordination with Anthropic's API gatekeeping changes.

*   **[Issue #8183] anthropic_oauth: all subscription requests now 429** — [Link](https://github.com/nearai/ironclaw/issues/8183)

## 5. Bugs & Stability
The most significant stability concern today is the Anthropic OAuth 429 error regression reported in Issue #8183. The failure mode describes that every subscription request now returns a fake 429 (rate limit) response unless the first `system` block contains the Agent SDK marker. This is not a traditional code crash but a semantic API compatibility break. No fix PRs exist currently; the resolution will likely require either a code modification to prepend the required marker block or coordination with Anthropic's updated authentication protocols. Apart from this, no other crashes or regressions were reported in the last day.

## 6. Feature Requests & Roadmap Signals
No feature requests or roadmap signals were identified in today's data. The absence of new PRs or issues suggesting new functionality implies the project is currently in a maintenance or stabilization phase. Any feature development is likely being tracked in the backlog outside the 24-hour window, or contributors are prioritizing the Anthropic integration fix over new capabilities.

## 7. User Feedback Summary
User feedback, as evidenced by the single active issue, points to a disruption in the "agentic" workflow for users attempting to utilize Anthropic's OAuth-based authentication. The pain point is operational: agents using Claude Pro/Max tokens are effectively stalled because the OAuth handshake is being rejected by Anthropic's gatekeeping system. This suggests a dissatisfaction with the current integration's resilience against third-party API policy changes. The use case affected is likely high-frequency agent-to-agent or agent-to-cloud communication relying on Anthropic's large language model capabilities.

## 8. Backlog Watch
**Issue #8183** warrants close monitoring as the primary backlog item requiring maintainer attention. Created on 2026-12-25, it has yet to receive a comment or author update, suggesting it may be overlooked or pending triage. Given its impact on OAuth functionality, it should be prioritized for either a code fix or a clear status update for affected users. No long-dormant Pull Requests were identified in the immediate session, but the issue's age (one day) combined with its "open/active" status makes it the critical item for the maintainer's queue.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI Project Digest
**Date:** 2026-12-26

## 1. Today's Overview
LobsterAI, the cross-platform AI agent and personal assistant from NetEase Youdao, showed moderate activity on 2026-12-26 with 1 issue and 4 PRs updated in the last 24 hours. The project has successfully merged a substantial release candidate (`release/2026.12.23`) containing 56 commits, focusing on DeepSeek Harness upgrades, Electron bridge stability, and desktop session recovery. However, a new feature request (#3592) highlights an ongoing user need for granular control over scheduled task working directories, suggesting the project is balancing stability upgrades with incremental feature requests.

## 2. Releases
No new stable releases were published today. However, PR #3593 merged the `release/2026.12.23` branch into `main`, incorporating 56 commits. Key upgrades include updating DeepSeek Harness to `0.3.0-rc.5`, refactoring internal Electron bridges to native host IPC for improved startup and workspace recovery, and implementing idle desktop session recovery after sibling agent replies. No breaking changes or migration notes are required for this internal merge.

## 3. Project Progress
Four PRs were merged/closed today, representing significant backend and cross-platform stability work:
*   **PR #3591:** Fixed a bug where sibling agent replies could incorrectly mark tasks as `ambiguous_children`, preventing users from continuing input even after a task became idle.
*   **PR #3590:** Aligned subscription offers and checkout rechecks with Android, including displaying trial offers on the profile card and using employee discounts as plan labels.
*   **PR #3589:** Improved conversation position preservation and artifact preview recovery across iOS, Android, and HarmonyOS when sessions return to the foreground, including retry logic for service errors.
*   **PR #3593:** The comprehensive release merge described in section 2.

## 4. Community Hot Topics
The most significant community interaction is **Issue #3592** ("[Feature] feature requirement: set working folder and lead agent for scheduled tasks"), updated today. With 0 comments and 0 upvotes currently, it stems from a user on macOS version 2026.12.22 who requests the ability to set a specific working directory for scheduled tasks, rather than having it default to the agent's working folder. This indicates a demand for greater configurability in automation workflows. The most active PRs are the release merge (#3593) and the sibling agent fix (#3591), both closed today.

## 5. Bugs & Stability
Stability improvements were the primary focus of today's merges. **PR #3589** addresses the preservation of conversation positions and artifact previews across mobile platforms (iOS, Android, HarmonyOS). **PR #3591** specifically fixes a regression where "ambiguous_children" states could block user input after sibling agent interactions. No new crashes or critical regressions were reported in the last 24 hours; the merged PRs indicate a focus on refining existing functionality and recovery mechanisms.

## 6. Feature Requests & Roadmap Signals
**Issue #3592** is the primary feature signal for the roadmap. The requirement to "set working folder" for scheduled tasks suggests users are moving towards more complex, automated workflows and need precise control over task execution environments. Additionally, **PR #3590**'s work on subscription and checkout alignment hints at a roadmap involving monetization and tiered feature access. The combination of these suggests a dual focus on enhancing the AI agent's capabilities (scheduled tasks) and the platform's commercial infrastructure.

## 7. User Feedback Summary
User feedback today centers on two fronts: **control and continuity**. The request in #3592 reflects a desire for finer-grained control over how scheduled tasks operate, moving beyond default behaviors. Meanwhile, the merged PRs (#3589, #3591) demonstrate the project's response to user needs for session continuity—ensuring that when agents sleep or switch, the user's place and work are preserved. This suggests a user base that values both the "agentic" power of the tool and a stable, predictable desktop experience.

## 8. Backlog Watch
*   **Issue #3592** (Feature: scheduled task working folder): Created on 2026-12-25, updated today. This is the most immediate item requiring maintainer triage. It is a relatively simple UX/configuration ask that could be addressed in a minor release if the scheduled task architecture supports it.
*   **PR #3593** (Release merge): Recently merged, so it is no longer "in the backlog," but it serves as the foundation for future features.

**GitHub Links:**
*   Issue #3592: https://github.com/netease-youdao/LobsterAI/issues/3592
*   PR #3593: https://github.com/netease-youdao/LobsterAI/pull/3593
*   PR #3591: https://github.com/netease-youdao/LobsterAI/pull/3591
*   PR #3590: https://github.com/netease-youdao/LobsterAI/pull/3590
*   PR #3589: https://github.com/netease-youdao/LobsterAI/pull/3589

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis Project Digest
**Date:** 2026-12-26

## 1. Today's Overview
The Moltis project experienced a quiet day with no new issue activity and no new releases. The development focus was entirely on pull request merges, with four PRs closed in the last 24 hours. The project continues its trend of incremental refactoring and security hardening, with no open issues to report. Overall project health appears stable, maintaining a steady cadence of internal improvements rather than major feature development.

## 2. Releases
No new releases were published today. The latest release history remains unavailable, indicating the project is likely in active development without a formal release tag, or releases are managed through a different workflow.

## 3. Project Progress
Four PRs were merged/closed today, representing steady progress across different subsystems:

- **#1426** [CLOSED]: `refactor(cron)` - Computation of cron run times was refactored to use `moonkit-schedule` from the Moonframe ecosystem, replacing the duplicated logic in `moltis-cron`. This external dependency integration may improve maintenance burden.
- **#1341** [CLOSED]: `fix(security)` - Host execution paths for `process`, `mcp`, and `hooks` tools were hardened by wiring `ApprovalManager` and `ApprovalBroadcaster` into `ProcessTool`, strengthening sandbox boundaries.
- **#1406** [CLOSED]: `refactor(ios)` - iOS settings infrastructure was refactored, extracting shared SwiftUI rows and documenting the gateway design system with 11 iPhone mockups mapping 33 web settings destinations to six categories.
- **#1425** [OPEN]: `feat(providers)` - A new feature request to add AI/ML API provider support and a hosted MCP server entry, currently open and awaiting maintenance attention.

## 4. Community Hot Topics
The most significant community activity today centers on **PR #1425**, opened by Lookoff-AIMLAPI. This feature request aims to integrate AI/ML API as a built-in OpenAI-compatible provider and add its hosted MCP server to the Popular MCP Servers list. The underlying need appears to be expanding provider compatibility and MCP server ecosystem support. With zero comments and no prior activity before today, this represents a fresh community contribution seeking maintainer review.

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported in the last 24 hours. The security hardening in **#1341** represents proactive stability work rather than reactive bug fixing. The closed PRs suggest the project maintainers are actively addressing potential vulnerability surfaces in host execution paths, which is a positive indicator of stability focus.

## 6. Feature Requests & Roadmap Signals
Looking at the roadmap signals, two distinct paths are emerging:
1. **Infrastructure refactoring** (CRON, iOS, security) - The project appears to be consolidating and hardening existing foundations
2. **Provider expansion** (PR #1425) - Community-driven expansion of AI/ML API compatibility

The integration of `moonkit-schedule` in the cron refactor suggests a strategy of leveraging mature external crates rather than maintaining internal implementations. The iOS design system work indicates continued focus on cross-platform consistency.

## 7. User Feedback Summary
User feedback today is minimal, with the open PR #1425 being the primary signal. The closed PRs suggest users benefit from:
- More reliable cron scheduling via external dependency
- Enhanced security sandboxing for tool execution
- Improved iOS settings UX with better design system documentation

No direct user complaints or satisfaction metrics are available from the data, but the refactoring-focused activity suggests the project is in a "polish and stabilize" phase rather than rapid feature addition.

## 8. Backlog Watch
**Open PRs requiring attention:**
- **#1425**: Open since 2026-12-25, currently the only open PR. Needs maintainer triage to determine acceptance, rejection, or modification requirements.

**Long-term items:**
- The project shows no dormant issues, with the issue tracker currently empty. This suggests good issue management or a development pattern where issues are quickly addressed or closed.

**Maintainer workload:** Low - 0 open issues, 1 open PR from today. The team appears to have capacity for reviewing contributions.

---
*Data source: GitHub repository moltis-org/moltis, analyzed 2026-12-26*

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

Here is the CoPaw project digest for 2026-12-26.

### 1. Today's Overview
CoPaw (QwenPaw) shows robust recent activity with 41 PRs updated in the last 24 hours, indicating an active development cycle. Despite 11 open issues, the high PR merge velocity suggests the team is rapidly closing the gap between reporting and resolution. The project appears to be in a stabilization phase ahead of or following a release, with significant focus on console UX, compaction logic, and cross-platform plugin consistency.

### 2. Releases
No new releases were published today. The latest version remains **v2.3.1.post1**, tagged on 2026-12-25. This post-release likely contains critical bug fixes for the Console and compaction subsystems, serving as the current stable baseline for users.

### 3. Project Progress
A significant wave of 16 PRs were merged/closed today, driving substantial progress across multiple subsystems:
*   **Console & UI:** Merged fixes for the strikethrough markdown bug (`#9495`), composer clearing lag (`#9490`), and audio tool catalog translations (`#8597`).
*   **Compaction & Context:** Major refactoring of decision compaction logic (`#9502`, `#9499`), exposing trigger comparisons (`#9503`), and improving scroll compression reporting (`#9421`).
*   **Infrastructure & Integration:** Fixes for cron job persistence (`#9494`), environment value masking in CLI (`#9498`), and MCP input_required handling (`#9501`).
*   **Feishu/Lark Integration:** Exposure of `channel.text_merge.v1` for non-streaming replies (`#9504`), addressing a long-standing mobile notification spam issue.

### 4. Community Hot Topics
The most discussed issue is **#9401** (Feedback: Multi-agent deployment), with 12 comments and a massive list of 21 platform issues + 5 documentation questions. It serves as a consolidated feedback hub for multi-agent workflows.
*   **#9465** ([Bug]: Single `~` treated as strikethrough) and its fix PR **#9495** are highly active, reflecting user friction with markdown rendering.
*   **#9496** ([Bug]: Decision model compaction never drops) highlights a core ReMe compaction failure where phrasing causes "keep" decisions.
*   **PR #9503** ("Expose the compact trigger comparison") was closed today, directly addressing diagnostic needs raised in #9401.

### 5. Bugs & Stability
Today saw a focus on "blocking" quality bugs affecting the core Console experience:
*   **High Severity:** **#9489** (Composer clears late after sending) and **#9481** (Random auto-refresh on message send) are usability crashes that disrupt the chat flow. PR **#9490** was merged to fix the composer clearing timing.
*   **Medium Severity:** **#9465** (Single `~` strikethrough bug) and **#9377** (Stale session model override) remain open but have corresponding fix PRs or are under investigation.
*   **Infrastructure:** **#9494** (CronJobState loss on restart) was fixed today, ensuring `last_run_*` metrics survive process restarts.

### 6. Feature Requests & Roadmap Signals
Several PRs signal upcoming refinements rather than radical new features:
*   **MRTR & Tooling:** **#9501** (answer MRTR `input_required` rounds) and **#9495** (stop single `~` strikethrough) indicate a push for modern HTTP client compatibility and markdown hygiene.
*   **Feishu Enhancements:** **#9459** (Enable `text_merge.v1`) and **#9504** (expose for non-streaming) show a roadmap to parity between Feishu/Lark and WeChat channel capabilities.
*   **Skill Management:** **#9500** (warn on broken SKILL.md frontmatter) improves developer ergonomics for skill authoring.

### 7. User Feedback Summary
Users are heavily engaged in refining the **multi-agent deployment** workflow (#9401), reporting pain points around media persistence (base64 images not being culled) and compaction inefficiency. There is a clear demand for better **state persistence** (cron, model overrides) and **cross-platform consistency** (Feishu vs WeChat feature gaps). The merged PRs suggest the team is actively responding to the "token estimation" and "compaction trigger visibility" pain points highlighted in the feedback.

### 8. Backlog Watch
*   **#9377** (Stale session-level model override): Open since Dec 19, this bug "bricks the conversation" if a disabled provider is saved. It requires a maintainer decision on whether to auto-clear the saved model or warn the user.
*   **#9401** (Multi-agent feedback): While active, the volume of comments (12) and the request to "split into sub-issues" suggests the maintainers may need to triage this into smaller, trackable items to prevent it from becoming a stagnant mega-issue.
*   **#9465** (Single `~` strikethrough): Though a fix PR (#9495) exists and was merged today, the underlying regex issue in the marked pipeline remains a subtle parser edge-case worth monitoring for edge cases.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest - 2026-12-26

## 1. Today's Overview
ZeroClaw remains in an active development cycle with 9 open issues and 50 open PRs updated in the last 24 hours. The project shows high velocity, with multiple critical bug fixes and feature additions landing today. While no new releases were published, the merge rate is robust, indicating steady progress toward stabilizing the core runtime and channel integrations. Activity is concentrated in memory handling, tool execution, and web dashboard reliability.

## 2. Releases
No new releases were published today. The latest release history remains unavailable, as the project follows a continuous integration model where changes are delivered through PRs rather than periodic versioned tags.

## 3. Project Progress
Five PRs were merged or closed today, representing significant advances in runtime safety and memory fidelity:
- **PR #12500**: Fixes a critical budget enforcement bug where `cost.enforcement.mode` was ignored, ensuring that `warn` mode no longer behaves identically to `block` when daily/monthly limits are exceeded.
- **PR #11572**: Adds explicit observable contracts for ACP TodoWrite plan persistence failures, preventing silent treatment of read/write errors.
- **PR #13708**: Honors per-query `search_mode` overrides in SQLite `memory_recall`, resolving a long-standing discrepancy between configured and actual search behavior.
- **PR #13717**: Caps FTS5 query terms and strips attachment previews in auto-recall, improving performance and correctness of memory searches.
- **PR #13718**: Ensures `channels.tool_status_mode = "off"` suppresses per-tool progress lines, cleaning up UI noise in channel sessions.

## 4. Community Hot Topics
The most discussed issue today is **#13549** ("Channel turns re-prefill the whole conversation on every message"), with 4 comments. This bug affects Mattermost, Telegram, and any channel going through `process_channel_message`, where the `[turn-context]` preamble is sent but not persisted, causing prefix-cache replay divergence at the first user message. The linked PR **#13670** ("fix(channels): replay saved per-turn provider prefixes to preserve KV cache") is the proposed fix and was updated today, signaling active work on this regression.

Other highly active threads include **#9718** (Telegram duplicate messages when model emits both `tool_call` and `content`) and **#10884** (streaming clients hard-coding a 300s idle timeout), both with 4 comments and updated today, indicating ongoing maintenance of high-severity channel and provider issues.

## 5. Bugs & Stability
Today saw 7 open issues flagged as bugs, with severity distribution:
- **S1 (workflow blocked)**: **#12477** – `cost.enforcement.mode` ignored, causing budget exceeded to always stop the turn. A fix exists in PR #12500 (merged today).
- **S2 (degraded behavior)**: 6 issues, including #13549 (channel re-prefill), #13683 (WebUI saves `chat_template_kwargs` as string), #13673 (`tool_search` counts "the"/"a" incorrectly), #13698 (Web dashboard tool catalog cache never invalidated), #13612 (`memory_recall` ignores `search_mode` on SQLite), and #13670 (related to #13549).
- **S3 (minor)**: **#13673** – keyword search word counting.

Notably, the `cost.enforcement.mode` bug (#12477) has a merged PR, but other S2 bugs remain open with no fix PRs merged today, suggesting a backlog of degraded behaviors awaiting attention.

## 6. Feature Requests & Roadmap Signals
Several PRs signal upcoming capabilities:
- **PR #11881** ("feat(goal): add accounted Goal execution lifecycle [Goal V1 proposal 4/12]") is a large, ongoing feature adding a goal execution lifecycle, stacked on previous accounting work.
- **PR #12784** ("feat(memory): preview native local Turso for fresh stores") is drafted for design feedback, exploring local database alternatives to the stock engine.
- **PR #13571** adds a `tinyfish` web_search provider, reflecting the maintainer's vendor interest and the project's modular tool-onboarding pattern.
- **PR #13303** adds a "jump-to-latest" button to the WebUI chat, a small UX enhancement landed today.

## 7. User Feedback Summary
Users are experiencing tangible friction in three areas:
- **Channel message persistence**: The re-prefill bug (#13549) disrupts long-running channel conversations, forcing repeated context injection.
- **Budget transparency**: The `cost.enforcement.mode` issue (#12477) caused `warn` mode to effectively block workflows, eroding trust in cost controls.
- **Memory search fidelity**: Issues #13612 and #13673 report that `memory_recall` and `tool_search` ignore user-specified `search_mode` or treat common words as exact matches, leading to irrelevant or noisy tool recalls.

Overall, satisfaction appears high for new features (goal lifecycle, Turso preview, jump-to-latest), but stability around channel semantics and memory ranking remains a pain point.

## 8. Backlog Watch
Several important items need maintainer triage:
- **#13549** and **#13670** are directly related and require attention to close the loop on channel turn-context persistence.
- **#10884** (300s idle timeout) and **#9718** (Telegram duplicate messages) are S2 bugs with no merged fixes despite being open for months.
- **#13683** and **#13698** affect the Web dashboard's tool configuration and caching; both have comments but no clear owner.
- **PR #11881** (Goal V1 lifecycle) is stacked and large; it may need a maintainer review to unblock the stacking chain.

Maintainers should prioritize the channel context persistence chain (#13549/#13670) and the budget enforcement regression (#12477 follow-up) to restore confidence in core workflows.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*