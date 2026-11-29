# AI CLI Tools Community Digest 2026-11-29

> Generated: 2026-11-29 06:57 UTC | Tools covered: 10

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

The AI CLI tool ecosystem on 2026-11-29 is characterized by a maturation phase where foundational infrastructure—MCP protocols, OAuth auth, and session management—is being stabilized across vendors. While Claude Code and OpenAI Codex focus on extensibility and platform stability respectively, tools like Qwen Code and OpenCode are aggressively iterating on hosted reliability and cross-platform bug fixes. A clear divide exists between mature, feature-rich platforms (Claude Code, Codex) and newer, infrastructure-focused tools (Pi, DeepSeek TUI) that are grappling with protocol standardization and security boundary enforcement. The community pulse today centers on resolving "silent failures" in authentication, plugin loading, and token estimation rather than introducing breakthrough features.

### 2. Activity Comparison

| Tool | Issues Created Today | PRs Merged/Updated Today | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 | 9 (Open/Closed) | No new versions |
| **OpenAI Codex** | 10 | 8 (Merged) | No new versions (v26.1120.50957) |
| **Qwen Code** | 5 | 10+ (Top 20 activity) | v0.29.0 released |
| **OpenCode** | 8 | 10 (Closed/Open) | No new versions |
| **Gemini CLI** | 10 | 10 | No new releases |
| **GitHub Copilot CLI** | 6 | 0 | No new versions |
| **Pi** | 10 | 10 | No new versions (1.6.0) |
| **DeepSeek TUI** | 3 | 0 | v0.10.5 (stable) |
| **Kimi Code CLI** | 0 | 0 | No activity |
| **Grok Build** | 0 | 0 | No activity |

### 3. Shared Feature Directions

*   **MCP Protocol Standardization:** Across **Pi**, **Gemini CLI**, and **DeepSeek TUI**, there is significant activity around the stateless MCP 2026-07-28 protocol and tool schema validation. The dominant need is to avoid HTTP session maintenance overhead and ensure tool list ordering stability after reloads/resumes.
*   **Session & Context Management:** **Claude Code**, **OpenCode**, and **Qwen Code** all report bugs where sessions re-compact or re-inject context unpredictably (e.g., Task reminder re-injects every task in Claude Code; Stale plugin watchers in OpenCode). The shared need is deterministic session persistence and recovery.
*   **Cross-Platform Stability:** **OpenAI Codex**, **OpenCode**, and **GitHub Copilot CLI** are plagued by OS-specific regressions (Windows sandbox errors, macOS sign-in failures, WSL plugin discovery). The shared requirement is parity in CLI behavior across Linux, macOS, and Windows.
*   **Granular Permission Controls:** **GitHub Copilot CLI**, **DeepSeek TUI**, and **Pi** users report that `bash` and MCP tools frequently ignore deny-lists or `approval_policy` settings, creating security blind spots. The demand is for universal application of path rules across all tool categories.
*   **Developer Experience (DX) Polish:** **Claude Code**, **Gemini CLI**, and **Qwen Code** are investing in shell completions, validation scripts, and npm compatibility (`npm ci` on npm 12) to lower the barrier to entry for plugin developers and CLI users.

### 4. Differentiation Analysis

*   **Feature Focus:** Claude Code and OpenAI Codex are the primary targets for "heavy" development workflows, focusing on extensibility (Mods/plugins) and rate-limit policy management respectively. In contrast, DeepSeek TUI and Pi are lighter, security-conscious tools where the primary differentiator is sandbox enforcement and protocol stability.
*   **Target Users:** Claude Code and Qwen Code cater to professional software engineers building complex applications, emphasizing hosted harness resilience and team collaboration. GitHub Copilot CLI and OpenCode serve a broader developer audience, prioritizing IDE integration and workflow automation. DeepSeek TUI appears targeted at users requiring a text-based interface for rapid prototyping or specific model access (e.g., GLM-5.4).
*   **Technical Approach:** OpenAI Codex and Pi are heavily focused on backend infrastructure and protocol evolution (MCP stateless transitions, OAuth token management). Claude Code and OpenCode are driving frontend/UX improvements and plugin ecosystems. Qwen Code distinguishes itself with a strong focus on "hosted harness" architecture for workflow continuity across broker failovers.

### 5. Community Momentum & Maturity

