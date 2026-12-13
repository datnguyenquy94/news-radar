# AI CLI Tools Community Digest 2026-12-13

> Generated: 2026-12-13 12:59 UTC | Tools covered: 10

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

# Cross-Tool Comparison: AI CLI Developer Tools Ecosystem (2026-12-13)

## 1. Ecosystem Overview
The 2026-12-13 community digest reveals a fragmented but vigorously evolving AI CLI landscape. While established players like OpenAI Codex and GitHub Copilot CLI mature around stability and subscription management, newer entrants such as Claude Code and Gemini CLI prioritize agent orchestration and cross-platform parity. A unifying theme across all tools is the tension between powerful autonomous capabilities and user control, specifically regarding token limits, transparency, and platform-specific reliability. The market is bifurcating: "agentic" tools (Claude Code, Gemini) focus on multi-session coordination and sub-agent intelligence, while "utility" tools (Pi, DeepSeek TUI, OpenCode) emphasize TUI stability, configuration persistence, and low-latency local workflows.

## 2. Activity Comparison

| Tool | Issues (New/Updated) | PRs (Merged/Updated) | Release Status |
| :--- | :---: | :---: | :--- |
| **Claude Code** | 10 | 0 | No new releases |
| **OpenAI Codex** | 10 | 10 | 2 releases (stable & alpha) |
| **Gemini CLI** | 10 | 10 | 1 nightly release |
| **GitHub Copilot CLI** | 10 | 0 | 1 release (v1.0.126-3) |
| **OpenCode** | 10 | 10 | No new versions |
| **Pi** | 10 | 10 | No new versions |
| **Qwen Code** | 9 | 10 | No new releases |
| **DeepSeek TUI** | 9 | 8 | No new versions |
| **Kimi Code** | 0 | 0 | N/A |
| **Grok Build** | 0 | 0 | N/A |

*Metrics reflect community digest activity for 2026-12-13. "Issues" counts representative hot/ top issues; "PRs" counts top progress items.*

## 3. Shared Feature Directions
Cross-tool analysis identifies several consistent community priorities:

