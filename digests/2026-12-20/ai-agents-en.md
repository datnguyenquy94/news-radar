# OpenClaw Ecosystem Digest 2026-12-20

> Issues: 161 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-20 04:38 UTC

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

**OpenClaw Project Digest – 2026-12-20**

### 1. Today's Overview
OpenClaw remains in an active development phase with a robust release cycle. The project saw 161 issues and 500 PRs updated in the last 24 hours, indicating extremely high maintainer velocity. While the issue count is substantial, the ratio of closed to open issues (71 closed vs. 90 open) suggests steady progress in resolving legacy items. The volume of merged PRs (243) alongside 257 open PRs demonstrates a healthy contribution pipeline, though the large number of open issues (161) highlights ongoing stability challenges typical of a fast-moving AI infrastructure project.

### 2. Releases
Two new releases were published:
*   **v2026.12.18-beta.2**: Highlights the integration of Google's Gemini Helium model (`google/gemini-helium`), allowing operators to select thinking levels from `minimal` through `xhigh` via a Google API key or AI Ultra plan. It also adds recognition for NemoChonk Nano and Flash previews with their Mistral 5 naming convention.
*   **v2026.12.16**: A stable release containing 288 commits and 239 pull requests from 66 contributors. This release focuses on consolidating prior beta features and performance stabilizations.

### 3. Project Progress
In the last 24 hours, 243 PRs were merged or closed. Key advancements include:
*   **Gateway & CLI Stability**: Several PRs addressed update crashes and configuration failures. Notably, PR #228550 fixes Gateway restarts waiting five minutes on queued cron results, and PR #228485 adds database compatibility progress visibility during `openclaw update`.
*   **Active Memory & Agents**: PR #228555 speeds up Active Memory replies when no memories have triggers, significantly reducing latency in workspaces with many untagged notes. PR #228382 enables recording Gemini audio and dictating on text-only models.
*   **Sandbox & Documentation**: PR #228494 fixes the issue where sandboxed agents with `tools.fs.workspaceOnly: true` could not read installed docs, and PR #228484 implements name linking for chats based on the first reply content.

### 4. Community Hot Topics
*   **Issue #228483** (7 comments): Agents with `tools.fs.workspaceOnly: true` are directed to read local docs at a path their read tool refuses. This "docs first" system prompt contradiction creates immediate UX friction for unsandboxed agents.
*   **Issue #228500** (5 comments): Similar to #228483, sandboxed agents with `read` permissions cannot access installed documentation, breaking the primary discovery mechanism.
*   **PR #228557** (0 comments, high impact): A performance optimization switching six hot `transcript_events` byte-size readers from slow SQL functions to header-based readers, directly addressing the "Large-session context reads" performance bottleneck seen in Issue #185111.
*   **PR #228531** (0 comments): A maintainer-awaited feature to connect Android apps to Gateways requiring browser sign-in, bridging a platform gap.

