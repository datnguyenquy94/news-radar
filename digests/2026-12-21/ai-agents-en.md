# OpenClaw Ecosystem Digest 2026-12-21

> Issues: 177 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-21 05:04 UTC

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

### OpenClaw Project Digest
**Date:** 2026-12-21

#### 1. Today's Overview
The OpenClaw project shows intense short-term activity with 500 PRs and 177 issues updated in the last 24 hours, indicating a rapid release cycle and active maintenance. Despite the high volume of updates, there are zero new releases, suggesting the team is focused on stabilizing the 2026.11.5 baseline and addressing critical bugs rather than shipping new versions. The "clawsweeper" triage workflow is heavily engaged, processing a backlog of stale issues and linked PRs. Overall project health appears robust, with a high merge rate (178 PRs closed) against a large open pool (322 open), though the sheer volume of activity may pose coordination challenges for maintainers.

#### 2. Releases
No new releases were published today. The latest stable baseline remains **2026.11.5** (commit e13cf15). Users on this version are reporting several update failures and session stability issues, indicating a need for a potential 2026.12.1 or patch release to address the accumulated bugs in the current train.

#### 3. Project Progress
A significant wave of merges occurred today, with 178 PRs closed. Key advancements include:
*   **Session Stability:** PR #229247 fixes a critical bug where a discarded child result could stall a goal indefinitely, preventing the chat from progressing.
*   **UX Refinements:** PR #228989 improves the chat UI by dimming only follow-ups waiting on an active turn, reducing visual noise during command execution. PR #229024 ensures QuickTime preview filenames remain visible in saved chats.
*   **Infrastructure & Diagnostics:** PR #226577 refactors performance validation lanes into the QA Lab, and PR #228610 optimizes update wait times by avoiding redundant archive reads.

