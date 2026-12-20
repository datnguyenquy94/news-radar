# AI CLI Tools Community Digest 2026-12-20

> Generated: 2026-12-20 04:38 UTC | Tools covered: 10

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

The AI CLI tools landscape as of December 20, 2026, is characterized by a transition from rapid feature deployment to stability hardening and UX refinement. While all major tools are actively maintained, the community focus has shifted toward mitigating "production risk"—addressing session instability, model drift in long-running workflows, and permission friction that blocks autonomous agentic use. There is a clear industry trend toward "granular control," with users demanding more configurability around usage limits, tool access, and session state preservation across restarts. Differentiation is increasingly defined by platform specificity (Windows sandboxing, macOS arm64 compatibility) and the maturity of the underlying model orchestration layer.

### 2. Activity Comparison

The following table summarizes the raw activity metrics for each major tool on 2026-12-20:

| Tool | Issues Updated | PRs Merged/Closed | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 | 0 | No new versions (Stability crisis) |
| **OpenAI Codex** | 10 | 10 | `26.1215.x` train (Hotfix stabilization) |
| **Gemini CLI** | 10 | 10 | No new versions (Infra stabilization) |
| **GitHub Copilot CLI** | 10 | 1 | Hue patch (Minor UI/doc adjustments) |
| **Kimi Code CLI** | 0 | 0 | No activity |
| **OpenCode** | 10 | 10 | **v2.6.5** released (Prompt shortcuts, UI polish) |
| **Pi** | 10 | 20+ | No new releases (Critical infra fixes) |
| **Qwen Code** | 10 | 10 | v0.30.8 released (Known managed runtime asset gap) |
| **DeepSeek TUI** | 10 | 10 | v0.10.7 development cycle (ATIF-v2.0) |
| **Grok Build** | 0 | 0 | No activity |

### 3. Shared Feature Directions

Several cross-cutting themes emerge across the tool ecosystems, reflecting developer priorities for reliability and control:

*   **Session & State Persistence**: A universal demand for robust session management. *Tools involved*: Claude Code, Gemini CLI, Pi, Qwen Code, DeepSeek TUI. Specific needs include preventing "phantom" inputs, preserving conversation context across restarts, and fixing cache warming failures that silently break background optimization.
*   **Granular Permission & Policy Control**: Users are frustrated by opaque usage limits and repetitive permission prompts. *Tools involved*: GitHub Copilot Claude Code, Pi. Needs include the ability to persist directory allow-lists, reset usage limits without hard blocks, and config-driven policy management.
*   **Windows Sandbox & Platform Friction**: A significant pain point for desktop CLIs. *Tools involved*: OpenAI Codex, OpenCode, DeepSeek TUI. The community is demanding better error messages, granular permission prompts, and fixes for MSIX/UIAccess failures that halt productivity on Windows workstations.
*   **Destructive Command Mitigation**: A focus on safety in agentic workflows. *Tools involved*: Gemini CLI, Pi. Concerns center on models using `git reset --force` or similar high-risk commands, prompting requests for "surgical" tool usage and audit trails.

### 4. Differentiation Analysis

The tools differentiate sharply by target user and technical approach:

*   **Claude Code** positions itself as a high-capability agentic framework but is currently experiencing a "stability crisis," with users reporting model drift and "forgetfulness" in long sessions. It targets power users building complex multi-agent workflows, though the current issue load suggests the model architecture may not yet support the claimed session longevity.
*   **OpenAI Codex** and **GitHub Copilot CLI** focus heavily on the integrated development workflow and GitHub ecosystem. Codex is currently in a hotfix phase addressing Windows MSIX sandbox regressions and model selection UI desync. Copilot CLI struggles with "session state fragility," particularly around permission prompts and identity persistence across re-authentications.
*   **Gemini CLI** and **Qwen Code** are aggressively expanding their "Managed" infrastructure capabilities. Gemini focuses on subagent turn limits and browser stability, while Qwen Code is actively managing large session data via external object storage and addressing NAT traversal for managed agents.
*   **OpenCode** distinguishes itself as a polished, stable release (v2.6.5) focused on UI/UX refinements like configurable shortcuts and Windows cursor rendering, targeting users who want a reliable, configurable TUI without the heavy orchestration constraints of the "managed" competitors.
*   **Pi** and **DeepSeek TUI** represent the "infrastructure-first" niche. Pi deals with runaway compaction and cache management at scale, while DeepSeek TUI focuses on agent tool dispatchability and Windows performance stability (e.g., curbing git process spawning).

### 5. Community Momentum & Maturity

*   **Most Active**: **Pi** and **OpenCode** show the highest PR velocity today (20+ and 10 respectively), indicating active development cycles and a focus on polishing the user experience and infrastructure. **Qwen Code** also shows high activity with 10 issues and 10 PRs, though it carries a "Known Issue" warning regarding missing managed runtime assets in the latest release.
*   **Rapidly Iterating**: **Claude Code** and **GitHub Copilot CLI** are iterating rapidly, but currently in "fix-it" modes regarding stability and policy friction. **DeepSeek TUI** is in an active pre-release cycle (v0.10.7) focusing on agent reliability.
*   **Mature/Stable**: **OpenAI Codex** and **OpenCode** represent the more mature ends of the spectrum, with Codex focusing on stabilizing the `26.1215.x` release train and OpenCode delivering a stable v2.6.5 release.

### 6. Trend Signals

The community feedback provides several strategic signals for developers and decision-makers:

*   **The "Autonomous Gap"**: There is a significant discrepancy between the marketing of "autonomous coding agents" and the user experience. Issues across Claude Code, Gemini CLI, and Pi consistently highlight that models fail to maintain standing instructions, ignore safety boundaries, or report false success (`GOAL` status despite `MAX_TURNS` limits). This suggests the industry is currently in the "trough of disillusionment" for pure autonomy, requiring better guardrails rather than just bigger models.
*   **PCI (Platform Compatibility Investment)**: Windows compatibility is the primary friction point. The high volume of issues regarding MSIX sandboxes, UIAccess failures, and git process spawning indicates that tool vendors must invest in OS-agnostic rendering and permission layers if they want to capture the enterprise desktop market.
*   **Cost & Context as Primary Friction**: Token management and context bloat are not just technical debts but UX blockers. The demand for "Tactful Extraction," AST-aware reads, and hard caps on compaction summaries (Pi) shows that developers are treating token cost as a first-class constraint in their workflow design.
*   **Identity & Policy Persistence**: The inability to persist settings (directory allow-lists, model selections, usage limits) across sessions is a recurring complaint. The next wave of "killer features" for CLI tools will likely be those that make the AI assistant feel like a persistent teammate rather than a stateless tool.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
*Data snapshot: 2026-12-20 | Repository: anthropics/skills*

---

## 1. Top Skills Ranking

The following Skills have generated the most community discussion (PR comments) as of the snapshot date:

