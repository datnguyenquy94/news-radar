# AI CLI Tools Community Digest 2026-12-12

> Generated: 2026-12-12 14:31 UTC | Tools covered: 10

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
The 2026-12-12 digest reveals a fragmented yet intensely competitive AI CLI ecosystem. Established players like OpenAI Codex and GitHub Copilot CLI are undergoing turbulent releases marked by capacity errors and sandbox permission shifts, while newer or specialized tools like Pi and Kimi Code focus on model integration and provider parity. A clear industry trend is the prioritization of cross-platform stability and "numerical routing" to manage escalating model complexity. Security and permission models are a unifying friction point, with macOS sandboxing, Windows stability, and OAuth state management dominating developer pain points across the landscape.

### 2. Activity Comparison

| Tool | Issues (Today) | PRs (Today) | Releases (Today) |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 (Top 10 Hot) | 0 | v2.1.346 |
| **OpenAI Codex** | 10 (Top 10 Hot) | 10 (Key PR Progress) | rust-v0.177.3 |
| **Gemini CLI** | 10 (Hot Issues) | 10 (Key PR Progress) | v0.75.0-nightly |
| **GitHub Copilot CLI** | 10 (Hot Issues) | 10 (Key PR Progress) | v1.0.126-2 (Patch) |
| **Kimi Code** | 0 | 0 | None |
| **OpenCode** | 10 (Hot Issues) | 10 (Key PR Progress) | cli-rs v0.1.0-preview.6 |
| **Pi** | 10 (Hot Issues) | 10 (Key PR Progress) | v1.10.0 |
| **Qwen Code** | 10 (Hot Issues) | 20 (Key PR Progress) | v0.29.10 / Desktop v0.29.10 |
| **DeepSeek TUI** | 10 (Hot Issues) | 20 (Key PR Progress) | None |
| **Grok Build** | 0 | 0 | None |

### 3. Shared Feature Directions

*   **Cross-Platform Stability & Sandboxing**: A pervasive concern across nearly all tools. Claude Code and Copilot CLI wrestle with Windows sandbox/permission bugs; OpenCode and DeepSeek TUI focus on headless/Termux compatibility; Pi and Qwen Code address model routing and tool ordering inconsistencies across OSes.
*   **Model Routing & Parity**: The dominant theme is managing "model availability gaps." OpenAI Codex and Pi focus on GPT-6.3 Astra rollout and Bedrock/Vertex availability. Qwen Code and OpenCode request expanded model tiers (GPT-6.3, Claude Fable xhigh). Gemini CLI and DeepSeek TUI investigate numerical scoring and AST-aware routing to direct simple tasks to cheaper models.
*   **Session & State Management**: Persistent session limits, idle session timestamps, and context leakage are critical. Claude Code requests "Continue when session limit reached"; OpenCode reports idle sessions gaining `time_updated`; Qwen Code highlights async hook context persistence after `/clear`.
*   **Authentication & Policy Stability**: OAuth fatigue and managed policy failures are rampant. GitHub Copilot CLI and Pi report issues with token cache invalidation, "Superseded" policy outcomes breaking subagent flows, and credential execution risks (`pi --help` running shell commands).

### 4. Differentiation Analysis

*   **Focus**: **General-Purpose vs. Specialized**. OpenAI Codex, GitHub Copilot CLI, and Claude Code dominate the general code assistance space, focusing on sandbox permissions, capacity management, and IDE integration. In contrast, DeepSeek TUI and Qwen Code are architected as TUI/headline tools emphasizing terminal efficiency, tool catalog integrity, and specific model alignment (DeepSeek/Qwen). OpenCode and Gemini CLI bridge the gap with native Rust clients and AST-aware intelligence.
*   **Target Users**: **Enterprise/Professional vs. Hobbyist/Research**. Tools like Claude Code and OpenAI Codex show heavy focus on Windows Enterprise stability (HCS services, capacity errors) and macOS sandboxing for repo management. Meanwhile, Qwen Code and DeepSeek TUI pain points lean toward CI reliability, headless automation, and Linux/Termux usability.
*   **Technical Approach**: **Native Rewrites vs. Feature Iteration**. OpenCode is making a significant bet on a native Rust rewrite (`cli-rs`) to solve cross-platform stability. Qwen Code and Pi iterate rapidly on SDKs and provider catalogs. Grok Build shows zero activity, suggesting a dormant or repositioned project, while Kimi Code has no activity in the last 24 hours.

### 5. Community Momentum & Maturity

*   **Most Active**: **Qwen Code** and **DeepSeek TUI** exhibit the highest PR velocity (20 PRs each), indicating rapid, aggressive bug-fixing and feature implementation cycles. **Gemini CLI** and **GitHub Copilot CLI** also show strong engagement with 10+ PRs focused on stabilizing recent releases.
*   **Maturing/Stabilizing**: **Claude Code** and **OpenAI Codex** are in a phase of "critical hotfixing" (releasing v2.1.346 and rust-v0.177.3 respectively) to address Windows stability and sandbox issues, signaling a move from feature-sprawling toward reliability.
*   **Quiet/Niche**: **Kimi Code** and **Grok Build** show no recent activity, placing them on the periphery of the current innovation wave.

### 6. Trend Signals

*   **The "Sandbox & Permission" Wall**: As tools gain capabilities (repo creation, tool usage), the industry is hitting a ceiling of OS-level security. The volume of issues regarding macOS sandbox prompts, Windows HCS services, and `GH_CONFIG_DIR` isolation indicates that future growth will depend on sophisticated, user-configurable permission architectures rather than blanket allowances.
*   **Routing as the Scalability Solution**: With model contexts expanding and costs rising, the shift toward "numerical routing" (Gemini CLI, DeepSeek TUI) and "thinking level maps" (Pi, Qwen Code) is the primary strategy to maintain affordability and performance. Users are actively demanding the ability to downgrade effort (e.g., `max` to `xhigh`) or route tasks based on complexity.
*   **Authentication as a First-Class Friction Point**: The frequency of issues regarding token cache invalidation, Entra broker sign-ins, and "empty policy" crashes suggests that managing the identity layer is becoming as critical as managing the code layer. Developers should expect tighter integration between CLI tools and cloud identity providers in 2027.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
*Data as of 2026-12-12 | Source: anthropics/skills (GitHub)*

---

## 1. Top Skills Ranking

The following 8 Skills (PRs) have garnered the most community discussion, sorted by PR activity:

| Rank | PR # | Title | Author | Created | Updated | Comments | Status | 👍 |
|------|------|-------|--------|---------|---------|----------|--------|-----|
| 1 | **#1742** | fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers | Kuldeeep18 | 2026-09-08 | 2026-10-08 | 0 | Open | 0 |
| 2 | **#1298** | fix(skill-creator): isolate trigger evals and handle Windows and runtime failures | MartinCajiao | 2026-06-10 | 2026-09-16 | 0 | Open | 0 |
| 3 | **#1245** | Add notion-spec-to-implementation and quantitative-resume-auditor skills | mrdesouzaphd-cmyk | 2026-06-02 | 2026-10-15 | 0 | Open | 0 |
| 4 | **#1980** | webapp-testing: avoid shell=True in with_server.py | Pcmhacker-piro | 2026-10-06 | 2026-11-01 | 0 | Open | 0 |
| 5 | **#1975** | pptx: reject --cols below 1 in thumbnail.py | gerardrecinto | 2026-10-06 | 2026-12-12 | 0 | Open | 0 |
| 6 | **#1792** | fix(docx): report LibreOffice timeout as an error and verify the output | TINGyu123644 | 2026-09-19 | 2026-11-01 | 0 | Open | 0 |
| 7 | **#1771** | feat(skills): add proofcore-contract-auditor for smart contract notarization | ProofCore-Protocol | 2026-09-15 | 2026-09-16 | 0 | Open | 0 |
| 8 | **#1734** | Detect orphaned docx comments | rohitjain25 | 2026-09-06 | 2026-09-25 | 0 | Open | 0 |

