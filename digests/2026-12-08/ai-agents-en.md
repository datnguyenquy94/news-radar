# OpenClaw Ecosystem Digest 2026-12-08

> Issues: 181 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-08 10:41 UTC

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

Here is the OpenClaw project digest for 2026-12-08.

### 1. Today's Overview
OpenClaw maintained intense development velocity today, processing 500 new Pull Requests and 181 updated Issues against a backdrop of three new beta releases. The project is in a state of rapid iteration, focusing heavily on stabilizing session persistence and plugin reliability ahead of the 2026.12.x stable cycle. Activity is high, with maintainers actively merging fixes for critical session-state bugs and plugin compatibility, though a significant backlog of high-priority stability issues remains open.

### 2. Releases
Three new versions were published today:
*   **v2026.12.6-beta.3**: Focuses on more reliable sessions, ensuring fresh cloud sessions keep their first queued turn and large session lists return complete pages.
*   **v2026.12.5**: Introduces gateway certificate renewal logic that allows clients to remain connected while a replacement chain is being validated or has expired.
*   **v2026.12.6-beta.2**: Preserves acknowledged follow-ups and child-agent results across restarts, ensuring resumed work stays within the original requester's access.

### 3. Project Progress
A massive 500 PRs were updated today, with 263 merged or closed and 237 remaining open. Key merges include:
*   **PR #214987**: Fixes context engine compaction to retain task and tool results, preventing data loss during retries.
*   **PR #215437**: Critical fix for plugin waits losing a subagent's ending on Gateway restart, closing issue #214994.
*   **PR #215660**: Allows shell upgrades to finish while the Gateway starts, resolving false "gateway service unhealthy" errors.
*   **PR #215592**: Fixes Android channel setup to finish without PID namespace links.

### 4. Community Hot Topics
The most discussed Issue is **#207162** (26 comments), a P0 bug regarding SQLite WAL sidecar inode replacement under a live Gateway, causing B-tree corruption and SIGKILL on Linux ext4. Another high-comment thread, **#200224** (20 comments), deals with a beta update refusing retired `heartbeat` configurations. On the PR side, **#215636** (security-boundary rating) and **#215673** (companion session access) are flagged with high merge-risk warnings regarding compatibility and security boundaries, requiring careful maintainer review.