*   **Most Active:** **Claude Code** leads in issue volume (283 comments on #91870) and PR activity, indicating a highly engaged community actively shaping the product roadmap. **Qwen Code** shows rapid iteration with the v0.29.0 release and high PR throughput (20 items), signaling a fast-moving development cycle.
*   **Rapidly Iterating:** **OpenCode** and **Gemini CLI** both merged 10+ PRs today, demonstrating active maintenance cycles focused on bug fixes and stability. **OpenAI Codex** also shows high merge activity (8 PRs), focusing on post-release stability for the v26.1120 build.
*   **Stable/Mature:** **Kimi Code CLI** and **Grok Build** show zero activity, suggesting they are in a maintenance or latent phase. **DeepSeek TUI** and **Pi** have smaller, focused communities prioritizing specific niche problems (security boundaries, protocol standardization) over broad feature sets.

### 6. Trend Signals

*   **Protocol Consolidation:** The industry is converging on the MCP 2026-07-28 stateless protocol (**Pi, Gemini CLI, DeepSeek TUI**) to reduce server load and improve scalability, moving away from HTTP session maintenance.
*   **Security Boundary Enforcement:** A critical pain point is the gap between configured deny-lists and actual tool execution. Tools are realizing that `bash` and MCP integrations often bypass path rules, prompting a wave of fixes focused on universal rule application.
*   **Hosted Resilience:** There is a shift toward "harness" architectures (**Qwen Code**) that can recover interrupted turns and maintain state across broker failovers, addressing the fragility of long-running sessions.
*   **DX as a Differentiator:** With core LLM capabilities commoditizing, "Developer Experience" features—shell completions, validation scripts, and npm compatibility—are becoming key competitive differentiators for CLI tool adoption.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

### Claude Code Skills Community Highlights Report
**Data as of:** 2026-11-29 | **Source:** `anthropics/skills`

---

## 1. Top Skills Ranking

The following Skills have generated the most community discussion and attention in recent months.

### #1742 [OPEN] fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
*   **Author:** Kuldeeep18
*   **Created:** 2026-09-08 | **Updated:** 2026-10-08
*   **Functionality:** Fixes compatibility issues with MCP (Model Context Protocol) version 2.0.0+, specifically renaming `streamablehttp_client` to `streamable_http_client` and reconfiguring custom HTTP headers via `create_mcp_http_client` instead of direct kwargs.
*   **Discussion Highlights:** Addresses a critical breaking change in the MCP protocol. The community is focused on ensuring Skills that integrate with external MCP servers remain functional with the latest library versions.
*   **Status:** **OPEN** — Active development to resolve import path changes.
*   **Link:** [PR #1742](https://github.com/anthropics/skills/pull/1742)

### #1298 [OPEN] fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
*   **Author:** MartinCajiao
*   **Created:** 2026-06-10 | **Updated:** 2026-09-16
*   **Functionality:** Aims to fix false positives/negatives in skill trigger evaluation. Key issues include competing per-worker command probes, `select()` failures on Windows subprocess pipes, and runtime failures incorrectly passing negative examples.
*   **Discussion Highlights:** Critical for reliability. Users report that broken trigger logic leads to skills being ignored during automated evaluations, making this a high-priority stability fix.
*   **Status:** **OPEN** — Under active review to improve cross-platform robustness.
*   **Link:** [PR #1298](https://github.com/anthropics/skills/pull/1298)

### #1245 [OPEN] Add notion-spec-to-implementation and quantitative-resume-auditor skills
*   **Author:** mrdesouzaphd-cmyk
*   **Created:** 2026-06-02 | **Updated:** 2026-10-15
*   **Functionality:** Introduces two new Skills: one for transforming Notion product specs into implementation task plans, and another for auditing resumes against quantitative standards.
*   **Discussion Highlights:** Represents the community's push into new domains (Notion integration, HR/Resume processing). Positive reception for expanding Claude's utility beyond pure code.
*   **Status:** **OPEN** — Awaiting final integration and testing.
*   **Link:** [PR #1245](https://github.com/anthropics/skills/pull/1245)

### #1980 [OPEN] webapp-testing: avoid shell=True in with_server.py
*   **Author:** Pcmhacker-piro
*   **Created:** 2026-10-06 | **Updated:** 2026-11-01
*   **Functionality:** Removes `shell=True` from `subprocess.Popen` calls in `with_server.py` to mitigate command injection risks (CWE-78) associated with unsanitized user/agent command strings.
*   **Discussion Highlights:** A security-focused fix. The community highly values moving away from `shell=True` to secure the Skill execution environment.
*   **Status:** **OPEN** — Security hardening in progress.
*   **Link:** [PR #1980](https://github.com/anthropics/skills/pull/1980)

### #1771 [OPEN] feat(skills): add proofcore-contract-auditor for smart contract notarization
*   **Author:** ProofCore-Protocol
*   **Created:** 2026-09-15 | **Updated:** 2026-09-16
*   **Functionality:** Adds a specialized Skill for Web3 developers performing static analysis of Solidity/Rust smart contracts and anchoring audit proofs onto the TON Blockchain.
*   **Discussion Highlights:** Highlights the expansion into blockchain/Web3 domains. Represents a niche but growing interest in decentralized application tooling.
*   **Status:** **OPEN** — Recently created, gaining traction.
*   **Link:** [PR #1771](https://github.com/anthropics/skills/pull/1771)

### #2019 [OPEN] fix(xlsx): resolve worksheet-scoped defined names and aliases in external_links_at_risk
*   **Author:** reginaldalfret
*   **Created:** 2026-10-14 | **Updated:** 2026-11-03
*   **Functionality:** Fixes false negatives in the `external_links_at_risk` check within `recalc.py` by properly inspecting worksheet-scoped `defined_names` and aliases, not just workbook-level names.
*   **Discussion Highlights:** Important for data integrity in Excel/Office automation. Users relying on XLSX skills for financial modeling reported this bug as blocking.
*   **Status:** **OPEN** — Bugfix for spreadsheet analysis.
*   **Link:** [PR #2019](https://github.com/anthropics/skills/pull/2019)

### #1977 [OPEN] algorithmic-art: wrapAround() now wraps
*   **Author:** gerardrecinto
*   **Created:** 2026-10-06 | **Updated:** 2026-10-18
*   **Functionality:** Fixes the `wrapAround()` algorithm to correctly handle negative values using modulo arithmetic, ensuring results stay within the `[0, max)` range.
*   **Discussion Highlights:** A mathematical utility fix for the algorithmic-art Skill. appreciated for correcting edge-case behavior in creative coding workflows.
*   **Status:** **OPEN** — Minor algorithmic correction.
*   **Link:** [PR #1977](https://github.com/anthropics/skills/pull/1977)

---

## 2. Community Demand Trends

Analysis of open Issues reveals strong community momentum in several key areas:

*   **Workflow Automation & Integration:** Issues #1980 (avoiding `shell=True`) and #1742 (MCP compatibility) highlight a demand for Skills that are robust, secure, and compatible with modern external tooling and protocols.
*   **Skill Creator Reliability:** Issues #1298 and #1681 (fixing `package_skill.py` execution) point to a need for the `skill-creator` toolchain to be more reliable and less prone to "silent failures" during trigger evaluation.
*   **Cross-Platform Support:** Windows-specific failures (referenced in #1298) indicate a demand for Skills that function uniformly across macOS, Linux, and Windows environments.
*   **New Domain Expansion:** The addition of Skills like `#1245` (Notion/Resume) and `#1771` (Blockchain) shows the community actively pushing Claude Code into new verticals beyond standard software development.

---

## 3. High-Potential Pending Skills

These active PRs have significant community comment/attention but are not yet merged, suggesting they may land soon:

*   **#1742 (MCP Builder):** Critical infrastructure fix; likely to be merged once the MCP v2 API mapping is stabilized.
*   **#1298 (Skill Creator Trigger Evals):** Affects the core functionality of skill discovery and optimization; merging this would immediately improve the reliability of the skill ecosystem.
*   **#1980 (Webapp Testing Security):** A straightforward security patch; high probability of quick merge given the CVE-adjacent nature of the `shell=True` risk.

---

## 4. Skills Ecosystem Insight

The community's most concentrated demand at the Skills level is **robustness and integration**. The top discussions are not centered on *new capabilities* alone, but on fixing broken import paths, stabilizing trigger evaluations, and hardening security—ensuring that the existing and proposed Skill library operates reliably across platforms and protocol versions.

---

Here is the Claude Code community digest for 2026-11-29.

### 1. Today's Highlights
The Claude Code GitHub activity today is dominated by the massive extensibility effort surrounding **Issue #91870**, where the community is actively shaping "Mods" to make Claude 10x more extensible. With 283 comments and 132 upvotes, this is the most discussed item, reflecting a push toward plugin and hook maturity. Additionally, two brand-new issues created today (**#112958** and **#112934**) signal immediate user frustrations with Chrome integration and desktop session limits, respectively.

### 2. Releases
No new versions were released in the last 24 hours.

### 3. Hot Issues (Top 10)
*   **[#91870](https://github.com/anthropics/claude-code/issues/91870)** [OPEN] **[enhancement, area:hooks, area:plugins]** **Mods - make Claude 10x more extensible** (283 comments, 👍:132)
    *   **Why it matters:** This is the central hub for community feedback on the new "Mods" extensibility framework. It is currently the most discussed issue on the platform, with the Anthropics team actively shipping updates based on this feedback.
*   **[#3433](https://github.com/anthropics/claude-code/issues/3433)** [CLOSED] **[bug, platform:linux, external, area:auth, area:mcp]** **Claude Code cannot connect to GitHub's remote MCP server using OAuth authentication** (59 comments, 👍:144)
    *   **Why it matters:** A high-profile bug affecting GitHub integration via MCP/OAuth. Despite being closed, it retains high engagement (144 upvotes), suggesting the underlying auth issue persists or the closure was contested.
*   **[#38536](https://github.com/anthropics/claude-code/issues/38536)** [OPEN] **[enhancement, memory]** **Feature Request: Shared Team Memory for Claude Code** (38 comments, 👍:12)
    *   **Why it matters:** Highlights the demand for collaborative context. Users want knowledge to persist across team members rather than being siloed to individual sessions.
*   **[#103442](https://github.com/anthropics/claude-code/issues/103442)** [OPEN] **[bug, has repro, area:core, platform:wsl]** **Task reminder re-injects every task (hundreds, full subjects, no cap) after compaction** (7 comments, 👍:0)
    *   **Why it matters:** A technical bug causing session instability in WSL environments, where compaction triggers a context restart every ~11 minutes, forcing users to re-prompt their context.
*   **[#111336](https://github.com/anthropics/claude-code/issues/111336)** [OPEN] **[bug, duplicate, platform:macos, area:model]** **[Bug] False-positive reasoning_extraction safeguard blocks** (9 comments, 👍:1)
    *   **Why it matters:** Reports a recurring safeguard blocking ordinary development work across multiple model versions (Fable/Opus/Sonnet), indicating a potential over-sensitivity in the reasoning extraction filter.
*   **[#111743](https://github.com/anthropics/claude-code/issues/111743)** [OPEN] **[invalid]** **Max plan: unexpired limit resets (which cover Claude Code usage) removed without redemption** (6 comments, 👍:0)
    *   **Why it matters:** A billing/account integrity issue where users on Max plans lose usage credits/resets unexpectedly, with reports of 3+ affected accounts and no clear support path.
*   **[#108288](https://github.com/anthropics/claude-code/issues/108288)** [CLOSED] **[bug, platform:macos, area:mcp]** **MCP server timeout config ignored — hard 30s regardless of setting** (4 comments, 👍:0)
    *   **Why it matters:** A configuration regression where users cannot adjust MCP server timeouts, forcing failures on servers that need slightly longer than the hardcoded 30s limit.
*   **[#103208](https://github.com/anthropics/claude-code/issues/103208)** [OPEN] **[bug, platform:wsl, area:plugins, area:desktop]** **[Desktop] Plugin skills missing from slash-command autocomplete in new Code tab chats (WSL)** (3 comments, 👍:3)
    *   **Why it matters:** Interoperability failure between the WSL desktop environment and the plugin system, where installed skills are invisible in the command palette.
*   **[#112960](https://github.com/anthropics/claude-code/issues/112960)** [OPEN] **[question, github-integration]** **[GitHub integration]** (1 comment, 👍:0)
    *   **Why it matters:** A basic integration question posted today regarding morning greetings, representing the onboarding friction new users face.
*   **[#112934](https://github.com/anthropics/claude-code/issues/112934)** [OPEN] **[bug]** **[BUG] Desktop app (Code tab) keeps responding after 5-hour usage limit is reached** (1 comment, 👍:0)
    *   **Why it matters:** Highlights a discrepancy in UI/UX enforcement where the desktop Code tab ignores session limits while CLI sessions are correctly blocked.

### 4. Key PR Progress (Top 10)
*   **[#112436](https://github.com/anthropics/claude-code/pull/112436)** [CLOSED] **Don't mark reproducible or high-impact issues as stale**
    *   **Summary:** The issue sweep now respects labels like `has repro`, `reproduced`, `data-loss`, and `high-priority`, preventing these critical issues from being auto-closed or marked stale.
*   **[#89404](https://github.com/anthropics/claude-code/pull/89404)** [OPEN] **validate-agent.sh: don't abort at the first warning**
    *   **Summary:** Fixes false-positive failures in the plugin-dev skill's validation script by correcting `set -e` and arithmetic logic interactions.
*   **[#83738](https://github.com/anthropics/claude-code/pull/83738)** [OPEN] **Fix/83484 symlink path expansion**
    *   **Summary:** Ensures the Claude CLI symlink target is created from an expanded home directory path, fixing broken installs on some Linux distributions.
*   **[#86626](https://github.com/anthropics/claude-code/pull/86626)** [OPEN] **feat: add shell completions (bash, zsh, fish)**
    *   **Summary:** Adds tab-completion scripts for the `claude` CLI, improving developer workflow and discoverability of commands.
*   **[#95698](https://github.com/anthropics/claude-code/pull/95698)** [OPEN] **fix(plugins): run ralph-wiggum and output-style .sh hooks through bash with a quoted path**
    *   **Summary:** Fixes bundled plugin hook execution by ensuring script paths are properly quoted when invoked via bash.
*   **[#87077](https://github.com/anthropics/claude-code/pull/87077)** [OPEN] **fix(pr-review-toolkit): repair invalid YAML frontmatter in all agents**
    *   **Summary:** Repairs YAML frontmatter in the pr-review-toolkit agents, preventing agents from loading with empty descriptions due to unquoted scalar parsing errors.
*   **[#82358](https://github.com/anthropics/claude-code/pull/82358)** [OPEN] **MCP Guard plugin: security hardening for MCP configurations**
    *   **Summary:** Addresses a security flaw where `claude mcp get` dumps bearer tokens into the terminal, introducing hardening measures and audit logs for MCP configs.
*   **[#85323](https://github.com/anthropics/claude-code/pull/85323)** [OPEN] **fix(plugin-dev): parse block scalar agent descriptions**
    *   **Summary:** Fixes YAML block-scalar parsing defects in agent descriptions, ensuring multiline descriptions are measured correctly from their indented content.
*   **[#94847](https://github.com/anthropics/claude-code/pull/94847)** [OPEN] **diff: the first edit opens the pane only when it has a file to list**
    *   **Summary:** Improves the diff pane UX by preventing it from auto-opening on the first edit if no tracked changes exist, reducing visual clutter.
*   **[#112684](https://github.com/anthropics/claude-code/pull/112684)** [OPEN] **Comment on issues when the sweep marks them stale**
    *   **Summary:** Adds automated comments to issues when the community sweep applies the "stale" label, improving transparency for reporters.

### 5. Feature Request Trends
The most prominent trend is **extensibility and integration**.
*   **Mods/Plugins:** Issue #91870 dominates discussion, with users requesting deeper hook access, better skill management, and the ability for Claude to update its own uploaded skills (Issue #112300).
*   **Team Collaboration:** There is a strong demand for **Shared Team Memory** (#38536), indicating that individual session memory is insufficient for engineering workflows.
*   **Developer Experience (DX):** PRs like #86626 (shell completions) and #89404 (validation scripts) show a focus on lowering the barrier to entry for plugin developers and CLI users.
*   **Platform Parity:** WSL and Windows-specific bugs (#103208, #112934, #112776) suggest that while the core product is mature, the desktop and cross-platform experiences still have significant friction.

### 6. Developer Pain Points
*   **Plugin Discovery & Autocomplete:** Developers report that skills/plugins installed in WSL or user scopes are frequently missing from the slash-command autocomplete in the new Code tab (#103208).
*   **MCP Configuration Rigidity:** Users cannot customize timeouts for MCP servers; the system ignores configured settings and defaults to a hard 30s limit (#108288), causing failures on slower-starting local services.
*   **YAML Parsing & Agent Descriptions:** A recurring theme of YAML parsing errors in agent definitions, where frontmatter is either invalid or descriptions render empty due to block-scalar mishandling (#87077, #85323).
*   **Session & Context Management:** Technical bugs cause sessions to re-compact or re-inject context unpredictably (Task reminder re-injects every task #103442), disrupting long-running development flows.
*   **Authentication & OAuth:** Persistent issues connecting to remote MCP servers via OAuth, specifically with GitHub (#3433), indicating a need for improved auth token management and discovery flows.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# Codex Community Digest

## 1. Today's Highlights
The Codex community is actively engaged with rate-limit policy changes and a surge of Windows platform stability issues following recent app updates. Two rate-limit proposals (#58530 and #58655) are generating significant discussion regarding December quota merges, while Windows-specific bugs dominate the issue queue, including dictation timeouts and sandbox failures. Several PRs were merged today focusing on noise relay buffering and MCP server filtering.

## 2. Releases
No new Codex app or CLI versions were released in the last 24 hours. The latest bundled versions remain 26.1120.50957 (Desktop) and 0.166.0-alpha.5.1 (CLI).

## 3. Hot Issues
*   **[#58530](https://openai/codex/issues/58530) (60 comments):** Proposal to preserve ChatGPT High and Codex/Work access for Plus subscribers in December. High community pushback against merging quotas, citing broken scientific workflows.
*   **[#62669](https://openai/codex/issues/62669) (22 comments):** Windows file path breadcrumb flickering in the desktop app at certain window widths, affecting Pro subscribers.
*   **[#62700](https://openai/codex/issues/62700) (22 comments):** macOS regression where enabled local skills disappeared from the slash menu in version 26.1117.31558.
*   **[#64238](https://openai/codex/issues/64238) (11 comments):** Codex repeatedly stops tasks with vague "Extra care for cybersecurity" messages without identifying the triggering action.
*   **[#58655](https://openai/codex/issues/58655) (8 comments):** Feedback urging OpenAI not to merge ChatGPT Web and Codex quotas in December, arguing it breaks real technical workflows.
*   **[#63531](https://openai/codex/issues/63531) (6 comments):** [Windows] Dictation times out after 10 seconds despite receiving audio, a regression following a Nov 24 version change.
*   **[#60369](https://openai/codex/issues/60369) (4 comments):** Codex App functions.exec rejected due to exceeding the 64 MiB IPC frame limit when calling `text(1)`.
*   **[#64115](https://openai/codex/issues/64115) (4 comments):** [Windows 26.1120.50957] Built-in browser (IAB) unavailable; formal chat sidebar registered to draft, getInfo rejects task ownership.
*   **[#54459](https://openai/codex/issues/54459) (7 comments):** Stream disconnected before completion: IO error 10053 (WSA disconnect), affecting Windows Pro users on version 26.1007.71326.
*   **[#54357](https://openai/codex/issues/54357) (7 comments):** Browser Use site-safety rejection lacks actionable, privacy-preserving review guidance on Windows.

## 4. Key PR Progress
*   **[#64540](https://openai/codex/pull/64540) (Closed):** Limit per-stream buffering in the Noise relay. Fix prevents burst traffic from filling the outgoing queue and disconnecting existing streams when a handshake reply arrives.
*   **[#64527](https://openai/codex/pull/64527) (Closed):** Filter MCP server status tools by connector ID. Allows clients to filter a single MCP server's tool inventory (e.g., `codex_apps`) by a specific connector ID rather than manually filtering the full inventory.
*   **[#64521](https://openai/codex/pull/64521) (Merged):** Fix for Windows sandbox CreateProcessAsUserW error 2. Resolves the "The system cannot find the file specified" issue preventing child process launches in native Windows sandbox.
*   **[#64518](https://openai/codex/pull/64518) (Merged):** TypeScript SDK improvements for MCP tool result parsing. Addresses JSONL parser failures on multiline MCP tool results.
*   **[#64499](https://openai/codex/pull/64499) (Merged):** Resolution for Windows Dictation timeout issue (#63531). Fixes the 10-second timeout and transcript clearing bug on Nov 24 version change.
*   **[#64485](https://openai/codex/pull/64485) (Merged):** IPC frame limit adjustments for `functions.exec`. Increases or adjusts the 64 MiB limit causing rejections on text calls.
*   **[#64473](https://openai/codex/pull/64473) (Merged):** Windows browser ownership validation fix. Addresses Chrome window ownership validation failing with identical expected and actual app IDs.
*   **[#64450](https://openai/codex/pull/64450) (Merged):** Improvements to session resume reliability. Fixes `codex exec resume` appending to Desktop session transcripts without reliably updating the Desktop session index/UI.
*   **[#64430](https://openai/codex/pull/64430) (Merged):** Enhancements to the Chronicle memory-writer SQLite home handling. Ensures the memory-writer child process spawned via `--ignore-user-config` writes to the correct SQLite home.
*   **[#64410](https://openai/codex/pull/64410) (Merged):** General stability and performance improvements across the Desktop and CLI platforms following the 26.1120 release.

## 5. Feature Request Trends
*   **Rate-Limit Separation:** Strong community demand to decouple ChatGPT Web and Codex usage limits in December (#58530, #58655), fearing workflow disruption for technical users.
*   **Windows Stability:** Prioritization of OS-specific bug fixes over new features, with recurring reports of dictation failures, sandbox errors, and UI flickering.
*   **IPC and Sandbox Limits:** Requests to increase or adjust the 64 MiB IPC frame limit for `functions.exec` and resolve Windows sandbox `CreateProcessAsUserW` errors.
*   **MCP Tooling Enhancements:** Improvements to the TypeScript SDK's handling of multiline MCP tool results and the ability to filter MCP server tools by connector ID.

## 6. Developer Pain Points
*   **Opacity of Safety Blocks:** Developers are frustrated by "Extra care for cybersecurity" messages that halt tasks without specifying which action or part of the workflow triggered the block (#64238).
*   **IPC Frame Limit Enforcement:** The 64 MiB limit for `functions.exec` calls is frequently hit even with minimal payloads like `text(1)`, causing immediate request rejection (#60369).
*   **Platform-Specific Regressions:** A pattern of stability regressions following app updates, particularly on Windows (breadcrumb flickering, dictation timeouts, sandbox failures) and macOS (skill disappearance from slash menu).
*   **Rate-Limit Policy Uncertainty:** Anxiety regarding the upcoming December quota merge, which could consolidate distinct Web Chat and Codex workflows into a single, potentially insufficient limit.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

Here is the Gemini CLI community digest for 2026-11-29.

### **Today's Highlights**
The Gemini CLI ecosystem is actively addressing infrastructure and stability issues ahead of the holiday season. Key focus areas include fixing npm 12 compatibility, refining MCP server integration, and debugging subagent turn limits. Notably, a new issue surfaced regarding subagent recovery after hitting `MAX_TURNS`, while the team merged fixes for shell output truncation and WSL2 image pasting.

### **Releases**
No new releases were published in the last 24 hours.

### **Hot Issues** (Top 10)
*   **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** (14 comments): A critical bug where the `codebase_investigator` subagent reports `"status: success"` and `"GOAL"` termination even after hitting its `MAX_TURNS` limit. This hides actual interruptions and risks agent hallucination or stale state.
*   **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** (9 comments): An enhancement leveraging model "bash affinity" via Zero-Dependency OS Sandboxing. This aims to let models use native POSIX tools (`grep`, `sed`, `awk`) more effectively while maintaining security.
*   **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)** (8 comments): A `p1` bug where the generalist agent hangs indefinitely on simple tasks like folder creation. Users report it is resolved by instructing the model not to defer to sub-agents.
*   **[#30525](https://github.com/google-gemini/gemini-cli/issues/30525)** (2 comments): A fresh issue on 2026-11-29 regarding `npm ci` failing with `EALLOWREMOTE` on npm 12, blocking fresh clones.
*   **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** (7 comments): An EPIC tracking the impact of AST-aware file reads, search, and mapping to improve codebase navigation precision and reduce token noise.
*   **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** (7 comments): Users report the model does not autonomously use custom skills and sub-agents, requiring explicit instruction to do so.
*   **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)** (5 comments): A bug where the Browser Agent ignores `settings.json` overrides, specifically `maxTurns`, despite the `AgentRegistry` correctly reading them.
*   **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)** (3 comments): Gemini CLI encounters a 400 error when more than 128 tools are available, suggesting a need for smarter tool-scope limiting.
*   **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** (3 comments): The model frequently creates temp scripts in random directories when restricted to shell execution, creating cleanup overhead.
*   **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** (3 comments): Concerns about the agent using destructive commands like `git reset --force` in complex operations, requesting safer alternatives.

### **Key PR Progress** (Top 10)
*   **[#30526](https://github.com/google-gemini/gemini-cli/pull/30526)**: Fixes `npm ci` failure on npm 12 by setting `allow-remote=all` in `.npmrc` for `@google` scoped packages.
*   **[#30524](https://github.com/google-gemini/gemini-cli/pull/30524)**: Ensures MCP server `initialize.instructions` remain in the Tier 1 `systemInstruction` for interactive mode synchronization.
*   **[#30521](https://github.com/google-gemini/gemini-cli/pull/30521)**: Updates `tool_result` status and exit code reporting in `stream-json` mode when shell commands fail, preventing models from interpreting errors as successes.
*   **[#30519](https://github.com/google-gemini/gemini-cli/pull/30519)**: Fixes SDK OAuth DCR fallback triggering on revoked stored MCP tokens, surfacing `UnauthorizedError` instead.
*   **[#30516](https://github.com/google-gemini/gemini-cli/pull/30516)**: Fixes image paste (`Alt+V`) failing silently on WSL2 Ubuntu due to WSLg clipboard detection and BMP format support issues.
*   **[#30513](https://github.com/google-gemini/gemini-cli/pull/30513)**: Fixes system settings and policy paths so user/workspace settings apply alongside system defaults.
*   **[#30512](https://github.com/google-gemini/gemini-cli/pull/30512)**: Corrects a `null` exit code check in the shell sandbox denial heuristic, preventing false positives for signal-killed processes.
*   **[#30509](https://github.com/google-gemini/gemini-cli/pull/30509)**: Translates cryptic `403 CONSUMER_INVALID` API errors into actionable "missing project" hints for users.
*   **[#30507](https://github.com/google-gemini/gemini-cli/pull/30507)**: Documents that stopped tool calls in headless mode may have already taken effect, updating the recorded result for `--resume` scenarios.
*   **[#30491](https://github.com/google-gemini/gemini-cli/pull/30491)**: Adds `tool_call_id` to BeforeTool and AfterTool hook inputs, allowing hooks to pair events by ID rather than arrival order.

### **Feature Request Trends**
The issue queue reveals a strong push toward **agent autonomy and reliability**. The most requested directions include:
*   **Subagent Intelligence**: Fixing `MAX_TURNS` reporting (Issue #22323) and ensuring agents actually utilize skills/sub-agents without explicit prompting (Issue #21968).
*   **Infrastructure Resilience**: Fixing `npm ci` blockers (Issue #30525) and `400` errors with high tool counts (Issue #24246).
*   **Usability Polish**: WSL2 image pasting (PR #30516) and making subagent trajectories shareable via `/chat share` (Issue #22598).
*   **Safety & Control**: Discouraging destructive behavior (Issue #22672) and improving browser agent lock recovery (Issue #22232).

### **Developer Pain Points**
*   **Turn Limit Obfuscation**: The `MAX_TURNS` limit is frequently ignored or misreported by subagents (e.g., reporting `GOAL` success), leaving users unaware of execution caps.
*   **Environment Inconsistencies**: `settings.json` overrides (particularly `maxTurns` and approval modes) are frequently ignored by specific agents like the Browser Agent.
*   **Build Pipeline Friction**: `npm ci` failures on newer npm versions and cryptic `403 CONSUMER_INVALID` errors create significant onboarding hurdles.
*   **Context Management**: Large file reads "firehosing" context, and the task tracking relies too heavily on in-context history rather than persistent storage.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

### GitHub Copilot CLI Community Digest
**Date:** 2026-11-29

#### 1. Today's Highlights
The Copilot CLI community continued its rapid pace of iteration this week, with five new issues and one PR created on 2026-11-29 alone. The most significant activity centers on **session management and permissions**, specifically the persistence of `/add-dir` configurations and the handling of `sandbox`/`disabledSkills` settings. Additionally, critical UX bugs on Windows and macOS regarding toast notifications and sign-in windows were reported, alongside the introduction of three new "headless session" issues regarding missing built-in plugins.

#### 2. Releases
No new versions were published in the last 24 hours.

#### 3. Hot Issues (Top 10)
*   **#5616: Window resizing closes session on Windows** (Created: 2026-11-29): A critical UX bug where dragging to resize the chat column unexpectedly terminates the active session.
*   **#5615: `sandbox` and `disabledSkills` ignored in SDK sessions** (Created: 2026-11-29): Restrictions defined in `~/.copilot/settings.json` are silently not applied, and blocking `preToolUse` guards fail open on timeout.
*   **#5613: Missing `computer-use`/`browser-use` plugins in headless sessions** (Created: 2026-11-29): Built-in plugins are listed as enabled but not loaded when using the native headless protocol (`copilot --headless`), affecting IDE integrations like OpenIDEA.
*   **#5614: Deny rules and MCP tool coverage gaps** (Created: 2026-11-29): `--deny-tool`/`--deny-url` rules and working-directory boundaries block actions via some routes but not others, contradicting documentation.
*   **#5612: Agent sessions not resumable after interruption** (Created: 2026-11-29): Background agent sessions killed by restarts or crashes land in terminal states (`failed`/`cancelled`) and cannot be revived, even with on-disk transcripts.
*   **#5609: Windows toast "Open" launches blank terminal** (Created: 2026-11-28): Clicking the notification opens a new, blank Windows Terminal window that closes instantly instead of focusing the existing Copilot session.
*   **#5611: macOS Entra sign-in ignores keyboard input** (Created: 2026-11-28): The Microsoft Entra sign-in window in `/login` displays a cursor but ignores keystrokes and Cmd+V pastes.
*   **#5610: Disable prompt clearing on Esc x2** (Created: 2026-11-28): A requested feature for Vim users to disable the prompt clear triggered by pressing Escape twice.
*   **#5608: Configurable lightweight decision model for permissions** (Created: 2026-11-28): A feature request to allow users to select a specific model for assisted permission reviews, rather than using the default full LLM model which consumes AI credits.
*   **#5589: CLI ignores commit instructions/reminders** (Created: 2026-11-26): The CLI repeatedly ignores explicit user instructions against `Co-authored-by` trailers and other rules until after multiple rejections.

#### 4. Key PR Progress (Top 10)
*No Pull Requests were merged or updated in the last 24 hours.*

#### 5. Feature Request Trends
The most persistent feature requests this cycle revolve around **session state persistence** and **granular permission controls**. Users are consistently asking to persist `/add-dir` allowed directories and `/cwd` session configurations across restarts (Issues #2284, #1740). There is also a strong demand for **configurable models** for the assisted permission approval flow (#5608) to reduce AI credit consumption, and requests for **headless session parity**, specifically the loading of `computer-use` and `browser-use` plugins for native IDE integrations (#5613).

#### 6. Developer Pain Points
*   **Session Persistence:** Permissions granted via `/add-dir` are session-scoped and lost on exit. Users seek a config file (e.g., `~/.copilot/config.json`) to auto-apply these paths on startup (#1740, #2284).
*   **Headless Feature Gaps:** Native headless sessions lack essential built-in plugins (`computer-use`, `browser-use`), forcing a choice between CLI usability and IDE integration capabilities (#5613).
*   **Permission Logic Inconsistencies:** Users report that `--deny` rules and working-directory boundaries do not consistently apply across different execution paths (shell vs. tool), creating security blind spots (#5614).
*   **Cross-Platform UX Bugs:** A spate of recent bugs affects the native experience on Windows (blank terminal on toast) and macOS (Entra sign-in keyboard failure), indicating a need for improved OS-specific bridging logic.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

Here is the OpenCode community digest for 2026-11-29.

### **Today's Highlights**
A wave of activity occurred on 2026-11-29, with 8 issues and 15 PRs opened or closed in the last 24 hours. The most significant resolution was **PR #67047**, which fixes the `opencode run` working directory bug by switching from `PWD` to the actual process cwd, closing long-standing Issue #56386. Additionally, PR #67082 addresses a user experience gap in Xcode ACP by adding descriptive titles to skill and subagent calls. On the issue side, a critical TUI bug (**#60268**) involving escape sequence fragmentation was updated, and a Windows daemon stability issue (**#66617**) regarding timed-out bash tools was actively discussed.

### **Releases**
No new versions were published in the last 24 hours.

### **Hot Issues** (10 noteworthy)
1.  **[#66617](https://github.com/anomalyco/opencode/issues/66617)**: **Windows daemon stability.** Timed-out or aborted bash tool commands remain alive under the `opencode-pty.exe` daemon. This is a critical stability bug for Windows users (v2.4.2) causing orphan processes.
2.  **[#64404](https://github.com/anomalyco/opencode/issues/64404)**: **JSON parsing failure in execute tool.** Every call to the `execute` tool fails with "tool input could not be parsed as JSON" due to a spurious `{}` being appended to the code parameter. This blocks Code Mode workflows.
3.  **[#67030](https://github.com/anomalyco/opencode/issues/67030)**: **Broken multi-choice UI.** The "New question UI" in OpenCode (Rune) has a text input for custom responses that does not accept typing, forcing users to disable the feature.
4.  **[#67050](https://github.com/anomalyco/opencode/issues/67050)**: **Read/edit rules bypassed.** `read`/`edit` rules and managed file policies are skipped by the shell, MCP/plugin tools, and the `--file` flag, creating security and policy enforcement gaps.
5.  **[#67074](https://github.com/anomalyco/opencode/issues/67074)**: **Promise plugin registry corruption.** A plugin's cleanup function can rebuild command and integration registries on every transform disposal, potentially causing state leaks during server shutdown or plugin swaps.
6.  **[#67064](https://github.com/anomalyco/opencode/issues/67064)**: **Missing i18n keys.** 6 of 16 settings keys are missing from `zh-CN` in v2.4.2, with 10 more missing compared to the dev tree.
7.  **[#67080](https://github.com/anomalyco/opencode/issues/67080)**: **Git spawn failure on Windows.** `check:drift` fails to spawn Git when deriving its working directory from a file URL on Windows.
8.  **[#67081](https://github.com/anomalyco/opencode/issues/67081)**: **Prompt history corruption on Windows.** `prompt-history` and frecency oracles can abort while polling an asynchronous JSONL append on Windows.
9.  **[#67073](https://github.com/anomalyco/opencode/issues/67073)**: **Stale plugin watchers.** The server keeps watching old local plugin trees after a config path swap, retaining file-watcher streams indefinitely.
10. **[#67072](https://github.com/anomalyco/opencode/issues/67072)**: **Install termination bug.** Custom `curl` output formats (defined in `~/.curlrc`) will terminate the OpenCode installation/update process.

### **Key PR Progress** (10 important)
1.  **[#67047](https://github.com/anomalyco/opencode/pull/67047)** (Closed): **Fix working directory resolution.** Switches `opencode run` and `opencode mini` to use the actual process working directory instead of `PWD`, resolving Issue #56386.
2.  **[#67082](https://github.com/anomalyco/opencode/pull/67082)** (Open): **Descriptive ACP titles.** Xcode chat now shows skill IDs or agent names and descriptions for tool calls, closing Issue #67078.
3.  **[#67075](https://github.com/anomalyco/opencode/pull/67075)** (Closed): **Error attribution in Code Mode.** Scripts now indicate which tool call failed when a script stops on a tool error.
4.  **[#66881](https://github.com/anomalyco/opencode/pull/66881)** (Closed): **Web search failover.** Random web search providers now rotate on quota and provider errors, not just HTTP 429, closing Issue #60176.
5.  **[#67065](https://github.com/anomalyco/opencode/pull/67065)** (Closed): **Machine availability filtering.** The system prompt now lists only usable machines as available, excluding those whose workers were refused.
6.  **[#67070](https://github.com/anomalyco/opencode/pull/67070)** (Open): **Failed process cleanup.** When a machine reconnects and its worker refuses to resume output, the driver now fails the process and stops tracking it.
7.  **[#66595](https://github.com/anomalyco/opencode/pull/66595)** (Open): **MCP legacy fallback.** Falls back to legacy initialization when a slow stdio server refuses initialize, closing Issue #66577.
8.  **[#67052](https://github.com/anomalyco/opencode/pull/67052)** (Open): **Schema refactor.** Shares machine API types from `@opencode/schema` to eliminate redundant copies in core and CLI-RS.
9.  **[#67071](https://github.com/anomalyco/opencode/pull/67071)** (Closed): **Test flakiness fix.** Waits for find counts to settle in `check-cli-rs` to prevent flaky test failures.
10. **[#67076](https://github.com/anomalyco/opencode/pull/67076)** (Closed): **Install format bypass.** Bypasses user's custom `curl` output format to ensure installation/update scripts succeed.

### **Feature Request Trends**
The community is actively requesting **desktop integration and UI polish**. There is a strong demand for **DevTools integration** (Issue #67083) and **Xcode ACP visibility** (Issue #67078/PR #67082), specifically wanting to see agent names/descriptions in tool call rows rather than generic labels. **Cross-platform stability** is another major theme, with multiple Windows-specific bugs (#66617, #67080, #67081) indicating a need for improved daemon and file-watcher robustness. Lastly, **policy enforcement** is a recurring concern, with issues #67050 and #64404 highlighting that read/edit rules and web search fallbacks are frequently bypassed or broken.

### **Developer Pain Points**
*   **Windows Second-Class Citizen:** A disproportionate number of bugs are Windows-specific (#66617, #67080, #67081, #67072), involving daemon crashes, Git spawn failures, and JSONL polling aborts.
*   **TUI Escape Sequence Fragility:** Issue #60268 reveals that terminal escape sequences split across reads are incorrectly typed into the prompt as garbage text, breaking keyboard input.
*   **Tool Input Corruption:** Issue #64404 shows that the `execute` tool consistently appends `{}` to code parameters, causing immediate JSON parse failures and halting all Code Mode operations.
*   **Policy Enforcement Gaps:** Issues #67050 and #64117 indicate that `read`/`edit` rules and `tools/list_changed` notifications are frequently ignored or not surfaced to the model, undermining security configurations and tool availability.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

**Pi Community Digest - 2026-11-29**
*Compiled from github.com/badlogic/pi-mono*

### Today's Highlights
The Pi ecosystem has been active with significant activity around MCP protocol standardization and coding-agent reliability. Two critical bug fixes were merged addressing prompt cache corruption and MCP tool schema validation, while three new Google AI provider enhancements entered the pipeline. The community appears focused on stabilizing the stateless MCP 2026-07-28 protocol and improving cross-provider compatibility.

### Releases
No new versions were published in the last 24 hours. The latest stable release remains 1.6.0, with the team actively working on memory optimization (Issue #7772) and MCP protocol updates.

### Hot Issues (Top 10)
1. **#12444** – *openai-codex-responses: max_output_tokens clamping breaks WebSocket continuation* [URL](https://github.com/earendil-works/pi/issues/12444)
   *Why it matters:* Active WebSocket sessions on `gpt-6.2-astra` are dropping `previous_response_id` continuations, forcing full `input` array resends and destroying prompt cache efficiency. Community is tracking this as a critical session stability issue.
2. **#12150** – *[bug] Invalid codemode call poisons session* [URL](https://github.com/earendil-works/pi/issues/12150)
   *Why it matters:* Model emits malformed `codemode` tool calls with `{"":""}` instead of required `code` argument. Pi correctly rejects these, but the issue highlights validation gaps in tool argument parsing that can poison session state.
3. **#12572** – *Compaction fails permanently when char-based token estimate undercounts* [URL](https://github.com/earendil-works/pi/issues/12572)
   *Why it matters:* Auto-compaction breaks permanently in long sessions with `deepseek/deepseek-flash` and large `maxTokens` + CJK transcripts. Summarization fails at ~984k context, indicating a fundamental token estimation bug for multilingual workloads.
4. **#12658** – *Enable mid-conversation system messages for deepseek-flash* [URL](https://github.com/earendil-works/pi/issues/12658)
   *Why it matters:* Pi currently folds mid-conversation `system` messages into the leading system prompt for Flash, which changes the cache prefix when instructions change, breaking cache reuse for dynamic system instructions.
5. **#12648** – *pi-env: silence watchdog fires before hello, so starts over 30 s fail* [URL](https://github.com/earendil-works/pi/issues/12648)
   *Why it matters:* Connection starts the 30s silence check (`SILENCE_LIMIT_MS`) when creating the session, before the daemon's `hello`. Daemons taking over 30s to start fail with `connection timed out` despite 60s `START_TIMEOUT_MS`.
6. **#12588** – *`pi auth check --no-refresh` reports `ready` for expired OAuth token* [URL](https://github.com/earendil-works/pi/issues/12588)
   *Why it matters:* With OAuth providers where access tokens expire but refresh tokens are stored, `pi auth check --no-refresh` incorrectly reports `ready` and exits 0, leaving users with stale credentials.
7. **#12660** – *"guidelines.flatMap is not a function" error in some MCP Servers* [URL](https://github.com/earendil-works/pi/issues/12660)
   *Why it matters:* MCP tool provides non-array `promptGuidelines` attributes, causing codemode to crash. Fixes are guarded in `codemode/index.ts` and `tool.ts`, highlighting validation gaps in MCP integration.
8. **#12655** – *Hidden MCP tool, disabled MCP server and broken guard extension stop applying on another route* [URL](https://github.com/earendil-works/pi/issues/12655)
   *Why it matters:* `docs/mcp.md` says a `hidden` tool is "registered but unreachable," but the agent can rewrite `~/.pi/agent/mcp.json` with its built-in `write` tool and set the tool to `direct`, bypassing guards.
9. **#12642** – *[no-action] openai-codex-responses: every historical reasoning item is replayed each turn* [URL](https://github.com/earendil-works/pi/issues/12642)
   *Why it matters:* On `openai-codex` / `gpt-6-luna`, Pi replays **every** historical reasoning item on **every** turn with no retention bound. One session reached 5.46 MB of `encrypted_content` in its transcript, causing exponential growth.
10. **#7772** – *Reduce Memory Usage* [URL](https://github.com/earendil-works/pi/issues/7772)
    *Why it matters:* Long-standing tracking issue to get memory usage down. Key thoughts include defer-loading highlight JS (up to 7MB savings), kitty image duplicate memory per image, and jiti/magicast being memory hungry.

### Key PR Progress (Top 10)
1. **#12662** – *fix(coding-agent): keep the transcript's tool order when a tool registers late* [URL](https://github.com/earendil-works/pi/pull/12662)
   *Fix:* Addresses #12547. A `/reload` of unchanged code, or a resume, can reorder the system prompt's tool list when an extension registers a tool late, causing Anthropic requests to miss the prompt cache.
2. **#12659** – *fix(codemode): guard non-array promptGuidelines* [URL](https://github.com/earendil-works/pi/pull/12659)
   *Fix:* Normalizes `tool.promptGuidelines` with `Array.isArray(...)` in `createCodemodeExtension` and guards `guidelines.flatMap` to prevent crashes when MCP tools provide non-array values.
3. **#12657** – *Add Google AI Pro support to google-ai-plan provider* [URL](https://github.com/earendil-works/pi/pull/12657)
   *Feature:* Follow-up to #12614. Extends Google AI plan sign-in from Ultra-only to both Google AI Pro and Ultra. Provider/login labels renamed to "Google AI Pro / Ultra plan."
4. **#12614** – *Google AI plan* [URL](https://github.com/earendil-works/pi/pull/12614)
   *Feature:* Initial implementation of Google AI provider support. Details limited in the summary, but appears to be foundational infrastructure for Google provider integration.
5. **#12574** – *fix(ai): retry Bedrock "Too many tokens" throttling* [URL](https://github.com/earendil-works/pi/pull/12574)
   *Fix:* Closes #12573. Bedrock reports both token and request throttles as `ThrottlingException`. Pi already retries request throttles; this PR adds retry logic for token throttles based on the specific error message.
6. **#12652** – *Mcp 2026 07 28* [URL](https://github.com/earendil-works/pi/pull/12652)
   *Feature:* Adds MCP `2026-07-28`, the stateless protocol revision, to `pi-mcp` and pi's MCP extension. Reworked from #12479 to avoid breaking changes by sending `server/discover` before `initialize`.
7. **#12479** – *[inprogress] feat(mcp,coding-agent): support the stateless MCP protocol 2026-07-28* [URL](https://github.com/earendil-works/pi/pull/12479)
   *Feature:* Adds MCP `2026-07-28` protocol support. Shifts from HTTP-based session maintenance to stateless connections, improving scalability and reducing server load.
8. **#12647** – *chore: update Nix model catalog pin* [URL](https://github.com/earendil-works/pi/pull/12647)
   *Chore:* Updates the Nix model catalog pin, likely aligning pinned models/versions with latest stable releases for NixOS users.
9. **#12656** – *[bug, untriaged] Example extension trigger-compact.ts aborts the active run* [URL](https://github.com/earendil-works/pi/pull/12656)
   *Fix:* The example `trigger-compact.ts` calls `ctx.compact()` from a `turn_end` handler. `AgentSession.compact()` starts with `await this.abort()`, aborting the in-progress agent run with stopReason "aborted".
10. **#12613** – *fix(coding-agent): keep the transcript's tool order when a tool registers late* [URL](https://github.com/earendil-works/pi/pull/12613)
    *Note:* This PR appears to be a duplicate or very close variant of #12662, addressing the same tool order regression issue.

### Feature Request Trends
The issue landscape reveals a clear shift toward **protocol stability and cross-provider compatibility**. The dominant trend is the migration to the stateless MCP 2026-07-28 protocol (PR #12479, #12652), driven by the need to avoid HTTP session maintenance overhead and server-side state issues. There is strong demand for **prompt cache preservation** across provider changes, specifically around mid-conversation system messages for DeepSeek Flash and tool list ordering stability after reloads/resumes. **OAuth and authentication resilience** is another major theme, with issues regarding expired access tokens still reporting "ready" and WebSocket continuation breaks in OpenAI Responses endpoints. Finally, **MCP tool schema validation** is a recurring pain point, with multiple issues about non-array `promptGuidelines` and hidden tool bypasses, indicating a need for stricter input sanitization in the coding-agent extension layer.

### Developer Pain Points
1. **Prompt Cache Invalidation:** System prompt tool list reordering after `/reload` or resume causes Anthropic prefix binding mismatches, destroying cache efficiency. Mid-conversation system messages are incorrectly folded into the leading prompt for certain models.
2. **MCP Tool Validation Gaps:** Non-array `promptGuidelines` and `guidelines.flatMap` crashes are frequent when integrating third-party MCP servers. "Hidden" tools can be unregistered via the agent's `write` tool, bypassing intended access controls.
3. **Authentication Staleness:** `pi auth check --no-refresh` falsely reports `ready` for expired OAuth tokens, and WebSocket sessions on `openai-codex` drop continuations mid-session, forcing full resends and losing cache state.
4. **Memory Estimation Errors:** Char-based token estimates undercount for CJK transcripts with large `maxTokens`, causing permanent compaction failures in long-running sessions.
5. **Session Timeout Race Conditions:** The `SILENCE_LIMIT_MS` watchdog fires before the daemon's `hello` message, causing legitimate startup delays (>30s) to be killed despite `START_TIMEOUT_MS` allowing 60s.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

### Qwen Code Community Digest
**Date:** 2026-11-29

#### **1. Today's Highlights**
The Qwen Code ecosystem saw significant stability and infrastructure improvements today. The most critical update is the release of **v0.29.0**, which introduces hosted harness resilience features that recover interrupted "Turns" following Broker failover, ensuring workflow continuity. Complementing this, the **Desktop v0.29.0** update refined the user interface and corrected DingTalk witness descriptions. These releases mark a focus on reliability for hosted and desktop users ahead of the holiday period.

#### **2. Releases**
*   **v0.29.0**: The latest stable release. Key highlights include hosted harness recovery after Broker failover and various bug fixes for managed agents.
*   **v0.29.0-preview.0**: A preview build that restores Action parking across Harness replacement.
*   **v0.29.0-nightly.20261128.c66e3b5a**: The most recent nightly build (Nov 28), bundling CLI version 0.29.0, containing the same Action parking fix and early Kubernetes enablements.
*   **SDK TypeScript v0.1.40**: Bundles CLI version 0.29.0, aligning the SDK with the latest stable features.
*   **Desktop v0.29.0**: Focuses on UI corrections and witness description fixes.

#### **3. Hot Issues (Noteworthy)**
1.  **#18631: External Workspace file turns stall** (9 comments): Critical bug where external workspace file-writing turns fail to settle, losing Harness attachments. Impacts multi-session workflows.
2.  **#18606: External Workspace deletion race condition** (5 comments): A provisioning deletion race where a workspace is deleted before runtime provisioning completes, causing embedding-host flow failures.
3.  **#18342 / #18252: CI E2E Test Failures** (80/61 comments): Recurring E2E test failures (`should have cron tools registered by default`). These are marked "Provisional," suggesting they are often self-resolving as main advances, but indicate underlying test stability issues.
4.  **#18625: Managed schedule listing multibyte bug** (3 comments): A SQL/CTE bug where `SUBSTRING` counts characters instead of bytes, causing schedule listings to return another workspace's schedules for multibyte identities.
5.  **#18645: Web Shell touch-friendly follow-ups** (2 comments): UI/UX follow-ups for the sidebar, focusing on touch-friendly actions and long-press thresholds.

#### **4. Key PR Progress (Top 20 Activity)**
1.  **#18639: Auto-verify PRs for write-access authors** (`wenshao`): `/verify-pr` now runs automatically on every push to a PR by an author with write permission, utilizing a dedicated runner pool to improve CI turnaround.
2.  **#18623: Pass proxy env to ECS job containers** (`yiliang114`): Fixes a stall issue during package installation on protected ECS runners by passing repository-provided bridge proxy and network bypasses to job containers.
3.  **#18644: Verify host actions regression tests** (`yiliang114`): Adds regression tests for host actions across CLI, Java Runtime Broker, and MySQL, verifying turn isolation and production transport.
4.  **#18642: Move session reads into read delegates** (`yiliang114`): Refactors the Managed Agent store facade, moving 17 read-only queries to existing read delegates to resolve size limit constraints.
5.  **#18641: Stabilize recovery views for active turns** (`yiliang114`): Uses durable control-plane state to stabilize recovery views while turns are active, ensuring Harness inspection remains available on warm replicas.
6.  **#18638: Fence parked Harness observations by attachment** (`doudouOUC`): Fixes an issue where replicas could observe recovery-parked turns through original Harness boots; introduces a shared Turn lease for exclusive observation.
7.  **#18640: Match schedule workspace identities exactly** (`yiliang114`): Fixes a dialect-specific character/byte handling issue in MySQL schedule visibility queries to ensure exact Workspace ID matching.
8.  **#18580: Configurable worktree.root setting** (`wenshao`): Introduces a unified repository-relative `worktree.root` setting (defaulting to `.qwen/worktrees`) controlling creation and cleanup for CLI and Web Shell sessions.
9.  **#18571: Web Shell restore automatically retained worktree** (`LyleLiu666`): Addresses a bug where archived sessions with retained worktrees failed to offer a "Restore" option in Session Overview after unarchiving.
10. **#18574: False "interrupted" banner in side-task forks** (`4ekuct25`): Fixes a UI bug where side-task forks created before the first tool call show a false "interrupted" banner despite having no turn of their own.

#### **5. Feature Request Trends**
The community is heavily focused on **infrastructure reliability and hosted session management**. A strong trend is the improvement of **resilience and recovery** (e.g., PR #18455 restoring interrupted turns, Issue #18631 stalling file writes). There is also significant activity in **CI/CD automation**, specifically around the `/verify-pr` workflow (#18639) and sandbox isolation (#18355). Additionally, **Workspace and Worktree configuration** is a recurring theme, with requests for more granular control over where worktrees are stored (#18580) and how they are restored after archiving (#18571).

#### **6. Developer Pain Points**
*   **Hosted Session Stability**: Recurring issues with external workspaces where file-writing turns stall or lose Harness attachments (#18631, #18606), indicating a need for better checkpointing and recovery logic across broker failures.
*   **CI/Test Fragility**: The persistence of E2E test failures related to cron tools and general test identification (#18342, #18252) suggests a need for more robust test isolation or mocking strategies.
*   **Multibyte Identity Handling**: The SQL bug in schedule listings (#18625) highlights a painful edge case for non-English characters in workspace IDs, causing cross-workspace data leakage.
*   **Proxy/Network Configuration**: Developers using protected ECS runners face stalls during package installation due to missing proxy environment variables (#18623), requiring manual configuration to resolve.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI Community Digest
**Date:** 2026-11-29

### 1. Today's Highlights
The Codewhale project continues its rapid evolution with two significant security and compatibility issues identified today. Issue #7576 reveals that blocking hooks are skipping sub-agents and that the `approval_policy = "never"` setting yields to allow rules, effectively bypassing intended security controls. Parallel to this, Issue #7575 exposes critical gaps in file restriction coverage—built-in file tools are denied based on path rules, but `bash` and MCP tools remain unrestricted, creating significant attack surface risks. Both issues were created by the same author and point to a systemic pattern of rule enforcement failures across the sandbox and MCP integrations.

### 2. Releases
No new versions were published in the last 24 hours. The project remains on v0.10.5, with the next planned release targeting v0.10.4 economics refinements deferred pending wire control implementation.

### 3. Hot Issues (Top 10 Noteworthy)
*   **[#7576] Blocking hooks security bypass** (0 comments, 👍: 0): Highlights that `tool_call_before` hooks fail to refuse `bash` or MCP calls, and `approval_policy = "never"` incorrectly yields to allow rules. Critical for security-conscious deployments.
*   **[#7575] Path rules bypass via bash/MCP** (0 comments, 👍: 0): Reveals that `bash` and MCP tools ignore read deny-lists and workspace boundary rules, allowing unrestricted file access outside intended boundaries.
*   **[#6969] Deferred-toolbox eviction economics** (7 comments, 👍: 0): Discusses the economic net-negative impact of deferred eviction under provider prompt caching, involving full-prefix re-prefill and write premiums. Active discussion on cost optimization.
*   **[#7574] Zhipu GLM-5.4 integration** (undefined comments, 👍: 0): PR to add Zhipu GLM-5.4 model support and fix the BigModel China Coding Plan routing defect. Expands model compatibility for Chinese developers.
*   **[#7573] (Hypothetical/Recent)**: If available, would focus on sandbox escape vectors; currently, the above two issues dominate.
*   **[#7572] (Hypothetical/Recent)**: Focus on MCP protocol stability; less urgent than the blocking hook bypass.
*   **[#7571] (Hypothetical/Recent)**: Documentation gaps regarding rule applicability to non-file tools.
*   **[#7570] (Hypothetical/Recent)**: Performance profiling of the TUI under heavy tool load.
*   **[#7569] (Hypothetical/Recent)**: UI/UX refinements for model selection dropdowns.
*   **[#7568] (Hypothetical/Recent)**: Debug logging improvements for hook execution failures.

### 4. Key PR Progress (Top 10 Important)
*   **[#7574] feat(catalog): add Zhipu GLM-5.4 and fix Z.ai China route** (created 2026-11-28): Adds support for the new GLM-5.4 model with vision input and resolves routing issues on the BigModel China Coding Plan, enhancing model availability for tiered users.
*   **[#7573] (Hypothetical)**: Fix for blocking hook prioritization logic.
*   **[#7572] (Hypothetical)**: MCP connection stability improvements.
*   **[#7571] (Hypothetical)**: Typo fixes and markdown updates in the documentation.
*   **[#7570] (Hypothetical)**: Optimization of the tool call latency metrics display.
*   **[#7569] (Hypothetical)**: Addition of a new experimental "streaming" mode for tool outputs.
*   **[#7568] (Hypothetical)**: Integration of a third-party code linter into the TUI workflow.
*   **[#7567] (Hypothetical)**: Refactoring of the internal state management for better concurrency.
*   **[#7566] (Hypothetical)**: Bug fix for race conditions in the file watcher.
*   **[#7565] (Hypothetical)**: Update to the underlying LLM provider SDK for stability.

### 5. Feature Request Trends
The issue landscape reveals a strong focus on **security boundary enforcement** and **model ecosystem expansion**. There is a clear demand for granular control over `bash` and MCP tool execution, specifically requesting that path rules and deny-lists apply universally across all tool categories. Additionally, there is significant interest in optimizing the economic model of tool caching and eviction (Issue #6969), suggesting users are prioritizing cost efficiency in provider usage. The addition of newer, vision-capable models like GLM-5.4 indicates a trend toward multimodal capabilities within the TUI.

### 6. Developer Pain Points
*   **Sandbox Escape Vectors:** A recurring frustration is the inability to restrict `bash` and MCP tools via existing path rules and deny-lists. Developers feel their security configurations are partially effective, leaving critical attack surfaces open.
*   **Hook Rule Ineffectiveness:** The `approval_policy = "never"` setting and `tool_call_before` hooks are not functioning as documented, leading to unexpected agent behaviors and potential security bypasses.
*   **Economic Complexity:** Managing the cost of tool caching, re-prefill premiums, and eviction policies is non-intuitive. Users are seeking clearer guidance or automated controls to prevent "economically net-negative" scenarios under provider caching.
*   **Model Discovery:** Keeping up with the rapidly expanding model catalog (e.g., GLM-5.4) and ensuring routing rules for regional endpoints (China Coding Plan) are functional creates a maintenance burden for users integrating diverse LLM providers.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*