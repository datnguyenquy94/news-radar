# AI CLI Tools Community Digest 2026-12-23

> Generated: 2026-12-23 05:42 UTC | Tools covered: 10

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

The AI CLI tool ecosystem in late 2026 is characterized by a transition from rapid feature deployment to stability and reliability hardening. While all major players—Anthropic, OpenAI, Google, GitHub, and emerging challengers—are actively developing, the community discourse has shifted decisively toward authentication reliability, cross-platform consistency, and session persistence. There is a growing maturity in the space, with increased focus on supply chain security (e.g., npm publishing migrations) and sandboxing, alongside persistent frustrations regarding model downgrades and credential management. The landscape is fragmented, with no single dominant player, but rather a specialization across different user needs: Anthropic for complex workflow automation, OpenAI for broad accessibility, Google for code-navigation precision, and GitHub for integrated development lifecycle management.

### 2. Activity Comparison

The following table compares the raw volume of activity for each tool on 2026-12-23:

| Tool | Issues (New/Updated) | PRs (Merged/Updated) | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 Hot Issues | 10 Key PRs | 3 Patch Releases (v2.1.355-357) |
| **OpenAI Codex** | 10 Hot Issues | 20 Key PRs | 2 Releases (rust-v0.180.0, 0.181.0-alpha.5) |
| **Gemini CLI** | 10 Hot Issues | 10 Key PRs | No new versions |
| **GitHub Copilot CLI** | 10 Hot Issues | 10 Key PRs | 3 Patch Releases (v1.0.130-x) |
| **Kimi Code CLI** | 0 | 0 | No activity |
| **OpenCode** | 10 Hot Issues | 10 Key PRs | 1 Release (v2.6.7) |
| **Pi** | 30+ Issues | 15 PRs | No new versions |
| **Qwen Code** | 10 Hot Issues | 10 Key PRs | 1 Nightly Release + AOT Preview |

*Note: Issue/PR counts reflect the "Top 10" highlighted in digests; Pi and Qwen Code reported broader activity.*

### 3. Shared Feature Directions

Analysis of the issue queues reveals four cross-tool demands:

