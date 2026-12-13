# OpenClaw Ecosystem Digest 2026-12-13

> Issues: 23 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-13 12:59 UTC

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

### Today's Overview

OpenClaw shows extremely high daily activity for December 13, 2026, with 23 new issues and 500 PRs processed, reflecting a fast-paced development cycle. The project merged 360 PRs and closed 3 issues in the last 24 hours, indicating strong maintainer momentum. However, the volume of open issues (20 active) and the presence of several critical stability and security bugs suggest the team is in a reactive stabilization phase ahead of the upcoming v2026.12.12 release. The overall health appears stable but intense, with a focus on resolving regression bugs introduced in the recent beta cycle.

### Releases

**v2026.12.12-beta.2** (Released 2026-12-12)

This is the latest release, highlighting a significant integration of GPT-6.3 Astra with the bundled Codex runtime. A key feature is the introduction of "Persistent reasoning" on supported OpenClaw routes, which maintains Astra's context and speed settings. The release also addresses several bug fixes related to plugin management and routing. As this is a beta release, users should expect potential instability, though it represents the cutting edge of OpenClaw's AI model integration.

### Project Progress

In the last 24 hours, the project merged **360 PRs** and closed **3 issues**. A significant portion of the merged work consists of routine maintenance and refactoring, including the removal of source comments from various channel integrations (Telegram, Slack, SMS) and QA lab plugins. Notable feature and fix PRs include:

*   **PR #218503**: Fixes a CLI issue where `openclaw gateway start` would prompt users to stop a worker immediately after a forced install on macOS.
*   **PR #220659**: Addresses Gateway stalls during app-server shutdown by fixing how `readFile` handles zero-size procfs stat records during forced shutdowns.
*   **PR #220121**: Resolves report field validation errors for JSON-encoded `structured_output` results, closing issue #219985.
*   **PR #220275**: Ensures OpenClaw tools remain available for saved Gemini profiles on CLI 0.60.0 and later.

### Community Hot Topics

The most active discussion today centers on **recently filed bugs** and **documentation gaps**, with several issues created and updated today receiving immediate attention.

*   **#220943** ([Bug, Security](https://github.com/openclaw/openclaw/issues/220943)): A critical regression where exact npm plugin version pins are silently removed after a Gateway restart. This is marked as a beta release blocker and security concern, indicating a need for robust configuration persistence.
*   **#220025** ([P2, Crash Risk](https://github.com/openclaw/openclaw/issues/220025)): Reports a 4-second main-thread `JSON.parse` during shutdown that causes macOS shutdown stalls. This impacts stability and user experience on macOS systems.
*   **#221057** ([Bug, UX Friction](https://github.com/openclaw/openclaw/issues/221057)): Details how the `automations add` command ignores name, description, and session changes when re-run with an existing `--declaration-key`, frustrating users managing cron jobs.
*   **#220891** ([P2, UX Friction](https://github.com/openclaw/openclaw/issues/220891)): Highlights a UI issue where the MCP settings page shows "No tools" for configured servers because the status is incorrectly derived from the selected chat session rather than the server globally.

### Bugs & Stability

Today saw a surge in bug reports, many marked with high severity ratings (diamond lobster, platinum hermit) and focusing on session state and message loss.

*   **#221172** & **#221072**: Both opened today address session database schema issues. #221172 deals with missing pending input tables causing first-input failures, while #221072 concerns cron channels dropping speech/media directives before the final tool call, leading to message loss.
*   **#219120** ([P0, Message Loss](https://github.com/openclaw/openclaw/issues/219120)): A critical bug where Telegram callbacks over 4096 characters poison the ingress spool and block the chat for ~24 hours. This is a severe UX blocker for Telegram users.
*   **#220576** ([P1, System Instability](https://github.com/openclaw/openclaw/issues/220576)): Reports that bursts of transcript updates flood the shared worker pool, causing chat history requests and subagent announcements to fail, along with memory index service timeouts.
*   **#220865** ([P3, Test Failure](https://github.com/openclaw/openclaw/issues/220865)): A test issue where the composer Stop test counts a seed reply and its screen reader announcement as two replies, potentially masking real failures.

