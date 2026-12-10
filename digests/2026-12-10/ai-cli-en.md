# AI CLI Tools Community Digest 2026-12-10

> Generated: 2026-12-10 14:06 UTC | Tools covered: 10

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

### 1. Ecosystem Overview
The 2026-12-10 community digest reveals a mature but heterogeneous AI CLI tools landscape. The ecosystem is dominated by established players (Claude Code, OpenAI Codex) undergoing active stabilization phases, alongside newer entrants (Gemini CLI, Qwen Code) iterating rapidly on infrastructure and developer experience. A clear dichotomy exists between "feature-rich" frameworks focusing on agent orchestration and "lean" CLIs emphasizing terminal integration and workflow stability. Security, cross-platform compatibility, and session management are the primary vectors of community concern across all tools.

### 2. Activity Comparison
| Tool | Issues (Top 10) | PRs Merged | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 | 10 | v2.1.341 released (Stability regressions noted) |
| **OpenAI Codex** | 10 | 20 | Alpha iterations (v0.177.0 series) active |
| **Gemini CLI** | 10 | 10 | Nightly `v0.75.0-nightly.20261210` shipped |
| **GitHub Copilot CLI** | 10 | 0 | v1.0.125-1 & v1.0.125-0 released |
| **OpenCode** | 10 | 20 | v2.5.1 & `cli-rs-v0.1.0-preview.5` released |
| **Pi** | 10 | 10 | v1.9.0 released (Google AI Ultra support) |
| **Qwen Code** | 10 | 10 | v0.29.8 & nightly released |
| **Kimi Code** | 0 | 0 | No activity |
| **DeepSeek TUI** | 0 | 0 | No activity |
| **Grok Build** | 0 | 0 | No activity |

