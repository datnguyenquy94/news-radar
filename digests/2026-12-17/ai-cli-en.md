# AI CLI Tools Community Digest 2026-12-17

> Generated: 2026-12-17 05:30 UTC | Tools covered: 10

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

Here is the cross-tool comparison report for the 2026-12-17 community digest.

### 1. Ecosystem Overview
The AI CLI tools ecosystem in late 2026 is characterized by a maturation phase marked by a shift from rapid feature deployment to reliability, cost management, and platform integration. While the major players (Claude Code, OpenAI Codex, GitHub Copilot) jostle for market share, there is a universal industry trend toward stabilizing agent behavior, managing usage quotas transparently, and improving cross-platform compatibility. Smaller or specialized tools are focusing on niche extensibility and environment configuration. A recurring theme across all tools is the friction between powerful agent capabilities and the operational overhead of session management, resource leaks, and unpredictable usage limits.

### 2. Activity Comparison
The following table compares the volume of community activity (Issues, PRs, and Release status) for each major tool on 2026-12-17.

| Tool | Issues Open Today | PRs Open/Closed Today | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 (Hot Issues) + 1 Closed (#40572) | 1 Closed | 3 Minor Patches (v2.1.349-351) |
| **OpenAI Codex** | 10 (Hot Issues) | 20 (Key PR Progress) | 1 Alpha Release (0.179.0) |
| **Gemini CLI** | 10 (Hot Issues) | 10 (Key PR Progress) | 1 Nightly Release (v0.76.0) |
| **GitHub Copilot CLI** | 10 (Hot Issues) | 5 (Key PR Progress) | 4 Releases (v1.0.128-129) |
| **OpenCode** | 10 (Hot Issues) | 10 (Key PR Progress) | No New Versions |
| **Kimi Code CLI** | 0 | 0 | No Activity |
| **Qwen Code** | 9 (Hot Issues) | 9 (Key PR Progress) | 1 Release (v0.30.5) + SDK |
| **DeepSeek TUI** | 2 (Open) + 8 (Closed) | 10 (Key PR Progress) | No New Versions |
| **Pi** | 10 (Hot Issues) | 13 (Key PR Progress) | No New Versions |

### 3. Shared Feature Directions
Several critical needs are appearing across multiple tool communities, indicating industry-wide priorities:

*   **Session & State Management:** A pervasive pain point is the inability to properly terminate or migrate sessions. Issues like Claude Code's "Remote Control-only" regression (#92276) and OpenCode's failure to terminate MCP servers (#71963) highlight a need for robust lifecycle hooks. Similarly, Gemini CLI's browser agent lock recovery (#22232) and OpenCode's workspace leakage issues reflect a demand for deterministic session teardown.
*   **Cost Transparency & Quota Control:** Users are demanding better visibility into spending. Claude Code features requests for "Fixed Weekly Usage Budget" (#117796), OpenAI Codex complaints about "Usage limits preservation" (#58530), and GitHub Copilot concerns about "Unsustainable pool drawdown" (#68494). This signals a market wary of "hidden" token consumption, especially with parallel agents.
*   **Plugin & Skill Interoperability:** The fragmentation of plugin ecosystems is a cross-tool issue. Claude Code reports "Plugin Name Collisions" (#118060), OpenCode discusses global Hookify rules (#40572), and GitHub Copilot CLI faces "Skill Validation Rigidity" due to `SKILL.md` changes. There is a clear move toward standardized, namespaced skill definitions.
*   **Environment & Configuration Portability:** Managing data directories and credentials across Windows and macOS is a significant friction point. Claude Code requests `CLAUDE_DATA_DIR` relocation (#57998), Pi seeks `PI_STATE_DIR` environment variables (#13244), and OpenCode deals with macOS disk-write limits due to SQLite commits (#71940).

### 4. Differentiation Analysis
Tools differentiate sharply by target user, technical approach, and feature maturity:

*   **Claude Code vs. OpenAI Codex:** Claude Code targets power users and automation engineers, focusing on deep system integration (MCP servers, Platform plugins) and reliability patches. Its community is actively debugging "silent model changes" and "usage limit regressions." In contrast, OpenAI Codex appeals to a broader developer base but faces acute "rate-limiting and quota inconsistencies" post-Chat/Work integration, with users fearing tiered access models that diminish Plus subscription value.
*   **Gemini CLI vs. Qwen Code:** Gemini CLI is heavily focused on "Agent Autonomy" and "AST-aware" tooling, aiming to reduce token waste via syntax-aware file reads. It is iterating rapidly on the underlying toolchain (79% token counting speedup). Qwen Code, while also releasing a major v0.30.5 update, differentiates itself by enhancing the **Web Shell** experience with PR previews and Merge/Draft support, targeting developers integrated directly into GitHub workflows rather than just local CLI usage.
*   **GitHub Copilot CLI:** Positioned as the "media-rich" companion, it recently added audio/video support for GPT-6.3 Astra. However, it struggles with "Windows Sandbox Stability" and "Credential Manager Flooding," making it the most platform-specific and currently unstable option for Windows power users.
*   **Pi & DeepSeek TUI:** These represent the " specialist" end of the spectrum. Pi focuses on ESM compatibility, durable execution models, and canvas extensibility. DeepSeek TUI is a text-centric, terminal-focused tool emphasizing security infrastructure (GitHub alerts) and CJK search optimization, appealing to users who prioritize raw terminal performance over graphical features.

### 5. Community Momentum & Maturity
*   **Most Active:** **OpenAI Codex** and **Claude Code** show the highest issue volumes and release frequencies, indicating the most active development pipelines and largest user bases currently engaged in feedback loops.
*   **Rapid Iterators:** **Gemini CLI** and **Qwen Code** are pushing significant performance optimizations (e.g., 79x token counting speedup, Web Shell PR previews) alongside bug fixes, suggesting a "polish 2.0" phase where they are optimizing existing architectures.
*   **Stable but Static:** **OpenCode**, **Pi**, and **DeepSeek TUI** show lower velocity but high issue closure rates, indicating mature, stable tools where the community is focused on bug fixes and niche feature requests rather than core architectural shifts.

### 6. Trend Signals
*   **The "Quota Crisis":** The most potent industry trend is the reaction to unpredictable AI usage costs. The sheer volume of issues regarding "usage limits," "capacity errors," and "token drain" suggests that developers are losing trust in the pricing models of major providers. Future tools will likely compete on "cost predictability" as much as capability.
*   **Extensibility over Raw Power:** There is a strategic pivot from "making the model smarter" to "making the CLI easier to customize." The consensus across Claude Code, OpenCode, and Pi is that the future lies in hook systems, global rule management, and environment variable portability, allowing developers to tailor the AI to their specific workflows without fighting the tool's defaults.
*   **Cross-Platform Windows Friction:** Windows remains the primary source of bugs across *every* tool surveyed (Claude Code, Codex, Copilot, Pi, DeepSeek). Issues range from "Orphaned tgrep.exe" and "Access is denied" AppContainer errors to "ConPTY" integration failures. This signals that despite AI's growth, the underlying OS integration of these CLIs is a significant unsolved technical debt.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

Here is the Claude Code Skills community highlights report.

### 1. Top Skills Ranking
These 8 PRs represent the most-discussed Skills in the repository, sorted by activity volume.

| Rank | PR # | Title & Link | Author | Functionality | Highlights | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **[#1742](https://github.com/anthropics/skills/pull/1742)** | fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers | Kuldeeep18 | **MCP Integration** | Fixes critical compatibility for MCP v2+, renaming `streamablehttp_client` to `streamable_http_client` and updating custom header configuration. High community relevance due to MCP v2 adoption. | Open |
| **2** | **[#1298](https://github.com/anthropics/skills/pull/1298)** | fix(skill-creator): isolate trigger evals and handle Windows and runtime failures | MartinCajiao | **Skill Development** | Addresses false trigger evaluations and subprocess pipe failures on Windows. Critical for reliable skill validation and deployment pipelines. | Open |
| **3** | **[#1245](https://github.com/anthropics/skills/pull/1245)** | Add notion-spec-to-implementation and quantitative-resume-auditor skills | mrdesouzaphd-cmyk | **Productivity / Documentation** | Proposes two new skills: one for transforming Notion specs into implementation tasks, and another for auditing resumes. Reflects demand for AI-assisted document workflows. | Open |
| **4** | **[#525](https://github.com/anthropics/skills/pull/525)** | Add pyxel skill for retro game development | kitao | **Game Development** | Adds a Pyxel skill for building, debugging, and playtesting retro games in Python, covering pixel art, sprites, and tilemaps. A niche but active community request. | Open |
| **5** | **[#1980](https://github.com/anthropics/skills/pull/1980)** | webapp-testing: avoid shell=True in with_server.py | Pcmhacker-piro | **Web Testing** | Security fix removing `shell=True` from `with_server.py` to prevent command injection (CWE-78) risks in web application testing. | Open |
| **6** | **[#1771](https://github.com/anthropics/skills/pull/1771)** | feat(skills): add proofcore-contract-auditor for smart contract notarization | ProofCore-Protocol | **Web3 / Security** | Introduces a skill for automated static analysis of Solidity/Rust smart contracts, anchoring audit proofs to the TON Blockchain. Represents growing Web3 interest. | Open |
| **7** | **[#1975](https://github.com/anthropics/skills/pull/1975)** | pptx: reject --cols below 1 in thumbnail.py | gerardrecinto | **Document Formatting** | Minor but important fix for PowerPoint thumbnail generation, preventing crashes from invalid `--cols` arguments. | Open |
| **8** | **[#1977](https://github.com/anthropics/skills/pull/1977)** | algorithmic-art: wrapAround() now wraps | gerardrecinto | **Algorithmic Art** | Fixes a modulo bug in `wrapAround()` to correctly handle negative values, ensuring outputs stay within `[0, max)`. | Open |

### 2. Community Demand Trends
Analysis of open Issues reveals the community's most-anticipated Skill directions:

*   **Workflow Automation & Security:** There is significant focus on infrastructure stability. Issues #1980 and #1298 highlight a demand for safer, more reliable skill execution (avoiding `shell=True`, fixing trigger evals), suggesting the community values robustness over raw features.
*   **Cross-Platform & Integration:** PRs like #1742 (MCP v2) and #1681 (skill-creator paths) indicate a strong need for Skills to work seamlessly across different MCP versions and execution environments (Windows vs. Linux/Mac).
*   **Specialized Tooling:** Beyond general code generation, the community is actively requesting Skills for specific domains: **Web3 smart contract auditing** (#1771), ** retro game dev** (#525), and **Notion-to-implementation** (#1245).

### 3. High-Potential Pending Skills
These active-comment PRs are awaiting merge and likely to land soon:

*   **#1997: fix(skill-creator): parse YAML frontmatter scalars correctly** (Author: BichengWang) – Fixes a parsing bug that could corrupt skill metadata during optimization. High impact on skill reliability.
*   **#1976: webapp-testing: report textarea and select correctly in element_discovery.py** (Author: gerardrecinto) – Fixes element reporting for common HTML forms, improving web testing accuracy.
*   **#1975: pptx: reject --cols below 1 in thumbnail.py** (Author: gerardrecinto) – A targeted fix for the `theme-factory` skill's thumbnail generation.

### 4. Skills Ecosystem Insight
The community's most concentrated demand at the Skills level is **robust, cross-platform workflow automation and integration.** While new domain-specific Skills (games, Web3, docs) are popular, the highest volume of discussion centers on fixing execution bugs, improving trigger reliability, and ensuring Skills function safely across different MCP versions and operating systems. The ecosystem is maturing from "feature addition" toward "stability and integration."

---

Here is the Claude Code community digest for 2026-12-17.

### **Today's Highlights**
The Claude Code team released three minor patches (v2.1.349, v2.1.350, v2.1.351) focused on reliability and bug fixes. Most significantly, v2.1.349 introduced **opt-in beta support for subscribing to events from MCP servers**, alongside the new **Claude Platform** built-in plugin for API documentation search. This marks a key step toward deeper system integration and plugin extensibility.

### **Releases**
*   **v2.1.351 / v2.1.350 / v2.1.349**: Three consecutive patch releases. v2.1.349 added MCP event subscription (beta on Pro/Max/Ultra) and the Claude Platform plugin. Subsequent patches (350, 351) contain bug fixes and reliability improvements.

### **Hot Issues (Top 10)**
1.  **#92276: Desktop Remote Control Regression** (24 comments) – A regression since version 1.44121.4 prevents auto-enabling Remote Control for scheduled-task sessions on Windows. Users report the feature is broken, impacting automation workflows.
2.  **#57998: CLAUDE_DATA_DIR Relocation** (19 comments) – A highly upvoted (41 👍) feature request to allow relocating the `%APPDATA%\Claude\` directory via an environment variable, addressing storage management on Windows.
3.  **#116200: Usage Limits Regression** (15 comments) – Users report usage limits are reaching capacity much faster since Dec 10, 2026, specifically when using parallel agents and subagents.
4.  **#117796: Fixed Weekly Usage Budget** (4 comments) – A feature request for a fixed weekly budget and absolute usage transparency using a dynamic 5-hour window, aiming to give users better cost control.
5.  **#118035: Default Model Silent Change** (1 comment) – A bug where the default model silently changed from Opus 5.5 to Fable 5.2 on the Max plan without user selection on Dec 16.
6.  **#118037: Remote Control-Only Session** (1 comment) – After resuming a session with `claude --continue` in a terminal, the Desktop app session becomes "Remote Control-only" and fails to connect.
7.  **#118060: Plugin Name Collisions** (1 comment) – Reports of plugin/skill duplication, name collisions, and drift across official and community marketplaces.
8.  **#118034: Memory Leak in Desktop App** (1 comment) – The main process grows ~1.5 GB in seconds when ~25 local Code sessions are open, causing the app to be killed without a crash report.
9.  **#117860: MCP OAuth Refresh Token Race** (1 comment) – Concurrent sessions on one machine share a refresh token; rotation by one session can revoke the grant for others connecting to the same MCP server.
10. **#117922: Chat/Code Siloing** (1 comment) – A high-priority UX issue where Desktop Code sessions and Chat conversations cannot communicate, requiring manual handoff files to bridge the gap.

### **Key PR Progress**
*   **#40572 (Closed)**: feat: Add support for global Hookify rules. This PR merged support for loading Hookify rules from a global directory (`~/.claude/`), allowing users to configure rules that apply across all projects alongside project-specific `.claude/` rules.

### **Feature Request Trends**
The issue stream reveals a strong focus on **cost management and transparency**. Users are actively requesting mechanisms to cap spending, such as the "Fixed Weekly Usage Budget" (#117796) and better visibility into usage limits. There is also significant demand for **environment customization** on Windows, specifically the ability to redirect the `CLAUDE_DATA_DIR` (#57998) to manage app storage. Additionally, **plugin and skill interoperability** is a pain point, with requests for project-scoped LSP configuration (#89472) and better quote-reply handling (#95733).

### **Developer Pain Points**
1.  **Session State & Environment**: Users struggle with the Claude Desktop app's session state (e.g., sessions becoming "Remote Control-only" after resuming via CLI) and the inability to relocate app data directories on Windows.
2.  **Model & Cost Surprises**: Silent changes to default models and rapid usage limit depletion (especially with parallel agents) cause friction and distrust in pricing models.
3.  **Plugin Ecosystem Fragility**: The community reports issues with plugin name collisions, duplicate skills, and a lack of global rule management, making the plugin/skill system difficult to maintain across projects.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest
**Date:** 2026-12-17

## 1. Today's Highlights
The Codex ecosystem continues to grapple with severe rate-limiting and quota inconsistencies following the Chat/Work integration. The most pressing issue involves the abrupt weekly usage reset and disproportionate token consumption, while simultaneously, the platform faces recurring capacity errors that prevent Pro subscribers from accessing their purchased models. Additionally, the latest alpha release (0.179.0) introduces refinements to the CLI, though user sentiment remains focused on stability and fair usage limits.

## 2. Releases
*   **rust-v0.179.0-alpha.5.1**: Released as `0.179.0-alpha.5.1`. This internal update bumps the Rust toolchain dependency to 1.97.1 (via PR #35882) and represents a minor incremental update to the core runtime.

## 3. Hot Issues (Top 10)

*   **#58530: Usage limits preservation** (194 comments, 👍225): A critical appeal from the community to preserve ChatGPT High and Codex/Work access for Plus subscribers. Users argue that current restrictions disproportionately impact individual creators and fear a tiered access model that diminishes the value of Plus subscriptions.
*   **#68137: Weekly usage discrepancy** (12 comments, 👍59): Reports a 51% reduction in local tokens despite only using 12% of the weekly allowance post-Chat/Work merge. Users note the weekly reset date shifting unexpectedly early, causing sudden quota exhaustion.
*   **#68686: Audio transcription abort** (4 comments, 👍0): A newly reported bug where audio transcription fails across all media formats with the error "audio transcript provider returned an incomplete batch," crashing the entire turn.
*   **#68731: Model at capacity** (3 comments, 👍0): Pro users on Windows report being repeatedly locked out with "Selected model is at capacity," despite having active subscriptions and credits, suggesting a systemic capacity allocation bug.
*   **#68477: Unexplained usage spike** (2 comments, 👍1): Pro $100 accounts migrating to shared limits saw a 47% credit drain in under a day, with accounting reportedly unverified, raising concerns about billing accuracy.
*   **#68494: Unsustainable pool drawdown** (2 comments, 👍1): Pro users on Windows report unsustainable depletion of the shared usage pool even with default speed settings and GPT-6.3 Astra, questioning the efficiency of the new model.
*   **#68683: Rapid token consumption** (3 comments, 👍0): Users observe unexplained rapid token consumption with "GPT-6.2 Astra mittel," suspecting recent updates have altered resource allocation.
*   **#68749: Model at capacity (recurring)** (2 comments, 👍0): A duplicate report of the capacity error on Pro subscriptions, highlighting a persistent inability to access models regardless of time of day.
*   **#66690: Work Local stuck reconnecting** (9 comments, 👍0): Windows users report ChatGPT Work Local getting stuck on "Reconnecting to this computer…," blocking local execution workflows.
*   **#62721: Cloud executor provisioning fails** (9 comments, 👍0): Fresh web chats fail to provision cloud executors, preventing Work from generating files in new conversations.

## 4. Key PR Progress (Top 20)
*   **#68751**: Dismiss resolved subagent app sign-in prompts in the TUI. Closes a UX friction point where prompts from multiple subagents reuse RPC request IDs.
*   **#68750**: Remove the opt-in TUI session recorder. Addresses privacy concerns by removing JSONL session recording capabilities and associated environment variables.
*   **#68748**: Skip Bash highlighting for TUI commands with long tokens. Fixes a performance issue where long tokens with `=` arguments trigger expensive grammar backtracking.
*   **#68734**: Format GPT model names consistently across the TUI. Unifies model display naming between the model picker and thread usage views.
*   **#68728**: Cache top-level tool declarations and hashes within a turn. Optimizes performance by reusing previously serialized tool specs rather than recalculating them on every step.
*   **#68719**: Distinguish delegations and automation prompts from tool results. Adds metadata identification to prevent prompt contamination in tool output parsing.
*   **#68704**: Add opt-in image blob storage for local rollouts. Introduces a feature flag to store image data separately from rollout references, improving cache management.
*   **#68702**: Hide redundant `skills.read` handles in the host skill catalog. Cleans up the skill selection UI by preventing pathless host skills from appearing twice.
*   **#68698**: Keep the persistent goal timer aligned when paging in the TUI. Fixes a rendering bug on specific terminals where timer digits shift or push the footer past the viewport boundary.
*   **#68696**: Add `--forced-login-method` to `codex app-server`. Provides CLI administrators with a startup flag to restrict login methods to either `chatgpt` or `api`, ignoring saved credentials for the other.

## 5. Feature Request Trends
The issue data reveals a strong preoccupation with **quota fairness and model access**. The top-rated issue (#58530) underscores user anxiety regarding the preservation of high-tier features (ChatGPT High) for Plus subscribers following the integration of Codex/Work limits. There is a clear demand for **transparent usage tracking**, as seen in #68137 and #68477, where users seek clarity on how their weekly allowances are calculated and migrated. Furthermore, **stability of the local execution environment** is a recurring theme, with multiple issues (#66690, #62721) focusing on the reliability of ChatGPT Work Local and cloud executor provisioning.

## 6. Developer Pain Points
*   **Rate-Limit & Quota Instability**: The most pervasive frustration is the unpredictability of weekly limits. Users report sudden resets (#68137), unverified billing spikes (#68477), and capacity errors that lock them out of models they pay for (#68731, #68749).
*   **Work Local Reliability**: A significant portion of bug reports concern the "Reconnecting..." state and executor provisioning failures (#66690, #62721), indicating a broken bridge between the cloud service and local machines for Pro/Plus users.
*   **Consistent Capacity Errors**: A high frequency of "Selected model is at capacity" errors (#68686, #68731, #68749) suggests a mismatch between user subscription status and the server's capacity allocation logic, causing friction for paying customers.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

Here is the Gemini CLI community digest for 2026-12-17.

### **Today's Highlights**
The community is actively addressing resilience and efficiency bottlenecks. A critical fix was merged to make the `codebase_investigator` subagent's turn-limiting behavior idempotent, preventing false "GOAL" success reports. Simultaneously, performance work is underway to drastically speed up agent sanitization routines, promising a ~70% runtime reduction. These changes reflect a focus on stabilizing agent behavior while optimizing the underlying toolchain.

### **Releases**
*   **v0.76.0-nightly.20261217.g34a994f4e**: Released today. Key fixes include making older tool response collapsing idempotent and batch-gated, and scoping the CI linter cache by runtime to ignore `.gemini-linters`.

### **Hot Issues** (Top 10)
1.  **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** (14 comments): Subagent `codebase_investigator` reports `status: "success"` and `Termination Reason: "GOAL"` even when hitting `MAX_TURNS`. This discrepancy between the agent's reported status and its actual turn limit is a critical reliability bug for automated workflows.
2.  **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** (9 comments): Proposal to leverage Gemini 3 models' native bash affinity via "Zero-Dependency OS Sandboxing." This aims to let models use standard POSIX tools directly, potentially reducing the need for custom skills.
3.  **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)** (8 comments): Feature request for "Automatic session takeover and lock recovery" for the `browser_agent` to handle persistent session locks gracefully instead of failing fast.
4.  **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** (7 comments): EPIC tracking the impact of "AST-aware file reads, search, and mapping." The community is assessing if syntax-aware tools can reduce token waste from misaligned reads.
5.  **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** (7 comments): User anecdote that Gemini does not utilize custom skills and sub-agents sufficiently on its own, requiring explicit instruction to engage them.
6.  **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)** (5 comments): Bug report that the Browser Agent ignores `settings.json` overrides (e.g., `maxTurns`), despite the `AgentRegistry` correctly merging these settings initially.
7.  **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)** (5 comments): Browser subagent failure specifically in Wayland environments, a recurring platform-specific stability issue.
8.  **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** (4 comments): Model frequently creates temporary scripts in random directories when restricted to shell execution, creating cleanup overhead.
9.  **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)** (3 comments): CLI encounters a 400 error when more than 128 tools are available, highlighting a scalability limit in tool management.
10. **[#30825](https://github.com/google-gemini/gemini-cli/issues/30825)** (3 comments): Shell tool runs `bash -lc` commands in a non-login shell since a recent change, causing environment variables (PATH, nvm, rbenv) to be lost.

### **Key PR Progress** (Top 10)
1.  **[#30878](https://github.com/google-gemini/gemini-cli/pull/30878)**: Optimizes `estimateTextTokens` with a UTF-8 byte-length ASCII fast path, speeding up token counting by **79.1%** (4.91x faster) when `charsPerToken` is not a power of two.
2.  **[#30877](https://github.com/google-gemini/gemini-cli/pull/30877)**: Adds fast-path probes in agent sanitization utilities, reducing `sanitizeErrorMessage`/`sanitizeThoughtContent` runtime by **69.8%** (3.34x faster) on realistic streaming workloads.
3.  **[#30861](https://github.com/google-gemini/gemini-cli/pull/30861)**: Fixes `applyIndentation` to preserve relative dedents when `replace` falls back to flexible/regex/fuzzy matching, preventing indentation artifacts in edited files.
4.  **[#30879](https://github.com/google-gemini/gemini-cli/pull/30879)**: Fixes `read_file` line counting; a trailing newline no longer counts as an extra line, correcting false `isTruncated` flags on multi-line reads.
5.  **[#30841](https://github.com/google-gemini/gemini-cli/pull/30841)**: Eliminates local-shell-output false positives in untrusted flag checks for `YOLO`, `AUTO_EDIT`, and `DEFAULT` runs, hardening security without relaxing existing protections.
6.  **[#30881](https://github.com/google-gemini/gemini-cli/pull/30881)**: Fixes `getDiffStatFromPatch` to correctly count `++` and `--` lines at the start of content, resolving statistics calculation bugs in diff parsing.
7.  **[#30705](https://github.com/google-gemini/gemini-cli/pull/30705)**: Ensures legacy checkpoint fallbacks stay within the checkpoint directory, preventing path traversal vulnerabilities via tags like `x/../../name`.
8.  **[#30710](https://github.com/google-gemini/gemini-cli/pull/30710)**: Updates the VS Code IDE companion to refresh open files when a folder is deleted or renamed, preventing stale file paths in the IDE context.
9.  **[#30585](https://github.com/google-gemini/gemini-cli/pull/30585)**: Fixes `/auth signout` to clear saved Gemini API keys stored in `HybridTokenStorage`, resolving a credential persistence bug.
10. **[#30579](https://github.com/google-gemini/gemini-cli/pull/30579)**: Prevents a corrupt sandbox policy file from silently dropping `readonly` and `allowOverrides` restrictions, ensuring policy integrity.

### **Feature Request Trends**
The issue landscape reveals a strong momentum toward **agent autonomy and intelligence**.
*   **Subagent Orchestration**: There is significant demand for better subagent utilization. Requests range from making subagents "backgroundable" (Issue #22741) to improving their "self-awareness" of CLI flags and hotkeys (Issue #21432). Users want the CLI to automatically delegate tasks like code reviews or build fixes using specialized parallel subagents (Issues #22600, #22602).
*   **AST & Context Awareness**: A recurring theme is the move toward "AST-aware" tools (Issues #22745, #22747). The community is investigating whether syntax-aware file reads and searches can reduce token bloat and improve the precision of codebase investigations, moving away from regex-based or blind file reads.
*   **Security & Sandboxing**: There is a clear push for models to operate with native bash affinity within secure sandboxes (Issue #19873), reducing the dependency on custom skills and improving the "agency" of the CLI without compromising user data safety.

### **Developer Pain Points**
*   **Environment Persistence**: A frequent frustration is the loss of environment context. The shell tool running non-login shells (Issue #30825) breaks PATH and version managers (nvm/rbenv), and the Browser Agent ignoring `settings.json` overrides (Issue #22267) forces users to reconfigure settings manually.
*   **Agent Reliability & Transparency**: Users report a mismatch between agent status and actual progress. The `codebase_investigator` falsely reporting "GOAL" success (Issue #22323) and the Browser Agent hitting turn limits silently (Issue #22267) create uncertainty in long-running automation tasks.
*   **Tool Scalability**: Managing a large number of available tools causes practical failures, with the CLI hitting 400-error limits (Issue #24246), suggesting a need for smarter tool scoping and filtering strategies.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

**GitHub Copilot CLI Community Digest**
**Date:** 2026-12-17

### 1. Today's Highlights
The release of Copilot CLI v1.0.128 introduces significant advancements in Agent Plugins and media handling, adding Agent Plugins 1.1 support with portable hooks and skills, while enabling audio attachments for GPT-6.3 Astra. However, the release cycle was accompanied by a wave of Windows-centric bugs, including credential manager flooding and AppContainer access denied errors, highlighting the platform's current stability challenges.

### 2. Releases
*   **v1.0.129-2:** Focuses on sandbox stability, fixing filesystem restrictions on macOS and permitting Deno commands to cache remote modules on Windows without explicit `DENO_DIR` configuration.
*   **v1.0.129-1:** Adds the ability to load project skills from `.copilot/skills/` and MCP servers from `.copilot/mcp-config.json` in trusted workspaces, streamlining local development setups.
*   **v1.0.129-0:** Introduces a default disable of built-in Computer Use when MCP sandboxing is enabled, alongside a new `sandbox.computerUseBypass` setting and `/sandbox` dialog for opting into unsandboxed execution.
*   **v1.0.128:** The major release adds Agent Plugins 1.1 support (portable hooks and skills), MCP profiles and extensions, and allows attaching WAV, MP3, M4A, WebM, and Ogg recordings to prompts for GPT-6.3 Astra.

### 3. Hot Issues (Top 10)
*   **[#5787]** Windows: Orphaned `tgrep.exe` after VS Code updates causes a deadlock blocking new sessions for up to 3 hours. *(Critical for Windows users; 0 comments)* [Link](https://github.com/github/copilot-cli/issues/5787)
*   **[#5786]** Windows: Remote Control fails to persist captured tool output due to "Access is denied" (os error 5). *(Stability blocker; 0 comments)* [Link](https://github.com/github/copilot-cli/issues/5786)
*   **[#5782]** Intel Mac binary failures in v1.0.128: `dyld` fails to set up thread-local variables, preventing the CLI from starting on older Macbooks. *(Platform regression; 0 comments)* [Link](https://github.com/github/copilot-cli/issues/5782)
*   **[#5774]** Regression in 1.0.128: Plugin skills fail to load when `SKILL.md` frontmatter uses VS Code-documented fields (`user-invocable`, `argument-hint`). *(Breaking change for plugin developers; 1 comment, 3 👍)* [Link](https://github.com/github/copilot-cli/issues/5774)
*   **[#5771]** Windows Entra login fails with `AADSTS65002` requesting Microsoft Graph token. *(Authentication blocker on Windows; 2 comments)* [Link](https://github.com/github/copilot-cli/issues/5771)
*   **[#5788]** Feature request: Support native video input and audiovisual understanding with GPT-6.3 Astra. *(High-demand feature; 0 comments)* [Link](https://github.com/github/copilot-cli/issues/5788)
*   **[#5785]** Feature request: Allow dismissing repeated administrator-managed model notices. *(Usability friction; 0 comments)* [Link](https://github.com/github/copilot-cli/issues/5785)
*   **[#5783]** Assisted Permissions in autopilot denies pre-approved actions with no approval path. *(Workflow friction; 0 comments)* [Link](https://github.com/github/copilot-cli/issues/5783)
*   **[#5777]** Feature request: Show when `!` shell commands run outside the sandbox. *(Security transparency; 1 comment)* [Link](https://github.com/github/copilot-cli/issues/5777)
*   **[#5776]** BYOK: Changing reasoning effort via `/model` sends stale `reasoning.effort` to the provider. *(API consistency bug; 0 comments)* [Link](https://github.com/github/copilot-cli/issues/5776)

### 4. Key PR Progress
*   **#5774 Fix:** Addresses the skill loading regression in v1.0.128 where `SKILL.md` frontmatter fields like `user-invocable` caused failures.
*   **#5771 Fix:** Works to resolve the `AADSTS65002` Entra ID sign-in failure on Windows by correcting the Microsoft Graph token request.
*   **#5788 Feature:** Proposes native video input support via GPT-6.3 Astra's `video_read` tool, extending the recent audio attachment capability.
*   **#5785 Feature:** Proposes a setting to dismiss repeated administrator-managed model notices per session.
*   **#5777 Feature:** Implements a mechanism to indicate whether `!` commands execute inside or outside the sandbox.

### 5. Feature Request Trends
The community is heavily requesting enhanced media support, with specific calls for native **video understanding** via GPT-6.3 Astra alongside the recently added audio attachments. There is also a strong focus on **Windows authentication stability**, specifically resolving Entra ID sign-in failures and credential manager bloat. Furthermore, developers are seeking **greater transparency and control** over sandbox behavior, specifically requesting indicators for `!` shell commands and the ability to bypass Computer Use restrictions when MCP sandboxing is active.

### 6. Developer Pain Points
*   **Windows Sandbox Stability:** A recurring theme of "Access is denied" errors when running shell tools (git, powershell) inside Windows AppContainers, often requiring session restarts or specific capability configurations.
*   **Credential Manager Flooding:** Windows users report that Copilot CLI floods the Credential Manager with `copilot-keychain-chunk` entries, preventing other applications from writing credentials and breaking tools like `az devops login`.
*   **Skill Validation Rigidity:** The v1.0.128 strict validation of `SKILL.md` frontmatter is breaking existing Agent Plugins that utilize VS Code-documented fields, requiring maintainers to update their skill definitions.
*   **Persistent State Issues:** Issues regarding orphaned `tgrep` processes and accumulated OAuth tokens in credential managers that persist across sessions and require manual cleanup or restarts to resolve.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

Here is the OpenCode community digest for 2026-12-17.

### **Today's Highlights**
A wave of activity occurred on 2026-12-17, driven by 11 issues and 13 PRs merged or opened today. The most significant items center on stability: a critical SQLite disk-write limit on macOS exceeding OS thresholds, a bug where closing sessions fails to terminate MCP servers, and several fixes addressing desktop UI stalls and truncated PNGs in model requests. These suggest a focused push toward reliability and polish ahead of the v2 release.

### **Releases**
No new versions were published in the last 24 hours.

### **Hot Issues** (10 noteworthy)
*   **[#71940] macOS disk-write limit exceeded**: The `opencode-cli` process triggers macOS's 24.86 KB/s disk-write quota due to frequent SQLite commits during agent turns. This is a platform-specific stability blocker for macOS users. (5 comments)
*   **[#71966] Broken PNG blocks session**: A malformed PNG (missing CRC bytes) sent by the agent renders the session uncontinuable. This data corruption issue requires a fix in core packaging logic. (2 comments)
*   **[#71963] `session/close` fails to terminate MCP servers**: Calling close on a session with `stdio` MCP servers reports success but leaves the child process running. This causes resource leaks and orphaned processes. (2 comments)
*   **[#71987] Web search failures lose diagnostics**: Transport failures timeouts, and schema errors collapse into a generic "Unable to search" message, stripping provider, status, and retry context. (1 comment)
*   **[#71955] Same worktree appears as multiple projects**: Legacy project rows are re-created on every new session, cluttering the sidebar with duplicate folder entries for the same worktree. (1 comment)
*   **[#71973] Large `browser_evaluate` strings wedge VM**: Results exceeding ~29,600 ASCII characters cause the built-in browser plugin VM to freeze, timing out subsequent MCP calls. (1 comment)
*   **[#71981] Shell scanner resolves chained relative `cd` paths incorrectly**: `ShellParse.scan` evaluates chained `cd` commands against the original CWD instead of tracking the current directory, producing false external path detection. (1 comment)
*   **[#71978] Grok Build (Cursor account) provider request**: A feature request for device code login support for the renamed Grok Build provider, bridging the gap for Cursor account users. (1 comment)
*   **[#71989] Google Vertex transient failure misclassified**: Brief network/DNS blips during ADC token refresh are thrown as non-retryable `Missing auth credential` errors, breaking connectivity despite valid credentials. (0 comments)
*   **[#71948] Filenames show through pinned heading**: A rendering overlap issue where filenames briefly appear through expanding tool group headings at the timeline top. (1 comment)

### **Key PR Progress** (10 important)
*   **[#71988] Fix: preserve web search request error diagnostics**: Addresses #71987 by ensuring transport failures, timeouts, and decode errors retain provider, status, and cause metadata. (Open)
*   **[#71979] Fix: avoid quadratic browser result truncation**: Optimizes `browser_evaluate` string scanning to prevent VM wedging on large results, closing #71973. (Closed)
*   **[#71983] Fix: isolate workspace and route resolution across servers**: Prevents stale directories and sessions from leaking across server routes and composer gating. (Open)
*   **[#71986] Fix: isolate review, files, and diff surfaces per server**: Guards sidebar width clamps and prevents diffs/contents from bleeding across server connections. (Open)
*   **[#71982] Fix: eliminate idle tracked poll storms**: Stops idle polling and unchanged layout callbacks from dirtying tracked desktop state, eliminating per-poll allocations. (Open)
*   **[#71980] Fix: keep truncated PNGs out of model requests**: Strips invalid PNGs (missing CRC bytes) from being forwarded to the model, closing #71966. (Open)
*   **[#71971] Feat: add message action setting**: Adds `session.message_action` to cli.json, allowing users to choose between "Jump" or "Revert" behavior for message actions. (Open)
*   **[#71970] Feat: make interrupt takeback opt-in**: Introduces `session.interrupt_behavior` to allow users to retain the previous stop-only interrupt behavior instead of unconditional takeback. (Open)
*   **[#67971] Fix: expose MiniMax effort levels as variants**: Closes #71609 and #54801, exposing MiniMax M3.1-Flash and M4 effort level variants in the provider configuration. (Open)
*   **[#71961] Fix: harden server teardown**: Closes stuck dialogs, prevents stale cross-server state, and guards empty spreadsheet navigation from panicking during server removal. (Closed)

### **Feature Request Trends**
The most requested feature directions this cycle center on **desktop ergonomics and provider flexibility**. Users are asking for persistent, grouped session lists on the left sidebar (#71974), the ability to dock side-region panels on the left (#61590), and timestamp visibility in session transcripts (#62857). On the provider side, there is demand for dynamic context length detection for OpenAI-compatible endpoints (#40908) and exposing reasoning effort settings for models like Minimax DeepSeek Flash (#71609, #67971). Additionally, users want better account linking, specifically a Grok Build (formerly Cursor) provider with device code login (#71978).

### **Developer Pain Points**
Several high-frequency frustrations emerged today:
*   **MCP Server Lifecycle**: The `session/close` endpoint failing to terminate `stdio` MCP servers (#71963) is a recurring source of resource leaks and orphaned processes.
*   **SQLite IO Throttling**: macOS users hit the OS disk-write limit due to verbose SQLite commits during every agent turn (#71940), requiring backend optimization.
*   **Data Corruption in Model Inputs**: Truncated or malformed PNGs and large browser evaluate strings (#71966, #71973) crash or wedge the agent VM, forcing manual session resets.
*   **Path Resolution Bugs**: Shell permission scanners incorrectly resolving chained `cd` paths (#71981) and duplicate project rows in the sidebar (#71955) create noise and confusion in multi-project workflows.
*   **Diagnostic Visibility**: Web search failures and transient auth errors collapsing into generic messages (#71987, #71989) strip developers of the context needed to debug connectivity issues.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

### Pi Community Digest
**Date:** 2026-12-17

---

### 1. Today's Highlights
The Pi ecosystem saw significant activity yesterday with 16 issues and 13 PRs merged, focusing heavily on stability fixes, canvas improvements, and extension integrations. A notable trend is the migration toward environment variable support and ESM compatibility, alongside refinements to the durable execution model and MCP protocol handling.

### 2. Releases
No new versions were published in the last 24 hours.

### 3. Hot Issues (10 Notable)
*   **[#13265] Migrate cross-spawn to named imports** (Closed): Critical ESM compatibility fix. Pi packages still default-import `cross-spawn`, but v8 uses only named exports (`spawn`, `spawnSync`). This breakage affects all consumers.
*   **[#13264] Stale bundled opencode-go catalog** (Closed): `@earendil-works/pi-ai@1.10.0` ships a provider catalog missing recent models like `deepseek-v4.1-flash-fast` and `muse-ember-1.1`.
*   **[#13258] Durable extension work at run boundaries** (Open): Request to have Durable wait for extension work at both ends of a run, even on failure or user stop, enabling extensions to use Git snapshots for undo/redo.
*   **[#13255] Fullscreen scroll position loss** (Open): Terminal resizing in fullscreen mode causes unpredictable message scrolling, forcing users to relocate their position.
*   **[#13250] Google's native Decisions API** (Closed): Request for native support of Gemini Decision 2, similar to existing Google AI support.
*   **[#13248] Handle "cost" attribute of GH Copilot API** (Closed): Copilot API sends cost attributes (e.g., `copilot_usage.total_nano_aiu`) that are currently silently dropped by Pi.
*   **[#13244] Keep runtime files out of agent directory** (Closed): Request for a `PI_STATE_DIR` environment variable/SDK option to redirect Pi's runtime files (e.g., `models-store.json`, `crashes.json`) away from the agent directory.
*   **[#13236] MCP stdio parse error with chunked lines** (Closed): Oversized lines split into chunks produce duplicate parse errors; the reader reports the size limit then parses the remainder as a new message.
*   **[#13235] Schema validation allowing non-object roots** (Closed): `isMcpInputSchemaDeclarable` permits non-object root types/properties, breaking every MCP request.
*   **[#13239] Canvas 1/5: Board kind and store** (Closed): Merged PR introducing the `pi.canvas.board` plugin kind and its server-side store.

### 4. Key PR Progress (10 Important)
*   **[#13260] fix(durable): stopped message with no text** (Closed): Fixes the bug where an empty reply with no tool round was committed as the answer, ending the turn in silence.
*   **[#13261] feat(env,p4): Windows terminals through ConPTY** (Closed): Merged PR adding bundled console host support for Windows terminals via ConPTY, resolving the `pty` ENOTSUP issue.
*   **[#13254] feat(p4): canvas undo of an erase** (Closed): Fixes canvas undo behavior so erasing and restoring items works linearly as expected (ERNDL-1867).
*   **[#13253] fix(p4): canvas undo, text, live drafts** (Closed): Additional canvas fixes for undo functionality and live drafts (ERNDL-1867).
*   **[#13252] feat(p4): canvas 5/5: board tools and cards** (Closed): Final part of the Canvas 5/5 series, adding tool cards to the transcript ("Drew on the board · 4 items").
*   **[#13243] fix(p4): queued message's Cancel** (Closed): Cancel now preserves queued message text/mentions instead of discarding them.
*   **[#13239] feat(p4): canvas board kind and store** (Closed): Introduces the `pi.canvas.board` plugin kind and its server-side store (ERNDL-1863).
*   **[#13238] refactor(p4): remove login import and env-key** (Closed): Removes login import following refactoring, keeping `pi.shell-env` and owner key mechanisms intact.
*   **[#13237] feat(p4): notes taken over by Markdown documents** (Closed): Notes plugin removed, content migrated to `pi.markdown-documents` (ERNDL-1860).
*   **[#13225] feat(env,p4): Windows terminals via ConPTY** (Closed): Major threading and API change for Windows terminal stability (part of ERNDL-...).

### 5. Feature Request Trends
*   **Environment Variable Configuration:** High demand for configuring `baseUrl`, `apiKey`, and potentially `stateDir` via environment variables (`$NAME`/`${NAME}` syntax) to support multi-environment workflows (Issues #12924, #13244).
*   **Canvas & Board Extensibility:** The ERNDL-1643 Canvas initiative is the dominant development focus, with 5 merged PRs in the last week focusing on tools, views, cursors, and board stores.
*   **MCP & Protocol Stability:** Fixes around schema normalization, parse errors with chunked lines, and provider configuration races indicate a push for robust Model-Context-Protocol integration.
*   **Durable Execution Model:** Issues #13258 and #13259 highlight evolving expectations for how Durable handles extension boundaries and empty responses.

### 6. Developer Pain Points
*   **Windows Terminal Stability:** Recurrent issues with `pty` support and ConPTY integration (`#7547`, `#13225`, `#13261`). Developers report difficulty configuring Pi on Windows due to fragmented execution paths.
*   **Extension Provider Refresh Races:** Intermittent failures where fresh sessions ignore `defaultProvider`/`defaultModel` when registered by extensions (`#8810`, `#13263`).
*   **Schema & Compatibility Gaps:** ESM migration breakage (`#13265`), stale provider catalogs (`#13264`), and schema normalization issues for OpenAI providers (`#7010`).
*   **Silent Data Loss:** Issues involving silently dropped attributes (Copilot cost, empty message answers) and fallen-back configurations without clear user feedback.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

Here is the Qwen Code community digest for 2026-12-17.

### **Today's Highlights**
The Qwen Code 0.30.5 release introduces a significantly enhanced Web Shell experience, now featuring in-app pull request previews with changed files and CI status, alongside full Merge, Auto-merge, and Draft PR support. Complementing this, the TypeScript SDK (v0.1.56) was bundled with this CLI version, ensuring developers have the latest tooling for integration.

### **Releases**
*   **v0.30.5**: Released today, this version focuses on developer workflow integration, specifically enhancing the Web Shell's PR handling and overall usability.
*   **sdk-typescript-v0.1.56**: Bundles CLI v0.30.5, updating the TypeScript SDK to match the latest CLI capabilities.

### **Hot Issues**
1.  **[#20732](https://github.com/QwenLM/qwen-code/issues/20732)** [OPEN]: Main CI failure reported as "no test identified." This is a recurring managed-agent CI issue where the failure may be superseded by a newer push; the community is watching to see if the tip run passes.
2.  **[#21041](https://github.com/QwenLM/qwen-code/issues/21041)** [OPEN]: `read_file` tool incorrectly advertising video support on the second turn of a text-only session, invalidating prompt caching. This bug impacts efficiency for text-focused workflows.
3.  **[#20328](https://github.com/QwenLM/qwen-code/issues/20328)** [CLOSED]: A previous CI failure regarding the `--openai-logging-dir` override being forwarded incorrectly; closed after verification of a passing newer run.
4.  **[#20783](https://github.com/QwenLM/qwen-code/issues/20783)** [OPEN]: E2E Tests failure with "no test identified," similar to #20732, indicating a potential pattern in test discovery across branches.
5.  **[#16557](https://github.com/QwenLM/qwen-code/issues/16557)** [CLOSED]: Bug fix for quantized AWQ, GPTQ, and FP8 builds incorrectly receiving larger context windows than their base model; resolved to align limits properly.
6.  **[#21042](https://github.com/QwenLM/qwen-code/issues/21042)** [OPEN]: Request to show only the approval mode icon in the Web Shell composer, removing labels/chevrons for a cleaner UI.
7.  **[#18407](https://github.com/QwenLM/qwen-code/issues/18407)** [CLOSED]: Feature request to expose auto-compaction thresholds in Web Shell settings; implemented and closed.
8.  **[#20957](https://github.com/QwenLM/qwen-code/issues/20957)** [OPEN]: Hardening of PR "Watch and Fix" ownership and health metrics within the serve daemon, moving away from generic cron triggers.
9.  **[#15251](https://github.com/QwenLM/qwen-code/issues/15251)** [OPEN]: Fleet Shepherd Dashboard maintenance notice; auto-mainaged, indicating ongoing repository hygiene.
10. **[#20721](https://github.com/QwenLM/qwen-code/issues/20721)** [OPEN]: Feature to separate editing and sending follow-up suggestions in Web Shell multi-suggestion lists, improving the multi-turn editing flow.

### **Key PR Progress**
1.  **[#21043](https://github.com/QwenLM/qwen-code/pull/21043)**: Open PR to expose branding, approval choices, and session defaults in Web Shell Settings, allowing product renaming and logo customization.
2.  **[#21040](https://github.com/QwenLM/qwen-code/pull/21040)**: Open PR enabling `/model` switching back to a runtime model by its snapshot ID, improving model switching fidelity.
3.  **[#20721](https://github.com/QwenLM/qwen-code/pull/20721)**: Open PR separating editing and sending follow-up suggestions in Web Shell multi-suggestion lists, enhancing UX for iterative edits.
4.  **[#20691](https://github.com/QwenLM/qwen-code/pull/20691)**: Open PR integrating external workspaces, hosted execution, and session deliverables for the Managed Agent branch.
5.  **[#21036](https://github.com/QwenLM/qwen-code/pull/21036)**: Open PR fixing the error type recording when a tool's confirmation callback throws, ensuring the scheduler captures the specific error rather than marking it `unhandled_exception`.
6.  **[#21038](https://github.com/QwenLM/qwen-code/pull/21038)**: Open PR closing sub-session follow-up and overview review feedback, refining the session task response guard.
7.  **[#21037](https://github.com/QwenLM/qwen-code/pull/21037)**: Open PR moving the SSH workspace store below the CLI config into the serve package support modules.
8.  **[#20985](https://github.com/QwenLM/qwen-code/pull/20985)**: Open PR fixing the "first prompt composer" issue where the input box retains text during session creation.
9.  **[#21030](https://github.com/QwenLM/qwen-code/pull/21030)**: Open PR stopping the re-insertion of existing rows when acquiring a writer in the managed agent, fixing duplicate key errors.
10. **[#20866](https://github.com/QwenLM/qwen-code/pull/20866)** [CLOSED]: Closed PR fixing the display of icon-only watch states in the Web Shell sidebar, compacting the UI.

### **Feature Request Trends**
The community is heavily focused on **Web Shell ergonomics and configuration**. There is a clear trend toward greater **customization** (branding, logos, approval modes, and color palettes) and **context management** (token limits, compaction thresholds). Additionally, **CI/CD stability** remains a persistent pain point, with multiple issues regarding test identification and workflow failures. Finally, **Managed Agent capabilities** are expanding, specifically around workspace authorization and deliverable access.

### **Developer Pain Points**
*   **CI Instability**: A recurring pattern of "no test identified" failures in both Main and E2E pipelines (#20732, #20783) creates noise and requires manual dismissal, hindering merge confidence.
*   **Tool Behavior Inconsistencies**: Bugs like `read_file` incorrectly advertising video capabilities (#21041) break prompt caching and model efficiency expectations.
*   **Context Window Management**: Historical issues (now resolved, like #16557) highlight the complexity of aligning quantized model limits with base models, a pain point for users running AWQ/GPTQ/FP8 variants.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

### DeepSeek TUI Community Digest
**Report Date:** 2026-12-17
**Source:** [github.com/Hmbown/DeepSeek-TUI](https://github.com/Hmbown/DeepSeek-TUI)

---

#### 1. Today's Highlights
The Codewhale project continues its security infrastructure upgrades, with the latest sweep (Issue #7807) confirming that GitHub alert APIs remain unreadable due to a missing `GITHUB_CODEWHALE_SECURITY_PAT`. Meanwhile, development velocity remains high with two significant bug fixes merged today: PR #7814 resolving a CPU-intensive git status polling issue, and PR #7760 integrating the Nodecode AI provider. User experience improvements are also notable, with Issue #7813 addressing terminal output clipping for tool failures.

#### 2. Releases
No new versions were released in the last 24 hours.

#### 3. Hot Issues (Top 10)
*   **#7813 [OPEN]** bug(tui): tool failure and activity rows are clipped to one line instead of wrapping. **Why it matters:** This degrades the readability of error logs in the TUI interface. Community members are discussing terminal rendering limitations.
*   **#7812 [OPEN]**: v0.10.5 answers a single request multiple times and re-derives its plan on every step. **Why it matters:** Reports a core logic regression where the AI loops excessively, consuming resources and frustrating users.
*   **#7791 [OPEN]** Improve web_search recall for CJK queries: script folding, query variants, and a CJK-aware backend route. **Why it matters:** Addresses a significant quality gap in non-English search functionality, a frequent pain point for global users.
*   **#7787 [CLOSED]** security sweep 2026-12-12. **Why it matters:** Highlights the ongoing struggle with GitHub security alert integration, a behind-the-scenes stability issue.
*   **#7759 [CLOSED]** security sweep 2026-12-10. **Why it matters:** Similar to #7787, confirming the `GITHUB_CODEWHALE_SECURITY_PAT` provisioning blocker persists.
*   **#7737 [CLOSED]** security sweep 2026-12-07. **Why it matters:** Documents a sweep cycle with no changes due to the same authentication blocker.
*   **#7633 [CLOSED]** [enhancement, area:tools, area:providers, simplification] Design: unify route-specific tool projection before request dispatch. **Why it matters:** A architectural refactor aimed at unifying tool handling, indicating a push for backend stability.
*   **#6842 [CLOSED]** [bug, reliability, performance] Bound usage replay identifiers and retained journal archives without losing recovery. **Why it matters:** Concerns data integrity and recovery mechanisms, critical for long-running agent sessions.
*   **#7811 [OPEN]** security sweep 2026-12-16. **Why it matters:** The most recent sweep, reiterating the blocking issue with alert access.
*   **#7807 [CLOSED]** security sweep 2026-12-15. **Why it matters:** The latest confirmed status of the security PAT blockade.

#### 4. Key PR Progress (Top 10)
*   **#7814 [CLOSED]** fix(engine): keep git status probes single-flight (#7809). **What:** Fixes a high CPU usage issue on Windows where `git status` probes were stacking. **Impact:** Prevents 100%+ CPU spikes during open TUI sessions.
*   **#7760 [CLOSED]** feat(providers): add Nodecode as a bundled descriptor row. **What:** Adds Nodecode as a new OpenAI-compatible provider option. **Impact:** Expands the list of accessible AI backends for users in supported regions.
*   **#7771 [OPEN]** [area:localization, lang:zh] docs(providers): add airub as a named OpenAI-compatible route. **What:** Adds the "airub" route to the Chinese documentation. **Impact:** Localization update for Russian API gateway users.
*   **#7761 [CLOSED]** [area:localization, lang:zh] feat(providers): add Cysuo as a bundled provider. **What:** Adds Cysuo (Baidu AI Cloud) as a provider. **Impact:** Adds another regional AI service option.
*   **#7687 [OPEN]** [area:localization, lang:zh] feat(providers): add GenMagic OpenAI-compatible provider. **What:** Adds GenMagic as a built-in provider. **Impact:** Expands provider choices in the descriptor catalog.
*   **#7743 [OPEN]** [area:localization, lang:zh] feat(providers): add Inference.net bundled descriptor. **What:** Adds Inference.net provider descriptor. **Impact:** Diversifies available model marketplaces.
*   **#7684 [OPEN]** [dependencies, rust] Bump the windows group across 1 directory with 2 updates. **What:** Updates `windows-sys` and `windows` dependencies. **Impact:** General dependency maintenance for Windows support.
*   **#7685 [CLOSED]** [dependencies, rust] chore(deps): bump jsonwebtoken from 11.1.0 to 12.0.0. **What:** Security and feature update for JWT handling. **Impact:** Keeps authentication libraries current.
*   **#7676 [OPEN]** [area:localization, lang:zh] feat(web): add SpecStream as a web search provider. **What:** Adds SpecStream as an optional web search backend. **Impact:** New search source integration.
*   **#7572 [CLOSED]** [dependencies, rust, cleanup] chore(deps): bump qrcode from 0.14.1 to 0.15.0. **What:** QR code library update. **Impact:** Standard dependency refresh.

#### 5. Feature Request Trends
The issue stream is heavily dominated by **regional AI provider expansion** and **security infrastructure**. There is a clear trend of adding bundled OpenAI-compatible providers (Nodecode, Cysuo, GenMagic, Inference.net, airub) to diversify backend options. Simultaneously, there is persistent friction regarding **GitHub Security Alert integration**, with multiple recent sweeps failing due to missing PATs. On the user experience front, **CJK search optimization** and **TUI rendering stability** (specifically tool output wrapping) are the most active user-facing feature requests.

#### 6. Developer Pain Points
*   **GitHub Security Alert Blind Spot:** A recurring theme across roughly 15 recent issues (#7497, #7581, #7626, #7651, #7667, #7679, #7690, #7722, #7737, #7759, #7787, #7807, #7811). The default integration token lacks the necessary scopes to read CodeQL and Dependabot alerts, leaving the "number of open alerts unknown." This blocks automated security triaging.
*   **TUI Output Clipping:** Issue #7813 highlights that tool failure transcripts are rendered as a single clipped line with an ellipsis, making it difficult to read full error messages without horizontal scrolling or manual inspection.
*   **AI Request Looping:** Issue #7812 reports that in version 0.10.5, a single user request is answered multiple times, with the model re-reasoning on every step. This suggests a potential logic flaw in the plan-derive/execution cycle.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*