### 5. Bugs & Stability
Today saw a surge of crash-loop and session-state bugs, likely tied to the beta rollout:
*   **#215546** (2 comments): State database lock never released on Android (Termux/proot), blocking gateway startup.
*   **#215227** (3 comments): Catalog attachment timeout preceding retained-resource shutdown hang on Linux (327s watchdog exit).
*   **#215587** (2 comments): Parent-session fork non-idempotency leaving empty `session_windows` rows.
*   **#215650** (gold shrimp rating): Fix to finish Git upgrades that stop in Doctor, addressing data-loss risks.
Numerous PRs today (e.g., #215592, #215669) are directly resolving these stability regressions.

### 6. Feature Requests & Roadmap Signals
Feature development is active, with signals pointing toward better cross-platform and plugin integration:
*   **WhatsApp durable ingress** (#215418): Request to invoke `before_channel_ingress`, currently missing.
*   **Android assistant gesture** (#165102): Feature to start realtime Talk when OpenClaw is the default assistant.
*   **Memory provenance controls** (#209164, #209747): Users are requesting the ability to mark MCP servers as trusted to prevent `USER.md`/`MEMORY.md` quarantine.
*   **Session actor compactification** (#215680): A technical fix to reduce actor heap size by compacting pending-input rows.

### 7. User Feedback Summary
User feedback today highlights a mix of frustration and appreciation for stability. The dominant pain point is **session persistence and state corruption** (WAL issues, database locks on Android, fork idempotency). However, the release of v2026.12.5's certificate renewal feature and the proactive fixes in today's PR cycle (e.g., #215437 for plugin waits) are viewed positively by the community as addressing "production pain points." There is notable dissatisfaction with the frequency of beta-induced breakages (e.g., #200224, #215227), though the rapid merge rate suggests active mitigation.

### 8. Backlog Watch
Several long-critical issues and PRs require maintainer attention:
*   **Issue #207162** (WAL corruption): Open since Nov 28, P0 severity, no fix PR yet.
*   **Issue #200224** (Heartbeat config blocker): Open since Nov 16, blocking stable updates for users with disabled heartbeats.
*   **PR #215636** (Host approval for Claude worktrees): Open since today, marked with 🚨 compatibility merge-risk, currently "ready for maintainer look."
*   **PR #215688** (Delegated config approvals): Open since today, security-boundary rating, waiting on author proof.
*   **Issue #215587** (Fork idempotency): Open since today, impacting session-state integrity.

---

## Cross-Ecosystem Comparison

# Cross-Project Ecosystem Analysis: Personal AI Agent & Assistant Open-Source Landscape

## 1. Ecosystem Overview
The personal AI agent and assistant open-source ecosystem (12 tracked projects) exhibits a bifurcated landscape of rapid innovators and mature stabilizers. The community is currently in a state of intense iteration, with several projects (OpenClaw, CoPaw, LobsterAI, ZeroClaw) processing hundreds of changes daily as they approach 2026 year-end release cycles. Conversely, projects like IronClaw, NanoClaw, and ZeptoClaw demonstrate stabilized maintenance modes with minimal recent activity. The dominant theme across active projects is the resolution of production-critical stability issues—particularly session persistence, adapter reliability, and provider compatibility—rather than foundational feature development. Security hardening and dependency hygiene are also prominent, indicating a maturing ecosystem moving toward production readiness. Notably, four projects (OpenClaw, NanoBot, Hermes Agent, PicoClaw) reported releases or release candidates this period, while others remain in active development without versioned releases.

## 2. Activity Comparison

| Project | Issues Updated | PRs Merged/Closed | Release Status | Health Score |
|---|---|---|---|---|
| **OpenClaw** | 181 | 500 | 3 beta releases (v2026.12.x) | N/A (rapid iteration) |
| **CoPaw** | 19 | 47 | No releases (main branch) | N/A (rapid iteration) |
| **LobsterAI** | 0 | 21 | Targeting release/2026.12.4 | N/A (sprint mode) |
| **NanoBot** | 4 | 19 | v0.5.0 "Brand New Day" released | 7/10 (stable cycle) |
| **Hermes Agent** | 20 | 11 | v0.23.4 (stable) | 7/10 (active maintenance) |
| **ZeroClaw** | 13 | 50 | v0.8.5 (latest) | Maturing codebase |
| **PicoClaw** | 1 | 6 | No releases (main synced) | Low activity |
| **NanoClaw** | 3 | 4 | v2026.11.0 (latest) | Active maintenance |
| **Moltis** | 21 | 15 | 20260913.02 (latest) | High activity sprint |
| **IronClaw** | 1 | 0 | v1.4.1 (stable) | Low activity |
| **PicoClaw** (Note: Duplicate entry, corrected below) | - | - | - | - |
| **Picoclaw** | 1 | 6 | No releases | Low activity |
| **ZeptoClaw** | 0 | 0 | N/A | No activity |

*Notes: OpenClaw and CoPaw represent the "rapid iteration" tier with >40 PRs daily. NanoBot, Hermes Agent, and Moltis show "healthy active maintenance" with 11-21 PRs. ZeroClaw shows high PR volume (50 open) but low merge rate (3 closed). IronClaw and PicoClaw are in stabilization/low-activity modes.*

## 3. OpenClaw's Position

**Advantages vs Peers:**
* **Velocity & Scale:** OpenClaw processes 500 PRs daily—an order of magnitude higher than peers—driven by a three-beta-release cycle preceding the 2026.12.x stable cycle. This intensity suggests either a large active contributor base or a deliberate "release-before-perfect" strategy.
* **Session State Focus:** Technical approach centers on stabilizing session persistence and plugin reliability, with critical fixes for SQLite WAL corruption, plugin wait stability, and Android gateway startup. This positions OpenClaw as infrastructure-heavy rather than feature-heavy.
* **Community Size:** The 26-comment issue threads and 237 open PRs indicate a substantial, engaged community actively testing betas and reporting regressions.

**Technical Approach Differences:**
OpenClaw distinguishes itself through **gateway-centric architecture**—managing session state, plugin compatibility, and cross-platform (Android/Termux) reliability at the infrastructure layer. While Hermes Agent and ZeroClaw also address adapter reliability, OpenClaw's scope encompasses the entire session lifecycle (compaction, retention, certificate renewal) across multiple operating systems. Its focus on "production pain points" (WAL issues, database locks) contrasts with peers' more targeted fixes.

**Community Size Comparison:**
OpenClaw's digest references 500 PRs updated, 263 merged/closed, and 237 remaining open—a volume exceeding the total active PR counts of most other projects in this digest combined. CoPaw's 47 new PRs and LobsterAI's 21 merged PRs represent comparatively modest activity, though CoPaw's "19 new issues + 47 new PRs in single day" suggests a potential catching-up trajectory.

## 4. Shared Technical Focus Areas

| Area | Projects Affected | Specific Needs |
|---|---|---|
| **Session State & Persistence** | OpenClaw, ZeroClaw, NanoClaw, CoPaw | Critical across all projects. OpenClaw addresses WAL corruption and Android database locks; ZeroClaw reports inert context compression config keys; NanoClaw focuses on iMessage local backend reliability; CoPaw deals with transcript store leaks and canceled operation memory writes. |
| **Adapter/Provider Reliability** | Hermes Agent, PicoClaw, ZeroClaw, LobsterAI | QQ/Feishu/WeCom "zombie connections" (Hermes); Telegram orphaned feedback (PicoClaw); Slack Socket Mode liveness detection (ZeroClaw); Feishu history quoting (LobsterAI). |
| **Provider Compatibility** | ZeroClaw, CoPaw, LobsterAI | Custom OpenAI-compatible provider failures (ZeroClaw #13134); model ID configurability (LobsterAI #3287/#3329); OpenAI-compatible model discovery (CoPaw #8974). |
| **Dependency Hygiene** | ZeroClaw, Moltis, IronClaw | serde_json updates for security advisories (ZeroClaw #13126); Nix flake build failures (Moltis #1273); vendor hash resolutions. |
| **Cross-Platform Stability** | OpenClaw, NanoClaw, Hermes Agent | Android/Termux gateway startup (OpenClaw); macOS local backend connections (NanoClaw); Windows kanban deadlocks (Hermes Agent). |

## 5. Differentiation Analysis

**Feature Focus:**
* **Infrastructure & Stability:** OpenClaw, ZeroClaw, NanoClaw, CoPaw—prioritizing session management, provider compatibility, and backend reliability.
* **User Experience & Polish:** LobsterAI (animated companions, trial access removal), Moltis (sandbox PDF reading, model picker alignment), NanoBot (WebUI search, conversation continuity).
* **Platform-Specific Integrations:** Hermes Agent (QQ/Feishu/WeCom adapters), PicoClaw (Telegram stability), NanoClaw (iMessage local backend), Hermes Agent (Nix/Windows infrastructure).

**Target Users:**
* **Power Users/Developers:** OpenClaw, ZeroClaw, CoPaw—engaged with PRs, issue tracking, beta testing, and infrastructure configuration.
* **End-Users/Enthusiasts:** LobsterAI, NanoBot, Moltis—benefiting from UI polish, conversational continuity, and sandboxed capabilities.
* **Specific Platform Users:** Hermes Agent (QQ/Feishu/WeCom chat users), PicoClaw (Telegram users), NanoClaw (iMessage/macOS users).

**Technical Architecture:**
* **Gateway-Centric:** OpenClaw (session state, plugin reliability across gateways).
* **Runtime/Orchestration Focused:** CoPaw, ZeroClaw (agent execution, tool management, context compaction).
* **Client-Facing Polish:** LobsterAI, NanoBot, Moltis (WebUI, desktop experience, user onboarding).
* **Adapter-Layer Specialized:** Hermes Agent, PicoClaw, NanoClaw (third-party chat platform integrations).

## 6. Community Momentum & Maturity

**Rapidly Iterating (High Velocity):**
* **OpenClaw:** 500 PRs daily, three beta releases, active session-state bug hunting. "Production pain points" dominate feedback.
* **CoPaw:** 19 new issues + 47 new PRs in single day indicates pre-release sprint activity. High merge rate (13 closed) against 47 opened suggests aggressive stabilization.
* **LobsterAI:** 21 PRs merged targeting release/2026.12.4 branch; "sprint mode" focus on shipping features and technical debt.

**Stabilizing (Mature Maintenance):**
* **NanoBot:** Post-v0.5.0 release cycle; balanced bug fixes, UI polish, and provider integrations. "Healthy lead-up to 0.5.1 maintenance cycle."
* **Hermes Agent:** "Stabilization phase" after v0.23.4; focused on critical bug fixes (QQ zombie connections, credential management) and patch release anticipation.
* **IronClaw:** Explicit "bug-fix only" maintenance mode after v1.4.1 release; no new PRs or releases.

**Emerging Maturity:**
* **ZeroClaw:** 50 open PRs but only 3 merged in 24h; "maturing codebase with increasing focus on edge-case stability." Indicates transition from rapid feature delivery to reliability focus.
* **Moltis:** "De facto" release imminent after 15 merged PRs; security hardening and dependency fixes suggest year-end stabilization.

## 7. Trend Signals for AI Agent Developers

**1. Session State as Primary Bottleneck**
Across OpenClaw, ZeroClaw, NanoClaw, and CoPaw, the most critical and discussed issues center on session persistence, state corruption, and context management. The inert config keys in ZeroClaw (#10781), WAL corruption in OpenClaw (#207162), and transcript store leaks in CoPaw (#9142) all point to session state as the ecosystem's fundamental technical debt. Developers should prioritize robust session architectures with proper compaction, corruption recovery, and token-budget-aware trimming.

**2. Adapter Reliability as Competitive Differentiator**
Third-party integrations (QQ, Feishu, WeCom, Telegram, iMessage, Slack) consistently report "zombie connections," "permanent give-up after sleep," and "silent delivery failures." Projects investing in robust reconnection logic, proper state cleanup on sleep states, and message deduplication (Hermes Agent's QQ issues, PicoClaw's Telegram fixes, ZeroClaw's SlackSocketMode) will achieve higher production readiness. This is particularly critical for multi-channel assistants.

**3. Provider Compatibility Friction**
Custom OpenAI-compatible endpoints breaking on `tool_calls` missing `index` fields (ZeroClaw #13134), model quota consumption issues (CoPaw #9140/9139), and transcription provider deprecation (NanoBot's whisper-1 shutdown) indicate that cross-provider compatibility remains immature. The trend toward "provider-agnostic" model switching (LobsterAI #3287/#3329) and configurable model IDs suggests growing demand for RPC-compatible source flexibility over API-key-locked providers.

**4. Infrastructure & Dependency Hygiene as Release Gates**
Nix build failures (Hermes Agent #144616, Moltis #1273), security advisory updates (ZeroClaw's serde_json 1.0.157), and Windows-specific bugs (Hermes Agent kanban deadlocks, CoPaw Windows mypy errors) are becoming release-blocking factors. The ecosystem is maturing to where "it works on my machine" is insufficient; CI/CD compatibility across platforms is now a prerequisite for stable releases.

**5. User Feedback Driving Infrastructure Over Features**
User pain points consistently revolve around configuration usability (active_hours bugs, trial access modals), documentation gaps (IronClaw's shell/write_file discrepancy), and reliability rather than novel features. The most upvoted community requests focus on predictable behavior, clear error messages, and efficient resource management—indicating that the market is ready for production-grade reliability over experimental capabilities.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

### NanoBot Project Digest
**Date:** 2026-12-08

#### 1. Today's Overview
Nanobot (github.com/HKUDS/nanobot) shows sustained high activity for a stable release cycle, with **19 PRs merged or closed** and **4 issues updated** in the last 24 hours. The project is in the post-release stabilization phase for v0.5.0 ("Brand New Day"), focusing on refining memory management, webUI usability, and provider integrations. Activity is balanced between bug fixes, UI polish, and foundational architecture work, indicating a healthy lead-up to the 0.5.1 maintenance cycle.

#### 2. Releases
*   **v0.5.0: "Brand New Day"** (Released 2026-12-07)
    *   **Changes:** A major refresh focusing on conversational continuity, memory architecture overhaul, and new CLI capabilities. Key highlights include the ability to continue channel conversations in the WebUI, support for local ACP clients driving nanobot over stdio, and updated transcription defaults.
    *   **Breaking Changes/Migration:** PR #7052 retires JSONL chat history and per-feature proxy migrations. Starting with 0.5.1, conversations use SQLite exclusively; old JSONL files are no longer scanned or migrated during startup, requiring users to ensure their data migrated previously.

#### 3. Project Progress
**Merged/Closed PRs (19 items):**
*   **Memory & Session Stability:** PR #7063 and #7044 focus on recovering from length-truncated archive checkpoints and enabling text search within persisted conversations.
*   **WebUI Polish:** Significant UI improvements were merged, including compact group-by/filter toolbars (#7061), "Response stopped" dividers (#7065), and search jump-to functionality (#7044).
*   **Provider & Architecture:** PR #7051 optimizes MCP tool schema loading, while #7050 introduces local ACP client functionality. The transcription default was updated from `whisper-1` to `gpt-transcribe` (#7069) to avoid the upcoming OpenAI shutdown.
*   **Infrastructure:** Contributor credits were refreshed in the README (#7060).

#### 4. Community Hot Topics
*   **Most Active Issue:** **#7062** ("perf(session): long-running chats materialize the whole transcript on load") – 6 comments. This performance issue highlights the scalability challenges of long-lived conversations, where RSS scales with history size rather than cache count.
*   **Most Active PR:** **#7064** ("fix(runner): harden length recovery for reasoning exhaustion and truncated tool calls") – Open, indicating ongoing work to prevent agent crashes when models hit token limits.
*   **Underlying Need:** The community is actively addressing the transition away from `whisper-1` (#7068, #7069) and refining the agent runner to handle "length" finish reasons gracefully (#7063, #7064), reflecting a focus on reliability and provider migration.

#### 5. Bugs & Stability
*   **Critical/High:** **#7068** is a automated bug report noting that the `openai` transcription provider defaults to `whisper-1`, which OpenAI will shut down on February 26, 2027. This was promptly addressed by PR #7069, which switches the default to `gpt-transcribe`.
*   **Session Corruption:** **#7066** addresses a bug where a successful compaction could later fail archive requests, replaying history the model had already summarized. **#7065** fixes the UI leaving partial answers on screen after a stopped response.
*   **Integer ID Bug:** **#7053** reports that integer message IDs still break subagent reload, a regression from earlier Telegram changes, requiring core loop fixes.

#### 6. Feature Requests & Roadmap Signals
*   **Configurable Yield Time:** **#7058** requests making the default `exec` wait (`yield_time_ms`) configurable, balancing the need to avoid stuck commands with the cost of frequent returns in non-interactive workflows.
*   **New Provider Integration:** **#6499** proposes adding `google-browser-scraper` as a web search provider, and **#5234** integrates `mst-python` as a metasearch provider, indicating a trend toward aggregating search capabilities.
*   **Predictions:** The roadmap suggests continued focus on **memory compaction reliability** and **WebUI search functionality** in the immediate future, with infrastructure (ACP, providers) stabilizing.

#### 7. User Feedback Summary
*   **Satisfaction:** Users are benefiting from the v0.5.0 release, particularly the new conversational continuity features and the resolution of the transcription deprecation.
*   **Pain Points:** The primary friction remains managing **long-term memory/context** (#7062). Users on background/non-interactive tasks are affected by the `yield_time_ms` behavior (#7058). The transition away from JSONL history (#7052) requires user awareness to avoid data loss if not previously migrated.
*   **Use Cases:** The integration of local ACP clients (#7050) and the ability to continue channel conversations (#6714) are highly requested workflow improvements for power users managing multiple chat channels.

#### 8. Backlog Watch
*   **#7062** (Performance): Open since today. Requires maintainer attention to redesign transcript loading/cache mechanisms for long-running chats.
*   **#7058** (Config): Open since 2026-12-07. A configuration fix that would improve the developer experience for non-interactive agent usage.
*   **#7053** (Integer IDs): Open since 2026-12-07. A subtle but impactful bug affecting subagent reliability with Telegram integrations.
*   **#6499** (New Provider): Open since October 2026. A contribution waiting for maintainer review/merge to expand search provider options.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent Project Digest
**Generated on:** 2026-12-08
**Source:** GitHub Repository `github.com/nousresearch/hermes-agent`

## 1. Today's Overview
The Hermes Agent project shows **moderate but focused activity** as it approaches the end of 2026. Today saw a surge of issue updates (20 total) and a healthy volume of pull request merges (11 closed), indicating active development momentum. The project maintains a healthy ratio of closed to open issues (12 closed : 8 open), suggesting good maintenance cadence. However, the day is marked by the emergence of several critical bugs affecting core adapters (QQ Bot, Feishu) and platform stability (Nix builds, credential management), alongside a wave of new feature PRs focusing on plugin catalog expansion and desktop awareness. The overall health appears stable, though the concentration of platform-specific bugs in QQ, Feishu, and WeCom adapters warrants attention.

## 2. Releases
No new releases were published today. The latest stable version remains **v0.23.4** (referenced in issue #160384). Given the volume of merged PRs today (including #158289 for cron approvals and #159303 for browser security), a patch release (likely v0.23.5) is anticipated in the near term to address the cluster of critical bugs identified today.

## 3. Project Progress
**Merged/Closed PRs (11 today):**
*   **Plugin Catalog Expansion:** Significant activity in the plugin ecosystem. PR #165087 added AIVideoWatch; #164648 bumped hermes-lang-no; #165135 added atlas-intelligent-ui. This indicates a push to broaden Hermes' connector and tool integrations.
*   **Core Bug Fixes:** PR #144701 fixed gateway serial queue control reads; #158289 improved cron job approval mechanisms; #159303 addressed browser code execution security; #166116 resolved icon regeneration CI flakiness.
*   **Infrastructure & Compatibility:** PR #144287 addressed a critical Windows kanban deadlock; #166115 fixed Windows in-app update test failures.

## 4. Community Hot Topics
The most discussed issues today reflect a mix of long-standing adapter quirks and recent regressions.

*   **QQ Bot Stability (Issues #19821, #119848, #160270):** A recurring theme of WebSocket resilience. #19821 reports a "zombie" state where the adapter waits 18+ hours on a dead connection. #160270 is critical, noting the adapter "permanently gives up" after lid-closed sleep, with backoff failing to reset. #119848 deals with duplicate message delivery on WebSocket resume. **Underlying Need:** Robust reconnection logic, proper state cleanup on sleep, and message deduplication.
*   **Credential Management (Issue #146059):** A bug where re-saving a removed numbered env key (e.g., `DEEPSEEK_API_KEY_2`) leaves the key "silently never used." PR #166119 directly addresses this, lifting the suppression.
*   **Nix Versioning (Issue #144616):** A persistent pain point where Nix builds report version 0.0.0, preventing the Home Assistant plugin from loading (requires >=0.21.5).

## 5. Bugs & Stability
**High Severity Bugs Reported Today:**
*   **QQ Bot "Zombie" Connection (#19821):** The adapter enters a state where TCP appears alive but the QQ server has silently dropped the connection. The gateway waits indefinitely without triggering reconnection. *(Comments: 7, Updated: Today)*
*   **Feishu Card Clicks Dropped (#160384):** On v0.23.4, custom interactive card button clicks are dropped because the synthetic `/card` slash command lacks a gateway handler for `form_value`. *(Comments: 2, Updated: Today)*
*   **QQBot Sleep Failure (#160270):** Adapter permanently gives up after lid-closed sleep; backoff never resets, leaving the adapter dead until manual restart. *(Comments: 0, Updated: Today)*
*   **Nix Version 0.0.0 (#144616):** Home Assistant plugin fails to load due to version mismatch. *(Comments: 4, 👍: 3, Updated: Today)*

**Fix PRs Exist:** Yes, several bugs have corresponding PRs. Notably, #166119 fixes the numbered env key suppression (#146059), and #166116 fixes the icon regeneration CI issue.

## 6. Feature Requests & Roadmap Signals
Several feature PRs merged or opened today signal near-term roadmap direction:
*   **Desktop Awareness (#165938, #165747, #165733):** A cluster of PRs from teknium1 focuses on "awareness"—letting Hermes watch connected accounts (email, calendar, Slack), triage changes in batches, and operate within a daily budget. This suggests a push towards more proactive, context-aware assistant behavior.
*   **Plugin Catalog Updates:** Multiple PRs (#166120, #166100, #165087, #165135) updating or adding providers (EXAONE, Gadget, AIVideoWatch, Atlas UI). This indicates an active effort to keep the plugin ecosystem current.
*   **Cron Automation (#158289):** Improvements to model-made job scheduling and the `cron.proactive` switch, allowing Hermes to approve jobs by capability tier.

## 7. User Feedback Summary
**Satisfaction Drivers:**
*   Users appreciate the expanding plugin catalog and the new "awareness" features that allow Hermes to monitor external accounts without spawning full agent runs.
*   The core agent reasoning and tool usage remain stable, with several PRs focused on refining the tool-streaming and cache management.

**Dissatisfaction Pain Points:**
*   **Adapter Reliability:** A significant portion of user frustration stems from unreliable third-party integrations (QQ, Feishu, WeCom). The "zombie connection" and "permanent give-up after sleep" bugs are recurrent themes that degrade the reliability of these specific chat channels.
*   **Versioning/Installation Friction:** Nix users face version resolution issues (0.0.0), and Windows users encounter kanban deadlocks. These "build environment" bugs create high friction for specific user segments.
*   **Credential Lifecycle:** The bug where removing and re-adding numbered env keys silences the credential is a concrete usability obstacle for power users managing multiple API keys.

## 8. Backlog Watch
*   **#166118 (Open, 0 comments):** A newly opened bug regarding Auxiliary Responses being rejected as "unsupported clients" on working main routes. This is a beta/API compatibility issue that may require maintainer attention if it blocks vision or compression features.
*   **#166112 & #166111 (Open, 0 comments):** Related perf/bug issues regarding malformed tool-JSON retry flags and background review fork cache inconsistencies. These are technical debt items that, if left unaddressed, could lead to model output parsing failures.
*   **#118619 (Closed, 4 comments - Updated Today):** The camofox VNC live-view link discovery bug. While closed, the fact it was updated today suggests it may have been recently re-opened or re-evaluated, but the underlying issue (camofox `/health` not exposing `vncPort`) is a classic "upstream dependency" problem that often resurfaces.

**Project Health Score: 7/10**
The project is actively maintained with a good flow of merged PRs, but is currently stressed by a cluster of platform-specific adapter bugs (QQ, Feishu, WeCom) and infrastructure growing pains (Nix/Windows). The development focus is shifting strongly toward "awareness" and plugin expansion, which are positive signs of product evolution.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Date:** 2026-12-08

## 1. Today's Overview
PicoClaw exhibits low daily activity with only 1 closed issue and 6 merged PRs processed in the last 24 hours. The project appears to be in a maintenance and consolidation phase, with the recent merge of PR #1546 bundling fixes from five earlier PRs (#1480, #1479, etc.). Despite the quiet surface activity, the repository is currently synced with upstream/main (per PR #2810), incorporating over 1,000 commits, suggesting active underlying development. The community is currently focused on minor language translations and Telegram stability improvements, with no new releases published today.

## 2. Releases
No new releases were published today. The project remains on its latest released version, with development activity focused on pull request merges and upstream synchronization rather than versioned releases.

## 3. Project Progress
Six pull requests were merged/closed today, representing a mix of bug fixes and synchronization work:
*   **PR #1546** and **PR #1559** merged batches of fixes from earlier open PRs, addressing diverse issues across the codebase.
*   **PR #3482** fixed a Telegram feedback orphan issue and honored flood cooldowns, preventing stalled progress messages.
*   **PR #3478** translated device code labels into Brazilian Portuguese for the OpenAI sign-in flow.
*   **PR #2810** synchronized the project with 1095 commits from upstream/main and forward-ported customizations, including agent loop and tool reorganizations.

## 4. Community Hot Topics
The most active discussion today centers on **Issue #3470** ([stale] [Feature] Add LLMTR as an OpenAI-compatible provider), created on 2026-11-14 and updated 2026-12-07. It has attracted 3 comments, indicating community interest in integrating LLMTR (https://llmtr.com), an OpenAI-compatible gateway. This suggests a user need for simplified access to LLMTR's model catalog without custom endpoint configuration. On the PR front, **PR #3482** (fix telegram orphaned feedback) and **PR #3478** (i18n Brazilian Portuguese) are the current open topics, though they have no comments yet.

## 5. Bugs & Stability
The most notable stability fix today is **PR #3482**, which addresses a specific Telegram bug where a completed scheduled turn left a progress message being edited for nearly nine hours, and where independent senders ignored Telegram's flood-control deadlines. This was ranked as the primary bug fix of the day. No other crash reports or regressions were reported in the 24-hour window; the closed issues and merged PRs primarily consist of dependency updates, synchronization, and minor i18n fixes.

## 6. Feature Requests & Roadmap Signals
The primary feature signal is **Issue #3470**, requesting the addition of LLMTR as a built-in OpenAI-compatible provider in the model catalog. The user notes they can already point to a custom endpoint but desires a built-in option. Given the project's current focus on Telegram stability and i18n, this LLMTR integration may be a longer-term roadmap item, but it represents a clear user demand for expanded LLM provider support.

## 7. User Feedback Summary
User feedback today is split between **stability/usability** and **localization**:
*   **Stability:** The Telegram flood cooldown and orphaned feedback issue (#3482) highlights a pain point for users relying on automated turn scheduling, where visual progress can become misleading or stuck.
*   **Localization:** The Brazilian Portuguese translation (#3478) indicates an effort to improve the sign-in experience for Portuguese-speaking users, fixing labels that were partly in English.
*   **Feature Request:** The LLMTR provider request (#3470) reflects a desire for broader LLM gateway compatibility out-of-the-box.

## 8. Backlog Watch
*   **Issue #3470** ([stale] [Feature] Add LLMTR as an OpenAI-compatible provider) - Created 2026-11-14, has 3 comments but no maintainer response or implementation yet. This is the most significant open item by community interest.
*   **PR #3482** (fix telegram orphaned feedback) - Open since 2026-11-30. While merged today, its presence in the recent activity log shows the project's focus on refining platform-specific integrations.
*   **PR #3478** (i18n Brazilian Portuguese) - Open since 2026-11-29, awaiting review/merge to complete the localization fix.

### GitHub Links
*   **Issue #3470:** [sipeed/picoclaw Issue #3470](https://github.com/sipeed/picoclaw/issues/3470)
*   **PR #3482:** [sipeed/picoclaw PR #3482](https://github.com/sipeed/picoclaw/pull/3482)
*   **PR #3478:** [sipeed/picoclaw PR #3478](https://github.com/sipeed/picoclaw/pull/3478)
*   **PR #1546:** [sipeed/picoclaw PR #1546](https://github.com/sipeed/picoclaw/pull/1546)
*   **PR #1559:** [sipeed/picoclaw PR #1559](https://github.com/sipeed/picoclaw/pull/1559)

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw Project Digest**
**Date:** 2026-12-08
**Source:** github.com/qwibitai/nanoclaw

### 1. Today's Overview
NanoClaw exhibited moderate activity on 2026-12-08, with three Issues and four Pull Requests updated within the last 24 hours. The project remains in a state of active maintenance, focusing heavily on the iMessage local backend and OneCLI integration. Notably, no new releases were published today, suggesting the team is prioritizing bug fixes and critical infrastructure updates over feature rollouts. The convergence of multiple iMessage-related PRs indicates a push to stabilize the local backend, which has been a source of user frustration regarding silent message delivery.

### 2. Releases
No new releases were published on 2026-12-08. The latest tagged version remains `v2026.11.0`. Given the volume of open PRs addressing backend adapters and agent images, a release candidate or patch is likely imminent once the current PRs are merged and tested.

### 3. Project Progress
Four Pull Requests were updated today, representing significant progress on the iMessage local backend infrastructure. PR #4648 aims to run the local backend natively on `@spectrum-ts/imessage-local` to resolve reliability issues where messages fail to arrive or are sent as SMS instead of iMessage. PR #4649 follows by updating the `/add-imessage` setup to install this native backend and migrate existing installs. Additionally, PR #3109 addresses a bug where inbound iMessage attachments (HEIC) arrive without data bytes in local mode, ensuring attachments are properly converted to JPEG. These changes collectively advance the project's goal of a stable, native local iMessage experience.

### 4. Community Hot Topics
The most active discussion centers on the iMessage local backend (#4647, #4648, #4649). Issue #4647, created today by amarcin-ai, highlights a critical bug: the `chat-adapter-imessage@0.1.1` sends messages via a "bare buddy" (wrong service) and lacks an upgrade path, directly impacting the reliability of local iMessage setups. This is compounded by Issue #2088, which has tracked silent outbound send failures in iMessage local mode since April 2026, noting that launchd-managed nodes cannot acquire Automation permission. On the integration front, Issue #4068 remains open, requesting support for OneCLI 2.x gateway to enable Google Docs editing scopes, though it has seen no updates in several weeks.

### 5. Bugs & Stability
Three bugs were reported or updated in the last 24 hours, all relating to the iMessage local backend.
*   **Issue #4647** (Critical): The iMessage local backend (`chat-adapter-imessage@0.1.1`) sends via a "bare buddy" (wrong service) and has no upgrade path. This is the most severe current issue as it breaks the core messaging functionality.
*   **Issue #2088** (High): Outbound iMessage replies fail silently in local mode because the launchd-managed node cannot get Automation permission. This has been open since April 2026.
*   **Issue #3109** (Medium): A bug in `channels/imessage` where inbound attachment bytes are not read in local mode, resulting in agents seeing only filenames instead of image data.
*   **Fixes exist:** PRs #4648 and #4649 are directly targeted at resolving the stability issues in #4647 and #2088.

### 6. Feature Requests & Roadmap Signals
The roadmap is currently dictated by backend infrastructure needs rather than new user-facing features.
*   **OneCLI 2.x Gateway:** Issue #4068 signals a need to update the OneCLI dependency to support Google Docs editing scopes. This is a dependency upgrade required for modern Google Workspace integration.
*   **Native Local Backend:** The series of PRs (#4648, #4649) signals a roadmap shift toward a native `@spectrum-ts/imessage-local` adapter, moving away from the current `@photon-ai/imessage-kit` implementation to improve reliability and maintenance.

### 7. User Feedback Summary
User feedback, as evidenced by the open issues, paints a picture of a powerful tool experiencing growing pains with its integration layers. The most significant dissatisfaction stems from the iMessage local mode (#2088, #4647), where users report messages failing to send or being converted to SMS without clear error logs. The Google Docs integration (#4068) also represents a friction point for users relying on NanoClaw for document collaboration. Overall, the community appears satisfied with the agent's capabilities but is experiencing instability in the macOS local backend connections.

### 8. Backlog Watch
*   **Issue #4647:** Created today, already has 0 comments but is critical. The maintainer should prioritize this as it blocks the local iMessage backend from functioning correctly.
*   **Issue #2088:** Open since 2026-04-29 with 1 comment. This long-standing issue regarding Automation permission for launchd nodes requires maintainer attention to determine if a fix is possible or if a workaround/documentation update is needed.
*   **PR #4648 & #4649:** These PRs are interdependent and require review to migrate the local iMessage backend. Their merge would significantly reduce the backlog of iMessage bugs.
*   **Issue #4068:** While created in October 2026, the lack of recent updates suggests the maintainer may need to assess the OneCLI 2.x migration path or communicate a timeline to users requesting Google Docs support.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest
**Date:** 2026-12-08
**Repository:** [github.com/nearai/ironclaw](https://github.com/nearai/ironclaw)

## 1. Today's Overview
IronClaw maintains a state of low but focused activity as we enter early December. The project updated a single open issue in the last 24 hours, reflecting ongoing quality assurance efforts rather than feature development. With no new releases, merged pull requests, or PR activity, the project appears to be in a stabilization phase, likely addressing feedback from the recent v1.4.1 release. The solitary updated issue centers on workspace boundary enforcement for built-in tools, suggesting the maintainers are prioritizing tool integrity and sandbox safety over new capabilities at this time.

## 2. Releases
No new releases were published today. The most recent tag remains **v1.4.1** (commit `b011eb3`), released approximately one week prior to this digest. No breaking changes or migration notes are associated with the current snapshot, as the activity consists solely of a bug report update rather than a version bump.

## 3. Project Progress
No pull requests were merged or closed in the last 24 hours. Merged activity has been stagnant, indicating that the v1.4.1 release is likely in a "bug-fix only" maintenance mode. Development focus appears to have shifted from merging contributions to triaging and resolving reported regressions, particularly those affecting the core tooling sandbox.

## 4. Community Hot Topics
The community's primary focus is Issue #8175, the only item updated today. The report, created on 2026-11-29 and last updated 2026-12-07, has accumulated one comment and zero upvotes, suggesting it is an internal or early-stage QA finding rather than a widely reported crisis. The issue highlights a discrepancy between the `write_file` tool's documented workspace limits and the `shell` tool's behavior, pointing to a potential gap in the project's documentation or runtime enforcement. This reflects a broader user need for consistent cross-tool boundaries when operating within restricted workspace environments.

**Link:** [nearai/ironclaw Issue #8175](https://github.com/nearai/ironclaw/issues/8175)

## 5. Bugs & Stability
The sole reported issue (#8175) addresses a workspace boundary violation where the `builtin__shell` tool writes outside the designated workspace, while `builtin__write_file` correctly refuses such operations. This is a stability concern regarding the sandboxing of built-in tools; if left unaddressed, it could allow unintended file system access or path traversal via the shell interface. No fix PRs are currently open, and the issue remains in an "open/active" state, requiring maintainer triage to determine whether the shell tool's behavior is intentional or a bug requiring a patch.

## 6. Feature Requests & Roadmap Signals
No feature requests or roadmap signals are evident in today's data. The absence of new PRs or issues requesting capabilities suggests the project's roadmap is currently consumption-driven rather than feature-driven. Given the recent v1.4.1 release and the focus on workspace limits, the next version may prioritize polishing existing tool behaviors and expanding documentation to cover edge cases like the shell/write_file discrepancy, rather than introducing new agentic capabilities.

## 7. User Feedback Summary
User feedback, as captured by the recent QA test, reveals a pain point concerning the "docs don't say the limit is file-tools only." This indicates that the project's documentation may be unclear about which built-in tools respect workspace boundaries and which do not. Users likely expect a consistent sandbox model across all CLI or agent tools, and the current ambiguity could lead to accidental data leaks or confusing behavior when scripting automated workflows. Satisfaction is likely mixed among power users who rely on shell integration, while casual users may encounter unexpected permission errors.

## 8. Backlog Watch
**Long-unanswered Issue:** #8175 (created 2026-11-29, updated 2026-12-07)
This issue sits in a precarious position—it was updated very recently (yesterday), but has not been resolved or closed. Given its focus on a fundamental sandbox boundary, the maintainers should prioritize a response to confirm if this is a bug, by-design behavior, or a documentation gap. The lack of a fix PR or maintainer comment after a week of visibility suggests this may be waiting on a design decision or a contributor with deep knowledge of the tool's path-resolution logic.

**Stale PR Watch:** No open pull requests were reported in the last 24 hours, so there are no active PRs requiring immediate maintainer attention at this time.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

Here is the project digest for LobsterAI based on the 2026-12-08 data snapshot.

### 1. Today's Overview
The LobsterAI project experienced a highly active development day on 2026-12-08, with 21 pull requests merged or closed, indicating a significant push towards the upcoming release cycle (release/2026.12.4). Despite the high volume of changes, the issue queue remained static with 0 new issues opened in the last 24 hours, suggesting that the development team is currently in a "sprint" mode focused on shipping features and technical debt rather than triaging new user feedback. The absence of new releases and the closed state of all issues imply a temporary freeze on new feature requests to allow for stabilization before a potential release.

### 2. Releases
No new releases were published today. The latest activity centers on PRs targeting the `release/2026.12.4` branch. Development appears to be converging on this version, with multiple PRs (e.g., #3287, #3329) explicitly mentioning it as the target release.

### 3. Project Progress
Today saw the merger of 20 PRs, with a heavy focus on **DSH (Desktop Session Handler) architecture**, **model configuration**, and **image handling**.
*   **DSH & Agents:** Significant refactoring occurred in PRs #3334 and #3333, unifying subagent delegation rules and hardening model selection persistence. PR #3327 improved follow-up delivery stability.
*   **Image & IM:** PRs #3326 and #3324 addressed critical image restoration and Feishu history quoting features following session resets.
*   **Compaction & Performance:** PR #3330 capped the default retain budget to optimize credit consumption, and PR #3319 tackled memory retention issues in long-running sessions to prevent context bloat.
*   **UI/UX Polish:** PR #3335 linked the "0.01 unlock 1000 credits" menu to the subscription page, while PR #3331 removed the automatic new-user trial popup.

### 4. Community Hot Topics
The most discussed item is **PR #3312** (Open), which proposes a new "Custom Animated Desktop Companions" feature. This feature allows users to generate animations for companion characters via a suite market or floating ball settings. With 0 comments but high visibility, it represents a strong user demand for personalization and "character" AI experiences, moving beyond pure utility to entertainment and aesthetic customization.

### 5. Bugs & Stability
The day was dominated by bug fixes and stability improvements rather than crash reports.
*   **Image Delivery:** PR #3326 restored image generation/delivery after session resets.
*   **Feishu Integration:** PR #3324 restored quoted links and rich-text targets in Feishu replies.
*   **Telemetry:** PR #3321 addressed a critical performance bottleneck. It throttles remote memory snapshots to prevent exponential growth of log files (predicted ~1.2M–3.5M new events/day if unchecked), demonstrating a proactive approach to client stability.
*   **No critical crashes** were reported in the 24h window; the merged PRs primarily focus on "correctness" and "performance."

### 6. Feature Requests & Roadmap Signals
Beyond the animated companions (#3312), the roadmap is heavily influenced by **Model Provider Flexibility**.
*   PR #3287 and #3329 highlight the addition of configurable model IDs and support for compatible models (like Clef) without strict vendor allowlists. This suggests a roadmap trend toward "provider-agnostic" model switching, allowing users to pull from various RPC-compatible sources rather than being locked into specific API keys.

### 7. User Feedback Summary
User feedback today revolves around **account management and trial access** (PRs #3335 and #3331) and **session continuity** (PRs #3319 and #3326).
*   **Pain Point:** The removal of the automatic "0.01 unlock 1000 credits" popup (#3331) indicates user frustration with intrusive onboarding modals, balanced by the team's effort to retain access via the account menu (#3335).
*   **Satisfaction:** The focus on "reusing visible images" (#3320) and "capped retain budgets" (#3330) suggests users are sensitive to resource costs (credits/tokens) and appreciate when the AI efficiently manages context without wasting resources.

### 8. Backlog Watch
**PR #3312** (Custom Animated Desktop Companions) is the primary item requiring maintainer attention. While it has no comments yet, it is a "Feature" PR that, if merged, would significantly expand the product's UI capabilities. Its placement in the "Latest Issues/PRs" list alongside bug fixes suggests it may be awaiting code review or CI validation.

Additionally, the high volume of "Liuzhq/2026.12.4" PRs (e.g., #3322, #3318, #3325) indicates a bulk of changelog or metadata updates being prepared for the release branch, which maintainers should verify for completeness.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

Here is the Moltis project digest for 2026-12-08.

### **Today's Overview**
Moltis concluded a highly active release day on 2026-12-08, shipping a massive batch of 15 merged/pull requests. The project transitioned from a state of accumulating bugs and feature requests to a focused sprint on stability, security hardening, and packaging fixes. With 21 issues closed and zero new releases, the maintainer team (primarily "penso") successfully resolved critical runtime bugs and dependency vulnerabilities, positioning the project for a more stable end-of-year period.

### **Releases**
No new releases were published today. The latest tagged version remains `20260913.02`. However, the volume of merged PRs suggests a "de facto" release is imminent, likely incorporating the fixes from today's activity.

### **Project Progress**
The day's most significant progress was the resolution of long-standing configuration and runtime bugs. Key advancements include:
*   **Heartbeat & Scheduling:** PR #1352 and #1208 finally addressed the `active_hours` configuration bug (issues #1205 and #1223), ensuring the heartbeat respects configured active windows instead of running continuously.
*   **Runtime Stability:** PR #1350 injected runtime datetime formatting, fixed `web_fetch` User-Agent headers for GitHub API compatibility, and corrected YAML quoting in `create_skill`.
*   **Sandbox & Tooling:** PR #1347 enabled PDF text extraction in sandboxed sessions (fixing issue #1328), and PR #1349 handled empty `active_tools` lists in `spawn_agent` (fixing issue #1277).
*   **Security Hardening:** Three security-focused PRs (#1342, #1353, #1355) hardened SSRF guards, restricted-host sandboxes, and local-LLM templates.

### **Community Hot Topics**
The most discussed topics centered on configuration edge cases and sandbox limitations.
*   **Heartbeat Configuration (Issue #1205 / PR #1352):** The community reported that `heartbeat.active_hours` was ignored, running the agent continuously. This was a high-priority fix, with the resolution now correctly enforcing the `start` and `end` times.
*   **Sandboxed PDF Reading (Issue #1328 / PR #1347):** Users reported that the `Read` tool refused PDFs in Docker/Podman sessions. The merged fix is critical for users running Moltis in containerized environments.
*   **Model Picker Clutter (Issue #1322):** The desktop app was listing reasoning models multiple times. This was resolved in PR #1351 by aligning the model picker logic with the provider capabilities.

### **Bugs & Stability**
Stability improvements were the dominant theme today. The team closed 21 issues, ranging from critical runtime failures to quality-of-life bugs:
*   **Critical:** `web_fetch` omitting User-Agent (Issue #1305) and `AgentEnd`/`MessageSending` hooks not dispatching (Issue #1255) were both fixed.
*   **Configuration:** The `active_hours` bug (Issue #1223) where `end: "24:00"` caused the configuration to fail-open (always active) was resolved.
*   **Dependency Risks:** The Nix flake build failure (Issue #1273) due to missing vendor hashes was fixed, ensuring the project can be built from source on NixOS.

### **Feature Requests & Roadmap Signals**
Analysis of closed PRs reveals a roadmap focused on **interoperability and sandbox capability**.
*   **Provider Failover:** The addition of provider failover for `spawn_agent` (PR #1349) addresses a gap where sub-agents would fail entirely if a single model provider went down.
*   **Desktop Polish:** Aligning the model picker and DeepSeek Flash reasoning support (PR #1351) indicates a push to improve the local/desktop user experience.
*   **Voice ID Maintenance:** The proactive replacement of expiring ElevenLabs voice IDs (PR #1348) shows an active effort to maintain third-party integrations.

### **User Feedback Summary**
User feedback today highlighted two primary pain points being actively resolved:
1.  **Sandbox Limitations:** Users running Moltis in Docker or Podman environments were frustrated by the inability to read PDFs and the continuous heartbeat activity regardless of config.
2.  **Scheduler Configurability:** Users found the `active_hours` setting unintuitive and ineffective, particularly the `end: "24:00"` default, which they felt should represent "end of day" but was causing the service to run 24/7.

### **Backlog Watch**
Several important items remain open and require maintainer attention:
*   **Issue #1331:** Expiration of ElevenLabs voice IDs. While a PR (#1348) was merged to replace them, the underlying `inputs.md` file needs updating to reflect the new IDs for new accounts.
*   **Issue #1328 (PDF Sandbox):** Although PR #1347 was merged, the issue highlights a broader sandbox capability gap that may require further architectural work for image processing.
*   **PR #1354:** While merged, the "Apple Container proxy/DNS" fix addresses a niche but severe deployment blocker for corporate macOS users; monitoring the deployment success of this fix is recommended.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

### CoPaw Project Digest
**Generated on:** 2026-12-08
**Repository:** [agentscope-ai/CoPaw](https://github.com/agentscope-ai/CoPaw) (specifically QwenPaw issues/PRs)

---

#### 1. Today's Overview
The CoPaw project (QwenPaw) shows extremely high activity for 2026-12-08, with **19 new issues** and **47 new PRs** opened on the current day. Despite the heavy influx, the repository has **0 new releases**, indicating continuous development on the `main` branch. The volume of activity suggests a pre-release sprint or a rapid bug-fixing push ahead of a potential 2.4.0 or 3.0.0 release. The project health appears robust, with a high merge rate (13 PRs closed in the last 24h against 47 opened), though the sheer volume of new issues may strain triage capacity.

#### 2. Releases
No new releases were published today. The latest version remains **2.3.1b3** (or latest beta), with development activity focused on the `main` branch. Users should expect upcoming changes reflected in the PR pipeline rather than a new tagged release today.

#### 3. Project Progress
**Merged/Closed PRs (13 items):** Today saw significant polish and bugfixes across core backend, providers, and console utilities. Key merges include:
*   **PR #9142:** Fix for transcript store leak on recovery failure (SQLite connection management).
*   **PR #9141:** Addition of the Desearch web search provider for agent tools.
*   **PR #9078:** Fix for Linux browser launch detection (addressing false positives with KDE/kfmclient).
*   **PR #8974:** Recognition of `max_input_tokens` in OpenAI-compatible model discovery.
*   **PR #8933/8932:** Fixes for video memory merging and segmentation logic.

A substantial number of PRs focus on type-safety, Windows compatibility (`local_sandbox.py`), and JSON handling stability, indicating a push for code quality and cross-platform reliability.

#### 4. Community Hot Topics
*   **Issue #9143 (Open):** Proposal for generic remote tool execution capability for QwenPaw Runtime. This high-interest proposal (1 comment) stems from Issue #8959 and reflects the community's drive to decouple tool execution environments from the Runtime, allowing shared usage across Agents and Hub-managed Runtimes.
*   **Issue #9134 (Open):** Feature request for "Multiple Chat Agents," allowing a single agent to call `chat_agents` tools in parallel without waiting for sequential completion. This highlights a demand for more scalable, concurrent agent workflows.
*   **PR #9110 (Open):** Major refactor of the website from Vite SPA to Next.js static export. This infrastructure change aims to modernize the web frontend and improve deployment stability on GitHub Pages.

#### 5. Bugs & Stability
A wave of backend and runtime bugs was reported today (2026-12-08), primarily affecting the core session/agent orchestration:
*   **Critical:** Issue #9140 & #9139 – Model quota consumption and token-usage history erasure upon cancellation/read errors.
*   **High:** Issue #9138 & #9137 – Canceled backend operations stranding auto-memory writes and failed channel delivery dropping queued requests.
*   **Medium:** Issue #9126 & #9127 – "Steer" re-connection issues consuming iteration budgets and messages bypassing the queue when `STEER_SUBMIT_QUEUE.maxSize=0`.
*   **Note:** Several of these bugs have corresponding open PRs (e.g., #9142) targeting the same subsystems, suggesting an active effort to stabilize the 2.3.1b3 release cycle.

#### 6. Feature Requests & Roadmap Signals
*   **Remote Tool Execution (#9143):** The community is actively requesting a standardized way for Runtimes to execute tools remotely, separating the execution environment from the model runtime. This is likely a priority for the "Enterprise" or "Platform" roadmap.
*   **Multiple Chat Agents (#9134):** The ability to run parallel `chat_agents` calls represents a significant UX improvement for complex multi-tool workflows.
*   **Team Runtime Migration (#9130):** A proposal to migrate shared space capabilities into a "Team Runtime" model, allowing shared access to agents/sessions while preserving individual user identity.

#### 7. User Feedback Summary
Users are reporting acute stability issues in the current beta (2.3.1b3), specifically regarding the "Steer" feature's interaction with iteration budgets and the Feishu channel long-connection loss (Issue #8991, closed today). The high volume of "invalid" bug reports regarding `cur_iter` and `max_iters` suggests confusion or edge cases in the session management logic. Conversely, the influx of PRs fixing JSON parsing, video memory, and provider discovery indicates that the community and maintainers are proactively addressing quality gate failures (like the Windows mypy errors) to enable smoother future releases.

#### 8. Backlog Watch
*   **Issue #8359 (Open, Updated Today):** Docker runtime failure when running Hub in a container, due to hardcoded `127.0.0.1` in readiness probes. This infrastructure issue has been open since October 2026 and requires maintainer attention for containerized deployment stability.
*   **Issue #8959 (Referenced):** The parent issue for remote tool execution and team runtime migration. While #9130 and #9143 address splits of this, the original implementation status remains the foundation for these new requests.
*   **PR #9110:** The website migration PR is large-scale ("XXXL" size) and requires maintainer review to ensure the GitHub Pages deployment pipeline remains functional post-migration.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest - 2026-12-08

## 1. Today's Overview
ZeroClaw remains in an active development cycle with high short-term churn. As of 2026-12-08, the project reports **13 open issues** and **50 open pull requests**. The issue queue is dominated by runtime and configuration bugs affecting agent behavior, while PR activity reflects a push toward provider compatibility, channel reliability, and context management. No new releases were published today, but the merge rate is steady with 3 PRs closed in the last 24 hours. The project health assessment indicates a maturing codebase with increasing focus on edge-case stability (e.g., tool output handling, provider semantics) alongside new feature delivery.

## 2. Releases
No new releases were published today. The latest release remains v0.8.5, with development occurring on the `master` branch. Maintenance activity has focused on dependency updates (e.g., serde_json 1.0.157 to address RUSTSEC advisories) and targeted bugfixes rather than version bumps.

## 3. Project Progress
Three PRs were merged/closed in the last 24 hours:
- **#13126**: Updated `serde_json` to 1.0.157 across the root `Cargo.lock` to resolve security advisories RUSTSEC-2026-0649 and RUSTSEC-2026-0650.
- **#12940**: Retired the unused gateway voice duplex protocol and VAD trait, cleaning up legacy config sections.
- **#13139**: Re-recorded ACP golden fixture for `_meta` usage accounting to align with recent session/prompt result changes.

Additional PRs showing significant progress include **#13124** (opt-in thinking level from request difficulty) and **#13125** (sending turn thinking level as reasoning effort), both authored by LaurensBosscher and targeting provider compatibility.

## 4. Community Hot Topics
The most discussed issues today center on **context management** and **provider behavior**:

- **#10780** ([open, p1, high severity](https://github.com/zeroclaw-labs/zeroclaw/issues/10780)): "Restore proactive token-budget context compaction." Users report that ZeroClaw v0.8.5 lacks proactive, token-budget-driven context trimming, relying only on message-count-based trimming. This has accrued 5 comments and reflects a core pain point in agent usability.

- **#10781** ([open, p2, medium severity](https://github.com/zeroclaw-labs/zeroclaw/issues/10781)): "Remove or implement inert context/history config keys." Six comments flag that several accepted config keys (e.g., `context_compression.*`, `history_pruning.keep_recent`) are inert in v0.8.5—users set them expecting reduced token usage with no effect.

- **#13134** ([open, S1, blocked](https://github.com/zeroclaw-labs/zeroclaw/issues/13134)): "Custom OpenAI-compatible provider fails with 'invalid semantic completion' when tool_calls omits 'index' field." Zero comments yet, but this is a hard blocker for anyone using a non-OpenAI endpoint for tool calling.

- **#13133** ([open, risk:high](https://zeroclaw-labs/zeroclaw/issues/13133)): "Slack Socket Mode: no client-side liveness detection." A silently dead connection can park the read loop for 28+ hours. Zero comments, but the severity is high and the issue was created today.

- **#13121** ([open](https://github.com/zeroclaw-labs/zeroclaw/pull/13121)): "Fold message text into outbound media captions." Merged today; addresses a UX gap where text and media were always delivered as separate messages on WhatsApp/Telegram.

## 5. Bugs & Stability
Bug reports today span severity S1 (workflow blocked) to S2 (degraded behavior):

| Issue | Severity | Status | Summary |
|---|---|---|---|
| **[#13134](https://github.com/zeroclaw-labs/zeroclaw/issues/13134)** | S1 | Open | Custom OpenAI-compatible provider fails when `tool_calls` omits `index` field. |
| **[#13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133)** | High | Open | Slack Socket Mode read loop has no timeout/silence detection; connection can die silently. |
| **[#13132](https://github.com/zeroclaw-labs/zeroclaw/issues/13132)** | Low (future) | Open | OpenAI TTS provider falls back to `tts-1`, which OpenAI shuts down Jan 6, 2027. |
| **[#13119](https://github.com/zeroclaw-labs/zeroclaw/issues/13119)** | S2 | Open | Channel breadcrumb record stays `true` after the first history row stops being the trim marker. |
| **[#13130](https://github.com/zeroclaw-labs/zeroclaw/issues/13130)** | S2 | Open | Channel turn stopped at `max_tool_iterations` persists `[turn-context]` preamble and duplicate user row. |
| **[#10114](https://github.com/zeroclaw-labs/zeroclaw/issues/10114)** | S2 | Open | `max_tool_result_chars` fixed at 50,000 default, unrelated to model context window. |

Notably, **no fix PRs** were merged today for the above bugs, though **#13126** (dependency update) indirectly addresses a vulnerability that could impact stability.

## 6. Feature Requests & Roadmap Signals
Several PRs signal near-term roadmap direction:

- **#13124 / #13125**: Thinking level integration for OpenAI providers, allowing runtime profiles to influence `reasoning_effort` natively.
- **#12038** (open since Oct 25): "Summarize older turns when the context window fills up." This directly addresses the context compaction vacuum highlighted in issues #10780/10781. Its open status suggests the feature is complex or awaiting design sign-off.
- **#13123**: Opt-in turn-end summary compaction, which triggers when `context_compression.threshold_ratio` is exceeded. This is a concrete step toward implementing the inert config keys discussed in #10781.
- **#11712**: Extraction of A2A protocol core into a dedicated crate, indicating a long-term modularization effort.

## 7. User Feedback Summary
User pain points extracted from the issue/PR activity today fall into three clusters:

1. **Context budget blindness**: Multiple users report that config options like `context_compression.*` and `history_pruning.keep_recent` do nothing (Issues #10780, #10781). The system trims by message count, not tokens, leaving users unable to control token budget at the turn level.

2. **Provider compatibility friction**: Custom OpenAI-compatible endpoints break when `tool_calls` lack an `index` field (Issue #13134). Additionally, two agents sharing an OpenAI provider cannot select different reasoning efforts via runtime profiles (Issue #12054 / PR #12059).

3. **Channel/media UX gaps**: Text+media messages are always split into two messages on WhatsApp/Telegram (Issues #12214, #13121). The recent PR #13121 aims to fold text into the caption marker, but the feature is not yet default.

Satisfaction appears mixed: while dependency hygiene and protocol cleanup (#12940) are appreciated, the inert config system and missing token-budget trimming are causing frustration among users building production agents.

## 8. Backlog Watch
Items requiring maintainer attention:

| Type | ID | Last Activity | Why It Matters |
|---|---|---|---|
| **Issue** | #10780 | Updated 2026-12-08 (5 comments) | High-priority blocker: no proactive token-budget context compaction. No clear owner or timeline. |
| **Issue** | #10781 | Updated 2026-12-08 (6 comments) | Documents inert config keys; awaiting "implement or remove" decision. |
| **Issue** | #13134 | Created 2026-12-08 (0 comments) | S1 blocker for custom provider users; zero discussion. |
| **Issue** | #13133 | Created 2026-12-08 (0 comments) | High-severity Slack outage risk; no comments, possibly overlooked. |
| **PR** | #12038 | Open since 2026-10-25 | Feature to summarize older turns; may hold the key to resolving the context compaction backlog. |
| **PR** | #13121 | Open since 2026-12-07 | Fold text into media captions; recently updated, awaiting merge/maintainer review. |

**Recommendation**: Maintainers should prioritize a design resolution for #10780/10781, as the inert config situation misleads users and undermines trust in the runtime profiles system. Additionally, #13133 and #13134 warrant rapid triage given their severity and recent creation dates.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*