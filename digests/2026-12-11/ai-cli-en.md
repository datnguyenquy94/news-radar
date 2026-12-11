# AI CLI Tools Community Digest 2026-12-11

> Generated: 2026-12-11 14:42 UTC | Tools covered: 10

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [Kimi Code CLI](https://github.com/MoonshotAI/kimi-cli)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Pi](https://github.com/badlogic/pi-mono)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [DeepSeek TUI](https://github.com/Hmbown/DeepSeek-TUI)
- [Grok Build](https://github.com/xai-org/grok-build)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

**Cross-Tool Analysis: AI CLI Developer Tools Ecosystem (2026-12-11)**

### 1. Ecosystem Overview
The AI CLI developer tools ecosystem in December 2026 is characterized by a maturation from experimental agent frameworks into polished, feature-rich command-line interfaces. The landscape is currently split between established commercial offerings (Anthropic's Claude Code, OpenAI's Codex) and open-source/alternative implementations (Gemini CLI, Qwen Code, OpenCode). A significant industry trend is the migration from "magic" auto-behavior toward granular user control, specifically regarding Model Context Protocol (MCP) connectors, session management, and token efficiency. Security and credential hygiene have also moved from peripheral concerns to central platform priorities, driven by recent bug reports involving secret exposure and injection attacks. Furthermore, there is a distinct bifurcation in platform maturity: Western commercial tools (Anthropic, OpenAI) are focusing on UX resumption and cross-platform stability, while certain open-source communities (DeepSeek-TUI, Kimi) are heavily investing in localization, session persistence, and niche runtime stability.

### 2. Activity Comparison

| Tool | New Issues (24h) | Open PRs (24h) | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 | 1 (Open) | **v2.1.345** Released (Resume workflows, Shift-click) |
| **OpenAI Codex** | 15 | 20 (Merged) | `rust-v0.178.0-alpha.3` Released (Experimental features) |
| **Gemini CLI** | 10 | 10 (Merged) | **v0.75.0-nightly** Released (Path fixes, error hygiene) |
| **GitHub Copilot CLI** | 10 | 0 | **v1.0.125-5** Released (Account stability, Gemini fixes) |
| **Qwen Code** | 10 | 10 (Merged) | **v0.29.9** Released (Web Shell warnings, SDK alignment) |
| **OpenCode** | 10 | 10 (Merged) | **v2.5.2** Released (Blob migration fix, Win case-sensitivity) |
| **Kimi Code CLI** | 0 | 1 (Closed) | Stable maintenance phase |
| **Pi** | 10 | 10 (Merged) | **v1.9.1** Released (Radius memberships, UI perf) |
| **DeepSeek-TUI** | 8 | 15 (Open) | v0.10.6 (Session restoration, localization) |
| **DeepGrok (Grok-Build)** | 0 | 0 | No activity |

*Note: Issue counts reflect the "Hot Issues" or active streams listed in the digests. PR counts reflect merged or open progress items.*

### 3. Shared Feature Directions
Several critical feature demands are converging across multiple tool communities, indicating shifting developer priorities:

*   **Granular MCP & Connector Control:** A strong trend toward per-project and per-environment selection of Model Context Protocol tools. This addresses the "all-or-nothing" problem where enabling one tool activates everything. Reported in Claude Code (#106619), OpenCode (OAuth redirect conflicts), and Qwen Code (MCP management APIs).
*   **Session Resumption & State Preservation:** The ability to pause, stop, and crucially *resume* workflows without re-executing completed work is a top priority. Claude Code's `p` key resumption (#2.1.345) and DeepSeek-TUI's tool card restoration (#7745, #7755) highlight a need to prevent data loss and redundant compute costs.
*   **Configuration Persistence & Cross-Account Bridges:** Users are demanding that settings, MCP configurations, and session states survive account switches and version upgrades. Issues like Claude Code's cross-account messaging (#92135) and OpenCode's missing session keys after v1→v2 upgrades (#69729) represent significant friction points.
*   **Windows Stability & Path Handling:** A disproportionate number of bugs affect Windows users, specifically regarding `pwsh` execution, extended-length paths (`\\?\`), and MCP server lifecycle management. This is critical for enterprise adoption.
*   **Subagent & Hook Reliability:** There is a concerted effort to fix "silent fallbacks" and "context leaks." Whether it is Claude Code's skill inline regression (#81312) or Qwen Code's hook context survival after turn cancellation (#20025-20027), the reliability of subagent hand-offs and ACP hooks is a recurring pain point.

### 4. Differentiation Analysis

| Dimension | Claude Code | OpenAI Codex | Gemini CLI / Qwen Code | OpenCode / DeepSeek-TUI |
| :--- | :--- | :--- | :--- | :--- |
| **Primary Focus** | UX polish, workflow resumption, desktop integration. | Model capability, subagent execution, rate-limit management. | Agent reliability, Web Shell UX, AST-aware tooling. | Low-level TUI stability, session persistence, localization. |
| **Target User** | Professional developers, AI-assisted coding power users. | Broad user base, from hobbyists to enterprise teams. | Developers seeking specific model affordances or web-integrated flows. | Open-source enthusiasts, systems programmers, localization-focused users. |
| **Technical Approach** | Proprietary Anthropic models, tight GUI/TUI integration. | OpenAI "Sol" models, heavy reliance on cloud backend capabilities. | Google Gemini models, focus on sandboxing and tool native affinity. | Diverse models (DeepSeek, Qwen), heavy focus on Rust/TUI ecosystems. |
| **Release Cadence** | Steady point releases (v2.x) with incremental UX fixes. | Frequent alpha/beta releases (rust-v0.xx) with experimental features. | Nightly builds with critical bugfixes. | Point releases focusing on infrastructure and stability. |

### 5. Community Momentum & Maturity
*   **Most Active/Innovating:** **OpenAI Codex** shows the highest issue velocity (15 new issues today) and a massive volume of merged PRs (20), indicating rapid, aggressive iteration despite alpha instability. **Claude Code** demonstrates mature, user-driven stabilization; its release of workflow resumption (`p` key) directly addresses long-standing community friction, signaling a shift from feature-gating to reliability-focused engineering.
*   **Rapidly Iterating:** **Qwen Code** and **Gemini CLI** are both releasing nightly/point releases with a focus on "hardening" (hook management, path handling) alongside new features, suggesting a healthy balance of speed and stability.
*   **Stable/Maintenance Phase:** **Kimi Code CLI** and **Grok-Build** show minimal activity, indicating these projects are either in active development pauses or consolidating previous major releases.
*   **Niche Specialization:** **DeepSeek-TUI** and **OpenCode** exhibit strong community focus on specific technical debts (session projection, localization, TUI bugs), which, while less "headline" features, are critical for developer retention in their respective niches.

### 6. Trend Signals for Developers
1.  **The "Resume" Imperative:** The industry is standardizing on workflow resumption as a baseline expectation. Tools that fail to preserve state across interruptions will face increasing friction as agent workflows become longer and more complex.
2.  **MCP as a Governance Layer:** The Model Context Protocol is emerging not just as a tool-invocation standard, but as a primary interface for permission granularity, token budgeting, and environment isolation. Expect to see more "per-project" and "per-route" configuration schemas.
3.  **Platform Parity is a Moving Target:** Windows-specific bugs (path normalization, `pwsh` hangs, sink-threads) are becoming a distinct category of technical debt. Teams prioritizing cross-platform robustness (like Claude Code and Qwen Code) are seeing better community reception than those ignoring OS-specific edge cases.
4.  **Token Economics Drive UX:** Features like "trim system prompt" (#2627 in Copilot CLI) and "disk space warnings" (#20027 in Qwen Code) signal that developers are increasingly sensitive to context window costs and resource limits. Future UX improvements will likely focus on making the "invisible" costs of system prompts and tool selections visible and adjustable.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

**Claude Code Skills Community Highlights Report**
*Data as of 2026-12-11*

### 1. Top Skills Ranking
The following Skills are generating the most community discussion (PRs sorted by attention), based on repository activity from `anthropics/skills`:

| # | PR | Author | Created | Status | Comments | 👍 | Summary |
|---|----|--------|---------|--------|----------|-----|---------|
| **1** | [**#1742**](https://github.com/anthropics/skills/pull/1742) | Kuldeeep18 | 2026-09-08 | **OPEN** | undefined | 0 | Fixes `mcp>=2` streamable HTTP client import and custom headers. Addresses breaking change where `streamablehttp_client` was renamed to `streamable_http_client` and headers are now configured via `create_mcp_http_client`. |
| **2** | [**#1298**](https://github.com/anthropics/skills/pull/1298) | MartinCajiao | 2026-06-10 | **OPEN** | undefined | 0 | Isolates trigger evals and handles Windows/subprocess pipe failures. Fixes false misses, `select()` issues on Windows, and runtime failures incorrectly passing negative examples. |
| **3** | [**#1245**](https://github.com/anthropics/skills/pull/1245) | mrdesouzaphd-cmyk | 2026-06-02 | **OPEN** | undefined | 0 | Adds `notion-spec-to-implementation` and `quantitative-resume-auditor` skills. Transforms product/tech specs into concrete Notion tasks and audits resume quantitative quality. |
| **4** | [**#1980**](https://github.com/anthropics/skills/pull/1980) | Pcmhacker-piro | 2026-10-06 | **OPEN** | undefined | 0 | Avoids `shell=True` in `with_server.py` to prevent command injection (CWE-78) risks from unsanitized user/agent command strings. |
| **5** | [**#1771**](https://github.com/anthropics/skills/pull/1771) | ProofCore-Protocol | 2026-09-15 | **OPEN** | undefined | 0 | Adds `proofcore-contract-auditor` skill for Web3 developers. Performs static analysis of Solidity/Rust smart contracts and anchors audit proofs onto the TON Blockchain. |
| **6** | [**#1734**](https://github.com/anthropics/skills/pull/1734) | rohitjain25 | 2026-09-06 | **OPEN** | undefined | 0 | Detects orphaned docx comments in Word documents. |
| **7** | [**#1703**](https://github.com/anthropics/skills/pull/1703) | 70v-Yoyo | 2026-09-01 | **OPEN** | undefined | 0 | Adds `md2video-audio` skill: zero-cost compilation of Markdown into professional MP4 videos with realistic voiceovers using Marp. |
| **8** | [**#525**](https://github.com/anthropics/skills/pull/525) | kitao | 2026-03-05 | **OPEN** | undefined | 0 | Adds `pyxel` skill for retro game development in Python. Guides implementation, headless input-driven runs, and frame inspection. |

### 2. Community Demand Trends
Analysis of the top 14 Issues reveals these high-demand directions:
*   **Workflow Automation & Safety:** PR #1980 (avoiding `shell=True`) and Issue #492 (trust boundary abuse) show a strong community focus on security and safe automation patterns.
*   **Cross-Platform & Tooling Fixes:** Issues #1120 (Windows socket errors) and #1298 (Windows subprocess failures) indicate demand for robust, platform-agnostic skill infrastructure.
*   **Domain-Specific Expansion:** Significant activity in niche domains: Web3/Blockchain (#1771), Notion integration (#1245), and document format automation (docx/xlsx #1792, #2019).
*   **Quality & Verification:** Issue #1385 (Reasoning Quality Gate Pipeline) and PR #1423 (delivery-verification) highlight a push for session-end quality gates and audit capabilities.

### 3. High-Potential Pending Skills
These active-comment PRs are awaiting merge and may land soon:
*   **#1742** (mcp-builder): Critical fix for MCP v2 compatibility; likely high impact for MCP users.
*   **#1298** (skill-creator): Fundamental fix for trigger evaluation and Windows support; essential for skill reliability.
*   **#1980** (webapp-testing): Security-critical change to avoid `shell=True`.
*   **#1771** (proofcore-contract-auditor): New domain skill for Web3 developers.

### 4. Skills Ecosystem Insight
The community's most concentrated demand is **secure, cross-platform workflow automation and domain-specific tooling fixes**, with a strong undercurrent of quality-gate and trust-boundary improvements.

---
*Report generated from `anthropics/skills` repository data. GitHub links provided for each item.*

---

# Claude Code Community Digest
**Date:** 2026-12-11

---

## 1. Today's Highlights

The Claude Code team released **v2.1.345**, introducing critical workflow resumption and UX improvements. Most significantly, pressing `p` in `/workflows` now allows users to resume previously failed or stopped runs, preventing agents from re-executing completed work. Additionally, Shift-click text selection in fullscreen mode now works across compatible terminals. These updates address long-standing UX friction points in the desktop and TUI interfaces.

**Links:** [v2.1.345 Release](https://github.com/anthropics/claude-code/releases/tag/v2.1.345) | [Issue #105621 - Usage Limits](https://github.com/anthropics/claude-code/issues/105621)

---

## 2. Releases

**v2.1.345** (Released today)
- **Resume failed/stops workflows:** Press `p` in `/workflows` to resume agents that had finished, preventing redundant re-runs.
- **Shift-click text selection:** In fullscreen mode, click the start position, then Shift-click the end to select text without dragging. Works in terminals passing Sh (likely referring to SGR/mouse protocol support).
- Full changelog available on the [release page](https://github.com/anthropics/claude-code/releases/tag/v2.1.345).

---

## 3. Hot Issues (Top 10 by Comment Count)

1.  **[#105621](https://github.com/anthropics/claude-code/issues/105621)** (19 comments) *[BUG]* Usage limits drain drastically faster since mid-October 2026. Users report exponential cost increases with unchanged workflows, prompting investigations into potential backend changes or model routing shifts.
2.  **[#107390](https://github.com/anthropics/claude-code/issues/107390)** (16 comments) *[BUG]* Claude Team weekly usage reached 100% ~30.5 hours after reset. A regression reported during the Nov 4–5 period, suggesting a possible leak or miscalculation in the usage tracking dashboard.
3.  **[#100284](https://github.com/anthropics/claude-code/issues/100284)** (20 comments) *[FEATURE]* Desktop Remote Control: allow more than 6 folders for starting sessions from mobile. High demand for scaling the mobile-to-desktop session handoff beyond the current arbitrary limit.
4.  **[#106619](https://github.com/anthropics/claude-code/issues/106619)** (3 comments) *[FEATURE]* Choose MCP connectors per project and per environment. Users want granular control over which Model Context Protocol connectors are active, rather than account-wide enablement.
5.  **[#92135](https://github.com/anthropics/claude-code/issues/92135)** (8 comments) *[FEATURE]* Cross-account session messaging between accounts one person owns. A requested feature to bridge sessions across different Anthropic accounts owned by a single user.
6.  **[#81312](https://github.com/anthropics/claude-code/issues/81312)** (7 comments) *[CLOSED]* claude-api bundled skill inlines ~227K tokens. A regression where bundled skill packaging defeats progressive disclosure, significantly inflating context usage.
7.  **[#83133](https://github.com/anthropics/claude-code/issues/83133)** (6 comments) *[CLOSED]* A skill's unresolvable `agent:` silently falls back to `general-purpose`. Critics argue the fallback should warn users or error out rather than silently widening the toolset.
8.  **[#82418](https://github.com/anthropics/claude-code/issues/82418)** (6 comments) *[CLOSED]* PermissionRequest hooks never dispatch for agent-teammates. A bug where hooks fire correctly for in-process subagents but fail for cross-process agent-team delegates.
9.  **[#83375](https://github.com/anthropics/claude-code/issues/83375)** (4 comments) *[CLOSED]* Session worktrees are cut from origin/main, not the repo's actual default branch. Causes worktrees to start hundreds of commits behind the actual trunk in non-`main` default branches.
10. **[#82351](https://github.com/anthropics/claude-code/issues/82351)** (3 comments) *[CLOSED]* `claude mcp get` prints raw secret header values in plaintext. Inconsistency between `mcp add` (which redacts) and `mcp get` (which exposes secrets).

---

## 4. Key PR Progress (Top 10)

1.  **[#116004](https://github.com/anthropics/claude-code/pull/116004)** (Open) Check flag values in `gh.sh`. A small but important fix to make `scripts/gh.sh` stricter about flag values (refusing values starting with `-`, missing required values, etc.), improving CLI robustness.
2.  **[#115627](https://github.com/anthropics/claude-code/pull/115627)** (Closed) Add a workflow that hides malware comments. Closed shortly after creation (Dec 9–10) to implement a filter for PowerShell comment injection attacks that appeared in new accounts.
3.  **[#37159](https://github.com/anthropics/claude-code/pull/37159)** (Closed) Add persistent memory and session management system for agents. A merged PR introducing a complete memory/banking system for agents to maintain persistent knowledge across conversations.
4.  **[#76581](https://github.com/anthropics/claude-code/pull/76581)** (Closed) Fix(plugins): harden YAML, path, and symlink handling in scripts. Hardens official plugin scripts against YAML injection, path traversal, and symlink-based credential overwrite attacks.
5.  **[#76576](https://github.com/anthropics/claude-code/pull/76576)** (Closed) Fix(plugin-dev): align userConfig docs and hook validator with v2.1.207 shell-injection fix. Aligns documentation and validators following the v2.1.207 shell-injection mitigation.
6.  **[#76394](https://github.com/anthropics/claude-code/pull/76394)** (Closed) Add Claude Code Launcher - Windows CLI Application. Merged production-ready Windows CLI app bringing Claude capabilities to PowerShell with 14 interactive menu options.
7.  **[#76394](https://github.com/anthropics/claude-code/pull/76394)** (Closed) Overview of the Windows CLI Launcher addition.
8.  **[#76576](https://github.com/anthropics/claude-code/pull/76576)** (Closed) Details on the shell-injection fix alignment for plugin hooks.
9.  **[#76394](https://github.com/anthropics/claude-code/pull/76394)** (Closed) Implementation details for the Windows CLI entry point.
10. **[#76581](https://github.com/anthropics/claude-code/pull/76581)** (Closed) Summary of YAML and symlink hardening fixes applied to the plugin script ecosystem.

---

## 5. Feature Request Trends

Analysis of the latest issue stream reveals three dominant feature directions:

*   **Granular Resource Control:** Users are consistently requesting finer control over usage and connectivity. This includes per-project MCP connector selection (#106619), expanding the mobile remote control folder limit (#100284), and cross-account session messaging (#92135). The trend moves away from account-wide defaults toward project-specific configuration.
*   **Workflow Resilience & UX Polish:** Features like workflow resumption (`p` key in `/workflows`) and Shift-click selection (#2.1.345) highlight a focus on reducing friction and preventing data loss during agent execution. The team is actively closing the gap between CLI/TUI functionality and the web/Desktop app experience.
*   **Security & Credential Hygiene:** A noticeable spike in security-related requests and bug reports, particularly concerning secret masking (#82351) and malware comment injection (#115627). The plugin hardening PRs (#76581, #76576) indicate an ongoing effort to secure the extensibility framework.

---

## 6. Developer Pain Points

Recurring frustrations extracted from the issue base:

*   **Silent Fallbacks & "Magic" Behavior:** Several closed issues (#83133, #82418) highlight developer annoyance when tools silently fall back to `general-purpose` agents or fail to dispatch hooks without clear error messages. The expectation is for explicit warnings or errors when configurations are unresolvable.
*   **Context Leaks & Cost Surprises:** Issues #105621 and #81312 point to a painful discovery cycle where developers find their usage limits drained or context windows inflated unexpectedly (e.g., 227K token inlining). There is a strong demand for better visibility and "progressive disclosure" within the tooling itself.
*   **Platform-Specific Friction:** Windows users report disproportionate issues, including authentication requirements despite API keys being set (#89588) and usage limit drains (#105621). The "not pushed anywhere" delete blocker (#82039) also affects Windows narrow-refspec clones, suggesting the desktop GUI layer still has rough edges compared to the core engine.
*   **MCP & Integration Consistency:** The inconsistency between `claude mcp add` (redacts secrets) and `claude mcp get` (exposes them) (#82351) is a frequent gripe. Additionally, the inability to select MCP connectors per environment forces users to enable all tools for every session, violating the principle of least privilege.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# Codex Community Digest – 2026-12-11

**Today's Highlights**
A wave of 15 issues opened today highlights persistent stability and rate-limiting challenges. The most urgent is #67206, where response streams repeatedly fail despite reconnection attempts, affecting GPT-6.1 Sol Ultra users. Concurrently, the release of `rust-v0.178.0-alpha.3` introduces experimental features like conversation switching and plugin search via `/plugins`, though the alpha status signals ongoing refinements.

**Releases**
`rust-v0.178.0-alpha.3` is the latest pre-release, featuring the ability to switch between conversations, side chats, and Command Center tasks while preserving live output and editor state. It also adds `/plugins` autocomplete for searching installed ChatGPT plugins in the Cloud. Note: This is an alpha release and may contain breaking changes.

**Hot Issues (Top 10)**

| Issue | Why It Matters | Community Reaction |
| :--- | :--- | :--- |
| [#67206](https://github.com/openai/codex/issues/67206) | Response streams fail repeatedly despite reconnection attempts, disrupting GPT-6.1 Sol Ultra workflows. | High impact; users report repeated `stream disconnected` errors. |
| [#67198](https://github.com/openai/codex/issues/67198) | "Message limit reached" disables Send before the first message in new Work chats. | Frustration with rate limits blocking new conversations after partial recovery. |
| [#67182](https://github.com/openai/codex/issues/67182) | Development runs spend excessive time (115+ min) on source inspection with no implementation. | Critique of model behavior getting stuck in inspection loops. |
| [#67187](https://github.com/openai/codex/issues/67187) | GPT-6.2 Sol Ultra project audit recommends starting work already completed. | Concerns about redundant processing and status awareness. |
| [#67179](https://github.com/openai/codex/issues/67179) | Text-only creative requests on Max/Terra take 60–97 minutes. | Significant delays for basic text tasks, questioning model efficiency. |
| [#67168](https://github.com/openai/codex/issues/67168) | Model capacity errors interrupt executing runs with subagents. | Interrupts ongoing work, particularly painful during subagent execution. |
| [#67181](https://github.com/openai/codex/issues/67181) | Pro research execution ends without outputs or recovery checkpoints. | Loss of work product after long runs; checkpoint reliability is critical. |
| [#67184](https://github.com/openai/codex/issues/67184) | Escalated reliability cases lose continuity and require repeated intake. | Support workflow frustration; 16-day gap between escalation and follow-up. |
| [#67183](https://github.com/openai/codex/issues/67183) | Hosted execution interruptions leave temporary files or checkpoints unavailable. | Data integrity risk; interrupted executions leave orphaned state. |
| [#67178](https://github.com/openai/codex/issues/67178) | Daybreak overlay blocks ordinary development continuation prompts. | UI overlay obstruction impeding developer productivity. |

**Key PR Progress (Top 20)**

| PR | Change |
| :--- | :--- |
| [#67159](https://github.com/openai/codex/pull/67159) | Preserves stdin write order in exec-server, preventing interleaved chunks. |
| [#67142](https://github.com/openai/codex/pull/67142) | Uses stable fixture auth in Dot image reconnect tests for deterministic identity. |
| [#67139](https://github.com/openai/codex/pull/67139) | Enables waking idle hosted roots on agent messages, improving responsiveness. |
| [#67130](https://github.com/openai/codex/pull/67130) | Keeps writable roots visible when sandbox metadata cannot resolve, aiding debugging. |
| [#67125](https://github.com/openai/codex/pull/67125) | Forwards turn submitter session attribution over Responses WebSockets. |
| [#67107](https://github.com/openai/codex/pull/67107) | Defers command environment setup to the sandboxed credential-file child. |
| [#67096](https://github.com/openai/codex/pull/67096) | Preserves write restrictions across overlapping Seatbelt grants on macOS. |
| [#67076](https://github.com/openai/codex/pull/67076) | Makes the skill catalog layout configurable per model. |
| [#67077](https://github.com/openai/codex/pull/67077) | Accepts image responses with unknown quality values, preventing deserialization failures. |
| [#67075](https://github.com/openai/codex/pull/67075) | Measures first-turn waits for startup WebSocket prewarm for performance profiling. |

**Feature Request Trends**
The issue volume reveals three strong demand clusters:
1. **Reliability & Checkpointing**: Users urgently need executions to save state and resume after interruptions (#67183, #67181).
2. **Rate-Limit Transparency**: "Message limit reached" errors appear without warning or context, blocking new chats (#67198, #67171).
3. **Model Behavior Refinement**: Complaints about getting stuck in inspection loops (#67182) and redundant audit rounds (#67187) suggest a need for better task decomposition and progress tracking.

**Developer Pain Points**
Recurring frustrations center on **session instability** and **opaque limits**. The "Reconnecting" loop (#64921, #67206) and sudden "Selected model is at capacity" interruptions (#67168) disrupt long-running workflows. Users also report that Defender removal of runtimes (#67190) and Defender-triggered crashes (#38877) create environment instability. Finally, the lack of persistent recovery checkpoints means hours of work can be lost when executions fail silently.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

Here is the Gemini CLI community digest for 2026-12-11.

### Today's Highlights
The Gemini CLI nightly build (v0.75.0-nightly.20261211) was released, featuring critical fixes for POSIX path handling and error reporting hygiene. Community attention remains fixed on the subagent stability crisis, specifically regarding `codebase_investigator` reporting success despite hitting turn limits, and the Browser Agent's failure to respect user configuration overrides.

### Releases
*   **v0.75.0-nightly.20261211.g3b93d2ada**: This nightly build includes two key fixes: preventing error reports from polluting the shared temp directory and preserving literal backslashes during POSIX path normalization.

### Hot Issues (Top 10)
1.  **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)**: Subagent `codebase_investigator` reports `status: "success"` and `Termination Reason: "GOAL"` even after hitting `MAX_TURNS`. This misleading status hides critical interruptions, causing downstream agents to act on incomplete data.
2.  **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)**: Proposal to leverage Gemini 3 models' native bash affinity via "Zero-Dependency OS Sandboxing." This aims to utilize the model's preferred toolset while maintaining security.
3.  **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)**: The Generalist agent causes `gemini-cli` to hang indefinitely on simple tasks like folder creation. Users report it is unresponsive unless instructed not to defer to sub-agents.
4.  **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)**: An EPIC tracking the value of AST-aware file reads and codebase mapping. The community is investigating tools like tilth and glyph to reduce token noise and improve precision.
5.  **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)**: Users report the model does not utilize custom skills and sub-agents proactively, requiring explicit instruction to engage them for related tasks.
6.  **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)**: The Browser Agent ignores `settings.json` overrides, specifically `maxTurns`, defaulting to internal configurations instead of user preferences.
7.  **[#20079](https://github.com/google-gemini/gemini-cli/issues/20079)**: Symlinks in `~/.gemini/agents/filename.md` are not recognized as valid agent definitions, breaking the subagent discovery workflow.
8.  **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)**: The model occasionally uses destructive commands like `git reset --force` in complex operations, raising concerns about resource safety.
9.  **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)**: The browser subagent fails specifically in Wayland environments, a recurring platform-specific stability issue.
10. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)**: Gemini CLI encounters a 400 error when more than 128 tools are available, highlighting a need for smarter tool-scope limiting.

### Key PR Progress (Top 10)
1.  **#30751**: Fix sanitizes terminal control sequences in the window title and confirmation queue, preventing visual artifacts in terminal emulators.
2.  **#30750**: Fix ensures the shell tool skips unrecognized non-numeric lines during background PID parsing, preventing `NaN` from appearing in tool results.
3.  **#30747**: Fix addresses serialization of `undefined` and `bigint` tool results, preventing JSON.stringify crashes when tools return side-effects.
4.  **#30748**: Fix aligns shell comment and line-continuation parsing with actual bash word boundaries, resolving parsing discrepancies between the CLI and bash.
5.  **#30732**: Fix ensures a leading newline is appended before writing to unterminated JSONL session files, preventing data corruption on resume.
6.  **#30731**: Fix prevents `InvalidStream` and hook-terminated turns from falling through to `checkNextSpeaker`, stopping unbounded "Please continue." loops.
7.  **#30722**: Fix recognizes symlinked `.md` agent definition files, allowing agents to be loaded from external dotfiles paths.
8.  **#30552**: Fix respects active YOLO mode in taint and build file checks, ensuring safety constraints are not bypassed during high-speed execution.
9.  **#30603**: Docs document how to delegate to external CLI agents, clarifying the mechanics of `!{...}` shell injection for secondary agents.
10. **#30487**: Closed PR fixing a promise rejection in `handleApprovalModeChanged` that was causing unhandled errors when the ACP connection closed.

### Feature Request Trends
The issue data reveals a strong pivot toward **agent intelligence and reliability**. The top requested directions are:
*   **Subagent Autonomy & Discovery**: Requests for the model to automatically utilize skills and sub-agents without explicit prompting (Issue #21968) and the ability to discover local agents via `settings.json` (Issue #18285).
*   **Safety & Destructive Operations**: A clear demand for the model to "stop/discourage destructive behavior" during git operations and file management (Issue #22672).
*   **Persistent Infrastructure**: Significant interest in replacing in-context task tracking with persistent, file-based CRUD operations to solve "context rot" and session memory loss (Issue #18836).
*   **AST Integration**: A technical shift toward AST-aware tools for more precise code reads and searches, reducing the token overhead of current regex-based methods (Issue #22745).

### Developer Pain Points
*   **Subagent "Hallucination" of Success**: The most critical pain point is subagents (specifically `codebase_investigator`) reporting `GOAL` success after hitting `MAX_TURNS`, leaving downstream processes unaware of the interruption.
*   **Configuration Ignorance**: The Browser Agent and specific tool behaviors frequently ignore user-defined `settings.json` overrides (e.g., `maxTurns`), forcing users to constantly re-configure or work around defaults.
*   **Symlink & Path Handling**: Ambiguity around symlink recognition in agent directories and literal backslash handling in paths creates friction when managing complex, dotfile-synced workspaces.
*   **Hang & Stability**: The Generalist agent's tendency to hang indefinitely on simple operations, combined with the Browser Agent's Wayland failures, represents a significant barrier to daily driver usage on Linux environments.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

Here is the GitHub Copilot CLI community digest for 2026-12-11.

### **Today's Highlights**
The CLI community has seen two major developments today: the release of v1.0.125-5 with critical fixes for account switching and MCP stability, and the rapid emergence of high-priority Windows-specific bugs following the latest update. The integration of sandbox and authentication improvements suggests a focus on stabilizing cross-platform workflows ahead of the holiday season.

### **Releases**
*   **v1.0.125-5**: This release focuses on stability and account management. Key fixes include preventing duplicate policy revocation warnings when switching GitHub accounts and ensuring sessions persist on the selected account during connector re-authorization. Notably, it also resolves HTTP 400 errors affecting Gemini sessions.
*   **v1.0.125-4**: This update introduces the ability for ACP clients to send follow-up messages to Copilot during an active turn without canceling or restarting it.

### **Hot Issues** (Top 10)
1.  **#5734 – Windows tgrep Process Spawning**: Users report that with `tgrep` enabled, the CLI spawns/exits ~30 processes per minute, competing for OS push locks and causing significant delays. [Link](https://github.com/github/copilot-cli/issues/5734) – Critical for Windows power users.
2.  **#5737 – Windows Path Normalization**: The Sessions tab and `/resume` picker display paths in both standard and `\\?\` extended-length formats, hurting readability and search functionality. [Link](https://github.com/github/copilot-cli/issues/5737)
3.  **#5724 – Windows pwsh.exe Failures**: Launching `pwsh.exe` fails with `os error 1223` after ~20 seconds, breaking plugin hooks and the shell tool. [Link](https://github.com/github/copilot-cli/issues/5724)
4.  **#5717 – WorkIQ MCP Sign-in Hang**: Windows users experience hanging Entra sign-ins for the WorkIQ plugin, with the process spinning indefinitely. [Link](https://github.com/github/copilot-cli/issues/5717)
5.  **#5611 – Entra Sign-in Input Failure**: On macOS, the Microsoft Entra sign-in window ignores keyboard input and paste actions, making authentication difficult. [Link](https://github.com/github/copilot-cli/issues/5611)
6.  **#5664 – Hidden Final Answer**: Opus 5.5's `narration` block is incorrectly shown as reasoning, and `task_complete` summaries no longer repeat it, hiding the final output from users. [Link](https://github.com/github/copilot-cli/issues/5664)
7.  **#5636 – MCP Token Expiry**: Remote MCP connections close when access tokens expire because list-change subscription recovery fails to refresh tokens in time. [Link](https://github.com/github/copilot-cli/issues/5636)
8.  **#2627 – Configurable System Prompt**: A long-standing feature request to allow users to reduce the fixed token overhead of the system prompt, which consumes ~10% of a 200K context window. [Link](https://github.com/github/copilot-cli/issues/2627) – High community engagement (27 👍).
9.  **#4695 – MCP Token Reuse**: OAuth tokens for HTTP servers are not reliably reused across sessions, forcing repeated re-auth due to duplicate cache-key entries. [Link](https://github.com/github/copilot-cli/issues/4695)
10. **#5735 – Resumed Session 400 Error**: Resumed sessions get stuck with HTTP 400 errors after the Responses replay strips a required program item ID. [Link](https://github.com/github/copilot-cli/issues/5735)

### **Key PR Progress** (Top 10)
*No pull requests were merged in the last 24 hours.*

### **Feature Request Trends**
The issue queue reveals a strong demand for **context efficiency and Windows stability**. The most requested direction is the ability to **trim the system prompt** (Issue #2627) to reduce token overhead. There is also significant interest in **MCP OAuth reliability**, specifically the ability to reuse tokens across sessions without re-authentication (Issues #4695 and #5636). On the platform side, developers are consistently requesting better **Windows path handling** and **process stability** for tools like `pwsh` and `tgrep`.

### **Developer Pain Points**
1.  **Windows Process Instability**: A cluster of recent bugs (#5734, #5724, #5717) indicates that the latest CLI update has introduced significant friction for Windows users, particularly regarding `pwsh` execution, `tgrep` performance, and plugin sign-ins.
2.  **Authentication Friction**: Issues #5611 and #5717 highlight ongoing problems with Entra ID/Microsoft sign-in workflows, specifically input recognition in sign-in windows and code 2001 errors related to device permissions.
3.  **Context Token Bloat**: The system prompt's token consumption remains a primary concern for users with large tool catalogs, driving requests for configurable prompts to optimize context windows.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

**Kimi Code CLI Community Digest**
**Date:** 2026-12-11

### 1. Today's Highlights
The Kimi Code CLI community remains relatively quiet today, with no new releases or issues reported in the last 24 hours. The primary activity centers on a single, significant closed pull request focused on improving the Web UI's reliability. The project appears to be in a stable maintenance phase, with development focus likely shifting toward internal refinements and preparing for the next major feature cycle.

### 2. Releases
No new versions were published in the last 24 hours.

### 3. Hot Issues
*There were no new issues updated in the last 24 hours.*

### 4. Key PR Progress
*   **#1669 [CLOSED] fix(web): Improve WebSocket reconnection experience in Web UI**
    *   **Author:** zgat | **Updated:** 2026-12-11
    *   **Summary:** This pull request addresses a critical stability issue within the Web User Interface. It improves the WebSocket reconnection logic, likely reducing session drops and improving the resilience of the real-time code execution and streaming features when network conditions fluctuate.
    *   **Link:** [MoonshotAI/kimi-cli PR #1669](https://github.com/MoonshotAI/kimi-cli/pull/1669)

### 5. Feature Request Trends
With no new issues submitted recently, the trend data is static. However, based on the project's history and the recent PR focus on Web UI stability, the community continues to prioritize:
*   **Web UI Reliability:** Enhancing the robustness of the browser-based interface.
*   **Agent Capabilities:** Improvements to the autonomous coding agent's reasoning and tool-use capabilities.
*   **Integration Expansion:** Support for additional programming languages and framework integrations.

### 6. Developer Pain Points
The recent focus on WebSocket reconnection (#1669) highlights a recurring developer pain point: **intermittent connectivity and session stability** when using the Web UI. Developers frequently express frustration when real-time coding sessions are disrupted by network hiccups, leading to lost context or broken streams. Improving the "reconnect and resume" flow is a high-value target for reducing developer friction.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest - 2026-12-11

---

## Today's Highlights

A busy day of releases and urgent fixes dominates the OpenCode landscape. The most significant event is the release of v2.5.2, which addresses the critical blob catalog migration failure that could prevent upgrades for users on celld/Nix platforms, plus a targeted fix for the Windows case-sensitivity project identity bug. Simultaneously, the subagent session continuation bug (Issue #59293) remains actively triaged with 11 comments, indicating ongoing work to fix deep integration issues. The community also sees movement on the MiniMax M3.1 Flash thinking depth problem and the persistent NUL bytes issue from Venice AI provider.

---

## Releases

### v2.5.2 (Released 2026-12-11)
- **blob_catalog migration fix**: Resolves the celld regression where `readdir` synchronous throws broke startup for Durable Objects created before v2.4.4 (closes #69969)
- **Windows path case-sensitivity fix**: Addresses project identity splitting when opening projects with different path casing, preventing empty sessions and duplicate MCP/plugin initialization (closes #52501)
- **General stability improvements** including Nix flake hash updates and certificate error hints

---

## Hot Issues (Top 10)

1. **[#59293](https://github.com/anomalyco/opencode/issues/59293)** - *subagent: sessionID continuation always fails with 'Subagent session not found: ses'* (11 comments, 👍:1)
   - **Why it matters**: The `subagent` tool's session ID continuation is fundamentally broken—any `sessionID` value gets normalized to `"ses"`, making it impossible to continue existing subagent conversations. New subagent spawning works, but continuation is impossible.

2. **[#54801](https://github.com/anomalyco/opencode/issues/54801)** - *MiniMax M3.1 Flash Preview offers no thinking depth variants* (11 comments, 👍:2)
   - **Why it matters**: The catalog declares a five-level reasoning-effort ladder for `MiniMax-M3.1-Flash-Preview`, but OpenCode resolves zero variants, forcing users to hand-write the entire `variants` array in `opencode.json`.

3. **[#52501](https://github.com/anomalyco/opencode/issues/52501)** - *Windows path case sensitivity silently splits project identity* (11 comments, 👍:0)
   - **Why it matters**: On Windows, project identity is keyed by literal path string, so opening the same project with different casing creates a second empty project with an empty session list and re-initializes MCP servers/plugins.

4. **[#69691](https://github.com/anomalyco/opencode/issues/69691)** - *pty: orphaned opencode-pty daemon spins at 100% CPU forever after service restart* (9 comments, 👍:0, corrected 2026-12-11)
   - **Why it matters**: The root cause was forked terminal children wedged in glibc's post-fork stack reclaim, not the daemon main loop. Service restarts orphan already-wedged children.

5. **[#58354](https://github.com/anomalyco/opencode/issues/58354)** - *server: shell tool output containing NUL bytes bricks the session* (8 comments, 👍:0)
   - **Why it matters**: The Venice AI provider rejects request strings containing NUL bytes with a 400 error, breaking sessions that handle binary shell output.

6. **[#69729](https://github.com/anomalyco/opencode/issues/69729)** - *Previously saved session keys are missing or inaccessible after upgrading from v1 to v2.5.1* (7 comments, 👍:0)
   - **Why it matters**: Session persistence across major version upgrades is broken, leaving users unable to resume saved conversations after upgrading from v1 to v2.5.1.

7. **[#69998](https://github.com/anomalyco/opencode/issues/69998)** - *DeepSeek V4 Pro missing from OpenCode Go model list* (5 comments, 👍:0)
   - **Why it matters**: `deepseek-v4-pro` is absent from the desktop model picker despite being listed in the Go catalog, while `deepseek-v4.1-flash` works normally.

8. **[#69336](https://github.com/anomalyco/opencode/issues/69336)** - *Child session opened as a tab loses its parent and sits at top level* (2 comments, 👍:0)
   - **Why it matters**: Desktop sidebar sessions with `parentID` nest correctly until opened in a tab, at which point rows are built with `parentKey: undefined` and drop from children lists.

9. **[#70008](https://github.com/anomalyco/opencode/issues/70008)** - *mcp: service holds the configured OAuth redirect_uri port, so its own integration.oauth.connect fails* (2 comments, 👍:0)
   - **Why it matters**: When a remote MCP server names a fixed `redirect_uri` (required by Google), the background service binds that port, preventing its own OAuth endpoint from binding.

10. **[#69755](https://github.com/anomalyco/opencode/issues/69755)** - *CLI: `run` silently hangs and exits 0 when snapshot capture fails on Windows* (2 comments, 👍:0)
    - **Why it matters**: On Windows, git snapshot capture failures cause `opencode run` to print nothing, dispatch no model call, and return exit code 0, making problems very hard to attribute.

---

## Key PR Progress (Top 10)

1. **[#70016](https://github.com/anomalyco/opencode/pull/70016)** - *fix(ai): strip NUL bytes from outgoing requests*
   - **What**: Fixes the Venice AI provider NUL bytes issue (#58354) by stripping NUL bytes from tool output before sending to AI providers.

2. **[#70018](https://github.com/anomalyco/opencode/pull/70018)** - *fix(core): tolerate readdir throwing in the blob catalog migration*
   - **What**: Closes #69969 - Makes `readdir` calls in blob catalog migration async-compatible by using `catch(() => [])` pattern properly.

3. **[#70020](https://github.com/anomalyco/opencode/pull/70020)** - *fix(core): supersede pending OAuth attempts before rebinding*
   - **What**: Closes #70008 - Ensures pending OAuth connections are cancelled before rebinding to prevent port conflicts.

4. **[#69991](https://github.com/anomalyco/opencode/pull/69991)** - *fix(cli-rs): re-arm sticky scroll when wheeling up from navigation slack*
   - **What**: Fixes TUI scrolling behavior when navigating from slack/empty areas in the native terminal interface.

5. **[#70011](https://github.com/anomaly.co/opencode/pull/70011)** - *feat(core): publish apps to OpenCode Console*
   - **What**: New feature enabling the Console artifact provider to publish apps including server code, SQLite/KV storage, blobs, secrets, and SPA variants.

6. **[#70012](https://github.com/anomalyco/opencode/pull/70012)** - *fix(app): show background image and video jobs*
   - **What**: Lists running image and video jobs above the composer after turns complete, providing visibility into long-running generation tasks.

7. **[#69380](https://github.com/anomalyco/opencode/pull/69380)** - *fix(ai): preserve explicit traceparent in HTTP requests*
   - **What**: Closes #49038 - HTTP client now preserves user-specified `traceparent` headers instead of overwriting them with trace context.

8. **[#66754](https://github.com/anomalyco/opencode/pull/66754)** - *fix(ai): send null content for an empty assistant turn with tool calls*
   - **What**: Closes #66749 - Ensures `content: null` is sent when an assistant turn has tool calls but no text parts, preventing malformed chat messages.

9. **[#69643](https://github.com/anomalyco/opencode/pull/69643)** - *fix(nix): update x86_64-linux node_modules hash*
   - **What**: Closes #69641 - Updates the stale Nix flake hash for x86_64-linux node_modules to match current dependencies and Bun version.

10. **[#69431](https://github.com/anomalyco/opencode/pull/69431)** - *feat(core): open session tabs from tools in the desktop app and TUI*
    - **What**: New feature allowing agents to open session tabs from tools, fixing the issue where agent-created sessions never appeared in desktop sidebar tab layouts.

---

## Feature Request Trends

- **Interactive PTY/REPL support**: Repeated requests for a dedicated tool to drive interactive pseudoterminals across multiple steps (REPLs, debuggers, `psql`, `redis-cli`). Issue #65017 proposes this as a core feature.

- **Desktop UI enhancements**: Consistent requests for token/usage panels, project sidebar restoration, and working directory display in session headers. Issues #68716, #65950, and #66491 reflect desire for better desktop observability and navigation.

- **MCP and provider integration**: Auto-backgrounding long tool calls, OAuth redirect URI conflicts, and model list completeness (DeepSeek V4 Pro, MiniMax thinking depths) indicate friction in multi-provider workflows.

- **Session persistence and migration**: Cross-version session compatibility (v1→v2), blob catalog migration reliability, and case-sensitivity bugs on Windows show enterprise/ power-user concerns about data safety during upgrades.

- **TUI customization**: Expanded tool call views by default, sticky scroll behavior, and link-click debouncing suggest power users want fine-grained control over the terminal interface.

---

## Developer Pain Points

1. **Windows path handling**: Case-sensitive path splitting creates phantom projects, breaks MCP/plugin initialization, and causes `opencode run` to silently hang on git failures. This is the highest-frequency platform-specific bug.

2. **Session persistence across upgrades**: Upgrading from v1 to v2.x loses saved session keys/IDs, forcing users to restart conversations. The blob catalog migration failure on celld compounds this by potentially blocking upgrades entirely.

3. **AI provider compatibility**: NUL bytes in shell output, missing model variants (MiniMax thinking depths, DeepSeek V4 Pro), and OAuth port conflicts create friction when working with diverse LLM providers.

4. **Subagent session management**: The broken `sessionID` continuation mechanism means the `subagent` tool cannot resume conversations, limiting its usefulness for multi-step autonomous workflows.

5. **TUI usability**: Silent exits, link-click duplication, and scrolling anomalies degrade the developer experience, particularly for users relying on the native interface for extended sessions.

6. **Migration risk**: The `readdir` synchronous throw issue in blob catalog migration means users on certain platforms (celld, Nix) face upgrade blockers unless they manually intervene or wait for patches.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

### Pi Community Digest - 2026-12-11

**Today's Highlights**
The Pi team released v1.9.1, introducing Radius memberships to extend Pi's inference capabilities and refining system prompt formatting for model names. Meanwhile, the development pace remained intense, with 40+ issues and PRs merged or updated today alone, focusing heavily on Windows stability, transcript rendering performance, and MCP server lifecycle management.

**Releases**
*   **v1.9.1**: Released today. Key changes include the shipping of **Radius memberships** (extending Pi starting with Inference) and a fix where the system prompt now explicitly names the model sent during switches (resolving issues with Qwen4 35B A3B skipping prompts). [Release v1.9.1](https://github.com/badlogic/pi-mono/releases/tag/v1.9.1)

**Hot Issues** (Top 10 by engagement)
1.  **#7547 [OPEN] Windows sink-thread**: The most commented thread (103 comments) explores the fragmentation of the Windows user experience. Community members are debating whether core resources should focus on native Windows support or delegate to extensions. [Link](https://github.com/earendil-works/pi/issues/7547)
2.  **#9549 [OPEN] Large transcripts re-render**: A performance bug where large transcripts cause full re-renders every frame, saturating a core on Windows 11 with 2 logical cores. Users report significant UI jank. [Link](https://github.com/earendil-works/pi/issues/9549)
3.  **#10287 [OPEN] getContextUsage() overestimates**: A bug where a retryable network error caused context usage to spike from ~42k to 330k tokens, breaking token budgeting. [Link](https://github.com/earendil-works/pi/issues/10287)
4.  **#12367 [CLOSED] OpenAI drops reasoning items**: A p0 bug where OpenAI dropped reasoning items with `prefix_mismatch` after updating to v1.6.0. The issue is now closed, but highlights ongoing stability concerns with reasoning modes. [Link](https://github.com/earendil-works/pi/issues/12367)
5.  **#12996 [CLOSED] qwen-token-plan clamping**: A catalog issue where `qwen3.8` forces `off` to `low`, preventing users from disabling thinking, while older Qwen models have uncapped thinking levels. [Link](https://github.com/earendil-works/pi/issues/12996)
6.  **#12995 [CLOSED] RPC set_model fails**: A race condition where `set_model` fails with "Model not found" immediately after startup if the catalog refresh hasn't completed, though it works seconds later. [Link](https://github.com/earendil-works/pi/issues/12995)
7.  **#13002 [CLOSED] Pi as a minimal coding agent harness should not have ads on startup**: A highly upvoted (17 👍) request to remove the fullscreen ad introduced in a recent commit, citing user experience concerns. [Link](https://github.com/earendil-works/pi/issues/13002)
8.  **#12998 [CLOSED] schema conformance suite Windows failures**: 936 tests fail on Windows because the schema suite builds file names with `relative()`, yielding backslashes that break format assertions. [Link](https://github.com/earendil-works/pi/issues/12998)
9.  **#12997 [CLOSED] Empty stopReason="length" thinking-only turns**: A bug on Google Vertex where thinking-only turns with `stopReason: "length"` burn all 65k output tokens and loop on replay, causing token exhaustion. [Link](https://github.com/earendil-works/pi/issues/12997)
10. **#13003 [CLOSED] Supply chain hack**: A concerning report of a "super obtrusive and shitty animated AD" being inserted into the minimal pi agent upon startup via a supply chain hack. [Link](https://github.com/earendil-works/pi/issues/13003)

**Key PR Progress** (Top 10 merged/updated)
1.  **#13011 [CLOSED] fix(durable): drain stdio before post-exit**: Fixes issue #12157. Deferres post-exit grace callbacks to ensure stdout/stderr output is fully read before destruction when the event loop is blocked. [Link](https://github.com/earendil-works/pi/pull/13011)
2.  **#13007 [CLOSED] fix(coding-agent): compact single-user overflow histories**: Fixes a compaction bug where a single oversized user turn could not be compacted, leaving no summarizable messages and blocking future turns. [Link](https://github.com/earendil-works/pi/pull/13007)
3.  **#12969 [CLOSED] feat(coding-agent): name the model in the system prompt**: Implements the change noted in v1.9.1, adding a `<model>` section to the system prompt that names the target model, fixing caching issues across model switches. [Link](https://github.com/earendil-works/pi/pull/12969)
4.  **#12994 [CLOSED] fix(coding-agent): send llama.cpp effort levels**: Follow-up to #12992; ensures llama.cpp models send graded `reasoning_effort` levels correctly within `chat_template_kwargs` rather than topping level, preserving thinking states. [Link](https://github.com/earendil-works/pi/pull/12994)
5.  **#12992 [CLOSED] fix(coding-agent): offer llama.cpp template effort levels**: The primary fix for #10702/#9016, adding graded effort level support and keeping thinking active for sleeping/unloaded llama.cpp models. [Link](https://github.com/earendil-works/pi/pull/12992)
6.  **#12991 [CLOSED] fix(tui): reuse unchanged rows**: Optimizes the TUI rendering pipeline to only re-render rows that changed, significantly reducing CPU usage during streaming frames. [Link](https://github.com/earendil-works/pi/pull/12991)
7.  **#12980 [CLOSED] fix(mcp): kill stdio server trees on Windows**: Addresses the issue where MCP stdio servers and their grandchildren persist running after a Pi host force-close on Windows. [Link](https://github.com/earendil-works/pi/pull/12980)
8.  **#12979 [CLOSED] fix(mcp): end StdioTransport.close() at its deadline**: Fixes a hang where `StdioTransport.close()` never resolves if a process inherited the pipes and no kill signal reached it. [Link](https://github.com/earendil-works/pi/pull/12979)
9.  **#12986 [CLOSED] ci: run test suites on macOS**: Infrastructure PR to ensure CI test suites run on macOS via `test.sh`, parity with Linux behavior. [Link](https://github.com/earendil-works/pi/pull/12986)
10. **#12959 [CLOSED] fix(tui): incrementally lex streaming Markdown**: Optimizes Markdown rendering by incrementally lexing only new text instead of re-lexing the entire message on every frame, reducing per-frame costs from ~40% to negligible. [Link](https://github.com/earendil-works/pi/pull/12959)

**Feature Request Trends**
The issue queue reveals a strong focus on **developer experience and cross-platform parity**. The most requested directions include:
*   **Windows-first stability**: Issues #7547 and #12980 highlight a community demand for robust Windows support, specifically regarding sink-threads and MCP server cleanup.
*   **TUI Performance**: A cluster of PRs (#12991, #12982, #12959) target the "regular mode" rendering pipeline, indicating a desire for Pi to remain responsive even with large contexts or busy event loops.
*   **MCP Extension Maturity**: Several PRs (#12757, #12980, #12979) focus on the Model Context Protocol, specifically stabilizing stdio server lifecycle and auth provider integration.
*   **Context Management**: Issues #13006 and #13010 touch on auto-compaction boundaries and selectable context sizes, suggesting users want more granular control over memory/context windows without manual JSON hacking.

**Developer Pain Points**
*   **Windows Fragmentation**: The highest-engagement issue (#7547) underscores that Pi's Windows support is currently a "patchwork" of different execution methods, making it difficult to prioritize bug fixes or documentation.
*   **Transcript Rendering Overhead**: Large contexts cause CPU saturation (#9549), with the current implementation re-rendering entire transcripts on every UI tick.
*   **MCP Server Lifecycle on Windows**: Force-closing the Pi host leaves orphaned MCP stdio servers running in the background (#12749, #12980), a significant reliability concern for automation workflows.
*   **Prompt Caching Inconsistency**: Model switches can invalidate prompt caches or reorder tool lists (#12547, fixed in #12969), leading to `prefix_mismatch` errors or thinking blocks being dropped by Anthropic models.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

### Qwen Code Community Digest
**Generated on:** 2026-12-11

---

### 1. Today's Highlights
The Qwen Code ecosystem released **v0.29.9** across CLI, Desktop, and SDK variants, introducing critical disk space warnings for the Web Shell daemon and sessions. Beyond the release, the community actively addressed performance and stability concerns, notably proposals to optimize MySQL/Java CPU usage on hosted agents and fixes for ACP hook event handling.

### 2. Releases
*   **v0.29.9 (CLI/Desktop/SDK):** The major recent release bundles CLI 0.29.9. Key highlights include a Web Shell warning system that checks disk space (daemon data, workspaces, temp) every 30 seconds to prevent runtime failures, and sessions now gaining `server-owned recencyAt` ordering.
*   **sdk-typescript-v0.1.50:** This SDK release bundles CLI version 0.29.9, ensuring the TypeScript tooling is aligned with the latest backend improvements.

### 3. Hot Issues (Top 10)
These issues were active or updated in the last 24 hours and represent current community priorities:

1.  **[#19918](https://github.com/QwenLM/qwen-code/issues/19918):** *feat(web-shell): render turn-attributed session artifacts* - Requests rendering Managed Agent deliverables and session artifacts in the UI. High demand for better visibility of agent output.
2.  **[#20027](https://github.com/QwenLM/qwen-code/issues/20027):** *ACP shared loop: PreToolUse context survives a turn cancelled* - A bug where hook context persists incorrectly after turn cancellation, breaking expected ACP behavior.
3.  **[#20026](https://github.com/QwenLM/qwen-code/issues/20026):** *ACP shared loop: lost Runtime call outcome with socket cause* - Critical bug where failed Runtime calls lose their error kind, making debugging difficult.
4.  **[#20025](https://github.com/QwenLM/qwen-code/issues/20025):** *core: PermissionRequest hook replacement never releases original invocation* - Memory leak risk where superseded hook invocations are not cleaned up.
5.  **[#19733](https://github.com/QwenLM/qwen-code/issues/19733):** *proposal(managed-agent): cut MySQL and Java CPU per resident Hosted Turn* - Performance proposal to curb resource starvation caused by MySQL and Java processes on shared hosts.
6.  **[#19676](https://github.com/QwenLM/qwen-code/issues/19676):** *[CLOSED] Main CI failed: Qwen Code CI - ts-file-size-ratchet* - A recurring CI ratchet test; closure indicates the issue was likely resolved or the head moved past it.
7.  **[#20011](https://github.com/QwenLM/qwen-code/issues/20011):** *fix(core): detect macOS local extension turn mounts via mount flags* - Fix for macOS extension mount detection reliability.
8.  **[#20006](https://github.com/QwenLM/qwen-code/issues/20006):** *perf(core): eliminate large usage-record fallbacks* - Performance improvement to avoid full JavaScript replays for large usage transcripts.
9.  **[#19910](https://github.com/QwenLM/qwen-code/issues/19910):** *[CLOSED] Main CI failed: Qwen Code CI - session-pr-refresh* - Another CI stability fix completed.
10. **[#19586](https://github.com/QwenLM/qwen-code/issues/19586):** *[CLOSED] Managed Agent gate - HostedShellLifecycleRecoveryIT* - Infrastructure test gate resolved.

### 4. Key PR Progress (Top 10)
Merged or active PRs shaping the product direction:

1.  **[#20018](https://github.com/QwenLM/qwen-code/pull/20018):** *test(managed-agent): fix fault-gate races* - Fixes race conditions in relay, multi-node pull, and shell lifecycle recovery tests.
2.  **[#20029](https://github.com/QwenLM/qwen-code/pull/20029):** *fix(ci): clear the ACP size gate and harden fixtures* - Clears ACP size ceilings and fixes Linux port allocation for RocketMQ fixtures.
3.  **[#20006](https://github.com/QwenLM/qwen-code/pull/20006):** *perf(core): eliminate large usage-record fallbacks* - Significant performance optimization for large file replay.
4.  **[#19965](https://github.com/QwenLM/qwen-code/pull/19965):** *feat(cli): add hooks management commands and interactive toggles* - Transforms the hooks command from a stub into a functional management interface.
5.  **[#19931](https://github.com/QwenLM/qwen-code/pull/19931):** *fix(web-shell): improve mobile sidebar readability and fix iOS drawer defects* - UX improvements for mobile users, fixing alignment and touch issues on narrow screens.
6.  **[#19974](https://github.com/QwenLM/qwen-code/pull/19974):** *feat(web-shell): adaptive table column widths and mobile landscape fullscreen* - UI/UX feature for responsive table layouts in Web Shell.
7.  **[#19976](https://github.com/QwenLM/qwen-code/pull/19976):** *feat(managed-agent): support standalone Skill archives with nested SKILL.md* - Enables importing Skills with nested markdown assets.
8.  **[#19964](https://github.com/QwenLM/qwen-code/pull/19964):** *feat(daemon): hooks management API, hot-reload broadcast, and Web Shell management UI* - Adds HTTP APIs for the daemon to manage hooks and broadcast hot-reload events.
9.  **[#19886](https://github.com/QwenLM/qwen-code/pull/19886):** *feat(web-shell): deduplicate outer SSE in Split View* - Removes the HTTP/1.1 connection ceiling bottleneck for Web Shell Split View.
10. **[#20017](https://github.com/QwenLM/qwen-code/pull/20017):** *fix(desktop): publish and target per-root rpm updater feeds* - Enables signed, root-specific auto-updates for Linux RPM installations.

### 5. Feature Request Trends
Analysis of the latest issue queue reveals three strong directional trends:

*   **Managed Agent Stability & Resource Governance:** There is significant focus on the "Hosted Turn" model. Issues #19733 (CPU optimization for MySQL/Java) and #20025-20027 (hook/context lifecycle bugs) indicate the community is prioritizing the reliability and resource efficiency of the Managed Agent server architecture.
*   **Web Shell UI/UX Refinement:** A substantial portion of recent PRs and issues (#19931, #19974, #19886, #19918) target the Web Shell interface. The trend is toward making the UI more responsive, mobile-friendly, and capable of handling complex multi-session layouts (Split View) without bottlenecks.
*   **Developer Tooling & Hook Management:** There is a clear push to expose more control to developers. PR #19965 and issue #19964 focus on turning hooks from passive listeners into active management surfaces, allowing operators to toggle and manage hooks via API and UI.

### 6. Developer Pain Points
Recurring frustrations and high-frequency requests from the data:

*   **Hook Context Leakage:** A critical recurring bug involves hook contexts (`PreToolUse`, `PermissionRequest`) not being properly cleaned up or released when turns are cancelled or replaced (#20025, #20027). This leads to unpredictable state and "stale" tool executions.
*   **ACP Shared Loop Reliability:** The transition to a "shared loop" for ACP hooks is causing friction. Issues #20026 and #20027 highlight that error outcomes and context survival are broken in this new architecture, causing turns to fail unexpectedly or lose critical error information.
*   **Resource Contention on Hosted Agents:** Users are hitting CPU limits due to MySQL and Java processes on shared infrastructure (#19733). There is a strong demand for per-resident turn resource quotas to prevent one heavy agent from starving others on the same host.
*   **Web Shell Performance at Scale:** The Web Split View SSE bottleneck (#19886) and the need for adaptive UIs (#19974) suggest developers are pushing the tool to manage multiple concurrent sessions, hitting browser connection limits and rendering performance walls.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek-TUI Community Digest
**Generated:** 2026-12-11

---

## Today's Highlights

The DeepSeek-TUI community wrapped up a busy week with 8 closed issues addressing critical stability and localization bugs, alongside 15 open PRs driving new features. The most significant activity centers on session restoration reliability and provider catalog management, with two critical bug fixes (#7755 and #7752) addressing session state corruption during resume operations. Development teams are actively reshaping the contribution boundaries and implementing per-route model selection capabilities, suggesting a maturation phase focused on both developer experience and runtime stability.

[GitHub Repository](https://github.com/Hmbown/DeepSeek-TUI)

---

## Releases

No new releases in the last 24 hours. The project continues on v0.10.6, with recent patch releases focusing on catalog reconciliation and release hardening rather than major version bumps.

---

## Hot Issues

### 1. #7702 [CLOSED] Automation permissions cannot be used over the Runtime API
**Why it matters:** Three separate permission symptoms (create/edit refused, saved records paused) stem from the same guard restriction. This blocks automation workflows that require shell access or trust modes.
**Community reaction:** Minimal engagement (0 👍), but represents a fundamental API permission architecture issue affecting automation users.

### 2. #7720 [CLOSED] Authority-recap trailer dangles when base-prompt constitution is overridden
**Why it matters:** The "consult ### Whose word wins" trailer appears on every turn regardless of constitution overrides, potentially corrupting prompt engineering workflows.
**Community reaction:** Low visibility but indicates prompt composition bugs that could affect LLM behavior consistency.

### 3. #7724 [CLOSED] Clarify repository boundaries and contribution scope
**Why it matters:** Documents the split between `codewhale-hq/Codewhale` (MIT) and separate Desktop/shared web UI surfaces, reducing contributor confusion.
**Community reaction:** Helpful for new contributors; reflects ongoing organizational restructuring.

### 4. #7744 [CLOSED] Reconcile curated selections with current Models.dev rows
**Why it matters:** Catalog refresh failures due to seed selection conflicts with Models.dev data, affecting model discovery and selection reliability.
**Community reaction:** Practical fix for model catalog maintenance; shows active data synchronization work.

### 5. #7755 [CLOSED] Resumed sessions drop saved tool cards except plan and data
**Why it matters:** Session resume loses most tool cards (read, shell, write/edit/patch, review, MCP, image, search), only preserving `update_plan` and `show_data`.
**Community reaction:** Critical UX bug; directly impacts workflow continuity for power users.

### 6. #7752 [CLOSED] Pending Work projections reported as session save failures
**Why it matters:** Pending Work/to-do projections surface as "Session could not be saved" errors even when persistence succeeds, creating false failure reports.
**Community reaction:** Deceptive error messaging; affects session integrity perception.

### 7. #7753 [CLOSED] Install and execute exact packed npm payload before publishing
**Why it matters:** Release npm job publishes metadata but doesn't validate the exact packed tarball, risking publication inconsistencies.
**Community reaction:** Release pipeline hardening; prevents post-publication discovery of packaging issues.

### 8. #7724 [CLOSED] Clarify repository boundaries and contribution scope (duplicate entry, see #3)
**Why it matters:** Duplicate of issue #3; reflects community focus on documentation clarity.

### 9. #7745 [CLOSED] Restore every tool card when a session resumes
**Why it matters:** Fixes the exact bug described in #7755, ensuring all tool cards are properly projected on session resume.
**Community reaction:** Confirmation that the issue has been resolved.

### 10. #7740 [CLOSED] Unify split terminology and extend the glossary
**Why it matters:** Aligns Simplified Chinese docs with the official glossary, eliminating terminology drift across language locales.
**Community reaction:** Localization quality improvement; benefits Chinese-speaking developer adoption.

---

## Key PR Progress

### 1. #7768 Preserve the skill catalog across automatic compaction and honor listing budgets
**Status:** OPEN | **Author:** laozidabo
**Description:** Automatic compaction can remove the `skills_context` history event after turn preparation, causing the first inference in that turn to lose the catalog. This PR ensures the catalog persists through compaction cycles and respects listing budgets.
**Impact:** Critical for skill-based agent workflows where model selection context must survive session compaction.

### 2. #7767 feat(config): add a per-route literal_auto switch
**Status:** OPEN | **Author:** gaord
**Description:** Table `[providers.<name>]` can now carry `literal_auto = true`. When `auto`/`Auto`/`AUTO` is spelled on such a route, it's sent to the provider verbatim instead of being read as the engine's local `auto` sentinel.
**Impact:** Granular model selection control; enables per-route auto-mode behavior customization.

### 3. #7762 feat(tui): rejoin a chosen answer to the transcript as a jumpable message
**Status:** OPEN | **Author:** SparkofSpike
**Description:** Fixes three issues: answer disappearance after `request_user_input` sheet closes, choice living only inside the asking tool card, and lack of jumpability in transcript.
**Impact:** Improves interactive workflow UX; makes user inputs persist and become navigable.

### 4. #7765 [area:localization, lang:zh] Describe Python code mode and tool discovery
**Status:** OPEN | **Author:** Hmbown
**Description:** Documents `execute_tools` as Python in English and Simplified Chinese guides, distinguishing keyword arguments and list vs. search summaries.
**Impact:** Localization and documentation completeness for Python workflows.

### 5. #7766 feat(app-server): probe provider model catalogs at startup
**Status:** OPEN | **Author:** gaord
**Description:** `open_runtime_threads_for_host` now runs provider-catalog refreshes interactively at startup, right after publishing the persisted endpoint-scoped catalog.
**Impact:** Ensures fresh model catalogs on application startup; improves model discovery freshness.

### 6. #7764 feat(session): conversation-scoped session roles
**Status:** OPEN | **Author:** gaord
**Description:** Conversations can now start with a session role (e.g., "code reviewer" or "implementer") injected into the cache-stable constitution prefix, fixed for conversation life and never granting authority.
**Impact:** New conversation priming capability; enables persistent identity injection without authority grants.

### 7. #7763 fix(release): compare the full native version in the npm smoke test
**Status:** OPEN | **Author:** laozidabo
**Description:** Fixes version comparison logic where `0.10.5` matched `"codewhale 0.10.50"` due to prefix matching. Now compares full native versions.
**Impact:** Prevents false version mismatch reports in release smoke tests.

### 8. #7742 fix(pet): update serde_json and rustix in the TUI lockfile
**Status:** CLOSED | **Author:** laozidabo
**Description:** Updates `serde_json` from 1.0.151 to 1.0.157 and addresses RUSTSEC-2026-0649/0650 vulnerabilities in the pet workspace.
**Impact:** Security patch; addresses critical Rust vulnerabilities.

### 9. #7741 [area:localization, lang:zh] Align composer wording and zh-Hans locale terms
**Status:** CLOSED | **Author:** SparkofSpike
**Description:** Fixes three localization failures: composer wording drift from `docs/zh_hans/GLOSSARY.md`, and inconsistencies in English sentences within locale files.
**Impact:** Chinese locale consistency; improves non-English developer experience.

### 10. #7732 docs: clarify desktop and shared web contribution boundaries
**Status:** CLOSED | **Author:** NginxL
**Description:** Refers #7724; adds repository-boundaries notes to `CONTRIBUTING.md` and access notes to `docs/WEB.md` for Engine/CLI/Runtime surfaces vs Desktop/shared web UI.
**Impact:** Contributor onboarding improvement; clarifies project surface boundaries.

---

## Feature Request Trends

### Model Discovery & Catalog Management
- Persistent skill catalogs through session compaction (#7768)
- Provider catalog refreshes at startup (#7766)
- Reconciling curated selections with Models.dev data (#7744)
- Per-route `literal_auto` model selection (#7767)

### Session Restoration & State Preservation
- Complete tool card restoration on session resume (#7745, #7755)
- Pending Work projection vs. session save failure messaging (#7752)
- Automation permission handling over Runtime API (#7702)

### Localization & Documentation
- Chinese glossary alignment and terminology unification (#7740, #7741)
- Repository boundary documentation for contributors (#7724, #7732)
- Python code mode documentation in localized guides (#7765)

### Runtime & API Permissions
- Automation permissions over Runtime API (#7702)
- Conversation-scoped session roles without authority grants (#7764)
- Provider model catalog probing and freshness (#7766)

---

## Developer Pain Points

### Session State Corruption
Resuming sessions systematically drops most tool cards, only preserving `update_plan` and `show_data`. This creates fragmented workflows where users lose track of read operations, shell commands, write/edit/patch actions, MCP interactions, image processing, and search results. The issue affects heavy tool users most severely and represents a fundamental session persistence projection bug.

### Permission Architecture Confusion
Multiple automation permission symptoms (`allow_shell: true`, `trust_mode`, `auto_approve`) all stem from the same guard restriction, returning 400 errors. Users cannot determine which permission modifier applies to their use case, creating a discovery and configuration burden.

### Localization Drift
Simplified Chinese documentation consistently drifts from the official glossary, with terms appearing under different Chinese words within single sentences. This affects developer onboarding for Chinese-speaking users and creates maintenance overhead for localization consistency.

### Version Comparison False Positives
Release smoke tests using prefix matching (`stdout.includes(expectedBinaryVersion)`) incorrectly match version strings like `0.10.50` when expecting `0.10.5`. This creates false positive/negative reports in CI/CD pipelines and undermines release validation confidence.

### Catalog Freshness & Selection
Automatic compaction removing skill catalog events, coupled with catalog refresh failures due to Models.dev data conflicts, creates a moving target for model discovery. Users cannot rely on consistent model availability across sessions without manual reconfiguration.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*