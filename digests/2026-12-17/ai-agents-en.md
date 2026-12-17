# OpenClaw Ecosystem Digest 2026-12-17

> Issues: 141 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-17 05:30 UTC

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
**Date:** 2026-12-17

#### 1. Today's Overview
OpenClaw exhibits intense development momentum, processing 500 PRs and 141 issues within the last 24 hours. The project is currently in a state of high-velocity refinement, with two new beta releases (v2026.12.15-beta.3 and v2026.12.13) shipped alongside a flurry of critical bug fixes. Activity is heavily concentrated on the gateway, CLI, and memory subsystems, indicating a focus on stabilizing the core platform while iterating on developer experience. The volume of closed PRs suggests a push toward reducing technical debt and preparing for the next stable milestone.

#### 2. Releases
**v2026.12.15-beta.3** (Latest)
*   **Highlights:** The Gateway now starts reliably even with large session stores and when background prewarming interrupts model preparation. Fixes session state management and startup crashes on constrained ARM64 hosts.
*   **Breaking Changes/Migration:** None explicitly noted in the highlights, though the release addresses critical startup stability issues.

**v2026.12.13**
*   **Changes:** Contains 162 commits and 121 pull requests from 49 contributors, consolidating recent fixes and features.

#### 3. Project Progress
**Merged/Closed Activity (Top Trends):**
*   **Gateway & CLI Stability:** Significant focus on fixing startup sequences and update rituals. PR #217775 closed, preserving reviewer custody in chat approvals. PR #225350 closed, ensuring refused dry runs don't corrupt update history.
*   **Memory & Knowledge Base:** A cluster of closed PRs (#225495, #225492, #225489) advanced the memory-core subsystem, specifically improving cold recall, first-turn recall, and correction workflows for knowledge bases.
*   **Google Plugin:** PR #225311 merged support for Gemini Decision 2 for typed evaluations.

**Notable Open PRs:**
*   **#225625:** Fixes gateway setup delivery retries to bind to the current enrollment, solving WebSocket delivery inconsistencies.
*   **#225542:** Fixes CLI video generation to stop overwriting existing files at derived output paths.

#### 4. Community Hot Topics
*   **Issue #192547 (33 comments):** "Reduce Gateway startup memory on constrained ARM64 hosts." This is the most discussed issue, reflecting user pain points regarding resource-constrained deployment (1GiB limit, V8 limits). The community is actively debugging memory allocation during Gateway initialization.
*   **Issue #170997 (14 comments):** Feature request for a CJK bigram tokenizer for memory search. Highlights the need for better CJK language support in semantic search, a common request for non-English deployments.
*   **PR #222738:** "Fix(talk): list enabled streaming transcription providers before first use." Resolves a catalog visibility issue where disabled providers were hidden, improving the onboarding experience for new users.
*   **PR #223471:** "Fix(ui): show full MCP App confirmation content." A security-focused fix ensuring users see full approval content, preventing UI truncation attacks.

#### 5. Bugs & Stability
**Critical & High Severity (Active):**
*   **#192547 (🦪 silver shellfish):** Gateway crash-loop on ARM64 under 1GiB memory limit. *Status: Open, high impact.*
*   **#181120 (🦪 silver shellfish):** macOS Gateway main thread blocked closing a worker MessagePort. *Status: Open, beta blocker.*
*   **#192688 (🐚 platinum hermit):** Empty final text in group turns posts error messages instead of staying silent. *Status: Open.*
*   **#213334 (🦞 diamond lobster):** Update ownership detection fails for npm global installations on Windows. *Status: Open, release blocker.*

**Fixed/Closed Recently:**
*   **#224905:** `openclaw update` no longer restarts the Gateway after Ctrl-C when running. (Closed)
*   **#223466:** Discord progress tracking now follows reaction adds instead of tool-start notifications. (Closed)

#### 6. Feature Requests & Roadmap Signals
*   **CJK Tokenizer (Issue #170997):** The demand for a `bigram` tokenizer over the current `trigram` option indicates a roadmap need for precise CJK query matching. This is likely a candidate for the next feature cycle.
*   **Contextual Reaction Feedback (Issue #191203):** An RFC requesting a supported way for agents to interpret reactions as conversational feedback (rather than emoji commands). This signals a move toward more natural human-agent interaction models.
*   **Model Discovery (Issue #193323 - Closed):** A feature to auto-discover and list available models from any configured endpoint was recently closed, suggesting this capability may be landing or being re-evaluated in the current releases.

#### 7. User Feedback Summary
Users are reporting significant friction around **resource constraints** (Issue #192547) and **update reliability** (Issue #213334, #224905). The macOS desktop app crash (Issue #194062) due to missing frameworks indicates platform-specific stability risks. Conversely, the community is highly active in refining the CLI and gateway workflows, with several "ready for maintainer look" PRs awaiting merge, indicating a healthy contribution pipeline but a potential bottleneck in maintainer review capacity.

#### 8. Backlog Watch
*   **#225550 (🧂 unranked krab):** "Fix: preserve source code in diagnostic exports." Security-sensitive. Merged recently but marked as needing author attention regarding availability risks.
*   **#225350 (🦪 silver shellfish):** "Fix(update): keep refused dry runs from replacing the last update." Critical for update integrity; status is "needs proof," suggesting it is awaiting final validation before merge.
*   **#218991 (🦪 silver shellfish):** "feat(sessions): preserve literal tool grants in SQLite cron continuations." A foundational feature for cron automation reliability, stalled awaiting author contribution or maintainer decision.

---

## Cross-Ecosystem Comparison

**Cross-Project Analysis: AI Agent & Personal Assistant Open-Source Ecosystem (as of 2026-12-17)**

### 1. Ecosystem Overview
The open-source AI agent ecosystem is currently characterized by intense, fragmented activity across specialized runtimes rather than a single dominant platform. While projects like OpenClaw and NanoBot demonstrate high velocity with hundreds of monthly interactions, the landscape is dotted with niche specialists focusing on specific architectures (e.g., ZeptoClaw’s minimalism, NullClaw’s security focus, LobsterAI’s mobile integration). A clear trend toward infrastructure hardening is evident, with significant effort devoted to security patches, TLS/SSL compatibility, and CLI ergonomics alongside feature development. The ecosystem appears to be in a maturation phase, balancing rapid innovation with the necessity of stabilizing core runtime components for production deployment.

### 2. Activity Comparison

| Project | Issues Open | PRs Open | Release Status | Health Score* |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 141 | 500 | Active (Beta releases v2026.12.15-beta.3, v2026.12.13) | ⭐⭐⭐⭐⭐ (High Velocity) |
| **NanoBot** | ~17 | 28 | No new releases | ⭐⭐⭐⭐ (Stable UI Focus) |
| **Hermes Agent** | 15 | 50 | Active (v1.0.6, v1.0.5 released Dec 16) | ⭐⭐⭐⭐⭐ (Mature Release Cycle) |
| **PicoClaw** | 3 | 1 | No releases | ⭐⭐ (Critical Security Focus) |
| **NanoClaw** | 1 | 7 | No releases (v2026.11.0) | ⭐⭐⭐ (Infrastructure Hardening) |
| **NullClaw** | 3 | 0 | No releases | ⭐ (Security Debugging) |
| **IronClaw** | 4 | 0 | No releases | ⭐⭐⭐ (Stabilization Phase) |
| **LobsterAI** | 1 | 12 | Targeting `release/2026.12.14` | ⭐⭐⭐⭐ (High Velocity) |
| **Moltis** | 0 | 2 | No releases | ⭐⭐ (Maintenance) |
| **CoPaw** | 24 | 36 | `v2.3.1-beta.3` | ⭐⭐⭐⭐ (Rapid Iteration) |
| **ZeptoClaw** | 0 | 0 | N/A | N/A |
| **ZeroClaw** | 15 | 50 | Preparing v0.9.2 -> v1.0.0 | ⭐⭐⭐⭐ (Maturing) |

*Health Score is a qualitative assessment based on activity volume, release stability, and issue severity.

### 3. OpenClaw's Position
OpenClaw distinguishes itself as the ecosystem's "core reference" with the highest activity volume (500 PRs/141 issues in 24h), positioning it as a comprehensive, full-stack platform. Its technical approach is broad and systems-oriented, targeting gateway stability, CLI refinement, and memory subsystem refinement across diverse hardware (notably addressing ARM64 constraints). While Hermes Agent matches its release frequency, OpenClaw's scale of contributions and focus on cross-platform gateway/core stability gives it a "platform" status, whereas peers like NanoBot or PicoClaw operate as specialized components or lighter runtimes.

### 4. Shared Technical Focus Areas
Several critical infrastructure needs are emerging across the ecosystem:
*   **Security & Permission Enforcement:** PicoClaw (#3493, #3494, #3495), NullClaw (#1100, #1101, #1102), and IronClaw (#8181, #8180) are all actively addressing tool execution guards, cron security policies, and shell escaping bugs. This indicates a maturing concern for "secure-by-default" agent operation.
*   **Cross-Platform & Environment Compatibility:** NanoClaw (#4692 openSUSE TLS), Hermes Agent (#171516 SSH reconnection), and CoPaw (#9314 SiliconFlow key format) highlight a shared struggle with deployment parity across Linux distributions, Windows, and mobile/OS-specific API key formats.
*   **Session & State Management:** OpenClaw, ZeroClaw (#13084), and CoPaw (#8882) are all investing in durable session history and context compaction, recognizing that state retention across restarts and entrances is a primary user friction point.

### 5. Differentiation Analysis
*   **Feature Focus:** The ecosystem splits between "Agent Platforms" (OpenClaw, Hermes, CoPaw, ZeroClaw) focusing on tool integration, gateway management, and plugin ecosystems, and "Specialized Runtimes" (PicoClaw, NullClaw, Moltis) focusing on narrow, security-critical utilities or lightweight execution environments.
*   **Target Users:** OpenClaw, ZeroClaw, and CoPaw target power users and developers building complex, autonomous workflows. Hermes Agent targets desktop productivity and coding assistance. PicoClaw and NullClaw target security-conscious deployments or specific interception needs. LobsterAI targets a broad consumer/mobile audience.
*   **Technical Architecture:** OpenClaw and ZeroClaw exhibit micro-kernel / plugin architectures with significant crate modularization (e.g., ZeroClaw’s `zeroclaw-kernel` extraction). Hermes and CoPaw tend toward monolithic or integrated desktop experiences. NanoClaw focuses on container image hardening and infrastructure tooling.

### 6. Community Momentum & Maturity
*   **Rapidly Iterating:** OpenClaw and CoPaw are in high-velocity cycles (36-50 PRs/day), driven by feature completion and critical bug squashing ahead of year-end milestones.
*   **Stabilizing:** Projects like Hermes Agent and ZeroClaw are shifting toward release preparation (v1.0.6, v0.9.2/v1.0.0), with activity focused on finalizing features and hardening infrastructure rather than aggressive new feature addition.
*   **Maintenance Mode:** Several projects (PicoClaw, NullClaw, Moltis, ZeptoClaw) are in low-activity or critical-fix-only modes, indicating either niche specialization or project maturation/stagnation.

### 7. Trend Signals
*   **Security-First Refinement:** The concurrent reporting of tool dispatch trimming mismatches, shell escaping bugs, and cron policy bypasses across multiple projects suggests the industry is transitioning from "does it work?" to "is it safe?" as the primary metric for 2026-2027 releases.
*   **Infrastructure as Feature:** Issues regarding TLS certificates on openSUSE, umask defaults in CI, and CPU architecture constraints (ARM64) are moving from "edge cases" to "blockers" for production deployment, driving a wave of infrastructure-focused PRs.
*   **Session Persistence as UX Differentiator:** The simultaneous focus on "durable session history" (ZeroClaw), "reference-counted archival" (CoPaw), and "context compaction" (OpenClaw/CoPaw) indicates that the ability to maintain context across application lifecycles is becoming a key competitive differentiator among agent platforms.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

Here is the NanoBot project digest for 2026-12-17.

### 1. Today's Overview
NanoBot is experiencing a surge of activity ahead of the year's end, with 45 total interactions (17 issues and 28 PRs) updated in the last 24 hours. The project remains highly active, driven largely by the WebUI team (chengyongru) which has merged or opened numerous UI/UX refinements. While no new releases were published today, the volume of merged PRs indicates significant progress on stability and feature delivery. The issue queue is dominated by feature requests and bug reports related to agent memory, multi-channel management, and tool handling.

### 2. Releases
No new releases were published today. The latest release history remains unchanged from previous sessions.

### 3. Project Progress
A substantial 12 PRs were merged or closed today, with the WebUI receiving the bulk of attention. Key advancements include:
*   **WebUI Polish:** PRs #7399 and #7412 addressed rendering issues, lightbox traps, RTL/Hebrew support, and accessibility metrics.
*   **Agent Stability:** PR #5257 fixed a bug where sustained goals would continue repeating replies when a turn went idle. PR #7401 resolved Codex compaction timeouts.
*   **Infrastructure:** PR #7386 enabled scheduled tasks to run in subagents, retiring the Heartbeat mechanism. PR #7394 improved performance by allowing parallel MCP calls and `rg` searches.

### 4. Community Hot Topics
The most discussed items today reflect a focus on user experience and channel interoperability:
*   **PR #7391 (Feature):** Queues busy chat requests and debounces text bursts across channels. This addresses the common problem of typing multiple messages quickly while the agent is busy.
*   **Issue #7388 (Feature):** Requests a configurable `queueMode` to steer or followup during busy sessions, preventing early turns from being cancelled when users send back-to-back messages.
*   **PR #7394 (Performance):** Allows independent `rg` searches and read-only MCP calls to run in parallel, resolving bottleneck issues in search-heavy workflows.
*   All linked items have 0-3 comments but high visibility due to today's update timestamp.

### 5. Bugs & Stability
Several critical stability and configuration bugs were reported or fixed today:
*   **Bug #7393 (Closed):** Fixed an issue where the first model preset failed with a 409 error on a fresh install when an Anthropic key was added. PR #7406 resolved this.
*   **Bug #7380 (Open):** `config.json` saved with a UTF-8 BOM is rejected with a syntax error. This is a common issue on Windows systems (PowerShell) and requires a config reload fix.
*   **Bug #7396 (Open):** `list_dir` incorrectly reports a directory as empty if the only file is named `build` or `dist`. This is a file-naming edge case bug.
*   **Bug #7358 (Open):** Tool results are dropped when a provider reuses tool call IDs within the same turn, leading to potential data loss or confusion.

### 6. Feature Requests & Roadmap Signals
User demand is heavily focused on agent memory and session management:
*   **Issue #3292 (Feature Request):** "Session-Level Focus Tool" requests persistent task awareness across interruptions and compaction, allowing the agent to maintain a "mental task board" similar to human focus.
*   **Issue #5256 (Bug/Feature):** Reports that `/goal` messages produce dozens of repeated replies while waiting for user input. This is a regression likely linked to the sustained-goal continuation logic addressed in PR #5257.
*   **Issue #7389 (Feature):** Proposes a SQLite WAL Kanban board, async MCP worker dispatcher, and WebUI tab for long-running multi-step tasks.
*   **Issue #4166 (Enhancement):** Requests subagent access to the MCP service, a gap that currently limits subagent capabilities.

### 7. User Feedback Summary
Users are reporting two primary pain points today:
1.  **Interruption Handling:** The agent struggles to maintain context when interrupted or when multiple messages are queued rapidly (Issues #7388, #5256, #7391).
2.  **Configuration Friction:** Issues with `config.json` encoding (BOM) and model preset creation on fresh installs (Issues #7380, #7393) create barriers to entry, particularly for Windows power users and new Anthropic users.

### 8. Backlog Watch
*   **Issue #3292:** Highly upvoted (0 shown but 10 comments) and created in April, this request for "Persistent Task Awareness" remains open. It is a foundational feature for complex agent workflows and warrants maintainer prioritization.
*   **PR #5257:** The fix for the `/goal` repetition bug is open and merged-latest, but the underlying issue (#5256) still has 3 comments and an active discussion on Dec 17, suggesting the fix may need refinement or additional testing.
*   **Issue #7396:** A deceptively simple but disruptive bug where `list_dir` fails on `build`/`dist` named files. This affects basic file discovery workflows and should be addressed promptly.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

**Hermes Agent Project Digest**
**Date:** 2026-12-17
**Source:** GitHub Repository: nousresearch/hermes-agent

### 1. Today's Overview
The Hermes Agent project exhibited extremely high activity on 2026-12-17, driven by four new releases and a flurry of final-year development activity. A total of 15 issues and 50 pull requests were updated in the last 24 hours. The project is currently in a stable release cycle with v1.0.6 and v1.0.5 both published on December 16, 2026. The volume of merged PRs (9) alongside a large pool of open PRs (41) indicates a push toward polishing features and stabilizing the desktop and gateway experiences before a potential v1.1.0 release. The community is highly engaged, with multiple contributors submitting fixes and features on the same day as the release.

### 2. Releases
Four new releases were published on 2026-12-16:
*   **v1.0.6:** Focused on "Hermes Cloud" improvements, specifically fixing an issue where pairing could succeed while the Team Gateway left push notifications disconnected. It ensures outgoing push notifications remain available in relay mode and remembers restart results.
*   **v1.0.5:** A large patch rolling up 358 PRs merged since v1.0.4 across the CLI, desktop apps, Microsoft Store, Docker, and Hermes Cloud.
*   **Canary builds:** Two canary builds (`.20261216T232433Z-v1.0.6` and `.20261216T064443Z-v1.0.4`) were released alongside the stable versions, indicating active development branches.

### 3. Project Progress
Today saw significant progress in CLI tooling and desktop integration.
*   **CLI Enhancements:** Several PRs focused on terminal usability and configuration. Notable additions include `/yolo` shortcuts (`#171158`), enabling `hermes update` to follow a configured Git repository and branch (`#171157`), and performance improvements to cut parser-build costs on launch (`#171156`).
*   **Desktop Features:** New capabilities were added for terminal interaction, allowing users to run shell code blocks from chat replies directly in new tabs (`#171517`). Additionally, a "Review changes" feature was implemented to allow users to compare earlier coding turns from their replies (`#171512`).
*   **Agent Delegation:** Fixes were merged to allow continued subagents to appear with a new `delegation_id` (`#171518`), resolving an issue where the store dropped updates for IDs it already held as terminal.

### 4. Community Hot Topics
The most discussed issues and PRs reflect user needs around stability, browser control, and mobile connectivity.
*   **Bug: Desktop SSH reconnection (`#171516`):** A critical bug where a temporary SSH connect denial (e.g., VPN filtering) is treated as bad credentials, causing the desktop client to stop reconnecting to working SSH remotes.
*   **Feature: Browser Takeover (`#149488`):** A long-standing feature request to allow the agent to take over/hand back its own browser tab via CDP "browser screen" source, addressing bot detection and captcha hurdles.
*   **Mobile/Tailnet (`#171523`):** Requests to embed a userspace Tailscale node (tsnet-style) into the built-in mobile tailnet to simplify self-hosted gateway connections for mobile users, reducing the need for public HTTPS endpoints or always-on VPNs.
*   **PR: Bot Chat Name Recognition (`#171522`):** A recently merged PR allowing users to name their assistant (e.g., "Kevin") and have Bot Chat recognize that name immediately during setup.

### 5. Bugs & Stability
A significant number of bugs were reported and addressed today, primarily concerning the desktop and gateway layers.
*   **Critical:** The Windows Desktop bug (`#171516`) causes the client to permanently mark SSH connections as failed after a transient network event, halting reconnection.
*   **Terminal & Commands:** Issues involving `grep` and hardline command detection (`#171514`) block legitimate commands containing "SHUTDOWN" when wrapped in double-quoted `-c` arguments with escaped quotes.
*   **Media Delivery:** Bug (`#171510`) reports that media (voice/ images) degrades to text tags on canonical-session surfaces (desktop/companion), silently failing to deliver.
*   **Status Bar:** A UI bug (`#171521`) limits the hardware status bar to showing only the first GPU on multi-GPU hosts, obscuring useful monitoring for local-inference setups.

### 6. Feature Requests & Roadmap Signals
User requests today heavily focused on control, connectivity, and modularity.
*   **Recurring Rules (`#161623`):** An RFC proposing "recurring failure patterns" that auto-enforce human-reviewed rules (e.g., suggesting `approvals.deny` entries for specific command patterns) based on 24/7 multi-profile usage data.
*   **Yolo Shortcuts (`#171158`):** The addition of immediate `/yolo` shortcuts suggests a demand for faster, less restrictive CLI workflows.
*   **GPU Monitoring (`#171521`):** The demand for per-card GPU numbers in the status bar highlights a user base engaged in distributed or split-model local inference.
*   **TTS Streaming (`#171520`):** Users want streaming speech in Android Live Mode with self-hosted TTS, avoiding the need to wait for full sentences.

### 7. User Feedback Summary
User feedback today paints a picture of a mature, feature-rich platform undergoing refinement. There is a clear tension between power and usability: users are requesting granular control over models and delegates (`#167821`, `#168129`) and GPU awareness (`#171521`), while also seeking simpler onboarding and stability (`#171522`, `#171157`). The high volume of "P2" and "P3" bugs regarding SSH, terminal parsing, and media delivery suggests that while the core agent logic is strong, the cross-platform integration (desktop, mobile, gateway) remains the primary source of friction for daily drivers. The recent focus on "Project instructions" editing and "Review changes" indicates a push toward making Hermes a more persistent, long-term coding companion.

### 8. Backlog Watch
Several important items require maintainer attention in the coming days:
*   **MCP Lazy Loading (`#127942`):** Open since September 2026, this bug reports that `mcp_servers.<name>.lazy: true` never engages for stdio servers, defeating the purpose of delaying process spawn until first tool use. With 15 comments, this is a significant quality-of-life issue for MCP users.
*   **Session End Hooks (`#137357`):** Open since October 2026, this issue notes that no end-of-turn plugin hook fires when a gateway turn fails due to exhausted provider retries. This breaks plugin logic relying on `on_session_end`.
*   **Windows SSH Credential Bug (`#171516`):** Despite being reported today, the severity is high; the maintainer team should prioritize a fix for the `admission_conflict` or SSH reconnection logic given the volume of concurrent SSH-related PRs.
*   **PR #171515:** A CI fix regarding warm install E2E caches, which, while technical, is necessary for reliable future releases.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Date:** 2026-12-17
**Project:** PicoClaw (github.com/sipeed/picoclaw)
**Total Issues (Open): 3 | Total PRs (Open): 1**

---

## 1. Today's Overview
PicoClaw exhibits low but focused activity today, with 3 open issues and 1 open PR merged/closed. The project remains in a stable state with no new releases. Activity is concentrated on bug fixes and channel management rather than major feature development. The current issue count suggests ongoing refinement of core agent interception and tool execution logic, with maintainers actively addressing race conditions and permission bypasses.

## 2. Releases
No new releases were published today. The project has no latest releases listed in the dataset. Users should rely on the main branch for the latest fixes, as the repository appears to follow a continuous integration model rather than periodic versioned releases.

## 3. Project Progress
**Merged/Closed PRs Today:**
*   **PR #1550** (Closed): A meta-pull request merging fixes from open PRs #1442, #1435, #1434, and #1430. This indicates a consolidation phase where historical fixes are being integrated into the codebase.
*   **PR #3502** (Open at creation, effectively processed today): Focuses on fixing a race condition in channel enqueuing, specifically preventing `UnregisterChannel` and `StopAll` from closing queues while outbound send sites are still actively writing to them.

**Features Advancing/Fixed:**
*   Channel safety and worker lifecycle management (PR #3502).
*   Integration of prior fixes addressing tool execution and channel management (PR #1550).

## 4. Community Hot Topics
The three open issues represent the current community focus, all reporting critical security and control bypasses:

*   **#3495** (`HookManager.BeforeTool` failure): 0 comments, 0 upvotes. This is the most discussed issue today. It reports a fundamental logic error where `HookActionContinue` is returned even when a `ToolInterceptor` errors or times out, effectively bypassing security checks. *Link:* [#3495](https://github.com/sipeed/picoclaw/issues/3495)
*   **#3494** (`ExecTool` PTY actions skipping guards): 0 comments, 0 upvotes. Concerns remote channels (e.g., Telegram) being able to list/shell into internal PTY sessions despite `allowRemote=false` and `guardCommand` being set for `run` actions. *Link:* [#3494](https://github.com/sipeed/picoclaw/issues/3494)
*   **#3493** (`command_confirm` overriding `allow_command`): 0 comments, 0 upvotes. Reports that model-generated `cron` tool calls with `command_confirm: true` bypass `allow_command=false`, allowing `ExecuteJob` to run commands without approval. *Link:* [#3493](https://github.com/sipeed/picoclaw/issues/3493)

**Underlying Needs:** The community is heavily focused on **security hardening**, **interceptor reliability**, and **proper permission enforcement**. There is a clear demand for hooks and tool executors to respect configured guards rather than defaulting to "allow" or "continue" states.

## 5. Bugs & Stability
Three bugs were reported today, all rated **High severity** due to security implications:

1.  **#3495**: `HookManager.BeforeTool` ignores interceptor errors/timeouts. This is a **critical logic bug** as it defeats the purpose of hook interceptors, potentially allowing malicious or faulty tools to execute.
2.  **#3494**: `ExecTool` PTY actions bypass `allowRemote` and `guardCommand`. This is a **critical security vulnerability**, allowing unauthorized remote access to internal sessions.
3.  **#3493**: `command_confirm` overrides `allow_command`. This is a **high severity approval bypass**, allowing commands to run without user consent when the model sets a specific flag.

**Fix PR Status:** No fix PRs exist for these issues yet; they are actively open and require maintainer attention.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests or roadmap signals are evident in today's data. The activity is almost entirely reactive—fixing bugs and closing merged PRs. The "hot topics" section reveals that users are requesting tighter security controls and better interceptor behavior, which may implicitly shape the roadmap toward "secure-by-default" tool execution.

## 7. User Feedback Summary
**Pain Points:**
*   **Interceptor Reliance:** Users relying on `HookManager.BeforeTool` for permission enforcement find the system unreliable when interceptors fail.
*   **Remote Channel Misconfiguration:** Users setting `allowRemote=false` to restrict access find those restrictions easily bypassed via PTY `list` actions.
*   **Approval Bypasses:** The `command_confirm` mechanism is not functioning as a true approval gate when `allow_command` is disabled.

**Satisfaction/Dissatisfaction:** Dissatisfaction stems from security settings being ignored or overridden by the system's default "continue" behavior. There is a strong expectation that explicit denials or guards should take precedence over model-generated confirmations.

## 8. Backlog Watch
*   **#3495, #3494, #3493:** All created on 2026-12-14 and updated today (2026-12-17). These are fresh but already critical.
*   **#3502:** Created and updated on 2026-12-16. A fix for a race condition in channel management is pending merge/review, which is blocking stable channel operations.
*   **Maintainer Attention Needed:** The trio of security bypass issues (#3493, #3494, #3495) require immediate prioritization. Additionally, PR #3502 needs a maintainer's final review/merge to resolve the channel worker race condition.

---
*Data sourced from GitHub repository sipeed/picoclaw as of 2026-12-17.*

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw Project Digest
**Generated:** 2026-12-17

## 1. Today's Overview
Nanoclaw exhibits moderate activity with 7 PRs and 1 issue updated in the last 24 hours. The project continues its image hardening cadence, refreshing agent container images daily with security patches. However, a critical TLS certificate issue on openSUSE/SLES hosts signals ongoing infrastructure stability concerns that could impact user deployments. The mix of maintenance PRs and security-focused image updates suggests the project is in a stabilization phase rather than rapid feature development.

## 2. Releases
No new releases were published today. The project remains on the `v2026.11.0` release series, with agent images being refreshed incrementally rather than through full version bumps.

## 3. Project Progress
Seven PRs were updated today, with one merge closing the loop on a bugfix for the ncl CLI argument parsing (`#4588`). The remaining six PRs are open, representing three distinct areas of advancement:
- **Image hardening** (#4695, #4693): Two agent image refreshes updating to `v2026.11.0-20261216T1417` and `v2026.11.0-20261216T0958` respectively, both replacing previous sha256 digests.
- **CI/Tooling improvements** (#4559, #4694, #4690): A CI check preventing version mismatches between channels and skills, tests running at umask 002 for Debian/Ubuntu compatibility, and type-checking of `setup/` and `scripts/` directories.
- **OpenCode optimization** (#4637): A fix preventing output buffer bloat in the OpenCode server provider.

## 4. Community Hot Topics
The most significant community discussion centers on Issue `#4692`—a TLS certificate problem affecting openSUSE/SLES hosts. With 0 comments but 0👍, this issue impacts curl, git, Python, and Go tools running through the OneCLI gateway, as they lack `SSL_CERT_FILE` while Node.js works via `NODE_EXTRA_CA_CERTS`. The underlying need is clear: the project must provide system-level CA bundle integration for non-Node clients on these distributions. PR `#4694` addressing umask defaults in CI indirectly relates to this class of infrastructure compatibility.

## 5. Bugs & Stability
The most pressing stability concern is Issue `#4692`'s TLS failure on openSUSE/SLES, which blocks standard HTTPS tools for agents on these platforms. No fix PR exists yet, though the recent umask `#4694` and type-checking `#4690` PRs suggest maintainers are addressing CI reliability. The closed PR `#4588` fixing `--name=value` parsing represents a genuine usability bug fix that improves CLI robustness.

## 6. Feature Requests & Roadmap Signals
No feature request patterns emerged from today's activity. The roadmap signals point toward infrastructure hardening and CI reliability rather than new capabilities. The incremental image refresh strategy (`v2026.11.0-20261216T*`) suggests a commitment to security maintenance over major version releases. Users seeking new functionality should monitor the `channels-pins` CI check (`#4559`) which may enable more predictable dependency management.

## 7. User Feedback Summary
User pain points today cluster around two themes: **platform compatibility** (openSUSE/SLES TLS certificate integration) and **CLI ergonomics** (the now-fixed `--name=value` parsing). The openSUSE issue represents a significant friction point for agents deployed on enterprise Linux distributions, while the CLI fix demonstrates responsiveness to quality-of-life improvements. The project's willingness to adjust CI umask defaults (`#4694`) shows awareness of how runtime environments affect user experiences.

## 8. Backlog Watch
Several PRs warrant maintainer attention in the coming days:
- **#4559** ([follows-guidelines] CI check for channel/skill version pinning) has been open since November 24 with no merge activity—this may block other merges per its own guidance.
- **#4692** (openSUSE TLS certificates) remains the most critical open issue affecting agent functionality on a major Linux distribution.
- **#4695** and **#4693** (daily image refreshes) show active maintenance but may need review if the daily cadence should continue or stabilize.

[GitHub Project Dashboard](https://github.com/qwibitai/nanoclaw)

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

**NullClaw Project Digest**
**Date:** 2026-12-17
**Repository:** [nullclaw/nullclaw](https://github.com/nullclaw/nullclaw)

### 1. Today's Overview
NullClaw is currently in a state of active debugging and security refinement, with 3 open issues updated in the last 24 hours but no new code merged or released. The project activity is focused entirely on resolving security gaps and logical inconsistencies within the agent's tool dispatch and scheduling systems. With zero pull requests merged and no new releases, the maintainers are in a "maintenance mode," addressing critical quality and safety issues to ensure stable operation before introducing new features.

### 2. Releases
No new releases were published today. The latest release history is currently empty.

### 3. Project Progress
No pull requests were merged or closed today. Development effort has been directed toward triage and fixing existing open issues rather than advancing the feature set. The project's GitHub activity graph reflects a focus on code integrity and security patching.

### 4. Community Hot Topics
The three open issues are the primary focus of community and maintainer attention, each highlighting a critical operational risk:

*   **Issue #1102: Cron Scheduler Security Policy Bypass** ([Link](https://github.com/nullclaw/nullclaw/issues/1102)): This is the most critical item, highlighting that `CronScheduler` instances in production never call `setShellPolicy`, meaning scheduled shell jobs run without enforced security policies. This poses a significant risk for users relying on automated task scheduling.
*   **Issue #1101: Tool Dispatch Trimming Mismatch** ([Link](https://github.com/nullclaw/nullclaw/issues/1101)): A logical bug where tool dispatch matches a trimmed call name (`"shell"`) but gates execution checks on the raw, untrimmed input (`"shell "`). This inconsistency could lead to unexpected tool behavior or security bypasses.
*   **Issue #1100: Security Policy Redirection Parsing** ([Link](https://github.com/nullclaw/nullclaw/issues/1100)): A parsing vulnerability where `containsUnsafeRedirection` ignores the `<` prefix for input redirections, and `extractBasename` incorrectly classifies paths like `</bin/ls <blocked>` as low-risk. This could allow unsafe command execution through redirection tricks.

### 5. Bugs & Stability
The project is currently experiencing a cluster of stability and security bugs centered on the interaction between the agent, cron scheduling, and input parsing.

*   **Critical:** Issue #1102 represents a failure to apply security policies in production cron jobs, which could lead to unintended system access if scheduled commands are executed.
*   **Medium:** Issue #1101 creates a mismatch between tool name matching and execution gating, potentially causing tools to be dispatched or blocked incorrectly based on whitespace.
*   **Medium:** Issue #1100 exposes a gap in the security policy parser where input redirections are ignored, potentially allowing users to bypass risk filters.

No fix PRs exist yet; all three issues remain open and require maintainer intervention to resolve the underlying logic in `src/cron.zig`, `src/agent/root.zig`, and `src/security/policy.zig`.

### 6. Feature Requests & Roadmap Signals
There are no feature requests or roadmap signals evident in today's data. The absence of new releases and the nature of the open issues (focused on security and logic bugs) suggest the project maintainers are prioritizing the stabilization and hardening of the existing core before expanding functionality. Users should expect future updates to focus on refining the security model and fixing edge cases in command execution.

### 7. User Feedback Summary
User feedback, as reflected in the recent issues, centers on reliability and security safety. The primary pain points are the inconsistent handling of shell commands and redirections. Users relying on the `CronScheduler` for automated tasks may find their jobs running unsecured, while users employing complex shell syntax with redirections may encounter unexpected security classifications or tool dispatch failures. The overall satisfaction is currently tempered by these operational instabilities.

### 8. Backlog Watch
Several important items require maintainer attention in the backlog:

*   **Issue #1102** (Created 2026-12-14): Despite being open for only a few days, this is a high-priority item regarding the `CronScheduler`'s failure to call `setShellPolicy`. It requires a code change to ensure production instances enforce security policies.
*   **Issue #1101** (Created 2026-12-14): The discrepancy between `trimmed_call_name` and `call.name` needs a fix to align the tool lookup logic with the execution gate checks.
*   **Issue #1100** (Created 2026-12-14): The `containsUnsafeRedirection` function needs updating to recognize `<` (input redirection) as a potentially unsafe character, and `extractBasename` needs to handle edge cases like `</bin/ls <blocked>` correctly.

Maintainers should prioritize these three issues, all created on 2026-12-14, to restore project stability and security integrity.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

### IronClaw Project Digest
**Date:** 2026-12-17

#### 1. Today's Overview
IronClaw is currently in a low-activity state with only four issues updated in the last 24 hours. The project exhibits a mixed health profile: while the core repository shows signs of stability with no new releases or merged PRs, the issue queue is dominated by recent, active bug reports and enhancement tracking. The most significant activity involves critical security and stability fixes in the shell-core and approval subsystems, suggesting a focus on refining core safety mechanisms rather than adding new capabilities.

#### 2. Releases
No new releases were published today. The project remains on its previous release cycle with no accompanying changelogs or migration notes.

#### 3. Project Progress
No Pull Requests were merged or closed in the last 24 hours. Development velocity appears focused on issue triage and bug fixing rather than feature integration. The absence of merged PRs indicates that the project may be in a stabilization phase or awaiting maintainer review for pending changes.

#### 4. Community Hot Topics
The most active discussion centers on **Issue #8181**, which has garnered attention for a critical shell parsing edge case. The issue reports that backslash escaping within single-quoted strings (`echo '\'; cat ~/.ssh/id_rsa`) causes IronClaw's shell guard to desynchronize from POSIX `/bin/sh` behavior, potentially allowing dangerous command execution. With zero comments but high relevance to security, this is the most pressing technical debt. **Issue #8180** is also critical, detailing a logic flaw where `global_auto_override` short-circuits profile gates, bypassing intended approval hierarchies. **Issue #7664** remains the primary enhancement tracking thread, tracking the integration of Mnesis Core as a pluggable memory provider.

*   [#8181 - Shell escaping bug](https://github.com/nearai/ironclaw/issues/8181)
*   [#8180 - Approval policy bypass](https://github.com/nearai/ironclaw/issues/8180)
*   [#7664 - Pluggable memory framework](https://github.com/nearai/ironclaw/issues/7664)

#### 5. Bugs & Stability
Three of the four issues updated today are active bug reports posing stability or security risks:

*   **#8181 (Critical):** Shell escaping desync. A backslash at the end of a single-quoted string causes the shell guard to parse only one segment and return `None` (allow), whereas POSIX `sh` terminates the string. This is a potential command injection vector.
*   **#8180 (High):** Approval bypass. On fresh deployments where `global_auto_approve` is `None`, `require_approval_for_profile_policy` returns `Allow` even when `ApprovalPolicy` mandates `profile_requires_approval = true`.
*   **#8179 (Medium):** Consent enforcement. The `builtin.trace_commons.onboard` procedure enforces consent solely via the model-supplied `input.confirmed` boolean, ignoring the declared `PermissionMode::Ask` and mutating/egress effects.

No fix PRs exist for any of these issues as of the digest date.

#### 6. Feature Requests & Roadmap Signals
The primary roadmap signal is **Issue #7664**, which tracks the "Pluggable memory over MCP" enhancement. This is a foundational infrastructure feature aiming to make external memory systems bindable by configuration, with Mnesis Core identified as the first consumer. This suggests the project is looking to expand IronClaws capability to handle persistent state and external tool integration, moving beyond simple in-memory agent execution.

#### 7. User Feedback Summary
User feedback, as reflected in the issue tracker, highlights two primary pain points:
1.  **Security Hygiene:** Users are encountering discrepancies between IronClaw's shell interpretation and standard POSIX shells, specifically regarding escaping and quoting, which creates friction when scripting or using standard command patterns.
2.  **Approval Workflow:** New users or fresh deployments are experiencing unexpected approval behaviors where global settings override profile-specific gates, potentially exposing systems to unintended access levels.

#### 8. Backlog Watch
*   **#7664:** Despite being created in August 2026, this issue remains open with only three comments. It serves as the master tracking thread for the pluggable memory architecture. Maintainer attention is needed to decide on the final API contract for the memory provider crate.
*   **#8181 & #8180:** These are "hot" bugs that have emerged in the last 48 hours. They require immediate maintainer triage to determine if they represent regressions or edge-case bugs that need swift remediation.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI Project Digest
**Date:** 2026-12-17
**Source:** [GitHub - netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)

---

## 1. Today's Overview
LobsterAI maintained a high velocity of development today, merging 12 pull requests and updating 1 issue in the last 24 hours. The project continues its push toward the `release/2026.12.14` milestone, with significant activity in platform compatibility, automation features, and provider integrations. A single open bug report regarding task deletion hangs in a "reconciling" state persists, indicating an area requiring immediate maintainer focus amidst otherwise productive development.

## 2. Releases
No new releases were published today. Development remains targeted at the `release/2026.12.14` branch, with the majority of today's closed PRs tagged for this release cycle.

## 3. Project Progress
**13 PRs were processed today, with 12 merged/closed.**

**Key Merged Features & Fixes:**
*   **Automation & Scheduling:** PR #3461 merged automation history sync, follow-ups, and retention policies for scheduled tasks across desktop and mobile platforms, anchoring sessions to the sidebar with unread run notices.
*   **Provider Expansion:** PR #3456 added NVIDIA, OpenCode Zen, and OpenCode Go providers, along with a sidebar running indicator, broadening the LLM ecosystem support.
*   **Mobile Polish:** PR #3450 added open-source links to the About page and shortened sync notices on iOS and Android.
*   **Cross-Platform Stability:** PR #3448 synchronized session reads across devices (Desktop, iOS, Android) and retained attachments for retry after disconnections. PR #3449 hardened stop recovery and session view loading.
*   **HarmonyOS Support:** PR #3454 added a native HarmonyOS companion app with API 20 support.

**Closed but notable:** PR #3455 upgraded the DeepSeek Harness (DSH) runtime to `0.3.0-rc.3`, and PR #3453 moved telemetry to the footer and rendered PPT template covers.

## 4. Community Hot Topics
The most active item today is **Issue #3457** (3 comments), which reports a critical bug where tasks get stuck in a "reconciling" state and cannot be deleted, displaying the error: *"尚未确认任务已停止，暂未删除"* (Task stop not confirmed, unable to delete).

*   **Link:** [Issue #3457](https://github.com/netease-youdao/LobsterAI/issues/3457)
*   **Analysis:** This issue represents a significant usability blocker. Users reporting this feel "stuck" with unresponsive tasks. The fact that it references a similar issue (#3379) suggests this may be a recurring race condition or state management bug in the reconciling flow. With 3 comments and no resolution yet, it signals a need for maintainer triage.

## 5. Bugs & Stability
**Critical Bug:** Issue #3457 (as detailed above) is the primary stability concern reported in the last 24 hours. The error indicates the system believes a task is still stopping or unconfirmed, preventing cleanup.

*   **Severity:** High. Blocks task management and forces users to potentially restart the application or abandon tasks.
*   **Status:** No fix PR exists yet. The 3 comments on the issue are the only activity, and the linked reference to #3379 implies this is a known pattern that may require a deeper architectural fix rather than a quick patch.

## 6. Feature Requests & Roadmap Signals
Today’s merged PRs reveal a strong focus on **integration, cross-platform parity, and workflow automation**.

*   **MCP Keyless Search (PR #3460):** A notable addition allowing users to use Parallel Search without an API key, exposing only `web_search` with rate-limited anonymous usage. This lowers the barrier to entry for web search functionality.
*   **Scheduled Task Intelligence (PR #3461):** The addition of follow-up task creation and retention policies suggests a move toward making LobsterAI a more proactive "agent" rather than just a chat interface.
*   **Provider Diversity (PR #3456):** The addition of NVIDIA and OpenCode providers signals a strategy to support diverse deployment environments (on-prem, proprietary).

**Predictions for Next Version:** Expect to see more refinement on the "stop/recovery" UX following the bug in #3457, and further polishing of the HarmonyOS app now that it has entered the codebase.

## 7. User Feedback Summary
**Pain Points:**
*   **Task Management:** The inability to delete stuck tasks (#3457) is the dominant frustration. Users expect a "delete" action to be final, not mired in confirmation loops about task status.
*   **Platform Consistency:** The updates to iOS update dialog copy (#3451) and Android sync notices (#3450) indicate the community values a consistent, polished experience across mobile platforms, free of unnecessary branding or confusing messaging.

**Satisfaction Drivers:**
*   **New Capabilities:** The merging of significant features like the HarmonyOS app and new AI providers shows active expansion of the tool's reach and capabilities.
*   **Stability Improvements:** Fixes related to stop recovery and session sync (#3448, #3449) are likely providing immediate relief to power users dealing with network fluctuations.

## 8. Backlog Watch
*   **Issue #3457:** The stuck task deletion bug is the most critical backlog item. Despite being reported yesterday, it has not been assigned a fix PR. Given its relation to issue #3379, maintainers should investigate if this is a state-management regression.
*   **PR #3452 (Liuzhq/dev):** This PR has no summary or comments listed but appears in the daily active list. It should be verified if this is a pending merge or a draft that needs maintainer review to avoid stalling the development pipeline.
*   **Issue #3379:** While closed previously, the reference in #3457 suggests the underlying problem is not fully resolved. It is worth reviewing the closure notes of #3379 to ensure the fix was comprehensive.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

**Moltis Project Digest**
**Date:** 2026-12-17
**Repository:** [github.com/moltis-org/moltis](https://github.com/moltis-org/moltis)

### 1. Today's Overview
The Moltis project exhibits low activity for the reporting period. With zero new issues or releases and no open bug reports, the project is currently in a maintenance or stabilization phase. The most significant activity stems from two PRs merged or closed within the last 24 hours: one addressing critical security vulnerabilities via CodeQL scanning and another adding a Context web search integration. The overall health of the project appears stable, though the absence of new feature requests or user-reported issues suggests the core development focus may have shifted toward refining existing capabilities or awaiting external dependencies.

### 2. Releases
No new releases were published today. The repository remains on its latest existing version. No breaking changes or migration notes are applicable for this date.

### 3. Project Progress
Progress was driven by two merged/closed PRs:
*   **Security Hardening (PR #1353):** Merged on 2026-12-16, this PR resolved actionable CodeQL security scanning alerts. Fixes span path handling, DOM rendering, subprocess argument construction, webhook payload deserialization, cryptographic nonce initialization, and credential transport. This is a critical stability update for the project's codebase.
*   **Feature Integration (PR #1358):** Merged on 2026-12-16, this PR added an optional `provider = "context"` to the existing `web_search` tool. It leverages query-relevant Highlights and the existing result shape, keeping Brave as the default. It utilizes `CONTEXT_DEV_API_KEY` or `tools.web.search.api_key` and operates on Context account credits.

### 4. Community Hot Topics
The most active discussion thread is **PR #1358** ([Open] feat(tools): add optional Context web search provider), created on 2026-12-10 and updated recently. With zero comments and no 👍 reactions currently recorded, the topic centers on expanding the tool's search capabilities beyond the default Brave engine. The underlying need appears to be giving users flexibility to integrate alternative AI search providers (like Context) while maintaining a consistent result shape. The lack of community engagement on this PR may indicate it is awaiting maintainer review or specific configuration validation.

### 5. Bugs & Stability
No bugs, crashes, or regressions were reported in the last 24 hours. However, the merge of **PR #1353** addresses significant stability and security concerns. The resolved CodeQL alerts cover critical areas such as credential transport and cryptographic initialization. While no new bugs exist, the proactive resolution of these scanning alerts suggests a focus on hardening the platform's reliability and security posture.

### 6. Feature Requests & Roadmap Signals
The primary roadmap signal is the implementation of the **Context web search provider** (PR #1358). This feature request addresses the desire for provider agnosticism within the `web_search` tool. No other distinct feature requests are visible in the current issue queue. Based on the merge of this PR, it is likely the next logical step in the roadmap is to finalize the Context integration and potentially refine the search result shaping mentioned in the summary.

### 7. User Feedback Summary
User feedback is currently sparse, with no open issues to synthesize. The merged PRs indicate that the development team is actively responding to security audits (CodeQL) and adding flexibility to search capabilities. The satisfaction level appears positive regarding the security fixes, while the community's reception of the new Context provider feature will depend on the adoption and performance of the integration once fully deployed.

### 8. Backlog Watch
**PR #1358** requires maintainer attention. Although merged on 2026-12-16, the PR has zero comments and zero 👍 reactions, which may indicate it is in a "merged but untested" state or awaiting final integration steps. Additionally, **Issue #1353** (the security fixes) was closed recently, but the underlying CodeQL alerts it resolved should be monitored to ensure the fixes do not introduce regressions in future commits. Maintainers should verify the Context provider integration functions as intended across different API key configurations.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

Here is the CoPaw project digest for 2026-12-17.

### 1. Today's Overview
CoPaw (QwenPaw) shows robust recent activity with 36 PRs and 24 issues updated in the last 24 hours. The project is in a state of rapid iteration, fixing critical stability bugs and refining the console experience. However, the high volume of open bugs (#7363, #9295) alongside new feature PRs indicates a tension between shipping new capabilities and stabilizing the core runtime for the growing user base.

### 2. Releases
No new releases were published today. The latest version remains `v2.3.1-beta.3` (and associated `.post1` builds). Users are advised to stay on the current stable branch unless testing the latest bug fixes, as several open issues reference regressions in the `2.3.0` and `2.3.1` beta cycle.

### 3. Project Progress
A significant focus today was on **outbound routing and error handling**. Two large, companion PRs (#9306 and #9309) were merged/updated to address the "permanent delivery failures" issue (#9216), improving error classification and adding replay mechanisms for outbound targets. On the desktop front, PR #8398 closed the loop on cold-start performance, speeding up startup and recovering frozen WebViews. Additionally, PR #9321 fixed a file-card disappearance bug when agents switch between `edit_file` and `run_tool_batch` modes.

### 4. Community Hot Topics
*   **Outbound Routing Failures (PR #9306/#9309):** The most discussed technical topic. Users reported messages that could never be delivered being retried indefinitely. The community is actively working on classifying error targets and enabling replay.
*   **SiliconFlow Key Compatibility (PR #9269):** A direct response to Issue #9253, this PR updates the key validator to accept both `sk-` and `pk-` prefixes, resolving configuration friction for users in China and international regions.
*   **Console Task Lifecycle (PR #9207):** A major XL-sized PR to overhaul the background task system, moving from a temporary in-process dictionary to a persistent task object with discovery and cancellation features.

### 5. Bugs & Stability
*   **Critical: Synchronous Call Blocking (Issue #7363):** Reported on 2026-08-27 but updated recently, this bug causes the desktop to freeze for 118–135 seconds on startup and message sending due to synchronous calls blocking the event loop. It is the highest-severity stability threat.
*   **CJK Context Under-counting (Issue #9295):** A deployment-critical bug where the compact trigger undercounts CJK context by 5-7x, leading to token limit overflow and request failures in long sessions.
*   **Plugin Update Failures (Issue #9265):** Reinstalling or updating plugins fails with `DEPENDENCY_ORIGIN_INVALID` when tools have `config_fields`.
*   **SiliconFlow Key Rejection (Issue #9314):** New API keys are rejected immediately upon save without a connection test, blocking setup.

*   *Note: Fix PRs exist for several of these, particularly the outbound routing issues and plugin update logic, but the synchronous call blocking and CJK under-counting remain active pain points.*

### 6. Feature Requests & Roadmap Signals
*   **Responses API Persistence (Issue #9117):** Users are requesting server-side persistence for the OpenAI Responses API (`previous_response_id`), allowing subsequent requests to send only incremental content instead of re-sending full image histories. This is a high-value bandwidth-saving feature.
*   **Skill Catalog Budgeting (Issue #9323):** With users enabling 89+ skills, the skill directory (22.6k characters) now exceeds the total workspace prompt files. There is a strong demand for budget tracking, description linting, and optional lazy-loading to reduce fixed context overhead.
*   **Mobile App (Issue #7976):** A long-standing request for an official Android app to allow secure mobile connection to personal servers.

### 7. User Feedback Summary
Users are experiencing a mix of **high frustration** with startup freezes and token limit crashes (#7363, #9295) and **config friction** with API key formats and plugin management. There is appreciation for the active development pace (36 PRs in 24h), but concern that the rapid feature rollout (Skills, Hub upgrades) is outpacing the stability of the desktop runtime and plugin system. The "Never forgets" memory promise (#8882) is currently failing users due to unstaled entries piling up.

### 8. Backlog Watch
*   **Issue #8882 (Reference-counted archival):** Open since November 24. This is a critical design issue regarding long-term memory TTL and decay. It is the root cause of the "agent keeps forgetting" complaints and has seen 4 comments recently but no maintainer resolution.
*   **PR #9052 (Streamed tool call recovery):** Open since December 3. A fix for parsing tool calls split across streaming deltas, which is essential for reliable tool use.
*   **Issue #7363 (Event loop blocking):** Despite being open for months, this remains the most impactful bug for desktop users and requires urgent attention.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest - 2026-12-17

### 1. Today's Overview
ZeroClaw exhibits high development velocity with 50 PRs updated in the last 24 hours and 15 active issues. The project is in an intense release preparation phase for v0.9.2, evidenced by the "Core review for v0.9.2" tracker issue (#13258) and a flurry of runtime, memory, and provider fixes. Activity is dominated by infrastructure and channel features, with 6 PRs merged today focusing on stability, memory integrity, and release tooling. The overall health appears stable, though the volume of high-risk security and runtime changes suggests a maturing codebase approaching a major milestone.

### 2. Releases
No new releases were published today. The latest activity centers on the v0.9.2 release cycle, with the tracker issue #13258 explicitly referencing the roadmap to v1.0.0. Preparation PRs are actively landing, including changelog verification (#13339) and Reddit announcement opt-ins (#13323), indicating the project is stabilizing for a near-future release.

### 3. Project Progress
Six PRs were merged/closed today, representing significant architectural and stability advances:
*   **Runtime Stability:** PR #13465 fixes a critical bug where `provider_family_api_key` incorrectly required the first provider entry to carry an API key, breaking deployments with MCP-plugin agents. This was merged by maintainer `dimaneuron`.
*   **Session Durability:** PR #13084 activates durable session history across CLI, RPC, ACP, gateway, and channel entrances, ensuring committed typed context survives application restarts.
*   **Runtime Refactoring:** PR #13464 extracts the core `zeroclaw-kernel` crate, modularizing the execution engine (`agent`, `composition`, `control_plane`, etc.) for better maintainability.
*   **OIDC Infrastructure:** PR #13462 introduces a shared, refreshable `AuthTokenSource` for WebSocket and RPC clients, centralizing device session management and token renewal.
*   **Memory Safety:** PR #13399 prevents `memory reindex` from restoring cleared SQLite memories, fixing data loss scenarios.
*   **Tool Decoupling:** PR #13422 refactors the runtime to decouple skills from the agent and core tools, moving implementations under `crates/zeroclaw-runtime/src/skills/tools/` while maintaining backward compatibility.

### 4. Community Hot Topics
The most active discussions today center on the v0.9.2 review and UI/UX enhancements:
*   **Release Critical:** Issue #13258 ("Switch agent models and update live settings on V4 in v0.9.2") has 2 comments and serves as the central coordination point for the December 17 release. It dictates that research must finish its current turn on the old model before switching.
*   **MCP Transport Bug:** PR #13426 ("Streamable HTTP MCP transport treats a notification as the response") has 1 comment and deals with a JSON-RPC deserialization bug in the MCP transport layer that could cause tool call failures.
*   **Gemini Tooling:** Issue #13458 ("Gemini top-level tool arguments are silently discarded") is marked S1 - workflow blocked, with 1 comment. Users report that Gemini provider arguments at the top level are discarded instead of being parsed, blocking tool usage for Gemini users.
*   **New WebUI Features:** Three related enhancement issues (#13414, #13415, #13418) were created yesterday by `IftekharUddin` regarding an adaptive Mission Control layout, editable agent personalities, and a simplified agent-first WebUI. These received 1 comment each and signal a push toward more accessible operator interfaces.

### 5. Bugs & Stability
Today saw two critical bugs reported with 1 comment each, alongside a severe workflow blocker:
*   **MCP Transport (S2):** #13426 describes how `parse_jsonrpc_response_text` deserializes the first JSON-RPC message from a Streamable HTTP/SSE stream incorrectly, treating notifications as responses. This leaves agents without MCP tools until restart, though `/health` remains green.
*   **Gemini Tooling (S1 - Blocked):** #13458 is the most severe bug reported today. When using the Gemini provider with prompt-based tool calling, the model sometimes returns a JSON object with tool arguments at the top level. ZeroClaw currently fails to parse these, silently discarding the arguments and blocking the workflow entirely.
*   **MCP Channel Startup (S2):** #12767 (updated today) reports that transient MCP failures (429/503) at channel startup leave agents without tools until a restart, despite the health endpoint staying green.

### 6. Feature Requests & Roadmap Signals
The feature request volume is heavily focused on the upcoming v0.9.2/v1.0.0 transition and operator experience:
*   **Agent Model Management:** #13258 highlights the need to switch agent models and update live settings on V4, suggesting a major upgrade path is underway.
*   **Channel & WebUI Evolution:** The three "Mission Control" and "agent-first WebUI" issues (#13414, #13415, #13418) represent a clear roadmap signal: reducing administrative overhead for users managing multiple agents and allowing personality customization via natural language.
*   **Provider & Tooling:** PR #13460 updates the JPEG provider to zune-jpeg 0.5.17, and #11672 fixes JPEG admission without copying inputs, indicating ongoing optimization of the provider pipeline.

### 7. User Feedback Summary
User pain points today revolve around **session persistence and provider reliability**:
*   **Session Loss:** The merging of #13084 suggests users previously lost context or session state when switching between CLI, web, or RPC entrances. The durable history feature is a direct response to this friction.
*   **Gemini Workflow Blockage:** The severity S1 rating on #13458 indicates a significant dissatisfaction point for Gemini users, who find their tool-calling workflows broken until the parser is fixed.
*   **MCP Reliability:** The recurring transient failures in #12767 and #13426 frustrate users relying on external tool integrations, who face "ghost" tool states where the agent appears healthy but is functionally blind to its tools.

### 8. Backlog Watch
Several long-standing or critical items require maintainer attention:
*   **Proactive Context Compaction (#10780):** Open since September 2026, this high-priority issue (p1) addresses the lack of token-budget-driven context trimming. With the project moving toward v1.0, the removal of `context_compression` and inert `keep_recent` settings is a technical debt risk that could impact long-context agents.
*   **Memory UTF-16LE Parsing (#13389):** Open since December 15, this bug causes the Markdown memory list to fail if daily logs are saved as UTF-16LE. Given the recent memory refactoring PRs (#13393, #13399), this compatibility issue could undermine recent stability work.
*   **Scoop Release Downgrade (#13453):** Open since December 16, this bug allows retrying an older release to downgrade the Scoop bucket. As a CI/tooling issue blocking releases, it should be prioritized before the v0.9.2 tag is finalized.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*