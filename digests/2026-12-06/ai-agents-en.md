# OpenClaw Ecosystem Digest 2026-12-06

> Issues: 168 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-06 07:01 UTC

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
## 2026-12-06

### 1. Today's Overview
OpenClaw shows intense development velocity with **500 PRs** merged or updated in the last 24 hours and **168 active issues**. The project maintains a healthy merge rate (272 merged/closed vs. 228 newly opened), indicating active maintainer engagement. However, the issue queue remains substantial, with critical session-state and security bugs dominating top discussions. The "extended-stable" v2026.10.35 LTS release provides a foundation, but the bleeding-edge development path exhibits frequent breaking changes and regressions across multiple subsystems.

### 2. Releases
**v2026.10.35** (extended-stable/LTS): Released as the current Long-Term Support equivalent. This October 2026 snapshot includes critical security updates, reliability and performance fixes, and new model support. No newer stable release exists; development continues on the 2026.12.x edge track.

### 3. Project Progress
**500 PR activities** in the last 24 hours demonstrate rapid feature delivery and bug fixing. Key merges include:
- **PR #213820**: Fixes gateway WebChat responsiveness during session projection rebuilds (critical for large databases)
- **PR #213771**: Matrix unreadable event handling to prevent message queue stalls
- **PR #213816**: Personal MCP account connectivity across shared chats
- **PR #213579**: Retirement of bundled Dreaming feature with migration path
- **PR #213795/213773**: Feishu streaming card duplication bug fixes
- **PR #213805**: Security review enforcement on older pull requests
- **PR #212529**: CJK text search improvements across chat boundaries

The volume suggests a push toward stabilization before year-end, with multiple "ready for maintainer look" PRs awaiting review.

### 4. Community Hot Topics
**Most commented Issues** (34+ comments each):
- **#150635**: Dreaming deep phase promotion blocked at 512-entry short-term recall cap (34 comments) - *impacts dream cycle and long-term memory formation*
- **#196199**: Codex helper completion regression since 2026.10.10 causing goal pausing and user lockout (24 comments) - *blocks native helper workflow*
- **#205007**: Security concern about device takeover (23 comments) - *though appears to show Go standard library paths*

**Active PRs needing attention**:
- **#213817**: Telegram progress display before reply preparation (needs proof)
- **#213809**: Codex chat thread preservation with MCP Apps enabled
- **#213805**: Security review policy enforcement on legacy PRs

### 5. Bugs & Stability
**Critical/P1 bugs reported today**:
- **#213654**: 2026.12.3 native Codex prompt preparation takes 4–6.5 minutes, causing watchdog failures (2 comments)
- **#213571**: Telegram hot channel restart disabled account SecretRef causes full Gateway restart (2 comments)
- **#208686**: AsyncWorkScopeClosedError after scheduler job work scope drainage (9 comments)
- **#208447**: Daily session rollover preempts triggering turn (3 comments)
- **#205566**: Control UI 360s reply watchdog aborts on long sessions (9 comments)

**Stability concerns**: Multiple "platinum hermit" severity bugs indicate systemic issues with memory provenance, session state management, and cross-channel consistency. The high volume of "diamond lobster" rated issues suggests persistent foundational bugs.

