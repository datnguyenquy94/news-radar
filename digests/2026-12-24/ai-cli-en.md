# AI CLI Tools Community Digest 2026-12-24

> Generated: 2026-12-24 05:45 UTC | Tools covered: 10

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

**Cross-Tool Analysis: AI Developer CLI Ecosystem (2026-12-24)**

### 1. Ecosystem Overview
The AI developer tool landscape remains fragmented, with major players like Anthropic's Claude Code and OpenAI's Codex dominating mindshare, while specialized tools (Gemini CLI, Qwen Code, Pi) focus on specific niches like subagent orchestration or platform compatibility. A clear dichotomy exists: "quality giants" (Claude, Codex) battle model degradation and stability, while "infrastructure specialists" (OpenCode, Gemini) prioritize bug fixes and SDK stability. Enterprise adoption patterns are driving demand for multi-account management and permission rationalization across platforms.

### 2. Activity Comparison

| Tool | Issues (New/Total) | PRs Merged | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 new / High | 1 | v2.1.358 (Bugfix) |
| **OpenAI Codex** | 15 new / High | 10 | Alpha series (rapid iteration) |
| **Gemini CLI** | 10 new | 10 | Stable (no new versions) |
| **OpenCode** | 10 notable / High | 10 | Preview (cli-rs-v0.1.0) |
| **Qwen Code** | 10 new / High | 9 | Nightly (v0.31.0) |
| **GitHub Copilot CLI** | 23 new / Peak | 0 | Stable (no releases) |
| **DeepSeek TUI** | 10 new | 10 | Stable (no releases) |
| **Kimi Code** | 0 | 0 | Stable |
| **Pi** | 10 new | Several Closed | Stable |
| **Grok Build** | 0 | 0 | Stable |