Several of these bugs have corresponding fix PRs opened today (e.g., #221167 closes #220945; #220121 closes #219985), indicating an active "fix-forward" cycle.

### Feature Requests & Roadmap Signals

Analysis of today's PRs and Issues reveals several roadmap signals and user-requested improvements:

*   **Persistent Reasoning & Model Integration**: The v2026.12.12-beta.2 release notes explicitly mention "Persistent reasoning" and GPT-6.3 Astra integration. This suggests a roadmap focused on long-horizon task planning and improved AI model handling.
*   **CLI & Gateway Stability**: PRs like #218503 ("wait for the Gateway’s startup worker after install") and #220659 ("reduce Gateway stalls during app-server shutdown") highlight a focus on developer experience (DX) and system reliability during startup/shutdown cycles.
*   **Cross-Platform Support**: Features addressing Gemini CLI compatibility (#220275) and Linux child process OOM scores (#221176) indicate a push for broader platform support and resource management.
*   **Automation & Cron Improvements**: The volume of issues and PRs around `openclaw automations` and cron jobs (#221057, #221037) suggests this is a key area of friction and active development.

### User Feedback Summary

User feedback from today's data paints a picture of a powerful but fragile system undergoing rapid feature iteration.

*   **Stability Anxiety**: Several high-priority bugs (#220025, #220576, #219120) reveal that users are experiencing tangible stability issues, particularly on shutdown, during transcript bursts, and with specific chat integrations (Telegram). There is frustration regarding "silent" data loss (e.g., version pins disappearing, schema markers missing).
*   **UX Friction in Automation**: The repeated reports around `automations add` (#221057, #221037) and control UI behavior (#221037) indicate that while the "cron/automation" power is valued, the operational UX is confusing and error-prone.
*   **Integration Gaps**: The focus on Gemini CLI and Linux processes suggests users are trying to embed OpenClaw into diverse tech stacks, and they are hitting edge cases regarding tool availability and process permissions.
*   **Security & Config Persistence**: The npm plugin version pin regression (#220943) signals a strong user concern that configurations must survive restarts, a basic expectation for a "Gateway" tool.

### Backlog Watch

Several long-standing or recently highlighted issues require maintainer attention to prevent them from blocking releases or frustrating power users:

*   **#212210** (Slow links treated as dead): Open since Dec 4. A critical UX issue for users on high-latency networks (e.g., Tailscale), causing "costly reconnect loops." With 6 comments and ongoing activity, this needs a maintainer decision on heartbeating strategies.
*   **#142770** (Failed 9.2→9.3 upgrade): Open since Sept 9. A P0 release blocker regarding forward-migrated Workshop state and WebChat ACP binding. This old issue has resurfaced recently and needs triage to prevent upgrade path failures.
*   **#220914** (Docs missing options): Created today. A documentation gap regarding `openclaw cron` options (`--declaration-key`, etc.). While low severity, it reflects a need for better CLI discoverability.
*   **#220865** (Composer Stop test double-counting): Open today. A testing artifact that could mask real failures in the composer flow.
*   **#216369** (Doctor-free update): Closed today, but the underlying concern about `openclaw doctor` triggering security sentinels on managed hosts remains a relevant roadmap item for safe update workflows.

---

## Cross-Ecosystem Comparison

Here is the cross-project comparison report.

### 1. Ecosystem Overview
The personal AI agent and assistant open-source ecosystem is currently fragmented into specialized verticals rather than a single monolithic platform. The landscape comprises projects focused on distinct architectural niches: **OpenClaw** dominates as a high-throughput Gateway/CLI framework; **NanoBot** and **PicoClaw** focus on lightweight, embeddable agent runtimes; **Hermes Agent** targets cross-platform consumer desktop experiences; while **NanoClaw**, **ZeroClaw**, and **CoPaw** emphasize infrastructure, memory management, and workflow orchestration. Activity is intense but heterogeneous, with some projects experiencing daily PR surges (hundreds) while others maintain steady, incremental cadences. A unifying trend is the push toward stability and security hardening amid rapid feature iteration, particularly concerning configuration persistence, memory integrity, and cross-platform compatibility.

### 2. Activity Comparison

| Project | Open Issues | Active PRs | Release Status | Health Score |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 20 | 500+ | v2026.12.12-beta.2 (Beta) | Critical (High volume, reactive stabilization) |
| **NanoBot** | 10 | 65 | No recent releases | Stable (High activity, effective maintenance) |
| **Hermes Agent** | 17 | 50 | v1.0.3 Stable + Canary | Active (Rapid iteration, regression focus) |
| **ZeroClaw** | 8 | 50+ | Master branch (RC pending) | High Risk (Security bugs, data loss risks) |
| **NanoClaw** | 1 | 3 | Current release stream | Stable (Incremental modernization) |
| **PicoClaw** | 2 | 6 | Current release stable | Healthy (Quality-of-life focus) |
| **CoPaw** | 6 | 6 | Latest commit (No tag) | Active (Maintenance phase) |
| **LobsterAI** | 0 | 2 | Latest stable | Stable (Low friction, refinement) |
| **Moltis** | 0 | 22 | Development trajectory | Active (Heavy refactoring) |
| **Others (Iron, Null, Zepto)** | 0 | 0 | N/A | Inactive |

### 3. OpenClaw's Position
OpenClaw occupies the "core reference" position in this ecosystem due to its sheer scale of activity and architectural ambition. Its primary advantage over peers is the **Gateway architecture**, which serves as a high-performance bridge between diverse AI models, plugins, and runtime environments, handling complex routing and plugin management that lighter projects (like PicoClaw or NanoBot) typically delegate externally. Technically, OpenClaw differentiates itself by operating at the "systems" level—managing persistent reasoning, npm plugin version pins, and macOS shutdown crashes—whereas competitors focus on agent logic or specific integrations. Community size is exceptionally large, evidenced by 500+ PRs processed in a single day, though this volume correlates with a "reactive stabilization" phase, suggesting the project is scaling faster than its quality-assurance processes can currently absorb.

### 4. Shared Technical Focus Areas
Several critical requirements are emerging across multiple projects, indicating industry-wide pain points:
*   **Configuration & State Persistence:** OpenClaw (#220943), ZeroClaw (#10499), and NanoClaw (#4068) all grapple with ensuring configurations and memory survive restarts or version migrations.
*   **Memory Integrity & Data Safety:** ZeroClaw (#13308, #13309) and NanoBot (#7254, #7256) are heavily focused on preventing "silent" data loss, memory overwrite bugs, and "phantom success" recording in channel deliveries.
*   **Cross-Platform & Gateway Stability:** Hermes Agent (#169222, #169212), OpenClaw (#220025, #218503), and NanoClaw all address OS-specific crashes (macOS, Windows) and shutdown/startup race conditions.
*   **Provider & Model Diversity:** PicoClaw (#3484), NanoBot (#7219), and Hermes Agent (#169214) are actively requesting or integrating additional LLM providers (Aimlapi, SandBase, Gemini/Grok) to reduce vendor lock-in.

### 5. Differentiation Analysis
The projects differentiate sharply by target user and architectural philosophy:
*   **System Integrators vs. End-Users:** **OpenClaw** and **ZeroClaw** are built for system integrators and power users who need deep customization, CLI mastery, and runtime control. In contrast, **Hermes Agent** and **Moltis** target end-users seeking polished desktop applications with graphical interfaces and mobile parity.
*   **Lightweight Runtimes vs. Feature-Heavy Frameworks:** **PicoClaw**, **NanoBot**, and **LobsterAI** prioritize minimal footprints and rapid deployment, often sacrificing granular configurability for ease of use. **OpenClaw** and **ZeroClaw** are feature-dense, acting as comprehensive operating systems for AI agents.
*   **Stability vs. Innovation:** **LobsterAI** and **PicoClaw** exhibit "stable" activity with low issue counts, focusing on bug refinement. **OpenClaw**, **Hermes Agent**, and **Moltis** are in "rapid iteration" modes, accepting higher bug counts in exchange for frequent feature releases and architectural shifts.

### 6. Community Momentum & Maturity
The ecosystem splits into distinct activity tiers:
*   **Rapid Iterators:** **OpenClaw** and **Hermes Agent** show intense, daily velocity (50+ PRs). They are "moving fast and breaking things," prioritizing feature completion over immediate stability, which suits developers wanting access to cutting-edge models but risks production instability.
*   **Steady Maintainers:** **NanoBot**, **PicoClaw**, and **CoPaw** demonstrate balanced activity, merging fixes and features at a sustainable pace (10-65 PRs/month) with healthy issue-to-PR ratios, indicating mature project governance.
*   **Specialized Stabilizers:** **LobsterAI** and **PicoClaw** focus on niche reliability (file handling, proxy stability) with minimal friction.
*   **Inactive/Idle:** **IronClaw**, **NullClaw**, and **ZeptoClaw** show no activity, likely in maintenance mode or abandoned.

### 7. Trend Signals
Several strong industry trends are extractable from the community feedback:
*   **The "Config Persistence" Imperative:** As AI agents become embedded in daily workflows, the expectation that settings, plugin versions, and memory states survive system restarts is hardening. Projects failing at this (like OpenClaw's npm pin removal) face significant user friction.
*   **Memory & Context as a First-Class Concern:** The volume of bugs regarding memory overwrites (#13308), silent failures (#7254), and scope limitations (#4068) signals that "context window" management is moving from an LLM problem to a software engineering problem. Proper serialization, key collision handling, and recall toggles are becoming critical differentiators.
*   **Platform Parity as a Roadmap Driver:** The repeated requests for Gemini/Grok integration (#169214), SandBase support (#7219), and cross-platform CLI behavior (#220275) indicate that "vendor neutrality" and "OS agnosticism" are primary value propositions for users choosing between frameworks.
*   **Security as a Default Requirement:** Issues involving PII masking (#13287), config injection vulnerabilities (#169206), and Windows path protection (#12140) show that the community is no longer treating security as an afterthought but as a foundational requirement for any agent system handling sensitive data or operating system interactions.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

**NanoBot Project Digest - 2026-12-13**

### 1. Today's Overview
NanoBot maintains a high level of development momentum with 65 pull requests and 21 issue updates processed in the last 24 hours. The project shows strong activity across bug fixes, performance optimization, and feature implementation. Despite the high volume of changes, the closed-to-open issue ratio (11:10) suggests effective maintenance, though the open issue count remains substantial, indicating ongoing work to stabilize and expand capabilities. The absence of new releases suggests the team is focused on incremental improvements rather than major version bumps.

### 2. Releases
No new releases were published today. The project remains on its current version, with development activity concentrated on the `main` branch through a high volume of merged pull requests.

### 3. Project Progress
A significant wave of 58 PRs were merged or closed today, reflecting a focused push to resolve outstanding issues and polish existing features. Key areas of advancement include:
*   **MCP & OAuth Stability:** Fixes for OAuth reconnection logic and tool output validation.
*   **Channel Reliability:** Resolved Feishu and Email delivery bugs where failures were incorrectly recorded as successes.
*   **WebUI Polish:** Fixes for in-progress reply restoration and UI layout centering.
*   **Performance:** Substantial optimizations in memory compaction, TUI redraws, and provider event processing.

### 4. Community Hot Topics
The most discussed items today center on critical bug fixes and platform integrations:
*   **Slack DM Ambiguity (PR #7272):** A security and UX priority fixing the issue where `@handle` messages route to the wrong member due to display name matching. This directly addresses user confusion and potential privacy leaks.
*   **Scheduled Task Naming Conflicts (PRs #7270, #7273):** Fixes for tasks named `heartbeat` or `dream` being hijacked by built-in routines, preventing user tasks from executing.
*   **MCP Sign-out Workflow (PR #7274):** Implementation of a "sign out" feature that clears tokens without removing server configuration, resolving the issue where reconnection always reused the existing account.
*   **Feishu/Email Delivery Bugs (PRs #7271, #7273):** Fixes ensuring that failed uploads or missing subjects are properly recorded as errors rather than silent successes.

### 5. Bugs & Stability
Today saw a concentrated effort on stability fixes, with several bugs resolved that impact user trust and reliability:
*   **Email/Feishu "Phantom" Successes:** Two critical bugs (#7254, #7256) where the system recorded messages as "sent" despite delivery failures (missing subject or failed uploads). Fixes in PRs #7271 and #7273 address these recording errors.
*   **MCP Tool Validation (PR #7264):** A fix to prevent the MCP client from mistakenly reconnecting when a tool output violates its schema, which could destabilize sessions.
*   **Cron Tool Parameter Stripping (Issue #7266):** An open bug where the `message` parameter is stripped before reaching the gateway, causing `action="add"` to fail. This is a regression affecting scheduled task reliability.
*   **Over-budget Compaction Crash (Issue #7177):** A crash bug where automatic compaction kills the entire turn due to an `ArchiveError`, rather than gracefully degrading.

### 6. Feature Requests & Roadmap Signals
While most activity was corrective, several user-requested features gained traction:
*   **New Provider Integrations:** Issue #7219 requests adding **SandBase** as a built-in provider, leveraging its OpenAI-compatible API. This signals demand for diverse LLM infrastructure support.
*   **Enhanced Tooling:** Open issues #7215 and #7214 request optional Docker build flags for **ffmpeg, Node.js, yt-dlp**, and **LibreOffice/fonts**. These are essential for agents performing media processing, scripting, or document conversion tasks.
*   **User Experience:** Open issues #7217 (TTS replies) and #7218 (Full-size document previews) in the WebUI highlight user desires for richer multimodal output and better document handling.

### 7. User Feedback Summary
User feedback today paints a picture of a project actively balancing new functionality with rigorous bug fixing. The community is highly engaged with integration reliability:
*   **Reliability Concerns:** The "phantom success" bugs in Email and Feishu channels are a significant pain point, as users lose data or reports silently.
*   **Integration Gaps:** The requests for SandBase and optional Docker dependencies (ffmpeg/Node.js) indicate users want NanoBot to be a more versatile, out-of-the-box agent platform capable of diverse media and web tasks without manual dependency management.
*   **Usability:** The Slack username ambiguity and scheduled task naming conflicts represent "gotchas" that frustrate daily usage, though the rapid deployment of fix PRs suggests a responsive maintainer team.

### 8. Backlog Watch
Several important items require maintainer attention in the backlog:
*   **Issue #6844:** A lingering bug regarding `mimo-v2.6-flash` tool calls failing when schemas contain array-form parameter types. This has been open since Nov 30 and impacts tool usability for specific providers.
*   **Issue #6965:** An open issue regarding the default model shutdown date, `xai_grok` sending new conversation IDs per request, and dual `maxTokens` paths. This requires provider-layer investigation.
*   **PR #7207:** A refactoring PR to pause remote CLI catalogs, created on Dec 12. While important for app stability, it has seen limited discussion and may need maintainer triage to decide on the pacing of automatic listings.
*   **Issue #7266 (Cron tool):** The open bug stripping the `message` parameter is currently blocking scheduled task functionality and warrants prompt attention.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

Here is the project digest for Hermes Agent as of 2026-12-13.

### 1. Today's Overview
Hermes Agent is experiencing a highly active release cycle, with three canary releases published today (December 13, 2026). The project shows intense development velocity, evidenced by 17 issues and 50 PRs updated in the last 24 hours. The stable v1.0.3 release has been promoted across all channels (Desktop, CLI, Docker, and Microsoft Store), while the canary builds suggest continuous feature integration. The activity assessment indicates a project in "rapid iteration" mode, focused on stabilizing the recent v1.0.3 baseline while aggressively addressing backend and platform-specific bugs.

### 2. Releases
**v1.0.3 (Stable):** Released on December 12, 2026, this is a patch release rolling up approximately 372 merged PRs since v1.0.2. It is available across all distribution channels: desktop apps (macOS, Windows, Linux), the Microsoft Store, CLI, Docker, and Hermes Cloud. No breaking changes are noted in the brief description, indicating a conservative stabilization of the existing feature set.
**Canary Builds:** Three canary releases were published today, including `canary.20261213T065224Z-v1.0.3`, signaling ongoing development towards the next major iteration.

### 3. Project Progress
Today saw a massive influx of 50 PRs merged or closed. The majority of activity focused on bug fixes and platform stability:
*   **Windows Stability:** Several PRs addressed Windows-specific issues, including fixing `pm gc` snapshot pruning (`#169223`), preventing Windows cold-start failures when Scheduled Tasks are disabled (`#169222`), and fixing UTF-16 surrogate handling in CLI paste operations (`#169212`).
*   **Infrastructure & SQLite:** PR `#169225` introduced FTS5 integrity checks in the health probe, and `#169217` fixed SQLite generation guards that were falsely halting DELETE-mode stores.
*   **MCP & Auth:** PR `#167899` enabled `hermes mcp login` to work behind header-gated proxies, and `#169220` fixed a credential-file churn issue affecting environment-keyed providers.
*   **Desktop & UI:** PR `#169211` scoped pet animations to the active profile, and `#168548` fixed MCP tool results losing valid content due to off-spec blocks.

### 4. Community Hot Topics
The most discussed issues today reflect user frustration with recent updates and cross-platform consistency:
*   **`#169029`**: A critical bug where `/reasoning full` and `/reasoning clamp` commands fail with `invalid_params` in the Desktop app, despite the help text advertising these words. This highlights a disconnect between the UI registry and the canonical gateway implementation.
*   **`#169219`**: "Mid-session model swap" issues where the incoming model inherits the predecessor's assistant turns, causing context contamination. This is a significant architectural concern for long-running sessions.
*   **`#169206`**: A security concern regarding provider error responses that can inject arbitrary `base_url` or `api_mode` into `config.yaml` via reverse engineering of server error messages.
*   **`#169218`**: Compressed chats exposing physical tip IDs instead of logical chat IDs, leading to "invalid session snapshot" errors for canonical clients.

### 5. Bugs & Stability
The bug report volume is high, with several P2 (high severity) crashes reported today:
*   **SQLite Corruption:** `#169216` describes a generation guard that can permanently halt healthy rollback-journal stores due to residual SHM path changes.
*   **TTS Normalizer:** `#80136` (open since August) remains unfixed, where the TTS text normalizer expands symbols like `%` and `°C` in English regardless of the selected voice language (e.g., French).
*   **Desktop Paste:** `#169207` reports that Cmd+V paste of copied files from Finder/Explorer is silently dropped, though images are handled correctly.
*   **Browser Leaks:** `#169208` details orphaned Chrome children and permanent temp profile folders on Windows, indicating session lifecycle management issues.

### 6. Feature Requests & Roadmap Signals
Feature requests today are sparse but telling. The most notable is `#169214`, requesting the addition of **Gemini Live, Grok Voice, and ElevenLabs** to the Speech Engine picker in the iOS mobile app, aligning it with the Desktop feature set. This suggests the roadmap is currently focusing on parity between mobile and desktop platforms, particularly in the "Voice" and "LLM Provider" domains.

### 7. User Feedback Summary
User sentiment appears mixed but leaning towards stability concerns following the v1.0.3 rollout. While the patch released 372 PRs worth of changes, the immediate community response has been dominated by "regression" bugs—specifically the `/reasoning` command failure and the `config.yaml` injection vulnerability. There is a clear demand for better cross-platform parity (Windows vs. macOS/Linux) and fixes for long-standing quality-of-life issues like TTS normalization and spellchecking, which have been open for months.

### 8. Backlog Watch
Several important items require maintainer triage:
*   **`#169206`** (Security/P3): The "trusted server" injection bug needs urgent review to prevent config corruption.
*   **`#169219`** (P2): The mid-session model swap contamination is a fundamental UX risk for power users.
*   **`#169208`** (P2): Browser session leaks on Windows are causing resource exhaustion; a fix PR exists (`#169221` for vision sandbox paths), but the core browser cleanup logic needs attention.
*   **`#125333`** (P3, Open since September): The "stop re-spawning workers into hard-blocker loops" fix is still open, indicating a persistent dispatcher issue that may be blocking other workflows.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw Project Digest**
**Generated on:** 2026-12-13
**Repository:** sipeed/picoclaw

### 1. Today's Overview
The PicoClaw project shows moderate activity for 2026-12-13, with 6 Pull Requests merged or updated and 2 Issues addressed in the last 24 hours. The project continues its steady rhythm of bug fixes and upstream synchronization. While no new releases were published today, the volume of PR activity indicates ongoing development momentum. The two new Issues touch on AI provider integration and Telegram stability, suggesting the project is expanding its capabilities while maintaining core reliability.

### 2. Releases
No new releases were published today. The project maintains its current release stable, with development focused on PR merges and issue resolution rather than versioned tags.

### 3. Project Progress
Six Pull Requests were updated today, with three merged and three still open. The merged contributions include:
*   **PR #1551:** A merge of fixes from open PRs #1428, #1422, and #1417.
*   **PR #1560:** A merge of fixes from open PRs #1312, #1311, and #1308.
*   **Additional merged PRs** addressed file utility bugs and web snippet handling, reflecting a focus on stability and import consistency.

Three open PRs remain active, targeting file collision avoidance, skill description handling, and DuckDuckGo result integration.

### 4. Community Hot Topics
The most discussed items today are the two newly updated Issues:
*   **Issue #3484 [OPEN]:** Requests an AI/ML API as a named OpenAI-compatible provider. With 3 comments and 0 likes, this reflects community demand for broader LLM provider integration beyond the defaults.
*   **Issue #3477 [CLOSED]:** A Telegram attachment download bug that bypasses proxy settings. Though closed, it garnered 3 comments and highlights a significant stability pain point for users on restricted networks.

The open PRs #3491 and #3490 also represent high-priority community fixes addressing concurrent write safety and import logic.

### 5. Bugs & Stability
Bug activity today is focused on concurrency and import edge cases:
*   **PR #3491** fixes a fileutil collision bug where concurrent goroutines could see the same timestamp, leading to `file exists` errors during simultaneous writes.
*   **PR #3490** resolves a character counting inconsistency for skill descriptions, specifically handling Chinese characters and UTF-8 boundaries during Markdown or ZIP imports.
*   **Issue #3477** (Closed) addressed a Telegram proxy bypass, ensuring file downloads respect channel-level proxy configurations.

No critical crashes or regressions were reported today; the fixes are largely quality-of-life and robustness improvements.

### 6. Feature Requests & Roadmap Signals
The primary roadmap signal is the demand for AI provider diversity. **Issue #3484** explicitly asks for an OpenAI-compatible AI/ML API provider integration, aiming to tap into the 10,000+ model ecosystem of aimlapi.com. This suggests a roadmap trend toward making PicoClaw a more universal AI orchestration tool. Additionally, the DuckDuckGo snippet fix in **PR #3483** indicates ongoing refinement of web search capabilities.

### 7. User Feedback Summary
User feedback today centers on two themes: **integration breadth** and **network reliability**. The AI/ML API request (#3484) represents users wanting to access a wider variety of models without leaving the PicoClaw interface. The Telegram proxy issue (#3477) underscores a need for consistent network tooling, particularly for users in regions or networks with restricted internet access. Overall, the community appears engaged, valuing both the addition of new AI services and the reliability of existing communication channels.

### 8. Backlog Watch
Several items warrant maintainer attention in the backlog:
*   **PR #3483** (Open, updated 2026-12-02): Fixes DuckDuckGo snippet alignment with results. This has been open for over a week and affects search result integrity.
*   **Issue #3484** (Open, updated 2026-12-12): The AI/ML API provider feature request. Given the volume of users on the aimlapi platform, this is a high-impact feature request that may require maintainer triaging to assess scope and feasibility.
*   **PR #2810** (Closed, updated 2026-12-12): A massive upstream sync and forward-port of customizations. While closed, the scale of this merge (1095 commits) is a major maintenance milestone that the team has just completed.

**Project Health Assessment:** Healthy. Active PR merges, targeted bug fixes, and clear community-driven feature requests indicate an project maintaining momentum and addressing user needs systematically.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw Project Digest
**Date:** 2026-12-13  
**Project:** NanoClaw (github.com/qwibitai/nanoclaw)  
**Analysis Window:** Last 24 hours (2026-12-12 to 2026-12-13)

---

## 1. Today's Overview
NanoClaw exhibits moderate developmental activity with 3 PRs merged/closed and 1 open issue updated today. The project remains in active development, focusing on infrastructure modernization and OneCLI integration. A single open issue regarding Google Docs scope limitations persists, while the community advances container stability and core lifecycle management. Overall project health appears stable with meaningful forward momentum in tooling updates.

## 2. Releases
No new releases were published today. The project maintains its current release stream without version bumps in the observed period. Users should expect incremental updates through the PR pipeline rather than major version releases.

## 3. Project Progress
Three PRs were processed today:
- **#4674**: Merged feat(add-onecli): move to OneCLI 3 — Advances the OneCLI gateway from 1.45 to 3, introducing vaults/services/agent sessions architecture with backward compatibility for existing installs.
- **#4467**: Merged [area/core] fix: drain host sweep before shutdown — Implements lifecycle improvements preventing host sweep scheduling during shutdown, with 52 passing tests across 8 files.
- **#4673**: Closed chore(container): refresh Debian layer for Chromium 156.0.8078.149 — Security update refreshing APT packages for Chromium dependencies.

## 4. Community Hot Topics
The most significant community discussion centers on **Issue #4068** ([OPEN] [capability] Support OneCLI 2.x gateway needed for Google Docs edit scope), updated today (2026-12-13). With 3 comments, this issue addresses the critical limitation where OneCLI 1.42.0 only requests `drive.file` and `drive.readonly` scopes, preventing Google Docs editing capabilities. The underlying need is clear: users require full Google Workspace editing functionality, which demands OneCLI 2.x or 3.x gateway support.

**PR #4674** also represents high community interest as the direct solution to the OneCLI version progression problem discussed in the issue.

**Links:**
- Issue #4068: https://github.com/nanocoai/nanoclaw/issues/4068
- PR #4674: https://github.com/nanocoai/nanoclaw/pull/4674
- PR #4467: https://github.com/nanocoai/nanoclaw/pull/4467

## 5. Bugs & Stability
No critical bugs or crashes were reported in the last 24 hours. The closed PR #4467 actually improves stability by implementing proper host sweep drainage before shutdown, preventing potential resource leaks. PR #4673 addresses container security by updating Chromium dependencies to resolve CVE-associated versions. The project demonstrates good maintenance hygiene with proactive stability fixes rather than reactive bug reports.

## 6. Feature Requests & Roadmap Signals
The roadmap clearly signals OneCLI modernization as the primary focus. The progression from OneCLI 1.42.0 → 1.45 → 3 represents a strategic migration path. Feature development appears centered on:
- Gateway compatibility (OneCLI versions)
- Google Workspace integration scope expansion
- Container/security hardening

The merged PR #4674 moving to OneCLI 3 suggests this is the intended future state, potentially rendering Issue #4068's OneCLI 2.x requirement as an intermediate step.

## 7. User Feedback Summary
User pain points center on Google Docs integration limitations. The community appears technical and willing to adopt newer OneCLI versions, as evidenced by the merge of #4674. However, the Google Docs scope restriction in Issue #4068 represents a functional blocker for users requiring document editing capabilities. Container reliability and security updates receive less attention than gateway functionality but are consistently maintained.

## 8. Backlog Watch
**Long-unanswered Issue:** Issue #4068 has accumulated 3 comments over ~2 months (created 2026-10-09, updated 2026-12-13) without resolution. This requires maintainer attention as it blocks Google Docs editing functionality.

**Needing Maintainer Review:**
- Issue #4068: Needs decision on OneCLI version strategy (2.x vs 3.x) and Google Docs scope configuration
- The OneCLI migration path in PR #4674 may resolve this, but the issue's specific Google Docs scope requirements need explicit addressing

**Links:**
- Issue #4068: https://github.com/nanocoai/nanoclaw/issues/4068
- PR #4674: https://github.com/nanocoai/nanoclaw/pull/4674

---
*Digest generated from GitHub API data. Activity metrics reflect 24-hour window ending 2026-12-13.*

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
**Date:** 2026-12-13
**Source:** netease-youdao/LobsterAI

## 1. Today's Overview
The LobsterAI project experienced a quiet day in terms of issue activity, with zero issues updated in the last 24 hours. However, the project saw two pull request updates, indicating steady development momentum. One PR was merged/closed, and one remains open. The absence of new releases and issues suggests the team is focusing on integrating recent changes rather than addressing immediate bug reports. Overall, project health appears stable, with development activity shifting toward feature implementation and refinement.

## 2. Releases
No new releases were published today. The project continues to operate on its latest stable version, with development occurring directly on the main branch through pull requests.

## 3. Project Progress
Two pull requests were updated today:
*   **PR #3387 (Closed):** A significant feature addition merging the "DSH plugin workbench and runtime governance" functionality. This PR advanced the project's plugin architecture, adding navigation capabilities, import controls, and health/inventory management for DSH plugins. It reflects a focus on extensibility and plugin ecosystem governance.
*   **PR #3388 (Open):** A bug fix/feature refinement targeting file picker functionality. This PR fixes the "open file pickers in the session workspace" issue, ensuring that the "Add File" dialog starts in the current session workspace when a directory is available. It addresses user workflow continuity within the session context.

## 4. Community Hot Topics
The most active item today is **PR #3388**, which has garnered attention for its focus on improving the file selection user experience. The underlying need highlighted by this PR is the improvement of session-local file management and workflow continuity. Users expect file operations to respect the current context of their session workspace rather than defaulting to system root directories. The lack of comments on the PR suggests it may be a targeted technical fix or awaiting final review/merge validation.

## 5. Bugs & Stability
No bugs or stability issues were reported in the last 24 hours (0 issues updated). The only stability-related activity is the fix in **PR #3388**, which resolves a usability friction point regarding file picker paths. No crashes or regressions were noted in the issue tracker today.

## 6. Feature Requests & Roadmap Signals
While no new feature requests were opened today, the merged **PR #3387** provides clear signals about the project roadmap. The addition of "plugin workbench navigation" and "runtime governance" indicates a strategic move toward a more modular, plugin-based architecture. This suggests the roadmap is moving toward giving users more control over plugin behavior, health monitoring, and tool disclosure within sessions. Users can expect future iterations to likely build upon this governance framework.

## 7. User Feedback Summary
User feedback, as reflected in today's PR activity, centers on two main themes:
1.  **Workflow Integration:** The need for file operations (`Add File`) to be contextual to the active session workspace (`#3388`).
2.  **Extensibility:** A demand for a robust plugin system with governance tools to manage third-party extensions and tool usage (`#3387`).

Satisfaction appears to be driven by the team's ability to implement granular controls (like default paths and plugin health checks), while dissatisfaction or pain points likely stem from the complexities of managing a growing plugin ecosystem without centralized governance—something the recent merge directly addresses.

## 8. Backlog Watch
**PR #3375** is the referenced underlying issue for the current activity. Although not active today, it is the reason **PR #3388** exists. Maintainers should ensure that the changes in #3388 fully resolve the workspace directory targeting issues outlined in #3375 to close the loop on that feature request. Additionally, with zero open issues, the backlog is currently clear of urgent maintenance items, allowing the team to focus on the newly opened PR #3388 and the recently merged #3387.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

### 1. Today's Overview
The Moltis project exhibits high developer activity for a research-grade AI assistant framework, with 22 Pull Requests merged or updated in the last 24 hours (1 merged, 21 still open). Despite the high volume of changes, no new releases were published today. The repository is currently in a state of active refactoring and feature integration, focused on unifying the v2 desktop architecture, improving cross-platform session management (Android, iOS, macOS), and stabilizing gateway infrastructure. The "open" issue count stands at zero, suggesting that the recent activity is primarily driven by PR merges and refinements rather than bug triage.

### 2. Releases
No new releases were published today (2026-12-13). The project remains on its development trajectory without a tagged release since the last recorded update.

### 3. Project Progress
Significant progress was made on the "v2 desktop" roadmap, with 11 PRs merged or updated focusing on the integration of desktop agents, guest sessions, and relay infrastructure. Key advancements include:
*   **Guest Session Management:** PRs #1381, #1383, and #1384 implemented the binding of virtual Mac tools to authorized chat turns and added prerequisites verification for Mac installs/boots.
*   **Cross-Platform Onboarding:** PR #1378 introduced "Use this Mac" and "Use this computer" flows for local setup, while PR #1370 added native Android support for server-owned sessions.
*   **Infrastructure & Costs:** PR #1375 integrated DigitalOcean cost review into the Desktop interface, and PR #1367 enabled running persistent gateways over SSH on existing Docker hosts.
*   **Stability:** PR #1388 resolved a critical single-tenant Microsoft Teams OAuth issue (`AADSTS700016`), improving cross-tenant bot reliability.

### 4. Community Hot Topics
The most active PRs today center on the "Moltis v2" convergence. PR #1389, though open, highlights a high-visibility UI polish effort—refreshing the desktop app icon and onboarding mascot to align with the new v2 branding. Additionally, PR #1388 addresses a fundamental OAuth configuration pain point for Microsoft Teams integration, indicating a community need for robust multi-tenant identity management. The convergence of PRs #1369 through #1387 represents the "stacked" feature branches that form the core of the v2 roadmap, indicating a maintainer-driven effort to unify disparate development paths.

### 5. Bugs & Stability
No bugs or crashes were reported in the last 24 hours (0 issues updated). However, the merged PR #1388 is critical for stability, fixing a `AADSTS700016` error that prevented single-tenant Microsoft Teams bot tokens from acquiring JWTs when `tenant_id` was configured without `oauth_tenant`. This suggests that while no new crashes occurred, the team is actively resolving configuration-level integration bugs to ensure cross-platform stability.

### 6. Feature Requests & Roadmap Signals
The activity is heavily weighted toward "feat" (feature) merges, specifically around **virtual Mac guest management** and **cross-platform client support**. The merged PRs signal a roadmap focused on:
*   **Remote Desktop Virtualization:** The ability to provision, boot, and control virtual Mac agents via chat interfaces (PRs #1379, #1381).
*   **Platform Parity:** Bridging the gap between desktop, mobile (Android/iOS), and web clients for session management.
*   **Infrastructure Abstraction:** Moving away from proprietary provider locks toward SSH-based and SSH-gateway models (PR #1367, #1380).

### 7. User Feedback Summary
User feedback, as reflected in the PR activity, paints a picture of a project transitioning from a concept/prototype to a usable, multi-platform tool. The primary pain points involve the complexity of initial setup and the management of "guests" (virtual machines). Users appear to desire a seamless experience where virtual Mac resources are reserved and managed entirely through natural language chat commands, with the system handling the underlying SSH, Docker, and Virtualization.framework complexities. The shift toward "single-tenant" and "guest" models suggests users are looking for isolated, secure, per-session environments rather than shared infrastructure.

### 8. Backlog Watch
**PR #1389 (Refresh Icon/Mascot):** While cosmetic, this PR is open and may be blocking a "v1" or "release candidate" polish phase if the maintainers insist on UI consistency before merging broader v2 features.
**PR #1370 (Android Native Client):** This is a critical backlog item for mobile users. As of today, it remains open and is essential for users wishing to manage sessions directly from Android devices.
**Issue Backlog:** With 0 open issues, the "backlog" consists of the merged PRs awaiting final review or release tagging. Maintainers should watch the convergence of the `#1366` through `#1387` branch series, as these represent the "whole" v2 feature set that will likely dictate the next major release.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest
**Date:** 2026-12-13
**Repository:** [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw)

## 1. Today's Overview
CoPaw (QwenPaw) shows moderate development activity with **6 open issues** and **6 merged/closed PRs** pushed today. The project is currently in an active maintenance phase, focusing on CLI stability, console tooling, and mobile expansion. The issue count remains stable at 6, while PRs demonstrate a healthy merge-to-open ratio of 1:1, indicating effective maintainer triage. Key themes today revolve around fixing port-binding edge cases (`--port 0`), stabilizing test environments, and expanding offline capabilities.

## 2. Releases
No new releases were published today. The project remains on the latest commit `daf4fbcc6ebaf3936bdf51ccac465cd2aa51932d`. Users are advised to track the `main` branch for the most recent bug fixes and features, as the development cycle is currently faster than the release tagging schedule.

## 3. Project Progress
**Merged/Closed PRs (6 items):**
*   **CLI Stability:** PR #9230 (`fix(cli): publish the bound port before standalone app startup`) and #9228 (`fix(channels): avoid duplicate Date on WebSocket upgrades`) directly address runtime crashes and WebSocket handshake failures caused by port misconfiguration.
*   **Test Stability:** PR #9235 stabilized the `ToolsPage` load-recovery dialog specs in the Console, resolving intermittent test timeouts.
*   **Documentation:** PR #9213 guided parallel foreground delegation for multi-agent workflows.
*   **Channel Polish:** PR #8871 fixed Discord code-fence balancing in text chunking.

**Features Advanced:**
*   **Backup Optimization:** PR #9233 (`feat(backup): make conversation history optional`) is a significant quality-of-life improvement allowing users to migrate settings and skills without snapshotting large conversation histories.
*   **GPU Acceleration:** PR #8649 (`feat(local-models): add llama.cpp GPU controls and runtime auto-update`) continues to roll out GPU support for local model execution, a major performance enhancer for power users.

## 4. Community Hot Topics
*   **#9231 [Feature]: Make scroll continuation-summary model configurable** (3 comments) — This is the most discussed issue today. Users want the "scroll continuation-summary" model to be configurable via a `summary_model` slot or by reusing the `decision_model`. This highlights a pain point where the summary generation is unnecessarily coupled to the conversation's primary model, potentially wasting resources or conflicting with user preferences for specialized summarization.
*   **#7976 [Feature]: Official QwenPaw mobile app** (2 👍) — A long-standing request for an official Android app. While a community unofficial client exists, the maintainers have not yet committed to official mobile maintenance, indicating a gap between the desktop/server focus and mobile usability.
*   **#9233 [Feature]: Make conversation history optional for backup** (0 comments, just opened) — A highly requested feature that was just merged, showing the maintainers' responsiveness to user workflow needs.

## 5. Bugs & Stability
*   **#9220 [Bug]: `app --port 0` leaves the Relay target at port 0** — A critical runtime bug where specifying `--port 0` causes the Relay local API target to retain the unbound port value, breaking channel ingress. **Fix:** PR #9230 was merged today to address this exact issue.
*   **#9234 [Bug]: AI Code Review leaves old approvals pending** — A GitHub Actions workflow issue causing failure notifications 30 days post-PR closure. This is a systemic CI stability bug rather than a user-facing crash.
*   **#9232 [Bug]: ToolsPage load-recovery tests timed out** — An intermittent test failure in the Console CI environment, already addressed by the merge of PR #9235.

## 6. Feature Requests & Roadmap Signals
*   **Offline Image Editing:** Issue #9236 requests an offline `image-edit` tool (resize, crop, rotate, convert, compress) for workspace images. This signals a trend toward making QwenPaw a fully self-contained agent environment that doesn't rely on external APIs for basic image manipulation.
*   **LLM GPU Controls:** The merged PR #8649 indicates an active roadmap to enhance local model performance via GPU acceleration (llama.cpp/MLX), suggesting the next release cycle will focus on power-user hardware optimization.
*   **Mobile App:** The enduring popularity of #7976 suggests an official mobile roadmap item, though likely scoped for a future release after core stability fixes.

## 7. User Feedback Summary
Users are actively balancing **power and usability**. The merged PR #9233 regarding optional backup history suggests users with large contexts want efficient state management. The focus on `#9231` (configurable summary models) indicates a desire for granular control over agent cognition, moving away from "one model fits all" defaults. There is a clear demand for **offline first** capabilities (image tools, local GPU controls) and **cross-platform** access (the push for a mobile app), suggesting QwenPaw is positioning itself as a versatile local AI infrastructure tool.

## 8. Backlog Watch
*   **#8649 [Open, Under Review]:** While merged today, this PR was created on 2026-11-09 and took over a month to merge. It represents the "llama.cpp GPU controls" feature. Maintainers should monitor the dependent PRs #8647 and #8648 to ensure the full GPU feature set is released cohesively.
*   **#7976 [Open]:** This mobile app request has been open since September 2026. Given the project's current focus on CLI and Console fixes, a dedicated maintainer or contributor may be needed to shepherd this feature to avoid it languishing in the backlog.
*   **#9236 [Open]:** The offline image edit tool is newly opened. It requires design discussion regarding the scope of "offline" capabilities versus API-dependent features.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest
**Date:** 2026-12-13
**Repository:** [github.com/zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)

## 1. Today's Overview
ZeroClaw exhibits high daily activity with **8 open issues** and **50 open PRs** updated in the last 24 hours. The project is in an active development phase, merging significant runtime, channel, and memory infrastructure changes. A notable trend is the concentration of security-critical bug fixes and config validation work alongside new feature rollouts for webapp channels and memory control. The volume of merged PRs (2 closed today) suggests a push toward stabilizing recent enhancements before the holiday period.

## 2. Releases
No new releases were published today. The project remains on the master branch with active PRs targeting the next release candidate.

## 3. Project Progress
**Merged/Closed PRs (2 items):**
*   **PR #10499:** Fixed config validation to prevent persistent config writes from proceeding if the candidate value is invalid. This is a core stability fix that validates config before live updates, backup state changes, or on-disk bytes are modified.
*   **PR #12140:** Updated `default_forbidden_paths()` to cover Windows profile secrets, fixing hard-coded English path spellings that left system or relocated profile directories unprotected on Windows.

**Feature Advances:**
*   **Memory Infrastructure:** PRs #13317, #13318, and #13310 address SQLite memory overwrites, auto-recall toggles, and autosaved input clogging recall slots.
*   **Channel & Gateway:** PRs #13316, #13315, and #13313 add retention windows, markdown support, and an opt-in private webapp chat channel MVP.
*   **Skills & Runtime:** PR #12744 enables passing literal arguments to executables without a shell, and #13141 documents the associated ADR-016 exception.

## 4. Community Hot Topics
*   **#13318 [OPEN]** (0 comments): "feat(memory): per-agent switch to turn off automatic memory recall" - Introduces `[agents.<alias>.memory] auto_recall` (default `true`), allowing users to disable the injected `[Memory context]` block for specific agents. Reflects growing demand for granular memory control.
*   **#13310 [OPEN]** (0 comments): "fix(memory): prevent SQLite from silently overwriting superseded memories" - Critical bug fix ensuring that when an agent reuses a key, the old text is properly invalidated rather than silently overwritten while keeping exclusion links.
*   **#13305 [OPEN]** (1 comment): "Forgejo Git channel silently drops mentions in PR conversation comments" - Reports that mentions like `@bot-login` never reach the agent despite `mention_only = true` and enabled transport, with no log emission.
*   **#12816 [OPEN]** (2 comments): "Wrap factory-built providers in VisionOverrideProvider only when vision is set" - Discusses reverting wrapper behavior changed in #9720, indicating API surface stability concerns.
*   **#13150 [OPEN]** (0 comments): "refactor(providers): wrap a factory-built provider only when vision is set" - Stacked on a memory retire response cache branch, retargeting wrapper logic to master.

## 5. Bugs & Stability
**High Severity Bugs Reported Today:**
*   **#13308 [OPEN]**: "memory clear also deletes another agent's memory that has the same key" (Severity: S0 - data loss / security risk). On SQLite backend, two agents storing a memory under the same key results in `zeroclaw memory clear --key X` deleting rows the user did not select.
*   **#13309 [OPEN]**: "A note that contains a snapshot key heading line is split into two memories on recovery" (Severity: S2 - degraded behavior). Bodies containing lines matching the `### 🔑 key` format are treated as the start of a new memory during recovery.
*   **#9284 [OPEN]**: "config flush can overwrite concurrent writes" (Severity: high, Priority: p1). `RpcDispatcher::flush_config` clones config under a read lock and saves, risking race conditions with concurrent writers.
*   **#13287 [OPEN]**: "Opt-in masking of personal identity numbers in requests to model providers" (Severity: S2). Tool output containing passport numbers, NII, or social security numbers reaches model providers verbatim.

**Fix PRs Exist:** #13310 addresses the SQLite overwrite bug; #10499 addresses config validation stability.

## 6. Feature Requests & Roadmap Signals
*   **Per-Agent Memory Recall Control:** #13318 signals a clear roadmap item to allow disabling automatic memory recall per agent, moving beyond the current global `memory_recall_limit = 0` approach.
*   **Webapp Channel Maturity:** The trio of PRs #13313, #13315, and #13316 (private chat, markdown, retention) indicates the webapp channel is graduating from MVP to feature-complete tooling, with user-controlled history retention (default 24h) being a key pain point.
*   **Provider Wrapping Rationalization:** The discussion around #12816 and #13150 suggests an ongoing effort to refine when `VisionOverrideProvider` wraps are applied, likely tied to response caching and identity marking work.

## 7. User Feedback Summary
*   **Data Safety & Recovery:** Users are reporting critical data loss risks (#13308, #13309) related to SQLite memory key collisions and snapshot recovery parsing. There is dissatisfaction with the current "silent overwrite" behavior and the lack of safeguards when memories are shared across agents.
*   **Platform Integration Gaps:** The active discussion on #12041 (Gitea/Forgejo parity) and #13305 (Forgejo mention drops) highlights that users on non-GitHub forges feel like second-class citizens, with missing event coverage and broken mention handling.
*   **Security & Privacy:** There is strong demand for #13287 (masking PII) and #12140 (Windows path protection), indicating users are increasingly conscious of what data is sent to model providers and how local secrets are protected.
*   **Usability:** The webapp channel feedback focuses on "chat composition" stability (#12206) and "jump to latest" navigation (#13303), suggesting the UI is a focal point for improving daily driver usability.

## 8. Backlog Watch
*   **#13308 (S0 - Data Loss):** Open since today. **Urgent.** The bug where `zeroclaw memory clear --key X` deletes memories belonging to other agents sharing the same key is a severe security and data integrity risk. Requires immediate maintainer triage.
*   **#9284 (High Risk - Config Race):** Open since 2026-07-23. **Needs Maintainer Attention.** A high-priority bug regarding `RpcDispatcher::flush_config` potentially overwriting concurrent writes has been open for months with 7 comments but no resolution. This is a systemic runtime stability issue.
*   **#13305 (Forgejo Mentions):** Open since today. **Needs Maintainer Attention.** The silent dropping of mentions in PR conversation comments for the Forgejo provider needs investigation, likely involving the event polling interval and comment parsing logic.
*   **#13103 (Dependabot Bumps):** Open since 2026-12-06. Low urgency but represents the automated dependency maintenance workload. The 7-package bump in the `/web` directory is standard housekeeping.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*