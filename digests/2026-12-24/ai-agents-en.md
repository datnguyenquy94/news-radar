# OpenClaw Ecosystem Digest 2026-12-24

> Issues: 239 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-24 05:45 UTC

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

**OpenClaw Project Digest**
**Generated on:** 2026-12-24
**Data Source:** GitHub (openclaw/openclaw)

### 1. Today's Overview
OpenClaw exhibits extremely high daily activity, with **500 PRs** and **239 issues** updated in the last 24 hours. The project is in a state of rapid iteration, likely driven by the recent double-release of `v2026.12.19` and `v2026.12.21-beta.2`. The volume of merged fixes suggests a push toward stabilizing the platform ahead of the holiday period, though the sheer number of open items (351 PRs, 200 active issues) indicates a substantial backlog of refinements and bug fixes awaiting maintainer review.

### 2. Releases
Two new releases were published as part of the 2026.12.21 release cycle:

*   **v2026.12.21-beta.2**: A beta patch focusing on upgrade safety. Key highlights include the ability to retain chats imported from older versions after a failed upgrade rollback and automatic update cleanup improvements.
*   **v2026.12.19**: The main release tag, encompassing 295 commits and 273 pull requests from 98 contributors. This release centralizes chat-session naming and defines subagent session lifetime and persistence models.

### 3. Project Progress
The last 24 hours saw a flurry of small, targeted PRs merging rapidly (many created and updated today, Dec 24). Notable merged/closed activities include:
*   **Plugin & Channel Stability:** Fixes for LINE duplicate pairing codes, Telegram tool definition size limits, and Discord `/stop` command handling during restart recovery.
*   **Infrastructure & Database:** PRs addressing gateway startup migrations, PostgreSQL audit history recounting, and database write holds during scheduled runs.
*   **UX Refinements:** Fixes for progress card parallel work limits, keeping reply text visible during steering, and preventing background commands from sending answers twice.

