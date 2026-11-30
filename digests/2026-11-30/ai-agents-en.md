# OpenClaw Ecosystem Digest 2026-11-30

> Issues: 102 | PRs: 500 | Projects covered: 12 | Generated: 2026-11-30 07:44 UTC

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

Here is the OpenClaw project digest for 2026-11-30.

### **1. Today's Overview**
The OpenClaw project is in a state of high velocity with a significant push toward stabilization and cleanup prior to a major release cycle. Over the last 24 hours, there were 102 issue updates and 500 PR updates. While 270 PRs were merged or closed, 230 remain open. The most notable activity is the launch of **v2026.12.1-beta.2**, a beta release focusing on tightening email security and improving tool result handling. Despite the volume of fixes, critical stability bugs persist, notably a lingering crash-loop issue with `doctor --fix` and database corruption events involving SQLite WAL files.

### **2. Releases**
*   **New Beta Release: v2026.12.1-beta.2**
    *   **Highlights:**
        *   **Email Security:** Triggers now require the authenticated sender mailbox to match the allowlisted address (Issue #206758).
        *   **Tool Result Recovery:** The end of oversized tool results is now recovered instead of being lost in the chat transcript (Issues #206880, #201795).
    *   **Migration Note:** This is a beta release; users should expect potential interface shifts as the team finalizes the 2026.12.1 stable build.

### **3. Project Progress**
Today saw a massive influx of maintenance PRs, primarily focused on CI stability, platform compatibility, and bug sweeps.
*   **Merged/Closed Activity:** 270 PRs were merged or closed. Highlights include fixes for iOS session dashboard navigation, PostgreSQL credential checking during Doctor repairs, and the correction of misleading "credentials need recovery" modals on macOS.
*   **Feature Advancement:** The "fix(agents): after_tool_call" PR (#199400) was updated, addressing the distinction between refused tool calls and failed ones. Additionally, new capabilities were merged to allow operators to size Linux host exec RAM and swap budgets (#208973).

### **4. Community Hot Topics**
The most discussed issues today reflect concerns about system stability and provider integration.
*   **#208686 (4 comments):** A new issue reporting that sessions permanently fail with `AsyncWorkScopeClosedError` after a scheduler job drains its work scope, rendering sessions inoperable.
*   **#208966 & #208965 (0 comments but high relevance):** "Feat(google): finish plan sign-in from another computer..." These PRs address the Google AI Ultra plan pilot, allowing sign-in from remote hosts and warning before plan expiration.
*   **#208919 (0 comments):** A fix to show timeouts when ACP editors reconnect after a turn ends, improving transparency during bridge disconnects.

### **5. Bugs & Stability**
Critical stability risks remain at the forefront, with several P0/P1 bugs reported or active today.
*   **#208665 (4 comments):** The `computer` tool is now run-scoped; a single provider error permanently removes it from the toolset for the remainder of the run, preventing recovery via status probes.
*   **#207162 (13 comments):** A production incident where the SQLite WAL sidecar inode was replaced under a live Gateway on Linux ext4, leading to B-tree corruption and SIGKILL. This remains the most commented issue of the day.
*   **#190563 (16 comments):** A regression preventing the resumption of paused Codex chats due to a provider review/native thread mismatch.
*   **Fix PR Status:** While #208963 attempts to fix Doctor credential checks for PostgreSQL, the underlying `doctor --fix --non-interactive` hang (#178359) remains unresolved despite being open since October.

### **6. Feature Requests & Roadmap Signals**
Analysis of today’s PRs reveals a push toward **multi-platform parity** and **provider flexibility**.
*   **Ollama Namespace Control:** PR #208793 aims to fix the selection of default Ollama models, ensuring tag names starting with `ollama/` are handled correctly to prevent 404 errors.
*   **Google Ultra Pilot:** The completion of Google AI Ultra plan sign-in (#208965/66) signals a roadmap focus on integrating premium AI provider plans directly into the gateway auth flow.
*   **Linux Resource Budgets:** The ability to size Linux host exec RAM and swap budgets (#208973) addresses a long-standing gap for self-hosted operators on resource-constrained hardware.

### **7. User Feedback Summary**
User feedback today is dominated by frustration regarding **state management and migration**.
*   **Migration Friction:** Users report that stable release `v2026.11.10` shipped without macOS artifacts, breaking the 2026.11.9 app due to schema migration locks (#205258). This has led to a "schema migration locks out the app" sentiment.
*   **Usability Friction:** The `ask_user` tool failing to deliver to Telegram sessions, causing indefinite hangs (#140085), and the `computer` tool being permanently disabled after one error (#208665) are cited as major UX release blockers.
*   **Performance:** The `openclaw --help` command slowing down significantly (35x) when a `plugins` key is present in the config (#114067) remains a persistent pain point for CLI users.

### **8. Backlog Watch**
These long-standing or newly critical items require immediate maintainer triage.
*   **#178359 (36 comments):** The `doctor --fix --non-interactive` idle bug. Despite being a P1 crash-loop blocker since October 20, it has seen 36 comments with no resolution, representing a significant blocker for automated repair workflows.
*   **#205258 (4 comments):** The macOS app migration lockout issue. The stable `v2026.11.10` release excludes macOS artifacts, leaving existing 2026.11.9 app users unable to start due to DB schema mismatches.
*   **#208963 (0 comments):** A recently opened PR fixing PostgreSQL agent credential checks during Doctor repair. It is marked "ready for maintainer look" and requires immediate merging to prevent auth failures in PostgreSQL-backed deployments.

---

## Cross-Ecosystem Comparison

# AI Agent & Personal AI Assistant Open-Source Ecosystem Analysis
**Report Date:** 2026-11-30

## 1. Ecosystem Overview
The personal AI agent open-source ecosystem in late 2026 is characterized by a bifurcated maturation pattern: large-scale orchestration frameworks like OpenClaw and Hermes Agent exhibit high velocity with significant stabilization efforts preceding major releases, while specialized or smaller projects like Moltis and ZeroClaw focus on targeted feature completion and security hardening ahead of v1.0.0. A strong industry trend toward multi-provider abstraction (evidenced by OpenClaw's Ollama namespace control and LobsterAI's MCP OAuth integration) coexists with platform-specific optimizations for Windows and embedded contexts. Security hardening, particularly around credential management and session persistence, emerges as the most critical cross-project concern, with numerous P0/P1 bugs affecting gateway stability and tool governance. The landscape reflects a transition from rapid feature proliferation to infrastructure maturity, with dependency hygiene and automated bot updates driving the majority of activity in maintenance-focused projects.

## 2. Activity Comparison

| Project | Issues Updated | PRs Merged/Closed | Release Status | Health Score |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 102 | 500 | Beta (v2026.12.1-beta.2) | ★★★★☆ (High velocity, critical bugs) |
| **Hermes Agent** | 18 | 50 | Canary (v0.23.5) | ★★★★☆ (Active canary, gateway stability) |
| **NanoBot** | 7 | 10 | Stable (0.4.2) | ★★★☆☆ (Healthy cadence, Windows bugs) |
| **PicoClaw** | 2 | 4 | Unreleased (0.4.0 dev) | ★★☆☆☆ (Feature requests, no release) |
| **NanoClaw** | 0 | 15 | Unreleased | ★★☆☆☆ (Bot-driven dependency updates) |
| **LobsterAI** | 1 | 8 | Beta (release/2026.11.30) | ★★★★☆ (Cross-platform fixes) |
| **CoPaw** | 23 | 36 | Post-1 (v2.3.0.post1) | ★★★★☆ (Intense stabilization) |
| **ZeroClaw** | 32 | 50 | Pre-release (v1.0.0 dev) | ★★★★☆ (Rapid iteration, security focus) |
| **Moltis** | 1 | 0 | Stable | ★★☆☆☆ (Maintenance only) |
| **NanoClaw** (Note: Duplicate project entry) | - | - | - | - |

## 3. OpenClaw's Position
OpenClaw dominates the ecosystem as the core reference implementation, processing 500 PRs in 24 hours—a volume exceeding the combined activity of all other projects. Its technical approach distinguishes it through comprehensive SQLite/WAL corruption handling and multi-platform resource budgeting (Linux exec RAM/swap), positioning it as the most robust general-purpose framework. However, this scale introduces significant complexity: 230 open PRs and persistent critical bugs (doctor --fix hang since October, SQLite corruption) create a "high velocity but unstable" profile. Community size appears substantial based on issue comment counts (16+ comments on critical bugs), but user frustration regarding schema migration locks and tool disabling after single errors suggests a steep learning curve for non-expert self-hosters. OpenClaw serves as the de facto standard against which other projects benchmark compatibility and stability.

## 4. Shared Technical Focus Areas
*   **Session Persistence & Recovery:** Critical across OpenClaw (#207162 WAL corruption, #190563 paused Codex chats), Hermes Agent (#147839 session store poisoning), and CoPaw (#8977 streaming freezes). All projects prioritize preventing turn loss during gateway restarts or timeouts.
*   **Provider Integration & Abstraction:** OpenClaw's Ollama namespace control (#208793), LobsterAI's MCP OAuth entries (#2875), and ZeroClaw's Qwen MP4 support (#12578/12579) indicate a unified trend toward aggregating diverse AI providers via standardized protocols rather than hardcoded integrations.
*   **Windows & Embedded Compatibility:** NanoBot's WebUI handoff bug (#6831), PicoClaw's voice assistant use case, and CoPaw's Windows integration test failures (#8970) highlight platform-specific challenges as a shared pain point.
*   **Security Hardening:** NanoBot's truststore injection (#6488), ZeroClaw's curve25519-dalek vulnerability patch (#12811), and OpenClaw's credential checking fixes (#208963) demonstrate maturation toward production-ready security defaults.

## 5. Differentiation Analysis
*   **Feature Focus:** OpenClaw and Hermes Agent prioritize comprehensive orchestration (multi-agent workflows, gateway management), while NanoBot, PicoClaw, and ZeroClaw focus on specific use cases (WebUI, embedded voice, security auditing). LobsterAI bridges both with cross-platform IM/file transfer capabilities.
*   **Target Users:** OpenClaw targets self-hosted operators and enterprises requiring robust workflow automation. Hermes Agent serves similar power users but with stricter Python version compatibility concerns. NanoBot and PicoClaw cater to developers building specialized interfaces (WebUI, voice assistants). ZeroClaw appeals to security-conscious users given its rapid S0/S1 issue resolution. Moltis targets niche ASCII video synthesis users.
*   **Technical Architecture:** OpenClaw employs a complex, database-backed gateway architecture with SQLite WAL management. Hermes Agent uses a managed-worker drainage model. NanoBot utilizes a pure-frontend WebUI redesign approach. ZeroClaw implements Rust-based security enforcement. CoPaw combines TypeScript/React console interfaces with Python backend orchestration.

## 6. Community Momentum & Maturity
**Rapidly Iterating (High Velocity):** OpenClaw (500 PRs/day), ZeroClaw (50 PRs/day), Hermes Agent (50 PRs/day), and CoPaw (36 PRs/day) represent the "active development" tier, frequently merging features and fixes but often at the cost of accumulated technical debt.
**Stabilizing (Maintenance Mode):** NanoBot (10 PRs), PicoClaw (4 PRs), and Moltis (0 PRs) exhibit lower velocity, focusing on bug fixes, dependency updates, or single-issue resolution, indicating maturation or pre-release stabilization.
**Backlog Heaviness:** OpenClaw's 230 open PRs and ZeroClaw's 32 new issues suggest sustainable pace challenges, while Moltis's single voice ID expiration issue highlights how mature projects can stall on infrastructure maintenance.

## 7. Trend Signals for AI Agent Developers
*   **Infrastructure First:** The dominance of dependency bumps (NanoClaw's 15 PRs), security patches (ZeroClaw's RUSTSEC fix), and migration stabilization (OpenClaw's schema locks) indicates the industry has moved past "feature parity" into "production reliability."
*   **Provider Abstraction is Non-Negotiable:** Requests for LLMTR integration, MCP OAuth entries, and Ollama namespace control signal that users will not accept vendor lock-in; future frameworks must support seamless provider switching.
*   **Session State is the New Bottleneck:** Across OpenClaw, Hermes Agent, and CoPaw, issues centered on state management (doctor hangs, session poisoning, streaming freezes) represent the most critical user friction points. Investing in robust WAL handling, timeout resilience, and state serialization will yield the highest ROI.
*   **Platform Fragmentation Demands Care:** Windows-specific bugs (NanoBot WebUI, CoPaw PowerShell tests) and embedded use cases (PicoClaw voice) reveal that "write once, run anywhere" remains elusive; architecture decisions must explicitly account for OS and hardware constraints.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot Project Digest
**Date:** 2026-11-30
**Repository:** [github.com/HKUDS/nanobot](https://github.com/HKUDS/nanobot)

---

## 1. Today's Overview
NanoBot maintains a healthy development cadence with **10 PRs** merged or closed and **7 issues** updated in the last 24 hours. The project shows strong activity across both bug fixing and feature development. Today’s highlights include a significant WebUI session management redesign and critical security updates. The issue mix indicates ongoing refinements to MCP tool handling, Windows compatibility, and user experience polish for image and attachment handling.

---

## 2. Releases
No new releases were published today. The latest stable version remains **0.4.2** (implied by recent issue references). Users on older versions should note the security hardening in PR #6488 and the exec deny-pattern fix in PR #5653, both merged recently.

---

## 3. Project Progress
**10 PRs** were merged or closed today, representing significant forward motion:

*   **WebUI Redesign (#6761):** A pure-frontend overhaul of session management, introducing "Workspace Top Bar," "Live Pulse bar," and "Active Drawer" to support multi-project concurrent-agent runtimes.
*   **Attachment Reference Preservation (#6832):** Fixes a bug where pasted file paths lost their positional context when converted to attachments (e.g., “Keep A.png unchanged; edit B.png”).
*   **Security Hardening (#6488):** Injects a system truststore at startup to enable `httpx` and Python standard SSL connections to verify against system certificates.
*   **Exec Deny Patterns (#5653):** Enforces user-configured `tools.exec.denyPatterns` even under "Full Access" workspace permissions, fixing a prior bypass.
*   **Windows Installer Runtimes (#6836):** Updates the desktop installer to preserve application-owned bundled Python runtimes, preventing signature invalidation on macOS and runtime re-preparation on Windows.

---

## 4. Community Hot Topics
The most active discussions today center on Windows compatibility and MCP tool management:

*   **Windows WebUI Bug (#6831):** 2 comments. A critical usability issue where the WebUI browser handoff opens a "file not found" tab on Microsoft Store Python builds, despite the handoff file being written.
*   **MCP Schema Visibility (#5298):** 3 comments. An enhancement proposal to make MCP tool schemas "budget-model-visible" for large tool sets, addressing context cost concerns.
*   **Shell/SSRF Gaps (#6830):** 1 comment. Highlights discrepancies between documented security checks (shell path, deny patterns, SSRF guard) and actual behavior.

*Links:* [#6831](https://github.com/HKUDS/nanobot/issues/6831), [#5298](https://github.com/HKUDS/nanobot/issues/5298), [#6830](https://github.com/HKUDS/nanobot/issues/6830)

---

## 5. Bugs & Stability
Three bugs were reported or fixed today, all carrying stability or security implications:

*   **Attachment Position Loss (#6827/#6832):** Fixed. Pasting multiple file paths into a single message caused references to be stripped, leaving orphaned attachment texts.
*   **Windows WebUI Handoff (#6831):** Open. The browser cannot locate the handoff file on Microsoft Store Python, causing a "file not found" error on every `nanobot webui` start.
*   **Security Check Gaps (#6830):** Open. Documents weaknesses in shell path checks, plugin sandboxing, and SSRF refusal that are weaker than docs suggest.

*Severity Ranking:* Windows WebUI crash > Attachment reference loss > Security check gaps.

---

## 6. Feature Requests & Roadmap Signals
Several enhancement proposals were created today, signaling near-term roadmap direction:

*   **Lazy MCP Loading (#6834):** Proposes making MCP connections lazy—exposing configured server names at startup without connecting until first use.
*   **Inline Image Toggles/Caching (#6833):** Requests user-configurable toggles, format selection, and caching for inline image processing to alleviate CPU bottlenecks in multi-turn agentic conversations.
*   **Budget-Visible MCP Schemas (#5298):** Longer-term signal to make large MCP tool sets more context-efficient for the LLM.

*Predicted Next Version Inclusion:* The attachment fix and lazy MCP loading are the most likely candidates for the next minor release, given their proximity to merge and low regression risk.

---

## 7. User Feedback Summary
Real-world pain points identified today:

*   **Windows Users:** The Microsoft Store Python WebUI handoff bug is a blocker for desktop users.
*   **Power Users with Large Tool Sets:** Context cost and schema visibility are primary concerns for MCP-heavy deployments.
*   **Multimodal Users:** Inline image processing lacks configurability, leading to CPU throttling in long-running agent conversations.
*   **Security-Minded Users:** The recent deny-pattern and truststore fixes are appreciated, though the documented vs. actual security gap (#6830) erodes trust.

---

## 8. Backlog Watch
These items require maintainer attention:

| Priority | Type | ID | Status | Why It Matters |
| :--- | :--- | :--- | :--- | :--- |
| **High** | Bug | [#6831](https://github.com/HKUDS/nanobot/issues/6831) | Open (1 day) | Windows MS Store WebUI is broken; every launch fails visually. |
| **High** | Enhancement | [#5298](https://github.com/HKUDS/nanobot/issues/5298) | Open (83 days) | Large MCP tool sets context cost; no progress since August. |
| **Medium** | Bug | [#6830](https://github.com/HKUDS/nanobot/issues/6830) | Open (1 day) | Security docs overpromise; gaps in SSRF/shell refusal. |
| **Medium** | Enhancement | [#6834](https://github.com/HKUDS/nanobot/issues/6834) | Open (1 day) | Lazy MCP loading is a sensible performance improvement. |
| **Low** | Feature | [#6833](https://github.com/HKUDS/nanobot/issues/6833) | Open (1 day) | Image caching/toggles; good UX but not blocking. |

*Key Concern:* Issue #5298 has been open for 83 days without comment or activity, suggesting the maintainer team may need to triage or clarify the scope of MCP schema visibility work.

---
*Data sourced from GitHub API snapshot as of 2026-11-30. Analysis performed by AI analyst agent.*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

Here is the project digest for Hermes Agent as of 2026-11-30.

### 1. Today's Overview
Hermes Agent is currently in a high-velocity development state, with 50 PRs and 18 open issues updated in the last 24 hours. The project demonstrates strong maintainer activity, merging critical stability fixes and preparing for the v0.23.5 canary release. The primary focus remains on resolving session persistence bugs and gateway stability issues that have plagued the 0.22.x stable channel. User engagement is robust, with multiple feature additions landing on the same day as bug fixes, indicating a push toward a more resilient 0.23 stable release.

### 2. Releases
**Hermes Agent v0.23.5+canary.20261129T161541Z** (Released November 29, 2026)
*   **Canary Builds:** Two canary builds were released (v0.23.5+canary.20261129T161541Z and v0.23.5+canary.20261129T064533Z).
*   **Changes:** This release is a canary branch, indicating active development towards the next stable version. It includes the bug fixes and features merged in the preceding period but does not introduce major architectural shifts beyond the refactoring work seen in the PRs.

### 3. Project Progress
Significant progress was made on gateway and session management stability. The most impactful merged PR was **#159461**, which closes the bulk half of Issue #138915 by forwarding bulk session deletes to the live gateway owner, fixing a critical dashboard mutation error. Stability improvements include **#155496**, which allows profile restarts to reach adopted managed workers without aborting the drain, and **#161719**, which prevents the gateway from hanging in "draining" state when stopped during a managed-worker turn. Additionally, **#155420** resolved long-standing Python 3.11/3.12 compatibility issues where MCP modules would fail to import, fixing startup crashes for gateway workers.

### 4. Community Hot Topics
The most discussed issue is **#158644**, where the gateway hangs in `draining` forever on shutdown due to a `TypeError` in `ManagedWorker.interrupt()`. This issue has garnered significant attention as it renders the gateway unresponsive, requiring manual process killing. On the PR side, **#161720** is critical, fixing a model lock regression on named custom providers that caused every session chat turn to fail after a model answered. Another hot topic is **#161716**, which addresses Kanban worker crashes caused by refused saves, ensuring workers survive gateway stalls rather than dying.

### 5. Bugs & Stability
**High Severity:**
*   **Gateway Shutdown Hang (#158644):** The gateway gets stuck in `draining` indefinitely on shutdown, returning 503 errors. A fix PR **#161719** has been merged to address the `ManagedWorker.interrupt()` TypeError.
*   **Session Store Poisoning (#147839 & #146198):** A single 20-second worker receipt timeout can poison the session store, destroying turns and showing "No reply." PR **#147486** fixes this by resending worker saves whose owner receipt timed out.

**Medium Severity:**
*   **Model Lock Regression (#148601):** Confirmed model lock on named custom providers fails every session chat turn. PR **#161720** provides the fix.
*   **Dashboard Mutations (#138915):** 409 errors during bulk actions. PR **#159461** addresses the backend logic.

### 6. Feature Requests & Roadmap Signals
Feature requests center on workspace flexibility and tooling. **Issue #161722** proposes allowing multiple projects to share the same workspace directory, decoupling project membership from the primary path—a highly requested capability for monorepo or multi-submodule users. In the PRs, **#152168** introduced a redesigned agent workspace with a classic recovery toggle, signaling a UI overhaul for the desktop client. The addition of new MCP plugins (e.g., **#161723: Shruwd**) indicates an expanding ecosystem integration roadmap.

### 7. User Feedback Summary
Users are reporting significant friction with gateway lifecycle management. The most pervasive pain point is the "draining" state bug (#158644), where shutdowns are non-graceful and leave the service unavailable. Session persistence is another major frustration; users describe how a single timeout (#147839) can cascade into total turn failure. There is also consistent dissatisfaction regarding Python version compatibility, specifically the `| None` syntax errors on Python 3.11/3.12 (#160188), which previously blocked gateway startup entirely.

### 8. Backlog Watch
*   **Issue #138915 (Dashboard mutations 409):** While PR #159461 addresses the bulk action side, the underlying `_mutate_session_request` logic in `web_server_sessions.py` and `web_routers/sessions.py` still requires attention to fully resolve the 409 conflicts when a gateway owns `state.db`.
*   **Issue #158644 (Gateway drain hang):** Despite the merge of #161719, the root cause of the `TypeError` in `request_hard_interrupt` may still be under investigation for edge cases.
*   **PR #161716 (Kanban worker survival):** This was recently merged, but watchlists should monitor if similar race conditions exist in other worker save flows.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

Here is the PicoClaw project digest for 2026-11-30.

### 1. Today's Overview
The PicoClaw project exhibited moderate activity today, with four Pull Requests merged or closed and two new Issues opened. The repository remains in an active development state, evidenced by the recent merging of a multi-agent collaboration framework and several bug fixes related to WebSocket authentication and credential management. However, the project currently lacks a stable release, with the latest activity centering on internal infrastructure and provider compatibility rather than major user-facing features. The open issue queue reflects a focus on expanding LLM provider options and refining tool-calling behaviors for specialized hardware deployments.

### 2. Releases
No new releases were published today. The project continues its development cycle towards version 0.4.0 (or subsequent), with no tagged versions available in the latest update cycle.

### 3. Project Progress
Four Pull Requests were merged or closed today, representing significant backend and stability improvements:
*   **PR #1555**: A meta-merge consolidating fixes from PRs #1390, #1389, #1383, and #1381.
*   **PR #2363**: A bug fix standardizing WebSocket authentication and header casing, improving connectivity stability.
*   **PR #1542**: A meta-merge integrating fixes for SpawnStatusTool, Skills helpers, Repo skill examples, Credential encryption, and Passphrase/gateway functionality.
*   **PR #423** (WIP): Although marked as Work in Progress, this PR was updated today. It advances the base multi-agent collaboration framework, introducing a shared context pool, agent handoff mechanisms, and discovery tools, building upon the provider protocol refactor.

### 4. Community Hot Topics
The two open issues generated the most community discussion today:
*   **#3470 [Feature] Add LLMTR as an OpenAI-compatible provider**: This issue requests the integration of LLMTR (https://llmtr.com) as a built-in provider in the model catalog. With 2 comments, users are exploring the feasibility of a "one-key" solution to access models through LLMTR’s OpenAI-compatible gateway. This highlights a strong user demand for simplified integration with third-party LLM routing services.
*   **#3481 [Feature] Allow exact-name calls to deferred MCP tools**: This issue addresses a specific use case for voice assistants, where deferred MCP tools (kept out of unrelated requests) are triggered by the model using the exact tool name (e.g., `mcp_sharp_tv_...`). With 1 comment, it underscores PicoClaw’s adoption in embedded/voice contexts and the need for precise tool routing.

### 5. Bugs & Stability
No critical bugs or crashes were reported in the 24-hour window. The stability focus today was on infrastructure:
*   **PR #2363** resolved WebSocket authentication issues and standardized header casing, directly addressing connectivity regressions.
*   **PR #1542** merged fixes for credential encryption and passphrase/gateway management, strengthening the security posture of the agent runtime.

### 6. Feature Requests & Roadmap Signals
The feature requests opened today provide clear signals about the project's roadmap direction:
*   **LLM Provider Expansion**: The request for LLMTR integration (#3470) suggests the roadmap is leaning towards multi-provider compatibility and abstraction layers, allowing users to switch between OpenAI and compatible third-party gateways effortlessly.
*   **MCP Tool Precision**: The deferred MCP tool issue (#3481) signals that the roadmap must accommodate "quiet" or "context-aware" tool execution, which is vital for voice AI and offline scenarios where unintended tool calls are disruptive.

### 7. User Feedback Summary
User feedback today reveals a project being used in two distinct but demanding contexts:
*   **General LLM Orchestration**: Users are seeking easier ways to aggregate models from different providers (evidenced by the LLMTR request), indicating a need for a more unified model management interface.
*   **Embedded/Voz AI**: The deferred MCP tool issue highlights that PicoClaw is actively used to power voice assistants on constrained hardware (e.g., old Android phones). Users in this segment prioritize stability, precise tool control, and low-latency performance over flashy features.

### 8. Backlog Watch
Several items require maintainer triage or review:
*   **PR #423 (WIP)**: This multi-agent collaboration framework has been in development since February 2026. While updated recently, its "WIP" status suggests it may need a maintainer review to determine if it is ready for merging or if the scope needs adjustment.
*   **Issue #3481**: Opened very recently (2026-11-29), this issue requires quick validation to confirm the exact-name call behavior for deferred tools, as it impacts the core functionality of voice-based deployments.
*   **Issue #3470**: While open since November 14th, the lack of a built-in provider for LLMTR means maintainers should assess the complexity of adding this to the model catalog to prevent the issue from stagnating.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw Project Digest
**Date:** 2026-11-30

## 1. Today's Overview
NanoClaw experienced a high-volume maintenance day with **15 new Pull Requests (PRs)** merged or updated in the last 24 hours, while **0 Issues** were reported. The project is currently in a state of active dependency and workflow maintenance. All activity is driven by automated bots (Dependabot and the nanoclaw-image-refresh bot) and targeted bug fixes from contributors. Notably, no new major releases were published today. The repository remains healthy with a steady stream of dependency updates and minor bug fixes, though the lack of new Issues suggests either a stable period or potential backlog in user reporting.

## 2. Releases
**No new releases were published today.**

The latest activity consists entirely of dependency bumps and image patches. There are no release notes to detail for a new version.

## 3. Project Progress
Today’s progress was defined by **15 PR updates**, the majority of which are automated dependency updates. Key advancements include:

*   **Dependency Modernization:** Major version bumps for core tooling, including `eslint` (9.39.4 -> 10.15.0), `@types/better-sqlite3` (7.6.13 -> 9.6.0), and `@anthropic-ai/sdk` (1.7.0 -> 1.8.0).
*   **Agent Runner Fixes:** Two critical fixes were merged for the agent-runner area: PR #4054 resolved an issue where `send_card` would fail in sessions with no attached chat, and PR #4588 fixed the CLI argument parser to correctly handle `--name=value` formats.
*   **Infrastructure Hardening:** The `agent-images` bot refreshed hardened container images for the `v2026.11.0` release, updating SHA256 hashes to ensure integrity.

## 4. Community Hot Topics
The most active discussion today centers on **infrastructure and dependency hygiene**.

*   **Hardened Image Updates (PRs #4592, #4591, #4590):** These three PRs are the most visible activity, updating the container images for the `v2026.11.0` release. They reflect the project's focus on security and reproducibility.
*   **Tooling Updates (PRs #4599, #4598, #4597):** Dependabot bumps for `eslint`, `@types/better-sqlite3`, and `vitest` indicate a focus on maintaining a modern, secure development environment.
*   **Underlying Need:** The community appears to be relying on automated bots to keep the stack current, with minimal manual issue triage occurring (0 new issues).

## 5. Bugs & Stability
**No new bugs or crashes were reported today.** All 15 PRs updated today are either dependency bumps or bug fixes.

*   **Critical Fixes Merged:**
    *   **PR #4054:** Fixed `send_card` functionality for sessions with no chat, preventing silent failures in scheduled tasks.
    *   **PR #4588:** Fixed the CLI parser to recognize `--name=value` syntax, resolving a usability bug in the `ncl` command.
*   **Pending Stability:** While no crashes were reported, the high volume of dependency updates (especially major version bumps like `eslint` 10) warrants monitoring for compatibility regressions in downstream user projects.

## 6. Feature Requests & Roadmap Signals
No feature requests or roadmap signals were identified in the data today. The PR list is exclusively composed of dependency updates, bug fixes, and image refreshes. There are no user-contributed feature PRs or enhancement proposals merged or opened today, suggesting the project is currently in a stabilization or maintenance phase rather than active feature development.

## 7. User Feedback Summary
User feedback, as reflected in the PR activity, indicates a focus on **reliability and developer experience**.

*   **Positive Signals:** The merge of PR #4054 likely improves the robustness of agent interactions in edge cases (scheduled tasks), addressing a common pain point in AI agent frameworks.
*   **Pain Points:** The sheer volume of Dependabot PRs (15 in 24h) may create "notification fatigue" for maintainers, though it ensures the project stays current with security patches. The transition to `eslint` 10 is a significant change that may require user configuration updates.

## 8. Backlog Watch
Several PRs opened today have been pending maintenance and require attention:

*   **#4599 / #4598 / #4597:** Dependabot bumps for `eslint`, `@types/better-sqlite3`, and `vitest`. These are standard updates but require maintainer review to ensure type compatibility and test suite stability.
*   **#4596 / #4594:** Updates for `@anthropic-ai/sdk` and `@anthropic-ai/claude-agent-sdk`. These are critical for agent functionality and should be reviewed for breaking changes in the new SDK versions.
*   **#4593:** Node version bump in the container. This is a security update and should be prioritized.
*   **#4589:** A bug fix regarding `setup/container.ts` awaiting `reconcileDerivedImages()`. This fix prevents false logging errors and should be merged to maintain CI stability.

**Data Source:** GitHub API analysis of `nanocoai/nanoclaw` as of 2026-11-30.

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
**Date:** 2026-11-30
**Project:** LobsterAI (netease-youdao/LobsterAI)

---

## 1. Today's Overview
LobsterAI concluded a high-velocity development day on 2026-11-30, merging **8 Pull Requests** and addressing **1 open Issue**. The project demonstrates strong maintenance activity, with the majority of closed PRs focusing on stabilizing core IM (Instant Messaging) functionality across five platforms (QQ, Enterprise WeChat, POPO, Telegram, Discord) and refining the Main Agent skill interface. A single open Issue (#3044) regarding potential account bans in the DSH workbench remains under discussion, indicating ongoing user concern regarding platform policy compliance. Overall, the repository health is positive, with significant progress in cross-platform file transfer reliability and agent capability clarity.

*GitHub Repository: [netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)*

---

## 2. Releases
No new releases were published today. The latest activity consists of cherry-picked bug fixes and features onto the `release/2026.11.30` branch. Users should expect the next stable release to incorporate the batch of fixes merged today, particularly those addressing file transfer and agent skill clarity.

---

## 3. Project Progress
Eight PRs were merged/closed today, representing a focused push on IM stability and agent UX:

*   **Cross-Platform File Transfers (#3250):** The most significant merge, restoring native file transfers across QQ, Enterprise WeChat, POPO, Telegram, and Discord. Key improvements include chunked uploads for Enterprise WeChat, Chinese filename decoding, and SHA-256 integrity verification. This resolves a major pain point for users relying on LobsterAI for file sharing.
*   **Agent Skill Clarity (#3245, #3248):** Updates to the Main Agent settings page to clarify that the agent automatically inherits globally enabled skills and MCP connectors, replacing the previous static "All global" label. A "Manage Skills" shortcut was also added.
*   **Feature Restoration (#3249, #3246):** Restoration of Feishu (Lark) streaming feedback, WeChat multi-account support, and general IM file receiving capabilities, aligning the codebase with the previous OpenClaw baseline.
*   **DSH Context Window (#3244):** Improvements to the context window alignment and overflow compaction recovery within the DSH (Data Science Hub) workspace, ensuring model context changes take effect consistently.

---

## 4. Community Hot Topics
The most discussed item today is **Issue #3044** ("龙虾客户端--实验功能---dsh工作台---会封号？").

*   **Link:** [Issue #3044](https://github.com/netease-youdao/LobsterAI/issues/3044)
*   **Status:** Open, created 2026-11-11, updated 2026-11-30.
*   **Analysis:** This issue has accumulated 2 comments and views involving screenshots of the DSH (Dragon Cradle/Workbench) interface. The user is concerned about account suspension risks when using experimental features. This highlights a critical barrier to adoption for the DSH experimental features, as users are hesitant to use tools that might violate platform Terms of Service or result in bans. Maintainers may need to provide clearer disclaimers or policy guidance within the UI.

The most active PRs are the batch of closures from 2026-11-30, specifically #3250 (File transfers) and #3246 (Feature restoration), which received immediate attention due to their impact on core functionality.

---

## 5. Bugs & Stability
Today’s activity was dominated by **bug fixes and stability improvements**, with no critical crashes reported in the 24-hour window.

*   **Ranking by Severity:**
    1.  **File Transfer Failures (#3250):** The inability to send files across major platforms was a significant blocker. The merged PR fixes this with 20/20 verification success.
    2.  **Agent Interface Confusion (#3245, #3248):** The unclear "Capabilities & Tools" row in settings could lead to user misconfiguration. The fix clarifies agent inheritance.
    3.  **Feature Regression (#3249, #3246):** Restoration of Feishu streaming and WeChat multi-account support. While not "bugs" in the traditional sense, these were regressions from previous versions that were resolved today.

*   **Fix Status:** All bugs reported in the active PRs have corresponding merged PRs, indicating a "fix-forward" day where stability is being rapidly improved.

---

## 6. Feature Requests & Roadmap Signals
While no new feature requests were formally opened today (PRs were mostly bug fixes/restorations), several roadmap signals are evident from the merged code:

*   **MCP (Model Context Protocol) Integration:** PR #2875 (opened Oct 15, updated Nov 29) added "Lynxce Omni AI" as a one-click MCP OAuth entry. This signals a roadmap direction toward aggregating diverse AI providers via a standardized protocol.
*   **DSH Experimental Features:** The ongoing activity around the DSH workbench (Issue #3044) suggests this "experimental feature" area is a focus, though risk perception needs addressing.
*   **Agent Usability:** The focus on clarifying "Global Skills" indicates a push to make the Main Agent more accessible to non-technical users who might be overwhelmed by MCP connectors and skill management.

**Predicted Next Version Focus:** Based on today's merges, the next release will likely emphasize **cross-platform reliability** (file transfers) and **agent transparency** (skill management), with continued iterations on the DSH workspace.

---

## 7. User Feedback Summary
User feedback today reflects two primary sentiments:

*   **Satisfaction:** Users are benefiting from the restored file transfer capabilities and the improved agent skill interface. The technical fixes to Telegram, Discord, and other channels are likely met with positive reception from power users.
*   **Dissatisfaction/Concern:** The single open Issue (#3044) regarding account bans represents a significant dissatisfaction risk. If users perceive the "experimental features" as risky, they may disable them or avoid updating the software. There is a clear need for the project to manage the "experimental" label carefully to avoid user backlash.

**Pain Points:**
*   Fear of account suspension when using DSH experimental features.
*   Confusion regarding which skills the Main Agent actually uses (now addressed via PRs).

---

## 8. Backlog Watch
The following items require maintainer attention to prevent stagnation:

*   **Issue #3044 (Ban Risk):** This is the most critical backlog item. With 2 comments and views spanning nearly 20 days (created Nov 11), it requires a maintainer response to assuage user fears or clarify the status of the DSH experimental features. *Link: [#3044](https://github.com/netease-youdao/LobsterAI/issues/3044)*
*   **PR #2874 (Remote MCP OAuth sign-in):** This PR is a dependency for #2875 (Lynxce Omni AI entry). While #2875 was updated recently, the parent PR #2874 may need review or merging to fully enable the new marketplace feature. *Link: [#2874](https://github.com/netease-youdao/LobsterAI/pull/2874)* (Implicit dependency).

**Maintainer Priority:** Address the user ban concern in #3044 to maintain community trust, and ensure the MCP OAuth pipeline (#2874/#2875) is finalized to unlock the new AI provider integrations.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis Project Digest
**Date:** 2026-11-30

## 1. Today's Overview
The Moltis project experienced minimal activity on 2026-11-30, with only a single issue updated in the last 24 hours. The repository maintained its current state with zero new pull requests merged or closed, and no new releases published. The sole activity stemmed from Issue #1331, which remains open and active, suggesting the project is in a maintenance or stabilization phase rather than active development. This low velocity indicates a healthy, mature project focused on addressing specific concerns rather than broad feature expansion.

## 2. Releases
No new releases were published on 2026-11-30. The project continues running on its latest stable release, with no version updates tagged during this reporting period. The absence of new releases aligns with the limited development activity observed today.

## 3. Project Progress
No pull requests were merged or closed on 2026-11-30, resulting in zero feature advancements or bug fixes deployed today. The project's progress metrics show a complete standstill in the merge pipeline, with all development activity funneling into issue resolution rather than new contributions. This pattern suggests maintainers are in a review or triage mode, processing existing work rather than shipping new code.

## 4. Community Hot Topics
The community hot topic is Issue #1331, titled "[OPEN] 19 ElevenLabs default voice IDs in ascii-video inputs.md expire December 31, 2026." Created and last updated on 2026-11-29 by author bilbop1, this issue currently has zero comments and zero upvotes. The issue highlights that 19 ElevenLabs default voice IDs are embedded in the `VOICE_POOL` within `crates/skills/src/assets/creative/ascii-video/references/inputs.md` (lines 339 to 358). As the title notes, these IDs expire on December 31, 2026—just one day after this digest's date. The underlying need revolves around API key/voice ID maintenance, as ElevenLabs periodically updates or rotates their default voice identifiers. Without intervention, users relying on these defaults will encounter broken voice synthesis functionality at year-end.

*Link:* [moltis-org/moltis Issue #1331](https://github.com/moltis-org/moltis/issues/1331)

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported on 2026-11-30. The stability picture remains unchanged from previous days, with the only active item being the aforementioned voice ID expiration issue. This stability issue, while not a traditional "bug," represents a functional regression risk for users of the ASCII video skill who depend on ElevenLabs voice synthesis. No fix PRs exist currently, as the issue was only recently created and requires maintainer attention to update the voice IDs before the expiration date.

## 6. Feature Requests & Roadmap Signals
No new feature requests or roadmap signals emerged today. The project appears to be in a maintenance cycle, with the community focus entirely on the voice ID expiration problem rather than proposing new capabilities. Given the project's current trajectory, it's likely that any future releases will prioritize fixing the ElevenLabs integration over introducing new features, as maintaining API compatibility takes precedence.

## 7. User Feedback Summary
User feedback today centers on the impending ElevenLabs voice ID expiration. Users of the ASCII video skill will likely experience degraded or non-functional voice synthesis when the current default IDs become invalid on December 31, 2026. The pain point involves reliance on third-party API defaults that require periodic updating—a common challenge in AI assistant integrations. Satisfaction levels are currently neutral to positive, as the project functions normally until the expiration date, but dissatisfaction will rise sharply if the issue remains unaddressed as 2026 draws to a close.

## 8. Backlog Watch
**Long-unanswered Issue:** Issue #1331 (created 2026-11-29) requires immediate maintainer attention due to the imminent December 31, 2026 expiration of the 19 ElevenLabs default voice IDs. This is the most critical backlog item, as it directly impacts user functionality.

**Open PRs:** Zero pull requests are currently open, indicating no pending code contributions awaiting maintainer review.

**Critical Attention Needed:** The maintainer team should prioritize updating the voice IDs in `crates/skills/src/assets/creative/ascii-video/references/inputs.md` to ensure continuity of the ASCII video skill's voice synthesis functionality beyond year-end 2026.

*Link to Issue #1331:* [moltis-org/moltis Issue #1331](https://github.com/moltis-org/moltis/issues/1331)

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

Here is the CoPaw project digest for 2026-11-30.

### 1. Today's Overview
As of 2026-11-30, the CoPaw project (QwenPaw) shows healthy but intense development activity. The last 24 hours saw 23 issue updates and 36 PR updates, indicating a push toward stabilizing the v2.3.1 release cycle and addressing critical infrastructure bugs. With no new releases published today, the focus remains on merging bug fixes and stabilizing the main branch ahead of the next incremental version. The high volume of activity suggests the team is actively resolving the backlog of user-reported issues, particularly in the Console and provider integration areas.

### 2. Releases
**No new releases were published today.**
The latest version remains `v2.3.0.post1`. The team is currently merging a series of targeted bug fix PRs (e.g., #8985 for release 2.0.8) to stabilize the platform before a broader version bump.

### 3. Project Progress
Significant progress was made in stabilizing the Console and infrastructure this week. Key merges include:
*   **Console Usability:** PR #8986 successfully fixes the keyboard scrolling issue (#8844), making the chat messages focusable via Tab and adding visible focus outlines.
*   **Markdown Rendering:** PR #8961 addresses the single-tilde strikethrough bug (#8948), ensuring numeric ranges like `600~1500 t/s` are not incorrectly parsed as deletion delimiters.
*   **QQ Plugin Stability:** PR #8963 fixes the QQ channel reconnect supervisor that was exiting permanently after websocket cleanup errors (#8962).
*   **Cron API:** PR #8965 resolves the 500 Internal Server Error on Cron endpoints by fixing the default workspace resolution (#8960).

### 4. Community Hot Topics
The most active discussions today center on long-standing stability and UI bugs:
*   **#8977 (Console freezes during streaming):** 2 comments. Users report the UI freezes for tens of seconds during streaming, scaling with the number of accumulated chats. This points to a performance regression in the `@agentscope-ai/chat` library's alias recomputation.
*   **#8956 (Creator App Tests regression):** 4 comments. A shared recovery budget introduced in a recent merge is causing the test suite to turn red, specifically mishandling retry budgets when exceptions change identity.
*   **#8981 (MCP Driver namespace collision):** 1 comment (filed today). A critical bug where duplicate `display_name` values in MCP Drivers silently overwrite tools, with warnings failing to appear in the main log.

### 5. Bugs & Stability
Several critical stability bugs were addressed or reported today:
*   **Fixed:** PR #8982 fixes the "Publish Plugin" button on Desktop (Tauri) that was hanging silently due to an unmigrated `openExternalLink` call (#8978).
*   **High Severity:** #8970 highlights a Windows integration test issue where POSIX commands (`printf`, `true`) are used for successful outcomes, failing on actual PowerShell subprocesses.
*   **High Severity:** #8960 reports Cron API endpoints returning 500 errors due to a typo referencing a non-existent `_workspaces` attribute.
*   **Medium Severity:** #8972 and #8973 concern governance checks being skipped for `run_tool_batch`, MCP tools, and sandboxed file tools, potentially allowing unsafe operations to bypass security rules.

### 6. Feature Requests & Roadmap Signals
Feature requests continue to focus on integration and editor improvements:
*   **#8947 (WebRouter as web_search provider):** Requests adding WebRouter as a fourth `web_search` provider alongside Tavily, AnySearch, and Firecrawl.
*   **#8938 (Composer Rich Editor):** A question regarding whether the Composer will migrate from a `<textarea>` to a rich editor like Lexical, indicating demand for a more modern authoring experience.

### 7. User Feedback Summary
Real user pain points today revolve around **Console usability on Desktop** and **Cross-platform consistency**:
*   **Usability:** The inability to scroll chat history with arrow keys (#8844) and the UI freezing during streaming (#8977) are recurring frustrations for power users with long conversation histories.
*   **Platform Specifics:** Users on Windows report hardcoded Chinese date formats in chat anchors (#8967) and truncated pasted image attachments, while macOS users face non-functional external link buttons (#8978).
*   **Tool Governance:** There is dissatisfaction that certain tool calls (like `run_tool_batch`) bypass governance checks, creating security gaps for users relying on strict mode.

### 8. Backlog Watch
These long-standing or critical issues require maintainer attention:
*   **#8954 (Subagent Toolkit Leak):** A bug where spawning a subagent from a Code Mode session leaks the parent's `_execution_toolkit`, causing `run_code` to fail with `ToolNotFoundError`. This has been open since 2026-11-27.
*   **#8968 (Windows ACP stdin-close Hang):** An integration test that hangs permanently during `pytest` on Windows, stalling the contributor test suite since 2026-11-28.
*   **#8987 (Installation Script Hang):** A newly reported issue (2026-11-30) where the one-line installation script hangs silently during PyPI mirror connectivity checks, blocking new user onboarding.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

### ZeroClaw Project Digest - 2026-11-30

**Today's Overview**
ZeroClaw shows extremely high daily activity with 32 issues and 50 PRs updated in the last 24 hours. The project is in a state of rapid iteration ahead of the v1.0.0 release, with 30 open issues and a merged PR count of 6 over the last day. Activity is heavily concentrated on runtime, security, and web dashboard stability, reflecting a mature open-source project balancing feature development with critical bug fixes.

**Releases**
No new releases were published today. The latest open tracker issue (#12712) outlines the roadmap to v1.0.0, indicating the project is in a pre-release stabilization phase. Development focus appears to be on merging a significant backlog of features and fixes rather than tagging a new version today.

**Project Progress**
Six PRs were merged or closed in the last 24 hours. Highlights include PR #12811, which patches a security advisory (`RUSTSEC-2026-0620`) in the `curve25519-dalek` dependency, and PR #12809, which enforces risk profile approvals on unattended agent runs—a critical fix for the security concerns raised in Issue #10968. Other merged work includes UI hardening for zerocode (PR #12798) and gateway admin security enhancements (PR #12792).

**Community Hot Topics**
The most discussed issue is #12666, regarding the `delegate` tool accepting unknown arguments silently. With 7 comments, it highlights a schema validation bug in the tools system. Closely following is Issue #10968, a high-priority S0 security risk where unattended agent turns run without an ApprovalManager. On the PR side, #12814 and #12809 are the most active, focusing on channel reply-intent accounting and approval enforcement respectively.

**Bugs & Stability**
Today saw 32 new or updated issues, with several S0/S1 security and stability risks. Issue #12477 reports that `cost.enforcement.mode` is ignored, causing budget overruns to always stop turns rather than warning. Issue #12002 reveals a memory autosave collision where multiple agents overwrite the `"user_msg"` key. A critical latent bug, #10968, concerns agent runs executing without approvals, which has a corresponding fix PR (#12809) merged today. Severity ranges from S0 (data loss/security) to S3 (minor UI issues).

**Feature Requests & Roadmap Signals**
Feature development is active, with PRs #12578 and #12579 adding Qwen MP4 video support, and #12776 introducing a feature-flagged macOS `computer_use` tool. The roadmap tracker (#12712) signals a clear path to v1.0.0, likely focusing on stabilizing the runtime, enhancing security approvals, and refining the dashboard. The retirement of legacy hardware tools (Issues #12662, #12686) suggests a cleanup phase preceding the major release.

**User Feedback Summary**
Users are actively reporting pain points around the delegate tool's argument handling, memory key collisions, and dashboard cost bar scaling. There is a strong demand for better cron job management (Issue #9770) and preserving Docker workspace roots (Issue #9914). Security remains a top concern, with multiple issues regarding OAuth token handling and approval management. The community appears engaged, with many issues recently updated (all within the last few days), indicating ongoing dialogue between maintainers and users.

**Backlog Watch**
Several long-standing issues remain open and warrant maintainer attention. Issue #9644, tracking the retirement of the Lucid memory backend since August, still has high risk and is in progress. Issue #10391, a large fix for the `delegate` tool's workspace and policy bounds, is open and merged to master but may need finalization. Additionally, Issue #12712 (Roadmap to v1.0.0) and the numerous "Retire unreachable tools" issues (#12662, #12686) indicate a need to prune the codebase before the v1.0.0 launch.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*