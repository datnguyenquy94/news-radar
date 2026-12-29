# OpenClaw Ecosystem Digest 2026-12-29

> Issues: 171 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-29 06:50 UTC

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

**OpenClaw Project Digest – 2026-12-29**

**1. Today's Overview**
OpenClaw is experiencing a surge of activity as the year concludes, with 171 issues and 500 PRs updated in the last 24 hours. The project is in a "release sprint" mode, evidenced by four new releases pushed today (stable v2026.12.23 and three beta iterations leading to v2026.12.24-beta.3). While issue volume is high, the team is actively closing the gap with a merge rate of approximately 41% (205 of 500 PRs). The overall health appears stable, though a subset of critical bugs regarding session state and plugin stability are drawing significant attention.

**2. Releases**
Four new releases were published today, reflecting a fast iteration cycle toward the end of the cycle:
*   **v2026.12.23 (Stable):** The current "extended-stable" (LTS-equivalent) release. Highlights include the ability to send messages without losing your turn or timing out, and offline messages queuing for busy chats. This version consolidates November's features with critical reliability fixes.
*   **v2026.12.24-beta.3:** A beta release focusing on Gateway stability on shared instances, specifically fixing chat clearing issues upon reconnection and improving new session visibility.
*   **v2026.12.24-beta.2:** Focuses on recovering unsaved files and long chats from failed summaries, and introduces the `/compact` command suggestion.
*   **v2026.11.35:** An "extended-stable" gateway-only release from late November, incorporating new model support and critical security/performance updates.

**3. Project Progress**
Today saw a high volume of PR merges (205) and closes. Key advancements include:
*   **Gateway & UI Stability:** PR #233896 ensures stopped chat queues remain paused after a reload, preventing spurious message sends. PR #235273 addresses message loss when the browser closes before a Gateway reconnect.
*   **Plugin & Tooling Fixes:** PR #235397 fixes the `doctor` startup migration recovery hint to keep the selected profile context. PR #234894 ensures plugin defaults are preserved when excluding tools from search.
*   **Mobile & Cross-Platform:** Several PRs target mobile clients (Android, iOS), including fixing voice note limits and preserving screen focus across agents.

**4. Community Hot Topics**
The most discussed issues center on session integrity and provider stability:
*   **Issue #181662 (32 comments):** A critical "downtime growth" bug where `npm update` leaves the Gateway stopped for ~19 minutes during activation while the host is idle. This is rated P2 and impacts production stability.
*   **Issue #211588 (25 comments):** "Plugin loads" causing 2.5–11.7 second stalls on the Gateway main thread during agent runs, copying every package and dependency synchronously.
*   **PR #235399:** A maintainer-ready fix for keeping background chat summaries active during Activity updates, directly addressing the session-state friction seen in long-running chats.
*   **Issue #234951:** Users reporting 0 roles displayed in the Settings > Roles page upon direct navigation or reload, indicating a UI state management bug.