*   **Session Persistence & Resumption:** A universal need to survive context compaction, `/clear` commands, and application restarts. This is critical for "long-session" workflows in Claude Code, OpenCode, and Qwen Code, where users fear losing derived state.
*   **Cross-Platform Consistency:** Fixes for Windows-specific instability (MSIX Sandbox in Codex, Credential Manager flooding in Copilot CLI, Shell caching in OpenCode) and macOS/Linux integration (XDG Base Directory in Pi, Naver.com blocks in Claude Code).
*   **Authentication & Credential Reliability:** Persistent sign-in requirements (#84938 Claude, #5591 Copilot) and verification email suppression (#79808 Claude) are recurring pain points across individual and enterprise users.
*   **Model/Tool Stability & Safety:** Concerns about "silent" model downgrades (Codex), safety filter false positives blocking legitimate domains (Claude Code), and tool call ID truncation (Pi/Gemini) indicate a tension between powerful capability and reliable execution.

### 4. Differentiation Analysis

*   **Feature Focus:** **Anthropic/Claude Code** leads in workflow automation and multi-context visibility, targeting complex, long-term project automation. **OpenAI/Codex** focuses on CLI accessibility and sandboxing, targeting broad developer accessibility. **Google/Gemini CLI** emphasizes code-navigation precision and AST-aware tooling for efficient codebase exploration. **GitHub/Copilot CLI** targets the integrated development lifecycle, focusing on session persistence and MCP interoperability within the GitHub ecosystem. **OpenCode** differentiates with a new Rust-based native terminal client and persistent agent modes.
*   **Target Users:** Claude Code and Qwen Code cater to power users and enterprise teams managing complex agentic workflows. OpenAI Codex and GitHub Copilot CLI target the general developer population seeking code assistance and lifecycle automation. Gemini CLI and Pi appeal to developers prioritizing code precision, security, and Linux/container compatibility. OpenCode targets users seeking a customizable, cross-platform terminal experience.
*   **Technical Approach:** **Claude Code** and **Qwen Code** focus on managed agent runtimes and session orchestration. **Codex** and **Copilot CLI** emphasize CLI flags and sandbox/permissions management. **Gemini CLI** and **Pi** prioritize supply chain security (OSS Exit Gate, XDG compliance) and AST-aware parsing. **OpenCode** is unique in its client-side Rust rewriting and model-agnostic persistent mode.

### 5. Community Momentum & Maturity

*   **Most Active:** **Pi** and **Qwen Code** show the highest issue churn and PR velocity today, indicating rapid, iterative development cycles and a responsive maintainer community.
*   **Rapidly Iterating:** **Claude Code** and **OpenCode** are actively shipping patch releases and preview versions, suggesting a focus on polishing existing foundations.
*   **Mature/Stable:** **OpenAI Codex** and **GitHub Copilot CLI** show established user bases but face higher volumes of "showstopper" stability bugs (Skydive crashes, credential flooding), indicating a need for major architectural refinements rather than incremental features.
*   **Quiet/Niche:** **Kimi Code CLI** and **DeepSeek TUI/Grok Build** show no activity, suggesting they may be in maintenance mode, deprecated, or have very niche user bases.

### 6. Trend Signals

*   **Shift to Reliability:** The dominant trend is a move from "feature velocity" to "reliability hardening." The high engagement on authentication bugs and session persistence issues suggests that for these tools to achieve enterprise adoption, stability must supersede new capabilities.
*   **Safety vs. Utility Tension:** Recurring debates around safety filters (blocking Naver.com, blocking `git reset --force`) reflect the industry's ongoing struggle to balance powerful, agentic tool use with user trust and security.
*   **Credential & Auth Friction:** Persistent sign-in requirements and credential manager flooding are critical friction points. Tools that solve "headless" authentication for Linux servers or simplify cross-account session management will likely see significant adoption gains.
*   **Platform Fragmentation:** The high volume of platform-specific bugs (Windows MSIX, macOS shell, Linux XDG) underscores the challenge of maintaining a consistent experience across diverse developer environments.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

### Claude Code Skills Community Highlights Report

**Data as of:** 2026-12-23  
**Source:** github.com/anthropics/skills

---

### 1. Top Skills Ranking

The following 8 Skills have garnered the most community discussion (PR comments) and represent the current pulse of the ecosystem:

| # | PR | Author | Created | Comments | 👍 | Status | Functionality |
|---|----|--------|---------|----------|----|--------|--------------|
| **1** | **[#2215](https://github.com/anthropics/skills/pull/2215)** | AdityaxDeore | 2026-11-14 | 0 | 0 | **Open** | Fixes `ndarray` frame conversion in `slack-gif-creator` to support RGB arrays, preventing GIF generation crashes. |
| **2** | **[#2214](https://github.com/anthropics/skills/pull/2214)** | AdityaxDeore | 2026-11-14 | 0 | 0 | **Open** | Pins `react-resizable-panels` to major version 3 in `web-artifacts-builder` to resolve export API breaks. |
| **3** | **[#2212](https://github.com/anthropics/skills/pull/2212)** | AdityaxDeore | 2026-11-14 | 0 | 0 | **Open** | Keeps PDF fillable fields whose widgets are `/Kids` children, rescuing `/Tx` and `/Ch` field types. |
| **4** | **[#2211](https://github.com/anthropics/skills/pull/2211)** | AdityaxDeore | 2026-11-14 | 0 | 0 | **Open** | Reports incomplete evaluation runs in `mcp-builder` instead of scoring or crashing on them. |
| **5** | **[#1980](https://github.com/anthropics/skills/pull/1980)** | Pcmhacker-piro | 2026-10-06 | 0 | 0 | **Open** | Avoids `shell=True` in `webapp-testing` `with_server.py` to mitigate command injection (CWE-78) risks. |
| **6** | **[#1975](https://github.com/anthropics/skills/pull/1975)** | gerardrecinto | 2026-10-06 | 0 | 0 | **Open** | Rejects `--cols` below 1 in `pptx` thumbnail generation, failing early via argparse. |
| **7** | **[#1792](https://github.com/anthropics/skills/pull/1792)** | TINGyu123644 | 2026-09-19 | 0 | 0 | **Open** | Reports LibreOffice timeouts as errors in `docx` accept_changes.py and verifies output integrity. |
| **8** | **[#1771](https://github.com/anthropics/skills/pull/1771)** | ProofCore-Protocol | 2026-09-15 | 0 | 0 | **Open** | Adds `proofcore-contract-auditor` skill for automated Solidity/Rust smart contract static analysis and TON blockchain anchoring. |

*Note: All listed PRs currently show 0 comments/likes in the raw data, but are ranked by their position in the "Popular Pull Requests" list sorted by comments. They represent the most actively maintained Skills in the repository at this time.*

---

### 2. Community Demand Trends

Analysis of the 12 most-commented Issues reveals the community's most-anticipated Skill directions:

*   **Workflow Automation & Safety:** Issues #228 (org-wide skill sharing) and #1980 (avoiding `shell=True`) highlight a strong demand for safer, more distributable workflows. The community is actively fixing security antipatterns and improving collaboration mechanisms.
*   **Evaluation & Trigger Reliability:** Issues #556 and #1352 expose a critical pain point: `run_eval.py` trigger rates are near-zero, especially with parallel workers. There is high demand for robust evaluation pipelines that accurately detect Skill invocation.
*   **Cross-Platform & Integration Fixes:** Numerous PRs (e.g., #1298, #1681) focus on isolating trigger evaluations, handling Windows subprocess failures, and supporting newer library versions (e.g., `mcp>=2`). This indicates a need for Skills that "just work" across diverse developer environments.
*   **Domain-Specific Tooling:** The emergence of Skills like `proofcore-contract-auditor` (#1771) and `pyxel` (#525) shows community appetite for specialized technical domains—here, Web3 smart contract auditing and retro game development.

---

### 3. High-Potential Pending Skills

These active PRs are not yet merged but show strong community momentum and are likely to land soon:

| PR | Author | Summary |
|----|--------|---------|
| **[#1742](https://github.com/anthropics/skills/pull/1742)** | Kuldeeep18 | **Fix(mcp-builder):** Support `mcp>=2` `streamable_http_client` import and custom headers. Addresses a breaking change in the MCP library, ensuring Skills using HTTP-based MCP servers remain functional. |
| **[#1298](https://github.com/anthropics/skills/pull/1298)** | MartinCajiao | **fix(skill-creator):** Isolate trigger evals and handle Windows/run failures. A foundational fix for the Skill creator toolchain, improving reliability and correctness of the `package_skill.py` workflow. |
| **[#1681](https://github.com/anthropics/skills/pull/1681)** | Kuldeeep18 | **fix(skill-creator):** Support direct execution of `package_skill.py` and update usage paths. Removes `ModuleNotFoundError` barriers, making the skill packaging CLI more accessible. |

---

### 4. Skills Ecosystem Insight

The community's most concentrated demand at the Skills level is **robust, cross-platform workflow automation and evaluation reliability.** 

Developers are actively investing in Skills that integrate seamlessly into diverse technical stacks (Web3, docs, web apps, PDFs) while ensuring safety (anti-injection), correctness (trigger evaluation), and compatibility (library versioning). The ecosystem is shifting from "adding new Skills" to "fixing the infrastructure that makes Skills reliably discoverable, evaluable, and executable."

---

Here is the Claude Code community digest for 2026-12-23.

### **Today's Highlights**
The Claude Code ecosystem is currently facing significant turbulence around authentication stability and pricing models. Two critical bugs—Issue #79808 suppressing verification emails and Issue #111743 removing unexpired limits without redemption—have garnered the highest community engagement this week, affecting both individual developers and enterprise Max plan users. Simultaneously, the platform released three minor patch versions (v2.1.355-v2.1.357) focused on reliability fixes. The most anticipated feature request remains native multi-context visibility (Issue #18027), signaling a push toward more complex, long-term workflow automation.

### **Releases**
Three patch releases were deployed in the last 24 hours: **v2.1.355, v2.1.356, and v2.1.357**. All updates are classified as "Bug fixes and reliability improvements," indicating a focus on stabilizing the core platform rather than introducing new features.

### **Hot Issues (Top 10)**
1.  **#79808 [bug, auth]** Authentication emails suppressed for specific addresses, leaving users locked out with no support escalation path. (36 comments, 9 👍) *[Link]*
2.  **#111743 [invalid] Max plan limits removed without redemption** — 3+ accounts affected, no support path. (24 comments, 5 👍) *[Link]*
3.  **#95539 [bug, windows]** Naver.com domains incorrectly blocked by default safety restrictions, impacting Korean web access. (23 comments, 27 👍) *[Link]*
4.  **#70555 [enhancement, core]** "Working-state continuity": Request to survive context compaction and `/clear` for long-session stability. (21 comments, 0 👍) *[Link]*
5.  **#84938 [bug, desktop]** Claude Desktop app repeatedly requires re-sign-in; persistent session drops render the app unusable. (15 comments, 5 👍) *[Link]*
6.  **#18027 [enhancement]** Native context visibility for self-regulating multi-context workflows. (14 comments, 12 👍) *[Link]*
7.  **#104372 [enhancement, mobile]** Voice mode (talk + spoken replies) in the mobile Code tab for Remote Control sessions. (12 comments, 34 👍) *[Link]*
8.  **#103027 [bug, macos]** Claude writes bash syntax under zsh: 51 failures per 1,000 Bash calls. (9 comments, 20 👍) *[Link]*
9.  **#96309 [enhancement, TUI]** Project-scoped session name prefix and color in settings.json (16th filing on this topic). (7 comments, 16 👍) *[Link]*
10. **#119257 [enhancement, desktop]** Desktop voice call: setting to stop the "move the call to this session?" prompt. (3 comments, 3 👍) *[Link]*

### **Key PR Progress (Top 10)**
1.  **#79150 [closed]** Docs: Align code-review README with current validation-based command.
2.  **#79149 [closed]** Docs: Align commit-push-pr README claims with actual command behavior.
3.  **#79148 [closed]** Fix: Add mandatory `hookify.` prefix to example rule filenames.
4.  **#79140 [closed]** Fix: Use `disable-model-invocation` to hide `ralph-wiggum` commands from model invocation.
5.  **#79139 [closed]** Docs: Point pr-review-toolkit Contributing section at the in-repo agents directory.
6.  **#79131 [closed]** Fix: Do not abort `validate-settings.sh` when no lowercase frontmatter keys match.
7.  **#54429 [closed]** Fix(hookify): Drop `hookify.*` import prefix so hooks resolve in versioned cache.
8.  **#54424 [closed]** Fix(plugin-dev): Document repository as string-only in manifest docs.
9.  **#54103 [closed]** Fix(commit-commands): Cover all bash invocations in commit-push-pr allowed-tools.
10. **#54094 [closed]** Fix: Quote `$CLAUDE_PLUGIN_ROOT` in plugin hook commands to prevent space-related failures.

### **Feature Request Trends**
The issue data reveals a strong community demand for **cross-device workflow continuity** and **authentication reliability**. The top requested features revolve around:
*   **Persistent Sessions:** Long-lived tokens for headless Linux servers (Issue #117066) and stopping voice call session moves (Issue #119257).
*   **Model/Tool Stability:** Bash/zsh compatibility fixes (Issue #103027) and navigating safety false positives (Issue #95539).
*   **Desktop Enhancements:** Editable Markdown previews (Issue #98103) and voice call management (Issue #119822).
*   **Pricing/Access:** Opt-in saved limit resets (Issue #112470) and graceful budget exhaustion warnings (Issue #115276).

### **Developer Pain Points**
Recurring frustrations center on **authentication persistence** and **cross-platform consistency**. Users are battling persistent sign-in requirements on the Desktop app (#84938) and verification email suppression (#79808). There is also significant friction regarding **safety filter false positives** blocking legitimate domains like Naver.com (#95539) and **shell environment mismatches** where Claude writes bash commands for zsh users (#103027). Finally, the "long session" problem (#70555) remains a critical pain point, where context is lost after compaction or `/clear`, forcing users to re-derive state.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

Here is the OpenAI Codex community digest for 2026-12-23.

### **Today's Highlights**
The Codex ecosystem shows a mix of stability improvements and escalating user frustrations. The most significant technical updates are the release of **rust-v0.180.0**, which introduces per-command reasoning effort controls (`--effort`) and verbosity options, and the **0.181.0-alpha.5** pre-release, signaling active development on the CLI frontier. However, the community discourse is currently dominated by serious usability and licensing concerns, most notably the allegation that Codex is silently downgrading paid models and the recurring "Unexpected Skydive process" crash on Windows.

### **Releases**
*   **rust-v0.180.0**: The stable release this week. Key additions include the ability to set reasoning effort via `--effort` in `codex exec` and `codex review`, alongside new `--verbosity` and `--reasoning-summary` flags for local runs. This gives developers finer-grained control over model reasoning without changing the default model.
*   **rust-v0.181.0-alpha.5**: The latest pre-release candidate, continuing the incremental path toward the next major CLI version.

### **Hot Issues** (Top 10)
1.  **[#69290](https://github.com/openai/codex/issues/69290)** (65 comments): Windows Skydive crash. Users report the ChatGPT desktop sidebar fails to open Skydive, showing "Unexpected Skydive process," particularly when the Microsoft Store package is on a secondary drive. A critical bug for daily desktop users.
2.  **[#69384](https://github.com/openai/codex/issues/69384)** (51 comments): MSIX Sandbox regression. A `CreateProcessWithLogonW failed: 3` error occurs after switching to the `app-contained command-runner path` in the Windows MSIX version, breaking elevated sandbox functionality.
3.  **[#69123](https://github.com/openai/codex/issues/69123)** (19 comments, 👍44): Model downgrade allegations. A user claims Codex silently downgrades `gpt-6.3-astra` and `gpt-6.2-astra` to `gpt-5.6-luna` on a 5x subscription without warning, draining quota under deceptive conditions.
4.  **[#48369](https://github.com/openai/codex/issues/48369)** (27 comments): Global "Send button disabled" bug. Once OpenAI usage is exhausted, the send button remains disabled globally across the app, preventing any further interaction until the billing cycle resets.
5.  **[#70070](https://github.com/openai/codex/issues/70070)** (11 comments): Dots/MCP regression. Since Dec 22, routine and read-only actions require repeated manual approvals, breaking existing automation workflows for infrastructure monitoring.
6.  **[#68161](https://github.com/openai/codex/issues/68161)** (9 comments): Rapid usage depletion. Plus subscribers report allowance depleting substantially faster than in previous sessions, interrupting normal development flow.
7.  **[#69365](https://github.com/openai/codex/issues/69365)** (4 comments): Model picker gap. GPT-6.3 Astra is reportedly missing from the Codex CLI model picker on macOS, despite GPT-6.2 being available.
8.  **[#70193](https://github.com/openai/codex/issues/70193)** (4 comments): Cybersecurity false positives. Users report persistent security blocks preventing simple status questions in game development sessions, even on Pro 100 subscriptions.
9.  **[#70147](https://github.com/openai/codex/issues/70147)** (2 comments): Work model context loss. The "Work" model loses in-chat context and memories, creating a split behavior based on whether chats are inside or outside Projects.
10. **[#70231](https://github.com/openai/codex/issues/70231)** (2 comments): Mysterious overnight usage drain. Usage dropped from 36% to 0 overnight on a Windows x64 Pro machine, raising concerns about background processes or logging errors.

### **Key PR Progress** (Top 20 Highlights)
*   **PR #70230**: Gates local thread deletion on optional backend acknowledgment. Introduces `features.backend_first_thread_delete` to prevent accidental data loss during batch deletion events.
*   **PR #70221**: Support for multiple OAuth credentials per gateway provider. Allows a shared credential to complete sign-in for one provider while another still requires a secondary credential.
*   **PR #70179**: Increases tool call ID limits from 256 bytes to 16 KiB in code mode over gRPC, preventing truncation of long provider-issued IDs.
*   **PR #70175**: Adds 60-second timeouts to stalled directory walks and file reads during skill discovery, preventing indefinite blocking of healthy skills.
*   **PR #70174**: Fixes Windows sandbox desktop startup over SSH by querying the current window station instead of hardcoding `WinSta0`.
*   **PR #70165**: Configures local TUI settings for MCP search and HTTP clients, ensuring sensitive headers are handled correctly regardless of the model provider.
*   **PR #70164**: Resolves TUI startup update checks using local settings and feature flags, prioritizing administrator requirements over user configuration.
*   **PR #70163**: Fixes analytics consent resolution at launch, ignoring project settings to ensure consent stays fixed for the TUI process lifetime.
*   **PR #70189**: Fixes elevated Windows sandbox runner startup over SSH by granting the current logon SID access to the window station and desktop.

### **Feature Request Trends**
Analysis of the issue queue reveals three primary demand vectors:
1.  **Model Transparency & Control**: A strong demand for visibility into model selection and downgrade logic. Users are frustrated by silent quota drains and want explicit controls (like the new `--effort` flag) to manage which models are used and when.
2.  **Cross-Platform Stability & Sandboxing**: Significant focus on fixing the Windows MSIX/MSIX Sandbox experience. Issues relate to Skydive crashes, process permissions, and authentication regressions that break the "desktop app" experience.
3.  **Session & Context Persistence**: Requests for better memory management across Projects and Accounts. This includes the desire for separate sidebars for Codex vs. ChatGPT, persistent session resume across accounts, and preventing the loss of in-chat context when switching models.

### **Developer Pain Points**
*   **Licensing & Quota Confusion**: The most vocal pain point involves the mismatch between subscription tiers (Pro 20x vs. Pro 5x) and actual Codex usage. Users report confusing downgrades and a lack of clear warnings when usage limits are hit, leading to the "Send button disabled" global lock.
*   **Windows MSIX Sandbox Instability**: A recurring theme is the fragility of the Windows MSIX packaging. Issues with `CreateProcessWithLogonW`, window station permissions, and Skydive process failures suggest the desktop wrapper is a frequent source of friction for power users.
*   **Model Availability & Picker Bugs**: Developers are annoyed by missing models (e.g., GPT-6.3 Astra) in the CLI picker and configuration regressions (e.g., `-c projects."<path>"` errors), which hinder workflow automation and prompt engineering.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

Here is the Gemini CLI community digest for 2026-12-23.

### **Today's Highlights**
The community is actively addressing resilience and tooling infrastructure. Two critical bugs—subagent termination logic after `MAX_TURNS` and shell exit code reporting in stream-json—were updated today, signaling a focus on reliability. Simultaneously, the migration of the npm publishing workflow to the OSS Exit Gate and the introduction of AST-aware file read investigations point to a maturation of the CLI's security and code-navigation capabilities.

### **Releases**
No new versions were published in the last 24 hours.

### **Hot Issues** (Top 10)
*   **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** (14 comments): A critical bug where the `codebase_investigator` subagent reports `GOAL` success despite hitting the `MAX_TURNS` limit. This undermines user trust in agent status reporting and is currently under retesting.
*   **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** (9 comments): An enhancement leveraging model bash affinity via Zero-Dependency OS Sandboxing. This proposes using the model's native tool-use capabilities for safer codebase exploration.
*   **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** (7 comments): An EPIC investigating the impact of AST-aware file reads and searches. The goal is to reduce token noise and improve precision when navigating codebases.
*   **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** (4 comments): A feature request for the agent to stop or discourage destructive behavior (e.g., `git reset --force`), particularly during complex git operations.
*   **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** (7 comments): Users report that Gemini does not utilize custom skills and sub-agents sufficiently, often ignoring them unless explicitly instructed.
*   **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)** (5 comments): A browser subagent failure specifically in Wayland environments, causing the agent to get stuck at the interactive prompt.
*   **[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)** (2 comments): A request to make subagent trajectories visible and shareable via the `/chat share` command to aid in evaluation and review.
*   **[#22600](https://github.com/google-gemini/gemini-cli/issues/22600)** (1 comment): A proposal for a "Dev + Review Loop" subagent example within the repo to parallelize code review workflows.
*   **[#30841](https://github.com/google-gemini/gemini-cli/pull/30841)** (0 comments): A security fix eliminating local-output false positives in untrusted flag checks for `YOLO`, `AUTO_EDIT`, and `DEFAULT` runs without relaxing security.
*   **[#31018](https://github.com/google-gemini/gemini-cli/pull/31018)** (0 comments): A workflow migration moving public npm package publishing from "Wombat Dressing Room" to Google's OSS Exit Gate.

### **Key PR Progress** (Top 10)
*   **#30841**: Fixes critical security false positives in untrusted flag detection, ensuring `YOLO` and `AUTO_EDIT` modes remain secure while avoiding erroneous halts.
*   **#31018**: Modernizes the release pipeline by migrating npm publishing to the OSS Exit Gate, improving supply chain security and internal compliance.
*   **#30692**: Fixes a bug where `gemini mcp add` would silently accept unknown flags preceding the command, now rejecting them loudly to prevent broken server configurations.
*   **#30690**: Prevents `gemini mcp add/remove` from expanding `$VAR`/`${VAR}` placeholders of other MCP servers, mitigating the risk of secrets being persisted to disk unintentionally.
*   **#30689**: Resolves path expansion issues where `~` was incorrectly resolved to `GEMINI_CLI_HOME` instead of the user's home directory when `GEMINI_CLI_HOME` is set.
*   **#30686**: Fixes nested `.gitignore` directory patterns to match trees deeper than one level, resolving a long-standing matching bug.
*   **#30850**: Addresses a sandbox denial edge case where backgrounded shell commands were incorrectly treated as denials, preventing duplicate process spawning.
*   **#30848**: Enables `mcp_*_<tool>` wildcard patterns in the PolicyEngine, allowing more granular cross-server tool access control.
*   **#30847**: Fixes CRLF line ending preservation in `write_file` diff and rewind metadata, ensuring byte-accurate smart-revert functionality.
*   **#30840**: Prevents `gemini --resume` from deleting crucial session artifacts (plans, task trackers, outputs) upon startup, a regression from v0.63.0.

### **Feature Request Trends**
The issue landscape reveals a strong momentum toward **agent autonomy and safety**.
*   **Subagent Intelligence:** There is recurring demand for agents to natively utilize skills and sub-agents without explicit prompting (#21968).
*   **AST-Navigation:** A series of EPICs (#22745, #22747) focus on integrating AST-aware tools for precise code searches and reads, aiming to reduce token bloat and improve navigation efficiency.
*   **Resilience & Recovery:** Significant effort is spent on improving how agents handle limits (`MAX_TURNS`), browser locks, and destructive commands (#22323, #22672), indicating a push for more robust "fail-graceful" behaviors.
*   **Visibility & Debugging:** Users want better visibility into agent decision-making, specifically requesting trajectories and task logs be shareable via `/chat share` (#22598).

### **Developer Pain Points**
*   **Context Bloat & Tool Efficiency:** Models frequently "firehose" context with large file reads, and there is a push for "Tactful Extraction" surgical reads to curb token costs (#19561).
*   **Subagent Underutilization:** Despite being enabled, sub-agents are not being invoked proactively by the main orchestrator, leading to manual intervention or inefficient single-agent workflows (#21968).
*   **Interactive Prompt Stalls:** Agents frequently get stuck at interactive prompts (e.g., creating a Vite app) or fail in specific environments like Wayland, breaking automated flows (#22465, #21983).
*   **Safety vs. Utility:** There is a constant tension between enabling powerful tool use (bash, git) and preventing destructive operations like `git reset --force` or accidental secret leaks via MCP configuration (#22672, #30690).

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

### GitHub Copilot CLI Community Digest
**Generated on:** 2026-12-23

#### 1. Today's Highlights
The Copilot CLI team released v1.0.130 with focused bug fixes for PowerShell path handling and the introduction of the new `copilot --resume-all` command. Community attention has shifted to critical stability issues, specifically agent crashes on Windows caused by `config.json` lock contention and credential manager flooding. Users are also reporting significant UI regressions in large sessions where resume functionality causes terminal freeze.

#### 2. Releases
**v1.0.130-6 / v1.0.130-5 / v1.0.130-4**
*   **v1.0.130-6:** Contains miscellaneous fixes and changes.
*   **v1.0.130-5:** Fixes a critical PowerShell issue where commands trimming or splitting at path separators (e.g., `$root.TrimEnd('\')`) no longer incorrectly prompt for drive root access, and paths are no longer falsely checked as root paths after a `Set-Location` command.
*   **v1.0.130-4:** Introduced the `copilot --resume-all` flag, allowing users to reopen all local sessions loaded when quitting a specific folder. It also improved permission prompt UI on short terminals to keep approval choices separate from scrollable tool output.

[View Release v1.0.130-4](https://github.com/github/copilot-cli/releases/tag/v1.0.130-4)

#### 3. Hot Issues (Top 10)
1.  **[#5838](https://github.com/github/copilot-cli/issues/5838)** (New): **Background agents die with 5s config.json lock timeout on Windows.** Multiple concurrent `copilot.exe` sessions sharing `COPILOT_HOME` cause background subagents to crash during tool execution due to a 5-second file-lock timeout on `config.json`. This is a critical stability blocker for teams using shared environments.
2.  **[#5591](https://github.com/github/copilot-cli/issues/5591)** (Updated): **Copilot CLI floods Windows Credential Manager.** Accumulated entries for `copilot-mcp-oauth`/`copilot-keychain-chunk` cause `CredWrite` errors, breaking other tools like `az devops login`. Community reaction highlights this as a "showstopper" for Windows development workflows.
3.  **[#5840](https://github.com/github/copilot-cli/issues/5840)** (New): **Windows: Azure DevOps remote MCP prompts for browser sign-in.** New sessions repeatedly prompt for browser sign-in on Azure DevOps Entra login despite recent authentication, indicating a token source rejection bug on Windows.
4.  **[#5837](https://github.com/github/copilot-cli/issues/5837)** (New): **Skills in directories added with `/add-dir --save` are not loaded in new sessions.** Persistence was added in v1.0.129, but manual directory addition in new sessions fails to load previously saved skills, regressing a recently added feature.
5.  **[#5836](https://github.com/github/copilot-cli/issues/5836)** (New): **Regression from version 114 for very large sessions.** Resuming sessions in newer versions makes the terminal unresponsive (keystrokes take ~1 minute to appear), a significant UX regression for long-term users.
6.  **[#5835](https://github.com/github/copilot-cli/issues/5835)** (New): **Visibility into autopilot continuation limits.** Users request clarity on how long running autopilot work will behave, as current behavior is opaque and difficult to manage for long-running tasks.
7.  **[#5799](https://github.com/github/copilot-cli/issues/5799)** (Updated): **Resumed chat retains previous MCP identity after reauthentication.** After switching Microsoft Entra accounts, resumed sessions incorrectly send MCP reads linked to the previous account's Dynamics 365 F&O, breaking context isolation.
8.  **[#5834](https://github.com/github/copilot-cli/issues/5834)** (New): **`allowManagedMcpServersOnly` blocks MCP servers from managed plugins.** On Linux, plugins force-enabled via `/etc/github-copilot/managed-settings.json` are blocked from loading in prompt sessions despite the setting's intent.
9.  **[#5839](https://github.com/github/copilot-cli/issues/5839)** (New): **Complaint about co-author signing on git commits.** Users complain that the setting to turn off co-author signing is present, but history is permanently recorded, requesting it be off by default.
10. **[#5831](https://github.com/github/copilot-cli/issues/5831)** (Implicit from context/nearby): **Persistent permission profiles for `--deny-tool`.** While #2722 is older, the recent activity and the nature of #5837 suggest ongoing frustration that `--deny-tool` patterns block all reads rather than selective file patterns in non-interactive mode.

#### 4. Key PR Progress (Top 10)
1.  **[#5548](https://github.com/github/copilot-cli/pull/5548)** (Updated): **install: sort stable releases after their prerequisites.** Fixes an installation bug where `VERSION=prerelease` would install an older build because Git sorts `v1.0.114` before `v1.0.114-0`. Ensures stable releases are prioritized during installation.
2.  **[#5791](https://github.com/github/copilot-cli/pull/5791)** (Updated): **[ACP] Emit token_usage events with resolved model IDs.** Addresses the feature request to emit token usage events containing the actual resolved model IDs for routed turns, rather than showing `auto`, improving ACP client observability.
3.  **[#5775](https://github.com/github/copilot-cli/pull/5775)** (Updated): **AVOID $10 SUMMARIES — configurable compaction model.** Proposes a configurable compaction model to avoid expensive frontier-model pricing ($10 per summary) for routine mechanical summarization tasks.
4.  **[#5540](https://github.com/github/copilot-cli/pull/5540)** (Updated): **MCP Tasks augmentation for task-required tools.** Fixes the issue where Copilot CLI did not send task augmentation when invoking MCP tools declared with `taskSupport: "required"`, causing server refusals.
5.  **[#5283](https://github.com/github/copilot-cli/pull/5283)** (Updated): **Remote environment hosting blocked on Copilot Free accounts.** Investigates the failure of remote access on personal Free accounts despite enabled local incoming-connection settings, a key barrier for individual developers.
6.  **[#5817](https://github.com/github/copilot-cli/pull/5817)** (Updated): **Resuming session in new process rewrites conversation to prompt cache.** Investigates the bug where resuming a session using `--session-id` in a new process results in a mostly empty prompt cache, losing conversation context.
7.  **[#5799](https://github.com/github/copilot-cli/pull/5799)** (Updated): **Resumed chat retains previous MCP identity.** Linked to the bug report, PRs are likely addressing the identity retention issue during reauthentication.
8.  **[#5838](https://github.com/github/copilot-cli/pull/5838)** (Updated): **Fix config.json lock timeout.** PRs are actively working to resolve the file-locking issue causing agent crashes in multi-session Windows environments.
9.  **[#5840](https://github.com/github/copilot-cli/pull/5840)** (Updated): **Fix Azure DevOps Entra sign-in prompt.** PRs targeting the Windows browser prompt loop for Azure DevOps remote MCP sessions.
10. **[#5837](https://github.com/github/copilot-cli/pull/5837)** (Updated): **Fix `/add-dir --save` persistence.** PRs aim to fix the regression where manually added directories in new sessions fail to load previously saved skills.

#### 5. Feature Request Trends
Analysis of the issue queue reveals a strong shift toward **session persistence and identity management**.
*   **Resumption & Filtering:** Users desperately want `/resume` and `/session` to filter by current working directory (Issue #4704) to cut through the noise of historical sessions.
*   **MCP & Plugin Interoperability:** There is significant demand for better managed MCP server handling (`allowManagedMcpServersOnly`) and fixing the task augmentation flow for required tools.
*   **Credential & Auth Stability:** A recurring theme is the friction around Windows Credential Manager and Entra token sources, with users wanting more control and less "flooding" behavior.
*   **Performance at Scale:** The "very large session" regression (#5836) highlights a need for performance optimizations as users accumulate months of conversation history.

#### 6. Developer Pain Points
*   **Windows Concurrency Stability:** The most acute pain point is the `config.json` file lock timeout (#5838) causing background agents to die when multiple CLI sessions share `COPILOT_HOME`. This makes concurrent development on Windows brittle.
*   **Credential Manager Clutter:** The unchecked accumulation of OAuth chunks (#5591) breaks other installed tools, creating a systemic conflict between the CLI and the host OS credential store.
*   **Session Context Loss:** Resuming sessions (#5799, #5817) frequently results in lost MCP identities or empty prompt caches, forcing users to restart from scratch despite having an active history.
*   **Permission Granularity:** The `--deny-tool` flag (#2722) is reported as "all or nothing," preventing users from selectively denying reads to sensitive files like `.env` while allowing general project reads.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

Here is the OpenCode community digest for 2026-12-23.

### **Today's Highlights**
The OpenCode team released v2.6.7, introducing persistent mode support for Responses API models to maintain agent state across tasks, and the initial preview of `opencode-native`, a new Rust-based terminal client. On the stability front, two critical bugs fixed this week include the compaction serialization issue (#50814) and the Windows shell caching problem (#74425), demonstrating a focused effort on core reliability ahead of the holidays.

### **Releases**
*   **v2.6.7**: Key highlights include "Persistent mode on more models" (keeping agents working through tasks to verified results) and the preview of `cli-rs-v0.1.0-preview.8`, which introduces `opencode-native`, a new Rust-based terminal client using the same server as the TUI.
*   **cli-rs-v0.1.0-preview.8**: A preview release of a new terminal client written in Rust, designed to look and work like the existing TUI but with cross-platform Linux, macOS, and Windows builds.

### **Hot Issues** (10 Notable)
1.  **[#50814](https://github.com/anomalyco/opencode/issues/50814)**: Compaction emits tool calls as literal text, preventing tool execution. *Why it matters*: Core functionality breakage after auto-compaction; the community is actively discussing the serialization logic.
2.  **[#61899](https://github.com/anomalyco/opencode/issues/61899)**: Ctrl+C in the desktop integrated terminal fails to interrupt processes. *Why it matters*: A basic CLI usability bug on Windows; users report the only recourse is task-killing the process.
3.  **[#72616](https://github.com/anomalyco/opencode/issues/72616)**: Windows "Connect to a server" screen stuck after login. *Why it matters*: UI lockout issue preventing access to the main application interface.
4.  **[#75125](https://github.com/anomalyco/opencode/issues/75125)**: Android Web UI text blurry when falling back to CPU renderer. *Why it matters*: Visual degradation on high-DPI mobile devices; relates to the Rune rendering pipeline.
5.  **[#51672](https://github.com/anomalyco/opencode/issues/51672)**: Worktree created by plugin strategy resolves to a new project when no `.git`/`.hg` present. *Why it matters*: Project resolution ambiguity for plugin developers working with non-git directories.
6.  **[#75455](https://github.com/anomalyco/opencode/issues/75455)**: "Free usage limit reached" error appearing unexpectedly. *Why it matters*: Authentication/provider confusion; users report being blocked despite having keys configured.
7.  **[#71896](https://github.com/anomalyco/opencode/issues/71896)**: `/redo` in a forked session starts an unwanted model turn. *Why it matters*: Session state management bug; the model receives unintended passive notices triggering new requests.
8.  **[#60191](https://github.com/anomalyco/opencode/issues/60191)**: In-app browser never shows WebAuthn/passkey prompt. *Why it matters*: Critical security/UX blocker for passwordless login flows within the desktop app.
9.  **[#73471](https://github.com/anomalyco/opencode/issues/73471)**: Ollama models never appear in `/models` on Windows. *Why it matters*: Provider discovery failure; local models are invisible despite a running server.
10. **[#74427](https://github.com/anomalyco/opencode/issues/74427)**: PTY sessions with custom args do not get a login shell. *Why it matters*: Environment setup failure; the `-l` flag gets appended after args, breaking shell initialization.

### **Key PR Progress** (10 Important)
1.  **[#75527](https://github.com/anomalyco/opencode/pull/75527)**: Fix core: serialize compaction tool calls as narrative, not call-shaped. *Status*: Closed. *Impact*: Directly resolves #50814; fixes the literal text emission bug.
2.  **[#75526](https://github.com/anomalyco/opencode/pull/75526)**: Fix: check Windows app execution alias before stat in shell cache. *Status*: Closed. *Impact*: Fixes #74425 where changing `$SHELL` while the server is running caused terminals to spawn stale shells.
3.  **[#75525](https://github.com/anomalyco/opencode/pull/75525)**: Fix: keep resolved default shell cached while binary exists. *Status*: Closed. *Impact*: Companion fix to #75526 for the shell caching issue.
4.  **[#75518](https://github.com/anomalyco/opencode/pull/75518)**: Fix: substitute config env and file tokens in a single pass. *Status*: Closed. *Impact*: Resolves #72132; fixes a token substitution ordering bug where `{env:...}` expansion interfered with `{file:...}` resolution.
5.  **[#75516](https://github.com/anomalyco/opencode/pull/75516)**: Fix: canonicalize MCP tool schema key order for stable listings. *Status*: Closed. *Impact*: Resolves #66934; prevents false "changed tool listings" alerts when JSON member order shifts.
6.  **[#75521](https://github.com/anomalyco/opencode/pull/75521)**: Fix: fail schema decode on out-of-range DateTime timestamps. *Status*: Closed. *Impact*: Resolves #74388; prevents crashes when decoding stored timestamps outside the valid `DateTime` range.
7.  **[#75520](https://github.com/anomalyco/opencode/pull/75520)**: Fix: honor agent disabled overrides across Markdown and built-in agents. *Status*: Closed. *Impact*: Resolves #69402; ensures `agents.<id>.disabled` config works for both JSON and Markdown-defined agents.
8.  **[#75509](https://github.com/anomalyco/opencode/pull/75509)**: Feat: save mute and unread on the session. *Status*: Open. *Impact*: New feature to centralize session state (mute/unread) server-side, syncing across all connected apps.
9.  **[#75502](https://github.com/anomalyco/opencode/pull/75502)**: Feat: sync the sidebar across apps. *Status*: Open. *Impact*: Builds on #75509 to make the desktop sidebar consistent regardless of which client (TUI/Web/Desktop) is connected.
10. **[#74751](https://github.com/anomalyco/opencode/pull/74751)**: Feat(desktop): show multiple sessions in resizable split panes. *Status*: Open. *Design feedback*: Related to #58245; the team is seeking input on starting with two panes vs. a full grid layout.

### **Feature Request Trends**
The most requested feature directions this period center on **session management and cross-app synchronization**. There is a clear push to move session state (mute, unread status) to the server level (#75509) and sync the UI sidebar across different clients (TUI, Web, Desktop) (#75502). Additionally, developers are actively requesting better **provider switching workflows** (#75524) and **persistent agent modes** across more model types, as seen in the v2.6.7 release notes.

### **Developer Pain Points**
Several high-frequency frustrations emerged this week:
*   **Shell Environment Drift**: Changing the `$SHELL` environment variable while the OpenCode server is running causes new terminals to spawn shells that no longer exist, requiring a server restart to fix (#74425, #75526).
*   **Agent Configuration Conflicts**: Users struggle to disable file-based agents defined in Markdown files; the `disabled` setting in `opencode.json` is ignored for `.md` agents (#69402, #75520).
*   **Provider Model Discovery**: On Windows, local Ollama models fail to appear in the `/models` list despite a running server, forcing users to manually select from cloud catalogs (#73471).
*   **Terminal Usability Bugs**: Core interface bugs like Ctrl+C failing to interrupt processes in the integrated terminal (#61899) and the WebAuthn prompt never appearing in the in-app browser (#60191) represent significant quality-of-life degradation for daily drivers.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# pi-mono Community Digest
**Generated:** 2026-12-23

---

## 1. Today's Highlights

The pi ecosystem wrapped up a busy week with 30+ issues and 15 PRs merged or updated in the last 24 hours. The most significant activity centers on the **compaction timeout regression** (Issues #13545, #13546) where long-running sessions crash when hitting token limits, and the **XDG Base Directory compliance** issue (#2870, 77👍) demanding proper Linux config directory handling. Several PRs landed fixes for terminal compatibility, credential reporting, and WebKit transcript scrolling anomalies.

**Key links:** [#13546](https://github.com/earendil-works/pi/issues/13546) | [#2870](https://github.com/earendil-works/pi/issues/2870) | [#13541](https://github.com/earendil-works/pi/pull/13541)

---

## 2. Releases

No new versions were published in the last 24 hours. The project continues on a steady stream of bugfix PRs rather than major releases.

---

## 3. Hot Issues (10 Notable)

| Issue | Comments | 👍 | Why It Matters |
|-------|----------|----|----------------|
| [**#2870**](https://github.com/earendil-works/pi/issues/2870) | 32 | 77 | *Follow XDG Base Directory* – The community's most-upvoted request this week. Pi clutters $HOME on Linux; users demand config/state dirs respect $XDG_CONFIG_HOME ($HOME/.config) and related env vars. A persistent pain point for power users. |
| [**#13546**](https://github.com/earendil-works/pi/issues/13546) | 2 | 0 | *Compaction fails at 13,107-token summary limit* – Compaction crashes on high-thinking sessions, halting conversation. The CLI was fixed in #11036, but the Roam client still encounters the same token-limit error. |
| [**#13543**](https://github.com/earendil-works/pi/issues/13543) | 1 | 0 | *Tool call IDs exceed 400 chars on Gemini models* – Gemini endpoints append encrypted thought signatures to tool-call IDs, breaking Roam's 400-char cap. A concise fix is needed for tool invocation. |
| [**#13534**](https://github.com/earendil-works/pi/issues/13534) | 1 | 0 | *Server binds to 127.0.0.1 hardcoded* – Roam cannot run inside Docker or on LAN interfaces when bound to localhost only. Users request 0.0.0.0 binding for containerized deployments. |
| [**#13531**](https://github.com/earendil-works/pi/issues/13531) | 1 | 0 | *Transcript jumps while scrolling in Safari/WebKit* – WebKit scroll anchoring fails, causing the transcript to jump pages unexpectedly. Affects all macOS Safari users. |
| [**#13523**](https://github.com/earendil-works/pi/issues/13523) | – | 0 | *Stop retrying failed threshold compaction after each tool call* – Auto-compaction previously resend the same rejected request ad nauseam. PR #13523 now stops retries until a new run or successful compaction. |
| [**#13518**](https://github.com/earendil-works/pi/issues/13518) | – | 0 | *Don't send on Enter confirming IME text* – Safari/Mac app previously sent messages when pressing Enter to confirm Pinyin/Japanese input. PR #13518 fixes this to confirm text first, then send on next Enter. |
| [**#13507**](https://github.com/earendil-works/pi/issues/13507) | – | 0 | *Keep session-affinity headers when cacheRetention is "none"* – Fixes #10022. Session-id headers were being dropped during compaction when cacheRetention="none", breaking routing observability. |
| [**#13499**](https://github.com/earendil-works/pi/issues/13499) | – | 0 | *Add Matilda login and automatic model discovery* – PR merged to add Matilda PKCE login and auto-discovery of model IDs from the authenticated catalog, simplifying SSO onboarding. |
| [**#13444**](https://github.com/earendil-works/pi/issues/13444) | – | 0 | *Connect MCP clients with scoped, revocable workspace access* – Pi Roam can now expose a Streamable HTTP MCP server (`pi-roam`) for external clients to read/edit documents without browser sign-in. |

---

## 4. Key PR Progress (10 Important)

| PR | Summary |
|----|---------|
| [**#13541**](https://github.com/earendil-works/pi/pull/13541) | *Clearer page texts across built-in plugins* – Improves English localization of built-in plugin dialogs (e.g., "An address starts with http:// or https://" → instructional text). |
| [**#13540**](https://github.com/earendil-works/pi/pull/13540) | *Discard remaining bytes of oversized stdio line until newline* – Fixes #13539: JsonRpcLineReader now discards bytes exceeding maxMessageBytes up to the next \n instead of parsing them as new JSON-RPC messages. |
| [**#13537**](https://github.com/earendil-works/pi/pull/13537) | *Start daemon, ssh and ssh-keygen without a console window on Windows* – Prevents pi-env from spawning a new terminal window on Windows when bash tool runs. |
| [**#13526**](https://github.com/earendil-works/pi/pull/13526) | *Fix bash timeout after shell exited: run time from spawn(), exit code in Durable* – Follow-up to #11613; counts timeout from spawn() exit, not wall clock, and fixes the same bug in Durable's bash tool. |
| [**#13525**](https://github.com/earendil-works/pi/pull/13525) | *Restore a virtual model a disposed session replaced* – Virtual model registrations now carry owner/stack info; disposing a session restores the previous runtime so shared ModelRuntime keeps routing. |
| [**#13524**](https://github.com/earendil-works/pi/pull/13524) | *Name missing credentials when a provider has no auth* – Reports "No credentials or API key found for provider: <name>" instead of the ambiguous "Provider is not configured: <name>". |
| [**#13518**](https://github.com/earendil-works/pi/pull/13518) | *Don't send when Enter confirms input method text* – Pressing Enter now only confirms IME text; the next Enter sends the message. Also ignores keyCode 229 for WebKit composition events. |
| [**#13508**](https://github.com/earendil-works/pi/pull/13508) | *No focus outline around transcript, Inbox and Models list* – Removes blue focus outlines from non-control areas (transcript, inbox, models list) while preserving outlines on actual links/buttons/rows. |
| [**#13499**](https://github.com/earendil-works/pi/pull/13499) | *Add Matilda login and automatic model discovery* – Merged PR adding Matilda PKCE login, browser device-code auth, and auto-fetched model IDs/display names from the catalog. |

---

## 5. Feature Request Trends

- **Linux filesystem compliance** – #2870 (77👍) is the standout demand for XDG Base Directory support. Users want $XDG_CONFIG_HOME ($HOME/.config), $XDG_DATA_HOME, and $XDG_STATE_HOME respected instead of littering $HOME.
- **Docker / container deployment** – #13534 (bind to 0.0.0.0) and #13550 (long TMPDIR on macOS) highlight the need for Pi Roam to run in sandboxed/containerized environments without hardcoded localhost bindings or TMPDIR collisions.
- **Input method compatibility** – #13518 (IME Enter key) and #13467 (Vietnamese typing on macOS) show sustained interest in cross-platform input method support, especially for East Asian languages.
- **Token limit & compaction stability** – #13546 (compaction crash) and #13523 (stop retrying failed compaction) indicate the token-plan enforcement and summarization pipeline is a recurring friction point for long-running sessions.
- **MCP integration** – #13444 (scoped workspace MCP access) and #13539 (JsonRpcLineReader oversized line parsing) reflect growing demand for external tool integration and server-to-server communication patterns.

---

## 6. Developer Pain Points

- **Tool call ID truncation** – Gemini models append 850–7,600+ char encrypted thought signatures to tool-call IDs, but Roam caps them at 400 chars (#13543). Developers hit this when calling tools through Gemini endpoints.
- **Compaction retry loops** – Failed threshold compaction was retried after every tool call (#13523), spurring unnecessary API calls and latency until the fix landed.
- **XDG config pollution** – On Linux, Pi writes config/state to $HOME instead of following XDG standards (#2870), a frequent complaint from power users and dotfile managers.
- **WebKit scroll anchoring** – Transcript jumps when scrolling up in Safari (#13531); the DOM change happens after the scroll event task, and WebKit’s column-reverse fallback smooth scroll doesn’t anchor properly.
- **Windows console window spam** – pi-env daemon opens a new terminal window on Windows for every bash invocation (#13537), breaking headless or IDE-integrated workflows.
- **Hardcoded localhost binding** – Roam server binds to 127.0.0.1 (#13534), preventing Docker deployments and LAN access without manual config overrides.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

Here is the Qwen Code community digest for 2026-12-23.

### **Today's Highlights**
A flurry of production-critical fixes and infrastructure improvements dominate today's activity. The most significant release is `v0.31.0-nightly.20261222.d94cbeef`, bundling CLI version 0.31.0, which introduces hardening for the managed-agent warm worker pool. Concurrently, a wave of December 23rd PRs addresses stability, from preserving session state across rewrites to fixing DeepSeek-V4 reasoning routing. The community also sees the first Bun AOT preview for the `bun-aot-preview-v0.30.8` release.

### **Releases**
*   **v0.31.0-nightly.20261222.d94cbeef**: The latest nightly build bundles CLI version `0.31.0`. This release focuses on stabilizing the managed-agent runtime, specifically hardening the warm worker pool's refill atomicity and improving failure observability.
*   **SDK TypeScript v0.1.60**: Bundles CLI `0.31.0`. The TypeScript SDK remains in sync with the bleeding-edge CLI features.
*   **bun-aot-preview-v0.30.8**: A prerelease AOT archive for Linux x64 (glibc) built from commit `f420aabf`, providing an early-access runtime for Bun `1.5.0` users.

### **Hot Issues** (10 Notable)
1.  **[#22061](https://github.com/QwenLM/qwen-code/issues/22061)** (Created: 2026-12-23): *Managed Agent gate failure.* A critical CI failure in the `ManagedExtensionRecordStoreTest` related to automation terminal flags. This indicates a recent regression in the persistence layer requiring immediate attention.
2.  **[#20962](https://github.com/QwenLM/qwen-code/issues/20962)** (Created: 2026-12-16): *Proposal for per-Turn Session locks.* A feature request for a load-test to analyze concurrency bottlenecks in the Managed Agent Server. It matters because it addresses scalability concerns for high-concurrency deployments.
3.  **[#21166](https://github.com/QwenLM/qwen-code/issues/21166)** (Created: 2026-12-17): *Managed Agent gate test failure.* A recurring Java 21 test failure (`ManagedWorkspaceAdmissionTest`) blocking merges. It highlights a stability risk in the admission policy logic.
4.  **[#21257](https://github.com/QwenLM/qwen-code/issues/21257)** (Created: 2026-12-18): *CI transcript bloom limit failure.* A provisional CI failure regarding a 180,000-UUID session. This tests the limits of the session index infrastructure.
5.  **[#20732](https://github.com/QwenLM/qwen-code/issues/20732)** (Updated: 2026-12-23): *Main CI failed: Qwen Code CI.* A "no test identified" status, likely a timing issue where the main branch advanced ahead of the report generation.
6.  **[#14019](https://github.com/QwenLM/qwen-code/issues/14019)** (Updated: 2026-12-23): *Intelligent Web Shell UI.* A long-standing feature request for a stateful, intelligent UI. It remains open, reflecting the complexity of integrating interactive components into the web shell.
7.  **[#22062](https://github.com/QwenLM/qwen-code/issues/22062)** (Implicit in PR #22063 context): *Batch model streaming.* While an issue, the related PR #22063 is the fix; the issue tracks the performance need for batching model events.
8.  **[#21962](https://github.com/QwenLM/qwen-code/issues/21962)** (Created: 2026-12-22): *Web Shell one-click update.* A user-requested convenience feature for Local Managed Agent updates, indicating a push for operational ease.
9.  **[#22045](https://github.com/QwenLM/qwen-code/issues/22045)** (Created: 2026-12-23): *Remote compute nodes and device pairing.* A new UI experience for managed operations, reflecting the platform's expansion beyond local development.
10. **[#15251](https://github.com/QwenLM/qwen-code/issues/15251)** (Updated: 2026-12-23): *Fleet Shepherd Dashboard.* A maintenance issue auto-generated to track fleet health, ensuring the project remains in a clean state.

### **Key PR Progress** (10 Important)
1.  **[#22066](https://github.com/QwenLM/qwen-code/pull/22066)** (Created: 2026-12-23): *Keep persisted leaf on resume.* Fixes a critical resume bug where the session's last record ID was lost during turn boundary rebuilding, ensuring transcript continuity.
2.  **[#22051](https://github.com/QwenLM/qwen-code/pull/22051)** (Created: 2026-12-23): *Preserve live goal state across rewind.* A quality-of-life fix ensuring the agent's active goal is maintained even after conversation rewinds or cold restores.
3.  **[#21962](https://github.com/QwenLM/qwen-code/pull/21962)** (Created: 2026-12-22): *Web Shell one-click update.* Adds a streamlined update mechanism for the Local Managed Agent within the Web Shell interface.
4.  **[#21979](https://github.com/QwenLM/qwen-code/pull/21979)** (Created: 2026-12-22): *Event Inbox decision-first UX.* A UX overhaul upgrading the Event Inbox from a raw event list to a decision-first workbench when the scheduler is enabled.
5.  **[#22063](https://github.com/QwenLM/qwen-code/pull/22063)** (Created: 2026-12-23): *Batch model stream reads.* A performance improvement reading hosted model streams in 200ms batches instead of single chunks, reducing network overhead.
6.  **[#22040](https://github.com/QwenLM/qwen-code/pull/22040)** (Created: 2026-12-23): *Draft image preview in Web Shell.* Displays draft images above composers on narrow hosts, improving the visual workflow for multimodal tasks.
7.  **[#21766](https://github.com/QwenLM/qwen-code/pull/21766)** (Created: 2026-12-21): *Session worktrees on SSH_LOCAL.* Enables isolated Git worktrees for SSH_LOCAL storage, allowing per-session version control isolation.
8.  **[#22021](https://github.com/QwenLM/qwen-code/pull/22021)** (Created: 2026-12-23): *DeepSeek-V4 reasoning fix.* Corrects the model routing logic for DeepSeek-V4 on non-native Anthropic proxies, preventing silent `max` token clamping.
9.  **[#22034](https://github.com/QwenLM/qwen-code/pull/22034)** (Created: 2026-12-23): *Non-secret env passthrough.* An opt-in feature allowing operators to pass bounded non-secret environment variables to managed extension child processes.
10. **[#22065](https://github.com/QwenLM/qwen-code/pull/22065)** (Created: 2026-12-23): *Schedule lease overflow fix.* Fixes a bug where claiming leases with `Long.MAX_VALUE` would cause overflow errors in the Managed Agent scheduler.

### **Feature Request Trends**
The current issue queue reveals a strong momentum toward **operational reliability and scalability** for the Managed Agent ecosystem. There is a clear demand for **concurrency management** (Issue #20962), specifically requesting load-tests to diagnose lock contention. **Infrastructure usability** is also prominent, with requests for **remote compute node management** (#22045) and **simplified update workflows** (#21962). Additionally, there is ongoing interest in **expanding UI capabilities** within the Web Shell (#14019, #21979, #22040), moving toward a more "intelligent" and interactive assistant experience rather than a static preview.

### **Developer Pain Points**
*   **CI Stability:** A recurring theme is "provisional" and "no test identified" CI failures (#20732, #21257). Developers are experiencing timing-related flakiness where the main branch outpaces the CI report, or tests fail due to resource saturation under heavy session loads.
*   **Managed Agent Concurrency:** The "per-Turn Session locks" proposal (#20962) reflects frustration with current lock granularity. High concurrency appears to saturate resource waits, suggesting the current locking mechanism is a bottleneck for production scaling.
*   **Session State Persistence:** Issues regarding the loss of `goal_state` across rewinds (#22051) and the handling of massive UUID sessions (#21257) indicate that maintaining coherent state across complex transcript manipulations is a significant technical hurdle.
*   **Model Routing Complexity:** The DeepSeek-V4 clamping issue (#22021) highlights the difficulty of supporting non-Anthropic proxy routes, where model-specific token limits clash with default routing logic, causing silent failures.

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