# OpenClaw Ecosystem Digest 2026-12-05

> Issues: 130 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-05 07:15 UTC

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
**Generated on:** 2026-12-05

#### 1. Today's Overview
OpenClaw remains in an active development phase with 130 issues and 500 PRs updated in the last 24 hours. The project shows high velocity, merging 319 PRs and opening 181 new ones. While the volume of activity is robust, the issue queue is dominated by stability bugs and update blockers, particularly surrounding database integrity and plugin management. The "clawsweeper" label continues to be the primary triage category for both bugs and feature work.

#### 2. Releases
Two new releases were published:
*   **v2026.12.3:** Focuses on plugin install safety, preventing plugins from loading after interrupted installs until capabilities are approved, and refining messaging access rules for WhatsApp and Matrix.
*   **v2026.12.6-beta.1:** A beta release introducing session sharing capabilities, allowing users to invite others to read, suggest, or send within individual session limits, manageable via the Control UI or iPhone.

#### 3. Project Progress
In the last 24 hours, **319 PRs were merged/closed**. Key advancements include:
*   **Session Management:** PR #212971 closes the issue of databases not being marked clean after an orderly restart, ensuring the next process can read the clean-close seal.
*   **Plugin & OAuth Fixes:** PR #212877 allows plugins to discover and call only their own OAuth MCP tools, and PR #212790 fixes WebRTC Talk offer failures after the OpenAI plugin reload.
*   **Memory & Database:** PR #212957 stops memory backfill rollback from duplicating session corpus data, and PR #212902 ensures older chat history remains available to memory backfill after Dreaming runs.
*   **Control UI:** PR #212974 fixes the issue of inline app cards and their input being lost when chat history arrives.

#### 4. Community Hot Topics
The most discussed issues today reflect user frustration with update stability and model handling:
*   **Issue #204775 (111 comments):** The design issue tracking the "Update" path on `main`. It details what has landed, how updates work, and what remains, serving as the central roadmap for the update mechanism.
*   **Issue #211859 (4 comments):** A critical bug where updating from 2026.12.1 to 2026.12.2 on a Raspberry Pi 5 results in an automatic rollback after a 20-minute trial timeout.
*   **PR #212934 (0 comments):** Closed today to detect pending Codex waits after a Gateway restart, preventing QA from recording stale "still running" states.
*   **Issue #205456 (19 comments):** Reports that `openclaw doctor` marks root `MEMORY.md` and `USER.md` as untrusted after the 2026.11.10 upgrade, excluding them from automatic context.

#### 5. Bugs & Stability
A significant number of stability bugs were reported or closed today, many related to the "clawsweeper" and "queueable-fix" workflows:
*   **Critical Crash Loops:** Issue #181432 (17 comments) details excessive baseline RSS memory (~1.9 GB) and SQLite transaction timeouts on Linux ARM64 since 2026.10.5.
*   **Update Blockers:** Issue #205202 (10 comments) describes a blocked update from 2026.11.9 to 2026.11.10 due to a "cannot read legacy session store" error.
*   **Recent Crashes:** Issue #212972 (1 comment) warns of a silent SQLite write-admission queue wedge in `2026.12.1` that can lock up for 25-30s after Gateway startup while `/readyz` remains green.
*   **Fixes Exist:** Several high-impact bugs have corresponding PRs, such as #212800 (reusing custom providers on rerun) and #212790 (fixing WebRTC after OpenAI plugin reload).

#### 6. Feature Requests & Roadmap Signals
Feature requests focus on interoperability and user control:
*   **Session Referencing:** PR #211981 (and related issue #211979) implements the ability to reference another session by dropping it into the chat draft, closing the loop on user requests for cross-session context.
*   **Model & Plugin Discovery:** PR #212969 addresses auto-reply running chat bash in the session's sandbox when required. PR #212854 applies tool policies to Discord voice conversations, improving identity supply for spoken requests.
*   **Roadmap Prediction:** Given the focus on "plugin install safety" and "session sharing" in the beta release, future stable releases are likely to emphasize refined permission boundaries and cross-session orchestration.