### 5. Bugs & Stability
The bug landscape is dominated by configuration and sandboxing issues:
*   **Critical Crashes**: Issue #211588 (14 comments) reports plugin registry loads during agent runs copy and hash every package and dependency on the Gateway main thread, causing 2.5–11.7 second stalls.
*   **Session State & Memory**: Issue #196505 (15 comments) describes memory index aborts with "worker task capacity reached" for large corpora, failing to retry.
*   **Update Failures**: Issue #216984 (4 comments) details a trial rollback from 2026.12.3 to 2026.12.6 failing with "SQLite read-only worker file is not a database".
*   **Fix Correlation**: Several high-comment bugs have corresponding PRs ready for maintainer review (e.g., #228297 for Gateway home isolation during updates), though many remain in "ready for maintainer look" status.

### 6. Feature Requests & Roadmap Signals
*   **Gemini Integration**: The latest beta release (v2026.12.18-beta.2) signals a push toward multi-provider flexibility, specifically Google's Gemini models with granular thinking level controls.
*   **Subagent & Voice Workflows**: Issue #218558 reports subagents spawning from incognito sessions failing at "Chat session storage admission ended." Issue #197089 requests configurable wake policies for subagent batches (quorum, settle window).
*   **Android Integration**: PR #228538 and #228531 focus on improving the Android app experience, specifically confirming Voice Wake commands and enabling sign-in for browser-restricted Gateways.

### 7. User Feedback Summary
Users are reporting significant friction around **update reliability** and **sandbox documentation access**. The most vocal dissatisfaction stems from the "update error: Managed by OpenClaw.app" message on Macs and the failure of `openclaw update` verification phases on Windows. Conversely, there is strong appreciation for the new Gemini Helium features and performance optimizations targeting transcript reading speeds. The sheer volume of "diamond lobster" rated issues suggests a user base experiencing frequent, impactful, but often non-crashing behavioral bugs.

### 8. Backlog Watch
*   **Issue #228483 / #228500**: Both opened today (2026-12-20) and already have 5+ comments. These are critical for anyone using sandboxed agents with `read` permissions, as the system prompt actively misleads them about doc accessibility.
*   **Issue #228273**: Open since 2026-12-19, this bug causes `config set/unset` and `config.patch` to fail when removing items from nested arrays while the Gateway is running, blocking routine configuration changes.
*   **PR #218594**: Open since 2026-12-11, this feature lets agents ask users to sign in on their current tab when hitting a sign-in wall, building on the Browser panel work. It is marked "ready for maintainer look" but lacks a merge date.
*   **Issue #185111**: A long-standing performance bug (created 2026-10-26, 34 comments) regarding large-session context reads scanning full transcripts before applying model limits. While PR #228557 offers a technical fix, the issue remains open, indicating the fix may not be merged or fully tested yet.

---

## Cross-Ecosystem Comparison

### 1. Ecosystem Overview
The 2026-12-20 snapshot reveals a maturing yet diverse personal AI assistant and agent ecosystem. While core infrastructure projects like **OpenClaw** exhibit extreme maintainer velocity and high issue volumes typical of fast-moving AI infrastructure, other projects vary from the dormant **PicoClaw** to the rapidly iterating **Moltis**. The landscape is currently split between projects focused on "agent governance" (policy, hooks, security) and those optimizing "runtime stability" (token management, provider integration). A clear trend toward multi-provider flexibility (Gemini, DeepSeek, LLMTR) and sandboxing/security hardening dominates the feature requests, indicating that the industry is moving from "agent capability" toward "agent controllability and reliability."

### 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Releases (24h) | Health Score* |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 161 | 500 | 2 (beta & stable) | **Critical** (High velocity, high friction) |
| **NanoBot** | 27 | 34 | 0 | **Active** (Focused on governance & UI) |
| **Hermes Agent** | ~10 | 8 | 1 (canary) | **Maintenance** (Bug squashing phase) |
| **PicoClaw** | 0 | 0 (merged #3485 on 12/19) | 0 | **Stable** (Inactive/Quiet) |
| **NanoClaw** | 0 | 4 (3 open) | 0 | **Productive** (Auth & Tooling focus) |
| **LobsterAI** | 0 | 1 (open) | 0 | **Stable** (Maintenance lull) |
| **Moltis** | 0 | 28 | 0 | **Rapid** (Sprint to v2 finish) |
| **CoPaw** | 10 | 17 | 0 | **Active** (Context & Install bugs) |
| **ZeroClaw** | 3 | 10 | 0 | **Active** (Provider & Runtime focus) |
| **ZeptoClaw** | 0 | 0 | 0 | **Dormant** |

*\*Health Score is a qualitative assessment based on issue/PR velocity, release cadence, and open risk items.*

### 3. OpenClaw's Position
**Advantages vs Peers:** OpenClaw is the undeniable "core reference" of the ecosystem, distinguished by its massive maintainer velocity (500 PRs/24h) and robust, if chaotic, release cycle. Its technical approach is the most comprehensive, acting as a full-stack AI infrastructure hub rather than a niche assistant. It supports the widest array of models (Gemini Helium, NemoChonk) and offers the deepest sandbox and CLI customization.

**Technical Approach Differences:** While peers like **NanoClaw** or **ZeroClaw** focus on specific integration points (GitHub App auth, Matrix threading) or provider diversification, OpenClaw functions as an extensible OS for AI agents. It prioritizes "gateway" architecture and active memory management, positioning itself as the platform upon which other specialized agents (like those in NanoBot or Hermes) might build or integrate.

**Community Size Comparison:** OpenClaw has by far the largest community and issue pool (161 new issues in 24h), indicating a broad user base. However, this size correlates with "diamond lobster" friction—users report significant update reliability and sandbox documentation access bugs. Smaller projects like **PicoClaw** or **LobsterAI** have minimal activity, suggesting either a very niche user base or a maturation/stabilization phase.

### 4. Shared Technical Focus Areas
Several critical requirements are emerging across the ecosystem:
*   **Sandbox & Documentation Access:** A cross-project friction point. **OpenClaw** (Issues #228483, #228500), **NanoBot** (Issue #7356/7374), and **LobsterAI** (PR #1181) all address the contradiction where system prompts mislead agents about doc accessibility or session visibility.
*   **Provider & Model Flexibility:** Multi-provider support is a universal goal. **OpenClaw** recently integrated Gemini Helium; **NanoBot** refined DeepSeek; **ZeroClaw** is integrating LLMTR and DeepSeek Web Search; **Hermes Agent** is refining provider safety.
*   **Agent Governance & Policy:** Fine-grained control is the highest priority feature request. **NanoBot** requests `AgentHook` denial capabilities; **ZeroClaw** focuses on scoped credential management (#12373); **OpenClaw** deals with workspace isolation and config stability.

### 5. Differentiation Analysis
*   **Feature Focus:** The ecosystem divides into "Capability" vs. "Control." **Moltis** and **ZeroClaw** push virtualization and provider unification. **NanoBot** and **CoPaw** focus on UI polish and token management. **OpenClaw** and **Hermes Agent** bridge both, focusing on the agent "runtime" experience.
*   **Target Users:** **OpenClaw** and **ZeroClaw** target self-hosters and power users requiring deep customization and provider control. **NanoBot**, **CoPaw**, and **Hermes Agent** target end-users or developers seeking turnkey assistants with moderate customization. **PicoClaw** and **LobsterAI** appear to serve very specific, low-traffic niches or are in maintenance mode.
*   **Technical Architecture:** 
    *   **OpenClaw** uses a Gateway/CLI architecture with heavy database interactions.
    *   **NanoClaw** and **CoPaw** emphasize modular skills and chat infrastructure.
    *   **Moltis** focuses on virtual macOS/desktop gateway integration.
    *   **ZeroClaw** prioritizes a runtime cost ledger and channel scoping.

### 6. Community Momentum & Maturity
*   **Rapidly Iterating:** **Moltis** is in a "sprint to finish" mode with 28 PRs merged today, indicating a team aggressively shipping a v2 release. **OpenClaw** iterates at extreme speed (500 PRs) but faces stability challenges. **ZeroClaw** shows healthy momentum with 10 merges focused on runtime stability.
*   **Stabilizing:** **PicoClaw**, **LobsterAI**, and **ZeptoClaw** show minimal activity, suggesting they have reached a stable state or are in a maintenance lull.
*   **Active Bug-Squashing:** **Hermes Agent** and **CoPaw** are in intensive bug-fixing phases, addressing critical stability issues (empty responses, token undercounts) ahead of potential stable releases.

### 7. Trend Signals
*   **From "Capability" to "Control":** The dominant signal is a shift from adding new LLM capabilities to managing the complexity of those capabilities. Projects are investing heavily in "compact" triggers, policy hooks, and credential scoping to prevent the "token bomb" and "sandbox confusion" that currently plagues power users.
*   **The Rise of the "Gateway":** The Gateway architecture (prominent in OpenClaw, Moltis, ZeroClaw) is becoming the standard abstraction layer for connecting local AI capabilities to diverse platforms (Telegram, Discord, iOS, Web).
*   **Multi-Provider as Baseline:** Supporting multiple LLM providers (Google Gemini, DeepSeek, LLMTR, Codex) is no longer a differentiator but a baseline expectation for active projects.
*   **User Friction on Updates:** A consistent pain point across OpenClaw and Hermes is update reliability ("Managed by OpenClaw.app" errors, verification phase failures), signaling a need for better Semantic Versioning and migration tooling as these projects grow.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

Here is the NanoBot project digest for 2026-12-20.

### 1. Today's Overview
NanoBot maintains a healthy development pace with 27 new issues and 34 PRs addressed in the last 24 hours. The project shows strong activity across both bug fixing and user-facing features, though the issue queue remains active with 8 open/active tickets. A notable trend today is the focus on platform-specific refinements (Telegram, WeCom, Feishu) and the introduction of new governance hooks for Agent execution.

### 2. Releases
No new releases were published today. The project remains on its current version, with development activity focused on the `main` branch and incremental improvements rather than a formal version bump.

### 3. Project Progress
**Merged/Closed PRs:** 27 PRs were merged or closed today, reflecting a productive day for the engineering team.
*   **WebUI Polish:** Several UI fixes landed, including `fix(webui): keep focus on the selected thinking level after touch cancellation` (#7473) and `fix(webui): fit Paper and Sunset to phone screens` (#7467), improving the mobile experience.
*   **Provider & API fixes:** Significant work was done on DeepSeek integration, notably `fix(webui): allow DeepSeek search queries up to 10,000 characters` (#7471) and `feat(agent): fit output budgets to the model and remaining context` (#7457), addressing context window and token limit pain points.
*   **Gateway Enhancements:** `feat(gateway): add LAN QR pairing and per-device mobile authentication` (#7463) was merged, strengthening local deployment security.
*   **Internal Refactoring:** `refactor: remove verified dead paths and reuse the chat history cursor` (#7458) was merged, improving code stability and performance.

### 4. Community Hot Topics
The most discussed items today center on policy control and platform quirks:
*   **Agent Governance (High Interest):** Two near-identical open PRs (#7477 and #7478) and the closed issue #7448 request the ability for `AgentHook` to deny tool calls. Users running long-lived personal agents need fine-grained policy per conversation (e.g., allowing tools in one chat but blocking them in another). This is the highest-priority feature request by community sentiment.
*   **Platform-Specific Bugs:** Issues #7356 (WeCom reply threading) and #7374 (Feishu file name collision) both highlight a recurring "overwrite" bug where inbound files or messages with identical names collide, causing data loss or incorrect threading.
*   **Telemetry & UX:** PR #7475 requests the ability to choose a model preset for auto topic titles, acknowledging that running title generation on a "thinking" model is fragile and wasteful.

### 5. Bugs & Stability
Today saw several critical stability fixes merged and some open regressions:
*   **Merged Fixes:** The team closed `Bedrock: failed tool call sent as success` (#7354) and `Telemetry: tool result dropped when ID reused` (#7358), both of which risked silent data corruption or infinite loops during tool execution.
*   **Open Risks:**
    *   **Issue #7448** (AgentRunner: truncated tool calls) remains open and is ranked high severity. It describes a scenario where repeated truncated tool calls prevent recovery, leaving the agent stuck without a "tool-free" final response.
    *   **Issue #7356** (WeCom reply threading) is open and affects channel usability, causing replies to be sent to the wrong message in a chat history.

### 6. Feature Requests & Roadmap Signals
The most prominent signal for the next development cycle is **conversational governance**.
*   The demand for `AgentHook` denial capabilities (#7477/7478) suggests a roadmap move toward "multi-persona" or policy-driven agents, where a single bot instance manages diverse conversation rulesets.
*   The `generate_topic_title` model preset selection (#7475) indicates a need for cost/token optimization when using reasoning-capable models for trivial summarization tasks.

### 7. User Feedback Summary
Users are actively balancing power and control.
*   **Satisfaction:** The merge of LAN QR pairing (#7463) is likely well-received by self-hosters and privacy-conscious users who need secure native mobile client integration without sharing static tokens.
*   **Dissatisfaction:** The "overwriting" bugs in Feishu/WeCom (#7374, #7372) cause frustration as users expect distinct file attachments to remain distinct; the current behavior conflates them, leading to data confusion.
*   **Pain Point:** The DeepSeek search limit (#7445, #7471) was a frequent friction point; its resolution is a positive signal for users on that provider.

### 8. Backlog Watch
*   **#7448** (AgentRunner truncated tool calls): Created 2026-12-18. This is the most critical open item regarding agent logic stability. Despite being open for two days, it has not yet attracted a maintainer comment or PR, despite being a follow-up to older issues #5133 and #7064.
*   **#7477/7478** (AgentHook denial): Opened 2026-12-20. These are the newest high-priority feature requests and are currently without maintainer triage.
*   **#7356** (WeCom threading): Opened 2026-12-15. A persistent bug affecting chat integrity; despite 3 comments, it remains unresolved and impacts a core channel.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

### **Hermes Agent Project Digest**
**Date:** 2026-12-20

#### **1. Today's Overview**
Hermes Agent is currently in a state of active maintenance and rapid iteration, with 62 total interactions across Issues and Pull Requests in the last 24 hours. The project shows healthy engagement, merging 8 PRs and addressing 10 new/updated Issues. The recent v1.0.7 canary release indicates a focus on stabilizing the desktop experience and refining provider integrations, while the high volume of open bug reports suggests a period of intense bug-squashing ahead of a potential stable release.

#### **2. Releases**
*   **New Release:** `canary.20261219T064340Z-v1.0.7` (Released December 19, 2026).
*   **Changes:** This canary build primarily focuses on desktop UX refinements and bug fixes related to provider safety and vision fallback models. While the release notes are sparse, the associated Issues (#173145, #173445) suggest improvements to sidebar connection status and fixes for vision model availability under zero-retention policies.

#### **3. Project Progress**
In the last 24 hours, 8 Pull Requests were merged or closed. Key advancements include:
*   **Desktop UX:** PR #173471 adds a setting to open sidebar chats in new tabs by default, and PR #173138 introduces a "compact-sidebar" skin with improved focus markers.
*   **Provider Safety:** PR #158061 (originally opened in November) was finalized, ensuring that provider safety refusals are no longer misread as API key errors.
*   **Infrastructure:** PR #173466 fixes bytecode handling for frozen provider plugins, and PR #173464 ensures account reset times are preserved after failed Responses turns.

#### **4. Community Hot Topics**
The most discussed issues reflect user concerns regarding stability and customization:
*   **Bug: Empty Responses & Fallbacks** (#74916): A P2 bug regarding hardcoded retry logic (count of 3, no backoff) for empty provider responses. This is the most commented issue of the day, highlighting a critical reliability gap for production users.
*   **Bug: Vision Fallback Model** (#173445): A recent P3 bug where the hardcoded vision fallback `google/gemini-3.6-flash` becomes unreachable under organization zero-retention policies, causing the vision tool to be silently dropped.
*   **Feature: Sidebar Improvements** (#173145): A feature request for connection status display and multi-agent tab management in the desktop sidebar, indicating demand for better multi-session visibility.

#### **5. Bugs & Stability**
Several critical stability bugs were identified or updated today:
*   **Premature Fallback** (#74916): The hardcoded retry mechanism for empty responses is a recurring pain point.
*   **404 Policy Mismatch** (#173409): The Nous Portal returns specific 404 wording for privacy policies that the error classifier fails to match, causing models to be unnecessarily retried before falling back.
*   **Vision Tool Drop** (#173445): As noted above, the vision tool is dropped under specific policy configurations.
*   **CUA Override Ignored** (#173468): A security/profile issue where the `HERMES_CUA_DRIVER_CMD` environment variable is ignored when using the multiplexed gateway, preventing profile-scoped driver commands.

#### **6. Feature Requests & Roadmap Signals**
Feature requests are heavily focused on the Desktop CLI and Sidebar experience:
*   **New Tab Behavior** (#173471): A feature to open sidebar chats in new tabs by default is currently open for implementation, suggesting this is a high-priority UX adjustment.
*   **Sidebar Skins & Customization** (#173138): The "compact-sidebar" skin PR shows an interest in lightweight, focus-driven UI modes.
*   **Avatar Diversity** (#173460): Users are noticing that all default-profile sessions render as identical "violet squiggles," requesting server-synced avatar metadata and diverse default tiles.

#### **7. User Feedback Summary**
Users are experiencing a mix of reliability and usability challenges. The most significant pain point is the **intermittent failure of provider safety filters and empty responses**, which breaks the flow of conversation without clear feedback (e.g., the "API key rejected" misdirection fixed in PR #158061). On the usability side, the ** lack of distinction between sessions** (all showing the same avatar) and the **composer Enter key behavior** during gateway reconnection are noted frustrations. There is a clear demand for more granular control over provider fallbacks and vision capabilities.

#### **8. Backlog Watch**
*   **#74916 (Empty responses trigger premature fallback):** Open since July 30, 2026. This is a long-standing P2 issue requiring a maintainer to redesign the retry logic with backoff strategies. It is currently the most critical stability item in the backlog.
*   **#173468 (CUA Driver CMD override ignored):** A recently opened P3 issue regarding profile-scoped environment variable isolation under the multiplexed gateway. Requires maintainer attention to ensure the `resolve_cua_driver_cmd` function respects the per-turn profile context.
*   **#173409 (404 Policy wording):** A P3 bug fix that has already seen some activity today but requires validation that the error classifier now correctly matches the new Nous Portal 404 wording.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Date:** 2026-12-20

## 1. Today's Overview
The PicoClaw project shows minimal activity as of 2026-12-20, with no open issues or pull requests updated in the last 24 hours. The sole recent action was the merging of PR #3485 on 2026-12-19, which added support for the MiniMax-M4 model in the direct provider. Despite this merge, the project currently has 0 open issues and 0 active pull requests, suggesting a period of maintenance or stabilization following the latest feature addition. The maintainer community appears dormant, with no new releases or user-reported issues in the observed window.

*GitHub Link: [GitHub Repository](https://github.com/sipeed/picoclaw)*

## 2. Releases
No new releases were published today. The latest activity relates to the internal development of the direct provider for MiniMax models, but no versioned tags or changelogs have been published recently. Users should expect no breaking changes or migration notes at this time, as the project appears to be in a quiet state between development cycles.

*GitHub Link: [Releases Page](https://github.com/sipeed/picoclaw/releases)*

## 3. Project Progress
The most significant progress today was the merge of **PR #3485** [CLOSED], titled "[stale] feat: support MiniMax-M4 in the direct provider." This pull request addressed a specific issue where the direct MiniMax provider was dropping the `thinking_level` parameter before building requests for the MiniMax-M4 model, and was also stripping the model's reasoning when returning tool results. The merged PR adds MiniMax-M4 as an opt-in preset and a suggested model in the launcher, improving compatibility and user choice for those utilizing the MiniMax ecosystem.

*GitHub Link: [PR #3485](https://github.com/sipeed/picoclaw/pull/3485)*

## 4. Community Hot Topics
The community hot topic for this period is the just-merged **PR #3485**. With zero comments and undefined reactions in the data, the underlying need appears to be technical compatibility rather than broad community debate. The PR resolves a functional gap for MiniMax-M4 users, indicating that the project's roadmap includes supporting a diverse range of LLM providers. The lack of discussion suggests this was a targeted maintenance fix rather than a highly contested feature.

*GitHub Link: [PR #3485 Comments](https://github.com/sipeed/picoclaw/pull/3485)*

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported in the last 24 hours, as the open issues count stands at 0. Furthermore, there are no open pull requests requiring review or merging today. The stability of the project appears high in the immediate term, with the recent fix in #3485 likely resolving the reported `thinking_level` stripping issue for MiniMax-M4 users.

*GitHub Link: [Issues Page](https://github.com/sipeed/picoclaw/issues)*

## 6. Feature Requests & Roadmap Signals
While no new feature requests were opened today, the merge of **PR #3485** serves as a strong roadmap signal. It confirms that the project maintainers are actively working on expanding provider support beyond the default configurations, specifically optimizing for the MiniMax-M4 model. Users can predict that future versions may see further optimizations for "M" series models or similar direct provider integrations, as the groundwork for opt-in presets has now been laid.

*GitHub Link: [Project Projects](https://github.com/sipeed/picoclaw/projects)*

## 7. User Feedback Summary
User feedback data for today is sparse, with 0 open issues and 0 closed issues reported in the last 24 hours. The only actionable feedback comes from the successful merge of PR #3485, which implies that users relying on MiniMax-M4 were previously experiencing functionality gaps (specifically around thinking levels and tool results). The merging of this PR suggests a positive resolution to that pain point, though the overall user base activity remains quiet.

*GitHub Link: [Discussions](https://github.com/sipeed/picoclaw/discussions)*

## 8. Backlog Watch
The project backlog is currently clear of urgent items, with 0 open issues and 0 open pull requests. The primary long-term item to watch is the continued maintenance of the direct provider integrations. Given that PR #3485 was merged just yesterday (2026-12-19) after being created on 2026-12-04, maintainers should monitor the "stale" label and ensure that the new MiniMax-M4 preset does not introduce regressions in other model providers. No other backlog items require immediate maintainer attention at this time.

*GitHub Link: [Pull Requests](https://github.com/sipeed/picoclaw/pulls)*

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw Project Digest**
**Date:** 2026-12-20
**Source:** [GitHub Repository](https://github.com/qwibitai/nanoclaw)

### 1. Today's Overview
NanoClaw shows moderate activity on 2026-12-20, driven entirely by Pull Request updates rather than new issue reports or releases. The project maintains a healthy cadence with 4 PRs updated in the last 24 hours, including 1 merged closure and 3 newly opened proposals. No new issues were filed, and no new releases were published. The open issue count remains at zero, suggesting good current stability or a backlog being actively managed through the PR pipeline. Overall, the project is in a productive state with focused development on authentication, tooling, and image infrastructure.

### 2. Releases
No new releases were published today. The project continues on its current version track without a tagged release event.

### 3. Project Progress
Progress today is centered on three merged/closed PRs and 3 open proposals:
*   **PR #4711 (Closed):** Merged the `feat(tasks): add --top-level flag to post task replies outside their origin thread` contribution. This feature addresses user workflow friction by allowing task replies to surface at the chat top level, improving visibility for scheduled or cross-thread tasks.
*   **PR #4712 (Open):** Updated the agent image reference from `v2026.11.0` to the hardened `v2026.11.0-20261219T0739` build. This ensures the agent runtime is running the latest hardened container image, likely incorporating security patches or dependency updates.
*   **PR #4713 (Open):** Proposes authenticating the GitHub channel as a GitHub App. This is a significant infrastructure change aimed at eliminating the need for a secondary user account, allowing replies to post as `<app-slug>[bot]`, which improves identity management and audit trails for organization-wide usage.
*   **PR #4714 (Open):** Introduces the `/add-spork-tool` skill, modeled after the existing `/add-tavily-tool`. This adds keyless access to Spork's hosted remote MCP sandbox, lowering the barrier to entry for agent groups by providing 10 free credits per week via a OneCLI vault upgrade path.

### 4. Community Hot Topics
The most significant community dialogue today surrounds **Authentication & Identity** (PR #4713) and **Tool Integration** (PR #4714).
*   **PR #4713** addresses a fundamental limitation where the GitHub channel required a human user account. The community need here is for persistent, bot-driven operation without "leaking" personal credentials or requiring a second user license. The underlying need is scalable, organization-first identity for AI agents.
*   **PR #4714** responds to the demand for integrated, zero-configuration tooling. By leveraging Spork's free tier, users gain immediate access to MCP (Model Context Protocol) capabilities without managing their own infrastructure. This signals a trend toward "out-of-the-box" tool integration for the NanoClaw agent ecosystem.

### 5. Bugs & Stability
No bugs, crashes, or regressions were reported in the last 24 hours (0 issues updated). The closed PR #4711 represents a feature enhancement rather than a bug fix, and the image update in #4712 is a preventative stability measure. The project appears stable with no critical stability issues currently flagged.

### 6. Feature Requests & Roadmap Signals
Looking at the open PRs, the roadmap signals are clear:
1.  **Identity & Protocol Standardization:** Moving towards GitHub App authentication and MCP integration (Spork).
2.  **Workflow Ergonomics:** The `--top-level` flag for tasks indicates a focus on reducing "chat fragmentation" and improving the signal-to-noise ratio for long-running agent tasks.
3.  **Skill On-ramping:** The pattern of adding tools like Tavily and Spork suggests a roadmap focused on lowering the barrier to entry for adding external capabilities to NanoClaw agents.

### 7. User Feedback Summary
User feedback, as inferred from the PR activity, highlights a demand for **"set-and-forget" operation**. The move to GitHub App authentication removes the operational overhead of managing user accounts. The Spork integration offers a "free tier" path to advanced AI tooling, suggesting users appreciate low-friction pathways to powerful features. The task threading improvement addresses a common pain point in collaborative AI environments where replies get lost in nested threads.

### 8. Backlog Watch
**PR #4713** (GitHub App authentication) and **PR #4714** (Spork tool skill) are the primary items requiring maintainer attention and review. Both are open and created today, indicating they are in the early stages of the merge pipeline. Maintainers should prioritize reviewing the architectural implications of the GitHub App switch and the Spork MCP integration to ensure they align with the project's security and deployment goals.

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
**Date:** 2026-12-20
**Source:** [netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)

#### 1. Today's Overview
The LobsterAI project experienced a day of minimal activity, with zero issues and zero new releases reported in the last 24 hours. The sole update came via a single Pull Request (PR #1181), which remains open. While the project health appears stable with no active bug reports or feature requests currently being processed, the lack of new issue activity may indicate a lull in community engagement or a period of maintenance rather than active development.

#### 2. Releases
No new releases were published today. The project continues to operate on its latest stable version, with no breaking changes or migration notes to report.

#### 3. Project Progress
The only merge/closure activity for the day was PR #1181. This Pull Request addresses a user interface clarity issue within the "Cowork" feature. The fix involves modifying the database schema by adding a `hidden` column to the `cowork_sessions` table to ensure that internally used "OpenClaw" main agent sessions are no longer visible in the user-facing session list. This advancement improves the product's stability and user experience by reducing confusion.

#### 4. Community Hot Topics
The most significant community activity today centers on **PR #1181**.
*   **Link:** [PR #1181](https://github.com/netease-youdao/LobsterAI/pull/1181)
*   **Analysis:** This PR has zero comments and zero reactions currently. The underlying need driving this change is the prevention of "main agent" technical sessions from polluting the user's view of their own active collaborations. It highlights a common challenge in multi-agent systems: the separation of internal routing/heartbeat agents from the user's explicit workflow.

#### 5. Bugs & Stability
No bugs, crashes, or regressions were reported today. The project maintains a clean stability status with zero open issues. Since PR #1181 is currently open and not merged, there are no fix PRs active for new bugs at this time.

#### 6. Feature Requests & Roadmap Signals
With no new issues submitted today, there are no new feature requests to analyze. However, the merge of PR #1181 serves as a subtle roadmap signal: the maintainers are prioritizing "cleanliness" and user interface integrity in the session management layer, suggesting a focus on refining the user experience rather than adding broad new capabilities at this stage.

#### 7. User Feedback Summary
User feedback today is effectively non-existent in the issue tracker. The primary "feedback" is the UI concern addressed by PR #1181, where users were confused by seeing internal OpenClaw sessions mixed in with their personal coworker sessions. This suggests a need for better session categorization or labeling to distinguish between user-initiated and system-initiated agents.

#### 8. Backlog Watch
**PR #1181 (Open since 2026-04-01)**
*   **Link:** [PR #1181](https://github.com/netease-youdao/LobsterAI/pull/1181)
*   **Status:** Open for approximately 8 months.
*   **Maintainer Attention:** This PR requires maintainer review and merge action. Despite being open for a significant period, it has not accumulated comments, suggesting it may be a straightforward technical change awaiting final sign-off or integration testing.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis Project Digest
**Generated on:** 2026-12-20
**Project:** [moltis-org/moltis](https://github.com/moltis-org/moltis)

## 1. Today's Overview
Moltis continues its rapid development cadence with a highly active engineering team. The project processed 28 pull requests today, the vast majority of which were merged, indicating a strong focus on shipping features and resolving technical debt rather than debating scope. A single new PR (#1409) was opened, focusing on iOS security hardening for DigitalOcean integration. The absence of new releases and open issues suggests the team is in a "sprint to finish" mode, likely wrapping up the v2 roadmap items before a potential stabilization phase.

## 2. Releases
No new releases were published today. The latest activity is centered on pull requests targeting the `main` branch. Given the volume of merged PRs related to virtual Mac, iOS, and gateway features, a release is probable in the near future once the remaining open items are addressed.

## 3. Project Progress
Today saw the merging of 27 pull requests, representing significant advances across multiple workstreams:
*   **iOS Platform:** PRs #1407 and #1406 wire 6-category gateway settings into the live app and redesign the Connect screen with a proximity card and offline Demo Mode. PR #1408 refreshes the website's social preview cards.
*   **Virtual Mac / Desktop:** A suite of PRs (#1372, #1383, #1381, #1379) advanced the virtual macOS guest capabilities, including supervision, prerequisite verification, pairing, and control binding from the Watch.
*   **Infrastructure & Security:** PR #1385 guards cloud estimates and rechecks Droplet identity; PR #1405 resolves shared config/data workspace writes and documents the MCP stdio policy; PR #1409 hardens the iOS DigitalOcean cloud-init IMDS block and browser host security.

## 4. Community Hot Topics
The most active item today is **PR #1409** (0 comments, 0 👍), which addresses critical security hardening for the iOS DigitalOcean one-tap deploy flow. It fixes persistent IMDS blockage, browser host handling, external URL validation, and swap behavior. This highlights a immediate operational need to secure the deployment pipeline against potential metadata server exploits and container escape vectors.

## 5. Bugs & Stability
No bugs or crashes were reported in Issues today (0 open/active). However, the merged PR #1409 explicitly addresses stability and security "bugs" in the iOS container and host initialization flow. The high volume of merged PRs focusing on sandboxing and configuration isolation (#1405, #1409) suggests the project is actively shaking out latent stability issues in the shared workspace and virtualization layers.

## 6. Feature Requests & Roadmap Signals
The merged PRs reveal a clear roadmap focus on **cross-platform gateway management** and **virtualization**:
*   **iOS Gateway Redesign:** The recent PRs (#1404, #1407, #1406) indicate a push to modernize the iOS onboarding experience (proximity cards, Demo Mode) and organize settings into a 6-category gateway design system.
*   **Virtual Mac Maturity:** A cluster of PRs (#1377-#1385) finalize the "virtual Mac" feature set, including binding guests to sessions, signing supervisors, and verifying boot prerequisites. This suggests the virtualization feature is moving from experimental to a shippable state.

## 7. User Feedback Summary
User feedback, as reflected in the PR activity, centers on **ownership and control**. The PR descriptions frequently mention phrases like "you actually own" (PR #1408 summary) and focus on giving users explicit control over guest turns (#1381, #1384), session restoration (#1368), and hardware resources (RAM/disk reservation in #1369). The redesign of the Connect screen and social branding suggests an effort to lower the barrier to entry and communicate this "ownership" value proposition more clearly.

## 8. Backlog Watch
**PR #1409** is the primary item requiring immediate maintainer attention as it is the only open PR from today and deals with critical security hardening. Looking at the closed PRs, **#1372** (Virtual Mac supervisor supervision) and **#1385** (Desktop gateway guarding) are recent closures that complexify the system; maintainers should ensure documentation or tests accompany these merges to prevent regressions. No long-unanswered Issues were identified today.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

Here is the CoPaw project digest for 2026-12-20.

### 1. Today's Overview
The CoPaw project (QwenPaw) shows healthy development activity for 2026-12-20, with 27 total updates in the last 24 hours (10 Issues and 17 PRs). A critical usability bug has emerged regarding context management: Issue #9295 reports that the compact trigger severely undercounts CJK-heavy context, causing token accumulation to exceed model window limits by 13x in long sessions, rendering the "compact" feature effectively non-functional despite recent media reclamation fixes. Additionally, two source installation bugs were reported today (#9379, #9380) regarding pip prerequisites, indicating an ongoing effort to stabilize the onboarding experience.

### 2. Releases
No new releases were published today. The latest installed version on deployments remains v2.3.0.post1 (and v2.3.1 for some users). Users on the bleeding edge are running v2.3.1-beta builds, but no official version bumps or changelogs were triggered in the last day.

### 3. Project Progress
**Merged/Closed PRs:** 7 PRs were merged/closed today, focusing on critical bug fixes and infrastructure improvements.
*   **PR #9381** and **PR #9380** address file path handling and pip prerequisites for source installs, respectively.
*   **PR #9372** stabilizes the model selection in the ReMeLight memory picker, directly fixing the looping issue described in #9256.
*   **PR #9296** resolves the "send and clear input" race condition in the Console.
*   **PR #8804** improves startup latency by deferring heavy integrations.
*   **PR #9371** adds user-pause logic for blocked stories in the Mission system.

### 4. Community Hot Topics
The most discussed issue is **#9295** (3.49M-token session undercount), which has 4 comments and highlights a fundamental flaw in the compact/truncation logic for CJK users. Closely following is **#9289**, concerning attachment path loss when directories contain special characters (`#`, `?`, `%20`), with 3 comments. On the PR side, **#9165** (switching execution harnesses within a chat) and **#9207** (background task lifecycle) are the largest ongoing featurizations, both updated today and representing significant architectural shifts.

### 5. Bugs & Stability
**Critical:** Issue #9295 is the most severe bug reported today. It describes a scenario where a 42-message session accumulated 3.49M prompt tokens (13x the 262K context window), causing 68 consecutive request timeouts. The root cause is a mismatch between the compact trigger estimator and actual CJK token counts, rendering media reclamation (#7965) ineffectual.

**Moderate:** Issue #9256 reports a memory-writing model picker (ReMeLight) that loops `/api/models` every 100ms, and Issue #9377 describes a stale model override brick that requires manual reselecting.

**Fixed:** PR #9372 and #9343 actively fix the model picker looping issue (#9256). PR #9381 fixes attachment path corruption for special characters.

### 6. Feature Requests & Roadmap Signals
Feature requests dominated today's activity, with three issues created for Console smoothing:
*   **#9375** and **#9374** request "smooth" scrolling and text reveal during streaming replies. Given the volume of streaming-related feedback, these UX enhancements are likely candidates for the next minor release (v2.4 or v2.3.2).
*   **#9373** requests a sorting button for the Skill pool, indicating a need for usability improvements as the skill library scales.

### 7. User Feedback Summary
Users are reporting two distinct pain clusters:
1.  **Context & Performance:** Power users with long-running sessions (especially those using CJK languages) are experiencing context window overflows and request failures due to the compact trigger bug. There is frustration that the "compact" feature, intended to manage memory, is actually causing memory bloat.
2.  **Installation & Setup:** New source installers are hitting pip version roadblocks (#9379, #9380), creating a barrier to entry for self-hosted users.

### 8. Backlog Watch
*   **#9295** (Compact trigger undercount): Despite being open since Dec 15, this remains the most impactful bug. The maintainers need to address the estimator logic.
*   **#9379** (Source install pip prerequisite): Open since today, this blocks new users from easily installing from source and requires a maintainer update to the documentation or installer script.
*   **#8472** (Reranker model center): Open since October, this large feature (#XXXL size) is still "Under Review" and represents a significant roadmap item for Memory & Retrieval capabilities.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest
**Date:** 2026-12-20

## 1. Today's Overview
ZeroClaw remains in an active development cycle with significant momentum across provider integrations and runtime stability. The project merged 10 PRs and closed 2 issues in the last 24 hours while opening 3 new issues, reflecting a healthy contribution pace. Development is currently concentrated on expanding LLM provider support (notably LLMTR, DeepSeek, and Codex backends), refining agent memory and policy enforcement, and enhancing channel integrations for Matrix and Discord. The high volume of merged PRs (50 in the last period) indicates a push toward stabilizing the V5 configuration boundary and improving tool delegation reliability.

## 2. Releases
No new releases were published today. The project continues on the `master` branch, with the most significant structural work occurring in PR #12448, which establishes the V5 configuration boundary and freezes the V4 layout. This is a prerequisite for future stable releases and requires coordination with several dependent PRs (#12446, #12353) to land successfully.

## 3. Project Progress
**Merged/Closed Activity (Top 5):**
*   **PR #12439:** Merged feat(matrix): add opt-in thread-scoped session_scope. This closes the gap on Issue #8541, allowing Matrix channel deployments to opt into history scoped by thread or conversation ID.
*   **PR #13523:** Merged feat(tools): add X-Pplx-Integration header to Perplexity search requests. A minor but important metadata update for Perplexity API identification.
*   **PR #12814:** Merged fix(channels): record the reply-intent precheck's usage. Ensures model calls for reply intent are metered through the existing `run_model_query` seam.
*   **PR #12825:** Merged fix(runtime): settle a dropped call_provider's finished attempts. A critical fix ensuring billed attempts reach the cost ledger even when a channel turn is dropped mid-call.
*   **PR #13357:** Merged feat(config): pin narrowed policy to a dispatch revision. Provides a typed dispatch scope for narrow policy enforcement.

**Key Fixes:** Stability improvements focused on the runtime cost ledger and channel turn handling, preventing "dropped calls" from leaving billed attempts unaccounted for.

## 4. Community Hot Topics
*   **Most Active Issue: #12373** ([Open, 8 comments](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)): "[Feature]: Write-only WebUI credential management and scoped secret references." This is the top discussion thread, focusing on the shared foundation of secret backends, scoped credential grants, and the tool-permissions UI. It signals a strong user need for secure, granular credential management within the WebUI.
*   **Most Active PR: #12695** ([Open, author maintenance](https://github.com/zeroclaw-labs/zeroclaw/pull/12695)): "[Feature]: add scoped WebDAV operations for remote files." This PR incorporates recent master changes (including SQLite and Windows updates) and is actively being integrated.
*   **Underlying Needs:** The community is heavily invested in provider diversification (LLMTR, DeepSeek) and robust credential/secret handling. There is also a clear demand for better thread/conversation scoping in Matrix channels, bridging the gap between technical implementation and user conversation boundaries.

## 5. Bugs & Stability
*   **Critical Bug: #11608** ([Closed, Updated today](https://github.com/zeroclaw-labs/zeroclaw/issues/11608)): "[Bug]: Telegram listener can wedge forever on a blackholed request." This issue was closed today following the merge of related stability PRs (#12814, #12825) that address the listener health and attempt settlement mechanics.
*   **Severity Ranking:** The most pressing stability risks have been addressed by the merged PRs #12814 and #12825, which fix the "dropped call" scenario where billed attempts were lost. No new critical crashes were reported in the last 24 hours.

## 6. Feature Requests & Roadmap Signals
*   **Upcoming Features:** The PR queue signals a roadmap focused on "provider unification" and "runtime granularity."
    *   **LLMTR Integration (PR #12264):** Adding a first-class OpenAI-compatible gateway.
    *   **DeepSeek Web Search (PR #12692):** Allowing operators to use DeepSeek Search with any model provider.
    *   **Codex Backend (PR #12844):** An opt-in backend for web search, dependent on #13002.
*   **Predictions:** The next version (likely V5, per PR #12448) will likely feature enhanced secret/catalog infrastructure (driven by #12373) and improved policy pinning mechanisms (#13357).

## 7. User Feedback Summary
Users are actively shaping the architecture through PRs and Issues. The dominant pain points revolve around **credential scoping** (Issue #12373) and **policy enforcement** (PRs #13357, #13401). There is a strong desire for "write-only" credential management in the WebUI to prevent accidental exposure. Additionally, users are requesting more granular control over agent memory autosave (#12508) and better handling of dropped model calls (#12825), indicating a focus on reliability and cost management in agentic workflows.

## 8. Backlog Watch
*   **#12373** (Open since 2026-11-10): The write-only WebUI credential management feature is the most critical open item. It has accumulated 8 comments and depends on the "shared foundation" of secret backends. Maintainer attention is needed to resolve the RFC and move this foundational feature forward.
*   **#8541** (Closed today): This long-standing Matrix thread-scope issue (#8541, created 2026-06-30) was finally resolved via the merge of #12439, demonstrating the project's ability to close old tickets with focused effort.
*   **#13401** (Open since 2026-12-15): A high-risk fix regarding native policy rechecking before dispatch. While open, it has seen recent activity and is part of the "fix/13258-live-policy" branch, suggesting it is in the final stages of review.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*