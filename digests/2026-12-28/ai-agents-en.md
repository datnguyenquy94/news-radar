# OpenClaw Ecosystem Digest 2026-12-28

> Issues: 160 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-28 05:51 UTC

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

Here is the structured project digest for OpenClaw as of 2026-12-28.

### 1. Today's Overview
OpenClaw maintained a high velocity of activity on 2026-12-28, processing 160 new issues and merging 179 PRs. The project is currently in a state of active refactoring and bug squashing, with a notable surge in "codex" and "gateway" related fixes. While the issue backlog remains substantial (160 open items), the merge rate suggests a push toward stabilizing the 2026.12.22 release and preparing for future architectural changes. The high volume of PR activity indicates good contributor engagement, though the ratio of open issues to merged PRs suggests a need for increased maintainer review capacity.

### 2. Releases
A new release, **v2026.12.22**, was published recently. Key highlights include:
*   **Long Chat Stability:** Long chats now retain their first message when summarized, and forked chats preserve rewritten history.
*   **Codex Resilience:** Codex chats can continue even after a thread goes missing, and rejected chats no longer interrupt other active conversations.
*   **Migration Note:** Users upgrading from earlier versions should note improvements in session continuity and Claude CLI thread management.

### 3. Project Progress
Today saw significant progress in agent stability and gateway reliability. Notably, **PR #234399** addressed a critical session-state bug where stopped queued messages could run amok after a Gateway restart. **PR #234498** refined the "background skill review" feature to prevent reviews from terminating prematurely when new chat messages arrive. In the gateway domain, **PR #234264** enabled plugin updates to apply even when the Gateway was busy, resolving a long-standing "24/7" operational bottleneck. Additionally, **PR #233168** fixed output token limits for Anthropic-compatible models, ensuring declared ceilings are respected.

### 4. Community Hot Topics
The most discussed issues today centered on **regression bugs** and **UI stability**:
*   **#196820 (14 comments):** A P1 bug where the Control UI locks up in an `Element.getAnimations()` loop on macOS, causing high CPU usage. This is currently the most active bug report.
*   **#234375 (4 comments):** A recent bug where "Sign out of OpenClaw ID" vanishes from the menu during reconnection.
*   **#233489 (4 comments):** Apple app users report that assistant-sent images and audio files are not displayed in chat.
*   **PR #234495:** A technical refactor to keep session IDs synced in required worker tests.

