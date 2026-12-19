# OpenClaw Ecosystem Digest 2026-12-19

> Issues: 148 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-19 04:48 UTC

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
**Date:** 2026-12-19

## 1. Today's Overview
OpenClaw remains in active development with significant daily momentum. The project processed 500 PRs and 148 issues in the last 24 hours, indicating a highly active development cycle. Two new releases were published (2026.12.18-beta.1 and 2026.12.15), alongside critical bug fixes and feature implementations. The high volume of merged PRs (223) suggests good maintainer responsiveness, though the 85 open issues signal ongoing refinement needs. Activity is concentrated around session management, model integration, and UI polish.

## 2. Releases
**v2026.12.18-beta.1** (beta): Switches to Knowledge import for all agents in one pass, or allows importing LanceDB memories for selected agents. Session creators can now approve a guest’s tool call once to allow it for the rest of the session.
**v2026.12.15** (stable): General stability release containing the same changelog as 2026.12.18-beta.1. No breaking changes documented in the release notes; migration from 2026.12.14 is reported as smooth for most users, though some memory search regressions exist (see Bugs & Stability section).

## 3. Project Progress
**Merged/Closed PRs Today:** 223 PRs were merged or closed.
Key advances include:
- **UX Polish:** PR #227766 removes the "waiting caption" under steered messages; PR #227775 ensures browser interaction tracking stays internal to CI.
- **Model Integration:** PR #227772 fixes Gemini x-high thinking level reporting; PR #227778 extends `pending-update background: true` hints to Codex, ACPX, and Copilot.
- **Security & Compliance:** PR #227694 adds HTTPS transport and opt-in `console.write` access for Crabbox coordinator; PR #218567 stabilizes Bedrock chats during EC2 IMDSv2 hiccups.
- **Infrastructure:** PR #227761 admits supported legacy configs in release preflight; PR #226761 shows allowlist argument constraints in review surfaces.

## 4. Community Hot Topics
Most discussed issues (by comment count) today:
- **#209231** [24 comments]: Docs versioning gap—`docs.openclaw.ai` built from `main` shows no version, confusing users on `latest` (2026.12.15) or `extended-stable` (2026.11.33).
- **#225703** [24 comments]: Recovery of source dependency evidence for compiled CI workers; native Vitest records contain generated worker paths that currently erase usable dependency data.
- **#204970** [10 comments]: `sessions_search` cannot reach cold-transcripts when `session.maintenance.coldStorage` is enabled.
- **#227608** [5 comments]: `openclaw update recover` failure on macOS when installation root is a user-owned symlink.
- **#227504** [5 comments]: Chat displays "Reason: unknown" when switching to a backup model due to ACP harness tool policy refusal.

## 5. Bugs & Stability
**Critical/Regression Bugs:**
- **#227602** [4 comments]: Memory search breaks after upgrading from 2026.12.14 to 2026.12.15 when using ChatGPT Plus without an API embedding provider. *Fix PR: #227747* (closes #227602) keeps keyword-only memory search working after restart.
- **#227552** [3 comments]: 2026.12.4+ update fails at `validating` with `SERVICE_DEFINITION_SEALED [foreign-owner]` for root-owned systemd user units, instead of skipping as documented.
- **#226685** [4 comments]: Control UI Chrome renderer hangs in a Solid sorting loop from sidebar live activity (on 2026.12.15-beta.3).
- **#227608** [5 comments]: Update recovery failure on macOS with user-owned symlinks (marked P1/crash-loop).

