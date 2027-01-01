# AI CLI Tools Community Digest 2027-01-01

> Generated: 2027-01-01 06:21 UTC | Tools covered: 10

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

**1. Ecosystem Overview**

The AI CLI tools ecosystem in early 2027 is characterized by a maturation from experimental "wow factor" to production-grade reliability and cross-platform parity. Major players like Claude Code and OpenAI Codex dominate the landscape, focusing heavily on stabilizing core workflows—specifically session continuity, permission guardrails, and model routing consistency. Concurrently, specialized and open-source tools such as Qwen Code and DeepSeek TUI are aggressively expanding feature sets into localization, team governance, and offline capabilities. A pervasive trend across the landscape is the resolution of "second-class" experiences, particularly for Linux users and those integrating with non-standard environments (Wayland, WSL, containerized sandboxes). The community mood has shifted from adopting new capabilities to demanding stability, transparency in usage tracking, and robust guardrails against agent "overreach."

**2. Activity Comparison**

| Tool | Issues (Today) | PRs (Today) | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 (Top 10) | 10 (Open) | No new releases (steady state) |
| **OpenAI Codex** | 10 (Top 10) | 0 (None merged) | No new releases |
| **Gemini CLI** | 10 (Top 10) | 10 (Merged) | 1 nightly release (v0.76.0) |
| **OpenCode** | 10 (Top 10) | 10 (Mixed CLOSED/OPEN) | No new releases (v2.7.0) |
| **Kimi Code CLI** | 0 | 0 | No activity |
| **Qwen Code** | 10 (Top 10) | 10 (Merged) | 1 nightly build (v0.35.1) |
| **DeepSeek TUI (Codewhale)** | 10 (Top 10) | 10 (Merged) | No official releases (dev focus) |
| **GitHub Copilot CLI** | 10 (Notable) | 1 (Open spam PR) | 1 release (v1.0.130-23) |
| **Claude Code** | 10 (Top 10) | 10 (Open) | No new releases |
| **Pi** | 10 (Top 10) | 10 (Closed) | No new releases (v1.12.0) |

**3. Shared Feature Directions**

