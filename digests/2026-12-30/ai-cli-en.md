# AI CLI Tools Community Digest 2026-12-30

> Generated: 2026-12-30 05:53 UTC | Tools covered: 10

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

# AI CLI Tools Ecosystem Report: 2026-12-30

## 1. Ecosystem Overview
The AI CLI tools ecosystem in late 2026 exhibits a maturing landscape where the initial "agentic hype" has settled into a focus on governance, reliability, and cross-platform stability. Major players—Anthropic's Claude Code, OpenAI's Codex, and Google's Gemini CLI—are prioritizing the mitigation of "runaway agent" risks, security false positives, and session management friction. Meanwhile, niche and open-source tools like Qwen Code, DeepSeek TUI, and OpenCode are iterating rapidly on performance infrastructure and developer experience. Across the board, the community is shifting from feature expansion to hardening the operational boundaries of autonomous coding assistants.

## 2. Activity Comparison

| Tool | Issues (New/Updated Today) | PRs Merged/Closed Today | Release Status |
| :--- | :---: | :---: | :--- |
| **Claude Code** | 24 | 5 | No new versions; stability hotfixes active |
| **OpenAI Codex** | 13 | 0 | No new versions; patching v26.1218 bugs |
| **Gemini CLI** | 10 | 10 | No new versions; nightly `0.67.0` active |
| **GitHub Copilot CLI** | 11 | 0 | 3 point releases (v1.0.130-17/-18) |
| **OpenCode** | 13 | 10 | **v2.7.0** released today |
| **Kimi Code CLI** | 0 | 0 | No activity |
| **pi-mono** | 11 | 6 | No new versions |
| **Qwen Code** | 10 | 20 | **v0.35.0** released today |
| **DeepSeek TUI** | 10 | 9 | **v0.10.6** released today |

*Note: Issue counts reflect "Hot Issues" or active counts reported in digests; PR counts reflect those explicitly listed as merged/progress.*

## 3. Shared Feature Directions