### 6. Feature Requests & Roadmap Signals
**Active feature developments**:
- **Memory provenance controls**: Multiple issues (#209164, #209747, #210901, #210935) revolve around quarantining USER.md/MEMORY.md from agent context and informing owners
- **Telegram/MCP integration**: Fixes for voice preflight auth routing, trusted server marking, and cross-session message delivery
- **Control UI configurability**: Configurable shortcuts (#163739 - 17 comments), Knowledge sections for iOS app (#211464)
- **Search and discovery**: CJK text search (#212529), progress draft retention fixes (#210999)

**Roadmap prediction**: Next version likely to include memory provenance user notifications, Telegram auth routing fixes, and Control UI usability improvements based on the concentration of related issues.

### 7. User Feedback Summary
**Primary pain points**:
- **Session state management**: Long sessions (>200k events) incur 19-25 second context reads (#185111), with dreaming promotion stalling at caps
- **Memory trust boundaries**: USER.md/MEMORY.md silently removed from context without owner notification (#209164, #210935)
- **Cross-session continuity**: Discord thread archival loss, Telegram voice note routing, Feishu card duplication
- **Performance**: Extended Codex prompt preparation (4-6.5 min), daily rollover preemption, doctor lint hangs on large databases
- **Security/Trust**: Model inventory showing policy-blocked models as available, notification content boundary violations

**Satisfaction indicators**: Users actively report bugs, create detailed repro steps, and submit PR fixes, indicating engaged but frustrated power users. The "needs-maintainer-review" tag on 100+ issues suggests maintainer bottleneck.

### 8. Backlog Watch
**Long-unanswered critical issues**:
- **#150635** (34 comments, since 2026-09-17): Dreaming promotion blocked - requires maintainer triage
- **#196199** (24 comments, since 2026-11-09): Codex helper regression - blocks native workflow
- **#205007** (23 comments, since 2026-11-25): Security concern about device takeover
- **#193150** (8 comments, since 2026-11-05): Dreaming promotion cron silently aborted in multi-agent setups
- **#208686** (9 comments, since 2026-11-30): AsyncWorkScopeClosedError permanent session failure

**PRs needing maintainer attention**:
- **#213817**: Telegram progress display (needs proof)
- **#213809**: Codex thread preservation with MCP Apps
- **#213805**: Security review policy enforcement
- **#213579**: Dreaming retirement refactor (waiting on maintainer)

*Data source: GitHub OpenClaw (github.com/openclaw/openclaw) snapshot 2026-12-06*

---

## Cross-Ecosystem Comparison

### 1. Ecosystem Overview

The 2026-12-06 snapshot reveals a mature but fragmented open-source AI agent and personal assistant ecosystem. The landscape is dominated by **OpenClaw**, a high-velocity, feature-rich core project, alongside specialized frameworks targeting specific integration domains (Telegram, Slack, WebUI, Desktop). While all projects share a common goal of bridging LLM capabilities with tool use and memory management, they diverge significantly in architecture: some prioritize broad feature sets and extensibility (OpenClaw, ZeroClaw), while others focus on polished UI/UX or specific channel integrations (NanoBot, PicoClaw). A common thread across all projects is the intense focus on session management, stability at scale, and the delicate balance between LLM autonomy and security sandboxing.

### 2. Activity Comparison

| Project | Issues Open (Δ) | PRs Open/Closed (Δ) | Release Status | Health Score* |
| :--- | :---: | :---: | :--- | :---: |
| **OpenClaw** | 168 (↑228) | 500 (↑272 merged) | v2026.10.35 LTS | Critical (High velocity, high churn) |
| **ZeroClaw** | 11 (↑0) | 50 (Updated) | 0.9.0 (Tagged) | Active (Refactoring focus) |
| **CoPaw** | 3 (↑0) | 17 (16 merged/closed) | v2.3.1-beta.2 | Beta (Performance polish) |
| **LobsterAI** | 3 (↑2) | 1 (Merged) | Unavailable | Stable (Bug fixes) |
| **NanoBot** | 2 (↑2) | 26 (Merged/Closed) | Latest Stable | Stable (Refactoring) |
| **PicoClaw** | 4 (↑1) | 4 (Merged/Closed) | 0.3.x | Maintenance |
| **Hermes Agent** | 13 (↑0) | 50 (Updated) | vunknown (2026.9.24) | Active (Gateway fixes) |
| **IronClaw** | 0 (↑0) | 0 (Updated) | None | Stable (Maintenance) |

*\*Health Score is a derived metric based on issue/PR velocity, release recency, and critical bug density.*

### 3. OpenClaw's Position

OpenClaw occupies the position of the ecosystem's "core reference" platform, distinguished by its extraordinary development velocity (500 PRs in 24 hours) and breadth of scope. 

*   **Advantages vs. Peers:** It offers the most comprehensive feature set, covering diverse integrations (Matrix, Feishu, Telegram, MCP, WebChat) and advanced memory/provenance controls. Its "extended-stable" LTS strategy provides a critical upgrade path for users hesitant on bleeding-edge changes.
*   **Technical Approach:** OpenClaw employs a monolithic, deeply integrated architecture designed for "large databases" and "multi-agent setups." This contrasts with the more modular or channel-specific approaches of projects like **ZeroClaw** (splitting runtime into crates) or **PicoClaw** (focused channel integrations).
*   **Community Size:** It is by far the largest project by activity volume, indicating a broad user base of power users and developers, though this also translates to a substantial maintenance burden and a crowded issue queue.

### 4. Shared Technical Focus Areas

Several critical requirements emerge across multiple projects, highlighting industry-wide pain points:

*   **Session State & Memory Management:** This is the most pervasive concern. **OpenClaw**, **ZeroClaw**, **CoPaw**, and **LobsterAI** all report issues regarding session rollover, context read performance (e.g., 19-25s for long sessions), and memory trust boundaries (USER.md/MEMORY.md removal).
*   **Security & Sandboxing:** A cross-project priority is defining safe execution boundaries. **NanoBot**, **PicoClaw**, **ZeroClaw**, and **LobsterAI** all address sandbox bypasses, regex-based security model failures, and the need for ApprovalManagers to govern tool use.
*   **Cross-Channel Consistency:** Projects struggle with consistency across integrations. **OpenClaw** (Feishu card duplication, Telegram voice routing) and **PicoClaw** (Telegram proxy bypass, Slack media failures) highlight the difficulty of maintaining uniform behavior across diverse third-party APIs.

### 5. Differentiation Analysis

The projects differentiate sharply by target user and feature focus:

| Dimension | OpenClaw | ZeroClaw | CoPaw | NanoBot / PicoClaw |
| :--- | :--- | :--- | :--- | :--- |
| **Target User** | Power users, large-scale multi-agent developers | Infrastructure/runtime hackers | UI/Console-focused developers | General AI assistant users |
| **Feature Focus** | Broad integrations, memory provenance, gateway management | Runtime modularization, Windows compat, session persistence | Browser SDK, console UX, scheduled tasks | Channel integrations (Telegram, Slack, WebUI), TUI polish |
| **Architecture** | Monolithic, high-coupled, feature-dense | Micro-kernel (splitting runtime into crates) | Console-native, browser-integrated | Lightweight, channel-specific |
| **Maturity Phase** | Rapid feature delivery, bleeding-edge | Refactoring & stabilization | Beta release cycle, UX polishing | Maintenance mode, bug fixing |

### 6. Community Momentum & Maturity

The ecosystem exhibits distinct activity tiers:

*   **Rapidly Iterating (High Velocity):** **OpenClaw** and **ZeroClaw** are in aggressive development phases. OpenClaw is pushing features at a breakneck pace with frequent breaking changes, while ZeroClaw is actively refactoring its runtime architecture.
*   **Stabilizing (Maintenance Mode):** **IronClaw** and **NanoBot** show low issue counts and focus on closing technical debt and polishing existing interfaces. **PicoClaw** and **LobsterAI** are in steady-state maintenance, addressing specific bugs and minor feature requests.
*   **Beta Cycle:** **CoPaw** operates on a beta track (v2.3.1-beta.2), actively soliciting user feedback on performance and UI/UX ahead of a stable release.

### 7. Trend Signals

Several industry trends are extracted from the community feedback, offering value for AI agent developers:

*   **The "Long Session" Crisis:** There is a universal struggle with session scalability. As conversation histories grow (hundreds of thousands of events), context read times balloon and gateway performance crashes. This signals a future shift toward **hierarchical memory systems** and **provenance-aware caching** rather than raw context passing.
*   **Security as a Feature, Not a Footnote:** The prevalence of sandbox bypasses and account disablement issues (#10968 in ZeroClaw, #3304 in LobsterAI) indicates that users are demanding "safe-by-default" architectures. Developers should prioritize **integrated ApprovalManagers** and **transparent risk logging** from the outset.
*   **Channel Fragmentation & Proxy Dependencies:** The numerous reports of proxy bypasses (Telegram) and unofficial API reliance (WhatsApp in PicoClaw, Slack in PicoClaw) highlight the operational friction of deploying AI agents across diverse network environments. Future frameworks will likely need built-in, configurable proxy and network resilience layers.
*   **User Trust & Transparency:** The frustration over opaque "account disabled" mechanisms and "generic un-diagnosable errors" (Hermes Agent) suggests a market shift toward **explainable AI operations**. Users want to understand *why* a tool was blocked or a session stalled, driving demand for better logging and audit trails.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot Project Digest
**Date:** 2026-12-06
**Source:** [GitHub - HKUDS/nanobot](https://github.com/HKUDS/nanobot)

---

## 1. Today's Overview
NanBot is experiencing a high-velocity development cycle, with **26 PRs merged or closed** and **2 issues updated** in the last 24 hours. The project is in a refactoring and stability-focused phase, addressing WebUI performance, TUI enhancements, and channel integrations. Two new issues were opened, one concerning OS-level sandboxing security and another requesting scheduled script execution. Despite the closed nature of most PRs, the open issues highlight ongoing security and usability concerns typical of AI agent frameworks.

## 2. Releases
No new releases were published today. The project remains on its latest stable version, with development activity concentrated on the `main` branch through a steady stream of merged PRs.

## 3. Project Progress
A significant cluster of 20+ PRs were merged today, predominantly in the `webui` and `tui` domains. Key advancements include:
*   **WebUI Polish:** PRs #7015 and #7011 focused on document attachment visibility and permission labeling, respectively.
*   **TUI Functionalities:** PRs #7013 and #7001 introduced Program Resume Protocol support and double-Escape message editing, enhancing the local terminal experience.
*   **Performance & Reliability:** PRs #6997, #7004, and #7002 addressed session list rendering, chat panel pinning, and WebSocket error surfacing, indicating a push to reduce operational friction.
*   **CI Stability:** PR #7007 fixed a Python 3.14 coverage regression, ensuring CI pipeline health.

## 4. Community Hot Topics
The most discussed items today are the merged PRs, but two open issues warrant attention:
*   **#6996** (2 comments, 👍0): A recent enhancement requesting the ability to run scheduled scripts directly from Automations without an LLM. This reflects a user need for reliable, trigger-based task execution in containerized environments.
*   **#2569** (3 comments, 👍1): A critical security issue regarding OS-level sandboxing for tool execution. The issue details bypasses of the current regex-based security model, underscoring the project's ongoing struggle to balance LLM power with safe execution boundaries.

## 5. Bugs & Stability
Bug fixing was the primary driver of today's activity. Notable fixes include:
*   **#7005:** Guard against exiting unsaved runtime config.
*   **#7006:** Improved model setup feedback and recovery guidance.
*   **#7002:** Enhanced WebSocket error surface and PATH clarification.
*   **#7007:** Critical fix for Python 3.14 coverage stability.
No critical crashes or regressions were reported in new issues today; the focus was on resolving existing technical debt.

## 6. Feature Requests & Roadmap Signals
Beyond the scheduled scripts request (#6996), the community is actively shaping the roadmap through feature PRs:
*   **Email Integration:** Open issues #5609 and #5606 focus on Microsoft OAuth and alias filtering, suggesting a push toward robust professional communication channels.
*   **WebUI UX:** Recent PRs like #7011 (permission labels) and #6922 (topic title management) indicate a focus on making the interface more intuitive and self-documenting.
*   **TUI Evolution:** The addition of OSC 7501 status reporting and message editing (#7001) shows a commitment to making the command-line interface a first-class citizen.

## 7. User Feedback Summary
User feedback today revolves around three themes:
1.  **Security & Control:** The sandboxing issue (#2569) highlights a persistent tension between giving LLMs tool access and maintaining a secure environment, especially for users running Nanobot in Docker.
2.  **Automation Reliability:** The request for scheduled script execution (#6996) suggests users want Nanobot to function not just as a chat interface, but as a reliable automation orchestrator.
3.  **Usability Polish:** The volume of merged PRs (#7016, #7015, #7011) indicates that the community values a clean, performant, and predictable user interface.

## 8. Backlog Watch
*   **#2569 (Sandboxing):** Created in March 2026, this issue has seen limited progress despite 3 comments. It remains a high-priority item for maintainers as the project matures and handles more sensitive tasks.
*   **#6996 (Scheduled Scripts):** Created yesterday, this is a fresh enhancement request. Its quick appearance suggests a specific user pain point that may be addressed in an upcoming automation-focused release.
*   **PR #5609 (#5609 - Microsoft OAuth):** Open since August 2026, this PR is a long-standing dependency for Office365 integration. It requires maintainer attention to complete the OAuth flow implementation.

---
*Data snapshot taken on 2026-12-06. All links point to [github.com/HKUDS/nanobot](https://github.com/HKUDS/nanobot).*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

Here is the Hermes Agent project digest for 2026-12-06.

### 1. Today's Overview
The Hermes Agent project is experiencing a high-volume "end-of-year" activity spike, with 50 PRs updated and 13 issues addressed in the last 24 hours. The project remains active, though the surge is dominated by merge activity, bug fixes for the gateway and desktop, and routine formatting automation. A critical trend emerging today is the concentration of stability issues around the gateway's session management and the Desktop client's interaction with long-running sessions.

### 2. Releases
No new releases were published today. The latest available version remains `vunknown (2026.9.24)`, referenced in several recently opened Desktop bug reports. No migration notes are required as no release artifacts were generated.

### 3. Project Progress
A significant volume of merge activity occurred today (21 PRs merged/closed). Key advancements include the automatic re-appearance of Hermes Cloud machines upon user login (`#164777`) and various polishing fixes for the CLI, TUI gateway, and desktop plugins interface. The most impactful merged fix is `#164916`, which restores the 12px outer horizontal gutter around Overview pane cards, resolving a UI regression. Additionally, PR `#164913` closed the auto-fix formatting workflow batch, and `#164884` stabilized the relayed display viewer close-code test.

### 4. Community Hot Topics
The most discussed issue is **#143379** (135 comments), an RFC proposing "THE DOC-CHAIN SUBSTRATE'S NETWORK," which outlines a vision for durable record-keeping and provenance intact compression. Despite the high comment count, it is a design proposal rather than a bug. The most pressing technical hot topic is **#146643** (24 comments), detailing a performance bug where the gateway re-reads entire session history on every change, causing CPU spikes and desktop timeouts in large stores. On the PR side, **#164910** ("fix(gateway): keep the vision note out of the stored user row") is highly relevant, fixing a vision injection bug where model responses incorrectly included user file paths.

### 5. Bugs & Stability
Today saw a wave of stability fixes, particularly for the Desktop and Gateway components:
*   **Critical:** **#164914** ("Hosted-room member stays 'unavailable' forever after a restart") – A restart fence issue making members permanently unavailable.
*   **High:** **#164919** ("Opening one long-lineage session in Desktop freezes every REST endpoint") – A lineage transcript read that loads all segments with no LIMIT, starving the executor.
*   **High:** **#163326** ("MEDIA attachments from a routed profile's SSH sandbox are dropped") – Media silently dropped in multiplexed SSH gateways.
*   **Medium:** **#164917** ("gateway ticket bootstrap failures discard the Python child's stderr") – Generic, un-diagnosable errors on Windows.
*   **Medium:** **#164904** ("OpenAI Codex safety block during read-only inventory") – Upstream safety blocks flagging benign file listing.

### 6. Feature Requests & Roadmap Signals
Feature development is active, with several PRs merging today focusing on user experience and connectivity:
*   **Hermes Cloud Integration:** PR `#164777` adds automatic discovery of Hermes Cloud machines linked to a Nous login, appearing in both Desktop and Webapp interfaces.
*   **Agent Management:** PR `#164912` restores app-wide desktop plugins on the agent Plugins page, fixing a catalog display bug.
*   **Telemetry/Monitoring:** The merge of `#154` adds a `/stats` slash command for session analytics, providing users direct access to the SQLite state database.

### 7. User Feedback Summary
User feedback today centers on two conflicting pain points: **performance at scale** and **install reliability**. Large session histories cause the gateway to hang (Issue #164919), leading to timeouts and frozen UIs. Simultaneously, users on new hardware (e.g., Mac mini M4) are hitting upstream safety filters (Issue #164904) during simple tasks like inventory. There is also a recurring sentiment of frustration regarding opaque error messages, specifically the "generic uns diagnosable error" from ticket bootstrap failures on Windows (#164917) and the "member unavailable" permanent state after restarts (#164914).

### 8. Backlog Watch
Several long-standing or critical issues require maintainer triage:
*   **#157341** (6 comments): A restart-safe cron worker that exits on a single transient WebSocket failure, leaving jobs in a "paused with unverified admission" state. This has been open since November 18 and impacts automation reliability.
*   **#146643** (24 comments): The gateway performance bottleneck regarding session history re-reading. With 50+ PRs merged today, the maintainers have a crowded plate, but this issue's impact on "Desktop requests timing out" makes it a blocker for users with large session stores.
*   **#164903** (0 comments): A CI workflow issue where the `auto-fix` poll loop closes on any main push before CI can run, leaving 193 bot PRs unmerged. This represents a significant backlog in repository housekeeping.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Generated on:** 2026-12-06
**Source:** sipeed/picoclaw GitHub

## 1. Today's Overview
PicoClaw, the AI agent and personal AI assistant framework, shows moderate activity with three issues and four PRs addressed in the last 24 hours. The project maintains a steady state with no new releases, focusing on bug fixes and incremental improvements to existing channel integrations. The closed Slack media bug (Issue #3338) and the bulk PR merges indicate a maintenance-oriented day, while the emergence of a new feature request for WhatsApp Business Cloud API signals expanding scope.

## 2. Releases
No new releases were published today. The latest stable version remains 0.3.x. Given the absence of new releases and the current focus on issue resolution, no breaking changes or migration notes are applicable at this time.

## 3. Project Progress
Four PRs were merged/closed today, representing significant backend and CI improvements:
- **#2516**: Disabled the daily scheduled sync-rebase cron trigger, keeping the workflow available for manual runs via `workflow_dispatch`. This streamlines CI maintenance.
- **#1555**: Merged fixes from open PRs #1390, #1389, #1383, and #1381, consolidating multiple contributions.
- **#2363**: Fixed WebSocket authentication and standardized header casing in the channel domain, with the PR noting it was "mostly AI-generated, human verified/modified."
- **#1560**: Merged fixes from PRs #1312, #1311, and #1308.

These merges suggest a focus on CI hygiene, authentication standardization, and consolidating prior work rather than introducing new user-facing features today.

## 4. Community Hot Topics
The most active discussion centers on Issue **#3477** (Telegram proxy bypass), which has 2 comments and was updated today. The issue reports that Telegram channel attachment downloads bypass `settings.proxy`, connecting directly to `api.telegram.org`. This creates a functional gap for users on networks where the Telegram API is only reachable via proxy, causing downloads to hang after the initial Bot API call succeeds. The underlying need is reliable proxy support for media downloads across all channel integrations.

New Issue **#3487** (WhatsApp Business Cloud API) was created today by LeonardoDiasRR, requesting official Meta API support over the current unofficial WebSocket and whatsmeow paths. With 0 comments so far, it represents a early-stage roadmap signal. The linked Issue **#3338** (Slack media upload failure) has 6 comments and centers on the `file.size` parameter not being set in `slack.UploadFileParameters`, causing all media uploads to fail.

## 5. Bugs & Stability
Bug activity today is focused on media handling across channels:
- **Issue #3338** [CLOSED]: A Slack media bug where uploads fail with `file.size cannot be 0` because `SendMedia` builds parameters without setting `FileSize`. This was closed today, suggesting a fix was merged (likely related to PR #2363's header casing fixes or associated changes).
- **Issue #3477** [OPEN]: Telegram attachment downloads bypass proxy settings, a connectivity stability issue for proxied networks.
- **Issue #3487** [OPEN]: Feature request for official WhatsApp Business Cloud API, not a bug but a stability/feature gap.

No new crashes or regressions were reported beyond the media/Proxy issues. The closed Slack bug indicates the maintainers are actively resolving reporter-critical issues.

## 6. Feature Requests & Roadmap Signals
The most notable roadmap signal is **Issue #3487**, the request for WhatsApp Business Cloud API integration. Currently, PicoClaw supports WhatsApp via two unofficial paths (`pkg/channels/whatsapp` and `pkg/channels/whatsapp_native`), neither of which uses Meta's official API. This request indicates user demand for a more robust, supported WhatsApp integration path. Given the project's channel-focused architecture, this could be a medium-to-long term roadmap item, potentially requiring official Meta credentials and policy compliance.

The Telegram proxy issue (#3477) also signals a need for configuration consistency across channel types.

## 7. User Feedback Summary
Real user pain points today relate to media handling and network configuration:
- **Slack users** experience complete media upload failures due to missing file size parameters—a fundamental blocker for channels relying on rich media.
- **Telegram users on proxied networks** cannot download attachments, creating a usability gap for enterprise or restricted environments.
- **WhatsApp users** are limited to unofficial bridges, which may lack features, reliability, or compliance with business requirements.

Satisfaction appears mixed: core functionality (text messaging, Bot API access) works, but media and proxy-dependent features are fragile. The closed Slack bug likely improved user sentiment in that segment.

## 8. Backlog Watch
Several items warrant maintainer attention:
- **Issue #3338** (Slack media): Now closed, but the fix should be verified for completeness.
- **Issue #3477** (Telegram proxy): Open since 2026-11-27, with 2 comments. Requires a maintainer to determine why `settings.proxy` is ignored in `getFile` and whether the fix should align the `getFile` client with the Bot API proxy configuration.
- **Issue #3487** (WhatsApp Business Cloud): New today; a maintainer should triage whether this is a priority over existing unofficial paths.
- **PR #2363** (WebSocket auth): Merged, but the associated Issue #2354 may need closing if it was the driver.

Maintainers should review the Telegram proxy configuration logic and evaluate the WhatsApp Business API request against the project's roadmap capacity.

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

**IronClaw Project Digest**
*Generated for: 2026-12-06*
*Source: GitHub Data (nearai/ironclaw)*

### 1. Today's Overview
The IronClaw project experienced a quiet day with no open issues or pull requests updated in the last 24 hours. The most significant activity was the merging of a single feature PR (#4264) on 2026-12-05. The project appears to be in a maintenance or stabilization phase, with the recent focus being on extending the "Reborn" automation framework rather than core infrastructure changes.

### 2. Releases
No new releases were published today. There are currently no tagged releases available in the repository. The project continues to operate on a development branch model, with the latest activity centered around the `reborn` feature set.

### 3. Project Progress
The standout progress today was the merge of **PR #4264**. This XL-scope PR introduced a direct automation creation endpoint for the Reborn system.
*   **Feature Added:** Authenticated `POST /api/webchat/v2/automations` endpoint.
*   **Architecture:** Routes HTTP creation through the typed `RebornServicesApi` and `AutomationProductFacade`.
*   **Impact:** This advancement allows for programmatic creation of automations without dispatching model-facing capabilities, streamlining integration for developers building on the IronClaw/Reborn stack.

### 4. Community Hot Topics
The most active item in the ecosystem today is the recently closed PR #4264.
*   **Link:** [nearai/ironclaw PR #4264](https://github.com/nearai/ironclaw/pull/4264)
*   **Analysis:** The PR demonstrates a community need for direct API access to automation creation. By exposing a dedicated endpoint and utilizing typed APIs, the maintainers are addressing the need for more predictable, typed integration points for the "Reborn" automation platform, moving away from generic model dispatch.

### 5. Bugs & Stability
No bugs, crashes, or regressions were reported or updated in the last 24 hours. With zero open issues currently active, the stability of the current codebase appears high. The only merge today was a feature addition, indicating a focus on functionality over bug fixing in the immediate short term.

### 6. Feature Requests & Roadmap Signals
While no new feature requests appeared today, the merge of #4264 signals a roadmap direction toward **API-first automation**.
*   **Predicted Next Steps:** Following the introduction of the direct creation endpoint, future development is likely to focus on the "trigger creation" mechanism mentioned in the PR summary and improving the documentation surrounding the `AutomationProductFacade`. Users requesting deeper integration with the Webchat v2 API will likely find this the first stepping stone.

### 7. User Feedback Summary
User feedback is currently latent, as indicated by the zero issue count. The single merged PR suggests that the maintainers are actively responding to specific developer needs (API accessibility) rather than broad user-reported bugs. The satisfaction level appears positive for developers seeking to extend the Reborn automation capabilities, though general end-user satisfaction data is unavailable due to the lack of issue tracking activity.

### 8. Backlog Watch
Given the zero open issues and zero open PRs, there are no immediate "backlog" items requiring maintainer attention at this moment. However, historically, the project has seen activity in dependency updates and documentation scopes. Maintainers should monitor the repository for any accumulation of "dependencies" or "docs" scoped PRs, as these often serve as low-hanging fruit for contributors and essential housekeeping for project health.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

Here is the LobsterAI project digest for 2026-12-06.

### 1. Today's Overview
LobsterAI, the open-source personal AI assistant from NetEase Youdao, shows moderate activity for 2026-12-06. The project has seen 2 new issues and 1 new pull request in the last 24 hours, indicating steady, focused development rather than a surge of new features. With no new releases published today, the team appears to be prioritizing bug fixes and minor refinements over major version launches. The overall health of the project appears stable, with active maintenance of the codebase and responsive community engagement.

### 2. Releases
No new releases were published today. The latest release history is currently unavailable. Users are advised to check the GitHub Releases page for the most stable version if they are experiencing issues with the current build.

### 3. Project Progress
The most significant progress today comes via Pull Request #3305, opened by ningsiyuan1024. This PR addresses a usability gap where web-only plugins (such as DS Harness Remote) appeared in the Settings menu but had no mechanism to launch their full interface. The change adds an "Open in full DSH view" button to the plugin row when no embedded panel exists, directly fixing issue #3289. This improves the discoverability and functionality of third-party plugin integration.

### 4. Community Hot Topics
The community hot topics today are split between a user account issue and a technical bug fix.

*   **Issue #3304 (High Activity/Relevance):** This is the most discussed topic, involving a user report of a disabled account (phone number ending in 7686). The user claims the ban was triggered by using a personal third-party signing script that called the internal model API for daily check-ins. Despite the user’s assurance of local, non-commercial use, the account remains locked. This highlights a recurring pain point regarding account recovery and the sensitivity of AI assistant "risk control" mechanisms to legitimate local usage patterns. [Link](https://github.com/netease-youdao/LobsterAI/issues/3304)
*   **PR #3305 (Technical Progress):** As noted above, this pull request merges a fix for web plugin accessibility, moving the project toward a more stable state.

### 5. Bugs & Stability
Two stability-related issues were flagged today:

*   **Issue #3303 (Moderate Severity):** A bug in `src/main/skills/skillManager.ts` where the `startsWith` function omits the path separator. This allows directory containment checks to match sibling directories incorrectly, potentially leading to unexpected skill path behavior or security boundary issues. A code review and fix are currently pending (1 comment).
*   **Issue #3304 (High Severity for User):** While not a code crash, the account disabling mechanism is causing significant user dissatisfaction and loss of access, representing a critical stability/trust issue for the product.

Currently, no fix PRs exist for the account disable issue; the development team is likely investigating the risk control logic.

### 6. Feature Requests & Roadmap Signals
While no explicit feature requests were posted today, the activity in Issue #3304 suggests a demand for better **account management and license handling**. Users expect that local, personal usage of integrated models should not trigger automated bans. Additionally, PR #3305 signals a roadmap focus on **plugin ecosystem usability**, specifically making web-integrated tools more accessible within the native Settings UI.

### 7. User Feedback Summary
User feedback today reveals two distinct divides:
*   **Technical Users:** Appreciate the fine-grained control over skills and the open-source nature, but are wary of overzealous wind control that disrupts local automation scripts.
*   **General Users:** Focus on the "account disabled" friction. The inability to quickly recover an account or understand the specific trigger for the ban is a major source of dissatisfaction. There is a clear desire for more transparent logging of "risk events" so users can self-correct their behavior.

### 8. Backlog Watch
*   **Issue #3303:** Requires maintainer attention to ensure the path-separator fix does not break existing skill path configurations.
*   **Issue #3304:** Requires a maintainer response regarding the account recovery process and clarification on the specific actions that trigger the wind control flags. This is the most critical item in the backlog regarding user trust.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

### CoPaw Project Digest
**Date:** 2026-12-06
**Project:** QwenPaw (agentscope-ai/QwenPaw)
**Total Stars:** (Not provided in data, analyzed via activity)

---

### 1. Today's Overview
CoPaw exhibits a high-velocity development cycle with 17 PRs and 3 issues updated in the last 24 hours. The project is in an active release cycle (v2.3.1-beta.2), with the team aggressively addressing performance, browser compatibility, and developer experience. The volume of merged PRs (16 open, 1 closed today) indicates a push toward stabilizing the console assets and browser integrations ahead of a potential stable release. However, the presence of an unbounded history bug saturating the backend suggests a critical tension between feature development and system stability.

### 2. Releases
No new releases were published today. The latest version remains **v2.3.1-beta.2** (released circa 2026-12-04). Users on this beta version should be aware of the unbounded `full_history=true` issue (Issue #9086) which can saturate backend resources and prevent session recovery.

### 3. Project Progress
Today saw significant progress on the Console frontend and Browser SDK.
*   **Performance:** PR #9083/#9081 (merged into #9079) implements gzip compression for Console JS/CSS assets, reducing the initial bundle size by approximately 69.5% (from ~2MB to ~615KB).
*   **Browser Fixes:** PR #9088 preserves explicit `timeout=0` in wait handlers, and PR #9078 fixes Linux URL handler detection to prevent browser launch failures.
*   **Feature Additions:** PR #9082 adds a "Welcome Appearance" settings page, allowing users to customize chat greetings and descriptions.

### 4. Community Hot Topics
The most discussed issue is **#9085** (1 comment), a feature request to improve the "Scheduled Tasks" dropdown. Users report that the dropdown currently displays raw UUIDs for "Target Session ID," making it difficult to identify the correct conversation. The associated request also highlights a UX mismatch where "Copy Conversation ID" copies the chat entry `id` rather than the `session_id`.
*   **Link:** [Issue #9085](https://github.com/agentscope-ai/QwenPaw/issues/9085)
*   **Analysis:** This reflects a broader need for session management transparency and identity mapping within the UI.

### 5. Bugs & Stability
The most critical bug reported today is **#9086** (1 comment, 0 👍). It describes how `full_history=true` causes backend saturation and prevents large QQ-bound sessions from recovering via the `/new` endpoint. This is a regression or performance bottleneck that directly impacts usability for users with long conversation histories.
*   **Severity:** **High** (causes service saturation/ crashes).
*   **Status:** No fix PR is currently open or merged to address this specific backend saturation issue.

### 6. Feature Requests & Roadmap Signals
Beyond the scheduling task UI (#9085), several PRs signal near-term roadmap directions:
*   **Browser Identity:** PR #9084 documents CDP browser identity configuration, distinguishing between `avatar` and `guest` modes when attaching to existing Chrome instances.
*   **Console Polish:** PR #9082 adds welcome message customization.
*   **Provider Integration:** PR #8061 (opened Sept, still open) allows custom gateways to declare OpenAI prompt cache parameters, indicating a focus on cost-saving infrastructure features.

### 7. User Feedback Summary
Users are actively engaged in refining the operational experience. The feedback distribution is:
*   **Usability:** Strong demand for better session identification in task management (#9085).
*   **Performance:** Concern over unbounded history loading and asset compression (#9086, #9080/#9081).
*   **Reliability:** Fixes for browser launch consistency on Linux (#9078) and stream error handling (#9073).

### 8. Backlog Watch
*   **#9086 (Bug):** Unbounded `full_history=true`. *Requires immediate maintainer attention to prevent backend crashes.*
*   **#8061 (Feature):** Custom gateway prompt cache parameters. *Open since September; may block cost-optimization features for custom providers.*
*   **#8834 (Bug):** Stale response route reclamation. *Open since Nov 20; critical for high-throughput channel management.*

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest - 2026-12-06

## 1. Today's Overview
ZeroClaw exhibits high development velocity with 50 PRs updated in the last 24 hours and 11 active issues. The project is in an active refactoring phase, splitting the monolithic runtime into smaller, specialized crates and enhancing session persistence. Despite the volume of changes, new releases remain at zero, indicating a focus on internal architecture over external version bumps. The community appears highly engaged, with multiple contributors working on concurrent features ranging from Telegram integration to Windows compatibility fixes.

## 2. Releases
No new releases were published today. The latest tagged version remains `0.9.0` (commit `d4a5d2afd`). Development continues on the `master` branch with a steady stream of merged and open PRs, but no formal version tags have been added recently.

## 3. Project Progress
Today saw significant progress in session management and runtime modularization. PR #13084 activates durable session history across CLI, RPC, ACP, gateway, and channel entrances, ensuring committed typed context survives application restarts. Concurrently, PR #13096 extracts the `zeroclaw-observability` crate from `zeroclaw-runtime`, marking Phase 1 of the broader tracker #12697 to split the runtime into smaller crates. On the feature front, PR #13100 makes the channel approval preview length configurable, while PR #12744 allows skills to pass literal arguments to executables without shell invocation. Additionally, PR #13099 implements retry logic for transient Windows sharing violations in update tests.

## 4. Community Hot Topics
The most discussed issue is #11711, which reports that trimming a long conversation permanently deletes older turns from the session store, raising concerns about data persistence in the runtime daemon. Issue #12697, tracking the split of `zeroclaw-runtime` into smaller crates, also garners attention with five comments. Among PRs, #13089 and #13084 lead in activity, both created on 2026-12-05 and updated today, focusing on Telegram trusted forum topics and durable session activation, respectively. These topics reflect the project's dual focus on improving user-facing features (Telegram) and stabilizing the core infrastructure (sessions, observability).

## 5. Bugs & Stability
Bug activity today includes two notable items. Issue #12817 tracks intermittent Windows locked-swap test failures with OS error 32 (file sharing violation), affecting the `commands::update::tests::windows_runtime_tests` suite. Issue #13094 reveals a tool schema cleaning bug where constraints beside `anyOf` and `oneOf` are dropped, degrading tool parameter handling in the provider component. No fix PRs are currently open for these specific bugs, though #13099 addresses a related Windows test reliability concern. Security-wise, issue #10968 remains open and critical, highlighting that unattended agent turns (cron, heartbeat, headless SOP) run without an ApprovalManager, making risk-profile tool approvals silently inert—a high-severity data loss / security risk.

## 6. Feature Requests & Roadmap Signals
Feature requests today center on modularity and configurability. PR #13095 fixes schema preservation during cleaning, keeping explicit `type` constraints alongside `anyOf`/`oneOf`. PR #12059 honors runtime-profile thinking for OpenAI, allowing shared aliases to select different reasoning efforts independently of native token budgets. The tracker #12697 for splitting `zeroclaw-runtime` into smaller crates signals a long-term roadmap toward a more maintainable, micro-kernel architecture. The addition of `/goal objective` and `/goal status` commands in PR #12995 indicates ongoing investment in operator-facing tooling.

## 7. User Feedback Summary
User pain points revolve around session integrity and Windows compatibility. The permanent data loss from conversation trimming (#11711) is a critical usability bug for long-running sessions. The #10968 security flaw regarding unattended agent approvals represents a significant trust risk for automated deployments. On the operational side, intermittent Windows test failures (#12817) hinder CI stability for Windows users, while the tool schema cleaning issue (#13094) frustrates developers integrating custom tools. Conversely, the durable session history and configurable approval previews are well-received improvements addressing quality-of-life concerns.

## 8. Backlog Watch
Several long-unanswered important issues and PRs require maintainer attention. Issue #10341, the Goal Mode implementation roadmap tracker created in August 2026, has seen limited progress with only two comments despite its "accepted" status and high priority. Issue #10968, the security-critical ApprovalManager bug from September 2026, remains open with five comments but no resolution. PR #11322, which forwards plugin webhooks to the core over RPC, has been open since October 2026 and depends on a chain of other PRs (#11320, #11319, #11339), indicating a complex integration path. Additionally, PR #13083, compositing execution scopes and capturing approval replies, was created on 2026-12-05 and may need rapid integration to maintain momentum.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*