**Note:** Several bugs have corresponding open PRs ready for maintainer review (e.g., #227747 for memory search).

## 6. Feature Requests & Roadmap Signals
- **Memory & Context:** #195935 requests "same-person peer digest" so isolated DM sessions can see each other's recent turns. #227747 addresses memory search after restart.
- **Model Fallback:** #227504 highlights friction when model fallback occurs without clear "Reason" messaging; PR #227774 aligns model-profile prompts with anti-refusal invariants.
- **Docs & UX:** #209231 (version tagging); #227728 (uninstall safeguard qualification by release); #222095 (documenting `talk.voice.*` and `sessions.github.action` RPCs).
- **Infrastructure:** #227694 (Crabbox HTTPS transport); #218567 (Bedrock IMDSv2 resilience).

## 7. User Feedback Summary
Users report a mix of satisfaction with new features (Knowledge import, model hints) and friction points:
- **Positive:** The beta release's Knowledge import feature is noted as a significant usability improvement for agent memory management.
- **Pain Points:** Docs version ambiguity (#209231), memory search breakdown after upgrading ChatGPT Plus setups (#227602), and control UI hangs during sidebar activity (#226685) are top complaints.
- **Satisfaction:** The high PR merge rate (223/500) suggests contributors feel merged quickly, though issue resolution speed varies (median comments per issue ~4-5).

## 8. Backlog Watch
**Long-unanswered Important Issues:**
- **#209231** (24 comments, created 2026-11-30): Needs maintainer attention to add version metadata to docs build.
- **#225703** (24 comments, created 2026-12-17): Source dependency evidence for compiled workers—needs product decision.
- **#227504** (5 comments, created 2026-12-18): "Reason: unknown" model fallback messaging—needs proof/screenshot.
- **#227608** (5 comments, created 2026-12-19): macOS symlink recovery blocker—P1 severity, needs live repro.

**Stalled PRs needing maintainer look:**
- #227778 (waiting on author, proof: screenshot)
- #218594 (waiting on author, proof: screenshot)
- #227694 (waiting on author, security-boundary merge-risk)
- #218567 (waiting on author, availability merge-risk)

---

## Cross-Ecosystem Comparison

**Cross-Project Analysis: AI Agent & Personal Assistant Open-Source Ecosystem**
*Generated 2026-12-19*

### 1. Ecosystem Overview
The personal AI assistant open-source ecosystem in late 2026 is characterized by a bifurcation between "core infrastructure" projects focused on agent orchestration, memory management, and security (e.g., OpenClaw, NullClaw, ZeroClaw) and "client-facing" projects focused on UI/UX, cross-platform integration, and specific channel adapters (e.g., NanoBot, PicoClaw, LobsterAI). Activity is heavily concentrated in projects addressing memory persistence, model fallback, and cross-platform compatibility. While a subset of projects (OpenClaw, ZeroClaw, Hermes Agent) demonstrate high velocity and frequent releases, many others exhibit minimal activity, indicating a matiring landscape where core infrastructure is stabilizing while client experiences and niche integrations remain in active flux.

### 2. Activity Comparison

| Project | Issues (Today) | PRs (Today) | Releases | Health Score* |
| :--- | :---: | :---: | :---: | :---: |
| **OpenClaw** | 148 | 500 | 2 (v2026.12.18-beta.1, v2026.12.15) | **High** (Active, high throughput) |
| **ZeroClaw** | 11 | 50 | 0 | **High** (Heavy infrastructure focus) |
| **NanoBot** | 11 | 21 | 0 | **Moderate** (WebUI/Channel focus) |
| **Hermes Agent** | 18 | 23 | 1 (v1.0.7) + Canary | **High** (Stable v1.0.7 rollout) |
| **CoPaw** | 19 | 28 | 0 | **Moderate-High** (Rapid iteration) |
| **Moltis** | 3 | 4 | 0 | **Moderate** (Desktop/Linux regression) |
| **NanoClaw** | 3 | 7 | 0 | **Moderate** (Permission/Threading) |
| **NullClaw** | 2 | 1 | 0 | **Low-Moderate** (Specific bugs) |
| **PicoClaw** | 0 | 1 | 0 | **Low** (Maintenance phase) |
| **LobsterAI** | 0 | 10 | 0 | **Moderate** (Mobile polish) |
| **Moltis** | 3 | 4 | 0 | **Moderate** |
| **IronClaw** | 0 | 0 | 0 | **Stable** (No activity) |
| **ZeptoClaw** | 0 | 0 | 0 | **Stable** (No activity) |

*\*Health Score is a composite metric based on PR merge velocity, issue resolution rate, and release frequency.*

### 3. OpenClaw's Position
OpenClaw dominates the ecosystem as the primary reference implementation, distinguished by its extraordinary daily throughput (500 issues/PRs) and dual-release strategy (stable + beta). 
*   **Advantages vs. Peers:** It offers the most comprehensive feature set (session management, model integration, UI polish) and demonstrates the highest maintainer responsiveness (223 merges from 500 events). Its versioning strategy (`2026.12.18-beta.1`) is more granular than SemVer peers.
*   **Technical Approach:** OpenClaw differentiates through deep session management and "Knowledge import" capabilities, positioning itself as a full-stack agent framework rather than a niche tool.
*   **Community Size:** It is the clear community hub, evidenced by the volume of "Community Hot Topics" (e.g., versioning gaps, memory search bugs) and the high volume of contributor activity. It attracts the broadest spectrum of contributors, from UI/UX to low-level infrastructure.

### 4. Shared Technical Focus Areas
Across the ecosystem, several critical requirements emerge, though implementation varies:
*   **Memory & Context Persistence:** A universal need. OpenClaw (#227602), ZeroClaw (#13377), and NanoClaw (#4707/4709) all grapple with memory search stability, credential-based identity resolution, and preventing data loss during writes. The "never forgets" promise is a recurring technical debt item.
*   **Model Fallback & Robustness:** OpenClaw (#227504), Hermes Agent (#172967), and CoPaw (#9363) highlight friction when models fail or fallback occurs without clear reasoning. There is a push for better "Reason" messaging and JSON repair at the native layer.
*   **Cross-Platform & Channel Stability:** LobsterAI (#3478, #3477), NanoBot (#7439), and Moltis (#1401) focus on reliability across mobile (HarmonyOS, Android), desktop (Wayland/Linux), and specific chat protocols (QQ, WeCom). Permission hardening and adapter reliability are cross-cutting concerns.

### 5. Differentiation Analysis

| Dimension | OpenClaw | ZeroClaw | Hermes Agent | NanoBot | Moltis |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Focus** | Core Agent Framework (Orchestration, Memory) | Security & Infrastructure (Credentials, Scheduling) | Distributed Agent (Desktop, Cloud, Mobile) | WebUI & Channel Integration (QQ, WeCom) | Desktop UI/UX & Linux Stability |
| **Target User** | Developers building custom agents | Security-focused operators / Infra teams | End-users & Plugin ecosystem | Chat users in specific ecosystems | Linux desktop users & iOS prospects |
| **Architecture** | Python-heavy, session-centric | Rust/Go-centric, modular/dependency-heavy | Multi-platform (Electron/Docker/CLI) | Likely JS/TS based WebUI | Qt/GTK based Desktop |
| **Release Cadence** | Frequent (Beta/Stable splits) | Rolling / RFC driven | Stable v1.0.7 + Canary pipeline | Incremental (No major release) | Unstable / Feature-flags |

### 6. Community Momentum & Maturity
*   **Rapidly Iterating:** **OpenClaw** and **CoPaw** are in a state of high velocity, pushing frequent PRs and canaries. They represent the "bleeding edge" where architectural decisions are being made in real-time.
*   **Stabilizing:** **Hermes Agent** has settled into a healthy post-v1.0.7 phase, focusing on polishing the stable release and addressing critical Windows bugs. **ZeroClaw** shows high engineering velocity but focuses on security RFCs and dependency upgrades, indicating a maturing codebase prioritizing stability over features.
*   **Maintenance/Dormant:** **PicoClaw**, **IronClaw**, and **ZeptoClaw** show negligible activity, suggesting these projects are either in maintenance mode, archived, or have low community engagement.

### 7. Trend Signals
*   **Security-First Mindset:** There is a definitive shift toward "scoped credentials" and "vault-provisioned" authorization (ZeroClaw RFC #12422, OpenClaw Crabbox HTTPS transport). The era of implicit tool access is ending in favor of per-task, per-channel authorization.
*   **Memory as a Differentiator:** Projects are competing on the quality and persistence of agent memory. The frustration around "memory search breaks after upgrade" (OpenClaw) and "data loss on failure" (ZeroClaw) indicates that reliable, version-tolerant memory management is the next major battleground.
*   **Platform Fragmentation:** While core logic moves to the cloud/agent, the "last mile" of UX is highly fragmented. Efforts are split between WebUI polish (CoPaw, NanoBot), mobile adaptations (LobsterAI, NanoBot QQ), and desktop Linux stability (Moltis, OpenClaw). Decision-makers must choose a primary client target, as full-platform parity is currently unattainable across the open-source landscape.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

Here is the NanoBot project digest for 2026-12-19.

### 1. Today's Overview
NanoBot shows robust development activity today, with 36 total updates across Issues and Pull Requests. The issue queue remains active with 11 items, while 21 PRs were updated, 15 of which were merged or closed. A notable trend is the focus on WebUI refinements and QQ channel integration. Despite the high velocity, no new releases were published, indicating a focus on incremental stabilization and feature delivery rather than major version bumps.

### 2. Releases
**No new releases were published today.**

### 3. Project Progress
Significant progress was made on the WebUI and channel fronts. Fifteen PRs were merged or closed, including major usability improvements such as the integration of the Hero composer with the Liquid Glass overview panel (#7452), enhancements to the clock tool presentation in ReasoningShell (#7446), and the resolution of file listing bugs related to `build`/`dist` directories (#7440). On the channel side, a PR was merged to enable streaming direct text replies by default for QQ users (#7439), directly addressing a long-standing user experience complaint.

### 4. Community Hot Topics
The most discussed items center on QQ integration and agent reliability.
*   **QQ Streaming Replies (#7404 & #7439):** Issue #7404 requests native QQ C2C streaming replies, which was recently resolved by PR #7439. The underlying need is to reduce user wait times by allowing replies to grow within a single bubble rather than spamming multiple messages.
*   **Agent Runner Stability (#7448):** This issue highlights a bug where repeated truncated tool calls exhaust the length recovery mechanism, preventing a "tool-free" final response. With 3 comments, it represents a technical blocker for tool-heavy workflows.
*   **DeepSeek Search Limit (#7445):** A short-term blocker where queries longer than 128 characters are rejected, conflicting with the API's documented 10,000 character limit.

### 5. Bugs & Stability
Several bug fixes were merged today, improving stability:
*   **File Listing (#7440):** Fixed an issue where `list_dir` reported directories as empty if the only file was named `build` or `dist`.
*   **WeCom Reply Routing (#7356):** A persistent bug where replies and scheduled reports were sent as replies to the newest cached message instead of the intended one.
*   **MCP Tool Calls (#7434):** Closed a crash issue where tool calls against MCP servers lacking `readOnlyHint` annotations would hard-fail with `-32601`.

### 6. Feature Requests & Roadmap Signals
User requests are shaping the roadmap, particularly around configurability and cross-platform support.
*   **Configurable Queue Mode (#7388):** A feature request to allow configurable `queueMode` (steer vs. followup) for busy sessions. This addresses the issue where follow-up messages interrupt in-progress turns, a common pain point for users dictating multiple tasks.
*   **Skills Manual Invocation (#5405):** An open PR aiming to support "manual-only invocation" for skills performing side effects, preventing automatic preloading by the model.

### 7. User Feedback Summary
Users are experiencing a mix of high satisfaction with UI polish and frustration with specific functional gaps. The merged WebUI PRs (#7452, #7450, #7446) indicate a focus on making the interface "feel" faster and more responsive (reducing skeletons, improving Ctrl+F, and enriching clock tools). However, the recurring theme in issues like #7404 and #7388 suggests users want more control over conversation flow and channel-specific behaviors (like QQ streaming), indicating a desire for the assistant to be less "interruptive" and more "context-aware."

### 8. Backlog Watch
*   **#7448 (AgentRunner truncated tool calls):** This is a high-priority technical debt item. It has been open for less than a day but is a follow-up to older issues (#5133, #7064), suggesting a complex edge case in tool call handling that may require maintainer investigation.
*   **#7445 (DeepSeek 128-char limit):** Despite the API supporting 10,000 characters, the hard-coded 128 limit in the codebase is a low-effort fix that is currently blocking search functionality for long-tail queries.
*   **#7356 (WeCom reply routing):** While updated recently, this bug has been open since Dec 15 and affects a specific channel (WeCom). It remains important for users relying on scheduled reports in that ecosystem.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

**Hermes Agent Project Digest**
**Date:** 2026-12-19

### 1. Today's Overview
The Hermes Agent project wrapped up the first week post-v1.0.7 with a flurry of activity, merging 23 PRs and closing 8 issues within the last 24 hours. The project remains in a healthy state, evidenced by the rapid release of v1.0.7 and a canary build just two days prior. However, the issue queue remains active with 18 open items, including several critical stability bugs and feature requests targeting the mobile and desktop experiences. The "canary" release pipeline is functioning effectively, bridging the gap between the stable release and the bleeding edge.

### 2. Releases
**v1.0.7** was released on December 17, 2026, marking a stable release encompassing 148 PRs merged since v1.0.6. This patch release updated all distribution channels, including desktop apps (macOS, Windows, Linux), the Microsoft Store, CLI, Docker, and Hermes Cloud. A canary build (canary.20261218T064609Z-v1.0.6) followed on December 18, indicating an active development pipeline preparing for the next iteration.

### 3. Project Progress
In the last 24 hours, **23 PRs were merged/closed**, reflecting a strong focus on bug fixes and platform stability. Key advancements include:
*   **Windows Stability:** Fixes for the `hermes update` ACL walk (Issue #143124) and the Windows Store update gate deadlock (PR #171487).
*   **Worker Reliability:** Improvements to managed worker bootstrapping and policy binding (PRs #172862 and #172610) to prevent exit 1 crashes.
*   **Model Integration:** Added DeepSeek-Flash to MiniMax catalogs (PRs #172982 and #169331) and fixed Gemini self-referencing schema issues (PR #172984).

### 4. Community Hot Topics
The most discussed items today center on the **v1.0.7 rollout** and **Windows-specific stability**.
*   **Issue #172967 (1 comment):** Reports malformed JSON string calls during execution, a persistent pain point for users running smaller or local models. This highlights a need for robust JSON repair at the native layer.
*   **Issue #172980 (0 comments):** Requests a Public API for the `browser_exec` drive target ID, signaling demand for deeper plugin integration.
*   **PR #172721 (0 comments):** The "oxidized wings" Rust rewrite milestone continues, indicating a long-term architectural shift away from Python dependencies.
*   **PR #172699 (0 comments):** "Transfer to Hermes Cloud" now preserves local agents rather than replacing them, a key usability improvement for cloud-hybrid users.

### 5. Bugs & Stability
Today saw several critical stability bugs resolved and a few lingering high-severity issues.
*   **Resolved:** 
    *   **CRASH:** Issue #172204—Kanban workers crashing with `_prepared_compaction_summary` not in `SIDECAR_KEYS` (Closed).
    *   **CRASH:** Issue #172862—Managed worker bootstrap failure before policy binding (Closed).
    *   **CRASH:** Issue #171487—Microsoft Store update failure due to lingering gateway processes (Closed).
*   **Open/Active (High Severity):**
    *   **P1/Exit 75:** Issue #156780—Windows Startup-folder gateway launcher failing to restart gateway after exit 75.
    *   **P1/Exit 75:** Issue #152902—Sender authorization blocking the gateway event loop during 1Password fetches in multiplexed profiles.
    *   **P1:** Issue #161495—Windows Store build PATH issue where `execute_code` blocks external processes (git access denied).

### 6. Feature Requests & Roadmap Signals
Feature development is active, with several P3 requests merged or open:
*   **Context Awareness:** PR #172636 proposes adding a context-usage meter to Hermes Mobile (Android/iOS), aligning the mobile experience with the desktop webapp's token monitoring.
*   **Usability:** Issue #152136 requests a configurable "Send shortcut" for the desktop composer, addressing user friction with hardcoded Enter keybindings.
*   **Skills Management:** Issue #96704 (RFC for evals/skills harness) suggests a future focus on measuring the actual utility of agent-written skills, moving beyond simple installation metrics.

### 7. User Feedback Summary
User sentiment is polarized between **feature parity** and **platform stability**.
*   **Satisfaction:** The v1.0.7 release was broadly successful, stabilizing the core agent loops and closing several long-standing Windows crash bugs.
*   **Dissatisfaction:** A subset of Windows Store users continue to experience PATH and ACL issues (`#161495`, `#143124`). Additionally, the multiplexed gateway profile authorization issue (`#152902`) causes significant event loop blocking, frustrating users with complex profile setups. The "malformed JSON" issue (`#172967`) is particularly frustrating for local model users, who feel the guard is too aggressive.

### 8. Backlog Watch
These items require maintainer attention to prevent stagnation:
*   **Issue #172976:** "Show prompt-cache stats in Hermes Mobile." A feature request with 0 comments created today, but crucial for billing transparency on mobile.
*   **Issue #172980:** "Public API for tab browser_exec drives." Essential for the plugin ecosystem; currently open with no maintainer response.
*   **Issue #170785:** "Skills Guard false-positives on chrome-extensions." A bug blocking legitimate skill installs; has 2 comments but remains unresolved, blocking the Skills Hub workflow for Chrome users.
*   **PR #172721:** The Rust rewrite. While merges are low effort (bot-driven), the architectural shift is the project's most significant long-term risk/reward.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Date:** 2026-12-19

## 1. Today's Overview
The PicoClaw project (github.com/sipeed/picoclaw) exhibits extremely low activity as of 2026-12-19. No new issues, releases, or pull requests were created in the last 24 hours. The sole update was the merging of PR #1546, which consolidated five older fixes (#1480, #1479, #1478, #1473, #1467) from March 2026. Overall, the project appears to be in a maintenance phase with minimal ongoing development or community engagement.

## 2. Releases
No new releases were published today. The latest activity consists of the merged PR #1546 referenced above. No version notes or changelogs are currently available for the project's current state.

## 3. Project Progress
The only progress marker today was the closure/merge of PR #1546. This pull request served as a meta-merge, integrating five distinct fixes that had been open since March 2026. While these merges represent valuable bug fixes, they do not indicate new feature development or significant architectural progress. The project's Git history suggests a pattern of periodic merge batches rather than continuous development.

## 4. Community Hot Topics
Currently, there are no active issues or pull requests with comments or reactions. The issue tracker and PR list are effectively dormant. #1546 is the sole point of recent community interaction, but with zero comments recorded, there are no "hot topics" to analyze regarding underlying user needs or feature demands at this time.

## 5. Bugs & Stability
No bugs or stability issues were reported or addressed in the last 24 hours. The merged PR #1546 likely contained fixes for pre-existing issues (#1480, #1479, #1478, #1473, #1467), but without access to those specific PR details or current issue reports, it is impossible to rank severity or assess if residual stability risks remain. The lack of new reports is a positive sign, but also suggests low usage or reporting activity.

## 6. Feature Requests & Roadmap Signals
There are no feature requests or roadmap signals evident from today's data. The project's current trajectory offers no clues about upcoming features or version roadmaps. Given the absence of new issues, any feature speculation would be unsupported by the available data.

## 7. User Feedback Summary
User feedback data is insufficient for a meaningful summary. The zero-activity state provides no insight into real user pain points, use cases, or satisfaction levels. The project may be serving a niche user base, or the community may have migrated to alternative solutions. The silence from the issue tracker could indicate stability (no complaints) or abandonment.

## 8. Backlog Watch
The merge of PR #1546 resolved five stale pull requests that had languished since March 2026. These items represent the current "backlog" — old contributions that finally received maintainer attention. No other long-unanswered issues or PRs were identified today, as the activity stream is empty. Maintainers should monitor whether the merge of these five fixes addresses the intended use cases or if further follow-up is required.

**Project Health Indicators:**
- **Activity Level:** Very Low (0 new items/24h)
- **Last Release:** None recorded
- **Recent Merges:** PR #1546 (consolidation of 5 March 2026 PRs)
- **Community Engagement:** Minimal

*Data sourced from github.com/sipeed/picoclaw snapshot as of 2026-12-19.*


</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

### NanoClaw Project Digest
**Date:** 2026-12-19
**Repository:** [github.com/qwibitai/nanoclaw](https://github.com/qwibitai/nanoclaw)

#### 1. Today's Overview
NanoClaw experienced a flurry of activity on 2026-12-18, with 3 new Issues and 7 PRs updated (3 open, 4 merged/closed). The project remains in an active development phase, focusing heavily on permission hardening and task management features. No new releases were published today. The high volume of PR merges indicates steady progress toward stabilizing the core platform, though the concurrent influx of permission-related Issues suggests the recent changes are complex and require careful community vetting.

#### 2. Releases
No new releases were published on 2026-12-18 or 2026-12-19. The project continues on the main development branch without a tagged version update today.

#### 3. Project Progress
Seven PRs were updated, with four successfully merged or closed. The most significant merge is **#2667**, which fixes container support for rootless Podman when the container runs as root user, addressing a critical compatibility blocker for Claude Code integration. **#2666** follows as a provider failure recovery enhancement, dependent on #2667. In the features domain, **#4703** implements thread-bound task replies, and **#4704** adds deleted-thread fallbacks for Slack and Teams adapters, improving reliability for scheduled tasks. **#4711** introduces a `--top-level` flag for task replies, offering users more control over thread architecture.

#### 4. Community Hot Topics
The most discussed items are the permission resolver Issues and PRs sparked by user **glifocat**. **#4707** and **#4709** (Issue/PR pair) address the "sender resolver" logic, specifically how message senders are identified when a colon (`:`) appears in user handles. With 0 comments each but high relevance, these reveal a fundamental architectural need: distinguishing between user IDs that naturally contain colons and those that are platform-prefixed. **#4708** complements this by requesting a "merge user IDs" capability, acknowledging that a single human operator may use multiple channel IDs (e.g., WhatsApp vs. Telegram). **#4710** implements the channels-branch fix for this same sender resolution problem. Underlying these is the project's evolution toward multi-channel orchestration, where identity management across platforms is becoming a primary concern.

#### 5. Bugs & Stability
Stability improvements are prominent in today's merges. **#2667** and **#2666** directly target container runtime stability, specifically resolving crashes related to permission flags (`--dangerously-skip-permissions`) and root user conflicts in Podman environments. **#4704** and **#4703** enhance task stability by ensuring replies fall back to channel top levels when originating threads are deleted, preventing "dead thread" errors. No critical crashes or regressions were reported in new Issues today; the existing focus is on permission logic and adapter reliability.

#### 6. Feature Requests & Roadmap Signals
Feature requests today center on **identity aggregation** and **thread navigation**. **#4708** explicitly asks for the ability to mark multiple user IDs as one person, a clear signal that the roadmap needs a unified identity mapping system for multi-channel operators. **#4711**'s `--top-level` flag responds to user frustration with nested thread replies. **#4706** highlights a documentation-to-code gap in the "self-customize" skill workflow, suggesting builders expect more flexibility than the current runner source permits. These indicate a roadmap moving toward more granular user control, better cross-channel identity handling, and more customizable builder agents.

#### 7. User Feedback Summary
User feedback today reveals a community grappling with two main pain points: **permission ambiguity** and **thread management**. The repeated focus on the "sender resolver" (Issues #4707/4709 and PRs #4709/4710) shows users are hitting edge cases where message attribution breaks down, likely causing role assignment and mentions to fail incorrectly. The task-related PRs (#4703, #4704, #4711) indicate users want predictable threading behavior—replies staying in their originating threads or cleanly falling back to channel level. There is also a recurring theme of **multi-channel identity**: users operating one agent across WhatsApp, Telegram, and Slack need the system to understand that different user IDs belong to the same person. The absence of complaints about core functionality suggests the platform is functional, but the "fine-grained" features (permissions, threading, identity) are the current friction points.

#### 8. Backlog Watch
Several Items require maintainer triage attention.
*   **#4707 / #4709** (Permission resolver): Open since 2026-12-18. The core logic change is merged in #4710, but the Issue and the adapter-side PR #4709 remain open. This needs maintainer review to ensure the migrations (027, 028) and approval checks are correctly applied and haven't introduced breaking changes to existing installations.
*   **#4708** (Merge user IDs): Open since 2026-12-18. This is a capability gap; without a way to merge IDs, the multi-channel use case described by the reporter cannot be fully realized. A maintainer needs to prioritize the design of this identity-merging feature.
*   **#4706** (Docs gap): Open since 2026-12-18. The builder workflow documentation is out of sync with the code. A maintainer or doc contributor needs to update the `container/skills/self-customize/SKILL.md` to reflect the actual runner capabilities.
*   **#2667** (Rootless Podman): Merged 2026-12-19, but was originally created 2026-06-01. While merged, the long-lived dependency chain (PR #2666 depends on it) and the specific fix for Claude Code permissions suggest this was a long-standing blocker finally resolved.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

**NullClaw Project Digest**
**Date:** 2026-12-19

### 1. Today's Overview
The NullClaw project exhibited low-to-moderate activity on 2026-12-19, with two new issues and one open pull request contributing to the day's development load. The issue queue saw two distinct user pain points regarding output accuracy: one concerning Excel formula generation and another regarding internal verification logic for festival data. Meanwhile, the development team merged no code today but active work continued on the PR front. Overall, the project health appears stable, with maintainers addressing specific functional bugs rather than broad feature overhauls.

### 2. Releases
No new releases were published on 2026-12-19. The project remains on its current version, with development focused on incremental fixes and provider integrations rather than major version bumps.

### 3. Project Progress
No pull requests were merged or closed today. The sole open PR, #1103, remains in progress, focusing on improving the attribution headers for Perplexity Search API requests to align with OpenRouter standards.

### 4. Community Hot Topics
The most active discussion centers on two open issues created today:
*   **Issue #1105** ([Link](https://github.com/nullclaw/nullclaw/issues/1105)): Users are reporting a regression in Excel formula generation where relative references are not preserved correctly when filling formulas across columns. The core problem is that generated formulas adjust cell references based on the previous result rather than the original anchor cell.
*   **Issue #1104** ([Link](https://github.com/nullclaw/nullclaw/issues/1104)): A related user experience problem involves the generation of public captions versus internal verification notes. Users find that the public output confirms targets that the internal logic marks as unverified due to insufficient data totals.

### 5. Bugs & Stability
Two stability and accuracy bugs were reported today, both rated as high priority for users relying on output precision:
*   **Formula Reference Bug (#1105)**: This is a functional regression affecting spreadsheet users. The bug causes formulas to follow the "adjusted date" of the previous cell when filled horizontally, rather than anchoring to the original column. A fix PR is not yet available, but the issue clearly identifies the need for absolute referencing (`$A2`) in the generated output.
*   **Verification Logic Bug (#1104)**: This impacts the reliability of generated reports. The system is producing public-facing text that confirms a target count, while internal notes correctly identify that the supplied data does not mathematically verify that target. This suggests a disconnect between the "public facing" LLM prompt and the "internal validation" logic.

### 6. Feature Requests & Roadmap Signals
While no new feature requests were formally opened today, the issues #1105 and #1104 signal two critical roadmap areas:
1.  **Formula Logic Robustness**: The development team needs to implement stricter anchor-cell logic in the Excel formula generator to prevent relative reference drift.
2.  **Output Segregation**: There is a clear need to separate the generation of public summaries from internal validation summaries to ensure consistency in reported metrics.

### 7. User Feedback Summary
User feedback today highlights a frustration with the "filling" behavior of AI-generated formulas and a lack of trust in the verification metadata. Users expect AI assistants to handle absolute vs. relative references intuitively and want transparency when the AI's confidence in a statistic is low. The satisfaction rate is currently hindered by these "silent failures" where the output looks correct but the underlying logic is broken.

### 8. Backlog Watch
*   **PR #1103** ([Link](https://github.com/nullclaw/nullclaw/pull/1103)): Open since 2026-12-18. This PR adds a necessary attribution header for Perplexity API calls. It requires a maintainer merge to update the provider integration.
*   **Long-term Issue Backlog**: While no issues older than 24 hours are critical, the project should monitor the gap between the "public caption" generation and the "internal verification" logic, as this appears to be a recurring architectural friction point in the NullClaw pipeline.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

**LobsterAI Project Digest**
**Date:** 2026-12-19
**Source:** github.com/netease-youdao/LobsterAI

### 1. Today's Overview
LobsterAI is currently in an active development phase with significant focus on mobile stability and protocol improvements. Today saw 10 merged/closed PRs and zero new issues or releases. The project demonstrates healthy momentum with a core team of contributors (liuzhq1986, fisherdaddy) driving rapid iteration on the mobile clients and remote synchronization layer. While issue creation is currently dormant, the volume of PR activity indicates a focus on polishing existing functionality ahead of potential future releases.

### 2. Releases
No new releases were published today. The latest tagged version remains unreleased or pending. Given the volume of merged mobile and protocol fixes, a version bump is likely imminent, but no migration breaking changes are indicated in today’s closed PRs.

### 3. Project Progress
Ten PRs were merged/closed today, representing major advancements across three pillars:
*   **POPO Voice Support (#3479):** Implementation of voice message parsing for the POPO protocol, enabling transcription of audio messages and quoted audio content. This marks a significant feature addition for multimodal interaction.
*   **Remote Sync Stability (#3478, #3477, #3472):** A cluster of fixes addressing synchronization loops, wakeup coalescing, and model switching. These changes improve the reliability of remote session sync, prevent redundant republishing, and ensure model changes are properly reflected in ongoing desktop conversations.
*   **Mobile Polish (#3474, #3476):** Fixes for thinking selection positioning on mobile, HTML preview preservation (styles/images), and remote reply handling. These updates directly address user interface consistency across Android, iOS, and HarmonyOS platforms.

### 4. Community Hot Topics
The most discussed item is **Issue #2590** ([Open], created 2026-09-01), which addresses security hardening for MCP stdio commands and external URL boundaries. With zero comments and no recent activity, it represents a long-standing security concern requiring maintainer attention. Among PRs, **#3479** (Voice messages) and **#3478** (Sync loops) are the most technically significant, reflecting user needs for richer media support and stable cross-device sync.

### 5. Bugs & Stability
No new bugs or crashes were reported in the last 24 hours. The stability profile is currently strong, driven by the merged fixes:
*   **#3478** resolves potential O(N²) republishing loops caused by control version hashing.
*   **#3477** prevents sync wakeup spurious triggers after manual stops.
*   **#3474** filters internal DeepSeek reasoning content from mobile replies, preventing UI corruption.
No critical regressions are present; the closed PRs predominantly represent stability improvements.

### 6. Feature Requests & Roadmap Signals
Feature development is currently dominated by internal protocol and mobile optimization rather than external user-requested features. The implementation of POPO voice transcription (#3479) suggests a roadmap focus on multimodal capabilities and richer chat media handling. The security hardening of MCP (Issue #2590) remains a critical roadmap signal for platform integrity. Users should anticipate continued refinements to mobile preview and sync reliability in the near term.

### 7. User Feedback Summary
User feedback, as reflected in the merged PRs, centers on **cross-platform consistency** and **media handling**. The fixes for HTML preview asset preservation and thinking selection positioning indicate a user base that relies heavily on remote work and mobile productivity. The addition of voice message support (#3479) addresses a latent demand for voice-first interaction within the LobsterAI ecosystem. Overall satisfaction appears high regarding the technical polish of recent updates, though the lack of new issues suggests the user base is currently in a "quiet period" of consumption/polishing rather than feature discovery.

### 8. Backlog Watch
**Issue #1181** ([Stale], created 2026-04-01) remains open and unattended. This issue requests hiding OpenClaw main agent sessions from the user-facing Cowork session list to prevent user confusion. Given its age and the recent focus on session recovery and management (e.g., #3473), this is a low-effort, high-visibility win for maintainers to resolve and clean up the session UI.

**Pull Request #3473** (Closed 2026-12-18) is notable for its scope, implementing session recovery, goal limit enforcement, and HarmonyOS previews. While closed, it serves as a benchmark for the project's current capacity and the type of multi-platform work being prioritized.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis Project Digest
**Date:** 2026-12-19  
**Source:** [github.com/moltis-org/moltis](https://github.com/moltis-org/moltis)

---

## 1. Today's Overview
Moltis exhibits moderate development activity with a mixed signal of rapid UI/feature work and emerging stability concerns. The project merged 4 PRs and opened 3 new issues within the last 24 hours, indicating an active push toward shipping new capabilities (iOS redesign, desktop integrations) alongside a need to address platform-specific bugs. The ratio of open issues (3) to merged PRs (4) suggests the team is successfully merging work, but the new issues highlight areas requiring immediate attention, particularly around Linux desktop usability and model behavior reliability.

## 2. Releases
No new releases were published today. The latest codebase is available on the `main` branch (`f3c88de`), with the most recent AppImage build identified as `20261023.01`. Users should expect the current git HEAD to contain the fixes and features from the 4 merged PRs below, but no formal version bump has been tagged.

## 3. Project Progress
Four PRs were merged/closed today, advancing several key areas:
*   **Security Hardening (PR #1341):** Closed exploit paths in `process`, `mcp`, and hooks tools, reinforcing host execution boundaries.
*   **Desktop Feature Suite (PRs #1399, #1397, #1396):** Added a local Knowledge vault, standalone Moonframe settings preview, and private virtual Mac control with in-memory Watch previews. These enhancements deepen the desktop experience, integrating Moonbase capabilities and offering offline/preview modes.
*   **iOS Redesign (PR #1402):** An open PR from today introduces a full iOS 26-ready UI redesign and adds end-to-end DigitalOcean VM deployment with zero-desktop onboarding, signaling a push toward mobile-first personal assistant experiences.

## 4. Community Hot Topics
The three newly opened issues represent the current community focus:
*   **#1401 (Linux/Wayland Missing Controls):** The most critical usability report. Users on Fedora GNOME Wayland report the main chat window lacks minimize/maximize/close controls. With 0 comments but immediate relevance to the significant desktop work merged today, this likely stems from a window decoration or theming regression.
*   **#1400 & #1398 (Model Behavior):** Two reports concerning AI reliability—meeting minutes deadlines being incorrectly shifted by a day, and the agent falsely claiming to update tracker files. These "model behavior" issues suggest the LLM integration layer may need prompt engineering or guardrails adjustments.

## 5. Bugs & Stability
**Critical:** Issue #1401 regarding missing window controls on Linux/Wayland is the primary stability blocker for desktop users. If unaddressed, it renders the application difficult to operate on modern Linux distributions.

**Moderate:** Issues #1400 and #1398 indicate potential regressions in the model's tool-use logic (tracker/file management and date calculations). While no fix PRs are currently open for these, the coincidental timing with the heavy desktop feature merges (#1399, #1396) warrants investigation to ensure new code paths haven't introduced latent bugs.

## 6. Feature Requests & Roadmap Signals
The open PR #1402 is the clearest roadmap signal: a complete iOS UI redesign and integrated DigitalOcean deployment. This suggests the project is pivoting toward a multi-platform assistant strategy (Desktop + iOS + Cloud). The merging of the Knowledge vault and Moonframe settings also indicates a roadmap focus on "offline-first" personalization and local data ownership.

## 7. User Feedback Summary
Users are actively exploring the new desktop capabilities (vault, settings, Mac control) but are hitting immediate usability walls on Linux Wayland. The model behavior issues (#1400, #1398) represent a disconnect between user expectations (accurate date tracking, reliable file updates) and the agent's current execution. There is evident excitement about the iOS direction and cloud integration, but frustration is beginning to surface regarding cross-platform polish.

## 8. Backlog Watch
*   **#1401 (Linux/Wayland Controls):** Requires maintainer triage to diagnose if this is a Qt/GTK theming issue, a window decoration flag, or a regression from the recent desktop PR merges.
*   **#1402 (iOS Redesign/DO Deploy):** An open PR needing code review and maintainer approval to merge the iOS redesign and cloud deployment features.
*   **#1341 (Security Hardening):** Recently merged; maintainers should verify the approval/gating changes are functioning as intended across all tool paths.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

Here is the CoPaw project digest for 2026-12-19.

### 1. Today's Overview
CoPaw (QwenPaw) shows high short-term activity with 23 issues and 28 PRs updated in the last 24 hours, though the open issue count remains elevated at 19. The project is in a state of rapid iteration ahead of a potential 2.3.x release, with significant focus on memory management, UI polish, and infrastructure reliability. Despite the volume of activity, no new releases were published today, suggesting the team is stabilizing features rather than shipping milestone versions.

### 2. Releases
No new releases were published today. The latest stable version remains 2.3.1 (recently tagged), with several release candidates and dev builds (e.g., 2.3.2b1) already in the pipeline. Users on 2.3.1 should expect incremental bugfixes via PRs rather than a immediate point release.

### 3. Project Progress
A substantial wave of merged and closed PRs advanced core functionality today. Key advancements include the implementation of per-job `thinking_level` overrides for cron jobs (PR #8476, #8626), the addition of checkpointing for long-running tool chains (PR #9338), and improvements to Scroll history recall (PR #9337). Infrastructure fixes addressed GPU passthrough for Docker runtimes (PR #9355) and MCP stdio driver retries (PR #9360), while UI polish was addressed via `box-sizing` corrections (PR #9348) and headline stripping for ACP clients (PR #9350). The background task lifecycle was significantly overhauled to introduce persistent task objects with ownership and cancellation (PR #9207).

### 4. Community Hot Topics
The most discussed issue is **#8882** ([enhancement] Reference-counted archival for long-term memory), which has 6 comments and is actively debated. It addresses the "Never forgets" promise failing as stale entries pile up without TTL or decay. **#9367** ([Feature] Request for a three-column web layout) and **#9368** (Wechat plugin 503 loop) are also highly active, reflecting user demand for UX parity with competitors and stability in channel integrations. On the PR side, **#9356** (Release Creator 2.1.1) and **#9355** (GPU passthrough support) lead in immediacy, indicating a push toward stability and platform compatibility.

### 5. Bugs & Stability
Today saw a surge of "quick-fix" bugs, many reported by user **YaoAnthony** involving agent over-deletion and data loss. **#9363** (Agent deletes folder during cleanup, losing README/tests) and **#9365** (Agent invents volunteer slots not in source) suggest critical reliability failures in the Mission mode and task planning. **#9364** (Agent reads private chat messages while checking disk usage) raises privacy concerns. While several PRs address related UI rendering issues (e.g., #9348, #9350), the core agent logic bugs require immediate maintainer attention; fix PRs exist for UI rendering but not for the agent's file system judgment or memory privacy leaks.

### 6. Feature Requests & Roadmap Signals
Feature requests are heavily concentrated on memory and token management. **#9361** (Gate and budget automatic memory recall) argues that `auto_memory_search` triggers unconditionally on every user message, injecting massive context windows. **#9323** (Skill catalog budget/loading) proposes level-1 metadata support for budgeting and lazy-loading to reduce the 22k+ character prompt overhead. **#9354** (Dedicated model for auto-title generation) seeks to offload title generation to a cheaper model. These signals point to a roadmap focused on **context window budgeting** and **cost optimization** for power users with many skills or long memories.

### 7. User Feedback Summary
Users are reporting a mix of frustration and feature requests. A recurring pain point is the agent's "blind" execution: **#9363** and **#9352** (calendar dropping rest days) indicate the agent modifies user projects without sufficient verification. **#9345** (Hidden headline leaking masked passwords) and **#9344** (Incorrect phone count) reveal issues with data exposure and inaccurate summarization. Conversely, users appreciate the new UI layouts and plugin capabilities, but are vocal about the need for better memory decay (**#8882**) and token budgeting to prevent context exhaustion.

### 8. Backlog Watch
Several long-standing or high-impact items need maintainer triage:
*   **#8882** (Reference-counted memory): Open since Nov 24, 6 comments, no maintainer response yet. This is a foundational architectural change for the "Never forgets" feature.
*   **#9318** (GPU passthrough rejection): Open since Dec 16, involves strict pydantic validation blocking `hub.yaml` updates. A fix exists in **#9355**, but the issue remains a blocker for GPU users on the new hub version.
*   **#9368** (Wechat 503 loop) and **#9366** (QR 403 / WS 503): Both open today, indicate unstable relay/channel infrastructure.
*   **#9207** (Background task lifecycle): Open since Dec 11, this PR is critical for moving background tasks from ad-hoc module dicts to a proper persistent system, but has seen limited progress in the last week.

**Project Health Assessment:** The project is active and responsive, with a high velocity of PRs merging. However, the ratio of open bugs to merged fixes is currently skewed towards stability issues. The team is actively addressing UI and infrastructure bugs, but architectural debts (memory management, agent judgment) and channel stability (Wechat/Relay) require prioritization to prevent user data loss and trust degradation.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

**ZeroClaw Project Digest**
**Date:** 2026-12-19
**Repository:** [github.com/zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)

### 1. Today's Overview
The project shows high engineering velocity with **50 PRs updated in the last 24 hours**, indicating active development despite zero new releases. The issue queue remains active with 11 items updated today, balancing bug fixes, security RFCs, and feature refinements. Activity is distributed across security hardening (RFCs on scoped credentials), infrastructure upgrades (SQLite deps), and runtime enhancements (DPoP auth). The "parking lot" status of major features like the agent evaluation harness suggests a maturing codebase focusing on stability and security over greenfield additions.

### 2. Releases
No new releases were published today. The latest activity centers on PRs targeting the `master` branch, with integration commits (e.g., PR #12490, #12408) merging into head `3eb850ab`. Users should expect the next release to incorporate the bulk of the 16 merged/closed PRs from the last day, particularly those addressing deps and web credential scoping.

### 3. Project Progress
**Merged/Closed Activity (16 items):**
*   **Infrastructure & Security:** PR #13320 closed, removing high-cardinality per-call attributes from OTel LLM metrics to prevent cardinality exhaustion. PR #12148 fixed the `setup.bat` PATH persistence issue, replacing `setx` with a PowerShell-based user-path writer.
*   **Dependencies:** PR #12322 upgraded bundled SQLite to address security advisories.
*   **Web & Credentials:** PR #12408 and #12490 progressed scoped HTTP and Authorization Token credential support, though both remain open and flagged with `needs-author-action` and `risk:high`.
*   **Runtime & Scheduling:** PR #13488 (cron refactor) and #13480 (DPoP/RFC 9449 auth) were opened or updated today, signaling a push toward modular scheduling and modern OAuth flows.

### 4. Community Hot Topics
*   **Most Active Issue:** **[#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)** (25 comments) — An RFC on "Scoped use of operator-managed outbound credentials." This is the top community discussion, reflecting a strong industry need for credential leakage prevention in agent-to-service calls.
*   **Most Active PR:** **[#13488](https://github.com/zeroclaw-labs/zeroclaw/pull/13488)** — A high-risk refactor extracting cron scheduling into `zeroclaw-cron`. Its recent creation (Dec 18) and XL size indicate a significant architectural shift.
*   **Needs Maintainer Attention:** **[#12518](https://github.com/zeroclaw-labs/zeroclaw/issues/12518)** — Track retirement of the Python SSH task helper. The author notes GitHub permission denials for assignee updates, highlighting a contributor experience blocker.

### 5. Bugs & Stability
**Critical/Security Bugs Closed Today:**
*   **[#13377](https://github.com/zeroclaw-labs/zeroclaw/issues/13377)** (S0 - data loss): Qdrant memory `store_with_agent` deletes old notes before writing new ones, risking permanent data loss on failure. Fixed/managed via PR activity.
*   **[#13152](https://github.com/zeroclaw-labs/zeroclaw/issues/13152)** (S2): V2 config using `[channels_config]` loses channels on migration due to spelling alias gaps.
*   **[#13319](https://github.com/zeroclaw-labs/zeroclaw/issues/13319)** (S2): OTel LLM metrics including high-cardinality per-call attributes (resolved by PR #13320).

**Open Bugs Requiring Care:**
*   **[#13377]** remains a data-loss risk if not addressed by the underlying memory store logic.
*   **[#11989]** reports that `excluded_tools` per-channel configuration is never applied, degrading channel isolation.

### 6. Feature Requests & Roadmap Signals
*   **Agent Evaluation:** **[#7065](https://github.com/zeroclaw-labs/zeroclaw/issues/7065)** (6 comments, created Jun) — Long-requested `zeroclaw eval` harness for replay/live modes. Despite being "in-progress" and "accepted," it sits in a "parking lot" with `risk:high`, suggesting it is a complex, future-release candidate.
*   **Scoped Credentials:** RFC **[#12422]** and associated PRs (#12517, #12659, #12596) form a cohesive roadmap around "scoped" and "vault-provisioned" credentials for SSH, browser, web, and shell tools. This is the dominant near-term roadmap theme.
*   **WebUI & Tool Management:** **[#12373]** outlines a write-only WebUI credential management system, dependent on the shared secret backend and tool-permissions UI.

### 7. User Feedback Summary
Users are actively confronting the tension between **agent autonomy** and **credential safety**. The volume of PRs and RFCs concerning "scoped" and "vault-granted" credentials (SSH passwords, TOTP, API tokens) indicates that the community is moving away from implicit credential sharing toward explicit, per-task authorization. There is also significant frustration regarding contributor permissions (Issue #12518) and migration regressions (Issue #13152), suggesting onboarding and tooling maturity gaps.

### 8. Backlog Watch
*   **[#13480](https://github.com/zeroclaw-labs/zeroclaw/pull/13480)**: Add RFC 9449 DPoP and Gemini personal OAuth. Opened today (Dec 18), this is the newest high-priority auth feature.
*   **[#13488](https://github.com/zeroclaw-labs/zeroclaw/pull/13488)**: Cron scheduler extraction. Opened Dec 18, high risk/XL size—requires careful maintainer review to avoid breaking the core runtime.
*   **[#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)**: The flagship RFC on scoped operator credentials. With 25 comments and ongoing updates, it is the most vital un-resolved design decision impacting the project's security model.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*