*   **Cross-Platform Parity:** A dominant theme is bringing macOS-exclusive features to Linux. Specifically, **computer-use MCP** (#103071 Claude Code, #68349 Codex) and **XDG compliance** (#1455 Claude Code) are critical for Linux power users. Tools like **DeepSeek TUI** and **Pi** are actively pursuing WSL and containerized deployment stability.
*   **Agent Reliability & Guardrails:** There is a strong convergence on preventing destructive agent behavior. Communities are demanding better **file system boundaries** (#118331 Claude Code, #22672 Gemini CLI) and the ability to **pre-approve applications** for unattended sessions (#86649 Claude Code, #5892 Copilot CLI).
*   **Session Continuity & State Management:** The ability to maintain state across device reboots or transient network outages is a priority. This includes **resuming Desktop SSH sessions** (#104393 Claude Code) and **indexing saved sessions for compression** (#8089 DeepSeek TUI).
*   **Localization & Internationalization:** Moving beyond English-centric tokenization is a growing pain point. **Qwen Code** reports critical failures in multilingual text search (Bengali, Hindi), while **OpenCode** and **DeepSeek TUI** integrate Simplified Chinese documentation and terminal strings to broaden global accessibility.

**4. Differentiation Analysis**

*   **Focus & Target Users:**
    *   **Claude Code & OpenAI Codex:** Target professional developers and enterprises. Their focus is on high-stakes code generation, complex web research (browser integration), and managing significant usage limits. They prioritize feature breadth (Code Mode, Computer Use) over raw performance.
    *   **Qwen Code & DeepSeek TUI:** Target developers in specific regions (Asia) and those requiring offline/local deployment. Qwen Code heavily invests in team governance (model grants, usage reminders), while DeepSeek TUI focuses on engine performance, CI efficiency, and dictation capabilities.
    *   **OpenCode:** Targets power users and plugin developers. Its differentiation lies in the "Automations API graduation" and a heavy focus on desktop UI/UX refinements and snapshot optimization.
    *   **GitHub Copilot CLI:** Tightly integrated with the GitHub ecosystem, focusing on IDE integration, plugin management, and authentication persistence for power users within the Microsoft stack.

*   **Technical Approach:**
    *   **Claude Code:** Aggressive bug fixing (XDG paths, Chrome tool blocks) and X11/Wayland parity for computer use.
    *   **Codex:** Focuses on browser stability ("browser access host") and model routing consistency (Astra vs. Luna).
    *   **Gemini CLI:** Focuses on sandboxing enforcement and token estimation accuracy.
    *   **Qwen Code:** Prioritizes tokenizer fixes for non-Latin scripts and structured AUTO approval workflows.
    *   **DeepSeek TUI:** Optimizes low-level engine performance (disk syncs, serialization) and introduces novel offline capabilities (TinyASR dictation).

**5. Community Momentum & Maturity**

*   **Most Active:** **Claude Code** and **Qwen Code** show the highest issue turnover and PR activity, indicating rapid iteration and a responsive development team. **Gemini CLI** and **OpenCode** demonstrate high PR merge rates, suggesting a stable, mature codebase focused on polishing existing features rather than radical changes.
*   **Rapidly Iterating:** **DeepSeek TUI** is in a high-velocity 0.10.7 release cycle, consolidating 37 contributor PRs and optimizing engine performance at a fast pace. **Kimi Code CLI** currently shows no activity, suggesting it may be in a maintenance or quiet period.
*   **Stable/Mature:** **OpenCode** and **Pi** exhibit lower issue counts and a focus on long-term stability, storage optimization, and platform transitions (OpenCode Go reformulation). **GitHub Copilot CLI** has reached v1.0.130, indicating a stable product line, though it faces specific native binary stability challenges on Intel macOS.

**6. Trend Signals**

*   **From "Capability" to "Reliability":** The shift in community discourse is undeniable. Issues regarding "usage limit drain" and "agent overreach" now rival feature requests in volume. Developers are prioritizing trust and predictability over novel capabilities.
*   **The Linux Parity Problem:** The lack of `computer-use` support and XDG compliance across the majority of tools (Claude Code, Codex, Pi) represents a significant barrier to enterprise adoption in Linux-first shops. This is a key area for future differentiation.
*   **Transparency in Cost & State:** There is a rising demand for visibility into "why" a usage limit was consumed or "why" a session state was lost. Tools that can provide granular token tracking and session history indexing (Gemini CLI, DeepSeek TUI) will likely see higher adoption among cost-conscious teams.
*   **Convergence on MCP/Tool Sandboxing:** The Model Context Protocol (MCP) and tool sandboxing are becoming standard expectations. The friction around "sandbox enabled" overrides (#4522 Copilot CLI) and the need for "pre-approval" (#86649 Claude Code) signals that the industry is standardizing on these security boundaries, and tooling must adapt to user-configurable policies.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

**Claude Code Skills Community Highlights Report**
*Data as of 2027-01-01 | Repository: anthropics/skills*

---

### 1. Top Skills Ranking (Most-Discussed PRs)

The following Pull Requests generated the most community attention in late 2026, reflecting active development and bug-fixing across core Skill categories.

| # | PR | Author | Created | Status | Summary |
|---|----|--------|---------|--------|---------|
| **1** | **[#1742](https://github.com/anthropics/skills/pull/1742)** | Kuldeeep18 | 2026-09-08 | **OPEN** | **MCP Builder: Streamable HTTP & Custom Headers** — Fixes compatibility with `mcp>=2.0.0`, where `streamablehttp_client` was renamed to `streamable_http_client` and headers are configured via `create_mcp_http_client`. Addresses import errors and custom header configuration. |
| **2** | **[#1298](https://github.com/anthropics/skills/pull/1298)** | MartinCajiao | 2026-06-10 | **OPEN** | **Skill Creator: Trigger Eval Isolation & Windows Runtime** — Isolates trigger evaluations to prevent false misses, fixes `select()` subprocess pipe failures on Windows, and handles runtime crashes so they don't invalidate trigger scores. |
| **3** | **[#1245](https://github.com/anthropics/skills/pull/1245)** | mrdesouzaphd-cmyk | 2026-06-02 | **OPEN** | **Notion-Spec-to-Implementation & Quantitative-Resume-Auditor** — Two new Skills: one transforms product/tech specs into concrete Notion tasks with acceptance criteria; the other audits resumes against quantitative benchmarks. |
| **4** | **[#525](https://github.com/anthropics/skills/pull/525)** | kitao | 2026-03-05 | **OPEN** | **Pyxel Skill for Retro Game Development** — Adds a skill covering 2D games, Pyxel Cube, pixel art, animated sprites, tilemaps, sound, and input timing for retro Python game dev. |
| **5** | **[#2215](https://github.com/anthropics/skills/pull/2215)** | AdityaxDeore | 2026-11-14 | **OPEN** | **Slack GIF Creator: ndarray RGB Conversion** — Fixes `GIFBuilder.add_frame()` to properly convert numpy RGBA/greyscale arrays to RGB, preventing crashes in `save()`. |
| **6** | **[#2214](https://github.com/anthropics/skills/pull/2214)** | AdityaxDeore | 2026-11-14 | **OPEN** | **Web Artifacts Builder: react-resizable-panels Pinning** — Pins `react-resizable-panels` to major 3 to match vendored component exports, preventing export breakage in v4.x. |
| **7** | **[#2212](https://github.com/anthropics/skills/pull/2212)** | AdityaxDeore | 2026-11-14 | **OPEN** | **PDF: Preserve Fillable Fields with /Kids Children** — Fixes `get_field_info()` to retain fillable fields (`/Tx`, `/Ch`) whose widgets are `/Kids` children, not just `/Btn` fields. |
| **8** | **[#2211](https://github.com/anthropics/skills/pull/2211)** | AdityaxDeore | 2026-11-14 | **OPEN** | **MCP Builder: Incomplete Evaluation Run Reporting** — Reports incomplete evaluation runs instead of scoring or crashing, addressing parallel `tool_use` half coverage gaps. |
| **9** | **[#2045](https://github.com/anthropics/skills/pull/2045)** | mpena2099 | 2026-10-17 | **OPEN** | **Webapp-Testing: Orphaned Dev Server Cleanup** — Stops orphaning dev servers by killing the process group in `with_server.py`, preventing server pile-up on repeated/test timeouts. |
| **10** | **[#1980](https://github.com/anthropics/skills/pull/1980)** | Pcmhacker-piro | 2026-10-06 | **OPEN** | **Webapp-Testing: Replace shell=True** — Replaces `shell=True` in `with_server.py` with explicit `cd` arguments to mitigate command injection (CWE-78) risks from unsanitized user strings. |

---

### 2. Community Demand Trends (From Issues)

Analysis of open Issues reveals the community's most-anticipated Skill directions and platform improvements:

*   **Workflow Automation & Orchestration:** Strong demand for Skills that manage dev server lifecycles (Issue #2045, #1980) and streamline testing pipelines, indicating a need for robust "glue" Skills that handle infrastructure lifecycle.
*   **Cross-Platform & Environment Stability:** Significant focus on Windows compatibility and runtime safety (Issue #1298, #62). The community is actively fixing subprocess pipe issues, orphan process management, and environment-specific failures to ensure Skills run reliably across OSes.
*   **Skill Discovery & Sharing:** Organization-wide skill sharing (Issue #228) and namespace trust boundaries (Issue #492) are top concerns, suggesting users want easier ways to discover, share, and trust Skills within teams.
*   **Evaluation & Trigger Reliability:** Issues #556 and #1352 highlight a critical pain point: skills failing to trigger during `run_eval.py` runs, especially with parallel workers. The community is demanding accurate trigger rate metrics and evaluation hygiene.

---

### 3. High-Potential Pending Skills (Active PRs Not Yet Merged)

These open PRs have active discussion and are likely to land soon, representing upcoming Skill additions or critical fixes:

*   **#1771** `proofcore-contract-auditor` (Created 2026-09-15): An Agent Skill for Web3 developers performing static analysis of Solidity/Rust smart contracts and anchoring audit proofs to the TON Blockchain. *High-interest niche area.*
*   **#1742** `mcp-builder` streamable_http_client support (Created 2026-09-08): Critical infrastructure fix for MCP v2 compatibility.
*   **#1298** `skill-creator` trigger eval isolation (Created 2026-06-10): Fixes core evaluation logic affecting all Skill trigger rates.
*   **#1734** `orphaned docx comments` detection (Created 2026-09-06): Quality-of-life improvement for document processing.
*   **#1703** `md2video-audio` skill (Created 2026-09-01): New generative AI Skill for Markdown-to-MP4 video compilation with human-like voiceovers.

---

### 4. Skills Ecosystem Insight

The community's most concentrated demand at the Skills level is **robust, cross-platform workflow automation and infrastructure reliability.** 

Developers are prioritizing Skills that solve "plumbing" problems—managing dev servers, handling subprocess pipes across operating systems, and ensuring evaluation triggers work dependably—enabling Claude Code to execute complex tasks without crashing or silently failing. This reflects a maturing ecosystem moving beyond basic tool-use toward reliable, production-grade agent orchestration.

---

# Claude Code Community Digest - 2027-01-01

## Today's Highlights
The Claude Code ecosystem closes out 2026 with a surge of activity as users report post-holiday issues and prepare for the new year. Two major themes dominate: the Linux community's ongoing struggle with XDG compliance and safety restrictions, and a wave of regression bugs affecting the desktop and Chrome integration. The most critically discussed issue (Issue #1455) highlights a fundamental platform inconsistency that could impact adoption across Linux workstations.

## Releases
No new releases were published in the last 24 hours.

## Hot Issues (Top 10)

1.  **#1455: XDG Base Directory Violation** (76 comments, 467 👍)
    *   **Why it matters:** Claude Code writes configs to `~/.claude.json` on Linux, violating the XDG standard. This breaks expectations for users following `~/.config/claude` conventions and can cause integration issues with other tools.
    *   **Community reaction:** High engagement from the Linux user base. Commenters are demanding a config flag or automatic detection to redirect paths to `~/.config/claude`.

2.  **#120099: Resets Disappeared (macOS)** (71 comments, 20 👍)
    *   **Why it matters:** Users report "resets" vanishing, likely related to session state or cost tracking bugs. This affects reliability for long-running workflows.
    *   **Community reaction:** A debug reporter detailed a preflight checklist; the thread is active with users confirming the behavior on fresh installs.

3.  **#118331: Auto-mode `rm -rf` Data Loss (12 comments, 0 👍)**
    *   **Why it matters:** A critical safety bug where auto-mode approves `rm -rf $VAR` with unquoted paths containing spaces, deleting entire sibling repositories. This is a high-severity data loss risk.
    *   **Community reaction:** The author provided a concrete repro path (`~/Dev/Foo Git/Proj`). The community is discussing permission guardrails to prevent destructive shell commands.

4.  **#116550: Abnormally Fast Usage Limit Consumption (41 comments, 15 👍)**
    *   **Why it matters:** Reports of usage limits draining drastically faster on $200 subscriptions since mid-October 2026 with no workflow changes. This directly impacts the product's value proposition.
    *   **Community reaction:** Users are comparing logs from before and after October; some suspect a model version shift (Opus 5.6+) is the cause.

5.  **#95326: Chrome Tools Blocked on Reddit (36 comments, 56 👍)**
    *   **Why it matters:** A regression where all tools are blocked on reddit.com since September 18, 2026, falsely triggering "safety restrictions." This cripples web research workflows.
    *   **Community reaction:** High appreciation (56 👍) for the report; users are sharing workarounds or confirming the specific date the issue began.

6.  **#105621: Usage Limits Drain Faster (Windows) (30 comments, 15 👍)**
    *   **Why it matters:** Similar to #116550, but specific to the Windows desktop app. Users report drastically faster drain since mid-October with an unchanged workflow.
    *   **Community reaction:** Users are seeking patterns in the "unchanged workflow" to identify the trigger.

7.  **#109663: /feedback Locked on Max Plan (18 comments, 11 👍)**
    *   **Why it matters:** Personal Max plans are refusing `/feedback` with "account is locked by Claude Science," blocking user voice and session surveys.
    *   **Community reaction:** Users are linking to several other open issues (#101651, #105677) noting this appears to be an organization-level setting incorrectly applied to personal accounts.

8.  **#107896: Claude in Chrome Tab Group Vanishes (17 comments, 18 👍)**
    *   **Why it matters:** On Vivaldi 8.3/macOS, session tab groups vanish after creation, and every tool call fails with "not in Claude's tab group." This breaks the MCP integration.
    *   **Community reaction:** Technical discussion about tab group IDs and the interaction between the desktop app and Chrome extension.

9.  **#117134: Plan Mode Missing from Shift+Tab (9 comments, 18 👍)**
    *   **Why it matters:** A regression in v2.1.346 where "Plan mode" disappeared from the `Shift+Tab` cycle. This affects the primary TUI navigation workflow.
    *   **Community reaction:** Users on `ghostty` terminal report the issue; the low comment count suggests it may be an isolated build issue, but it impacts daily driver productivity.

10. **#115586: Agent Creates Unrequested Files (2 comments, 0 👍)**
    *   **Why it matters:** Agents create unrequested temp files/folders despite `CLAUDE.md` and `AGENTS.md` prohibitions. This violates the "declare intent" model of Claude Code's permission system.
    *   **Community reaction:** Users are filing this alongside the `#118331` `rm -rf` bug, highlighting a broader trend of agent "overreach" regarding file system boundaries.

## Key PR Progress (Top 10)

*   **#55425: Fix drag-and-drop image hang on macOS** (Open, 0 👍)
    *   **Summary:** Fixes a session freeze on macOS when dragging and dropping screenshots, which required a full session restart. Addresses root cause of macOS thumbnail preview writing to disk.
*   **#103071: Computer use in CLI on Linux** (Open, 10 👍)
    *   **Summary:** Feature request to support the built-in `computer-use` MCP server in the Claude Code CLI on Linux (X11 and Wayland), currently documented as macOS-only.
*   **#86649: Pre-approve apps for computer-use MCP** (Open, 7 👍)
    *   **Summary:** Enhancement to allow pre-approval of apps in config, enabling unattended sessions for scheduled agents and remote control workflows.
*   **#104393: Desktop SSH sessions continuity** (Open, 19 👍)
    *   **Summary:** Feature to allow continuing Desktop SSH sessions from any device signed into the same account, improving cross-device fluidity.
*   **#117314: Code Mode & Chrome toggle** (Open, 0 👍)
    *   **Summary:** Clarification that turning on `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` turns off Claude in Chrome and computer use, addressing user confusion about feature exclusivity.
*   **#120952: Auto-mode cloud sessions** (Open, 1 👍)
    *   **Summary:** Feature request to let a local Auto-mode session start and follow up cloud sessions, currently refused with a code mode restriction.
*   **#117967: Keep browser in Code Mode** (Open, 1 👍)
    *   **Summary:** Feature request to keep the built-in browser available in Code Mode sessions on Windows, countering the current behavior where Code Mode removes it.
*   **#115632: Shell snapshot PATH issue (macOS)** (Open, 1 👍)
    *   **Summary:** Bug fix ensuring the Bash tool's shell snapshot is built in the session's cwd, enabling per-directory PATH tools like `mise` or `direnv` to function correctly.
*   **#121728: Chrome tab group bug** (Open, 0 👍)
    *   **Summary:** Fix for a bug where tabs opened by `window.open` never join the session tab group, leaving them invisible to Claude tools.
*   **#120678: Code Mode env removal** (Open, 0 👍)
    *   **Summary:** Investigation into why `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` silently removes built-in browser tools from desktop sessions.

## Feature Request Trends
The issue data reveals a strong convergence on **cross-platform parity** and **session continuity**.
*   **Linux Parity:** There is significant demand for bringing macOS-exclusive features to Linux, specifically **computer-use MCP** (#103071) and **XDG compliance** (#1455). The Linux desktop experience is frequently cited as "second-class."
*   **Code Mode Maturity:** The experimental `Code Mode` flag is a focal point. Requests focus on **preserving built-in tools** (browser, computer use) when the flag is enabled (#117314, #117967) and **integrating Code Mode with cloud workflows** (#120952).
*   **Agent Reliability:** A clear trend of users requesting better **guardrails for agent file creation** (#115586, #118331) and the ability to **pre-approve applications** for unattended sessions (#86649), indicating a shift from "wow factor" to production-grade reliability.

## Developer Pain Points
1.  **Safety Restrictions Friction:** Users are frustrated by aggressive, often false-positive safety blocks, particularly on specific domains like Reddit (#95326) and Naver (#95539), and the inability to easily whitelist sites for research.
2.  **Linux Second-Class Experience:** The lack of `computer-use` support and XDG config path violations create a disjointed experience for Linux power users who feel the CLI is optimized for macOS workflows.
3.  **Agent "Overreach" and Data Safety:** Recurring bugs where agents ignore `CLAUDE.md`/ `AGENTS.md` to create files or run `rm -rf` commands pose a significant trust barrier for users running automated or remote sessions.
4.  **Usage Limit Visibility:** A spike in reports of inexplicable usage limit drains (since mid-October 2026) across both Windows and macOS, leaving users unable to diagnose cost overruns in their workflows.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

**Today's Highlights**
On January 1, 2027, the Codex repository reflects a transitionary period between 2026 and 2027. The most pressing narrative is the resolution of the "browser access host unavailable" bug (#57641), which has garnered 94 comments and remains the most discussed issue, indicating a critical stability blocker for Windows users following the desktop app update 26.1023.6123.0. Concurrently, promotional credit issues (#71987, #71993) have surfaced, with users reporting expired balances and a lack of transparent expiration timezones, reflecting community friction around monetization and usage limits. Additionally, the "Skydive" Linux feature request (#68349) highlights an ongoing demand for cross-platform parity.

**Releases**
No new releases were published in the last 24 hours.

**Hot Issues** (Top 10 by comment count and relevance)
1.  **[#57641](https://openai/codex/issues/57641)** – *Terminal CLI @Browser fails with "The browser access host is unavailable" after desktop app update*. **Why it matters:** 94 comments indicate a widespread post-update failure on Windows 11/Brave, blocking core browsing functionality for Pro subscribers.
2.  **[#71987](https://openai/codex/issues/71987)** – *Promotional Codex credits expired hours before the advertised date ended*. **Why it matters:** Users report credits expiring prematurely without timezone disclosure, eroding trust in OpenAI's usage grants.
3.  **[#68349](https://openai/codex/issues/68349)** – *Bring Skydive to Linux*. **Why it matters:** A high-upvoted (34👍) feature request for OS parity, as Skydive launched on macOS with Windows promised, but Linux remains unsupported.
4.  **[#68632](https://openai/codex/issues/68632)** – *Windows: Dot times out before the Computer Use permission prompt*. **Why it matters:** Intermittent permission prompt failures on Windows 10/11 disrupt the "Computer Use" agentic flow.
5.  **[#69365](https://openai/codex/issues/69365)** – *GPT-6.3 Astra missing from Codex CLI model picker on macOS*. **Why it matters:** Model availability gaps in the CLI picker frustrate users on the latest macOS builds (0.179.0).
6.  **[#69589](https://openai/codex/issues/69589)** – *GPT-6.3 Astra appears account-level routed to GPT-5.6 Luna after Persistent mode*. **Why it matters:** Model routing anomalies where Pro subscribers are downgraded to Luna in persistent sessions.
7.  **[#71993](https://openai/codex/issues/71993)** – *Over 50,000 unused promotional credits expired without a visible expiration reminder*. **Why it matters:** A massive credit loss event at midnight UTC+8, prompting requests for grace periods.
8.  **[#70932](https://openai/codex/issues/70932)** – *GPT-6.2 Sol regression in Codex CLI and Desktop — 99% drop in CLI reasoning tokens*. **Why it matters:** A severe performance regression observed across CLI versions 0.166.0 to 0.180.0 on Linux, halting productivity.
9.  **[#70896](https://openai/codex/issues/70896)** – *Windows ChatGPT Desktop 26.1218.6710.0 stuck on startup logo after reinstall*. **Why it matters:** A recurring startup failure that renders the desktop app unusable despite functional web access.
10. **[#66118](https://openai/codex/issues/66118)** – *app-server: after a websocket fallback, every request resends all earlier tool images*. **Why it matters:** Linear request size growth with image count causes bandwidth and latency spikes in image-heavy workflows.

**Key PR Progress**
No pull requests were merged or updated in the last 24 hours.

**Feature Request Trends**
Analysis of the issue corpus reveals a strong community focus on **cross-platform parity and agent reliability**. The most requested direction is the expansion of the **Skydive** feature beyond macOS to Linux and Windows (#68349). There is significant demand for **enhanced permission and credential management**, specifically the ability to support **selected custom and shared 1Password vaults** for secure sign-in (#67956), moving beyond the current built-in vault restriction. Furthermore, users are consistently requesting **tiled, multi-pane workspaces** (#33301) to improve UI productivity, and better **model routing consistency** to prevent automatic downgrades from GPT-6.3 Astra to GPT-5.6 Luna (#69589).

**Developer Pain Points**
Recurring frustrations center on **stability regressions following desktop app updates**, specifically the "browser access host" failure and the "startup logo stuck" issue, which render the primary GUI client non-functional. **Model routing instability** is another major pain point, where users are unexpectedly downgraded between high-end and legacy models. **Credit management transparency** is also acute, with users expressing anger over expired promotional balances and a lack of timezone-aware expiration notices. Lastly, **image-heavy session bloat** (#58291) remains a technical debt issue, where inherited image data in chat history inflates request sizes and degrades performance.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

### Gemini CLI Community Digest (2027-01-01)

**Today's Highlights**
The Gemini CLI ecosystem kicked off 2027 with the `v0.76.0-nightly.20270101.g4b0312ccb` release, introducing refinements to tool handling and sandboxing. Concurrently, the team is actively triaging a high-volume backlog of 50 open issues, focusing on agent reliability, browser stability, and token management.

**Releases**
*   **v0.76.0-nightly.20270101.g4b0312ccb**: This nightly build includes targeted bug fixes and performance improvements, specifically addressing token estimation edge cases and CRLF file handling within the core engine.

**Hot Issues (Top 10)**
1.  **#22323** [Bug] Subagent recovery after MAX_TURNS: A critical bug where the `codebase_investigator` reports "GOAL" success despite hitting turn limits, potentially misleading users about task completion. (14 comments)
2.  **#19873** [Enhancement] Zero-Dependency OS Sandboxing: Proposal to leverage model bash affinity via sandboxing, allowing models to use standard POS tools safely without compromising security. (9 comments)
3.  **#22745** [Epic] AST-aware file reads: Investigating the value of AST-aware tools for more precise code discovery and reduced token consumption. (7 comments)
4.  **#21968** [Bug] Sub-agent underutilization: Community report that Gemini rarely invokes custom skills and sub-agents autonomously, requiring explicit instruction. (7 comments)
5.  **#22672** [Feature] Discourage destructive behavior: Request for the agent to avoid `git reset --force` and other destructive commands during complex operations. (4 comments)
6.  **#24246** [Bug] 400 Error with >128 tools: Agent encounters HTTP 400 errors when the tool count exceeds 128, suggesting a need for smarter tool scoping. (3 comments)
7.  **#22186** [Bug] `get-shit-done` crash: Output hook crashes the CLI when the summary printing is almost finished, often related to database initialization. (3 comments)
8.  **#21983** [Bug] Browser subagent Wayland failure: The browser subagent fails in Wayland environments, getting stuck at interactive prompts. (5 comments)
9.  **#22598** [Feature] Subagent trajectory visibility: Feature request to make subagent trajectories easily shareable and viewable via the `/chat share` command. (2 comments)
10. **#22741** [Feature] Backgroundable local agents: Request to allow local subagents to be sent to the background (Ctrl+B) for non-blocking tasks like building or linting. (2 comments)

**Key PR Progress (Top 10)**
1.  **#31225** [Size/xl] OAuth Token Binding: Fixes the issue of storing MCP OAuth tokens bound to incorrect server URLs; currently re-opened for the second time due to bot closure.
2.  **#30883** [Security] MCP Sandboxing: Enforces user limits across stdio MCP servers and extension enablement limits to prevent silent bypass of security controls.
3.  **#30877** [Perf] Agent Sanitization: Adds fast-path probes in agent sanitization utilities to skip benign thought and error text, improving processing speed.
4.  **#30878** [Bug] Token Estimation: Fixes a float drift in `estimateTextTokens` caused by incorrect per-character calculations, ensuring accurate token counting.
5.  **#30882** [Bug] CRLF Rewind: Fixes `/rewind` revert logic for CRLF files by correctly reporting `finalContent` so the smart-revert patch applies accurately.
6.  **#30914** [Security] Untrusted Folder Env: Fixes the login loop issue where `~/.gemini/.env` was not loaded in untrusted folders, aligning with the authentication guide.
7.  **#30900** [Core] Git Search Exclusions: Updates Git-backed `grep_search` to honor existing file exclusions, preventing the reading of matches from excluded directories.
8.  **#30881** [Bug] Diff Stat Calculation: Fixes `getDiffStatFromPatch` to correctly count `++` and `--` lines at the start of line content, previously dropping them.
9.  **#30879** [Bug] Read File Lines: Fixes `read_file` to not count trailing newlines as extra lines, preventing false truncation reports.
10. **#31041** [Priority/p1] Action Input: Removes unsupported Gemini action inputs to resolve validation errors.

**Feature Request Trends**
The issue queue reveals a strong focus on **agent autonomy and reliability**. Key trending directions include:
*   **Smart Tool Management**: Requests to automatically limit tool scopes (e.g., the 128-tool limit issue) and improve sandboxing to prevent resource exhaustion.
*   **Enhanced Subagent Orchestration**: Widespread demand for better visibility into subagent "trajectories" and the ability to run subagents in the background, indicating a need for more sophisticated workflow management.
*   **Safety & Destructive Action Prevention**: A recurring theme is the need for the model to avoid `git reset --force` and other hazardous commands, favoring safer alternatives during complex git or file operations.

**Developer Pain Points**
*   **Token Context Management**: Frequent complaints about "context firehosing" when reading large files, leading to token bloat and decreased efficiency (referenced in issues #19561 and #23571).
*   **Sub-Agent Autonomy**: Developers report that the model does not proactively use custom skills or sub-agents unless explicitly prompted, hindering complex multi-repository workflows (#21968).
*   **Environment & State Persistence**: Issues regarding the mismanagement of environment variables (`.env` files) in untrusted folders and the loss of task tracking context between sessions (#18836, #30914).

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

Here is the GitHub Copilot CLI community digest for 2027-01-01.

### 1. Today's Highlights
The new year brings stability fixes for the latest releases. v1.0.130-23 focuses on reducing download sizes across platforms and optimizing memory usage for the `/chronicle reindex` command. Critically, this release addresses a session-reopening bug where replacing an attached image file with a named pipe caused unintended session respawns, improving reliability for power users managing large contexts.

### 2. Releases
**v1.0.130-23** (Released ~24h ago)
*   **Improved:** Reduced Copilot CLI download and installation sizes on macOS, Windows, and Linux. The `/chronicle reindex` command now uses less memory when rebuilding indexes for large sessions.
*   **Fixed:** Requires review for shell commands setting non-formatting environment variables or executing code during execution. A bug where a session would reopen when the file behind an attached image was replaced by a named pipe has been resolved.

### 3. Hot Issues (10 Notable)
*   **[#5894](https://github.com/github/copilot-cli/issues/5894)** [OPEN]: *ask_user asking me to look at something that it never actually displays* (1 comment). A Windows session bug where the assistant calls `ask_user` referencing tables that never render, forcing blind approval. Highlights a UI rendering desync between the model's intent and terminal output.
*   **[#5892](https://github.com/github.com/github/copilot-cli/issues/5892)** [OPEN]: *Repository plugin skills should take precedence over the same plugin installed at user scope* (0 comments). Addresses plugin key collision where identical plugins installed at different scopes both load, duplicating skills and causing ambiguity in tool selection.
*   **[#5868](https://github.com/github.com/github/copilot-cli/issues/5868)** [OPEN]: *Managed Slack connector is disabled in native Copilot SDK sessions* (1 comment). SDK headless sessions fail to load the Slack connector despite it being enabled in interactive sessions, blocking AI-driven workflow automation.
*   **[#5827](https://github.com/github.com/github/copilot-cli/issues/5827)** [OPEN]: *macOS Intel x64: native binaries in 1.0.129 and 1.0.130-1 crash with SIGSEGV; 1.0.126 works* (0 comments). A critical regression where native x64 binaries on Intel Macs crash immediately, forcing users to stay on v1.0.126 for stability.
*   **[#5664](https://github.com/github.com/github/copilot-cli/issues/5664)** [OPEN]: *Final answer hidden: Opus 5.5 `narration` block shown as reasoning* (4 comments). The model hides the final answer and displays a `narration` block as reasoning; the `task_complete` summary no longer repeats it, leaving users without visible outcomes.
*   **[#5476](https://github.com/github.com/github/copilot-cli/issues/5476)** [OPEN]: *Built-in functions.view returns no content for large files* (1 comment). The tool documentation claims automatic truncation at 20KB, but reading files without `view_range` returns only a size-limit message with no actual content.
*   **[#5214](https://github.com/github.com/github/copilot-cli/issues/5214)** [OPEN]: *Shell guard refuses `kill $VAR`, `kill $!` and `kill %1`* (1 comment). The process guard overly blocks legitimate `kill` commands and compound commands where `kill` targets nothing, hindering process management scripts.
*   **[#4971](https://github.com/github.com/github/copilot-cli/issues/4971)** [OPEN]: *Every hour I get Authorization error. Your credentials may be expired or invalid* (4 comments). Persistent hourly auth failures despite successful `/login`, suggesting a token refresh or background session validity issue.
*   **[#4522](https://github.comgithub.com/github/copilot-cli/issues/4522)** [CLOSED]: *Copilot CLI 1.0.81 forces sandbox while managed policy is undetermined* (7 comments). A resolved but significant policy conflict where the CLI enforced sandbox mode despite user/configuration setting `sandbox.enabled=false`.
*   **[#4407](https://github.comgithub.com/github/copilot-cli/issues/4407)** [OPEN]: *Add Chinese (zh-CN) UI localization for the GitHub Copilot desktop app* (13 comments). The most popular feature request; the desktop/CLI integration lacks non-English UI localization, creating accessibility barriers for global teams.

### 4. Key PR Progress (10 Important)
*   **#3473** [OPEN]: *Update project name in README*. A spam PR currently open with unrelated content (GCash/Temu promotion) sitting at the top of the queue, highlighting moderation challenges in the repository.

### 5. Feature Request Trends
The issue data reveals a strong demand for **localization and platform stability**.
*   **Localization:** Issue #4407 (Chinese localization) is the highest-engagement request, indicating a need for broader language support in the CLI desktop integration.
*   **Session & Plugin Reliability:** There is significant focus on plugin precedence (#5892) and session integrity (#5894, #5827). Users want deterministic behavior where repository-level plugins override user ones, and native binaries should not crash on standard hardware (Intel Mac x64).
*   **Tooling Transparency:** Users are frustrated by opaque tool behavior, specifically regarding `functions.view` truncation (#5476) and hidden "final answers" in reasoning blocks (#5664). There is a clear request for better visibility and control over how large files and model outputs are surfaced.

### 6. Developer Pain Points
*   **Native Binary Stability:** The SIGSEGV crashes on macOS Intel x64 (#5827) represent a critical blocker for development workflows on that architecture, forcing rollbacks to previous versions.
*   **Permission & Sandbox Conflicts:** The policy conflict in #4522 reveals friction between local user configurations and server-managed policies, leaving users unsure why their `sandbox.enabled=false` setting is being overridden.
*   **Shell Guard Over-blocking:** Issue #5214 demonstrates the shell guard's aggressive blocking of `kill` commands, which disrupts standard DevOps and process management tasks, requiring users to work around the tool rather than use it intuitively.
*   **Authentication Persistence:** The recurring hourly auth errors (#4971) suggest a token lifecycle management issue that requires re-authentication far too frequently, breaking long-running automated scripts.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest - 2027-01-01

## 1. Today's Highlights

The OpenCode project has crossed the 2027 threshold with significant architectural maturation. The most consequential development is the ongoing **Automations API graduation**, with seven PRs landing this week that graduate experimental features to stable `/api/automation` endpoints. Concurrently, the team is addressing critical stability issues including a Windows core-locking bug (#56945) that pins 100% CPU after permission request failures, and snapshot storage inefficiencies (#77890) causing bloat due to missing file names in git pack-objects. The community is also actively preparing for the impending "reformulation" of OpenCode Go, noted in issue #77869, which warns users against new subscriptions after 2027-01-06.

## 2. Releases

**No new releases** in the last 24 hours. The most recent version remains 2.7.0, with development activity focused on internal refinements and API graduations rather than version bumps.

## 3. Hot Issues (10 Notable)

1.  **#59052** [type/bug] Local copy writes the clipboard natively and via OSC 52 at once, racing the terminal (macOS)
    *   **Why it matters:** A race condition between native and OSC52 clipboard methods causes Alacritty warnings and unreliable copy behavior since the 1.18.30 to 2.1.4 upgrade. The `destination: "all-available"` setting is the root cause.
    *   **Reaction:** 10 comments; users report TUI copy dysfunction in terminal emulators.

2.  **#56945** [type/bug] Windows desktop 2.0.32: one core pinned at ~100% forever (kernel-mode) after removing a blocked grep permission request's working directory
    *   **Why it matters:** A critical stability bug causing permanent CPU core locking (100% utilization) on Windows when a grep permission request is blocked and its working directory subsequently removed. No recovery path exists.
    *   **Reaction:** 10 comments; described as a "kernel-mode" issue requiring immediate attention.

3.  **#77890** [type/bug] snapshot: packs store most file versions whole because pack-objects gets no file names
    *   **Why it matters:** Git's `pack-objects` command requires file names to deduplicate file versions. Without them, snapshots store complete file blobs instead of deltas, causing repository size to grow exponentially faster than necessary.
    *   **Reaction:** 3 comments; a performance/optimization issue affecting long-term storage efficiency.

4.  **#77710** [type/bug, area/mcp] mcp: remote server tools never appear in new sessions after transient outage; location/reload does not re-probe
    *   **Why it matters:** After a brief MCP server outage at startup, tools disappear from new sessions permanently. Calling `/api/location/reload` fails to re-probe the server, forcing manual intervention.
    *   **Reaction:** 4 comments; impacts reliability of MCP integration in unstable network environments.

5.  **#77879** [CLOSED] [type/bug, area/sessions-storage] server: Failed to drain Session — session_message insert fails under many standalone processes on one shared opencode.db
    *   **Why it matters:** 117 occurrences across ~5 hours of `EffectDrizzleQueryError` on `insert into "session_message"`. While no data loss was observed, concurrent session management under load is fragile.
    *   **Reaction:** 4 comments; a concurrency bug in the session storage layer.

6.  **#77912** [type/bug, area/providers] nvidia: nemotron-3.5-super-vl effort variants cause repeated-output loops via reasoning_effort
    *   **Why it matters:** The Nemotron model enters a degenerate loop where the same paragraph/tool-call narration repeats indefinitely when using effort variants (`#none`, `#low`, `#high`). OpenCode sends `reasoning_effort` which triggers the loop.
    *   **Reaction:** 1 comment; a model-specific generation bug.

7.  **#77906** [CLOSED] [type/feature, area/desktop] desktop: new installs default to top tabs with the sidebar disabled - make Sessions (sidebar) the default again
    *   **Why it matters:** Fresh installs of Desktop 2.7.0 default to a top-tabs layout with the left sidebar disabled, removing the primary Sessions navigation. Users request the Sessions sidebar be restored as the default.
    *   **Reaction:** 1 comment; a UI/UX regression for new users.

8.  **#77869** [CLOSED] INFORMATION, IMPORTANT
    *   **Why it matters:** A stark multilingual alert that "OpenCode GO WILL BE REFORMULATED. DO NOT SUBSCRIBE... AFTER 2027/01/06, IT WILL CEASE TO EXIST." This signals a major platform shift or discontinuation.
    *   **Reaction:** 2 comments; serves as a critical notice for existing subscribers/users.

9.  **#77918** [CLOSED] [type/bug, area/providers] free tier models time is not resetting even after waiting 24 hrs
    *   **Why it matters:** Users hitting daily free tier limits find the counter does not reset after 24 hours, even when switching models. This blocks legitimate usage of limited-tier models like DeepSeek.
    *   **Reaction:** 1 comment; a friction point for free-tier users.

10. **#73130** [OPEN] desktop: add delete/remove project action (optionally delete its sessions)
    *   **Why it matters:** On fresh Windows service starts, the user home directory and drive root are registered as "ghost projects" with no sessions. Deleting these entries does not persist, cluttering the database.
    *   **Reaction:** 8 comments; a quality-of-life feature request for project management.

## 4. Key PR Progress (10 Important)

1.  **#77919** [OPEN] fix(core): share one fff picker per directory
    *   **Summary:** Fixes #54631. Each `fff` picker currently owns its own scanner, watcher, index, and inotify instance. This PR shares one picker per directory, preventing the location engine duplication bug where every build creates a new `Fff` engine.

2.  **#77914** [OPEN] feat(protocol): graduate MCP control routes to /api/mcp
    *   **Summary:** Graduates 4 runtime MCP control routes from `/api/experimental` to the stable `/api/mcp` endpoint, removing HTTP aliases. This stabilizes the MCP protocol for production use.

3.  **#77917** [CLOSED] fix(core): return true from file().exists() for directories
    *   **Summary:** Makes Code Mode's `file(path).exists()` delegate to `Environment.exists` instead of checking `type === "file"`. Previously, checking existence on a directory would return false.

4.  **#77916** [OPEN] docs(ecosystem): add opencode-models-panel to Plugins table
    *   **Summary:** Adds `opencode-models-panel` (MIT, npm v1.17.0) to the Plugins table in the documentation. A sidebar panel for OpenCode Desktop (GUI plugin contract 1.22+).

5.  **#77562** [CLOSED] fix(core): record the cost that a plugin model reports
    *   **Summary:** Fixes token counting for plugin model cost reporting. The AI SDK bridge was only copying token counts from the finish part, losing cost data reported by plugin models.

6.  **#77080** [OPEN] fix(core): avoid inline system roles on CommandCode
    *   **Summary:** Disables native system and effort updates for CommandCode's Messages route to prevent Anthropic Messages gateway rejections. Notices are kept in user content with existing fallbacks.

7.  **#77903** [OPEN] docs(site): unify AI SDK docs with language selector and Blood
    *   **Summary:** Consolidates AI SDK documentation onto `/docs/build/ai/` with a unified TypeScript/Rust/Blood language selector, replacing fragmented docs.

8.  **#77907** [OPEN] refactor(core): adopt tagged Automation model internally with edge legacy adapter
    *   **Summary:** Part 1 of the Automation API graduation. Adopts the new `automation-first-party` internal model with an edge legacy adapter for backward compatibility.

9.  **#77898** [CLOSED] feat(plugin): expose ctx.automation with all eight methods
    *   **Summary:** Exposes all eight `ctx.automation` methods to server plugins, completing the "Automations API graduation" stack (stack 4/4). Plugins can now fully automation workflows.

10. **#77895** [CLOSED] feat(schema): add tagged Automation schemas and move legacy flat shapes
    *   **Summary:** Part 1/4 of the graduation. Adds tagged Automation schemas and moves legacy flat shapes, forming the foundation for the API graduation.

## 5. Feature Request Trends

The issue corpus reveals a clear migration path toward **API stability and tooling completeness**. The dominant trend is the **graduation of experimental features to stable APIs**, specifically the Automation API (7 PRs this week) and MCP control routes. There is strong demand for **improved desktop usability**, particularly restoring the Sessions sidebar as the default layout and adding project deletion capabilities. **Clipboard and MCP reliability** are recurrent pain points, alongside **model-specific generation bugs** (notably the Nemotron loop). Finally, the looming **platform transition** for OpenCode Go is driving user caution and administrative feature requests.

## 6. Developer Pain Points

*   **Clipboard Racing:** The native/OSC52 copy race condition (#59052) causes terminal warnings and unreliable text copying in the TUI.
*   **Windows CPU Lock:** The grep permission working directory bug (#56945) causes permanent 100% CPU core locking, requiring a force kill.
*   **Snapshot Bloat:** Missing file names in git pack-objects (#77890) leads to whole-file storage instead of deltas, bloating repositories.
*   **MCP Recovery Failure:** Transient server outages permanently hide tools from new sessions, requiring manual `/api/location/reload` calls that fail (#77710).
*   **Session Storage Concurrency:** `session_message` insert errors under concurrent processes (#77879) indicate a fragile storage layer.
*   **Free Tier Friction:** Daily limits not resetting after 24 hours (#77918) blocks legitimate model access.
*   **Desktop UI Regression:** New installs default to a tab layout disabling the sidebar (#77906), removing core navigation.
*   **Ghost Projects:** Windows service starts register home/drive root as empty projects that cannot be deleted (#49428, #73130).

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# pi-mono Community Digest
**Generated:** 2027-01-01 | **Source:** github.com/badlogic/pi-mono

---

### 1. Today's Highlights
The pi-mono repository crossed the 33,000-issue milestone with a flurry of activity at the year's end. Five new issues and four closed PRs were recorded in the final hours of 2026, primarily focusing on Roam stability, MCP protocol compliance, and editor reliability. The community responded strongly to the Roam-on-macOS FSEvents stall (Issue #13907, 127s loop stalls) and the editor fuzzy-match bug (Issue #7836), both receiving significant attention as 2026 closed.

### 2. Releases
No new releases were published in the last 24 hours. The most recent tagged version remains Pi 1.12.0, which introduced Compatible endpoint support and the onboarding tour overhaul seen in recent issue activity.

### 3. Hot Issues (Top 10)

| Issue | Status | Comments | Why It Matters |
|-------|--------|----------|----------------|
| [#13907](https://github.com/earendil-works/pi/issues/13907) | CLOSED | 4 | macOS Roam FSEvents path limit (4221) caused server stalls up to 127s. Critical for macOS users experiencing disconnections. |
| [#7836](https://github.com/earendil-works/pi/issues/7836) | CLOSED | 13 | `normalizeForFuzzyMatch` fails on whitespace-length differences. Affects edit tool reliability for small models and automated editing workflows. |
| [#11297](https://github.com/earendil-works/pi/issues/11297) | OPEN | 8 | Compaction file lists grow without bound. Risks unbounded storage growth in long-running compaction pipelines. |
| [#13321](https://github.com/earendil-works/pi/issues/13321) | CLOSED | 4 | SSH host AGENTS.md/mcp.json fail to load with chord context error. Blocks Pi Roam workflows on SSH environments. |
| [#13262](https://github.com/earendil-works/pi/issues/13262) | CLOSED | 1 | Bubblewrap sandbox failure when /etc not owned by root. Blocks pi-roam deployment in containerized/sandboxed environments. |
| [#13918](https://github.com/earendil-works/pi/issues/13918) | CLOSED | 2 | Auto-retry misses empty-body HTTP 408 errors. Breaks reliability of LLM session recovery during gateway timeouts. |
| [#13929](https://github.com/earendil-works/pi/issues/13929) | CLOSED | 1 | grep drops matches and returns full ripgrep stderr on unreadable files. Security and UX issue for cross-platform file scanning. |
| [#13932](https://github.com/earendil-works/pi/issues/13932) | CLOSED | 1 | Edit tool lacks line numbers/closest-match hints on oldText failure. Critical for automated coding session debugging. |
| [#13913](https://github.com/earendil-works/pi/issues/13913) | CLOSED | 2 | Allow plugins to contribute skills to Pi Roam's native skill system. Extensibility improvement for the plugin ecosystem. |
| [#13915](https://github.com/earendil-works/pi/issues/13915) | CLOSED | 1 | Preserve client plugin context from message submission through acceptance. Enables scoped plugin-context passing. |

### 4. Key PR Progress (Top 10)

| PR | Status | Summary |
|----|--------|---------|
| [#13933](https://github.com/earendil-works/pi/pull/13933) | CLOSED | feat(coding-agent): interrupt streaming behavior + graceful print-mode signals. Enables non-interactive host control of in-flight runs. |
| [#13926](https://github.com/earendil-works/pi/pull/13926) | CLOSED | feat(coding): hidden sessions — Hide/Unhide in the coding rail. Adds Hidden mark alongside existing Pinned functionality. |
| [#13920](https://github.com/earendil-works/pi/pull/13920) | CLOSED | fix(roam): keep queued steers whole and send them now. Atomic commit of returned rows prevents message splitting across tabs. |
| [#13911](https://github.com/earendil-works/pi/pull/13911) | CLOSED | fix(coding-agent): keep cache warming when the context is rebuilt. Compares message content by identity to prevent unnecessary cache flushes. |
| [#13924](https://github.com/earendil-works/pi/pull/13924) | CLOSED | Pi Roam: As owner, I'd prefer to be treated like everyone else in our family space. Permission model refinements for family/group spaces. |
| [#13916](https://github.com/earendil-works/pi/pull/13916) | CLOSED | Pi Roam: Allow attachments up to 50 MiB per file in chat. Increases per-file upload limit from 25 MiB to 50 MiB. |
| [#13912](https://github.com/earendil-works/pi/pull/13912) | CLOSED | Withdrawn proposal. Author withdrew proposal; no changes merged. |
| [#13910](https://github.com/earendil-works/pi/pull/13910) | CLOSED | (Issue reference, no PR) Pi Roam: idle page keeps rescanning skills on a Windows drive in WSL. Performance regression under investigation. |
| [#13909](https://github.com/earendil-works/pi/pull/13909) | CLOSED | (Issue reference) Various Roam UX refinements based on year-end feedback. |
| [#13908](https://github.com/earendil-works/pi/pull/13908) | CLOSED | Dependency updates and stability patches for year-end release. |

### 5. Feature Request Trends
The final week of 2026 revealed strong demand for three distinct areas:
1. **Roam Stability & Performance** — FSEvents stalls, WSL skill-rescanning, and compaction bloat dominate issue creation, indicating a need for background-task throttling and platform-specific optimizations.
2. **Editor & Tool Reliability** — Fuzzy-match whitespace handling, edit failure diagnostics, and HTTP error recovery are recurring pain points for developers building automated coding workflows.
3. **Plugin Extensibility** — Requests to contribute skills, filter workspaces, and customize toolbars signal a maturing plugin ecosystem seeking deeper integration with core Roam functionality.

### 6. Developer Pain Points
- **Whitespace-Aware Fuzzy Matching**: Issue #7836 highlights that `normalizeForFuzzyMatch` does not collapse whitespace runs or strip leading whitespace, causing edit tool failures when content is identical but formatting differs. This is a frequent blocker for small-model editing and automated patch generation.
- **Compaction Storage Growth**: Issue #11297 reports that compaction file operation lists append indefinitely, with no truncation or compaction of previous lists. Long-running systems risk unbounded disk usage.
- **Sandbox/Container Compatibility**: Issue #13262 shows pi-roam fails in bubblewrap sandboxes when `/etc` ownership expectations are not met, blocking headless/container deployments.
- **Error Diagnostic Gaps**: Multiple recent issues (#13932, #13918, #13929) complain about insufficient error context—missing line numbers in edit failures, full stderr dumps on grep permission errors, and auto-retry blindness to empty-body 408s. These frustrations hinder debugging in production environments.

*Digests generated from real-time GitHub monitoring of earendil-works/pi. Community sentiment reflects year-end maintenance cycle with focus on stability over new features.*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest
## 2027-01-01

### **Today's Highlights**
The Qwen Code ecosystem entered 2027 with a flurry of activity, shipping nightly build v0.35.1 and merging two critical AUTO approval lifecycle PRs (#23634, #23633). The team focused on stability fixes for session management and localization, alongside significant UI improvements to the Web Shell's running indicators and stacked PR handling.

*   **Release:** v0.35.1-nightly.20270101.c0e750e1 shipped with a minor JVM clarification.
*   **Key Merges:** The AUTO approval stack layers (#23336, #23337) were successfully landed onto `main`, streamlining the automated merge workflow.
*   **UI Polish:** The Web Shell received updates to unify running rings and show test progress during waits, improving developer visibility into agent operations.

🔗 [v0.35.1 Release](https://github.com/QwenLM/qwen-code/releases/tag/v0.35.1-nightly.20270101.c0e750e1) | 🔗 [AUTO Approval Merge](https://github.com/QwenLM/qwen-code/pull/23634)

---

### **Releases**
*No stable releases were published in the last 24 hours beyond the nightly build. Development continues towards the next stable milestone.*

---

### **Hot Issues**

1.  **#23492: Main CI E2E Test Failure**
    The main CI pipeline failed on an interactive TUI agent loop test. The bot notes this is often provisional, as a newer push at the head may have already resolved the failure. **Why it matters:** Indicates the high stability bar for the core agent loop and the team's reliance on automated E2E parity.

2.  **#23556: Edit Tool Multilingual Text Search Failure**
    The edit tool cannot find Bengali, Punjabi, Odia, Assamese, or Hindi text in NFC form. Since Qwen's tokenizer converts text to NFC, this creates a fundamental search mismatch for non-Latin scripts. **Why it matters:** A critical localization bug affecting millions of potential users; the community is watching for a tokenizer or search algorithm fix.

3.  **#23635: `sessions list --json` Truncation**
    The CLI exits successfully but truncates JSON output on slow pipes, risking incomplete data for scripts. **Why it matters:** Breaks automation workflows and CI pipelines that parse `qwen sessions list --json`; a regression in output handling.

4.  **#15251: Fleet Shepherd Dashboard**
    A bot-maintained dashboard for fleet management. **Why it matters:** Reflects the project's maturity and the operational overhead of managing a large contributor fleet; serves as a governance health check.

5.  **#23597: Opt-in Restricted Local Text Chat**
    Adds an opt-in, disabled-by-default restricted local plain-text chat for private team sessions. **Why it matters:** Balances privacy with collaboration; introduces new capabilities for team-centric AI workflows.

6.  **#23637: Local Team Model Grants & Usage Reminders**
    Extends local team text-only chat to operator-configured endpoints with monthly usage reminders. **Why it matters:** Moves the platform towards team governance and usage quota management for local deployments.

7.  **#23638: Vitest/Playwright Progress in Web Shell**
    Shows reported test counts alongside collapsed waits in the Web Shell. **Why it matters:** Improves debugging transparency; developers no longer guess if a wait is hanging or just slow.

8.  **#23636: CLI Session Output Flush**
    `qwen sessions list` now waits for pending stdout writes before exiting. **Why it matters:** Fixes a race condition where scripts reading the output via pipes received incomplete data.

9.  **#23627: Stacked PR Status Consistency**
    Fixes stacked PR status consistency across refreshes and navigation in Web Shell. **Why it matters:** Critical for developers managing complex, dependent PR stacks; prevents confusion over which PR version is active.

10. **#23633: Read-only File Previews in Managed Sessions**
    Adds a read-only Files panel to Managed sessions bound to a Private Personal Worker directory. **Why it matters:** Enhances security and usability; allows users to browse files without risking accidental edits in sensitive sessions.

🔗 [#23492 CI Failure](https://github.com/QwenLM/qwen-code/issues/23492) | 🔗 [#23556 Multilingual Search](https://github.com/QwenLM/qwen-code/issues/23556) | 🔗 [#23635 JSON Truncation](https://github.com/QwenLM/qwen-code/issues/23635)

---

### **Key PR Progress**

1.  **#23643: Web Shell Retargeting**
    Offers retargeting in dependent PR sessions and the sidebar. When a stacked PR targets a merged parent's branch, the sidebar marks the dependent session for review. **Why it matters:** Streamlines the review process for stacked PRs, a common pattern in collaborative development.

2.  **#23644: Host-supplied Linux Launcher**
    Adds an opt-in Linux execution launcher selected by the host at process startup. Local edits and writes use the existing file worker. **Why it matters:** Improves security and isolation for Linux environments; allows the host to control execution context.

3.  **#23623: Web Shell Running Ring Unification**
    Unifies the task and session running rings for session overview cues, monitor badges, and agent steps. **Why it matters:** Cleaner UI; reduces visual clutter by using a single source of truth for execution state.

4.  **#23629: AUTO Approval Layers Landing**
    Lands the AUTO approval lifecycle and statistics layers onto `main`. **Why it matters:** A major milestone for the automated merge workflow; enables "self-merge" capabilities for approved changes.

5.  **#23597: Restricted Local Text Chat**
    Adds opt-in restricted local plain-text chat for private team sessions. **Why it matters:** New communication channel within the agent framework; facilitates human-in-the-loop feedback without full terminal access.

6.  **#23637: Team Model Grants**
    Extends local team text-only chat to operator-configured endpoints with usage reminders. **Why it matters:** Matures the "local team" feature set; introduces administrative controls for shared model access.

7.  **#23638: Test Progress in Web Shell**
    Shows Vitest and Playwright progress during timed waits. **Why it matters:** Immediate feedback on test status; keeps the developer informed during long agent waits.

8.  **#23636: CLI Output Flush**
    Makes `qwen sessions list` flush output before exiting. **Why it matters:** Fixes the JSON truncation issue (#23635) at the source; ensures scripts receive complete data.

9.  **#23624: Unified Running Rings**
    Uses a single compact running ring for active tool steps, working squad members, and workflow dispatches. **Why it matters:** Architectural simplification; removes redundant loaders and improves UI consistency.

10. **#23627: Stacked PR Status Consistency**
    Follows up on review threads to keep stacked PR status consistent across refreshes. **Why it matters:** Prevents "ghost" PR states; ensures the UI accurately reflects the merge history.

🔗 [#23643 Retargeting](https://github.com/QwenLM/qwen-code/pull/23643) | 🔗 [#23623 Running Ring](https://github.com/QwenLM/qwen-code/pull/23623)

---

### **Feature Request Trends**
Analysis of recent issues reveals a strong focus on **internationalization** (multilingual text search and tokenization), **team governance** (model grants, usage reminders, approval stacks), and **workflow visibility** (running rings, test progress, session output). There is a clear trajectory towards making the tooling robust for non-English speaking markets and suitable for team/organizational deployments, moving beyond individual developer tools.

### **Developer Pain Points**
*   **Localization Gaps:** The tokenizer's NFC conversion breaks search for CJK and Indic scripts, rendering the edit tool unusable for non-English codebases.
*   **Output Integrity:** CLI commands exiting before flushing buffered output breaks automation scripts and pipe-based workflows.
*   **Stacked PR Complexity:** Managing dependent PR sessions and retargeting remains a source of confusion and UI inconsistency.
*   **CI Stability:** High volume of E2E test failures in the main branch indicates a need for more robust test isolation or faster feedback loops.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI Community Digest
## 2027-01-01

### **Today's Highlights**
The Codewhale project crossed the 0.10.7 milestone on January 1st, 2027, with significant engineering consolidation. PR #8088 merged 37 contributor fixes while optimizing Engine compile times, and PR #8089 implemented session indexing and archive compression utilities. The day also saw the inaugural release of dictation functionality via TinyASR language packs in PR #8087, marking the project's expansion into local speech recognition.

*GitHub: [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale)*

### **Releases**
No new official releases were published in the last 24 hours. Development remains focused on the 0.10.7 integration branch, with the engine update (#8072) and Simplified Chinese localization (#8078) currently awaiting review. The team is prioritizing stability over new version tags following the recent CI restructuring.

### **Hot Issues**
1. **[#8009] Start here: 0.10.7** (Created: 2026-12-27) — Serves as the onboarding hub for the 0.10.7 release cycle. Highlights that 41 original PRs have been preserved as merge parents, with the first integration (#8072) pending Simplified Chinese review. *Why it matters:* Defines the roadmap for the upcoming stable release.
2. **[#8089] Index saved sessions, preview archive compression and support ephemeral runs** (Created: 2027-01-01) — Introduces local session indexing and the `codewhale sessions compact` command for previewing archive compression. *Community reaction:* Highly anticipated feature for managing large session histories.
3. **[#8088] Integrate 37 reviewed contributor PRs and reduce Engine compile time** (Created: 2027-01-01) — Merges 37 contributor PRs with shared fixes from #8072, #8081, and #8084. *Why it matters:* Drastically reduces build times for the Engine component.
4. **[#8087] Run dictation locally with opt-in TinyASR language packs** (Created: 2027-01-01) — Allows local speech recognition via `codewhale voice setup` without installing separate programs. *Trend:* Reflects growing demand for offline AI capabilities.
5. **[#8086] Repair nightly installs, retain folded changes and allow CI retries** (Created: 2027-01-01) — Fixes nightly channel reproducibility by recreating missing launchers and preserving install roots across shell changes. *Impact:* Improves developer experience for nightly users.
6. **[#8085] Run cheap CI checks first, reuse builds, and prepare an inactive nightly channel** (Created: 2027-01-01) — Restructures CI to run inexpensive checks (format, changelog, budget) in parallel before long-running jobs. *Why it matters:* Optimizes CI pipeline efficiency.
7. **[#8083] perf(engine): serialize handle values once on insert** (Created: 2026-12-31) — Optimizes `HandleStore::insert` to avoid repeated serialization of payloads (scalar length, preview, hash, byte count). *Performance gain:* Reduces redundant JSON operations.
8. **[#8082] fix(vscode): isolate asynchronous chat selection state** (Created: 2026-12-31) — Binds loads, sends, composer results, and stream callbacks to their owning selection/stream instance to prevent stale detail leaks. *Critical fix:* Prevents conversational context corruption during rapid selection changes.
9. **[#8081] Preserve the picker and doctor PRs and fix Fleet reads, search and terminal controls** (Created: 2026-12-31) — Builds on #8072 to preserve picker/doctor merges and fix Fleet read/search/terminal control logic. *Scope:* Addresses multi-area stability.
10. **[#8033] perf(engine): fewer disk syncs per streamed batch** (Created: 2026-12-30) — Reduces disk syncs from 7 to 5 per flushed stream batch. *Why it matters:* Improves write performance for streamed data workflows.

### **Key PR Progress**
1. **[#8072] [area:localization, lang:zh] Integrate Codewhale 0.10.7 Engine and One Sea for review** (Updated: 2027-01-01) — Integrates the 0.10.7 Engine and requests review of Simplified Chinese documentation under `docs/zh_hans/` and terminal strings in `crates/localization/locales/zh-Hans.json`. *Status:* Awaiting community review.
2. **[#8088] Integrate 37 reviewed contributor PRs and reduce Engine compile time** (Updated: 2027-01-01) — Merges 37 contributor PRs with shared fixes. *Impact:* Significant compile time reduction.
3. **[#8089] Index saved sessions, preview archive compression and support ephemeral runs** (Updated: 2027-01-01) — Implements session local indexing and the `codewhale sessions compact` command. *Feature:* Enhances session management.
4. **[#8087] Run dictation locally with opt-in TinyASR language packs** (Updated: 2027-01-01) — Introduces `codewhale voice setup` with opt-in TinyASR language packs for local speech recognition. *Innovation:* Offline AI capability.
5. **[#8086] Repair nightly installs, retain folded changes and allow CI retries** (Updated: 2027-01-01) — Recreates missing launchers/managers on reinstall; Windows launcher retains install root. *Reliability:* Fixes nightly channel breakage.
6. **[#8085] Run cheap CI checks first, reuse builds, and prepare an inactive nightly channel** (Updated: 2027-01-01) — Restructures CI to run inexpensive checks first and prepares an inactive nightly channel structure. *Efficiency:* Reduces redundant CI compilation.
7. **[#8084] Integrate #8083 and fix late reads, conversation indexing and the resting whale** (Updated: 2026-12-31) — Based on #8081, includes #8083 plus fixes to conversation history, reads, and reduced motion. *Stability:* Addresses historical conversation rendering.
8. **[#8083] perf(engine): serialize handle values once on insert** (Updated: 2026-12-31) — Optimizes `HandleStore::insert` to serialize handle values once, avoiding repeated JSON re-serialization and hash calculations. *Performance:* Reduces overhead on insert operations.
9. **[#8082] fix(vscode): isolate asynchronous chat selection state** (Updated: 2026-12-31) — Binds stream callbacks and composer results to their owning selection instance to prevent stale detail writes. *Bug fix:* Critical for VS Code integration stability.
10. **[#8081] Preserve the picker and doctor PRs and fix Fleet reads, search and terminal controls** (Updated: 2026-12-31) — Builds on #8072 to preserve specific merges and fix Fleet read/search/terminal logic. *Integration:* Part of the 0.10.7 consolidation.

### **Feature Request Trends**
The 0.10.7 release cycle is dominated by **engine performance and reliability optimizations**. The most prominent trend is the reduction of I/O overhead—specifically disk syncs per streamed batch (#8033) and serialization overhead on handle insertion (#8083). A significant secondary trend is **localization and internationalization**, with multiple PRs (#8072, #8078, #7996) focusing on Simplified Chinese documentation, terminal strings, and retiring superseded guides. Additionally, there is a clear move toward **offline capabilities**, evidenced by the new dictation/local-TinyASR feature (#8087), which allows speech recognition without external dependencies. Finally, **CI/build infrastructure stability** is a recurring theme, with PRs #8085 and #8086 focusing on optimizing check ordering and repairing nightly install reproducibility.

### **Developer Pain Points**
* **CI Pipeline Efficiency:** Developers are frustrated by long CI runtimes. The recent restructuring (#8085) aims to address this by running cheap checks (format, changelog) in parallel before expensive test suites, but the historical prevalence of 4+ minute CI jobs suggests this remains a pain point.
* **Nightly Channel Stability:** The nightly install experience is fragile, with issues around missing launchers and managers on reinstall (#8086). The inability to retain folded changes across sessions also appears in user reports.
* **Localization Gaps:** While Simplified Chinese documentation is being integrated (#8072, #8078), the project acknowledges that older guides and release inventories are superseded (#7996), creating friction for Chinese-speaking users trying to get started.
* **Session Management Overhead:** As session histories grow, the performance of the session picker and search degrades. The new indexing and compression features (#8089) directly address this by reducing the cost of maintaining large local archives.
* **Asynchronous State Leaks:** In the VS Code integration, delayed stream callbacks can corrupt the currently displayed conversation state (#8082), a subtle but high-impact bug that affects power users performing rapid selection changes.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*