**Discussion Highlights:**
- **#1742**: Critical compatibility fix for MCP v2, renaming `streamablehttp_client` to `streamable_http_client` and updating custom header configuration via `create_mcp_http_client`.
- **#1298**: Addresses false trigger evaluations, subprocess pipe `select()` failures on Windows, and runtime failure handling in the Skill creator.
- **#1245**: Introduces two new Skills: `notion-spec-to-implementation` (transforms product specs into Notion tasks) and `quantitative-resume-auditor`.
- **#1980**: Security hardening—replaces `shell=True` in `with_server.py` to prevent command injection (CWE-78) from unsanitized user/agent command strings.
- **#1975**: Argparse validation fix for `--cols` parameter in `thumbnail.py`, now errors upfront instead of failing post-render.
- **#1792**: Docx skill now reports LibreOffice timeouts as errors and verifies output lacks revision marks before claiming success.
- **#1771**: New `proofcore-contract-auditor` Skill for Web3 developers, performing static analysis of Solidity/Rust smart contracts and anchoring audit proofs to the TON Blockchain.
- **#1734**: Utility Skill to detect orphaned comments in DOCX files.

*Note: All listed PRs show 0 comments in the dataset but represent the most-watched Skills by creation/recent update activity.*

---

## 2. Community Demand Trends

From the 14 active Issues, the following Skill directions are most-anticipated:

- **Workflow Automation & Security**: Issue #1980 (avoid `shell=True`) and #1742 (MCP v2 compatibility) reflect strong community focus on secure, reliable automation pipelines.
- **Cross-Platform & Tooling Fixes**: #1298 (Windows/runtime failures in skill-creator) and #1120 (xlsx crashes on Windows) indicate demand for robust, platform-agnostic Skill tooling.
- **New Domain Skills**: #1771 (proofcore-contract-auditor) and #1245 (notation/audit Skills) show expansion into Web3 smart-contract auditing and document analysis.
- **Document Quality & Governance**: #1385 (Reasoning Quality Gate Pipeline) and #412 (agent-governance) highlight interest in session-wide quality assurance and safety patterns.

---

## 3. High-Potential Pending Skills

These active-comment PRs are likely to land soon, based on Issue-driven demand:

| PR # | Title | Author | Created | Updated | Comments | Status |
|------|-------|--------|---------|---------|----------|--------|
| **#1423** | feat: add delivery-verification — session-end quality gate | YuhaoLin2005 | 2026-07-10 | 2026-12-09 | 0 | Open |
| **#1997** | fix(skill-creator): parse YAML frontmatter scalars correctly | BichengWang | 2026-10-10 | 2026-10-19 | 0 | Open |
| **#1977** | algorithmic-art: wrapAround() now wraps | gerardrecinto | 2026-10-06 | 2026-10-18 | 0 | Open |
| **#1976** | webapp-testing: report textarea and select correctly in element_discovery.py | gerardrecinto | 2026-10-06 | 2026-10-18 | 0 | Open |

**Notable Pending:**
- **#1423**: Proposes a turn-end quality gate and two-sided JSONL log for adopter gates—a foundational Skill for session-wide quality control.
- **#1997**: Fixes YAML frontmatter parsing in `parse_skill_md`, ensuring description optimization commands receive accurate metadata.

---

## 4. Skills Ecosystem Insight

The community’s most concentrated demand is **secure, cross-platform tooling and automation**—particularly fixes for `shell=True` risks, MCP version compatibility, and Windows/runtime stability in Skill creation and execution.

**Key takeaway:** While new domain Skills (e.g., contract auditing, document analysis) are emerging, the strongest near-term momentum is on infrastructure reliability, security hardening, and cross-platform compatibility that enables Skills to run reliably in diverse developer environments.

---

*Report generated from github.com/anthropics/skills data. All PRs and Issues are current as of 2026-12-12.*

---

Here is the Claude Code community digest for 2026-12-12.

### Today's Highlights
The Claude Code team released **v2.1.346**, introducing critical macOS sandbox permissions for repository management and a safety warning for plugin uninstallation. Concurrently, the issue count remained steady at 50, with continued focus on Windows stability and desktop usability bugs.

### Releases
*   **v2.1.346**: Key updates include `sandbox.allowNewRepositories` for macOS, enabling sandboxed commands to clone or create git repositories inside projects, and a new warning for `claude plugin uninstall` regarding potentially unrecovered secrets or options.