#### 7. User Feedback Summary
Users are experiencing a mix of power and friction:
*   **Satisfaction:** The new session sharing feature in the beta (v2026.12.6-beta.1) is well-received as a method for controlled collaboration.
*   **Dissatisfaction:** A recurring pain point is the "roll-back" behavior during updates (e.g., Raspberry Pi 5 in #211859) and the perpetual memory/doctor loops that require manual intervention. The complexity of managing legacy OAuth setups and plugin databases also remains a significant source of friction for self-hosted users.

#### 8. Backlog Watch
Several important items require maintainer attention and have not seen recent activity or resolution:
*   **Issue #204775:** The massive design issue for update paths has 111 comments and is actively discussed but lacks a definitive "plan" resolution as of the latest update.
*   **Issue #205456:** The memory provenance untrusting bug affects the core agent context and has remained open with 19 comments since Nov 25.
*   **PR #211434:** A fix to let operators move saved automations to a model's new runtime has been open since Dec 3 with no maintainer look status update, despite being labeled as ready for review.
*   **Issue #181662:** The "npm update keeps Gateway stopped ~19 min" bug from Oct 23 still appears in the latest activity log, indicating a persistent update friction point.

---

## Cross-Ecosystem Comparison

**AI Agent & Personal AI Assistant Open-Source Ecosystem Analysis**

### 1. Ecosystem Overview
The personal AI assistant and agent open-source ecosystem in early December 2026 is characterized by a bifurcated development landscape. On one side, core infrastructure projects like OpenClaw and ZeroClaw exhibit high-velocity, "release-train" dynamics with hundreds of daily changes focused on stability, plugin management, and cross-platform integration. On the other, specialized or framework projects like NanoBot, Hermes Agent, and CoPaw prioritize feature polish, UI/UX refinement, and provider expansion. A significant portion of activity is currently dedicated to resolving regression bugs and migration kinks following recent architectural shifts (e.g., OpenClaw-to-DSH migration in LobsterAI, transcript store changes in CoPaw). While no project is dormant, the community is actively balancing the delivery of new capabilities (session sharing, multimodal support, cross-platform sync) against the need for rock-solid reliability in core agent runtimes.

### 2. Activity Comparison

| Project | Issues Open (Δ) | PRs Merged/CLOSED (24h) | Release Status | Health Score* |
| :--- | :---: | :---: | :--- | :---: |
| **OpenClaw** | 130 (High) | 319 | 2 releases (v2026.12.3, beta) | ⭐⭐⭐⭐⭐ (Active/Volatile) |
| **NanoBot** | 4 (Low) | 31 | None (Pending) | ⭐⭐⭐⭐ (Polishing) |
| **Hermes Agent** | 1 (Low) | 24 | 1 canary (v0.23.6) | ⭐⭐⭐⭐ (Rapid Iteration) |
| **PicoClaw** | 2 (Low) | 7 | None (v0.3.1) | ⭐⭐⭐ (Stabilizing) |
| **NanoClaw** | 4 (Moderate) | 0 (Merged) | None (v2.4.0) | ⭐⭐⭐ (Infrastructure Focus) |
| **LobsterAI** | 0 (Stable) | 12 | None | ⭐⭐⭐⭐ (Mature Refine) |
| **CoPaw** | 8 (High) | 28 | Pre-release (2.3.1b2) | ⭐⭐⭐⚠️ (Buggy Pre-release) |
| **ZeroClaw** | 1 (Low) | 50 | v0.8.6 (Stable) | ⭐⭐⭐⭐ (Merge-Queue) |
| **NanoClaw / PicoClaw / ZeptoClaw / IronClaw / NullClaw / Moltis** | Minimal | Minimal | N/A | ⭐⭐ (Low Activity) |

*Health Score is a qualitative assessment based on issue/PR velocity, release cadence, and bug frequency.

### 3. OpenClaw's Position
OpenClaw dominates the ecosystem as the primary reference implementation and core engine, processing over 300 PRs daily—far exceeding the activity of all other projects combined. Its technical approach is distinguished by a heavy focus on **database integrity, plugin OAuth scoping, and session state management** (e.g., preventing duplicate memory backfill, marking databases "clean" after restart). While peers like NanoBot and Hermes focus on UI polish or specific provider integrations, OpenClaw operates as a sprawling platform managing legacy migration paths and complex plugin ecosystems. Its community size is the largest by orders of magnitude, but this velocity brings significant friction; users frequently report "update blockers" and "roll-back" behaviors (e.g., Raspberry Pi 5 issues), positioning OpenClaw as a high-power-but-high-friction choice compared to the more streamlined, feature-focused alternatives.

### 4. Shared Technical Focus Areas
Several critical requirements are emerging across the ecosystem:
*   **Session & State Management:** OpenClaw (DB clean-close seals), NanoClaw (container memory leaks/7GB bloat), CoPaw (transcript bloat/30x storage increase), and LobsterAI (session resumption/queued input) all prioritize the reliable lifecycle of agent sessions and memory.
*   **Plugin & Provider Integration:** OpenClaw (OAuth tool discovery), PicoClaw (AI/ML API/provider compatibility), ZeroClaw (Lark/Feishu support), and Hermes Agent (OmniDimension voice) indicate a universal demand for broader model access and plugin extensibility.
*   **Cross-Platform & Remote Stability:** LobsterAI (mobile cloud sync), ZeroClaw (desktop kernel upgrades), and NanoClaw (Telegram UI layers) are investing in bringing agent capabilities to diverse devices and remote execution contexts.

### 5. Differentiation Analysis
*   **Feature Focus:** The ecosystem splits between **Infrastructure/Stability** (OpenClaw, ZeroClaw, NanoClaw) and **Usability/Feature** (NanoBot, Hermes Agent, CoPaw). OpenClaw and ZeroClaw are architected for deep customization and complex workflow orchestration, often at the cost of immediate usability. In contrast, NanoBot and Hermes Agent focus on refining the "last mile" experience—WebUI polish, desktop interfaces, and model catalog expansion.
*   **Target Users:** OpenClaw and CoPaw cater to power users and self-hosters willing to navigate complex configuration and migration paths for maximum control. ZeroClaw targets developers building Discord-integrated agents. NanoBot and PicoClaw appeal to users seeking a balance of modern features and accessibility, while Hermes Agent serves users looking for a rapidly evolving, canary-grade communications hub.
*   **Technical Architecture:** OpenClaw employs a monorepo-style "claw" architecture managing database sessions and plugin gates. ZeroClaw emphasizes RPC architecture and channel binding. NanoClaw and PicoClaw utilize more modular provider and model integration layers. Hermes Agent and CoPaw leverage plugin-marketplace models with a focus on desktop/web application interfaces.

### 6. Community Momentum & Maturity
*   **Rapidly Iterating:** OpenClaw (high velocity, daily releases), ZeroClaw (sprint-style merge windows of 50 PRs), and Hermes Agent (canary builds) are in aggressive development cycles, iterating quickly on new features and bug fixes.
*   **Stabilizing:** NanoBot, LobsterAI, and PicoClaw are in a phase of consolidation, focusing on bug fixes, performance optimization (e.g., stuttering fixes, memory limits), and refining existing features rather than introducing breaking changes.
*   **Mature/Stable:** LobsterAI shows the highest signal of maturity with zero open issues and a stable release history, indicating a project that has passed the "explosive growth" phase and is now focused on reliability.

### 7. Trend Signals
*   **The "Update Friction" Problem:** A recurring theme across OpenClaw, CoPaw, and NanoClaw is the pain of upgrading. Database bloat (CoPaw), legacy session store errors (OpenClaw), and container memory leaks (NanoClaw) are primary blockers for users. This signals a need for "zero-downtime" migration strategies and better backward compatibility layers.
*   **Multimodal & Cross-Platform Push:** There is significant investment in bringing agents beyond text—specifically inline image processing (NanoBot/PicoClaw), voice calling (Hermes Agent/ZeroClaw), and mobile/cloud sync (LobsterAI). This reflects a market shift toward agents as multimodal controllers rather than just chat interfaces.
*   **Security & Boundary Setting:** Requests for "secret boundaries" (NanoBot) and credential privacy indicate a maturing user base that demands agents be powerful yet safe, particularly regarding API key management and data leakage in shared environments.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot Project Digest
**Date:** 2026-12-05

### 1. Today's Overview
Nanobot shows robust development momentum with 31 PRs merged or closed in the last 24 hours, indicating a focused sprint cycle. The project is in an active state with 4 issues updated recently, though only 2 remain open and active. A notable trend today is the heavy focus on WebUI refinements and gateway stability, with several bug fixes addressing user experience and performance. While no new releases were published, the volume of merged code suggests a pending release cycle. Overall project health appears strong, maintainers are responsive, and the codebase is being actively polished ahead of potential year-end milestones.

🔗 [GitHub Overview](https://github.com/HKUDS/nanobot)

### 2. Releases
No new releases were published today. The latest activity consists of internal merges and bug fixes. Given the 31 PRs merged in the last day, a new versioned release is likely in the pipeline once the current batch of fixes and features stabilizes.

🔗 [Releases Page](https://github.com/HKUDS/nanobot/releases)

### 3. Project Progress
Today’s merged PRs (28 closed) spanning multiple subsystems:
*   **WebUI Polish:** Significant effort was devoted to the frontend, including improved search accessibility, unified feedback mechanisms, and performance accelerations in rendering and streaming ([#6982](https://github.com/HKUDS/nanobot/pull/6982), [#6989](https://github.com/HKUDS/nanobot/pull/6989)).
*   **Gateway & CLI Stability:** Fixes were merged to improve gateway lifecycle management and CLI interrupt handling, specifically preventing accidental process group signaling during stops ([#6981](https://github.com/HKUDS/nanobot/pull/6981), [#6985](https://github.com/HKUDS/nanobot/pull/6985)).
*   **Tool & Skill Integration:** PRs addressed skill discovery from user/project directories and symlinked skill support in restricted projects ([#6821](https://github.com/HKUDS/nanobot/pull/6821), [#6990](https://github.com/HKUDS/nanobot/pull/6990)).
*   **Provider Expansion:** The MiniMax-M4 model was added to the built-in catalog, closing a community request ([#6983](https://github.com/HKUDS/nanobot/pull/6983), [#6971](https://github.com/HKUDS/nanobot/pull/6971)).

### 4. Community Hot Topics
The most discussed items today revolve around WebUI usability and model catalog expansion:
*   **WebUI Reply Preview** ([#6988](https://github.com/HKUDS/nanobot/pull/6988)): A new feature allowing users to preview the beginning of a task's reply in browser notifications. High community interest in reducing context-switching.
*   **MiniMax-M4 Catalog Entry** ([#6971](https://github.com/HKUDS/nanobot/pull/6971) / [#6983](https://github.com/HKUDS/nanobot/pull/6983)): Request from the MiniMax team to add their latest high-context model. Accepted and merged rapidly.
*   **README Streamlining** ([#6993](https://github.com/HKUDS/nanobot/pull/6993)): Ongoing effort to improve the first-time visitor experience by removing redundant sections and clarifying the quick-start flow.

### 5. Bugs & Stability
Bug fixes dominated today's activity, with several addressing quality-of-life and stability issues:
*   **Tool Argument Loops** ([#6969](https://github.com/HKUDS/nanobot/issues/6969)): Closed. Models retrying identical calls after tool argument-validation errors, causing timeout loops. Fixed in PR #2475 (config patterns) and other recent stabilizations.
*   **WebUI Selection Bugs** ([#6958](https://github.com/HKUDS/nanobot/pull/6958), [#6952](https://github.com/HKUDS/nanobot/pull/6952)): Fixes preventing accidental text selection in token usage charts and hiding session titles during switcher interaction.
*   **Gateway Signaling** ([#6981](https://github.com/HKUDS/nanobot/pull/6981)): Fix preventing `gateway stop` from signaling unrelated processes when running in the foreground.

### 6. Feature Requests & Roadmap Signals
Several user-requested features saw movement today:
*   **Inline Image Processing Toggles** ([#6833](https://github.com/HKUDS/nanobot/issues/6833)): An open P1 enhancement requesting configurable toggles, format selection, and caching for inline image processing to address CPU bottlenecks. This remains a key roadmap signal for multimodal workflows.
*   **Secret Boundary** ([#6992](https://github.com/HKUDS/nanobot/issues/6992)): Open feature requesting a "use-credential-without-read" boundary, preventing agents from accessing raw credential values. A complex security/UX need.
*   **A2A Protocol Channel** ([#1368](https://github.com/HKUDS/nanobot/pull/1368)): Open feature to expose nanobot as an A2A v0.3 server channel, indicating interest in standardized agent communication protocols.

### 7. User Feedback Summary
User feedback today highlights two distinct pain points:
*   **Multimodal Frustration:** Users reporting severe local CPU bottlenecks when handling multi-turn agentic conversations with inline images, specifically due to a lack of configurability and caching in the image processing pipeline ([#6833](https://github.com/HKUDS/nanobot/issues/6833)).
*   **Credential Exposure:** A request for "secret boundaries" where agents can utilize credentials (e.g., API keys) without being able to read or dump their values, addressing security concerns in file/env exposure ([#6992](https://github.com/HKUDS/nanobot/issues/6992)).
*   **Usability:** General satisfaction with the recent WebUI performance and accessibility improvements, with users noting the reduced friction in navigation and search.

### 8. Backlog Watch
*   **#6833** ([OPEN] Inline Image Processing): Created on 2026-11-29. 4 comments. A high-priority (p1) enhancement addressing core multimodal performance. Lacks maintainer comment activity but is technically significant.
*   **#6992** ([OPEN] Secret Boundary): Created on 2026-12-04. 1 comment. New issue regarding credential privacy; requires design discussion.
*   **#1368** ([OPEN] A2A Protocol): Created on 2026-03-01. No comments recently. A long-standing feature request for standardized agent-to-agent communication; maintainer attention may be needed to advance the design.
*   **#2475** (Closed): Merged recently, but was a long-standing config request for exec allow/deny patterns by user, indicating maintainers are addressing legacy backlog items.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent Project Digest
**Date:** 2026-12-05

### Today's Overview
Hermes Agent entered December 5, 2026, with a bustling development pace, recording 1 issue update and 50 new pull requests in the last 24 hours. The project remains in an active state with 1 open issue and a robust merge queue of 24 closed PRs. A single canary release (v0.23.6+canary.20261204T064749Z) was published on December 4, indicating a rapid iteration cycle typical of a canary build channel. The volume of PRs suggests the team is actively addressing both immediate UI/UX polish and underlying infrastructure stability ahead of the next stable release.

### Releases
*   **New Release:** canary.20261204T064749Z-v0.23.6 (Released December 4, 2026)
*   **Version:** Hermes Agent v0.23.6+canary.20261204T064749Z
*   **Details:** This canary build represents the bleeding edge of development. As a canary release, it typically includes the latest features and bug fixes that are not yet suitable for the stable channel. No explicit migration notes or breaking changes are detailed in the release header, but the associated PR activity (detailed below) suggests a focus on desktop polish and plugin catalog enhancements.

### Project Progress
The project merged or closed 24 pull requests in the last 24 hours, reflecting a high throughput of development. Key areas of progress include:
*   **Desktop Polish:** Several PRs (#164473, #164471, #164469) focused on resolving layout overlaps and scaling issues within the Hermes Desktop interface, specifically targeting the "Portal" composer and Library sections.
*   **Plugin Catalog Expansion:** Features like #164084 (OmniDimension voice AI) and #163708 (Poptin email marketing) were merged, adding significant capabilities in voice telephony and email automation.
*   **Infrastructure & Tooling:** Fixes such as #164412 (zombie background processes) and #164462 (code execution directory handling) improved the reliability and stability of the agent's backend operations.

### Community Hot Topics
The most active discussions today center on desktop UI refinements and plugin integrations.
*   **#164474 (Skill Lock & Editor):** This PR is the most commented-on item, addressing the visibility of skill locks and inline editors in the Hermes Market. It highlights a demand for better workflow control and file management directly within the agent's marketplace interface.
*   **#164469 (Portal Status Rows):** Directly linked to the day's only open issue (#164417), this fix ensures that Subagents and Background status bars do not clip or overlap the bottom of transcript items. It underscores user pain points regarding the "redesigned Portal" interface introduced in recent versions.
*   **#164084 (OmniDimension):** A feature request that gained traction, adding real phone call capabilities (outbound/inbound) and WhatsApp integration, signaling a push toward Hermes as a comprehensive communications hub.

### Bugs & Stability
The day's activity was dominated by bug fixes, particularly in the desktop webapp area.
*   **Critical UI Bug:** Issue #164417 reports that the "Subagents" and "Background" status bars overlap and vertically clip the bottom of the last transcript item in the redesigned Portal composer. This is a regression affecting usability.
*   **Fix Available:** PR #164469 was merged to address this specific issue (#164417/HADESK-426) by adjusting the CSS scoping and clearance rules for the Portal shell.
*   **Process Stability:** PR #164412 fixed a lingering zombie process issue where background helpers (like scratch prunes and dashboard actions) would remain as `<defunct>` processes under the main Hermes process, a stability regression that could impact long-running sessions.

### Feature Requests & Roadmap Signals
Analysis of today's PRs reveals several roadmap signals:
*   **Telecommunications:** The merge of #164084 (OmniDimension) indicates a strategic move to integrate voice calling and campaign features directly into Hermes, moving beyond text-based interactions.
*   **Plugin Ecosystem:** The continuous addition of diverse plugins (BotPhone, Poptin, Orthogonal, RentAHuman) suggests a roadmap focused on making Hermes a versatile "plugin hub" for various AI capabilities, from email marketing to telephony.
*   **Marketplace UX:** PR #164474's focus on exposing skill locks and editors suggests an upcoming focus on power-user workflows and asset management within the Hermes Market.

### User Feedback Summary
User feedback today is heavily weighted toward the **Desktop Interface** and **Plugin Discoverability**.
*   **Satisfaction:** The rapid release of canary v0.23.6 and the quick follow-up fix PR (#164469) for the overlapping status bars indicate that the maintainers are responsive to UI regressions.
*   **Dissatisfaction/Pain Points:** The recurring theme of "overlapping" and "clipping" interface elements (#164417, #164469, #164471) suggests that the recent "redesign" of the Portal/composer is still being refined. Users are also actively seeking better integration with external services, as evidenced by the interest in phone calling (OmniDimension) and email tools (Poptin).

### Backlog Watch
Several important items require maintainer attention in the backlog:
*   **#164443 (Profile Gateway Relay):** Merged today, but it addresses a critical reliability issue where scheduled jobs for profiles with non-running gateways would fail. This was a significant reliability blocker.
*   **#164436 (Codex 900K Context):** Merged today, resolving a confusion where the 900K context window option appeared duplicated or was missing for new Codex models. This improves the user experience for users leveraging long-context models.
*   **#164247 (Serve Dashboard Gateway):** Merged, which changes the default routing for `hermes serve` and dashboard chats to use the gateway relay. This is a significant architectural shift that may require user documentation updates but improves the out-of-the-box experience for gateway users.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

Here is the PicoClaw project digest for 2026-12-05.

### 1. Today's Overview
PicoClaw shows moderate daily activity with 7 PRs merged or closed and 2 new issues opened in the last 24 hours. The project appears to be in a stabilization phase, focusing on web interface reliability and provider compatibility. While no new releases were published, the volume of merged fixes suggests steady development momentum heading into the end of the year.

### 2. Releases
No new releases were published today. The latest version remains **0.3.1**, released previously.

### 3. Project Progress
Seven Pull Requests were updated today, primarily consisting of merges consolidating prior fixes and maintenance chores. Notable closed PRs include #1559 and #1560, which merged a batch of fixes from earlier in the year (PRs #1308 through #1327). Additionally, PR #2516 was closed to disable a scheduled CI sync-rebase trigger, streamlining the continuous integration pipeline.

### 4. Community Hot Topics
The most discussed items are the two newly opened issues:
*   **Issue #3475** (2 comments): Reports significant lag and stuttering when typing in web-based chat interfaces, specifically when using the Deepseek model in Chrome on a Ubuntu server. This is the most active discussion regarding user experience.
*   **Issue #3484** (1 comment): A feature request to add the AI/ML API as a named OpenAI-compatible provider, reflecting user demand for broader model aggregator support.

### 5. Bugs & Stability
The primary stability concern is **Issue #3475**, which details "Significant lag/stuttering when typing." The issue describes how each draft edit triggers a full chat page re-render, causing historical messages to repeat Markdown parsing and syntax highlighting. A corresponding fix PR, **#3476**, was opened by the same author to isolate chat draft updates from message rendering, suggesting an active resolution path.

### 6. Feature Requests & Roadmap Signals
Feature development is visible in **Issue #3484**, requesting integration with the AI/ML API provider. Furthermore, **PR #3485** adds support for the MiniMax-M4 model in the direct provider, addressing a specific technical gap where the `thinking_level` field was being dropped. These signals indicate a roadmap focused on provider expansion and refining specific model integrations.

### 7. User Feedback Summary
User feedback centers on two pain points: **performance** and **provider compatibility**. The typing lag in web interfaces (#3475) is a significant usability blocker for power users. Meanwhile, the request for AI/ML API support (#3484) highlights a desire for easier access to aggregated model marketplaces, suggesting the user base values flexibility in model selection.

### 8. Backlog Watch
**Issue #3475** and **PR #3476** warrant close attention. Although #3476 was opened to fix the lag, it is currently marked as `[stale]`, and the original issue was updated as recently as 2026-12-04. Maintainers should verify if the draft-isolation fix is sufficient or if deeper performance optimizations are required. Additionally, **PR #3483** (fixing DuckDuckGo snippet handling) and **PR #3485** (MiniMax-M4 support) are newly opened and should be reviewed for inclusion in the next release cycle.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw Project Digest**
**Generated on:** 2026-12-05
**Source:** [GitHub Repository](https://github.com/qwibitai/nanoclaw)

### 1. Today's Overview
NanoClaw shows moderate daily activity with 4 issues and 3 PRs updated in the last 24 hours, indicating an active development cycle ahead of the year's end. The project has zero new releases, suggesting the team is focused on stabilizing the v2.4.0 release and addressing critical infrastructure bugs rather than shipping major new features. The most pressing technical debt involves container memory management and OpenCode server output handling, which are currently impacting user stability. Overall, the project health is stable, with maintainers actively managing a mix of bug fixes, infrastructure updates, and community-driven feature proposals.

### 2. Releases
**No new releases were published today.**
The latest version remains v2.4.0 (commit 58f9b5c8). Given the activity in the "Latest Issues" section regarding container stability, users on the bleeding edge should ensure they are on this version or later to benefit against the reported memory leak fixes.

### 3. Project Progress
**Three PRs were updated today, but none were merged.**
*   **PR #4637:** A bug fix targeting the OpenCode server startup output buffering. This is a technical improvement aimed at reducing memory overhead and log noise.
*   **PR #4442:** A feature PR (opened Nov 17) proposing the addition of `/add-antigravity`, a skill to run agent groups on Google's Antigravity CLI and Gemini models. This remains open, suggesting a review process is underway.
*   **PR #4634:** An automated bot update refreshing the agent images to `v2026.11.0-20261204T0459`, ensuring the container base stays current.

### 4. Community Hot Topics
The most significant community dialogue centers on **Issue #4635** ("Telegram menus: one message with pages, toggles and buttons that can wake the agent"). With zero comments but high conceptual interest, this proposes a sophisticated Telegram UI layer allowing paginated messages and persistent settings—moving beyond the current one-time question or static card limitations. 
Additionally, **Issue #4632** proposes adding **QwenCloud** as a provider skill, restartating a request from August 2026. This highlights the community's desire for diverse LLM provider options beyond the current defaults.

### 5. Bugs & Stability
**Critical stability bug identified:**
*   **Issue #4633** reports a severe regression where an idle OpenCode task container grew to ~7 GB, freezing the host because the 30-minute ceiling never fired. The root cause is traced to `CONTAINER_MEMORY_LIMIT` defaulting to empty in `src/config.ts` and a shared `opencode serve` process retaining state. 
*   **Fix Status:** A fix PR exists in the pipeline—**PR #4637** specifically addresses the output buffering aspect of the OpenCode server, which is likely related to the memory retention issue.

### 6. Feature Requests & Roadmap Signals
*   **Telegram UX Evolution:** Issue #4635 signals a roadmap shift toward richer conversational interfaces on Telegram, suggesting the roadmap is moving from basic "ask/answer" flows to "persistent dashboard" style interactions.
*   **Provider Expansion:** The re-opening of Issue #4632 indicates QwenCloud integration is a waiting item for maintainers, potentially slated for a future skill cycle if maintainer capacity allows.
*   **Antigravity Integration:** PR #4442 represents a specific, requested integration for Google's Antigravity CLI, showing demand for non-standard LLM execution environments.

### 7. User Feedback Summary
Users are reporting two distinct pain points:
1.  **Resource Exhaustion:** The "idle container bloat" described in #4633 is a major friction point, causing system freezes and distrust in the tool's auto-management capabilities.
2.  **Telemetry/Output Noise:** The buffering issue in PR #4637 suggests users are frustrated with verbose, unmanaged stdout/stderr output during long-running agent tasks.

### 8. Backlog Watch
**Items requiring maintainer attention:**
*   **Issue #4633 (Bug/Stability):** This is the highest priority backlog item. Despite being opened today, the severity (host freeze) demands immediate triaging and merging of the associated fix (linked to PR #4637).
*   **Issue #4632 (Feature/Provider):** Open since Dec 4 with no maintainer response since August (per the issue text). This sits in a "needs decision" state—maintainers need to confirm the integration approach for QwenCloud.
*   **PR #4442 (Feature):** Open since Nov 17. While not "critical," the length of time without merge/closure may require a maintainer signal (accept, reject, or request changes) to unblock the contributor.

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

Here is the LobsterAI project digest for 2026-12-05.

### 1. Today's Overview
LobsterAI exhibits high development velocity today, with 12 Pull Requests merged and zero new Issues or Releases. The activity is heavily focused on backend stability, remote session management, and cloud synchronization fixes following recent architectural migrations. The project health appears stable, with no open issues or blocking bugs reported in the last 24 hours, indicating a mature phase of refinements rather than explosive feature growth.

### 2. Releases
No new releases were published today. The latest release history is currently unavailable.

### 3. Project Progress
Twelve PRs were merged today, reflecting a focused effort on refining the Desk-to-Session-Handler (DSH) and remote workflows. Key advancements include:
*   **Remote Stability:** PRs #3302 and #3301 focused on improving failure reporting and logging for security evidence checks within the remote execution layer.
*   **Telemetry Restoration:** PR #3300 successfully restored DSH IM and tool telemetry, ensuring that platform and origin data are correctly attributed after the OpenClaw-to-DSH migration.
*   **Session Management:** PRs #3293 and #3291 addressed session resumption and queued input handling, specifically preventing "ghost" sessions or stalled queues when a desktop task is stopped or completed naturally.
*   **Mobile Cloud Sync:** PR #3292 enabled the `ENABLE_MOBILE_REMOTE_AND_CLOUD_SYNC` feature flag and optimized markdown rendering for mobile devices.

### 4. Community Hot Topics
The most active items today are the 12 merged PRs, all authored by core contributors (fisherdaddy, liuzhq1986, btc69m979y-dotcom). There are no open Issues to discuss, as the issue queue is currently empty. The "hot topic" is therefore the bulk merging of these fixes, which collectively address the kinks in the recent DSH migration.

### 5. Bugs & Stability
Bug fixes dominate today's activity. The most critical stability improvements relate to the DSH migration:
*   **Failure Leakage:** PR #3302 fixes the logging of remote transport failures, ensuring that raw error strings are not leaked to users and instead publishing localized descriptions (e.g., `remoteModelConnectionInterrupted`).
*   **Context Corruption:** PR #3293 prevents the "retired history" from being re-injected into model requests when resuming migrated sessions, which was causing unnecessary multi-part summarization.
*   **Transaction Safety:** PR #3291 fixes a race condition where stopping a task and queuing a new direction could leave the SQLite session in an inconsistent state.

### 6. Feature Requests & Roadmap Signals
While no user feature requests are visible in the closed Issues (as there are zero open), the merged PRs #3292 and #3295 signal a roadmap direction toward **cross-device accessibility**.
*   **Mobile Remote:** The enablement of mobile cloud sync suggests a goal to allow users to manage and sync sessions from mobile devices, moving beyond the current desktop-centric workflow.
*   **Cloud Synchronization:** The focus on "recovering file workers" and "cloud sync from conflicting local history" (PRs #3298, #3299) indicates a roadmap priority on data persistence and cross-platform continuity.

### 7. User Feedback Summary
User feedback, as reflected in the merged PRs, centers on **reliability during task transitions**. The community appears satisfied with the recent migration to OpenClaw/DSH but is experiencing growing pains regarding session state management. The "guide not delivered" error mentioned in PR #3296 and the queue-stalling issue in #3291 are the primary pain points being addressed, suggesting users value seamless task handoffs but are sensitive to intermediate "loading" or "busy" states.

### 8. Backlog Watch
Given that there are zero open Issues and zero open PRs, there is currently no "backlog" requiring maintainer attention. All work from the last 24 hours has been cleared. Maintainers should watch for the stabilization of the mobile remote sync feature flag (#3292) and ensure the new telemetry schema (#3300) does not introduce data gaps in future monitoring dashboards.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

### CoPaw Project Digest
**Date:** 2026-12-05
**Repository:** [agentscope-ai/CoPaw](https://github.com/agentscope-ai/CoPaw)

---

#### 1. Today's Overview
The CoPaw project (QwenPaw) shows moderate daily activity with 13 issues and 28 PRs updated in the last 24 hours. The issue queue is currently dominated by bug reports and stability concerns, while PR activity indicates steady incremental improvements across providers, web grounding, and video memory modules. Despite the high PR merge rate (4 closed today), the project faces a significant backlog of user-facing bugs affecting core functionality like tool execution and model responses. The overall health assessment is **Caution Advised**: the volume of critical bugs in the latest pre-release (2.3.1b2) suggests stability may be compromised in favor of new features, and users on older versions experience transcript bloat.

#### 2. Releases
No new releases were published today. The latest pre-release remains **2.3.1b2** (beta.2), with a post-release candidate at **2.3.0.post1**. Users are advised to check migration notes regarding the new transcript store, which has caused database bloat in long-lived instances.

#### 3. Project Progress
**Merged/Closed PRs (4 items):** Today’s merged PRs focused on developer ergonomics and platform compatibility:
*   **PR #9066:** Refreshed the README console chat screenshot to the v2.3.1b3 version across all localized READMEs.
*   **PR #9074:** Updated shell integration tests to use native Windows commands, resolving test failures related to PowerShell vs. POSIX command parsing.
*   **PR #9073:** Added retry logic for stream overload errors from OpenAI-compatible gateways, improving robustness of streaming responses.
*   **PR #9067:** Refactored chat revision storage to use shared fields and deltas, addressing the transcript bloat issue (Issue #9061) by reducing database size growth.

**Features Advancing:** The "providers" module saw updates allowing custom gateways to declare OpenAI prompt cache parameters (PR #8061) and recognition of `max_input_tokens` during model discovery (PR #8974). Video memory modules received several bug fixes regarding JSON extraction and segment capping (PRs #8933, #8932, #8917).

#### 4. Community Hot Topics
The most discussed issues reflect user frustration with stability and UI responsiveness:

*   **#9077 (ValidationError on null usage fields):** Opened today (2026-12-05), this is the newest critical bug. Users of the `agent2api` provider (e.g., DeepSeek) encounter `ValidationError` on `ModelCallEndEvent` when `usage` fields are null. This indicates a regression in the latest version's event handling.
*   **#9076 (Linux browser detection):** Also opened today, this bug breaks the `browser` tool on Linux (Debian/KDE) by misidentifying `kfmclient` as Chromium, rendering browser automation unusable.
*   **#9004 (Tool calls sent as plain text):** A persistent issue where tool-call-only replies are not executed but sent as raw text. This has accumulated 4 comments and blocks agents relying on tool usage.
*   **#9061 (Transcript bloat):** The most severe stability/legacy issue. Upgrading to 2.3.1b2 inflates history database sizes ~30x (e.g., 203MB legacy DB to 6.0GB+ across per-chat DBs). This is the primary driver for the storage-related PR #9067.

#### 5. Bugs & Stability
**Ranked by Severity:**

1.  **#9077 & #9076 (Critical - Opened Today):** Both prevent core functionality (model turn completion and browser usage) on specific platforms/providers. Fixes are urgently needed.
2.  **#9061 (High - Legacy Upgrade Path):** The transcript bloat issue makes long-term use of the new version painful. PR #9067 is the active fix, but users on 2.3.1b2 must monitor its merger.
3.  **#9004 (High - Tool Execution):** Intermittently prevents tool calls from executing, breaking agent workflows. No fix PR is currently open, though discussion is active.
4.  **#9071 (Medium - Chat Pane Blinking):** Intermittent blank chat pane in the desktop console, restoring after assistant reply. Considered a UI glitch rather than data loss.
5.  **#9063 (Medium - UI Jitter):** Tool execution cards height jumping during command execution, causing visual distraction.

#### 6. Feature Requests & Roadmap Signals
*   **Cloud/Multi-user Support (#9059):** A user explicitly requests a "cloud version" of QwenPaw to support multiple users. This is a high-level architectural request unlikely to impact the immediate 2.3.x cycle but signals a growing need for SaaS/hosted alternatives.
*   **UI Customization/Old Mode Preference (#8521):** An older but highly-voted request to switch between UI modes and improve model switching efficiency. The user cites the current version as "lagging" compared to the old UI. This reflects a divide between power users preferring the classic flow and the new harness architecture.

#### 7. User Feedback Summary
**Pain Points:**
*   **Database Bloat:** The most cited operational pain is the drastic increase in storage requirements after upgrading to 2.3.1b2. Users with long chat histories are reluctant to update.
*   **Linux Browser Incompatibility:** A specific but critical blocker for Linux users, preventing the use of the `browser` tool entirely.
*   **Tool Execution Failures:** The inability to execute tool calls (Issue #9004) is a fundamental blocker for agentic workflows.
*   **UI Responsiveness:** Despite performance fixes in PRs, users report the new UI as "laggy" and "slow" compared to the previous version, particularly during model switching.

**Satisfaction:**
*   The high volume of PR merges (28 in 24h) indicates active development and maintainer responsiveness.
*   Fixes for Windows integration tests and pre-commit CI improve the developer experience.

#### 8. Backlog Watch
*   **#9061 (Transcript bloat):** Open since 2026-12-04. Critical for anyone upgrading. **Status:** Fix PR #9067 is open and merged today; watch for the release candidate.
*   **#9004 (Tool call execution):** Open since 2026-12-01. 4 comments. **Status:** No fix PR identified yet; maintainers may need to investigate the event routing for tool-call-only replies.
*   **#8521 (UI/UX feedback):** Open since 2026-10-31. 5 comments. **Status:** Acknowledged as a feature request for UI customization; low probability of implementation in current sprint given the bug queue.
*   **#8061 (Provider cache params):** Open since 2026-09-30. **Status:** Under review; aligns with OpenAI provider updates.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

Here is the ZeroClaw project digest for 2026-12-05.

### 1. Today's Overview
ZeroClaw remains in a state of high-velocity development, with 50 open Pull Requests merged or updated in the last 24 hours and a single open Issue. The project is currently in a "merge-queue" state, with significant activity focused on RPC architecture, channel stability, and core infrastructure. While the recent v0.8.6 release validated Discord plugin delivery, the engineering effort has shifted toward stabilizing the runtime, refining security boundaries, and expanding platform compatibility (notably Lark/Feishu and desktop integration).

### 2. Releases
No new releases were published today. The most recent stable release remains **v0.8.6**, which verified final-release live rechecks for macOS arm64. No release candidates or pre-release tags were identified in the activity log for today.

### 3. Project Progress
A massive surge of 50 PRs were updated today, indicating a concentrated "sprint" or merge-window effort. Key advancements include:
*   **RPC & Gateway Hardening:** Several PRs (#11172, #11185, #11277, #11280) focused on RPC config parity, session ownership, and binding core connections to caller credentials.
*   **Channel & Plugin Fixes:** Fixes for Lark image parsing (#11267), plugin webhook routing (#11271), and WhatsApp voice-note documentation (#11056) were merged or updated.
*   **Infrastructure:** PRs #11273 and #11275 addressed transport conformance and protocol version spelling, respectively.

### 4. Community Hot Topics
The most active discussion thread today is **Issue #10999** ([Open] Publish and prove Discord plugin installation from a release binary). With 9 comments, it serves as the primary "status" checkpoint for the project, confirming that real Discord delivery is now verified on the v0.8.6 archive.
Among PRs, **#11068** (Narrow channel turns by sender role) and **#11187** (build DefaultCapabilities in the application layer) are structurally significant, touching on core agent-loop and security architecture.

### 5. Bugs & Stability
The bug pipeline is dense but focused on runtime safety and channel integrity:
*   **High Risk:** PR #11135 fixes DeepSeek DSML tool call recovery; #11172 addresses RPC config parity.
*   **Medium Risk:** #11213 prevents interrupted requests from being killed during `service restart`; #11267 fixes Lark/FEISHu image parsing.
*   **Low Risk/Blocked:** #11278 refuses in-app self-upgrade of a desktop-bundled kernel (currently pending maintainer decision).
*   **Status:** While no crashes were reported in the 24h window, the volume of "stale-candidate" and "needs-author-action" tags suggests a backlog of fixes awaiting review or author response.

### 6. Feature Requests & Roadmap Signals
The feature set is expanding rapidly across "distinguished contributor" and "domain:architecture" labels. Signals for the next development phase include:
*   **Agent Composition:** PR #11187 and #11281 focus on stopping only the current app instance and building DefaultCapabilities, suggesting a push toward more stable, standalone CLI agents.
*   **Security & Parity:** The "narrow channel turns" (#11068) and "OS account verification" (#11274) PRs indicate a roadmap focused on credential security and role-based access control.
*   **Cross-Platform:** Support for Lark/Feishu and WhatsApp voice-notes suggests an effort to broaden multi-modal channel support.

### 7. User Feedback Summary
User feedback, as reflected in the PR titles and Issue #10999, centers on **reliability of published binaries** and **channel interoperability**. The community appears satisfied with the v0.8.6 Discord verification but is actively pushing for:
*   Better tooling for "forced replies" outside voice chats (WhatsApp).
*   Improved handling of rich media (images) in Lark posts.
*   Clearer documentation for voice-note round trips.

### 8. Backlog Watch
Several important items require maintainer attention to unblock the merge queue:
*   **#11057 & #11060:** These are stacked PRs involving `suppress_voice` and `force_voice` for WhatsApp. Their merge is a prerequisite for several other updates.
*   **#11186 & #11277:** The "session ownership" and "credential binding" PRs are stacked and living on forks, blocking the review of related gateway and RPC fixes.
*   **#11278:** The desktop kernel upgrade refusal is a blocking decision for the desktop team.
*   **#11135:** While a fix exists for DeepSeek, it requires maintainer acceptance to unblock the contributor's other work.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*