# OpenClaw Ecosystem Digest 2026-12-12

> Issues: 161 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-12 14:31 UTC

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
**Generated on:** 2026-12-12

## 1. Today's Overview
OpenClaw remains in an active development cycle with significant momentum today. The project merged **335 PRs** and addressed **161 open issues** in the last 24 hours, indicating a high-velocity sprint cycle leading toward a major release. A new prerelease candidate, **v2026.12.12-beta.1**, was published today alongside the stable **v2026.12.10** release. Activity is dominated by bug fixes, stability improvements, and polish across core runtimes (Telegram, Slack, WebChat) and gateway infrastructure. The volume of merged work suggests the team is consolidating features from the 2026.11 series while addressing critical path blockers for the next stable release.

## 2. Releases
*   **v2026.12.10 (Stable):** Highlights include integration with "GPT-6.3 Astra" within the bundled Codex runtime, resolving previous "needs a newer Codex" errors, and enabling GPT-6.3 Astra to maintain reasoning across tool calls.
*   **v2026.12.12-beta.1 (Prerelease):** This prerelease introduces the "Learn from Notion" scribe capability, allowing knowledge to be imported directly from Notion pages. It also grants "Google AI Ultra" subscribers access to Gemini web search without requiring a separate API key.

## 3. Project Progress
Today saw a massive merge of **335 Pull Requests**, the majority focusing on bug fixes and stability across various extensions and runtimes.
*   **Critical Fixes:** PR #219244 delivered a fix for deferred webhook delivery, ensuring automation runs do not miss scheduled events. PR #219042 routes classic ACP permission requests through the approval broker, resolving security and permission mapping issues.
*   **Runtimes & Extensions:** Significant work was done on Telegram (#219274, #219249) and Slack (#215524) integrations, specifically addressing message delivery, quote handling, and progress card accuracy. The WhatsApp extension saw a fix (#219010) regarding sender edits and message withdrawals.
*   **UX & Interface:** Several UI refinements landed, including fixes for the Control UI command palette (#217061), browser panel docking (#216058), and GitHub publication controls (#219240, #219327).

## 4. Community Hot Topics
The most discussed issues today reflect user frustration with stability and "hidden" state problems.
*   **Memory Leaks & Crashes:** Issue #91588 (Gateway Memory Leak, 43 comments) and #159662 (prepared-model-catalog.worker.js leak, 31 comments) top the list. Both involve runaway RSS growth leading to OOM crashes, highlighting a persistent runtime stability challenge.
*   **Session & State Corruption:** Issue #196512 (Matrix E2EE crypto state refusal, 16 comments) and #201540 (Main session actor rejection, 4 comments) deal with session state becoming "refused" or "rebound" after restarts or config reloads, rendering sessions unusable without manual intervention.
*   **OAuth & Authentication:** Issue #138097 (OAuth refresh token invalidation, 4 comments) and #205076 (Scheduled job failure on quota exhaustion, 4 comments) represent ongoing pain points with token management and account quota handling.

## 5. Bugs & Stability
The bug landscape today is characterized by "silent" failures and state corruption.
*   **Critical/Severity P1:** Issue #212972 describes a SQLite write-admission queue that wedges silently after gateway startup, blocking readiness checks. Issue #187309 involves recurring WAL/SHM identity mismatches causing agent disk I/O errors.
*   **Regression & Compatibility:** Issue #206914 reports gateway startup failures after upgrading agentDir paths. Issue #205833 (Talk TTS xAI OAuth) fails silently after token renewal until a gateway restart.
*   **Fix Availability:** Several high-comment bugs have corresponding open PRs aiming at fixes, though many remain in "needs-maintainer-review" status (e.g., #91588, #159662).

## 6. Feature Requests & Roadmap Signals
Feature development is heavily focused on extending platform compatibility and knowledge ingestion.
*   **Knowledge Management:** The "Learn from Notion" feature in v2026.12.12-beta.1 signals a roadmap direction toward integrated knowledge bases. Relatedly, PR #218069 focuses on finishing Memory note imports, suggesting a push for reliable long-term memory.
*   **Model & Provider Support:** PR #217261 moves bundled transcription providers off deprecated imports, likely preparing for newer API standards. The continued focus on "Claude CLI Fast" mode (#219351) and "Gemini web search" indicates multi-provider compatibility remains a priority.
*   **Upcoming Signals:** Expect further refinements to the "Learn from Notion" workflow and stabilization of the new Codex/GPT-6.3 Astra runtime in the coming weeks.

## 7. User Feedback Summary
User feedback today paints a picture of a powerful but fragile system undergoing rapid feature expansion.
*   **Satisfaction:** The new releases (v2026.12.10 and beta) are generally well-received for adding powerful new capabilities (GPT-6.3 Astra, Notion import).
*   **Dissatisfaction:** A recurring theme is the "fragility" of the gateway state. Users report that upgrades, restarts, and config reloads frequently corrupt session states (Matrix crypto, SQLite locks, OAuth tokens), requiring manual "doctor" interventions or gateway restarts. The "silent" nature of some crashes (OOM, queue wedging) is a major pain point.
*   **Use Cases:** Users are actively building complex multi-agent workflows involving Telegram, Slack, and WebChat, but are hitting limits regarding session attribution, tool inheritance, and permission routing.

## 8. Backlog Watch
These long-standing or recently surfaced issues require maintainer triage and are blocking stable adoption:
*   **#91588** (Gateway Memory Leak): 43 comments, critical OOM issue. No fix PR merged yet; high priority for the next stable release.
*   **#159662** (prepared-model-catalog.worker.js leak): 31 comments, provider-agnostic leak. No fix PR merged; a core stability blocker.
*   **#218325** (Stop Activity recaps when session access ends): Open since Dec 11, merge-risk: auth-provider. Affects session management security.
*   **#219074** (Explain disabled native agents): Open today, needs proof/screenshot. Blocks model catalog usability when agents are disabled.
*   **#218625** (Use requested Git revision on Gateway startup): Open since Dec 11, compatibility risk. Fixes issues for macOS Git reinstall users.

---

## Cross-Ecosystem Comparison

### 1. Ecosystem Overview

The 2026-12-12 snapshot reveals a vibrant, fracturing open-source ecosystem for personal AI agents and assistants. Rather than a monolithic framework, the landscape is characterized by specialized, fragmented projects (e.g., OpenClaw, NanoBot, Hermes Agent) pursuing distinct technical approaches—from Rust-focused memory safety (ZeroClaw) to Python/JavaScript-rich runtimes (OpenClaw, CoPaw) and niche integrations (PicoClaw, LobsterAI). Activity is intense but uneven, with heavyweight projects like OpenClaw and ZeroClaw driving massive merge velocities, while smaller or newer projects focus on stabilizing recent releases or addressing specific integration gaps (e.g., Matrix, Telegram, Proton Mail). The overall trend indicates a maturing market shifting from "quick prototype" phases toward production-hardened stability, security hardening, and multi-provider compatibility.

### 2. Activity Comparison

| Project | Issues Open (24h) | PRs Merged/Closed (24h) | Release Status | Health Score |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 161 (opened) / 335 (merged) | 335 | v2026.12.10 (Stable), v2026.12.12-beta.1 (Beta) | ⭐⭐⭐⭐⭐ (High velocity, active sprint) |
| **NanoBot** | 5 (opened) | 45 | No release (0.5.1 patch likely) | ⭐⭐⭐⭐ (Active bug-fixing sprint) |
| **Hermes Agent** | Several (updated) | 50 | canary.20261212T065149Z-v1.0.2 | ⭐⭐⭐⭐⭐ (High throughput, stability focus) |
| **PicoClaw** | 2 (opened) | 10 | 0.3.1 (Latest) | ⭐⭐⭐ (Steady maintenance) |
| **NanoClaw** | 3 (opened) | 5 | v2026.11.0 (Latest) | ⭐⭐⭐⭐ (Incremental stability) |
| **LobsterAI** | 1 (updated) | 0 | 2026.12.11 (Latest) | ⭐⭐⭐⭐ (Release stabilization) |
| **Moltis** | 0 | 22 | No releases (v2 roadmap) | ⭐⭐⭐⭐ (High architectural velocity) |
| **CoPaw** | 10 (opened) | 13 | 2.3.1b3 (Beta) | ⭐⭐⭐ (Bug-fixing sprint) |
| **ZeroClaw** | 9 (active) | 48 (updated) | v0.9.1 (Target) | ⭐⭐⭐⭐⭐ (Rust safety focus) |

### 3. OpenClaw's Position

**Advantages vs Peers:** OpenClaw benefits from the highest raw merge velocity (335 PRs) and a dual-release strategy (stable + beta), positioning it as the "Linux distro" of the ecosystem—consolidating features from multiple series while addressing critical path blockers. Its comprehensive runtime coverage (Telegram, Slack, WebChat) and gateway infrastructure make it the most versatile general-purpose platform.

**Technical Approach Differences:** While projects like ZeroClaw and Moltis focus on Rust-level memory safety and virtualization respectively, OpenClaw operates primarily in a Python/JS hybrid stack, prioritizing rapid feature integration (e.g., GPT-6.3 Astra, Notion scribe) over lower-level system guarantees. This makes OpenClaw more accessible for rapid prototyping and multi-agent workflows, whereas ZeroClaw appeals to teams prioritizing Rust-derived reliability.

**Community Size Comparison:** OpenClaw has the largest active community by merge volume, but this correlates with higher "fragility" complaints (session state corruption, OOM crashes). NanoClaw and PicoClaw have smaller, more focused communities, resulting in slower but potentially more stable iteration cycles. Hermes Agent shows high engagement but is currently navigating a "v1.0.2 canary" stabilization phase.

### 4. Shared Technical Focus Areas

*   **Session & State Management:** A critical cross-project concern. OpenClaw, Hermes Agent, CoPaw, and NanoBot all report bugs regarding session state corruption, SQLite locks, and OAuth token invalidation after restarts or config reloads. This indicates a foundational challenge in persisting complex agent states across restarts.
*   **Provider Integration & Compatibility:** The demand for multi-provider support is universal. PicoClaw, ZeroClaw, and OpenClaw all actively merge PRs to add or fix integrations (AIMlAPI, GPT-6.3 Astra, Gemini web search). The "V5 model registry" trend in ZeroClaw and the "provider profile" migrations suggest a industry shift toward separating reusable connections from named models.
*   **Memory & Compaction Instability:** NanoBot and ZeroClaw both flag critical bugs related to memory compaction and archive management that "kill turns" or crash sessions. OpenClaw reports similar "runaway RSS growth" issues, suggesting that long-context memory management is a universal hard problem across runtime languages.

### 5. Differentiation Analysis

*   **Feature Focus:** 
    *   **OpenClaw / Hermes Agent:** Focused on broad platform compatibility (Telegram, Slack, Web, Desktop) and rapid feature expansion (Notion import, GPT-6.3 Astra).
    *   **ZeroClaw / Moltis:** Focused on architectural rigor—Rust memory safety (ZeroClaw) and virtual macOS guest management (Moltis).
    *   **LobsterAI / PicoClaw:** Focused on mobile crossover and web UI polish (LobsterAI) or specific integration fixes (PicoClaw Telegram proxy).
*   **Target Users:** 
    *   **OpenClaw/Hermes:** Power users and developers building complex multi-agent workflows across chat platforms.
    *   **ZeroClaw:** Rust-savvy teams or security-conscious organizations requiring memory-safe runtimes.
    *   **Moltis:** Developers building or managing virtual macOS environments for AI agents.
    *   **LobsterAI / PicoClaw:** End-users and lightweight chat interface developers.
*   **Technical Architecture:** 
    *   **Rust-dominant:** ZeroClaw, Moltis (parts).
    *   **Python/JS-hybrid:** OpenClaw, CoPaw, NanoBot.
    *   **Electron/Desktop-native:** Hermes Agent, Moltis.
    *   **Web-focused:** PicoClaw, CoPaw.

### 6. Community Momentum & Maturity

*   **Rapidly Iterating:** OpenClaw (massive 335 PR day), ZeroClaw (50 PR updates), Hermes Agent (50 PR merges), and Moltis (22 PR updates) are in high-velocity sprint cycles, indicating active development and rapid feature delivery.
*   **Stabilizing:** NanoClaw, PicoClaw, and CoPaw show lower merge volumes but focus on bug fixes and dependency updates, signaling a maturation phase where the core functionality is solidifying and technical debt is being addressed.
*   **Release-Cycle Tuned:** LobsterAI is currently in a "release sprint" pattern (two releases in one week), prioritizing polish and user onboarding over raw feature count.

### 7. Trend Signals

*   **Shift to "V5" Provider Architecture:** The migration toward model registries (ZeroClaw #13283) and the separation of connections from models across multiple projects indicates a move away from hardcoded provider links toward configurable, per-agent model routing. This is a key value-driver for "change model without reloading" workflows.
*   **The "Session Fragility" Crisis:** The high volume of issues regarding session state corruption, OOM crashes, and OAuth token mismanagement across OpenClaw, NanoBot, CoPaw, and ZeroClaw suggests that the industry is hitting a ceiling with current state-persistence strategies. Future frameworks will likely need native, distributed session models (perhaps blockchain-orchestrated or CRDT-based) to support long-running, restorable agent sessions.
*   **Security as a Differentiator:** The concentration of PRs focused on stripping tokens from errors (#13288 ZeroClaw), hardening install scripts (#4671 NanoClaw), and preventing credential leakage is becoming a baseline expectation rather than a differentiator. Projects that fail to sanitize outputs risk forking or user attrition.
*   **Knowledge Ingestion as Retention Driver:** The "Learn from Notion" feature in OpenClaw and the Proton Mail Bridge in NanoClaw signal that **integrated knowledge bases** are becoming the primary lever for user retention. Projects that solve the "import and sync" problem will likely capture the enterprise and power-user markets.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

Here is the project digest for NanoBot based on the GitHub data for 2026-12-12.

### 1. Today's Overview
NanoBot experienced a highly active development day on 2026-12-12, with 45 PRs merged or closed and 5 new issues opening. The project shows strong momentum, particularly in the WebUI and tooling sectors, with significant focus on bug fixes for memory management, MCP integration, and UI polish. However, the day was also marked by critical stability regressions, most notably an over-budget compaction bug that crashes turns and a scheduled Dream failure logging issue. Despite these growing pains, the high merge velocity suggests a focused push toward the 0.5.1 or subsequent release stabilization.

### 2. Releases
No new releases were published today. The latest commit (`a7c06ad33`, 2026-12-12) represents the current development state on `main`. Given the volume of bug fixes merged today, a patch release (e.g., 0.5.1) is likely imminent to address the critical regressions in memory compaction and Dream scheduling.

### 3. Project Progress
Today’s merged PRs (40 total) demonstrate a clear focus on refining the user experience and stabilizing core functionalities:
*   **Memory & Compaction:** PR #7191 ("compact the longest safe prefix when the full archive exceeds its budget") and #7177 (fix for over-budget ArchiveError) are critical fixes addressing the "kills the turn" bug. PR #7188 resolved the issue where scheduled Dreams were incorrectly logged as "ok" in Cron history despite errors.
*   **MCP & Tooling:** PR #7202 allows known tools to be called without a prior search, and #7196 adds support for OAuth Client Metadata Documents (CIMD) for remote MCP servers, resolving issue #7103.
*   **WebUI Polish:** A significant portion of today’s work was dedicated to the WebUI, including fixing focus rings on text fields (#7201), preserving reading position (#7194), and unifying "Liquid Glass" surfaces (#7189).

### 4. Community Hot Topics
The most discussed items today reflect a mix of bug fixes and feature requests:
*   **#7191 (Open, p1):** The most active PR today with community focus on memory compaction logic. It addresses the frustrating scenario where a long conversation stops responding despite successful model calls.
*   **#7187 (Closed):** A critical bug regarding `call_tool` schema stripping dynamic arguments during MCP execution. This was closed today, indicating the maintainers actively tackled runtime failures.
*   **#4010 (Open):** The longest-standing open issue (created May 2026) regarding Text-to-Speech/Voice output. With 4 upvotes and comments, it remains the top feature request for closing the "conversational loop," though no code progress was noted in the last 24 hours.
*   **#7175 (Open):** A request to support local CLI coding agents (like `agy` or `codex`) as image generation providers, highlighting a user desire for locally-hosted, key-free AI art.

### 5. Bugs & Stability
Today saw several critical regressions, though fixes were merged at a rapid pace:
*   **Critical:** Issue #7177 ("Over-budget automatic compaction raises ArchiveError and kills the turn") is a hard crash bug. While PR #7191 aims to fix the compaction logic, the crash remains a high-priority blocker for long-context users.
*   **High:** Issue #7178 ("0.5.0 regression with auto-compaction...") describes how sessions become permanently unarchivable after upgrading to 0.5.0. This was addressed in part by PR #7188 regarding Dream failure logging.
*   **Medium:** Issue #7190 ("auto-scroll to bottom does not follow assistant streaming responses") is a regression in the WebUI that breaks the reading flow during active generation.

### 6. Feature Requests & Roadmap Signals
The feature request landscape is dominated by quality-of-life and integration enhancements:
*   **Text-to-Speech (#4010):** The top-requested feature. The motivation is closing the conversational loop; users expect the agent to speak out on voice-supported channels.
*   **Local Image Generation (#7175):** Users want to leverage locally installed agentic CLIs (`codex`, `agy`) for image generation, bypassing the need for API keys and opening doors to locally hosted models.
*   **MCP OAuth CIMD (#7103/7196):** The successful merging of CIMD support indicates the roadmap is moving toward more flexible, enterprise-grade MCP server connections for servers that reject dynamic registration.

### 7. User Feedback Summary
User feedback today highlights a project in a "polishing" phase following a major version jump (0.5.0). There is frustration regarding the 0.5.0 compaction regression (#7178), where previously graceful degradation is now hard-failing. Conversely, users are pleased with the WebUI improvements ("Liquid Glass" design, focus handling), indicating that the front-end team is delivering on the "User Experience" front while the back-end grapples with memory and tool stability.

### 8. Backlog Watch
*   **#7177 & #7178 (Open/Closed):** The over-budget compaction issue is the most urgent backlog item. The recent PRs are promising, but the "ArchiveError" crashing turns needs validation.
*   **#117 (Open):** A configuration issue regarding WhatsApp conversation with one's own number. Despite being open since February 2026, it has only 4 comments, suggesting it may be a niche configuration edge-case that requires a maintainer's review of the `whatsapp.js` ignore rules.
*   **#7184 (Closed):** A user complaint about the removal of "unified sessions." While closed, it signals a divide between power users who relied on cross-channel context and the current architectural direction.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent Project Digest
**Generated:** 2026-12-12
**Project:** [Hermes Agent](https://github.com/nousresearch/hermes-agent) (nousresearch/hermes-agent)

---

## 1. Today's Overview
Hermes Agent exhibits a day of intense activity with **17 issues updated** and **50 PRs merged/closed** in the last 24 hours, reflecting a fast-moving codebase ahead of the v1.0.2 canary release. The project merged a significant volume of fixes and features across desktop, gateway, compression, and tooling subsystems. Despite the high throughput, critical bugs persist, particularly around ACP streaming duplication, A2A task timeouts, and Windows terminal tool instability. The merge of 50 PRs suggests a sprint-style push to stabilize the v1.0.2 canary build, with maintainers actively closing the gap on the issue backlog.

---

## 2. Releases
**New Release:** `canary.20261212T065149Z-v1.0.2` (December 12, 2026)
- **Version:** Hermes Agent v1.0.2+canary.20261212T065149Z
- **Notes:** This canary build includes the batch of fixes and features merged today. No breaking changes are documented in the release notes, but the high volume of bug fixes (especially in compression, gateway, and desktop) suggests this is a stability-focused point release preceding broader feature work. Users on v1.0.1 or earlier should consult the migration guide for any profile or gateway configuration changes implied by the standalone cron and session fixes.

---

## 3. Project Progress
**Merged/Closed PRs Today (50 items):**
- **Desktop & UI:** PR #168744 fixes a bug where unprompted tool calls from cron/bot turns cause answers to disappear from the live desktop view; PR #168740 adds a "New Chat Profile" plugin to the catalog; PR #168735 addresses a guardian verdict parsing edge case.
- **Compression:** PR #168742 ensures that a plain `/compress` command reuses the summary prepared ahead of time, avoiding redundant processing; PR #168723 fixes a legacy SessionDB compatibility issue that could abort compression.
- **Gateway & Sessions:** PR #168738 resolves a `groups.capabilities` omission of `idempotent_send` in the session authority; PR #168732 fixes an update marker leak after clock shifts on Linux; PR #168731 pins the Pushary plugin to 1.0.21 for approval wait-window handling.
- **Tools & Terminal:** PR #168733 reduces Git Bash round trips for local Windows file patches; PR #168728 (open) addresses a PYTHONPATH leak that causes tool crashes on Windows.
- **Miscellaneous:** PR #168741 fixes i18n localization of protected instruction approvals; PR #155841 improves smart-approval guardian verdict parsing; PR #138264 ensures skills remain importable on Python 3.9.

---

## 4. Community Hot Topics
**Most Active Issues (by update time, not necessarily comment count):**
- **[#168600](https://github.com/nousresearch/hermes-agent/issues/168600)** (1 comment): "The 300 s ws-orphan reap releases a desktop/webapp chat's agent before the cache-edge scan can see it — edge compaction never runs." A session management race condition triggered when the last viewer disconnects.
- **[#168730](https://github.com/nousresearch/hermes-agent/issues/168730)** (0 comments): "groups.capabilities over /api/ws omits idempotent_send — session-authority and tui_gateway advertise different feature sets." A capability advertising inconsistency between gateway surfaces.
- **[#168739](https://github.com/nousresearch/hermes-agent/issues/168739)** (0 comments): "pre_tool_call shell hook timeout ignored at runtime (configured 300s, killed at 60s)." A configuration drift between the CLI and runtime behavior.
- **[#168728](https://github.com/nousresearch/hermes-agent/issues/168728)** (0 comments): "terminal tool's PYTHONPATH reaches uv tool run/uvx envs — agent-launched Python tools import Hermes's own deps and crash." A Windows-specific environment isolation issue.

**Analysis:** The hot topics reveal a focus on gateway consistency (`idempotent_send`), desktop liveliness (orphan session handling), and platform-specific stability (Windows hooks/terminal). The volume of PR merges today suggests these community-identified pain points are being actively addressed.

---

## 5. Bugs & Stability
**Bugs Reported/Updated Today (Severity Rank):**
1. **[#168743](https://github.com/nousresearch/hermes-agent/issues/168743)** (0 comments): Desktop live view folds earlier answers under "Worked for" when back-to-back cron or bot turns run and a later one calls a tool. *(New, severity high for UI coherence)*
2. **[#168739](https://github.com/nousresearch/hermes-agent/issues/168739)** (0 comments): `pre_tool_call` shell hook timeout ignored at runtime (configured 300s, killed at 60s). *(Configuration bug, P2)*
3. **[#168728](https://github.com/nousresearch/hermes-agent/issues/168728)** (0 comments): Terminal tool's PYTHONPATH reaches `uv tool run`/`uvx` envs — agent-launched Python tools import Hermes's own deps and crash (pydantic_core mismatch on Windows). *(Windows stability, P2)*
4. **[#168600](https://github.com/nousresearch/hermes-agent/issues/168600)** (1 comment): ws-orphan reap releases a desktop/webapp chat's agent before cache-edge scan can see it. *(Session leak, P2)*
5. **[#163162](https://github.com/nousresearch/hermes-agent/issues/163162)** (1 comment): Compaction summary injected as a user-role turn rendered as "You:" — phantom user messages stall or misdirect the agent. *(Compression/data corruption, P2)*

**Fix PRs Exist:** Yes. PR #168744 addresses the desktop view folding issue (#168743); PR #168733 addresses the Windows terminal tool PYTHONPATH issue (#168728); PR #168732 addresses the update marker leak; PR #168738 fixes the gateway capabilities omission. Several other bugs from the "Latest Issues" list have corresponding open PRs merged earlier today.

---

## 6. Feature Requests & Roadmap Signals
**Feature Requests Identified:**
- **[#146434](https://github.com/nousresearch/hermes-agent/issues/146434)** (6 comments): Feature request for "One user-visible name per agent — display names on every surface, canonical IDs internal." The contributor offers to implement this themselves pending design confirmation. This is a long-standing identity/presentation request.
- **[#91827](https://github.com/nousresearch/hermes-agent/issues/91827)** (2 comments): "Bot Mode: canonical Bot Chat is born with a hardcoded English kickoff prompt attributed to the user." i18n and localization of the Bot Mode kickoff prompt is pending.
- **[#168736](https://github.com/nousresearch/hermes-agent/issues/168736)** (0 comments): Feature request to consult `ProviderProfile.build_client_kwargs_extras()` in `build_anthropic_client()` so provider plugins can inject transport kwargs without patching Hermes core.

**Roadmap Prediction:** Given the volume of compression and gateway fixes in this release, the next version (likely v1.1.0 or a subsequent canary) will likely focus on completing the "One user-visible name per agent" feature and resolving the A2A long-task timeout issues (#78007) that have persisted since August. The i18n work for Bot Mode (#91827) is also overdue.

---

## 7. User Feedback Summary
**Real User Pain Points (from Issues & PRs):**
- **ACP Streaming Duplication:** Issue #141919 reports that ACP re-emits the full transformed final response under the streamed message id, duplicating the reply when a `transform_llm_output` plugin hook is registered. This is a regression affecting the core streaming UX.
- **A2A Task Timeouts:** Issue #78007 describes a multi-machine A2A setup where tasks taking more than ~2 minutes fail due to client timeouts (120s) dying before the server reply window (300s). This has been open since August and remains unresolved.
- **macOS Profile Gateway Drain:** Issue #143930 reports that `hermes update` on macOS with per-profile launchd gateways records all four launchd jobs with `home: ~/.hermes`, ignoring `HERMES_HOME` settings per profile. Drain requests go to the default gateway instead of the intended profile.
- **Windows Tool Crashes:** Issue #160925 and #168728 highlight that file patch/write/read operations on Windows cost 0.7–2.8s per call due to Git Bash round-trips, and that agent-launched Python tools crash from pydantic_core version mismatches caused by PYTHONPATH pollution.

**Satisfaction/Dissatisfaction:** Users are dissatisfied with the Windows terminal tool experience and the persistence of A2A timeout bugs. The high PR merge velocity is appreciated, but the backlog of long-standing issues (notably #78007 and #141919) creates a perception of instability despite the v1.0.2 canary release.

---

## 8. Backlog Watch
**Long-Unanswered Important Issues/PRs Needing Maintainer Attention:**
- **[#78007](https://github.com/nousresearch/hermes-agent/issues/78007)** (10 comments, created 2026-08-03): A2A: long tasks can never complete — client timeout (120s) dies before the server reply window (300s). *Oldest active issue; root cause involves three compounding problems in `plugins/platforms/a2a/`. Requires maintainer triage and a design discussion on timeout configuration.*
- **[#141919](https://github.com/nousresearch/hermes-agent/issues/141919)** (10 comments, created 2026-10-20): ACP re-emits the full transformed final response under the streamed message id. *Recent but critical; affects streaming UX with transform hooks. A fix PR may exist but has not been merged/mainlanded.*
- **[#138603](https://github.com/nousresearch/hermes-agent/issues/138603)** (6 comments, created 2026-10-14): Standalone gateway's cron ticker includes every profile, not just its own. *Blocks standalone profile cron functionality; requires a targeted fix to the session ticker logic.*
- **[#151379](https://github.com/nousresearch/hermes-agent/issues/151379)** (4 comments, created 2026-11-08): Desktop client never sends `client.capabilities`, breaking all clarify/approval/sudo prompts over remote connections. *Breaks remote connection workflows; the desktop Electron app's handshake is silently broken.*

**Prioritization:** Maintainers should focus on #78007 (A2A timeouts, oldest) and #151379 (desktop capabilities handshake, breaking remote use) as blocker items, followed by #138603 (standalone cron) and #141919 (ACP streaming).

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Generated on:** 2026-12-12
**Source:** sipeed/picoclaw @ 2026-12-12

---

## 1. Today's Overview

PicoClaw shows moderate activity with **2 issues and 10 PRs updated in the last 24 hours**, indicating an active development cycle. The project maintains a healthy merge rate (7 closed PRs), though 3 PRs remain open. No new releases were published today. The open issue count sits at 2, with one focusing on significant typing lag in web interfaces and another requesting AI/ML API provider support. The open PR count of 3 suggests steady progress toward the next release, likely 0.4.0 given the recent dependency bumps and feature additions.

---

## 2. Releases

**No new releases** were published today. The most recent version remains **0.3.1** (released circa late November 2026). No release notes or changelog entries were triggered in the 24-hour window.

---

## 3. Project Progress

**7 PRs were merged/closed** today, reflecting focused maintenance and dependency updates:
- **#3474**: Bumped `github.com/aws/aws-sdk-go-v2` from 1.42.0 to 1.48.0.
- **#3473**: Bumped `github.com/Azure/azure-sdk-for-go/sdk/azcore` from 1.22.0 to 1.24.0.
- **#3476**: Fixed web chat stuttering by isolating draft updates from message rendering (author: momomobinx).
- **#3475**: Closed the related stuttering bug report (author: momomobinx).
- **#3483**: Fixed DuckDuckGo snippet alignment with results.
- **#1560**: Merged fixes from PRs #1312, #1311, #1308.
- **#1543**: Merged a suite of launcher, config, and cron fixes.

**3 PRs remain open**, including today's hotfix #3489 (telegram proxy for attachments) and two feature PRs (#2379 multi-agent framework, #423 base multi-agent collaboration).

---

## 4. Community Hot Topics

The most discussed items today are:

| Type | Title | Author | Comments | 👍 | Status | Link |
|------|-------|--------|----------|----|--------|------|
| **Issue** | #3475 [CLOSEL] Significant lag/stuttering when typing in web-based chat interfaces | momomobinx | 3 | 0 | Closed | [#3475](https://github.com/sipeed/picoclaw/issues/3475) |
| **Issue** | #3484 [OPEN] Add AI/ML API as a named OpenAI-compatible provider | Lookoff-AIMLAPI | 2 | 0 | Open | [#3484](https://github.com/sipeed/picoclaw/issues/3484) |
| **PR** | #3489 fix(telegram): use the configured proxy for attachment downloads | AxtonJi | 0 | 0 | Open (today) | [#3489](https://github.com/sipeed/picoclaw/pull/3489) |

**Analysis:** Issue #3475 dominated discussion with 3 comments, centering on UI responsiveness during typing—a core UX pain point for web chat users. Issue #3484 reflects demand for broader LLM provider compatibility, specifically the AIMlAPI aggregator, indicating PicoClaw's user base is expanding beyond the original supported providers. PR #3489 is a timely bug fix for Telegram users relying on proxy configurations.

---

## 5. Bugs & Stability

**Two stability-related items** appeared in the last 24 hours, both marked `[stale]`:

1. **#3475** (Closed): Reported significant lag/stuttering when typing in web-based chat interfaces with Deepseek models on Ubuntu 22.04/Chrome. The underlying PR #3476 successfully isolates chat draft updates from message rendering, resolving the root cause.
2. **#3484** (Open): Features request for AI/ML API compatibility; not a bug, but a provider integration gap.

**No critical crashes or regressions** were reported today. The merge of #3476 marks a stability win for the web client.

---

## 6. Feature Requests & Roadmap Signals

**Feature demand is diverging** between infrastructure and user-facing capabilities:

- **#3484** requests adding AI/ML API as an OpenAI-compatible provider. This aligns with the project's trajectory of supporting diverse model hubs (seen in recent direct provider additions like #3485 for MiniMax-M4).
- **#2379** and **#423** (both open since April/February 2026) indicate a long-term roadmap toward **multi-agent collaboration** with shared blackboard/context pooling. These WIP PRs suggest PicoClaw is architecting for agent orchestration, not just single-model chat.
- **#3485** (Open): Support for MiniMax-M4 in the direct provider—a niche but specific model optimization.

**Predictions:** The next stable release (likely 0.4.0) will likely include the Telegram proxy fix (#3489) and potentially the AIMlAPI provider integration if #3484 gains maintainer traction. Multi-agent framework work may continue in the background via the open WIP PRs.

---

## 7. User Feedback Summary

**Positive signals:**
- Active PR merge cycle (7 merges in 24h) demonstrates maintainer responsiveness.
- Recent dependency updates (AWS, Azure) show proactive security/maintenance.
- UI stuttering fix (#3476) addresses a tangible quality-of-life issue for web users.

**Pain points:**
- Web typing lag (Issue #3475) remains the most visible user complaint, now resolved but highlighting the sensitivity of real-time chat rendering.
- Provider fragmentation: Users with non-standard APIs (e.g., AIMlAPI) must manually configure or wait for official support (#3484).
- Long-lived open PRs (#2379, #423) may frustrate contributors waiting for multi-agent features.

**Use cases:** The project serves developers building AI chat interfaces, Telegram bots, and web-based assistants. The mix of direct provider fixes and aggregator requests suggests a user base that spans both self-hosted models and third-party API aggregators.

---

## 8. Backlog Watch

| Item | Age | Status | Maintainer Action Needed |
|------|-----|--------|--------------------------|
| **#3484** [OPEN] Add AI/ML API as a named OpenAI-compatible provider | 10 days (created 2026-12-02) | Open, no comments | Requires maintainer to evaluate AIMlAPI compatibility spec and update provider protocol. |
| **#3485** [OPEN] feat: support MiniMax-M4 in the direct provider | 8 days (created 2026-12-04) | Open, no comments | Model preset addition; low maintainer overhead if MiniMax API format is documented. |
| **#2379** [CLOSED] Feature/telegram codex orchestrator | 251 days (created 2026-04-06) | Closed (merged 2026-12-12) | Historically large feature; merge may have been partial—verify if multi-agent context pool was fully integrated. |
| **#423** [CLOSED] WIP: feat: base multi-agent collaboration framework & shared context | 298 days (created 2026-02-18) | Closed (merged 2026-12-12) | Same as above—merged today; check if blackboard/shared context is functional in HEAD. |

**Key observation:** Two major multi-agent collaboration PRs (#2379, #423) closed today after months in WIP status. This may signal a milestone for the project's roadmap, but the maintainer should verify that the blackboard and agent handoff features are fully operational and documented for end users.

---

**Digests generated by AI analyst. Data current as of 2026-12-12.**

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw Project Digest**
**Date:** 2026-12-12
**Repository:** [qwibitai/nanoclaw](https://github.com/qwibitai/nanoclaw)

---

### 1. Today's Overview
NanoClaw maintains a steady development pace with 3 issues and 5 PRs addressed in the last 24 hours. The project is currently in an active state, focusing on infrastructure stability and channel expansion. Notably, there were no new releases tagged today, indicating a focus on incremental improvements and bug fixes over major version bumps. The activity suggests a mature project maintaining existing features while onboarding new integrations.

### 2. Releases
No new releases were published today. The latest version referenced in the issue tracker is `v2026.11.0`. Development appears to be occurring on the `main` branch and the `channels` registry branch, with changes focused on adapter functionality and container build processes.

### 3. Project Progress
**Merged/Closed PRs (5 items):**
*   **Infrastructure & Proxy Fix:** PR #4669 was merged to fix a critical issue where per-group image builds ignored the host's outbound proxy, causing `apt-get` and `install_packages` to fail in Docker environments.
*   **Dependency Updates:** PR #4673 refreshed the Debian layer for Chromium to version 156.0.8078.149, and PR #4670 pinned the `@openai/codex` dependency to 0.177.1 to resolve compatibility issues with ChatGPT logins and GPT-6.3 Astra.

**Feature Advancement:**
*   PR #4218 and its associated skill PR #3726 continue to progress, adding native Proton Mail Bridge support and the `/add-proton-mail` skill to the channels registry, marking significant expansion of NanoClea's email integration capabilities.

### 4. Community Hot Topics
The most discussed items today center on Matrix interoperability and security hardening.

*   **Matrix DM Treatment (Issue #4672):** This is the most active issue currently, with 0 comments but high relevance. It reports that the Matrix adapter treats any room with two or fewer members as a Direct Message (DM), preventing a room with only the owner and the bot from having custom wiring. This highlights a usability friction point for users setting up private bot channels.
*   **Hardening Feedback (Issue #4671):** Authored by javexed, this issue follows up on a security hardening request (referencing #4049), specifically requesting `pnpm` be installed via `setup.sh` or similar mechanisms to improve security posture.

### 5. Bugs & Stability
Two bugs were reported today that impact build reliability and adapter functionality.

*   **Per-Group Build Proxy (Issue #4668):** Reported by carstenf, this bug describes how per-group image builds ignore the host's outbound proxy. This causes `install_packages` or `--rebuild` to fail at `apt-get` on systems like Ubuntu 24.04 running Docker rootless. **Fix Status:** A corresponding fix PR (#4669) was merged today, resolving this stability regression.
*   **Matrix DM Logic (Issue #4672):** As noted above, the "every two-member room is a DM" behavior is a functional bug affecting the Matrix adapter's room wiring logic.

### 6. Feature Requests & Roadmap Signals
The most significant roadmap signal is the **Proton Mail integration**.

*   **Proton Mail Bridge (PR #4218 & #3726):** These open PRs, created in September and October respectively, are still active. They aim to add a native IMAP/SMTP adapter and a `/add-proton-mail` skill. The fact that these have been open for months while remaining "open" suggests a complex review process or dependency resolution, but they represent the primary user-requested feature set for email channel expansion in the near to mid-term.

### 7. User Feedback Summary
User feedback today reveals two distinct pain points:
1.  **Build Environment Constraints:** Users on restricted networks (e.g., those requiring outbound proxies) are experiencing breakage in the image build system. The quick merge of PR #4669 indicates maintainers are responsive to "DevOps" quality-of-life issues.
2.  **Matrix Channel Logic:** There is confusion/friction regarding how the Matrix adapter differentiates between group chats and 1:1 Direct Messages. Users attempting to set up exclusive private rooms for bots are encountering unexpected routing behavior.

### 8. Backlog Watch
*   **Issue #4671 (Hardening):** Despite being marked as a hardening issue, it has 0 comments and remains unresolved regarding the `pnpm` installation method. This is a low-effort item that could be quickly addressed to satisfy security-conscious users.
*   **PR #4218 (Proton Mail Adapter):** This is the most critical backlog item. Created in October, it sits at the "feature" stage. Maintainer attention is needed to determine if the adapter can be merged into the `channels` branch to unlock the associated skill PR #3726.
*   **Issue #4672 (Matrix):** As the newest issue (created today), it requires triage and likely a technical discussion on how the Matrix room membership logic should be configured to distinguish DMs from group channels.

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

**LobsterAI Project Digest**
**Date:** 2026-12-12

### 1. Today's Overview
LobsterAI shows minimal development activity today, with only a single issue updated in the last 24 hours and no new PRs merged. The project has recently seen significant momentum with two releases within the past week (Dec 9 and Dec 11), indicating an active release cycle. The solitary issue pertains to a user account lockout, reflecting the project's maturation and focus on user onboarding and cloud synchronization stability. Overall, the project health appears strong due to frequent updates, though today's low commit volume suggests a period of stabilization or release preparation rather than active feature development.

### 2. Releases
**Two new releases were published this week:**
*   **LobsterAI 2026.12.11 (Latest):** A major redesign of the in-app update and post-restart "What's New" experience. Key additions include default custom agent cloud sync, faster remote sync hot paths, and stronger turn and session recovery. This release achieves mobile v1.0.2 parity across iOS and Android.
*   **LobsterAI 2026.12.9:** A significant feature drop introducing native iOS and Android companion apps, cross-platform IM slash commands across 8 messaging platforms, an inline Cowork approval dock, and unified sub-agent delegation. It also includes major cloud sync and compaction improvements.

*No breaking changes or migration notes are specified in the release summaries, suggesting these are incremental feature releases.*

### 3. Project Progress
**Zero merged/closed PRs were recorded in the last 24 hours.** Development activity appears to have shifted towards releasing the features introduced in the Dec 9 and Dec 11 versions. The focus has been on refining the user experience (updates flow), expanding platform support (mobile apps, slash commands), and stabilizing cloud infrastructure (sync, compaction).

### 4. Community Hot Topics
The community hot topic today is **Issue #3386**, an account dispute regarding a disabled account (UID 125095).
*   **Link:** [Issue #3386](https://github.com/netease-youdao/LobsterAI/issues/3386)
*   **Analysis:** The user reports being locked out after using a third-party desktop client with a LobsterAI aggregate plugin. The underlying need is clarity on **authorization boundaries and account security**. Users want to utilize third-party tools without risking their official account status. This highlights a tension between the open-source flexibility of the project and the restrictions of the official cloud service, a common friction point in AI assistant ecosystems.

### 5. Bugs & Stability
No bugs, crashes, or regressions were reported in the last 24 hours. The recent focus on "stronger turn and session recovery" and "cloud sync" in the Dec 11 release suggests the maintainers are actively addressing stability baselines following the feature expansions of the Dec 9 release.

### 6. Feature Requests & Roadmap Signals
While no new feature requests appeared today, the recent release history provides clear roadmap signals:
*   **Mobile Ecosystem:** The release of native iOS and Android apps (Dec 9) signals a push to become a cross-platform personal AI hub, not just a desktop tool.
*   **Integration:** The introduction of cross-platform IM slash commands suggests a roadmap toward deeper integration with existing messaging workflows (e.g., Slack, Discord).
*   **Agent Autonomy:** Features like "unified sub-agent delegation" and "default custom agent cloud sync" indicate a move toward more sophisticated, persistent agent architectures.

### 7. User Feedback Summary
User feedback, as seen in Issue #3386, centers on **accessibility and third-party integration**. The core pain point is the "walled garden" effect—users who enjoy the LobsterAI model but prefer specific third-party interfaces (like the mentioned "aggregation plugin") find their access restricted. There is clear demand for a balance between official client features and third-party compatibility. Satisfaction is likely high among users on the official client due to the rapid feature iteration (mobile apps, sync), but users relying on custom pipelines feel excluded.

### 8. Backlog Watch
**Issue #3386** is the primary item requiring maintainer attention. Despite being created today, it touches on a sensitive area of account management. Additionally, maintainers should monitor the **Pull Requests** list for any that may have been pending review following the two recent merges/deploys. Given the pace of releases (two in under a week), ensuring that the codebase remains stable and that new contributors can navigate the PR process is critical for long-term health.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

**Moltis Project Digest**
**Generated on:** 2026-12-12
**Repository:** [github.com/moltis-org/moltis](https://github.com/moltis-org/moltis)

### 1. Today's Overview
The Moltis project is experiencing a high-velocity development day, with **22 Pull Requests updated in the last 24 hours**, indicating active engineering progress toward the v2 roadmap. Despite the volume of activity, **no new releases** were published, and the issue queue remains dormant with **0 items updated**. The current state is defined by a flurry of open feature PRs focused on virtual macOS guest management, desktop onboarding, and gateway infrastructure, all authored primarily by the lead maintainer, "penso." The project is in a critical implementation phase, moving from architectural documentation (roadmap) toward concrete desktop features.

### 2. Releases
**No new releases** were published today. The latest release history is currently empty. Development is proceeding directly through the Pull Request queue, with the team prioritizing incremental feature delivery over formal versioned releases at this time.

### 3. Project Progress
Significant advancement occurred in the "virtual macOS guest" and "desktop onboarding" domains. The most impactful merged/closed activity centers on infrastructure and foundational tools:
*   **Guest Infrastructure:** PR #1369 ("Reserve host memory, disk space and Mac slots before starting session guests") and #1372 ("supervise a macOS guest outside the desktop process") were merged, establishing the memory/disk reservation helper and the Apple-silicon Virtualization.framework supervisor required for guest lifecycle management.
*   **Desktop Packaging:** PR #1373 ("package the All-in-One macOS app as a DMG") was merged, completing the packaging pipeline for the macOS desktop application, including signing and notarization workflows.
*   **Gateway & SSH:** PR #1367 ("Run a persistent Moltis gateway over SSH") was merged, enabling persistent gateway operation on existing Docker hosts via Desktop's SSH profile.
*   **Android Client:** PR #1370 ("feat(android): open server-owned sessions from a native client") merged, adding native Android support for saved HTTPS servers and streamed conversations.

### 4. Community Hot Topics
The most active discussions today are centered on the cutting-edge "virtual Mac" features, all created and updated simultaneously on 2026-12-12. The top PRs by engagement potential include:

*   **#1384 [OPEN]** feat(desktop): authorize one guest turn from Watch (*penso*) - Explores granting guest execution privileges within the Watch interface for private native chats.
*   **#1383 [OPEN]** feat(guests): verify virtual Mac install and boot prerequisites (*penso*) - Focuses on verifying disk overlays and prerequisites before guest startup.
*   **#1382 [OPEN]** feat(desktop): manage virtual Mac installation and startup from Watch (*penso*) - Manages the installation progress and cancellation flow within Watch.
*   **#1379 [OPEN]** Provision a virtual Mac guest agent and open first login (*penso*) - Details the human takeover process for agent login on fresh installs.

**Underlying Need:** The community is heavily invested in the seamless integration and control of virtual macOS environments. The simultaneous creation of these PRs suggests a concerted effort to finalize the "v2 roadmap" features regarding guest provisioning, stability, and the user onboarding flow.

### 5. Bugs & Stability
No bugs, crashes, or regressions were reported in the last 24 hours (0 issues updated). The stability risk today is associated with the **complexity of the virtual macOS guest stack**. With 11 open PRs related to guests, memory reservation, and SSH gateways, the primary stability concern is ensuring the "admission lock" and resource reservation logic (#1369, #1377) functions correctly across diverse host environments to prevent guest startup failures.

### 6. Feature Requests & Roadmap Signals
The activity today strongly signals the finalization of the **Moltis v2 roadmap**. Key signals include:
*   **Guest Tooling:** The sequence of #1369 → #1372 → #1377 → #1379 → #1381 → #1383 indicates a focus on the "guest lifecycle": reserving resources, supervising the VM, binding leases to sessions, verifying prerequisites, and authorizing tool use.
*   **Cross-Platform Client:** The merge of #1370 adds Android support, expanding the roadmap beyond macOS.
*   **Infrastructure:** #1367 (SSH gateway) and #1375 (DigitalOcean cost review) signal a maturing of the deployment and cost-management layer.

**Predicted Next Version:** Features likely to appear in the next stable build include the complete virtual Mac guest flow (from reservation to chat integration) and the Android native client capabilities.

### 7. User Feedback Summary
User feedback, as reflected in the PR titles, centers on **remote administrative control and resource management**. The "Watch" interface is a recurring theme, serving as the primary dashboard for managing virtual Mac sessions. Users (or the internal project definition) appear to prioritize:
*   **Seamless Onboarding:** The ability to guide local setup and bind controls to chat (#1378).
*   **Credential Security:** Android Keystore protection for server credentials (#1370).
*   **Cost Transparency:** Reviewing DigitalOcean compute costs before deployment (#1375).

There is a clear dissatisfaction with fragmented setup processes; the current PR activity aims to consolidate these into unified, "All-in-One" workflows.

### 8. Backlog Watch
Several important open PRs require maintainer attention and may represent long-term bottlenecks for the project:

*   **#1366 [OPEN] Document the Moltis v2 roadmap** - While documentation may seem secondary, this is the architectural backbone for all other PRs. Without clear roadmap documentation, the rationale for the concurrent guest feature PRs may be lost for new contributors.
*   **#1376 [OPEN] feat(desktop): sign and bundle the arm64 virtual Mac supervisor** - Critical for Mac M1/M2 users. This PR ensures the supervisor binary is properly signed and bundled; failure here would block arm64 guests from running.
*   **#1375 [OPEN] Review DigitalOcean compute costs in Moltis Desktop** - Important for users relying on cloud infrastructure; this integrates cost awareness directly into the Desktop UI.
*   **#1367 [OPEN] Run a persistent Moltis gateway over SSH** - A foundational infrastructure PR that enables persistent sessions; its status should be verified to ensure the SSH tunnel setup is stable for production use.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest
**Generated on:** 2026-12-12

## 1. Today's Overview
CoPaw (QwenPaw) shows moderate development activity for 2026-12-12, with 10 issues and 13 PRs updated in the last 24 hours. The project is currently in a bug-fixing sprint, addressing critical stability issues in the channel WebSocket handling, chat startup, and provider error classification. While no new releases were published today, the volume of PR merges (2 closed) and active bug fixes suggests the team is preparing for a stable 2.3.x release or a point update. The issue count remains stable at 10, with no critical showstoppers but several medium-severity regressions being actively resolved.

## 2. Releases
No new releases were published today. The latest codebase is at commit `daf4fbcc6ebaf3936bdf51ccac465cd2aa51932d` (version 2.3.1b3). Users on the bleeding edge should note that the version string indicates a beta/pre-release status, and several fixes merged today (e.g., #9227, #9226) are likely targeting bugs present in this pre-release.

## 3. Project Progress
Two PRs were merged/closed today, both addressing critical startup stability:
*   **PR #9227**: Fixes a workspace startup crash caused by orphaned rows in `transcript_catalog.db`. The fix ensures `JsonChatRepository._recover_catalog_bindings()` properly handles missing per-session transcript databases, preventing the entire agent workspace from failing to launch.
*   **PR #9226**: Resolves HTTP 500 errors during SDK channel WebSocket upgrades by stopping the replay of `Date` and `Server` headers from the worker, which conflicted with Uvicorn's own header injection.

Additional significant progress includes PR #9224, which brackets IPv6 hosts in the agent API base URL to prevent `InvalidURL` exceptions when using `::1` as the bind host, and PR #9223, which fixes the inline `chats create` 422 error by preventing empty chat IDs from being sent.

## 4. Community Hot Topics
The most discussed issues today all originate from 2026-12-12, indicating a focused wave of recent discoveries:

*   **Issue #9222** (2 comments): An HTTP 422 error when using the inline `qwenpaw chats create` form with an empty chat ID. This is a low-uX bug where the CLI sends `"id": ""`, which the `ChatSpec` validator rejects before the server can assign a UUID.
*   **Issue #9219** (2 comments): SDK channel WebSocket upgrade returns HTTP 500 when both the worker and Uvicorn supply a `Date` header. This directly correlates with the fix in PR #9226.
*   **Issue #9215** (2 comments): A critical stability bug where a single orphan row in `transcript_catalog.db` causes the entire workspace to fail on startup with an `sqlite3.OperationalError`. This was the subject of the just-merged PR #9227.
*   **Issue #9220** (1 comment): The `--port 0` flag leaves the Relay target at port 0, breaking channel ingress configuration post-startup.
*   **Issue #9216** (1 comment): A routing defect where `OUTBOUND_TARGET_UNKNOWN` is downgraded to `INTERNAL_ERROR`, making permanent delivery failures appear retryable and preventing message replay.

## 5. Bugs & Stability
Today's bug reports center on three stability domains:

1.  **Workspace Startup (Critical):** Issue #9215 describes a crash caused by orphaned DB rows. **Fix Status:** PR #9227 has been merged to address this.
2.  **WebSocket/Channel Handshakes (High):** Issues #9219 and #9222 both relate to HTTP 500/422 errors during connection startup. PR #9226 targets the WebSocket header issue; PR #9223 targets the inline chat creation issue.
3.  **Provider/Error Classification (Medium):** PRs #9210 and #9214 focus on correctly classifying STRATA context overflow errors and memory-guard rejections, ensuring they are not misreported as permanent context-limit errors.

No showstopper bugs blocking daily use were reported today, but the concentration of startup and connection bugs suggests a need for rigorous pre-release testing.

## 6. Feature Requests & Roadmap Signals
Feature development is active but secondary to stability fixes today:

*   **Parallel Chat Agents (Issue #9134):** A long-standing enhancement request allowing a single agent to call `chat_agents` multiple times in parallel within one request, rather than sequentially. With 3 comments and no code fix yet, this remains a "nice-to-have" roadmap item for future versions.
*   **UX Optimization for MCP (Issue #9191):** Requests improvements to the Tools & Permissions panel UI, which currently auto-closes when switching switches, forcing users to re-click the wrench icon repeatedly.
*   **Pluggable Session Storage (PR #9154):** Merged recently, this adds workspace-scoped session storage options beyond the default SQLite, indicating a move toward more flexible deployment architectures.

## 7. User Feedback Summary
User feedback today highlights two distinct pain points:
*   **Setup & Configuration Friction:** Multiple bugs (#9222, #9220, #9218) relate to CLI startup flags (`--port 0`, empty IDs, IPv6 hosts) generating confusing errors or invalid URLs. This suggests the "standalone" and "Desktop" entry points need more robust validation and default handling.
*   **State Management & Persistence:** The orphan DB row issue (#9215) and the request for pluggable session storage (#9154) indicate users are running CoPaw in production or semi-production environments where data persistence and workspace isolation are critical.

Overall satisfaction appears high regarding the agent capabilities, but the "out-of-the-box" experience for CLI flags and startup configurations is currently fragile.

## 8. Backlog Watch
Several important items require maintainer triage or review:
*   **PR #8719** (Created 2026-11-13, Updated 2026-12-12): A large feature (size/XXXL) to support runtime base-path deployment for reverse proxy setups. It is "Under Review" and has been open for over a month. This is blocking users running QwenPaw behind subpaths.
*   **Issue #9134** (Created 2026-12-08, Updated 2026-12-12): The parallel chat agents enhancement. While not a bug, it has garnered attention but no code contribution yet.
*   **PR #9154** (Created 2026-12-08, Updated 2026-12-12): Despite being merged recently (status shows Open but likely just updated), it represents the shift toward pluggable architecture worth monitoring for future releases.

**Links:**
*   Issues: [#9222](https://github.com/agentscope-ai/QwenPaw/issues/9222), [#9219](https://github.com/agentscope-ai/QwenPaw/issues/9219), [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215), [#9134](https://github.com/agentscope-ai/QwenPaw/issues/9134)
*   PRs: [#9227](https://github.com/agentscope-ai/QwenPaw/pull/9227), [#9226](https://github.com/agentscope-ai/QwenPaw/pull/9226), [#9224](https://github.com/agentscope-ai/QwenPaw/pull/9224), [#9223](https://github.com/agentscope-ai/QwenPaw/pull/9223)

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

Here is the project digest for ZeroClaw as of 2026-12-12.

### 1. Today's Overview
ZeroClaw exhibits extremely high engineering velocity today, with 50 pull requests updated in the last 24 hours against 9 active issues. The project is in a rigorous stabilization phase focused on Rust memory safety and configuration integrity. A significant portion of today’s activity centers on preventing panics related to string slicing in release builds and refining the V5 provider model registry. The issue landscape is dominated by memory integration bugs and identity-access trackers, suggesting a team actively refining the core assistant capabilities ahead of a major release.

### 2. Releases
No new releases were published today. The latest merge targets version `v0.9.1` (PR #13302), which serves as a version bump and documentation pointer update for the stable release channel.

### 3. Project Progress
A massive consolidation of 48 PRs were opened or updated today, with 2 merged/closed. The merged closures include the `v0.9.1` version bump and a critical lint fix denying unsafe string slice operations across twelve crates. The most significant feature advancement is **PR #13283**, which migrates provider profiles to the V5 model registry. This architectural shift separates reusable connections from named models, allowing operators to assign different models to different agents while keeping credentials centralized—a foundational change for the "change model without reloading" feature set.

### 4. Community Hot Topics
The most discussed issue is **#13267** (Bug: memory injection fails with no embedder), which has garnered attention for causing consolidated memories to never re-enter a chat session when using the default `embedding_provider = "none"`. On the PR front, **#13295** (Core: reject input that could crash the daemon) and **#13288** (Telegram: keep bot token out of errors) are critical security and stability fixes currently under review. Additionally, **#13301** explores letting the model pass an optional `objective` to the Keenable web search provider, indicating active work on tool integration.

### 5. Bugs & Stability
Severity is skewed toward **S3 minor** and **S2 degraded** issues, but several **S1/S2 high-risk** stability threats were addressed in today’s PR merges:
*   **Critical Fix:** PR #13295 addresses a denial-of-service risk where outside input could panic the daemon in release mode due to `panic = "abort"`.
*   **Critical Fix:** PR #13288 strips bot tokens from Telegram error logs to prevent credential leaking.
*   **Active Bug:** Issue #13246 reports a session reset bug where pending title requests store stale topics on cleared sessions.

### 6. Feature Requests & Roadmap Signals
Several "live model change" features are progressing through the pipeline. **PR #13290** implements the RPC to switch an agent's default model between turns, depending on the V5 registry work in **#13283**. Feature requests regarding identity masking (#13287) and memory control (#13268) suggest users are demanding more granular control over data privacy and token context, likely driven by the integration of complex tool outputs.

### 7. User Feedback Summary
Users are reporting two primary friction points:
1.  **Memory Disconnect:** As noted in #13267, memories are stored but never "injected" back into the conversation context when using the default no-embedder setting, rendering the memory system effectively invisible during turns.
2.  **Credential Leakage:** The volume of security-focused PRs (tokens in URLs, secret URLs in errors) indicates users are highly sensitive to data privacy and are relying on the maintainers to sanitize outputs automatically.

### 8. Backlog Watch
*   **#12712 (Roadmap to v1.0.0):** A high-level tracker with 8 comments defining the path to the first stable release. It serves as the project's North Star but has seen little recent activity beyond the initial creation.
*   **#13258 (Change agent model without reloading):** A highly requested enhancement (0 comments but high interest) that is currently blocked on the V5 registry migration (#13283). Once #13283 merges, this feature should become immediately actionable.
*   **#13269 (Memory keys tracking):** A feature request to log which memories a consolidation stored, essential for debugging the memory injection failures seen in #13267.

**Project Health Assessment:** The project is in a healthy, high-frequency development state. The team is actively squashing critical stability bugs (string slice panics, token leaks) while laying the architectural groundwork (V5 registry) for future flexibility. The issue queue is well-managed, with recent activity focusing on immediate runtime defects rather than feature creep.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*