# AI CLI Tools Community Digest 2026-12-18

> Generated: 2026-12-18 04:56 UTC | Tools covered: 10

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

The AI CLI tool ecosystem on December 18, 2026, is in a mature yet volatile state, characterized by a tension between rapid feature iteration and stabilizing core infrastructure. Major players like Anthropic's Claude Code and OpenAI's Codex are heavily focused on orchestration features (multi-branch reviews, agent management) and quota management, respectively. Meanwhile, Google's Gemini CLI and Anomalyco's OpenCode are deep in the "Rune" or native migration phase, addressing critical stability bugs and platform compatibility. Smaller or specialized tools like Pi and Qwen Code are focusing on developer experience (DX) refinements, session management, and provider ecosystem expansion. Across the board, the community is increasingly vocal about safety classifier overreach and the need for granular control over Model Context Protocol (MCP) servers, signaling a shift from "magic" automation toward observable, configurable AI development workflows.

### 2. Activity Comparison

The following table summarizes the raw activity metrics for each tool as of the 2026-12-18 digest:

| Tool | Issues (Top 10 Total) | PRs (Top 10 Total) | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 757 (dominated by #34229) | 2 (Stability/Archiving) | v2.1.352 (Active: `/code-review --stack`) |
| **OpenAI Codex** | 22 (Quota/Model Access focus) | 10 (Stabilization/Plugin fixes) | v0.180.0-alpha.5 (Alpha: Focused view) |
| **Gemini CLI** | 10 (Session/Tool limits focus) | 10 (Critical bug fixes: #30835) | v0.76.0-nightly (Nightly: Fail-fast MCP) |
| **OpenCode** | 10 (UI/Startup stability focus) | 10 (Rune migration/refactoring) | v2.6.3 (Patch: Windows/Linux fixes) |
| **Pi** | 10 (Provider/Config bugs focus) | 10 (TUI/Canvas fixes) | No new versions (Stable maintenance) |
| **Qwen Code** | 10 (CI/Workspace stability focus) | 20 (Web-Shell/Serve features) | v0.30.6 (CLI): Bundled with SDK v0.1.57 |
| **DeepSeek TUI** | 10 (Windows/Provider expansion focus) | 10 (Provider descriptors/hand-offs) | No new versions (Active PRs) |
| **Copilot CLI** | 10 (Binary compat/Account fixes focus) | 0 (Stable release cycle) | v1.0.129-5 (Fixes: Intel Mac, Account switch) |
| **Grok Build** | 0 | 0 | No activity |

*Note: Issue counts represent the total comments across the listed top 10 issues, providing a relative measure of community friction.*

### 3. Shared Feature Directions

Several cross-cutting themes emerge across the toolsets, reflecting industry maturation:

*   **MCP Granular Control:** A strong demand for per-session or per-project toggles for built-in servers (Artifacts, Terminal, Browser) is evident in Claude Code, Pi, and OpenCode. Users are rejecting global toggles in favor of fine-grained, session-scoped lifecycles.
*   **Safety Classifier Reformation:** False positives are a universal pain point. Claude Code reports "disordered-eating" and pentest blocks; OpenCode notes i18n rendering bugs; Pi highlights Bedrock image rejection. There is a concurrent demand for dismissal mechanisms and caps on firing frequency.
*   **Session & State Management:** Persistence and recovery are critical. Gemini CLI and Qwen Code focus on session retention floors and diagnostics. OpenCode and Pi deal with session ID instability and compaction summary bugs. The industry is moving toward robust "resume from last state" capabilities.
*   **Cross-Platform Stability:** Bugs are platform-specific but widespread. Intel Mac binary failures (Copilot CLI), Linux segfaults/deadlocks (OpenCode, Claude Code), and Windows junction instabilities (DeepSeek TUI) indicate that native migrations and diverse OS support remain significant hurdles.

### 4. Differentiation Analysis

*   **Claude Code vs. OpenAI Codex:** Claude Code is targeting professional developers with enterprise-grade orchestration features (`/code-review --stack`) and strict safety controls, reflecting Anthropic's "helpful and harmless" alignment focus. In contrast, Codex is consumer-facing, grappling with "quota ambiguity" post-merger and GPT-6.3 Astra availability, prioritizing broad accessibility over deep developer controls.
*   **OpenCode vs. Gemini CLI:** OpenCode is undergoing a major architectural rewrite ("Goodbye Electron," "Rune foundation"), resulting in a spike of startup stability bugs (#72582, #72247) but promising long-term performance gains. Gemini CLI, while also fixing bugs, maintains a more traditional release cycle focused on refining the MCP and sandbox layer without a core architectural overhaul.
*   **Pi & DeepSeek TUI vs. Mainstream Tools:** Pi and DeepSeek TUI act as aggregators/UX layers. Their focus is on provider normalization (adding Hopscotch, Cysuo) and Windows-specific configuration management, serving users who want a unified interface across diverse LLM backends rather than a single-model experience.

### 5. Community Momentum & Maturity

*   **Most Active:** **Claude Code** and **Qwen Code** show the highest issue volumes and PR activity, indicating the most active development pipelines and largest user bases confronting daily friction. Claude Code's 757 comments on a single phone verification bug highlight extreme user friction points.
*   **Rapidly Iterating:** **OpenCode** and **Gemini CLI** are iterating rapidly to stabilize recent major releases (v2.6.0 "Rune" and nightly builds). Their high PR counts (10 each) focus on critical path fixes (session cleanup, sandbox trust) rather than new features.
*   **Maturing/Stable:** **Pi**, **DeepSeek TUI**, and **Copilot CLI** exhibit lower raw activity but focus on production-hardening, provider ecosystem expansion, and platform-specific bug fixes, suggesting a shift from "v1.0 launch" to "v1.0 steady state."

### 6. Trend Signals

*   **The "Safety Ceiling":** The prevalence of safety classifier regressions across Claude Code, OpenCode, and Pi suggests that as models become more capable, their filtering mechanisms are hitting context sensitivity walls. Developers can expect increased need for "guardrail tuning" or "false positive dismissal" features in tooling roadmaps.
*   **Orchestration over Generation:** The shift from "can it write code?" to "can it manage a multi-file, multi-branch project?" is evident. Features like Claude Code's `--stack` review and Qwen Code's workspace diagnostics represent the new frontier of AI developer tools: governance and architecture.
*   **Native Migration Friction:** The industry-wide growing pains of migrating from Electron/web technologies to native Rust/Rune (OpenCode) or optimizing sandboxing (Gemini CLI) are generating significant short-term instability. For developers selecting tools for long-term projects, watching the "stability of the stable release" versus "features of the nightly/beta" is becoming a critical decision factor.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
**Data as of: 2026-12-18**

---

### 1. Top Skills Ranking

The following Skills are currently attracting the most community attention (PRs sorted by comments/views):

| # | PR Title | Author | Comments | Status | Functionality & Discussion |
|---|----------|--------|----------|--------|----------------------------|
| **1** | **[#492](https://github.com/anthropics/skills/issues/492)** Security: Community skills distributed under anthropic/ namespace enable trust boundary abuse | aliksir | 47 👍 | Open | **Critical Trust Issue:** Community-made skills are being distributed under the `anthropic/` namespace, impersonating official Anthropic skills. This creates a security vulnerability where users may grant elevated permissions to community skills they believe are official. Discussion centers on namespace isolation and verification mechanisms. |
| **2** | **[#1742](https://github.com/anthropics/skills/pull/1742)** fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers | Kuldeeep18 | — | Open | **MCP v2 Compatibility:** Fixes the rename from `streamablehttp_client` to `streamable_http_client` and updates custom header configuration to use `create_mcp_http_client`/`http_client` rather than direct kwargs. Essential for MCP 2.0+ compatibility. |
| **3** | **[#1298](https://github.com/anthropics/skills/pull/1298)** fix(skill-creator): isolate trigger evals and handle Windows and runtime failures | MartinCajiao | — | Open | **Trigger Evaluation Reliability:** Addresses false misses/invalid scores from per-worker command probes, `select()` failures on Windows subprocess pipes, and runtime failures incorrectly passing as triggers. Improves cross-platform skill reliability. |
| **4** | **[#1980](https://github.com/anthropics/skills/pull/1980)** webapp-testing: avoid shell=True in with_server.py | Pcmhacker-piro | — | Open | **Security Hardening:** Removes `shell=True` from `subprocess.Popen` in `with_server.py`, eliminating command injection risks (CWE-78) from unsanitized user/agent command strings. |
| **5** | **[#525](https://github.com/anthropics/skills/pull/525)** Add pyxel skill for retro game development | kitao | — | Open | **Retro Gaming Skill:** Adds Pyxel skill for building, debugging, and playtesting 2D retro games in Python, covering pixel art, animated sprites, tilemaps, sound, and input timing. |
| **6** | **[#1771](https://github.com/anthropics/skills/pull/1771)** feat(skills): add proofcore-contract-auditor for smart contract notarization | ProofCore-Protocol | — | Open | **Web3 Auditor Skill:** Performs automated static analysis of Solidity/Rust smart contracts and anchors cryptographic audit proofs onto the public TON Blockchain using ProofCore's zero-storage Merkle protocol. |
| **7** | **[#1792](https://github.com/anthropics/skills/pull/1792)** fix(docx): report LibreOffice timeout as an error and verify the output | TINGyu123644 | — | Open | **Docx Quality Gate:** Returns an Error when `soffice` times out instead of reporting success, and verifies output DOCX no longer carries revision marks (`w:ins`/`w:del`/`w:moveFrom`/`w:moveTo`). |
| **8** | **[#2019](https://github.com/anthropics/skills/pull/2019)** fix(xlsx): resolve worksheet-scoped defined names and aliases in external_links_at_risk | reginaldalfret | — | Open | **Excel Link Detection:** Fixes false negatives in `external_links_at_risk` where formulas referenced external links indirectly via worksheet-scoped defined names and aliases. |

---

### 2. Community Demand Trends

From the Issue tracker, the most-anticipated Skill directions are:

*   **Trust & Security Infrastructure:** Issue #492 highlights community concern about namespace impersonation and trust boundaries for distributed skills.
*   **Cross-Platform Reliability:** Issue #1298 and #556 reveal demand for skills that reliably trigger and evaluate across Windows and diverse runtime environments.
*   **Security Hardening:** Issue #1980 and #492 indicate a community focus on eliminating command injection risks and verifying skill origins.
*   **Domain-Specific Automation:** Strong interest in emerging domains: retro game development (Pyxel), Web3 smart contract auditing (proofcore-contract-auditor), and specialized document/data processing (xlsx, docx fixes).
*   **Toolchain Integration:** Demand for skills that integrate with modern toolchains (MCP v2, Claude Code commands, eval pipelines).

---

### 3. High-Potential Pending Skills

Active-comment PRs not yet merged (high community interest):

| PR | Title | Author | Comments | Why It’s High-Potential |
|----|-------|--------|----------|-------------------------|
| **#1742** | fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers | Kuldeeep18 | — | Critical for any Skill using MCP 2.0+ streamable HTTP; without this, modern MCP integrations break. |
| **#1298** | fix(skill-creator): isolate trigger evals and handle Windows and runtime failures | MartinCajiao | — | Fixes core eval pipeline reliability; enables accurate skill performance measurement across platforms. |
| **#1980** | webapp-testing: avoid shell=True in with_server.py | Pcmhacker-piro | — | Security fix that prevents a class of vulnerabilities in web testing workflows. |
| **#1771** | feat(skills): add proofcore-contract-auditor for smart contract notarization | ProofCore-Protocol | — | First-party Web3 auditor skill; expands Claude Code capabilities into blockchain development. |

---

### 4. Skills Ecosystem Insight

**The community's most concentrated demand is for reliable, cross-platform Skill execution and trust verification.** 

While new Skill domains (retro gaming, Web3 auditing) attract attention, the dominant conversation centers on fixing the Skill delivery pipeline: ensuring skills trigger correctly across operating systems, evaluating performance without false negatives, and preventing namespace spoofing. The top PRs and Issues collectively signal that the community values **skill stability, security, and portability** as much as novel functionality.

---

**Claude Code Community Digest**
*Generated: 2026-12-18*

### 1. Today's Highlights
The Claude Code v2.1.352 release introduced the highly anticipated `/code-review --stack` command, enabling multi-branch pull request reviews in a single pass. Simultaneously, the development team addressed a critical Linux desktop bug where Alt/AltGr keys were incorrectly triggering hidden menu bars and conflicting with IME inputs. On the issue front, the community is actively debating a significant perceived degradation in model quality following the December 10 release, alongside ongoing frustrations with safety classifiers triggering false positives.

### 2. Releases
*   **v2.1.352**: Added `/code-review --stack` for reviewing a branch and its stacked dependencies in one run, with per-branch commenting support. Also added deny/ask rule support in settings files for individual MCP tool parameters.

### 3. Hot Issues (Top 10)
*   **[#34229](https://github.com/anthropics/claude-code/issues/34229)** (757 comments): A long-standing phone verification bug. Despite being marked "invalid," the sheer volume of comments (757) indicates significant user friction regarding authentication flows.
*   **[#116477](https://github.com/anthropics/claude-code/issues/116477)** (11 comments): Reports of "Huge degradation of all models since Dec 10, 2026." Created just one week ago, this highlights immediate user concern over the quality dip of Opus/Fable/Sonnet.
*   **[#118343](https://github.com/anthropics/claude-code/issues/118343)** (5 comments): Orchestrator sessions cease functioning once usage hits ~75% on the Ultra plan, indicating a hard ceiling or bug in session management for high-volume users.
*   **[#118352](https://github.com/anthropics/claude-code/issues/118352)** (2 comments): A recent safety classifier regression blocks legitimate bug reports and pentest workflows, signaling overzealous content filtering.
*   **[#118367](https://github.com/anthropics/claude-code/issues/118367)** (0 comments): A "Disordered-eating" safety classifier fired 181+ times on a benign thread with no such content, raising alarms about false positives and lack of dismissal mechanisms.
*   **[#87647](https://github.com/anthropics/claude-code/issues/87647)** (33 comments): Over 6,000 issues labeled with "has repro" were auto-closed since March 2026, sparking discussion on issue lifecycle and reproducibility tracking.
*   **[#113134](https://github.com/anthropics/claude-code/issues/113134)** (1 comment): Desktop Code tab safety rules block user-authorized Robinhood MCP orders, highlighting a regression in MCP permission handling.
*   **[#116372](https://github.com/anthropics/claude-code/issues/116372)** (1 comment): Agent SDK appends `[Image: source: ...]` meta blocks after cache breakpoints for prompts with images, potentially defeating prompt caching mechanisms.
*   **[#117966](https://github.com/anthropics/claude-code/issues/117966)** (2 comments): Repeated request for a setting to turn off dictation start/stop sounds in the desktop app, a long-standing UX refinement request.
*   **[#14027](https://github.com/anthropics/claude-code/issues/14027)** (18 comments): Feature request to exit Claude with a single `Ctrl+D`, improving CLI usability and aligning with competitor workflows.

### 4. Key PR Progress (Top 2)
*   **[#68423](https://github.com/anthropics/claude-code/pull/68423)**: `fix(scripts): don't auto-close assigned issues in sweep`. A stability fix ensuring that issues currently owned by a user are skipped during the stale-issue sweeping process, preventing accidental closure of active work.
*   **[#51395](https://github.com/anthropics/claude-code/pull/51395)**: Closed PR regarding Claude/arrowhead GPS logging archiving. (No detailed changes listed, but merged into the codebase).

### 5. Feature Request Trends
Analysis of the latest issue stream reveals a strong focus on **MCP (Model Context Protocol) Granular Control**. Users are repeatedly requesting per-session or per-project switches for built-in MCP servers (artifacts, terminal, browser) and skills listings, rather than global toggles. Additionally, there is consistent demand for **prompt cache visibility**—users want warnings before sending messages that will miss the cache, and better handling of image blocks that defeat caching. **Safety classifier tweaking** is also a major theme, with users requesting caps on firing frequency and the ability to dismiss false positives.

### 6. Developer Pain Points
*   **Safety Overreach**: The safety classifier system is currently generating high rates of false positives (e.g., disordered-eating content, pentest workflows), blocking legitimate development work without a clear way to dismiss or override the decisions.
*   **Model Quality Instability**: Users are reporting significant quality drops in the latest model versions (Opus 5.5, Fable 5.2) immediately following the December 10 update, creating uncertainty in long-running projects.
*   **Linux Desktop Input Conflicts**: The Alt/AltGr key handling on Linux desktops continues to conflict with standard IME (Input Method Editor) toggle keybindings and accidentally reveals hidden UI elements, degrading the daily driver experience for non-Windows/Mac users.
*   **Prompt Cache Evasion**: The appending of image metadata blocks after the cache control breakpoint effectively "defeats" the prompt cache for multimodal inputs, leading to unexpected token costs for developers using vision features.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

Here is the OpenAI Codex community digest for 2026-12-18.

### Today's Highlights
The Codex ecosystem saw significant activity around release 0.180.0-alpha.5 and a wave of new bug reports and feature requests concerning GPT-6.3 Astra capabilities. Users are grappling with usage quota limits post-Chat/Work merge, while the desktop app receives targeted improvements to session management and UI responsiveness.

### Releases
**rust-v0.180.0-alpha.5** was published, introducing the feature to hide sidebars via `Ctrl+X` then `o` for a focused conversation view, and Vim-style motions for transcript copying. Earlier alphas (0.180.0-alpha.4, -alpha.3) and 0.179.0-alpha.5.2 were also published recently. [View Releases](https://github.com/openai/codex/releases)

### Hot Issues (Top 10)
1.  **[#46182](https://github.com/openai/codex/issues/46182)** (36 comments): Desktop app lacks a Delete action for archived cloud tasks, only offering Unarchive. Users report this as a privacy concern for sensitive project data.
2.  **[#16669](https://github.com/openai/codex/issues/16669)** (24 comments): Request for adjustable chat content width in the App, as the body remains narrow even when sidebars are hidden, leaving significant empty space.
3.  **[#62938](https://github.com/openai/codex/issues/62938)** (22 comments): A heated discussion regarding the proposed merger of ChatGPT and Codex token limits in December, with Pro subscribers fearing capacity drops.
4.  **[#24610](https://github.com/openai/codex/issues/24610)** (20 comments): Calls for explicit deletion controls for archived cloud sessions, citing data retention and privacy risks.
5.  **[#68860](https://github.com/openai/codex/issues/68860)** (10 comments): GPT-6.3 Astra is listed as a model for native subagents, but launch is rejected with a "not supported for ChatGPT account" error.
6.  **[#67942](https://github.com/openai/codex/issues/67942)** (13 comments): Users report GPT-6.3 Astra consuming weekly limits at a rate consistent with GPT-6.2 (1.06x) rather than the documented 0.33x rate for Pro accounts.
7.  **[#63123](https://github.com/openai/codex/issues/63123)** (12 comments): Windows desktop app freezes for ~3 seconds after launch, a consistent hang reported across builds.
8.  **[#68496](https://github.com/openai/codex/issues/68496)** (4 comments): Pro users report that GPT-6.3 Astra's advertised 3x usage allowance regressed after the Chat/Work merge, dropping capacity sharply.
9.  **[#68882](https://github.com/openai/codex/issues/68882)** (2 comments): Account-specific "server_overloaded" errors occurring despite successful WebSocket handshakes on GPT-6.3 Astra and GPT-6.2 Astra.
10. **[#69036](https://github.com/openai/codex/issues/69036)** (1 comment): Cloud scheduling issue where users cannot switch a task to "New chat for every run" while preserving the saved environment.

### Key PR Progress (Top 10)
1.  **PR #69042**: Resolves token budget defaults from each turn's selected model, preventing context reset or summarization issues after model switches.
2.  **PR #69038**: Implements retry logic for rendezvous URL renewal on connection failures/outages to stabilize executor reconnect loops.
3.  **PR #69032**: Adds support for `harness_v1` for hosted history and notes, addressing schema pagination and content exposure in logs.
4.  **PR #69026**: Refreshes expired or rejected executor rendezvous URLs on reconnect to handle transient registry outages gracefully.
5.  **PR #69018**: Allows models to opt-in to history and notes tools in Code Mode, enabling cells to process notes without echoing full contents.
6.  **PR #69012**: Reports when `fs/createUniqueDirectory` fails before claiming a name, preventing duplicate directory creation during retries.
7.  **PR #69008**: Stages remote plugin bundles and receipts together before activation to prevent bundles from activating without proper ownership IDs.
8.  **PR #68999**: Retries cloud reads and initial `Attach` setup on malformed gRPC statuses to prevent connection pool replacement on error.
9.  **PR #68998**: Allows the app server to save generated images directly in the workspace directory via `tools.image_generation.storage = "workspace"`.
10. **PR #68989**: fixes a visual glitch in the TUI composer by showing a steady block cursor in Vim Normal mode instead of the Insert mode bar.

### Feature Request Trends
The community is heavily focused on **session management and data retention**. A recurring theme is the inability to permanently delete archived Codex cloud tasks or sessions (Issues #46182, #24610), with users arguing that archiving is not deletion and requesting trash/recycle bin functionality for privacy. Additionally, there is strong demand for **UI customization** (Issue #16669) and **model accessibility** (Issue #68860), specifically regarding the GPT-6.3 Astra model picker and subagent launch capabilities. The recent Chat/Work merge has sparked significant conversation about **usage quota fairness and transparency** (Issues #62938, #68496), with users seeking clearer distinctions between Chat and Codex allowances.

### Developer Pain Points
*   **Quota Ambiguity:** The merge of ChatGPT and Codex weekly allowances is causing confusion and perceived "capacity drops" for Pro users who rely heavily on Codex (Issues #62938, #68474, #68496).
*   **Model Discovery:** GPT-6.3 Astra is inconsistently available—listed in some menus but rejected during native subagent launch, or missing from the Windows desktop picker entirely (Issues #67357, #68860, #68496).
*   **Session Hygiene:** Users lack fine-grained control over archived cloud data, leading to concerns about sensitive project context persisting indefinitely without a delete option (Issues #46182, #24610).
*   **Cross-Platform Consistency:** Bugs are platform-specific but widespread, including Windows launch freezes (#63123), Android remote loading spinners (#47148), and macOS scroll position loss (#69033).

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest
**Generated:** 2026-12-18

---

## 1. Today's Highlights

The Gemini CLI ecosystem is active with the nightly build `v0.76.0-nightly.20261218.gd2cc59adf` and a maintenance release `v0.75.0-preview.1`. The most significant code change is the fix preventing silent hangs on MCP discovery errors (PR #30835), which resolves a 10-minute hang issue when MCP servers return malformed responses. Meanwhile, two patch releases (`v0.74.1` and `v0.75.0-preview.1`) were created to cherry-pick a fix related to tool output byte capping, indicating ongoing stability refinements ahead of the v0.76 cycle.

## 2. Releases

| Version | Type | Key Changes |
|---------|------|-------------|
| **v0.76.0-nightly.20261218.gd2cc59adf** | Nightly | Fixes MCP discovery timeout to fail fast on errors; enforces tool output byte cap on JSON-escaped UTF-8 length. |
| **v0.75.0-preview.1** | Preview | Cherry-picked patch for tool output byte cap enforcement from v0.75.0-preview.0. |
| **v0.74.1** | Patch | Cherry-picked patch for tool output byte cap enforcement. |

*Full changelog available at [v0.76.0 comparison](https://github.com/google-gemini/gemini-cli/compare/v0.75.0...v0.76.0-nightly.20261218.gd2cc59adf).*

## 3. Hot Issues (Top 10 by Community Impact)

1.  **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** Subagent recovery after `MAX_TURNS` reports `GOAL` success. **Why it matters:** Masks turn limit exhaustion, leading to misleading success states in long-running investigations.
2.  **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** Leverage model bash affinity via Zero-Dependency OS Sandboxing. **Why it matters:** Aims to unlock native model tool-use capabilities while maintaining security sandboxes.
3.  **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** AST-aware file reads, search, and mapping impact assessment. **Why it matters:** Tracks the move toward AST-based tooling for precise code navigation and reduced token usage.
4.  **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** Gemini does not use skills and sub-agents enough. **Why it matters:** Community feedback highlighting underutilization of the agent orchestration layer.
5.  **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** Model frequently creates tmp scripts in random spots. **Why it matters:** Creates workspace clutter and cleanup overhead after model-driven shell execution.
6.  **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)** Gemini CLI encounters 400 error with >128 tools. **Why it matters:** Hard limit on tool count impacts complex codebase workflows.
7.  **[#30919](https://github.com/google-gemini/gemini-cli/issues/30919)** `sessionRetention: maxCount` cleanup ignores `minRetention` floor. **Why it matters:** Bug in session management logic causing incorrect cleanup of recent sessions.
8.  **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** Agent should stop/discourage destructive behavior. **Why it matters:** Prevents accidental `git reset --force` or destructive operations during complex tasks.
9.  **[#30843](https://github.com/google-gemini/gemini-cli/issues/30843)** Show the publisher website in extension details. **Why it matters:** Small UX improvement for the VS Code extension marketplace listing.
10. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186)** `get-shit-done` output hook causes crash. **Why it matters:** Stability issue during the final stages of agent execution.

## 4. Key PR Progress (Top 10)

| PR | Title | Impact |
|----|-------|--------|
| **[#30920](https://github.com/google-gemini/gemini-cli/pull/30920)** | Fix CLI: honor `minRetention` floor in session cleanup | Fixes session management bug where `maxCount` deletion ignored the `minRetention` age floor. |
| **[#30917](https://github.com/google-gemini/gemini-cli/pull/30917)** | Fix sandbox: apply folder trust to project sandbox files | Aligns project sandbox config with workspace folder trust; refines launch defaults for Docker/Podman. |
| **[#30835](https://github.com/google-gemini/gemini-cli/pull/30835)** | Fix core: fail fast on MCP discovery error | **Critical fix:** Separates connect/discovery timeouts from tool execution, preventing 10-minute silent hangs on bad MCP responses. |
| **[#30914](https://github.com/google-gemini/gemini-cli/pull/30914)** | Fix CLI: load `~/.gemini/.env` in untrusted folders | Resolves login loops for users relying on `~/.gemini/.env` for auth in untrusted directories. |
| **[#30851](https://github.com/google-gemini/gemini-cli/pull/30851)** | Fix core: harden local subagent execution | Improves subagent execution resilience against chat compression and stream errors; adds structured feedback. |
| **[#30603](https://github.com/google-gemini/gemini-cli/pull/30603)** | Docs: document delegating to external CLI agent | Updates custom-commands docs for shell injection mechanics when delegating to terminal agents. |
| **[#30732](https://github.com/google-gemini/gemini-cli/pull/30732)** | Fix core: ensure leading newline before appending to JSONL session files | Prevents JSONL record concatenation errors when resuming session writes. |
| **[#30735](https://github.com/google-gemini/gemini-cli/pull/30735)** | Fix SDK: defer session resources and add close() | Optimizes resource management; sessions no longer register process-wide events when idle. |
| **[#30734](https://github.com/google-gemini/gemini-cli/pull/30734)** | Fix SDK: coalesce concurrent session initialization | Prevents duplicate auth/setup overhead when multiple callers trigger session init simultaneously. |
| **[#30909](https://github.com/google-gemini/gemini-cli/pull/30909)** | Fix CLI: handle registry ports when deriving sandbox container names | Fixes container name parsing for registries with explicit ports (e.g., `localhost:5000`). |

## 5. Feature Request Trends

The issue queue reveals a strong momentum toward **agent orchestration intelligence** and **workspace safety**.

*   **Subagent Autonomy & Discovery:** A recurring theme is improving when and how the CLI invokes sub-agents. Issues #21968, #22601, and #22598 focus on making sub-agents more visible, evaluable, and self-directed, rather than requiring explicit user prompting.
*   **AST-Aware Tooling:** There is significant interest in AST-aware file reads and searches (#22745, #22747). The community is assessing whether syntax-aware tools can reduce the "noise" and token overhead of current regex/grep-based file navigation.
*   **Destructive Action Guardrails:** Several issues (#22672, #21000, #18836) highlight a need for the model to be discouraged from `git reset --force`, aggressive file edits, or creating temp scripts in arbitrary locations without oversight.
*   **Session & State Management:** Refinements to session retention (#30919), sandbox trust dialogs (#30916), and env file loading (#30914) indicate a focus on persistent, multi-session workflows without context loss or auth friction.
*   **Browser & GUI Resilience:** Issues like #21983 (Wayland failures) and #22465 (Vite app prompt stuck) show ongoing work to make CLI agents robust across different OS environments and interactive contexts.

## 6. Developer Pain Points

*   **Silent Timeouts & Hang Scenarios:** The most critical pain point is the 10-minute silent hang on MCP discovery failures (#28355, addressed in #30835). Developers want hard failures and clear error messages rather than opaque delays.
*   **Tool Count & API Limits:** The 400+ tool error (#24246) and general API limit frustrations indicate that large codebases with many registered tools push against backend constraints, requiring smarter tool-scoping logic.
*   **Context Bloat from File Reads:** The "firehose" effect of large file reads is a consistent concern (#19561, #23571). Developers want "surgical" or AST-aware reads that fetch only the necessary code context.
*   **Subagent Trust & Configuration:** Issues surrounding folder trust dialogs missing symlinked skills (#30916) and `.env` loading in untrusted folders (#30914) create frictional overhead when switching between trusted and untrusted workspaces.
*   **Crash Near Completion:** The `get-shit-done` crash (#22186) and interactive prompt hangs (#22465) are frustrating because they often occur right as a task appears finished, resulting in lost progress and state.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

Here is the GitHub Copilot CLI community digest for 2026-12-18.

### Today's Highlights
The release of v1.0.129-5 focused on account management fixes and sandbox policy updates, ensuring that switching accounts no longer erroneously reflects previous sandbox settings. However, the update cycle was dominated by persistent stability and compatibility issues, notably an Intel Mac binary failure in v1.0.128 and a recurring Surge DNS Fake-IP rejection affecting `web_fetch`.

### Releases
*   **v1.0.129-5**: This release includes critical fixes for account switching, ensuring sandbox settings and `--no-sandbox` warnings now correctly reflect the active account. It also removes the eMudhra emSign Root CA - G1 root certificate from Copilot CLI's built-in Node.js trust store.
*   **v1.0.129-3**: A feature addition allowing users to save folder access for future sessions via `/add-dir <dir> --save` and view or revoke these permissions using `/list-dirs` and `/remove-dir`.

### Hot Issues (Top 10)
1.  **#5782: Intel Mac Binary Failure** – 3 comments – A critical bug where `copilot` fails to launch on Intel Macs due to a dyld thread-local variable error. This affects a significant portion of the user base still on older hardware.
2.  **#5774: Plugin Skills Frontmatter Regression** – 7 comments – Skills in Agent Plugins fail to load if `SKILL.md` uses VS Code-documented fields like `user-invocable`, breaking the new 1.0.128 plugin validation strictness.
3.  **#5753: Computer Use Headless Approval Loop** – 1 comment – Computer Use repeatedly prompts for SDK host approval when using `--headless` or `--server`, hindering automated workflows.
4.  **#5799: Resumed Chat MCP Identity Leak** – 1 comment – After reauthentication with a different account, resumed sessions incorrectly retain the previous MCP identity, causing cross-account data leaks.
5.  **#5798: TUI Code Span Padding** – 0 comments – The interactive TUI pads inline code spans with non-breaking spaces (U+00A0), making copied code difficult to paste into editors.
6.  **#5796: Syntax Highlighting in Approval Prompts** – 0 comments – Code in command approval prompts lacks syntax highlighting, making long mixed-language commands hard to review.
7.  **#5795: tgrep Daemon Index Build Failure** – 0 comments – In large repositories, `tgrep serve` endlessly retries `git ls-tree`, consuming ~5GB RAM and one CPU core without ever building an index.
8.  **#5794: Duplicate CA in Sandbox Bundle** – 0 comments – The sandbox CA bundle contains the credential-proxy CA twice when OS-trusted, causing macOS `git/curl` failures with "cert already in hash table" errors.
9.  **#5790: Token Usage Model ID Routing** – 1 comment – ACP clients cannot determine which model processed token usage events, seeing only `auto` instead of resolved model IDs.
10. **#5781: NFSv4 MCP Config Failure** – 1 comment – MCP configuration reads/writes fail on Linux NFSv4 due to `.mcp-writer.lock` being locked via `O_RDONLY` fd, blocking basic operations like `copilot mcp list`.

### Key PR Progress
*Currently, no pull requests were updated in the last 24 hours.*

### Feature Request Trends
*   **Headless Automation Stability**: A strong demand exists for stabilizing "headless" and "server" modes, specifically regarding Computer Use approval loops and MCP server detection (Issues #5753, #2107).
*   **TUI Usability**: Users are increasingly frustrated with the interactive Terminal User Interface, requesting syntax highlighting in prompts and the removal of non-breaking space padding during code copying (Issues #5796, #5798).
*   **Large Repository Tooling**: There is significant friction with tool discovery and indexing in large Git repos, specifically regarding `tgrep` daemon performance and `web_fetch` DNS resolution edge cases (Issues #5795, #5544).

### Developer Pain Points
*   **Cross-Platform Binary Compatibility**: The failure of v1.0.128 on Intel Macs (#5782) and the Surge DNS Fake-IP rejection on macOS (#5544) indicate ongoing challenges with diverse macOS environments and third-party network tools.
*   **OAuth and Authentication Silences**: Issues persist regarding MCP OAuth client registration (e.g., Figma rejecting "copilot-cli" as client_name #4906) and the dropping of Authorization headers post-initialize (#3015), leaving users confused about security states.
*   **Sandbox and Permission Friction**: Users report confusion when switching accounts regarding sandbox settings (#970) and repeated permission prompts for Computer Use (#5753), coupled with technical failures like duplicate CA bundles (#5794).

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

Here is the OpenCode community digest for 2026-12-18.

### Today's Highlights
The release cycle accelerated with the v2.6.3 and v2.6.1 patches following the major v2.6.0 "Rune" rewrite. Key fixes address a Windows startup deadlock, Linux segfaults, and performance regressions in the in-app browser, stabilizing the new native desktop foundation.

### Releases
*   **v2.6.3**: Focuses on stability and UI restoration. It returns the "Home" view to the Desktop sidebar/titlebar, relocates Settings, and restores v2.5.1 web tabs. It also fixes the Windows "Connect to a server" screen deadlock and resolves Linux segfaults related to GNOME schemas.
*   **v2.6.1**: A targeted upgrade fix restoring web UI tabs, the correct version display, and lazy-loading secondary Wasm chunks to improve startup performance.
*   **v2.6.0**: The major "Goodbye Electron" release, migrating the desktop to a native Rust/Rune foundation for up to 100× speed improvements and installers as small as 40MB.

### Hot Issues (10 Notable)
1.  **[#72625] Browser tunnel latency**: Requests relayed through the server tunnel add ~2.1s latency per request, making Vite dev-servers nearly unusable. Highlights the performance teething pains of the new Rune architecture.
2.  **[#72582] Installation failure on Windows**: Users report being unable to install v2.6.1, requiring a reinstall. Reflects the friction of the recent version transitions.
3.  **[#72247] Linux browser crash**: Browser fails when `$HOME` has a root-owned, group-writable parent directory. A critical blocker for devs on shared or institutional Linux systems.
4.  **[#72616] Windows "Connect" screen deadlock**: Users cannot exit the "Connect to a server" screen after entering it, persisting even after reinstall. A usability blocker for new installs.
5.  **[#72443] Stale session directory**: `session.get` reports stale `location.directory` after `session.move`, breaking directory-keyed plugin state. A subtle but impactful SDK bug.
6.  **[#72661] MCP custom headers not forwarded**: Custom headers configured in `opencode.json` are dropped during OAuth discovery/token refresh, breaking integrations with proxies like Cloudflare Access.
7.  **[#72639] Optional Overview Screen**: Request to make the tree-style session sidebar optional, as the new layout in v2.6 is disruptive for some workflows.
8.  **[#72142] iOS version lock**: Web UI requires iOS 27, locking out iOS 18 devices. Users express frustration at being forced to update their OS for a web UI change.
9.  **[#69592] Markdown bold with Chinese punctuation**: Bold rendering fails at Chinese punctuation boundaries, rendering literal `**`. A niche but persistent i18n rendering bug.
10. **[#57985] Git remote changes project ID**: Adding a git remote changes the project ID, hiding previous sessions. Causes session loss and identity confusion in managed repositories.

### Key PR Progress (10 Important)
1.  **[#72653] Accessibility scrims fix**: Hides shared popover/popup dismiss scrims from the accessibility tree, improving screen reader compatibility.
2.  **[#72648] IPv4/Dual-stack networking**: Prefers IPv4 on loopback, interleaves dual-stack connections, and reuses tunnel RPC sockets to address the browser latency issues in #72625.
3.  **[#72650] Linux browser socket fix**: Falls back to validated XDG_RUNTIME_DIR for the Linux browser socket, closing the crash reported in #72247.
4.  **[#72657] Remove per-string trimming**: Refactors the Core execute function to remove per-string trimming in favor of ToolOutput head-tail optimization.
5.  **[#72634] Stream preview encoding**: Optimizes how heavy session tabs save offline copies, reducing allocations from 13.48 MiB significantly.
6.  **[#72655] Virtual row memo budget**: Raises the native desktop VirtualList row memo budget from 512 KiB to 4 MiB to prevent list thrashing when switching tabs.
7.  **[#72659] Replace png/flate2 deps**: Migrates direct `png` and `flate2` dependencies to first-party `rune-codecs` and `rune-deflate`, reducing binary bloat and aligning with the Rune migration.
8.  **[#72644] Theme picker ARIA**: Exposes theme picker value, active state, and panel add-menu ARIA attributes for improved accessibility.
9.  **[#72638] Effective browser stamp**: Tightens code path invalidation and bounds plugin HTTP idle pools, reducing redundant redraws during file watcher bursts.
10. **[#72633] Menu/picker accessibility**: Exposes `has_popup` on menu and picker triggers and `expanded` state on session details for better navigation.

### Feature Request Trends
The community is heavily focused on **accessibility and configurability** in the v2.6 transition. There is a strong demand to make the new "Overview" sidebar optional (#72639) and to restore classic UI behaviors (like the Home view in v2.6.3). Performance tuning is also prevalent, with requests to optimize browser tunnel latency (#72625) and reduce memory usage via Rune codecs (#72659). Additionally, users are requesting finer-grained control over MCP integrations (#72661) and better cross-platform compatibility, specifically regarding Linux directory ownership (#72247) and iOS version requirements (#72142).

### Developer Pain Points
*   **Rune Migration Friction**: The shift from Electron to Rust/Rune (#72659, #72648) has introduced bugs like Linux segfaults (#55976, #71213) and Windows installation failures (#72582), alongside performance quirks like browser tunnel latency.
*   **Session Identity Management**: Users are frustrated by session ID and project ID instability. Adding a git remote changes the project ID (#57985), and `session.get` returns stale directories after moves (#72443), breaking plugin state.
*   **Cross-Platform Consistency**: Linux users face crashes related to GNOME schemas and directory permissions (#55976, #72247), while Windows users deal with deadlocks on the "Connect" screen (#72616). The iOS version lock (#72142) alienates a segment of the web UI user base.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

Here is the Pi community digest for 2026-12-18.

### 1. Today's Highlights
The Pi ecosystem has seen significant activity focused on developer ergonomics and model integration. The most pressing narrative is the struggle with provider-specific implementation quirks, particularly regarding Bedrock's image handling and OpenAI model schema normalization. Meanwhile, the UI layer has been refined with fixes for fullscreen scroll stability and TUI autocomplete behavior. A major trend this cycle is the push for "session-only" MCP server control and the normalization of provider error metadata, signaling a shift toward more robust, production-grade AI tooling.

### 2. Releases
No new versions were published in the last 24 hours.

### 3. Hot Issues (10 Notable)
*   **[#8643](https://github.com/earendil-works/pi/issues/8643)** (OPEN, 20 comments, 12 👍): **Bedrock image rejection.** OpenAI models on Bedrock reject images nested in `toolResult.content`. The community is awaiting a fix to hoist these into sibling user content blocks, mirroring existing `openai-completions.ts` logic.
*   **[#11071](https://github.com/earendil-works/pi/issues/11071)** (OPEN, 11 comments): **Structured provider failure metadata.** A request to preserve HTTP status and provider error codes through `AssistantMessage`, critical for mobile clients like Cherry Studio to implement proper retries.
*   **[#13304](https://github.com/earendil-works/pi/issues/13304)** (CLOSED, 2 comments): **Compaction summary bugs.** Files failed to read were incorrectly listed as "read" in compaction summaries, potentially causing the model to skip them on future turns.
*   **[#13303](https://github.com/earendil-works/pi/issues/13303)** (CLOSED, 2 comments): **OSC 8 link control.** Request for a setting to prevent Pi from auto-opening clicked links in fullscreen mode, leaving `openUrl` unset while respecting `terminal.hyperlinks`.
*   **[#13294](https://github.com/earendil-works/pi/issues/13294)** (CLOSED, 1 comment): **Google-Interactions stalled streams.** A bug where streams from `google-ai-ultra` hang indefinitely with no error until user abort, a significant reliability blocker for long sessions.
*   **[#13293](https://github.com/earendil-works/pi/issues/13293)** (CLOSED, 1 comment): **DeepSeek model lag.** DSH (DeepSeek) is not fetching the latest Go models due to an outdated `pi-ai` model list.
*   **[#13278](https://github.com/earendil-works/pi/issues/13278)** (CLOSED, 1 comment): **Semver security update.** Bump to 7.8.6 to patch a ReDoS vulnerability (GHSA-rfgr-cjwv-66j6) in range parsing.
*   **[#13271](https://github.com/earendil-works/pi/issues/13271)** (CLOSED, 2 comments): **Gitignore inconsistency.** The built-in `grep` tool ignores `.gitignore` outside git repos, while `find` honors it, causing mismatched file sets.
*   **[#13307](https://github.com/earendil-works/pi/issues/13307)** (CLOSED, 1 comment): **npm config inconsistency.** `pi update --extensions` reads different npm config than startup, causing package installation inconsistencies.
*   **[#13296](https://github.com/earendil-works/pi/issues/13296)** (CLOSED, 1 comment): **Session-only MCP control.** Request to enable/disable MCP servers for the current session only, persisting across reloads and forks without writing to global config.

### 4. Key PR Progress (10 Important)
*   **[#13302](https://github.com/earendil-works/pi/pull/13302)** (CLOSED): **TUI fuzzy model search fix.** Rankings model words followed by versions correctly (e.g., `opus55` now ranks Sonnet 5.5 before Opus 5.5).
*   **[#13299](https://github.com/earendil-works/pi/pull/13299)** (CLOSED): **Fullscreen scroll position fix.** Prevents the terminal from losing scroll position when width changes in fullscreen mode, resolving issue #13255.
*   **[#13300](https://github.com/earendil-works/pi/pull/13300)** (CLOSED): **Image result naming in coding-agent.** Images from `read` now name their source file, preventing model confusion when viewing multiple screenshots/charts.
*   **[#13298](https://github.com/earendil-works/pi/pull/13300)**: **File naming in read image results.** (Duplicate entry in summary, but related to #13300) names the file in coding-agent's `read` image results.
*   **[#13289](https://github.com/earendil-works/pi/pull/13289)** (CLOSED): **Returning Home layout.** The "returning Home" UI is now laid out as the first run left it, preserving tile positions across sessions.
*   **[#13283](https://github.com/earendil-works/pi/pull/13283)** (CLOSED): **Home first-run UI.** Home's first run is now a single screen, streamlining the onboarding flow by collapsing the previous two-tile layout.
*   **[#13281](https://github.com/earendil-works/pi/pull/13281)** (CLOSED): **Canvas live text.** Text being typed in the canvas is now visible to everyone in real-time as typed, rather than appearing only after landing.
*   **[#13280](https://github.com/earendil-works/pi/pull/13280)** (CLOSED): **Thing text retirement.** Keyed texts are now retired with their parent thing automatically, eliminating the need for kinds to manually track them.
*   **[#13274](https://github.com/earendil-works/pi/pull/13274)** (CLOSED): **Home onboarding flow.** A new Pi opens with a guided first run ("Build your Pi") instead of a setup-card launcher.
*   **[#13277](https://github.com/earendil-works/pi/pull/13277)** (CLOSED): **Dependency security.** Bump `semver` to 7.8.6 in `coding-agent` to patch a ReDoS vulnerability.

### 5. Feature Request Trends
The issue stream reveals a strong focus on **provider parity and error transparency**. There is a clear demand for normalizing OpenAI-compatible schemas (handling `required` on object types) and preserving granular failure metadata (status codes, retryability) across message types. Additionally, developers are pushing for **session-level control** over MCP servers and tool configurations, desiring toggles that persist through reloads without permanent global state changes. On the UI side, stability improvements for fullscreen mode and TUI interactions (autocomplete, scroll position) are high priority, indicating a maturation of the tool toward professional daily-driver status.

### 6. Developer Pain Points
*   **Provider-Specific Quirks:** Managing idiosyncrasies across Bedrock, Google AI Ultra, and OpenAI remains a significant friction point, with issues like nested image rejection and stalled streams causing session hangs.
*   **Context Management:** Compaction summaries incorrectly marking failed file reads as "read" breaks the model's internal state, leading to repeated skipped files.
*   **Configuration Drift:** Inconsistency between startup npm config and update commands creates confusion and broken installs regarding registry settings.
*   **Tool Discovery:** The mismatch between `grep` and `find` regarding `.gitignore` outside repositories forces developers to manage file discovery manually or rely on specific tool selection.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest
**Generated on:** 2026-12-18
**Repository:** [github.com/QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

---

## 1. Today's Highlights

The Qwen Code ecosystem updated its CLI to version **0.30.6**, bundling with SDK TypeScript v0.1.57. A significant UX improvement was landed in PR #20565, where interacting with the context-usage ring now toggles a pinned popover with "View details" and "View snapshot" actions, replacing the previous desktop-only hover preview. Additionally, the Settings → Context panel now displays `context.aut`, streamlining context management workflows.

## 2. Releases

**v0.30.6** (CLI) / **sdk-typescript-v0.1.57** (SDK)
*   **Changes:** Bundles CLI version 0.30.6. The SDK release notes indicate this version is built from source on the same branch/reference as the CLI, ensuring parity between the runtime and the SDK types.
*   **Link:** [v0.30.6 Release](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.6)

## 3. Hot Issues (Top 10)

| Issue | Why It Matters | Community Reaction |
| :--- | :--- | :--- |
| **[#20732](https://github.com/QwenLM/qwen-code/issues/20732)** Main CI failed: Qwen Code CI — no test identified | A CI pipeline failure reported on 2026-12-15. The bot notes this is "Provisional," suggesting the main branch advanced past this head during report preparation, and the newer push run may have already resolved the failure. | 60 comments; high activity indicating active CI monitoring, though the bot suggests it may be stale if the newer run passes. |
| **[#20962](https://github.com/QwenLM/qwen-code/issues/20962)** proposal(managed-agent): load-test per-Turn Session locks and narrow the remaining root and tenant locks | Proposes a measurement-first load test for the Managed Agent Server's per-Turn Session locks under high concurrency. Critical for scaling the product to many concurrent users. | 14 comments; community interest in performance scalability and root-cause analysis of lock contention. |
| **[#21162](https://github.com/QwenLM/qwen-code/issues/21162)** Main CI failed: Desktop Checks — Desktop Checks > … > Run desktop release tests | Failed desktop release tests on commit `d7a948ece421`. Indicates potential regression in the desktop build pipeline or test environment. | 1 comment; low immediate discussion but important for desktop users. |
| **[#15580](https://github.com/QwenLM/qwen-code/issues/15580)** Main CI failed: E2E Tests — interactive/protocol-tags-interactive.test.ts | Another "Provisional" CI failure related to E2E tests and protocol tags leaking across SSE disconnects. | 6 comments; pattern of "Provisional" failures suggests intermittent CI instability. |
| **[#15251](https://github.com/QwenLM/qwen-code/issues/15251)** Fleet Shepherd Dashboard | Auto-maintained dashboard for fleet management. Acts as a health indicator for the project's maintenance lifecycle. | 0 comments; purely administrative, but signifies active project governance. |
| **[#20253](https://github.com/QwenLM/qwen-code/issues/20253)** fix(managed-agent): retry the first external Workspace lease | Adds a Public API action for Workspace operators to recheck an existing shared external Workspace Worker before its first lease. Improves reliability of external workspace connections. | 0 comments; practical fix for workspace connection stability. |
| **[#20963](https://github.com/QwenLM/qwen-code/issues/20963)** feat(serve,web-shell): surface ACP quarantine, shard mounts, and multi-workspace diagnostics | Introduces diagnostics for ACP quarantine and shard mounts, allowing the daemon status view to target registered workspaces beyond the primary one. | 0 comments; essential for multi-workspace stability and debugging. |
| **[#21140](https://github.com/QwenLM/qwen-code/issues/21140)** feat(serve): persist and restore follow-up suggestions across session loads | Proposes persisting follow-up suggestions so they survive switching away and cold-loading a session. Enhances UX continuity. | 0 comments; highly requested UX feature for long-running sessions. |
| **[#20955](https://github.com/QwenLM/qwen-code/issues/20955)** [status/in-review, scope/web-shell] feat(web-shell): add draft-only prompt links with hidden-character sanitization | Adds safe, draft-only prompt links that can prefill prompts into new or existing chats without auto-sending. Prevents accidental prompt injection. | 0 comments; security-conscious feature for link sharing. |
| **[#21104](https://github.com/QwenLM/qwen-code/issues/21104)** feat(ci): add diff-scoped production folder-shape guardrail | Proposes a guardrail to check folder shapes against a production baseline during CI diffs. Prevents unintended file changes from reaching production. | 0 comments; important CI safety net for repository hygiene. |

## 4. Key PR Progress (Top 20)

| PR | Title | Description |
| :--- | :--- | :--- |
| **[#21099](https://github.com/QwenLM/qwen-code/pull/21099)** perf(serve,web-shell): fold initial displayName into POST /session and unblock first prompt | Performance optimization folding `displayName` into the session creation API to reduce latency for the first model prompt. | 0 comments |
| **[#21076](https://github.com/QwenLM/qwen-code/pull/21076)** [large-test-approved] feat(web-shell): improve worktree management for multi-workspace daemons | Improves worktree management for daemons running across multiple workspaces, featuring real-environment screenshots. | 0 comments |
| **[#21073](https://github.com/QwenLM/qwen-code/pull/21073)** [large-test-approved] feat(web-shell,serve,core,sdk): add maintainer PR decision console | Allows maintainers to judge and act on any repository PR without leaving Web Shell, featuring a dedicated console UI. | 0 comments |
| **[#21212](https://github.com/QwenLM/qwen-code/pull/21212)** fix(web-shell): close residual raw-px guard and vw floor findings | Fixes residual a11y (accessibility) findings regarding raw pixel guards and viewport units (vw) in the Web Shell. | 0 comments |
| **[#21207](https://github.com/QwenLM/qwen-code/pull/21207)** feat(sdk,web-shell): surface ACP tree memory pressure, perf snapshot, and workspace runtime stop | Surfaces process-tree memory pressure, performance snapshots, and workspace runtime stop controls in the Web Shell Status dashboard. | 0 comments |
| **[#21025](https://github.com/QwenLM/qwen-code/pull/21025)** feat(web-shell): add conversation turn bookmarks | Adds single-session conversation turn bookmarks to Web Shell using a micro-dot visual design and daemon-side persistence. | 0 comments |
| **[#20963](https://github.com/QwenLM/qwen-code/pull/20963)** feat(serve,web-shell): surface ACP quarantine, shard mounts, and multi-workspace diagnostics | Adds read-only daemon sharding and quarantine diagnostics to Web Shell, targeting registered workspaces. | 0 comments |
| **[#21210](https://github.com/QwenLM/qwen-code/pull/21210)** test(cli): isolate retry and Mem0 request checks from follow-up suggestions | Disables follow-up suggestions in interactive protocol retry and Mem0 write tests to isolate request counts and payloads. | 0 comments |
| **[#21198](https://github.com/QwenLM/qwen-code/pull/21198)** fix(web-shell): highlight active model row and re-reveal after short-viewport resize | Fixes model row highlighting and re-reveal behavior when resizing to short viewports. Improves mobile/horizontal UI consistency. | 0 comments |
| **[#21188](https://github.com/QwenLM/qwen-code/pull/21188)** feat(web-shell): add collapsible 4-stage progress strip for active and completed Watch and Fix rounds | Adds a compact, expandable 4-stage progress strip (`Sync -> Fix -> Push -> Watch`) for Watch and Fix rounds in the conversation stream. | 0 comments |
| **[#20718](https://github.com/QwenLM/qwen-code/pull/20718)** feat(web-shell): show session model history and switch back without changing defaults | Shows the last main-model transition above the composer, with options to expand for recent bindings or switch models temporarily. | 0 comments |
| **[#21189](https://github.com/QwenLM/qwen-code/pull/21189)** feat(serve): actionable remote-connection failure diagnostics | Adds screen-copyable diagnostics for remote-connection failures, improving troubleshooting for connectivity issues. | 0 comments |
| **[#20955](https://github.com/QwenLM/qwen-code/pull/20955)** [status/in-review, scope/web-shell] feat(web-shell): add draft-only prompt links with hidden-character sanitization | (Duplicate of issue #20955) Adds safe, draft-only prompt links with character sanitization. | 0 comments |
| **[#21140](https://github.com/QwenLM/qwen-code/pull/21140)** feat(serve): persist and restore follow-up suggestions across session loads | (Duplicate of issue #21140) Persists follow-up suggestions across session loads. | 0 comments |
| **[#21187](https://github.com/QwenLM/qwen-code/pull/21187)** feat(autofix-pr): filter collaborator bot placeholders, remove cross-round friction, and streamline round orchestration | Streamlines Watch and Fix execution, filtering bot placeholders and reducing self-inflicted errors in automated PR rounds. | 0 comments |
| **[#21172](https://github.com/QwenLM/qwen-code/pull/21172)** fix(core): tell the model that empty old_string creates a file | Updates the `edit` tool description to explicitly state that an empty `old_string` creates a new file if the file does not exist. | 0 comments |
| **[#21029](https://github.com/QwenLM/qwen-code/pull/21029)** refactor(web-shell): split SettingsMessage into focused settings modules | Refactors the `SettingsMessage` component into modular settings sub-components for cleaner UI architecture. | 0 comments |

## 5. Feature Request Trends

Analysis of the latest issues reveals a strong momentum around **Managed Agent scalability** and **Web Shell UX continuity**.

*   **Session Stability & Diagnostics:** There is a clear focus on reliability in multi-user environments. Issues #20962 (load-testing per-Turn locks) and #20963 (ACP quarantine/shard diagnostics) highlight the need for robust session management and debugging tools as the system scales.
*   **Persistent UX State:** Users are actively seeking state preservation across session boundaries. Issue #21140 (persist follow-up suggestions) and #20955 (draft-only prompt links) indicate a demand for "picking up where I left off" without losing context or accidentally sending drafts.
*   **Workspace Orchestration:** The feature set is expanding to support complex deployment patterns. PRs like #21076 (worktree management) and #20253 (workspace lease retry) show a trend toward supporting "power user" workflows involving multiple repositories and external workers.
*   **CI & Developer Experience:** A recurring theme is the stabilization of the CI pipeline. Multiple "Provisional" failures (#20732, #15580) and the folder-shape guardrail (#21104) suggest the project is investing in developer tooling to prevent regressions as the codebase grows.

## 6. Developer Pain Points

*   **Intermittent CI Failures:** The prevalence of "Provisional" CI failures (#20732, #15580) indicates a fragile CI pipeline where the state of the repository changes rapidly during report generation. Developers likely experience friction when merging, as pipeline status can become outdated almost immediately.
*   **Concurrency & Locking in Managed Agent:** The proposal for load-testing per-Turn Session locks (#20962) suggests that current concurrency models are hitting limits. Developers building high-load applications may face unexplained latency or lock contention errors in the Managed Agent Server.
*   **Context & State Management:** The transition from hover previews to toggable popovers (#20565) and the request for draft-only prompt links (#20955) point to a pain point in managing complex context and preventing accidental actions (like sending a draft prompt) in a high-interaction UI like Web Shell.
*   **Desktop Build Stability:** The recent failure in Desktop Checks (#21162) highlights a pain point for users on non-mobile platforms, where release candidates may break desktop-specific workflows or UI renderings.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

### DeepSeek TUI Community Digest
**Generated on:** 2026-12-18  
**Source:** github.com/Hmbown/DeepSeek-TUI

---

### 1. Today's Highlights
The community saw significant activity today, primarily driven by a critical Windows environment variable issue and the addition of new AI provider integrations. A bug affecting skill persistence under directory junctions has been identified, while support for Hopscotch and airub expands the tool's compatibility with diverse LLM ecosystems. Simultaneously, the development team shipped several UI and workflow improvements, including cloud handoffs and transcript wrapping.

### 2. Releases
No new versions were published in the last 24 hours.

### 3. Hot Issues (Top 10)
*   **#7818: Windows Skills Demotion Bug** 🐛: A critical issue where skills stored under a junctioned `%USERPROFILE%\.codewhale` directory are silently demoted to "explicit-only" on Windows, making them unreadable despite being discovered. This impacts users relocating their codewhale data to other drives. ([Link](https://github.com/codewhale-hq/Codewhale/issues/7818))
*   **#7816: Security Sweep 2026-12-17** 🔒: An automated security scan flagged unreadable CodeQL alerts due to missing `GITHUB_CODEWHALE_SECURITY_PAT` environment variables, resulting in HTTP 403 errors. Highlights the importance of configured security tokens for automated scanning. ([Link](https://github.com/codewhale-hq/Codewhale/issues/7816))
*   **#7819: CLI Cloud Workspace Handoffs** 🔄: New feature request to give CLI users the same Codewhale Cloud handoff flow as Desktop, including `codewhale account handoff` commands for environment discovery, status, and resume. ([Link](https://github.com/codewhale-hq/Codewhale/pull/7819))
*   **#7820: TUI Activity Row Wrapping** 📝: Fix to wrap activity rows (tool-failure headers and agent summaries) instead of clipping them with `...`, ensuring readability on narrow terminals. ([Link](https://github.com/codewhale-hq/Codewhale/pull/7820))
*   **#7817: Hopscotch Provider Docs** 📄: Documentation update adding Hopscotch as a hosted OpenAI-compatible route (500+ models via one API key) to `docs/PROVIDERS.md`. ([Link](https://github.com/codewhale-hq/Codewhale/pull/7817))
*   **#7760: Nodecode Provider Addition** 🆕: Closed PR adding Nodecode (`nodecode`, `nodecode-ai`) as a bundled OpenAI-compatible provider descriptor with default model `nodecode-cyber-v1`. ([Link](https://github.com/codewhale-hq/Codewhale/pull/7760))
*   **#7743: Inference.net Provider Addition** 🆕: Closed PR adding `inference-net` as a built-in OpenAI-compatible provider descriptor (`https://api.inference.net/v1`). ([Link](https://github.com/codewhale-hq/Codewhale/pull/7743))
*   **#7771: airub Provider Documentation** 🌏: Open PR adding `airub` as a named OpenAI-compatible route in the "Custom DeepSeek-Compatible Endpoints" section of documentation. ([Link](https://github.com/codewhale-hq/Codewhale/pull/7771))
*   **#7676: SpecStream Web Search** 🔍: Open PR adding SpecStream as an opt-in `[search]` backend for the Web tool, following the established SearchApi and Serply backend structure. ([Link](https://github.com/codewhale-hq/Codewhale/pull/7676))
*   **#7761: Cysuo Provider Addition** 🌏: Closed PR adding Cysuo (Baidu AI Cloud marketplace) as a bundled provider, offering access to text models via a Guangzhou endpoint. ([Link](https://github.com/codewhale-hq/Codewhale/pull/7761))

### 4. Key PR Progress (Top 10)
*   **#7819: feat(account): add CLI cloud workspace handoffs** [Open]: Implements `codewhale account handoff` (alias `cloud handoff`) in `crates/account-cli/src/handoff.rs`, enabling environment discovery, quote, start, status, logs/follow, and resume for CLI users mirroring the Desktop experience.
*   **#7820: fix(tui): wrap activity rows instead of clipping them** [Open]: Fixes transcript readability by wrapping rows instead of clipping with `...`, with continuation rows repeating the rail indent for narrow terminal support.
*   **#7531: [enhancement] feat(engine): local multi-whale runtime and Whale cards** [Open]: Introduces a multi-whale Runtime API serving `/v1/whales`, `/v1/whales/{id}`, and `/v1/whales/{id}/recycle`, allowing local specialist whales in `~/.codewhale/whales/<id>` and unblocking main's credit and blocking-call checks. Updated today (2026-12-18).
*   **#7817: docs(providers): add Hopscotch as a hosted OpenAI-compatible route** [Open]: Adds Hopscotch subsection to `docs/PROVIDERS.md` and Simplified Chinese translation, describing it as a Canadian router with 500+ models via one API key.
*   **#7760: [CLOSED] [area:localization, lang:zh] feat(providers): add Nodecode as a bundled descriptor row** [Closed]: Successfully merged addition of Nodecode provider with default model `nodecode-cyber-v1` and API key `NODECODE_API_KEY`.
*   **#7743: [area:localization, lang:zh] feat(providers): add Inference.net bundled descriptor** [Closed]: Merged addition of `inference-net` provider descriptor with base URL `https://api.inference.net/v1`.
*   **#7771: [area:localization, lang:zh] docs(providers): add airub as a named OpenAI-compatible route** [Open]: Adds `airub` subsection at the end of "Custom DeepSeek-Compatible Endpoints" in `docs/PROVIDERS.md` with Chinese translation.
*   **#7676: [area:localization, lang:zh] feat(web): add SpecStream as a web search provider** [Open]: Adds SpecStream as an opt-in `[search]` backend for the Web tool, following previous Serply and SearchApi integrations.
*   **#7761: [CLOSED] [area:localization, lang:zh] feat(providers): add Cysuo as a bundled provider** [Closed]: Merged addition of Cysuo provider from Baidu AI Cloud Guangzhou endpoint.

### 5. Feature Request Trends
The most prominent trend this period is **Provider Ecosystem Expansion**. There is a sustained effort to integrate diverse LLM providers beyond the defaults, with recent additions including Hopscotch, airub, Nodecode, Inference.net, and Cysuo. This suggests a community demand for vendor-agnostic access to a wide range of models via unified API interfaces. Additionally, **Windows Environment Management** remains a pain point, specifically regarding the stability of skills and configuration when using directory junctions and relocated user profiles.

### 6. Developer Pain Points
*   **Windows Junction Instability:** Issue #7818 highlights a fragile interaction between Windows directory junctions and the skill persistence layer, where skills become "silently demoted" and effectively locked, causing data loss or access issues for users moving `.codewhale` to other drives.
*   **Credential Configuration for Automation:** Issue #7816 reveals that automated security tooling (CodeQL) fails silently when the required `GITHUB_CODEWHALE_SECURITY_PAT` environment variable is absent, defaulting to credentials that result in 403 errors. This underscores a need for better default credential handling or clearer error messaging for CI/CD integrations.
*   **CLI Parity with Desktop:** The volume of PRs focused on bringing Desktop features (like cloud handoffs in #7819) to the CLI indicates a persistent user demand for feature parity, ensuring that power users relying on terminal interfaces are not disadvantaged.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*