### 4. Community Hot Topics
*   **Most Active Issue:** [#116201](https://github.com/openclaw/openclaw/issues/116201) (60 comments) – A "platinum hermit" severity bug regarding realtime voice sessions retaining unbounded provider and consult state.
*   **Most Active PR:** [#231745](https://github.com/openclaw/openclaw/pull/231745) – Fixes the "update finished" message delivery when a chat database opens slowly during gateway startup.
*   **Trending Theme:** Size budget violations for specific channel agents (Telegram, Slack). Multiple PRs (#231789, #231798, #231797) address the "Telegram agent tool definitions" exceeding budget limits (22,915 bytes vs 22,272 limit), indicating a rigorous cleanup of prompt-bloat.

### 5. Bugs & Stability
*   **Critical/High:** [#181120](https://github.com/openclaw/openclaw/issues/181120) (13 comments) – macOS Gateway crash loop due to main thread blocking while closing a worker MessagePort. [#108441](https://github.com/openclaw/openclaw/issues/108441) (4 comments) – Gateway deadlock risk during startup migrations without owner-liveness checks.
*   **Session State:** [#112638](https://github.com/openclaw/openclaw/issues/112638) (18 comments) – `session.maintenance` enforce mode silently exceeding `maxEntries`/`maxDiskBytes` because thread/channel entries are exempt.
*   **Fix Availability:** A PR (#226438) exists to fix the Active Memory declining results issue (#210960), which has been awaiting proof since early December.

### 6. Feature Requests & Roadmap Signals
*   **Dynamic Model Discovery:** [#10687](https://github.com/openclaw/openclaw/issues/10687) (11 comments, 4 👍) – Request for fully dynamic model discovery for fast-moving catalogs like OpenRouter.
*   **Multi-Agent & Ownership:** [#126360](https://github.com/openclaw/openclaw/issues/126360) (25 comments) – Fixes `AgentSelectionRequiredError` flooding logs under explicit multi-agent ownership.
*   **Prediction:** Given the volume of "keep Telegram/X within size budget" PRs, expect further model-catalog trimming and budget enforcement features in the next stable point release.

### 7. User Feedback Summary
Users are reporting significant friction around **agent database performance** and **channel-specific tool bloat**. The 3GB agent database issue (#208896) causing 6-12s write holds is a recurring pain point. Additionally, the "silent data loss" risks in `write` tool cron sessions and the "unbounded state" in realtime voice (#116201) are major concerns for power users. There is a mixed satisfaction level regarding the recent beta/release cycle, with users appreciating the upgrade safety fixes but noting the high volume of active issues.

### 8. Backlog Watch
*   **Stale but High-Impact:** [#116201](https://github.com/openclaw/openclaw/issues/116201) (Voice state retention) and [#112638](https://github.com/openclaw/openclaw/issues/112638) (Session maintenance bounds) are highly commented but lack fix PRs, marking them as priority targets for maintainers.
*   **Needs Maintainer Review:** [#231730](https://github.com/openclaw/openclaw/pull/231730) (Keep older scheduled jobs on ChatGPT after upgrade) and [#231613](https://github.com/openclaw/openclaw/pull/231613) (Keep other chats working when one drive stops responding) are open PRs waiting on author/maintainer action to unblock users.
*   **Long-Running:** Issue [#69208](https://github.com/openclaw/openclaw/issues/69208) (Umbrella: duplicate transcript/replay bugs) has 17 comments and tracks a broad class of bugs across channels, representing a significant architectural debt item.

---

## Cross-Ecosystem Comparison

**Cross-Project Analysis Report: AI Agent & Personal AI Assistant Open-Source Ecosystem**
*Data as of: 2026-12-24*

### 1. Ecosystem Overview
The personal AI assistant open-source ecosystem is currently in a state of active consolidation and rapid iteration. A minority of projects (e.g., OpenClaw, Hermes Agent) are experiencing extreme daily activity volumes (500+ PRs), signaling a race toward production readiness and feature completeness. Simultaneously, a significant segment of the ecosystem (e.g., PicoClaw, NullClaw, ZeptoClaw) is in a low-velocity maintenance or stabilization phase, focusing on security hardening, bug fixes, and infrastructure refinements rather than novel feature development. The landscape is bifurcated: projects are either racing to release major versions (Hermes v1.1.0, OpenClaw v2026.12.19) or quietly stabilizing existing betas (NanoClaw, ZeroClaw).

### 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Releases (24h) | Health Score* |
| :--- | :---: | :---: | :---: | :---: |
| **OpenClaw** | 239 | 500 | 2 (v12.19, beta.2) | ⭐⭐⭐⭐⭐ (High Velocity) |
| **Hermes Agent** | 11 | 50 | 1 (v1.1.0 "Marquee") | ⭐⭐⭐⭐⭐ (Major Release) |
| **CoPaw** | 20 | 49 | None | ⭐⭐⭐⭐ (Active Maintenance) |
| **NanoClaw** | 7 | 12 | 1 (v12.0-beta.1) | ⭐⭐⭐ (Beta Stabilization) |
| **LobsterAI** | 1 | 12 | None | ⭐⭐⭐⭐ (Stable Refinement) |
| **Moltis** | 0 | 3 | None | ⭐⭐⭐ (Low Activity) |
| **PicoClaw** | 0 | 1 | None | ⭐ (Minimal Activity) |
| **NullClaw** | 0 | 1 | None | ⭐ (Security Focus) |
| **ZeptoClaw** | 1 | 0 | None | ⭐ (Feature Request) |
| **ZeroClaw** | 10 | 50 | None | ⭐⭐⭐⭐ (Transition V4->V5) |
| **IronClaw** | 0 | 0 | None | N/A (Quiescent) |

*\*Health Score: Based on volume of activity, release cadence, and issue/PR resolution ratio.*

### 3. OpenClaw's Position
OpenClaw dominates the ecosystem in terms of raw activity volume, processing 500 PRs and 239 issues in a single day. 
*   **Advantages vs Peers:** Its sheer scale allows for rapid bug squashing and feature integration (evidenced by the v2026.12.19 release with 273 PRs). It possesses the most mature chat-session naming and persistence models in the sector.
*   **Technical Approach:** OpenClaw employs a distributed gateway architecture with rigorous database write-handling and channel-specific tool budget enforcement (e.g., Telegram agent tool definition size limits). This contrasts with Hermes Agent's monolithic "Marquee Release" approach and ZeroClaw's focus on bounded delegation sandboxing.
*   **Community Size:** The project boasts the largest contributor base mentioned in the digests (98 contributors in the last release cycle), indicating a broad, global development community compared to the smaller, more focused teams of projects like PicoClaw or NullClaw.

### 4. Shared Technical Focus Areas
Several cross-project requirements emerge, indicating industry-wide priorities:
*   **Sandboxing & Security:** A critical shared need. **NullClaw** (shell command sandbox escapes), **ZeroClaw** (bounded delegation policy loss, Bubblewrap confinement), and **Moltis** (tool_context isolation) all prioritize preventing unauthorized system access and data leakage.
*   **Provider & Model Budget Management:** **OpenClaw**, **NanoClaw**, and **CoPaw** are actively addressing "size budget" and "cost guard" violations. OpenClaw tackles Telegram tool definition bloat; NanoClaw addresses Tavily cost overflow on non-Claude providers; CoPaw handles MCP tool loss during discovery failures.
*   **Stability & State Management:** Projects grapple with database corruption and state persistence. **OpenClaw** deals with session maintenance bounds and gateway deadlocks; **Hermes Agent** faces JSONDecodeError crashes from corrupt SQLite states; **NanoClaw** reports lost scheduled messages.

### 5. Differentiation Analysis
*   **Feature Focus:** The ecosystem spans from "feature-rich platforms" (OpenClaw, Hermes Agent with 9,880+ commits) to "specialized tools" (NullClaw focusing on sandboxing, PicoClaw on channel management). CoPaw and ZeroClaw bridge the gap with robust plugin ecosystems and configuration transitions.
*   **Target Users:** 
    *   **Power Users/Enterprises:** OpenClaw and Hermes Agent, offering deep customization, multi-agent ownership, and scalability.
    *   **Developer/Integrators:** CoPaw and ZeroClaw, emphasizing API compatibility, sandboxing, and configuration management.
    *   **End-Casual Users:** NanoClaw and LobsterAI, focusing on UI polish, mobile stability, and ease-of-use.
*   **Technical Architecture:** 
    *   **OpenClaw** utilizes a gateway-centric model with channel-specific agents.
    *   **Hermes Agent** appears to be a comprehensive platform with deep Android/Termux integration.
    *   **NullClaw/Moltis** focus on runtime isolation and permission management.
    *   **ZeptoClaw/Zepto** targets API aggregation and model provider expansion.

### 6. Community Momentum & Maturity
*   **Rapidly Iterating:** **OpenClaw** (extreme velocity, 500 PRs/day) and **Hermes Agent** (major v1.1.0 release cycle) are in hyper-active development phases, pushing toward holiday deadlines and major milestones.
*   **Stabilizing:** **ZeroClaw** and **NanoClaw** are in focused maintenance periods, refining betas (NanoClaw v1.12.0-beta.1) and transitioning between major versions (ZeroClaw V4->V5), indicating maturity and a shift from "new features" to "reliability."
*   **Mature/Stable:** **LobsterAI** and **Moltis** show low issue counts and focused PR cycles, indicating established codebases with active but manageable maintenance workflows.

### 7. Trend Signals
*   **Security as a First-Class Feature:** The volume of PRs and issues regarding sandbox escapes (NullClaw), policy enforcement (ZeroClaw), and tool_context isolation (Moltis) signals that security is no longer an afterthought but a core architectural requirement for AI agents interacting with local systems.
*   **The "Budget Bloat" Problem:** As agents integrate more tools and models (Telegram, Slack, web_search), there is a universal struggle with prompt-bloat and API cost overflow. The industry is trending toward automatic tool definition trimming and per-turn research budget limits.
*   **Cross-Platform Parity:** Significant effort is being poured into OS-specific quirks (macOS WKWebView policies, Windows folder pickers, Termux builds), indicating that making AI assistants viable as daily-driver desktop applications is a primary roadblock.
*   **State Management Complexity:** The prevalence of issues regarding session maintenance, database deadlocks, and transcript hydration bugs reveals that managing long-term agent memory and state across concurrent sessions is the current technical bottleneck.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

### NanoBot Project Digest
**Date:** 2026-12-24

#### 1. Today's Overview
Nanobot shows moderate daily activity with 10 issues and 12 PRs updated in the last 24 hours. The project is currently in a stable state with no new releases, though a flurry of activity occurred today focused on WebUI polish and provider stability. The ratio of open issues (7) to closed issues (3) and merged PRs (8) to open PRs (4) suggests a healthy maintenance cadence, with developers actively resolving long-standing UX bugs and refining the codebase ahead of the holiday period.

#### 2. Releases
No new releases were published today. The latest release history remains unchanged from the previous cycle. Users are encouraged to check the GitHub Releases page for the most recent stable builds.

#### 3. Project Progress
Significant progress was made on the WebUI frontend this week. Eight PRs were merged/closed, primarily addressing quality-of-life improvements and bug fixes. Key merges include:
*   **PR #7569**: Fixes the active dot highlight on the Remote connections view.
*   **PR #7566**: Fixes the mobile "More" button highlight and centering issue.
*   **PR #7565**: Stabilizes ConnectionBadge colors across light mode and hover states.
*   **PR #7557**: Provides a critical fix for Claude 5.5/5.6 `reasoningEffort: "none"` errors, resolving provider stability issues.
*   **PR #7559**: Allows users to scroll back to the first prompt after buffered replies.
*   **PR #7558**: Updates JSON Schema type descriptions for stricter type checking.

#### 4. Community Hot Topics
The most active discussion today centers on the **WebUI streaming experience** (Issue #7567). With 4 comments created today, the author requests a "smoothly follow a streaming reply" feature, ensuring text stays put when reading the start of a long answer. This follows discussion #7193 regarding fast models on desktop. Additionally, **Issue #7568** reports a visual glitch where the "More" button incorrectly shows an active dot on the Remote connections page, and **Issue #7556** details an off-center highlight bug on the mobile version of the same button.

#### 5. Bugs & Stability
Stability is a mixed bag today. While several bugs were closed, two critical UX bugs remain open and were flagged as "good first issue":
*   **#7365**: A bug in the OpenAI-compatible Chat Completions adapter where `image_url` blocks are incorrectly sent in tool messages from `read_file`. This is currently open with 5 comments.
*   **#7560**: The macOS desktop app cannot load the remote instance view due to a WKWebView navigation policy blocking iframes. This is open with 0 comments and requires a maintainer fix.
*   **#7564**: A focus outline bug spanning the entire window after using Ctrl+K search, currently open with 1 comment.

#### 6. Feature Requests & Roadmap Signals
Feature requests today are sparse but point to specific platform expansions:
*   **#7554**: A request to support **Ateve** as a keyed option in the `web_search` provider picker, allowing users to integrate this specific search account without exposing a second tool via MCP.
*   **#6802**: An older proposal (updated recently) to consider **Lexmount Web Fetch** as an optional reader for `web_fetch`, indicating demand for alternative web extraction tools beyond Jina Reader.

#### 7. User Feedback Summary
User feedback today highlights two distinct pain points:
*   **Visual Consistency**: Multiple reports regarding the "More" (⋯) button's visual state across different interfaces (desktop wide outlines, mobile highlights, and remote connection views). Users expect the UI to accurately reflect the application state (connected/disconnected, menu open/closed).
*   **Provider Compatibility**: The Claude 5.5/5.6 `reasoningEffort` issue (#7555/#7557) represents a significant friction point for users relying on the latest Anthropic models, where a simple configuration change breaks request functionality.

#### 8. Backlog Watch
Several items require maintainer attention to unblock contributors:
*   **PR #7570**: A CI optimization PR to consolidate redundant tests and speed up the pipeline. This is open and could improve developer velocity.
*   **PR #7562**: A WIP PR to add a native Kotlin & Jetpack Compose Android client. This is stacked on #7463 and requires iteration to be merged.
*   **Issue #7365**: The OpenAI-compatible adapter bug has been open since Dec 15 and has accumulated 5 comments, suggesting it needs a maintainer triage or assignment to resolve the image_url tool message issue.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

Here is the structured project digest for the Hermes Agent project as of 2026-12-24.

### 1. Today's Overview
Hermes Agent is currently in a highly active release cycle. The project is celebrating the rollout of **v1.1.0 "The Marquee Release,"** a major milestone featuring ~9,880 commits and 850+ contributors since v1.0. Today, December 24th, marks a peak in development activity with 11 issues and 50 PRs updated in the last 24 hours. The project demonstrates robust health, with a constant flow of bug fixes and performance optimizations landing alongside the new stable release.

### 2. Releases
**v1.1.0 "The Marquee Release"** was released on December 23, 2026.
*   **Since v1.0.0:** The release notes a massive evolution: ~9,880 commits, ~2,250 merged PRs, ~12,850 files changed, and ~993,000 insertions.
*   **Key Focus:** This release "puts Hermes on Olympus," signifying a maturity shift from foundational tooling to a polished, feature-rich personal AI assistant platform.
*   **Canary Build:** A parallel canary build (`canary.20261223T203905Z-v1.1.0`) was also released for early adopters to test bleeding-edge features.

### 3. Project Progress
Today was dominated by performance and stability improvements, with 4 PRs merged and numerous others targeting specific subsystems.
*   **Compression & Session Management:** PR #174191 fixed a critical bug where tool rounds from the previous turn could undo mid-turn compaction, ensuring transcript integrity during active tool use. PR #175603 optimized agent switching by preserving scoped caches, preventing unnecessary re-fetching of model lists and command catalogs.
*   **Desktop & CLI:** PR #175602 improved the "fork" experience for long chats by skipping full-chat hydration, significantly reducing wait times. PR #175632 addressed Android/Termux builds by exporting `ANDROID_API_LEVEL`, resolving compilation failures on mobile sources.
*   **Webapp & Gateway:** PR #175642 resolved the Windows folder picker drive-switching issue, and PR #175572 improved gateway resilience by coalescing reconnection replays to prevent message overflow.

### 4. Community Hot Topics
The most discussed issues today reflect user frustration with stability and platform-specific quirks, alongside feature requests for usability.
*   **JSON Parsing Crashes (High Priority):** A cluster of bugs (Issues #175634, #175635, #175636, #175637, #175638) revolve around `JSONDecodeError` crashes when the gateway encounters corrupt SQLite state rows. These "corrupt state" bugs are the most technically critical discussions, as they cause ungraceful application crashes.
*   **Windows Usability (High Activity):** Issue #175641 and PR #175642 highlight a specific pain point for Windows users: the inability to switch drives in the in-app folder picker. This is a frequent usability complaint in the desktop/webapp experience.
*   **Authentication Persistence:** Issue #175640 reports a persistent "sign-in expired" notification for Codex users in the Desktop app, even after successful re-login, pointing to a stale state management issue in `auth.json`.

### 5. Bugs & Stability
The "Bugs & Stability" category is exceptionally active today, with 8 new issues filed, many marked as P2 (High) or P1 (Critical).
*   **JSONDecodeError Spiral:** A significant trend is the leaking of `JSONDecodeError` exceptions from SQLite state metadata parsers (e.g., `gateway.admission.result.v1`). If a single corrupt row exists in the database, it crashes parsers throughout the system (admission owners, session APIs, and kanban workers). Notably, PR #175639 attempts to fix a related tool-call parsing regex issue, and community helpers like `_json_or` exist, but the core state persistence bugs remain open.
*   **Deadlocks:** Issue #168172 reports a Windows gateway deadlock (exit 75) involving plugin discovery locks, though this is slightly older than today's surge.
*   **Missing Fixes:** While several PRs address related parsing, a comprehensive fix for the "corrupt row" stability issue across all admission/session parsers is still in progress.

### 6. Feature Requests & Roadmap Signals
Activity today strongly signals a focus on **polish, performance, and cross-platform parity** rather than core AI capability jumps.
*   **Performance Scaling:** PRs #175601 and #175572 indicate a drive to optimize large-scale operations: speeding up Library indexing (6-worker concurrency) and capping reconnection replays (256 KiB). This suggests the roadmap is focused on making Hermes viable for power users with long chat histories.
*   **Usability Bridges:** The Windows folder picker fix (#175642) and the "keep partial results" CLI feature (#172005) show a roadmap intent to lower the barrier to entry for non-technical users and those on specific operating systems.
*   **Auth UX:** The persistent Codex sign-in issue (#175640) suggests the authentication user experience is a current roadblock being actively addressed.

### 7. User Feedback Summary
User feedback today is split between **frustration with stability edge-cases** and **appreciation for the v1.1.0 milestone**.
*   **Dissatisfaction:** The prevailing sentiment in today's issues is "crash-on-corrupt-data." Users report that the application is fragile when the internal SQLite database contains unexpected states, leading to unhandled `JSONDecodeError` crashes that are difficult to recover from without manual database editing.
*   **Satisfaction:** The v1.1.0 release is generating positive buzz as a "marquee" event. Users are exploring the new features, though the "sign-in expired" bug and Windows folder picker limitations are the primary detractors from the new version's polish.

### 8. Backlog Watch
Several long-critical issues and PRs require maintainer triage to unblock the current release velocity.
*   **#143379 (RFC: Doc-Chain Substrate Network):** An extremely long-running RFC (created Oct 2026, 155 comments) regarding the governance and compaction of the doc-chain substrate. This is a high-level architectural discussion that will shape future data durability.
*   **#175634 / #175635 et al. (JSONDecodeError Leaks):** These 5 issues, all created today, represent a regression or stability leak introduced in v1.1.0. They need immediate maintainer attention to prevent the stable release from being marred by database-corruptibility bugs.
*   **#175640 (Codex Auth Persistence):** A P2 bug affecting the core "Desktop" use case for Codex users; the fix requires clearing stale `last_auth_error` records, a simple code change that is blocked by the volume of other today's activity.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

### PicoClaw Project Digest
**Date:** 2026-12-24

#### 1. Today's Overview
The PicoClaw project shows a state of minimal activity as it approaches the end of 2026. In the last 24 hours, there was no update to open issues or new releases, indicating a quiet period for the AI agent and personal assistant framework. The most notable activity is a single Pull Request that was updated recently, focusing on internal channel management stability. Overall, project momentum is low, with maintainers appearing to focus on bug fixing and repository hygiene rather than major feature development.

#### 2. Releases
No new releases were published today. There are no tagged versions available in the latest activity snapshot. Users are advised to check the repository's "Releases" page for stable binaries, as the project appears to be in a maintenance phase rather than active versioning.

#### 3. Project Progress
The primary development activity today centers on Pull Request #3502. This PR addresses a concurrency issue within the channel management system, specifically preventing a race condition where outbound enqueues could occur after worker queues have been closed. While no PRs were merged today, the update to this stale issue represents the only advancement in the codebase, signaling a focus on core stability and preventing runtime crashes related to channel lifecycle management.

#### 4. Community Hot Topics
The most active discussion thread is Pull Request #3502, which has accumulated attention due to its "stale" label and recent update on 2026-12-23. The underlying need driving this PR is the reliability of the channel worker system; users depend on stable message routing, and the race condition described risks data loss or panics during shutdown sequences. With zero comments currently logged, the maintainer(s) are likely conducting the final review or awaiting a signature to merge this correctness fix.

#### 5. Bugs & Stability
No new bugs or crashes were reported in the last 24 hours. The active focus is on stability regression prevention. PR #3502 is the critical item here, fixing a potential panic or deadlock scenario involving the `UnregisterChannel` and `StopAll` functions. If merged, this will directly improve the stability of the agent's outbound communication layer, preventing errors that would occur during concurrent worker retirement and message sending.

#### 6. Feature Requests & Roadmap Signals
There are no feature requests or roadmap signals evident in today's data. The absence of new Issues suggests the community is not currently proposing new capabilities. Given the current focus on fixing enqueue races and channel management, the near-term roadmap appears to be oriented toward "production-readiness" and reliability rather than introducing novel AI agent features.

#### 7. User Feedback Summary
User feedback data for today is sparse, with zero Issues opened. The existing user base seems satisfied with the current state of maintenance, or is silently relying on the stability fixes implied by the active PR. The primary "pain point" identified by the project maintainers—the race condition in channel management—is the focal point of current user concern, as it affects the reliability of the assistant's communication pipelines.

#### 8. Backlog Watch
**#3502** – [stale] fix(channels): prevent enqueue race with worker queue closure
*   **Status:** Open (Updated 2026-12-23)
*   **Link:** [sipeed/picoclaw PR #3502](https://github.com/sipeed/picoclaw/pull/3502)
*   **Watch Status:** This is the critical backlog item requiring immediate maintainer attention. Despite being marked "stale," it was updated three days ago, suggesting active work. However, with no merge date assigned and zero comments, it remains in a holding pattern. Maintainers need to either merge the fix or provide a reason for delay to close this loop on channel reliability.

***

*Data snapshot taken from GitHub API at 2026-12-24. Activity metrics reflect the 24-hour window preceding this date.*

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

Here is the NanoClaw project digest for 2026-12-24.

### 1. Today's Overview
NanoClaw remains in an active development phase, currently riding the wave of its first beta release for December 2026 (`v2026.12.0-beta.1`). The project shows intense daily activity with 35 pull requests updated in the last 24 hours, indicating a push toward stabilizing the new beta channel and preparing for the 2026.12.0 release. However, this velocity has introduced fresh stability concerns, most notably a bug regarding lost scheduled messages and research cost anomalies on non-Claude providers.

### 2. Releases
*   **New Release:** `v2026.12.0-beta.1` (Dec 23)
    *   **Changes:** This is the first beta of the 2026.12.0 cycle. It introduces early test builds with the expectation of "rough edges." Users on the `beta` channel will receive this update, while `stable` remains on `2026.11.0`.
    *   **Migration:** To follow the beta channel, users must ask `/update-nanoclaw` to switch channels (which runs `set-channel --channel beta`).
    *   **Breaking Changes/Migration Notes:** None explicitly documented beyond the channel shift, though the beta status implies significant internal changes are still being integrated.

### 3. Project Progress
The most significant progress today was the merging of the "sync main into channels" chore (`#4601`). This PR brings the `channels` configuration up to speed with the main `e501c28f8` commit (v2026.12.0-beta.1), resolving a 57-commit gap that previously left channel adapter files outdated. Beyond this infrastructure merge, the day was dominated by bug fixes and feature additions across skills, providers, and the CLI, with 4 PRs merged and 31 still open.

### 4. Community Hot Topics
The most discussed issue is **#4696** ([Open] Research cost guard for Tavily), which has accrued community attention due to its impact on budget management. The problem describes agents on non-Claude providers (like Gemini/OpenCode) making unlimited `tavily_search` calls, with one turn running 524 calls. This highlights a critical need for per-turn research budgets. On the PR front, **#4728** is the most active development thread, fixing a memory leak where startup memory for agents is silently truncated by Claude Code's session hooks.

### 5. Bugs & Stability
Three new bugs were reported in the last 24 hours, all marked as `[OPEN]`:
*   **#4742** (Teams): A scheduled message containing both text and a file is lost if the originating thread is deleted. This is a regression in the scheduled messaging workflow.
*   **#4736** (Local --process-after): Process-after timers can shift by an hour or double-count milliseconds near Daylight Saving Time (DST) changes.
*   **#4738** (Agent Runner): A critical stability issue where startup memory is silently cut, potentially breaking agent workflows that rely on large context windows (referenced in PR #4728).

Notably, a fix PR for the memory issue (**#4728**) was opened and updated today, suggesting active mitigation.

### 6. Feature Requests & Roadmap Signals
Several feature merges signal the roadmap toward 2026.12.0:
*   **Timezone Support (#4740):** Added per-session timezone resolver hooks and per-task `--timezone` flags, essential for multi-timezone scheduled tasks.
*   **Agent Plugins (#4745):** Added support for Agent Plugins 1.1.0, moving beyond the old 1.0.0 schema.
*   **Linear API Mode (#4650):** An opt-in mode (`LINEAR_MODE=agent-sessions`) allowing the Linear channel to mention or assign the OAuth app rather than answering every comment.
*   **Spork Tool Skill (#4714):** A new keyless remote MCP skill (`/add-spork-tool`) providing free weekly credits for MCP sandboxes.

### 7. User Feedback Summary
User feedback today reflects a tension between eagerness for new features and frustration with stability teething issues. The beta release has users excited about new capabilities like Agent Plugins and Spork integration, but the **#4742** Teams bug and the **#4696** Tavily cost overflow are causing immediate pain. Users on the bleeding edge are reporting that scheduled tasks are brittle (timing issues) and that the agent memory management is currently hazardous to long-running workflows.

### 8. Backlog Watch
*   **#4742 (Teams Bug):** Requires immediate maintainer attention as it affects the core reliability of scheduled messages.
*   **#4696 (Tavily Cost Guard):** A high-priority policy fix needed to prevent runaway API costs on non-ANthropic providers.
*   **#4728 (Memory Leak Fix):** While a fix PR exists, the backlog watch notes that the underlying issue of Claude Code's `SessionStart` hooks truncating memory remains a systemic risk for users migrating to the beta channel.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw Project Digest
**Date:** 2026-12-24

## 1. Today's Overview
NullClaw exhibits a quiet operational status for 2026-12-24. The project shows no new issue activity in the last 24 hours, with all open issues remaining static at zero. However, a single Pull Request was updated recently, indicating focused development effort on specific technical refinements rather than broad feature expansion. The absence of new releases and issues suggests the project is currently in a maintenance or stabilization phase, with the community's attention directed toward resolving a specific security and sandboxing concern.

## 2. Releases
No new releases were published today. The project maintains its latest state without version bumps, reflecting the current development focus on internal mechanics and security patches rather than public feature delivery.

## 3. Project Progress
The singular point of progress today is PR #1107, which remains open. This Pull Request addresses a critical security regression where shell commands spawned by subagents were escaping the configured sandbox environment. The fix involves threading the `security.sandbox.backend` configuration and enabled flag from the `SubagentManager` through to the `TaskRunRequest` and ultimately to `subagentTools`, ensuring that `ShellTool` instantiation respects the sandbox constraints. No PRs were merged or closed today, meaning no code has been successfully integrated into the main branch within this 24-hour window.

## 4. Community Hot Topics
The most active discussion thread is PR #1107 itself. With no other issues or PRs showing recent activity, this single item represents 100% of the current community engagement. The underlying need driving this work is the integrity of the AI agent's sandboxing mechanism. Users relying on NullClaw for secure, isolated execution of agent tasks are directly impacted; a failure here could lead to unintended system access or data exposure. The lack of comments or reactions on the PR suggests it may be under review or awaiting maintainer merge, but it is the sole focal point of user and developer interest at this time.

*   **PR #1107:** [fix(subagent): run subagent shell commands in the configured sandbox](https://github.com/nullclaw/nullclaw/pull/1107)

## 5. Bugs & Stability
No new bugs, crashes, or regressions were reported in the last 24 hours. The project's issue queue remains empty. However, the open PR #1107 implicitly acknowledges a stability and security bug that existed prior to this fix: subagent shell commands were bypassing the sandbox. This was not a "crash" but a "silent security failure." Since no fix PR has been merged yet, the current HEAD remains in a state where this vulnerability exists, though the community is actively working on the remedy.

## 6. Feature Requests & Roadmap Signals
There are no feature requests or roadmap signals to report today, as the issue tracker is dormant. The project's trajectory appears to be shifting from feature development toward reliability and security hardening. Given the focus of the current open PR, future releases are likely to emphasize tighter integration of sandbox configurations and perhaps more robust tool-handling APIs, rather than introducing novel capabilities.

## 7. User Feedback Summary
User feedback is currently non-existent in the public tracker. With zero open issues, there are no visible pain points or satisfaction metrics being tracked. The single active PR suggests that the most significant "feedback" is the identification of the sandbox bypass, which the reporter (RamiNoodle733) has turned into a code fix. This indicates a user base that is technically engaged enough to report edge-case security bugs but small enough that no broad satisfaction surveys or mass feature requests are currently underway.

## 8. Backlog Watch
The backlog is effectively clean, with zero open issues and zero closed issues from the last 24 hours. Looking at the broader context, the only item requiring maintainer attention is PR #1107. As it was created on 2026-12-23 and is still open, it represents a backlog item of high urgency due to its security implications. Maintainers should prioritize reviewing and merging this PR to close the loop on the sandbox security issue. No other long-unanswered items exist to monitor.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

Here is the LobsterAI project digest for 2026-12-24.

### 1. Today's Overview
LobsterAI (netease-youdao) exhibits a high-velocity development cycle, with 12 Pull Requests merged or closed and only 1 new Issue reported within the last 24 hours. The project is currently in an active stabilization and refinement phase, focusing heavily on mobile stability, remote synchronization robustness, and provider model integration. The sole open Issue pertains to an account suspension, indicating a divide between technical development and user account management. Overall, the repository health is strong, with maintainers rapidly cycling through fixes and feature additions.

### 2. Releases
No new releases were published today. The latest activity consists of internal merges targeting the `release/2026.12.23` branch, suggesting the project is maintaining a rolling release schedule or preparing a stable build based on the December 23rd tag.

### 3. Project Progress
Today’s merged PRs (11 closed, 1 open) highlight a focus on **cross-platform stability** and **infrastructure hygiene**:
*   **Mobile Stability:** PR #3536 stabilizes mobile conversation scrolling and bottom-follow behavior, while #3535 restores the iOS release build by integrating vendor OAID APIs.
*   **Remote & Engine Health:** Significant PRs such as #3531 (stopping recovery archive retries), #3532 (recovering engine startup and releasing stalled connections), and #3530 (preserving history on reset) address backend resilience and data integrity.
*   **Feature Integration:** #3533 adds consent-gated attribution and Android OAID visibility, and #3525 introduces custom model thinking level support.

### 4. Community Hot Topics
*   **Most Active PR:** [#3534](https://github.com/netease-youdao/LobsterAI/pull/3534) (Closed) - Fixing the "source agent" preservation when creating tasks from history. This PR received attention for its complex logic regarding Electron main process validation and Agent directory management, reflecting the project's move towards sophisticated multi-agent workflow management.
*   **Most Active Issue:** [#3526](https://github.com/netease-youdao/LobsterAI/issues/3526) (Open) - An account suspension appeal. With 1 comment and 0 upvotes, this represents a user access blocker. The issue highlights a common pain point where users are locked out with a generic "service suspended" message, necessitating a clearer support pathway.

### 5. Bugs & Stability
The day was dominated by stability squashes rather than critical crashes:
*   **High Severity (Recurrence):** PR #3531 addresses the frustration of "repeated recovery archive retries" when remote synchronization is damaged.
*   **Medium Severity (Data Loss):** PR #3530 ensures local history is preserved during credential resets, preventing session loss.
*   **Mobile Usability:** PR #3524 fixes mobile question handling after timeouts/reconnects, ensuring users can resume conversations without losing selection state.
*   **No critical crashes** were reported in the 24h window; the merged PRs indicate these bugs were already identified and resolved.

### 6. Feature Requests & Roadmap Signals
Analysis of today's merges reveals several roadmap signals:
*   **OAID & Attribution:** The series of PRs (#3533, #3535) regarding OAID (Huawei, HONOR, vivo, iQOO) and Apple Ads attribution signals a push for deeper mobile integration and analytics compliance.
*   **Model Customization:** PR #3525's addition of `thinkingLevelMap` support indicates a roadmap focus on allowing users/customizers to fine-tune the "thinking" depth of AI models, likely catering to advanced reasoning use cases.
*   **Multi-Agent UX:** PR #3534's focus on task creation from history suggests a roadmap feature for seamless agent switching and task inheritance.

### 7. User Feedback Summary
The user feedback today is split between **technical enthusiasts** and **casual users**:
*   **Technical Users** are benefiting from the rapid iteration on remote sync and mobile stability, with the recent fixes likely improving the reliability of cross-device conversation flows.
*   **Casual/Frustrated Users** are represented by Issue #3526. The feedback loop suggests a disconnect where users expect consistent service access, but the system enforces account restrictions. The lack of immediate resolution in the Issue comments suggests a need for better in-app communication regarding account status.

### 8. Backlog Watch
*   **#3526 (Open Issue):** This account suspension issue is the most critical backlog item. It has been open for less than 24 hours but is the only active user complaint. It requires maintainer attention to either restore the account or provide a clear escalation path to prevent user churn.
*   **#3533 / #3535 (Recent Merges):** While merged, the OAID consent logic is complex. Maintainers should watch for edge-case feedback from beta testers on Huawei/HONOR device attribution.
*   **Long-term PRs:** PR #3528 (refactoring internal loopback proxies to native host IPC) is a significant architectural change merged recently. It should be monitored for any performance regressions in the next 48 hours as it changes the fundamental IPC architecture.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

**Moltis Project Digest**
**Date:** 2026-12-24
**Repository:** [github.com/moltis-org/moltis](https://github.com/moltis-org/moltis)

### 1. Today's Overview
The Moltis project exhibits a snapshot of low immediate activity but ongoing engineering momentum. With zero issues and zero new releases updated in the last 24 hours, the project is currently in a stable, maintainence-focused state. However, the merging of three pull requests indicates that the development team is actively refining core infrastructure, specifically addressing runtime isolation and file permission integrity. The absence of new user-reported issues suggests that the recent fixes are either resolving active pain points or that the community is currently in a quiet period following the latest updates.

### 2. Releases
No new releases were published today. The repository remains on its latest existing release cycle. Given the recent focus on security and runtime tooling, the next release is likely to bundle the fixes from the current open PRs, potentially introducing subtle changes to how tool contexts are handled or how file permissions are managed across sandbox environments.

### 3. Project Progress
Today’s engineering progress was driven by three merged pull requests, all authored by kodespire. The most significant advancement is **PR #1417**, which isolates runtime-injected `tool_context` metadata (such as `_accept_language`, `_channel`, and `_session_key`) from model-visible tool arguments and history. This advancement is critical for preventing unintended data leakage between the agent's internal runtime and the model's perception of its tools. Additionally, **PR #1415** addresses a subtle but impactful stability issue by preserving file permissions (e.g., `0644`, `0755`) across `Edit`, `MultiEdit`, and `Write` operations, ensuring that editing a file does not silently downgrade its access rights. Rounding out the updates, **PR #1343** (originally closed on 2026-12-23) enforced API-key scope authorization across a broad spectrum of routes, including REST, GraphQL, and terminal endpoints, solidifying the platform's security posture.

### 4. Community Hot Topics
The most active discussion today centers on **PR #1417** (1 comment, 0 reactions), which deals with the technical isolation of `tool_context`. The underlying need here is a desire for greater transparency and control over agent internals; users and developers want to ensure that metadata used for runtime orchestration (like session keys or connection IDs) does not accidentally become part of the tool call arguments visible to the Large Language Model (LLM). This reflects a maturing concern in AI agent frameworks: the separation of "plumbing" (runtime metadata) from "payload" (user-facing tool arguments). The second hot topic is **PR #1415**, which, while merged, addressed the community's frustration with unexpected file permission changes when using editing tools.

### 5. Bugs & Stability
Stability improvements are the primary focus of today’s activity.
*   **File Permissions Regression (PR #1415):** The most significant stability fix involves the silent downgrading of file permissions during sandbox writes. This is ranked as a moderate-to-high severity bug because it can inadvertently create files that are too restrictive (e.g., `0600`) for subsequent processes or users, potentially breaking workflows that rely on group read access.
*   **Tool Context Leakage (PR #1417):** While perhaps less of a "crash" and more of a functional bug, the isolation of `tool_context` prevents potential security regressions where sensitive runtime metadata could be exposed to the model or logged unintentionally.
*   No new crashes or regressions were reported in Issues today, as the issue queue remains empty.

### 6. Feature Requests & Roadmap Signals
There are no new feature requests or user-generated roadmap signals in the issue tracker today. However, the activity in PR #1417 suggests a roadmap signal regarding **Agent Transparency and Debugging**. As Moltis moves toward production readiness, the ability to strictly separate internal runtime contexts from model-visible arguments is a prerequisite for advanced debugging tools and audit logs. We can predict that future roadmap items will likely focus on "observability" features—allowing users to inspect what metadata is being injected and how it affects tool calls.

### 7. User Feedback Summary
User feedback, inferred from the PR summaries, highlights two main satisfaction drivers:
*   **Reliability of File Operations:** Users value the consistency of file permissions. The fix in PR #1415 likely resolves a common frustration where editing a configuration file or script resulted in loss of execute permissions or group access.
*   **Clean Tool Interfaces:** The work in PR #1417 suggests users want "cleaner" tool interfaces. By stripping away the `_working_dir`, `_trace_correlation_key`, and similar metadata from the model's view, the system provides a more predictable and less "noisy" environment for the AI to operate within.

### 8. Backlog Watch
*   **PR #1410 (Reference for #1417):** While PR #1417 is the active fix, it references issue #1410. This remains a key item to watch; if the isolation logic in #1417 proves insufficient or causes new edge-case bugs, the maintainers may need to revisit the original requirement for isolating runtime context.
*   **General Maintenance:** With the issue queue currently empty, the backlog watch should focus on the maintainers' responsiveness. Given the recent flurry of security and permission fixes (PRs #1415, #1417, and the closed #1343), the project appears to be in a "cleanup and hardening" phase. Monitoring the pull request pipeline for any reopened bugs or merge conflicts will be essential to ensure the project doesn't stagnate during this quiet period.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest - 2026-12-24

## 1. Today's Overview
CoPaw continues its rapid development cadence with a busy final day of the year. The project logged 20 new issues and 49 PR updates in the last 24 hours, indicating active maintenance and feature work. With no new releases and 30 open PRs pending merge, the team is focusing on stabilizing the v2.3.1 release and hardening core infrastructure rather than launching major new versions.

## 2. Releases
No new releases were published today. The latest available version remains v2.3.1-beta.3. The development team appears to be prioritizing bug fixes and core stability improvements over new version launches as the year concludes.

## 3. Project Progress
Forty-nine PRs were updated today, with significant activity in core fixes and security hardening:
- **PR #9458** (XXXL size): Hardens ACP lifecycle, AST shell governance, and multimodal capability resolution—keeping ephemeral providers strictly in memory and improving credential management.
- **PR #9460** (L size): Fixes MCP tool loss during transient discovery failures, ensuring agents retain tool access after reconnects or failed `tools/list` refreshes.
- **PR #9449** (M size): Prevents WeChat polling loops on expired bot tokens, resolving the crash issue tracked in issue #9368.
- **PR #9372** (Closed, XS size): Consolidates fixes for model selection stabilization in the ReMeLight memory picker (#9256, #9331, #9378).

## 4. Community Hot Topics
The most discussed issues reflect user pain points around MCP integration and cross-platform consistency:
- **Issue #9410** (7 comments): MCP GitHub connection failures due to inactive client status—503 errors when querying tools.
- **Issue #9401** (8 comments): Multi-agent deployment feedback with 21 platform issues and 5 documentation questions, requesting triage or splitting into sub-issues.
- **Issue #9440** (3 comments): Modern MCP HTTP client missing MRTR (multi-round tool request) support from the 2026-07-28 revision.
- **PR #9453** (Open, M size): Security enhancements to flag disguised text and remote payloads in skills, addressing zero-width character bypasses.

## 5. Bugs & Stability
Critical stability issues reported today include:
- **Issue #9457** (1 comment): Count-limited repeat schedules losing the final run across spring DST transitions.
- **Issue #9447** (3 comments): Console cron reminders reporting success but failing to appear in chat (only written to Inbox).
- **Issue #9368** (2 comments, but PR #9449 fixes it): WeChat channel plugin crashing with `errcode=-14` ("session timeout"), causing poll tight-loops.
- **Issue #9410** (7 comments): Persistent MCP connection failures that PR #9422 aims to fix by tracking workspace connection states.

## 6. Feature Requests & Roadmap Signals
Active feature requests reveal user workflow priorities:
- **Issue #4901**: Support for `spawn_subagent` with per-task model selection (multi-model collaboration) to optimize token costs.
- **Issue #9459**: Enabling `channel.text_merge.v1` for Feishu/Lark channels, matching existing WeChat integration.
- **Issue #9165**: Switching between QwenPaw and Codex within the same chat context.
- **Issue #9406**: Cloud signed-URL parameter redaction for various vendors (Volcano TOS, GCS, Tencent COS).

## 7. User Feedback Summary
Users report several recurring pain points:
- **MCP Integration Fragility**: Multiple issues (#9410, #9440, #9422) highlight unreliable GitHub MCP connections and tool loss during reconnects.
- **WeChat Stability**: Polling loops and token expiration crashes (#9368, #9449) disrupt long-running deployments.
- **Memory/Config UI Flakiness**: Model selectors and settings panels experiencing flashing/looping behavior (#9331, #9378, #9256).
- **Cross-Platform Consistency**: Desktop startup stalls on Windows (#9272) and channel-specific feature gaps (Feishu missing message merge).

## 8. Backlog Watch
Items requiring maintainer triage:
- **Issue #9401**: Multi-agent deployment feedback—26 items need categorization into known issues, planned features, and correct usage guidance.
- **Issue #9457**: DST-related schedule edge case needing investigation.
- **PR #9398**: Model catalog refresh and cleanup—31 provider shards, 252 default models needing validation.
- **Issue #9440**: MRTR support implementation for modern MCP protocol compliance.

*Data source: GitHub https://github.com/agentscope-ai/CoPaw, analyzed on 2026-12-24*

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

**ZeptoClaw Project Digest**
**Date:** 2026-12-24
**Source:** GitHub Repository `qhkm/zeptoclaw`

### 1. Today's Overview
The ZeptoClaw project shows minimal activity for the reporting period (2026-12-24). With only a single issue updated in the last 24 hours and no new pull requests or releases, the project is currently in a low-velocity maintenance phase. The solitary update pertains to a feature request for AI/ML API integration, suggesting the core functionality is stable but the ecosystem is actively expanding. Overall project health appears steady, reliant on community-driven feature requests rather than core bug fixes or merges.

### 2. Releases
No new releases were published today. The repository has no tagged versions available in the latest cycle, indicating the project may be in active development or the current stable version suffices for existing users. No breaking changes or migration notes are applicable.

### 3. Project Progress
No merged or closed pull requests were recorded in the last 24 hours. Development progress is currently stalled on the merge front, with all activity focused on the issue tracker. The integration of new AI provider capabilities is being driven through issue discussion rather than pull request submission at this time.

### 4. Community Hot Topics
The most significant community activity centers on **Issue #729**, opened on 2026-12-10 and last updated on 2026-12-23.
*   **Title:** [OPEN] Add AI/ML API as a provider and a web_search backend
*   **Link:** [qhkm/zeptoclaw Issue #729](https://github.com/qhkm/zeptoclaw/issues/729)
*   **Analysis:** This issue reflects a strong user demand for expanded AI model compatibility. With 1 comment and 0 upvotes currently, the request comes from the [Lookoff-AIMLAPI](https://aimlapi.com) team, representing a user base of 400,000+. The need for a "web_search backend" integration suggests users want to leverage ZeptoClaw not just for chat, but as a comprehensive research tool using external model providers. This highlights a roadmap signal for multi-provider support.

### 5. Bugs & Stability
No bugs, crashes, or regressions were reported in the last 24 hours. The issue queue remains clean of stability-related complaints. Given the lack of recent merged PRs, there are no active fix branches visible to resolve pending stability concerns, implying the current codebase is stable or issues are being held in abeyance.

### 6. Feature Requests & Roadmap Signals
Beyond the primary AI/ML API request, the project roadmap is strongly signaled by the need for **web_search backend** capabilities. Users are looking to ZeptoClaw as an agent framework that can interface with external search and model APIs. The integration of AIMlAPI (10,000+ models) suggests a trend toward "aggregator" functionality, where ZeptoClaw acts as a unified interface for diverse large language model providers.

### 7. User Feedback Summary
User feedback, as evidenced by Issue #729, paints a picture of a user base that values flexibility and broad model access. The primary pain point is the current lack of integration with major AI aggregators. Users are dissatisfied with "walled garden" APIs and seek a tool that can seamlessly switch between providers or utilize a vast library of models (like the 400k+ users of AI/ML API) without leaving the ZeptoClaw interface. There is a clear desire for the tool to evolve from a niche assistant into a general-purpose AI orchestration layer.

### 8. Backlog Watch
**Issue #729** is the critical backlog item requiring maintainer attention. Open since December 10th, it has not seen a resolution or a definitive "will-not-do" label despite being updated three days ago. Maintainer attention is needed to either:
*   Accept and implement the AI/ML API provider integration.
*   Provide a technical rationale for why this integration is not currently possible.
*   Direct the contributor to an alternative path or existing feature.

Additionally, the **0 open Pull Requests** list suggests that if contributors are willing to code the AI/ML API integration, there are no blocking merge requirements currently visible, making this an opportune time for community contribution.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest - 2026-12-24

## 1. Today's Overview
ZeroClaw remains in an active development cycle with robust contributor engagement. Today, 66 total interactions were recorded across the repository, comprising 10 issue updates and 50 PR updates (36 open, 14 merged/closed). No new releases were published. The project continues its transition from V4 to V5 configuration, evidenced by the large structural PR #12448, while simultaneously addressing critical security and stability concerns in bounded delegation and sandboxing. The user base appears highly active, with multiple contributors submitting fixes and features in the final hours of the year.

## 2. Releases
No new releases were published today. The latest release remains `v0.9.1`, referenced in Issue #11580 regarding the x86_64 Linux binary size cap. Work is ongoing to evaluate whether the 64 MiB size limit should be adjusted upward or if release artifacts need optimization.

## 3. Project Progress
Fourteen PRs were merged or closed today, representing significant momentum across multiple subsystems. The most notable advancement is PR #13625, which fixes the retry logic for HTTP 429 rate-limiting on the last remaining fallback candidate in provider requests. Security hardening continues with PR #13327, which confines cron jobs and skill tools (shell, cron) using Bubblewrap and trait-based policies to prevent environment leakage. Additionally, PR #13605 addresses a critical transcript hydration bug where messages appended during reconciliation were being overwritten, and PR #13618/13619 introduce new web preview capabilities for raster images and PDFs.

## 4. Community Hot Topics
The most discussed issue is #11580 (7 comments), which deals with the x86_64 Linux binary size being 0.7 MB under the 64 MiB release gate. This technical constraint is blocking releases and requires a policy decision on limit adjustment. Issue #9872 (6 comments) highlights a critical security concern where bounded delegate targets write to the delegator's workspace instead of their own—a bug rated S2 severity that could lead to data leakage between agents. On the PR side, #13626 (hide Codex usage button) and #13624 (strip Gemini schema keywords) each received attention today as final-year contributions.

## 5. Bugs & Stability
Severity distribution today shows two S1 (workflow blocked) bugs and multiple S0/S2 concerns. Issue #12137 addresses a Seatbelt profile mis-escaping the "user home dotfiles" read rule on macOS, breaking toolchains under `~/.cargo`, `~/.nvm`, etc. Issue #12302 reports that bounded cross-profile delegation drops forbidden_paths and workspace_only settings, posing a data loss/security risk. However, a fix PR #10391 exists for the underlying delegation issue (#9872), though it requires review to ensure the bounded delegate's workspace and tool ceiling are properly bound beyond the turn.

## 6. Feature Requests & Roadmap Signals
Feature request #13558 proposes adding Exa as a search provider to the web_search functionality, which currently supports 17 providers including DuckDuckGo, Tavily, and Perplexity. Given the timing (submitted 3 days ago), this may be targeted for a Q1 2027 release. The V5 configuration freeze in PR #12448 signals a roadmap milestone, suggesting the project is stabilizing API surfaces ahead of a major version bump.

## 7. User Feedback Summary
Users are actively reporting sandbox escape vectors and transcript corruption bugs. The email channel Issue #11760 notes that in active mode, the channel answers live mail again after a restart if the email arrived while running, due to the `\Seen` flag not being set. WhatsApp Web Issue #11764 reports voice notes being dropped without informing the sender. These indicate a user base that relies heavily on multi-modal input and channel interoperability, with frustration points centered on data persistence and sandbox correctness.

## 8. Backlog Watch
Several important items require maintainer attention. PR #12448 (V5 config freeze) is marked `do-not-merge` and sits at the V4→V5 boundary; its successful merge is a prerequisite for many downstream changes. Issue #13620 (session transcript row dropping) is marked S0 severity (data loss/security risk) and was created yesterday, indicating a recent regression in channel concurrency. Additionally, Issue #12302 (bounded delegation policy loss) from November 9 remains open with no resolution, despite PR #10391 targeting the same area. Maintainers should prioritize reviewing these to close the year with a stable backlog.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*