### 3. Shared Feature Directions
*   **Session & State Persistence:** Critical across Gemini CLI (#21968, #22323), OpenCode (#75799, #75810), and Qwen Code (#21886). The industry is standardizing on "workspace-scoped transfer grants" and "bundle recovery" to prevent context loss across daemon restarts.
*   **MCP Permission Rationalization:** A dominant trend across GitHub Copilot CLI (#5846, #5844), Claude Code (#95822), and OpenCode. Communities are demanding unified trust models to reduce the "approval spam" when switching between Skills and Model Context Protocol servers.
*   **Cross-Platform Stability:** Windows-specific auth failures (#5840, #5611) and path handling bugs (#7945, #70459) are universal pain points. Tools targeting broad OS support (Codex, Copilot, Pi) face the highest friction regarding OAuth persistence and sandbox initialization.
*   **Subagent/Workflow Reliability:** Claude Code (#118256), Gemini CLI (#22323), and Qwen Code (#21886) all report bugs where subagents misread context, fail to terminate, or leak messages between sessions.

### 4. Differentiation Analysis
*   **Claude Code** targets the high-stakes, quality-sensitive enterprise market. Its focus is on incremental bug fixes (Windows Git Bash) and profile management, but it is currently plagued by user-perceived model degradation (Opus 5.5).
*   **OpenAI Codex** is in a state of rapid, aggressive iteration (15 alpha releases today). It prioritizes feature velocity and cross-platform sync (ChatGPT <-> Codex) over stability, resulting in a high volume of UI/UX bugs and quota instability.
*   **OpenCode** and **Gemini CLI** act as "stabilizers." They have lower release velocity but higher PR merge rates per issue, focusing on closing the gap between nightly builds and production readiness (e.g., OpenCode's binary corruption fixes, Gemini's AST-aware tooling).
*   **GitHub Copilot CLI** exhibits the highest issue density (23 new today), signaling a "regression crisis" phase where recent stable versions (v1.129) are breaking headless automation and remote MCP workflows critical for CI/CD.
*   **DeepSeek TUI** and **Qwen Code** represent the "infrastructure" layer, focusing on bridge integrations (WeCom/Feishu) and runtime optimization (Bun AOT, managed channels) for developer platforms rather than end-user chat interfaces.

### 5. Community Momentum & Maturity
*   **Most Active/ Rapidly Iterating:** **OpenAI Codex** (highest release velocity, 15 alphas) and **GitHub Copilot CLI** (highest issue surge, 23 new). Both are in active development/fix cycles but face significant user friction.
*   **Most Mature/Stable:** **DeepSeek TUI** and **Pi**. Both show low release activity but high PR close rates, indicating a focus on polishing existing functionality rather than chasing new features. DeepSeek's focus on documentation rebuilds and bridge stability suggests a mature, production-oriented user base.
*   **High Engagement, High Friction:** **Claude Code** has the highest "👍" reaction counts on quality issues, indicating a passionate but frustrated community facing quality regression.

### 6. Trend Signals for Developers
*   **The "Context Tax":** Tools are increasingly charging a "tax" on context size. Claude Code and Gemini CLI both report context growth 3x faster per call (larger Bash outputs) and tool count limits (128 tools hard limit in Gemini). Developers should optimize shell commands and tool scopes to manage costs.
*   **OAuth & Auth Persistence is the New "It Just Works":** Across Claude Code, Copilot CLI, and Pi, the failure of OAuth tokens to persist after short-lived commands (`claude auth status`, `copilot -p`) is the most cited support burden. Expect tool vendors to prioritize "state survival" in 2027 releases.
*   **Enterprise Multi-Account Switching:** The top-requested feature in Claude Code (#18435) signals that individual users are transitioning to team/organizational usage. Tools lacking robust profile management (OpenCode, Kimi) may lose ground in the corporate sector.
*   **Bridge-First Strategy:** The heavy focus on WeCom, Feishu, and DingTalk bridges (DeepSeek, Pi) indicates a shift from "code generation" to "agent collaboration" within enterprise communication platforms.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
**Data as of: 2026-12-24**

### 1. Top Skills Ranking
The following Skills have generated the most community discussion (PR comments) in the past quarter:

| # | PR | Author | Created | Comments | 👍 | Status | Functionality |
|---|-----|--------|---------|----------|-----|--------|---------------|
| **1** | [#1742](https://github.com/anthropics/skills/pull/1742) | Kuldeeep18 | 2026-09-08 | *undefined* | 0 | **Open** | Fixes MCP Builder to support `mcp>=2` `streamable_http_client` import and custom headers. Addresses breaking changes in the MCP SDK. |
| **2** | [#1298](https://github.com/anthropics/skills/pull/1298) | MartinCajiao | 2026-06-10 | *undefined* | 0 | **Open** | Isolates trigger evals and handles Windows/subprocess failures in Skill creation. Critical for cross-platform Skill reliability. |
| **3** | [#1245](https://github.com/anthropics/skills/pull/1245) | mrdesouzaphd-cmyk | 2026-06-02 | *undefined* | 0 | **Open** | Adds `notion-spec-to-implementation` and `quantitative-resume-auditor` skills. Transforms product specs into Notion tasks and audits resume metrics. |
| **4** | [#525](https://github.com/anthropics/skills/pull/525) | kitao | 2026-03-05 | *undefined* | 0 | **Open** | Adds `pyxel` skill for retro game development in Python. Covers 2D games, Pyxel Cube, pixel art, sprites, and tilemaps. |
| **5** | [#1980](https://github.com/anthropics/skills/pull/1980) | Pcmhacker-piro | 2026-10-06 | *undefined* | 0 | **Open** | Avoids `shell=True` in `with_server.py` for webapp-testing. Fixes a command injection vulnerability (CWE-78). |
| **6** | [#1975](https://github.com/anthropics/skills/pull/1975) | gerardrecinto | 2026-10-06 | *undefined* | 0 | **Open** | Rejects `--cols` below 1 in `thumbnail.py` for pptx skills. Errors out early rather than failing after LibreOffice render. |
| **7** | [#1771](https://github.com/anthropics/skills/pull/1771) | ProofCore-Protocol | 2026-09-15 | *undefined* | 0 | **Open** | Adds `proofcore-contract-auditor` for Web3 developers. Performs static analysis of Solidity/Rust smart contracts and anchors audit proofs to TON Blockchain. |
| **8** | [#1734](https://github.com/anthropics/skills/pull/1734) | rohitjain25 | 2026-09-06 | *undefined* | 0 | **Open** | Detects orphaned docx comments. Scans `skills/docx` for unattributed comments left by AI document generators. |

### 2. Community Demand Trends
Analysis of the 11 most-commented Issues reveals the community's most-anticipated Skill directions:

*   **Workflow Automation & Safety:** PR #1980 (avoiding `shell=True`) and Issue #492 (trust boundary abuse) highlight a strong demand for Skills that are secure by default and avoid raw shell execution.
*   **Cross-Platform & Reliability:** Issue #1298 and PR #1742 indicate users want Skills that work reliably across Windows environments and handle third-party SDK version changes (MCP v2).
*   **Specialized Verticals:** There is growing interest in niche but powerful Skills, evidenced by the popularity of #525 (Pyxel retro games), #1771 (Web3 contract auditing), and #1245 (Notion integration).
*   **Document & Data Processing:** Several PRs focus on document integrity and transformation (#1734 for docx, #1975 for pptx, #514 for typography), suggesting a need for "polish" Skills that fix AI-generated output formatting.

### 3. High-Potential Pending Skills
These active PRs have significant community attention and are likely to be merged soon, expanding the usable Skill set:

*   **#1742 (MCP Builder):** High priority. Fixes a compatibility break with the latest MCP SDK, directly enabling Skills to use newer transport protocols.
*   **#1298 (Skill Creator):** Critical infrastructure. Improves the robustness of the Skill creation toolchain, especially for Windows users and CI pipelines.
*   **#1245 (Notion & Resume Skills):** Two new Skills in one PR. If merged, they immediately add knowledge-work and career-focused capabilities to the ecosystem.
*   **#1771 (Contract Auditor):** A specialized but high-value Skill for the Web3/developer community, leveraging ProofCore's blockchain anchoring tech.

### 4. Skills Ecosystem Insight
**The community's most concentrated demand is for robust, cross-platform workflow automation Skills that securely integrate with external APIs and document formats.**

The data shows a shift from purely "creative" Skills toward Skills that solve reliability, security, and integration problems. Users are prioritizing Skills that "just work" across different operating environments and handle the complexities of third-party SDKs and document manipulation safely.

**Generated with:** GitHub API data for `anthropics/skills` repository.

---

# Claude Code Community Digest
**Generated:** 2026-12-24 | **Source:** `github.com/anthropics/claude-code`

---

## 1. Today's Highlights

The Claude Code team shipped **v2.1.358** with a targeted Windows Git Bash fix for `rm` operations, while the community grapples with ongoing model quality degradation. The most-discussed issue (#18435) proposes multi-account profile switching for the Desktop app, reflecting enterprise adoption patterns. Meanwhile, two critical bugs posted today (#120162-120165) highlight immediate model reasoning failures around file re-reading and hook execution, suggesting the Opus 5.5 quality slide continues unabated heading into the holidays.

---

## 2. Releases

| Version | Changes | Link |
|---------|---------|------|
| **v2.1.358** | Improved auto mode to check an `rm` in Git Bash whose target isn't written out, such as `cd out && rm -rf *`, instead of asking or refusing. | [#18435 Release](https://github.com/anthropics/claude-code/releases/tag/v2.1.358) |

*No other releases in the last 24 hours.*

---

## 3. Hot Issues (Top 10 by Community Impact)

| Issue | Comments | Why It Matters | Reaction |
|-------|----------|----------------|----------|
| **[#18435](https://github.com/anthropics/claude-code/issues/18435)** | 286 | Proposes managing multiple Claude accounts within Desktop with easy profile switching. Highlights enterprise/multi-user adoption needs. | 👍 1,257 |
| **[#116477](https://github.com/anthropics/claude-code/issues/116477)** | 14 | Reports "huge degradation of all models since Dec 10, 2026." Potential widespread quality regression. | 👍 3 |
| **[#118276](https://github.com/anthropics/claude-code/issues/118276)** | 12 | Context grows ~3x faster per call since 2.1.351 due to larger Bash outputs, raising subscription usage costs. | 👍 1 |
| **[#112688](https://github.com/anthropics/claude-code/issues/112688)** | 4 | Long-standing complaint: "Opus 5.5 gets worse every day and is now unusable." Frustration with persistent quality decline. | 👍 14 |
| **[#95822](https://github.com/anthropics/claude-code/issues/95822)** | 10 | Short-lived `claude auth status` commands start OAuth refresh but exit without persisting it, leaving spent tokens. | 👍 2 |
| **[#118256](https://github.com/anthropics/claude-code/issues/118256)** | 9 | Background subagents receive user messages mid-run, mislabeled as "copied in when spawned," re-sent on every resume. | 👍 7 |
| **[#117751](https://github.com/anthropics/claude-code/issues/117751)** | 3 | Feature request for real-time screen streaming for computer use automation. | 👍 6 |
| **[#117449](https://github.com/anthropics/claude-code/issues/117449)** | 3 | Linux-arm64-musl abort panic in 2.1.347: "malloc: pointer is not the start of an allocated block." Stability issue. | 👍 1 |
| **[#120165](https://github.com/anthropics/claude-code/issues/120165)** | 0 | Today's report: "Kept re-reading files instead of doing the requested work, then misread an urgent instruction." Immediate reasoning failure. | — |
| **[#120164](https://github.com/anthropics/claude-code/issues/120164)** | 0 | Today's report: "Described hooks and mods far more narrowly than the documentation it had read." Documentation-model gap. | — |

---

## 4. Key PR Progress

| PR | Summary | Link |
|----|---------|------|
| **[#95698](https://github.com/anthropics/claude-code/pull/95698)** | Fixes plugins: runs ralph-wiggum and output-style `.sh` hooks through bash with a quoted path, preventing path-resolution failures. | [PR #95698](https://github.com/anthropics/claude-code/pull/95698) |

*Only 1 PR updated in the last 24 hours.*

---

## 5. Feature Request Trends

Analysis of all open issues reveals these top directional demands:

1. **Multi-account & Profile Management** (#18435, #118381) — Enterprises need to switch between Claude profiles within Desktop without logging out.
2. **Model Quality & Consistency** (#116477, #112688, #113529) — Persistent complaints about Opus 5.5 degradation; users report weekly limits draining 5-7x faster for same usage.
3. **Subagent & Workflow Reliability** (#118256, #102429, #98307) — Subagents misreading context, hitting token limits during thinking-only loops, and worktree isolation blocking cross-repo commands.
4. **Permission & OAuth UX** (#95822, #114762) — Short-lived commands failing to persist auth; Remote Control permission prompts stuck on host machine.
5. **VS Code & Platform Parity** (#120097, #110782) — Voice dictation over Remote-SSH, sidebar filters for running sessions, and tag/release creation in cloud sessions.

---

## 6. Developer Pain Points

- **Token Inflation from Bash Outputs**: Since 2.1.351, context grows ~3x faster per call due to larger Bash outputs, directly increasing subscription costs for long-running sessions (#118276).
- **Model Quality Slide**: Opus 5.5 repeatedly described as "getting worse every day," with users reporting weekly meter drains 5-7x faster and quality regressing to Opus 5 level (#112688, #113529).
- **OAuth Refresh Token Loss**: Short-lived commands (`claude auth status`, `claude --bg ...`) initiate OAuth refresh at init but exit before persistence, leaving spent tokens that require re-authentication (#95822).
- **Subagent Context Leakage**: Background subagents receive user messages mid-run, mislabeled and re-sent on every resume, with no opt-out mechanism (#118256).
- **File Read Deduplication Failure**: Read tool no longer marks "file unchanged" on re-read, causing wasted model calls and token overhead (#100265).

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

Here is the OpenAI Codex community digest for 2026-12-24.

### Today's Highlights
The Codex ecosystem remains in a state of active rapid iteration with the 0.181.0-alpha series, alongside a surge of critical bug reports surrounding the Windows Desktop app and rate-limiting behaviors. Significant attention is being directed toward multi-agent orchestration and cross-platform synchronization stability.

### Releases
The most significant activity is the rollout of the **rust-v0.181.0-alpha** series (15 releases in the last 24h, ranging from alpha.6 to alpha.15). This indicates a concentrated effort to stabilize the next major release candidate, likely incorporating the bug fixes and features discussed in this digest.

### Hot Issues (Top 10)
*   **#67099 (Windows Sidebar Chaos):** 33 comments. A critical UI bug where ChatGPT projects and chats incorrectly appear in the Codex sidebar on Windows, breaking the intended workflow separation.
*   **#68534 (Usage Depletion):** 15 comments. Reports of 12% of a 5-hour GPT-6.2 limit being consumed in seconds, highlighting ongoing stability and quota management issues with the newest model.
*   **#68770 (Shared Limits):** 19 comments. Users express frustration that ChatGPT Plus shared usage limits severely downgrade Codex capabilities, requesting separate allowances.
*   **#70173 (Thread Titles):** 12 comments. A bug where automatic thread titles fail with "Cannot read private member #J" on Windows, persisting even after restarts.
*   **#70459 (Sandbox Exit):** 2 comments (latest). The Windows sandbox setup helper exits immediately, preventing all local commands from starting—a critical blocker for local development.
*   **#69759 (Quota Depletion):** 3 comments. Post-update rapid depletion of shared Codex quota on Windows (v26.1215.41732) for Plus subscribers.
*   **#70062 (WinHTTP Error):** 7 comments. A compatibility issue in `Skydive.exe` where an unsupported WinHTTP option (195) causes connection failures on Windows 10.
*   **#68253 (Music Refusal):** 8 comments. The Codex App refuses to compose original music on one account due to a hidden "system-level instruction," raising questions about model guardrails.
*   **#70391 (Project Hand-off):** 3 comments. A feature request for a "shared project handoff" between ChatGPT Work and local Codex to sync local folders and GitHub state.
*   **#66856 (Multi-Agent Orchestration):** 7 comments. A feature request for native multi-agent project orchestration across ChatGPT and Codex.

### Key PR Progress (Top 10)
*   **#70444:** Closed. Reports environment readiness on demand behind a feature flag to prevent models from using stale connection information during prompt construction.
*   **#70431:** Closed. Enables Core to manage realtime handoffs for Cloud voice calls in the TUI, fixing an issue where the TUI skipped final answer delivery.
*   **#70413:** Closed. Adds back/forward navigation (Alt+Shift+Left/Right) to the TUI for browsing conversation history and Command Center.
*   **#70409:** Closed. Allows resuming imported sessions from the latest compaction summary without replaying earlier turns alongside the summary.
*   **#70406:** Closed. Introduces measurement of rendered payload sizes by WorldState section to optimize logging and context management.
*   **#70404:** Closed. Fixes a terminal drag issue where pointer movement in one cell could select characters in table links, breaking link detection.
*   **#70397:** Closed. Distinguishes declined commands from nonzero exits in the TUI, showing "Declined" as a sentinel value rather than a failure code.
*   **#70394:** Closed. Resolves environment names within the context of the issuing step to ensure tool calls target the correct executor the model observed.
*   **#70390:** Closed. Skips locked BitLocker volumes when building the MXC sandbox policy, preventing errors on protected drives.
*   **#70387:** Closed. Optimizes plugin version scans by reusing results within a `thread/start` request rather than rescanning the cache multiple times.

### Feature Request Trends
The community is heavily focused on **cross-platform interoperability and agent orchestration**. The top trend is the demand for a "shared project handoff" (Issue #70391) allowing seamless transition of local folders and GitHub state between ChatGPT Work and local Codex. Closely related is the request for **native multi-agent project orchestration** (#66856) to manage complex workflows across both platforms. Additionally, there is a strong push for **Windows stability**, specifically regarding sidebar organization (#67099) and sandbox reliability (#70459).

### Developer Pain Points
*   **Quota Instability:** A recurring theme is the unpredictability of usage limits. Users report GPT-6.2 models consuming quotas disproportionately fast (#68534, #69759) and shared Plus limits crippling Codex functionality (#68770).
*   **Windows-Specific UI/UX Bugs:** The Windows Desktop app is a frequent source of friction, with issues ranging from sidebar pollution with ChatGPT data (#67099) to thread title failures (#70173) and sandbox initialization failures (#70459).
*   **Model Behavior Variance:** Developers are frustrated by inconsistent model behavior, such as GPT-6 models flagging harmless prompts as "Invalid" (#67311, #44367) or refusing creative tasks like music composition based on hidden system instructions (#68253).
*   **Remote/Dots Connectivity:** Issues persist regarding the connectivity and management of authorized local Macs (Dots), including list/project failures (#66801) and authorization drops (#70152).

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

Here is the Gemini CLI community digest for 2026-12-24.

### Today's Highlights
The Gemini CLI ecosystem is actively preparing for the new year with significant infrastructure and quality improvements. Key developments include the migration of the npm publishing workflow to the OSS Exit Gate and a critical fix ensuring tool outputs remain usable when models aggressively inject audio or video content. Additionally, community focus is shifting toward refining the task tracking system and improving subagent workflows following the holiday period.

### Releases
*   **No new versions published in the last 24 hours.**

### Hot Issues (Top 10)

1.  **[#22323] Subagent recovery after MAX_TURNS** (14 comments)
    **Why it matters:** A critical bug where the `codebase_investigator` subagent reports `status: "success"` and `Termination Reason: "GOAL"` even after hitting its maximum turn limit. This masks interruptions and can lead to false confidence in agent results.
    **Link:** [google-gemini/gemini-cli Issue #22323](https://github.com/google-gemini/gemini-cli/issues/22323)

2.  **[#19873] Leverage model's bash affinity via Zero-Dependency OS Sandboxing** (9 comments)
    **Why it matters:** An enhancement to utilize Gemini 3 models' native bash capabilities via a sandbox, balancing model power with user security and UX. This is a workstream priority for improving agent autonomy.
    **Link:** [google-gemini/gemini-cli Issue #19873](https://github.com/google-gemini/gemini-cli/issues/19873)

3.  **[#22232] Enhance browser_agent resilience** (8 comments)
    **Why it matters:** Proposes automatic session takeover and lock recovery for the `browser_agent`, addressing the "fail-fast" strategy that breaks when persistent session modes are used.
    **Link:** [google-gemini/gemini-cli Issue #22232](https://github.com/google-gemini/gemini-cli/issues/22232)

4.  **[#22745] Assess impact of AST-aware file reads** (7 comments)
    **Why it matters:** An EPIC tracking the value of AST-aware tools for more precise code discovery, potentially reducing token usage and improving mapping accuracy.
    **Link:** [google-gemini/gemini-cli Issue #22745](https://github.com/google-gemini/gemini-cli/issues/22745)

5.  **[#21968] Gemini does not use skills and sub-agents enough** (7 comments)
    **Why it matters:** Anecdotal but significant; users report the model rarely invokes custom skills or sub-agents autonomously, requiring explicit instruction for tasks like git or gradle operations.
    **Link:** [google-gemini/gemini-cli Issue #21968](https://github.com/google-gemini/gemini-cli/issues/21968)

6.  **[#23571] Model frequently creates tmp scripts in random spots** (4 comments)
    **Why it matters:** A quality-of-life bug where restricting shell execution leads the model to scatter temporary scripts across directories, creating significant cleanup overhead.
    **Link:** [google-gemini/gemini-cli Issue #23571](https://github.com/google-gemini/gemini-cli/issues/23571)

7.  **[#22672] Agent should stop/discourage destructive behavior** (4 comments)
    **Why it matters:** Addresses the model's tendency to use `git reset` or `--force` in complex operations, proposing safer alternatives for resource management.
    **Link:** [google-gemini/gemini-cli Issue #22672](https://github.com/google-gemini/gemini-cli/issues/22672)

8.  **[#24246] Gemini CLI encounters 400 error with > 128 tools** (3 comments)
    **Why it matters:** Reports a hard 400 error when the number of available tools exceeds 128, requesting smarter tool scoping rather than hard limits.
    **Link:** [google-gemini/gemini-cli Issue #24246](https://github.com/google-gemini/gemini-cli/issues/24246)

9.  **[#22186] get-shit-done output hook causes crash** (3 comments)
    **Why it matters:** A crash occurring when the `get-shit-done` output hook is almost finished, potentially related to database initialization timing.
    **Link:** [google-gemini/gemini-cli Issue #22186](https://github.com/google-gemini/gemini-cli/issues/22186)

10. **[#21983] browser subagent fails in Wayland** (5 comments)
    **Why it matters:** A platform-specific bug where the browser subagent fails in Wayland environments, reporting a "GOAL" termination despite failure.
    **Link:** [google-gemini/gemini-cli Issue #21983](https://github.com/google-gemini/gemini-cli/issues/21983)

### Key PR Progress (Top 10)

1.  **[#31022] Preserve SessionStart additionalContext after /clear** (Created: 2026-12-23)
    **Summary:** Fixes an issue where `additionalContext` from `SessionStart` hooks was lost after executing `/clear`, ensuring consistency with startup and resume behaviors.
    **Link:** [google-gemini/gemini-cli PR #31022](https://github.com/google-gemini/gemini-cli/pull/31022)

2.  **[#30926] Harden uniq output operand and rg option checks** (Created: 2026-12-18)
    **Summary:** Replaces generic `uniq` allowlisting with `isUniqCommandSafe` and adds option-aware ripgrep validation to reject unsafe arguments and workspace-escaping paths.
    **Link:** [google-gemini/gemini-cli PR #30926](https://github.com/google-gemini/gemini-cli/pull/30926)

3.  **[#30867] Keep truncated MCP tool names unique** (Created: 2026-12-16)
    **Summary:** Prevents distinct MCP tools with qualified names exceeding 63 characters from collapsing to the same registry identifier and silently overwriting each other.
    **Link:** [google-gemini/gemini-cli PR #30867](https://github.com/google-gemini/gemini-cli/pull/30867)

4.  **[#30866] Resolve absolute and tilde customIgnoreFilePaths** (Created: 2026-12-16)
    **Summary:** Fixes a bug where absolute and `~/` paths in `context.fileFiltering.customIgnoreFilePaths` were incorrectly joined onto `projectRoot`, allowing ignored files to remain readable.
    **Link:** [google-gemini/gemini-cli PR #30866](https://github.com/google-gemini/gemini-cli/pull/30866)

5.  **[#30875] Keep injected audio/video intact when truncating** (Created: 2026-12-17)
    **Summary:** Fixes a 400 "Base64 decoding failed" error when reading audio/video files over 48 KB, ensuring the truncation logic skips the binary injection key.
    **Link:** [google-gemini/gemini-cli PR #30875](https://github.com/google-gemini/gemini-cli/pull/30875)

6.  **[#30860] Forward GOOGLE_GENAI_API_VERSION into the sandbox** (Created: 2026-12-16)
    **Summary:** Forwards the API version variable into Docker/Podman/LXC sandboxes to prevent 404 errors when `GEMINI_SANDBOX` is enabled.
    **Link:** [google-gemini/gemini-cli PR #30860](https://github.com/google-gemini/gemini-cli/pull/30860)

7.  **[#30862] Clear terminal scrollback buffer on /clear** (Created: 2026-12-16)
    **Summary:** Clears the terminal scrollback buffer when executing `/clear` in inline mode, preserving resize and render scrollback where appropriate.
    **Link:** [google-gemini/gemini-cli PR #30862](https://github.com/google-gemini/gemini-cli/pull/30862)

8.  **[#30861] Preserve relative dedent in edit applyIndentation** (Created: 2026-12-16)
    **Summary:** Fixes an issue where relative dedents were lost in `applyIndentation` when `replace` fell back to non-exact matching modes.
    **Link:** [google-gemini/gemini-cli PR #30861](https://github.com/google-gemini/gemini-cli/pull/30861)

9.  **[#31034] Block sensitive path segments in GEMINI.md @import** (Closed: 2026-12-23)
    **Summary:** Enforces path validation in `GEMINI.md` `@import` directives to prevent exfiltration of sensitive paths like `.env` or `.git`.
    **Link:** [google-gemini/gemini-cli PR #31034](https://github.com/google-gemini/gemini-cli/pull/31034)

10. **[#30535] Support /skill-name in non-interactive mode** (Created: 2026-11-29, Updated: 2026-12-23)
    **Summary:** Implements non-interactive activation of skills via the command line, bridging the gap between interactive skill commands and non-interactive workflows.
    **Link:** [google-gemini/gemini-cli PR #30535](https://github.com/google-gemini/gemini-cli/pull/30535)

### Feature Request Trends
The issue data reveals a strong trend toward **agent autonomy and reliability**. The community is actively discussing ways to make the CLI "smarter" about its toolset, specifically requesting better handling of large tool counts (`#24246`), AST-aware searching to reduce token noise (`#22745`), and more robust subagent management (`#22597`, `#22600`). There is also a clear demand for **improved security sandboxes** (#19873) and **destructive behavior controls** (#22672) to prevent accidental data loss during complex operations.

### Developer Pain Points
*   **Context Blindness & Tool Overflow:** Developers are frustrated by the model's inability to manage large numbers of tools (>128) without crashing (#24246) and the "firehose" effect of large file reads bloating context windows (#19561).
*   **Subagent Agency:** A recurring pain point is the model's reluctance to use skills and sub-agents autonomously, often requiring explicit prompting (#21968) and failing to recover from turn limits (#22323).
*   **Platform Stability:** Bugs specific to environments, such as the Wayland browser subagent failure (#21983) and sandbox API version mismatches (#30860), disrupt cross-platform workflows.
*   **Task Tracking Friction:** The transition from in-context `WriteToDo` to persistent file-based tracking (#18836) is ongoing, with users reporting "context rot" and memory loss between sessions.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

Here is the GitHub Copilot CLI community digest for 2026-12-24.

### Today's Highlights
The issue queue reached a peak today with 23 new items, dominated by stability regressions in large sessions and Windows-specific authentication hurdles. Significant focus was placed on MCP (Model Context Protocol) permission models and the persistence of session configurations, indicating a push toward enterprise-grade stability and tool integration.

### Releases
No new versions were published in the last 24 hours.

### Hot Issues (Top 10)

1.  **#5836 [OPEN] Regression from version 114 for very large sessions**
    *   **Why it matters:** Users report that resuming long-running sessions causes the terminal to become unresponsive, with keystrokes taking up to a minute to appear. This represents a critical UX regression for power users.
    *   **Reaction:** High community concern; users are hesitant to upgrade past v1.14 due to this stability blocker.
    *   [Link](https://github.com/github/copilot-cli/issues/5836)

2.  **#5848 [OPEN] `copilot -p` (1.0.129): remote HTTP MCP server with OAuth fails with "Browser-based OAuth required"**
    *   **Why it matters:** The latest stable break the ability to use remote MCP servers in non-interactive/piped modes, effectively blocking automated workflows and CI/CD integration.
    *   **Reaction:** Frustration from users relying on headless automation; tagged as a regression from v1.0.128.
    *   [Link](https://github.com/github/copilot-cli/issues/5848)

3.  **#5837 [OPEN] Skills in directories added with `/add-dir <dir> --save` are not loaded in new sessions**
    *   **Why it matters:** A persistence feature added recently (`/add-dir --save`) is failing to carry over directory skills into fresh sessions, breaking the expected workflow for environment setup.
    *   **Reaction:** Users report the feature is "half-baked"; demands for immediate bugfix.
    *   [Link](https://github.com/github/copilot-cli/issues/5837)

4.  **#5846 [OPEN] Copilot CLI repeatedly asks for MCP skill approval on unrelated tool calls**
    *   **Why it matters:** Spamming users with permission prompts for unrelated actions degrades the agentic experience and breaks tool chaining efficiency.
    *   **Reaction:** Considered a "dealbreaker" for MCP adoption on Windows; voters note the permission model is "confusing."
    *   [Link](https://github.com/github/copilot-cli/issues/5846)

5.  **#5844 [OPEN] GitHub App installation tokens don't get models enabled by default availability policy**
    *   **Why it matters:** Enterprise admins using GitHub App tokens find certain models (controlled by "Delegate to default policy") are inaccessible, limiting model availability control.
    *   **Reaction:** Concerns raised about token scoping and enterprise model governance.
    *   [Link](https://github.com/github/copilot-cli/issues/5844)

6.  **#5840 [OPEN] Windows: Azure DevOps remote MCP prompts for browser sign-in on new sessions**
    *   **Why it matters:** On Windows, users are forced to re-authenticate via browser for Azure DevOps MCP servers even with valid Entra tokens, breaking local development flows.
    *   **Reaction:** Windows users report the saved login is "ignored" upon session start.
    *   [Link](https://github.com/github/copilot-cli/issues/5840)

7.  **#5830 [OPEN] Skills over MCP permission issues**
    *   **Why it matters:** Highlights a disconnect between Skill-based tool usage and MCP trust models, requiring significantly more approvals for equivalent tasks.
    *   **Reaction:** Users feel the trust model is "cumbersome" compared to direct MCP usage.
    *   [Link](https://github.com/github/copilot-cli/issues/5830)

8.  **#5611 [OPEN] On OSX, Microsoft Entra sign-in window ignores keyboard input and paste**
    *   **Why it matters:** A macOS-specific bug where the sign-in modal becomes unresponsive to keyboard input, preventing users from completing authentication.
    *   **Reaction:** Long-standing macOS authentication friction; voters note Cmd+V is essential for pasting tokens.
    *   [Link](https://github.com/github/copilot-cli/issues/5611)

9.  **#5484 [OPEN] Copy older assistant responses**
    *   **Why it matters:** A requested feature to allow users to select and copy previous assistant responses (preserving Markdown), rather than being limited to the most recent output via `/copy`.
    *   **Reaction:** Moderate support; seen as a quality-of-life improvement for debugging and documentation.
    *   [Link](https://github.com/github/copilot-cli/issues/5484)

10. **#1733 [CLOSED] Paste is not working in github copilot terminal**
    *   **Why it matters:** Although closed, this legacy issue resurfaced in discussions regarding #5611, highlighting a persistent cross-platform problem with terminal paste functionality in PowerShell/CMD.
    *   **Reaction:** Mixed; some users feel the root cause remains, while others celebrate the closure.
    *   [Link](https://github.com/github/copilot-cli/issues/1733)

### Key PR Progress (Top 10)
*No pull requests were updated in the last 24 hours.*

### Feature Request Trends
Analysis of the issue queue reveals a strong shift toward **workflow persistence and MCP integration**.
*   **Directory Skills Persistence:** The `/add-dir --save` feature is the most requested persistence mechanism, though implementation bugs are causing frustration.
*   **MCP Permission Rationalization:** There is significant demand to simplify the permission overlap between "Skills" and "MCP servers," specifically reducing the number of approvals required for common tasks.
*   **Non-Interactive CLI Stability:** Fixes for `copilot -p` and remote HTTP MCP servers are critical for CI/CD and automation users, who feel the latest versions are actively breaking their pipelines.

### Developer Pain Points
*   **Windows Authentication Friction:** A recurring theme is the failure of saved credentials (Entra/Azure DevOps) to persist across sessions on Windows, forcing repeated browser sign-ins.
*   **Session State Management:** Large session files are causing terminal freezes and unresponsiveness, suggesting a need for better state serialization or archival strategies.
*   **OAuth Flow for MCP:** The transition to newer CLI versions has introduced "Browser-based OAuth required" errors for remote servers, breaking headless automation scripts that previously worked.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest - 2026-12-24

## 1. Today's Highlights
Two significant bug fixes landed today addressing critical workflow disruptions: the session import 409 handling bug (#75799) incorrectly treated message ID conflicts as session existence errors, and the fff search upgrade (#75809) resolved non-ASCII character panics crashing the server on macOS. These fixes demonstrate the project's focus on stabilizing core workflows ahead of the v2 release. [Full issue details](https://github.com/anomalyco/opencode/issues) and [PR summaries](https://github.com/anomalyco/opencode/pulls).

## 2. Releases
**cli-rs-v0.1.0-preview.9** released - A new Rust-based native terminal client for OpenCode that mirrors the TUI interface and includes the server. Currently Linux/Windows tested; macOS support pending. Marked as a "preview" release with full CI test coverage across platforms. [Release details](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.9)

## 3. Hot Issues (10 Notable)
1. **#59387** [Free tier issues] (512 comments, 37👍) - The primary free tier troubleshooting thread. Users report `Free usage exceeded`, `reset never happens`, and Desktop version messages. This is the central hub for all free-tier quota problems.
2. **#75795** [Binary file newline append] (3 comments) - `opencode api` appends a trailing newline to `application/octet-stream` downloads when the last byte isn't `\n`, silently corrupting binary file transfers via redirection.
3. **#75799** [Session import 409 handling] (2 comments) - `session import` exits 0 on *any* HTTP 409, even when the conflict is merely a message ID collision, not a session ID conflict.
4. **#75805** [Desktop crash loop] (2 comments, 0👍) - macOS server crash loop with "Cannot reach server" flashing; `fff_search` panics on non-ASCII queries in `nef_frizbee`.
5. **#75766** [Linux synthetic keystroke delay] (4 comments) - xdotool keystrokes trickle into the Desktop composer over seconds while other apps receive them instantly; delay attributed to keystroke ingestion.
6. **#75767** [Code Mode undefined tool result crash] (3 comments) - v2.5.1 crash when Code Mode reads a field from an undefined inner tool result, causing a raw TypeError.
7. **#75787** [Terminal snapshot 8MB limit] (1 comment) - Frames with "many colors" in history exceed 8388608 byte limit, causing the daemon to close the connection.
8. **#75785** [Multi-directory project scope] (1 comment) - Feature request for per-session directory scope in TUI/Desktop to handle microservice systems touching multiple directories.
9. **#75806** [Custom provider balance endpoint] (1 comment) - No way for custom/OpenAI-compatible providers to surface balance in TUI/GUI; all billing surfaces are hardcoded.
10. **#75779** [Automation re-run on server stop] (1 comment) - If server stops during a `code` automation, the script restarts from the top, re-executing all prior tool calls.

## 4. Key PR Progress (10 Important)
1. **#75810** [Fix session import 409 handling] - Closes #75799. Properly distinguishes session ID conflicts from message ID conflicts, exiting non-zero when only messages conflict.
2. **#75812** [MCP SDK upgrade patch preservation] - Closes #75811. Ensures `ResponseStreamEnded` and `onRequestStreamEnd` edits from PR #68068 are preserved during SDK upgrades.
3. **#75809** [fff upgrade to 0.12.1] - Closes #75805. Upgrades bundled fff to 0.12.1 to stop non-ASCII search panics aborting the server on macOS.
4. **#75803** [Split pane rebalance fix] - Closes #75801. When all tabs are moved out of the `Side` pane, remaining tabs promote back to `SessionPane::Side` instead of leaving lone `Split` panes.
5. **#75802** [Narrow saved approval scope] - Clamps "Always allow" `opencode api` permissions to the specific method instead of approving every `opencode` subcommand.
6. **#75798** [Per-session composer history] - Makes prompt history per-session and extends it into the session's server transcript, fixing the global history bug.
7. **#75796** [Trailing newline fix for `opencode api`] - Closes #75795. Only adds trailing newline to output when stdout is a terminal, not when redirected.
8. **#75794** [opencode:// URL parser fix] - Fixes differential between permission checking and request dispatch for Code Mode `opencode://` fetches under HTTP origin.
9. **#75790** [Hy4.1 flash split] - Splits OpenCode Data stats for Hy4 flash at 2026-12-24T03:00:00Z, separating pre- and post-rename traffic metrics.
10. **#75789** [Context threshold refactor] - Makes buffer thresholds context-size and model-agnostic, moving away from the single dual-purpose threshold.

## 5. Feature Request Trends
- **Payment method expansion**: PayPal support for Console billing and Go subscriptions (#62639) is the most requested non-credit payment method.
- **Multi-directory project support**: Per-session directory scope (#75785) addresses microservice workflows where a single feature touches multiple directories.
- **Custom provider balance visibility**: Configurable balance endpoints for self-hosted OpenAI-compatible gateways (#75806) to surface prepaid key balances in the TUI.
- **Google AI plan search optimization**: Matching Ultra plan searches for `agy`, `antigravity`, and `gemini` (#75797) to improve discoverability in the Integrations dialog.
- **Tool result metadata in permissions**: Passing automation metadata to permission hooks on run (#75793) to enable finer-grained authorization decisions.

## 6. Developer Pain Points
- **Binary download corruption**: `opencode api` silently adds newlines to binary responses, breaking file redirection workflows (#75795, #75796).
- **Session import ambiguity**: 409 errors treated uniformly as "session exists", masking message ID conflicts (#75799, #75810).
- **macOS non-ASCII search panics**: `fff_search` crashes on non-ASCII queries, requiring fff upgrades (#75805, #75809).
- **Free tier quota confusion**: Inconsistent free usage messages and reset behavior (#59387) remains the top support burden.
- **TUI state corruption**: Transition labels like `RUNNINGRUNNING` cause crashes; session state management needs hardening (#75807).

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

**Pi Community Digest - 2026-12-24**

### 1. Today's Highlights
The Pi ecosystem has seen significant activity surrounding its Roam client and model integration. Key developments include the discovery of a critical memory exhaustion bug in parallel PDF processing and continued refinements to the Roam user experience, specifically addressing caret placement and input method handling on macOS. Additionally, the team is actively cleaning up the package README to accurately reflect the 11 published packages. [GitHub Repository](https://github.com/badlogic/pi-mono)

### 2. Releases
No new releases were published in the last 24 hours. The latest stable version remains `pi-coding-agent 1.0.3`.

### 3. Hot Issues (Top 10)
*   **#13611: Parallel image reads exhaust memory** (2 comments): A critical stability issue where parallel PDF-to-JPEG rendering caused RSS to spike from 300MB to 2.95GB in six seconds, triggering OOM kills. This highlights a need for better resource throttling in the coding agent.
*   **#13485: Roam MCP headers and OAuth** (4 comments): Request for `mcp.json` to support custom headers and fixed OAuth clients, bridging the gap between Pi Roam and Pi CLI configurations.
*   **#13534: Roam binds to 127.0.0.1** (2 comments): A deployment blocker for Docker users; the Roam server is hardcoded to localhost, preventing sandbox or remote access.
*   **#13608: Model variants force re-sign-in** (2 comments): A usability regression where adding model variants to an existing OpenAI provider unexpectedly forces a sign-in prompt.
*   **#13618: macOS caret positioning** (1 comment): A UI bug where the text caret appears to the left of the typed character in the Pi Roam macOS message composer.
*   **#13617: Double-Esc to rewind** (1 comment): A feature request to allow users to press Escape twice to rewind conversation context, improving session recovery workflows.
*   **#13602: Queued notes stuck after Stop** (2 comments): When a note is sent from a board and the agent is stopped, the note remains queued and never executes, requiring manual deletion.
*   **#13607: Subagent "still running" status** (2 comments): A UI/state bug where a subagent displays as "running" even after sending its final answer, causing confusion about session state.
*   **#13570: Markdown links broken in TUI** (2 comments): Regression in Pi 1.11.0 where Obsidian/Markdown links (e.g., `obsidian://...`) are rendered as plain text instead of clickable hyperlinks.
*   **#13600: Conversation jumps on prompt type** (3 comments): In Pi Roam, typing a prompt causes the conversation view to scroll back to the top, disrupting the user's reading position.

### 4. Key PR Progress (Top 10)
*   **#13612: Report missing credentials** (Closed): Fixes the misleading "Provider is not configured" error. Now correctly reports missing API keys/credentials, improving debugging for authenticated providers.
*   **#13614: Bash truncation notice size** (Closed): Fixes a bug where the "line is 0B" notice appeared for large lines ending in newlines, resolving output display issues in the coding agent.
*   **#13603: Configurable timeouts** (Closed): Makes several hard-coded startup and request timeouts configurable, addressing failures caused by slow credential resolution commands (e.g., `!op read`).
*   **#13590: Bump elanor-react** (Closed): Updated the React library to 0.3.2, featuring reduced-motion streaming improvements and transcript text appearing as it arrives.
*   **#13582: Skip answer footer fade** (Closed): Accessibility fix ensuring that with "Reduce Motion" enabled, UI elements like Copy and Quote appear instantly rather than fading in.
*   **#13580: Update elanor-markdown** (Closed): Updated to 0.3.1, fixing CJK markdown rendering and bold/italic text display issues in the Roam client.
*   **#13566: Rank Radius/OpenRouter** (Closed): PR to prioritize Radius and OpenRouter model providers in the add dialog, improving discoverability.
*   **#13565: Interface sort keys** (Closed): Adds optional `sortKey` ordering to interface headings, allowing maintainers to define custom ordering beyond alphabetical sorting.
*   **#13559: IME composition guard** (Closed): Fixes input method editor (IME) handling, preventing key presses during composition from being incorrectly sent as "Send" or "Queue" commands.
*   **#13554: Ignore IME Enter/Esc** (Open): Follow-up PR aiming to ignore `Enter` and `Escape` key presses across all input fields when an input method is actively composing text.

### 5. Feature Request Trends
The community is heavily focused on **Roam stability and polish** this week. There is a strong demand for **better Docker/deployment configurability** (binding to `0.0.0.0`) and **input method (IME) integration** to prevent key handling bugs on macOS and Windows. Additionally, users are requesting **improved session state management**, specifically the ability to rewind conversation context and manage queued notes more intuitively. There is also a persistent need for **better MCP skill discovery** and **header/OAuth support** to make Roam a viable replacement for the CLI in complex gateway setups.

### 6. Developer Pain Points
*   **Memory Management:** The parallel PDF rendering bug (#13611) exposes a critical lack of resource throttling when agents process multiple images/documents concurrently.
*   **Configuration Opacity:** Hard-coded server bindings (`127.0.0.1`) and opaque timeout values make debugging deployment issues, especially in containerized environments, extremely difficult.
*   **Input Method Frustration:** A recurring theme across recent issues and PRs (#13554, #13559, #13618) is the mishandling of IME (Input Method Editor) keys, leading to accidental sends or broken text input on non-English locales.
*   **State Management Bugs:** Users are experiencing inconsistent session states, such as subagents showing as "running" after completion (#13607) and queued notes failing to execute after a stop command (#13602).

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest
**Date:** 2026-12-24

---

## 1. Today's Highlights

The Qwen Code team pushed the v0.31.0-nightly build (`20261224`) introducing a critical runtime optimization for local managed mode, allowing the `--channel` flag to utilize a shared managed channel runtime. This improves stability for multi-session deployments. Concurrently, the issue tracker shows a spike in CI stability concerns, with three "Managed Agent gate" failures logged today, signaling ongoing refinements to the Java SDK integration. The standout feature delivery is the "on-demand AI PR review guide" in the web-panel, enhancing reviewer productivity.

*   **Release:** v0.31.0-nightly.20261224.20d1005c [GitHub](https://github.com/QwenLM/qwen-code/releases/tag/v0.31.0-nightly.20261224.20d1005c)
*   **Key PR:** feat(pr-panel): add on-demand AI PR review guide [GitHub](https://github.com/QwenLM/qwen-code/pull/22190)

---

## 2. Releases

**v0.31.0-nightly.20261224.20d1005c** was released today.
*   **Change:** Introduces `--channel` support in local managed mode via a shared managed channel runtime. This allows for more stable and efficient inter-process communication when running multiple Qwen Code instances or managing complex session topologies.

---

## 3. Hot Issues (Top 10)

1.  **[#22243] Memory bug in `qwen serve` daemon** (2 comments)
    *   **Why it matters:** The workspace memory `dream` endpoint is hitting `MAX_TURNS=8` even on near-empty workspaces, and `remember_no_update` is dropping diagnostics. This impacts the reliability of the long-term context management feature in server mode.
2.  **[#21886] Cross-session notification delivery** (7 comments)
    *   **Why it matters:** Background task notifications are being delivered into a different session's transcript than intended. This is a session isolation bug that could lead to confusing or incorrect task updates appearing in the wrong chat context.
3.  **[#21166] Managed Agent Java test failure** (79 comments)
    *   **Why it matters:** A persistent CI failure in the `ManagedWorkspaceAdmissionTest.internalTeamLeadPinsPrivatePolicyAndSeparatesPublicReplay` test. This indicates a stability issue in the Java SDK's managed agent gate, potentially blocking releases for Java users.
4.  **[#21902] Bun AOT Preview Stage 2** (8 comments)
    *   **Why it matters:** Follow-up to the Linux x64 preview, requesting updater integration, CI guardrails, archive size optimization, and multi-platform expansion (including ARM64). This defines the roadmap for native Bun execution.
5.  **[#22230] Managed Agent Hosted Worker restart** (0 comments, just opened)
    *   **Why it matters:** A recent CI failure involving `HostedExternalWorkerRestartIT.mcpAndHookSessionContinuesAndClosesOnARestartedExternalWorker`, suggesting fragility in external worker lifecycle management.
6.  **[#20783] E2E Test CI failure** (153 comments)
    *   **Why it matters:** The main CI is flagging E2E test failures. With 153 comments, this is a long-standing stability concern regarding test identification and flakiness in the end-to-end pipeline.
7.  **[#21886] (Duplicate entry - session notification)** See #21886 above.
8.  **[#22240] Cross-workspace notification isolation test** (0 comments, just opened)
    *   **Why it matters:** A new test PR aiming to verify that background workflow completions persist correctly across two workspaces sharing a runtime, addressing the notification delivery issue mentioned in #21886.
9.  **[#22235] Goal stages auto-resume and artifact preservation** (0 comments, just opened)
    *   **Why it matters:** Fixes runtime and UI recovery gaps when confirming the final stage of a blocked Goal or reloading a session after a daemon restart, improving the "state persistence" user experience.
10. **[#15251] Fleet Shepherd Dashboard** (0 comments)
    *   **Why it matters:** A bot-maintained dashboard for fleet management. While low activity, it represents the automated governance overhead for the project.

---

## 4. Key PR Progress (Top 20)

1.  **[#22190] On-demand AI PR review guide** [GitHub](https://github.com/QwenLM/qwen-code/pull/22190)
    *   **Feature:** Adds a "Guide" tab to the web-panel right panel. It provides an ordered tour of review stops with highlighted files, streamlining the code review process for developers.
2.  **[#22231] Send session bundles and recover transfer receipts** [GitHub](https://github.com/QwenLM/qwen-code/pull/22231)
    *   **Feature:** Builds on session transfer infrastructure. Adds an internal sender that discovers destinations, prepares portable ZIPs from idle sessions, and records operations locally for cross-daemon recovery.
3.  **[#22229] Receive sessions with workspace-scoped transfer grants** [GitHub](https://github.com/QwenLM/qwen-code/pull/22229)
    *   **Feature:** Allows daemon operators to grant peers access to receive sessions in explicitly chosen workspaces. The peer can discover destinations, deliver ZIPs, and read results after a restart.
4.  **[#22235] Fix goal-stages auto-resume** [GitHub](https://github.com/QwenLM/qwen-code/pull/22235)
    *   **Fix:** Resolves UI recovery gaps when confirming the final stage of a blocked Goal and preserves published artifact links across daemon restarts.
5.  **[#22238] Include linux-arm64 in Bun AOT preview** [GitHub](https://github.com/QwenLM/qwen-code/pull/22238)
    *   **Fix:** Extends the shared Bun AOT preview target allowlist to include `linux-arm64`, ensuring consistent update discovery and installation across x64 and ARM64 platforms.
6.  **[#22224] Fix CLI slash-text prompt handling** [GitHub](https://github.com/QwenLM/qwen-code/pull/22224)
    *   **Fix:** Prompts beginning with `/` followed by whitespace are now treated as plain text sent to the model, rather than being rejected as "Unknown command."
7.  **[#22236] Scheduled task last reply delivery** [GitHub](https://github.com/QwenLM/qwen-code/pull/22236)
    *   **Fix:** Ensures that if a scheduled task's background work is still running when the turn ends, the last reply of the run is sent immediately.
8.  **[#22119] Inbox opt-in behavior records and backfill** [GitHub](https://github.com/QwenLM/qwen-code/pull/22119)
    *   **Feature:** Phase 2 of inbox history management. Adds opt-in behavior records and bounded history backfill, allowing users to import history without double-counting or needing consent in certain flows.
9.  **[#21766] Session worktrees on SSH_LOCAL** [GitHub](https://github.com/QwenLM/qwen-code/pull/21766)
    *   **Feature:** Enables isolated per-session Git worktrees on Linux and macOS for users configured with `SSH_LOCAL` storage, improving isolation for remote development sessions.
10. **[#22233] Clarify settings.json locations** [GitHub](https://github.com/QwenLM/qwen-code/pull/22233)
    *   **Docs:** Updates the troubleshooting FAQ to document system-defaults, system settings, user configurations, environment variable overrides, and configuration precedence.

---

## 5. Feature Request Trends

Analysis of the latest issue queue reveals a strong momentum in three key areas:

*   **Session & State Persistence:** There is a concentrated effort on improving how sessions survive restarts and transfers. PRs like #22229, #22231, and #22235 focus on "workspace-scoped transfer grants," "session bundle recovery," and "goal stage artifact preservation." Users want their context and progress to persist across daemon restarts or workspace moves.
*   **Bun AOT Expansion:** The Bun AOT preview is moving from a niche Linux x64 feature to a broader platform. Requests for `linux-arm64` support (#22238) and infrastructure for updater integration and archive size reduction (#21902) indicate a push to make Bun a first-class execution runtime alongside Node.js or Python.
*   **CI/Developer Experience Stability:** A significant portion of recent issues and PRs (#20783, #21166, #22195, #22239) revolve around CI stability, proxy versioning, and workflow isolation. The community is actively working to reduce "gate" failures and flaky tests to enable faster merging.

---

## 6. Developer Pain Points

*   **Session Isolation Bugs:** The most visible pain point is the delivery of background task notifications into incorrect session transcripts (#21886). This breaks the expectation of per-session scoping and requires careful state tracking.
*   **Memory Management Thresholds:** The `MAX_TURNS=8` hard limit on the `dream` endpoint, even for near-empty workspaces (#22243), frustrates users who expect the memory daemon to be more adaptive or at least provide clearer warnings when limits are hit.
*   **Java SDK / Managed Agent Stability:** Persistent CI failures in the Java SDK's admission tests (#21166) create a barrier for Java-dependent teams wanting to adopt the managed agent feature, indicating a need for more rigorous integration testing or mocking strategies.
*   **Platform Fragmentation (Bun):** While Bun AOT is praised, the lack of ARM64 support and the need for CI guardrails (#21902) represent a friction point for developers on Mac M-series chips or Linux ARM servers who wish to use the native runtime.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI Community Digest
## 2026-12-24

### **Today's Highlights**
The Codewhale project continues its focused push toward Q1 2027 stability, with 14 PRs merged or updated in the last 24 hours. The most significant activity centers on **infrastructure hardening**—bridges for WeCom, Feishu, and DingTalk received concurrent recovery and cursor tracking fixes, while the engine now properly handles MCP glob patterns and explicit connection timeouts. Concurrently, the Simplified Chinese documentation rebuild (EPIC #7802) has gained momentum, with two aligned PRs (#7944, #7945) resolving cross-platform link targeting and terminology drift.

### **Releases**
*No new versions published in the last 24 hours.*

### **Hot Issues** (Top 10)
1.  **[#7802](codewhale-hq/Codewhale/issues/7802)** [documentation, area:localization, tracking] EPIC(docs): rebuild the Simplified Chinese documentation
    *   **Why it matters:** The Chinese docs have drifted from the English source due to version divergence, split terminology, and readability issues. This EPIC signals a comprehensive rebuild rather than patch fixes.
    *   **Community reaction:** SparkofSpike (author) reports 0 upvotes but significant activity, with two linked PRs (#7944, #7945) already merging to align 72 pages with the English source.

2.  **[#7909](codewhale-hq/Codewhale/issues/7909)** (Referenced by PR #7942)
    *   **Why it matters:** Identified the root cause of engine timeout issues during explicit MCP connections, leading to the fix in PR #7942.

3.  **[#7908](codewhale-hq/Codewhale/issues/7908)** (Referenced by PR #7947)
    *   **Why it matters:** Performance issue regarding TUI rendering; addressed by the syntax highlighting cache and transcript flattening in PR #7947.

4.  **[#7948](codewhale-hq/Codewhale/issues/7948)** fix(engine): match grep_files globs with a wildcard before **
    *   **Why it matters:** A critical bug in a monorepo setting where glob patterns like `packages/*/src/**/*.ts` returned empty results because the literal `**` was not matched, effectively breaking file searches.

5.  **[#7945](codewhale-hq/Codewhale/issues/7945)** fix(docs): resolve link targets as git paths, not host paths
    *   **Why it matters:** Windows path handling (`os.path.join` using backslashes) caused documentation link checks to fail, breaking the CI pipeline for Chinese doc builds.

6.  **[#7949](codewhale-hq/Codewhale/issues/7949)** feat(search): add TinyFish as an optional web search provider
    *   **Why it matters:** Expands the web search backend options, following the pattern of previous additions like SpecStream, offering users more flexibility in agent web search capabilities.

7.  **[#7944](codewhale-hq/Codewhale/issues/7944)** docs(zh): align the Simplified Chinese pages with the English source
    *   **Why it matters:** Directly addresses the drift mentioned in #7802, aligning 72 pages and settling conflicting terminology (e.g., `FLEET.md` terms).

8.  **[#7943](codewhale-hq/Codewhale/issues/7943)** fix(feishu-bridge): recover chats concurrently and retire tasks on rebind
    *   **Why it matters:** Performance improvement for Feishu users; concurrent recovery prevents head-of-line blocking when one chat's SSE stream is slow.

9.  **[#7946](codewhale-hq/Codewhale/issues/7946)** fix(wecom-bridge): harden turn admission recovery, cursor tracking, and approval verification
    *   **Why it matters:** Stability fix for WeCom integrations, ensuring cursor tracking and turn admission persist correctly across restarts and thread switches.

10. **[#7941](codewhale-hq/Codewhale/issues/7941)** fix(bridge-core): roll back failed message claims and isolate coalesced saves
    *   **Why it matters:** Fixes a classification bug where failed message persistence caused redelivered messages to be misclassified as "interrupted" instead of "new."

### **Key PR Progress** (Top 10)
1.  **[#7947](codewhale-hq/Codewhale/pull/7947)** perf(tui): cache syntax highlighting, per-entry active revisions, and incremental transcript flattening
    *   **Description:** Caches syntax-highlighted fenced code blocks in a bounded thread-local LRU cache. This significantly improves transcript width change and redraw performance by reusing styled content.

2.  **[#7942](codewhale-hq/Codewhale/pull/7942)** fix(engine): keep slow explicit MCP connects running
    *   **Description:** Fixes timeout issues where the engine aborted explicit MCP handshakes after 5 seconds, clearing the "connecting" mark and preventing retry logic from functioning correctly.

3.  **[#7946](codewhale-hq/Codewhale/pull/7946)** fix(wecom-bridge): harden turn admission recovery, cursor tracking, and approval verification
    *   **Description:** Durable pre-POST turn admission and cursor tracking persisting, along with hardened approval verification across turn switches and restart recovery.

4.  **[#7943](codewhale-hq/Codewhale/pull/7943)** fix(feishu-bridge): recover chats concurrently and retire tasks on rebind
    *   **Description:** Runs startup/settlement turn recoveries concurrently across chats instead of sequentially, eliminating head-of-line blocking for slow SSE streams.

5.  **[#7948](codewhale-hq/Codewhale/pull/7948)** fix(engine): match grep_files globs with a wildcard before **
    *   **Description:** Fixes glob pattern matching in `grep_files` so that wildcards (`*` or `?`) placed before `**` in patterns like `packages/*/src/**/*.ts` are now correctly matched.

6.  **[#7945](codewhale-hq/Codewhale/pull/7945)** fix(docs): resolve link targets as git paths, not host paths
    *   **Description:** Fixes Windows path handling in `scripts/docs/check-links.py` by normalizing paths consistently, preventing link check failures on Windows due to backslash separation.

7.  **[#7949](codewhale-hq/Codewhale/pull/7949)** feat(search): add TinyFish as an optional web search provider
    *   **Description:** Adds TinyFish as an optional `[search]` backend, built on the same path as SpecStream, staying off until configured via `provider = "tinyfish"`.

8.  **[#7944](codewhale-hq/Codewhale/pull/7944)** docs(zh): align the Simplified Chinese pages with the English source
    *   **Description:** Aligns 72 Simplified Chinese documentation pages with the English source, resolving terminology drift and fixing facts that disagreed with the code (e.g., `FLEET.md` terms).

9.  **[#7941](codewhale-hq/Codewhale/pull/7941)** fix(bridge-core): roll back failed message claims and isolate coalesced saves
    *   **Description:** Ensures `ThreadStore.claimMessage` rolls back `this.data.inflight[messageKey]` on persist failure, preventing misclassification of redelivered messages.

10. **[#7939](codewhale-hq/Codewhale/pull/7939)** fix(dingtalk-bridge): refresh expired reply route when outbox is full
    *   **Description:** When the durable queue limit is hit, the validated replacement route from the fresh authorized frame is persisted, and only the `output:<chatId>` stream is started for waiting outbox entries.

### **Feature Request Trends**
The community is currently prioritizing **documentation integrity** and **integrator stability**. The dominant trend is the comprehensive rebuild of Simplified Chinese documentation to solve long-term drift issues (#7802, #7944). On the functional side, there is a clear push for **robust bridge integrations**; fixes for WeCom, Feishu, and DingTalk focus on concurrent recovery, cursor tracking, and durable queue management to prevent stalls during high load. Additionally, the addition of optional web search providers (TinyFish #7949, Olostep #7936) indicates a trend toward modularizing external AI capabilities. Finally, ergonomic fixes like improving `grep_files` glob matching (#7948) and webhook backpressure handling (#7940) show a focus on reducing developer friction in monorepo and deployment scenarios.

### **Developer Pain Points**
*   **Documentation Drift:** The Simplified Chinese docs (`docs/zh_hans/`) have significant divergence from the English source regarding version tracking, terminology, and readability, requiring a full rebuild rather than spot fixes.
*   **Cross-Platform Path Handling:** Windows-specific path separators (backslashes) cause failures in documentation link checking and file resolution, breaking CI/CD pipelines for non-Linux developers.
*   **Bridge Concurrency & Timeouts:** Engineers face issues with sequential recovery processes in bridge integrations (Feishu, DingTalk) causing head-of-line blocking, and explicit MCP connection timeouts being too aggressive, aborting valid handshakes.
*   **Glob Pattern Matching:** Developers working in monorepos encounter silent failures in `grep_files` where wildcard placements relative to `**` are ignored, leading to empty search results and lost productivity.
*   **Webhook Backpressure:** Local outbox appends stall when all webhook delivery slots are occupied by slow endpoints, requiring robust queuing and retry logic to prevent application hangs.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*