**5. Bugs & Stability**
Stability concerns are concentrated in session management and plugin loading:
*   **Critical:** Issue #211588 involves "crash-loop" stalls (2.5–11.7s) during plugin registry loads, blocking agent workflows.
*   **High:** Issue #181662 involves the Gateway failing to activate after updates, growing downtime with each release.
*   **Medium:** Issue #234659 reports that chat messages following phone alerts lose prompt cache because the chat's last cache marker is over 20 blocks back.
*   **Note:** Several closed issues (#204701, #205076) relate to backup and scheduled job failures, suggesting infrastructure reliability is a recurring theme.

**6. Feature Requests & Roadmap Signals**
Feature requests are shaping the roadmap around usability and persistence:
*   **Configurable Timeouts:** PR #204701 (closed today) requested configurable git timeouts for backups, addressing the hardcoded 120s `GIT_TIMEOUT_MS` causing recurring failures.
*   **Model & Provider Access:** Issues #204926 (xAI OAuth auth status) and #203793 (hiding failing models in pickers) indicate a need for better catalog visibility and auth health.
*   **Mobile UX:** Requests like #217695 (extending iPhone voice note limits) and #205064 (configurable screenshot quality) reflect user demand for platform-specific control.

**7. User Feedback Summary**
Users are reporting a mix of power and friction. The "extended-stable" v2026.12.23 is well-received for reliability, but the high frequency of update-related downtime (#181662) is a primary pain point. There is frustration regarding the "cold transcript" search limitation (#204970), where archived sessions become unreachable. Conversely, the new messaging features in the latest betas (reconnecting without losing turn) are cited as immediate quality-of-life improvements.

**8. Backlog Watch**
Several important items need maintainer attention:
*   **Issue #235397:** A PR ready for merge that fixes the profile context in startup migration warnings. Status: "ready for maintainer look."
*   **Issue #235273:** PR ready to fix message loss on browser close/reconnect. Status: "ready for maintainer look."
*   **Issue #234638:** A large (XL size) PR to "keep your work running when you remove one of your devices," currently waiting on author response but marked security-sensitive.
*   **Issue #235407:** Fix for reopening Claude CLI chats faster when navigating beyond eight chats. Status: ready for maintainer look.

**Links for Reference:**
*   [Issue #181662 - npm update downtime](https://github.com/openclaw/openclaw/issues/181662)
*   [Issue #211588 - Plugin load stalls](https://github.com/openclaw/openclaw/issues/211588)
*   [PR #233896 - Stopped chat queues pause](https://github.com/openclaw/openclaw/pull/233896)
*   [Release v2026.12.23](https://github.com/openclaw/openclaw/releases/tag/v2026.12.23)
*   [Issue #234951 - Roles page empty](https://github.com/openclaw/openclaw/issues/234951)

---

## Cross-Ecosystem Comparison

**Cross-Project Analysis: AI Agent & Personal Assistant Open-Source Ecosystem (as of 2026-12-29)**

### 1. Ecosystem Overview
The open-source AI agent ecosystem in late December 2026 is characterized by a bifurcation between "release sprint" intensity and maintenance-mode stability. Projects like OpenClaw and ZeroClaw exhibit high-velocity development cycles, merging dozens of PRs daily to close out the year, focusing on session stability, plugin reliability, and infrastructure modernization (e.g., pgvector integration, SOP extraction). Conversely, projects such as NullClaw, PicoClaw, and Moltis demonstrate stable, low-velocity states, functioning as mature tools in maintenance mode with minimal new activity. Overall, the landscape is shifting from feature proliferation toward reliability, security hardening, and cross-platform compatibility as the industry matures past the initial "agent war" phase.

### 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Releases (24h) | Health Score |
| :--- | :---: | :---: | :---: | :---: |
| **OpenClaw** | 171 | 500 | 4 (Fast iteration) | **High** (Release Sprint) |
| **ZeroClaw** | 8 | 50 | 0 (Stabilizing) | **High** (Active Dev) |
| **LobsterAI** | 0 (Open) | 19 | 0 | **High** (Sprint Finish) |
| **NanoBot** | 19 | 40 | 0 | **Medium** (Stabilizing) |
| **CoPaw** | 11 | 44 | 0 (Beta) | **Medium** (Refactoring) |
| **Hermes Agent** | 3 | 50 | 1 (Canary) | **Medium** (Migration) |
| **PicoClaw** | 2 | 2 | 0 | **Low** (Security Focus) |
| **NullClaw** | 0 | 0 | 0 | **Low** (Maintenance) |
| **PicoClaw** | 2 | 2 | 0 | **Low** (Security Focus) |
| **Moltis** | 1 | 0 | 0 | **Low** (Quiet) |
| **NanoClaw** | 0 | 0 | 0 | **None** (Idle) |
| **IronClaw** | 0 | 0 | 0 | **None** (Idle) |

### 3. OpenClaw's Position
**Advantages vs Peers:** OpenClaw leads the ecosystem in release velocity and feature completeness, shipping four stable/beta iterations in a single day. Its "extended-stable" (LTS-equivalent) strategy provides a reliable floor for production users, distinguishing it from the beta-heavy or maintenance-focused peers. The project demonstrates exceptional merge activity (41% of 500 PRs), indicating a healthy contributor pipeline.
**Technical Approach:** OpenClaw distinguishes itself through a "Gateway" architecture focused on offline message queuing and cross-platform mobile clients (Android/iOS). While competitors like ZeroClaw extract standalone crates (SOP engine) and NanoBot focus on WebUI/TUI polish, OpenClaw prioritizes the "messaging layer" (reconnecting without losing turn, session state persistence).
**Community Size:** OpenClaw has the largest issue and PR volume by a significant margin (171 issues, 500 PRs), suggesting a broad user base and active contributor community compared to the niche focuses of PicoClaw or the quiet Moltis project.

### 4. Shared Technical Focus Areas
*   **Session & State Management:** A critical pain point across OpenClaw (#181662, #211588), NanoBot (#7618), PicoClaw (#3493), and Hermes Agent (#177734). The community is actively resolving issues related to "cold transcripts," session corruption, and plugin state loss during reconnection or browser close.
*   **Security & Permissions:** PicoClaw (#3493 - command approval bypass), NullClaw (#1085 - Content-Type bugs), and ZeroClaw (#11539/#11538 - firejail escapes) all deal with sandbox security and permission enforcement, indicating a maturing focus on safe agent deployment.
*   **Memory & Context Control:** CoPaw (#9361, #9540) and OpenClaw focus heavily on managing token bloat and recall policies, reflecting user demand for granular control over context windows to reduce costs.

### 5. Differentiation Analysis
*   **Feature Focus:** 
    *   **OpenClaw/ZeroClaw:** Infrastructure-heavy (SOP extraction, pgvector, Gateway stability).
    *   **LobsterAI/Desktop:** User workflow continuity (Mobile UI, DSH runtime, CI performance).
    *   **Hermes Agent:** Provider reliability and backend migration (Rust/C++ proposals).
    *   **PicoClaw/Moltis:** Narrow security or operational features (command approval, graceful shutdown).
*   **Target Users:**
    *   **OpenClaw/ZeroClaw:** Power users and developers requiring complex, multi-agent workflows and local LLM integration.
    *   **LobsterAI:** Enterprise/ power-users needing Desktop Shell Hub and cloud session management.
    *   **NanoBot/Hermes Agent:** Researchers and tinkerers focused on specific LLM provider compatibility or backend performance.
*   **Technical Architecture:**
    *   **OpenClaw:** Gateway-centric architecture with shared instances and offline queuing.
    *   **ZeroClaw:** Modular crate architecture (SOP engine extraction) and heavy reliance on PostgreSQL/pgvector for memory.
    *   **NanoBot/NanoClaw:** Lightweight, focused agents often targeted at specific niches or local server compatibility.

### 6. Community Momentum & Maturity
*   **Rapidly Iterating:** OpenClaw (year-end sprint mode, 500 PRs/24h) and ZeroClaw (steady 50 PRs/24h with critical security fixes) are in active development phases. LobsterAI is also in a concentrated finish-mode (19 PRs/24h) before a likely year-end break.
*   **Stabilizing:** CoPaw is in a refactoring/stabilization phase (beta v2.3.2b1) focusing on memory and provider management. NanoBot is stabilizing after a sprint. Hermes Agent is migrating its backend.
*   **Mature/Maintenance:** NullClaw, PicoClaw, Moltis, IronClaw, and NanoClaw are in low-activity or maintenance modes, indicating codebases that are stable but not currently attracting heavy new development or contributor traffic.

### 7. Trend Signals
*   **Shift to Infrastructure & Reliability:** The high volume of PRs in OpenClaw and ZeroClaw is not adding flashy features but fixing "bugs & stability" (session state, Content-Type headers, firejail sandbox escapes). The industry is moving past the "does it work?" phase to "is it reliable and secure?".
*   **Modularization & Standards:** ZeroClaw's extraction of the SOP engine and adoption of pgvector for vector search signals a trend toward standardizing the "plumbing" of AI agents (memory backends, execution engines) as independent, replaceable components.
*   **Mobile-First Convergence:** Both OpenClaw and NanoBot report significant activity on mobile clients (Android/iOS) and QR code pairing, indicating that winning the "personal assistant" market increasingly depends on seamless mobile integration, not just desktop capability.
*   **Security as a Prerequisite:** The concentration of security-focused bugs (PicoClaw command bypass, NullClaw headers, ZeroClaw firejail) across disparate projects suggests that robust security primitives are becoming a baseline expectation for any open-source agent framework.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

Here is the NanoBot project digest for 2026-12-29.

### 1. Today's Overview
NanoBot is experiencing a high-velocity day with 19 issues and 40 PRs updated in the last 24 hours. The project shows a healthy balance of rapid bug fixing and feature delivery, with 32 PRs merged or closed compared to 15 closed issues. Activity is concentrated on the WebUI, gateway pairing, and memory management subsystems. There were no new releases today, but the volume of merged PRs suggests a stabilization phase following recent development sprints.

### 2. Releases
No new releases were published today. The latest version remains 0.5.1.

### 3. Project Progress
A significant wave of merges occurred today, primarily focusing on WebUI polish and stability. Key advances include:
*   **WebUI & TUI Stabilization:** PRs #7688, #7687, and #7686 addressed attachment references, parent topic activity, and duplicate reply prevention during subagent progress updates.
*   **Cron & Schedule Integrity:** PRs #7685 and #7680 fixed cron job removal messaging and rejected impossible dates (e.g., February 30), directly addressing user reports in issues #7679 and #7683.
*   **Tool & Memory Fixes:** PR #7681 aligned `grep` line numbers with `read_file` to fix CRLF rendering bugs (referencing issue #7678), and PR #7664 implemented a lock to prevent `compact_history` from dropping concurrent `append_history` entries (referencing issue #7657).

### 4. Community Hot Topics
The most discussed items today reflect a focus on pairing and search integration:
*   **Feature: QR Code Phone Pairing (PR #7671):** An open feature request to allow phone pairing via QR code, potentially behind a proxy. This highlights community demand for seamless mobile-onboarding without sharing gateway passwords.
*   **Feature: Parallel Search Endpoint (PR #7682 & #7672):** Merged PRs updated the default Parallel Search endpoint to the unified server for new connections, replacing the older `search.parallel.ai/mcp` URL. This signals a move toward simplified API integration.
*   **Bug: UTF-8 Corruption in History (Issue #7618):** An open issue regarding invalid UTF-8 bytes in `memory/history.jsonl` crashing the Dream history module. Despite a fix PR (#7664) for concurrent appends, this data corruption issue remains open and blocks users.

### 5. Bugs & Stability
Severity is mixed, with several critical usability bugs resolved today:
*   **Resolved:** The `grep` line number offset bug (#7678/#7681) and the cron scheduling exploit allowing impossible dates (#7679/#7680) have been fixed.
*   **Resolved:** The `compact_history` race condition (#7657/#7664) that could drop concurrent appends is now patched.
*   **Open & Severe:** Issue #7618 (Invalid UTF-8 in history) remains open. This bug renders the history journal unreadable and unwritable, representing a significant stability risk for long-running sessions.
*   **Open:** Issue #7666 details tool-call parsing quirks for legacy function calls and streaming dict arguments when interacting with local OpenAI-compatible servers (LM Studio/llama.cpp), indicating ongoing compatibility challenges.

### 6. Feature Requests & Roadmap Signals
Roadmap signals point toward **mobile integration** and **gateway resilience**:
*   **Mobile Clients:** The work-in-progress Android client (PR #7562) and the QR code pairing feature (PR #7671) suggest a roadmap focus on first-class mobile experiences (iOS/Android) to compete with closed ecosystems.
*   **Search & MCP:** The shift to the unified Parallel Search endpoint indicates a consolidation of API paths to reduce configuration overhead for users.
*   **WebUI Polish:** A slew of accessibility and focus-modality fixes (PRs #7650, #7649, #7651) indicate a push to improve the desktop and power-user experience.

### 7. User Feedback Summary
User sentiment today is characterized by ** frustration with edge-case bugs** versus ** appreciation for UI refinements**.
*   **Pain Points:** Users report crashes when cron jobs fail to delete (#7683), lost history due to UTF-8 corruption (#7618), and inconsistent tool-call behavior with local LLMs (#7666). The "Removed schedule" message mismatch (#7683) also caused confusion.
*   **Satisfaction:** The WebUI fixes for focus modality and keyboard navigation (#7649, #7651) are well-received improvements to the daily driver experience. The new Parallel Search endpoint integration was likely met with approval for reducing "it doesn't work" queries.

### 8. Backlog Watch
Maintainers should prioritize these long-standing or high-impact items:
*   **Issue #7618 (Invalid UTF-8):** Despite a related fix for concurrency, the root cause of invalid bytes in `history.jsonl` persists. This requires a robust parsing/validation layer.
*   **Issue #7666 (Legacy function_call):** Open since Dec 28, this details specific parsing failures with local servers. Given the project's focus on local LLM compatibility, this deserves maintainer triage.
*   **PR #7562 (Android Client):** A draft PR from Dec 23 that is "stacked" on other mobile pairing work. It requires a maintainer review to determine if it can be merged or needs rebasing.
*   **Issue #7669 (Disabled Cron Next Run):** An open bug where disabling a cron job during its run cycle results in a ghost future timestamp, confusing the user interface.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

### **Today's Overview**

The Hermes Agent project wrapped up 2026 with a flurry of activity, recording 50 PRs updated in the last 24 hours (38 open, 12 merged/closed) and 3 issues updated (2 open, 1 closed). The volume of PR activity indicates a focused sprint toward year-end stabilization and migration work. A single canary release (v1.1.2) was published on December 28, marking the most recent development milestone. Overall, the project exhibits high maintainer velocity as the team addresses a broad spectrum of bugs, performance optimizations, and architectural migrations ahead of 2027.

### **Releases**

*   **New Release:** `canary.20261228T065539Z-v1.1.2` (Released December 28, 2026)
    *   **Changes:** This canary build represents the latest development snapshot. While the specific diff is not detailed in the release notes, the timing suggests it includes the culmination of the day's high PR merge activity and the bug fixes referenced in the latest issues.
    *   **Breaking Changes/Migration:** No breaking changes are documented for this specific canary build in the provided data. However, the release aligns with ongoing major refactoring efforts, such as the Rust/C++ backend migration discussed in Issue #178825.

### **Project Progress**

Today saw the merger of 12 PRs, with significant activity in the compaction and session management subsystems. Key merges include:
*   **PR #178632:** Completion of "Phase 2 lane A2" for declared contracts in modes/persistence and durable compression metrics, resolving issue #146153.
*   **PR #164185:** A performance optimization for macOS updates, implementing "changed block" downloading to reduce data transfer size.
*   **PR #122132:** Upgrading the desktop Electron version to 44.4.5 to patch the actively exploited CVE-2026-85046 and improve security.
*   **PR #178823:** Finalizing plugin management during gateway shutdown to ensure clean unloading of plugin hosts and restoration of file permissions.

### **Community Hot Topics**

The most discussed issue today is **#177734** (23-photo gallery download failure), where Hermes reported a gallery complete after only 20 of 23 photos downloaded. This highlights a critical reliability issue in the browser tool's download management. Another highly active thread, **#178825**, features a user requesting a migration to Rust or C++ to address performance bottlenecks as the agent scales, indicating community concern over the Python backend's limitations. On the PR side, **#178829** (Fal model retirement handling) and **#178833** (subagent delegation scoping) are prominent, reflecting ongoing fixes for tool provider reliability and multi-profile session isolation.

### **Bugs & Stability**

Stability issues today center on tool integration and session state corruption.
*   **Critical Bug:** **#178829** addresses a severe upstream issue where the Fal provider was returning clips from retired models (e.g., giving MiniMax H3 clips when Seedance 1.5 Pro was selected) and failing Ideogram V3 edits due to incorrect payload structuring (sending `image_urls` instead of `image_url` and `mask_url`).
*   **Data Loss/Corruption:** **#177734** reveals a bug where the agent lies about completion status, claiming a 20-photo download finished when 3 remain, risking user data loss.
*   **Security/Permissions:** **#178735** fixes a permission escalation bug where restoring an old snapshot could widen a `0600` database to `0644`, potentially exposing sensitive state data.

### **Feature Requests & Roadmap Signals**

The most significant roadmap signal is **Issue #178825**, where a user explicitly proposes migrating the backend from Python to Rust or C++. This is driven by reports that the computer "cannot empower Hermes Agent as it grows," taking minutes to load and shutting down with too many agents. Additionally, **PR #178828** introduces a new "claymation" skill, allowing the agent to generate stop-motion clay scenes and 3D models locally for free, signaling a push toward on-device generative capabilities and away from paid API calls.

### **User Feedback Summary**

Users are experiencing a mix of frustration and excitement. The **gallery download bug (#177734)** is a major pain point, causing confusion and requiring manual intervention to verify file completeness. Conversely, the community is actively engaging with new capabilities like the **claymation skill (#178828)**, which offers a cost-free method for creative media generation. There is also a clear demand for **better title management** (referenced in PR #176509 for NVIDIA provider chats) and **robust session searching** (#154236), which was recently fixed to handle database locking scenarios.

### **Backlog Watch**

Several long-standing or recently surfaced items require maintainer attention:
*   **#178825 (Rust/C++ Migration):** An open feature request from today that, if approved, would represent a major architectural shift to solve performance and scaling issues.
*   **#149297 (Fal Ideogram V3 edit):** An open bug from November 5th that remains unfixed, preventing the use of a key image editing tool. Despite a detailed repro case, the vendor submit is faked, requiring a maintainer to address the payload structure.
*   **#178833 (Subagent Session ID):** An open PR from today fixing a critical multi-profile session isolation bug where two profiles sharing a session ID could lead to history corruption or improper subagent routing.
*   **#178823 (Plugin Shutdown):** Merged today, but the underlying issue of plugin host cleanup during shutdown was a recurring stability concern.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Generated on:** 2026-12-29

## 1. Today's Overview
The PicoClaw project shows moderate activity with 2 issues and 2 PRs updated in the last 24 hours. The project has no new releases scheduled. Activity appears focused on bug fixes and incremental improvements rather than major feature development. The open issues involve critical permission overrides and API integrations, suggesting the project is maturing with attention to security and user control features. The stale labels on both updated issues indicate these may need maintainer triage soon.

[GitHub Repository](https://github.com/sipeed/picoclaw)

## 2. Releases
No new releases were published today. The latest release history is currently unavailable. Users should monitor the releases page for version updates, but no breaking changes or migration notes are applicable at this time.

## 3. Project Progress
Two PRs were updated today:
- **#3483 [CLOSED]** - Fixed a web scraping issue where DuckDuckGo snippets were incorrectly matched with their result URLs. This improves search result accuracy and user experience.
- **#3510 [OPEN]** - Fixes an agent session management issue where legacy history and compaction were reading from the default agent instead of the session owner in multi-agent setups. This improves reliability for complex multi-agent workflows.

## 4. Community Hot Topics
The most active discussion centers on **Issue #3493** (2 comments, updated today), which reports a critical security/approval bypass: when `allow_command` is disabled, model-generated cron tools with `command_confirm: true` still execute commands via `ExecuteJob` with zero approval or interceptor hook involvement. This represents a significant security concern.

Secondary discussion involves **Issue #3506** (1 comment, updated yesterday), requesting an optional Context.dev web search provider integration, indicating user demand for enhanced search capabilities with API key control.

## 5. Bugs & Stability
**Critical:** Issue #3493 describes a bypass where `ExecuteJob` runs scheduled commands directly without respecting `allowCommand=false` settings or interceptor hooks. This could allow unauthorized command execution despite security configurations. No fix PR currently exists, though the issue's "stale" status suggests it may need maintainer attention.

**Moderate:** Issue #3506 represents a feature request rather than a bug, but highlights the importance of API key management for optional integrations.

## 6. Feature Requests & Roadmap Signals
The community is requesting **Context.dev web search provider integration** (Issue #3506), allowing users to opt-in to this specific search service with API key control. This suggests PicoClaw is moving toward modular, user-configurable search capabilities. The session owner fix in PR #3510 indicates ongoing improvements to multi-agent architecture.

## 7. User Feedback Summary
Users appear focused on security controls (Issue #3493's command approval bypass) and search flexibility (Issue #3506's Context.dev integration). The DuckDuckGo snippet fix (PR #3483) shows attention to search quality details. Overall, the user base seems technical and security-conscious, valuing granular control over agent behaviors and integrations.

## 8. Backlog Watch
- **#3493** (12 days old, updated today) - Critical security bypass needing immediate maintainer review
- **#3506** (7 days old, updated yesterday) - Feature request for optional search provider
- **#3510** (just created today) - Multi-agent session management fix

Maintainer attention should prioritize #3493 given its security implications, as the "stale" label on a critical permission bypass issue may indicate it has been overlooked despite recent activity.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw Project Digest
## 2026-12-29

### 1. Today's Overview
NullClaw exhibits minimal activity as the year concludes, with zero issues and zero new releases updated in the last 24 hours. The project's health is currently sustained solely by a single open Pull Request (#1086) merged/closed activity from yesterday. This low velocity suggests a mature, stable codebase in maintenance mode rather than active development, typical of projects approaching a major version milestone or experiencing a maintainer hiatus.

### 2. Releases
No new releases were published today. The project maintains its latest state without version bumps, indicating no breaking changes or significant feature sets are ready for public distribution at this time.

### 3. Project Progress
The most significant recent advancement is PR #1086, merged/closed on 2026-12-28, which addresses a critical `Content-Type` duplication bug in HTTP requests. This fix resolves issue #1085, where search providers passing `Content-Type: application/json` headers resulted in duplicate headers, causing 400 errors and breaking `web_search` functionality with Exa. The fix implements logic to skip caller-provided `Content-Type` when the library internally sets it, preserving intended behavior.

### 4. Community Hot Topics
The community's primary focus remains centered on PR #1086 ([link](https://github.com/nullclaw/nullclaw/pull/1086)), the most discussed item with its associated underlying issue #1085. The root cause analysis reveals a pattern of header management bugs affecting search provider integrations, specifically Exa. The single comment/undefined reaction count suggests this is a technical fix rather than a feature debate, indicating maintainers are actively addressing technical debt to restore search functionality.

### 5. Bugs & Stability
The most pressing stability issue is the `Content-Type` duplication bug tracked in issue #1085 and fixed by PR #1086. This bug manifests as 400 errors when using `curlRequestWithProxy` with search providers that pass their own `Content-Type: application/json`. The fix is validated and merged, representing a net positive for stability. No other bugs or crashes were reported today, suggesting the core request handling is now stable.

### 6. Feature Requests & Roadmap Signals
No new feature requests or roadmap signals emerged today. The absence of new issues indicates the project is currently in a "fix and maintain" phase rather than a "build" phase. The successful resolution of the Content-Type bug may signal that the maintainer is focusing on polishing existing functionality before introducing new capabilities.

### 7. User Feedback Summary
User feedback, as reflected in the issue tracker, centers on search integration reliability. The Exa/ `web_search` breakage caused by the Content-Type bug was a significant pain point for users relying on these integrations. The merged fix represents a restoration of expected functionality, likely improving user satisfaction for those affected by the 400 errors. The lack of new issues suggests the user base is currently stable, with no major complaints surfacing.

### 8. Backlog Watch
**PR #1085** ([link](https://github.com/nullclaw/nullclaw/issues/1085)) - The original issue reporting the Content-Type duplication problem. While the fix PR #1086 addresses the symptom, maintaining awareness of this specific search provider interaction is important.

**General Backlog** - With zero issues opened in the last 24 hours and no closed issues tracked today, the backlog appears cleared of new activity. The project's low issue velocity suggests a healthy state where maintainers are responsive to critical bugs (as evidenced by the rapid merge of #1086) but not overwhelmed with feature requests or noise.

*Project Health Assessment: **Stable/Mature** - The project is in a healthy maintenance state with active bug fixing (PR #1086) but low overall velocity. The successful resolution of the Content-Type issue demonstrates maintainer responsiveness to critical functional bugs.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI Project Digest
**Date:** 2026-12-29

## 1. Today's Overview
LobsterAI (netease-youdao/LobsterAI) shows a healthy but intensely focused development cadence for 2026-12-29. The project has effectively entered a sprint-finishing mode with zero open issues and no new releases, while 19 Pull Requests were merged or closed today. The engineering team is prioritizing CI/CD optimization, mobile UI refinements, and stabilizing the Desktop Shell Hub (DSH) runtime. This snapshot reflects a mature, active maintenance phase rather than exploratory feature bloating.

[GitHub Repository](https://github.com/netease-youdao/LobsterAI)

## 2. Releases
No new releases were published today. The latest activity consists entirely of internal tooling, CI, and bugfix PRs merged into the default branch.

## 3. Project Progress
A significant wave of 19 PRs were closed today, spanning CI performance, mobile usability, and DSH architecture.

*   **CI & Infrastructure:** PR #3618 achieved a major performance win, reducing Windows smoke check times from 9m 07s to 4m 55s through parallelization. PR #3600 established tiered platform checks, optimizing validation pipelines for Desktop changes.
*   **Desktop Shell Hub (DSH):** Several core stability and workflow improvements were merged. PR #3612 enabled the built-in Computer Use (CUA) plugin by default and retired the legacy kit. PR #3605 addressed critical state recovery, ensuring interrupted desktop stops are properly cleaned up across child turns. PR #3607 shifted from static regex scraping to live runtime slot discovery for plugin capabilities.
*   **Mobile & Cloud:** A substantial number of PRs focused on mobile alignment and cloud session management. PR #3617 implemented "collapse answered cloud questions" for iOS, Android, and HarmonyOS, tightening tool spacing. PR #3604 aligned cloud run menus and unified copy actions for failure diagnostics. PR #3608 ensured employee discounts correctly surface on the Android profile plan button.

## 4. Community Hot Topics
The most notable community interaction is an open feature request.

*   **TrustedRouter Provider (PR #3613 / Issue #3613):** This is the sole open item from today, authored by jperla. It requests adding **TrustedRouter** as a bring-your-own-key model provider, positioned as an encrypted alternative to OpenRouter utilizing attested confidential-computing gateways. With 0 comments and 0 reactions currently, it signals a demand for enhanced privacy and secure API gateway options within the LobsterAI ecosystem. [Issue #3613](https://github.com/netease-youdao/LobsterAI/issues/3613)

## 5. Bugs & Stability
Today was dominated by bug fixes and stability patches, with no critical crashes reported in the snapshot.

*   **IM Timeout Prevention (PR #3606):** A significant stability fix prevents the ten-minute timeout from cancelling long-running turns. All eight IM channels now check runtime status after ten minutes of inactivity, with progress resetting the timer.
*   **Desktop State Recovery (PR #3605):** Fixed a race condition where child task wake-ups could cause queued messages to be consumed belatedly, leading to persistent desktop warnings upon process interruption.
*   **Mobile UI Alignment (PR #3604, #3617):** Fixes for cloud run menu alignment and question collapsing prevent UI clutter and improve the mobile interaction flow.

## 6. Feature Requests & Roadmap Signals
Beyond the TrustedRouter addition, the merged PRs reveal several roadmap signals:

*   **Native Computer Use:** The merging of PR #3612 indicates a push to retire custom CUA runtimes in favor of a built-in, optimized plugin, suggesting a roadmap focus on native agent capabilities.
*   **PDF Ecosystem:** PR #3601 introduced a standalone `dsh-darkline-pdf` plugin and an interactive Artifact Panel reader, highlighting a growing emphasis on document analysis and annotation features.
*   **Plugin Discovery:** PR #3607's shift to runtime slot discovery suggests a long-term goal of making the plugin system more dynamic and less dependent on client-side scraping.

## 7. User Feedback Summary
User feedback today centered on **workflow continuity and UI polish**.

*   **Pain Point:** Users reported issues with desktop state persistence and lingering warnings after task interruption (#3605). The mobile "cloud questions auto-collapse" feature (#3617) directly addresses user frustration with lingering UI elements after interaction.
*   **Satisfaction:** The CI performance improvement (#3618) is a behind-the-scenes win that improves developer experience and merge turnaround times. The alignment of invoice types in the HarmonyOS online application (#3611) resolved a specific tax submission friction point for enterprise users.

## 8. Backlog Watch
Given the volume of 19 PRs closed with zero open issues, the backlog appears to be well-managed. However, the following item warrants attention:

*   **Open Issue #3613 (TrustedRouter):** This is the only open issue from the day. As a feature request for a new model provider, it requires maintainer triage to determine compatibility and key management strategies. Since it was created yesterday (2026-12-28) and has seen no further activity, a maintainer response is needed to move it forward or close it with reasoning.

*Data driven by GitHub API snapshot for 2026-12-29.*

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

**Moltis Project Digest**
**Date:** 2026-12-29
**Repository:** [github.com/moltis-org/moltis](https://github.com/moltis-org/moltis)

### 1. Today's Overview
The Moltis project recorded minimal activity on 2026-12-29, with a single issue updated in the last 24 hours and no pull request activity. The project currently has one open issue and no merged PRs. Based on the updated metric, the issue remains open and active, suggesting ongoing discussion or work. With no new releases and no merged code today, the repository is in a stable but quiet state, likely reflecting the year-end lull typical for open-source projects. The overall health appears balanced, with activity centered on a single feature request rather than bug fixing or major development.

### 2. Releases
No new releases were published today. The "Latest Releases" section remains empty, indicating that the project has not shipped a new version on this date. Users should look to the repository's release history for the most recent stable builds.

### 3. Project Progress
No merged or closed pull requests were recorded in the last 24 hours. Consequently, no new features advanced to production or bugs were fixed via merged code today. The project's development momentum is currently stalled, with all focus directed toward the open issue backlog rather than code integration.

### 4. Community Hot Topics
The community's primary focus today is Issue #1429, the sole active discussion item. This feature request has garnered zero comments and zero 👍 reactions since its creation and update on 2026-12-29. The issue requests the ability to "stop an idle Moltis gateway under Docker or systemd without interrupting work it has already accepted," relating to graceful shutdown mechanisms. The underlying need appears to be operational reliability—admins wanting to terminate processes cleanly during cancellations or maintenance without data loss. As the only thread in the ecosystem, it represents the project's current technical direction and user pain points.

*Link:* [moltis-org/moltis Issue #1429](https://github.com/moltis-org/moltis/issues/1429)

### 5. Bugs & Stability
No bugs, crashes, or regressions were reported or updated in the last 24 hours. The issue queue contains only the aforementioned feature request, with no defect reports. This indicates a stable codebase with no critical stability issues currently flagged by the community. The lack of bug activity suggests the project is either in a maintenance phase or users are not encountering new runtime problems.

### 6. Feature Requests & Roadmap Signals
Issue #1429 serves as the primary roadmap signal for Moltis. The feature—draining active agent work and durable writes before graceful gateway shutdown—addresses a gap in the project's operational tooling. Given its recent creation today, it is unlikely to be merged in a next version immediately, but it signals user demand for improved Docker/systemd integration and graceful shutdown capabilities. Maintainers may prioritize this in upcoming sprints if community interest grows.

### 7. User Feedback Summary
The single user interaction today is a feature request from author leni8ec, expressing a need for non-interruptive gateway termination. This pain point likely stems from users running Moltis in containerized or systemd environments who require safe shutdown workflows. The zero engagement (no comments/likes) suggests either low visibility or that the request aligns with existing expectations, but the explicit mention of Docker and systemd highlights a gap in the project's out-of-the-box operational experience. No dissatisfaction or complaints are evident beyond this constructive ask.

### 8. Backlog Watch
**Long-unanswered Issue:** #1429 (created/updated 2026-12-29) is the only issue in the tracker, so it inherently qualifies as long-unanswered by default. It requires maintainer attention to determine feasibility and priority.

**Needs Maintainer triage:** Given the absence of other issues, the maintainer team should evaluate whether this shutdown/drain feature aligns with the project's roadmap or if it can be closed/won't fix. With no PRs to review, attention should shift to onboarding new contributors or addressing any latent bugs that may surface in future usage.

*Links:*
- [moltis-org/moltis Issue #1429](https://github.com/moltis-org/moltis/issues/1429)

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

Here is the structured digest for the CoPaw project as of 2026-12-29.

### 1. Today's Overview
The QwenPaw project maintains a high velocity of development, with 44 PRs updated in the last 24 hours and 11 active issues. The ecosystem is currently in a beta/stable transition phase (v2.3.2b1), marked by significant refactoring in the scroll context and provider management. While the merge rate is healthy (18 PRs closed yesterday), a notable portion of recent activity stems from bug fixes addressing edge cases in memory, tool calling, and cross-platform compatibility, suggesting a push toward hardening the core before the next major feature release.

### 2. Releases
No new stable releases were published today. The latest version referenced across issues and PRs remains **v2.3.2b1** (snapshot `2.3.2b1`, commit `56acedc`). Maintenance activity is focused on patching the `main` branch and preparing incremental Creator releases (e.g., PR #9356 for v2.1.1), but no breaking version bumps were triggered in the last 24 hours.

### 3. Project Progress
Yesterday saw significant progress in console and provider infrastructure. Key merged PRs include **#9414**, which hardens background task notification ownership and policy to prevent sessions from targeting the wrong chat or forcing approval off. **#8020** added a cooldown mechanism to model fallback candidates, improving stability during provider outages. **#9543** fixed a Telegram Markdown rendering bug, preserving inline code in link labels. On the feature side, **#9417** added full-duplex voice chat with agent handoffs to the Console, and **#9165** enabled switching between QwenPaw and Codex within a single chat session.

### 4. Community Hot Topics
The most discussed issue is **#9540** ("recall_history ... fixed ~5.3K characters"), with 4 comments. Users report that the `recall_history` tool schema redundantly injects the full "recall usage policy" text alongside the scroll system prompt, inflating token costs by ~5.3K characters per request without an opt-out. Linked closely is **#9361** ("Gate and budget automatic memory recall"), which has 7 comments and requests three fixes: adding a minimum length threshold to `auto_memory_search`, exposing ReMe retrieval parameters to agent configuration, and implementing an injection budget. These two issues represent the community's primary frustration with unbounded memory bloat.

### 5. Bugs & Stability
Stability concerns are concentrated in sandbox and media handling. **#9537** reports that `deny_paths` is silently not enforced for subpaths of system read-only paths (`/usr`, `/lib`, etc.), a critical security regression. **#9536** reveals that `supports_audio=false` is ignored, causing code 3209 errors when audio blocks are sent, permanently breaking sessions. **#9508** describes a scroll context stall where inline base64 media in user messages persists until forced eviction, risking session instability. A fix PR exists for the Telegram Markdown issue (**#9543**), but the sandbox and audio bugs remain open and require maintainer attention.

### 6. Feature Requests & Roadmap Signals
User demand is heavily weighted toward memory and tool control. **#9361** outlines the top three requested capabilities: auto-memory search gating, injection budgeting, and parameter exposure. **#9086** highlights a performance bug where `full_history=true` saturates the backend, leaving large sessions unable to recover. The roadmap signals suggest the next release will likely focus on "cut-aware planning" and async image handling (referenced in PR #9356), but memory budgeting features from #9361 are the most immediate user-driven priority.

### 7. User Feedback Summary
Users are experiencing two distinct pain points: **token bloat** and **platform regressions**. The memory system (#9361, #9540) is consuming disproportionate context, with users reporting that short confirmation words trigger megabytes of irrelevant recall. Concurrently, the desktop/app experience is marred by crashes and rendering glitches, specifically Telegram Markdown parsing (**#9542**, **#9543**) and audio support failures (**#9536**). There is a clear desire for more granular configuration options (e.g., exposing ReMe parameters) rather than opaque default behaviors.

### 8. Backlog Watch
Several long-standing or high-impact items require maintainer triage. **#9361** (memory recall gating) has been open since Dec 18 with 7 comments and no resolution, representing a blocker for users wanting to control context costs. **#9537** (deny_paths enforcement) and **#9536** (audio support flag) are critical security and stability bugs filed on Dec 28 with no comments or fixes yet. **#9086** (unbounded `full_history`) dates back to Dec 6 and affects the core recovery workflow. Maintainers should prioritize these to prevent user attrition and security vulnerabilities.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest - 2026-12-29

## 1. Today's Overview
The ZeroClaw project shows healthy activity with 50 PRs updated in the last 24 hours and 8 open issues, indicating steady development momentum ahead of the new year. Security remains a critical focus, with two high-severity firejail sandbox escapes and two advisory scan failures dominating the issue tracker. The team successfully merged 17 PRs today, featuring significant infrastructure work including the extraction of the SOP engine to a standalone crate, pgvector integration for the PostgreSQL memory backend, and the addition of an Anubis Router model provider. Despite the volume of changes, no new releases were published, suggesting the team is stabilizing the master branch for an upcoming release cycle rather than tagging interim versions.

## 2. Releases
**No new releases published today.**

## 3. Project Progress
**17 PRs merged/closed today:**
* **SOP Infrastructure:** PR #13665 successfully extracted the SOP (State of Processing) engine, calendar, and related crates from `zeroclaw-runtime` into a new `crates/zeroclaw-sop` crate, modularizing the core execution engine.
* **Memory Backend:** PR #13587 merged pgvector hybrid recall support into the PostgreSQL memory backend, enabling cosine similarity search for vector embeddings.
* **Provider Expansion:** PR #13800 added the Anubis Router as a new model provider slot, offering OpenAI-compatible chat completions via a bearer token.
* **Platform Stability:** PR #13825 urgently updated the `zbus` dependency from 5.16.0 to 5.19.1 to address RUSTSEC-2026-0724, fixing a D-Bus header parsing crash. PR #13824 implemented CI clippy gating for macOS and Windows to prevent platform-specific lint failures.
* **User Experience:** PR #13654 enabled the dashboard chat to handle `ask_user` and `escalate` messages, improving interactive workflow integration.

## 4. Community Hot Topics
* **Critical Security Sandbox Escapes (Issues #11539, #11538):** These two p1 bugs represent the most urgent community pain points. Both report high-severity failures in the firejail Linux sandbox: one due to an invalid `--nowheel` command line option, and another regarding an "invalid private directory" error. With 4 comments each and "workflow blocked" severity, these issues completely halt shell tool usage for Linux users relying on sandboxing, highlighting a critical stability gap in the runtime daemon's security module.
* **Cancel/Stop Functionality (Issue #10379):** A stale but high-risk (S0) issue regarding the inability to cancel ongoing AI messages in the Desktop UI. The cancel button is described as unclickable or failing to terminate processes, posing a data loss/security risk. This has accumulated 3 comments since August and remains a significant usability blocker.
* **Advisory Scan Failures (Issues #13586, #13798):** The CI pipeline is currently failing due to RustSEC advisory scan failures. Issue #13798 (created Dec 28) lists 10 advisories including the recently added RUSTSEC-2026-0724, while #13586 (created Dec 22) lists 9 older advisories. These failures block merge checks for security-conscious contributors.

## 5. Bugs & Stability
**High Severity Bugs Reported Today:**
* **Firejail `--nowheel` Error (#11539):** Runtime/daemon bug causing shell tool failures. Risk: High. Fix Status: No PR currently open addressing the specific `--nowheel` flag parsing.
* **Firejail Private Directory (#11538):** Runtime/daemon bug causing shell tool failures. Risk: High. Fix Status: No PR currently open addressing the "private directory" path configuration.
* **Cancel/Stop Disabled (#10379):** Gateway/runtime bug causing data loss/security risk. Risk: S0 (Highest). Fix Status: No fix merged; issue is stale but critically impacts UI usability.

**Note:** While PR #13825 addressed a related `zbus` crash, it does not resolve the firejail sandbox escapes reported in #11539/#11538.

## 6. Feature Requests & Roadmap Signals
* **Pgvector Hybrid Recall (#13587):** Merged today, this is a definitive roadmap signal indicating the project is standardizing on PostgreSQL with vector search capabilities for long-term memory. This feature is now available via the `--features memory-postgres` flag.
* **Anubis Router Provider (#13800):** Newly merged, signaling support for alternative LLM routing infrastructure beyond the major providers (OpenAI, Anthropic, etc.).
* **Web Dashboard i18n (#13560):** Completion of Swedish translation suggests an ongoing push for global localization of the web interface, potentially heralding a broader i18n push or a "1.0" release candidate phase.
* **PWA Capability (#13330):** An open PR adding Progressive Web App support to the web chat channel, indicating a focus on making the web dashboard installable and functional offline.

## 7. User Feedback Summary
**Satisfaction Drivers:**
* **Active Development:** The high PR merge rate (17 today) and frequent commits demonstrate an active, responsive maintainer team.
* **Infrastructure Maturity:** The extraction of the SOP engine and pgvector integration are technically significant advances that improve the project's modularity and data storage options.

**Dissatisfaction Pain Points:**
* **Linux Sandbox Fragility:** The firejail bugs (#11539, #11538) represent a major frustration for power users and security-conscious deployments on Linux, where the shell tool—the primary integration point—is currently non-functional under sandboxing.
* **UI Usability Gaps:** The unclickable cancel button in the Desktop UI (#10379) and the raw markdown rendering in web chat channels (#13315) indicate areas where polish is lagging behind core feature development.
* **CI Friction:** The recurring advisory scan failures create a "crying wolf" scenario where developers may ignore warnings or face merge blockades for non-critical version bumps.

## 8. Backlog Watch
* **Issue #13586 / #13798 (Advisory Scans):** These are the most critical backlog items for maintainers. With the recent addition of RUSTSEC-2026-0724, the scan backlog is growing. A maintainer needs to review the ignore/exclusion configuration or update dependency ranges to restore CI health.
* **Issue #11539 / #11538 (Firejail):** These bugs have been open since October 5th (over 2 months) with no resolution. Given the "workflow blocked" severity and the recent activity (updated today), they warrant immediate maintainer triage. The fact that they were updated today suggests investigation is ongoing, but a fix is not yet merged.
* **Issue #10379 (Cancel/Stop):** Open since August, this is the oldest high-severity issue. While marked "stale," the "S0 - data loss / security risk" tag means it should be prioritized for a usability fix before the next stable release.
* **PR #13330 (PWA Capability):** Open since December 13th, this PR is blocking the web chat from being used as a standalone installable application. It requires maintainer review to merge the PWA infrastructure.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*