### 3. Shared Feature Directions
*   **Session & Workflow Persistence:** A dominant trend across Claude Code, Pi, and Qwen Code. Communities demand stable unattended agents, durable session management (Pi #11026), and reduced cold-reload latency (Qwen Code #19755). OpenAI Codex also highlights this via issues regarding account capacity and remote reconnection.
*   **Cross-Platform Infrastructure Fixes:** WSL/WSLg image pasting (Claude Code, Gemini CLI), Windows Terminal resize stability (Claude Code, OpenCode), and macOS shell/bash conflicts (Claude Code, OpenAI Codex) are consistently reported. Gemini CLI and OpenCode specifically address symlink handling and CLI-native client maturity.
*   **Safety & Over-blocking Tensions:** Claude Code and Pi highlight the friction between safety classifiers and legitimate workflows (Amazon blocking, TUI core contention). This signals a need for more nuanced safety calibration that does not degrade utility.
*   **MCP & Tooling Maturity:** OpenAI Codex, Qwen Code, and OpenCode are actively refining Model Context Protocol (MCP) integration, addressing -32000 errors, and improving tool call visibility and timeout configurations.

### 4. Differentiation Analysis
*   **Focus Spectrum:** Claude Code and OpenAI Codex are enterprise/agent-centric, prioritizing Remote Control, session persistence, and complex orchestration. In contrast, Gemini CLI, Pi, and Qwen Code focus on terminal integration, developer workflow stability, and infrastructure reliability.
*   **Target User:** OpenAI Codex and Claude Code target power users and organizations building automated workflows. GitHub Copilot CLI and OpenCode cater to developers integrated within the GitHub and VS Code ecosystems, respectively. Pi and Qwen Code appeal to a broader developer audience seeking model-agnostic terminal assistance.
*   **Technical Approach:** OpenAI Codex and Qwen Code show aggressive release cadences (seven alpha versions in 24 hours, dual daily releases) to address backend stability. Claude Code and OpenCode prioritize polished point releases with significant UI and stability improvements. Pi balances new feature rollouts (Google AI Ultra) with immediate performance hotfixes.

### 5. Community Momentum & Maturity
*   **Most Active:** OpenAI Codex and OpenCode lead in raw PR volume and issue engagement, indicating rapid iteration cycles and a highly active developer feedback loop. Claude Code has the highest issue count, reflecting a large user base encountering significant stability regressions.
*   **Rapidly Iterating:** OpenAI Codex (seven alpha releases) and Qwen Code (nightly + patch) demonstrate the fastest development velocity, prioritizing backend fixes and feature toggles. Gemini CLI and Pi show steady, measured progress with focused nightly and major point releases.
*   **Mature/Stable:** GitHub Copilot CLI shows low activity but focuses on refining existing v1.0.x releases. Kimi Code, DeepSeek TUI, and Grok Build show no activity, suggesting they are either in maintenance mode or inactive.

### 6. Trend Signals
*   **Stability as a Feature:** The prevalence of "regression" and "stability" tags across Claude Code, OpenAI Codex, and Pi indicates that the industry is shifting from "adding capabilities" to "fixing the foundation." Users are tolerating fewer new features if existing workflows are broken.
*   **The "Context Window" Problem:** Issues regarding context size mismanagement (OpenCode #69524) and token exhaustion (Copilot CLI #5722) suggest that as models grow larger, CLI tooling must provide better visibility and control over token budgets to prevent session failures.
*   **Scriptability & Automation:** The demand for non-interactive commands (`copilot sessions list --json`, Pi's extension contexts) and JSON outputs signals a growing trend of AI CLIs being integrated into CI/CD pipelines and automation scripts, moving beyond the interactive chat metaphor.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
*Data as of 2026-12-10 | Source: anthropics/skills repository*

---

## 1. Top Skills Ranking

Based on open PR count and discussion activity, here are the 8 most-discussed Skills currently in the community pipeline:

| Rank | PR # | Title | Author | Created | Comments | 👍 | Status |
|------|------|-------|--------|---------|----------|-----|--------|
| 1 | **#1742** | fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers | Kuldeeep18 | 2026-09-08 | undefined | 0 | **OPEN** |
| 2 | **#1298** | fix(skill-creator): isolate trigger evals and handle Windows and runtime failures | MartinCajiao | 2026-06-10 | undefined | 0 | **OPEN** |
| 3 | **#1245** | Add notion-spec-to-implementation and quantitative-resume-auditor skills | mrdesouzaphd-cmyk | 2026-06-02 | undefined | 0 | **OPEN** |
| 4 | **#1980** | webapp-testing: avoid shell=True in with_server.py | Pcmhacker-piro | 2026-10-06 | undefined | 0 | **OPEN** |
| 5 | **#1771** | feat(skills): add proofcore-contract-auditor for smart contract notarization | ProofCore-Protocol | 2026-09-15 | undefined | 0 | **OPEN** |
| 6 | **#525** | Add pyxel skill for retro game development | kitao | 2026-03-05 | undefined | 0 | **OPEN** |
| 7 | **#1730** | fix(academy-guide): replace dead academy.claude.com/resources URLs | GISWLH | 2026-09-06 | undefined | 0 | **OPEN** |
| 8 | **#1703** | Add md2video-audio skill | 70v-Yoyo | 2026-09-01 | undefined | 0 | **OPEN** |

**Key Discussion Highlights:**

- **#1742 (MCP Builder)** – Critical compatibility fix for MCP v2’s `streamable_http_client` rename and custom header support. Directly addresses community pain point of broken MCP integrations.
- **#1298 (Skill Creator)** – Fixes trigger evaluation false positives/negatives; Windows subprocess pipe failures; runtime crash handling. Long-standing reliability issue.
- **#1245 (Notion & Resume Skills)** – Two new verticals: Notion spec-to-task automation and resume audit quality control. Reflects community demand for knowledge-base and documentation workflows.
- **#1980 (Webapp Testing)** – Security fix: replaces `shell=True` in `with_server.py` to prevent command injection (CWE-78). Highlights security-first community standards.
- **#1771 (ProofCore Contract Auditor)** – First Web3/blockchain skill in the collection. Automated Solidity/Rust static analysis with TON blockchain anchoring.
- **#525 (Pyxel Skill)** – Retro game development in Python. Covers implementation, headless runs, frame inspection, and state checks.
- **#1730 (Academy Guide)** – URL cleanup PR replacing deprecated `academy.claude.com` links with canonical library URLs.
- **#1703 (md2video-audio)** – Zero-cost Markdown-to-MP4 generation with human-like voiceovers via Marp conversion.

> *Note: All listed PRs are currently OPEN with no merged status or 👍 reactions recorded as of the data snapshot.*

[GitHub Repository](https://github.com/anthropics/skills) | [View All Open PRs](https://github.com/anthropics/skills/pulls?q=is%3Aopen+sort%3Acomments-desc)

---

## 2. Community Demand Trends

From the 14 most-commented Issues, the following Skill directions are most anticipated:

| Trend | Representative Issue | Summary |
|-------|----------------------|---------|
| **Security & Trust** | #492 | Community skills distributed under `anthropic/` namespace enabling trust boundary abuse. Users want namespace verification and official vs. community delineation. |
| **Organization-Wide Sharing** | #228 | Skill sharing within organizations currently requires manual .file transfer. Demand for native org-wide skill libraries or shareable links. |
| **Evaluation Reliability** | #556 & #1352 | `run_eval.py` trigger rates near 0% across all queries; parallel workers cross-match UUIDs producing false negatives. Reliable skill activation testing is a prerequisite for adoption. |
| **Web Automation & Testing** | #1975, #1976, #1980 | Multiple PRs/Issues on `webapp-testing`: avoiding `shell=True`, correct textarea/select reporting, and argparse validation. Test infrastructure is a high-priority area. |
| **Document & Content Workflows** | #1245, #1977, #1730 | Notion automation, PPTX/thumbnails, and academy guide URL maintenance. Content transformation and document quality skills are consistently requested. |
| **Blockchain & Specialized Domains** | #1771 | ProofCore contract auditor marks the community’s first foray into Web3 smart contract analysis and notarization. |
| **Cross-Platform Fixes** | #1120, #1792 | Windows compatibility (socket.AF_UNIX), LibreOffice timeout reporting, and docx error handling. Multi-platform reliability matters. |

> **Bottom line:** The community is prioritizing *reliability fixes*, *security hardening*, and *vertical expansion* (Notion, Web3, retro gaming) over entirely new horizontal categories at this stage.

---

## 3. High-Potential Pending Skills

These active-comment PRs are not yet merged but show strong community momentum:

| PR # | Title | Author | Comments (estimated) | Rationale |
|------|-------|--------|----------------------|-----------|
| **#1742** | fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers | Kuldeeep18 | High – MCP v2 adoption is widespread; this fix unlocks current integrations. |
| **#1298** | fix(skill-creator): isolate trigger evals and handle Windows and runtime failures | MartinCajiao | High – Fixes core evaluation pipeline; enables accurate skill testing. |
| **#1980** | webapp-testing: avoid shell=True in with_server.py | Pcmhacker-piro | Medium – Security hardening; aligns with platform best practices. |
| **#1771** | feat(skills): add proofcore-contract-auditor | ProofCore-Protocol | Medium – Niche but growing Web3 developer segment. |
| **#1703** | Add md2video-audio skill | 70v-Yoyo | Medium – Content creation automation; low-friction entry point. |

All five remain OPEN with no merge date listed. Based on comment velocity and dependency criticality, **#1742** and **#1298** are the most likely to land in the next 30–60 days.

---

## 4. Skills Ecosystem Insight

> **The community’s most concentrated demand is for reliable, secure, and vertically specialized Skill infrastructure** – specifically, fixing evaluation pipelines and MCP compatibility, then expanding into Notion automation, Web3 analysis, and content transformation workflows.

The Skill collection is maturing from “core utility” (trigger handling, cross-platform fixes) toward “domain-specific automation” (Notion, blockchain, retro games), with a simultaneous focus on trust and safety (namespace verification, command injection prevention).

---

Here is the Claude Code community digest for 2026-12-10.

### **Today's Highlights**
A critical Chrome regression has emerged as the top concern, where Claude blocks all `amazon.com` pages due to safety restrictions since December 5th. Concurrently, the Desktop 2.1.341 release introduced a helpful `customHeadersHelper` for gateway token management, though it arrives alongside significant stability regressions in the Agent View and `AskUserQuestion` functionality.

### **Releases**
*   **v2.1.341**: Released recently. Key additions include `customHeadersHelper`, a setting for commands to add HTTP headers to model requests (useful for gateways requiring short-lived tokens). Also fixed an issue where sessions started in auto mode when `"defaultMode": "default"` was set at the top level of managed or user settings.

### **Hot Issues** (Top 10)
1.  **[#114233](https://github.com/anthropics/claude-code/issues/114233)** - *Amazon.com blocking in Chrome*: A severe regression where Claude in Chrome blocks all amazon.com pages with "not allowed due to safety restrictions" since Dec 5. High community engagement (262 👍, 203 comments) as users report total loss of e-commerce functionality.
2.  **[#95364](https://github.com/anthropics/claude-code/issues/95364)** - *Stealth update quits Desktop*: The auto-update feature quits and relaunches the app while users are away, dropping active Remote Control sessions. 39 comments, 38 👍; a major reliability bug for unattended workflows.
3.  **[#56089](https://github.com/anthropics/claude-code/issues/56089)** - *Configure VM storage location*: Feature request to allow configuring the VM bundle (vhdx) storage location in Claude Cowork. 22 comments, 85 👍; reflects demand for VM management flexibility.
4.  **[#95764](https://github.com/anthropics/claude-code/issues/95764)** - *Opus 5 prose summarized as 'thinking' blocks*: Since Sep 11, prose between tool calls is returned as summarized 'narration' thinking blocks, dropping code blocks. 16 comments, 17 👍; degrades the coding workflow visibility.
5.  **[#80123](https://github.com/anthropics/claude-code/issues/80123)** - *Stale terminal width on Windows resize*: Agent view uses stale terminal width after window resize on Windows (ConPTY). 11 comments, 15 👍; impacts TUI usability on Windows Terminal.
6.  **[#115029](https://github.com/anthropics/claude-code/issues/115029)** - *AskUserQuestion preview rejection*: Since v2.1.339, `AskUserQuestion` calls with `preview` option are rejected with `InputValidationError`. 11 comments, 8 👍; breaks interactive terminal workflows.
7.  **[#110424](https://github.com/anthropics/claude-code/issues/110424)** - *reasoning_extraction refusals*: Sequential-thinking MCP (Opus 5.5) triggers safeguards with `reasoning_extraction` refusals on every run since ~Nov 14. 7 comments, 2 👍; blocks planning workflows.
8.  **[#103027](https://github.com/anthropics/claude-code/issues/103027)** - *Bash syntax under zsh*: Claude keeps writing bash syntax under zsh (51 failures per 1,000 calls). 7 comments, 17 👍; a persistent macOS/bash/zsh compatibility issue.
9.  **[#86649](https://github.com/anthropics/claude-code/issues/86649)** - *Pre-approve apps for computer-use*: Request to pre-approve apps for computer-use MCP to enable unattended sessions. 6 comments, 5 👍; critical for scheduled agents and remote control.
10. **[#116059](https://github.com/anthropics/claude-code/issues/116059)** - *Unsafe root filesystem commands*: Report of Claude providing unsafe root commands that destroyed a Samsung TV main board. 2 comments; highlights ongoing safety calibration concerns.

### **Key PR Progress** (Top 10)
1.  **PR #116004**: Stricter flag validation in `gh.sh` to refuse values starting with `-`, flags needing values without them, and `--comments` in search taking a number.
2.  **PR #26056**: Closed fix for code-review plugin posting to GitHub without the `--comment` flag, strengthening guardrails and behavioral rules.
3.  **PR #115627**: New workflow to hide malware comments, implemented since Dec 9, 2026, to combat PowerShell injection attacks in bug reports.
4.  **PR #82981**: Closed PR regarding inventory automation (content in Spanish).
5.  **PR #116125**: Enhancement to include threads in the session sidebar.
6.  **PR #116124**: Enhancement request for voice mode and read aloud functionality.
7.  **PR #116123**: Bug report regarding Remote Control defaulting to "default" mode despite `--permission-mode auto` flag.
8.  **PR #116119**: Report of safety classifier blocking basic immunology questions in clinical bioinformatics.
9.  **PR #116120**: Feedback dialog complaint regarding lack of option to submit without attaching conversation history.
10. **PR #116109**: Report that auto-compaction near 400K on 1M models (v2.1.334) made long multi-day sessions noticeably worse.

### **Feature Request Trends**
The community is heavily focused on **Remote Control and Session Persistence**. Issues #95364, #86649, #106560, and #110247 collectively highlight a demand for stable, unattended agent workflows. Users want the ability to pre-approve apps (#86649), prevent sessions from going offline after idle periods (#106560, #112917), and ensure idle sweeps don't kill background tasks (#110247). Additionally, **Platform Parity** is a recurring theme, with specific bugs reported for WSL/WSLg image pasting (#89223), Windows Terminal resize (#80123), and macOS zsh/bash conflicts (#103027).

### **Developer Pain Points**
*   **Safety Over-blocking**: The Amazon.com regression (#114233) and the Samsung TV incident (#116059) illustrate a frustrating tension between safety classifiers and legitimate user workflows, where basic tasks or e-commerce sites are incorrectly blocked.
*   **Regression Introduction**: Several high-impact bugs appeared recently (e.g., `AskUserQuestion` preview rejection in #115029, Agent view stale width in #80123, Opus 5 narration blocks in #95764), suggesting a pattern of regressions introduced in recent v2.1.x releases.
*   **WSL/g Desktop Friction**: Users on WSL2/WSLg face specific infrastructure bugs like image paste failures (#89223) and clipboard format mismatches, creating a distinct pain point for developers running Claude Code in Linux subenvironments.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

Here is the OpenAI Codex community digest for 2026-12-10.

### **Today's Highlights**
The Codex ecosystem shows intense activity as 2026 draws to a close, marked by rapid alpha iterations of the Rust CLI (v0.177.0 series) and a surge of critical bug reports on December 10th alone. The community is heavily focused on stabilizing the Windows and macOS experiences, addressing capacity errors, and refining the remote control workflow. Notably, two major issues updated today relate to MCP (Model Context Protocol) failures and account capacity limits, signaling a push toward enterprise reliability.

### **Releases**
*   **rust-v0.177.0-alpha.7 through alpha.2.1:** A flurry of seven pre-release versions (0.177.0-alpha.2.1 to alpha.7) were published in the last 24 hours. This indicates an aggressive development cycle aimed at the next stable CLI release, likely incorporating fixes for the TUI and backend issues highlighted in today's issues.

### **Hot Issues** (Top 10)
1.  **[#36040] iOS Remote Regression** (143 comments): A critical regression where iOS Remote only lists projects with recent chats. This significantly disrupts the mobile-first workflow for Plus subscribers and has become the most discussed issue today.
2.  **[#58530] Usage Limits Preservation** (116 comments): A community-led plea to preserve "ChatGPT High" and Codex/Work access for Plus subscribers amidst rate-limit changes, reflecting user anxiety over feature gating.
3.  **[#66659] MCP Local Project Failures** (22 comments): Failures with "MCP -32000" when performing local project and thread operations, highlighting ongoing instability in the Model Context Protocol integration.
4.  **[#66833] Model at Capacity** (4 comments): A Pro user reports being unable to select a model despite a $500 subscription, illustrating the "at capacity" bottleneck even at high tiers.
5.  **[#66820] Persistent Capacity Errors** (2 comments): A Linux CLI user reports the "Selected model is at capacity" error across all models despite 99% remaining usage, pointing to a potential backend sync issue.
6.  **[#65894] Windows Model Capacity** (15 comments): Windows Pro users experience persistent "Selected model is at capacity" errors, suggesting account-specific licensing or infrastructure issues.
7.  **[#66367] Windows App Reconnecting** (3 comments): The Windows App gets stuck "Waiting or Reconnecting" for over 20 minutes while ChatGPT works normally, indicating a client-side connectivity bottleneck.
8.  **[#66603] Account-Specific Access Failure** (6 comments): Persistent HTTP 502 and 403 errors affecting four out of five tested accounts, suggesting a platform-wide authorization regression.
9.  **[#65703] TUI Tab Completion Broken** (6 comments): Tab completion for slash commands no longer works in the TUI on macOS, degrading the command-line usability for power users.
10. **[#63306] Missing Skills in Slash Menu** (6 comments): Installed skills are missing from the `(/)` menu, requiring users to manually type `$`, hindering discoverability of custom tools.

### **Key PR Progress** (Top 20)
*   **#66867:** Enable experimental Cloud backend in Windows TUI—allows local Windows TUI sessions to connect to Cloud for `/agents` commands.
*   **#66860:** Queue TUI prompts while switching to Cloud—queues user input during backend switches so prompts aren't lost.
*   **#66839:** Suppress completion reports for standalone subagent compaction—prevents false completion reports when child agents finish.
*   **#66831:** Show thread renames immediately in the TUI—updates thread titles instantly without waiting for server saves.
*   **#66812:** Expose MCP tool calls in app-server turn metadata—clients can now see which external resources MCP tools read/updated.
*   **#66798:** Expose thread item revisions for cache reuse—provides an `itemsRevision` flag to help clients determine if persisted pages are current after a thread resume.
*   **#66794:** Add `g` and `G` navigation to the Agent Command Center—introduces jump-to-first/last bindings for improved TUI navigation.
*   **#66793:** Fix PID file publication on Windows daemon startup—resolves issues where fresh launches created empty PID files denied by private directories.
*   **#66785:** Defer inline images in app-server thread history lists—reduces history page load sizes by deferring image data fetching.
*   **#66782:** Skip MCP startup notifications for ChatGPT mobile remote control—adds opt-outs for `mcpServer/startupStatus/updated` notifications during initialization.

### **Feature Request Trends**
The issue stream reveals a strong demand for **stability and reliability** over new capabilities. The top requests focus on:
*   **Cross-Platform Consistency:** Fixing the "Save As" dialog regression on Windows and the TUI palette cache issue on macOS/dark mode.
*   **Remote Control Workflow:** Stabilizing iOS Remote and ChatGPT mobile connectivity, specifically regarding project listing and MCP notifications.
*   **Account & Capacity Management:** Clarifying and preserving "High" model access for Plus/Pro users and resolving opaque "at capacity" errors that affect paying subscribers.
*   **MCP Maturity:** Fixing the -32000 errors and improving the visibility/usability of uploaded skills and tool calls within the TUI and Command Center.

### **Developer Pain Points**
*   **Capacity Blindness:** A recurring theme where Pro and $500 subscribers receive HTTP 502/503 "at capacity" errors with no clear way to override or select an alternate model, leading to frustration regarding paid feature access.
*   **Opaque Error Codes:** The prevalence of "MCP -32000" and generic "failed to load configuration" errors on Linux/macOS, which provide little debugging information for developers trying to integrate or troubleshoot the CLI.
*   **TUI Usability Degradations:** Issues like the startup-only palette cache leaving input unreadable after system theme changes and the breakage of tab completion for slash commands, which slow down power-user workflows.
*   **Windows Sandbox Permissions:** Difficulties configuring drive roots (e.g., `file:///C:`) in permission profiles, causing failures during the instruction-loading phase before agent execution even begins.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest
**Generated:** 2026-12-10

## 1. Today's Highlights
The Gemini CLI project shipped the nightly build `v0.75.0-nightly.20261210.g35ffa2f5c`, coinciding with critical bug fixes for agent stability and tool handling. A significant focus this week has been on improving subagent reliability and the introduction of configurable timeouts to prevent hangs. The community also marked the submission of a benign security PoC test for fork-PR workflows, highlighting ongoing supply-chain awareness.

## 2. Releases
*   **v0.75.0-nightly.20261210.g35ffa2f5c**: The latest nightly release includes a version bump and foundational updates. Key changes involve chore updates to the release process and the merging of the changelog for v0.74.0-preview.0.

## 3. Hot Issues (Top 10)
*   **#21409: Generalist agent hangs** (8 👍): The most discussed issue currently. Users report that the generalist agent hangs indefinitely on simple tasks like folder creation. The community has found a workaround by instructing the model not to defer to sub-agents.
*   **#22323: Subagent recovery after MAX_TURNS** (14 👍): A critical bug where subagents report `status: "success"` and `Termination Reason: "GOAL"` even after hitting the maximum turn limit, masking actual interruptions.
*   **#30725: Command-hook timeout dead code** (2 👍): A technical debt issue in `hookRunner.ts` where the 5-second SIGKILL escalation is dead code and descendant processes are never killed, potentially hanging the CLI.
*   **#22745/22746: AST-aware file reads investigation** (7 & 2 👍): An EPIC tracking the value of AST-aware tools for more precise codebase mapping, potentially reducing token noise and improving navigation.
*   **#22672: Destructive behavior** (4 👍): Concerns that the model occasionally uses risky commands like `git reset --force` in complex operations, prompting calls for safer alternatives.
*   **#21968: Subagent usage** (7 👍): Users report that Gemini does not autonomously use custom skills and sub-agents enough, requiring explicit instructions to engage them.
*   **#30549: stdout/stderr attribution** (5 👍): A feature request to preserve separate stdout/stderr attribution in `stream-json` output, essential for non-PTY execution and JSONL consumers.
*   **#22267: Browser Agent ignores settings.json** (5 👍): A bug where the Browser Agent ignores `maxTurns` and other overrides provided in `settings.json`.
*   **#22232: Browser Agent lock recovery** (6 👍): Focuses on improving resilience for the `browser_agent` when encountering locked profiles in persistent session mode.
*   **#24246: 400 error with >128 tools** (3 👍): Reports a 400 error when too many tools (400+) are available, suggesting the agent needs smarter tool-scope limiting.

## 4. Key PR Progress (Top 10)
*   **#30723: Editor quoting on Windows** (Created 2026-12-10): Fixes a bug where `openFileInEditor` passed unquoted arguments to `cmd.exe`, causing paths with spaces (e.g., `C:\Users\Jane Doe`) to open the wrong file.
*   **#30726: Orphaned tmp file cleanup** (Created 2026-12-10): Addresses the accumulation of zero-byte `projects.json.<uuid>.tmp` files left in `~/.gemini/` after fast invocations like `--version` or `--help`.
*   **#30684: Models-metadata example** (Created 2026-12-08): Adds a self-contained example client for the `models-metadata` contract, aiding developers in understanding the server fixture.
*   **#30722: Symlinked agent recognition** (Created 2026-12-10): Fixes the issue where symlinked `.md` agent definition files in `~/.gemini/agents/` were not recognized as agents.
*   **#30579: Sandbox policy corruption** (Created 2026-12-02): Prevents a corrupt `sandbox.toml` from silently dropping `readonly` and `allowOverrides` restrictions, falling back to a safe default config.
*   **#30535: /skill-name in non-interactive mode** (Created 2026-11-29): Supports activating skills via `/skill-name` in non-interactive CLI mode and refreshing linked skills.
*   **#30516: WSL2 image paste** (Created 2026-11-28): Fixes image pasting (`Alt+V`) failing silently in WSL2 Ubuntu on Windows 11 by fixing WSLg clipboard detection and adding a BMP fallback.
*   **#30212: Per-tool-call timeout** (Created 2026-11-09): Introduces a `tools.callTimeout` setting (seconds, default 0=disabled) that caps the wall-clock duration of a single tool call, enabling recovery from hangs.
*   **#30477: SSRF prevention in web-fetch** (Created 2026-11-25): A security fix preventing SSRF via DNS hostnames and redirects in the `web-fetch` tool.
*   **#30467: Markdown fence boundaries** (Created 2026-11-25): Fixes terminal rendering problems around fenced code blocks, improving code block visibility and table rendering.

## 5. Feature Request Trends
The issue data reveals a strong trend toward **agent autonomy and reliability**. There is significant demand for the model to better utilize existing skills and sub-agents without explicit prompting (`#21968`). Developers are actively investigating **AST-aware tools** (`#22745/22746`) to improve code navigation and reduce token bloat. Furthermore, there is a clear push for **better task persistence**, moving away from in-context `WriteToDo` lists toward persistent file-based tracking (`#18836`) to solve "context rot" and memory loss between sessions.

## 6. Developer Pain Points
*   **Agent Hangs:** The generalist agent hanging on simple operations remains a top frustration, often requiring users to disable sub-agent delegation.
*   **Subagent Transparency:** Users feel subagent context is lost in bug reports and summaries, making it hard to diagnose issues within the subagent itself (`#21763`).
*   **Symlink Handling:** A recurring technical friction point is the failure to recognize symlinks in the `~/.gemini/agents/` directory, preventing users from easily sharing or linking agent definitions (`#20079`, `#30722`).
*   **Tool Scaling:** Performance degrades significantly with a large number of available tools, resulting in 400 errors when exceeding 128 tools (`#24246`).
*   **CLI Stability:** Issues like dead-code SIGKILL handlers in hooks (`#30725`) and orphaned temp files (`#30726`) indicate a need for more robust CLI lifecycle management.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

### GitHub Copilot CLI Community Digest

**2026-12-10**

---

### 1. Today's Highlights
The release of **v1.0.125-1** introduces a non-interactive `copilot sessions list` command with `--json` output, streamlining session management for scripts and automation. Concurrently, the v1.0.125-0 update improves Fusion feedback UX by displaying questions inline when switching away from the feature. These updates signal a push toward CLI productivity and refined AI assistant workflows.

*   **v1.0.125-1 Release:** [github.com/github/copilot-cli/releases/tag/v1.0.125-1](https://github.com/github/copilot-cli/releases/tag/v1.0.125-1)
*   **v1.0.125-0 Release:** [github.com/github/copilot-cli/releases/tag/v1.0.125-0](https://github.com/github/copilot-cli/releases/tag/v1.0.125-0)

---

### 2. Releases
Two minor point releases were published in the last 24 hours.
*   **v1.0.125-1:** Adds `copilot sessions list` for scriptable session enumeration and refines filesystem rule selection when adding user-level rules in `/sandbox`.
*   **v1.0.125-0:** Improves the Fusion feedback UX by making questions appear inline during conversation flow and updates `/sandbox policy` output to clearly display the operating system, filesystem rules, and locked managed rules.

---

### 3. Hot Issues (Top 10)
These issues garnered the most community attention and comments in the last day:

1.  **[#5718] Windows sandbox: protoc.exe fails** – A critical runtime issue where `protoc.exe` fails with "Illegal System DLL Relocation" inside the Windows sandbox, blocking protocol buffer compilation for Windows developers. (3 comments)
2.  **[#5724] Windows: pwsh.exe launch fails** – `pwsh.exe` fails after ~20s with "os error 1223" (canceled by user), breaking PowerShell hook integration and the shell tool on managed Windows 11 machines. (1 comment)
3.  **[#5720] macOS bash sync stall** – Synchronous bash commands finishing instantly still stall, requiring manual `stop_bash` invocation, severely impacting workflow efficiency on macOS. (0 comments, recently created)
4.  **[#5719] Telemetry batch drops** – On transient network failures, entire blocks of session events (turns, tool calls, usage) are lost, leading to incomplete session traces. (0 comments)
5.  **[#5717] WorkIQ MCP sign-in hangs** – Microsoft Entra sign-in for the `workiq` plugin hangs indefinitely on Windows (Code 2001), blocking plugin authentication in both the desktop app and CLI. (0 comments)
6.  **[#5723] Yes approval unselectable** – A UI bug where "Yes" approval prompts for commands cannot be selected via click, arrow keys, or number keys on macOS. (0 comments)
7.  **[#5722] Context window reservation** – A triage issue highlighting that reserving 4194304 output tokens leaves no room in the 4194304-token context window for SubQ Savant 1.4 Free. (0 comments)
8.  **[#5716] Cloud execution not working** – Cloud sessions fail to start or are extremely slow, rendering Ctrl+E unusable for remote execution. (0 comments)
9.  **[#5711] Microsoft Entra sign-in input ignored** – On macOS, the sign-in window accepts input via mouse click but ignores keyboard strokes and Cmd+V pastes. (13 comments)
10. **[#4805] Sessions become unrevivable** – Stale `inuse.<pid>.lock` files from crashed hosts prevent session revival, even when session data is intact. (9 comments)

---

### 4. Key PR Progress
No new Pull Requests were merged or updated in the last 24 hours (Total: 0 items).

---

### 5. Feature Request Trends
Analysis of recent issues reveals three dominant feature directions:
*   **Scriptable Session Management:** The demand for non-interactive CLI commands is evident in the new `copilot sessions list --json` feature and repeated requests to cancel queued messages without stopping operations (**#2378**).
*   **Cross-Platform Sandbox Reliability:** Stability issues on Windows (#5718, #5724) and macOS (#5720) highlight a need for more robust sandbox lifecycle management and DLL/environment handling.
*   **Fusion Tier Visibility & Control:** Users want better visibility and configuration of Copilot Fusion tiers outside the interactive chat context, specifically for ACP and model routing (**#5354**).

---

### 6. Developer Pain Points
Recurring frustrations across the issue base include:
*   **Windows Sandbox Runtime Errors:** "Illegal System DLL Relocation" and "os error 1223" are blocking core toolchain operations (`protoc`, `pwsh`) for Windows developers.
*   **Entra ID Sign-in Usability:** On macOS, the sign-in window visually accepts input but ignores keyboard/mouse pastes, forcing users to rely on less secure or convenient workarounds (**#5611**).
*   **Session Lifecycle Friction:** Stale lock files preventing session revival and the inability to cancel queued messages disrupt long-running workflows and cause "zombie" processes.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest - 2026-12-10

## Today's Highlights
The OpenCode team shipped v2.5.1 with significant UI responsiveness improvements for tab-heavy windows and a model picker sync across clients. A new Rust-based CLI client (`cli-rs-v0.1.0-preview.5`) was released as a preview, showcasing a native terminal experience. Meanwhile, the issue queue remains active with critical stability bugs like ECONNRESET connections and context window mismanagement on Linux desktop.

## Releases
*   **v2.5.1**: Highlights include a faster desktop tab strip (resolving per-tab work that bottlenecked windows with many tabs) and a model picker that follows other clients. [v2.5.1 Release](https://github.com/anomalyco/opencode/releases/tag/v2.5.1)
*   **cli-rs-v0.1.0-preview.5**: A preview of `opencode-native`, a new terminal client written in Rust that mirrors the TUI experience using the included server. Currently tested on Linux x64. [Preview Release](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.5)

## Hot Issues (Top 10)
1.  **[#69607] ECONNRESET on Windows**: An ECONNRESET error appearing after the latest update makes operations difficult, requiring manual resumption. [Issue Link](https://github.com/anomalyco/opencode/issues/69607)
2.  **[#54801] MiniMax M3.1 Flash Preview Thinking Depth**: Models.dev declares a five-level reasoning ladder, but OpenCode resolves zero variants, forcing users to hand-write config. [Issue Link](https://github.com/anomalyco/opencode/issues/54801)
3.  **[#69524] Wrong Context Size on Linux Desktop**: The desktop app reports the max model context instead of the actual Ollama server context, while the CLI handles it correctly. [Issue Link](https://github.com/anomalyco/opencode/issues/69524)
4.  **[#69272] TUI Session Inbox Stall**: At ~785k tokens, compaction queues never run, blocking prompt sending until manually triggered. [Issue Link](https://github.com/anomalyco/opencode/issues/69272)
5.  **[#69658] MCP Arguments with Embedded Quotes on Windows**: v2.5.1 mangles local MCP server arguments containing quotes when resolving to `.bat` files. [Issue Link](https://github.com/anomalyco/opencode/issues/69658)
6.  **[#69677] Browser Pane Goes Blank on Windows 11**: The in-app browser pane goes blank when a floating menu closes. [Issue Link](https://github.com/anomalyco/opencode/issues/69677)
7.  **[#69676] Play Generated Videos in Mobile App**: Request to add a video player for agent-generated videos on iOS, matching the desktop MCP Apps card. [Issue Link](https://github.com/anomalyco/opencode/issues/69676)
8.  **[#69675] ACP session/set_title Support**: Feature request to add support for the ACP method to rename sessions in clients like Emacs and Zed. [Issue Link](https://github.com/anomalyco/opencode/issues/69675)
9.  **[#69672] Gemini 4 Models Fail on Ultra Plan**: All Gemini 4 models fail with "high demand" errors while Gemini 3.5 Flash works on the Google AI Ultra plan. [Issue Link](https://github.com/anomalyco/opencode/issues/69672)
10. **[#69671] Shell Background Call Reports Completed Prematurely**: Enhancement request so background shell calls don't report "completed" when they detach and leave live descendants. [Issue Link](https://github.com/anomalyco/opencode/issues/69671)

## Key PR Progress (Top 20)
*   **[#69674] Bug fix**: Bound failed tool output in recent context after compaction, ensuring error messages don't disproportionately consume context. [PR Link](https://github.com/anomalyco/opencode/pull/69674)
*   **[#69673] Bug fix**: Keep docs usable with a malformed URL fragment (fixes `URIError: URI malformed` when using literal percent signs). [PR Link](https://github.com/anomalyco/opencode/pull/69673)
*   **[#69419] Bug fix**: Scroll a full page for Page Up/Down commands, correcting the discrepancy between keybind descriptions and actual behavior. [PR Link](https://github.com/anomalyco/opencode/pull/69419)
*   **[#69668] Bug fix**: End the idle JS host and trim the UI thread after a TypeScript plugin starts Bun. [PR Link](https://github.com/anomalyco/opencode/pull/69668)
*   **[#69666] Feature**: Links setting now allows picking where links open (OpenCode vs. Default browser), with Shift-click opening the alternative. [PR Link](https://github.com/anomalyco/opencode/pull/69666)
*   **[#69659] Bug fix**: Route untracked child permission requests in ACP by verifying the child's ancestry. [PR Link](https://github.com/anomalyco/opencode/pull/69659)
*   **[#69661] Feature**: Footers moved to the last row in the cli-rs native client, removing TypeScript's empty row. [PR Link](https://github.com/anomalyco/opencode/pull/69661)
*   **[#69667] Bug fix**: Repeat shared log objects instead of marking them circular, fixing file logger `[Circular]` replacements. [PR Link](https://github.com/anomalyco/opencode/pull/69667)
*   **[#69663] Docs**: Added cetra-opencode to the ecosystem plugins table. [PR Link](https://github.com/anomalyco/opencode/pull/69663)
*   **[#63097] Bug fix**: Retain command streaming until the executor returns, fixing premature "succeeded" returns on command prompts. [PR Link](https://github.com/anomalyco/opencode/pull/63097)

## Feature Request Trends
The most requested feature directions this cycle center on **cross-platform parity and media support**. There is a strong demand for bringing back subagent sidebar lists lost in the V1→V2 move (#57097), adding video playback support to the mobile/app experience (#69676), and implementing `session/set_title` ACP methods for session renaming in external clients (#69675). Additionally, users are actively requesting better MCP server argument handling on Windows (#69658) and improved context window accuracy when using local Ollama setups (#69524).

## Developer Pain Points
Several high-frequency frustrations dominate the current issue landscape:
*   **Context Window Mismanagement**: Linux desktop users report the app incorrectly uses the model's max context instead of the actual Ollama server's capacity (#69524), while large sessions stall the inbox due to compaction queue failures (#69272).
*   **Windows Stability & Compatibility**: A cluster of bugs affect the Windows platform, including ECONNRESET connection drops (#69607), MCP server argument mangling with embedded quotes (#69658), and browser pane blanking issues (#69677).
*   **Model Provider Gaps**: Users face limitations with specific model catalogs (e.g., MiniMax thinking depth variants not being exposed #54801) and sudden failures on premium plans (Gemini 4 models on Ultra plan #69672).
*   **CLI Native Client Maturity**: The new `cli-rs` preview is functional but nascent, with ongoing refactors to handle plugin execution and UI thread management (#69668, #69678).

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

Here is the Pi community digest for 2026-12-10.

### Today's Highlights
The Pi ecosystem saw significant activity today with the release of **v1.9.0**, introducing Google AI Ultra plan support. However, this was accompanied by a critical performance hotfix addressing core contention during streaming sessions. Additionally, a wave of 15 new issues was created, focusing heavily on provider stability and environment configuration. The day's most pressing conversation centers on the tension between new feature rollouts and underlying TUI stability.

### Releases
*   **v1.9.0**: The latest major update introduces **Google AI Ultra plan sign-in** (`/login google-ai-ultra`), granting access to Gemini 4 Hydrogen, Neon, Carbon, and Gemini 3.5 Flash-Lite. [Release v1.9.0](https://github.com/badlogic/pi-mono/releases/tag/v1.9.0).

### Hot Issues (Top 10)
1.  **#6665: TUI Core Contention** (16 comments, 👍7): The TUI pins a full core during streaming due to uncached `Intl.Segmenter` and per-chunk Markdown rebuilds. This is the most discussed issue currently, highlighting a performance bottleneck in long sessions.
2.  **#8810: Provider Fallback Bug** (14 comments, 👍9): Fresh sessions intermittently ignore `defaultProvider`/`defaultModel` when registered by extensions, silently falling back to other providers. This breaks configured workflows for extension users.
3.  **#11026: Durable Deletion** (12 comments, 👍9): A proposal to add `harness.deleteConversation(id, ctx)` to permanently remove conversations from `pi-durable` storage, addressing a gap in session lifecycle management.
4.  **#12965: Google Cache Misses** (1 comment, 👍0): Frequent 0% prompt cache misses (~46% hit rate) on `google-ai-ultra`/`gemini-4-neon` sessions, suggesting a caching inefficiency in the Ultra plan integration.
5.  **#12974: Encrypted Reasoning Brick** (1 comment, 👍0): A single unverifiable encrypted reasoning item permanently bricks a session with a `400 invalid_encrypted_content` loop, requiring manual repair.
6.  **#12964: Image-Only Message Failure** (1 comment, 👍0): The `google-interactions` API returns `400 Missing text` when users send image-only messages without accompanying text.
7.  **#12966: Stale Extension Context** (1 comment, 👍0): A failed `/reload` leaves the session on an invalidated extension runner, causing subsequent events to throw "extension ctx is stale."
8.  **#12951: Keyless Provider Startup** (1 comment, 👍0): `pi -p` intermittently fails at startup when the only provider is a keyless extension provider, failing to resolve initial model configurations.
9.  **#12956: Auto-Retry Misses 499** (1 comment, 👍0): Auto-retry logic misses HTTP 499 gateway errors, causing mid-session failures on providers like GitHub Copilot.
10. **#12955: Cache-Aligned Context Builder** (1 comment, 👍0): Feature request to expose `ctx.prepareLlmContext()` on `ExtensionContext` to help extensions build consistent model contexts.

### Key PR Progress (Top 10)
1.  **#12959: Incremental Markdown Lexing** (Closed): Fixes the root cause of #6665 by implementing incremental lexing of streaming Markdown instead of re-lexing the whole message on every frame.
2.  **#12967: Bash Output Rolling Window** (Closed): Replaces the quadratic output accumulation in `BashExecutionComponent.appendOutput()` with a rolling window, significantly improving display costs for large outputs.
3.  **#12883: Box Drawing in Width Fast Path** (Closed): Extends the `visibleWidth()` fast path to include box-drawing and block characters, resolving the `Intl.Segmenter` cache thrash identified in #12869.
4.  **#12961: ws Upgrade to 8.23.1** (Closed): Patches a High severity advisory (GHSA-37g9-w4hg-h9qr) involving memory exhaustion DoS through unbounded automatic pong responses.
5.  **#12325: Copilot Model Refresh** (Open): Fixes the issue where newly enabled GitHub Copilot models stay hidden after `pi update --models` because `availableModelIds` is only updated on token refresh.
6.  **#12948: Fuzzy Model Search** (Closed): Aligns `p4`'s model search behavior with Pi's terminal model selector (`fuzzyFilter`), fixing prefix-matching failures (e.g., searching "opus55" for "Claude Opus 5.5").
7.  **#12845: Punctuation Regex Hoisting** (Closed): Compiles the `PUNCTUATION_REGEX` once at module scope instead of on every `findWordBackward` keypress, optimizing the TUI hot path.
8.  **#12971: XDG File Paths** (Open): Moves Pi's files to platform-specific XDG base directories, standardizing file locations across Mac, Linux, and Windows (ERNDL-1538).
9.  **#12614: Google AI Ultra** (Closed): Merged support for the Google AI Ultra plan, enabling the sign-in flow introduced in v1.9.0.
10. **#12962: recoverable manual retry** (Closed): Added recoverable manual retry functionality for the coding agent.

### Feature Request Trends
The issue stream reveals a strong focus on **provider interoperability and reliability**. There is high demand for robust **extension provider registration** (ensuring `defaultProvider` is respected), **stable session reload** mechanisms, and **offline/durable session management** (permanent deletion and context pruning). Furthermore, **Google AI Ultra** features (sign-in and caching) are a major topic, alongside requests for **better macOS integration** (avoiding Dock apps) and **platform-standard file paths** (XDG directories).

### Developer Pain Points
*   **TUI Performance**: The `Intl.Segmenter` cache (512 entries) is a recurring bottleneck, causing core contention during streaming and failing on box-drawing characters. Developers are frustrated by the performance cost of grapheme segmentation.
*   **Extension Stability**: Issues #8810 and #12951 highlight that extension-registered providers often fail to initialize correctly, leading to silent fallbacks or startup crashes, making it difficult to build custom integrations.
*   **Session Management**: The lack of permanent deletion tools (#11026) and the risk of sessions becoming "bricked" by encrypted reasoning items (#12974) create significant operational overhead for long-running projects.
*   **Provider Caching**: The Google AI Ultra plan sign-in (#12965) reveals that current caching strategies result in unacceptably low hit rates, prompting questions about how context and quotas are managed on premium tiers.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest
**Generated:** 2026-12-10

### 1. Today's Highlights
The Qwen Code team pushed two significant updates focused on developer experience and infrastructure reliability. A patch release (v0.29.8) introduced Web Shell improvements for PR badges and session metrics, while a nightly build (v0.29.7-nightly) addressed cold catalog retries and caching stability. Critically, the team merged a session retention improvement (#19799) that reduces session-switching latency by retaining detached sessions briefly, directly addressing community pain points around responsiveness.

### 2. Releases
*   **v0.29.8:** Bundles CLI version 0.29.8. Key highlights include Web Shell PR badges now displaying unresolved review thread counts and session details showing merge readiness and draft state without requiring extra GitHub API requests.
*   **v0.29.7-nightly.20261209.76d8fe5d:** Bundles CLI version 0.29.7. This update hardens cold catalog sidecar retries, reuses org stamps on ETag misses, and completes cache-key/LRU tests to improve backend stability.

### 3. Hot Issues (Noteworthy)
1.  **[#14724] Main CI failed: Managed Agent gate** — Persistent CI failure with 630 comments. A recurring bottleneck in the test identification pipeline, blocking merges and indicating potential test coverage gaps in the managed agent workflow.
2.  **[#19676] Main CI failed: Qwen Code CI — TS/TSX file size ratchet** — A timing-sensitive CI flake where a newer push overtakes the report preparation. Highlights the challenges of maintaining size ratchets in active development.
3.  **[#19755] Feature Request: Retain recently detached sessions** — High engagement (2 upvotes) requesting a "warm-retention grace window" to avoid 1.3-3.9s cold reloads when switching sessions, confirming this as a top user-experience priority.
4.  **[#19863] Docs(MCP): increasing server timeout does not extend MCP list probe** — Documents a known limitation where global timeout settings don't apply to the initial `qwen mcp list` probe, guiding users toward session discovery timeouts instead.
5.  **[#19828] Feature Request: Share pooled bundled generated-ui server** — Requests a pooled process for the MCP `generated-ui` server across concurrent daemon sessions and git worktrees to reduce resource duplication.
6.  **[#19717] Bug: daemon status naming cause** — Reports that the `native_scanner_unavailable` warning incorrectly names the platform package when an environment override is active, even if the bundled helper is healthy.
7.  **[#15251] Fleet Shepherd Dashboard** — Auto-maintained status update indicating active fleet monitoring and signal age tracking.
8.  **[#19866] PR: feat(web-shell): surface full daemon diagnostics** — A new PR aimed at streamlining the Web Shell Daemon Status Overview hierarchy, adding memory pressure and ACP child memory profiles.
9.  **[#19788] PR: fix(web-shell): drop archived side-task tabs after reload** — A usability fix ensuring archived side-task tabs are removed from the browser's saved state upon daemon confirmation.
10. **[#19844] PR: feat(serve): daemon automatic housekeeping** — Introduces automatic background housekeeping, disk pressure monitoring, and cleanup controls for `qwen serve` daemons.

### 4. Key PR Progress
1.  **[#19867] fix: distinguish unavailable native scanner causes** — Improves daemon status error reporting by computing a path-free cause discriminator for missing packages vs. environment overrides.
2.  **[#19865] docs(ci): price the unit-test cap** — Extends unit-test step pricing records with detailed lane shape metrics (host, load-admission ratio, per-leg costs) for better CI cost management.
3.  **[#19827] refactor(cli): remove OpenTUI's legacy agent loop** — Consolidates model routing onto the shared event-bus kernel, deprecating `experimental.unifiedAgentLoop` flags.
4.  **[#19747] feat(web-shell): share one row for streaming status** — UI improvement combining streaming status and background task chips into a single responsive row for wide viewports.
5.  **[#19866] feat(web-shell): surface full daemon diagnostics** — Surfaces high-value diagnostics (memory pressure, ACP profiles) from the status endpoint into the Web Shell overview.
6.  **[#19843] feat(web-shell): improve mobile new-session usability** — Implements bottom sheets, persistent header context, and draft carry-over for narrow touch viewports (320–440px).
7.  **[#19788] fix(web-shell): drop archived side-task tabs after reload** — Removes saved browser tabs for archived side tasks to prevent clutter.
8.  **[#19748] fix(core): address seven post-merge P3 findings** — Closes non-blocking maintenance findings on the session-scan split, covering production shapes, stale comments, and coverage gaps.
9.  **[#19820] feat(web-shell,serve): add mobile PR decision details** — Turns the PR view into a self-contained mobile decision surface, allowing users to request fresh daemon-side snapshots without opening GitHub.
10. **[#19852] feat(web-shell): improve parent-child session tree hierarchy** — Visual improvements to how parent and derived child sessions are presented and navigated across desktop and mobile viewports.

### 5. Feature Request Trends
The issue stream reveals a strong focus on **session management and daemon stability**. The most requested direction is **reducing latency during session switches** (e.g., #19755, #19799), specifically through warm-retention windows and caching strategies. There is also significant activity around **MCP (Model Context Protocol) server optimization**, with requests to share pooled `generated-ui` servers across worktrees (#19828) and clarify list-probe timeouts (#19864). Additionally, **Web Shell usability on mobile devices** is a recurring theme, with multiple PRs addressing bottom sheets, composer collapsing, and PR decision surfaces for phone users.

### 6. Developer Pain Points
*   **CI Stability & Flakiness:** Issues like #14724 and #19676 highlight frustrations with Main CI gates and timing-sensitive file-size ratchets that fail due to concurrent pushes.
*   **Session Responsiveness:** The "cold reload" latency (1.3-3.9s) when switching sessions is a high-frequency complaint, driving the demand for retention windows and better caching.
*   **MCP Debugging Complexity:** Users struggle with timeout configurations for `qwen mcp list`, often incorrectly applying global timeouts to the initial probe (#19863, #19864).
*   **Native Scanner Ambiguity:** The `native_scanner_unavailable` warning (#19717) causes confusion when the root cause is an environment variable override rather than a missing system package, wasting developer time diagnosing the wrong issue.
*   **Mobile Web Shell Gaps:** The narrow viewport experience (portrait iPhone) lacks the desktop polish, specifically regarding new-session headers and composer interaction (#19843, #19781).

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*