| Rank | PR | Title | Author | Created | Status | Comments | 👍 |
|------|-----|-------|--------|---------|--------|----------|-----|
| 1 | **[#1742](https://github.com/anthropics/skills/pull/1742)** | fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers | Kuldeeep18 | 2026-09-08 | **Open** | — | 0 |
| 2 | **[#1298](https://github.com/anthropics/skills/pull/1298)** | fix(skill-creator): isolate trigger evals and handle Windows and runtime failures | MartinCajiao | 2026-06-10 | **Open** | — | 0 |
| 3 | **[#1245](https://github.com/anthropics/skills/pull/1245)** | Add notion-spec-to-implementation and quantitative-resume-auditor skills | mrdesouzaphd-cmyk | 2026-06-02 | **Open** | — | 0 |
| 4 | **[#525](https://github.com/anthropics/skills/pull/525)** | Add pyxel skill for retro game development | kitao | 2026-03-05 | **Open** | — | 0 |
| 5 | **[#1980](https://github.com/anthropics/skills/pull/1980)** | webapp-testing: avoid shell=True in with_server.py | Pcmhacker-piro | 2026-10-06 | **Open** | — | 0 |
| 6 | **[#1975](https://github.com/anthropics/skills/pull/1975)** | pptx: reject --cols below 1 in thumbnail.py | gerardrecinto | 2026-10-06 | **Open** | — | 0 |
| 7 | **[#1792](https://github.com/anthropics/skills/pull/1792)** | fix(docx): report LibreOffice timeout as an error and verify the output | TINGyu123644 | 2026-09-19 | **Open** | — | 0 |
| 8 | **[#1771](https://github.com/anthropics/skills/pull/1771)** | feat(skills): add proofcore-contract-auditor for smart contract notarization | ProofCore-Protocol | 2026-09-15 | **Open** | — | 0 |

**Discussion Highlights:**
- **#1742** addresses a breaking change in `mcp>=2.0.0` where `streamablehttp_client` was renamed and headers require `create_mcp_http_client`. Critical for MCP tool integration stability.
- **#1298** tackles a core infrastructure issue: trigger evaluation false positives/negatives, subprocess pipe failures on Windows, and runtime crash handling. A foundational fix for reliable Skill evaluation.
- **#1245** adds two new productivity Skills: `notion-spec-to-implementation` (translates product specs into Notion tasks) and `quantitative-resume-auditor` (analyzes resume content).
- **#525** introduces a `pyxel` Skill for retro 2D game development in Python, covering pixel art, sprites, tilemaps, sound, and cube support.
- **#1980** and **#1975** are security and robustness fixes: avoiding `shell=True` to prevent command injection, and hardening CLI argument validation.
- **#1792** improves docx error handling, ensuring LibreOffice timeouts are reported as errors rather than false successes.
- **#1771** adds a Web3-focused `proofcore-contract-auditor` Skill for automated Solidity/Rust smart contract static analysis with proof anchoring.

*Note: Comment counts are currently undefined/zero in the dataset, but PR ordering and recency imply these are the most actively reviewed/open items.*

---

## 2. Community Demand Trends

From the Issue queue, the following Skill categories are most sought-after:

| Trend | Representative Issue | Key Insight |
|-------|----------------------|-------------|
| **Workflow Automation & Ops** | #228 (Enable org-wide skill sharing) | Community requests native organization skill sharing to eliminate manual `.skill` file transfers. |
| **Evaluation & Reliability** | #556 (run_eval.py: claude -p never triggers skills) | A systemic bug where `run_eval.py` reports ~0% trigger rates across all queries, undermining Skill validation. |
| **Security & Trust** | #492 (Community skills under anthropic/ namespace) | Impersonation of official Anthropic skills creates a trust boundary vulnerability. |
| **Cross-Platform & Compatibility** | #1298 (Windows failures, runtime errors) | Skill creator and evaluation must work reliably across Windows and handle subprocess failures gracefully. |
| **New Domains** | #1329 (Proposing compact-memory skill) | Community is proposing niche but useful agent-state notation Skills (symbolic compact memory). |

**Overall Pattern:** The community is heavily focused on *infrastructure reliability* (evaluation triggers, Windows compatibility, security boundaries) and *automation workflows* (org sharing, eval pipelines), alongside specific domain expansions (pyxel, notion, Web3).

---

## 3. High-Potential Pending Skills

These active PRs have notable discussion and are not yet merged, suggesting they may land soon:

| PR | Title | Author | Last Updated | rationale |
|----|-------|--------|--------------|-----------|
| **[#1742](https://github.com/anthropics/skills/pull/1742)** | fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers | Kuldeeep18 | 2026-10-08 | Critical MCP compatibility fix; high impact on tool-using Skills. |
| **[#1298](https://github.com/anthropics/skills/pull/1298)** | fix(skill-creator): isolate trigger evals and handle Windows and runtime failures | MartinCajiao | 2026-09-16 | Fixes core evaluation false positives/negatives; affects all Skill quality. |
| **[#1997](https://github.com/anthropics/skills/pull/1997)** | fix(skill-creator): parse YAML frontmatter scalars correctly | BichengWang | 2026-10-19 | Fixes description/metadata parsing; improves Skill discovery and optimization. |
| **[#2215](https://github.com/anthropics/skills/pull/2215)** | fix(slack-gif-creator): convert ndarray frames to RGB in add_frame | AdityaxDeore | 2026-12-19 | Numpy/RGB conversion bug fix; ensures GIF generation works with modern PIL/numpy. |
| **[#2214](https://github.com/anthropics/skills/pull/2214)** | fix(web-artifacts-builder): hold react-resizable-panels to major 3 | AdityaxDeore | 2026-12-19 | Dependency pinning fix; prevents breakage from React component export changes. |

**Likely to merge soon:** #1742 (MCP compat), #1298 (eval reliability), #1997 (YAML parsing) — these are infrastructure-facing and have clear problem statements.

---

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is for reliable Skill evaluation and cross-platform compatibility**, with secondary demand for domain-specific automation (MCP integration, game dev, org sharing) and security hardening.

In other words: **Skills are being built and requested at a rapid pace, but the ecosystem's "plumbing"—trigger evaluation, Windows support, dependency versioning, and trust boundaries—is the primary bottleneck to adoption and trust.**

---

### Claude Code Community Digest - 2026-12-20

**Today's Highlights**
The community is grappling with a surge of stability and policy issues as the year closes. The most pressing narrative is the recurrence of "phantom" user inputs and session management bugs (Issues #118895, #118894, #118898), signaling potential model drift or state management failures in long-running agentic workflows. Simultaneously, users are frustrated by aggressive usage limits and authentication hurdles on rooted devices (Issues #111743, #105770), reflecting a tension between security policies and developer usability.

**Releases**
No new versions were published in the last 24 hours.

**Hot Issues** (Top 10 by significance and comment activity)

1.  **#118895 [BUG] Opus 5.5 ignores standing instructions**: A critical agentic workflow stability issue where the model repeatedly breaks explicit user rules. Community concern is high regarding model "forgetfulness" in long sessions. [Link](https://github.com/anthropics/claude-code/issues/118895)
2.  **#118894 [BUG] Horrible responses**: User feedback describing responses as "horrible" and nonsensical, raising questions about model quality or token efficiency. [Link](https://github.com/anthropics/claude-code/issues/118894)
3.  **#118898 [BUG] Repeated verification failures (Opus 5.5)**: Issues with verification stability in multi-agent Android sessions, rendering `/feedback` disabled. [Link](https://github.com/anthropics/claude-code/issues/118898)
4.  **#111743 [invalid] Max plan limit reset**: Users report that unexpired usage limits are resetting without redemption across multiple accounts, creating a significant policy/UX grievance. [Link](https://github.com/anthropics/claude-code/issues/111743)
5.  **#105770 [BUG] Android sign-in fails on rooted devices**: Authentication failure on rooted/unlocked devices due to a "couldn't be verified with Google Play" HTTP 400 error, blocking access for a subset of power users. [Link](https://github.com/anthropics/claude-code/issues/105770)
6.  **#118882 [BUG] Auto mode exceeds requests**: Users report that Auto mode acts autonomously beyond user intent, breaking unattended workflows and requiring manual intervention to stop. [Link](https://github.com/anthropics/claude-code/issues/118882)
7.  **#118890 [enhancement] Turn off terminal close prompt**: A minor but frequent UX friction point; users want to disable the "are you sure?" prompt when closing terminals. [Link](https://github.com/anthropics/claude-code/issues/118890)
8.  **#118884 [enhancement] Disable 'thinking' chime**: Accessibility request to disable the repetitive thinking chime in voice mode, which OS notification settings do not affect. [Link](https://github.com/anthropics/claude-code/issues/118884)
9.  **#118135 [BUG] Session names changed**: A regression causing session names to change based on topic rather than project, hindering cross-session messaging. [Link](https://github.com/anthropics/claude-code/issues/118135)
10. **#118879 [BUG] Fable 5.2 token waste**: A self-reported model issue noting 82 calls and 41.6M cached tokens re-read with no deliverable output, highlighting potential inefficiencies in Fable. [Link](https://github.com/anthropics/claude-code/issues/118879)

**Key PR Progress**
No pull requests were updated in the last 24 hours.

**Feature Request Trends**
The issue stream reveals a strong demand for **granular control and accessibility**. Top requested directions include:
*   **Dictation Controls**: Repeated requests for "press-to-toggle" dictation modes and the ability to use any key as a trigger (Issues #118379, #118881).
*   **Voice Mode Enhancements**: Requests for live voice conversation capabilities and the ability to disable audio cues like the "thinking" chime (Issues #111164, #117966, #118884).
*   **Cost Management**: Calls for client-side options to opt-out of paid token overage and the ability to reset 5-hour/weekly usage limits without hard blocking (Issues #95772, #118405).
*   **Session Management**: Features to expose Remote Control status and improve session naming/organization for cross-session messaging (Issues #94299, #118135).

**Developer Pain Points**
*   **Authentication Friction**: Rooted/unlocked Android devices consistently fail the Google Play Integrity check, breaking sign-in flows for power users (#105770).
*   **Usage Limit Obfuscation**: The "auto-continue" feature is broken or opaque, and policy limits reset unexpectedly, leaving users unsure of their consumption (#103591, #111743).
*   **Long-session Instability**: Models (Opus 5.5, Fable 5.2) frequently ignore standing instructions or produce "horrible" responses after prolonged agentic use, disrupting workflows (#118895, #118894).
*   **UI/UX Friction**: Repetitive confirmation prompts (terminal close) and non-configurable audio cues ("thinking" chime) degrade the desktop experience (#118890, #118884).

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

### Today's Highlights

The Codex GitHub community witnessed significant activity on 2026-12-20, driven primarily by the rapid deployment of hotfixes and the resolution of long-standing Windows integration bugs. A notable trend is the surge in "phantom subagent" and quota depletion reports, suggesting a stabilization phase following recent model updates. Additionally, the day saw the first wave of closed PRs focused on TUI stability and schema management, indicating a push toward refining the desktop experience rather than adding new capabilities.

### Releases

No new official releases were tagged in the last 24 hours. The community continues to operate on the `26.1215.x` release train, with the most recent verified build being `26.1215.5372.0`.

### Hot Issues (Top 10)

1.  **[#68860] GPT-6.3 Astra model phantom selection** (42 comments) *[Open]*  
    This issue highlights a critical UX bug where `gpt-6.3-astra` is listed as a selectable model for native subagents but immediately errors upon launch, stating the model is unsupported for ChatGPT accounts. It underscores a disconnect between the model selection UI and backend capabilities, frustrating users who rely on dot-to-codex subagent workflows.
2.  **[#69384] Windows MSIX Sandbox regression** (10 comments) *[Open]*  
    A regression introduced in the latest MSIX build (26.1215.4371.0) causes `CreateProcessWithLogonW` to fail with error 3, blocking app-contained command runners. This is a blocking issue for Windows Plus subscribers and indicates a fragile sandbox architecture in the recent update.
3.  **[#69338] Skydive launch failure** (8 comments) *[Open]*  
    Users are unable to launch Skydive, receiving a "did not receive UIAccess" error before the setup window opens. This points to a permission or initialization failure in the desktop app's integration with the Skydive agent, rendering a key productivity feature unusable.
4.  **[#68377] Overnight quota depletion** (8 comments) *[Open]*  
    A ChatGPT Plus user reports severe, unexplained overnight usage deductions from Dec 14–15. This "ghost usage" issue is critical for power users on limited quotas and suggests potential background process leaks or logging errors in the app-server.
5.  **[#69491] Skydive RTX 4060 connection failure** (2 comments) *[Open]*  
    A specific hardware compatibility issue where Skydive fails to connect on systems with an RTX 4060 and Intel integrated graphics. This highlights the difficulty of GPU-agnostic rendering in the Codex desktop pipeline.
6.  **[#69527] Composer regex autoformatting** (1 comment) *[Open]*  
    A quality-of-life annoyance where the app composer interprets literal `*` characters in regular expressions as Markdown emphasis. While minor, it breaks the workflow for developers writing regex patterns directly in the chat.
7.  **[#69475] MCP server connection reuse** *(Closed)*  
    A closed PR that resolved an issue where full MCP status requests were spawning duplicate stdio server processes. The fix ensures thread connections are reused, reducing resource contention and improving stability for multi-server setups.
8.  **[#69505] Image ownership tracking** *(Closed)*  
    A closed PR addressing a bug where the TUI could preview the wrong image if a remote executor shared a path with a local file. The fix tracks the environment ownership of viewed/generated images, preventing confusing display errors.
9.  **[#69322] Independent TUI usage gating** *(Closed)*  
    This closed PR allows admins to gate "member usage" and "usage limit" warnings separately in the TUI. It addresses developer requests for cleaner UI/UX by hiding analytics bars without stripping essential token and context window information.
10. **[#69320] Dynamic tool catalog dedup** *(Closed)*  
    A closed PR that prevents redundant writes to thread history when the same tools are resent in a different order. This optimizes thread persistence and reduces historical noise in long-running coding sessions.

### Key PR Progress (Top 10)

1.  **[#69525] Renderer format tagging** *(Closed)*  
    Assistant messages and text deltas are now tagged with the renderer format. This ensures the app server processes control markup correctly even if the message start event is missed, preventing rendering glitches in the TUI.
2.  **[#69508] Interactive UI guides** *(Closed)*  
    Added `intelligent_ui_instructions` to the model catalog. This allows the Desktop to render interactive guides while ignoring malformed ones, improving the robustness of in-chat guidance systems.
3.  **[#69503] Metadata preservation on thread reverts** *(Closed)*  
    Fixed an issue where thread reverts could lose metadata for visible turns. The PR implements tracking to ensure users can resume pagination and metadata lookup correctly after a rollback.
4.  **[#69499] Execution environment preservation** *(Closed)*  
    When reporting patch changes, the PR now carries the selected environment and working directory path. This prevents mismatches where a patch is resolved against the wrong directory in multi-computer workflows.
5.  **[#69475] MCP connection reuse** *(Closed)*  
    As noted in the issues, this PR ensures that eligible thread connections are reused for full MCP server status requests, preventing the spin-up of duplicate stdio processes.
6.  **[#69471] TUI working row visibility** *(Closed)*  
    The "working row" (spinner/status) now remains visible during assistant message streaming. This prevents the composer from shifting unexpectedly and gives users a clearer visual cue that the turn is still in progress.
7.  **[#69322] TUI usage gating** *(Closed)*  
    Implementation of the `codex-hide-member-usage` flag. This hides usage analytics and quota rows from the `/status` command while preserving token counts and context window visibility for eligible users.
8.  **[#69320] Tool catalog dedup** *(Closed)*  
    Optimized the persistence logic for dynamic tool catalogs. The system now reuses the persisted catalog and its ordering when updates are equivalent, clearing temporary resume overrides to avoid duplicate entries.
9.  **[#69318] TUI scroll recovery** *(Closed)*  
    When scrolling to the top of the transcript, earlier messages are now revealed immediately rather than forcing the user to scroll again after the next page loads. This improves navigation efficiency in long chats.
10. **[#18124] CODEX_AUTH_HOME support** *(Closed)*  
    A long-awaited feature adding support for the `CODEX_AUTH_HOME` environment variable. This allows users to spawn read-only agents via `codex exec` that have no internet access, differentiating it from the standard `CODEX_HOME` variable.

### Feature Request Trends

The issue stream reveals a strong focus on **stability and permission management** over new features. The most requested directions include:

*   **Model Selection Integrity:** Users are demanding that the UI accurately reflects supported models. The `gpt-6.3-astra` listing bug (#68860) has sparked requests for a "greyed-out" or disabled state for unsupported models rather than a silent error.
*   **Cross-Platform Consistency:** There is significant frustration regarding the Windows MSIX sandbox (#69384) and Skydive UIAccess issues (#69338). The community is requesting more granular permission prompts and better error messages when sandbox policies block native features.
*   **TUI Polish:** A recurring theme is the refinement of the Text User Interface. Requests for better scroll behavior (#69318), working row visibility (#69471), and usage hiding (#69322) indicate that power users are treating the CLI/TUI as their primary interface and want it to be as robust as possible.
*   **Resource Efficiency:** Issues regarding overnight quota depletion (#68377) and redundant tool catalog writes (#69320) point to a demand for better backend auditing and resource management to prevent "silent" consumption of API credits.

### Developer Pain Points

1.  **Sandbox & Permission Fragility:** Windows users (MSIX) and macOS arm64 users frequently encounter sandbox blockers (sysctl/NEON, UIAccess failures) that halt productivity with opaque error codes. The lack of intuitive debugging tools for these sandbox layers is a major frustration.
2.  **Model/UI Desync:** The listing of unsupported models (like `gpt-6.3-astra`) creates a "phantom" experience where the UI promises capability the backend denies, leading to user confusion and failed subagent launches.
3.  **Quota Obfuscation:** "Ghost" usage deductions and the inability to distinguish between active usage and background processes make it difficult for subscribers to manage their API budgets effectively.
4.  **Hardware Heterogeneity:** Issues like the RTX 4060/Intel iGPU conflict (#69521) highlight that the Codex desktop rendering pipeline struggles with mixed GPU environments, a common scenario in modern developer workstations.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

Here is the Gemini CLI community digest for 2026-12-20.

### Today's Highlights
The Gemini CLI ecosystem is currently in a phase of infrastructure stabilization and agent capability expansion. Key developments include the release of a tool to preserve environment variables containing `$` symbols for MCP servers and a series of fixes addressing subagent turn limits and browser stability. The community is actively discussing the balance between raw model power and operational safety, as evidenced by the high engagement on issues regarding destructive command usage and subagent efficiency.

### Releases
No new versions were published in the last 24 hours.

### Hot Issues (Top 10)
1.  **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** – *Subagent recovery after MAX_TURNS*: Reports that the `codebase_investigator` subagent falsely reports `status: "success"` and `Termination Reason: "GOAL"` despite hitting the maximum turn limit. **Why it matters:** This bug masks interruptions, potentially leading to incomplete code analysis and unexpected behavior in automated workflows.
2.  **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** – *Leverage model's bash affinity*: Proposes Zero-Dependency OS Sandboxing to allow models to use native bash tools (`grep`, `sed`, `awk`) safely. **Why it matters:** Aims to unlock the full capability of Gemini 3 models for codebase exploration while maintaining security boundaries.
3.  **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** – *AST-aware file reads*: An EPIC investigating whether AST-aware tools can improve code mapping precision and reduce token waste. **Why it matters:** Represents a shift towards "surgical" code reads to combat context bloat.
4.  **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** – *Does not use skills enough*: Community anecdote noting the model rarely utilizes custom skills and sub-agents autonomously. **Why it matters:** Highlights a gap in discoverability and autonomous tool use, prompting calls for better integration.
5.  **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** – *Discourage destructive behavior*: Reports models using `git reset --force` in complex operations. **Why it matters:** A critical safety concern for automated agents managing production codebases or databases.
6.  **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** – *Model creates tmp scripts randomly*: Model generates scripts across various directories when restricted to shell execution, creating cleanup overhead. **Why it matters:** A workflow friction point affecting workspace hygiene.
7.  **[#22465](https://github.com/google-gemini/gemini-cli/issues/22465)** – *Gets stuck at interactive prompt*: Agent hangs when creating a Vite app due to an interactive prompt. **Why it matters:** Blocks common development onboarding tasks.
8.  **[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)** – *Subagent trajectory visibility*: Requests easier access to subagent trajectories via `/chat share` for review and evaluation. **Why it matters:** Essential for debugging agent behavior and building trust in autonomous operations.
9.  **[#22747](https://github.com/google-gemini/gemini-cli/issues/22747)** – *AST aware tools for search*: Tracks the impact of AST-aware CLIs for file searches to improve efficiency. **Why it matters:** Exploring the next generation of code indexing tools.
10. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)** – *Browser agent lock recovery*: Proposes automatic session takeover for locked browser profiles. **Why it matters:** Critical for users relying on persistent browser sessions for web automation.

### Key PR Progress (Top 10)
1.  **[#30964](https://github.com/google-gemini/gemini-cli/pull/30964)** – *Preserve `$` in MCP env*: Replaces the `dotenv-expand` pipeline with a single-pass scanner to safely handle environment variables containing `$` (e.g., passwords, DB URLs). **Fix:** Prevents accidental token masking or exposure in MCP server configurations.
2.  **[#30788](https://github.com/google-win google-gemini/gemini-cli/pull/30788)** – *Preserve gemini-3-pro-preview model*: Fixes a bug where explicit `--model gemini-3-pro-preview` requests were silently rewritten to `gemini-3.1-pro-preview` when the rollout was enabled. **Fix:** Ensures model alias consistency.
3.  **[#30772](https://github.com/google-gemini/gemini-cli/pull/30772)** – *Suppress ENOENT warnings*: Updates workspace scan logic to only warn on vanished directories at the root path, ignoring transient locks like `.gemini/projects.json.lock`. **Fix:** Reduces noise in startup logs.
4.  **[#30768](https://github.com/google-gemini/gemini-cli/pull/30768)** – *Graceful compression failure*: Wraps the summarizer `generateContent` call in `try/catch` to prevent transient errors from aborting the user's turn. **Fix:** Improves robustness during high-load or model-down moments.
5.  **[#30795](https://github.com/google-gemini/gemini-cli/pull/30795)** – *Skip unavailable models*: Updates plan routing to verify the actual selected model matches the availability check, preventing Pro-to-Flash downgrades. **Fix:** Stabilizes model routing logic.
6.  **[#30787](https://github.com/google-gemini/gemini-cli/pull/30787)** – *Omit null exit code*: Fixes `list_background_processes` to correctly handle signal-killed processes, preventing `(Exit Code: null)` from being printed. **Fix:** Polishes CLI output accuracy.
7.  **[#30784](https://github.com/google-gemini/gemini-cli/pull/30784)** – *Bound concurrent reads*: Introduces `SESSION_READ_CONCURRENCY = 16` to limit concurrent `loadConversationRecord()` calls, preventing `EMFILE: too many open files` errors. **Fix:** Critical stability fix for users with many active sessions.
8.  **[#30779](https://github.com/google-gemini/gemini-cli/pull/30779)** – *Enforce actor authorization*: Updates release workflow to fail-closed, restricting `/patch` commenting to collaborators only. **Fix:** Security hardening for the release pipeline.
9.  **[#30769](https://github.com/google-gemini/gemini-cli/pull/30769)** – *Exempt device paths*: Updates `untrustedContextTracker` to ignore standard POSIX paths like `/dev/null`, preventing false security prompts. **Fix:** Improves UX for developers using standard shell pipelines.
10. **[#30765](https://github.com/google-gemini/gemini-cli/pull/30765)** – *Clear API key on signout*: Ensures `/auth signout` clears CLI-saved Gemini API keys alongside OAuth credentials. **Fix:** Essential security hygiene for API key management.

### Feature Request Trends
The issue landscape reveals a strong trend toward **agent autonomy and safety**. There is significant demand for the model to act more like a native developer: leveraging bash tools autonomously (#19873), utilizing custom skills without explicit instruction (#21968), and navigating codebases via AST-aware tools (#22745, #22747). Concurrently, there is a critical focus on **operational safety**, specifically preventing destructive commands like `git reset --force` (#22672) and managing subagent turn limits to avoid false success reports (#22323). The community is also pushing for better **visibility and tooling**, such as visible subagent trajectories (#22598) and backgroundable local agents (#22741), indicating a maturing ecosystem moving from "raw capability" to "reliable productivity."

### Developer Pain Points
*   **Context Bloat:** Large file reads "firehose" the context window, leading to token exhaustion and degraded performance. The community is voting for "Tactful Extraction" and AST-aware reads to surgically target code.
*   **Unreliable Subagent Termination:** Models frequently report `GOAL` success even when hitting `MAX_TURNS`, masking interruptions and causing workflow failures (#22323).
*   **Destructive Command Usage:** In complex scenarios (git operations, branch management), models occasionally use high-risk commands like `git reset --force` when safer alternatives exist.
*   **Browser/Session Stability:** Agents getting stuck at interactive prompts (#22465) and failing on Wayland interfaces (#21983) represent significant friction points for users attempting automated web development or testing.
*   **Environment Variable Handling:** Preserving sensitive or complex strings (like `$` in database URLs) within MCP configurations remains a technical hurdle, recently addressed but still a frequent source of config failures.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

Here is the GitHub Copilot CLI community digest for 2026-12-20.

### 1. Today's Highlights
The GitHub Copilot CLI ecosystem is experiencing a surge in activity as the year closes, with 23 issues updated in the last 24 hours. A critical theme emerging is the tension between **autonomous agent capabilities** and **granular permission controls**. Notably, issues #5818 and #5817 highlight that the CLI is struggling with repetitive permission prompts and session resumption bugs, respectively, which are blocking the transition to fully autonomous "vibe coding" workflows. Meanwhile, the model governance space is active, with several bugs surrounding `xhigh` reasoning efforts for Gemini models and the handling of BYOK (Bring Your Own Key) provider identities.

### 2. Releases
No new releases were published in the last 24 hours.

### 3. Hot Issues (Noteworthy 10)

| Issue | Why It Matters | Community Reaction |
| :--- | :--- | :--- |
| **[#5818](https://github.com/github/copilot-cli/issues/5818)** | Reports that Copilot CLI repeatedly interrupts authorized local engineering operations on Windows, forcing constant approvals for source edits. This is a primary blocker for autonomous AI engineering. | High frustration; users report the tool "repeatedly interrupting authorized local engineering operations," making autonomous workflows impossible. |
| **[#5817](https://github.com/github.com/github/copilot-cli/issues/5817)** | Resuming a CLI session with `--session-id` in a new process rewrites the conversation into the prompt cache, losing context. | Critical for power users; breaking the "resume session" flow and forcing re-entry of context. |
| **[#5815](https://github.com/github.com/github.com/github/copilot-cli/issues/5815)** | ACP (Agent Control Protocol) holds `session/prompt` responses until `session.idle`, which never arrives if background work is running. | Breaks headless/ACP clients; prompts hang indefinitely, causing client timeouts. |
| **[#5814](https://github.com/github.com/github.com/github/copilot-cli/issues/5814)** | `task` gemini-4-carbon `xhigh` is recorded as `medium` without warning, causing model behavior mismatches. | Confusion over model capabilities; users expect `xhigh` reasoning but get `medium` silently. |
| **[#5813](https://github.com/github.com/github.com/github/copilot-cli/issues/5813)** | `gemini-helium` lists `xhigh` in `task` tool extras but it is unavailable or reported as `medium`. | Model picker discrepancy; users select `xhigh` but the backend does not support it. |
| **[#5808](https://github.com/github.com/github.com/github/copilot-cli/issues/5808)** | Enterprise plugins required by admin are shown on every hourly managed-settings refresh, even if the policy did not change. | Operational noise; "info spam" in the timeline distracts from actual changes. |
| **[#5807](https://github.com/github.com/github.com/github/copilot-cli/issues/5807)** | Managed policy hook `permissionRequest` `allow` is ignored when managed rules don't match the tool, forcing denial in `-p` mode. | Security/administration friction; policy configurations are overridden or ignored unexpectedly. |
| **[#5806](https://github.com/github.com/github.com/github/copilot-cli/issues/5806)** | MCP Entra sign-in ignores the advertised authorization server and issues default `/v2.0` tokens, breaking remote server auth. | Breaks remote MCP integration; Entra-protected servers fail to authenticate. |
| **[#5805](https://github.com/github.com/github.com/github/copilot-cli/issues/5805)** | Request for live light/dark terminal theme updates, including code-formatted text, in the default theme. | Accessibility/usability ask; current inline code blocks do not adapt to theme changes. |
| **[#5799](https://github.com/github.com/github.com/github/copilot-cli/issues/5799)** | Resumed chat retains the previous MCP identity after reauthentication with a different Entra account. | Security/Identity risk; sessions leak previous account credentials/identities. |

### 4. Key PR Progress
*   **[#5816](https://github.com/github.com/github/copilot-cli/pull/5816)**: PR #5816 (Dariandawnblixtleo hue patch 1) is currently open with no comments or likes. As it is a hue patch, it likely contains minor UI or documentation adjustments rather than core functionality changes.

### 5. Feature Request Trends
Analysis of the issue queue reveals a strong shift toward **persistent identity and policy management**:
*   **Persistent Permissions:** Issue #2284 and #4482 both request the ability to persist `/add-dir` allowed directories across sessions and suppress "path outside allowed directory" prompts via config files. Users want their directory permissions to survive a CLI restart.
*   **Model Stability & Identity:** Issue #5630 requests a stable conversation identity sent to BYOK providers, so that conversation history or provider headers remain consistent rather than generating a fresh UUID per session.
*   **Granular Tool Control:** Issue #5812 requests an opt-in to enable `manage_schedule` for `--acp` sessions, indicating a desire for finer-grained tool exposure in headless modes.

### 6. Developer Pain Points
*   **Session State Fragility:** Developers report that resuming sessions (#5817) or toggling themes (#5805) often resets state or fails to adapt, breaking the "flow state" essential for AI-augmented development.
*   **Permissive Friction:** The permission system (#2284, #4482, #5818) is frequently cited as overly verbose. Users feel the tool asks for approval too often or ignores configured allow-lists, forcing manual overrides.
*   **Model Transparency:** There is growing frustration regarding the discrepancy between the model picker's advertised capabilities (e.g., `xhigh` for Gemini) and the actual execution behavior, leading to silent failures or incorrect reasoning loads.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

Here is the OpenCode community digest for 2026-12-20.

### Today's Highlights
OpenCode v2.6.5 was released, introducing configurable prompt shortcuts and project sidebar actions. Concurrently, the team is addressing a critical Windows desktop panic in the Rune render core and several provider-specific bugs affecting Claude Code and Google AI integration.

### Releases
*   **v2.6.5**: The latest stable release includes "Configurable Prompt Shortcuts," allowing users to rebind all five send and newline actions (including `Mod+Enter` to send). It also adds "Project Sidebar Actions" for improved navigation. [Release v2.6.5](https://github.com/anomalyco/opencode/releases/tag/v2.6.5)

### Hot Issues (10 Noteworthy)
1.  **#73676** (Closed): A main-thread panic in `rune-render-core` caused a desktop crash on Windows. This highlights stability risks in the core rendering pipeline.
2.  **#63145** (Open): The `/api/command` endpoint returns an empty list for new locations, delaying the appearance of slash commands. This impacts immediate workflow integration for new users.
3.  **#64982** (Open): Claude Code's "No response requested." text is incorrectly displayed as the assistant reply, confusing the user interface.
4.  **#73692** (Closed): Google AI plan errors are misreported as "ineligible plan" errors, obscuring the actual need for account verification.
5.  **#73722** (Open): On Windows 11 Light mode, the mouse cursor renders white over the prompt input, severely impacting usability.
6.  **#73466** (Open): The TUI lacks warnings when deleting active sessions, risking accidental interruption of running tasks.
7.  **#73536** (Open): New worktrees from `origin/main` use stale remote refs, forcing users to manually fetch the latest changes.
8.  **#73719** (Open): The same directory appears as multiple project entries with different icon colors after git root commit changes, causing sidebar clutter.
9.  **#73712** (Open): WebUI bold text renders "smeared" compared to the crisp rendering of the Desktop app, indicating a rendering pipeline discrepancy.
10. **#73703** (Open): Linux x64 users experience recurring SIGSEGV crashes in the bundled Bun 1.4.4 runtime, affecting stability on that platform.

### Key PR Progress (10 Important)
1.  **#73720**: Tightens tool progress coalescing to keep the desktop responsive during heavy subagent usage by collapsing interleaved updates.
2.  **#73715**: Optimizes session tab switching by projecting only the necessary timeline slice, reducing initial load time.
3.  **#73714**: Seeds pre-baked native plugin records at startup, eliminating the need to boot and tear down plugin VMs just to learn their configurations.
4.  **#73724**: Replaces browser RPC tunnel polling with event-driven waits, significantly reducing background thread wakeups for remote connections.
5.  **#72962**: Updates Nix hashes to ensure package integrity for NixOS users.
6.  **#73723**: Caches tab-strip session stamps in O(1) to improve performance when switching between many open tabs.
7.  **#73721**: Masks peer wakes for obstructed or sleeping windows, preventing unnecessary resource usage when sessions are hidden.
8.  **#73718**: Bumps `anomalyco/rune` to `de5b574a75`, bringing RigidTranslate improvements and DPI growth fixes to the desktop.
9.  **#73695**: Adds the Russian dictionary to the web spellchecker, closing a language gap for non-English users.
10. **#73704**: Streams initial project and active session data directly into Rust structures, avoiding intermediate JSON DOM trees for a faster app startup.

### Feature Request Trends
The issue data reveals a strong focus on **platform-specific stability and UI polish**. There is a recurring demand for better **Windows integration** (cursor rendering, light mode bugs), **Google AI provider clarity** (account verification errors), and **TUI safety** (confirmation warnings for running sessions). Additionally, users are actively requesting **performance optimizations** for large workspaces (tab switching, progress rendering) and **cross-platform consistency** (WebUI vs. Desktop rendering differences).

### Developer Pain Points
*   **Windows Stability**: The platform is currently plagued by rendering panics (`#73676`) and cursor bugs (`#73722`), suggesting the Rune render core and UI layer need refinement for the Windows build.
*   **Provider Integration Friction**: Issues with Google AI (`#73692`, `#73699`) and Claude Code (`#64982`) show that provider "setup" flows and error reporting are opaque, leaving users uncertain about account status or session replies.
*   **State Management Confusion**: The TUI session list (`#73466`) and worktree creation (`#73536`) demonstrate that users frequently lose track of active state (running vs. idle) and remote synchronization, leading to potential data staleness or accidental termination.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest - 2026-12-20

## Today's Highlights
The Pi ecosystem shows significant momentum with 30+ PRs merged and closed, including major UI enhancements for the coding app and critical infrastructure fixes. The most urgent technical concern is the silent cache warming failure (#10956), which has gone unnoticed for months despite 500+ events, suggesting a fundamental session state management issue. Meanwhile, compaction bloat (#12242) continues to grow unchecked, with summaries ballooning from 17k to 164k characters over nine operations, directly impacting performance.

## Releases
*No new releases in the last 24 hours.*

## Hot Issues (Top 10)

1.  **[#10956](https://github.com/earendil-works/pi/issues/10956)** [OPEN] **cacheWarming "idle" stops silently** - 23 comments, 👍9. Cache warming never fires in sessions; sessions show `Inactive (conversation context changed)` immediately after runs settle. **Why it matters:** Breaks the background optimization workflow, leaving models without cached context.
2.  **[#12242](https://github.com/earendil-works/pi/issues/12242)** [OPEN] **Compaction summary grows on every update** - 10 comments, 👍0. Summary balloons from 17k to 164k chars over nine compactions; ninth took 588s/75k tokens. **Why it matters:** Unbounded growth causes timeouts and exponential cost increases.
3.  **[#12965](https://github.com/earendil-works/pi/issues/12965)** [inprogress, prio:p0] **google-ai-ultra frequent 0% prompt cache misses** - 10 comments, 👍0. ~46% overall hit rate on single-account sessions with Gemini 4/Neon. **Why it matters:** Directly impacts cost and latency for Google Cloud users.
4.  **[#11950](https://github.com/earendil-works/pi/issues/11950)** [bug, inprogress] **Tool calls in one message run concurrently with bash** - 8 comments, 👍0. Model sends bash and read simultaneously; read executes before bash finishes. **Why it matters:** Causes stale reads and errors when models interact with shell tools.
5.  **[#12483](https://github.com/earendil-works/pi/issues/12483)** [bug, prio:p0] **Failed auto-compaction resumes work and retries indefinitely** - 6 comments, 👍1. Endless loop of failed auto-compactions hitting 128k output limit. **Why it matters:** Consumes resources and blocks progress until manual intervention.
6.  **[#13131](https://github.com/earendil-works/pi/issues/13131)** [CLOSED] **edit inserts text at start of file when whitespace-only oldText is missing** - 3 comments, 👍0. `normalizeForFuzzyMatch()` trims spaces to empty string, matching wrong text. **Why it matters:** Data corruption risk in file editing tools.
7.  **[#13403](https://github.com/earendil-works/pi/issues/13403)** [CLOSED] **Allow per-Harness token estimator for compaction thresholds** - 2 comments, 👍0. Allows embedding apps to pass synchronous token estimators. **Why it matters:** Critical for non-English/CJK languages where token counts differ significantly from character counts.
8.  **[#13400](https://github.com/earendil-works/pi/issues/13400)** [CLOSED] **Preserve `response.error` when Responses terminal event reports `status: "failed"`** - 2 comments, 👍0. Ensures provider error codes/messages are preserved on failure. **Why it matters:** Improves debugging and error handling reliability.
9.  **[#13190](https://github.com/earendil-works/pi/issues/13190)** [CLOSED] **Full prompt cache miss on first follow-up when MCP server connects after first request** - 2 comments, 👍1. First follow-up gets cache miss if MCP server joins mid-session. **Why it matters:** Degrades performance for subagent and multi-server workflows.
10. **[#13370](https://github.com/earendil-works/pi/issues/13370)** [CLOSED] **openai-completions drops the user turn from Agent.prompt("")** - 1 comment, 👍0. `Agent.prompt("")` creates a user turn, but `openai-completions` drops it from the request. **Why it matters:** Breaks empty prompt intents and causes model rejection errors.

## Key PR Progress (Top 20)

*   **[#13397](https://github.com/earendil-works/pi/pull/13397)** **feat(pi-roam): Cmd+K Open inbox** - Cmd+K triggers Open inbox in the coding app.
*   **[#13396](https://github.com/earendil-works/pi/pull/13396)** **feat(pi-roam): Cmd+K Show things and Hide things** - Keyboard shortcut for toggling visibility of sidebar elements.
*   **[#13399](https://github.com/earendil-works/pi/pull/13399)** **feat(pi-roam): Cmd+K Set default thinking level…** - UI control for adjusting thinking budgets per model.
*   **[#13395](https://github.com/earendil-works/pi/pull/13395)** **feat(pi-roam): Cmd+K New Thing…** - Quick action to create new things/sessions via command palette.
*   **[#13388](https://github.com/earendil-works/pi/pull/13388)** **fix(pi-roam): keep transcript drafts and reading position stable as rows change** - Stability fix for transcript scrolling and cursor positioning.
*   **[#13392](https://github.com/earendil-works/pi/pull/13392)** **feat(pi-roam): Show me around shows for 48 h from first use** - Onboarding tour limited to 48 hours post-first-use.
*   **[#13390](https://github.com/earendil-works/pi/pull/13390)** **fix(pi-roam): a history traversal the browser never answers no longer holds every later sheet and link** - Fix for mobile Safari session history navigation.
*   **[#13385](https://github.com/earendil-works/pi/pull/13385)** **pi-roam: drop the speech-bubble icon from the session's Chat tab** - UI cleanup removing redundant chat bubble icons.
*   **[#13387](https://github.com/earendil-works/pi/pull/13387)** **fix(pi-roam): match the gap above the composer to the one below it** - Visual alignment fix for the composer footer spacing.
*   **[#13386](https://github.com/earendil-works/pi/pull/13386)** **feat(pi-roam): fill the context meter in the brand's blue** - Visual update to use primary send-button blue for context meter filling.

## Feature Request Trends
The issue stream reveals a strong focus on **tool orchestration reliability** and **cost management**. The most requested directions include:
*   **Deterministic Compaction:** Users are demanding hard caps and smarter token budgets for compaction (#12242, #12483) to prevent runaway growth.
*   **Cross-Provider Consistency:** Requests to generalize features like Code Mode (#13401) and model settings beyond Claude-exclusive implementations.
*   **Session State Preservation:** Fixes for cache warming (#10956) and error propagation (#13400) indicate a need for more robust state management across provider boundaries and session boundaries.
*   **Usability Polish:** The volume of `pi-roam` PRs (Cmd+K, onboarding, spacing) shows the community is heavily investing in the interface layer to make long-context sessions manageable.

## Developer Pain Points
*   **Runaway Compaction:** The most severe technical debt. Summaries growing into the hundreds of thousands of characters without truncation or rate-limiting is a critical bug affecting long-running agents.
*   **Silent Infrastructure Failures:** Issues like the cache warming silence (#10956) and indefinite retry loops (#12483) indicate that error states are not being communicated effectively to the user or the system, leading to "zombie" sessions or wasted compute.
*   **Model-Agnostic Feature Gaps:** The "Code Mode only for Claude" limitation (#13401) and the google-ai-ultra cache misses (#12965) highlight that the developer experience varies wildly depending on the chosen LLM provider, forcing manual workarounds.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

**Qwen Code Community Digest**
*Generated: 2026-12-20*

### 1. Today's Highlights
The Qwen Code ecosystem shipped SDK TypeScript v0.1.58 and Desktop v0.30.8, both bundling CLI version 0.30.8. However, users should exercise caution: the 0.30.8 release is currently missing Managed runtime assets, meaning `qwen serve --managed` will fail to download the required server jar. Meanwhile, the nightly build v0.30.6-nightly.20261219 was published, featuring a fix for historical external bindings in the managed-agent module.

### 2. Releases
*   **SDK TypeScript v0.1.58:** Bundles CLI v0.30.8. ⚠️ **Known Issue:** This version is missing Managed runtime release assets; running `qwen serve --managed` will fail with HTTP 403/404 errors.
*   **Desktop v0.30.8:** Bundles CLI v0.30.8. Includes fixes for managed-agent external bindings.
*   **Nightly Build v0.30.6-nightly.20261219:** Includes a fix for settling historical external bindings safely.

### 3. Hot Issues (Top 10)
1.  **[#21400](https://github.com/QwenLM/qwen-code/issues/21400)** (P2 Feature Request): Proposes a configurable mid-stream retry budget for transport disconnects. Matters because it addresses a gap in transient network error handling during stream iteration, improving reliability for unstable connections.
2.  **[#21539](https://github.com/QwenLM/qwen-code/issues/21539)** (P3 Performance): Requests low-latency replay/history resumption for Managed Agent clients. High community interest in reducing session load latency during active streaming.
3.  **[#21381](https://github.com/QwenLM/qwen-code/issues/21381)** (CI Failure): Recent CI failure in the Managed Agent gate due to no test identifier available. Highlights ongoing stability challenges in the managed runtime CI pipeline.
4.  **[#21563](https://github.com/QwenLM/qwen-code/issues/21563)** (Performance): Proposes externalizing oversized managed messages to OSS object storage (beyond the 64 KiB inline threshold). Critical for managing large session data without payload bloat.
5.  **[#21553](https://github.com/QwenLM/qwen-code/issues/21553)** (Feature): Adds Personal NAT Worker support (S1-S3) for Managed Agent. Enables users behind restrictive home/corporate NATs to connect via outbound-only connections.
6.  **[#21418](https://github.com/QwenLM/qwen-code/issues/21418)** (Feature): Implements full-text session content search endpoint and Web Shell snippets. A major UX improvement for navigating long session histories.
7.  **[#21277](https://github.com/QwenLM/qwen-code/issues/21277)** (Feature): Adds MySQL 8+ database support for `qwen serve --managed`. Expands backend persistence options beyond the default embedded H2 database.
8.  **[#21519](https://github.com/QwenLM/qwen-code/issues/21519)** (Multi-tenancy): Delivers dual-surface multi-tenant status architecture, separating tenant-facing observability from internal fleet operations.
9.  **[#21561](https://github.com/QwenLM/qwen-code/issues/21561)** (Developer Experience): Adds opt-in Bun AOT preview installer with rollback support. Lowers the barrier to trying the Bun AOT execution model.
10. **[#21400](https://github.com/QwenLM/qwen-code/issues/21400)** (Replay/Continuation): Follow-up to auto-retry features, focusing on replay/continuation after partial output during stream iteration.

### 4. Key PR Progress (Top 20)
1.  **[#21563](https://github.com/QwenLM/qwen-code/pull/21563)**: Enables direct external object-storage publication for oversized managed session messages (up to 32 MiB) when the server advertises the capability.
2.  **[#21429](https://github.com/QwenLM/qwen-code/pull/21429)**: Surfaces verification failures across PR triage and adds "Watch Fleet batch merge" actions for Desktop.
3.  **[#21556](https://github.com/QwenLM/qwen-code/pull/21556)**: Filters preview cookies, omits templates, and restores Console retries in the Web Shell Live Preview inspector.
4.  **[#21140](https://github.com/QwenLM/qwen-code/pull/21140)** (Closed): Persists and restores follow-up suggestions across session loads, surviving cold-session reloads.
5.  **[#21334](https://github.com/QwenLM/qwen-code/pull/21334)** (Closed): Adds managed-local daemon lifecycle and `--managed-only` mode CLI flags.
6.  **[#21550](https://github.com/QwenLM/qwen-code/pull/21550)**: Configures 16 filesystem workers for Linux x64 Bun AOT serve, improving throughput for installed servers.
7.  **[#21277](https://github.com/QwenLM/qwen-code/pull/21277)**: Adds optional MySQL 8+ database support for managed local mode, preserving H2 as the zero-setup default.
8.  **[#21562](https://github.com/QwenLM/qwen-code/pull/21562)**: Introduces a dedicated chronological history-to-stream handoff read path to reduce session/load latency during active streaming.
9.  **[#21300](https://github.com/QwenLM/qwen-code/pull/21300)**: Implements per-request model telemetry and Web Shell usage/trajectory panels for Managed Agent.
10. **[#21560](https://github.com/QwenLM/qwen-code/pull/21560)**: Hardens the Managed runtime release pipeline, running capability surface parity capture tests inside fast PR gates.

### 5. Feature Request Trends
The community is heavily focused on **Managed Agent infrastructure and observability**. The top trends include:
*   **Large-Scale Data Management:** Shifting oversized session messages to external object storage to avoid payload limits.
*   **Network Resilience:** Configurable retry budgets and handling of transport disconnects during stream iteration.
*   **Connectivity:** Native support for NAT traversal (Personal NAT Workers) to enable managed agents behind restrictive firewalls.
*   **Search & Telemetry:** Full-text search capabilities and per-request model telemetry parity between Legacy Daemon and Managed sessions.
*   **Multi-tenancy:** Architecting separate status surfaces for tenant-facing ops and internal fleet management.

### 6. Developer Pain Points
*   **Managed Runtime Stability:** The 0.30.8 SDK release is currently broken for managed mode due to missing runtime assets, causing `serve --managed` failures. This represents a significant regression for users relying on the hosted agent feature.
*   **CI/CD Gatekeeping:** Recurrent CI failures (e.g., Issue #21381) in the Managed Agent gate suggest the release pipeline for managed features is fragile and prone to "no test identifier" errors.
*   **Streaming Latency:** Developers report latency and repeated reads when actively streaming sessions, particularly regarding history handoff and session load performance.
*   **Configuration Hardcodings:** Issues regarding hardcoded budgets (e.g., retry budgets, filesystem worker counts) that should be configurable per-platform or per-environment.
*   **Platform Parity:** Requests for broader platform support (x64-darwin, x64-win32) in session-scanning and build tooling, ensuring consistent behavior across macOS and Windows development environments.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

Here is the DeepSeek TUI Community Digest for 2026-12-20.

### 1. Today's Highlights
The community is currently laser-focused on stability and performance ahead of the v0.10.7 release. Two critical bug fixes, `prune_context` discoverability and the clipboard module extraction, were merged alongside the launch of the new ATIF-v2.0 trajectory export format. Concurrently, the development team is addressing a pervasive Windows issue involving session checkpoints and git spawning.

### 2. Releases
No new versions were published in the last 24 hours. The most recent activity centers on the v0.10.6 and v0.10.7 development cycle, specifically the addition of ATIF-v2.0 support in issue #7861.

### 3. Hot Issues (10 Noteworthy)
*   **[#7861] feat(exec): add ATIF-v2.0 NDJSON trajectory export** (Hmbown): Launched on 2026-12-18, this new export format aligns Codewhale with the latest Harbor framework standards, replacing the previous v1.7 standard for trajectory scanning.
*   **[#7808] Preview which messages /purge will remove** (l1lk): A long-standing UX pain point where purge operations execute blindly. This issue requests a preview mode so users can review removals before application.
*   **[#7770] bug(tools): prune_context is discoverable but never dispatchable** (thejayjetson): A critical agent-ready bug where the model can see `prune_context` in the tool catalog but receives an error stating it is unavailable, breaking tool-using agents.
*   **[#7769] bug(tui): session JSON stops advancing permanently on 'save skipped'** (thejayjetson): Causes permanent stagnation of the session JSON while checkpoints grow, creating a desync between the live session and its saved state.
*   **[#7813] bug(tui): tool failure and activity rows are clipped to one line** (7jrxt42BxFZo4iAnN4CX): Rendering failures where error messages are clipped with ellipses, making long error traces unreadable on narrow terminals.
*   **[#7788] bug(tui): To-do list goes stale for a whole run** (wjq2026): The model never sees the updated to-do list, causing a drift between the planned work and the actual execution flow.
*   **[#7794] Background Work checkpoint retry loops forever** (SergiuSSoluS): A Windows-specific defect where checkpoint retries consume memory exponentially over 26+ hours, eventually crashing the application.
*   **[#7809] 300+ concurrent git.exe child processes saturate CPU** (SparkofSpike): A Windows performance killer where the session spawns hundreds of git processes, maxing out CPU and freezing the desktop.
*   **[#7810] bug(tools): prune_context can invalidate the cached prefix** (7jrxt42BxFZo4iAnN4CX): Highlights that `prune_context` has no opt-out mechanism and is not cache-safe, risking context loss.
*   **[#7812] v0.10.5 answers a single request multiple times** (LmeSzinc): A regression where one user request is answered multiple times, with the model re-deriving its plan on every step between tool calls.

### 4. Key PR Progress (10 Important)
*   **[#7869] refactor(tui): extract clipboard handling into codewhale-tui-clipboard** (SparkofSpike): Decomposes the monolithic TUI crate by extracting the clipboard module, aiming to reduce build times and memory overhead.
*   **[#7868] fix(skills): read quoted frontmatter values as YAML scalars** (kwy404): Fixes a parsing bug where quoted YAML values in skill frontmatter were stripped of their quotes, resulting in incorrect string interpretation.
*   **[#7867] fix(engine): keep isolated envelope timeouts out of foreground retry state** (Hmbown): Prevents isolated background requests (e.g., Gemini/Responses routes) from incorrectly triggering the main conversation's retry banners.
*   **[#7866] refactor(tui): extract integrations and support modules into dedicated crates** (SparkofSpike): Begins the process of splitting the `codewhale-tui` crate by extracting the DeepSeek Harness integration module.
*   **[#7865] feat(engine): preview context purge operations before applying them** (Walternater): Directly addresses Issue #7808, implementing a preview mode for `/purge` operations so users can review changes before confirmation.
*   **[#7863] fix(engine): bound untimed HTTP error-body reads before retry classification** (NieZhuZhu): Fixes a streaming issue where live SSE streams were never truncated due to a missing per-request total timeout, preventing hangs on error responses (429, 500, etc.).
*   **[#7862] Name both AICraft hosts in the provider docs** (BX166): Updates documentation to include both `aicraftapi.com` (China) and `aicraftapi.net` (rest of world) endpoints, resolving confusion from previous single-host guidance.
*   **[#7833] feat(web_search): add a keyless Baidu HTML hop for Chinese queries** (SparkofSpike): Adds a keyless Baidu SERP fallback for CJK web search queries, improving recall for Chinese, Japanese, and Korean searches.
*   **[#7820] fix(tui): wrap activity rows instead of clipping them** (azharpratama): Resolves the clipping issue described in #7813, implementing wrapping for tool failure and activity rows to improve readability.
*   **[#7821] (Implicit from context)**: While not listed in the PR list, the collective focus on extracting crates (#7869, #7866) and fixing rendering (#7820) indicates a push toward modularity and UI stability for the v0.10.7 release.

### 5. Feature Request Trends
The issue data reveals a strong shift toward **agent reliability and UX transparency**.
*   **Tool Orchestration Stability**: There is a high frequency of bugs surrounding `prune_context` (#7770, #7810). The community is demanding that tool discovery match tool dispatchability, and that operations have clear opt-outs or cache-safety guarantees.
*   **Session & State Management**: Issues #7769 and #7818 highlight a persistent pain point regarding session integrity on Windows, specifically the desynchronization of session JSON and checkpoints, and the demotion of skills via directory junctions.
*   **Purge & Context Control**: Issue #7808 underscores a desire for "safe" operations, where users want to preview the impact of `/purge` or context pruning before irreversible changes are applied.
*   **CJK & Localization Support**: Issue #7791 and PR #7833 indicate a focused effort to improve search and workflow capabilities for Chinese, Japanese, and Korean users, moving away from reliance on key-dependent scrapers.

### 6. Developer Pain Points
*   **Windows Environment Instability**: A recurring theme is the degradation of the TUI on Windows. This includes the "300+ git.exe processes" CPU saturation (#7809), the "silent demotion" of skills behind directory junctions (#7818), and the checkpoint memory exhaustion loop (#7794).
*   **Agent Tool Visibility vs. Functionality**: Developers report a frustrating gap where the model sees tools in the catalog (like `prune_context`) but cannot actually invoke them (#7770), leading to broken agent flows and "ghost tools."
*   **Rendering & Readability**: The TUI rendering engine is frequently criticized for clipping long outputs. Whether it is tool failure traces (#7813) or activity summaries (#7820), developers want text to wrap naturally without manual horizontal scrolling or ellipsis truncation.
*   **Lack of Preview for Destructive Actions**: The absence of a preview mode for `/purge` and context management forces users to risk data loss or unintended context removal, a significant friction point for long-running sessions.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*