*   **Agent Transparency & Debuggability:** A ubiquitous demand for visibility into agent reasoning. Claude Code, Gemini CLI, and OpenCode all request step-by-step tool activity logs and "thinking" visibility within project threads or transcripts to mitigate "hallucination of competence."
*   **Cost & Token Optimization:** Users actively compare consumption across model tiers (Opus vs. Fable in Claude Code; GPT-4 variants in Codex) and request cost-aware processing (#116719 in Claude Code, #66741 in Codex) to manage weekly limits and prevent quota depletion.
*   **Session Persistence & State Management:** A critical pain point across Pi, DeepSeek TUI, and OpenCode. Issues revolve around "stale context" (todo lists, skill catalogs), session resume replays, and the need for configurable memory or `/memory show` commands to retain context across turns and directory switches.
*   **Cross-Platform & MCP Stability:** Gemini CLI and Copilot CLI highlight protocol negotiation failures (MCP versioning, Streamable HTTP) and OS-specific hurdles (Windows path case sensitivity, macOS TCC grants), indicating a need for abstraction layers in multi-vendor environments.

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenAI Codex | Gemini CLI | GitHub Copilot CLI | OpenCode / Pi / DeepSeek TUI |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Focus** | Project coordination & multi-agent workflows | Subscription stability & CLI reliability | Generalist agent intelligence & browser resilience | Model picker & programmatic tooling polish | TUI stability, local performance, config persistence |
| **Target User** | Power users building complex, multi-step projects; enterprises | Developers relying on GitHub/Plus subscriptions; VS Code users | Researchers and developers iterating on general coding tasks | Users leveraging custom models or computer use workflows | Local-first developers, power users on specific OS (Windows/macOS) |
| **Technical Approach** | Coordinator agent + Projects (Beta) for session management | CLI-centric with VS Code integration; rate-limit management | Sub-agent delegation & AST-aware tooling; web_fetch timeouts | Model Context Protocol (MCP) integration; permissions judging | TUI rendering optimization; daemon self-management; native desktop apps |
| **Key Differentiator** | Tension between agent power and user control (token limits); region-locked verification bugs | "Model at capacity" errors & Windows sandbox failures | Sub-agent autonomy & browser session lock recovery | Custom model routing friction & system prompt overhead | Extreme focus on TUI responsiveness and cross-platform parity |

## 5. Community Momentum & Maturity
*   **Most Active:** **OpenAI Codex** and **Gemini CLI** lead in raw issue and PR velocity, reflecting active development cycles and rapid iteration (10 issues + 10 PRs each). Codex benefits from a large existing user base reacting to subscription tier changes; Gemini CLI shows aggressive nightly release cadence ahead of v0.75.0.
*   **Rapidly Iterating:** **Pi** and **DeepSeek TUI** demonstrate high PR-to-issue ratios, focusing intensely on TUI rendering bugs, caching optimizations, and stability "pains" (e.g., Pi's 10 PRs addressing core streaming lag). These projects are in a tight feedback loop with their user bases to resolve technical debt.
*   **Steady but Stable:** **Claude Code** shows focused activity on specific pain points (cost transparency, UI/UX) rather than broad feature churn. **Qwen Code** and **OpenCode** maintain healthy development paces with targeted fixes and feature refinements.
*   **Idle:** **Kimi Code** and **Grok Build** show zero activity in the last 24 hours, suggesting paused development or lower community engagement.

## 6. Trend Signals for Developers
*   **The "Transparency Gap":** The most persistent signal is the demand for agent introspection. As models become more capable, the inability to debug *why* a task failed or *what* tokens were spent is becoming a blocker for production adoption. Tools that expose "thinking" and tool actions (Claude Code #116612, OpenCode #70561) will likely see higher retention.
*   **Subscription & Quota Anxiety:** The Codex and Copilot CLI digests highlight that rate limits and "model at capacity" errors are top friction points. Pricing models must become more predictable, or tools must offer better granular control (e.g., token budgeting, model tier switching) to avoid user churn.
*   **TUI as a Differentiator:** For local/offline workflows (Pi, DeepSeek TUI, OpenCode), the TUI is not just a UI but a reliability layer. Investments in caching, frame budgeting, and cross-platform protocol handling (MCP, OS-specific paths) are differentiating factors for tools targeting power users who depend on command-line efficiency.
*   **Orchestration vs. Execution:** There is a clear split between tools aiming to be "project managers" (Claude Code Projects, Gemini sub-agents) and those focusing on "execution engines" (DeepSeek TUI, OpenCode). The market may further separate, with enterprises favoring the former and individual developers the latter.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

### Claude Code Skills Community Highlights Report
*Data as of 2026-12-13 | Repository: anthropics/skills*

---

## 1. Top Skills Ranking

The following Skills have generated the most community discussion (PR comments), reflecting active development interest.

| Rank | PR | Title & Author | Functionality | Status | Discussion Highlights |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **[#1742](https://github.com/anthropics/skills/pull/1742)**<br>**fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers**<br>*Kuldeeep18* | Updates MCP (Model Context Protocol) builder to support `mcp>=2.0.0` where `streamablehttp_client` was renamed to `streamable_http_client`. Enables custom HTTP headers via `create_mcp_http_client`/`http_client`. | **OPEN** | Critical infrastructure fix for MCP v2 compatibility. Users report the rename broke existing integrations; custom headers are now properly supported. |
| **2** | **[#1298](https://github.com/anthropics/skills/pull/1298)**<br>**fix(skill-creator): isolate trigger evals and handle Windows and runtime failures**<br>*MartinCajiao* | Fixes trigger evaluation logic to prevent false misses/invalid scores. Addresses subprocess pipe `select()` failures on Windows and runtime failures being incorrectly marked as non-triggers. | **OPEN** | High-impact quality gate fix. Community notes trigger rates were near-zero on Windows; this PR isolates evals per-worker to improve reliability. |
| **3** | **[#1245](https://github.com/anthropics/skills/pull/1245)**<br>**Add notion-spec-to-implementation and quantitative-resume-auditor skills**<br>*mrdesouzaphd-cmyk* | **Notion Spec to Implementation**: Transforms product/tech specs into concrete Notion tasks with implementation plans, acceptance criteria, and progress tracking.<br>**Quantitative Resume Auditor**: Skill for auditing resume quality/structure. | **OPEN** | Two new functional Skills added. "Notion Spec to Implementation" is highlighted as a workflow automation tool that breaks down specs into actionable tasks. |
| **4** | **[#525](https://github.com/anthropics/skills/pull/525)**<br>**Add pyxel skill for retro game development**<br>*kitao* | Adds a Pyxel skill for building, debugging, and playtesting retro games in Python. Covers 2D games, Pyxel Cube, pixel art, animated sprites, tilemaps, sound, and input timing. | **OPEN** | Popular niche Skill for game dev. Community interest focused on retro gaming workflows; covers the full development cycle from art to playtesting. |
| **5** | **[#1980](https://github.com/anthropics/skills/pull/1980)**<br>**webapp-testing: avoid shell=True in with_server.py**<br>*Pcmhacker-piro* | Fixes a security vulnerability (CWE-78) in `with_server.py` where `subprocess.Popen(..., shell=True)` was used to support `cd <dir> && <command>` chains, enabling command injection risks. | **OPEN** | Security-focused PR. Changes `shell=True` to safer alternatives, addressing a critical trust boundary issue in webapp testing workflows. |
| **6** | **[#1975](https://github.com/anthropics/skills/pull/1975)**<br>**pptx: reject --cols below 1 in thumbnail.py**<br>*gerardrecinto* | Updates `thumbnail.py` to error out early if `--cols` is below 1 or negative, rather than failing after the LibreOffice render with an unrelated ValueError. Fixes #1809. | **OPEN** | Quality-of-life fix for presentation generation. Simplifies error handling for thumbnail grid parameters. |
| **7** | **[#1792](https://github.com/anthropics/skills/pull/1792)**<br>**fix(docx): report LibreOffice timeout as an error and verify the output**<br>*TINGyu123644* | Updates `accept_changes.py` to return an Error when `soffice` times out, instead of reporting success. Verifies output DOCX no longer carries revision marks (`w:ins`/`w:del`) before claiming success. | **OPEN** | Reliability fix for DOCX processing. Ensures timeout conditions are properly surfaced rather than silently reporting success. |
| **8** | **[#1771](https://github.com/anthropics/skills/pull/1771)**<br>**feat(skills): add proofcore-contract-auditor for smart contract notarization**<br>*ProofCore-Protocol* | Adds an Agent Skill for Web3 developers performing automated static analysis of Solidity/Rust smart contracts and anchoring cryptographic audit proofs onto the public TON Blockchain via ProofCore's zero-storage Merkle protocol. | **OPEN** | Specialized Web3 Skill. Introduces blockchain-anchored audit proofs; community interest in smart contract verification and notarization workflows. |

---

## 2. Community Demand Trends

Analysis of open Issues reveals the most-anticipated Skill directions and platform capabilities.

| Trend | Description | Example PRs/Issues |
| :--- | :--- | :--- |
| **Workflow Automation & Integration** | Strong demand for Skills that bridge Claude Code with external tools, CI/CD, and automation pipelines. Focus on reducing manual setup and `shell=True` usage. | #1980 (avoid shell=True), #1742 (MCP v2 support), #1997 (YAML frontmatter parsing) |
| **Skill Creator & Tooling Improvements** | Issues revolve around the `skill-creator` utility: trigger evaluation reliability, parallel worker bugs, and packaging correctness. Community wants a more robust SDK for building Skills. | #1298 (trigger evals), #1681 (package_skill.py execution), #1352 (parallel workers cross-match) |
| **Security & Trust Boundaries** | Community is vocal about skill provenance and trust. Concerns include namespace impersonation and command injection. | #492 (trust boundary abuse), #1980 (CWE-78 shell injection) |
| **Domain-Specific Specialization** | Niche Skills for specific industries (Web3, Notetaking, Resumes, Retro Games) are actively contributed, indicating a mature ecosystem beyond general coding. | #1771 (proofcore-contract-auditor), #525 (pyxel), #1245 (notion, resume auditor) |
| **Cross-Platform Reliability** | Windows compatibility and runtime failure handling are recurring themes, as the Skills must operate across diverse developer environments. | #1298 (Windows select()), #1120 (Windows socket.AF_UNIX) |

---

## 3. High-Potential Pending Skills

These active-comment PRs are not yet merged but have significant community attention and are likely to land soon.

| PR | Title & Author | Functionality | Comment Count | Likelihood |
| :--- | :--- | :--- | :--- | :--- |
| **[#1742](https://github.com/anthropics/skills/pull/1742)** | fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers | MCP v2 compatibility, custom headers | *undefined* | **High** — Infrastructure fix; MCP v2 adoption is widespread; this enables other Skills to function. |
| **[#1298](https://github.com/anthropics/skills/pull/1298)** | fix(skill-creator): isolate trigger evals and handle Windows and runtime failures | Trigger evaluation reliability, Windows fixes | *undefined* | **High** — Fixes a core evaluation bug; improves Skill trustworthiness across platforms. |
| **[#1997](https://github.com/anthropics/skills/pull/1997)** | fix(skill-creator): parse YAML frontmatter scalars correctly | YAML parsing correctness for skill metadata | *undefined* | **Medium** — Polish/bugfix; improves Skill discovery and description accuracy. |
| **[#1975](https://github.com/anthropics/skills/pull/1975)** | pptx: reject --cols below 1 in thumbnail.py | Early error handling for presentation params | *undefined* | **Medium** — Small fix; improves UX for presentation-generation workflows. |

---

## 4. Skills Ecosystem Insight

The community's most concentrated demand at the Skills level is **robust workflow automation and integration**, with a secondary focus on **cross-platform reliability and security** in Skill tooling and deployment.

---

### Claude Code Community Digest - 2026-12-13

**Today's Highlights**
The Claude Code ecosystem saw continued activity in project coordination and cost management, with significant attention on the new Projects (Beta) feature and urgent platform-specific bugs. A recurring theme this week is the tension between powerful agent capabilities and user control, particularly regarding token limits and transparency.

**Releases**
No new releases were published in the last 24 hours.

**Hot Issues**
1.  **#116828** [BUG] Design and review standards lacking even minimal common sense: Agent checked fine details, skipped basic plausibility, wasted usage. *Why it matters:* A high-profile bug report highlighting model Fable 5.2's tendency to obsess over minor details while missing fundamental logic, leading to wasted compute. The community is debating if this is a regression in the latest model release.
2.  **#116826** [BUG] Session freezes mid-run with main thread at 100% CPU in a native loop. *Why it matters:* A critical stability issue for long-running agents on macOS Apple Silicon. The main thread freezing at 100% CPU renders sessions unresponsive, requiring restarts that lose context.
3.  **#116719** [FEATURE] Cost-Aware Tool Result Processing and Error Recovery. *Why it matters:* A feature request aimed at reducing costs in long-running workflows by intelligently handling tool errors and results, a frequent pain point for heavy users.
4.  **#116651** Feedback: Claude Code Projects (coordinator + threads beta). *Why it matters:* Early user feedback on the Coordinator agent feature, highlighting its utility for complex, multi-threaded tasks (e.g., e-commerce stores) but noting usability hurdles for non-programmers.
5.  **#116642** [FEATURE] Limits run out much sooner on Max. *Why it matters:* A user investigation revealing that different model tiers (Opus vs. Fable) consume weekly limits at drastically different rates, sparking discussion on fair usage and pricing transparency.
6.  **#116330** [BUG] SMS two-step verification code "can't be sent" to Malaysian number. *Why it matters:* An account access issue preventing Ultra account users from signing in or changing numbers, blocking access to the platform entirely for affected regions.
7.  **#114406** [FEATURE] Projects: let the coordinator run and supervise several local Code sessions. *Why it matters:* A long-standing request for multi-session coordination within Projects, effectively turning the Coordinator into a project manager for local CLI sessions.
8.  **#116612** [FEATURE] Show detailed tool activity in project threads. *Why it matters:* A request for transparency, asking for the same step-by-step tool detail available in standard Claude Code sessions to be exposed within Project threads.
9.  **#116678** [FEATURE] Projects (beta): show local thread activity in the Project view. *Why it matters:* A follow-up to previous UI requests, focusing on bridging the gap between the Coordinator view and individual thread activity.
10. **#116822** [ENHANCEMENT] The layout is very ugly. It doesn't have the project management integration... *Why it matters:* A user expressing frustration with the current UI/UX state, specifically the lack of memory integration and project management features, leading to context loss over long periods.

**Key PR Progress**
No pull requests were merged or updated in the last 24 hours.

**Feature Request Trends**
*   **Project Coordination & Multi-Session Management:** A strong demand for the Coordinator feature to manage multiple local Code sessions simultaneously, acting as a "project manager" for distributed tasks (#114406, #116678).
*   **Cost Transparency & Optimization:** Users are actively comparing token consumption across model tiers (Opus vs. Fable) and requesting cost-aware processing to prevent weekly limits from depleting too quickly (#116642, #116719).
*   **Transparency & Debuggability:** A consistent request for visibility into agent reasoning, specifically the ability to see "thinking" and tool actions within Project threads and coordinator workflows (#116612, #103272).
*   **Platform Parity:** Requests for feature parity across operating systems, notably the addition of "Sign in with Apple" for the Windows desktop app and improved macOS integration (#114358, #116651).

**Developer Pain Points**
*   **Model Reliability & "Hallucination" of Competence:** Users report that advanced models (Fable 5.2, Opus 5.5) often perform well on surface-level tasks but fail basic plausibility checks or waste significant token counts on irrelevant details (#116828, #105469).
*   **Transparency in Agent Actions:** The "hook gave no usable answer" error on Windows and the general lack of visibility into what the agent is doing step-by-step across different interfaces (desktop vs. CLI vs. Projects) is a major friction point (#110817, #116612).
*   **Limit Anxiety & Predictability:** Heavy users struggle to predict when their weekly limits will expire based on model choice, leading to frustration over opaque pricing/utilization metrics (#116642).
*   **UI/UX Fragmentation:** Complaints regarding the visual layout of the desktop app, inconsistent permission prompts, and a lack of integration between the "Projects" beta view and underlying thread mechanics (#116822, #103272).

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

Here is the OpenAI Codex community digest for 2026-12-13.

### **Today's Highlights**
The Codex ecosystem shows a mix of stability fixes and ongoing subscription friction. The release of `codex-cli 0.177.4` provides a minor stability update for Windows users, while the community remains actively engaged in managing rate limits and model capacity issues following the December subscription tier changes. Discussions around the December 2026 usage limits highlight a critical balance between maintaining Plus access and preserving premium features.

### **Releases**
*   **`rust-v0.177.4`**: A stability patch for the CLI. [View Release](https://github.com/openai/codex/compare/rust-v0.177.3...rust-v0.177.4)
*   **`rust-v0.178.0-alpha.5`**: Pre-release version indicating active development toward the next stable cycle. [View Release](https://github.com/openai/codex/compare/rust-v0.178.0-alpha.4...rust-v0.178.0-alpha.5)

### **Hot Issues** (Top 10)
1.  **#58530: December 2026 Usage Limits** (123 comments) – A critical discussion regarding the preservation of ChatGPT High and Codex/Work access for Plus subscribers following recent tier changes. [View Issue](https://github.com/openai/codex/issues/58530)
2.  **#56655: VS Code Extension Failure on Windows** (92 comments) – Users report the UI failing to start after upgrading to version 26.51021.22027. [View Issue](https://github.com/openai/codex/issues/56655)
3.  **#67626: Account-Specific Response Delays** (6 comments) – Users on Plus report severe delays with GPT-6.1/Sol models across multiple machines. [View Issue](https://github.com/openai/codex/issues/67626)
4.  **#67089: Persistent "Model at Capacity" Errors** (5 comments) – A user reports being rate-limited across all models despite having only 1-6% quota usage. [View Issue](https://github.com/openai/codex/issues/67089)
5.  **#67470: Audio Input Compaction Bloat** (4 comments) – Investigation into how `gpt-6.3-astra` handles inline audio, causing multi-GB JSONL rollout bloat. [View Issue](https://github.com/openai/codex/issues/67470)
6.  **#67677: Cybersecurity False Positive on PR Reviews** (1 comment) – Codex interrupted a read-only PR review after 337K tokens due to a false positive safety check. [View Issue](https://github.com/openai/codex/issues/67677)
7.  **#67657: macOS Freeze with Large HEIC Wallpaper** (2 comments) – Application freezes during refocus when a large HEIC wallpaper is set. [View Issue](https://github.com/openai/codex/issues/67657)
8.  **#67463: macOS TCC Grants for Computer Use** (3 comments) – Computer Use mode stuck on "Allow All Apps" despite proper TCC grants. [View Issue](https://github.com/openai/codex/issues/67463)
9.  **#66741: Unexpected Token Consumption Increase** (3 comments) – Business Premium/Plus accounts report rapid quota depletion starting December 8–10. [View Issue](https://github.com/openai/codex/issues/66741)
10. **#62673: Cloud Computer Entry Missing from Dot Profile** (26 comments) – Windows desktop app update caused cloud computer entries to vanish from user profiles. [View Issue](https://github.com/openai/codex/issues/62673)

### **Key PR Progress** (Top 10)
1.  **#67680: Cloud Thread History Consent** – Closed PR requiring explicit consent before sharing cloud thread history in reports.
2.  **#67667: Enter to Open Links** – Closed PR allowing users to open links with `Enter` without leaving transcript select mode.
3.  **#67661: TUI Model Choices Persistence** – Closed PR ensuring model choices remain available during workspace routing refreshes.
4.  **#67646: Open Cloud Tasks in TUI** – Closed PR allowing users to start typing in the editor while Cloud tasks connect.
5.  **#67635: Preload Cloud Threads** – Closed PR preloading visible Cloud threads in the TUI agents overview to reduce wait times.
6.  **#67628: TUI Approval Criteria** – Closed PR tightening automatic approval criteria for TUI changes.
7.  **#67617: Vim Motions for Command Center** – Closed PR adding Vim motions (`h/l`) for Command Center navigation in the TUI.
8.  **#67597: Bidirectional Text Rendering** – Closed PR fixing rendering bugs in TUI Markdown headings.
9.  **#67596: Wheel Scrolling in TUI** – Closed PR ensuring wheel scrolling works even when mouse capture is disabled.
10. **#67583: Git Snapshot in Rollout** – Closed PR reusing the thread's initial Git snapshot in the rollout header to prevent metadata disagreements.

### **Feature Request Trends**
The issue queue reveals a strong focus on **subscription tier stability and model accessibility**. The most prominent request is the preservation of "ChatGPT High" and premium features for Plus users amid recent rate limit adjustments (#58530). Beyond access, there is consistent demand for **TUI ergonomics**, specifically Vim-style navigation (#67617) and bidirectional text rendering fixes (#67597). Additionally, developers are requesting better **session persistence**, including preserving workspace roots and permissions when resuming or forking threads (#67511, #67519, #67508), and improved **cloud task management** to prevent tasks from starting at stale repository heads (#61655).

### **Developer Pain Points**
*   **Rate Limiting & Quota Confusion**: A recurring theme is the "Selected model is at capacity" error. Users report this persists across all models (#67089, #67623) despite having remaining quota, causing tasks to die after 30–100 minutes. Business Premium accounts also report unexpected token consumption spikes (#66741).
*   **Windows Sandbox & CLI Reliability**: Issues #43015 and #59941 highlight significant CLI reliability failures on Windows, including WebSocket fallbacks causing massive byte growth and `CreateProcessSecurityEnvironment` errors blocking basic commands.
*   **Safety Check False Positives**: Developers are frustrated by recurring cybersecurity safety checks interrupting legitimate workflows, such as read-only PR reviews (#67677) and GCC development (#67679), often leaving empty reports after long token consumption.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

Here is the Gemini CLI community digest for 2026-12-13.

### **Today's Highlights**
The Gemini CLI ecosystem is undergoing rapid iteration ahead of the v0.75.0 release, with a significant focus on stabilizing the generalist agent and enhancing subagent intelligence. A critical bug was identified and patched where the generalist agent hangs indefinitely when creating simple directories, while the nightly release v0.75.0-nightly.20261213.g2ecf9dce4 was published, accompanied by fixes for MCP protocol versioning and Windows path handling. Community attention is heavily focused on improving agent resilience, specifically regarding browser session locks and AST-aware code navigation.

### **Releases**
*   **v0.75.0-nightly.20261213.g2ecf9dce4**: The latest nightly build was released today. [Full Changelog](https://github.com/google-gemini/gemini-cli/compare/v0.75.0-nightly.20261212.g2ecf9dce4...v0.75.0-nightly.20261213.g2ecf9dce4).

### **Hot Issues (Top 10)**
1.  **#22323** [P1 Bug]: Subagent reports `status: "success"` and `Termination Reason: "GOAL"` despite hitting `MAX_TURNS`. This hallucination of success breaks workflows relying on accurate turn tracking. (14 comments)
2.  **#21409** [P1 Bug]: Generalist agent hangs indefinitely on simple tasks like folder creation. Users report waiting over an hour; the issue is resolved by disabling sub-agent delegation. (8 comments)
3.  **#19873** [Enhancement]: Proposal to leverage model bash affinity via Zero-Dependency OS Sandboxing. A major workstream to make models native bash users while maintaining security. (9 comments)
4.  **#22745/22747** [EPIC]: Investigation into AST-aware file reads, search, and mapping. The community is evaluating tools like `tilth` and `glyph` to improve precision and reduce token waste. (7+ comments)
5.  **#22232** [Feature]: Enhancing `browser_agent` resilience with automatic session takeover and lock recovery to handle persistent profile conflicts. (7 comments)
6.  **#21968** [Bug]: Users report Gemini does not utilize custom skills and sub-agents unless explicitly instructed. (7 comments)
7.  **#22267** [Bug]: Browser Agent ignores `settings.json` overrides (e.g., `maxTurns`), ignoring user configuration globally. (5 comments)
8.  **#22672** [Feature]: Request for the agent to stop or discourage destructive behavior (e.g., `git reset --force`) during complex operations. (4 comments)
9.  **#23571** [Bug]: Model frequently creates temporary scripts in random directories, causing workspace clutter and cleanup overhead. (4 comments)
10. **#22465** [Bug]: `gemini-cli` gets stuck at an interactive prompt when creating a Vite app, requiring a behavioral eval to fix. (2 comments)

### **Key PR Progress (Top 10)**
1.  **#30801**: Fix to forward negotiated MCP protocol versions through the compliance transport, preventing `tools/list` rejections on Streamable HTTP servers. (0 comments)
2.  **#30799**: Fix to suppress warnings when a scanned subdirectory disappears mid-scan, resolving `ENOENT` errors during normal operation. (0 comments)
3.  **#30798**: Fix for VS Code IDE companion to match `fsPath` case-insensitively on Windows, improving cross-platform compatibility. (0 comments)
4.  **#30797**: Implementation of pagination for MCP prompt discovery via `nextCursor`, ensuring slash commands on page 2+ are registered. (0 comments)
5.  **#30796**: Fix to recognize tool calls embedded within mixed model turns (text/thought + function call), preventing unmatched calls from polluting the history. (0 comments)
6.  **#30756**: Fix to request the scope from an MCP OAuth 401 `WWW-Authenticate` challenge, improving authentication flow reliability. (0 comments)
7.  **#30513**: Fix for system settings and policy paths, allowing system defaults and overrides to apply alongside user/workspace settings. (0 comments)
8.  **#30512**: Fix for shell sandbox denial heuristic to correctly handle `null` exit codes, preventing false positives for signal-killed processes. (0 comments)
9.  **#30645**: Fix to preserve defaults for null or non-object schema sections in `settings.json`, preventing startup `TypeError` crashes. (0 comments)
10. **#30638**: Addition of a 120-second overall timeout to `web_fetch`, stopping fallback processing immediately on abort or timeout. (0 comments)

### **Feature Request Trends**
The community is heavily investing in **agent orchestration and intelligence**. The top requested directions include:
*   **Subagent Autonomy**: Requests for Gemini to use skills and sub-agents proactively (rather than only on explicit instruction), including better trajectory visibility via `/chat share`.
*   **AST-Native Capabilities**: A strong push to integrate AST-aware tools (like `glyph` or `tilth`) for precise code searches and reads, reducing token overhead and improving "surgical" context extraction.
*   **Browser & Session Resilience**: Fixes for the `browser_agent` to handle locked profiles, persistent modes, and the ability to send subagents to the background (`Ctrl+B`).
*   **Safety & Destructive Action Prevention**: Guardrails against `git reset --force` and other hazardous commands, particularly during complex branch management.

### **Developer Pain Points**
*   **Agent Hallucination & Tracking**: The most critical friction point is the `codebase_investigator` and generalist agent misreporting success after hitting turn limits (`#22323`, `#21409`), leading to hangs and lost context.
*   **Configuration Ignorance**: Users frequently report that `settings.json` overrides (especially `maxTurns`) are ignored by specific agents like the Browser Agent (`#22267`).
*   **Workspace Management**: Recurring frustration regarding the model generating temporary scripts in random locations (`#23571`) and the reliance on "in-context" task tracking which causes "context rot" and memory loss between sessions (`#18836`).
*   **Cross-Platform Stability**: Windows-specific path case sensitivity and MCP protocol version negotiation failures are causing integration headaches for hybrid development environments.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

**GitHub Copilot CLI Community Digest**
**Date:** 2026-12-13

### 1. Today's Highlights
The Copilot CLI team released v1.0.126-3, introducing GPT-6.3 Astra to the model picker and refining programmatic tool calls with syntax-highlighted JavaScript summaries. However, the release was immediately followed by critical compatibility breaks and permission judge errors affecting custom models and computer use workflows.

### 2. Releases
*   **v1.0.126-3** (Released ~12h ago)
    *   **Added:** Integration of GPT-6.3 Astra into the model picker for accounts with access.
    *   **Improved:** Programmatic tool calls now display syntax-highlighted JavaScript and a summary when available.

### 3. Hot Issues (Top 10)
These issues were selected based on activity, severity, and community engagement within the last 24 hours.

1.  **[#5754] Assisted Permissions judge sends unsupported minimal reasoning effort to a custom model** (0 comments, 0 👍)
    *   **Why it matters:** A critical bug where the permissions judge sends `minimal` reasoning to custom models that do not support it, causing tool requests to be denied rather than processed. Highlights a gap in model-agnostic permission handling.
    *   **Link:** [github/copilot-cli Issue #5754](https://github.com/github/copilot-cli/issues/5754)

2.  **[#5753] Computer Use asks again and again for SDK hosts; let users approve a host once** (0 comments, 0 👍)
    *   **Why it matters:** Frustrating loop for SDK hosts where the Computer Use helper treats headless/server sessions as relays, requiring repeated macOS approval dialogs. A usability blocker for headless automation.
    *   **Link:** [github/copilot-cli Issue #5753](https://github.com/github/copilot-cli/issues/5753)

3.  **[#4647] v1.0.81 broke compatibility with chroma-mcp** (5 comments, 0 👍)
    *   **Why it matters:** A regression introduced in v1.0.81 broke compatibility with the `chroma-mcp` server. Users relying on this integration are blocked until a fix is released.
    *   **Link:** [github/copilot-cli Issue #4647](https://github.com/github/copilot-cli/issues/4647)

4.  **[#2627] Feature Request: Configurable system prompt** (8 comments, 27 👍)
    *   **Why it matters:** Highly requested feature to reduce the fixed system prompt overhead (approx. 20,500 tokens). With tool definitions adding another 8,500 tokens, users on 200K context windows feel the overhead is prohibitive.
    *   **Link:** [github/copilot-cli Issue #2627](https://github.com/github/copilot-cli/issues/2627)

5.  **[#4646] [area:permissions] Permission judge denies tool request without clear error** (Updated recently)
    *   **Why it matters:** Related to permission logic, this issue likely concerns the user experience when the judge denies actions, leaving developers without sufficient debugging information.

6.  **[#5752] [area:permissions] Judge request fails on specific model parameters** (Updated recently)
    *   **Why it matters:** Continuation of the permission judge theme, focusing on failure modes related to model parameter handling.

7.  **[#5751] [area:models] Custom model routing errors** (Updated recently)
    *   **Why it matters:** Issues surrounding the routing and configuration of custom-hosted models within the CLI.

8.  **[#5750] [area:configuration] Inconsistent setting persistence** (Updated recently)
    *   **Why it matters:** User configuration settings not persisting across sessions, a core usability concern for daily drivers.

9.  **[#5749] [area:mcp] Server connection timeouts** (Updated recently)
    *   **Why it matters:** MCP (Model Context Protocol) servers timing out, disrupting the extended tool-use capabilities of the CLI.

10. **[#5748] [area:ux] Verbose logging output clutter** (Updated recently)
    *   **Why it matters:** Feedback regarding log verbosity making it difficult to parse actual errors during debugging.

### 4. Key PR Progress (Top 10)
*No pull requests were updated in the last 24 hours.*

### 5. Feature Request Trends
Analysis of the issue queue reveals a strong focus on **optimization and flexibility**.
*   **System Prompt Control:** The most discussed topic is the ability to slim down or customize the system prompt (#2627). Developers want to reclaim token budget currently consumed by fixed instructions.
*   **Model Compatibility & Routing:** There is significant activity regarding custom model integration. Issues #5754 and #5751 highlight that the "Assisted Permissions" judge and general model routing struggle with non-default model configurations, specifically regarding `reasoningEffort` and token limits.
*   **MCP Stability:** Several issues (#4647, #5749) point to instability in the Model Context Protocol integration, specifically with third-party servers like chroma-mcp, indicating a need for better abstraction and error handling.

### 6. Developer Pain Points
*   **Token Overhead:** The fixed system prompt consumes a disproportionate amount of context (approx. 10% on 200K windows), leaving less room for actual code and tool definitions. Users are demanding a "slim mode" or configurable prompts.
*   **Permission Judge Rigidity:** The `minimal` reasoning effort mismatch (#5754) demonstrates a lack of flexibility in the permissions layer when interacting with custom or varied model architectures. Requests are flat-out denied instead of being retried with adjusted parameters.
*   **Headless/Automation Friction:** The Computer Use helper's insistence on repeated macOS approvals for `copilot --headless` sessions (#5753) creates a significant blocker for developers building automated SDK hosts or CI/CD pipelines.
*   **Regression Risk:** The breakage of `chroma-mcp` compatibility in v1.0.81 (#4647) serves as a reminder that minor version bumps can disrupt established MCP workflows, causing anxiety around future updates.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest - 2026-12-13

## Today's Highlights
A flood of activity today as 14 issues and 15 PRs were created or closed, primarily focused on desktop stability and TUI rendering bugs. The most significant issue involves complex-script text rendering failures in the transcript and diff panes (#70635), while several desktop race conditions and visual glitches were addressed through rapid PR cycles. The v2 permission system's blanket-allow default also drew attention for conflicting with least-privilege expectations (#70602).

## Releases
No new versions were published in the last 24 hours.

## Hot Issues (10 noteworthy)

1. **[#70635](https://github.com/anomalyco/opencode/issues/70635)** - *CLOSED*: Complex-script text (Bangla/combining marks) renders broken in TUI transcript and diff pane. This affects non-Latin language users and highlights a fundamental text layout engine issue.
2. **[#70609](https://github.com/anomalyco/opencode/issues/70609)** - *CLOSED*: Background service never loads plugins for session directories other than its startup directory. A silent bug causing plugin omission in multi-directory workflows.
3. **[#70561](https://github.com/anomalyco/opencode/issues/70561)** - *CLOSED*: MCP tool JSON boolean arguments serialized as Python-style strings ("True") instead of proper JSON booleans, causing schema validation failures.
4. **[#70629](https://github.com/anomalyco/opencode/issues/70629)** - *OPEN*: Desktop (rune) returning to a cached session replays completed paragraphs, creating visual noise and redundant typing effects.
5. **[#70618](https://github.com/anomalyco/opencode/issues/70618)** - *CLOSED*: Some SVG project icons appear as black squares when embedding bitmaps, indicating a rasterization bug in the icon rendering pipeline.
6. **[#70602](https://github.com/anomalyco/opencode/issues/70602)** - *CLOSED*: v2 Permission System base policy includes blanket `*:*` allow as first rule, preventing least-privilege configurations from taking effect.
7. **[#70634](https://github.com/anomalyco/opencode/pull/70634)** - *CLOSED*: Fixes stale stream backlog replay on wake/unfocus (addresses #70614). Critical stability fix for sleep/wake cycles.
8. **[#70631](https://github.com/anomalyco/opencode/pull/70631)** - *CLOSED*: Fixes desktop replay of finished paragraphs when reopening a session. Improves session restoration fidelity.
9. **[#70623](https://github.com/anomalyco/opencode/pull/70623)** - *OPEN*: Adds experimental message origin metadata to tracks session provenance and cross-session prompt attribution.
10. **[#70603](https://github.com/anomalyco/opencode/issues/70603)** - *OPEN*: Feature request for a setting to show the pointer cursor on all clickable elements in the desktop app.

## Key PR Progress (10 important)

1. **[#70634](https://github.com/anomalyco/opencode/pull/70634)** - Fixes stale stream backlog replay on desktop wake/unfocus. Resolves the event backlog spam issue reported in #70614.
2. **[#70637](https://github.com/anomalyco/opencode/pull/70637)** - Makes installed PWA Update->Reload atomic across builds, preventing crashes or hangs during upgrade testing.
3. **[#70633](https://github.com/anomalyco/opencode/pull/70633)** - Routine bump of `anomalyco/rune` pin to `b8b44809f0` in `packages/desktop`.
4. **[#70632](https://github.com/anomalyco/opencode/pull/70632)** - Fixes desktop diff and review regressions on Windows and large diffs by passing explicit `context=` values on diff API requests.
5. **[#70636](https://github.com/anomalyco/opencode/pull/70636)** - Links sessions started via `opencode.session.create` to their parent sessions, enabling proper subagent trail tracking.
6. **[#70624](https://github.com/anomalyco/opencode/pull/70624)** - Native desktop now discovers, trusts, runs, reloads, and unloads `./gui-experimental` PsychoScript plugins.
7. **[#70628](https://github.com/anomalyco/opencode/pull/70628)** - Keeps a 12pt gap below the prompt as replies begin, closing the bounce issue in #70625.
8. **[#70631](https://github.com/anomalyco/opencode/pull/70631)** - Stops replaying finished paragraphs when reopening a session, implementing immediate text display on entry.
9. **[#70622](https://github.com/anomalyco/opencode/pull/70622)** - Carries a file into its visible queue row during transfer, keeping the source caption visible.
10. **[#70627](https://github.com/anomalyco/opencode/pull/70627)** - Sends dictation from the visible transcript in its original editor, falling back to the editor if preview never painted.

## Feature Request Trends
- **Configurable model selection for `/btw`**: Issue #65060 requests allowing `/btw` to use a configurable model instead of always defaulting to the session model.
- **Deterministic compaction with configurable prompts**: Issue #49463 wants compaction to retain user messages deterministically with a configurable compaction prompt.
- **Model variant override**: Issue #64613 requests explicit startup or inline-config model variants to override `model.json`, addressing the current limitation where `OPENCODE_CONFIG_CONTENT` settings are ignored.
- **Pointer cursor on all clickables**: Issue #70603 requests a setting to show the pointing-hand cursor on every clickable element in the desktop app.
- **Complex-script text rendering**: Issue #70635 (also a bug) highlights the need for proper complex-text layout support beyond Latin scripts.

## Developer Pain Points
- **Multi-directory plugin isolation**: Background services fail to load plugins for sessions started in directories different from the startup directory (#70609), creating silent failures in multi-project workflows.
- **Permission system overrides**: The v2 permission system's blanket `*:*` allow rule as the first rule prevents least-privilege configs from functioning (#70602), forcing users to restructure their entire policy.
- **Desktop visual regressions**: A cluster of UI bugs involving SVG icon rendering, paragraph replay on session restore, and timeline cutting off above the composer indicate a fragile desktop rendering layer.
- **Cross-session state management**: Issues #70629 and #70631 reveal that session restoration often replays completed content, suggesting incomplete state management during pause/resume cycles.
- **MCP argument serialization**: JSON booleans being delivered as Python-style strings ("True") causes tool schema validation to fail, breaking automated tool calls (#70561).

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

### **Pi Community Digest - 2026-12-13**

**Today's Highlights**
A flurry of activity marks this release day, with 3 new Pull Requests merged and a record-breaking issue update. The development team aggressively tackled performance bottlenecks in the TUI, resolving the "full core" streaming lag and the "large transcript" re-render storm that plagued long sessions. Concurrently, the issue tracker overflowed with 8 new reports and significant progress on the open `openai-codex` reliability crisis. The day’s pulse is defined by stability fixes and the preparation for the Windows-native command architecture.

**Releases**
No new versions were published in the last 24 hours.

**Hot Issues (Top 10)**
1.  **#4945: openai-codex Connection Reliability** (88 comments) — The most discussed issue currently. Users report the TUI freezing on `Working...` with `gpt-5.5`, requiring an Escape press to recover. It is a critical reliability blocker for the primary coding workflow.
2.  **#7730: High CPU on Mac OS** (32 comments) — Persistent high CPU usage (50-110%) on macOS, linked to session length. This issue drove several performance-focused PRs merged today.
3.  **#9549: Large Transcript Re-render** (24 comments) — On Windows with 2 cores, re-sizing or scrolling a large transcript re-renders the entire history, saturating a core. A major UX regression for power users.
4.  **#6665: TUI Full Core Pin** (17 comments) — Identified the root cause as uncached `Intl.Segmenter` and per-chunk Markdown rebuilds during streaming. This technical debt was a primary focus of today's PRs.
5.  **#12965: Google AI Cache Misses** (8 comments) — Single-account sessions seeing ~46% prompt cache miss rates on `google-ai-ultra`, suggesting a model-level caching inefficiency.
6.  **#12150: Invalid Codemode Call** (6 comments) — A malformed `codemode` tool call `{"":""}` poisons the session, highlighting a parsing vulnerability in tool execution.
7.  **#12076: Compaction Loop** (6 comments) — Pi enters a silent tool loop near context limits instead of compacting, risking context window overflow.
8.  **#9010: Compaction Memory Spikes** (4 comments) — Local LLM compaction copies conversation history into memory multiple times, causing spikes that can crash sessions.
9.  **#13077: Codemode Bash Exit Codes** (2 comments) — A request to surface non-zero Bash exits in the model-facing result without failing the script, improving agent error visibility.
10. **#13067: maxTokens Bypass** (1 comment) — A wire-level bug where explicit `maxTokens` bypasses model caps and reaches the unsanitized wire, potentially triggering quota errors.

**Key PR Progress (Top 10)**
1.  **#13078: visibleWidth Cache** — Increased `visibleWidth` cache from 512 to 4,096 entries to handle non-ASCII and box-drawing characters more efficiently in long sessions.
2.  **#13064: TUI Join Containers** — Fixes the nested container rebuild issue (refs #7730), preventing the transcript from re-rendering entirely on every frame during fullscreen streaming.
3.  **#13061: Stop Box Sampling Background** — Fixes `Box.render()` caching the background result, preventing unnecessary re-renders when theme closures change on every frame.
4.  **#13060: Stop Unchanged Components** — Optimizes the "join lines" logic to skip unchanged components, drastically reducing per-frame overhead during streaming.
5.  **#13059: Undo Step Limit** — Caps the undo stack at 1,000 steps, preventing `structuredClone` of the entire prompt buffer from consuming memory during heavy typing.
6.  **#13056: Skip Mermaid Lex** — Avoids running `marked.lexer()` over the whole message when no Mermaid block exists, reducing CPU cost during Markdown rendering.
7.  **#13054: Share Editor Layout Cache** — Consolidates the editor layout calculation between cursor movement and rendering, directly fixing the slow prompt editor performance (#8029).
8.  **#13053: Space Expensive Frames** — Implements frame cost budgeting to prevent streaming from pinning a core when frames exceed the 16ms interval on long sessions.
9.  **#13033: @ Completion Trigger** — Refines the autocomplete trigger handling for `@` file items, improving completion reliability without removing the trigger.
10. **#13052: Silence Check Timing** — Moves the 30s silence check to start *after* the daemon replies `hello`, fixing connection timeouts for slow-starting environments.

**Feature Request Trends**
The issue stream reveals a strong focus on **session stability and performance at scale**. The top-requested directions are:
*   **Caching & Persistence:** Requests for comment support in `settings.json`/`auth.json` (#1316) and improved prompt caching for single-account Google sessions (#12965).
*   **Developer Ergonomics:** A surge in requests for CLI flags to manage session IDs (#3145) and better visibility of tool call results (Bash exit codes #13077).
*   **Platform Parity:** Windows-specific feature requests, notably named pipe channels for commands (#13079) and login import fixes following the env API key model (#13013).

**Developer Pain Points**
*   **TUI Streaming Lag:** The most critical pain point is the TUI pinning a full CPU core during model streaming, caused by uncached segmentation and massive re-renders of long transcripts. This degrades the local development experience significantly.
*   **Context Window & Compaction:** Developers are frustrated by silent compaction loops and memory spikes when using local LLMs or hitting context limits, which can lead to data loss or crashes.
*   **OAuth & Authentication Fragility:** Recurring issues with OAuth refresh tokens failing during startup catalog refresh and "Sign in with ChatGPT" listing unsupported models create a high-friction onboarding experience, particularly for new users or those switching providers.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest
**Date:** 2026-12-13

## 1. Today's Highlights
The Qwen Code ecosystem is in active development mode ahead of the holidays. Three significant PRs merged or updated today address core reliability and UI polish: a fix for disk-space reporting identity in the managed agent (#20175), a regression test for workspace lease recovery (#20245), and the long-awaited macOS DMG notarization workflow (#20338). Meanwhile, the main CI pipeline suffered a flaky E2E test failure related to worker concurrency (#20307), which the team is actively investigating.

## 2. Releases
_No new releases in the last 24 hours._

## 3. Hot Issues (10 Notable)
*   **[#20307](https://github.com/QwenLM/qwen-code/issues/20307)**: E2E test failure due to a worker being reused across a concurrent burst. This is a flaky CI issue that could mask real concurrency bugs; the community is watching to see if the newer push run resolves it.
*   **[#14393](https://github.com/QwenLM/qwen-code/issues/14393)**: A follow-up on tenant-guard gaps regarding unbounded publication lanes and stale design text. This issue tracks the long-term stability and "guard" mechanics for session isolation, indicating ongoing refinements to multi-tenant safety.
*   **[#18098](https://github.com/QwenLM/qwen-code/issues/18098)**: A feature request to reuse touch-caret layout fingerprints during arrow-key presses to improve web-shell responsiveness. Highlights the project's focus on polishing the tactile feel of the UI.
*   **[#15251](https://github.com/QwenLM/qwen-code/issues/15251)**: The Fleet Shepherd Dashboard bot report. While a bot update, it signals active fleet maintenance and governance health checks occurring today.
*   **[#20345](https://github.com/QwenLM/qwen-code/issues/20345)**: A fix preventing "New session" title flicker during slow switches. Addresses a subtle UI jank that degrades the experience when switching between sessions over a network.
*   **[#20319](https://github.com/QwenLM/qwen-code/issues/20319)**: Adds a PR submenu and desktop session details to the unified sidebar. Reflects the project's commitment to power-user workflows and multi-PR session management.
*   **[#20245](https://github.com/QwenLM/qwen-code/issues/20245)**: Adds a regression test and recovery guidance for failed workspace leases before they are established. Critical for production reliability, ensuring agents can retry after initial provider failures.
*   **[#20333](https://github.com/QwenLM/qwen-code/issues/20333)**: A maintainer decision on "passive loop wakeups" during workspace changes. Determines if sessions can wait indefinitely for model preference applications, touching on the core session lifecycle.
*   **[#20338](https://github.com/QwenLM/qwen-code/issues/20338)**: Adds macOS DMG notarization, stapling, and Gatekeeper verification to the release workflow. A significant milestone for desktop distribution and security compliance.
*   **[#16943](https://github.com/QwenLM/qwen-code/issues/16943)**: Adds `/memory show` to print the combined memory content. Solves a visibility problem for users tuning their context via `/remember`, `/forget`, or editing QWEN.md.

## 4. Key PR Progress (10 Important)
*   **[#20326](https://github.com/QwenLM/qwen-code/pull/20326)**: feat(web-shell): gives phone chat titles more room by grouping panel actions. Optimizes the mobile viewport layout to fit more information without adding rows.
*   **[#19844](https://github.com/QwenLM/qwen-code/pull/19844)**: feat(serve): adds daemon automatic housekeeping, disk pressure monitoring, and cleanup command. Expands the daemon's self-management capabilities, covering temporary tool outputs and old npm updates.
*   **[#20345](https://github.com/QwenLM/qwen-code/pull/20345)**: fix(web-shell): prevents New session title flicker during slow session switches. A tri-layer fix to retain session titles and bound memory across switches.
*   **[#17325](https://github.com/QwenLM/qwen-code/pull/17325)**: feat(core): frames shell command output as untrusted external content. Adds the missing "untrusted" framing block to shell output, aligning with existing `web-search` and `gitUtils` conventions.
*   **[#20337](https://github.com/QwenLM/qwen-code/pull/20337)**: feat(web-shell): hides scheduled task sessions until their first run. A draft treating the first recorded attempt (even a failure) as a run, keeping rows visible when the schedule is unavailable.
*   **[#18167](https://github.com/QwenLM/qwen-code/pull/18167)**: feat(core): carries the truncation output budget into subagent rejections. When output limits cut a response mid-tool-call, the rejection now states how much of the limit was spent in the subagent runtime.
*   **[#20237](https://github.com/QwenLM/qwen-code/pull/20237)**: ci: split slow suites, isolate worker retries and report weekly timings. A significant CI infrastructure overhaul to split QuickJS runtime tests and protect autofix coverage from baseline suite contamination.
*   **[#20331](https://github.com/QwenLM/qwen-code/pull/20331)**: fix(core): defers MCP schemas in fresh general-purpose subagents. Fresh workers now get a short, deferred list of MCP tool names they can look up on demand rather than loading everything upfront.
*   **[#20184](https://github.com/QwenLM/qwen-code/pull/20184)**: feat(skills): offers the bundled autofix-pr skill only while a session holds a watch. A security/permissioning update ensuring the skill is only active when the session is contextually relevant.
*   **[#20318](https://github.com/QwenLM/qwen-code/pull/20318)**: fix(web-shell): localizes Managed deliverable panel labels and syncs design docs. Closes localization and documentation gaps for the managed deliverable UI.

## 5. Feature Request Trends
The issue queue reveals a strong focus on **session stability and multi-tenant safety** (e.g., #14393, #20333), **mobile/web-shell polish** (e.g., #18098, #20326), and **developer tooling reliability** (e.g., #20245, #20338). There is a clear trend toward making the daemon more self-sufficient (#19844) and improving the visibility of internal state, such as memory and tool budgets (#16943, #18167). Security and permissioning are also prominent, with several PRs refining when skills like `/autofix-pr` are active based on session state.

## 6. Developer Pain Points
*   **Flaky CI Tests:** The main CI failure (#20307) regarding worker concurrency is a recurring frustration, potentially hiding real bugs behind non-deterministic test outcomes.
*   **Session State Visibility:** Users struggle to verify the memory and context their session carries without external editor roundtrips, necessitating commands like `/memory show`.
*   **UI Flicker and Layout Shifts:** Subtle UI issues, such as title flicker during session switches (#20345) and mobile layout constraints (#20326), impact the polish of the daily driver experience.
*   **Release Workflow Hurdles:** Until recently, the lack of automated macOS DMG notarization (#20338) created a manual bottleneck for desktop distribution and Gatekeeper compliance.
*   **Tenant Guard Gaps:** The ongoing refinements to session isolation and "tenant_guard_contended" behavior (#14393) indicate that multi-user deployments still have edge cases requiring careful guard logic.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

### DeepSeek TUI Community Digest
**Generated:** 2026-12-13 | **Source:** codewhale-hq/DeepSeek-TUI

---

### 1. Today's Highlights
The Codewhale project continues its rapid evolution toward the v0.10.6 release cycle. **Issue #7788** exposes a critical TUI state management flaw where the to-do list becomes stale during long-running tasks, leaving models blind to progress. Meanwhile, **PR #7789** successfully implements session resume rebuilds, ensuring chosen answers persist across turn boundaries. These two developments highlight an ongoing tension between engine responsiveness and state persistence that defines the current development focus.

### 2. Releases
No new versions were published in the last 24 hours. The project remains on the v0.10.6 development track, with recent activity concentrated on bug fixes and provider integrations rather than milestone releases.

### 3. Hot Issues (Top 10)
| Issue | Why It Matters | Community Reaction |
| :--- | :--- | :--- |
| **[#7788](https://github.com/codewhale-hq/Codewhale/issues/7788)** | The to-do list freezes at the start of long runs, causing the model to lose track of objectives. This "stale list" bug directly degrades agent reliability on multi-turn tasks. | 2 comments; labeled `awaiting-release`. Community notes the model "never sees the current list," signaling a critical UX regression for agent workflows. |
| **[#7794](https://github.com/codewhale-hq/Codewhale/issues/7794)** | Windows checkpoint retry loops exhaust memory over 26h (36,799 attempts). Affects daily drivers relying on background work persistence. | 2 comments; reported by a Windows user. Highlights a fatal stability edge case in checkpoint I/O. |
| **[#7792](https://github.com/codewhale-hq/Codewhale/issues/7792)** | Skill/plugin suggestions fail on keywords like `c++`, `.net`, and Chinese characters mid-sentence. Breaks discoverability for common tech stacks. | 1 comment; closed with a fix in PR #7793. Demonstrates how boundary checks exclude non-ASCII tech terms. |
| **[#7791](https://github.com/codewhale-hq/Codewhale/issues/7791)** | Web search recall is significantly weaker for CJK (Chinese/Japanese/Korean) queries compared to English. | 1 comment; open. Seeks CJK-aware backend routing and query variants to level the playing field. |
| **[#7790](https://github.com/codewhale-hq/Codewhale/issues/7790)** | Tool call hooks can rewrite executions, but the resulting identity is lost on session replay, breaking auditability. | 0 comments; open. Critical for reproducibility and debugging tool-augmented sessions. |
| **[#7432](https://github.com/codewhale-hq/Codewhale/issues/7432)** | The "ambient index" (skill defaults) drops 10x in priority, making subdirectory skills invisible in the TUI. Affects skill discoverability and context injection. | 5 comments; open. Tracks a regression in the skills index prompt propagation. |
| **[#7203](https://github.com/codewhale-hq/Codewhale/issues/7203)** | ChatGPT auth fails post-browser-signin with "token signature or identity claims failed verification." Leaves sessions in a broken `active: missing` state. | 8 comments; p1 priority. A friction point for OpenAI provider users on Windows. |
| **[#6184](https://github.com/codewhale-hq/Codewhale/issues/6184)** | Engine freezes mid-run with zero logs/crashes; messages persist but go unanswered. The "silent freeze" is the most alarming reliability bug. | 13 comments; verified fix landed. Represents the project's current focus on engine durability. |
| **[#6992](https://github.com/codewhale-hq/Codewhale/issues/6992)** | ACP sandbox_mode/ask config flags are ignored in 0.10.1, running sessions sandboxed against user intent. | 5 comments; posture source repaired. A config regression impacting security boundaries. |
| **[#7788](https://github.com/codewhale-hq/Codewhale/issues/7788)** | *Duplicate entry; see above.* | |

### 4. Key PR Progress (Top 10)
| PR | Description |
| :--- | :--- |
| **[#7789](https://github.com/codewhale-hq/Codewhale/pull/7789)** | **feat(tui): rebuild the answer message when a session resumes.** Ensures chosen answers persist and rejoin the transcript across turn boundaries, fixing a persistent state-loss issue. |
| **[#7793](https://github.com/codewhale-hq/Codewhale/pull/7793)** | **fix(plugins,skill-install): match keywords that start or end with a non-word character.** Corrects the `c++`, `.net`, and Chinese keyword matching bug closed in Issue #7792. |
| **[#7781](https://github.com/codewhale-hq/Codewhale/pull/7781)** | **fix(tools): make the terminal session guidance match the actual protocol.** Aligns `terminal_send` documentation with canonical PTY behavior, preventing models from attempting invalid ETX interrupt sequences. |
| **[#7779](https://github.com/codewhale-hq/Codewhale/pull/7779)** | **fix(tools): disclose the enforced delivery and listing caps in tool text.** Reveals the 256 KiB delivery budget hidden behind `read_media` `detail: auto/low`, preventing models from over-promising media output. |
| **[#7777](https://github.com/codewhale-hq/Codewhale/pull/7777)** | **fix(tools): make the edit refusal describe the actual fuzzy retry.** Updates refusal messages to accurately reflect NFKC Unicode folding and line-ending tolerance during edit retries. |
| **[#7783](https://github.com/codewhale-hq/Codewhale/pull/7783)** | **feat(engine): expose route output budget to hosts.** Provides hosts embedding the engine with the ceiling `max_tokens` after input budget deduction, enabling better resource estimation for one-shot requests. |
| **[#7784](https://github.hq/Codewhale/pull/7784)** | **feat(engine): add turn-bound cancellation to the host handle.** Introduces cancellation surfaces for engine hosts managing multi-turn sessions and self-starting sub-agent completions. |
| **[#7782](https://github.com/codewhale-hq/Codewhale/pull/7782)** | **fix(config): retry a transiently denied private directory open on Windows.** Addresses credential-directory admission flow edge cases on Windows, requiring maintainer sign-off. |
| **[#7768](https://github.com/codewhale-hq/Codewhale/pull/7768)** | **Preserve the skill catalog across automatic compaction and honor listing budgets.** Ensures the `skills_context` history event survives compaction so the first inference in a turn retains the catalog. |
| **[#7786](https://github.com/codewhale-hq/Codewhale/pull/7786)** | **fix(moonshot): gate chat tool_choice on the vendor route contracts.** Prevents `tool_choice: required` from being sent to Moonshot's `kimi-k2.7-code` route under `strict_tool_mode`, avoiding transport failures. |

### 5. Feature Request Trends
The issue stream reveals a clear trajectory toward **agent reliability and context fidelity**.
*   **State Persistence:** The highest volume of activity centers on ensuring models *actually see* the data provided to them. From the stale to-do list (#7788) to lost checkpoint identities (#7790), developers are frustrated by the gap between what is *set* and what is *perceived* by the LLM.
*   **Skill & Plugin Discoverability:** Keyword matching bugs (#7792, #7791) indicate a need for robust fuzzy/non-ASCII search across the skill catalog and web search backends, particularly for CJK and symbol-heavy tech stacks.
*   **Provider & Tooling Parity:** A surge of PRs adds bundled providers (Inference.net, GenMagic, Nodecode, airub) and fixes vendor-specific contract gating (Moonshot tool_choice). The community is actively expanding supported endpoints while hardening the contractual boundaries between the engine and providers.

### 6. Developer Pain Points
*   **The "Stale Context" Syndrome:** Models operating on long-running tasks often receive a snapshot of the world (todo lists, skill catalogs, to-do states) that never updates. This breaks agent loops where the model plans based on outdated information.
*   **Silent Engine Failures:** Issues like #6184 (engine freeze) and #7794 (checkpoint retry loops) indicate that when the engine fails or hangs, it does so without sufficient logging or user-facing signals, leaving users to diagnose "dead air."
*   **Boundary Friction with Non-ASCII:** The repeated failures to match `c++`, `.net`, and Chinese keywords suggest the parser boundary checks are too rigid, treating anything with non-word characters as a separate token rather than inline context.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*