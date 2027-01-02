# OpenClaw Ecosystem Digest 2027-01-02

> Issues: 198 | PRs: 500 | Projects covered: 12 | Generated: 2027-01-02 05:45 UTC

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

Here is the OpenClaw project digest for 2027-01-02.

### 1. Today's Overview
OpenClaw shows robust development activity with 198 total issues and 500 active PRs. The project had a highly active day with 3 new releases and over 100 commits across the day's timeline. Development velocity remains high, driven by a mix of bug fixes, performance optimizations, and user-facing UI refinements. The large volume of PRs indicates a healthy contributor pipeline, though the issue queue remains significant, suggesting a need for targeted triage.

### 2. Releases
Three new beta releases were published today, reflecting the rapid iteration cycle of the 2027 development series.

*   **v2027.1.1-beta.1**: The latest release highlights **"Paired device defaults"** as a key change. Macs and Linux machines paired with OpenClaw now host chats by default. Users wishing to keep specific machines command-only must now explicitly set `nodeHost.workerRuns.enabled` to `false`, including in older pairings where this setting was not previously saved. This is a configuration migration notice rather than a code-breaking change.
*   **v2026.12.27** and **v2026.12.26**: These releases contain standard bug fixes and performance improvements, with the 27th release noting 101 commits and 95 PRs merged.

