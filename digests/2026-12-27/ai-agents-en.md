# OpenClaw Ecosystem Digest 2026-12-27

> Issues: 113 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-27 05:20 UTC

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

### OpenClaw Project Digest
**Generated on:** 2026-12-27

#### 1. Today's Overview
OpenClaw remains in an active development phase with 113 issues updated in the last 24 hours and 500 PRs merged or closed. The project continues to address critical stability issues alongside a high volume of feature work. A total of 2 new issues were created today, and no new releases were published. The sheer volume of recent activity (particularly the 500 PRs) indicates a push toward stabilizing the 2026.12 release cycle, though several P0/P1 bugs persist.

#### 2. Releases
No new releases were published today. The latest commit on `main` is `6cc6bf96c3fdd9b8061adefef2d4c72e22c675ff`. Users should expect the next stable release to consolidate the numerous bug fixes and feature additions merged in December 2026.

#### 3. Project Progress
A significant wave of maintenance PRs was merged/closed today, totaling dozens of fixes:
*   **Stability & Crash Fixes:** PR #233841 resolves session follow-up timeout issues related to #167078; PR #233882 repairs Gateways broken by older restores through `/var/tmp`; PR #233815 adds fallback model answers for Antigravity errors.
*   **UI/UX Polish:** PR #233878 fixes search excerpt visibility; PR #233877 prevents Claude CLI picture questions from duplicating in chat history; PR #233859 keeps typing smooth during reply streaming.
*   **Feature Additions:** PR #233578 introduces an operator force-kill mechanism for stuck sessions; PR #233583 keeps Codex prompt caches intact; PR #215616 ensures shared sandbox workspaces remain separate.

#### 4. Community Hot Topics
The most discussed issues today reflect a mix of critical bugs and user experience friction:
*   **Critical Bug (P1):** Issue #233754 ("Gateway fails to start on Windows 11 26H2") is the newest critical blocker, with 4 comments regarding filesystem DACL enforcement.
*   **Session State & Tooling:** Issue #185111 (46 comments) details massive session context read lag on large Telegram sessions; Issue #216716 (7 comments) addresses unbounded transcript growth and session ID reuse.
*   **TUI & Mobile Bugs:** Issues #233875, #233656, and #233791 highlight TUI routing bugs and Android app link handling problems, all with 1-2 comments but high visibility.
*   **Active PRs:** PR #233654 (waiting on maintainers) and PR #215616 (shared sandbox fixes) are the most notable stalled/active merges.

