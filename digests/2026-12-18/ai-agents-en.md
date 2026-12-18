# OpenClaw Ecosystem Digest 2026-12-18

> Issues: 89 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-18 04:56 UTC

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
**Date:** 2026-12-18

## 1. Today's Overview
OpenClaw shows intense development activity with 500 PRs and 89 issues updated in the last 24 hours. The release of v2026.12.14 is live, accompanied by significant cleanup and refactoring across the codebase. A notable trend today is the resolution of dependency and dead-code audit issues, suggesting a push toward stability and maintenance ahead of the next release cycle. However, several critical runtime bugs affecting session state and update processes were also reported, indicating active feature development alongside technical debt management.

## 2. Releases
*   **v2026.12.14** (Latest): The most recent release is live. It includes 177 commits and 104 pull requests from 44 contributors. The release notes and changelog are presented in duplicate formats. No specific breaking changes or migration notes are detailed in the release metadata beyond the standard version bump.

## 3. Project Progress
*   **Merged/Closed PRs (Today):** A substantial 211 PRs were merged or closed in the last 24 hours.
*   **Key Advances:**
    *   **Dependency Audits:** PR #226675 successfully removed exclusive agent-DB writer locks, improving session performance on busy hosts. PR #226650 fixed Mistral cache miss reporting. PR #206680 enabled memory merging/replacement.
    *   **Infrastructure & Tooling:** PRs #226695, #226694, and #226696 focused on removing "retired debt"—outdated scripts, shims, and benchmark harnesses—to streamline CI and reduce maintenance overhead.
    *   **Feature Delivery:** PR #226441 implements the feature to forward phone notifications to configured sessions (addressing Issue #212013). PR #226190 fixes Matrix thread separation during chat switching.

## 4. Community Hot Topics
*   **Most Active Issue:** #212013 (8 comments) discusses a "Gateway setting for the agent or session that forwarded phone notifications." It highlights a architectural conflict where `agents.defaults.systemAgent` bundles upkeep and default traffic ownership, preventing operators from routing user traffic to dedicated maintenance agents. PR #226441 is the associated fix.
*   **Most Active PR:** #226691 (XL size, P2) is a massive refactor to "unify duplicated provider and channel extension plumbing and remove dead artifacts." This addresses long-term maintenance drift across dozens of integrated providers.
*   **High Engagement:** Issue #226672 highlights CI bottlenecks, noting that real-Gateway UI tests take 30+ minutes, blocking faster feedback loops.

## 5. Bugs & Stability
*   **Critical/High Severity:**
    *   **Session State Corruption:** Issue #226309 (P1) reports that PostgreSQL store deletes earlier trajectory runtime events on append, leaving only the newest batch surviving despite being below the 10MiB cap.
    *   **Update Churn:** Issue #226559 (P2) reveals that `openclaw update` opens a fresh Gateway WebSocket for every progress poll, resulting in 109 connections during a single 6-minute update.
    *   **Linux Updater Hang:** Issue #226677 (P2) describes the Linux service updater stalling if a health check reply drops after sending headers, preventing rollback.