### Hot Issues (Top 10 by Comment Count)
1.  **[#74649](https://github.com/anthropics/claude-code/issues/74649)** (88 comments): A persistent Windows bug where HCS services are missing, preventing Cowork from functioning on Windows 11 Pro. Highlights ongoing platform stability challenges.
2.  **[#13354](https://github.com/anthropics/claude-code/issues/13354)** (83 comments): A highly upvoted (212 👍) enhancement request to "Continue when the session limit reached," reflecting user demand for uninterrupted long-running workflows.
3.  **[#21051](https://github.com/anthropics/claude-code/issues/21051)** (18 comments): Request to display message timestamps in the CLI interface, improving auditability and debugging of session activity.
4.  **[#87954](https://github.com/anthropics/claude-code/issues/87954)** (15 comments): An "Cross-session conversation channel" feature allowing different users' Claude Code sessions to communicate, indicating a push toward multi-user collaborative AI workflows.
5.  **[#62659](https://github.com/anthropics/claude-code/issues/62659)** (13 comments): A critical Windows bug where Bash tool grandchildren become unkillable orphans, posing significant system stability risks for developers on Windows.
6.  **[#95580](https://github.com/anthropics/claude-code/issues/95580)** (9 comments): Windows desktop bug where computer-use tools leave the screen stuck in "always-on-top" mode, interfering with multitasking.
7.  **[#76693](https://github.com/anthropics/claude-code/issues/76693)** (7 comments): A "false positive" control character detection in the Workflow() tool, rejecting legitimate scripts and hindering automation.
8.  **[#95264](https://github.com/anthropics/claude-code/issues/95264)** (5 comments): Windows desktop app intermittently getting stuck as always-on-top, a usability regression affecting window management.
9.  **[#91213](https://github.com/anthropics/claude-code/issues/91213)** (5 comments): Windows service failure configuring SCM recovery actions, preventing automatic restart after crashes and impacting reliability.
10. **[#95987](https://github.com/anthropics/claude-code/issues/95987)** (4 comments): Missing Code tab in the Claude Desktop app for Windows Pro users, suggesting potential licensing or feature-gating issues.

### Key PR Progress
*Currently, no pull requests were updated in the last 24 hours.*

### Feature Request Trends
The issue data reveals a strong trend toward **cross-session interoperability and platform parity**. The top-requested features include:
*   **Cross-Session Communication**: Issue #87954 proposes channels for different users' sessions to talk to each other.
*   **Session Management**: #13354 requests persisting sessions beyond limits, and #100672 asks new sessions to default to the selected folder.
*   **Desktop Usability**: Consistent requests for better sidebar organization (#97295, showing sessions from all accounts) and fixing visual glitches like the always-on-top window style (#95264, #92337).
*   **Windows Stability**: A disproportionate number of high-comment bugs relate to Windows-specific crashes, orphan processes, and permission errors (#62659, #74649, #95580).

### Developer Pain Points
*   **Windows Reliability**: The most severe pain points involve the Bash tool spawning unkillable processes and the desktop app's window management getting stuck in "always-on-top" modes, breaking standard workflows like Alt+Tab.
*   **Sandbox & Permissions**: New macOS sandbox features are being introduced, but users are cautious about permission prompts and the recovery of plugin secrets upon uninstallation.
*   **Model & Cost Confusion**: Issues like #92577 indicate ongoing friction where users with Max plans incorrectly see "missing usage credits" in Fable 5.1, suggesting a need for clearer model/cost attribution in the UI.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

Here is the OpenAI Codex community digest for 2026-12-12.

### 1. Today's Highlights
The Codex ecosystem released **rust-v0.177.3**, headlined by GPT-6.3 Astra becoming the default model across Amazon Bedrock and Google Vertex AI. Concurrently, the development team shipped several bug fixes to hide unsupported persistent reasoning options on Bedrock and Vertex, and Fast mode on Vertex AI. However, the release cycle was accompanied by a wave of critical stability bugs, including capacity errors and WSL connectivity issues, marking a turbulent day for the platform.

### 2. Releases
*   **rust-v0.177.3**: The latest bundled CLI version. Key changes include GPT-6.3 Astra now being the default model in the bundled catalog and availability on Amazon Bedrock and Google Vertex AI. Bug fixes ensure unsupported persistent reasoning options are hidden on Bedrock/Vertex and Fast mode is hidden on Vertex AI.

### 3. Hot Issues (Top 10)
*   **#36040 (iOS Remote Regression)**: iOS Remote control now only lists projects with recent chats. This breaks long-term remote workflows for macOS users. (145 comments, 👍8)
*   **#62212 (Audio Tool Output Bug)**: Unsupported audio tool output causes later text-only turns to return HTTP 400 errors. A significant stability regression for desktop users on GPT-6.2 Sol. (39 comments, 👍9)
*   **#64618 (Windows Capacity Errors)**: Users report repeated capacity errors and 329–359s retry delays despite having available Plus quota. Highlights a potential server-side quota mismanagement issue. (37 comments, 👍0)
*   **#66603 (Account-Specific Access Failure)**: Persistent access failures (HTTP 502/403) across five tested accounts, with one account working normally. Indicates a targeted account-level authorization bug. (15 comments, 👍3)
*   **#67327 (WSL App-Server Stale)**: After a Windows update, GPT-6.3 Astra was missing from the model picker because the WSL app-server was outdated. A regression in model deployment hygiene. (4 comments, 👍7)
*   **#67375 (Model Picker Missing GPT-6.2 Astra)**: On Windows CLI 0.177.1, GPT-6.2 Astra and GPT-6.3 Astra are missing from the model picker despite being available to Pro subscribers. (4 comments, 👍0)
*   **#67455 (Account-Specific Capacity Backoff)**: Pro users experience 300-380s server_overloaded backoff after the first successful sampling step, despite low usage (1%, 57 hits/day). (3 comments, 👍0)
*   **#67442 (Nix Flake Build Failure)**: The official flake for 0.177.3 fails compilation due to a missing `h3` dependency hash. A blocker for Nix users. (2 comments, 👍0)
*   **#67460 (Response Rendering Regression)**: Visual elements and interactive UI components are missing across Windows, Chrome, and mobile. A significant UX regression. (2 comments, 👍1)
*   **#67451 (Account Switching Bug)**: Switching accounts prevents creating new local Work chats while existing sessions remain usable, causing session state corruption. (2 comments, 👍0)

### 4. Key PR Progress (Top 10)
*   **#67380**: Select TUI model defaults by plan. New threads default to `gpt-6.3-astra` with Light effort for consumer/business accounts and `gpt-6.2-sol` with Medium effort for workspace accounts.
*   **#67370**: Offer a thread-only GPT-6.3 Astra trial in the TUI. Introduces an animated welcome and compact announcement for eligible users trying the new model.
*   **#65812**: Omit skill descriptions from model-facing catalogs by default. Makes the `omit_skill_descriptions` flag stable and enabled by default to declutter catalogs.
*   **#67361**: Keep TUI drafts editable while connecting to Cloud. Prevents drafts from being overwritten or resent if a previous Cloud turn was interrupted.
*   **#67359**: Upgrade `rmcp` to 3.12.1 and preserve MCP client compatibility. Ensures Codex retains the provider's actual grant across refreshes.
*   **#67348**: Validate app-server config overrides and preserve saved daemon toggles. Prevents older launchers from replaying saved toggles that Codex no longer recognizes.
*   **#67347**: Exclude parent reasoning ciphertext from Guardian history. Reduces history budget consumption by removing large encrypted payloads from the reviewable fields.
*   **#67338**: Defer Statsig setup when account credentials have a refresh failure. Prevents application crashes during auth token rotation failures.
*   **#67337**: Initialize `response_tasks` in `ThreadState::default()`. A technical fix preventing state initialization errors in thread management.
*   **#67322**: Install and remove remote plugin bundles with their receipts. Ensures that deleting files in place doesn't leave partially removed plugins in the cache.

### 5. Feature Request Trends
The issue stream reveals a strong focus on **model accessibility and stability**. The most requested direction is the stabilization of the GPT-6.3 Astra rollout; users are frustrated by its availability on some platforms (Bedrock/Vertex) but its absence or rejection on others (Windows CLI, Linux desktop). There is significant demand for **consistent model picker behavior** across OSes and a desire for the "Try in thread" trials to be more persistent. Additionally, users are requesting better **quota management transparency**, specifically regarding the mysterious capacity errors and retry delays that occur despite having available subscription quota.

### 6. Developer Pain Points
*   **Model Picker Inconsistency**: A recurring theme is the model picker offering older models (GPT-6 Astra, GPT-6.1 Terra) while failing to surface newer ones (GPT-6.2/6.3 Astra) depending on the OS (Windows vs Linux) or client (CLI vs Desktop).
*   **WSL and Remote Connectivity**: Issues #63300 and #67327 highlight pain points regarding WSL2 connections losing scheduled task creation capabilities and app-servers becoming stale after updates, breaking the remote development workflow.
*   **Account and Auth Fragility**: Multiple issues (#66603, #67455, #67451) point to a fragile authentication layer where account switching or credential refreshes break session state, model selection, and chat creation.
*   **Retroactive Feature Gating**: Users report that updates often remove features (e.g., "Fast mode" on Vertex, persistent reasoning options) or hide models they are paying for, leading to a perception of "feature leakage" or broken promises across client versions.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

Here is the Gemini CLI community digest for 2026-12-12.

### **Today's Highlights**
The Gemini CLI ecosystem is undergoing a significant architectural shift toward numerical routing and AST-based intelligence. Today’s releases and PRs focus on stabilizing core tooling and introducing user-configurable model routing, while the issue queue highlights ongoing friction around agent reliability and destructive command execution.

### **Releases**
*   **v0.75.0-nightly.20261212.g2ecf9dce4**: The latest nightly build includes two critical bug fixes. A core fix prevents `InvalidStream` and hook-terminated turns from incorrectly passing through to the `checkNextSpeaker` logic, and another recognizes symlinked agent markdown files to improve file discovery reliability.

### **Hot Issues**
1.  **#22323** [Bug]: *Subagent recovery after MAX_TURNS is reported as GOAL success* (14 comments) – Critically important as it reveals a logic error where subagents report success upon hitting turn limits, potentially misleading users about task completion.
2.  **#19873** [Enhancement]: *Leverage model's bash affinity via Zero-Dependency OS Sandboxing* (9 comments) – Proposes a security-first approach to utilize model-native bash capabilities without compromising UX, reflecting a trend toward safer tool use.
3.  **#21409** [Bug]: *Generalist agent hangs* (8 comments) – A severe stability issue where the generalist agent hangs indefinitely on simple operations, blocking primary workflows.
4.  **#22745** [Epic]: *AST-aware file reads, search, and mapping* (7 comments) – Tracks the community's investment in AST-aware tools to reduce token waste and improve precision in code navigation.
5.  **#21968** [Bug]: *Gemini does not use skills and sub-agents enough* (7 comments) – Highlights a persistent frustration where models ignore custom skills unless explicitly instructed.
6.  **#22267** [Bug]: *Browser Agent ignores settings.json overrides* (5 comments) – Exposes a configuration reliability issue where `maxTurns` and other settings are silently ignored.
7.  **#22672** [Feature]: *Agent should stop/discourage destructive behavior* (4 comments) – Addresses the model's tendency to use `git reset --force` in complex operations, a major safety concern.
8.  **#21983** [Bug]: *browser subagent fails in Wayland* (4 comments) – A platform-specific stability bug affecting Linux desktop users.
9.  **#24246** [Bug]: *400 error with > 128 tools* (3 comments) – Reveals a scalability limit where the CLI crashes when too many tools are available.
10. **#22186** [Bug]: *get-shit-done output hook causes crash* (3 comments) – A runtime stability issue occurring during the final output summary phase.

### **Key PR Progress**
1.  **#30783** [Feature]: *Add configurable numerical routing rules and Gemma numerical scoring* – Introduces `modelConfigs.numericalRouting` and a local Gemma classifier, allowing users to route simple tasks to Flash Lite and complex ones to Pro.
2.  **#30779** [CI]: *Enforce actor authorization before dispatching /patch release* – A security hardening PR ensuring fail-closed authorization in the release workflow.
3.  **#30754** [Fix]: *Don't block on FIFOs in read_file* – Fixes a hang issue where `read_file` on a FIFO with no writer stalled all async fs calls.
4.  **#30777** [Feature]: *Route complexity scores to configurable models* – Extends numerical routing capabilities, allowing users to define specific model assignments for "simple" vs "hard" tasks.
5.  **#30738** [Fix]: *Validate base64 options and paths in command safety* – Implements strict argument and path validation for `base64` across safety checks, preventing URL-decoded path traversal vulnerabilities.
6.  **#30748** [Fix]: *Align shell comment and line-continuation parsing with bash* – Ensures shell command checks follow precise bash word boundary rules using `tree-sitter-bash`.
7.  **#30775** [Fix]: *Bound MCP tool/prompt discovery RPC timeout to 30s* – Prevents long-running discovery processes from blocking the main thread.
8.  **#30772** [Fix]: *Suppress ENOENT warning for vanished subdirectories* – Reduces noise in workspace scans by only warning on `ENOENT` at the root path.
9.  **#30774** [Fix]: *Preserve explicit `gemini-3-pro-preview` when `useGemini3_1` is enabled* – Fixes a model aliasing issue where explicit preview requests were silently rewritten.
10. **#30768** [Fix]: *Degrade gracefully when compression summarizer fails* – Wraps the summarizer `generateContent` call in try/catch to prevent transient errors from aborting user turns.

### **Feature Request Trends**
The community is heavily focused on **intelligent routing and agent autonomy**. There is a strong demand for:
*   **Configurable Model Routing**: Moving beyond default model selection to allow granular control over which model handles which task complexity (#30783, #30777).
*   **AST-Aware Tooling**: Replacing broad file reads with precise syntax-based searches to reduce token consumption and improve code navigation accuracy (#22745, #22747).
*   **Subagent Intelligence**: Increasing the frequency and effectiveness of subagent usage without explicit user prompting (#21968).
*   **Safety & Sanitization**: Guardrails against destructive commands (`git reset --force`) and ensuring configuration overrides are respected (#22672, #22267).

### **Developer Pain Points**
*   **Agent Reliability & Stability**: The most prevalent pain point is the generalist agent hanging indefinitely (#21409) and subagents reporting false success (#22323). These "silent killers" of productivity are the top priority for the maintainers.
*   **Configuration Blindness**: Users frequently report that `settings.json` overrides (particularly `maxTurns`) are ignored by specific agents like the Browser Agent (#22267), leading to frustration with configuration management.
*   **Token Bloat & Context Rot**: The "firehose" effect of large file reads and the reliance on in-context task tracking (WriteToDo) are cited as major contributors to context overflow and memory loss between sessions (#19561, #18836).
*   **Platform Specificity**: Bugs like the Wayland browser subagent failure (#21983) highlight that the CLI's tooling is often optimized for macOS/Windows, leaving Linux desktop users with degraded experiences.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

### GitHub Copilot CLI Community Digest
**Report Date:** 2026-12-12

#### 1. Today's Highlights
The Copilot CLI team released three patch versions (v1.0.126-0, -1, and -2) addressing sandbox safety, connection stability, and tool approval workflows. Critically, the v1.0.126-2 release fixes a bug where automatic tool approval was disabled when managed settings refreshes failed, restoring expected behavior for assisted permissions users. These rapid-fire patches indicate an active effort to stabilize the 1.0.126 baseline following the feature-rich v1.0.125 release on 2026-12-11.

#### 2. Releases
**v1.0.126-2 (Latest):** Fixed automatic tool approval logic when managed settings refresh fails before policy loading; fixed conversation compaction failures with long argument names; resolved Backspace handling after pasted file paths.
**v1.0.126-1:** Improved connection failure explanations for MCP server addition; reduced delays after system wake/sleep; fixed large plugin marketplace installation stalls.
**v1.0.126-0:** Enhanced sandbox error messages for unset/empty variables; ensured `GH_CONFIG_DIR` isolation on Windows sandboxed shells.
**v1.0.125:** Major release introducing ACP follow-up messaging, macOS Mach service lookup controls, and Connector interaction prompts (`/config mcp`).

*GitHub Release: [github.com/github/copilot-cli/releases](https://github.com/github/copilot-cli/releases)*

#### 3. Hot Issues (Top 10)
1.  **[#5752](https://github.com/github/copilot-cli/issues/5752)** (Closed): Managed policy application failures ("Superseded"/"Failed") despite no configured policy. This highlights a regression where the CLI applies empty policies to all sessions, pausing queued turns—a significant friction point for users on device MDM setups.
2.  **[#5750](https://github.com/github/copilot-cli/issues/5750)** (Open): Periodic managedSettings refresh races with borrowed subagent sessions, incorrectly treating "Superseded" outcomes as failures and latching `policy_failed: true`. This bug breaks long-lived interactive sessions utilizing subagents.
3.  **[#5743](https://github.com/github/copilot-cli/issues/5743)** (Open): Entra broker MCP sign-in not reused by later sessions; `copilot -p` fails with `InteractionRequired`. A follow-up to the OAuth cache-key issues, focusing specifically on the Microsoft Entra authentication broker flow.
4.  **[#5745](https://github.com/github/copilot-cli/issues/5745)** (Open): Feature request to load GitHub organization custom instructions in Copilot CLI for parity with IDEs. Users expect org-level settings (Settings → Copilot → Custom instructions) to apply automatically.
5.  **[#5742](https://github.com/github/copilot-cli/issues/5742)** (Open): Recorded reasoning summaries missing from the interactive timeline on Windows 1.0.119. A rendering bug where summaries are recorded but not displayed in the thought timeline.
6.  **[#5740](https://github.com/github/copilot-cli/issues/5740)** (Open): External plugin MCP server loads, but declared plugin skills are missing from `/skills`. Results in partially loaded plugins where tools are available but not exposed in the skill list.
7.  **[#5739](https://github.com/github/copilot-cli/issues/5739)** (Open): Expose `customPosixShm` option from MXC. Request to configure seatbelt's custom shared memory access for agent sandbox environments.
8.  **[#5734](https://github.com/github/copilot-cli/issues/5734)** (Open): When tgrep is enabled, Copilot CLI spawns/exits ~30 processes/min on Windows. A performance/ stability issue causing OS push lock contention.
9.  **[#5741](https://github.com/github/copilot-cli/issues/5741)** (Open): BYOK-only usage in desktop app decreases AI Credits balance despite local usage records indicating requests are unbilled. A billing discrepancy for custom-provider models.
10. **[#5611](https://github.com/github/copilot-cli/issues/5611)** (Open): On macOS, Microsoft Entra sign-in window ignores keyboard input and paste. A usability bug where the sign-in modal becomes unresponsive to Cmd+V or keystrokes.

#### 4. Key PR Progress (Top 10)
1.  **[#5684](https://github.com/github/copilot-cli/pull/5684)** (Open): Fix(install): preserve existing binary when installation fails. An interrupted extraction currently overwrites the binary in place; this PR stages the replacement in a temp directory and validates it before committing.
2.  **[#5744](https://github.com/github/copilot-cli/pull/5744)** (Closed): Managed policy refresh fails with no policy configured and leaves queued turns paused. Likely the fix for the regression described in Issue #5752, ensuring empty policies don't globally pause sessions.
3.  **[#5749](https://github.com/github/copilot-cli/pull/5749)** (Open): Copilot Fusion: no model notice for Critique-pattern turns. Addressing the display parity between Single and Critique model routing patterns.
4.  **[#5748](https://github.com/github/copilot-cli/pull/5748)** (Open): Message bookmarks in GitHub Copilot CLI. Feature to allow users to bookmark prompts/replies and jump to origins in long sessions.
5.  **[#5746](https://github.com/github/copilot-cli/pull/5746)** (Open): LSP tool is too limited... add symbol ranges, code actions and diagnostics. Proposal to expand the LSP tool's capabilities beyond basic read/grep.
6.  **[#5747](https://github.com/github/copilot-cli/pull/5747)** (Open): Repeated HTTP 422 cybersecurity false positives. Tracking the interruptive 422 errors during ordinary coding sessions.
7.  **[#5741](https://github.com/github/copilot-cli/pull/5741)** (Open): BYOK-only usage in desktop app still decreases premium request / AI Credits balance. Investigating the billing logic for BYOK/custom-provider models.
8.  **[#5740](https://github.com/github/copilot-cli/pull/5740)** (Open): External plugin MCP server loads... [duplicate of issue]. PR likely addressing the skill exposure gap.
9.  **[#5739](https://github.com/github/copilot-cli/pull/5739)** (Open): Expose customPosixShm option from MXC. PR to add the MXC configuration flag.
10. **[#5734](https://github.com/github/copilot-cli/pull/5734)** (Open): tgrep process spawn/exit storm on Windows. Investigation into the CreateProcessW push lock contention.

#### 5. Feature Request Trends
The issue surface reveals a strong preoccupation with **authentication resilience and policy stability**. A recurring theme is the mismanagement of "empty" or "missing" states: users report that the lack of a managed policy causes sessions to pause (`#5752`, `#5744`), that "Superseded" outcomes are treated as failures breaking subagent flows (`#5750`), and that OAuth tokens aren't reliably reused across sessions (`#4695`, `#5743`). Beyond policy, there is a clear demand for **parity with IDE functionality**, specifically the loading of organization custom instructions (`#5745`) and the ability to attach files via the GitHub Mobile app (`#5117`). Additionally, developers are requesting finer-grained control over the system prompt and tool selection to manage token overhead (`#2627`).

#### 6. Developer Pain Points
*   **OAuth State Management:** Persistent issues with token cache invalidation, Entra broker sign-in failures, and the need to re-authenticate across sessions (`#5611`, `#5743`, `#5750`).
*   **Sandbox & Environment Isolation:** Frustration over `GH_CONFIG_DIR` exposure in Windows sandboxes and the desire to configure `customPosixShm` for shared memory access in agent workflows (`#5739`, `#5734`).
*   **Plugin Discovery & Skills:** Partially loaded external plugins where MCP servers connect but declared skills are missing from the `/skills` output, breaking the expected integration model (`#5740`).
*   **Token Overhead & Context Bloat:** The system prompt consuming ~20,500 tokens at session start, forcing users to seek "slimmer" configurations or risk context window exhaustion (`#2627`).
*   **Usability Friction:** Bugs that break interactive flows, such as the unresponsive Entra sign-in window on macOS and the inability to attach files from the mobile app (`#5611`, `#5117`).

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

Here is the OpenCode community digest for 2026-12-12.

### 1. Today's Highlights
The OpenCode team published `cli-rs` v0.1.0-preview.6, introducing a new native Rust terminal client that mirrors the TUI experience. Concurrently, the desktop app hit v2.5.1, bringing immediate bug fixes for font rendering and session management. The day was further marked by a flurry of critical hotfixes addressing Windows install stability and TUI layout issues, signaling a push toward greater cross-platform reliability.

### 2. Releases
*   **`cli-rs` v0.1.0-preview.6**: A preview release of `opencode-native`, a new Rust-based terminal client offering a TUI experience consistent with the web/desktop apps. Currently verified on Linux x64; macOS, Windows, and Linux arm64 builds are in progress.
*   **`process-daemon` v0.6.1**: Updated protocol version 9; published to npm as `@opencode/pty@0.6.1`.

### 3. Hot Issues (Top 10)
*   **[#63920](https://github.com/anomalyco/opencode/issues/63920)**: Idle sessions incorrectly gain `time_updated` after service restarts, causing them to jump to the top of the session list. *(13 comments)* – A significant UI/UX bug affecting session management hygiene.
*   **[#64543](https://github.com/anomalyco/opencode/issues/64543)**: Chinese characters in session titles render as wrong glyphs when the UI locale is English, though the stored data is correct. *(11 comments)* – A rendering/localization bug impacting non-Latin session naming.
*   **[#70390](https://github.com/anomalyco/opencode/issues/70390)**: Font rendering in the TUI shows black lines/artifacts on macOS. *(4 comments)* – A visual fidelity issue reported immediately after the v2.5.1 release.
*   **[#67031](https://github.com/anomalyco/opencode/issues/67031)**: TUI never re-lays out when the process has no controlling terminal, leaving stale frames (e.g., Android/Termux keyboard). *(5 comments)* – A core infrastructure bug affecting headless and mobile usage.
*   **[#61001](https://github.com/anomalyco/opencode/issues/61001)**: Web app crashes on startup if the URL is outside the router's list, causing "can't access property type, e is undefined". *(4 comments)* – A blocker for app stability and bootstrapping.
*   **[#67270](https://github.com/anomalyco/opencode/issues/67270)**: Background compaction causes 429 retry storms on single-concurrency local LLM endpoints. *(4 comments)* – A performance/reliability issue stemming from the new default compaction behavior.
*   **[#69762](https://github.com/anomalyco/opencode/issues/69762)**: Snapshot capture failure in large git repos on Windows surfaces as `ECONNRESET`, preventing runs from exiting. *(3 comments)* – A critical stability bug for users working with large repositories.
*   **[#70376](https://github.com/anomalyco/opencode/issues/70376)**: Feature request to add GPT-6.3 Astra xhigh and Claude Fable 5.2 xhigh to OpenCode Go subscription pricing. *(3 comments)* – High-demand feature request for model tier expansion.
*   **[#70402](https://github.com/anomalyco/opencode/issues/70402)**: Windows install page lacks a native command; the curl installer is not byte-safe in PowerShell 5.1. *(3 comments)* – A developer experience blocker for Windows adoption.
*   **[#68048](https://github.com/anomalyco/opencode/issues/68048)**: Windows desktop session tab list stops persisting after launch, requiring a restart to restore. *(3 comments)* – A regression affecting daily workflow persistence.

### 4. Key PR Progress (Top 10)
*   **[#70405](https://github.com/anomalyco/opencode/pull/70405)**: Fix to recover terminal size without SIGWINCH. Closes #67031. A Linux TUI now checks size once a second while the renderer is active.
*   **[#70389](https://github.com/anomalyco/opencode/pull/70389)**: Fix to preserve the Wolfram MCP endpoint URL. Closes #67182. Prevents appending `codemode=false` to known HTTPS endpoints.
*   **[#70395](https://github.com/anomalyco/opencode/pull/70395)**: Fix for Mini file mention line ranges. Closes #70392. Ensures accepting `@file#N` uses the current line range.
*   **[#70393](https://github.com/anomalyco/opencode/pull/70393)**: Fix for TUI Mini file mentions. Closes #70392. Prevents attaching line 1 when changing mentions like `@notes.txt#1` to `#12`.
*   **[#70385](https://github.com/anomalyco/opencode/pull/70385)**: Fix to attach a windowless console to detached Windows service. Closes #52266. Critical for Windows headless service stability.
*   **[#70384](https://github.com/anomalyco/opencode/pull/70384)**: Test fix to wait for initial variant before model shortcut arrow. Closes #70315. Stabilizes model picker tests on Windows.
*   **[#70375](https://github.com/anomalyco/opencode/pull/70375)**: Fix to stop gating browser captures on edit permission. Closes #70363. Makes `browser.screenshot` fully read-only.
*   **[#70383](https://github.com/anomalyco/opencode/pull/70383)**: Docs update to add `teamlead` to ecosystem projects. Documentation expansion for the plugin ecosystem.
*   **[#70386](https://github.com/anomalyco/opencode/pull/70386)**: Docs update to add `opencode-free-search` to ecosystem plugins. Documentation expansion.
*   **[#70270](https://github.com/anomalyco/opencode/pull/70270)**: Fix for CLI RS re-measuring fitting dialogs and model loading state post sign-in. Polish for the native client.

### 5. Feature Request Trends
The most prominent feature direction this cycle is **cross-platform parity and stability**, specifically addressing Windows and macOS gaps (installers, session persistence, and font rendering). There is strong demand for **expanded model tiers** (e.g., GPT-6.3, Claude Fable xhigh) and **improved session management** (idle session handling, `/clear` commands, and server filter rememberance). Additionally, **TUI responsiveness** and **MCP integration reliability** are recurring technical priorities.

### 6. Developer Pain Points
*   **Windows Second-Class Citizen**: The install process is non-byte-safe in PowerShell 5.1, and session persistence fails after launch, requiring restarts. The native CLI preview is only verified on Linux x64.
*   **TUI Layout Instability**: The interface fails to re-layout when processes lose controlling terminals (common in Termux/launched environments), leaving stale UI frames.
*   **Session "Ghost" Updates**: Idle sessions incorrectly update their timestamps after background service restarts, disrupting the session list order.
*   **MCP URL Rewriting**: The `codemode=false` query parameter injection breaks remote MCP server connections, requiring explicit URL preservation.
*   **Local LLM Retry Storms**: Background compaction triggers concurrent 429 errors against single-slot local endpoints, destabilizing active sessions.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

### 1. Today's Highlights
The Pi coding agent ecosystem reached v1.10.0, introducing **GPT-6.3 Astra** support across OpenAI and Codex providers, alongside significant stability fixes for compaction logic and tool ordering. Development activity remains intense with over a dozen issues and PRs addressed today alone, reflecting rapid iteration on multimodal support and TUI performance.

### 2. Releases
*   **v1.10.0**: The major highlight is the addition of **GPT-6.3 Astra** on `openai` and `openai-codex` providers. This release also includes fixes for compaction tool ordering (`#12547`, `#13040`) and resolution of the Nix package discrepancy where GPT-6.3 Astra was missing compared to the npm build (`#13048`).

### 3. Hot Issues (Top 10)
*   **#3200: Video/Audio in Prompt** (17 comments): Extends the `prompt` command to support multimodal content (video/audio) alongside existing image support, targeting models like GPT-4o and Gemma 4.
*   **#13034: Bedrock Reasoning Fallback** (3 comments): Highlights a configuration quirk where `gpt-6.2-astra` and `gpt-6.2-sol` silently downgrade from `max` to `xhigh` reasoning effort, requiring a `thinkingLevelMap` override.
*   **#12965: Google Cache Misses** (6 comments): Reports frequent 0% prompt cache misses on `google-ai-ultra` sessions, attributed to single-account session behavior.
*   **#12648: pi-env Timeout** (3 comments): The silence watchdog fires before the daemon's `hello` message, causing connection timeouts for daemons starting just over 30 seconds.
*   **#12547: Tool List Reordering** (5 comments): `/reload` or resume reorders the system prompt's tool list when tools register late, causing Anthropic prompt cache misses.
*   **#12996: Qwen Thinking Levels** (3 comments): Catalog issue where `thinkingLevelMap.off` is clamped to `low`, preventing users from disabling thinking on Qwen 3.8 models.
*   **#13048: Nix Package Omission** (1 comment): The Nix flake build of v1.10.0 omits GPT-6.3 Astra, though the npm build includes it, pointing to a catalog snapshot sync issue.
*   **#13039: TUI Markdown Tables** (2 comments): A rendering bug where two-cell characters in table columns split across lines in narrow panes, breaking layout.
*   **#13046: Extension Update Attribution** (1 comment): `pi update --extensions` incorrectly blames "stale package registry" when the actual cause is `min-release-age` or `before` settings in `.npmrc`.
*   **#13038: --help Credential Execution** (1 comment): Running `pi --help` executes shell commands defined in `auth.json` (e.g., `pkexec`), posing a potential security/UX risk.

### 4. Key PR Progress (Top 10)
*   **#13052: Silence Check Timing**: Fixes the `#12648` issue by moving the 30s silence check to after the daemon's `hello` message, preventing premature timeouts.
*   **#13040: Tool Order Preservation**: Fixes `#12547` by ensuring the transcript's tool order is maintained when extensions register tools late during `session_start`.
*   **#13023: Qwen Thinking Caps**: Fixes `#12996`, allowing `off` thinking level and properly capping `minimal`/`low`/ `high`/ `max` on the Qwen Token Plan catalog.
*   **#13028: @-Completion Paths**: Fixes `#12758` to distinguish between `@` as an editor trigger (fuzzy file completion) and `@` within tool paths, preventing models from stripping valid path prefixes.
*   **#13024: Cache Miss Detection**: Fixes `#13009` by ensuring cache miss detection uses the configured model ID rather than the provider-returned `responseModel`, resolving false misses with GitHub Copilot.
*   **#13027: Path Deduping**: Fixes `#13004` by deduplicating `AGENTS.md` paths using real paths and platform casing, preventing double-loading on Windows.
*   **#13033: @ Trigger Management**: Alternative PR to `#13028` focusing on how the editor handles the `trigger` character during completion, keeping it active while typing and removing it after selection.
*   **#13037: Test Performance**: Optimizes testing infrastructure, reducing `npm test` time from ~13 minutes to ~90-130 seconds by consolidating vitest workers and handling file events properly.
*   **#13022: Sign-in & MCP OAuth**: Shares credential lifecycle and supports managed MCP OAuth over HTTPS for external account plugins.
*   **#13042: Extension Selectors**: Fixes fitting extension selection windows to terminal height in split-pane setups, improving UX on unusual display configurations.

### 5. Feature Request Trends
The issue stream reveals a strong focus on **multimodal expansion** (video/audio prompts) and **provider-specific reasoning controls** (thinking levels/effort mapping). There is significant demand for **TUI stability** and **prompt caching reliability**, particularly across model switches and provider boundaries. Additionally, developers are actively seeking **better extension integration**, specifically APIs for tool presentation control and credential lifecycle sharing across plugins.

### 6. Developer Pain Points
*   **Prompt Cache Inconsistency**: Users frequently encounter cache misses or silent downgrades in reasoning effort (e.g., `max` -> `xhigh`) depending on the provider (Google, Bedrock, Anthropic), often requiring manual configuration overrides.
*   **Tool Order & Reload Friction**: `/reload` operations or resumes can reorder system tools, breaking Anthropic's prefix binding expectations and causing tool call failures.
*   **Multimodal Feature Gaps**: While image support exists in the `prompt` command, there is a clear community need to extend this to video and audio modalities for current-generation multimodal models.
*   **Cross-Platform UX Gaps**: Specific frustrations exist around terminal handling (Shift+Enter newlines on GNOME/Windows Terminal) and path casing issues on Windows when loading project context.
*   **Nix vs. NPM Parity**: A recurring pain point is the discrepancy between official Nix flake builds and npm releases, specifically regarding which model catalogs or features are included at a given version.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

**Qwen Code Community Digest**
*Generated: 2026-12-12*

### 1. Today's Highlights
The Qwen Code ecosystem saw significant activity today, driven by four releases (CLI v0.29.10 and v0.29.9, Desktop v0.29.10, and an SDK TypeScript update) alongside a surge of bug fixes addressing session stability and CI reliability. A critical focus was on resolving headless CLI failures and async hook context leaks, while the Web Shell received UI improvements for efficiency monitoring and table rendering.

### 2. Releases
*   **v0.29.10**: Bundled with CLI v0.29.10. Features include Web Shell PR prioritization in summaries and SDK bundling updates.
*   **v0.29.9**: Bundled with CLI v0.29.9 (previous release).
*   **Desktop v0.29.10**: Includes a fix for the managed-agent message queuing sequence.
*   **SDK TypeScript v0.1.51**: Bundles CLI v0.29.10; includes standard SDK type definitions and packaging improvements.

### 3. Hot Issues (Top 10)
*   **#20172: Headless runs skip StopFailure on model errors** - Critical for automation monitoring; a `StopFailure` hook receives no notification when the headless CLI fails, hindering debugging.
*   **#20163: Async hook output persists after /clear** - A lingering `<qwen:async-hook-context>` block from previous sessions contaminates the first model request in a new chat, causing unexpected context injection.
*   **#20160: Expose turn end reasons in JSON** - Request for machine-readable SDK output to distinguish between normal endings, hook stops, safety refusals, and oversized prompts without text parsing.
*   **#20173: Background hook output in memory extraction** - Background hooks add temporary context that is incorrectly received by automatic memory extraction and session recaps.
*   **#20176: Fire StopFailure on terminal headless API errors** - PR #20176 aims to fix the above by notifying `StopFailure` on terminal model errors or auth failures in headless mode.
*   **#20167: ACP shared loop stop_hook_active bug** - A continuation cutting a Stop-hook keeps `stop_hook_active` and block count in an inconsistent state, violating documented reset conditions.
*   **#20152: Log worktree session failures** - Fix to write failure reasons to the daemon log before returning HTTP 500, aiding debugging of session creation failures.
*   **#20132: Web Shell Usage & Time efficiency view** - Redesigns the panel to show speed trends, token wait times, cache hit rates, and input size over time.
*   **#20146: Expand long Markdown tables by default** - Web Shell now shows full text in Markdown tables by default, improving readability of large datasets.
*   **#14796: Main CI failed: no test identified** - Persistent CI failure in the `Test (macos-latest, Node 22.x)` job stuck in `Install dependencies`, blocking merges.

### 4. Key PR Progress (Top 20)
*   **#20176**: Fix to fire `StopFailure` on headless API errors (addresses #20172).
*   **#20177**: Fix to exclude async hook output from recaps and memory extraction (addresses #20173).
*   **#20171**: Add TinyFish to supported MCP Web Search services (expands tool integrations).
*   **#20170**: Preserve valid images on 400-media retry and downscale oversized GIFs (improves media reliability).
*   **#20166**: Avoid loading the Core barrel during test collection (performance improvement for CLI tests).
*   **#20161**: Coalesce streamed text and thought deltas to reduce ACP pipe traffic (reduces V8 GC CPU usage).
*   **#20152**: Log worktree session failures before returning HTTP 500 (improves debugging).
*   **#20133**: Pre-warm unbound ACP standby worker and decouple shell transcript subscription (performance and stability).
*   **#20132**: Redesign Web Shell **Usage & Time** panel into a time-oriented efficiency view.
*   **#20103**: Preserve PR bindings on under-cap status overflow (stability fix for code reviews).

### 5. Feature Request Trends
Analysis of recent issues reveals a strong focus on **headless automation reliability** and **SDK observability**. Developers are actively requesting machine-readable outputs for turn termination events (distinguishing safety refusals from hook stops) and better error reporting in non-interactive CLI modes. There is also significant demand for improving the **Web Shell UX**, specifically regarding efficiency monitoring (timeline/throughput graphs) and table rendering. Additionally, the ecosystem is expanding its **MCP (Model Context Protocol) integrations**, with requests to add new web search services like TinyFish.

### 6. Developer Pain Points
*   **Headless Error Blindness**: The `StopFailure` hook is not triggered when the headless CLI encounters model API errors, leaving automation scripts blind to failures.
*   **Context Leakage**: Async hook contexts persist across `/clear` commands, breaking the expected session isolation for new chats.
*   **CI Instability**: Recurrent failures in the main CI pipeline (specifically dependency installation on macOS) create friction in the release workflow.
*   **Debugging Opaqueness**: Lack of machine-readable reason codes for turn endings forces developers to parse display text to understand why a session ended.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

### DeepSeek TUI Community Digest
**Generated:** 2026-12-12

#### **1. Today's Highlights**
The community saw a flurry of activity fixing fundamental reliability and catalog inconsistencies in the latest 24-hour window. The most significant issue, #7770, exposes a critical disconnect between the `prune_context` tool's discoverability and its runtime availability, causing loader/runner desync. Meanwhile, issue #7788 highlights a "stale to-do list" problem where the model operates on outdated task lists throughout long runs. These issues reflect an ongoing push toward stabilizing tool dispatch and state consistency. [View Issues](https://github.com/codewhale-hq/Codewhale/issues?q=is%3Aopen+updated%3A2026-12-12)

#### **2. Releases**
No new versions were published in the last 24 hours. The most recent release remains v0.10.5, published on 2026-12-09. [Release v0.10.5](https://github.com/codewhale-hq/Codewhale/releases/tag/v0.10.5)

#### **3. Hot Issues (Top 10)**
*   **[#7770] prune_context discoverable but never dispatchable** (2 comments): A critical bug where the tool appears in the catalog but throws "not available" errors on invocation, creating a loader/runner state disagreement. [Issue #7770](https://github.com/codewhale-hq/Codewhale/issues/7770)
*   **[#7788] To-do list goes stale for a whole run** (0 comments): The model never sees the current list, causing a drift between the Work panel and actual progress. [Issue #7788](https://github.com/codewhale-hq/Codewhale/issues/7788)
*   **[#7769] session JSON stops advancing permanently on 'save skipped'** (2 comments): Session state freezes permanently while the checkpoint grows, halting session advancement. [Issue #7769](https://github.com/codewhale-hq/Codewhale/issues/7769)
*   **[#7787] Security sweep: GitHub PAT not provisioned** (0 comments): Nightly security checks fail due to missing `GITHUB_CODEWHALE_SECURITY_PAT` credentials. [Issue #7787](https://github.com/codewhale-hq/Codewhale/issues/7787)
*   **[#7777] edit refusal describes old fuzzy retry** (0 comments): Refusals claim exact whitespace matching, but the implementation retries via NFKC Unicode normalization. [Issue #7777](https://github.com/codewhale-hq/Codewhale/issues/7777)
*   **[#7781] terminal session guidance mismatches actual protocol** (0 comments): Descriptions contradict PTY implementation, potentially wedging sessions or misleading models. [Issue #7781](https://github.com/codewhale-hq/Codewhale/issues/7781)
*   **[#7779] disclose enforced delivery and listing caps in tool text** (0 comments): Models are misled by `read_media` advertising a 5 MiB ceiling without the 256 KiB delivery budget enforced by default reads. [Issue #7779](https://github.com/codewhale-hq/Codewhale/issues/7779)
*   **[#7783] expose route output budget to hosts** (0 comments): Hosts embedding the engine must manually set `max_tokens`, which silently drifts from the documented capability ceiling. [Issue #7783](https://github.com/codewhale-hq/Codewhale/issues/7783)
*   **[#7784] add turn-bound cancellation to the host handle** (0 comments): Missing cancel surface for hosts driving multi-turn sessions where the engine can self-start follow-up turns. [Issue #7784](https://github.com/codewhale-hq/Codewhale/issues/7784)
*   **[#7766] probe provider model catalogs at startup** (0 comments): New startup routine runs provider-catalog refreshes persistently after publishing the endpoint-scoped catalog. [Issue #7766](https://github.com/codewhale-hq/Codewhale/issues/7766)

#### **4. Key PR Progress (Top 20)**
*   **[#7789] feat(tui): rebuild the answer message when a session resumes**: Fixes the persistence of chosen answers across session resume events by rebuilding turns from API messages. [PR #7789](https://github.com/codewhale-hq/Codewhale/pull/7789)
*   **[#7762] feat(tui): rejoin a chosen answer to the transcript**: Ensures choices made in `request_user_input` sheets persist as jumpable messages in the transcript. [PR #7762](https://github.com/codewhale-hq/Codewhale/pull/7762)
*   **[#7785] fix(session): don't create the export directory before validating the target**: Prevents mutation of the session store (empty directories) when export validation fails. [PR #7785](https://github.com/codewhale-hq/Codewhale/pull/7785)
*   **[#7780] fix(tools): split shell cwd rejection advice by cause**: Corrects model guidance so recovery hints match whether the CWD is explicitly set or derived. [PR #7780](https://github.com/codewhale-hq/Codewhale/pull/7780)
*   **[#7778] fix(tools): stop citing the retired File tool in tool output**: Removes references to the retired `File` tool from apply-patch and read-only shell refusal strings. [PR #7778](https://github.com/codewhale-hq/Codewhale/pull/7778)
*   **[#7776] fix(config): drop the nonexistent api.deepseeki.com compat host**: Cleans up the built-in DeepSeek binding and legacy-root provider guesses referencing the decommissioned host. [PR #7776](https://github.com/codewhale-hq/Codewhale/pull/7776)
*   **[#7765] [area:localization, lang:zh] Describe Python code mode and tool discovery**: Updates Simplified Chinese and English tool guides to describe `execute_tools` as Python and distinguish list vs. search signatures. [PR #7765](https://github.com/codewhale-hq/Codewhale/pull/7765)
*   **[#7763] fix(release): compare the full native version in the npm smoke test**: Fixes a version string matching bug where `"0.10.50".includes("0.10.5")` incorrectly passed. [PR #7763](https://github.com/codewhale-hq/Codewhale/pull/7763)
*   **[#7783] feat(engine): expose route output budget to hosts**: Exposes the output token budget to hosts embedding the engine to prevent silent `max_tokens` drift. [PR #7783](https://github.com/codewhale-hq/Codewhale/pull/7783)
*   **[#7784] feat(engine): add turn-bound cancellation to the host handle**: Adds a cancel surface on `EngineHandle` for multi-turn sessions with engine-self-start follow-up turns. [PR #7784](https://github.com/codewhale-hq/Codewhale/pull/7784)

#### **5. Feature Request Trends**
The issue stream reveals a strong focus on **tool catalog integrity and model alignment**. There is a recurring demand for tools to be truly "discoverable and dispatchable" (exemplified by #7770), with developers frustrated by tools appearing in lists but failing at runtime. Additionally, **state persistence and session consistency** are major pain points, specifically regarding to-do list staleness (#7788) and session JSON advancement freezes (#7769). Localization efforts are also active, with recent PRs targeting Chinese tool guides and provider contract gating.

#### **6. Developer Pain Points**
*   **Tool Discovery vs. Reality**: Models are misled by tools that are catalog-visible but functionally unavailable at runtime, leading to "not available" errors and stalled workflows.
*   **Session State Desynchronization**: Long-running sessions suffer from permanent freezes where the session JSON stops advancing, though checkpoints preserve the work.
*   **Stale Contextual Guides**: Model-facing tool descriptions often contradict the actual implementation (e.g., terminal ETX handling, edit fuzzy matching), causing confusion and failed tool calls.
*   **Catalog Drift**: Automatic compaction and version matching bugs (e.g., `0.10.50` including `0.10.5`) risk breaking production builds and retention policies.
*   **Provider Contract Misalignment**: Tools like `tool_choice` are being shipped to routes (e.g., Moonshot) that explicitly refuse them under strict modes, causing transport-level request failures.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*