### 3. Project Progress
Today saw a massive influx of merged and open PRs, with the top 30 items showing activity across all core subsystems.
*   **UI/UX Improvements**: Several PRs focused on the web-ui, including fixing automation sidebar behavior (#239124), improving syntax highlighting for long code blocks (#239110), and optimizing file loading on plugin pages (#239105).
*   **Gateway & Stability**: PR #238959 addressed a critical stability issue where `Stop` failed to report success when the disk was full. PR #238605 secured node commands on paired devices against directory changes during shell startup.
*   **Agent & Protocol Fixes**: PR #227751 closed issue #222315, fixing the "claude-cli: computer rejects a valid frameId" bug. PR #238611 ensures Codex preserves text between tool calls.

### 4. Community Hot Topics
The most discussed issues and PRs today centered on session stability and cross-platform compatibility.

*   **Session Growth & Memory (Issue #216716)**: This is the most commented issue today (12 comments). It reports that long-lived main session transcripts grow unbounded, starving the `project_memory recall` budget. The underlying need is a session ID rotation or transcript capping strategy to prevent performance degradation over time.
*   **Cross-Channel Automation (PR #239121)**: This PR addresses a friction point where Slack and Telegram chats lose their configured `systemPrompt` after a background command ends. It highlights the need for persistent instruction isolation across automation boundaries.
*   **MCP Loopback Tools (PR #227751 / Issue #222315)**: The fix for frameId rejection in the `claude-cli` MCP loopback is a top technical priority, resolving intermittent tool execution failures on paired macOS nodes.

### 5. Bugs & Stability
Stability issues today ranged from crashes to data loss risks, with several criticalSeverity items.

*   **Critical Crash Loop (Issue #161921 - P0)**: This remains the highest severity open bug. It involves a state migration deadlock where `doctor --fix` and `plugins update` block each other after a failed npm update (`state-migrated-no-rollback`). This requires immediate maintainer attention to unblock plugin updates.
*   **Session State Corruption (Issue #213678 - P2)**: A closed issue from yesterday/last night that revealed `context_engine_turn_outbox` rows getting stuck in `admitted` status, silently dropping data. While closed, it signals a persistent risk in the memory engine.
*   **Disk Full Stop Failure (PR #238959)**: A recently fixed bug where pressing Stop during a full disk event resulted in a reported error and unsaved state, leading to repeated work cycles.

### 6. Feature Requests & Roadmap Signals
Feature requests today focused on user control and model compatibility.

*   **Pointer Cursors (Issue #215109)**: A simple but telling request for a "Use pointer cursors" toggle in Settings. This indicates a desire for visual parity with other desktop AI assistants (Codex, Claude Desktop) and suggests the roadmap includes ergonomic UI polish.
*   **Model Aliasing (PR #239078)**: A fix enabling `/model` switches with Chinese and non-Latin scripts without quotes. This signals expanding i18n support and making model configuration more accessible to global users.
*   **TransRouter Provider (Issue #226031)**: A request to add TransRouter as a built-in OpenAI-compatible model provider, indicating demand for flexible API routing and vendor agnosticism.

### 7. User Feedback Summary
User feedback today paints a picture of a powerful but complex system undergoing active refactoring.
*   **Satisfaction**: The high volume of UI PRs (sidebar, highlighting, file loading) suggests the community is actively polishing the "Control UI" experience, which is the primary entry point for most users.
*   **Dissatisfaction**: The recurring themes of **"session transcript growth"** and **"cross-session instruction loss"** are the primary pain points. Users on long-running installations are frustrated by memory bloat and the need to re-configure system prompts after automation runs.

### 8. Backlog Watch
Several important items require maintainer attention to prevent stagnation.

*   **Issue #161921 (P0 - state-migrated-no-rollback)**: This is the top backlog item. With 20 comments and a critical path blocking plugin updates, it is a blocker for the update pipeline.
*   **Issue #216716 (Session Transcript Growth)**: 12 comments, still open and actively investigated. This is a systemic issue affecting the long-term viability of installations.
*   **PR #238105 (Login Shell Startup)**: A security-sensitive PR waiting on author involvement. It fixes approvals for commands that run login shell startup files, preventing potential working directory or environment hijacking.
*   **PR #238605 (Node Command Ties)**: Waiting on author to finalize the fix for tying node commands to approved programs/files, a necessary security hardening step for paired device setups.

---

## Cross-Ecosystem Comparison

### Ecosystem Overview
The 2027-01-02 community digest reveals a vibrant but fragmented open-source AI agent ecosystem. Projects range from mature, rapidly iterating platforms like OpenClaw and ZeroClaw to maintenance-focused initiatives like PicoClaw and NanoClaw. While there is significant activity in bug fixes, UI polish, and infrastructure hardening, feature development is more concentrated in specific projects. The landscape is characterized by a tension between rapid innovation (OpenClaw) and stability/consolidation (NanoClaw, PicoClaw), with several projects experiencing quiet periods or focusing on security hardening. Cross-project themes include session management, cross-platform compatibility, and the integration of Model Context Protocol (MCP) connectors.

### Activity Comparison

| Project | Open Issues | Active PRs | Release Status | Health Score |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 198 | 500+ | 3 Beta releases (v2027.1.1-beta.1, etc.) | ⭐⭐⭐⭐⭐ (High Velocity) |
| **ZeroClaw** | 13 | 46 | Master branch (v0.9.x prep) | ⭐⭐⭐⭐ (Active Development) |
| **NanoBot** | 8 | 154 | v0.5.1 (latest tagged) | ⭐⭐⭐⭐ (Polishing Focus) |
| **Hermes Agent** | 11 | 50 | v1.1.3 (Jan 1, 2027) | ⭐⭐⭐⭐ (Stabilizing) |
| **NanoClaw** | 1 | 6 | v2026.11.0 | ⭐⭐⭐ (Maintenance) |
| **PicoClaw** | 0 | 4 | No new releases | ⭐⭐⭐ (Security Patch) |
| **CoPaw** | 5 | 10+ | v2.3.1.post1 (Dec 25, 2026) | ⭐⭐⭐ (Bug-Sprint) |
| **LobsterAI** | 3 | 2 | No new releases | ⭐⭐ (Early Stage) |
| **Moltis** | 1 | 1 | No releases | ⭐⭐ (Research) |
| **NanoClaw** (Note: Duplicate entry in source, likely meant **NanoBot**) | | | | |
| **IronClaw** | 0 | 0 | No activity | N/A |
| **ZeptoClaw** | 0 | 0 | No activity | N/A |

*Health Score is subjective: High velocity = high commit/PR volume; Stability = low open issues/bugs; Early Stage = low activity.*

### OpenClaw's Position
OpenClaw dominates the ecosystem as the primary reference point, distinguished by its **extraordinary development velocity** (198 issues, 500+ PRs) and rapid release cycle (3 betas in one day). Its technical approach is broad and systems-oriented, acting as a "core reference" integrating gateways, agents, and cross-platform UI/UX. Compared to peers, OpenClaw has the largest community contributor pipeline but faces the steepest issue queue management challenge. While projects like NanoBot and Hermes focus on specific refinements or stabilization, OpenClaw functions as a comprehensive platform, though its complexity leads to recurring pain points like session transcript growth and cross-session instruction loss, which are less prominent in smaller, more focused projects.

### Shared Technical Focus Areas
Several critical requirements emerge across the ecosystem, indicating industry-wide priorities:
*   **Session & Memory Management:** A systemic issue across OpenClaw (#216716), NanoClaw (#4056), and Hermes Agent (#53181). The unbounded growth of session transcripts and the risk of data corruption/silently dropped data are the most consistent pain points.
*   **Cross-Platform & Gateway Stability:** ZeroClaw (#13910, #13562), OpenClaw (Gateway/Stability PRs), and NanoBot (#7787) all prioritize reliable operation across different OS environments and CLI/Gateway interfaces.
*   **MCP & Protocol Integration:** OpenClaw, Hermes Agent, and LobsterAI are actively working on Model Context Protocol connectors, reflecting the need for standardized tool-use and agent interoperability.
*   **Security Hardening:** PicoClaw (CVE-2026-36045), OpenClaw (node command tying), and NanoClaw (dependency upgrades) show a shift toward securing the execution layer, particularly around shell commands and credential handling.

### Differentiation Analysis
*   **Feature Focus:** OpenClaw and ZeroClaw lead in feature breadth (model switching, cron jobs, dashboard UI). In contrast, PicoClaw, Moltis, and NanoClaw are in "maintenance mode," focusing on security patches and dependency updates rather than new capabilities.
*   **Target Users:** OpenClaw targets power users and developers seeking a comprehensive, customizable assistant. ZeroClaw appeals to users needing robust web dashboards and cost tracking. NanoBot and Hermes Agent cater to users wanting polished desktop experiences and stable integrations. LobsterAI and Moltis target niche technical audiences interested in Rust-sidecars and microVM sandboxes.
*   **Technical Architecture:** Hermes Agent and OpenClaw exhibit monolithic-platform architectures with extensive feature sets. NanoBot and PicoClaw are lighter, more modular. LobsterAI and Moltis experiment with Rust-sidecars and KVM microVMs, indicating a trend toward performance and security isolation at the cost of complexity.

### Community Momentum & Maturity
*   **Rapidly Iterating:** **OpenClaw** and **ZeroClaw** are in high-gear, pushing frequent releases and accepting large volumes of PRs. **NanoBot** shows strong polishing momentum with 154 PRs merged recently.
*   **Stabilizing:** **Hermes Agent** (post-v1.1.3 consolidation) and **NanoClaw** are in maintenance phases, focusing on resolving technical debt and upgrading dependencies.
*   **Quiet/Early Stage:** **Moltis**, **IronClaw**, and **ZeptoClaw** show negligible activity, representing either research prototypes or abandoned repositories.

### Trend Signals
1.  **The "Session Crisis":** The most critical cross-project signal is the mismanagement of long-lived session state. From OpenClaw's unbounded transcripts to NanoClaw's stranded journals, the industry is hitting the limits of current session architectures. Future winners will likely implement automatic capping, rotation, or compression.
2.  **Security as a Prerequisite:** Security vulnerabilities (PicoClaw CVE, OpenClaw node command tying) are no longer optional "nice-to-haves" but fundamental requirements for user trust, driving maintenance effort across even feature-rich projects.
3.  **MCP as the Interoperability Standard:** The consistent appearance of Model Context Protocol (MCP) discussions across Hermes, LobsterAI, and OpenClaw suggests this is becoming the de facto language for agent tool-use, moving the ecosystem away ad-hoc integrations toward standardized interfaces.
4.  **Polish over Features:** Projects like NanoBot and CoPaw are shifting focus from adding features to fixing long-standing bugs and UI stability, suggesting the market is maturing and users are demanding reliability over "new capabilities."

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

Here is the NanoBot project digest for 2027-01-02.

### 1. Today's Overview
NanoBot maintains a healthy development pace with 154 PRs merged or closed against 8 open issues updated in the last 24 hours, indicating a focus on polishing and shipping features over bug triage. The ratio of merges to new issues (19:1) suggests the project is successfully resolving its technical debt and feature backlog. Today’s activity centers on WebUI refinements and provider stability, with no new releases published.

### 2. Releases
No new releases were published today. The latest tagged version remains `nanobot-ai 0.5.1` (commit `fbd587d`), with development continuing on the `main` branch.

### 3. Project Progress
A significant wave of 154 PRs were merged or closed today, heavily weighted toward WebUI and desktop experience improvements. Notable advancements include the ability to play local video links and offer downloads for binary files (#7800), the pre-building of the Windows runtime to speed up first launch (#7798), and the restoration of sending queued messages with a second Enter press (#7796). Goal cancellation logic was also improved to prevent interrupting ongoing replies (#7795).

### 4. Community Hot Topics
The most discussed issue is **#7787** ("fix(cron): jobs created from the CLI run on time but the result is silently dropped"), which has 4 comments. Users report that CLI-created cron jobs execute silently without notifications, with the root cause traced to an "Unknown channel: cli" error in the gateway logs. On the PR front, **#7799** ("stop blaming images for unrelated HTTP 400 errors") and **#7795** ("cancel goals without interrupting the current reply") are the most visible improvements, both receiving attention for fixing user-facing frustrations.

### 5. Bugs & Stability
**Critical:** Issue **#7787** represents a stability regression where scheduled tasks fail silently, potentially breaking user trust in automated agents.
**Moderate:** Issue **#7782** details a bug in `ExecTool` where `deny_patterns` and `allow_patterns` fail to match uppercase commands due to case-sensitivity mismatches in regex handling.
**Resolved:** Several stability PRs were merged, including fixes for token history preservation (#7797) and preventing dream batches from advancing after provider refusals (#6100).

### 6. Feature Requests & Roadmap Signals
User demand is shifting toward cross-platform reliability and workflow integration. The pre-building of the Windows runtime (#7798) and the addition of an OmniGet preset for local file/media access (#7794) signal a roadmap focus on desktop usability and local tool integration. The ability to distinguish senders in Telegram group chats (#1091), while older, remains a persistent community request for multi-user environments.

### 7. User Feedback Summary
Users are experiencing friction with the CLI cron system (#7787) and case-sensitivity in tool execution (#7782), where expected behaviors are silently broken. Conversely, the WebUI is receiving positive feedback for polish, specifically the new video link handling and the restoration of keyboard shortcuts for queued messages, indicating the team is delivering on the "polish" phase of the development cycle.

### 8. Backlog Watch
*   **#7787** (Open, 4 comments): The CLI cron job silencing issue requires maintainer attention to ensure scheduled tasks produce audible/visible results.
*   **#7782** (Open, 2 comments): The `ExecTool` pattern matching bug is a simple fix but impacts security tooling reliability.
*   **#7708** (Open): The WebUI pane order and send target fix is pending merge but is low-complexity.
*   **#1091** (Open, 1 comment): The Telegram group sender attribution issue has been open since February 2026 and requires a session architecture change to attribute messages to specific users.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

**Hermes Agent Project Digest**
**Date:** 2027-01-02
**Data Source:** GitHub API (github.com/nousresearch/hermes-agent)

---

### 1. Today's Overview
Hermes Agent is experiencing a period of active stabilization following the January 1st v1.1.3 patch release, which consolidated 1,691 merged PRs across all distribution channels. The project shows high short-term activity with 11 issues and 50 PRs updated in the last 24 hours, though the volume of PRs suggests ongoing maintenance and refactoring rather than breakthrough feature development. The update cadence indicates a maturing project focused on reliability, cross-platform parity, and incremental UX improvements.

### 2. Releases
**v1.1.3** (Released: Jan 1, 2027) and **canary.20270101T192859Z-v1.1.3** (Released: Jan 1, 2027).
This patch release rolls up 1,691 PRs since v1.1.2 into stable builds for desktop (macOS, Windows, Linux), the Microsoft Store, CLI, Docker, and Hermes Cloud. No breaking changes are documented in the release notes; this is a consolidation release intended to deliver the latest stable builds to all channels. Users on v1.1.2 or earlier are encouraged to update.

### 3. Project Progress
In the last 24 hours, **50 PRs** were updated, with 3 merged/closed and 47 still open. Notable merged activity includes:
*   **PR #177940**: Fixes startup crash by avoiding importing desktop metrics for opt-out cleanup.
*   **PR #181942**: Addresses live voice request handling for CJK languages, specifically fixing assumptions around whitespace delimitation.
*   **PR #181965**: Adds a default `Hermes-Agent/<version>` User-Agent to MCP HTTP clients to prevent 403 blocks on hosted servers.
*   **PR #181963**: Improves Windows update flow by installing pre-staged packages when source lookups fail.
*   **PR #181829**: Fixes desktop session handoff, ensuring chats are replaced correctly across saved machines.

The merged PRs focus on stability, platform-specific bug fixes, and infrastructure improvements rather than new capabilities.

### 4. Community Hot Topics
The most active discussions today center on session management and platform compatibility:
*   **Issue #139712** (1 comment): "Desktop Bot Mode new session tab and completed conversation disappear after switching bots." This is a regression affecting the core desktop interaction model, with users losing conversation history when bot switching.
*   **Issue #53181** (4 comments): Reports poor Italian output quality when using a local llama.cpp server, despite Italian persona/profile configuration. Highlights a language/locale fidelity problem in the local inference path.
*   **PR #181962** (0 comments): "perf(desktop): load more by cursor and catch up on session changes." A performance optimization for the desktop chat loading mechanism, improving responsiveness after connection drops.

### 5. Bugs & Stability
**High Severity:**
*   **Issue #139712**: Desktop Bot Mode session tab loss. Affects the primary desktop workflow. No fix PR is currently linked, but the issue was updated today, suggesting active investigation.
*   **Issue #55425**: TUI long response flashing on Windows (CP936 locale). Earlier content disappears, leaving only the tail visible. This is a regression in the Text User Interface component.

**Medium Severity:**
*   **Issue #102662**: Browser execution lacks per-session headed mode on Windows, forcing broken raw Playwright fallbacks. Blocks visible browser automation on native Windows 11.
*   **Issue #53180**: Kanban board switch reports success but has no effect in the running session. The change only persists for new shells, not the current session.

**Stability Note:** The volume of merged PRs (3 in 24h) combined with open bugs in core areas (sessions, desktop, TUI) suggests the project is in a "fix-forward" phase, addressing regressions introduced or exposed by the v1.1.3 consolidation.

### 6. Feature Requests & Roadmap Signals
Feature requests remain prominent, indicating user demand for parity with competing agents:
*   **Issue #53194**: Inline artifact preview (like Claude Desktop). Users want Hermes to generate interactive document previews within the UI rather than raw text.
*   **Issue #53210**: Memory rules not enforced as binding constraints. Specifically, SSH heredoc patterns repeat session-to-session failures, suggesting a need for stronger cross-session constraint enforcement.
*   **Issue #158545**: Feature to let plugins decide when an observed group message should start an agent turn. Addresses "wake word" behavior in group chats.
*   **Issue #53177**: Request to add Korean (한국어) locale to the desktop app. If implemented, this would expand Hermes' localization coverage.

Predictions for the next version (likely v1.2.0 or a subsequent canary) include refinements to the artifact rendering pipeline and improved multilingual persona handling, driven by the volume of i18n and memory-related issues.

### 7. User Feedback Summary
Users are actively leveraging Hermes for knowledge work (reports, proposals) and complex tool use (browser automation, MCP integration). The feedback reveals a split satisfaction profile:
*   **Satisfaction:** The v1.1.3 release and the breadth of platform support (Docker, CLI, Store) are appreciated. The consolidation of 1,691 PRs is seen as a stabilizing milestone.
*   **Dissatisfaction/Pain Points:** Persistent issues with session state (tab loss, board switching), locale fidelity (Italian/Japanese/Korean), and browser automation on Windows. The "first-wins" plugin semantics (`transform_llm_output`) are also cited as a "gotcha" for plugin developers, indicating a need for better documentation or sandboxing.

### 8. Backlog Watch
These items require maintainer attention or have been open for an extended period without resolution:
*   **Issue #53181** (Poor Italian output quality): Open since June 26, 2026. Despite 4 comments and an update today, it remains unresolved, indicating a complex language model alignment issue.
*   **Issue #53210** (Memory rules not enforced): Open since June 26, 2026. Zero comments suggest it may be stagnant or lack reproducibility, but it represents a fundamental "state persistence" risk.
*   **PR #53182** (Memory sidecar context retrieval): Open since June 26, 2026. This PR introduces memory sidecar retrieval; its long open time suggests it may be blocked by dependency or architecture reviews.
*   **Issue #139641** (OSV malware preflight timeout): Open since October 16, 2026. A performance/UX bug where a 10-12s timeout is paid every spawn if the OSV API is unreachable, with no caching. This impacts startup latency for users in restricted networks.

**Project Health Indicators:**
*   **Activity Level:** High (50 PR updates / 11 issue updates in 24h).
*   **Release Cadence:** Rapid (3 releases in recent days, including a canary).
*   **Open Issue Count:** 11 active issues, with several dating back to mid-2026.
*   **Merged PR Trend:** Consistent low monthly merge rate (3 in 24h), suggesting a healthy merge pipeline but possibly a backlog of pending changes or a focus on selective stabilization.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw Project Digest**
**Date:** 2027-01-02
**Repository:** [github.com/sipeed/picoclaw](https://github.com/sipeed/picoclaw)

### 1. Today's Overview
The PicoClaw project shows a mixed health profile on January 2nd, 2027. The day's primary activity is dominated by security and maintenance, with four Pull Requests merged in the last 24 hours. While no new features were introduced, the project successfully addressed a critical vulnerability and closed a backlog of integrations. However, the open issue queue remains stagnant, with no new issues reported in the last 24 hours, suggesting a period of maintenance rather than active development. The project is currently stable but in a "maintenance mode" state as it consolidates recent contributions.

### 2. Releases
No new releases were published today. The latest activity consists of merging Pull Requests into the main branch. Users should note that the repository is currently tracking the `main` development branch for the most recent fixes and features, as no tagged version updates were released today.

### 3. Project Progress
Four Pull Requests were merged/closed today, representing significant progress in two areas:
*   **Security Patching:** PR #3500 addressed a critical Command Injection vulnerability (CVE-2026-36045) in the execution guard tool, blocking inline-code execution exploits.
*   **Code Integration:** PR #1546 acted as a meta-PR, merging five previous open PRs (#1480, #1479, #1478, #1473, #1467) into the codebase, likely incorporating various enhancements and bug fixes related to channel stability and configuration.

### 4. Community Hot Topics
The most active discussion today centers on documentation and security.
*   **Documentation Fix (PR #3515):** A single-comment PR to fix a broken anchor link in the Docker guide. This highlights the project's focus on improving user onboarding and navigability.
*   **Security Vulnerability (PR #3500):** The CVE-2026-36045 fix is the most significant community topic, addressing a severe risk where the `exec` tool's denylist failed to protect against shell script execution (e.g., `bash -c 'id'`).

### 5. Bugs & Stability
**Critical Fix:** The most notable stability improvement is the resolution of **CVE-2026-36045** (PR #3500). This vulnerability allowed arbitrary code execution via shell interpreters, which has now been mitigated by blocking inline-code execution in the exec guard.
*   **Ranking:** Critical.
*   **Status:** Fixed in PR #3500.

### 6. Feature Requests & Roadmap Signals
Analysis of the merged PRs and open issues provides the following signals:
*   **QQ Channel Stability:** PR #1780, merged previously, introduced configurable reconnect intervals and retry counts for QQ connections. This suggests an ongoing effort to improve reliability for messaging integrations.
*   **Upcoming Focus:** With the security vulnerability addressed and documentation links fixed, the project may shift toward stabilizing the new configuration features introduced in recent merges (specifically the QQ stability parameters) before introducing major new functionalities.

### 7. User Feedback Summary
User feedback today is characterized by maintenance and security concerns:
*   **Satisfaction:** Users relying on the exec tool feel safer following the CVE fix. The documentation update in PR #3515 indicates the maintainers are attentive to "quality of life" improvements, such as fixing broken links, which improves the overall user experience.
*   **Dissatisfaction/Frustration:** The lack of new issues (0 in 24h) might indicate user fatigue or a perception that the project is in a quiet period. However, the active merging of PRs suggests the maintainers are actively working behind the scenes.

### 8. Backlog Watch
*   **Open PR #3515:** Currently open, this is a minor documentation fix. It requires a maintainer merge to close the loop on the Docker guide anchor issue.
*   **Open Issue:** There are currently no open issues reported in the last 24 hours. Maintainers should monitor the backlog for any stalled feature requests or bug reports that may have been submitted prior to this quiet period.

***GitHub Links:***
*   [PR #3500 - CVE-2026-36045 Fix](https://github.com/sipeed/picoclaw/pull/3500)
*   [PR #1546 - Merge of Previous Fixes](https://github.com/sipeed/picoclaw/pull/1546)
*   [PR #3515 - Docker Guide Fix](https://github.com/sipeed/picoclaw/pull/3515)
*   [PR #1780 - QQ Stability Enhancements](https://github.com/sipeed/picoclaw/pull/1780)

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw Project Digest
**Date:** 2027-01-02

## 1. Today's Overview
NanoClaw exhibited a day dominated by infrastructure and configuration maintenance rather than new feature development. The project recorded low issue activity (1 closed issue) and a steady stream of six pull requests merged or updated. A critical stability regression regarding stranded database journals was resolved, reflecting ongoing efforts to improve resilience for long-running container sessions. The overall health indicator suggests a project in a maintenance and hardening phase, preparing for the new year with updated dependencies and refined operational guardrails.

## 2. Releases
No new releases were published today. The latest release remains `v2026.11.0`, with the day's activity focused on refreshing the agent images to this baseline version.

## 3. Project Progress
Six pull requests were updated today, reflecting a busy integration cycle. The most significant merge was **#4264**, which fixed the "sweep" functionality to clear stranded `outbound.db-journal` files, directly addressing a session wake-up failure mode. Five other PRs focused on dependency updates and configuration hygiene: upgrading OneCLI to gateway 3.3.1 (**#4674**), refreshing agent images to new hardened snapshots (**#4817, #4820**), and fixing `.env` file handling to prevent credential staleness (**#4819**). Additionally, documentation was updated to clarify the limitations of the self-customize skill (**#4818**).

## 4. Community Hot Topics
The most discussed item was **Issue #4056**, which garnered one "thumbs up" and details a persistent bug where a host reboot leaves a stranded `outbound.db-journal` file. This renders the delivery poll readonly indefinitely until a new container spawns, highlighting a critical pain point for users relying on persistent outbound data across restarts. On the PR front, **#4819** ("read and write .env with the shared helpers") was active, fixing a disagreement between the setup script and host `.env` reader that caused Photon credentials to become stale.

## 5. Bugs & Stability
**Critical:** Issue #4056 remains the primary stability concern. It reports that if a host goes down during a container write to `outbound.db`, the resulting `.journal` file is never recovered. The host's readonly delivery poll subsequently fails with `SQLITE_READONLY` errors on every tick, effectively breaking the service until manual intervention or a new container start.

**Resolved:** PR #4264 successfully resolves this class of bug by introducing a mechanism for the sweep operation to clear stranded journals, allowing sessions killed mid-write to wake again rather than staying stuck.

## 6. Feature Requests & Roadmap Signals
No new feature requests or roadmap signals were identified in the today's data. The activity today was predominantly bug fixes and dependency bumps. The upgrade of OneCLI to version 3.3.1 in PR #4674 signals a roadmap trend toward adopting the latest third-party tooling and security patches, though no user-requested "new feature" PRs were merged today.

## 7. User Feedback Summary
User feedback, as evidenced by the open issues and PRs, centers on reliability and configuration robustness. The primary dissatisfaction is the "stranded journal" bug (#4056), which causes indefinite readonly mode after host crashes, frustrating users who expect persistent sessions. Conversely, there is appreciation for the maintenance work, specifically the `.env` handling fix (#4819), which resolves a specific but annoying credential management issue where stale Photon credentials were retained due to parser/writer mismatches.

## 8. Backlog Watch
**#4056** (Created 2026-10-08, Updated 2027-01-01): This is the most critical backlog item. Despite being open for over two months, it represents a fundamental data integrity risk. It requires a maintainer to verify the fix from PR #4264 covers the "host reboot" scenario or if additional logic is needed for recovery without a new container spawn.

**#4674** (Created 2026-12-13, Updated 2027-01-01): This PR upgrades a core dependency (OneCLI) and has been open for roughly three weeks. It requires maintainer review to ensure the upgrade path for existing installs is stable and that no breaking changes were introduced to the agent configuration.

**#4818** (Created 2027-01-01, Updated 2027-01-01): A very recent documentation PR that corrects the self-customize skill's promises. It is currently awaiting maintainer merging or closure to prevent agent confusion.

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

### 1. Today's Overview
On 2027-01-02, the LobsterAI project shows moderate daily activity with 4 issues and 2 pull requests updated in the last 24 hours. The issue queue is currently balanced, with 3 active/open issues and 1 closed. No new releases were published today. The active development focus is on infrastructure hardening (Rust sidecars) and MCP (Model Context Protocol) connector expansion, indicating a maturing platform shifting from rapid feature addition to stability and ecosystem integration.

### 2. Releases
No new releases were published today (2027-01-02). The project remains on its current release cycle without a tagged version update.

### 3. Project Progress
Two pull requests were active today. **PR #3645** ("feat(rust): add hardened rust sidecars, perf baseline, and main-thread stall fixes") represents significant infrastructure work, introducing a 4-crate Rust workspace and hardened IPC protocol to improve reliability and performance. **PR #3647** adds an "Atomic Mail" MCP connector for agent inbox search and replies, expanding the productivity toolset. No PRs were merged or closed today, meaning the code changes are under review or awaiting integration.

### 4. Community Hot Topics
The most discussed issue is **#3648** [OPEN] [申诉] LobsterAI 账号被封禁, with 1 comment and 0 reactions. This appeal highlights user concerns around account governance and false-positive bans, specifically regarding a device (1555***2187) flagged on 2027-01-01. The user provided a detailed corrective action plan, reflecting a need for clearer communication and appeal processes. Another high-engagement thread is **#3646** [Feature] MCP 市场：能否收录 OmniGet, which has 1 comment. The author (also the OmniGet project author) requests official inclusion of their download manager within the LobsterAI MCP Market, signaling a demand for broader tool compatibility and a "one-stop-shop" approach for agents handling media and file tasks.

### 5. Bugs & Stability
No critical bugs or crashes were reported in the 24-hour window. The closed issue **#3649** [CLOSED] concerns a cancelled appeal regarding incorrect account UID/phone number submission, which was resolved by redirecting to the active appeal **#3650**. There are no open bug reports or stability regressions flagged today, suggesting the current build is stable.

### 6. Feature Requests & Roadmap Signals
Feature requests center on **MCP Market expansion** and **account recovery**. **#3646** explicitly asks for OmniGet integration, pointing to a user desire for native file and download management within the agent ecosystem. Concurrently, the pair of appeals **#3648** and **#3650** reveal a recurring pain point regarding account bans and the appeal process. These signals suggest the roadmap may prioritize MCP ecosystem growth and improvements to user rights/account management in upcoming releases.

### 7. User Feedback Summary
User feedback today is mixed but constructive. The appeal issues indicate a segment of users feel their accounts were unfairly restricted and are seeking transparent resolution channels. Meanwhile, the feature request for OmniGet integration suggests a highly technical user base eager for deeper customization and tool interoperability. There is a clear divide between users focused on compliance and recovery versus those focused on extending the agent's capabilities via third-party tools.

### 8. Backlog Watch
**PR #3645** is the primary backlog item needing maintainer attention. Created on 2026-12-31 and updated today (2027-01-02), it introduces significant Rust-sidecar changes. Despite being open for a short window, the complexity of "hardened IPC protocol" and "perf baseline" changes requires careful review to avoid introducing regressions. Additionally, **Issue #3650** [OPEN] regarding account unbanning (uid 217407) has been open since 2026-12-29 with no resolution, marking it as a long-standing user grievance requiring maintainer prioritization.

---
*Data snapshot for LobsterAI (netease-youdao/LobsterAI) as of 2027-01-02. All analysis based on GitHub activity.*

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis Project Digest
**Generated:** 2027-01-02

## 1. Today's Overview
Moltis exhibited minimal activity on 2027-01-02, with exactly one issue and one PR updated in the last 24 hours. The project remains in a stable state with no new releases published. The single active issue (#1435) proposes a cutting-edge bare-metal KVM microVM sandbox backend, while the merged PR (#1434) introduces Lumen as an optional agent harness. Overall, activity is low but focused on foundational infrastructure and agent framework expansion.

## 2. Releases
No new releases were published today. The latest release data shows no entries since the project's inception or latest tagging. Given the recent activity centered on sandboxing and harness integration, a minor version bump may be anticipated if the proposed ChronoVM sandbox backend progresses beyond the proposal stage.

## 3. Project Progress
The most significant progress today was the merging of **PR #1434**, which adds **Lumen** as an opt-in harness for Moltis. Lumen is implemented as the shared agent harness from Moonkit #18, leveraging Moonkit's model contracts, catalog, and setup helpers. Moltis can be built with `moltis-gateway/moonkit-runner` to opt into Lumen for eligible streams, enabling callback-free agent interactions. This marks a key integration point for expanding Moltis' agent orchestration capabilities.

## 4. Community Hot Topics
The community's attention today centered on **Issue #1435**, which proposes a pure-Rust `ChronoVMSandboxBackend` for running Moltis agent commands and code execution within hardware-isolated Linux 6.12 KVM microVMs on bare-metal AMD EPYC Zen 5 systems. The proposal targets sub-35 ms Merkle copy-on-write operations for pure Rust, rustls-tls integration. With zero comments and no upvotes yet, the underlying need is for secure, isolated execution environments for agent code. The PR #1434 for Lumen integration also appears in the latest activity, indicating ongoing work to expand harness options.

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported in the last 24 hours. The closed PR #1434 suggests stability-focused work merged into the codebase, though no specific bug fixes were logged today. The project appears stable with no critical stability issues emerging in the recent activity window.

## 6. Feature Requests & Roadmap Signals
The primary roadmap signal today is **Issue #1435**'s proposal for a bare-metal KVM microVM sandbox. This represents a significant feature request for hardware-isolated execution of agent commands. The integration of Lumen via PR #1434 also signals a roadmap direction toward modular agent harnesses and callback-free stream processing. Both items suggest Moltis is evolving toward more secure, flexible agent execution frameworks.

## 7. User Feedback Summary
User feedback today is sparse but revealing. The Lumen harness integration (PR #1434) indicates demand for expanded agent framework options and Moonkit ecosystem integration. The ChronoVM sandbox proposal (Issue #1435) highlights a need for hardware-isolated, secure code execution capabilities—likely driven by users requiring strict sandboxing for agent commands. No explicit satisfaction or dissatisfaction signals are present in the zero-comment issues, suggesting either early-stage exploration or a quiet user base.

## 8. Backlog Watch
**Issue #1435** (created and updated 2027-01-01) requires maintainer attention as the sole open item. Despite zero comments, the proposal for a pure-Rust ChronoVM sandbox backend is a significant architectural contribution that needs evaluation. **PR #1434** is already merged, so no backlog action is needed there. The project's backlog currently contains only this one active issue, which, if approved, could substantially impact Moltis' security and execution model.

---

*Data source: GitHub repository moltis-org/moltis, captured 2027-01-02. Activity reflects last 24-hour window.*

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

Here is the CoPaw project digest for 2027-01-02.

### 1. Today's Overview
As of 2027-01-02, the QwenPaw project shows steady but focused activity. The development team merged one closed PR and has 10 open PRs targeting immediate bug fixes and performance improvements. Critically, 5 new issues were opened in the last 24 hours, indicating an active user base encountering fresh challenges. The project health appears robust, with a clear focus on stabilizing the console interface and CLI workflows, though the high volume of recent bug reports suggests a need for quality assurance attention following the v2.3.1.post1 release.

### 2. Releases
No new releases were published today. The latest version remains **v2.3.1.post1** (released 2026-12-25). Since this is a patch release, no breaking changes or migration notes are required for this version. Users are advised to monitor the release channel for the next major update, which will likely incorporate the numerous bug fixes currently in the pipeline.

### 3. Project Progress
Today’s merged/closed activity centered on critical infrastructure and CLI reliability. The most significant closure is **PR #9605**, which fixes a bug where `qwenpaw cron update` would silently drop `--repeat-count`, causing scheduled jobs to repeat indefinitely. Additionally, **PR #9607** was opened to validate repeat limits during cron updates, preventing the exact issue addressed in the closed PR. On the frontend, **PR #9606** stabilizes the custom tool renderer component references to prevent random re-renders, directly addressing user interface stability.

### 4. Community Hot Topics
The most discussed issue is **#9604** ([Bug]: QwenPaw 前端 bug：question_modal 输入时编辑框随机失焦), with 2 comments. This report highlights a frustrating frontend bug where the text input box randomly loses focus during continuous typing, forcing users to re-click the field. Closely related is **#9606** ([Fix]: stabilize custom tool renderer component references), which is the proposed solution for the same underlying rendering instability. Another high-interest topic is **#9600** ([Bug]: cron update silently drops --repeat-count), which has 2 comments and concerns scheduling reliability.

### 5. Bugs & Stability
Five bugs were reported today, ranked by severity:
1.  **#9600**: Cron update dropping `--repeat-count` (Moderate/High) – Fix PR #9605/#9607 exist.
2.  **#9604**: `question_modal` input focus loss (High) – Fix PR #9606 in review.
3.  **#9602**: `recall_history` cross-session retrieval failure (High) – No fix PR yet; affects single-agent workflows with 600+ sessions.
4.  **#9598**: Console web UI random auto-refresh (Moderate) – No fix PR yet; disrupts reading and typing.
5.  **#9527**: Feature request for ephemeral agent teams (Low/Enhancement) – Long-term roadmap signal.

### 6. Feature Requests & Roadmap Signals
The most significant roadmap signal is **#9527** ([Feature]: Support Task- and Phase-Driven Ephemeral Agent Teams). This request asks the project to move beyond static organizational charts, allowing agent teams to assemble on-demand for specific tasks and dissolve afterward. This represents a shift toward dynamic, task-oriented AI collaboration rather than fixed role-based governance. If implemented, this could be a flagship feature for a future v3.0 release.

### 7. User Feedback Summary
Users are experiencing two primary pain points. First, **frontend stability**: the `question_modal` focus loss and random page refreshes (#9598, #9604) are disrupting the core user workflow, particularly during questionnaire input or long typing sessions. Second, **scheduling reliability**: the cron job bug (#9600) has caused users to lose track of job intentions, creating "zombie" scheduled tasks that repeat without end. Despite these issues, the community remains engaged, as evidenced by the 11 PRs opened in the last two days, suggesting a strong desire to polish the v2.3.x series.

### 8. Backlog Watch
**PR #8770** (fix runtime: reject chats until background startup completes) is the oldest open PR in the backlog, having been created on 2026-11-16 and updated as recently as 2027-01-01. This PR addresses a critical race condition where submitted chats would hang silently during initial server startup. Despite being open for over a month, it has not been merged, making it a high-priority item for maintainer attention to prevent user-facing stalls.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest - 2027-01-02

## 1. Today's Overview
ZeroClaw entered 2027 with robust community activity, recording 13 issues and 50 PRs updated in the last 24 hours. The project demonstrates healthy momentum with a mixed health of active bug fixes and feature implementations. Critical infrastructure work dominates the pipeline, particularly around provider adaptability and channel reliability, while the web dashboard continues to receive focused polish on localization and session management. The high volume of PR merges (4 closed today) indicates an active development cycle preparing for the v0.9.x series.

## 2. Releases
No new releases were published today. The latest state remains on the master branch reflecting ongoing development toward the next stable version. Users should expect the upcoming v0.9.2 release to feature model-switching capabilities and enhanced session management, based on recent accepted PRs.

## 3. Project Progress
Four PRs were merged/closed today, focusing on web dashboard stability and infrastructure refinements:
- **#13951**: Restored 11 missing English strings for alias rename/delete and SOP trigger tooltip, fixing raw translation key display.
- **#13949**: Fixed ComboBox focus regression where selecting an option returned focus to the input after closing.
- **#13925**: Disabled prefixed backdrop blur on editable form panels to prevent CSS stacking context issues.
- **#13958**: Updated gateway cron job creation to honor the `"enabled": false` flag atomically.

## 4. Community Hot Topics
The most discussed issue is **#11204** (9 comments, priority:p1, risk:high) regarding OpenRouter spend tracking showing $0.00 and all tokens classified as "free tok" after ~90 requests/2.1M tokens. This represents a critical observability/cost-tracking failure. The second most active is **#13910** (Open ACP terminal/events distinction, risk:high) with coordination requirements for merge ordering. On the PR side, **#13901** stands out as a massive consolidation effort removing 291 ineffective tests and stabilizing workspace fixtures—a significant quality initiative.

## 5. Bugs & Stability
**Critical**: Issue **#11204** (OpenRouter cost $0.00) is the most severe active bug, degrading the core billing observability feature. Risk:high, status:accepted. A fix PR does not yet exist, but the issue has garnered attention with 9 comments.

**High Risk**: 
- **#13910**: ACP terminal/events distinguish fix (risk:high, size:XL) — coordination complexity.
- **#13562**: Link-enricher DNS pinning fix (risk:high) — security-domain concern.

**Medium Risk**: 
- **#13830**: Dashboard Sessions tab refresh after channel turns (S3).
- **#13946**: Web chat session picker hiding channel-backed sessions (Telegram, Slack).
- **#9661**: Gmail Push notification acknowledgment of dropped messages.

## 6. Feature Requests & Roadmap Signals
Key feature trajectories observed:
- **Model switching**: Issue **#13258** ("Switch agent models and update live settings on V4") was recently merged into master, enabling runtime model changes without daemon restarts.
- **Streaming defaults**: Issue **#10166** seeks to change default `stream_mode` from `off` to `partial` for progressive channel replies.
- **Session scoping**: Issue **#10405** tracks implementation of session-scoped prompt attachments (#9998), spanning ACP sessions, prompt mutation tools, and lifecycle cleanup.
- **Localization**: Issue **#8584** aims to move web dashboard localization into the Fluent flow, replacing the standalone TypeScript dictionary.

## 7. User Feedback Summary
Users are reporting two distinct pain clusters:
1. **Cost visibility**: The OpenRouter billing bug (#11204) leaves users unable to track expenses, classifying substantial token usage as "free tok"—a fundamental observability failure.
2. **Session continuity**: Dashboard session stagnation (#13830, #13946) where channel- or CLI-initiated turns do not refresh the UI, breaking the feedback loop for non-web chat workflows.
3. **Testing fatigue**: The massive test consolidation in #13901 suggests community frustration with redundant, flaky test suites that inflate CI times.

## 8. Backlog Watch
**Needing Maintainer Attention**:
- **#11204** (OpenRouter cost): 9 comments, high risk, no assigned owner action yet—this is the top priority for resolution.
- **#13910** (ACP events): Updated today (2027-01-02), requires merge order coordination with #13907.
- **#8584** (web localization): 5 comments, moved to icebox; awaits Fluent flow integration decisions.
- **#13488** (cron refactor): XL size, security/domain concerns, created 2026-12-18; significant architectural change needing review.

**Stale/PR Factory Risks**:
- **#13901** (test consolidation): Despite high activity, undefined comment count suggests rapid, possibly uncoordinated activity. Maintainers should verify fixture stability.

**Data Points**:
- Open issues: 13 (10 active/13 updated today)
- Open PRs: 46 (5 merged/closed today)
- New releases: 0

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*