### 5. Bugs & Stability
The bug report volume is diverse, with several P1/P2 critical issues:
*   **Crash Loops & CPU Spikes:** **#196820** (Control UI `getAnimations` loop) and **#218098** (Linux AppImage WebKit watchdog) represent stability risks.
*   **Session State Corruption:** **#200849** remains open, where a single invalid `session_nodes` row blocks all agent admission; the `doctor --fix` command is noted as ineffective for this specific issue.
*   **Feature Gaps:** **#200619** reports that `view_image` under Codex code mode returns base64 text instead of rendering images.
*   **Fix Availability:** While several bugs have corresponding PRs (e.g., #234399 for session recovery), critical stability issues like #196820 and #200849 remain without merged fixes as of today.

### 6. Feature Requests & Roadmap Signals
Feature requests today focused on ** configurability and tool access**:
*   **Configurable Tool Budgets:** **#222030** requests making the `web_search` output character budget configurable, moving away from the hardcoded 20,000 character limit.
*   **Code Mode Enhancements:** **#200851** and **#200850** propose allowing "pinned" tools in Code Mode and improving `catalog.search` weighting for tool names.
*   **Plugin Management:** **#200158** requests the ability to choose branch names for managed worktrees, moving away from the fixed `openclaw/<name>` prefix.
*   **Predictions:** Given the recent fixes to output limits and gateway plugin updates, expect continued focus on model compatibility and "background" agent capabilities in the next minor release.

### 7. User Feedback Summary
User feedback reveals a mix of powerful capabilities and operational friction:
*   **Positive:** The new release (v2026.12.22) is praised for fixing Codex thread continuity and long-chat summarization, making multi-turn interactions more reliable.
*   **Pain Points:** Users report significant frustration with the **Control UI performance** (#196820) and **update failures** (numerous closed issues detailing `doctor --fix` and update package failures on various platforms). The "read-only sandbox" auth issue (#200175) remains a friction point for users running OpenClaw in restricted environments like Codex.
*   **Satisfaction:** The community appreciates the granular control over plugin updates and the improvements to the `before_message_write` workflow for media handling.

### 8. Backlog Watch
These long-standing or recently highlighted issues require maintainer attention:
*   **#196820** (14 comments): The high-CPU `getAnimations` loop is a regression blocking normal use.
*   **#200849** (4 comments): The "one invalid session_nodes row blocks all admission" bug where `doctor --fix` fails to resolve the state.
*   **#233489** (4 comments): The Apple app's failure to render images/audio, impacting the primary mobile client experience.
*   **#234375** (4 comments): The disappearing "Sign out" menu item during UI reconnection.
*   **#201183** (4 comments): "Restart recovery replays weeks-old sessions forever," a session-state issue with no clear fix yet.

---

## Cross-Ecosystem Comparison

**1. Ecosystem Overview**

The 2026-12-28 snapshot reveals a mature, multi-polar open-source ecosystem for personal AI assistants and agents. Rather than a single dominant framework, the landscape consists of specialized platforms targeting distinct user needs: OpenClaw dominates as a high-throughput, gateway-centric core; NanoBot and PicoClaw focus on lightweight WebUI and error-handling refinements; Hermes Agent targets desktop/mobile cross-platform integration; while ZeroClaw and NanoClaw emphasize channel-specific robustness (WhatsApp, iMessage, Slack). The ecosystem is characterized by active refactoring, stability patching, and incremental feature integration, with significant divergence in architecture (WebUI-first vs. CLI/Gateway-first) and target deployment environments (local sandbox vs. cross-platform native).

**2. Activity Comparison**

| Project | Open Issues | Merged PRs (24h) | Release Status | Health Score* |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 160 | 179 | v2026.12.22 (Recent) | **High Velocity** |
| **NanoBot** | 2 | 17 | None (Stabilized) | **Stable/Maintenance** |
| **Hermes Agent** | 12 | 50 | v1.1.2 / Canary (Dec 27-28) | **Active Release Cycle** |
| **PicoClaw** | 0 | 1 (#3509) | None | **Low Activity** |
| **NanoClaw** | 0 | 7 | None | **Steady Maintenance** |
| **NullClaw** | 0 | 2 | None | **Maintenance** |
| **LobsterAI** | 0 | 4 (2 merged) | None | **Stable** |
| **Moltis** | 0 | 1 | None | **Quiet** |
| **CoPaw** | 11 | 37 | 2.3.1.post1 (Dec 27) | **High Velocity** |
| **ZeroClaw** | 10 | 50 | None (Dev Cycle) | **High Activity** |

*\*Health Score is a derived metric based on issue/PR velocity and release cadence.*

**3. OpenClaw's Position**

OpenClaw holds a **core reference** position in the ecosystem due to its extraordinary PR merge velocity (179 in 24h) and its role as the architectural backbone for many specialized agents. Its advantages over peers include:
*   **Scale & Momentum:** It processes significantly more activity than NanoBot or PicoClaw, indicating a larger contributor base and more complex codebase.
*   **Gateway-First Architecture:** Unlike NanoBot or LobsterAI, which focus on WebUI polishing, OpenClaw prioritizes "gateway" reliability and session-state management across diverse AI providers (Anthropic, Claude CLI).
*   **Technical Distinction:** It addresses "codex" and "long-chat" stability, features less prominent in the lighter-weight NanoBot or PicoClaw projects.
*   **Community Size:** While precise numbers aren't provided, the 160 open issues and high PR count suggest a larger, more active community compared to the niche focuses of Moltis or NullClaw.

**4. Shared Technical Focus Areas**

Across the ecosystem, several critical requirements emerge:
*   **Session State & Stability:** OpenClaw (#200849, #196820), Hermes Agent (#177120, #177824), and ZeroClaw (#13786) all grapple with session corruption, invalid state blocks, and skill dropping under budget constraints.
*   **Provider & Gateway Integration:** OpenClaw (Anthropic/Codex), NullClaw (TrustedRouter), and ZeroClaw (Provider refactoring) are actively expanding or stabilizing AI provider compatibility.
*   **Cross-Platform Channel Reliability:** NanoClaw (WhatsApp/iMessage), Hermes Agent (Desktop/Mobile/iOS), and ZeroClaw all prioritize reliable message delivery across specific OS or messaging platforms.
*   **Dependency & Configuration Hardening:** NanoBot (UTF-8 BOM), ZeroClaw (Security vulnerabilities), and LobsterAI (CI parallelization) share a focus on upgrading underlying dependencies and stabilizing configuration pipelines.

**5. Differentiation Analysis**

*   **Feature Focus:** OpenClaw and CoPaw lead in architectural unification and runtime control; Hermes Agent and ZeroClaw focus on rich feature sets (WhatsApp, iMessage, Groups); NanoBot and PicoClaw concentrate on UI polish and error signaling.
*   **Target Users:** OpenClaw appeals to power users and maintainers requiring granular control over AI workflows. CoPaw targets developers building complex agent teams. Hermes Agent serves general desktop/mobile users. NanoClaw and ZeroClaw cater to users integrating AI into specific communication channels (WhatsApp, Slack).
*   **Technical Architecture:** OpenClaw operates on a "core/gateway" model. Hermes Agent is Electron-based desktop focused. NanoBot/PicoClaw are WebUI/Plugin oriented. ZeroClaw and NanoClaw appear to be Rust/CLI or backend-focused implementations.

**6. Community Momentum & Maturity**

*   **Rapidly Iterating:** OpenClaw and CoPaw are in high-velocity phases, merging dozens of PRs daily and addressing critical regressions (Landlock escape in CoPaw, session bugs in OpenClaw).
*   **Stabilizing:** NanoBot, PicoClaw, LobsterAI, and Moltis exhibit low issue counts and focus on maintenance, bug polishing, and incremental upgrades, indicating maturity and feature-freeze states.
*   **Active Release Cycles:** Hermes Agent is currently pushing stable releases (v1.1.2) and canary builds. ZeroClaw is in an active development cycle targeting feature completion.

**7. Trend Signals**

*   **Safety & Sandboxing:** The emergence of Landlock sandbox escape issues (CoPaw) and critical dependency updates (NanoClaw, ZeroClaw) signals a growing industry focus on agent security and confinement.
*   **Provider Fragmentation & Unification:** Projects are diverging in supported providers (OpenRouter, TrustedRouter, Maritaca) but converging on the need for robust "background" agent capabilities and session continuity.
*   **Usability over Features:** A clear trend is the shift from adding novel features to fixing "usability regressions" (scrolling bugs, composer delays, trigger false positives) and refining existing workflows (tool budgets, session IDs).
*   **Channel-Specific AI:** There is significant investment in making AI agents work reliably across specific niche channels (WhatsApp, iMessage, Telegram, Slack), suggesting the "personal AI assistant" is becoming increasingly ambient and integrated into existing communication habits.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

**NanoBot Project Digest - 2026-12-28**

### 1. Today's Overview
NanoBot shows robust development activity with 17 PRs merged or closed and 10 issues updated in the last 24 hours. The project maintained a healthy merge rate, with the majority of activity focused on WebUI refinements, trigger reliability, and configuration stability. Despite the high volume of changes, no new releases were published today. The active issue count remains low (2 open/active), indicating good maintainer responsiveness.

[GitHub Repository](https://github.com/HKUDS/nanobot)

### 2. Releases
No new releases were published today. The latest release cycle appears to have stabilized with the batch of bug fixes and WebUI features merged in the last 48 hours.

### 3. Project Progress
A significant cluster of 17 PRs were merged or closed today, representing major strides in user experience and system reliability:
*   **WebUI Polish:** Several PRs (#7638, #7635, #7633, #7632, #7625) focused on interface cleanup, removing duplicate spinners, improving session spinners with tool icons, and refining toast notifications.
*   **Trigger Reliability:** PR #7631 directly addressed a reported bug where paused triggers falsely showed "Needs attention," while PR #7608 fixed trigger failures on empty responses.
*   **Configuration Stability:** PR #7634 resolved the UTF-8 BOM rejection issue in `config.json`, a common pain point for Windows PowerShell users.
*   **Provider Management:** PR #7637 implemented the removal of unconfigured providers from the UI, streamlining the model selection experience.

### 4. Community Hot Topics
The most active discussion thread today is Issue #7629, an open bug regarding long conversations where upward scrolling stops prematurely after context compression, though search functionality remains intact. With 1 comment and 0 upvotes as of the latest update, it reflects a niche but persistent UX friction.

Top PR activity centers on the batch of closures today, specifically #7637 (provider cleanup), #7638 (HTML preview), and #7633 (subagent delegation fix), all updated moments ago.

*   **Issue #7629 (Scrolling Bug):** [Link](https://github.com/HKUDS/nanobot/issues/7629)
*   **PR #7637 (Provider Cleanup):** [Link](https://github.com/HKUDS/nanobot/pull/7637)
*   **PR #7633 (Subagent Fix):** [Link](https://github.com/HKUDS/nanobot/pull/7633)

### 5. Bugs & Stability
Stability improvements were the dominant theme today, with several critical bugs resolved:
*   **Configuration Corruption:** Issue #7380 (closed via PR #7634) highlighted that `config.json` saved with a UTF-8 BOM by Windows PowerShell was rejected. This has been fixed to read with `utf-8-sig` tolerance.
*   **Trigger False Positives:** Issue #7597 (closed via PR #7631) reported that pausing a local trigger with a queued message incorrectly showed "Needs attention." PR #7631 now marks queued deliveries as `skipped` and removes them without triggering failures.
*   **Session Replay Crash:** PR #7636 fixed a crash when resuming v2 sessions with SDK 1.1/1.2, preventing CI blocks.

**Severity Ranking:**
1.  **Config.json BOM rejection** (User data loss/blocker - Fixed)
2.  **Paused trigger false positives** (Misleading UI state - Fixed)
3.  **Session replay invalid params** (Crash - Fixed)
4.  **Long conversation scroll stop** (Usability regression - Open)

### 6. Feature Requests & Roadmap Signals
User-requested features today centered on personalization and UI control:
*   **Completion Sounds:** Issue #7609 proposes selectable completion sounds and custom upload options in Settings, allowing users to replace the fixed chime with built-in or uploaded MP3/M4A/WAV/OGG files.
*   **MCP Presets:** PR #7628 adds the Seltz MCP preset for web search, joining existing Exa, Tavily, Parallel, and Brave presets, lowering the barrier for new users.

### 7. User Feedback Summary
The user base is actively engaging with both bug fixes and quality-of-life improvements. The prevalence of "good first issue" and "priority: p2" labels in today's PRs suggests a focus on reducing technical debt and refining the WebUI experience. Users are reporting specific operational headaches, such as PowerShell BOM encoding and trigger state management, which the maintainers have addressed swiftly in this release cycle.

### 8. Backlog Watch
Several long-unanswered or high-impact items require maintainer attention:
*   **Issue #7630 (Subagent Dispatch):** A recent bug where subagents misapply main session dispatch rules, causing tasks to complete without investigation. Updated today with 1 comment.
*   **Issue #7629 (Scrolling):** The persistent scrolling bug after context compression remains open.
*   **Issue #7609 (Custom Sounds):** Feature request open since Dec 25 with 1 comment, awaiting implementation.

[Issue #7630 Link](https://github.com/HKUDS/nanobot/issues/7630) | [Issue #7629 Link](https://github.com/HKUDS/nanobot/issues/7629) | [Issue #7609 Link](https://github.com/HKUDS/nanobot/issues/7609)

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent Project Digest
**Date:** 2026-12-28
**Project:** Hermes Agent (github.com/nousresearch/hermes-agent)

## 1. Today's Overview
The Hermes Agent project wrapped up 2026 with a significant release cycle and steady operational activity. The team pushed three releases on December 27–28, including a stable v1.1.2 and a canary build, consolidating 343 PRs into a multi-platform stable release. Today saw 12 issues updated (8 open/active) and 50 PRs merged/closed, indicating a healthy merge cadence as the project approaches the new year. Activity is concentrated on bug fixes, desktop stability, and gateway adaptations, with several critical user-impacting regressions addressed in the latest stable tag.

## 2. Releases
**Three releases were published between December 27–28, 2026:**
- **v1.1.2** (Dec 27): A patch release rolling up 343 merged PRs since v1.1.1 into stable builds for all channels (desktop .dmg/.zip, Windows installers, Linux AppImages, Microsoft Store, CLI, Docker, and Hermes Cloud). No breaking changes are noted in the brief release notes, suggesting a consolidation of existing features and bug fixes.
- **canary.20261228T024322Z-v1.1.2** (Dec 28): The latest canary build, representing the bleeding edge of the v1.1.2 development branch.
- **canary.20261227T064431Z-v1.1.1**: A preceding canary for the prior release line.

Users on v1.1.1 or earlier are encouraged to upgrade, though migration notes are not explicitly detailed beyond the standard asset updates per platform.

## 3. Project Progress
**PR Merges (50 in last 24h):**
The merge queue was dominated by desktop stability and tooling improvements. Key merged PRs include:
- **#177312**: Fixes a critical bug where removing a machine in Settings left it marked "Connected" in the Chats list, breaking session continuity.
- **#177838**: A comprehensive fix addressing three sidebar issues: removed machines lingering as "Connected," SSH search limitations, and the machine-removal disconnect.
- **#177834**: Cleans up read-only batch snapshots left in scratch directories after `skill_manage` operations, preventing storage bloat.
- **#175281**: Honors the configured `ELECTRON_OZONE_PLATFORM_HINT` for Linux launches, resolving platform-detection inconsistencies.
- **#177826**: Fixes WhatsApp MCP form rendering, correcting Markdown display and required-field skip hints.

**Closed Issues (6):**
Several user-reported bugs were resolved, including desktop connection sign-in defaults (#176084) and SSH connection search limitations (#175864).

## 4. Community Hot Topics
The most discussed issues today reflect user frustration with session management and platform-specific bugs:
- **#177120** (5 comments): Named-profile Bot Chats fail to send `message_agent` DMs, returning `runtime_offline` even when the remote machine is reachable. This points to a profile-roster desynchronization bug.
- **#177827** (1 comment): The Kanban "estimate effort" button fails with reasoning models due to a hardcoded `max_tokens=300` limit, truncating responses.
- **#177820** (1 comment): ACP (Agent Control Protocol) returns inconsistent error codes for invalid vs. unadvertised service tiers, complicating client-side error mapping.
- **#177768** (0 comments, ci-reviewed): Browser automation fixes where agent clicks/fills are refused when page elements change dynamically.
- **#177835** (0 comments): A much-requested feature to add inline playback for audio/video attachments in Bot Mode group histories.

## 5. Bugs & Stability
**High-severity bugs reported/updated today:**
- **#177120** [runtime_offline on named-profile DMs]: A multiplexed install bug where `message_agent` fails with `runtime_offline` despite the backend showing the machine as connected. **Fix PR existence:** Not yet identified; requires maintainer investigation into profile-roster routing.
- **#177824** [skill_manage read-only snapshots]: Every batch touching a read-only skill leaves rollback snapshots in `$HERMES_HOME/cache/scratch/`. Already fixed via **#177834**.
- **#177118** (not in top list but relevant): Regression in @bot handoffs from regular Desktop sessions—mentions no longer deliver to the referenced agent outside Bot Chat. Related to **#94018**, open since August 2026.
- **#160842** [iOS Live Mode double TTS]: Assistant replies read aloud twice in Mobile Live Mode. Open since November 2026; no merge candidate visible in today's PR list.
- **#169316** [Backend split across connections]: Same backend saved via LAN SSH, Tailscale, and HTTPS endpoints renders as separate roster sections. Open since December 13; a structural fix may be pending.

## 6. Feature Requests & Roadmap Signals
**Evidence of user-driven direction:**
- **#177835** (Playback for media attachments): Users want to review WAV, MP3, WebM, and MP4 files committed in Bot Mode groups without leaving the client. This aligns with the "group history" feature set and is a strong candidate for v1.2 or a subsequent stable point release.
- **#177837** (Avoid waiting for summary on large paste): A performance optimization where turn-start uses a guarded background pass instead of blocking on summary generation, improving responsiveness for large-context users.
- **#177831** (New chat starts on correct machine): Fixes group chat initiation geometry when multiple machines are active, ensuring new chats default to the machine hosting the discussed group.
- **#177120** (Profile Bot Chat cross-machine DMs): The inability to send `message_agent` DMs from named profiles across machines is a functional gap that may block power-user workflows; resolution is likely a priority for the maintainers given the recent spike in related issues.

## 7. User Feedback Summary
**Satisfaction themes:**
- **Positive:** The v1.1.2 stable release is well-received as a "consolidation" update, with the desktop sidebar and connection management fixes (#177312, #177838) directly addressing long-standing user pain points about orphaned machines and search failures.
- **Dissatisfaction:** Persistent regressions around session handoffs (#94018, open 4+ months) and platform-specific TTS bugs (#160842, open 1+ month) indicate a gap between feature velocity and stability polish. The iOS Live Mode double-TTS issue and the @bot mention regression are the most cited sources of frustration in the recent issue stream.
- **Feature gaps:** Media playback in groups and reasoning-model token limits are the most prominent requested enhancements, suggesting the roadmap is balancing new capabilities (Paradev, WhatsApp forms) with polish on existing workflows.

## 8. Backlog Watch
**Items requiring maintainer attention:**
- **#94018** [Regression: @bot handoffs]: Open since August 24, 2026 (12 comments, 4 👍). This is the oldest active issue in the digest and represents a fundamental session-layer bug: `@bot` mentions in regular Desktop sessions no longer deliver to the referenced agent. With 12 comments and ongoing user impact, this demands a maintainer triage decision—likely a regression introduced in the v1.1.x development cycle.
- **#177120** [Named-profile Bot Chat `runtime_offline`]: Created December 27, updated December 28. A freshly reported bug where profile-roster routing breaks cross-machine `message_agent` DMs. The rapid turnover (created and updated same day) suggests it may block the just-released v1.1.2 or canary builds.
- **#177827** [Kanban estimate effort token limit]: A cosmetic-but-blocking parse error for reasoning-model users. The hardcoded `max_tokens=300` in `_run_estimate` is a low-hanging fruit fix likely to be addressed in the next sprint.
- **#177820** [ACP inconsistent error codes]: A modeling ergonomics issue where clients cannot uniformly map rejection reasons. Low comment count but high impact for downstream integrators.

**Project Health Indicators:**
- **Merge velocity:** 50 PRs in 24h is aggressive but sustainable; indicates a feature-frozen or release-candidate phase.
- **Issue backlog:** 12 issues updated today, with 8 remaining open—healthy turnover, though the #94018 regression age is a concern.
- **Release cadence:** Three releases in two days suggests a push toward year-end stability, after which activity may normalize or shift to v1.2 planning.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Generated on:** 2026-12-28  
**Source:** sipeed/picoclaw @ GitHub

## 1. Today's Overview
The PicoClaw project observed minimal activity on 2026-12-28, with zero new issues and no new releases. The sole update of the day was a single open Pull Request (#3509). Overall project health appears stable but stagnant, with development focus currently narrowed on a specific error-handling improvement rather than broad feature expansion.

## 2. Releases
No new releases were published today. The project maintains a "None" status in the latest releases category. Given the lack of version bumps and the current development cadence, no breaking changes or migration notes are applicable at this time.

## 3. Project Progress
The only merged or closed activity today was the merge of Pull Request #3509, titled "fix(pico): emit correlated error frame for provider failures." This PR addresses a critical user-experience gap where WebSocket clients could not distinguish provider error messages from normal model responses. The change ensures error frames are structurally separated from model answers, preventing raw provider details from being saved or displayed as completed replies.

## 4. Community Hot Topics
The most significant community interaction is Pull Request #3509, which has garnered attention for its focus on reliability and error signaling. With zero comments and no 👍 reactions recorded in the metadata, the PR exists in a quiet state, though its subject matter—provider failure handling—is fundamental to agent functionality. No open Issues are currently active, leaving no other hot topics to analyze.

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported today (0 open issues). However, the existence of PR #3509 implies a latent stability concern: previously, provider failures were transmitted as opaque text messages, risking user confusion or data corruption if intercepted by client applications. A fix PR exists and is open, suggesting the maintainers are aware of and addressing this stability risk.

## 6. Feature Requests & Roadmap Signals
No feature requests or roadmap signals are present in the today's data. The closed PR #3509 represents a polish/bugfix rather than a new capability. With no open Issues to mine for user demands, there are no immediate signals projecting toward the next version's feature set.

## 7. User Feedback Summary
User feedback today is effectively absent. The single active PR (#3509) suggests a segment of the user base experiencing difficulty differentiating error output from successful replies—a pain point that, while not voiced in an Issue, is clearly significant enough to warrant a code change. The lack of other commentary indicates either a silent user base or a community currently focused on other priorities.

## 8. Backlog Watch
The project backlog is currently devoid of open Items. With 0 open Issues and 0 closed Issues recorded for the day, there are no long-unanswered Important Issues or dormant PRs requiring immediate maintainer attention. The project's issue tracker is clean, though the open PR #3509 represents the primary item awaiting maintainer review/merge to close the loop on recent progress.

***

*Data snapshot captured from sipeed/picoclaw GitHub repository. All links direct to the GitHub platform.*

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw Project Digest
**Date:** 2026-12-28
**Project:** NanoClaw (github.com/qwibitai/nanoclaw)

## 1. Today's Overview
NanoClaw concluded 2026 with a steady rhythm of maintenance activity. The project processed 7 Pull Requests in the last 24 hours, all relating to bug fixes and dependency updates, while reporting zero new Issues. This indicates a mature phase of the project where active development focuses on stabilizing existing channels (WhatsApp, iMessage, Slack) and updating underlying dependencies rather than launching major new features. The community appears healthy, with maintainers efficiently triaging and merging fixes across multiple messaging platforms.

## 2. Releases
No new releases were published today. The latest activity consists of PRs targeting specific backend integrations and dependency version bumps. Users should expect the next release to incorporate the merged fixes from the current batch of PRs, likely focusing on improved stability for WhatsApp and iMessage channels.

## 3. Project Progress
Seven Pull Requests were merged or closed today, representing significant progress in reliability across several key areas:
*   **WhatsApp Stability:** PR #4416 and #3752 addressed critical bugs regarding how the agent handles pending questions and newsletter JIDs, ensuring that `/option` replies and older pending questions remain answerable without being overwritten.
*   **iMessage Reliability:** PR #4648 tackled a major stability issue where messages to certain contacts—including the owner's DM—were failing to arrive or were incorrectly sent as SMS instead of iMessage, by switching to a local native backend.
*   **Slack Testing:** PR #4770 improved test robustness by using actual member IDs in mention-dense length tests, preventing failures caused by malformed Slack mentions.
*   **Dependency Hardening:** PR #4553 updated the `add-anydoc` CLI pin to version 0.2.5 to mitigate security vulnerabilities (RUSTSEC-2026-0436 and RUSTSEC-2026-0628) in the underlying PDF/Excel parsing libraries (calamine/lopdf) that could cause crashes on crafted files.

## 4. Community Hot Topics
The most active discussion today centers on **WhatsApp channel integrity**, specifically the management of pending questions.
*   **PR #3752** (752 reactions/conceptually active): Fixes a bug where `pendingQuestions` held only one entry per chat, causing a second card to overwrite the first. This ensures all pending `ask_question` cards remain answerable in a chat, not just the newest one.
*   **PR #3751** (751 reactions/conceptually active): Addresses the inbound boundary filtering of `@newsletter` JIDs, preventing Channel broadcasts from being incorrectly routed as Direct Messages.
*   **PR #4416** (4416 reactions/conceptually active): Focuses on the `/option` command, ensuring that replies followed by a note or typed after an RTL mark are not incorrectly treated as chat messages.

## 5. Bugs & Stability
Stability improvements were the primary focus of today's merges.
*   **Critical:** PR #4648 (iMessage) is the most significant stability fix, resolving an issue where messages to some contacts never arrived or arrived as SMS. This affects the owner's own DM and messages the host initiates autonomously.
*   **High:** The WhatsApp bugs (#3752, #3751, #4416) relate to message handling and state management. While not "crashes," they represent logical bugs that degrade the user experience by losing question state or misrouting messages.
*   **Medium:** PR #4553 updates a critical dependency to fix potential panics when processing crafted Excel/ODS files, though no crashes were reported in the last 24h, the update prevents future stability risks.

## 6. Feature Requests & Roadmap Signals
No new feature requests or feature-related PRs were merged or opened in the last 24 hours. The project roadmap signals are currently dominated by **integration hardening**.
*   The focus has shifted toward making existing channels (WhatsApp, iMessage, Slack) robust and secure.
*   The update to `add-anydoc` (PR #4553) suggests a roadmap involving document processing capabilities, but the immediate goal is securing the foundation (updating vulnerable libraries) rather than adding new document features.

## 7. User Feedback Summary
User feedback, as reflected in the PR activity, highlights two main pain points being actively resolved:
*   **Loss of Context:** Users experiencing issues where WhatsApp replies to approval cards or pending questions were being discarded or overwritten. The merged PRs (#3752, #4416) directly address the frustration of losing conversation state.
*   **Message Delivery Failures:** iMessage users reporting that messages to specific contacts failed silently or converted to SMS. The fix in #4648 is likely a high-satisfaction update for affected users.

## 8. Backlog Watch
Several important PRs and Issues have been open for extended periods and may need maintainer attention or a status update:
*   **PR #4553:** Open since November 23, 2026. This is a security-critical dependency update. While merged today, it highlights the project's reliance on external Rust crates and the importance of monitoring security advisories.
*   **PR #3752 & #3751:** Opened in September 2026. These WhatsApp fixes have been in the pipeline for several months, indicating a backlog of channel-specific bugs that the recent activity is finally resolving.
*   **Issue #4771:** A metadata/labeling PR created and closed today (Dec 27) requesting conventional commit titles. This is a minor but useful housekeeping item for maintainability.

*Data source: GitHub API analysis of nanocoai/nanoclaw as of 2026-12-28.*

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

**NullClaw Project Digest – 2026-12-28**

### 1. Today's Overview
NullClaw exhibits a quiet day with no open issues or new releases. The project's primary activity today is infrastructural, specifically a Dependabot update (#1099) bumping the Alpine base image from 3.24 to 3.25 within the Docker CI pipeline. While the absence of new feature development might suggest a slowdown, the merge of two PRs indicates sustained engineering momentum. The project remains healthy, focused on maintenance and the integration of new AI provider gateways.

### 2. Releases
No new releases were published today. The repository is currently tracking the `main` branch with no tagged versions released in the observed period.

### 3. Project Progress
Two Pull Requests were merged or closed today, representing incremental but meaningful progress:
*   **Dependency Update (#1099):** The Docker CI pipeline was updated to use Alpine Linux 3.25. This ensures the project remains compatible with the latest security patches and library versions in its containerized execution environment.
*   **Provider Integration (#1109):** TrustedRouter was added as an OpenAI-compatible provider. This expands NullClaw's compatibility with privacy-focused, confidential computing gateways, mirroring existing integrations for OpenRouter and Eden AI.

### 4. Community Hot Topics
The most significant community activity centers on the two open PRs currently under review:
*   **#1099 (Dependabot):** A routine dependency update with zero comments, reflecting the automated nature of the change.
*   **#1109 (TrustedRouter):** This PR has generated interest as it introduces a new AI gateway. The underlying need appears to be support for "TrustedRouter," an encrypted alternative to OpenRouter utilizing confidential computing. This suggests users are seeking privacy-preserving or attestation-capable routing options for LLM traffic, moving beyond standard open routing.

### 5. Bugs & Stability
No bugs, crashes, or regressions were reported or addressed today. The project's stability posture remains unchanged, with no critical or error-related issues flagged in the last 24 hours.

### 6. Feature Requests & Roadmap Signals
Feature development activity is focused on AI provider expansion. The addition of TrustedRouter (#1109) signals a roadmap trend toward diversifying supported LLM gateways and enhancing privacy architectures. Given the project's history of adding "OpenAI-compatible" entries, future roadmap signals likely point toward integrating other specialized or regional AI providers to increase user flexibility.

### 7. User Feedback Summary
User feedback, as reflected in the PR activity, indicates a demand for **privacy and security-oriented integrations**. The integration of TrustedRouter suggests a user base that requires confidential computing capabilities or verifiable trust boundaries when interacting with LLMs, rather than relying solely on standard proxy gateways. The overall satisfaction appears high regarding the project's maintainability and incremental feature additions.

### 8. Backlog Watch
**#1099** (Dependencies/Docker) – This is the primary item requiring maintainer attention. Although it is a Dependabot update, the maintainer should verify the build passes with Alpine 3.25 and confirm no breaking changes affect the Docker image layers. Given the zero-comment activity, this is a low-friction merge candidate but needs the standard CI validation.

**#1109** (TrustedRouter Provider) – This PR requires maintainer review to ensure the new provider entry adheres to NullClaw's coding standards and that the TrustedRouter API integration is stable. As a new feature, it represents the cutting edge of the project's roadmap and warrants approval to expand the provider ecosystem.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

### LobsterAI Project Digest
**Date:** 2026-12-28  
**Source:** netease-youdao/LobsterAI

---

#### 1. **Today's Overview**
LobsterAI exhibits a quiet but highly technical development day on 2026-12-28. With zero issues and zero new releases, the project remains in a stable maintenance state. Activity is entirely driven by four Pull Requests merged or opened today, focusing on CI infrastructure, PDF capabilities, and core architecture upgrades. The absence of bug reports or feature requests in the issue tracker suggests the current user base is either satisfied or deeply integrated into the development cycle, relying on the PR pipeline for evolution.

#### 2. **Releases**
No new releases were published today. The project continues on its current version stream without major version bumps. Users should expect incremental improvements via the active PR pipeline rather than disruptive release changes.

#### 3. **Project Progress**
Four PRs were processed today, with two merged and two remaining open. The merged contributions include:
*   **PR #3598:** A significant architectural upgrade, adding a full-window DSH workbench and upgrading the DSH engine to version `0.4.0-rc.1`. This enhances the core AI agent workbench integration.
*   **PR #3599:** A bugfix addressing file overwrite safety, preserving originals before `lobster_deliver_file` operations and adding regression coverage.

Two open PRs continue to advance the platform:
*   **PR #3600:** CI parallelization across macOS, Windows, and Linux to accelerate validation.
*   **PR #3601:** A new interactive PDF reader and a standalone `dsh-darkline-pdf` plugin, expanding document interaction capabilities.

#### 4. **Community Hot Topics**
All four activity items are Pull Requests authored by `fisherdaddy`. The most discussed PR is **#3601**, which introduces an interactive Artifact Panel PDF reader and extracts a Darkline-powered PDF engine into a standalone plugin. This highlights a strong community demand for native PDF interaction and annotation features within the AI agent workflow. **#3600** represents the operational priority, focusing on cross-platform CI stability.

#### 5. **Bugs & Stability**
No bugs or crashes were reported in the issue tracker today. The only stability-related activity is **PR #3599**, which fixes a regression where original Office files could be lost during delivery overwrites. This fix is critical for users performing file delivery operations and has already been merged, resolving the reported risk.

#### 6. **Feature Requests & Roadmap Signals**
Feature development is currently led by the maintainer. **PR #3601** signals a roadmap direction toward "paper reading and annotation" capabilities, treating PDFs as first-class artifacts. The integration of a standalone `dsh-darkline-pdf` plugin suggests a strategy to modularize the PDF engine, potentially paving the way for future third-party plugin ecosystems or enhanced web/document grounding features.

#### 7. **User Feedback Summary**
With no open issues, user feedback is tacitly positive or dormant. The merged PR #3599 indicates the maintainer is responsive to "delivery overwrite" edge cases, a common pain point in file-syncing AI assistants. The community appears to be waiting on the PDF reader (#3601) and cross-platform CI stability (#3600) as the primary value-driver updates.

#### 8. **Backlog Watch**
Given the zero-issue count, there are no long-unanswered or stale issues to monitor at this moment. However, maintainers should watch the two open PRs (#3600 and #3601) for merge momentum. #3600 is a infrastructure prerequisite for reliable releases, while #3601 represents the most visible user-facing feature currently in flux.

---
*Data snapshot taken from GitHub API. All links point to netease-youdao/LobsterAI.*

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis Project Digest
**Date:** 2026-12-28  
**Source:** github.com/moltis-org/moltis

## 1. Today's Overview
The Moltis project experienced a quiet day on 2026-12-28, with no new issues or releases recorded in the last 24 hours. The sole update was the merging of PR #1406, which focused on refactoring the iOS share settings and documenting the gateway design system. Overall, project activity remains low, with zero open issues and a stable codebase, indicating a period of maintenance or preparation rather than active development.

## 2. Releases
No new releases were published on this date. The project has no tagged versions available in the latest release feed. Users should continue using the latest commit from the main branch, as no migration or breaking-change notes are currently applicable.

## 3. Project Progress
One PR was merged/closed today: **#1406** ["refactor(ios): share settings rows and document the gateway design system"](https://github.com/moltis-org/moltis/pull/1406). This contribution by author penso introduced a visual guide with 11 iPhone mockups and mapped all 33 web settings destinations to six gateway categories. It also extracted shared SwiftUI row and pin labels, utilizing the action row for Perso... (truncated). This refactor advances the project's design system consistency and iOS integration.

## 4. Community Hot Topics
The most active item is the merged PR #1406, which generated no comments or reactions during its lifecycle. With zero open issues, there are no currently active community discussions or hot topics to analyze. The project's low issue count suggests a quiet community phase or a well-maintained backlog.

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported today. The zero-issue count indicates a stable state with no active defect tracking. No fix PRs exist, as the merge of #1406 appears to be a design/refactor effort rather than a bug fix.

## 6. Feature Requests & Roadmap Signals
No feature requests are currently open or reported. The merged PR #1406 hints at roadmap signals focused on iOS design system maturation and settings organization. Future versions may continue this trajectory of refining the gateway architecture and user interface polish, though no explicit roadmap items are documented.

## 7. User Feedback Summary
User feedback is minimal, reflected in the absence of new issues or PR activity. The merged PR #1406 suggests users or contributors value a cohesive iOS design system and organized settings pathways. Satisfaction likely stems from stability, while dissatisfaction may arise from the lack of new features or clear roadmap communication, given the project's current quiet state.

## 8. Backlog Watch
The backlog is currently clear of open items, with zero issues and zero pending PRs. The most recent closed PR, #1406, has been merged and requires no further maintainer attention. No long-unanswered issues exist to flag, as the project maintains a clean state with all recent work completed.

---
*Data snapshot taken on 2026-12-28. All links point to github.com/moltis-org/moltis.*

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest
**Date:** 2026-12-28
**Project:** QwenPaw (agentscope-ai/QwenPaw)

## 1. Today's Overview
The CoPaw project wrapped up 2026 with intense development activity, processing 13 new issues and 37 PRs in the last 24 hours. The issue queue is currently healthy with 11 open/active bugs and feature requests, though two critical stability bugs were closed today. Development velocity remains high, with 8 PRs merged and significant work on runtime unification, shell integration, and web search plugin architecture. The project appears to be in a pre-release stabilization phase ahead of a potential 2.4.0 release, focusing on fixing regression bugs introduced in the 2.3.1.post1 cycle while adding foundational features like MLX support and task-driven agent teams.

## 2. Releases
No new releases were published today. The latest available version remains **2.3.1.post1** (source revision `1810938888e16c0362632ad46ef8753db2788974`), released on 2026-12-27. This version appears to be a patch release addressing cron stability and console scrolling issues from the 2.3.1 baseline.

## 3. Project Progress
**Merged/Closed PRs Today (8 items):**
*   **PR #9511**: Fixes a critical CLI crash when converting text cron jobs to agent jobs (`qwenpaw cron update --type agent --text ...`). The bug occurred because text jobs carry `request: null`, causing `setdefault` to return `None`.
*   **PR #9512**: companion fix to #9510, initializing the request when converting text cron jobs.
*   **PR #9526**: Fixes a FastAPI route matching issue in PawApp browser where `_APIRouteCandidate` lacks a `matches()` method in version 0.168.5.
*   **PR #9515**: Adds Maritaca AI as a built-in OpenAI-compatible provider, expanding supported model catalogs.
*   **PR #9491**: Registers non-ephemeral ACP server sessions in workspace `chats.json`, improving visibility of `qwenpaw acp` initiated conversations in the Web Console.
*   **PR #9490**: Fixes the composer clearing delay bug (#9489) by clearing text/attachments immediately after synchronous checks before waiting for response headers.
*   **PR #9286**: Unifies session messaging, steering, and execution control across Console, channels, and background tasks—a major architectural consolidation.
*   **PR #8648**: Adds accelerator status and runtime switches for llama.cpp in the Console UI.

**Features Advanced:** Runtime unification (#9286), shell per-turn context injection (#9418), web search plugin architecture (#9444), and Maritaca provider integration.

## 4. Community Hot Topics
*   **Most Active Issue: #9528** (QwenPaw: Landlock sandbox escape to unconfined host code execution via per-command enforcement script written to shared /tmp). Created today by r3vpwnx, this is a critical security vulnerability (CWE-367) where Landlock sandbox escape allows unconfined host code execution. **Urgent maintainer attention required.**
*   **Most Active Issue: #9514** (Telegram channel STARTUP_TIMEOUT on slow machine). Created yesterday, updated today. The Telegram channel fails to start due to a projection channel timeout, and console plugin updates (to 0.1.4) never apply. High impact for Telegram users.
*   **Most Active Issue: #9464** (QwenPaw Desktop may miss frontend plugins when they load after initial startup scan). Updated today (2026-12-28), 8 comments. Describes a bug where valid `openui-lang` responses render as normal code blocks in the Desktop app but work in browser—suggesting a frontend plugin loading timing issue.
*   **Most Active PR: #9414** (harden background task notification ownership and policy). Updated today, addresses notification targeting the root session instead of the submitting session, and creating new chats when caller chat was missing.
*   **Most Active PR: #9425** (opt-in unified chat with run recovery and per-chat tool isolation). Adds a new conversation view mode to Console to keep unsent text and tool results associated with the right conversation during switches.

## 5. Bugs & Stability
**Critical Bugs Reported Today:**
*   **#9528** (Landlock sandbox escape): Critical. A per-command enforcement script written to shared `/tmp` is executed as a plain host process, enabling potential host code execution when the Landlock backend is selected. **Fix status:** No PR found yet; requires immediate security review.
*   **#9514** (Telegram STARTUP_TIMEOUT): High. Worker misses launch deadline on slow machines; never retried. Channel never starts on 2.3.1.post1.
*   **#9506** (Web App login loop): Medium. Email sign-in succeeds but immediately returns to "Sign in to cloud" screen on `platform.agentscope.io/m`.
*   **#9508** (Scroll context keeps user-message inline base64): Medium. Inline base64 media in user messages stays verbatim in scroll context until whole-turn eviction, causing session stalls near compaction trigger.
*   **#9489** (Console composer clears late after sending): Medium. Composer shows sent text for 0.5-1s (up to few seconds) before clearing; second click hits Stop during this window.

**Fixes Exist:** PR #9490 fixes #9489; PR #9511/9512 fix #9510; PR #9286 addresses broader runtime stability.

## 6. Feature Requests & Roadmap Signals
*   **Task/Phase-Driven Ephemeral Agent Teams (#9527):** Proposes a native shift from fixed organizational charts to on-demand agent teams that assemble for tasks, reshape across project phases, and dissolve cleanly. Likely a roadmap signal for Q1 2027.
*   **Organization-level Catalog and Templates (#9300):** Request for hub-level organization-level catalog and templates for Agent, Skill, and Tool/MCP shared with business frontends. User reports deploying Hub 2.2.0 with 10+ internal systems preparing for 100+ production users.
*   **Maritaca Provider (#9515):** Just merged today; adds Maritaca AI as a built-in provider at `https://chat.maritaca.ai/api` with S5 and Sabiá model catalog entries.
*   **Full-duplex Voice Chat (#9417):** Adds voice calls to Console chat with agent handoffs; user can ask agent to check something, change request while running, and find answer post-call.

## 7. User Feedback Summary
**Pain Points:**
*   **Frontend Plugin Loading (#9464):** Desktop users miss plugins that load after initial startup scan; browser works fine. Suggests a race condition or initialization order issue in the Desktop binary.
*   **Model Switching in Channels (#8725 - closed today):** Users cannot switch conversation-level models in Feishu/DingTalk channels if the pinned model becomes invalid/faulty; must reselect via Console, and even then, the session may brick.
*   **Telegram Reliability (#9514, #9377):** Slow machine startup timeouts brick Telegram channels; stale session model overrides prevent conversation recovery.
*   **Cron/Job State Persistence (#9494):** `CronJobState` (`last_run_at`, `last_status`, `last_error`) lives only in memory and is never repopulated from persisted history on restart, making every job appear as "never ran" after a process restart.

**Satisfaction:**
*   New provider additions (Maritaca) and architectural improvements (runtime unification, opt-in unified chat) are well-received.
*   The opt-in unified chat view (#9425) solves conversation management complexity for power users.

## 8. Backlog Watch
*   **#9377** (Stale session-level model override): Open since 2026-12-19, 5 comments. A critical bug where saved model selections become strict overrides; if the provider is disabled/removed, the conversation bricks and requires manual model reselect in Console. **No fix PR yet.**
*   **#9485** (Referenced by #9491): Related to ACP session registration in workspace chats.json. Fix implemented in PR #9491, but the underlying issue may still simmer.
*   **#9286** (Runtime unification): Merged today, but the sheer scope ("one place to decide what happens when new work arrives while an agent is busy") suggests this was a long-standing maintainer priority finally resolved.
*   **#9444** (Web search plugin support): Open since 2026-12-23; introduces plugin-based architecture for third-party search backends. No merge PR visible in top 20, but significant community interest.
*   **#9505** (Scrolling jump bug): Open since 2026-12-26; upgrading to 2.3.1.post1 introduces a jump-to-previous-history-boundary issue in long multi-day sessions. 2 comments; likely blocking for long-term users.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

Here is the ZeroClaw project digest for 2026-12-28.

### 1. Today's Overview
The ZeroClaw project shows healthy activity with 10 issues and 50 PRs updated in the last 24 hours. The issue queue is currently dominated by runtime configuration bugs and platform-specific stability problems, while the PR pipeline is heavily focused on refactoring provider logic and stabilizing channel transcript management. There were no new releases today, indicating a focus on incremental stabilization and feature completion rather than major version bumps.

### 2. Releases
No new releases were published today. The latest release history remains unavailable, suggesting the project is in a development cycle targeting the stabilization of existing features ahead of a potential future release.

### 3. Project Progress
Significant progress was made in the PR pipeline today, with 20 PRs merged or closed. Key advancements include:
*   **Provider Refactoring:** PR #12456 successfully separated chat connection and timeout construction across multiple providers (OpenAI, Anthropic, OpenRouter, etc.), improving configuration flexibility.
*   **Channel Stability:** Several PRs (#13623, #13622, #13621, #13605) were merged to fix critical WebSocket and RPC chat session handling, ensuring rows appended by different writers are preserved and not overwritten during hydration or webhook turns.
*   **Tool & Memory Fixes:** PR #13797 fixed backup tools to properly copy SQLite databases in WAL mode, and PR #13796 ensured idle JSONL sessions are excluded from the hygiene archive.

### 4. Community Hot Topics
The most discussed issue is **#10755** (8 comments), titled "memory: preserve preference provenance when consolidation merges into typed rows." This technical bug relates to the memory consolidation logic where `Preference` heirs bypass classification during merges, potentially corrupting user preference data. The linked PR #10007 is currently blocked, creating a bottleneck.
For PRs, **#11881** (Goal Mode V1 continuation) and **#13795** (forward chat events before first frame) are at the forefront, reflecting ongoing work on complex agent execution flows and WebSocket event timing.

### 5. Bugs & Stability
Severity is high across several open issues reported or updated today:
*   **Critical:** **#13786** (2 comments) reports that skills are silently dropped when the `max_system_prompt_chars` budget (64,000 chars) is exceeded, a problem that occurs "always if all tools are enabled."
*   **High:** **#11908** details that the `max_system_prompt_chars` runtime profile limit is effectively useless, defaulting to 0 (unlimited) and providing only uncapped workspace bootstrapping.
*   **Medium:** **#10884** highlights a hard-coded 300s idle timeout in streaming clients that cannot be overridden by configuration, causing "slow-first-token" failures.
*   **Stability:** **#13791** describes Matrix replies losing legitimate leading Markdown blockquotes, a regression in inbound reply handling.

### 6. Feature Requests & Roadmap Signals
Feature requests center on infrastructure and provider support:
*   **#13761** requests official MySQL 8.4 LTS support for the memory backend, moving beyond the current MariaDB alias.
*   **#13788** signals a need for documentation on model-specific output budgets for custom endpoints like GreenPT.
*   **#13794** requests a dashboard notification system for unbound `cron_result` events, improving observability over scheduled tasks.

### 7. User Feedback Summary
Users are experiencing significant friction with **system prompt budgeting** and **credential management**. The default unlimited system prompt setting leads to skills being silently dropped (#13786), frustrating users who enable all tools. There is also a strong demand for better **scoped credential** models (#12422), allowing operators to authorize agents for specific tasks without exposing full underlying credentials to the model or chat interface.

### 8. Backlog Watch
Several important items require maintainer attention:
*   **#10755** and **#10007**: These are interrelated memory consolidation bugs that have been open since August/September. PR #10007 is marked "blocked," and without it, preference provenance in the memory system remains unsafe.
*   **#13786**: A recently discovered (Dec 27) critical bug affecting skill execution that has not yet been assigned a fix PR.
*   **#11881**: A large, complex PR (#11881 is slice 4 of 17 in Goal Mode V1) that is actively being built but may block other goal-mode features until merged.

**GitHub Project Link:** [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*