#### 5. Bugs & Stability
Today saw a surge of critical stability bugs, many marked P1 or P0:
*   **Crash Loops & Startup Failure:** Issue #233754 (Windows 11 startup crash) and #233645 (backup restore crash loop) are the most severe. #233645 has a fix in PR #233882.
*   **Runaway Resource Consumption:** Issue #154812 (runaway RSS/OOM) and #157605 (sustained high CPU) remain open from September but represent long-term stability risks.
*   **Session Corruption:** Issue #207162 (SQLite WAL corruption) is a recurring production incident.
*   **Fix Availability:** Several high-impact bugs have corresponding open PRs ready for review (e.g., #233836 for tool allowlist preservation, #233815 for Antigravity fallback).

#### 6. Feature Requests & Roadmap Signals
Feature development is heavily focused on AI model integration and session management:
*   **AI Model Features:** PR #233556 adds offline reply capability for iOS; PR #223970 requests native GPT-6.3 Astra audio/video understanding; PR #218614 seeks bounded inline file parts for A2A.
*   **Session & Context Management:** PR #197334 aims to preserve conversation names after context resets; PR #129388 implements context-pressure-aware continuation; PR #233578 adds force-kill session controls.
*   **Roadmap Prediction:** The volume of "needs-security-review" and "security-sensitive-changed" labels suggests a final push toward a secure 2026.12 release before year-end.

#### 7. User Feedback Summary
User pain points are dominated by session management and platform-specific bugs:
*   **Session Decay:** Users report transcripts growing unbearably large (Issue #216716) and session context reads timing out on large Telegram histories (Issue #185111).
*   **Cross-Platform Friction:** Windows startup crashes (Issue #233754), Android link handling (Issue #233656), and TUI command routing (Issues #233875/233791) are frequent complaints.
*   **Workflow Interruptions:** Issues involving follow-up timeouts (#167078), steered message cancellation (#233881), and tool policy errors (#223032) indicate a need for more robust session handoff logic.
*   **Satisfaction:** The high volume of "gold shrimp" and "silver shellfish" rated issues suggests users are experiencing frequent, irritating bugs rather than show-stopping crashes, leading to moderate dissatisfaction with reliability.

#### 8. Backlog Watch
Several important items require immediate maintainer attention:
*   **#233754** (Windows startup): Newly opened, blocking release for Windows users.
*   **#185111** (Large session reads): Open since October, 46 comments, marked as a beta release blocker.
*   **#216716** (Unbounded transcript): Open since December 9, causing memory starvation in long-lived installs.
*   **#233645** (Backup restore crash): Has a ready PR (#233882) but the issue remains open, leaving user Gateways in a crashed state.
*   **#233882** (Doctor repair for /var/tmp): Pending merge to fix the restore issue.

---

## Cross-Ecosystem Comparison

### Ecosystem Overview

The 2026-12-27 snapshot reveals a vibrant, active open-source ecosystem for personal AI agents and assistants. Development velocity is high across most projects, driven by a mix of critical stability fixes, UI/UX refinements, and foundational infrastructure work (e.g., multi-agent frameworks, Git integration). While the landscape is fragmented—spanning diverse architectures from TUI and WebUI to Python gateways—the overriding trend is a push toward production-readiness. Projects are actively addressing session management, cross-platform compatibility, and security governance, suggesting a maturing field moving beyond proof-of-concept prototypes toward reliable daily-driver tools.

### Activity Comparison

| Project | Issues Updated (24h) | PRs Merged/Closed (24h) | Release Status | Health Score |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 113 | 500 | No new releases | Critical (High volume, active bugs) |
| **NanoBot** | 5 | 6 | No new releases (v0.4.2) | Healthy (Active maintenance) |
| **Hermes Agent** | 12 | 24 | 3 Canary releases | Active (Rapid iteration) |
| **PicoClaw** | 1 | 1 | No tagged releases | High-risk (Critical interceptor bug) |
| **NanoClaw** | 1 | 11 | No new releases | Healthy (High momentum) |
| **IronClaw** | 1 | 0 | v1.4.1 (stable) | Stagnant (Security governance gap) |
| **LobsterAI** | 2 | 2 | No new releases | Stable (Security patch active) |
| **Moltis** | 1 | 0 | No new releases | Low (Review bottleneck) |
| **CoPaw** | 8 | 10 | v2.3.1.post1 | Moderate (Critical compaction bug) |
| **ZeptoClaw** | 0 | 0 | N/A | Inactive |
| **ZeroClaw** | 13 | 5 | No new releases (v1.0 roadmap) | Active (High velocity) |

*Health Score Key: Critical (Blocking bugs/stability), Healthy (Active maintenance/bugfixes), Stagnant (Inactive/governance gaps), Low (Review bottlenecks).*

### OpenClaw's Position

OpenClaw dominates the ecosystem in terms of raw activity volume, processing 113 issues and 500 PRs in a single day, far surpassing peers. Its technical approach is distinct, focusing on a core "Claw" architecture that integrates extensive session management, gateway operations, and TUI/CLI tooling, positioning it as a heavyweight infrastructure layer. However, this volume correlates with significant stability friction; OpenClaw has the highest concentration of critical (P0/P1) bugs and a dense backlog of security-sensitive items. While its community size appears largest, the "moderate dissatisfaction" noted in user feedback suggests a trade-off between feature breadth and reliability compared to the more focused, polished offerings of NanoBot or ZeroClaw.

### Shared Technical Focus Areas

Several cross-project requirements emerge, indicating industry-wide priorities for AI agent developers:

*   **Session & Context Management:** Nearly all projects address session decay, transcript growth, and context compaction. OpenClaw (#216716, #185111), CoPaw (#9496, #9508), and ZeroClaw (#13549) all grapple with unbounded memory and compaction failures.
*   **Cross-Platform Stability:** Windows startup crashes (OpenClaw #233754), Linux/Unix timezone handling (NanoClaw #4761), and mobile link handling (OpenClaw #233656, NanoBot #7618) are ubiquitous concerns.
*   **Security & Governance:** Hermès Agent (#176977), IronClaw (#8184), and PicoClaw (#3495) highlight gaps in workspace restriction enforcement, secret redaction, and vulnerability reporting infrastructure.
*   **Multi-Provider & Gateway Integration:** NanoBot (#7620), Hermes Agent (#177100), and LobsterAI (#3596) show demand for provider aggregation, DropRouter, and native Git worktrees, indicating a need for abstraction layers over diverse LLM providers.

### Differentiation Analysis

Projects differentiate sharply by target user and architectural philosophy:

*   **IronClaw** is a stagnant, security-focused runtime with a governance gap, suited for users needing a minimal, stable base but currently blocked by reporting friction.
*   **OpenClaw** targets power users and infrastructure operators requiring deep customization, extensive tooling, and high-throughput session handling, accepting a higher bug density in exchange for capability.
*   **NanoBot, NanoClaw, and ZeroClaw** position themselves as modern, active maintenance projects focusing on developer ergonomics, specific integrations (Signal/WhatsApp/Teams), and steady feature velocity, appealing to users seeking reliable, polished assistants rather than raw extensibility.
*   **PicoClaw** and **Moltis** are niche, focusing on specific hook systems and communication channel integration, respectively, catering to developers building specialized agent workflows.

### Community Momentum & Maturity

Activity tiers are clearly defined:

*   **Rapidly Iterating:** **Hermes Agent** (24 PRs/day, canary releases) and **ZeroClaw** (50 PR updates/day) are in a high-velocity sprint toward production stability and v1.0 release, driven by intensive bug fixing and infrastructure refactoring.
*   **Active Maintenance:** **OpenClaw**, **NanoClaw**, and **CoPaw** show robust, steady development with frequent merges and issue triage, indicating healthy, ongoing projects.
*   **Stabilizing/Niche:** **NanoBot** and **LobsterAI** are in mature maintenance phases, focusing on polish, security patches, and targeted features.
*   **Stagnant:** **IronClaw** and **ZeptoClaw** show no recent activity, representing dead weight or abandoned projects.

### Trend Signals

Extracted from community feedback, several industry trends value AI agent developers:

1.  **Session State Integrity is the Primary Bottleneck:** Across OpenClaw, CoPaw, and ZeroClaw, the inability to compact context, manage unbounded transcripts, and handle session ID reuse is the most critical technical debt. Solving this is a prerequisite for long-horizon task autonomy.
2.  **Cross-Platform Consistency is Non-Negotiable:** Windows crashes, RSS/OOM kills (Bedrock/Whisper), and platform-specific memory limits (LobsterAI's 192 MiB hard limit) are recurring failure points. Developers prioritize adaptive resource management over raw feature sets.
3.  **Security Governance Lags Behind Feature Velocity:** The prevalence of "security-sensitive-changed" labels and issues like IronClaw's missing SECURITY.md indicates that many projects add capabilities faster than they formalize vulnerability reporting, posing risks for production adoption.
4.  **Integration & Interoperability over Core AI:** There is significant investment in Git worktrees (LobsterAI, ZeroClaw), MCP handshakes (Hermes Agent, CoPaw), and channel bridges (NanoClaw, Moltis). The value proposition is shifting from "smarter models" to "seamless workflow integration."

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

**NanoBot Project Digest**
**Date:** 2026-12-27
**Source:** [GitHub HKUDS/nanobot](https://github.com/HKUDS/nanobot)

---

### 1. Today's Overview
NanoBot maintains a steady rhythm of development as the year concludes. In the last 24 hours, the project saw 5 new issues and 6 PR updates, with 4 PRs merged and 2 remaining open. No new releases were published. Activity is distributed across bug fixes, WebUI refinements, and provider infrastructure. The volume of issues suggests an active user base encountering edge cases in model handling and workspace restrictions, while the PR merge rate indicates maintainers are actively cleaning up dead code and polishing the interface.

[GitHub Activity Stats](https://github.com/HKUDS/nanobot/graphs/commit-activity)

### 2. Releases
No new releases were published today. The latest tagged version remains **0.4.2** (as referenced in Issue #7514). Given the recent merge of the "rebuild web client with Svelte 5" PR (#7607), a minor patch or pre-release is likely imminent to package the new frontend, but no tagged version was bumped in this window.

### 3. Project Progress
Four PRs were merged and closed today, representing significant refinements to the WebUI and core infrastructure:
- **#7615**: Visual refinement of the WebUI light glass, LCD dark palette, unified typography, and WCAG contrast adjustments.
- **#7613**: Fix for focus navigation after message jumps, resolving a focus-racing issue on narrow screens.
- **#7612**: Security fix preventing stale autosaves from restoring outdated settings when editors are untouched.
- **#7607**: Major architectural refactor rebuilding the web client from scratch using Svelte 5, removing the legacy `webui/` directory and consolidating execution ownership with the Python gateway, TUI, and shared client packages.

Additionally, two open PRs targeted developer ergonomics and search functionality:
- **#7622**: Refactor to remove verified dead code across Python, WebUI, TUI, and locales.
- **#7616**: Implementation of matching text highlighting when jumping to search results in the WebUI (closes issue #7581).

### 4. Community Hot Topics
The most discussed items today center on stability and new gateway integrations:

- **#7621 (3 comments)**: An idle conversation with a broken model preset triggers a full traceback roughly once per minute. The issue stems from the idle compaction routine retrying the same failing provider session on every scan without exponential backoff. This highlights a critical reliability gap for always-on AI assistants.
- **#7514 (2 comments)**: A serious security and functionality overlap where `exec_session` writes user input to a running session's stdin unchecked, bypassing `restrictToWorkspace` blocks. With `tools.restrictToWorkspace: true`, a model could potentially execute shell commands outside the allowed workspace.
- **#7620 (0 comments)**: Request to add DropRouter as a built-in gateway, reducing the model list clutter from image/video providers and offering a unified OpenAI-compatible API for multiple labs on a single key.
- **#7616 (0 comments)**: The PR merge closing #7581, adding soft yellow highlighting to matching text during search result jumps in the WebUI.

### 5. Bugs & Stability
Three bugs were reported today, all marked [OPEN] and requiring attention:

| Issue | Severity | Description |
| :--- | :--- | :--- |
| **[#7621](https://github.com/HKUDS/nanobot/issues/7621)** | High | Idle compaction loops crash the process every minute for broken model presets; lacks backoff logic. |
| **[#7514](https://github.com/HKUDS/nanobot/issues/7514)** | Critical | `exec_session` input bypasses workspace restrictions, allowing model-driven shell commands to escape the sandbox. |
| **[#7618](https://github.com/HKUDS/nanobot/issues/7618)** | Medium | A single invalid UTF-8 byte in `memory/history.jsonl` breaks the entire Dream history journal, making it unreadable and unwritable. |

Notably, **#7514** has a corresponding closed PR (#7612) that addresses stale autosaves, suggesting a pattern of input sanitization fixes, but the core `exec_session` bypass remains unmerged.

### 6. Feature Requests & Roadmap Signals
User demand is shifting toward polish and multi-provider flexibility:
- **DropRouter integration** (#7620) signals a desire for simplified, multi-lab model routing without the overhead of managing custom providers.
- **Search result highlighting** (#7581 / #7616) indicates users want a more intuitive, visual navigation experience within long conversation histories.
- The ongoing Svelte 5 rewrite (#7607) and the visual refactor (#7615) suggest a roadmap focused on modernizing the tech stack and accessibility (WCAG contrast), rather than adding core AI capabilities.

### 7. User Feedback Summary
Users are reporting two distinct categories of frustration:
- **Reliability**: Idle sessions crashing due to bad model configs (#7621) and workspace restriction bypasses (#7514) erode trust in the assistant's safety boundaries.
- **Usability**: UTF-8 corruption in history files (#7618) causes data loss fear, while narrow-screen focus bugs (#7613) disrupt the flow of long sessions.
- **Satisfaction**: The WebUI visual refinements and Svelte migration are well-received signals that the maintainers are listening to the community's desire for a polished, stable interface.

### 8. Backlog Watch
Several important items have stalled or require maintainer triage:
- **#7514** (exec_session workspace bypass): Over 4 days old, critically impacts security model. No fix PR merged despite the related autosave fix.
- **#7621** (idle compaction backoff): Newly opened, but the pattern of retrying without backoff is a known anti-pattern in session management.
- **#7622** (dead code removal): Open since today; a necessary cleanup PR that should be straightforward for maintainers to merge to reduce technical debt.
- **#7618** (UTF-8 history corruption): Newly opened; the reporter notes that `json.JSONDecodeError` is already caught in `MemoryStore._iter_entries`, suggesting the fix may be a simple validation layer addition rather than a rewrite.

**Project Health Assessment:** NanoBot is in a healthy but high-maintenance state. The merge rate is robust, and the move to Svelte 5 signals a strategic refresh. However, the cluster of bugs related to model handling, workspace security, and data integrity suggests the core Python gateway is under stress from edge-case user inputs. Immediate attention to #7514 and #7621 is recommended to prevent user frustration and potential security incidents.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

Here is the structured project digest for Hermes Agent as of 2026-12-27.

### 1. Today's Overview
Hermes Agent experienced high activity on 2026-12-27, with 12 new issues and 24 merged PRs pushed in the last 24 hours. The project is in an active development cycle, evidenced by three canary releases today (v1.1.1+canary variants). The volume of merge activity suggests a push toward stabilizing the v1.1.1 canary build ahead of a potential stable release, though the issue queue remains dense with active bugs.

### 2. Releases
**Three new canary releases were published on December 26, 2026:**
*   **v1.1.1+canary.20261226T205946Z-v1.1.1**
*   **v1.1.1+canary.20261226T064437Z-v1.1.1**

Both releases share the version tag `v1.1.1`. As these are canary builds, they represent the leading edge of development. No explicit breaking changes or migration notes are listed in the release metadata, but the frequency of releases suggests active feature integration and bug fixing ahead of a stable v1.1.1 tag. Users on older stable versions (e.g., v1.0.0) should anticipate API or behavioral changes reflected in the canary builds.

### 3. Project Progress
A significant push of merged PRs occurred today, totaling 24 closures across the last 24-hour window. Key advancements include:
*   **Tool & Terminal Safety:** PR #155954 and #155957 refined approval prompts to handle bash overwrite redirects (`>|`) and syntax checks (`bash -n`), improving safety for local tool execution.
*   **Desktop UX Polish:** PR #168357 addressed a minor but noticeable UI glitch where composer hints persisted over line-break drafts.
*   **Compaction & Stability:** PR #177011 fixed stale overflow clamps that persisted after model updates, preventing potential state corruption.
*   **Gateway & Routing:** PR #177098 resolved a config and plugin discovery deadlock, critical for multi-profile setups.

### 4. Community Hot Topics
The most discussed issues today centered on stability and provider compatibility:
*   **The "Vanishing Reply" Bug (Issue #168326):** With 9 comments, this is the most active bug report. It describes a race condition on Windows Desktop where rendered replies vanish at turn end, triggered by gateway-injected turns. This indicates a significant UI/state management fragility in the desktop client.
*   **MCP Discovery Failures (Issues #166580 & #174541):** Two separate but related issues (6 and 3 comments respectively) report that editor MCP handshakes fail with `acp_mcp_discovery_failed` errors, often crashing sessions when external MCP servers cold-start or become unavailable. This represents a major blocker for editor-integrated workflows.
*   **Secret Redaction Gap (Issue #176977):** A security-focused issue with 4 comments highlights that Cloudflare's newer API token formats (`cfat_`, `cfut_`) are not redacted, potentially leaking secrets in plain text to the model context.

### 5. Bugs & Stability
Today saw a surge in bug reports, several of which are critical for daily driver stability:
*   **Critical Crashes:** Issue #173852 reports a `Exit 126` crash during `message_agent` fan-out on Windows 11, rendering the bot unable to deliver DMs.
*   **Provider Failures:** Issue #177102 describes `hermes chat -q` hanging with `exit 124` on a custom OpenAI-compatible provider (Phala), despite direct `curl` success, suggesting a timeout or handshake issue in the HTTP client layer.
*   **Tool Looping:** PR #177096 addressed a model getting stuck repeating the same tool call, a issue fixed by adding loop detection for tool calls specifically.

### 6. Feature Requests & Roadmap Signals
Feature development is active, with several PRs adding new capabilities:
*   **Provider Expansion:** PR #177100 adds the "Gab AI" model provider to the catalog, following the pattern of community-submitted provider plugins.
*   **Skill Additions:** PR #177097 introduces an optional "kanban-ticket-system" skill, automating task tracking within Hermes Kanban.
*   **Corrective Retries:** Issue #166971 requests bounded corrective retries on HTTP 400 `tool_use_failed` errors, a feature likely needed for compatibility with providers like Groq that validate tool syntax server-side.

### 7. User Feedback Summary
User feedback today paints a picture of a powerful but fragile system. The most prominent pain points are:
*   **Desktop Rendering:** The "vanishing transcript" issue (#168326) is the most visible frustration, breaking the feedback loop for long-running tasks.
*   **MCP Reliability:** Editor sessions becoming bricked by unresponsive MCP servers (#166580, #174541) is the most significant functional blocker, rendering the agent unusable for code-editing tasks until the server recovers.
*   **Provider Friction:** Custom provider setups (#177102) and token redaction gaps (#176977) indicate a user base that is experimenting with diverse infrastructure but hitting compatibility walls.

### 8. Backlog Watch
Several long-standing issues remain active and require maintainer triage:
*   **Issue #173053 (Approvals System):** Created on Dec 19, this feature request for "one-shot, argument-bound confirmations" is critical for user trust and safety but has seen limited progress in the last week.
*   **Issue #79100 (Length Counter):** Open since August 2026, this bug regarding the length-continuation counter not resetting after tool-call recovery is a latent stability issue that could cause unpredictable model behavior during long-horizon tasks.
*   **PR #151669 (Cron Excerpt):** Open since Nov 9, this fix addresses a massive prompt leak in cron completion excerpts. Despite being open for weeks, it remains a high-priority fix for anyone using Hermes Agent for automated background tasks.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

Here is the PicoClaw project digest for 2026-12-27.

### **1. Today's Overview**
PicoClaw shows minimal activity today, with only a single merged closed PR and one open issue updated. The project appears to be in a maintenance or stabilization phase rather than active feature development. The open issue (#3495) highlights a critical logic flaw in the interceptor system where error conditions are ignored, potentially leading to unstable agent behavior. Despite the low volume of updates, the activity suggests the maintainers are addressing specific reliability concerns rather than pushing new capabilities.

### **2. Releases**
No new releases were published today. The project has no tagged releases listed in the latest data, indicating that the current development state is likely tied to the `main` branch or specific development branches. Users are running the latest commit or development state directly from the repository.

### **3. Project Progress**
The most significant progress today was the merging of **PR #423**, a Work-in-Progress enhancement for a "base multi-agent collaboration framework." This PR introduces a Blackboard system for shared context pooling, agent handoff mechanisms, and discovery tools. It builds upon the provider protocol refactor (#213) and model fallback chain (#131), suggesting the project is maturing its infrastructure for complex multi-agent orchestration rather than single-agent tasks.

### **4. Community Hot Topics**
The community's current focus is dominated by **Issue #3495**, which has garnered 4 comments since creation on Dec 14. The issue reports a critical bug in the `HookManager.BeforeTool` logic: when a `ToolInterceptor` errors or times out, the system incorrectly returns `HookActionContinue`, allowing the tool call to proceed despite the failure. This is the opposite of the expected behavior, where a healthy interceptor returning `HookActionDenyTool` should block execution. The discussion likely centers on fixing the interceptor priority and error handling logic to ensure failure states are properly propagated.

### **5. Bugs & Stability**
The primary stability concern is **Issue #3495**. The bug describes a scenario where interceptor timeouts or errors are silently ignored, effectively bypassing security or validation checks intended for `BeforeTool` hooks. Currently, no fix PR exists for this issue; the community is actively discussing the flaw. This bug is rated as high severity as it undermines the reliability of the hook system, potentially allowing invalid or dangerous tool calls to execute.

### **6. Feature Requests & Roadmap Signals**
The merged PR #423 serves as the primary roadmap signal. It signals a shift towards **multi-agent operability**. Features like the "Blackboard" shared context pool and "agent handoff" indicate that the roadmap is focusing on enabling multiple AI agents to cooperate, share state, and delegate tasks. Users requesting capabilities for agent teams or distributed AI workflows should monitor this PR's development, as it appears to be the primary vehicle for new functionality.

### **7. User Feedback Summary**
User feedback, as reflected in the open issue, centers on **hook reliability and interceptor logic**. The community expects that when an interceptor fails or times out, the system should halt the process (`HookActionDenyTool` behavior), not continue it. There is a clear demand for more robust error handling within the hook architecture. The lack of new releases suggests users are currently integrating the existing, potentially unstable, hook system into their workflows and reporting these edge-case failures.

### **8. Backlog Watch**
**Issue #3495** (created Dec 14) is the critical backlog item requiring immediate maintainer attention. Despite being open for 12 days and receiving community input, it has not been resolved. Additionally, **PR #423** (created Feb 18) remains in a "WIP" state. Although merged today, the "WIP" label and the February creation date suggest it is a large, complex feature that may need further refinement or testing before being considered stable for general use. Maintainers should verify that the multi-agent framework integration does not reintroduce the interceptor bugs outlined in #3495.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw Project Digest
**Date:** 2026-12-27
**Source:** [github.com/qwibitai/nanoclaw](https://github.com/qwibitai/nanoclaw)

## 1. Today's Overview
NanoClaw continues its active development cycle, with 11 Pull Requests merged or closed and 1 new Issue opened in the last 24 hours. The project demonstrates robust maintenance velocity, focusing on timezone handling, signal integration, and cross-platform bridge fixes. Despite the holiday period (Christmas Day and Boxing Day activity), the maintainer community remains responsive, merging critical bug fixes and documentation updates. The open Issue count stands at 1, indicating a healthy backlog management state.

*   **Activity Assessment:** High. The volume of merged PRs (11) against a single new Issue suggests strong development momentum and efficient review processes during the festive season.

## 2. Releases
No new releases were published in the last 24 hours. The project remains on its most recent release cycle.

## 3. Project Progress
Significant progress was made across several integration areas today. The most notable merge is **PR #4761**, which fixes timezone handling by accepting all official IANA link names (e.g., `Asia/Istanbul`, `America/Montreal`) and simplifying the task create help command. This improves developer ergonomics and system reliability for global deployments.

Additional closed PRs addressed critical integration bugs:
*   **PR #4544**: Fixed signal attachment delivery, allowing agents to read inbound images and files.
*   **PR #4768**: Fixed message freshness tracking, preventing idle containers from stalling on late-delivered messages.
*   **PR #4767**: Fixed WhatsApp `/reject-with-reason` command handling.
*   **PR #4769**: Updated setup documentation headers.

## 4. Community Hot Topics
The most discussed item is **Issue #4665** ("add-supermemory-tool: recall by meaning for each agent group"), created on 2026-12-11 and updated recently (2026-12-26). With 1 comment and 0 upvotes, it highlights a growing demand for semantic memory retrieval. Users are seeking a way for agents to recall information "by meaning" rather than relying on keyword matching or file links, indicating a need for advanced knowledge graphs or vector search integration within agent groups.

The most active PRs today are the timezone and signal fixes (#4761, #4544, #4768), reflecting community focus on infrastructure reliability.

*   **Link:** [Issue #4665](https://github.com/nanocoai/nanoclaw/issues/4665) - Semantic recall feature request.
*   **Link:** [PR #4761](https://github.com/nanocoai/nanoclaw/pull/4761) - IANA timezone acceptance.

## 5. Bugs & Stability
Stability improvements were a major focus today, with three bug-fix PRs merged:
*   **PR #4768** ("fix(host): measure message freshness from receipt, not platform time") is critical for container lifecycle management, ensuring agents do not incorrectly idle due to platform timestamp lag.
*   **PR #4544** ("fix(signal): inline inbound attachments") resolves a long-standing issue where Signal attachments were inaccessible to agents due to host-path exposure.
*   **PR #4767** ("fix(channels): /reject-with-reason answers the card without its ellipsis") fixes WhatsApp/iMessage UX bugs.

No critical crashes or regressions were reported in the 24h window; the merged fixes represent a proactive approach to stability.

## 6. Feature Requests & Roadmap Signals
Beyond Issue #4665, the codebase shows a trend toward improving integration boundaries. The **agent-images** PR #4766 highlights the continuous hardening of the agent container environment, updating to a hardened image `v2026.11.0-20261226T0543`. This suggests a roadmap focus on security and stability "under the hood" alongside user-facing features. The semantic memory request in #4665 is the primary user-driven roadmap signal at present.

## 7. User Feedback Summary
User feedback, as evidenced by the PR activity, centers on two pain points:
1.  **Integration Interoperability:** Users struggle with cross-platform file delivery (Signal, WhatsApp, Teams) where attachments are dropped or paths are inaccessible to the agent container. The merged PRs #4544 and #4765 directly address this.
2.  **Timezone & Localization:** Developers face friction with timezone inputs, which PR #4761 resolves by standardizing IANA support.

Overall satisfaction appears high regarding bug fixes, while feature requests like semantic memory indicate an evolving user base pushing toward more autonomous agents.

## 8. Backlog Watch
Several important long-unanswered items require maintainer attention:
*   **Issue #4665** (Created 2026-12-11): The semantic memory recall feature has been open for over two weeks with no maintainer response or PR activity, despite being marked as `triage/unresolved`.
*   **PR #4765** (Created/Updated 2026-12-26): A critical Teams bridge fix for captioned file delivery was merged the same day it was created, but similar pending channel fixes (e.g., #4416 from Nov 16, #3752 from Sep 09) remain open, suggesting a backlog of WhatsApp/Teams refinements.
*   **PR #4544** (Created 2026-11-23): The Signal attachment fix has been open for over a month, though it was finally merged today, indicating a pattern of delayed integration fixes.

**Maintainer Priority:** Addressing the semantic memory feature (#4665) and reviewing the stalled channel/PR backlog from late 2026.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

**IronClaw Project Digest**
*Generated on: 2026-12-27*
*Source: github.com/nearai/ironclaw*

### 1. Today's Overview
The IronClaw project exhibited minimal activity on 2026-12-27, with only a single issue update recorded in the last 24 hours. The repository remains in a state of low maintenance, characterized by an open security reporting gap and no merged pull requests. The overall project health assessment indicates a period of stagnation, with development focus seemingly shifted toward addressing long-standing structural concerns rather than active feature implementation.

### 2. Releases
No new releases were published today. The most recent version remains 1.4.1. There are no documented release notes or changelogs available for the current cycle, suggesting a pause in the formal release process.

### 3. Project Progress
No pull requests were merged or closed today. The merge queue is currently empty, indicating that code integration has halted. The last merged contributions likely occurred prior to this reporting period, as no merge activity was detected in the latest 24-hour window.

### 4. Community Hot Topics
The most significant community activity centers on Issue #8184, titled "[OPEN] Private channel needed to report a security issue (1.4.1)." Created and updated on 2026-12-26, this issue currently holds zero comments and zero upvotes. The underlying need is critical: the reporter requires a private channel to submit a security vulnerability for the Reborn runtime, noting that the repository lacks a SECURITY.md file and that private vulnerability reporting is disabled. This issue highlights a persistent gap in the project's security governance, tracing back to Issue #6000, which has been open since July and queries how to report security bugs.

*   **Link:** [nearai/ironclaw Issue #8184](https://github.com/nearai/ironclaw/issues/8184)

### 5. Bugs & Stability
No bugs, crashes, or regressions were reported today. The sole open issue (#8184) is feature-oriented regarding security infrastructure rather than a code defect. Consequently, there are no severity-ranked stability concerns for this reporting period, and no fix PRs exist for issues updated today.

### 6. Feature Requests & Roadmap Signals
The primary roadmap signal is the demand for a private security reporting mechanism. Beyond this, the open issue #6000 (referenced above) continues to serve as a foundational question for the community regarding contribution and bug reporting workflows. No other user-requested features or roadmap predictors are evident from today's data, as activity is confined to the security channel inquiry.

### 7. User Feedback Summary
User feedback, as reflected in the latest issues, centers on operational friction and security accessibility. The primary pain point is the inability to report security vulnerabilities due to the absence of a SECURITY.md file and disabled private reporting. This suggests a dissatisfaction with the current onboarding and contribution workflow, particularly for external security researchers. The lack of response or resolution to these structural questions may be contributing to a perceived lack of maintainer engagement.

### 8. Backlog Watch
Several long-unanswered items require maintainer attention:
*   **Issue #8184:** Open since 2026-12-26, requesting a private channel for security reports. No comments or activity since creation.
*   **Issue #6000:** Open since July 2026, serving as the original query for reporting mechanisms. This issue has remained unresolved for several months, representing a significant backlog item regarding project governance and contributor onboarding.

*Analysis:* The backlog reflects a disconnect between the project's technical development and its community management infrastructure. The maintainers are urged to address the security reporting gap and clarify the contribution workflow to restore community trust and facilitate future development.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI Project Digest
**Date:** 2026-12-27

### 1. Today's Overview
LobsterAI exhibits moderate development activity today, with a primary focus on security and foundational feature additions. Two issues and two pull requests were updated within the last 24 hours. The project has successfully addressed a high-severity dependency vulnerability while simultaneously advancing native Git worktree integration, indicating a balance between maintenance and feature development. The overall project health appears stable, though the discovery of the Windows remote service limit bug warrants attention for cross-platform reliability.

[GitHub Repository](https://github.com/netease-youdao/LobsterAI)

### 2. Releases
No new releases were published today. The latest release history remains unchanged from the previous cycle.

### 3. Project Progress
**Merged/Closed PRs:** Two pull requests were merged/closed today, representing critical maintenance and feature work.
*   **#3597:** A security update bumping `sharp` from `0.34.5` to `0.35.5` to resolve a high-severity vulnerability (GHSA-f88m-g3jw-g9cj) within the `SKILLs/pptx` module. This was automatically discovered and submitted by the Skytale bot.
*   **#3596:** A feature PR adding a native **Worktree** option to the home composer for new sessions started in a Git repository. This option is gated on the official `@deepseek-ai/dsh-experimental-forge-bundle` being enabled, providing users with the ability to run sessions in independent Git worktrees.

### 4. Community Hot Topics
The most active discussions today center on two distinct areas: security and Git workflow integration.
*   **Security Vulnerability (PR #3597):** This is the most technically critical item, addressing a high-severity vulnerability in the image processing library `sharp`. The community's quick response via the automated Skytale bot highlights the project's reliance on up-to-date dependencies.
*   **Native Git Worktree Feature (PR #3596):** This PR, authored by Potterluo, is the most discussed feature request. It adds a native "Worktree" option to the new session composer, allowing developers to initialize sessions within independent Git worktrees. This is directly linked to Issue #3595, which requests the same functionality for the native new session interface.
    *   *Link:* [PR #3596](https://github.com/netease-youdao/LobsterAI/pull/3596) | [Issue #3595](https://github.com/netease-youdao/LobsterAI/issues/3595)

### 5. Bugs & Stability
Two bugs were reported today, one of which is a critical stability issue for Windows users.
*   **#3594 [Bug] Windows remote service unavailable:** This is the most severe bug reported. Users on Windows x64 are experiencing a permanent "Remote service temporarily unavailable" status. The root cause is the network worker child process being killed because its RSS memory usage (~260 MiB) exceeds a hardcoded 192 MiB limit on the first heartbeat. Interestingly, account sign-in and LLM agent tasks function normally, suggesting the issue is specific to the remote control network worker process.
*   **#3595 [Feature] Native worktree for new sessions:** While currently framed as a feature request, this issue is directly related to the stability and usability of the Git integration work being done in PR #3596.

### 6. Feature Requests & Roadmap Signals
The primary roadmap signal today is the implementation of native Git worktree support.
*   **Native Worktree Option:** PR #3596 and Issue #3595 signal a clear demand for developers to manage multiple branches or wip states without cloning separate repositories. The feature is opt-in, requiring the `@deepseek-ai/dsh-experimental-forge-bundle`. This suggests a phased rollout approach where advanced Git features are available but not forced upon all users. This is likely to be a significant feature in the next stable release cycle.

### 7. User Feedback Summary
User feedback today reveals a dichotomy between **power users** and **general users**.
*   **Power Users** are actively requesting and testing native Git worktree integration (#3595/#3596), seeking tighter coupling between their IDE/LobsterAI sessions and their version control workflow.
*   **Windows Users** are facing a hard wall with the remote service (#3594), where the application becomes effectively unusable for remote control tasks due to an out-of-memory kill condition. This indicates a need for more adaptive memory management or configurable limits for the network worker process on Windows.

### 8. Backlog Watch
Several items require maintainer triage and attention:
*   **#3594 (Windows RSS Limit):** This bug has 1 comment and is blocking remote functionality for a significant user base (Windows x64). A maintainer needs to decide whether to increase the hardcoded limit, implement dynamic memory scaling, or refactor the network worker architecture.
*   **#3595 (Native Worktree):** Despite being a feature request, it has 3 comments and is blocking the usability of the new Git session flow for developers. Maintainers should coordinate with the author of PR #3596 to ensure the feature merges successfully and the documentation is updated.
*   **#3597 (Security Patch):** Although a bot-generated PR, a maintainer must approve and merge this update to keep the dependency chain secure.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

**Moltis Project Digest**
**Date:** 2026-12-27
**Data Source:** GitHub API (moltis-org/moltis)

### 1. Today's Overview
The Moltis project exhibits low but focused activity for the snapshot date of 2026-12-27. The issue queue received a single new bug report regarding MCP tool accessibility for subagents, while the pull request pipeline saw three new entries entered in the last 24 hours, though none have been merged yet. No new releases were published. Overall, the project health appears stable, characterized by a steady influx of feature work and targeted bug fixes, but with a current lack of merge activity suggesting a possible review bottleneck or development pause ahead of a release cycle.

### 2. Releases
No new releases were published in the observed period. The repository remains on its previous release cycle. Users should expect the current stable version to continue receiving incremental improvements via the open PRs rather than a formal point release at this time.

### 3. Project Progress
No Pull Requests were merged or closed within the last 24 hours. The three newly opened PRs represent the current development focus:
*   **PR #1330:** Feature to ingest inbound document attachments in Discord, resolving prior issues where non-audio/image files were dropped.
*   **PR #1329:** Fix for Signal integration, addressing a health check JSON parsing error that prevented channel startup.
*   **PR #1327:** Addition of a Gemini speech-to-text provider, expanding voice note transcription capabilities beyond the Google Cloud provider.

### 4. Community Hot Topics
The most active discussion thread is **Issue #1427** (Created/Updated: 2026-12-26), which reports that MCP (Model Context Protocol) tools are unavailable to subagents spawned via the `spawn_agent` function. With zero comments and no thumbs-up, the issue has not yet garnered community traction, but it highlights a functional gap in the agent spawning workflow. Among the PRs, **#1330** and **#1329** are the most significant, addressing long-standing integration bugs with Discord and Signal respectively, indicating a push toward stabilizing communication channel reliability.

### 5. Bugs & Stability
The primary stability concern today is **Issue #1427** regarding MCP tool unavailability for subagents. This is currently the only open bug reported in the last 24 hours. Importantly, no fix PRs exist for this issue yet; development attention will be required to determine if the limitation stems from the spawning mechanism or the tool propagation logic. The Signal fix in **PR #1329** is a positive signal for stability, resolving a crash caused by an empty health check response.

### 6. Feature Requests & Roadmap Signals
The three open PRs serve as the primary indicators of near-term roadmap direction:
*   **Voice Integration:** **PR #1327** adds Gemini STT, suggesting a roadmap focus on multimodal voice capabilities and reducing dependency on Google Cloud keys.
*   **Discord Rich Media:** **PR #1330** completes the Discord attachment pipeline, indicating a goal to make the agent a fully capable document consumer within chat environments.
*   **Signal Reliability:** **PR #1329** underscores the importance of robust low-level channel management.

### 7. User Feedback Summary
User feedback, as reflected in the latest activity, centers on two pain points: **inter-agent communication** (subagent tool access) and **integration reliability** (Discord file handling and Signal startup failures). The community appears active in contributing code (three new PRs in a day), but satisfaction may be hampered by the current merge delay. The lack of new releases suggests users are testing bleeding-edge features from the PRs rather than waiting for formal version bumps.

### 8. Backlog Watch
**Issue #1427** is the critical backlog item requiring immediate maintainer triage. Despite being created recently, its impact on the core `spawn_agent` functionality makes it a blocker for users relying on subagent hierarchies. Additionally, the three open PRs (#1330, #1329, #1327) have been open for approximately one month (since late November) without merger. These represent "needs review" items that, if merged, would significantly advance the project's feature set and stability. Maintainer attention is recommended to unblock these contributions.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest

**Generated on:** 2026-12-27

## 1. Today's Overview
The CoPaw project (agentscope-ai/QwenPaw) shows moderate activity with 8 new issues and 10 PR updates in the last 24 hours. The issue queue is currently hot, dominated by user-facing bugs affecting decision model compaction, MCP server connections, and session stability. PR activity indicates steady feature progression, particularly around console enhancements and local model management. Despite the volume of activity, no new releases were published today, suggesting the team is focused on stabilizing and iterating on existing functionality rather than major version bumps.

## 2. Releases
No new releases were published today. The latest release remains v2.3.1.post1 (as referenced in issue #9505). Given the absence of new releases and the presence of several critical bugs (most notably #9496 and #9508), the next stable release will likely target compaction and scroll context fixes.

## 3. Project Progress
**Merged/Closed PRs:** 1 PR was merged/closed today (#8649), which adds llama.cpp GPU controls and runtime auto-update to QwenPaw Local. This is the first of three related PRs (#8647, #8648, #8649) forming a cohesive local-models feature set.

**Features Advanced/Fixed:**
- **Local Model Management:** PR #8649 merged, paving the way for MLX and console GPU controls in subsequent PRs.
- **Console Enhancements:** PR #9425 (opt-in unified chat with run recovery) and #9417 (full-duplex voice chat with agent handoffs) were updated, indicating active development on the web console experience.
- **Agent Runtime:** PR #8770 fixed a background startup race condition where submitted chats would hang against an incomplete workspace.

## 4. Community Hot Topics
The most discussed issues today reflect user frustration with stability and "hidden" behaviors:

- **#9496 [Bug]: Decision model compaction never drops** (11 comments) — The top issue. Users report that `decision_compact_config` fails to compact evidence, keeping all items because the ReMe phrasing causes the decision model to answer "keep" for evidence it should裁掉. This is a core reasoning bug affecting long-horizon tasks.
- **#9508 [Bug]: Scroll context keeps user-message inline base64 media** (1 comment) — A session-stability issue where base64-encoded media persists in the scroll context, preventing efficient compaction and potentially stalling sessions.
- **#9410 [Bug]: MCP server connection to GitHub repo fails** (8 comments) — Repeated 503 errors when querying tools from the MCP GitHub client, rendering the feature unusable for many.
- **#9506 [Bug]: Web App login loop** (1 comment) — Users get stuck in a sign-in loop on the mobile web beta (`/m`), despite successful email authentication.

## 5. Bugs & Stability
**Critical:** 
- **#9496** (Decision compaction): High severity. The decision model never compacts, leading to context bloat and performance degradation. No fix PR exists yet; the root cause is in the ReMe question phrasing.
- **#9508** (Scroll context media): High severity. Inline base64 media prevents compaction triggers from firing effectively, risking session stalls.

**Medium:**
- **#9410** (MCP GitHub connection): Blocks tool usage from the GitHub integration.
- **#9505** (Scrolling jumps): UI regression causing viewport jumps in long sessions.
- **#9506** (Login loop): Authentication blocker for the web app.

**Low:**
- **#8646** (MLX/GPU controls): Feature gap; users cannot see or control GPU offload on Apple Silicon.

## 6. Feature Requests & Roadmap Signals
- **#9373** (Skill pool sorting): A usability enhancement for the skill library, requesting sort buttons for large lists. This aligns with typical console UX improvements.
- **#8476** (thinking_level in JobRuntimeSpec): A per-job reasoning control feature for cron jobs, recently opened and under review.
- **Full-duplex voice chat** (PR #9417) and **opt-in unified chat** (PR #9425) are the most visible roadmap items, focusing on rich communication modes.

## 7. User Feedback Summary
Users are experiencing a mix of **power and friction**. The platform's capability to handle complex tasks (evidence compaction, MCP integration, voice chat) is acknowledged, but several "deal-breaker" bugs are reported:
- **Satisfaction:** High for the core agent reasoning and console interface when stable.
- **Dissatisfaction:** Severe frustration with compaction failures (#9496), MCP connectivity (#9410), and web auth loops (#9506). The decision model compaction bug is particularly concerning as it undermines a key efficiency feature.
- **Use Cases:** Heavy users are running multi-day sessions with tool-heavy histories, making the compaction and scroll context bugs feel "critical" rather than cosmetic.

## 8. Backlog Watch
- **#9496** (Decision compaction): Open since Dec 25, 11 comments. No maintainer fix yet. This is the highest-priority item to watch, as it affects the core "memory" efficiency of the system.
- **#9410** (MCP GitHub): Open since Dec 21, 8 comments. A blocking bug for the GitHub integration; needs maintainer triage.
- **#8646** (MLX/GPU controls): Open since Nov 9, 1 comment. A long-standing feature request/gap for Apple Silicon users; the related PRs (#8647, #8648, #8649) are in flight but not yet complete.
- **#9453** (Security scanning for skills): Open since Dec 23, under review. Addresses prompt injection and remote payload risks in skills—a necessary but less visible stability improvement.

### Key Links
- Repository: https://github.com/agentscope-ai/CoPaw
- Issues: #9496, #9508, #9410, #9506
- PRs: #8649 (merged), #9425, #9417

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest - 2026-12-27

## 1. Today's Overview
ZeroClaw remains in active development with significant recent momentum. The project recorded 13 issue updates and 50 PR updates in the last 24 hours, indicating high maintainer activity. Five new PRs were merged/closed today, while 13 open issues were updated, including two bugs reported today. The merge activity demonstrates continuous refinement across core runtime, channel integrations, and provider systems, though the absence of new releases suggests the project is in a steady-state development cycle rather than a release preparation phase.

## 2. Releases
No new releases were published today. The latest open issue (#12712) serves as the project's roadmap to v1.0.0, replacing the previous version plan in FND-001. Without a tagged release, the project operates on the `master` branch, with development occurring through the pull request workflow.

## 3. Project Progress
Five PRs were merged/closed today, advancing several subsystems:
- **PR #13723**: Fixed SOP step number collision after deletion in the web dashboard.
- **PR #13729**: Fixed Bedrock image marker parsing to prevent text duplication when brackets are unclosed.
- **PR #13742**: Moved loop notes out of the system prompt to improve agent behavior.
- **PR #13758**: Distinguished missing cache-read counts from reported zero in the cost ledger.
- **PR #13757**: Fixed LocalWhisper transcription provider to send the language hint.

Additional PRs addressed channel-specific text formatting issues for Signal, Slack, and Lark, ensuring mention placeholders and escaped characters are properly decoded.

## 4. Community Hot Topics
The most discussed issue is #13549 ("Channel turns re-prefill the whole conversation on every message"), with 5 comments, highlighting a critical session management bug affecting Mattermost, Telegram, and other channel backends. Issue #9940 regarding cron delivery channel resolution also garnered attention with 5 comments. Among PRs, #13101 ("restrict announce delivery to the agent's peer groups") and #13670 ("keep stable user turn ahead of volatile context to preserve KV cache") are high-risk security and performance fixes with 0 comments but significant impact on agent reliability and data privacy.

## 5. Bugs & Stability
Today saw three new bug reports:
- **#13722**: SOP step number editing blocks after deleting a middle step (Severity: S1 - workflow blocked).
- **#13728**: Bedrock provider repeats user text when `[IMAGE:` marker is unclosed (Severity: S3).
- **#13738**: WhatsApp Web document attachments not persisted to workspace (Severity: not ranked, but data loss risk).

Several critical bugs have associated fix PRs: #13723 resolves the SOP issue, #13729 fixes the Bedrock parser, and #13736/#13738 address WhatsApp document persistence. However, #13549 and #13632 (reply pacing ignoring direct messages) remain open with no merge PRs identified in the latest 20 items.

## 6. Feature Requests & Roadmap Signals
Roadmap item #12712 outlines the path to v1.0.0, with recent PRs indicating focus on execution scope composition (#13083), cron delivery enhancements (#13720, #13101), and channel stability. The active work on session scoping and turn context management suggests the project is refining its core agentic flow ahead of a stable release. Features like Nostr delivery integration and peer-group announce restrictions show the roadmap expanding into decentralized communication patterns.

## 7. User Feedback Summary
Users are experiencing persistent session state issues—conversation history re-prefilling on every message—and channel-specific text corruption (Bedrock image markers, Slack/Signal/Lark mention placeholders). Cron-driven agents report missing provider prompt-cache affinity when running outside session scopes. The web dashboard SOP editor bug (#13722) represents a blocking workflow issue for process documentation users. Overall, satisfaction is hindered by state management bugs and provider integration edge cases, though the high PR merge rate suggests rapid issue resolution.

## 8. Backlog Watch
- **#13549**: Open 6 days, 5 comments—channel turn context re-prefilling bug needs maintainer triage.
- **#9940**: Open 137 days, 5 comments—cron delivery channel resolution flaw marked high priority; no fix PR visible in recent activity.
- **#13632**: Open 3 days, 4 comments—reply pacing interfering with direct message responses; requires repro investigation.
- **#13083**: Open 22 days, no comments—large scope PR composing execution scopes; author may need follow-up to unblock merging.

*Data sourced from GitHub API for zeroclaw-labs/zeroclaw on 2026-12-27. All links point to github.com/zeroclaw-labs/zeroclaw.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*