**Safety & Governance Refinement**
*   **Universal Concern:** All major tools are addressing "false positive" gatekeeping. OpenAI Codex and Google Gemini CLI are tuning cybersecurity/safety checks that are overly aggressive for power users (e.g., Codex blocking game dev queries; Gemini CLI's YOLO mode flagging temp directories). Anthropic Claude Code is tackling "runaway agents" ignoring resource limits.
*   **Specific Tools:** Claude Code (#91081, #114441), OpenAI Codex (#67539, #58209), Gemini CLI (#30004, #31175).

**Session & State Management**
*   **Universal Concern:** Persistence and resumption of state across sessions and updates is a critical pain point. Tools are fixing bugs where settings (Full Access, permissions) are lost, and sessions fail to resume correctly (e.g., OpenAI Codex macOS Dots, OpenCode desktop timeouts, DeepSeek TUI session resumption latency).
*   **Specific Tools:** OpenAI Codex (#71365, #63944), OpenCode (#51213, #62711), DeepSeek TUI (#8032).

**Cross-Platform & Integration Parity**
*   **Universal Concern:** Ensuring consistent behavior across macOS, Windows, Linux, and IDE integrations. Issues highlight friction in shell environments (zsh vs bash), MSIX update failures, and regional authentication limits.
*   **Specific Tools:** Claude Code (zsh/bash, MSIX), OpenAI Codex (Windows scheduled tasks, Linux permissions), GitHub Copilot CLI (IntelliJ IDEA on Windows).

**Runtime & Resource Orchestration**
*   **Specific Tools:** Qwen Code (runtime release, background shell waits), Gemini CLI (subagent turn limits, AST-aware tools), DeepSeek TUI (gix migration for performance).

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenAI Codex | Gemini CLI | GitHub Copilot CLI | OpenCode | Qwen Code | DeepSeek TUI |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Focus** | End-user agent productivity & system governance. | Cloud-hosted workflow automation & Pro-subscriber value. | Sandbox security & subagent autonomy. | IDE-integrated assistant & model routing. | Local-first workflow orchestration & API flexibility. | Managed cloud services & local runtime efficiency. | Terminal-native interaction & agent scalability. |
| **Target User** | Power users, researchers, and enterprises running local agents. | Pro subscribers and automation engineers. | Developers experimenting with sandboxed agent workflows. | Professionals and enterprise teams using GitHub Enterprise. | Hackers, tool builders, and local-first developers. | Teams and individuals using Qwen models. | CLI-native users and system administrators. |
| **Technical Approach** | Tight integration with Anthropic's agentic orchestration; focus on resource caps. | Proprietary safety pipelines; heavy focus on billing/plan integrity. | Open-source sandboxing; explicit YOLO/AUTO modes. | Proprietary model routing (Fusion); heavy focus on MCP stability. | Extensible plugin architecture; Solid data store focus. | Open-source model serving; focus on credential hygiene. | Open-source TUI; focus on gix migration and performance. |
| **Maturity Signal** | Enterprise-grade but experiencing growing pains with scale. | Maturing platform but plagued by post-update regressions. | Early-stage open source; rapid iteration on safety. | Commercial product with active point-release stabilization. | Rapidly evolving open source; strong community contribution. | Fast-growing open source; feature-rich but early-stage. | Niche but focused; architectural pivot to gix. |

## 5. Community Momentum & Maturity

*   **Most Active & Iterating:** **OpenCode** and **Qwen Code** show the highest intensity of recent activity (20 and 10 PRs respectively, both releasing v2.7.0 and v0.35.0 today). **DeepSeek TUI** also shows strong momentum with its v0.10.6 release and architectural pivot to `gix`. These tools are rapidly closing gaps between feature requests and engineering execution.
*   **Commercial Leaders:** **Anthropic Claude Code** and **OpenAI Codex** have large, established communities but are currently in a "stabilization phase." Activity is dominated by bug fixes and governance issues rather than new features, reflecting the maturity challenge of deploying complex agentic systems at scale.
*   **Steady Niches:** **GitHub Copilot CLI** and **Gemini CLI** maintain steady, focused activity. Copilot CLI is prioritizing point releases to fix specific stability blocks (plugin manifests, credit limits). Gemini CLI is actively refining its security sandbox and subagent models.
*   **Quiet Periods:** **Kimi Code CLI** and **Grok Build** show no activity in the last 24 hours, indicating either stable releases or development pauses.

## 6. Trend Signals for Developers

1.  **The "Governance Gap":** The most significant industry trend is the widening gap between agent autonomy and system governance. As tools become more capable, the risk of resource exhaustion and safety overreach increases. Developers should expect a continued influx of features focused on "kill switches," resource caps, and audit trails.
2.  **Post-Update Fragility:** A strong signal is the fragility of user experiences following major version updates. Whether it's Claude Code's sign-in loops, OpenAI Codex's scheduled task failures, or OpenCode's session resumes, the data suggests a need for "golden builds" or extended beta windows to catch cross-platform regressions.
3.  **CLI vs. IDE Convergence:** The pain points are diverging. CLI tools (Claude Code, Gemini, DeepSeek TUI) wrestle with process management, terminal integration, and sandboxing. IDE-integrated tools (Copilot CLI, OpenCode) wrestle with plugin ecosystems, state persistence across windows, and UI/UX polish. Teams building hybrid solutions should architect for these distinct failure modes.
4.  **Open-Source Acceleration:** The open-source tools (OpenCode, Qwen Code, DeepSeek TUI) are outpacing the commercial giants in raw PR velocity and rapid feature deployment. For teams prioritizing customization or avoiding vendor lock-in, the current momentum in the open-source sector is the most dynamic area of the ecosystem.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
**Data as of:** 2026-12-30  
**Repository:** [anthropics/skills](https://github.com/anthropics/skills)

---

## 1. Top Skills Ranking

The following 8 Skills (PRs) have generated the most community discussion (sorted by comment count). All are currently **OPEN**.

| Rank | PR | Comments | Author | Status | Functionality & Discussion Highlights |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **[#1742](https://github.com/anthropics/skills/pull/1742)** | *undefined* | Kuldeeep18 | **Open** | Fixes MCP `streamable_http_client` rename to `streamablehttp_client` in `mcp>=2.0.0` and supports custom headers via `create_mcp_http_client`. Critical maintenance for MCP v2 compatibility. |
| **2** | **[#1298](https://github.com/anthropics/skills/pull/1298)** | *undefined* | MartinCajiao | **Open** | Isolates trigger evaluations, handles Windows subprocess pipes, and prevents runtime failures from corrupting trigger scores. Addresses false misses and scan instability. |
| **3** | **[#2045](https://github.com/anthropics/skills/pull/2045)** | *undefined* | mpena2099 | **Open** | `webapp-testing`: Prevents orphaned dev servers from piling up on repeated test runs or timeouts. Fixes `scripts/with_server.py` process group leakage. |
| **4** | **[#1980](https://github.com/anthropics/skills/pull/1980)** | *undefined* | Pcmhacker-piro | **Open** | `webapp-testing`: Replaces `shell=True` in `with_server.py` to eliminate command injection risks (CWE-78) when spawning server commands. |
| **5** | **[#1976](https://github.com/anthropics/skills/pull/1976)** | *undefined* | gerardrecinto | **Open** | `webapp-testing`: Correctly reports `textarea` and `select` elements in `element_discovery.py`, fixing text fallback logic that previously misapplied to these tags. |
| **6** | **[#1245](https://github.com/anthropics/skills/pull/1245)** | *undefined* | mrdesouzaphd-cmyk | **Open** | Adds `notion-spec-to-implementation` and `quantitative-resume-auditor` skills. The former breaks down product specs into concrete Notion tasks; the audits resumes against quantitative criteria. |
| **7** | **[#525](https://github.com/anthropics/skills/pull/525)** | *undefined* | kitao | **Open** | Adds `pyxel` skill for retro game development in Python. Covers 2D games, Pyxel Cube, pixel art, animated sprites, tilemaps, sound, and input timing. |
| **8** | **[#1771](https://github.com/anthropics/skills/pull/1771)** | *undefined* | ProofCore-Protocol | **Open** | Adds `proofcore-contract-auditor` skill for Web3 developers. Performs static analysis of Solidity/Rust smart contracts and anchors audit proofs onto the TON Blockchain via ProofCore's Merkle protocol. |

> **Note:** Comment counts are currently `undefined` in the dataset, but these PRs top the "sorted by comments" list provided. Their prominence indicates high recent activity.

---

## 2. Community Demand Trends

Analysis of the top 11 Issues reveals the community's most-anticipated Skill directions:

*   **Workflow Automation & Reliability:** Issues #2045 and #1980 highlight a strong demand for robust `webapp-testing` Skills that handle process lifecycle (orphan cleanup, `shell=True` removal). The community prioritizes "production-ready" automation that doesn't leak resources or introduce security risks.
*   **Cross-Platform & Integration Fixes:** PRs #1742 (MCP v2) and #1298 (trigger evals/Windows) show focus on fixing integration layers (MCP, eval pipelines) to work reliably across library versions and operating systems.
*   **New Domain Skills:** #1245 (Notion/Resume), #525 (Pyxel/games), and #1771 (Web3/contract auditing) indicate appetite for Skills that extend Claude Code into new creative, productivity, and vertical-markets (design, gaming, blockchain).
*   **Quality & Detection Improvements:** #1976 (element discovery) and #2212 (PDF form fields) reflect a trend toward Skills that improve detection accuracy and data extraction fidelity rather than just "adding new capabilities."

**Top Trend Keywords:** `webapp-testing`, `MCP`, `trigger evaluation`, `cross-platform`, `new domain skills`.

---

## 3. High-Potential Pending Skills

These active PRs are strong candidates to land soon, based on comment volume and recency:

| PR | Author | Created | Functionality |
| :--- | :--- | :--- | :--- |
| **[#2215](https://github.com/anthropics/skills/pull/2215)** | AdityaxDeore | 2026-11-14 | `slack-gif-creator`: Fixes ndarray frame conversion to RGB in `add_frame()`. Prevents GIF save crashes with numpy arrays. |
| **[#2214](https://github.com/anthropics/skills/pull/2214)** | AdityaxDeore | 2026-11-14 | `web-artifacts-builder`: Pins `react-resizable-panels` to major 3 to avoid export breakage. |
| **[#2212](https://github.com/anthropics/skills/pull/2212)** | AdityaxDeore | 2026-11-14 | `pdf`: Keeps fillable fields whose widgets are `/Kids` children. Rescues `/Tx` and `/Ch` fields from being skipped. |
| **[#2211](https://github.com/anthropics/skills/pull/2211)** | AdityaxDeore | 2026-11-14 | `mcp-builder`: Reports incomplete evaluation runs instead of scoring/crashing. Ref #2201. |
| **[#2019](https://github.com/anthropics/skills/pull/2019)** | reginaldalfret | 2026-10-14 | `xlsx`: Resolves worksheet-scoped defined names and aliases in `external_links_at_risk`. Fixes false negatives in external link detection. |

> **Insight:** A cluster of 5 PRs from author `AdityaxDeore` in November 2026 suggests a focused sprint on compatibility fixes and edge-case handling across `pdf`, `react`, `mcp`, and `slack` integrations.

---

## 4. Skills Ecosystem Insight

The community's most concentrated demand at the Skills level is **robust, cross-platform integration maintenance and reliability**—specifically for web automation, MCP compatibility, and evaluation pipeline stability—alongside a steady expansion into **new domain Skills** (games, design, Web3).

In short: **The community is actively fixing the "plumbing" (MCP, evals, cross-process reliability) while simultaneously building new capabilities (games, Notion, contracts) on top of a more stable foundation.**

---

**Claude Code Community Digest**
*Generated: 2026-12-30*

---

### **1. Today's Highlights**
A wave of end-of-year issues has hit the Claude Code repository, dominated by critical infrastructure bugs and platform stability concerns. The most pressing item is the **Max plan usage limit removal** (#111743), which has left paying users without a support path. Concurrently, the Desktop app suffered a catastrophic resource failure (#119876), where a session spawned 1,311 child processes and 60GB of memory, causing kernel panics on 8GB MacBooks despite explicit instructions to limit usage. These issues highlight a growing tension between agent autonomy and system governance as the platform matures.

### **2. Releases**
No new versions were published in the last 24 hours.

### **3. Hot Issues** (Top 10 by impact/comment count)
*   **[#111743] Max plan: unexpired limit resets removed** (33 comments, 👍6): A critical billing issue where usage limits are reset without redemption, affecting multiple accounts with no clear support path.
*   **[#119876] Desktop overload on 8GB MacBook** (4 comments): A session ran an API server, database, and Playwright tests simultaneously, causing a kernel panic despite instructions not to overload the machine.
*   **[#91081] Resource governance for agent trees** (22 comments): A long-standing enhancement request for memory caps, pressure feedback, and guaranteed teardown of spawned process trees to prevent system resource exhaustion.
*   **[#103027] Bash syntax under zsh** (11 comments, 👍24): A persistent regression where Claude writes bash-style commands that fail under zsh, with 51 failures per 1,000 calls.
*   **[#108742] `[bio]` safeguard stopping Opus/Fable** (19 comments): The `[bio]` guard incorrectly stops high-end models (Opus 5.5, Fable 5.2) on routine molecular modeling work, while Sonnet remains unaffected.
*   **[#104925] "Dangerous rm" prompt stalls subagents** (11 comments, 👍7): A bypass mode bug where a "rm" prompt appears on commands with no `rm`, stalling background subagents and breaking worktree isolation.
*   **[#114441] Protect from runaway sessions** (6 comments): A feature request to protect machines from runaway sessions without throttling legitimate heavy use, prompted by a session hitting 1,311 child processes.
*   **[#110094] iOS Project thread notifications** (13 comments, 👍11): Push notifications for thread replies and coordinator posts are not reaching iOS devices, breaking the mobile workflow.
*   **[#111810] VS Code session tab warning** (4 comments, 👍4): A feature request to warn users before closing a session tab or VS Code while Claude is actively working.
*   **[#121461] macOS sign-in loop** (1 comment): The desktop app prompts to "Sign in again," but the magic link fails with "Unable to verify the browser."

### **4. Key PR Progress** (Top 5 recent merges/updates)
*   **[#121251] Issue bots: Let triage and dedupe run only helper scripts** (Dec 29): Refactors the CI triage workflow to restrict helper scripts to Bash only, improving security and reliability of the issue management pipeline.
*   **[#59151] fix(hookify): map prompt patterns to user_prompt** (Dec 29): Maps legacy hookify `prompt` patterns to the `user_prompt` field, adding regression coverage for explicit `conditions` rules to improve prompt handling stability.
*   **[#43180] docs: fix plugin-dev reference links** (Dec 29): Cleans up broken `CONTRIBUTING.md` and `LICENSE` links in plugin development documentation, resolving reference resolution issues for new contributors.
*   **[#120893] VS Code: hover on session tab title bug** (Dec 27): Fixes a UI glitch where hovering over a session tab repeated the "cut title" instead of showing the full name.
*   **[#115215] Agent-searchable session history** (Dec 8): Proposes a query syntax (file, label, author, date) for searching past session history, addressing a major discoverability gap for long-running projects.

### **5. Feature Request Trends**
The issue stream reveals a clear shift toward **governance and reliability** as the platform scales:
*   **Resource Exhaustion Prevention:** Strong demand for hard limits on memory/CPU (`#91081`, `#114441`, `#119876`) to prevent system crashes from runaway agents.
*   **Cross-Platform Consistency:** Fixes for zsh/bash interference (`#103027`) and Linux network timeouts (`#99524`) indicate a need for tighter OS integration.
*   **Mobile/Desktop Parity:** iOS notification failures (`#110094`) and MSIX update timeouts (`#121468`) highlight the challenge of maintaining feature parity across distribution channels (MSIX, native macOS, iOS).
*   **Session Management:** Requests for better tab warnings (`#111810`) and searchable history (`#115215`) aim to tame the complexity of long-running Claude Code sessions.

### **6. Developer Pain Points**
*   **The "Runaway Agent" Problem:** Users report sessions ignoring explicit instructions not to spawn processes, leading to 60GB+ memory footprints and kernel panics (`#119876`, `#114441`). The lack of granular resource governance is the top frustration.
*   **Model Guardrails Overreach:** The `[bio]` safeguard (`#108742`) is flagged as too aggressive, stopping capable models (Opus/Fable) on legitimate research tasks, creating a "boy who cried wolf" scenario where users may disable safety features.
*   **Shell Environment Friction:** Persistent bugs where Claude generates bash syntax for zsh users (`#103027`) and Linux network stack fragility (`#99524`, 180s hang on dead connections) waste significant developer time debugging environment mismatches.
*   **Authentication Friction:** The macOS sign-in loop (`#121461`) and MSIX update failures (`#121468`) represent critical path issues that block users from accessing their paid plans immediately after an update.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

Here is the OpenAI Codex Community Digest for 2026-12-30.

### **Today's Highlights**
The Codex community is currently focused on stabilizing the newly released v26.1218 client, which has introduced a wave of post-update bugs. The most critical discussion revolves around [massive false-positive cybersecurity flags] that are blocking routine engineering work across both the CLI and Desktop App, alongside widespread reports of scheduled task failures following the 26.1209 update.

### **Releases**
No new official app versions were released in the last 24 hours. Development activity is currently centered on patching the v26.1218 release and addressing the backlog of issues from the 26.1209 update cycle.

### **Hot Issues** (Top 10)
These issues represent the most discussed and impactful problems currently facing the community:

1.  **[#67539] Massive false-positive cybersecurity flags**: The highest-comment issue (38 comments) reports that the safety check is aggressively flagging benign engineering tasks. Users report that even simple status questions in game development sessions are blocked, rendering the tool unusable for Pro subscribers.
    *   *Link:* [openai/codex Issue #67539](https://github.com/openai/codex/issues/67539)
2.  **[#70670] Deceptive Model Routing / Billing Mismatch**: Users are being billed as `gpt-6.3-astra` but silently served `gpt-5.6-luna`. With 22 comments and 17 upvotes, this represents a significant trust and billing integrity issue for Pro users.
    *   *Link:* [openai/codex Issue #70670](https://github.com/openai/codex/issues/70670)
3.  **[#70193] Persistent cybersecurity false positives**: A follow-up to the safety check issues, this bug prevents simple programming questions from being answered in existing game development sessions, causing persistent blocks.
    *   *Link:* [openai/codex Issue #70193](https://github.com/openai/codex/issues/70193)
4.  **[#67373] Windows scheduled tasks returning 404**: Reproduced across multiple 26.1209 versions, this issue breaks automation workflows. The last working version was identified as 26.1201, indicating a regression in the latest update.
    *   *Link:* [openai/codex Issue #67373](https://github.com/openai/codex/issues/67373)
5.  **[#67776] Desktop app tools fail across chats with MCP -32000**: Tools consistently fail in both CLI and Desktop app when using the Model Context Protocol, causing a -32000 error that disrupts multi-chat workflows.
    *   *Link:* [openai/codex Issue #67776](https://github.com/openai/codex/issues/67776)
6.  **[#71365] macOS Dots ignoring Full Access**: New local Codex chats ignore the "Full Access" permission selected by the user, requiring direct new turns to recover the setting, but in-turn replies fail to maintain it.
    *   *Link:* [openai/codex Issue #71365](https://github.com/openai/codex/issues/71365)
7.  **[#70507] Windows cannot send SMS verification to Ucom numbers**: A regional issue preventing Windows users in Armenia from completing sign-in via SMS, blocking account access.
    *   *Link:* [openai/codex Issue #70507](https://github.com/openai/codex/issues/#70507)
8.  **[#69347] Shared usage limits downgrade for Pro subscribers**: Pro $100 subscribers feel the new shared weekly usage allowance for ChatGPT and Codex is a significant downgrade despite the high subscription tier.
    *   *Link:* [openai/codex Issue #69347](https://github.com/openai/codex/issues/69347)
9.  **[#67887] macOS WebM audio transcript error**: Codex Desktop fails on WebM files with no audio track, returning "audio transcript provider returned an incomplete batch," affecting media processing workflows.
    *   *Link:* [openai/codex Issue #67887](https://github.com/openai/codex/issues/67887)
10. **[#51834] Action-specific human approval across Task boundaries**: An enhancement requesting that explicit human approval in the main conversation be respected when work is delegated to a sub-agent Task, rather than being treated as relayed consent.
    *   *Link:* [openai/codex Issue #51834](https://github.com/openai/codex/issues/51834)

### **Key PR Progress** (Top 10)
These Pull Requests show the active development direction and fixes being merged or discussed:

1.  **[#71114] Add file checkpoints to the TypeScript SDK**: Closed PR that adds `runWithFileCheckpoint` to snapshot selected file edits during local turns, preserving drafts and keeping the Git index untouched on undo.
2.  **[#15595] Expose network approval parent item ids in app-server**: Open PR aiming to add typed `parentToolItemId` to legacy guardian review notifications and introduce a stable `reviewId` identifier to improve app-server debugging.
3.  **[#71688] iPhone shows outdated projects from host**: Open issue (effectively a bug report/PR discussion) regarding Codex Remote for iPhone displaying stale project names from the Windows host after re-pairing.
4.  **[#71365] Follow-up on Dots Full Access**: While primarily an issue, development discussion is focused on fixing the macOS Dots permission persistence for new local chats.
5.  **[#70903] Memory reset after plan upgrade**: Open issue discussing memory reset behavior when upgrading from $30 to $100 plans, though less of a "code" PR, it drives UI/UX changes.
6.  **[#70633] Cybersecurity warning hiding responses**: Open bug report detailing how cybersecurity warnings hide responses during routine programming, feeding into the broader safety-check fix backlog.
7.  **[#67774] Invalid audio blocks further messages**: Open CLI bug where invalid audio in tool output permanently blocks further messages in a session, a focus for session stability engineers.
8.  **[#64577] Automatic update fails (MSIX 0x800700E9)**: Open bug tracking the MSIX update failure where the application does not fully terminate, preventing silent updates on Windows.
9.  **[#63944] Linux ChatGPT Work Full Access ignored**: Open bug report contrasting the desktop app's sandbox behavior with the VS Code extension, highlighting Linux permission inconsistencies.
10. **[#58209] Suspected cybersecurity false positive blocks engineering work**: Open CLI issue reporting that cybersecurity flags repeatedly block ordinary engineering work, leaving goals stalled despite high subscription tiers.

### **Feature Request Trends**
Analysis of the issue queue reveals a strong shift toward **stability and permission control** over new features:
*   **Safety/Filter Overhaul:** A significant cluster of issues (#67539, #70193, #58209) requests a tuning or disabling mechanism for the cybersecurity/safety checks, which are currently too aggressive for power users and developers.
*   **Cross-Platform Consistency:** There is high demand for consistent "Full Access" and "Sandbox" behavior across macOS, Windows, and Linux platforms (issues #63944, #71365, #49921).
*   **Tooling & MCP Stability:** Requests for reliable tool execution and Model Context Protocol (MCP) integration across chat boundaries (#67776, #51834) are frequent, indicating that the "agentic" use case is hitting friction points.
*   **Regional & Subscription Parity:** Issues regarding SMS verification regional support (#70507) and shared usage limits for Pro subscribers (#69347) highlight a need for better tier management and global compatibility.

### **Developer Pain Points**
*   **Post-Update Regression:** The most consistent pain point is the instability following major version updates (26.1209 and 26.1218). Users report broken scheduled tasks, tool failures, and authentication prompts that did not exist in previous stable builds.
*   **Overzealous Safety Interventions:** The "cybersecurity false positive" is the single most complained-about feature. Developers feel their legitimate engineering work is being blocked, leading to stalled goals and frustration with the Pro subscription value proposition.
*   **Permission Persistence:** A recurring theme is the loss of settings (specifically "Full Access" and "autoscroll") across sessions, updates, and platform transitions (macOS Dots, Windows Store, Linux sandbox).

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest
**Generated:** 2026-12-30

---

### 1. Today's Highlights

The Gemini CLI project entered 2027 with a strong focus on sandbox security and subagent reliability. The most significant activity centers on **Issue #30004**, where YOLO mode continues to trigger false-positive security warnings for workspace temp directories, and **PR #31175**, which eliminates the remaining local-output false positives in untrusted flag checks—a direct fix addressing that workflow. Meanwhile, subagent workflow improvements remain active, with **Issue #22323** reporting that subagents incorrectly report "GOAL" success after hitting turn limits, and **Issue #21968** noting the model's reluctance to autonomously use custom skills and sub-agents. These parallel fixes for security false positives and agent autonomy suggest the team is tightening both the safety boundaries and the capability of the agentic system.

---

### 2. Releases

No new versions were published in the last 24 hours. The latest nightly build remains at `0.67.0-nightly.20261031.g6814e00d6` (PR #30063). Ongoing dependency bumps include `tar` updates to 8.2.3 in the root package and 8.1.9 in the a2a-server package (PRs #31165, #31170).

---

### 3. Hot Issues (Top 10)

| Issue | Why It Matters | Community Reaction |
| :--- | :--- | :--- |
| **[#30004](https://github.com/google-gemini/gemini-cli/issues/30004)** | YOLO mode repeatedly interrupts execution with "Untrusted Command Flags Detected" for temp directory paths and `~/` scripts, breaking autonomous runs. | High frustration; 4 comments, 2 👍. Users report workflow disruption in `--approval-mode=yolo`. |
| **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** | Subagent `codebase_investigator` reports `status: "success"` and `Termination Reason: "GOAL"` despite hitting `MAX_TURNS` limits, hiding actual interruptions. | Critical for trust; 14 comments, 2 👍. Users worry about silent failures in long-running investigations. |
| **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** | Proposal to leverage model bash affinity via Zero-Dependency OS Sandboxing & Post-Execution Intent Routing. | Enthusiastic; 9 comments, 1 👍. Discusses aligning model-native bash tool use with security sandboxing. |
| **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** | Model does not use custom skills and sub-agents enough, requiring explicit instruction. | Annoying; 7 comments, 0 👍. Anecdotal but widely experienced; model ignores skills unless prompted. |
| **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** | EPIC to assess impact of AST-aware file reads, search, and mapping for precision and token efficiency. | Investigative; 7 comments, 1 👍. Exploring whether AST tools can reduce turns and noise. |
| **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** | Model frequently creates tmp scripts in random spots when shell execution is restricted, creating cleanup overhead. | Practical; 4 comments, 0 👍. Users struggle with workspace clutter from scattered temp files. |
| **[#22672](https://https://github.com/google-gemini/gemini-cli/issues/22672)** | Agent should stop or discourage destructive behavior (e.g., `git reset --force`) during complex operations. | Safety-critical; 4 comments, 1 👍. Requests smarter tool governance for risky commands. |
| **[#22465](https://github.com/google-gemini/gemini-cli/issues/22465)** | Agent gets stuck at interactive prompt when creating a Vite app. | Blocking; 2 comments, 0 👍. Stalls new project setup; suggests need for behavioral evals. |
| **[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)** | Subagent trajectories should be visible via `/chat share` for easier review and evaluation. | Usability; 2 comments, 1 👍. Requests better visibility into subagent decision paths. |
| **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** *(Duplicate entry for emphasis)* | Subagent termination logic hides MAX_TURNS interceptions. | See above. |

---

### 4. Key PR Progress (Top 10)

| PR | Description |
| :--- | :--- |
| **[#31175](https://github.com/google-gemini/gemini-cli/pull/31175)** | **Fix:** Eliminates remaining local-shell-output false positives in `findUntrustedFlags` for YOLO, `AUTO_EDIT`, and `DEFAULT` runs, without relaxing security checks. Directly resolves #30004. |
| **[#31098](https://github.com/google-gemini/gemini-cli/pull/31098)** | **Fix:** Chat compression now saves truncated tool output using a session-specific truncation ID, preventing cross-session file conflicts. |
| **[#30846](https://github.com/google-gemini/gemini-cli/pull/30846)** | **Fix:** Shell command exit codes are now reported in `--output-format stream-json` tool results, allowing models to recover from failures. |
| **[#30850](https://github.com/google-gemini/gemini-cli/pull/30850)** | **Fix:** Backgrounded shell commands no longer trigger spurious sandbox denial requests that spawn duplicate processes. |
| **[#30848](https://github.com/google-gemini/gemini-cli/pull/30848)** | **Fix:** MCP `mcp_*_<toolName>` wildcard patterns are now supported in PolicyEngine, enabling finer-grained cross-server tool permissions. |
| **[#30847](https://github.com/google-gemini/gemini-cli/pull/30847)** | **Fix:** CRLF line endings are preserved in `write_file` diff and rewind metadata, ensuring byte-accurate smart-revert behavior. |
| **[#30844](https://github.com/google-gemini/gemini-cli/pull/30844)** | **Fix:** Telemetry serialization now preserves shared values like histogram bucket boundaries instead of replacing them with `"[Circular]"`. |
| **[#30840](https://github.com/google-gemini/gemini-cli/pull/30840)** | **Fix:** Resumed sessions now retain artifacts (plans, task tracker, tool outputs, activity log) instead of deleting them on startup. |
| **[#31008](https://github.com/google-gemini/gemini-cli/pull/31008)** | **Fix:** Sandbox denied paths containing spaces or non-ASCII letters are now read in full, preventing overly broad access requests to home directories. |
| **[#31000](https://github.com/google-gemini/gemini-cli/pull/31000)** | **Build:** Embedded WASM module paths are now relative, preventing absolute build directory paths from being written into package wrapper keys and comments. |

---

### 5. Feature Request Trends

The issue stream reveals a clear pivot toward **agent autonomy and sandbox reliability**. Key directional themes include:

*   **Subagent Intelligence:** Repeated requests to make the model *autonomously* leverage skills and sub-agents (Issues #21968, #22597, #22602) rather than requiring explicit user prompting. The team is actively experimenting with subagent evals (Issue #22601) and trajectory sharing (Issue #22598).
*   **Sandbox & Security Refinement:** Beyond the YOLO false positive crisis (#30004, #31175), there is ongoing work on OS sandboxing affinity (#19873), background command handling (#30850), and path sanitization for non-ASCII/spaces (#31008).
*   **Tooling Precision:** An EPIC around AST-aware tools (#22745, #22747) aims to make file reads and searches more precise, reducing token bloat and improving code-discovery hierarchy through "Tactful Extraction" logic (Issue #19561).
*   **Destructive Action Governance:** A strong push to prevent the model from using `git reset --force` or similar commands without explicit user confirmation (#22672), reflecting growing concern over autonomous resource modification.

---

### 6. Developer Pain Points

*   **YOLO False Positives:** The most prevalent frustration. `#30004` and `#31175` highlight that `findUntrustedFlags` incorrectly flags temp directory paths and `~/` scripts, repeatedly breaking autonomous YOLO mode runs. Users feel the security guard is too aggressive for internal workspace paths.
*   **Subagent "Ghost" Success:** `#22323` reveals a trust issue where subagents report `GOAL` success after hitting `MAX_TURNS`, masking the fact that they were interrupted. This breaks monitoring and retry logic for dependent workflows.
*   **Model Disregard for Skills:** `#21968` captures the anecdotal but pervasive experience that Gemini CLI does not proactively invoke custom skills or sub-agents. Users report having to explicitly instruct the model to use tools it is capable of, rather than having them used naturally.
*   **Workspace Cleanup Overhead:** `#23571` describes the model generating multiple temporary scripts in random directories when shell execution is restricted, leaving users with significant cleanup chore before committing.
*   **Interactive Prompt Stalls:** `#22465` reports agents getting stuck at interactive prompts during standard setup tasks (e.g., creating a Vite app), halting productivity without clear error guidance.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

### GitHub Copilot CLI Community Digest
**Report Date:** 2026-12-30

#### **Today's Highlights**
The Copilot CLI team shipped three point releases (v1.0.130-17 and v1.0.130-18) focused on stability and model routing. Key fixes include preventing excessive conversation compaction that freezes context and resolving issues with Copilot Fusion subagent model selection. Critically, the releases address a session-blocking bug where invalid plugin manifests could prevent healthy extension startup, alongside a credit limit guard that stops Autopilot upon limit exhaustion.

#### **Releases**
*   **v1.0.130-18:** Fixed repeated automatic conversation compaction on consecutive turns when context space is freed too little; Copilot Fusion subagents now avoid reusing rejected unsupported models; Copilot Fusion reviews no longer pause for inspection permission.
*   **v1.0.130-17:** Improved Copilot Fusion processing speed when routing to supported GPT models; Fixed startup failures for extensions when installed plugins have invalid manifest JSON; Fixed Autopilot stopping when the session's AI credit limit is reached.

#### **Hot Issues (10 Notable)**
1.  **#4735 [OPEN]:** Assistant text preceding a tool call is incorrectly reclassified as "Thought for Ns" and hidden from the user. This obscures multi-paragraph user-facing blocks behind a collapsed reasoning region, significantly degrading transparency.
2.  **#4466 [OPEN]:** Transient 5xx errors (e.g., 502) on remote MCP server `initialize` mark the server as failed for the entire session with no retry/backoff, breaking startup reliability.
3.  **#5844 [OPEN]:** GitHub App installation tokens with `organization_copilot_requests: read` cannot see models available only through the "Default availability for released models" enterprise policy, resulting in a `400 model_not_supported` error.
4.  **#5776 [OPEN]:** Changing reasoning effort via `/model` updates the UI but sends stale `reasoning.effort` to BYOK/OpenAI providers, causing a disconnect between user intent and API requests.
5.  **#5879 [OPEN]:** Billing-locked accounts (`is_mcp_enabled=false`) block **all** local stdio MCP servers, misreported as "blocked by managed policy," preventing local tool usage during entitlement issues.
6.  **#5878 [OPEN]:** Limited model lists during Server-To-Server Authentication using a business account, despite the user having access to more models via their regular account.
7.  **#5877 [OPEN]:** Cloud sessions via the SDK timeout after ~65 seconds ("remote sandbox ... CLI host did not connect in time"), failing session creation.
8.  **#5876 [OPEN]:** The runtime server never reaps bash tool shells, accumulating ~1,940 zombies in 15 hours until `fork` fails with `EAGAIN`.
9.  **#5875 [OPEN]:** ACP (Next Action Prediction) replies are not sent as `prompt_suggestions_update`, meaning editors running `copilot --acp` cannot offer ghost text predictions to users.
10. **#5874 [OPEN]:** Repository hooks are skipped for subagents when the folder is trusted only by `COPILOT_ALLOW_ALL=true`, allowing denied tool calls to go through subagents.

#### **Key PR Progress (Top 10)**
*Due to the absence of merged PRs in the last 24h, progress is derived from the latest release notes and issue resolutions:*
1.  **Conversation Compaction Logic:** Optimization to prevent repetitive compaction that starves context on consecutive turns.
2.  **Fusion Model Routing:** Fixes to ensure Fusion subagents do not reuse models previously flagged as unsupported.
3.  **Plugin Manifest Validation:** Fix allowing healthy extension startup in new/resumed sessions despite invalid plugin JSON.
4.  **Credit Limit Enforcement:** Mechanism for Autopilot to stop immediately upon reaching the session's AI credit limit.
5.  **GPT Model Startup Speed:** Improvement to the initial processing latency when Fusion routes to a supported GPT model.
6.  **Review Permission Handling:** Removal of the pause requirement for Copilot Fusion reviews regarding inspection.
7.  **Bubblewrap Namespace Resolution:** Under-the-hood fixes related to the network proxy namespace test on Linux (referenced in issue #5052).
8.  **Session Health Checks:** Ensuring extensions are marked as "healthy" correctly across session lifecycle events.
9.  **MCP Server Initialization Retry:** While not a new PR, the recent releases address the transient 5xx failure modes seen in issue #4466.
10. **Ubuntu 26.04 Sandbox Stability:** Fixes related to the bubblewrap namespace tests failing despite passing direct tests (issue #5052).

#### **Feature Request Trends**
*   **Persistent Permissions:** A strong demand for directory allow lists to persist across sessions (Issue #3050, 14👍), eliminating the need to re-approve directories every new session.
*   **IDE Integration:** Requests for broader IDE support and better connectivity, specifically noting failures with IntelliJ IDEA on Windows (Issue #2891).
*   **MCP & Remote Tooling:** Significant focus on stabilizing remote MCP connections and handling transient server failures without session disruption (Issues #4466, #5879).
*   **Authentication & Model Access:** Requests for finer-grained model availability controls for GitHub Apps and business accounts, ensuring enterprise policies don't silently block model access (Issues #5844, #5878).
*   **Transparency & Reasoning:** Users want better visibility into the model's "reasoning" blocks and the ability to adjust reasoning effort (Issues #4735, #5776).

#### **Developer Pain Points**
*   **Session State Management:** Recurring frustration with permissions not persisting across sessions and MCP servers being globally blocked due to billing status rather than per-session rules.
*   **Model Configuration Friction:** Difficulty adjusting model parameters (like reasoning effort) and seeing those changes actually propagate to the API, coupled with limited model discovery for non-primary accounts.
*   **Stability & Resource Leaks:** The accumulation of zombie processes from unreaped bash shells is a critical runtime stability issue, alongside timeouts during cloud session creation.
*   **UI/UX Disconnects:** Text being hidden behind "Thought for Ns" summaries and Enter key failures on tall permission prompts break the interactive workflow.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

### OpenCode Community Digest - 2026-12-30

**Today's Highlights**
A major new release, v2.7.0, lands today featuring the ability for Code Mode scripts to call allowlisted OpenCode API routes via `fetch("opencode:///api/...")` under a new `opencode_api` permission. This enables scripts to interact with OpenCode's internal APIs directly. The release also resolves long-standing session resumption bugs across multi-server environments. Meanwhile, development activity remains intense, with 20 new PRs merged today alone, focusing on performance optimizations, bug fixes, and dependency updates.

**Releases**
*   **v2.7.0**: The headline feature is "Call OpenCode from Code Mode," allowing scripts to call allowlisted API routes. Other changes include fixes for Claude's input queuing behavior (`#77366`) and a dependency bump for `ws` and `vite` to address recent CVEs (`#77363`).

**Hot Issues** *(Top 10)*
1.  **#51213** [reproduced] *Background service resumes sessions still running on another server*: A critical bug where a second server sharing a database resumes paused sessions from a primary server, marking their work as aborted. Community sentiment is frustrated, noting this breaks multi-server setups.
2.  **#62145** [reproduced] *goal: a second server on the same database pauses running goals*: Similar to #51213, this issue highlights the friction of running multiple OpenCode instances against a single database, causing goals to be unexpectedly paused.
3.  **#62711** [reproduced] *server: ModelUnavailable on resumed Ollama session at startup*: A reproducibility issue where Ollama sessions fail to resume correctly after a server restart, resulting in model unavailability errors.
4.  **#59664** [reproduced] *TUI: "Copied to clipboard" toast shown even when nothing was copied*: Annoying UX bug where the clipboard toast appears despite the OS (Linux VTE/Wayland sandbox) failing to actually copy text.
5.  **#58323** [reproduced] *Mistral-family tool-call ID normalization collapses GLM call IDs*: A normalization bug where Mistral-style ID collapsing causes "Duplicate tool call id" 400 errors for GLM and other Mistral-family models.
6.  **#77353** [open] *openrouter: Claude Opus 5.5 tool loops fail with Invalid signature in thinking block*: A provider-specific bug affecting Claude Opus 5.5 on OpenRouter/Google Vertex, where tool loops fail due to signature validation in the thinking block.
7.  **#77370** [open] *Failed Code Mode execute results are not marked as errors on the provider wire*: A defect where failed Code Mode executions (compile/runtime errors) do not propagate error metadata to the provider, hiding failures from the user.
8.  **#77369** [open] *desktop: session fork times out at 30s but server completes it, leaving an orphan fork*: A timeout issue where the client gives up after 30s, but the server finishes the fork, creating orphaned sessions that confuse the user on retry.
9.  **#77361** [open] *配对失败Message: 无法连接到 OpenCode 服务器*: A connection error report from a Huawei AppGallery version, indicating SocketTimeoutException when attempting to resolve the server address.
10. **#77348** [closed, reproduced] *desktop: timeline lags behind the composer edge while the composer grows (IME commit)*: A visual glitch in the Desktop 2.7.0 IME flow where the timeline message position lags briefly during word commit and line wrapping.

**Key PR Progress** *(Top 10)*
1.  **#77371** [open] *fix(core): mark failed text-only execute results as wire errors*: Directly closes #77370, ensuring failed Code Mode results are properly flagged as wire errors.
2.  **#77367** [closed] *refactor(ai): avoid echoing invalid credential header values in errors*: Sanitizes error messages to prevent leaking malformed credential headers to the user.
3.  **#77366** [open] *fix(core): only resume Claude at confirmed queued messages*: Fixes an issue where Claude could drop or absorb input queued during tool calls, breaking subsequent resume sessions.
4.  **#77364** [closed] *refactor(core): preserve receiver in wrapExecute for plugin tools*: A mechanical fix ensuring the `this` context is correctly preserved for plugin tool execution.
5.  **#77363** [closed] *chore(deps): bump ws to 8.23.0 and vite to 8.2.6*: Security update patching CVE-2026-140009 and CVE-2026-140097 in the WebSocket and build tooling.
6.  **#77358** [closed] *fix(desktop): bump rune to 0fd8df2c22 for Alt disarm, drag scroll, and IME follow*: Updates the embedded Rune revision to fix masked Alt push-to-talk, drag selection bugs, and IME timeline lag.
7.  **#77344** [closed] *refactor(tui): avoid quadratic scans in find range mapping and painting*: Performance optimization eliminating O(R*C) scans in the TUI find functionality, improving responsiveness on large files.
8.  **#77343** [closed] *refactor(client): avoid scanning and invalidating all families on session removal*: Optimizes session removal by preventing unnecessary iteration over all draft families in the Solid data store.
9.  **#77341** [closed] *refactor(cli): exit early on --version and -v before building layers*: A CLI optimization that skips expensive config building when the user only requests the version flag.
10. **#77284** [open] *feat(ai): decouple @opencode/ai stable release from OpenCode*: A structural PR aimed at separating the versioning and publishing lifecycle of the `@opencode/ai` package from the main OpenCode release cycle.

**Feature Request Trends**
The issue data reveals a strong focus on **multi-server stability and database concurrency**. Issues #51213, #62145, and #62711 all center on the challenges of running multiple OpenCode servers or resuming sessions when a shared database is involved. Users are clearly seeking robust "single-instance" semantics or better isolation mechanisms when using `opencode --standalone` or shared data directories. Additionally, **provider-specific robustness** is a recurring theme, with bugs affecting Claude Opus 5.5 (thinking block signatures) and Mistral model ID normalization indicating a need for better model adapter resilience.

**Developer Pain Points**
Developers are facing significant friction from **session and state management across process boundaries**. The most repeated frustration is the inability to safely run multiple OpenCode instances or resume sessions without data corruption (#51213, #62145). Furthermore, **TUI/UX polish** remains a pain point, with complaints about misleading clipboard toasts (#59664) and IME/visual glitches in the Desktop app (#77348, #77369). On the tooling side, **performance regressions in text processing** (e.g., the quadratic scan in `#77344`) and **dependency security** (CVE patches in `#77363`) are active concerns requiring regular attention.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# pi-mono GitHub Digest: 2026-12-30

## 1. Today's Highlights
December 30th marked a significant day for issue activity in the pi-mono repository, with 11 new issues and 6 new pull requests merged or closed. The most prominent activity centers on bug fixes for the Windows terminal integration and macOS Roam client refinements, alongside foundational work on the RPC protocol for session management. The community is actively addressing edge cases in text processing and model streaming.

## 2. Releases
No new versions were published in the last 24 hours.

## 3. Hot Issues (Top 10)

*   **[#13860] Pi rejects buffered input after a slash command starts a turn with sendUserMessage()** [Closed]: A reasoning model can end a turn with `stopReason: "length"` after exhausting its thinking budget. The community is focused on fixing `transformMessages()` to skip these thinking-only messages, preventing agent loops on the next prompt.
*   **[#13859] Pi Roam: support a URL prefix behind a reverse proxy** [Closed]: Users want to serve Pi Roam at `https://example.com/pi/`. This requires routing browser requests, sign-in flows, static assets, and WebSocket upgrades through a path prefix, a common enterprise deployment pattern.
*   **[#13857] grep: rg --json + readline hangs or crashes pi on large single-line files** [Closed]: ripgrep serializes entire large lines under `--json` mode, crashing the readline interface. The fix requires respecting `--max-columns` or implementing line-length limits to prevent UI freezes.
*   **[#13855] Pi Roam for macOS: let the Pinyin candidate highlight follow the system accent color** [Closed]: A UI/UX request to decouple the Pinyin input method highlight color from the global system accent, allowing Pi Roam to remain in dark mode while highlighting candidates in system blue.
*   **[#13853] Pi Roam: Context inspector shows tools before `beforeRequest` transformations** [Closed]: Developers building adapters for different model harnesses report that the context inspector displays raw tools before transformations are applied, leading to misleading tool lists and incorrect token estimates.
*   **[#13854] Pi Roam: an OAuth refresh network error prompts a new sign-in during cooldown** [Closed]: Network failures during OAuth refresh incorrectly trigger a full sign-in prompt despite an active cooldown session, breaking the expected seamless retry behavior.
*   **[#13851] Fullscreen: “Jump to latest message” shifts the scrollbar left by one cell over Chinese text** [Closed]: A rendering bug specific to Chinese/ CJK text where the scrollbar thumb shifts horizontally by one character column when using the "Jump to latest" shortcut in fullscreen mode.
*   **[#13832] [agent] streamProxy drops text when SSE data fields omit the space** [Closed]: A parsing issue where the `streamProxy` drops text if Server-Sent Events data fields omit the leading space (e.g., `data:{…}` vs `data: {…}`), causing text corruption in streaming responses.
*   **[#13831] Buffered prompts can end up in the wrong session after /new** [Closed]: After creating a new session, the first user message in the new session was found to be the previous session's input, traced to a `pendingUserInputs` state management bug.
*   **[#13827] Pi Roam for macOS: window controls overlap profile settings heading** [Closed]: A layout bug where macOS floating window controls cover the username and profile heading when opening profile settings in the upper-right corner.

## 4. Key PR Progress (Top 10)

*   **[#1762] Expose session and tree browsing/editing to RPC protocol** [Closed]: Reopens #1628 to add session discovery and tree-structured navigation to the RPC protocol, complementing existing prompting and model configuration features.
*   **[#13850] feat(roam): add coding rail row extension point around workspace rows** [Closed]: Adds a `CodingRailRowExtensions` API allowing plugins to register rows in the coding sidebar rail, rendering before or after specific workspace rows in the Places tree.
*   **[#13846] Pi Roam: allow self-hosted owners to sign in with a password from a mounted secret** [Closed]: Enables self-hosted Pi Roam owners to seed passwords via Kubernetes Secrets managed by tools like 1Password, improving secret management for internal deployments.
*   **[#13842] send: report whether a message started, steered or queued; answer: count a caller's still-waiting inputs** [Closed]: Adds visibility into message routing, answering whether a message started a session, steered into a running turn, or waited behind it.
*   **[#13836] RPC mode: add reload command and capability discovery** [Closed]: Introduces a `{"type": "reload"}` RPC command and a read-only capability discovery mechanism for RPC clients to query supported commands.
*   **[#13835] Pi Roam: message search finds nothing if the query has a lone "-" or "&"** [Closed]: Fixes a search bug where queries containing a lone `-` or `&` character returned no results, improving boolean search reliability.
*   **[#13829] No panels animation in PWA** [Closed]: Addresses the lack of sliding animation for plugin panels in the Progressive Web App, matching the animation behavior of the sessions panel.
*   **[#13827] Pi Roam for macOS: window controls overlap profile settings heading** [Cross-reference]: While listed as an issue, the underlying CSS/flexbox fix is likely embedded in the PR workflow for layout stability.
*   **[#13832] [agent] streamProxy drops text when SSE data fields omit the space** [Fix]: Implementation of the fix to accept both `data:{…}` and `data: {…}` formats in the agent proxy to prevent text loss.
*   **[#13850] feat(roam): add coding rail row extension point around workspace rows** [Summary]: Finalizes the API surface for plugin developers to customize the coding rail interface.

## 5. Feature Request Trends
The recent influx of issues reveals a strong focus on **cross-platform stability and deployment flexibility**. There is significant demand for **Windows terminal reliability** (Issue #7547, #9129) and **macOS Roam polish** (UI scaling, Pinyin highlighting, window control overlaps). **RPC protocol expansion** is a recurring theme, with multiple PRs aiming to expose session discovery and reloading capabilities. Additionally, **developer tooling** improvements are evident, particularly around search functionality (`#`, `-` handling) and text processing edge cases (large single-line files, SSE parsing).

## 6. Developer Pain Points
*   **Windows Terminal Fragility:** Issues #7547 and #9129 highlight that Windows integration remains complex, with bash timeouts leaving orphaned processes and inconsistent behavior across terminal emulators (Kitty, COSMIC).
*   **Streaming Parsing Edge Cases:** The `streamProxy` (#13832) and grep (#13857) issues demonstrate that minor formatting differences (spaces in SSE data, `--json` flags) can cause crashes or text loss, requiring robust parsing logic.
*   **State Management Leaks:** Issue #13831 reveals that buffered inputs can accidentally persist and attach to the wrong session after `/new`, causing confusion and unintended model calls.
*   **Search Semantics:** The search bug (#13835) regarding lone `-` and `&` characters breaks expected boolean query behavior, frustrating users attempting precise message lookups.
*   **OAuth Resilience:** Issue #13854 shows that network errors during token refresh incorrectly reset the authentication state, forcing re-sign-in and disrupting workflow continuity.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

**Qwen Code Community Digest**
*Generated for: 2026-12-30*

### **Today's Highlights**
The Qwen Code ecosystem saw significant activity today, driven by the release of **v0.35.0** and the **Desktop v0.35.0** update. The standout feature is the addition of **Runtime resource management** to the Local service status, allowing users to search, sort, and release idle runtimes individually or across workspaces (#22923). This improves resource efficiency for local development setups. Additionally, the Managed Agent sessions received updates to handle FG8c held-Runtime backfill across Broker restarts, enhancing stability for long-running workflows. The TypeScript SDK was also updated to v0.1.65, bundling the latest CLI version 0.35.0.

### **Releases**
*   **v0.35.0**: The major stable release focuses on runtime management and agent stability. Key additions include individual runtime release capabilities and improved managed-agent session handling during broker restarts. It bundles CLI version 0.35.0.
*   **v0.34.0-nightly.20261230.e1193db4**: A nightly build released today, likely containing the latest bug fixes and stabilization efforts leading up to the v0.35.0 release.
*   **Desktop v0.35.0**: The desktop companion update includes fixes for managed-agent session gating and serve-related test defeckling.

### **Hot Issues** (Top 10)
1.  **[#21296](https://github.com/QwenLM/qwen-code/issues/21296)**: Managed Agent CI failure. A recurring hosted automation fault affecting MySQL 8.4/Java 21 pipelines. High importance as it blocks CI integration for managed agent features.
2.  **[#15251](https://github.com/QwenLM/qwen-code/issues/15251)**: Fleet Shepherd Dashboard. A routine maintenance issue tracking fleet health, updated today, indicating active fleet management.
3.  **[#23198](https://github.com/QwenLM/qwen-code/issues/23198)**: CLI wait for background shell commands. Requests that `qwen serve` one-shot runs wait for background shell commands to complete (up to 10 min) rather than killing them immediately.
4.  **[#23192](https://github.com/QwenLM/qwen-code/issues/23192)**: CLI credential redaction. Concerns about HTTP hook URLs containing usernames/passwords in daemon status; the community is requesting secure redaction (e.g., `***REDACTED***`).
5.  **[#23178](https://github.com/QwenLM/qwen-code/issues/23178)**: SDK default Ask Permissions. A well-received PR (#23178 merged) to default TypeScript and Python sessions to "Ask Permissions" upon initialization.
6.  **[#23157](https://github.com/QwenLM/qwen-code/issues/23157)**: Web-shell artifact library filtering. Request for better search, sorting, and type filtering within the workspace artifact library to manage growing libraries.
7.  **[#23103](https://github.com/QwenLM/qwen-code/issues/23103)**: Web-shell Event Inbox simplification. Request to simplify model settings UI and protect unsaved drafts from being lost during model selection changes.
8.  **[#22902](https://github.com/QwenLM/qwen-code/issues/22902)**: CI runner API quota coordination. A infrastructural request to coordinate runner API quotas across ephemeral slots to prevent resource throttling.
9.  **[#23203](https://github.com/QwenLM/qwen-code/issues/23203)**: Web-shell side task retry. Fix for failed active side task lists, offering a retry option without destroying the task state.
10. **[#23141](https://github.com/QwenLM/qwen-code/issues/23141)**: Runner fleet reconciliation. Fix for delayed GitHub runner deregistration after local cleanup, ensuring cloud resources are released properly.

### **Key PR Progress** (Top 20)
1.  **[#23203](https://github.com/QwenLM/qwen-code/pull/23203)**: feat(web-shell): retry failed active side task lists. Prevents loss of task state on refresh errors.
2.  **[#23202](https://github.com/QwenLM/qwen-code/pull/23202)**: feat(web-shell): show live side task status. UI improvement to display status icons in menus/tabs.
3.  **[#23201](https://github.com/QwenLM/qwen-code/pull/23201)**: feat(web-shell): quote completed side-task answer. Allows quoting a side-task answer back into the main chat draft.
4.  **[#23195](https://github.com/QwenLM/qwen-code/pull/23195)**: fix(permissions): ask before readonly shell reads outside workspace. Adds checks for read-only commands accessing paths like `~/.ssh/config`.
5.  **[#23198](https://github.com/QwenLM/qwen-code/pull/23198)**: feat(cli): wait for background shell commands in one-shot runs. Ensures background commands finish before the run terminates.
6.  **[#23192](https://github.com/QwenLM/qwen-code/pull/23192)**: fix(cli): keep credentials out of hook status. Redacts usernames/passwords from HTTP hook URLs in daemon status output.
7.  **[#23187](https://github.com/QwenLM/qwen-code/pull/23187)**: feat(mods): add command to report what a Mod can do. New `qwen extensions validate <path>` command to inspect mod hooks and methods.
8.  **[#23171](https://github.com/QwenLM/qwen-code/pull/23171)**: feat(web-templates): render structured analysis report snapshots. Defines a versioned snapshot format for text, tables, and PNG charts.
9.  **[#23178](https://github.com/QwenLM/qwen-code/pull/23178)**: feat(sdk): default TypeScript and Python sessions to Ask Permissions. Makes "Ask Permissions" the default initialization mode for SDK streams.
10. **[#23038](https://github.com/QwenLM/qwen-code/pull/23038)**: fix(core): keep paused background agent recoverable after sign-out. Ensures paused agents are preserved and resumable upon sign-out, rather than being aborted.

### **Feature Request Trends**
Analysis of recent issues and PRs reveals a strong trend toward **Workspace and Runtime Orchestration**. Developers are actively requesting better management of idle resources (runtime release), improved handling of background processes (wait for shell commands), and enhanced visibility into artifact libraries. There is also a clear movement toward **security and permissions hardening**, specifically regarding credential redaction in CLI status and the standardization of "Ask Permissions" for SDK sessions. Lastly, **Web Shell functionality** is a frequent focus, with requests for better task retry logic, status display, and quoting mechanisms.

### **Developer Pain Points**
1.  **Credential Leakage**: Frequent requests to hide usernames/passwords from CLI hook status outputs and HTTP URLs to prevent accidental exposure.
2.  **Session Stability**: Recurring issues with CI pipelines failing due to "Hosted Automation Faults" and the need for background agents to remain paused and recoverable after sign-out.
3.  **Task State Management**: Frustration with side tasks being lost or reset when refreshes fail, and the need for one-shot CLI runs to wait for background commands to complete.
4.  **Runtime Resource Leaks**: The need to manually identify and release idle runtimes to prevent resource exhaustion on local machines.
5.  **Permission Workflows**: The complexity of managing "Ask Permissions" defaults across different SDKs and ensuring they don't block legitimate automated workflows.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

**DeepSeek TUI / Codewhale Community Digest**
**Date:** 2026-12-30

### **1. Today's Highlights**
The Codewhale project released **v0.10.6**, introducing verified "Computer Use" plugins for macOS and Windows, enabling interactive tool integration. Simultaneously, the team merged a critical optimization PR (#8035) replacing internal git CLI calls with the `gix` crate, directly addressing performance bottlenecks identified in the backlog. These updates mark a push toward stable feature delivery and foundational performance improvements heading into the v0.11 cycle.

### **2. Releases**
*   **v0.10.6 released:** This release focuses on usability and architecture. Key additions include the verified **Computer Use plugin** (cross-platform) and various bug fixes. [Release v0.10.6](https://github.com/Hmbown/DeepSeek-TUI/releases/tag/v0.10.6)

### **3. Hot Issues (Top 10)**
These issues were selected based on recency, community engagement (👍), and impact on stability/performance.

1.  **[#5618] Replace internal git CLI reads with gix** (Created 08-25, Updated 12-29)
    *   **Why it matters:** This is the architectural pivot for the upcoming v0.11 release. Moving from raw git CLI to `gitoxide` (gix) aims to resolve performance qualms and MSRV (Minimum Supported Rust Version) qualification issues that were blocking previous attempts.
    *   **Reaction:** Community approval for the "architectural release" approach, acknowledging that a rushed patch would compromise stability.

2.  **[#7902] Running many sub-agents adds heavy background work** (Created 12-22, Updated 12-30)
    *   **Why it matters:** Reports that spawning numerous sub-agents causes performance degradation because each message rebuilds and serializes transcripts, copying saved messages and opening Git repositories unnecessarily.
    *   **Reaction:** High engagement; users report significant lag when managing many concurrent agents, prompting calls for transcript optimization.

3.  **[#8037] registry_sync: first sync cannot finish** (Created/Updated 12-30)
    *   **Why it matters:** A critical sync bug where the first registry synchronization fails because the MCP Registry exceeds `MAX_REGISTRY_PAGES`. This blocks new users from getting started.
    *   **Reaction:** Newly reported; the author notes they identified the issue by reading v0.10.6 source code, indicating a latent bug.

4.  **[#8032] resume takes 10-40s with many large sessions** (Created/Updated 12-30)
    *   **Why it matters:** Resuming a saved session takes 10-40 seconds due to full-store scans and repeated full-history parse/serialization. This degrades the primary TUI workflow.
    *   **Reaction:** A frequent pain point for power users with extensive session histories.

5.  **[#8031] Background task marked as failed due to wall-time timeout** (Created/Updated 12-29)
    *   **Why it matters:** A background task is incorrectly marked as `failed` with a wall-time timeout even though the thread completed successfully. This misleading status can cause confusion during debugging.
    *   **Reaction:** Reported as a reliability bug in the task scheduler.

6.  **[#8036] fix(workflow): resolve quoted keys in named Fleet files** (Created/Updated 12-30)
    *   **Why it matters:** Fixes a parser bug where quoted role keys (e.g., `"implement" = "builder"`) failed to resolve when workflows requested the unquoted key, causing workflow execution failures.

7.  **[#8030] fix: keep interrupted sessions visible in title search** (Created/Updated 12-29)
    *   **Why it matters:** Ensures that sessions recovered after a crash remain visible in title searches, preventing "checkpoint-only" sessions from being discarded or displayed with stale metadata.

8.  **[#8029] fix(command-contract): roll token counts over to the next unit** (Created/Updated 12-29)
    *   **Why it matters:** A user-experience fix for the token formatter. Previously, 999,999 tokens displayed as `1000K` instead of `1.0M`; the fix ensures proper unit rounding (e.g., `999,500` rounds to `1.0M`).

9.  **[#7996] Retire superseded guides and verify documentation** (Created 12-27, Updated 12-29)
    *   **Why it matters:** Documentation cleanup to ensure guides, installation instructions, and release inventories are current, preventing users from following outdated plans.

10. **[#8028] fix: recognise iTerm2 over SSH for desktop notifications** (Created/Updated 12-29)
    *   **Why it matters:** Fixes a platform-detection bug where notifications failed to trigger when using iTerm2 over an SSH connection, a common developer workflow.

### **4. Key PR Progress (Top 10)**
These PRs represent the immediate engineering effort to close the gaps highlighted in the issues.

1.  **[#8035] fix(engine): read the worktree list through gix instead of spawning git** (Updated 12-30)
    *   **Description:** Implements the "worktree-list slice" from issue #5618. Replaces git CLI spawning with the `gix` crate for listing worktrees, promising faster and more reliable repository introspection.

2.  **[#8033] perf(engine): fewer disk syncs per streamed batch** (Updated 12-30)
    *   **Description:** Reduces the number of disk syncs required per streamed batch from 7 to 5. This optimization improves write latency for the session store during active usage.

3.  **[#8036] fix(workflow): resolve quoted keys in named Fleet files** (Updated 12-30)
    *   **Description:** Fixes a TOML parsing issue where legacy parsers kept quotes in role names, preventing workflows from resolving keys like `implement` when the config used `"implement"`.

4.  **[#8030] fix: keep interrupted sessions visible in title search** (Updated 12-29)
    *   **Description:** Updates the session catalog to be "recovery-aware," ensuring sessions with newer checkpoints or those recovered after a crash are not lost from title searches.

5.  **[#8029] fix(command-contract): roll token counts over to the next unit after rounding** (Updated 12-29)
    *   **Description:** Corrects the `format_tokens` logic to round counts to the next unit (e.g., `999,500` tokens now correctly displays as `1.0M` rather than `1000K`).

6.  **[#8028] fix: recognise iTerm2 over SSH for desktop notifications** (Updated 12-29)
    *   **Description:** Updates the `resolve_method()` logic to recognize `LC_TERMINAL=iTerm2` forwarded by SSH, enabling desktop notifications on Linux hosts reached via iTerm2.

7.  **[#8025] feat(web): add SerpApi Google search as an opt-in backend** (Updated 12-29)
    *   **Description:** Adds SerpApi as an optional search backend for the web interface, expanding search capabilities beyond the default settings.

8.  **[#7996] [area:localization, lang:zh] Retire superseded guides and verify documentation** (Updated 12-29)
    *   **Description:** Localization effort focused on updating Chinese guides and ensuring release inventories are consistent with the current architecture.

9.  **[#7993] fix(config): warn that [fleet.roles] is ignored and drop its unused presets** (Updated 12-29)
    *   **Description:** Adds a warning to the config parser when `[fleet.roles]` is detected, informing users that this setting is currently ignored, and removes the unused preset logic.

10. **[#8034] chore(web): record v0.10.6 as the published release** (Updated 12-30)
    *   **Description:** A metadata PR ensuring the release automation pipeline recognizes v0.10.6 as the latest published version, keeping the `check:latest-release` status green.

### **5. Feature Request Trends**
Analysis of the issue queue reveals a strong momentum toward **performance infrastructure and agent scalability**.

*   **Git Optimization:** The most discussed technical shift is the migration from internal git CLI commands to `gitoxide` (gix). This is not merely a performance tweak but a necessary architectural change to support larger repositories and more complex workflows without hitting MSRV or speed bottlenecks.
*   **Agent Transcript Management:** There is a recurring theme of optimizing how agent transcripts are handled. The community is actively frustrated by the $O(n)$ cost of copying and serializing full histories when managing many sub-agents. Future work likely focuses on incremental serialization or caching strategies.
*   **Session Persistence & Recovery:** Issues #8032 and #8030 highlight a demand for faster session resumption and more reliable crash recovery. Users expect the TUI to handle large session stores gracefully without significant latency penalties.

### **6. Developer Pain Points**
*   **Slow Session Resumption:** The most frequent frustration is the 10-40 second delay when resuming sessions with large stores. This is caused by full-store scans and full-history parsing that block the UI thread before the first frame renders.
*   **Git CLI Bottlenecks:** Internal usage of the git CLI for repository metadata (worktrees, status) is seen as a legacy inefficiency. The migration to `gix` is highly anticipated as the solution to make the tool feel "snappy" even with deep Git histories.
*   **Misleading Task States:** Developers express frustration with background tasks being marked as "failed" when the underlying thread completed successfully (Issue #8031). This creates noise and requires manual investigation to determine the actual state of async operations.
*   **Configuration Ambiguity:** The `[fleet.roles]` configuration block (`#7993`) remains a source of confusion. Users set role profiles expecting them to take effect, only to find they are silently ignored, leading to wasted debugging time.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*