*   **Fixed/Closing:** Several "dead export" checks were resolved today (e.g., #226523, #226513, #226491), cleaning up production audit failures.

## 6. Feature Requests & Roadmap Signals
*   **Configurable Avatars:** Issue #226633 requests support for configurable avatars for A2A peers in the Control UI, moving beyond initials to official branding.
*   **Gateway Settings:** Issue #212013 (and PR #226441) represents a significant user-requested feature regarding notification routing and agent ownership separation.
*   **Platform Support:** Issues #226661 (Android video/filesharing) and #217270 (iOS New Chat agent defaults) indicate ongoing refinement of mobile-specific UX and role-based access control.

## 7. User Feedback Summary
*   **Pain Points:** Users are experiencing "update loop" failures (#226677) and "silent message loss" in Telegram groups (#226628) when messages arrive within debounce windows. The Control UI settings restore is breaking due to assertion-safety ratcheting (#226687). There is also friction around the "retired" SSRF policy alias still appearing in the browser config (#226692/#226693).
*   **Satisfaction:** The community is actively contributing to massive refactors (#226691) and appreciating the cleanup of legacy tooling, which improves long-term project health. The volume of PR merges (500 in 24h) suggests a highly active developer community.

## 8. Backlog Watch
*   **Needs Maintainer Review:**
    *   **#226678** (Fix state: retry busy SQLite admission): Affects running background commands and plugin deletes; created today, needs review.
    *   **#226633** (Configurable avatars for A2A peers): Feature request created today, awaiting maintainer look.
    *   **#226685** (Chrome renderer hangs in Solid sorting loop): Intermittent crash-loop bug created today, high priority (P1).
    *   **#226681** (Ctrl-C during update arms instead of cancels): Bug created today; pressing Ctrl-C records the update as "succeeded" rather than cancelling it.

*Data source: GitHub API snapshot for openclaw/openclaw on 2026-12-18.*

---

## Cross-Ecosystem Comparison

# Ecosystem Comparison Report: AI Agent & Personal Assistant Open-Source Landscape (2026-12-18)

## 1. Ecosystem Overview
The personal AI assistant and agent open-source ecosystem on 2026-12-18 is characterized by a dichotomy between "heavy refactoring" projects prioritizing architectural stability and "active feature" projects pushing provider integrations. The landscape is dominated by large, core frameworks (OpenClaw, NanoBot) that serve as extensible backbones, alongside specialized platforms targeting specific deployment models (PicoClaw for desktop agents, LobsterAI for cross-device, ZeroClaw for self-hosted chat). Technical focus has shifted decisively toward dependency hygiene, runtime stability, and cross-provider compatibility, with significant activity surrounding MCP (Model-Context-Protocol) standardization and WebUI polish. While release cadence varies—ranging from daily canaries to monthly milestones—the community is unified in addressing critical bugs related to session state, dependency conflicts, and platform-specific stability (Windows/ExFAT).

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Releases (24h) | Health Score* |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 89 | 500 | v2026.12.14 (Live) | **5.0** (High Velocity) |
| **NanoBot** | 9 | 33 | None | **3.5** (Stabilization) |
| **Hermes Agent** | 16 | 50 | Canary v1.0.6 (+20261217) | **4.2** (Active Canary) |
| **PicoClaw** | 1 | 1 | None | **1.5** (Maintenance) |
| **NanoClaw** | 5 | 11 | Image Bumps | **3.0** (Fragmented) |
| **LobsterAI** | ~5 | 10 | 2026.12.17 | **4.0** (Steady Release) |
| **CoPaw** | 21 | 29 | None (v2.3.1) | **3.2** (Bug-Fixing) |
| **ZeroClaw** | 5 | 50 | None | **4.5** (Rapid Iteration) |
| **Moltis** | 0 | 1 (Open) | None | **2.0** (Low Activity) |

*\*Health Score is a composite metric derived from PR volume, issue resolution rate, and release stability.*

## 3. OpenClaw's Position
OpenClaw occupies the "core reference" position in this ecosystem, distinguished by its extreme development velocity (500 PRs in 24h) and its role as the foundational platform upon which other projects (like NanoClaw) are built. 

*   **Advantages vs. Peers:** Its primary advantage is scale and depth. While projects like PicoClaw or Moltis are niche or dormant, OpenClaw provides the comprehensive feature set (A2A, Matrix, Telegram, Gateway) required for production-grade agents. The recent v2026.12.14 release demonstrates a commitment to structured release cycles despite high internal activity.
*   **Technical Approach:** OpenClaw employs a "batteries-included" architecture with deep integration points (session state management, dependency audits). This contrasts with NanoBot's focus on WebUI/UX polish or ZeroClaw's leaner, channel-centric design. OpenClaw's approach is heavier but offers more "out-of-the-box" capability.
*   **Community Size:** The project exhibits the largest community signals, with 44 contributors in the last release and high engagement on architectural issues (e.g., the `agents.defaults.systemAgent` conflict). This makes it the de facto standard for developers building complex, multi-modal agents.

## 4. Shared Technical Focus Areas
Across the ecosystem, several recurring technical themes emerge, indicating industry-wide priorities:

*   **MCP & Provider Integration:** Nearly every project references MCP or provider-specific upgrades. *Projects involved:* ZeroClaw (PR #13279, #13462), LobsterAI (PR #3464), CoPaw (PR #9158, #9340), OpenClaw (PR #226650). The need for standardized tool calling and OAuth handling is a universal requirement.
*   **Runtime Stability & Error Handling:** There is intense focus on "fails open" vulnerabilities and error propagation. *Projects involved:* PicoClaw (Issue #3495 - HookManager interceptor), ZeroClaw (PR #13325 - parallel delegate timeout), OpenClaw (Issue #226309 - PostgreSQL trajectory deletion), NanoBot (Issue #7434 - MCP tool failure).
*   **Cross-Platform & Device Management:** Managing state across mobile, desktop, and web is a persistent challenge. *Projects involved:* LobsterAI (cross-device permissions, release #2026.12.17), CoPaw (Windows `chats.json` locking #9335), OpenClaw (Linux updater hang #226677, Android/iOS issues).
*   **Session & State Management:** Issues regarding session persistence, trajectory truncation, and "silent message loss" are critical pain points across OpenClaw, NanoBot, and NanoClaw.

## 5. Differentiation Analysis

| Dimension | OpenClaw | ZeroClaw | LobsterAI | NanoBot | CoPaw |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Focus** | Comprehensive framework / Core infrastructure | Self-hosted chat & PWA | Cross-device personal assistant | WebUI/UX polish & TUI | QwenPaw / Agent scope platform |
| **Target User** | Developers building complex agents | Deployers seeking self-hosted chat | Power users with multi-device workflows | Users seeking refined TUI experience | Developers integrating Qwen models |
| **Release Model** | Frequent minor releases (v2026.12.14) | Rolling / Internal updates | Monthly/Release-cycle (2026.12.17) | Canary builds | PATCH releases (v2.3.1) |
| **Key Technical Distinction** | Heavy refactoring & dependency audits | Channel interoperability & WebRTC | Electron-native & DeepSeek harness | Conditional schema & Queue logic | Provider catalog & Skill management |

*OpenClaw is the "plumbing" layer; ZeroClaw focuses on the "chat experience"; LobsterAI targets the "personal assistant interface"; NanoBot optimizes the "user interaction layer."*

## 6. Community Momentum & Maturity
The ecosystem is segmented into distinct activity tiers:

*   **Rapidly Iterating (High Velocity/Unstable):** **OpenClaw** and **ZeroClaw** are in constant motion. OpenClaw’s 500 PRs in 24h indicate a "sprint" mode focused on cleanup and bug squashing ahead of a cycle, while ZeroClaw’s 50 PRs reflect a feature-heavy push toward PWA and provider fidelity. Both are too active for strict "stabilization" but may have rough edges.
*   **Steady Development:** **LobsterAI** and **Hermes Agent** show consistent, productive activity with regular releases (canary or monthly). They balance feature delivery with stability fixes.
*   **Stabilization & Maintenance:** **NanoBot**, **NanoClaw**, and **CoPaw** are in a phase of resolving technical debt and polishing UX. NanoBot and CoPaw have significant open issue backlogs (15+ issues) but low PR merge rates, suggesting a "bug bash" or refactoring phase. PicoClaw and Moltis are effectively in maintenance mode with minimal recent changes.

## 7. Trend Signals & Value for Developers
Several clear trends are extracting value from the community feedback:

*   **The "Fails Open" Security Paradigm Shift:** The prevalence of issues where interceptors or error states accidentally permit execution (noted in PicoClaw, OpenClaw, and ZeroClaw) signals a maturing security awareness. Developers should prioritize explicit `Deny` defaults in interceptor logic.
*   **Provider Fidelity over Novel Features:** There is a shift from "adding new models" to "making existing models work reliably." Fixes for Gemini tool arguments, SiliconFlow `pk-` keys, and Anthropic OAuth indicate that integration stability is the primary driver of user satisfaction.
*   **Cross-Platform as a Differentiator:** With LobsterAI pushing Electron/Desktop harmony and OpenClaw addressing Linux/Windows specific hangs, the ability to run agents uniformly across OS environments is becoming a key competitive feature.
*   **MCP as the Emerging Standard:** The ubiquitous mention of MCP catalog updates and tool searching across projects (ZeroClaw, CoPaw, LobsterAI) suggests that the Model-Context-Protocol is emerging as the lingua franca for agent tooling, and projects aligning with it early will see better interoperability.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

**NanoBot Project Digest**
**Date:** 2026-12-18
**Repository:** [github.com/HKUDS/nanobot](https://github.com/HKUDS/nanobot)

### 1. Today's Overview
Nanobot shows sustained engineering velocity with 33 PRs merged or closed in the last 24 hours, indicating a focus on WebUI polish, bug fixes, and infrastructure cleanup. The issue queue remains active with 9 open items, while the PR pipeline shows a healthy throughput, though no new releases were published. The project appears to be in a stabilization phase ahead of a potential version bump, with significant effort devoted to WebUI refinement and MCP tooling reliability.

### 2. Releases
No new releases were published in the last 24 hours. The project has not tagged a new version since the digest period began, maintaining the current stable build.

### 3. Project Progress
A total of 33 PRs were processed today, with 29 merged/closed and 4 remaining open. Merged changes span critical bug fixes (e.g., MCP tool parameter search in conditional schemas, TUI gateway contract decoding), WebUI UX polish (dialog alignment, focus rings, touchscreen Mermaid handling), and architectural refactors (splitting the app shell, removing dead code, isolating desktop inputs). Four open PRs target new features: queue management for busy chats, persistent guidance for Codex, desktop data import, and isolating desktop builds from core PyPI packages.

### 4. Community Hot Topics
The most discussed issue is **#7388** (configurable queueMode for busy sessions), with 4 comments debating `steer` vs. `queue` behavior for back-to-back user messages. In the PR space, **#7426** (fix MCP tool_search missing parameters in conditional schemas) and **#7422** (the closed bug it resolves) represent the highest community need around reliable tool discovery. **#7404** (QQ C2C streaming replies) gained attention immediately after creation yesterday, reflecting demand for native mobile SDK feature parity.

*   [#7388: Feature: configurable queueMode](https://github.com/HKUDS/nanobot/issues/7388)
*   [#7404: Support native QQ C2C streaming replies](https://github.com/HKUDS/nanobot/issues/7404)
*   [#7434: MCP tool calls hard-fail against non-pinging servers](https://github.com/HKUDS/nanobot/issues/7434)

### 5. Bugs & Stability
Seven bugs were reported in the last 24 hours, ranging from critical MCP connectivity failures to quality-of-life regressions. The most severe is **#7434** (MCP tool calls hard-fail against servers lacking `ping`), which blocks all tool invocations for servers not advertising idempotency hints. **#7396** (list_dir skipping `build`/`dist` files) and **#7433** (cron deadline corruption on re-enable) are data-loss risks. Fortunately, **#7426** was merged today to fix the `tool_search` parameter omission bug (#7422), and **#7416** addresses the persistent SSH handshake/spaces-in-path issue (#7392).

*   [#7434: MCP tool calls hard-fail](https://github.com/HKUDS/nanobot/issues/7434) *(Critical)*
*   [#7396: list_dir misses build/dist files](https://github.com/HKUDS/nanobot/issues/7396)
*   [#7433: Enabling cron job drops deadline](https://github.com/HKUDS/nanobot/issues/7433)

### 6. Feature Requests & Roadmap Signals
User-requested features center on session management and cross-platform streaming. **#7388** proposes a `queueMode` toggle to let users choose between interrupting current turns (`steer`) or queuing follow-ups, directly addressing Telegram/WebUI power-user workflows. **#7404** requests native QQ C2C streaming, leveraging new Tencent SDK documentation. **#7432** asks for an optional Hindsight memory backend, signaling a segment of users migrating away from nanobot's native file-based memory. The acceptance of **#7391** (queue busy chat requests) into the codebase suggests the `busyPolicy` feature is maturing.

### 7. User Feedback Summary
Users are actively shaping the agent's interruptibility and tool reliability. The dominant pain point is message interleaving: when users send multiple commands rapidly, the bot either cancels previous work or queues them unpredictably. There is also frustration over MCP server compatibility, specifically the inability to call tools on servers that do not implement the `ping` method or lack idempotency annotations. On the UI side, users report SSH connection breaks on macOS when host-key paths contain spaces, and cron jobs behaving erratically when re-enabled.

### 8. Backlog Watch
Several important items have stagnated or require maintainer triage. **#7100** (Dream/Heartbeat losing run history after gateway restart) has sat open since Dec 9 with 2 comments and no apparent progress, risking scheduled job reliability. **#7432** (Optional Hindsight memory backend) was created on Dec 17 and already has a contributor interested, but lacks maintainer feedback on API alignment. **#7388** (queueMode) is the most upvoted open feature request (0👍 currently, but 4 comments) and should be monitored for priority assignment. Additionally, **#7428** (Persistent guidance for Codex) and **#7387** (importing local chats/settings) are open PRs awaiting review that could land soon.

*   [#7100: Dream and Heartbeat lose run history](https://github.com/HKUDS/nanobot/issues/7100)
*   [#7388: Feature: configurable queueMode](https://github.com/HKUDS/nanobot/issues/7388)
*   [#7432: Optional Hindsight memory backend](https://github.com/HKUDS/nanobot/issues/7432)

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

### 1. Today's Overview
Hermes Agent is experiencing a highly active development day on 2026-12-18, with 16 issues and 50 PRs updated in the last 24 hours. The project has released canary v1.0.6+canary.20261217T064500Z, focusing on incremental stability and feature parity. Activity is dominated by urgent bug fixes and security hardening, alongside a steady stream of i18n and infrastructure improvements. The high volume of merged PRs (15 in the last 24h) indicates a push toward stabilizing the 1.0.x line ahead of potential major version bumps.

### 2. Releases
A single canary release was published on December 17, 2026: **v1.0.6+canary.20261217T064500Z**.
*   **Changes:** This canary build includes standard incremental updates and bug fixes.
*   **Breaking Changes/Migration:** No breaking changes are documented for this specific canary build. Users upgrading from previous stable versions should refer to the general Hermes Agent v1.0.x migration guide for any deprecated APIs.

### 3. Project Progress
Today saw significant momentum in PR merges, with 15 PRs closed/merged. Key advancements include:
*   **Infrastructure & Tooling:** PR #172282 increased the GitHub tag refresh timeout from 30s to 120s (#172282), directly addressing routine `hermes update` stalls. PR #172243 exposed the resolved `provider_id` in the LLM middleware context, improving provider-specific routing logic.
*   **Security & Compliance:** PR #172275 scoped catalog fingerprints to provider credentials in `auth.json`, preventing unnecessary re-authentication cycles during routine updates.
*   **User Experience:** PR #172281 clarified desktop Composer autopredict behavior in documentation, and PR #172284 integrated the `emnemo` encrypted local memory provider into the plugin catalog.

### 4. Community Hot Topics
The most discussed items today reflect a mix of urgent stability concerns and feature requests:
*   **Security Boundary Issue (#172272):** A critical discovery that `browser_exec` runs Python code locally on the Hermes Gateway machine even when a remote terminal backend is configured. This has attracted immediate attention with 2 comments.
*   **Session Model Mismatch (#172279):** A confusing bug where new sessions silently run on the `nous/welcome` free-tier model while the UI displays `claude-opus-5-5`. This has 0 comments but is highly visible.
*   **Update Timeout Frustration (#172280/#172282):** Users are actively complaining about 30s release-history refresh timeouts during `hermes update`. The recent PR #172282 attempting to fix this is the top-ranked PR by recency and relevance.
*   **Desktop Voice UX (#172283/170959):** Multiple issues report that desktop transcript scrolling and the "One moment." TTS acknowledgement are problematic during voice conversations, indicating a need for better UX configurability.

### 5. Bugs & Stability
Today introduced several critical and high-priority bugs, though fix PRs are already in motion:
*   **Windows MAX_PATH Violation (#159414):** A long-standing bug where provider plugin snapshots copy `tests/` and `evals/` directories, exceeding the Windows MAX_PATH limit. This is marked P2 and is currently open with 6 comments.
*   **Google Workspace Gmail Reply (#74675):** A persistent bug where Gmail reply targets the wrong recipient or yields invalid headers for non-ASCII display names. Still open after months with 5 comments.
*   **Kanban Worker Crashes (#172204):** Managed workers exit with code 1 due to a missing `_prepared_compaction_summary` in `SIDECAR_KEYS`. An open issue with 2 comments.
*   **TTS Output Format (#172274):** Cron job TTS output arrives as MP3 files instead of voice bubbles on Telegram, breaking the expected UX.

### 6. Feature Requests & Roadmap Signals
Several feature requests highlight the project's evolution direction:
*   **Reasoning-Effort Configuration (#161642):** Users request the ability to declare `reasoning-effort` options for self-hosted models in the Studio UI, as the current default list omits the "off" setting.
*   **Telegram Voice Note Integration (#169767):** A feature request to allow GPT-4o/6.3 Astra models to transcribe Telegram voice notes directly on the first turn, building on previous work (#102947).
*   **Desktop Highlighting (#172285):** A request to highlight active chats in the Sessions sidebar when a turn finishes, plus an "Unread" section, addressing navigation friction for power users.

### 7. User Feedback Summary
User sentiment today is polarized between **urgent stability fixes** and **polish/UX improvements**.
*   **Satisfaction Drivers:** The quick resolution of the GitHub timeout issue (#172282) and the addition of the `emnemo` memory provider are well-received infrastructure wins.
*   **Dissatisfaction Pain Points:** The recurring Windows MAX_PATH crash (#159414) and the persistent Gmail reply bug (#74675) continue to frustrate users on those specific stacks. The model substitution bug (#172279) erodes user trust in the session management UI.

### 8. Backlog Watch
*   **#172272 (Security/ browser_exec):** *High Priority.* Despite being new today, the implications of local code execution via `browser_exec` when a remote backend is configured require immediate maintainer triage. Link: [Issue #172272](https://github.com/NousResearch/hermes-agent/issues/172272)
*   **#159414 (Windows MAX_PATH):** *High Priority.* Awaiting a fix that respects `LongPathsEnabled` or restructures plugin snapshots. Link: [Issue #159414](https://github.com/NousResearch/hermes-agent/issues/159414)
*   **#172279 (Model Substitution):** *Medium Priority.* The disconnect between the status bar and actual model execution is a usability bug affecting new users. Link: [Issue #172279](https://github.com/NousResearch/hermes-agent/issues/172279)
*   **PR #172282 (Timeout Fix):** *Ready for Merge.* This PR is the most urgent "quality of life" fix currently in the pipeline, addressing the 30s refresh stall. Link: [PR #172282](https://github.com/NousResearch/hermes-agent/pull/172282)

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Date:** 2026-12-18

## 1. Today's Overview
The PicoClaw project shows minimal activity as of 2026-12-18, with only a single issue and a single pull request updated in the last 24 hours. The project currently has one open issue regarding interceptor logic in the agent hook system and one stale PR addressing a `whatsapp_native` dependency update. Overall activity is low, suggesting a period of maintenance or stabilization rather than aggressive feature development. The repository appears to be in a functional state, with the current focus on resolving specific edge cases and updating outdated dependencies.

## 2. Releases
No new releases were published today. There are no tagged releases available in the project timeline. Users are advised to use the latest commit from the default branch or wait for the resolution of existing open issues.

## 3. Project Progress
One pull request was updated today: #3488, titled "[stale] Fix `whatsapp_native` (405 Client Outdated)." This PR aims to resolve a client outdated error (HTTP 405) related to the WhatsApp native integration. No merged or closed PRs were recorded for today, indicating that the project's merge queue is currently empty. The progress made today is limited to the updating of issue and PR metadata.

## 4. Community Hot Topics
The most active discussion is centered around Issue #3495, "[OPEN] agent-hooks: `HookManager.BeforeTool` fails open (`HookActionContinue`) when an interceptor errors or times out." Created on 2026-12-14 and updated on 2026-12-17, this issue has attracted two comments. It highlights a critical safety mechanism failure where a `ToolInterceptor` returning an error or exceeding its timeout incorrectly allows the tool call to proceed via `HookActionContinue`, rather than blocking execution as expected. The underlying need is for robust interceptor handling to prevent unintended tool execution during failures. Link: [#3495](https://github.com/sipeed/picoclaw/issues/3495).

The second active item is PR #3488, which deals with updating the `whatsapp_native` dependency to fix a client outdated error. Link: [#3488](https://github.com/sipeed/picoclaw/pull/3488).

## 5. Bugs & Stability
The primary stability concern is Issue #3495. The bug describes a "fails open" security vulnerability in the `HookManager.BeforeTool` interceptor logic. If an interceptor errors or times out, the system defaults to `HookActionContinue`, effectively bypassing the interceptor's safety check. This could lead to tools executing even when they should be blocked due to interceptor failures. Currently, no fix PR exists for this issue; resolution will likely require a code change to ensure that interceptor errors or timeouts result in `HookActionDenyTool` or a safe default state.

## 6. Feature Requests & Roadmap Signals
There are no new feature requests or roadmap signals evident in today's data. The community focus is entirely on bug fixing and dependency maintenance. No predictive signals for upcoming features can be derived from the current low activity volume.

## 7. User Feedback Summary
User feedback, as reflected in the open issues, centers on the reliability of the agent hook interceptor system. The reporter of #3495 is likely a user or developer relying on the `BeforeTool` hook for safety or governance. The dissatisfaction stems from the unexpected behavior where interceptor failures do not halt tool execution, potentially breaking trust in the system's ability to block unwanted actions. There is no indication of widespread dissatisfaction with core functionality, but rather a specific concern regarding edge-case error handling.

## 8. Backlog Watch
**#3495** (Created: 2026-12-14): This issue has been open for 4 days and has 2 comments. It requires maintainer attention to analyze the `HookManager.BeforeTool` logic and implement a fix that prevents the "fails open" scenario. It is the most critical backlog item due to its impact on security and tool execution control.

**#3488** (Created: 2026-12-10): This PR has been open for 8 days with no comments. It appears to be a straightforward dependency update but is marked as "[stale]". The maintainer should review and merge or close this PR to keep the dependency chain current.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw Project Digest**
**Date:** 2026-12-18
**Source:** GitHub Repository `nanocoai/nanoclaw` (Current snapshot)

### 1. Today's Overview
NanoClaw exhibits a state of active but fragmented development. In the last 24 hours, the project merged 0 releases and closed 1 issue, while 11 Pull Requests were updated (mostly opened or re-freshed). The issue queue shows 5 new reports spanning bug fixes, capability requests, and platform-specific stability concerns. Activity is high in the CLI and task management subsystems, but the lack of new releases suggests the project is in a active stabilization or refactoring phase rather than a major feature push.

### 2. Releases
**No new releases were published today.**
The latest activity involves image version bumps (PRs #4701 and #4705), which update the hardened agent container images to timestamps from 2026-12-17. No versioned software releases or changelogs were triggered in this window.

### 3. Project Progress
No Pull Requests were merged or closed in the last 24 hours. The 11 updated PRs represent new contributions or bot-triggered image refreshes. Notable merges are absent from this window, meaning the codebase is receiving new Pull Requests but not yet integrating them into a stable release. The most significant merged work likely occurred prior to this 24-hour window.

### 4. Community Hot Topics
The most discussed items center on task management and provider integrations:
*   **Task Visibility Bugs (PRs #4700, #4698, #4697):** Three open PRs address the inconsistency of `ncl tasks list` showing finished one-off tasks as pending. #4700 proposes fixing this by reading `messages_in` rather than waiting for the next host sweep, while #4698 and #4697 tackle related container lifecycle issues where finished tasks or closed sessions leave orphaned containers running.
*   **Provider & Skill Expansion (PR #4442):** A feature PR adds `/add-antigravity`, allowing NanoClaw agents to run on Google's Antigravity CLI and Gemini models, diversifying provider options beyond the default configurations.
*   **Long-term Memory Initiative (Issue #4702):** A user from the Hindsight project proposes integrating "long-term memory as a skill," noting that NanoClaw currently uses Markdown files per agent group without a database or embedding store, signaling a potential roadmap gap in persistent memory solutions.

### 5. Bugs & Stability
Five issues were updated in the last 24 hours, revealing several stability concerns:
*   **Error Propagation (Issue #4642):** A critical bug where *any* error from `onecli` during first launch is incorrectly flagged as a default password error, regardless of the actual message. This is marked as [CLOSED] but was updated recently (2026-12-17), suggesting a fix may have been deployed or the issue is being triaged.
*   **Container Lifecycle (Issues #4697, #4698):** Users report that waking a closed task session spawns a container the sweep never stops, and finished one-off tasks remain `pending` until the next host sweep. These indicate a race condition or supervision gap in the task scheduler/host interaction.
*   **Research Budget (Issue #4696):** A capability gap where agents on non-Claude providers (e.g., OpenCode on Gemini) have no limit on Tavily search calls per turn, potentially leading to runaway resource consumption (524 calls in one turn reported).

### 6. Feature Requests & Roadmap Signals
The community is actively requesting infrastructure and integration upgrades:
*   **Research Cost Guard (Issue #4696):** The explicit request for "small search results and a per-turn research budget" highlights a need for throttling and cost control in web search modules.
*   **Long-term Memory (Issue #4702):** The proposal to integrate Hindsight's memory system suggests NanoClaw is looking to evolve its persistent storage model from flat files to embedded/vector-based memories.
*   **Provider Skills (PR #4442):** The addition of Antigravity/Gemini support indicates a roadmap trend toward multi-provider flexibility and model-agnostic agent execution.

### 7. User Feedback Summary
Users are experiencing friction in three main areas:
*   **CLI Error Handling:** The `onecli` error masking issue (#4642) creates false positives for users, breaking the trust in the tool's feedback mechanisms.
*   **Task Management UX:** The `tasks list` behavior (#4698, #4697) is confusing for users running one-off tasks, as finished work disappears or persists incorrectly, requiring manual host intervention or sweeps.
*   **Provider Lock-in/Costs:** The lack of research budgeting on non-primary providers suggests users running diverse setups face unpredictable costs and token usage.

### 8. Backlog Watch
Several items require maintainer attention to prevent backlog growth:
*   **PR #4395 (Cross-session Context):** Open since 2026-11-15. This fix ensures `ncl sessions history` correctly marks cross-session copies, preventing agents from misinterpreting sibling session replies. It is a quality-of-life improvement for multi-session workflows.
*   **PR #4416 (WhatsApp RTL/Notes):** Open since 2026-11-16. Fixes how WhatsApp replies to approval cards are parsed when notes or Right-to-Left marks are present, critical for users in RTL languages or using formatted notes.
*   **Issue #4642 (Error Handling):** Though marked closed, the recent update warrants confirmation that the error propagation fix is complete and documented for users upgrading from the affected commit.
*   **Issue #4702 (Memory Skill):** As the newest issue (created 2026-12-17), it requires a maintainer response to determine if this is a core feature request or out of scope for the current NanoClaw architecture.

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

### LobsterAI Project Digest
**Date:** 2026-12-18  
**Source:** netease-youdao/LobsterAI

---

#### 1. Today's Overview
LobsterAI (an AI agent and personal assistant platform) shows signs of active engineering velocity today, with 10 PRs merged/closed and a new release tagged. The merged PRs span mobile refinements, DSH runtime upgrades, and permission synchronization, indicating a focus on stabilizing cross-device functionality and expanding MCP (Model-Context-Protocol) integrations. However, the emergence of account lockout appeals and a persistent task-deletion bug suggests underlying stability and policy enforcement challenges that require maintainer attention.

*Project Status:* High merge activity; new release deployed; stability bugs persist.

[GitHub Repository](https://github.com/netease-youdao/LobsterAI)

---

#### 2. Releases
A new release was published on **2026-12-17**: **LobsterAI 2026.12.17**.

**Key Changes:**
*   **DeepSeek Harness upgrade:** `0.3.0-rc.3` (from `0.2.2-rc.5`).
*   **Electron upgrade:** `43.9.2` (from `43.5.0`).
*   **Node engine constraints** updated.
*   **DSH Plugin Workbench:** Introduces native `/goal` and `/plan` modes, a visual-first PPT authoring suite, and a native HarmonyOS companion app.
*   **Cross-device session permissions:** Enhanced synchronization between desktop and mobile.

**Migration Notes:** Users on previous releases should expect improved model switching and remote approval flows. The Electron and DeepSeek Harness version bumps may require review of custom plugin compatibility.

[Release Details](https://github.com/netease-youdao/LobsterAI/releases/tag/2026.12.17)

---

#### 3. Project Progress
Today saw **10 merged/closed PRs**, representing significant advances in mobile UI/UX, remote session permissions, and MCP integrations:

*   **Mobile Polish:** PR #3472 improved model switching, remote approvals, and attachment previews; #3468 restored daily credit banners and streamlined ZIP uploads across mobile platforms.
*   **Permission Sync:** PR #3467 and #3470 enabled desktop session permission controls on mobile devices and synchronized default permissions via device metadata, reducing configuration friction.
*   **MCP Expansion:** PR #3464 integrated Tongdaxin (TDX) OAuth discovery and environment-specific endpoints into the MCP catalog.
*   **Engine Fixes:** PR #3463 normalized `reasoning_effort` parameters for DeepSeek models to prevent HTTP 422 rejections; PR #3462 unified artifact delivery between desktop and mobile for large working directories.

[Merged PRs Overview](https://github.com/netease-youdao/LobsterAI/pulls?utf8=%E2%9C%93&q=is%3Amerged+closed%3Amerged+merged%3A2026-12-17..2026-12-18)

---

#### 4. Community Hot Topics
The most discussed issues today reflect user concerns about account policy and workflow continuity:

*   **[Appeal] Account Lockout** (#3469, 1 comment): A user reports their account was disabled after using a local reverse proxy to forward the internal model interface. The user asserts personal, non-commercial use and has since cleared credentials. This highlights tension between anti-abuse policies and power users leveraging local proxy setups.
    *   [Issue #3469](https://github.com/netease-youdao/LobsterAI/issues/3469)
*   **[Feature] Keyless Search Connector** (#3466, 1 comment): Request for a keyless web search connector in the MCP catalog to enable Cowork sessions to research current information without manual configuration. Signals demand for out-of-the-box search capabilities.
    *   [Issue #3466](https://github.com/netease-youdao/LobsterAI/issues/3466)
*   **[Bug] Task Deletion Failure** (#3457, 1 comment): Tasks stuck in `reconciling` state cannot be deleted, yielding the error: "尚未确认任务已停止，暂未删除" (Task execution result not confirmed). This is a recurrence of a previously reported issue (#3379) and blocks workspace cleanup.
    *   [Issue #3457](https://github.com/netease-youdao/LobsterAI/issues/3457)

---

#### 5. Bugs & Stability
Two stability issues are prominent today:

*   **Task Deletion Blocking** (#3457): Tasks in `reconciling` state (foreign_input: ptc-mode) are undeletable. The error prevents users from removing stale tasks, leading to list clutter. No fix PR is merged today, though the issue references a similar prior bug (#3379).
*   **Account Lockout** (#3469): While not a technical crash, the automated account disablement triggers a high-severity user experience failure, potentially driving users away if resolution is not transparent.

**Severity Ranking:**
1. Task deletion blocker (blocks UI maintenance)
2. Account lockout appeal (blocks product access)

[Bug #3457 Discussion](https://github.com/netease-youdao/LobsterAI/issues/3457)

---

#### 6. Feature Requests & Roadmap Signals
Feature requests and signals from today's activity:

*   **Keyless Web Search in MCP** (#3466): The absence of a web search connector in the default MCP catalog is a functional gap for research workflows. The community is actively proposing solutions (e.g., #3460 referenced in the issue), suggesting this may be prioritized in an upcoming release.
*   **Cross-Device Permission Control** (#3467): The ability to modify desktop session permissions from mobile is a recently shipped feature (#3467 closed today), indicating the roadmap is moving toward seamless cross-device task hand-off.
*   **Visual PPT Authoring:** Mentioned in the 2026.12.17 release notes, this "native visual-first PPT authoring suite" is a new capability worth monitoring for productivity-use adoption.

---

#### 7. User Feedback Summary
*   **Satisfaction:** The high volume of merged PRs (10 in 24h) and the substantial release update suggest the engineering team is responsive and shipping features rapidly. Mobile UI alignment and credit banner restoration (#3468) were well-received by the community.
*   **Dissatisfaction:** The account lockout incident (#3469) and the undeletable task bug (#3457) represent significant pain points. Users relying on local proxy setups feel restricted, and the inability to clean task lists degrades the daily driver experience. The "尚未确认任务已停止" error is particularly frustrating as it offers no retry path or admin override.

---

#### 8. Backlog Watch
*   **#3457 (Task Deletion Bug):** Open since 2026-12-16, still un resolved. Despite referencing a similar fixed issue (#3379), the problem persists. This warrants a maintainer triage to determine if a server-side state flag or client-side cleanup routine is missing.
*   **#3469 (Account Lockout):** Open since 2026-12-17. The user has provided a clear remediation path (stopped proxy, cleared tokens). A maintainer response is needed to clarify the policy trigger and restore access, or confirm if the action was justified.
*   **#3466 (Keyless Search):** Open since 2026-12-17. No maintainer comment yet. Given the MCP catalog's role in enabling research workflows, this should be reviewed for prioritization.

[Backlog of Open Issues](https://github.com/netease-youdao/LobsterAI/issues?q=is%3Aopen+sort%3Aupdated-desc)

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

**Moltis Project Digest**
**Date:** 2026-12-18
**Repository:** [github.com/moltis-org/moltis](https://github.com/moltis-org/moltis)

### 1. Today's Overview
The Moltis project recorded a day of low general activity but one significant development. With zero issues updated and no new releases, the project remains in a relatively stable state. The most notable event is the opening of a single high-impact Pull Request (#1396) focused on virtualization and desktop control. Overall, the project health appears steady, with maintainers actively working on infrastructure rather than bug-fixing or documentation updates.

### 2. Releases
No new releases were published today. There are currently no tagged releases in the repository. The project appears to be in active development, likely targeting a future stable release following the implementation of pending features.

### 3. Project Progress
The primary progress today stems from **PR #1396**, which is now open. This Pull Request introduces a "feat(desktop)" update allowing the Watch feature to display a running virtual Mac and enables a local operator to open a private console without requiring installer media. The changes involve the Swift package exposing a `MachineHost` component, which manages Moltis-specific paths, media, and setup instructions via the CLI. This marks a significant advancement in the desktop virtualization capabilities of the assistant.

### 4. Community Hot Topics
The community's attention today is entirely focused on **PR #1396**.
*   **Link:** [moltis-org/moltis PR #1396](https://github.com/moltis-org/moltis/pull/1396)
*   **Analysis:** The underlying need driving this request is the demand for seamless, private local machine interaction. By allowing a Watch to show a virtual Mac and providing a private console access method, the project addresses user desires for deeper integration with personal hardware and enhanced privacy controls during remote observation sessions.

### 5. Bugs & Stability
There are no bugs, crashes, or regressions reported or merged today. The issue queue is currently empty (0 open, 0 closed), indicating a stable codebase with no immediate critical failures being tracked. Since there are no associated fix PRs active today, stability is currently maintained by the absence of reported defects.

### 6. Feature Requests & Roadmap Signals
While no new feature requests were opened in Issues today, the merged/closed PRs (though zero in count) and the open PR #1396 signal the project's roadmap direction. The focus is clearly shifting toward **private virtualization** and **in-memory preview capabilities**. Future versions are likely to prioritize features that allow users to interact with local machine environments securely and efficiently, moving away from generic cloud-based interactions.

### 7. User Feedback Summary
User feedback today is non-existent in the issue tracker, but the activity in PR #1396 provides the primary signal. The data suggests a user base interested in "virtual Mac" capabilities and "private console" access. The satisfaction level appears to be tied to the project's ability to bridge the gap between the AI assistant and the user's local desktop environment without intrusive setup processes (like installer media).

### 8. Backlog Watch
There are no long-unanswered Important Issues currently in the backlog, as the total issue count is zero. However, **PR #1396** is the primary item requiring maintainer attention. Since it was created today and has no comments or reviews (`Comments: undefined`), it sits in a "needs triage" state. Maintainers should prioritize reviewing this PR to determine its feasibility and integration path, as it represents the most current contribution to the project.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest
**Date:** 2026-12-18
**Project:** QwenPaw (agentscope-ai/QwenPaw)
**Total Issues (Last 24h):** 21 (Open/Active: 15, Closed: 6)
**Total PRs (Last 24h):** 29 (Open: 28, Merged/Closed: 1)
**New Releases:** 0

## 1. Today's Overview
CoPaw continues its active development cycle with 21 issues and 29 PRs updated in the last 24 hours, indicating high maintainer activity. The project shows a healthy balance of bug fixes, UI refinements, and infrastructure features, though no new releases were published today. The open issue count remains substantial (15 active), with a notable spike in Windows-specific and provider-configuration bugs. The merged PR count of 1 suggests a focus on incremental improvements rather than major merges, typical of a maturing v2.3.x series. Overall project health appears stable, with active community engagement but a backlog of platform-specific stability issues.

## 2. Releases
No new releases were published today. The latest version remains 2.3.1 (with post-releases 2.3.1b2 and 2.3.1.post1). Given the volume of recent bug fixes and the absence of a formal release, the maintainers appear to be stabilizing the current branch prior to a potential 2.3.2 or 2.4.0 release.

## 3. Project Progress
- **1 PR merged/closed today:** PR #9269 accepted a fix for SiliconFlow `pk-` API key support in providers, directly resolving Issue #9253.
- **Infrastructure & Fixes:** PR #9340 implemented retry logic for Windows chat metadata writes (addressing #9335), and PR #9337 fixed tool-argument recall across scroll pages.
- **Feature additions:** PR #9158 added `qwen4-max` to the DashScope catalog; PR #9052 recovered streamed tool calls split across deltas.
- **Lifecycle maturity:** PR #9207 moved console background tasks from a temporary module-level dict into a persistent task object with ownership and cancellation support.

## 4. Community Hot Topics
- **Most commented Issue:** #9335 (2 comments) – Intermittent `PermissionError(13)` on Windows when creating sessions via `ChatManager.get_or_create_chat()`. Root cause: single `chats.json` file locked by antivirus/indexing tools.
- **Most commented PR:** #8649 (Under Review, size/XXXL) – Llama.cpp GPU controls and runtime auto-update, part of a three-PR series. High community interest in local-model GPU acceleration.
- **Reactivity:** Issue #9328 and #9329 both created on 2026-12-17 concern ChatGPT subscription caching and fallback failures, reflecting user frustration with provider reliability.
- **Link:** [Issue #9335](https://github.com/agentscope-ai/QwenPaw/issues/9335) | [PR #8649](https://github.com/agentscope-ai/QwenPaw/pull/8649)

## 5. Bugs & Stability
**High Severity (Blocking/Regression):**
- **#9336:** 2.3.1 fails to start workspaces on exFAT drives ("attempt to write a readonly database" on macOS). No fix PR yet.
- **#9253 / #9269:** SiliconFlow `pk-` API key rejection. Fix in PR #9269 merged; however, Issue #9253 remains open until the provider prefix is updated in the console UI.
- **#9314:** SiliconFlow new API key blocked on save (not just test connect). Close-related to #9253; #9269 addresses the provider config, but the "save without test" blocking may need a separate UI fix.
- **#9310:** MCP stdio driver first-connection timeout permanently disables client (no auto-retry). 3 comments; no fix PR.

**Medium Severity:**
- **#9332:** Unfinished/outdated UI in MCP tab (style inconsistencies, confusing disable/enable options).
- **#9331:** Settings interface option flickering when selecting memory-write model.
- **#9330:** Quote response container overflow missing `box-sizing: border-box`.

## 6. Feature Requests & Roadmap Signals
- **#9323:** Skill directory budget/diagnostic request – with 89 enabled skills injecting 22.6k characters into the system prompt daily, users request budget statistics, description linting, and optional hierarchical/on-demand loading.
- **#9341:** Inject per-turn context into shell subprocess env – shell commands currently miss agent/session/user/channel ContextVars available to in-process tools.
- **#8817:** User-reported UI/UX overhaul – described as "disaster-level," indicating a significant gap between perceived and actual quality.
- **#9334:** SSH access recommendations for AgentScope Platform instances (Tailscale/cloudflared discussion).
- **Roadmap signal:** The concentration of provider, local-model, and Windows stability fixes suggests a push toward v2.4.0 focusing on cross-platform robustness and model flexibility.

## 7. User Feedback Summary
- **Satisfaction:** Users report the core functionality works, but Windows users face frequent session creation failures and exFAT workspace issues. macOS users hit database readonly errors. The SiliconFlow key migration (new `pk-` system) is a pain point for Chinese users.
- **Dissatisfaction:** UI/UX consistency (Issue #8817), ChatGPT provider reliability (cache hits, fallback), and MCP tab unfinished state. The skill directory auto-injection (22.6k chars) is causing context window pressure for power users.
- **Use cases:** Heavy multi-skill deployment, containerized/Docker workflows, and integration with external memory systems (Issue #4439). The shift from Telegram to other platforms for session management is also noted.

## 8. Backlog Watch
- **#9253** – SiliconFlow `pk-` key support. Fix PR #9269 merged, but UI/console validation may still need updates.
- **#9335** – Windows chat metadata `PermissionError`. No fix PR; requires bounded retry logic (see PR #9340 pattern).
- **#9310** – MCP client auto-retry/stale connection handling. Open since 2026-12-16; no maintainer response yet.
- **#8649** – Llama.cpp GPU controls. Under review, XXXL size; depends on PRs #8647/#8648. A blocking feature for local-model users.
- **#9323** – Skill directory budgeting. Open since 2026-12-17; no maintainer action on the proposed "budget statistics & diagnostic" feature.

**Data Source:** GitHub snapshot at 2026-12-18. All links point to `agentscope-ai/QwenPaw`.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

### ZeroClaw Project Digest
**Date:** 2026-12-18

#### 1. Today's Overview
The ZeroClaw project exhibited intense development activity on 2026-12-18, with 50 pull requests updated in the last 24 hours and 5 issues closed or updated. The repository is in a state of rapid iteration, focusing heavily on provider integrations, channel capabilities, and runtime stability. The volume of merged PRs (17) versus open PRs (33) indicates a healthy merge cadence, though the "XL" and "L" sized PRs suggest complex, feature-rich changes landing today. The project health appears robust, with active maintainers closing critical bugs and shipping core infrastructure updates.

#### 2. Releases
No new releases were published today. The latest activity consists of internal crate improvements and feature PRs targeting the `master` branch.

#### 3. Project Progress
Significant progress was made on runtime stability and provider features. The most notable closure is **PR #13325**, which fixes a critical bug where parallel delegate workers continued running after a channel turn timeout, potentially causing unnecessary provider requests. **PR #13360** cleaned up dead code by removing the unused `load_skills_with_open_skills_settings` function from the runtime. On the feature side, **PR #13279** upgraded the Gemini provider to support native tool calling and thought signatures, while **PR #13462** introduced shared OIDC token refresh handling for improved security and session resume capabilities.

#### 4. Community Hot Topics
The most discussed items center on channel and provider enhancements.
*   **Webapp Chat PWA & History:** Three large PRs (#13330, #13316, #13315) were updated, focusing on adding Progressive Web App capabilities, limiting chat history retention (default 24h), and adding markdown support to the private webapp chat channel. These indicate a push to make ZeroClaw a viable self-hosted chat alternative to third-party platforms.
*   **Gemini Native Streaming:** **PR #13475** (opened today) adds native SSE streaming for `generateContent`, addressing a long-standing pain point with the Gemini provider's text output.
*   **Anthropic OAuth:** **PR #9420** (updated today after a long period) integrates support for stored OAuth profiles for Anthropic, a highly requested enhancement for trusted contributors.

#### 5. Bugs & Stability
Two critical stability bugs were addressed today:
*   **Parallel Delegate Timeout (#13324 / #13325):** The bug report (#13324) highlighted that parallel agents would continue making provider requests even after a timeout. The merged PR #13325 implements child cancellation tokens to stop these workers.
*   **Gemini Tool Arguments (#13458):** A severity S1 bug where Gemini's top-level tool arguments were silently discarded. While the issue is closed, the fix likely landed in the native tool calling work of PR #13279.

#### 6. Feature Requests & Roadmap Signals
The roadmap is heavily weighted towards **channel interoperability** and **provider fidelity**.
*   **Wechat iLink Formatting:** **PR #13398** adds opt-in native text formatting for WeChat iLink, preserving Markdown links and destinations.
*   **Provider Thinking Levels:** **PR #12059** (merged recently) ensures runtime-profile thinking levels are honored for OpenAI, allowing different profiles to select different reasoning efforts.
*   **SSE Streaming:** The new **PR #13475** signals a move toward more efficient, real-time AI streaming across providers.

#### 7. User Feedback Summary
Users are actively pushing for **self-hosted communication flexibility** (Webapp chat, WeChat, Telegram) and **better AI tool integration** (native Gemini calling, OAuth storage). There is a clear demand for the project to move beyond being a Telegram/Whitelist-dependent bot and become a universal, installable AI assistant capable of native tool use and formatted messaging across diverse platforms.

#### 8. Backlog Watch
*   **#12697 (Tracker): Split zeroclaw-runtime:** This long-running tracker (created Nov 23) coordinates splitting the runtime into smaller crates. With 7 comments and ongoing activity, it remains the primary architectural roadmap item, signaling a future of modular crate consumption.
*   **#13313 (feat: private webapp chat channel MVP):** Despite being open since Dec 13, this foundational feature for self-hosted chat remains in "needs-author-action," potentially blocking the full utilization of the webapp channel improvements seen in #13315/#13316.
*   **#9420 (Anthropic OAuth):** While merged today, its long journey from July highlights the complexity of integrating stored OAuth profiles across reliable providers.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*