#### 4. Community Hot Topics
The most active discussion centers on the **Control UI Sessions sidebar regression** (Issue #201861, #200781, #201880). Three related issues, all updated today, report that the 2026.11.5 update replaced the all-agents sidebar with an agent-only roster, dropping session rows and breaking the "Show all agents" functionality. Users report that clicking agent rows does nothing and the sidebar only displays headers. This appears to be a breaking change in the UI layout affecting all major platforms.

Other high-interest topics include:
*   **Update Failures:** Reports for versions 2026.11.4 and 2026.11.5 (e.g., Issues #201400, #201880, #202121) are prevalent, often involving platform-specific Node.js version conflicts (e.g., Node 26.x) and SQLite database bloat.
*   **Prompt Cache Invalidations:** Issue #202001 discusses system prompt churn invalidating caches in `openai-completions` setups.

#### 5. Bugs & Stability
Stability concerns are concentrated on the 2026.11.5 release. Key bugs include:
*   **Session State Loss:** Issue #200986 reports that assistant content delivered during an abnormal run (crash/timeout) is never memory-indexed, leading to "silent recall loss."
*   **Database Performance:** Issue #201251 highlights a severe performance regression where `openclaw update` walks every file of protected roots, taking over 5,400 seconds with 603.8 MiB of state data.
*   **Gateway Crashes:** Issue #211482 (open PR) fixes a Linux hostname change crash loop, while Issue #201394 reports that `--skip-health` flags fail to verify Gateway reachability after startup.
*   **New Issues Today:** #229102 and #229100 report `MaxListenersExceededWarning` and `agents.create` timeouts during cold starts, indicating runtime initialization fragility.

#### 6. Feature Requests & Roadmap Signals
Feature requests today focus on provider compatibility and hook transparency:
*   **Provider Support:** PR #201810 requests adding Mistral as an image-generation provider, and Issue #202123 requests support for the new `gpt-live-1.1` model.
*   **Hook Enhancements:** Issue #201937 requests `modelProviderId`/`modelId` in `agent_end` hook context for CLI backends, and Issue #200471 requests hooks detect when a durable context engine already owns an attempt.
*   **Workflow Automation:** Issue #202151 requests random progress labels for status updates, mirroring Claude Code's spinner behavior.

#### 7. User Feedback Summary
User pain points are heavily skewed toward the **2026.11.5 update** and **Cross-Platform consistency**.
*   **Windows Users:** Report issues with autologon (#201215) and Windows Hub version mismatches (#200822), where the Hub shows macOS/Linux versions while Windows lags behind.
*   **Session Management:** The "Sessions sidebar" regression (#201861) is the most visible UX friction, leaving users unable to navigate agent sessions effectively.
*   **Update Reliability:** A steady stream of "update failure" reports (#201400, #201880, #202079) indicates that the update mechanism is fragile, particularly on ARM64/darwin platforms and when dealing with package retention/backup.

#### 8. Backlog Watch
Several long-standing or critical issues require immediate maintainer attention:
*   **#200781 [Diamond Lobster]** – The Sessions sidebar rendering bug (13 comments). This is the top-priority UI regression.
*   **#201251 [Diamond Lobster]** – The 5409-second update walk issue (8 comments). A performance blocker for large installations.
*   **#202001 [Silver Shellfish]** – Prompt cache invalidation (11 comments). A data integrity issue for OpenAI-compatible setups.
*   **#229242 [Diamond Lobster]** – Fix to stop sending Antigravity setup instructions to non-admin chat users (4 comments, created today). A security/UX polish item.
*   **#229232 [Unranked Krab]** – MCP sign-in fix requiring security review (created today). A sensitive auth flow issue.

---

## Cross-Ecosystem Comparison

### 1. Ecosystem Overview
The 2026-12-21 snapshot reveals a fragmented yet vibrant open-source ecosystem for personal AI assistants and agent frameworks. Activity is concentrated in a few "core" projects—OpenClaw, NanoBot, and Hermes Agent—characterized by rapid iteration and high merge velocities. Meanwhile, several niche projects (ZeptoClaw, PicoClaw, NanoClaw) show low activity or stabilization. The landscape is defined by a dichotomy: major frameworks are actively solving stability, security, and cross-platform integration challenges (Windows tray CPU, database bloat, update failures), while smaller projects focus on specific integrations (Feishu/Lark, Anthropic migration) or niche workflows. Security hardening and UI polish are universal priorities, indicating a maturing market moving from "feature addition" to "reliable operation."

### 2. Activity Comparison
| Project | Issues Updated | PRs Updated | Releases (24h) | Health Score |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 177 | 500 | 0 | ⭐⭐⭐⭐⭐ (High Velocity/Stable Baseline) |
| **NanoBot** | 3 | 94 | 0 | ⭐⭐⭐⭐⭐ (Strong Merge Rate 91/94) |
| **Hermes Agent** | 23 | 50 | 0 (v1.0.8 recent) | ⭐⭐⭐⭐ (Consolidation Phase) |
| **LobsterAI** | 2 | 4 | 0 | ⭐⭐⭐ (Windows Stability Concerns) |
| **CoPaw** | 24 | 26 | 0 (v2.3.1.post1) | ⭐⭐⭐⭐ (Active Bug Fixing) |
| **Moltis** | 3 | 8 | 0 | ⭐⭐⭐⭐ (Feature Velocity) |
| **ZeroClaw** | 11 | 50 | 0 | ⭐⭐⭐⭐ (High Security Focus) |
| **PicoClaw** | 0 | 6 | 0 | ⭐⭐⭐ (Security Hardening) |
| **ZeptoClaw** | 1 (Closed) | 0 | 0 | ⭐⭐ (Dormant) |
| **NanoClaw/NullClaw/IronClaw** | 0 | 0 | 0 | N/A (Inactive) |

### 3. OpenClaw's Position
OpenClaw dominates the ecosystem in raw activity volume (500 PRs/177 issues), functioning as the primary reference point for the "AI assistant" paradigm. Its technical approach is distinguished by a robust session management model and a rigorous update train (2026.11.5), though it currently faces a "2026.11.5 regression" where the Control UI Sessions sidebar was broken, replacing the all-agents view with an agent-only roster. Compared to peers, OpenClaw has the largest community pool (322 open PRs) but the highest coordination overhead. Its health is robust but strained, prioritizing critical bug fixes over new features, which differentiates it from the more feature-forward NanoBot and Moltis.

### 4. Shared Technical Focus Areas
Across the ecosystem, several cross-project imperatives emerge:
*   **Windows Stability & Tray Management:** LobsterAI reports 14-15% CPU hogging in the main process tray, while OpenClaw and CoPaw deal with Windows session creation `PermissionError(13)` and file locking issues on exFAT drives.
*   **Update Mechanism Reliability:** OpenClaw, Hermes Agent, and CoPaw all report critical "update failure" bugs (Node.js version conflicts, `electron-winstaller` download failures, SQLite bloat), indicating a shared need for more robust, cross-platform update engines.
*   **Security Hardening:** ZeroClaw (memory key confusion, TTS provider injection) and PicoClaw (Cron policy bypass, PTY session security) are aggressively addressing policy bypasses and command injection vectors, signaling a market shift toward "safe-by-default" agent execution.
*   **MCP/Provider Integration:** NanoBot, Hermes Agent, and Moltis are actively expanding Model-Provider-Compatibility (MCP) presets (Health Vietnam, Paper/Sunset styles, 1Password integration), reflecting a need for low-friction tool plug-and-play.

### 5. Differentiation Analysis
*   **Feature Focus:** OpenClaw and CoPaw are "platform breadth" projects, supporting diverse models, CJK contexts, and complex session architectures. In contrast, PicoClaw and ZeptoClaw are "integration depth" projects, focusing on specific channel connections (Feishu, DuckDuckGo) or security modules.
*   **Target Users:** OpenClaw and Hermes Agent target power users and developers requiring extensive customization and desktop control. NanoBot and Moltis target a broader user base seeking accessible WebUI experiences and conversation import/export. ZeroClaw and LobsterAI cater to users concerned with resource management (scheduler jitter, tray CPU) and API key security.
*   **Technical Architecture:** Hermes Agent and OpenClaw employ monolithic desktop frameworks (Electron-based), while NanoBot and CoPaw lean into modular WebUI architectures. PicoClaw utilizes a PTY (Pseudo-Terminal) architecture for remote session management, distinguishing it from the file-based or in-process memories of other projects.

### 6. Community Momentum & Maturity
**Rapidly Iterating (High Velocity):** OpenClaw (500 PRs), NanoBot (94 PRs), ZeroClaw (50 PRs), and CoPaw (26 PRs) are in active sprint modes, pushing high volumes of bug fixes and UI refinements. They exhibit "release train" mentalities (OpenClaw's 2026.11.5 baseline) or "canary build" cycles (Hermes Agent).
**Stabilizing/Feature Complete:** Moltis shows signs of maturation with CodeQL security scanning closures and PyPI naming audits. PicoClaw and NanoClaw are effectively dormant, focusing on closing legacy items.
**Mature/Stable but Quiet:** LobsterAI and Hermes Agent are in "consolidation phases" following major releases (v1.0.8, bug-fix cycles), focusing on polishing existing features rather than aggressive expansion.

### 7. Trend Signals
*   **The "Stability Tax":** The sheer volume of "update failure" and "Windows compatibility" bugs across OpenClaw, Hermes, and CoPaw suggests that as AI agents become more capable, the operational overhead of maintaining them (OS integration, update paths, database management) is the primary bottleneck for adoption.
*   **Security by Design:** The parallel emergence of "guardCommand" bypasses (PicoClaw), "memory clear" data loss (ZeroClaw), and "tray CPU leaks" (LobsterAI) indicates that the community is prioritizing the prevention of agent-induced system instability over raw capability benchmarks.
*   **CJK & Localization Imperative:** The explicit call-out of CJK context undercounting (#9295 in CoPaw) and CJK character counting fixes (#3490 in PicoClaw) highlights a growing demand for global usability, moving beyond English-centric tokenization.
*   **Cross-Platform Consistency as a Differentiator:** Projects that solve the "Works on Linux but breaks on Windows" gap (evident in OpenClaw's Windows Hub mismatches and LobsterAI's tray issues) will likely capture the enterprise and power-user market share.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot Project Digest
**Date:** 2026-12-21

---

## 1. Today's Overview

NanoBot exhibits a flurry of activity typical of a project in its final development sprint of the year. A total of **94 Pull Requests** were updated in the last 24 hours, with 91 merged or closed and only 3 remaining open. This high velocity suggests the team is consolidating features and addressing accumulated technical debt before the holiday period. Three new Issues were opened today, focusing on WebUI refinements and MCP integrations, while no new releases were published. The project remains in a stable state with a healthy merge rate, though the volume of activity indicates a push toward completing pending web interface improvements and infrastructure enhancements.

---

## 2. Releases

**No new releases were published today.**

The latest commit history is dominated by Pull Request merges rather than version tags. Users should expect the current development build to contain the fixes and features merged in this session.

---

## 3. Project Progress

**91 Pull Requests were merged or closed today.**

The merged contributions represent a significant push across the WebUI and backend infrastructure. Key areas of advancement include:

*   **WebUI Polish:** A cluster of PRs focused on responsive design and accessibility. Notably, #7384 and #7385 addressed narrow-screen layout issues and watermark removal in the chat composer, while #7411 and #7413 tackled channel setup UX, settings validation, and token usage heatmaps.
*   **Transition Refinement:** PR #7486 performed a holistic pass on WebUI transitions (drawers, workbenches, surfaces), standardizing motion using `cubic-bezier(0.22, 1, 0.36, 1)` and spring physics for a consistent feel.
*   **Bug Fixes:** Critical stability fixes landed, including #7401 (Codex compaction retry) and #7406 (Anthropic key migration handling). #7485 and #7484 resolved hover target distinction and workspace background visibility issues.

---

## 4. Community Hot Topics

### Most Active Issues

*   **#7483 [NEW] [Feature] Add Health Vietnam keyless streamableHttp MCP preset** (Created/Updated: 2026-12-21)
    *   **Link:** [HKUDS/nanobot Issue #7483](https://github.com/HKUDS/nanobot/issues/7483)
    *   **Analysis:** This is the most recent issue, reflecting the project's commitment to a "keyless" ecosystem. The user requests the addition of a Health Vietnam preset to the existing list of free MCP presets (Firecrawl, Parallel Search, Exa). It underscores a strong community demand for region-specific, zero-configuration tool integration, allowing users in specific domains to connect services without OAuth hurdles.

*   **#7389 [OPEN] Feature: SQLite WAL Kanban board, async full-MCP worker dispatcher, and WebUI tab** (Updated: 2026-12-21)
    *   **Link:** [HKUDS/nanobot Issue #7389](https://github.com/HKUDS/nanobot/issues/7389)
    *   **Analysis:** A comprehensive feature request addressing "durable state" and "dependency ordering" for long-running tasks. It highlights the community's need for a robust task management system within the agent framework, specifically mentioning SQLite WAL for crash recovery and worker dispatching.

### Most Active PRs

*   **#7487 [OPEN] fix(webui): reserve video space and reuse cached byte ranges** (Created/Updated: 2026-12-21)
    *   **Link:** [HKUDS/nanobot PR #7487](https://github.com/HKUDS/nanobot/pull/7487)
    *   **Analysis:** A bugfix addressing a specific visual glitch where 640x360 videos pushed messages down by 138px. It reveals the project's ongoing focus on media handling stability and browser cache optimization within the WebUI.

*   **#7486 [OPEN] [webui, feature] refine view, drawer, workbench, and surface exit transitions** (Created/Updated: 2026-12-21)
    *   **Link:** [HKUDS/nanobot PR #7486](https://github.com/HKUDS/nanobot/pull/7486)
    *   **Analysis:** A feature PR refining the "motion language" of the UI. Its presence at the top of the active PR list alongside #7487 indicates a dual focus on polish (fixing videos) and aesthetics (transition refinements) happening simultaneously.

---

## 5. Bugs & Stability

The merged PR list reveals a strong focus on eliminating regressions and edge-case bugs in the WebUI:

*   **Media Caching ( #7487 ):** Fixes video space reservation and byte-range reuse. Severity: Medium (visual glitch, not functional crash).
*   **Channel UX ( #7411, #7413 ):** Fixed form validation, QR/OAuth polling, and secret removal. These are critical for user onboarding and daily usage.
*   **Codex Compaction ( #7401 ):** Retries interrupted native compaction before generation. This addresses a "long run timeout" issue, improving reliability for heavy tool users.
*   **Anthropic Migration ( #7406 ):** Fixes duplicate model naming and gateway migration requests on fresh installs.

**No critical crashes or "blocker" bugs were reported in the 24-hour window; the activity is primarily UI/UX refinements and targeted bug fixes.**

---

## 6. Feature Requests & Roadmap Signals

The open issue queue and recent PRs offer clear signals about the project's roadmap trajectory:

*   **Modular MCP Presets:** The volume of PRs adding new presets (e.g., #7405 adding Paper/Sunset styles, #7483 requesting Health Vietnam) and the discussion in #7483 about "keyless streamableHttp" presets indicates a roadmap focused on **low-friction tool integration**. The project is moving toward a model where users can plug in utilities without managing API keys.
*   **Task Durability & Worker Management:** Issue #7389 is a "wishlist" item for a SQLite WAL-based Kanban board and async dispatcher. If implemented, this would be a major architectural shift enabling long-running, crash-safe agent workflows.
*   **WebUI Polish:** The sheer number of PRs (#7384 through #7413) dedicated to toolbar placement, scrollbars, and focus management suggests the "1.0" or "stable" phase of the interface is being finalized.

**Prediction:** The next version release will likely include the new aesthetic styles (Paper/Sunset) and further refinements to the MCP preset library, possibly accompanied by the initial landing of the durable task management system outlined in #7389.

---

## 7. User Feedback Summary

**Pain Points:**
*   **Visual Consistency:** Users are experiencing "gray strips" from hover states (#7485) and toolbar overlap with window controls on Windows (#7346). The team is actively addressing these "pixel-perfect" complaints.
*   **Media Handling:** The video layout bug in #7487 indicates that embedding and caching large media is a current friction point.
*   **Onboarding Friction:** Issues #7411 and #7406 highlight that setting up channels (especially Anthropic) and managing secrets can be unintuitive for fresh installers, requiring specific migration paths.

**Satisfaction:**
*   The high merge rate (91/94) and the focus on "reduced-motion-safe" transitions (#7486) suggest users appreciate a polished, performant interface. The addition of built-in themes (#7405) was well-received, offering alternatives to custom image backgrounds.

---

## 8. Backlog Watch

These items require maintainer attention or are at risk of being overlooked amid the high PR volume:

*   **#7389 (Open, 5 days old):** This is the most significant "long-term" item. It requests a fundamental shift in how the bot handles task state (SQLite WAL, exclusive locking). As the project moves toward more autonomous agents, this architectural feature may be essential, but it has attracted only 1 comment so far.
*   **#7432 (Open, 4 days old):** Requests an "Optional Hindsight memory backend." This reflects a niche but growing user base wanting to integrate external, self-hosted memory systems (like the Hindsight project) rather than relying on NanoBot's internal file-based memory.
*   **PR #7487 (Open):** While a fix, it remains open. Given the high velocity of merges, maintainers should ensure this low-effort visual fix is reviewed and merged to clear the queue.

**Project Health Assessment:** NanoBot is in a highly active maintenance phase. The ratio of closed to open PRs (91:3) is excellent, indicating that maintainers are effectively triaging and merging contributions. The project health is **Strong**, with a clear focus on stabilizing the WebUI and expanding the MCP ecosystem.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

Here is the Hermes Agent project digest for 2026-12-21.

### **1. Today's Overview**
Hermes Agent is currently in a state of active consolidation and rapid iteration. Following the massive v1.0.8 release on December 19 (merging 416 PRs) and the subsequent canary builds on December 20, today's activity is defined by a high volume of bug fixes and platform-specific adjustments. The project is processing a significant backlog of issues, with 23 new issues opened in the last 24 hours and 50 PRs merged or closed. The sheer volume of recent updates suggests a stabilization phase following the v1.0.8 feature drop, focusing on refining the desktop experience, fixing critical gateway instabilities, and addressing security patterns.

### **2. Releases**
*   **v1.0.8 (Released Dec 19, 2026):** This is the major "roll-up" release. It consolidates 416 PRs merged since v1.0.7 across the CLI, desktop applications, Microsoft Store, Docker, and Hermes Cloud. While the release notes mention that full curated notes follow in v1.1.0, this version represents the current stable baseline for all new features and critical patches.
*   **Canary Builds (Released Dec 20, 2026):** Two canary builds were pushed (`.20261220T080916Z-v1.0.8` and `.20261220T064359Z-v1.0.7`), indicating continuous integration and early-access testing for the next iteration of the v1.0.x line.

### **3. Project Progress**
Today saw the merging of 50 PRs, with a strong focus on the Desktop and Tooling subsystems.
*   **Desktop & Voice:** Several PRs by `teknium1` addressed voice interactions (TTS), specifically fixing issues where spoken requests would hard-interrupt running turns or fail to queue correctly per `busy_input_mode`. Other PRs fixed archived chats incorrectly waking the model and computer-use input rechecks for moved buttons.
*   **Security:** A critical security PR (`#173841`) blocked unattended `gh api graphql` file and stdin queries, closing a "fail-open gap" in remote-write detection.
*   **Plugin Ecosystem:** Updates to community plugins (Senci Desktop plugins) and the addition of a new "nous-biscuit-camp" desktop theme expanded the customization options for v1.0.8 users.

### **4. Community Hot Topics**
The most active discussions today center on stability and platform compatibility.
*   **Windows Update Failures (Issue #141301):** A persistent bug where `hermes update` fails on machines with load-bearing git configs or custom SSL backends, reporting "Could not resolve the stable source channel." With 6 upvotes and ongoing comments, this is a high-friction issue for Windows power users.
*   **Desktop Reactions (Issue #145472):** A bug where user reactions (👍) are saved locally but never forwarded to the agent on the next turn, rendering them as "lightweight conversational feedback" that doesn't function.
*   **Cron Job Failures (Issue #173950):** A recent bug where cron jobs reaching an iteration limit are incorrectly classified as "successful" even though `completed=False`, potentially causing silent automation failures.

### **5. Bugs & Stability**
Today was particularly intense, with 11 issues reported specifically on 2026-12-21.
*   **Critical Gateway CPU Burn (Issue #173946):** The most severe stability report involves the Gateway burning 76-92% CPU due to SQLite full-scans, project-tree rebuilds, and uncached PRAGMA loops. This is a performance regression affecting large installs with many sessions.
*   **Windows Packaging Failures (Issues #173949 & #173948):** Two near-identical bugs report that `hermes update` fails intermittently on Windows when `electron-winstaller` cannot be downloaded, blocking the desktop app rebuild entirely.
*   **Mobile Pairing (Issue #173161):** A mobile-specific bug where push notification pairing never completes for self-hosted gateways, getting stuck at "Couldn't pair this instance."

### **6. Feature Requests & Roadmap Signals**
Several feature requests highlight the project's evolving capabilities.
*   **1Password Integration (Issue #168215):** A request to delegate browser autofill to 1Password, addressing Hermes' current rejection of "new-password" fields in favor of "current-password."
*   **Skill Loading Optimization (Issue #73702):** A long-standing feature request to support `disable-model-invocation` frontmatter, allowing skills to opt-out of being included in the system prompt index to reduce token overhead.
*   **Notification Muting (Issue #173942):** A mobile UI request to add a "Mute notifications" toggle to settings, addressing the manual friction of muting new chats individually.

### **7. User Feedback Summary**
User feedback reveals a mix of satisfaction with the v1.0.8 stability and frustration with platform-specific quirks.
*   **Positive:** The v1.0.8 release is the primary driver of current activity, with users likely testing the new canary builds and plugin updates.
*   **Dissatisfaction:** Windows users are experiencing significant update friction (`#141301`, `#173948`), and users with large session databases are reporting crippling CPU usage from the gateway (`#173946`). The "jumping" gateway URL setup screen (#173947) also indicates rough edges in the first-run experience.

### **8. Backlog Watch**
These long-standing or critically urgent issues require maintainer attention:
*   **Windows Update Channel (Issue #141301):** Open since October 18, this issue blocks the update mechanism for a subset of users and has seen little progress despite being marked P3.
*   **Desktop Reactions (Issue #145472):** Open since October 27, this bug prevents the "reaction" feature from functioning as intended, despite being a P2 priority.
*   **Large-Scale Gateway Performance (Issue #173946):** A newly reported but severe performance regression (76-92% CPU) on multi-profile installs that needs immediate investigation given the size of the `state.db` files mentioned (4.7 GiB).
*   **PR #173948/173949:** These two open PRs/bugs create a hard block on `hermes update` for any machine unable to download a specific npm tarball, effectively breaking the update loop for some environments.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

Here is the PicoClaw project digest for 2026-12-21.

### 1. Today's Overview
The PicoClaw project remains in active development with a high velocity of merges despite the holiday period. The merge of six pull requests today—focused on security hardening and stability fixes—indicates a strong push toward closing the year with robust releases. The most significant activity stems from critical security regressions identified in the `ExecTool` and `Cron` modules, suggesting the maintainers are prioritizing policy enforcement over new features at this time.

### 2. Releases
No new releases were published today. With zero new releases in the last 24 hours and no latest tags available, the project appears to be in a development or release-candidate phase, likely preparing the fixes from today's merged PRs for an upcoming version bump.

### 3. Project Progress
Six PRs were merged/closed today, representing significant progress in security and reliability:
*   **PTY Session Security (PR #3505):** A critical fix enforcing ownership and guards for PTY session actions. This directly addresses the vulnerability where remote channels could list and target internal sessions.
*   **Cron Policy Bypass (PR #3504):** Fixed a vulnerability where `command_confirm=true` could bypass `tools.cron.allow_command` policies, preventing untrusted tools from persisting scheduled jobs.
*   **Gateway Media Store (PR #3503):** Resolved an issue where gateway reloads would clear the shared `FileMediaStore`, breaking references for channels still holding the old store.
*   **File Utility Stability (PR #3491):** Fixed concurrent write collisions in `fileutil` that caused "file exists" errors due to timestamp collisions.
*   **Skill Description Handling (PR #3490):** Updated description character counting to handle CJK (Chinese/Japanese/Korean) characters consistently, preventing import truncation bugs.
*   **Web Scraping Fix (PR #3483):** Patched DuckDuckGo result parsing to ensure snippets remain coupled with their respective results.

### 4. Community Hot Topics
The most discussed issue today is **#3494**, which details a critical security bypass. Although the issue is closed, it generated the today's PR activity. The issue revealed that with `allowRemote=false`, a remote channel (e.g., Telegram) could bypass `guardCommand` checks on `action="run"` but could still use `action="list"` to discover internal PTY sessions (`sess-internal-1`). This "reconnaissance" vector is the underlying need driving the fix in PR #3505.

### 5. Bugs & Stability
**High Severity:** The most critical bugs reported today relate to policy bypasses in the `ExecTool` and `Cron` subsystems.
*   **Issue #3494** (Closed): Remote channel bypass of `allowRemote` and `guardCommand`.
*   **Issue #3504** (PR #3504): Cron confirmation bypass.
Both of these have corresponding open PRs (#3505 and #3504) that have already been merged, indicating a swift response cycle.

**Medium Severity:** PR #3491 addresses "file exists" errors during concurrent writes, a reliability issue that could disrupt automated file management tasks.

### 6. Feature Requests & Roadmap Signals
While no new feature requests were merged today, the merge of **PR #3490** (skill description rune counting) and **PR #3483** (DuckDuckGo snippet retention) suggests the roadmap is currently focusing on **data integrity and UI consistency** rather than core capability expansion. The focus on CJK character handling and snippet preservation indicates an effort to improve the platform's usability in East Asian markets and refine the search/skills discovery experience.

### 7. User Feedback Summary
User feedback today centers on **security and trust**. The active discussion around `allowRemote` and `guardCommand` checks (Issue #3494) highlights that users running PicoClaw in shared or remote environments (like Telegram integration) are deeply concerned about command injection and unauthorized access. The successful merges of the security-focused PRs are likely to significantly improve user satisfaction regarding the safety of automated tool execution.

### 8. Backlog Watch
**#3505** and **#3504**: These PRs were created and updated today and are now merged, so they are no longer "backlog" items but have been successfully integrated.
**#3491 and #3490**: Both were created on 2026-12-12 and updated on 2026-12-20. While they have seen activity recently, they remain in the "stale" label category. Maintainers should verify that the concurrent write fix (#3491) and the CJK character counting fix (#3490) have been properly tested and released, as these address long-standing user friction points regarding concurrency and import reliability.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

No activity in the last 24 hours.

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
**Date:** 2026-12-21
**Source:** netease-youdao/LobsterAI

## 1. Today's Overview
LobsterAI exhibits moderate development activity today, characterized by the resolution of four critical bugs and two new user-reported issues. The project appears to be in a stabilization phase, with maintainers focusing on infrastructure and desktop sharing reliability. However, two significant stability bugs regarding Windows tray behavior and mode-switching persistence suggest underlying Electron/renderer state management issues that require urgent attention. The overall health is positive regarding code quality and bug fixes, but user-facing stability on Windows remains a concern.

## 2. Releases
No new releases were published today. The latest release cycle appears to have concluded with the bug-fix PRs merged below.

## 3. Project Progress
Four PRs were merged/closed today, all focusing on stability and infrastructure improvements:
- **#3484:** Caps image resize dimensions for DeepSeek Flash routes to 4096px, preventing potential OOM or rendering issues in the server-side processing pipeline.
- **#3483:** Implements recovery logic for "stranded" desktop session steers, ensuring that interrupted desktop control sessions can be recovered as editable drafts rather than lost.
- **#3482:** Fixes a race condition where live messages regarding run facts would remain undelivered due to cached hash conflicts, ensuring real-time desktop steering updates are properly communicated.
- **#3122:** Addresses a critical security/privacy issue by protecting YoudaoNote API key setup, preventing plaintext credentials from leaking into command-line arguments or shell history.

## 4. Community Hot Topics
The two open issues from yesterday (both created on 2026-12-20) are the current community focal points:

- **#3481 [OPEN]** (1 comment, 0 👍): **Windows Tray Idle CPU Hog.** The top-priority issue reports that the Electron main process sustains ~14-15% CPU usage (approx. 2.3 cores) on a 16-logic-core machine when the app is minimized to the system tray and idle. This is a severe stability/regression bug impacting the "always-on" use case. The community is awaiting a fix for the main process idle loop.
- **#3480 [OPEN]** (0 comments, 0 👍): **Post-Restart Mode Switch Failure.** Users cannot switch running modes (PTC/Standard) on the "New Task" page after a restart. The selection fails to persist, reverting to the default. This impacts workflow continuity and mode customization.

## 5. Bugs & Stability
**Critical:** Issue #3481 represents a major regression for Windows users utilizing the tray/minimize feature. The fact that the main process continues to consume 2+ cores for 22+ hours while idle is a significant resource leak. No fix PR exists yet.

**Medium:** Issue #3480 blocks basic functionality (mode switching) after a restart, causing user frustration and workflow disruption.

**Resolved:** The four PRs merged today (#3482, #3483, #3484, #3122) successfully address specific server-side and infrastructure bugs, improving reliability for remote desktop and API key handling.

## 6. Feature Requests & Roadmap Signals
No new feature requests or roadmap signals are evident in today's activity. The focus remains on bug fixes and stability enhancements. The activity suggests the team is consolidating the current feature set rather than expanding it in the immediate term.

## 7. User Feedback Summary
User feedback, as reflected in the open issues, centers on two pain points:
1.  **Resource Management:** The Windows tray CPU consumption makes the application difficult to run as a persistent background assistant on standard hardware.
2.  **State Persistence:** The inability to save or switch task modes after a restart breaks the "set and forget" workflow that users expect from an AI assistant.

## 8. Backlog Watch
- **#3481:** Requires immediate maintainer triage. The description provides clear reproduction steps and CPU metrics; a fix targeting the main process idle loop is high priority.
- **#3480:** Requires investigation into the "New Task" page state management and the "Advanced Run Mode" default saving mechanism. The issue notes that leaving and re-entering the page temporarily fixes the problem, suggesting a rendering/mounting bug.
- **#3122:** While merged, this PR addresses a sensitive API key handling issue. Maintainers should ensure the fix is fully propagated and documented to avoid user confusion regarding credential management.

**GitHub Links:**
- Issue #3481: [Windows Tray CPU Hog](https://github.com/netease-youdao/LobsterAI/issues/3481)
- Issue #3480: [Mode Switch Failure](https://github.com/netease-youdao/LobsterAI/issues/3480)
- PR #3484: [DeepSeek Image Resize Cap](https://github.com/netease-youdao/LobsterAI/pull/3484)
- PR #3483: [Desktop Steer Recovery](https://github.com/netease-youdao/LobsterAI/pull/3483)
- PR #3482: [Live Message Fix](https://github.com/netease-youdao/LobsterAI/pull/3482)
- PR #3122: [YoudaoNote API Key Protection](https://github.com/netease-youdao/LobsterAI/pull/3122)

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis Project Digest
**Date:** 2026-12-21
**Repository:** [github.com/moltis-org/moltis](https://github.com/moltis-org/moltis)

## 1. Today's Overview
Moltis exhibits moderate development activity with a mixed state of stability and rapid feature expansion. The project processed 3 issues and 8 pull requests within the last 24 hours, indicating an active development cycle. Two open issues focus on PyPI naming conflicts and tool-call metadata corruption, while a surge of 4 new PRs today signals aggressive feature work, particularly around iOS integration and conversation import capabilities. The absence of new releases suggests the project is in active development rather than a stable release phase.

## 2. Releases
No new releases were published today. The latest release history is currently unavailable, indicating the project may be tracking development on the main branch or preparing a future release candidate. Users should expect frequent changes and are advised to pin to specific commits or tags if stability is required.

## 3. Project Progress
Eight pull requests were updated in the last 24 hours, with 4 merged/closed and 4 remaining open. Significant advancements include:
- **PR #1417** "fix(agents): isolate runtime tool_context from tool call events and history" - A critical stability fix addressing the "unknown tool: _accept_language" bug reported in Issue #1410, isolating runtime metadata from model-visible tool calls.
- **PR #1415** "fix(tools): preserve file permissions across Edit, MultiEdit, Write, and sandbox writes" - Fixes a permission regression where editing files silently downgraded permissions (e.g., 0644 to 0600).
- **PRs #1418 and #1416** - Open feature PRs focused on importing assistant conversations (Codex, Claude Code, etc.) and enabling iOS usage of memberships and ACP coding agents, reflecting the project's expansion across platforms and workflows.

## 4. Community Hot Topics
The most discussed items center on two critical bugs and new feature requests:
- **Issue #1413** and **#1414** (0 comments, 0 👍): Both report "One install line points to a PyPI name not owned by the tool." This quarantined placeholder issue affects bundled skills, where `pip install` commands reference names hijacked by third-party PyPI accounts between June 24 and July 24, 2026. This poses a security risk if users blindly run install commands.
- **Issue #1410** (0 comments, 0 👍): Reports "[bug] Tool call `function.name` replaced by session metadata — 'unknown tool: _accept_language'." This metadata leak is directly addressed by the recent PR #1417.
- **PR #1418** and **#1416** (0 comments each): The newest PRs attracting attention for iOS integration and conversation import capabilities.

## 5. Bugs & Stability
Two active bugs were reported today, both carrying moderate severity due to their impact on tool execution and security:
- **Issue #1410** ("unknown tool: _accept_language"): A runtime bug where session metadata corrupts tool call names. **Fix Status:** Actively being resolved by PR #1417, which isolates `tool_context` metadata.
- **Issues #1413/#1414** (PyPI naming): A security-adjacent bug where bundled skill install commands reference invalid/quarantined PyPI names. **Fix Status:** No fix PR currently open; maintainers likely need to audit and replace the bundled install names or implement a warning system.

## 6. Feature Requests & Roadmap Signals
The PR activity reveals a clear roadmap direction toward platform convergence and assistant ecosystem integration:
- **Conversation Import (PR #1418):** Users can now import Codex, Claude Code, Hermes, and OpenClaw conversations into Moltis sessions, supporting normalized JSONL exports. This signals a demand for workflow migration and assistant interoperability.
- **iOS & ACP Integration (PR #1416):** Enables iOS devices to use memberships (ChatGPT, Claude, Copilot, Gemini) and ACP coding agents, moving beyond hardcoded API-key providers. This indicates a focus on mobile-first agent deployment and subscription management.
- **DigitalOcean Onboarding (PRs #1411, #1412, #1409):** A series of closed PRs hardened the iOS DigitalOcean one-tap deploy flow, suggesting ongoing optimization of cloud deployment workflows.

## 7. User Feedback Summary
User feedback today highlights two distinct pain points:
- **Security Concern:** The quarantined PyPI names in bundled skills (#1413/#1414) represent a significant trust issue. Users expect `pip install` commands to be safe and verified; referencing unowned names breaks this expectation and risks executing code from untrusted sources.
- **Platform Expectations:** The new iOS and conversation import features (#1416, #1418) indicate users want Moltis to function as a unified, cross-platform AI orchestrator, capable of importing existing workflows and managing diverse subscriptions seamlessly.

## 8. Backlog Watch
Several items require maintainer triage and attention:
- **Issue #1414 (PyPI naming):** Despite being reported alongside #1413, this issue remains open with no resolution path visible. The "quarantined placeholder" status suggests the maintainers are aware but may need community input or a systematic rename/audit of the bundled skills.
- **PR #1417 (tool_context isolation):** Merged today, but the underlying Issue #1410 has not been explicitly closed in the data, warranting verification that the fix fully resolves the metadata leak for all users.
- **PR #1353 (CodeQL security scanning):** Closed on 2026-12-20 after resolving multiple alerts. This is a positive signal for project health, but the maintainers should ensure future CodeQL runs are scheduled to prevent regression of the addressed vulnerabilities.

**Overall Project Health Assessment:** Moltis is in a high-velocity development phase with a strong focus on iOS integration and assistant interoperability. While feature development is robust, the project currently faces a security-related bug concerning PyPI naming that requires maintainer focus. The active resolution of the "unknown tool" metadata bug and the recent CodeQL cleanup suggest a maturation of the codebase, but the community should monitor the PyPI issue to ensure the safety of bundled install commands.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest
**Date:** 2026-12-21
**Project:** QwenPaw (github.com/agentscope-ai/CoPaw)

## 1. Today's Overview
CoPaw continues its rapid development cycle with **24 open issues** and **26 active PRs** processed in the last 24 hours, indicating high maintainer velocity. The project is currently at version `2.3.1` (post-release), with activity concentrated on fixing critical runtime bugs, refining memory management, and expanding platform compatibility. A notable trend is the growing concern over long-term memory stability and CJK context handling in long sessions. The team appears focused on stabilizing the `2.3.1` release while preparing incremental improvements for the next minor version.

## 2. Releases
No new releases were published today. The latest stable version remains **v2.3.1.post1**, released recently to address media reclamation issues. Users on earlier versions are encouraged to upgrade, though several critical bugs (particularly around Windows session creation and Docker runtime API URLs) persist in the current release series.

## 3. Project Progress
**26 PRs** were updated in the last 24 hours, with 6 merged/closed. Key merges include:
*   **PR #9383**: Fixes SQLite database initialization on exFAT drives, resolving the "attempt to write a readonly database" crash reported in Issue #9336.
*   **PR #9384**: Addresses background task response loss during cancellation, improving reliability for automated workflows.
*   **PR #9393/9395**: Enhances Platform account session sharing for Community and hosted Consoles, reducing friction for new users.
*   **PR #9342**: Preserves base path asset bytes on Windows, fixing file handling edge cases.

The merged work focuses heavily on stability fixes for the exFAT/Windows environment and Platform integration polish.

## 4. Community Hot Topics
The most discussed issues reflect user pain points with scale and stability:

*   **#9295 (CJK Context Undercount)**: 5 comments. Users report that the compact trigger undercounts CJK-heavy context by 5-7x, causing 3.49M-token sessions to exceed window limits and trigger repeated failures. This directly blocks the media reclamation work from #7965.
*   **#9362/9366 (Remote Access Relay 503)**: 2-3 comments/👍. Windows/Desktop users cannot connect to Mobile/Web App via WSS, with authentication passing but the WebSocket handshake returning 503 UNAVAILABLE. This is a blocking feature for mobile integration.
*   **#8882 (Reference-counted Archival)**: 7 comments. An enhancement proposal to fix the "Never forgets" promise by implementing TTL and reference tracking for long-term memory entries, addressing the root cause of stale entry accumulation.

## 5. Bugs & Stability
Severity ranking of bugs reported/updated today:

1.  **Critical**: **#9335** - Windows session creation intermittently fails with `PermissionError(13)` due to file-level `os.replace()` operations on `chats.json` being blocked by antivirus/indexers. (2 comments)
2.  **High**: **#9310** - MCP stdio driver first-connection timeout permanently disables the client with no auto-retry/self-heal. (3 comments)
3.  **High**: **#9302** - Legacy migration appends pre-retention history, making console chat appear to end weeks in the past. (2 comments)
4.  **Medium**: **#9331** - Settings UI model selection list flashes incessantly, rendering the menu unusable. (1 comment)
5.  **Medium**: **#9345** - Hidden headline lines leak masked passwords in replies when exporting settings/logs. (1 comment)

**Fix Status**: A fix for the exFAT database crash (#9336) was merged today (#9383), but the Windows session creation issue and the MCP timeout regression remain open.

## 6. Feature Requests & Roadmap Signals
Feature development is active, with several "XXXL" and "XL" size PRs indicating major architectural work:
*   **Per-session model selection** (#9267): Requested for harness/Codex agents to avoid changing models globally across all sessions.
*   **Skill catalog budget/loading** (#9323): Proposes budget statistics and optional-level loading for the `<agent-skills>` catalog to reduce fixed context overhead (currently 22.6k chars for 89 skills).
*   **Per-conversation session binding** (#8710): Long-standing request to allow multiple conversations per transport identity in messaging channels (WeChat).
*   **Zero-auth Remote MCP examples** (#9385): Documentation contribution to help users configure MCP without complex auth setups.

## 7. User Feedback Summary
Users are experiencing a mix of power and friction:
*   **Satisfaction**: The platform is feature-rich, with strong MCP and plugin integration capabilities praised in docs PRs.
*   **Dissatisfaction**: Stability on non-standard filesystems (exFAT), Windows-specific file locking issues, and the "forgetting" of long-term context in long-running sessions are the top frustrations. The CJK token counting bug (#9295) is causing actual deployment failures for users with Chinese/Japanese/Korean heavy workflows.
*   **Use Cases**: Heavy multi-skill usage (89 skills catalogued), long-duration sessions (>40 messages), and mobile/wechat integration are the primary use cases driving current issue reports.

## 8. Backlog Watch
These items require maintainer triage and are at risk of stalling the release cycle:
*   **#9390** (1 day old): Hub Docker runtimes missing `QWENPAW_RUNTIME_API_URL`, causing HTTP 401 errors when invoking sub-agents. Critical for Docker/Hub deployments.
*   **#9362/9366** (2-3 days old): Relay WSS 503 handshake failures blocking "Add to phone" functionality.
*   **#8882** (27 days old, but updated 2026-12-20): The "Reference-counted archival" enhancement is the most commented-on item currently. It proposes a fundamental redesign of long-term memory management; without this, the "stale entries pile up" problem (#7571, referenced in #8882) will likely persist through the `2.3.x` series.
*   **#9335** (4 days old): The Windows `PermissionError` is probabilistic and hard to reproduce but affects a broad user base; a fix requiring file locking semantics would be a significant stability improvement.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

Here is the structured project digest for ZeptoClaw based on the provided data for 2026-12-21.

### 1. Today's Overview
ZeptoClaw is currently in a low-activity state. Over the last 24 hours, there has been a single closure of Issue #546, indicating routine maintenance or the finalization of a feature rather than active development. With no new Pull Requests and no new releases, the project's momentum has slowed significantly. The primary activity consists of addressing historical items, suggesting the project is in a stabilization or archival phase rather than an active growth period.

### 2. Releases
No new releases were published today. There are no tagged versions available in the repository timeline provided. Users should refer to the repository's main branch for the latest build, as no formal versioning updates have been triggered in the observed window.

### 3. Project Progress
The most significant progress today was the closure of **Issue #546**. This issue detailed the implementation of a native Feishu (Lark) long-connection host path, specifically designed to forward inbound messages to a supervised local subprocess worker (Nanodio) rather than embedding the worker in-process. While the issue is now closed, the lack of merged Pull Requests suggests that this feature may have been integrated via a direct commit or closed without a formal PR merge, or the work is awaiting downstream testing.

### 4. Community Hot Topics
The most active topic is **Issue #546** [CLOSED].
*   **Link:** [qhkm/zeptoclaw Issue #546](https://github.com/qhkm/zeptoclaw/issues/546)
*   **Analysis:** This issue represents the core current focus of the project: integrating Feishu/Lark native long-connection capabilities. The request indicates a need for robust, native messaging channel integration with subprocess worker supervision. The fact that it has zero comments and zero likes despite being updated today suggests it was a administrative closure (perhaps marking a task as done) rather than a community-driven discussion.

### 5. Bugs & Stability
No bugs or crashes were reported in the last 24 hours. The closed Issue #546 appears to be a feature implementation ("feat") rather than a bug fix ("fix"). There are currently no open issues listed in the "Latest Issues" summary provided, implying the issue tracker is currently clear of active defect reports.

### 6. Feature Requests & Roadmap Signals
While no new feature requests were opened today, the closed Issue #546 serves as a primary roadmap signal. The focus on "native Feishu long-connection" and "subprocess worker" architecture suggests the roadmap is centered on channel interoperability and process isolation. It is likely that future development will continue to prioritize stable native integrations over in-process embedding to improve resource management and scaling.

### 7. User Feedback Summary
User feedback is currently sparse. The single activity point is a closed feature request. There is no visible evidence of user complaints or satisfaction metrics in the last day. The project appears to be utilized by a niche audience requiring Feishu/Lark integration, but the community chatter is minimal, with the maintainer (CangWolf17) being the primary actor on the issue.

### 8. Backlog Watch
**Issue #546** (Closed) requires monitoring to ensure the "native Feishu long-connection to Nanodio subprocess worker" implementation is functioning correctly in production. Despite being closed, the complexity of "native Lark channel with `feishu=true`" suggests that post-merge validation is critical. Maintainers should verify that the subprocess worker supervision logic is stable and that the forwarding mechanism does not introduce latency or message loss.

---
**Health Signals:**
*   **Activity:** Low (1 issue closed, 0 PRs).
*   **Release Cadence:** None.
*   **Open Issues:** 0 (as per summary).
*   **Overall Health:** The project appears stable but dormant, with development activity concentrated on specific feature closures rather than open iteration.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

### ZeroClaw Project Digest - 2026-12-21

#### 1. Today's Overview
The ZeroClaw project shows intense activity today, with 11 issues and 50 PRs updated in the last 24 hours. The project is currently in a high-velocity state focused on provider stability, scheduler improvements, and memory backend refinements. With zero new releases but a dense stream of bug fixes and feature implementations, the project appears to be in an active development sprint preparing for a significant version update. The "high" risk count across issues and PRs suggests a focused effort on security and reliability hardening.

#### 2. Releases
No new releases were published today. The latest release history is currently empty, indicating the project is actively developing toward a future release candidate or stable version, likely driven by the volume of merged PRs and critical bug fixes.

#### 3. Project Progress
Today saw significant progress in scheduler reliability and provider configuration. PR #13352 merged to retime existing cron and heartbeat workers, directly addressing the issue of co-scheduled agents firing simultaneously. PR #13544 introduced an opt-in `scheduler.jitter_secs` feature to stagger scheduled starts and the first daemon heartbeat, mitigating resource contention. In the memory domain, PR #11209 merged to reject unknown backends instead of defaulting to markdown storage, preventing data corruption. Additionally, PR #12612 retired the inefficient local LLM response cache, streamlining the memory pipeline.

#### 4. Community Hot Topics
The most discussed issue is #13418, proposing a simplified agent-first WebUI workspace to streamline agent interaction and profile management, receiving 2 comments. In the PR sphere, #13552 is newly open, focusing on Nostr DM inbox publishing and NIP-42 authentication, reflecting the project's expanding decentralized communication capabilities. The scheduler jitter feature (#13544) and the emergency stop security enforcement (#12797) are also highly relevant, with the latter phase 1 of a critical security initiative.

#### 5. Bugs & Stability
Bug reports today span critical security and data integrity risks. Issue #13308 reports a severe bug where `memory clear` deletes another agent's memory if they share the same key, rated S0 (data loss/security risk). Issue #13539 highlights an agentic delegate exposing a model switch it cannot apply (S1 - workflow blocked). On the stability front, issue #13540 details a channel hot reload bug that drops the resolved data directory, and #13472 documents the Piper TTS provider sending incorrect OpenAI-style requests. Several high-risk PRs exist to fix these, including #13546 requiring explicit OpenAI TTS models and #13532 fixing the Piper TTS native API.

#### 6. Feature Requests & Roadmap Signals
Feature requests today emphasize UI ergonomics and scheduling fairness. Issue #13413 (linked from #13418) requests a simplified agent-first WebUI, while #10969 proposes adding a jitter window to cron and heartbeat dispatch to prevent co-scheduled agents from firing in unison. The roadmap signals suggest a focus on "agent-first" experiences and reliable background task management. PR #13532 specifically addresses the Piper TTS native API implementation, indicating a push for provider compatibility.

#### 7. User Feedback Summary
User feedback reveals pain points around memory isolation and scheduler timing. The memory clear bug (#13308) is a significant concern for multi-agent setups, suggesting users need better key scoping or namespace isolation. The cron clustering issue (#10969) indicates frustration with resource contention when multiple agents run on standard schedules. The dashboard thinking settings ignore bug (#12492) shows users expect consistent AI configuration across interfaces. Overall, there is a strong demand for more robust memory management, scheduler fairness, and cross-platform consistency.

#### 8. Backlog Watch
Several important items require maintainer attention. PR #12784, discussing native local Turso for memory stores, has been open since November 28 with no comments, potentially blocking fresh storage options. Issue #3672, a high-risk enhancement for workspace file and memory change history, has accumulated 6 comments since March and may represent a large architectural shift. PR #12150 fixing macOS Seatbelt home reads remains open, critical for macOS users. Additionally, issue #13132, while created in December, marks a hard failure date of January 6, 2027, for the OpenAI TTS fallback, requiring urgent action before that date.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*