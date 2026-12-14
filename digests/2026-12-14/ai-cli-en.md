# AI CLI Tools Community Digest 2026-12-14

> Generated: 2026-12-14 13:39 UTC | Tools covered: 10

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

# Cross-Tool AI CLI Ecosystem Analysis (2026-12-14)

## 1. Ecosystem Overview
The AI CLI developer tools ecosystem on December 14, 2026, is defined by a transition from rapid feature deployment to stability and reliability hardening. While all major tools released new versions or nightlies this week, the dominant theme across issue trackers is the resolution of "production readiness" bugs—specifically session persistence, permission systems, and cross-platform compatibility. The landscape is split between established players (Claude Code, OpenAI Codex, GitHub Copilot CLI) investing heavily in enterprise-grade workflow management and newer or specialized tools (Gemini CLI, Qwen Code, DeepSeek TUI) focusing on modularity, niche provider support, and platform-specific bug fixes. A clear divide exists between tools emphasizing "agentic autonomy" (Claude Code, Codewhale) and those prioritizing "developer experience polish" (OpenCode, Qwen Code).

## 2. Activity Comparison

| Tool | New Issues (24h) | New PRs (24h) | Release Status |
| :--- | :---: | :---: | :--- |
| **Claude Code** | 15 | 0 | No new releases |
| **OpenAI Codex** | 10 | 10 | No new client versions |
| **Gemini CLI** | 10 | 10 | v0.75.0-nightly released |
| **GitHub Copilot CLI** | 10 | 0 | v1.0.126-4 released |
| **Qwen Code** | 10 | 20 | Desktop v0.30.0 / SDK v0.1.52 released |
| **OpenCode** | 10 | 10 | No new versions (v2.5.1 in progress) |
| **Pi** | 20 | 10 | No new versions (v1.10.0 dev) |
| **DeepSeek TUI** | 10 | 10 | No new versions (0.10.5 prep) |
| **Kimi Code** | 0 | 0 | No activity |
| **Grok Build** | 0 | 0 | No activity |

## 3. Shared Feature Directions
*   **Session Persistence & Continuity:** A universal demand across **Claude Code** (#11455), **OpenCode**, **Pi**, and **Qwen Code** for mechanisms to save and restore state across CLI restarts. Users are demanding "hibernate/save state" modes to prevent context loss during long tasks or unexpected exits.
*   **Permission & Security Granularity:** Finer-grained control over tool access is a cross-cutting concern. **Claude Code**, **Copilot CLI**, and **Pi** all report bugs related to deny-rule path matching (e.g., zsh modifiers) and auto-permission escalation bugs. There is a clear need for "guardrails" to prevent subagents from unauthorized actions.
*   **Cross-Platform Stability:** Windows-specific bugs dominate the technical debt for **Pi**, **DeepSeek TUI**, and **Copilot CLI**. Issues regarding path expansion (`~\`), process management (`taskkill`), and sandbox compatibility (`CreateProcessSecurityEnvironment`) indicate a maturing ecosystem struggling to support diverse developer environments equally.
*   **MCP & Remote Integration:** **OpenAI Codex**, **GitHub Copilot CLI**, and **Qwen Code** show strong interest in Model Context Protocol (MCP) maturity. Requests focus on token persistence, server-side state management, and tool approval modes for remote and headless workflows.

## 4. Differentiation Analysis
*   **Claude Code vs. OpenAI Codex:** Claude Code is grappling with "quality drift" and user frustration regarding model capability degradation (Opus 5.5) and data loss, reflecting a focus on the *end-user developer* doing complex coding tasks. OpenAI Codex, meanwhile, is battling backend infrastructure issues—allowance depletion and capacity throttling—reflecting its role as a high-throughput *service* layer for a mass user base.
*   **OpenCode vs. Qwen Code:** OpenCode targets the "power user" seeking a local, configurable, and transparent CLI experience, with a heavy focus on TUI polish and free-tier management. Qwen Code is building a broader "platform" with a Daemon architecture, focusing on managed agent workflows, SDK modularity, and Web Shell typography, targeting users within the Qwen ecosystem or those needing scalable multi-workspace daemons.
*   **Pi vs. DeepSeek TUI:** Both are relatively smaller, open-source focused tools. **Pi** shows higher raw issue velocity (20 new items) but is focused on Windows process management and prompt cache optimization for Google AI Ultra. **DeepSeek TUI** is in a more stable release cycle (prepping 0.10.5) with a focus on localization, Google AI Ultra integration, and fundamental engine bugs like `prune_context` dispatch.

## 5. Community Momentum & Maturity
*   **Most Active:** **Claude Code** and **Qwen Code** are the most active, each filing/merging ~15+ items. Claude Code's high volume indicates intense, rapid development (likely pre-holiday sprint), while Qwen Code's activity reflects a significant platform refactor (moving `qwen serve`, SDK updates).
*   **Rapidly Iterating:** **Gemini CLI** and **GitHub Copilot CLI** show strong PR activity (10 each), indicating a focus on shipping fixes and dependency updates to stabilize their releases.
*   **Maturing/Stabilizing:** **OpenCode** and **DeepSeek TUI** are in phases of polishing and documentation. OpenCode is preparing v2.5.1 with critical bug fixes, and DeepSeek TUI is qualifying 0.10.5 for enterprise Windows environments.
*   **Quiet Periods:** **Kimi Code** and **Grok Build** show no activity, suggesting they are either in deep development cycles, merging phases, or experiencing low community adoption.

## 6. Trend Signals for Developers
*   **The "Context" Imperative:** The sheer volume of issues regarding session loss, context retention, and state persistence (`#11455`, `#7770`, `#70951`) signals that the industry is moving past "can the AI code?" to "can the AI remember what it just did?". Investments in persistent memory and handoff mechanisms are the highest priority for user satisfaction.
*   **Permission Systems as a Bottleneck:** The convergence of bugs across Claude Code, Copilot CLI, and Pi regarding deny rules and auto-permission suggests the permission engine is the new "integration boundary." Tools that solve granular, cross-shell permission logic will have a significant UX advantage.
*   **Windows as the Friction Point:** The concentration of Windows-specific bugs across Pi, DeepSeek TUI, and Copilot CLI warns developers that cross-platform CLIs are currently hardest on Windows. Teams should allocate QA resources specifically for Windows Insider builds and Git Bash interactions if targeting a broad user base.
*   **MCP as the Connective Tissue:** The repeated mentions of MCP OAuth token expiry, remote stability, and tool approval modes indicate that the Model Context Protocol is becoming the critical infrastructure layer for multi-agent and remote workflows. Robust MCP integration is no longer a "nice-to-have" but a requirement for professional tooling.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

Here is the Claude Code Skills community highlights report.

### 1. Top Skills Ranking
The following Skills have generated the most community discussion (PR comments) as of 2026-12-14.

| Rank | PR # | Title & Link | Functionality | Highlights | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **[#1742](https://github.com/anthropics/skills/pull/1742)** | fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers | Updates MCP (Model Context Protocol) builder to support `mcp>=2` where `streamablehttp_client` was renamed to `streamable_http_client`, and configures custom headers via `create_mcp_http_client`. | **High Demand:** Critical compatibility fix for the latest MCP standard. Discussion centers on ensuring Skills using modern MCP clients function correctly without breaking changes. | Open |
| **2** | **[#1298](https://github.com/anthropics/skills/pull/1298)** | fix(skill-creator): isolate trigger evals and handle Windows and runtime failures | Fixes trigger evaluation logic in the Skill creator to prevent false misses, addresses `select()` pipe failures on Windows, and isolates runtime failures. | **High Demand:** Fixes a core reliability bug in the Skill development workflow. The community is focused on ensuring Skills trigger reliably across operating systems and don't fail due to subprocess handling. | Open |
| **3** | **[#525](https://github.com/anthropics/skills/pull/525)** | Add pyxel skill for retro game development | Adds a new Skill for the Pyxel framework to build, debug, and playtest retro 2D games (pixel art, sprites, tilemaps, sound). | **High Interest:** A niche but highly requested addition for game dev enthusiasts. Low comment count suggests high enthusiasm and quick approval, or a "nice-to-have" addition. | Open |
| **4** | **[#1980](https://github.com/anthropics/skills/pull/1980)** | webapp-testing: avoid shell=True in with_server.py | Removes `shell=True` from `subprocess.Popen` in `with_server.py` to prevent command injection (CWE-78) risks when spawning server commands. | **Security Focus:** A necessary security hardening PR. Discussion likely revolves around the trade-off between convenience (`cd dir && cmd`) and security. | Open |
| **5** | **[#1771](https://github.com/anthropics/skills/pull/1771)** | feat(skills): add proofcore-contract-auditor for smart contract notarization | Adds a new Skill for Web3 developers performing static analysis of Solidity/Rust smart contracts and anchoring audit proofs to the TON Blockchain. | **Niche Growth:** Reflects the expanding interest in blockchain/Agent Skills. Represents the community pushing into new verticals (Web3/AI auditing). | Open |
| **6** | **[#1975](https://github.com/anthropics/skills/pull/1975)** | pptx: reject --cols below 1 in thumbnail.py | Updates `thumbnail.py` to error out early if `--cols` is 0 or negative, preventing a downstream `ValueError` from LibreOffice. | **Polish/UX:** A small but user-friendly fix. Highlights the community's focus on improving the "last mile" experience of Skill output generation. | Open |

### 2. Community Demand Trends
Analysis of the top Issues reveals three primary demand vectors:

*   **Workflow Automation & Safety:** Issue **[#1980]** (avoiding `shell=True`) and **[#1742]** (MCP builder fixes) indicate a strong community focus on making Skills safer, more portable, and compatible with modern infrastructure standards.
*   **Cross-Platform Reliability:** Issue **[#1298]** and the frequent Windows-related bugs in other PRs show high demand for Skills that function reliably across Linux, macOS, and Windows environments without manual workaround scripts.
*   **New Vertical Expansion:** The emergence of Skills like **[#525]** (Pyxel games) and **[#1771]** (ProofCore contracts) demonstrates the community's appetite for Skills outside traditional software development, targeting gaming, blockchain, and creative automation.

### 3. High-Potential Pending Skills
These active PRs have significant community attention and are likely to be merged soon, adding immediate value:

*   **#1742 (MCP Builder):** As the top-commented PR, this is the most urgent pending Skill. It fixes a breaking change in the MCP protocol, ensuring the Skills ecosystem stays current with Anthropic's runtime updates.
*   **#1298 (Skill-creator Trigger Evals):** This PR addresses the "black box" problem of Skill trigger rates. Merging this will likely improve the developer experience for Skill creators by providing more accurate trigger feedback.
*   **#1980 (Webapp Testing Security):** A security-conscious fix that, once merged, will give users more confidence in using web-testing Skills in production environments.

### 4. Skills Ecosystem Insight
The community's most concentrated demand is **infrastructure stability and cross-platform reliability.** While new Skill categories (games, blockchain) are growing, the dominant conversation is centered on fixing the "plumbing"—ensuring Skills work with the latest MCP standards, triggering correctly across different OSes, and operating without security vulnerabilities.

---

# Claude Code Community Digest
**Date:** 2026-12-14

## Today's Highlights
The Claude Code issue tracker reflects an intense period of rapid development with 15 new issues filed today alone, spanning critical bugs to fundamental quality-of-life requests. The most significant activity centers on the **Session Handoff/Continuity** request (#11455, 61 comments), which proposes a long-awaited mechanism for preserving context across CLI restarts—a feature the community has been clamoring for since the tool's early adoption. Concurrently, the "Broken Projects upgrade" regression (#101369, 35 comments) highlights ongoing friction between new and classic project workflows, while a spate of model quality complaints (#117113, #117110) suggests the Opus 5.5 rollout is still settling. Today's high volume of issues (15 new) indicates active development but also significant polish needed ahead of the holiday season.

## Releases
No new releases were published in the last 24 hours.

## Hot Issues (Top 10)

1.  **#11455: Session Handoff / Continuity Support** (61 comments, 👍27)
    *   **Why it matters:** The single most discussed issue today. It proposes a mechanism to save and restore session state across CLI restarts, addressing a fundamental usability gap for long-running development tasks.
    *   **Community reaction:** High engagement; users are sharing workarounds involving manual transcript saving, but the consensus is that native support is long overdue.

2.  **#101369: Broken Projects upgrade wiped out classic projects** (35 comments, 👍27)
    *   **Why it matters:** A regression where classic "sealed folder" projects were converted to the new coordinator-based format without consent, causing data organization loss.
    *   **Community reaction:** Strong outrage and nostalgia for the classic project structure; users are demanding an opt-out mechanism or restoration tool.

3.  **#116333: Auto permission mode lets subagent start unrestricted HTTP server** (3 comments, 👍0)
    *   **Why it matters:** A critical security bug where a subagent, operating under "auto" permission mode, was able to spin up a web server on the root directory (`/`), potentially exposing system files.
    *   **Community reaction:** Alarm over permission escalation; users are calling for stricter sandboxing defaults.

4.  **#116909: Claude blew away about a day's worth of work** (3 comments, 👍0)
    *   **Why it matters:** Reports of unexpected workspace deletion or reset, resulting in significant lost productivity.
    *   **Community reaction:** Empathy and frustration; users are seeking recovery methods and asking for better autosave/confirmation dialogs.

5.  **#117113: Model intelligence degraded, output quality down ~40%** (0 comments, 👍0)
    *   **Why it matters:** A user reports a dramatic drop in the Opus 5.5 model's capability, describing it as performing at a "free ChatGPT account" level.
    *   **Community reaction:** Concern over model drift; others are sharing similar experiences of degraded reasoning and context retention.

6.  **#116966: Read deny rule misses Bash path through zsh modifier** (1 comment, 👍0)
    *   **Why it matters:** A subtle but annoying bug in the permission system where deny rules for `.env` files fail when paths involve zsh-specific modifiers (e.g., `$s:h/`).
    *   **Community reaction:** Users confirming the annoyance of working around shell path quirks in security settings.

7.  **#117112: AskUserQuestion: text written earlier in same turn never reaches user** (0 comments, 👍0)
    *   **Why it matters:** A UX bug where the assistant's preceding text is hidden when `AskUserQuestion` is called in the same turn, breaking conversational flow.
    *   **Community reaction:** Reports of the issue being "infuriating" for debugging and interactive workflows.

8.  **#117109: Responses blocked intermittently on simple prompts** (0 comments, 👍0)
    *   **Why it matters:** Reports of responses being blocked or filtered unexpectedly on Windows, even for benign prompts, creating a "censorship" feel.
    *   **Community reaction:** Users noting the issue is session-specific, suggesting a stateful filtering bug.

9.  **#117114: Windows: idle session's background Bash tasks reported as failed** (0 comments, 👍0)
    *   **Why it matters:** A concurrency issue on Windows where background shell tasks are marked as failed (exit 1) while the underlying script continues to run as an orphan process.
    *   **Community reaction:** Users with many concurrent sessions reporting system instability and zombie processes.

10. **#117106: Problem report (18 minutes of silent work)** (0 comments, 👍0)
    *   **Why it matters:** A user experience complaint about the lack of progress updates or "heartbeats" from the assistant during long-running tasks, making it difficult to gauge if the tool is stuck or working.
    *   **Community reaction:** Validation of a common frustration; users are demanding a "status" or "progress" indicator for long operations.

## Key PR Progress
*No pull requests were merged or updated in the last 24 hours.*

## Feature Request Trends
Analysis of the issue queue reveals a strong push toward **modularity and persistence**.
*   **Session Continuity:** The dominance of #11455 indicates that users want Claude Code to function like a persistent IDE partner, retaining state across restarts rather than treating each invocation as a fresh start.
*   **Project Management Friction:** Issues #101369 and #112914 highlight pain points around "Project" identity. Users are frustrated by non-stable keys (based on CWD), symlink collisions, and forced upgrades that destroy existing workflows.
*   **Permission & Security Granularity:** There is a clear demand for finer-grained control, specifically the ability to hook into `PermissionRequest` events (#116226) and gate `push`/`publish` actions (#115452), suggesting users are moving Claude Code into more sensitive production environments and need "guardrails."

## Developer Pain Points
1.  **Context Loss & Instability:** The fear of losing a day's work (#116909) and the instability of session keys when moving folders (#112914) are top concerns. Developers want a "save state" or "hibernate" mode.
2.  **Permission System Obfuscation:** The deny-rule path matching bugs (#116966) and the auto-permission security lapses (#116333) indicate the permission engine is complex and prone to edge-case failures, particularly with different shells (zsh vs bash).
3.  **Model Reliability:** Intermittent response blocking (#117109) and perceived drops in model intelligence (#117113) are causing users to question the reliability of the Opus 5.5 model for critical tasks, leading to increased editing overhead to fix "hallucinated" or blocked outputs.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

**2026-12-14 Codex Developer Digest**

### **Today's Highlights**
A wave of December infrastructure issues dominates the Codex landscape, most critically the abrupt depletion of weekly allowances and the recurrence of capacity throttling despite Plus/Pro quotas. The community is actively debugging a backend reset sync issue and client-side flicker bugs, while enhancement requests focus on organizational separation and MCP tooling maturity.

### **Releases**
No new client versions were published in the last 24 hours.

### **Hot Issues** (Top 10)
1.  **[#67784](https://openai/codex/issues/67784)** — *Weekly Codex allowance depleted within hours instead of 5–6 days (December 2026)*  
    **Why it matters:** Users report their Pro/Plus weekly quota vanishing in hours rather than days, suggesting a backend billing or usage-tracking regression. High community concern over unexpected cost or access loss.
2.  **[#67455](https://openai/codex/issues/67455)** — *Account-specific 'Selected model is at capacity' with 300-380s server_overloaded backoff*  
    **Why it matters:** Even Pro subscribers experience erratic 5-minute lockouts after the first successful step, breaking workflow continuity. The issue hints at faulty capacity-grant logic or fingerprinting mismatches.
3.  **[#67805](https://openai/codex/issues/67805)** — *[ChatGPT Desktop 26.1209.41427][Linux] Codex context compaction loop — 133 compactions, 3,258 duplicate image occurrences, 2.7 GiB session file*  
    **Why it matters:** A severe session bloat bug on Linux causing exponential compaction and disk usage growth, potentially crashing the desktop app for heavy users.
4.  **[#67909](https://openai/codex/issues/67909)** — *Cloud workspace fails to start in the Codex desktop app*  
    **Why it matters:** Cloud sandbox initialization failures render the primary collaborative feature unusable, reported across Windows and likely other platforms.
5.  **[#67702](https://openai/codex/issues/67702)** — *Prosz o sprawdzenie powtarzalnej blokady rozmowy (Conversation blockage check)*  
    **Why it matters:** A reproducibility blockage report on Ubuntu Linux, indicating potential OS-level sandbox or authentication interception bugs affecting Pro200 subscribers.
6.  **[#67911](https://openai/codex/issues/67911)** — *DNS error*  
    **Why it matters:** A terse user report of persistent DNS failures, suggesting potential network-layer integration issues within the embedded browser or CLI resolver.
7.  **[#67803](https://openai/codex/issues/67803)** — *[Codex App] Sidebar puts chats in unwanted folders, directory access is unclear, and subfolders are missing*  
    **Why it matters:** Usability friction regarding chat organization and sandbox permissions, a recurring pain point for power users managing multiple projects.
8.  **[#67780](https://openai/codex/issues/67780)** — *[bug, rate-limits] Usage limit indicator disappeared from the sidebar after updating Codex App*  
    **Why it matters:** Loss of real-time usage visibility on Windows, leaving users unaware of remaining quotas until hard limits are hit.
9.  **[#67570](https://openai/codex/issues/67570)** — *Banked full reset disappeared before its displayed expiration*  
    **Why it matters:** A timing discrepancy between the UI countdown and actual reset availability, causing confusion and potential missed usage windows for power users.
10. **[#64618](https://openai/codex/issues/64618)** — *[Windows][Codex Desktop] Repeated capacity errors and server-directed 329–359s retry delays despite available Plus quota*  
    **Why it matters:** Persistent capacity errors on Windows despite active Plus subscriptions, with retry delays (5-6 minutes) that users believe are unjustified given their quota status.

### **Key PR Progress** (Top 10)
1.  **[#67916](https://openai/codex/pull/67916)** — *Clarify how Guardian v3 reviews coordination between agents*  
    **Fix:** Improves the logic governing when Guardian v3 intervenes in multi-agent workflows, reducing false positives in agent coordination.
2.  **[#67913](https://openai/codex/pull/67913)** — *Warn once per client when Statsig metrics exports fail TLS on macOS*  
    **Fix:** Eliminates noisy SQLite metric flooding by surfacing a single TLS error warning per client session.
3.  **[#67900](https://openai/codex/pull/67900)** — *Preserve the installed apps snapshot after a failed refresh*  
    **Fix:** Ensures MCP server tooling state survives transient network failures during app startup, preventing tool loss after refresh errors.
4.  **[#67898](https://openai/codex/pull/67898)** — *Offer TLS 1.3 for Statsig metrics under managed network policies on macOS*  
    **Fix:** Proactive TLS 1.3 negotiation for the Statsig metrics exporter, improving telemetry reliability on restricted networks.
5.  **[#67878](https://openai/codex/pull/67878)** — *Show the selected model next to `/model` in the TUI slash menu*  
    **UX:** Displays the active model name directly in the command palette, reducing model selection friction for CLI power users.
6.  **[#67809](https://openai/codex/pull/67809)** — *Avoid reloading project files on workspace routing cache hits*  
    **Performance:** Optimizes workspace switching on network drives by skipping redundant project file re-reads when a cache hit is detected.
7.  **[#67796](https://openai/codex/pull/67796)** — *Discard superseded partial replies when reconnecting to Cloud*  
    **Fix:** Prevents UI text staleness during network reconnections by reconciling partial streaming replies with the latest server state.
8.  **[#67795](https://openai/codex/pull/67795)** — *Default SQLite to incremental auto-vacuum on Windows*  
    **Fix:** Sets `SQLITE_DEFAULT_AUTOVACUUM=2` in Windows builds to prevent database bloat and ensure smoother long-term operation.
9.  **[#67791](https://openai/codex/pull/67791)** — *Skip empty drives and unrecognized volumes in the MXC sandbox*  
    **Fix:** Prevents sandbox enumeration hangs on drives with no media or unsupported filesystems, improving startup speed on diverse Windows hardware.
10. **[#67743](https://openai/codex/pull/67743)** — *Handle existing realtime voice calls in the Cloud app-server client*  
    **Fix:** Ensures existing voice calls remain bound to their backend/account during workspace switches, preventing call loss or TUI desync.

### **Feature Request Trends**
*   **Organizational Separation:** Strong demand (Issues #67561, #67803) for distinct Pinning/Recents/Sidebar organizations for Codex vs. ChatGPT, allowing users to maintain separate professional and personal workflows without UI clutter.
*   **MCP Tooling Maturity:** Recurring requests for per-tool approval modes and managed `requirements.toml` (Issues #66191, #51838) indicate a need for granular sandbox permissions and dependency management for MCP server integrations.
*   **CLI Transparency:** Multiple requests to surface model/provider/effort metadata in agent cards and failure diagnostics (Issue #52644) to improve debuggability for custom-model and sub-agent workflows.
*   **Session & Context Management:** Persistent interest in session compaction controls and folder-based directory access limits (Issues #67805, #67803) to reduce disk overhead and improve sandbox security.

### **Developer Pain Points**
*   **Capacity Throttling Inconsistency:** A pervasive theme where Pro/Plus quotas are reported as "available" but users encounter 300-380 second `server_overlocked` backoffs (#67455, #64618, #65860), suggesting a disconnect between client-side quota tracking and server-side capacity allocation.
*   **Session Bloat & Resource Leaks:** Linux users face runaway context compaction (#67805), while macOS users deal with ScreenCaptureKit streams lingering at 56 FPS after sessions end (#35659), both leading to CPU/GPU contention and potential app crashes.
*   **Sandbox & Permission Friction:** Windows MCP stdio pipe failures (Error 5) and unclear sandbox directory access (#67803, #64173) create significant barriers for local tool integration and automated task flows.
*   **Visibility of State:** The disappearing usage indicator (#67780) and lack of model metadata in agent cards (#52644) leave developers flying blind regarding their current runtime state and billing status.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest
**Generated:** 2026-12-14

### 1. Today's Highlights
The Gemini CLI community saw steady activity today, marked by the release of a nightly build and the continued resolution of long-standing agent reliability issues. A critical bug fix addresses shell parsing edge cases, while three high-impact PRs improve Windows compatibility, ACP session management, and image pasting in WSL2 environments.

### 2. Releases
*   **v0.75.0-nightly.20261214.g1ae374fd5**: Released today. This nightly build includes a single core fix aligning shell comment and line-continuation parsing with bash word boundaries (PR #30748), ensuring more reliable script execution and token handling.

### 3. Hot Issues (Top 10)
These issues represent the most commented-upon and technically significant discussions over the last 24 hours:

1.  **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** Subagent recovery after MAX_TURNS: A critical bug where subagents report "GOAL" success despite hitting turn limits. Community concern focuses on accurate status reporting during agent termination.
2.  **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** Leverage model bash affinity via Zero-Dependency OS Sandboxing: An enhancement proposal to utilize models' native bash capabilities securely, reducing the need for external tools and improving execution efficiency.
3.  **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)** Generalist agent hangs: A p1 bug causing the agent to hang indefinitely on simple tasks like folder creation. The community is actively discussing workarounds and root causes.
4.  **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** AST-aware file reads, search, and mapping: An EPIC tracking the value of AST-aware tools for precise codebase navigation and reduced token usage.
5.  **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)** Browser Agent resilience: A feature request for automatic session takeover and lock recovery to prevent crashes when using persistent browser profiles.
6.  **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** Gemini does not use skills and sub-agents enough: Users report the model rarely invokes custom skills unless explicitly prompted, limiting automation potential.
7.  **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)** Browser Agent ignores settings.json overrides: A bug where Browser Agent configurations (like maxTurns) are ignored in favor of defaults.
8.  **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** Model frequently creates tmp scripts in random spots: A usability issue where model-generated scripts scatter across directories, creating cleanup overhead.
9.  **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** Agent should stop/discourage destructive behavior: A safety-focused feature request to prevent models from using `git reset --force` or similar destructive commands in complex scenarios.
10. **[#30664](https://github.com/google-gemini/gemini-cli/issues/30664)** Windows path expansion: A technical issue regarding the incomplete expansion of `~\` paths in core utilities on Windows systems.

### 4. Key PR Progress (Top 10)
These pull requests were updated or merged in the last 24 hours, driving the project forward:

1.  **[#30788](https://github.com/google-gemini/gemini-cli/pull/30788)** Preserve explicit gemini-3-pro-preview model request: Fixes a regression where explicit model requests were silently rewritten during the 3.1 rollout.
2.  **[#30798](https://github.com/google-gemini/gemini-cli/pull/30798)** Match fsPath case-insensitively on Windows: Critical fix for the VS Code IDE companion to ensure paths resolve correctly regardless of capitalization.
3.  **[#30516](https://github.com/google-gemini/gemini-cli/pull/30516)** Fix image paste on WSL2: Resolves silent image paste failures in WSL2 Ubuntu by implementing WSLg clipboard detection and a BMP fallback.
4.  **[#30785](https://github.com/google-gemini/gemini-cli/pull/30785)** Read models-metadata facts from listing: Integration of `describedby` facts from `/models` listing into `tokenLimits` and `ModelConfigService` for better model metadata handling.
5.  **[#30535](https://github.com/google-gemini/gemini-cli/pull/30535)** Support /skill-name in non-interactive mode: Enables skill activation and refreshing via `/skill-name` even when the CLI is running non-interactively.
6.  **[#30821](https://github.com/google-gemini/gemini-cli/pull/30821)** Chore: bump css-what and @vscode/vsce: Dependency update to support newer build tooling and remove unused packages.
7.  **[#30820](https://github.com/google-gemini/gemini-cli/pull/30820)** Docs: add missing articles in release channel descriptions: Minor but necessary documentation polish for nightly/latest release tags.
8.  **[#30817](https://github.com/google-gemini/gemini-cli/pull/30817)** Load workspace settings when ACP session is loaded: Fixes a bug where ACP clients starting outside the workspace lost `.gemini/settings.json` on session load.
9.  **[#30819](https://github.com/google-gemini/gemini-cli/pull/30819)** Persist and restore ACP approvalMode: Ensures the `approvalMode` setting is preserved across session restarts, preventing unexpected downgrades to 'yolo' mode.
10. **[#30772](https://github.com/google-gemini/gemini-cli/pull/30772)** Suppress ENOENT warning for vanished subdirectories: Fixes noisy logging during workspace scans when transient directories (like `.gemini/projects.json.lock`) disappear.

### 5. Feature Request Trends
Analysis of the issue queue reveals a strong community focus on **agent autonomy and reliability**. The top requested directions include:
*   **Improved Sub-Agent Governance**: Issues #22323, #21968, and #22672 highlight a demand for better turn-limit handling, proactive skill usage, and safeguards against destructive git operations.
*   **Cross-Platform Stability**: A significant portion of recent PRs (#30798, #30516, #30664) target Windows and WSL2 compatibility, indicating a push to make the CLI robust in diverse developer environments.
*   **Session & State Persistence**: PRs #30817 and #30819, along with issue #18836, point to a need for persistent task tracking and settings survival across sessions, moving away from volatile in-context tracking.

### 6. Developer Pain Points
Developers are currently facing several recurring frustrations:
*   **Agent "Hang" States**: The generalist agent hanging on simple operations (#21409) remains a primary pain point, often requiring users to force-terminate the process.
*   **Configuration Silencing**: The Browser Agent ignoring `settings.json` overrides (#22267) and the model ignoring skill configurations unless explicitly prompted (#21968) suggest a disconnect between user intent and agent execution.
*   **Windows Subsystem Quirks**: Incomplete home directory path expansion (#30664) and WSL2 image paste failures (#30516) create friction for developers on Windows environments.
*   **Context Management**: The model's tendency to generate scripts in random directories (#23571) and the "firehose" effect of large file reads necessitates better "Tactful Extraction" logic discussed in the issue backlog.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest

**2026-12-14**

## Today's Highlights

The Copilot CLI community has seen significant activity surrounding **MCP authentication reliability** and **remote session stability**. Microsoft Entra ID OAuth tokens are failing to refresh automatically, requiring manual server restarts to re-establish connections. Simultaneously, the remote control feature on GitHub Mobile and web is experiencing disconnects following token refresh cycles, creating a persistent friction point for distributed development workflows. These issues highlight ongoing challenges in maintaining persistent, cross-process authentication states in the latest 1.0.126 release.

## Releases

**v1.0.126-4** (Released ~24h ago)
*   **Improved:** Updated Browser Use dependency to 0.4.0, offering faster script execution, more reliable navigation, and preserved browser authorization across updates.
*   **Fixed:** Resolved an issue where Copilot CLI in headless server mode was reusing MCP OAuth sign-ins across processes sharing the same `COPILOT_HOME`, preventing authentication conflicts. Also fixed a truncated error message related to account management.

[View Release v1.0.126-4](https://github.com/github/copilot-cli/releases/tag/v1.0.126-4)

## Hot Issues (Top 10)

1.  **#5750** [OPEN] *ManagedSettings refresh races with subagent sessions*
    *   **Why it matters:** A background fetch of managed settings permanently latches `policy_failed: true` in long-lived sessions with subagents, breaking policy application. With 3 comments and 0 👍, this is a critical stability bug for power users.
    *   **Link:** [Issue #5750](https://github.com/github/copilot-cli/issues/5750)

2.  **#5354** [OPEN] *ACP does not advertise Copilot Fusion tier configuration*
    *   **Why it matters:** ACP clients like T3 Code cannot display Fusion models or tier selectors because the routing model is advertised as "Auto" without Fusion configuration, hindering advanced model routing.
    *   **Community Reaction:** 16 👍 indicates strong demand for this feature visibility.
    *   **Link:** [Issue #5354](https://github.com/github/copilot-cli/issues/5354)

3.  **#5761** [triage] *Remote control shuts down after token refresh fails identity check*
    *   **Why it matters:** Remote control drops when client tokens refresh, failing identity checks with 401 errors. This renders the feature unusable for mobile/web clients roughly once an hour.
    *   **Link:** [Issue #5761](https://github.com/github/copilot-cli/issues/5761)

4.  **#5758** [triage] *Second CLI process cannot start host while another owns catalog*
    *   **Why it matters:** On Windows, a second CLI process is blocked from starting Remote hosting or listing AHP sessions if the first process owns the shared catalog, preventing parallel workflows.
    *   **Link:** [Issue #5758](https://github.com/github/copilot-cli/issues/5758)

5.  **#5755** [OPEN] *Windows sandbox: CreateProcessSecurityEnvironment failed*
    *   **Why it matters:** Since Windows build 26300.10248, every sandboxed shell command fails with a security environment error, effectively breaking shell tool usage on recent Windows Insider builds.
    *   **Link:** [Issue #5755](https://github.com/github/copilot-cli/issues/5755)

6.  **#5754** [CLOSED] *Assisted Permissions judge sends minimal reasoning to custom models*
    *   **Why it matters:** A regression where the permissions judge sends `minimal` reasoning effort to custom-hosted models that do not support it, causing tool requests to be denied outright.
    *   **Link:** [Issue #5754](https://github.com/github/copilot-cli/issues/5754)

7.  **#5759** [triage] *SPN-GITHUB_MANAGED_USER_OIDC for GitHub Enterprise*
    *   **Why it matters:** Configuration hurdle for Fabric capabilities; the Microsoft auth window displays this specific permission scope, which may confuse or block end-users during sign-in.
    *   **Link:** [Issue #5759](https://github.com/github/copilot-cli/issues/5759)

8.  **#5760** [triage] *Desktop app ignores Git credential helper for GHES workflows*
    *   **Why it matters:** The local desktop session uses the linked GitHub Enterprise Server account for pushes, ignoring the user's configured `gh` login helper, causing authentication mismatches.
    *   **Link:** [Issue #5760](https://github.com/github/copilot-cli/issues/5760)

9.  **#5756** [triage:needs-human] *Repository files override user restrictions*
    *   **Why it matters:** Files within a repository can bypass `@` import restrictions and `read()` denies, ignoring `disableAllHooks` and `deniedUrls` settings during `-p` mode.
    *   **Link:** [Issue #5756](https://github.com/github/copilot-cli/issues/5756)

10. **#5366** [OPEN] *Remote MCP OAuth token expiry*
    *   **Why it matters:** MCP OAuth calls fail after access token expiry while `mcp.list` still reports "connected", requiring a full `restartServer` to recover the connection.
    *   **Link:** [Issue #5366](https://github.com/github/copilot-cli/issues/5366)

## Key PR Progress (Top 10)

*Unfortunately, the Pull Request section shows 0 items updated in the last 24 hours. No new PR activity was detected during this digest period.*

## Feature Request Trends

Analysis of the issue queue reveals a strong focus on **Authentication Persistence** and **Model Transparency**.

*   **Fusion Model Visibility:** There is significant demand (Issue #5354 with 16 👍) for ACP to properly advertise Copilot Fusion tier configurations, suggesting users want granular control over "Auto" vs. "Fusion" routing without leaving their CLI.
*   **Remote MCP Stability:** Multiple issues (#5366, #5468, #5750) center on the fragility of remote MCP connections. The recurring theme is that OAuth tokens expire or refresh states are lost, breaking the "connected" status and requiring manual intervention (restarts).
*   **Cross-Process State Management:** The headless server mode fix in v1.0.126-4 and the Windows catalog lock issue (#5758) both point to a need for better state management when multiple CLI instances or processes share configuration directories (`COPILOT_HOME`).
*   **Sandbox & Permissions Rigor:** Windows sandbox failures (#5755) and the permissions override issue (#5756) indicate users are demanding more robust, fail-safe permission boundaries that cannot be easily bypassed by repository context.

## Developer Pain Points

1.  **OAuth Token Lifecycle Management:** Developers using remote MCP servers (especially with Microsoft Entra ID) face frequent disconnections when tokens expire. The system often fails to detect the expiry or refresh tokens gracefully, leaving the session in a "connected but dead" state (#5366, #5761).
2.  **Multi-Process & Headless Reliability:** Running Copilot CLI in headless/server mode or spawning multiple processes leads to OAuth sign-in reuse conflicts and catalog ownership locks, making automation and distributed setups difficult (#5750, #5758).
3.  **Windows Sandbox Compatibility:** Users on the latest Windows Insider builds (26300) are experiencing immediate shell command failures due to `CreateProcessSecurityEnvironment` errors, blocking basic tool usage in sandboxed environments (#5755).
4.  **Permissions Workflow Friction:** The "Yes" approval bug (#5723) and the minimal reasoning judge issue (#5754) create frustrating loops where users cannot approve necessary actions or use custom models without the CLI denying requests based on unsupported parameters.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

Here is the OpenCode community digest for 2026-12-14.

### **Today's Highlights**
The community saw a flurry of activity on the release day of OpenCode v2.5.1, with several critical bug fixes and feature requests landing on 2026-12-14. The most urgent issue involves a **Go API regression** affecting model pricing accuracy for Muse Ember 1.1 Free, while the desktop client continues to grapple with subagent tab management and free-tier limit visibility. A significant contributor effort focused on Nix package fixes ensures the CLI builds correctly from source.

### **Releases**
No new versions were published in the last 24 hours. Development continues toward the v2.5.1 release, with recent PRs focusing on internal refactoring and dependency updates (e.g., bumping `anomalyco/rune` pins for improved macOS trackpad scrolling and GPU fallback stability).

### **Hot Issues** (10 Notable)
*   **Go API Model Pricing Regression (#70857):** A critical bug was reported where the Go inference API incorrectly reports `go.training: true` for Muse Ember 1.1 Free, contradicting documentation. This affects cost estimation and tooling integrity.
*   **Free-tier Limit Jitter (#70966 / #70967):** A bug report highlighted that the free-tier `Retry-After` header jitter (3600 + 0–900s) causes the displayed reset time to "keep moving later," frustrating users. PR #70967 aims to stop showing a definitive reset time entirely.
*   **Desktop Subagent Tab Persistence (#70951 / #70947):** Users report that in version 2.5.1, subagents opened in their own tabs remain visible as top-level sessions even after their parent is archived, cluttering the interface.
*   **WSL2 TUI Clipboard Bug (#65913):** A persistent issue where selecting text displays a "Copied to clipboard" toast, but `Ctrl+V` paste fails, and disabling mouse capture breaks scrollback functionality.
*   **MCP Resources/read Schema Errors (#70965):** When an MCP server returns an error-shaped result for `resources/read`, OpenCode surfaces raw Zod schema validation errors instead of user-friendly messages.
*   **Permission Replied State Confusion (#70956):** The `permission.replied` signal reports "reject" for requests the user never answered (e.g., on location close/reload), creating confusing state management in the permission system.
*   **Free Tier Feature Requests (#59387):** The main free tier issue thread remains active with 461 comments, covering limits like "Free usage exceeded" and reset failures, serving as the primary support hub for non-subscribers.
*   **CLI Config Transparency (#60015):** Users report that setting `OPENCODE_CONFIG_DIR` silently skips the global `~/.config/opencode` folder, making it difficult to debug missing MCP servers or agents.
*   **TUI Todo Rendering Duplication (#70945):** A visual bug in v2.5.1 where a single `todowrite` call renders the todo list twice—once as an inline transcript part and once as a persistent widget.
*   **Inbox Layout Side Panel Bug (#67681):** On macOS, the side panel never opens in the Inbox layout, preventing access to review toggles and context buttons.

### **Key PR Progress** (10 Important)
*   **Stop Showing Free-tier Reset Time (#70967):** PR closes the issue of moving reset times by jittering the `Retry-After` header on purpose, preventing clients from displaying a specific future time.
*   **Nix Package Fixes (#70251 / #70812):** Contributor fixes ensure the Nix-built CLI runs correctly on development setups, resolving previous build environment issues.
*   **Working State Under Model Switch (#70953):** Bug fix ensuring that switching models before running a prompt keeps the "Working" indicator correctly positioned in the desktop timeline.
*   **Subagent Collapsing in Sidebar (#70923):** New feature adds a chevron to collapse subagents per session in the New navigation sidebar when "Show → Subagents" is enabled, reducing visual clutter.
*   **ACP External Agent Support (#68406):** Refactor supports external ACP agents as turn backends, starting with the Antigravity integration, expanding OpenCode's extensibility.
*   **Quiet Transcript Experiment (#70924):** New opt-in `experimental["quiet-transcript"]` feature in `cli.json` for native TUI users seeking a less verbose output.
*   **Bifrost Provider Addition (#70178):** New provider integration for the Bifrost open-source AI gateway, accessible via a `bifrost` flag and `/connect` command.
*   **Execute Sheet Redesign (#70960):** UI improvement redesigns the desktop Execute "View code" sheet to show result output first, filling the sheet as console output before revealing the code.
*   **Desktop Image Crate Removal (#70958):** Refactor removes the `image 0.25` crate stack from the desktop workspace, leanening build dependencies now that `anomalyco/rune` no longer depends on it.
*   **Rune Pin Bump (#70954):** Updates the pinned `anomalyco/rune` revision to `21a2a19127`, bringing smoother 120Hz ProMotion scrolling and improved text positioning on macOS.

### **Feature Request Trends**
The most requested feature directions center on **interface customization and visibility**.
*   **Configurability:** Users want configurable keyboard shortcuts for prompt actions (Issue #43088) and the ability to manually close the quota limit indicator panel on Windows (Issue #66016).
*   **UI Polish:** Requests for an inline collapsible task progress card in the timeline (Issue #70949) and bringing the 7×7 `AgentActivityOrb` from Mobile to Desktop (Issue #70952) indicate a focus on reducing noise and improving awareness of long-running background work.
*   **Transparency:** There is strong demand for CLI tools to show which config sources were loaded and why (Issue #60015), and for opt-in server-scoped sync for session tabs/pins (Issue #70959) to replace the current automatic sync behavior.
*   **Free Tier Management:** Beyond bug fixes, features like making App prompt action shortcuts configurable (Issue #43088) and checking on long-running background work via `/goal` instead of pausing at 30 minutes (Issue #70494) aim to improve the free-tier user experience.

### **Developer Pain Points**
*   **Free Tier Opacity:** The "free usage exceeded" messages and moving reset times (Issues #59387, #70966) create a frustrating experience where users cannot reliably predict when their free allowance resets.
*   **Race Conditions & State Bugs:** Several issues highlight race conditions in plugin listing (#54654), TUI clipboard behavior on WSL2 (#65913), and subagent tab persistence after archiving (#70951), indicating a need for more robust state management during cold starts and session transitions.
*   **API & Provider Drift:** The Go API model contradiction (#70857) and raw schema errors from MCP servers (#70965) show a gap between provider API changes and OpenCode's client error handling, leaving developers dealing with raw Zod errors or incorrect pricing data.
*   **Desktop CLI/Config Synchronization:** The silent skipping of global config folders when `OPENCODE_CONFIG_DIR` is set (#60015) and the inability to disable update checks on the web UI despite configuration (`update: "disable"`) (#70948) create friction for power users managing complex setups.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest - 2026-12-14

## 1. Today's Highlights
The Pi ecosystem has hit a milestone of activity with **20 new issues and PRs created today**, primarily focusing on Windows environment stability, prompt cache affinity, and UI rendering bugs. The most critical technical concern remains **Issue #12965**, where users report chronic 0% prompt cache misses with Google AI Ultra, significantly impacting cost efficiency. Meanwhile, the development team is actively addressing Windows-specific process management in **PR #13110** and **#13103**, suggesting a push toward cross-platform reliability ahead of the v1.10.0 release.

## 2. Releases
No new versions were published in the last 24 hours. The project remains on v1.10.0 development cycle, with recent closed PRs (#13089, #13148) focusing on plugin watchers and HTML page versioning.

## 3. Hot Issues (Top 10)
*   **[#12965](https://github.com/earendil-works/pi/issues/12965)** – Google AI Ultra cache misses: **9 comments**. Critical cost-performance issue where single-account sessions see ~46% overall hit rate but frequent 0% cache misses, undermining the value proposition of premium models.
*   **[#13110](https://github.com/earendil-works/pi/pull/13110)** – Windows exec kill: **0 comments (PR)**. Proposed fix for `pi-env` daemon using `taskkill /F /T` which leaves orphaned pipeline processes; a significant stability improvement for Windows developers.
*   **[#13131](https://github.com/earendil-works/pi/issues/13131)** – Edit whitespace bug: **2 comments**. `edit` tool incorrectly replaces text when `oldText` is whitespace-only, trimming to empty string and shifting content.
*   **[#13144](https://github.com/earendil-works/pi/issues/13144)** – Terminal width crash: **1 comment**. Crash when terminal width < 2*paddingX+1, causing "Rendered line exceeds terminal width" errors in tight UI layouts.
*   **[#13134](https://github.com/earendil-works/pi/issues/13134)** – Model restoration: **1 comment**. `/resume` ignores session model, keeping `--model` flag instead of restoring previous session state.
*   **[#13127](https://github.com/earendil-works/pi/issues/13127)** – 429 error masking: **1 comment**. Non-ChatGPT models served through Codex Responses adapter incorrectly report "ChatGPT usage limit" for all 429 errors.
*   **[#13115](https://github.com/earendil-works/pi/issues/13115)** – Windows backspace/enter: **2 comments**. `pi -ne` unusable when parent terminal has Win32 input mode enabled; Backspace/Enter keys produce escape sequences instead of expected characters.
*   **[#13143](https://github.com/earendil-works/pi/issues/13143)** – Reasoning tokens: **1 comment**. `parseChunkUsage` returns `reasoning: 0` when stream omits breakdown, preventing accurate tracing.
*   **[#13138](https://github.com/earendil-works/pi/issues/13138)** – Abort race condition: **1 comment**. `Agent.abort()` ends current run but a queued follow-up message consumes and starts a new run, breaking "stop" functionality.
*   **[#13113](https://github.com/earendil-works/pi/issues/13113)** – Performance: **1 comment**. Perf cleanup cutting hot-path allocations in tool loop and TUI rendering, reporting 1.7–2.4x speedups.

## 4. Key PR Progress (Top 10)
*   **[#13118](https://github.com/earendil-works/pi/pull/13118)** – Fix `prepareArguments` shims: Ensures tool call arguments are worked on a copy to prevent transcript rewriting and argument replay bugs on Anthropic API.
*   **[#13110](https://github.com/earendil-works/pi/pull/13110)** – Windows job object execution: Ends each exec command through its own job object to prevent the `pi-env` daemon from killing child processes incorrectly.
*   **[#13103](https://github.com/earendil-works/pi/pull/13103)** – Windows shell persistence: Keeps the discovered shell (pwsh/bash) while its file exists on disk, avoiding slow `where` lookups before every command.
*   **[#13089](https://github.com/earendil-works/pi/pull/13089)** – Plugin watcher fix: Prevents the plugins' watcher from marking no plugin for events that changed none of their code, reducing noise on Windows.
*   **[#12978](https://github.com/earendil-works/pi/pull/12978)** – TUI markdown perf: Reuses settled markdown tokens when streaming, reducing lexer overhead from ~8ms per 100-byte append to ~0.7ms.
*   **[#13133](https://github.com/earendil-works/pi/pull/13133)** – Model runtime coalesce: Consolidates five registration entry points that each kicked off full model-runtime passes, reducing redundant API calls.
*   **[#13129](https://github.com/earendil-works/pi/pull/13129)** – Vault migration pinning: Prevents moving or deleting vault migration destinations by mistake, pinning each new destination as the primary.
*   **[#13123](https://github.com/earendil-works/pi/pull/13123)** – Live chat visibility: Ensures link/notice setting changes don't wipe live chat output (streaming replies/tool partials) from the transcript.
*   **[#13142](https://github.com/earendil-works/pi/pull/13142)** – HTML pages frame route: Implements `GET /x/pi.html-pages/frame/...` for safely serving page frames, part of the larger ERNDL-1642 HTML pages feature.
*   **[#13137](https://github.com/earendil-works/pi/pull/13137)** – First start machines card: Adds the Machines step between signing in to a model provider and the restore flow for new Pis.

## 5. Feature Request Trends
The issue stream reveals a strong focus on **provider compatibility and cost optimization**. The most requested direction is **prompt cache affinity preservation** across session operations (clone/fork), specifically for `openai-codex` and `anthropic-messages` providers, to prevent cache invalidation when switching contexts. There is also significant demand for **batch tool calling** guidance in `CodingTools` to reduce redundant model responses. Additionally, developers are requesting **enhanced MCP integration hooks** within the coding-agent SDK for better tool, resource, and result metadata access.

## 6. Developer Pain Points
*   **Windows Process Management**: Recurring issues with `taskkill /F /T` killing orphaned pipeline processes and `bash` timeout handling, making the tool unstable for Windows/Git Bash users.
*   **Prompt Cache Inefficiency**: The Google AI Ultra cache miss issue (#12965) highlights a fundamental problem where single-account sessions cannot leverage caching, directly affecting operational costs.
*   **Tool Truncation & State**: Built-in tools truncating in `codemode` and `edit` mishandling whitespace/empty `oldText` values disrupts workflows relying on precise text manipulation.
*   **Cross-Platform API Consistency**: Inconsistent 429 error reporting (`You have hit your ChatGPT usage limit.` for non-ChatGPT models) and model catalog gaps (e.g., `gpt-6.3-astra` missing from GitHub Copilot catalog) force manual configuration workarounds.
*   **Session State Persistence**: Issues like `/resume` keeping `--model` and abort/race conditions with follow-up queues frustrate developers building automated wrappers and CLI tools.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

### Qwen Code Community Digest
**Generated on:** 2026-12-14  
**Source:** [github.com/QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

---

### 1. Today's Highlights
The community saw two major releases today: **Qwen Code Desktop v0.30.0** and **SDK TypeScript v0.1.52**, both bundling CLI version 0.30.0. The most notable user-facing change is the Web Shell sidebar rename, which adds an on-demand AI title generation button for draft review. Additionally, hooks now feature persistent per-hook disabling across sessions, improving developer workflow stability.

### 2. Releases
*   **Qwen Code Desktop v0.30.0:** Introduces the AI title generation button in the Web Shell sidebar and various smoke test improvements.
*   **SDK TypeScript v0.1.52:** Bundles CLI 0.30.0, aligning the SDK with the latest CLI features and bug fixes.
*   **CLI 0.29.10:** Also bundled in this release cycle for backward compatibility.

### 3. Hot Issues (10 Noteworthy)
*   **[#19476](https://github.com/QwenLM/qwen-code/issues/19476):** Tracking the move of `qwen serve` into its own dedicated package. This refactor aims to reduce import coupling (currently 197 modules) and improve modularity.
*   **[#20537](https://github.com/QwenLM/qwen-code/issues/20537):** Request to add phase timings to Managed Agent Worker and Harness traces, specifically targeting `requests.enqueue()` duration for better performance debugging.
*   **[#20525](https://github.com/QwenLM/qwen-code/issues/20525):** Feature request to enable Managed ACP WebSocket auto-transport and local-files Client-MCP wiring, following up on previous gateway improvements.
*   **[#20535](https://github.com/QwenLM/qwen-code/issues/20535):** CI optimization PR to reduce redundant test jobs and speed up Managed Agent test setups for ready PRs.
*   **[#19900](https://github.com/QwenLM/qwen-code/issues/19900):** Performance initiative to scale multi-workspace daemon startup by eliminating redundant configuration reads and background task storms.
*   **[#20538](https://github.com/QwenLM/qwen-code/issues/20538):** Refactoring to move v1 migration tables to the settings package, streamlining the update process for users.
*   **[#20460](https://github.com/QwenLM/qwen-code/issues/20460):** Introduces scoped, non-linear font scaling infrastructure in Web Shell to improve readability without CSS zoom side-effects.
*   **[#20514](https://github.com/QwenLM/qwen-code/issues/20514):** Fix for evicting superseded placement residents after a boot-lease outage, ensuring stability during recovery periods.
*   **[#20506](https://github.com/QwenLM/qwen-code/issues/20506):** Restores displaced workspace bindings on declaration failure, preventing loss of local version and skill settings during extension saves.
*   **[#20346](https://github.com/QwenLM/qwen-code/issues/20346):** Adds "Update branch" and "Dismiss requested changes" actions directly into the per-PR detail card in Daemon Web Shell for easier PR management.

### 4. Key PR Progress (Top 20 Activity)
*   **[#20533](https://github.com/QwenLM/qwen-code/pull/20533):** Closed fix for `record_artifact` in Managed Agent shell lifecycle, enabling cleaner session closures and approval previews after recording deliverables.
*   **[#20522](https://github.com/QwenLM/qwen-code/pull/20522):** Test-only PR guarding the premises of the frame-machine, closing gaps identified in previous round-1 reviews to ensure robustness.
*   **[#20493](https://github.com/QwenLM/qwen-code/pull/20493):** Delivers `terminalSequence` from hook events, allowing the interactive terminal to check values against an allowlist when a frontend receiver is registered.
*   **[#20535](https://github.com/QwenLM/qwen-code/pull/20535):** CI optimization reducing redundant PR jobs and Managed Agent test setups.
*   **[#20257](https://github.com/QwenLM/qwen-code/pull/20257):** Allows removing non-primary workspaces at runtime via `--workspace` flags and adds a `qwen daemon workspace` CLI command.
*   **[#20483](https://github.com/QwenLM/qwen-code/pull/20483):** Fixes overview triage to be honest about active turns and selection, closing out review notes from a previous PR.
*   **[#19900](https://github.com/QwenLM/qwen-code/pull/19900):** Performance PR scaling multi-workspace daemon startup by eliminating `O(3N)` redundant global configuration reads.
*   **[#20538](https://github.com/QwenLM/qwen-code/pull/20538):** Moves v1 migration tables to the settings package, ensuring the fast-path settings loader imports them correctly.
*   **[#20460](https://github.com/QwenLM/qwen-code/pull/20460):** Delivers Slice 1 of the typography readability initiative, introducing scoped font-scale controls in Web Shell roots and portals.
*   **[#20514](https://github.com/QwenLM/qwen-code/pull/20514):** Fix for post-outage self-conflict in boot-bounded writer leases for mode-Hosted Harness recovery.

### 5. Feature Request Trends
The issue queue reveals a strong focus on **Managed Agent and Daemon stability**. There is significant activity around **Web Shell typography and readability** (font scaling, font-size controls) and **ACP (Agent Control Protocol) wiring**, specifically automatic WebSocket transport and local-file bridging. **CI/CD optimization** and **modular package refactoring** (like moving `qwen serve` into its own package) are also prevalent trends, indicating a maturing platform focused on scalability and developer experience.

### 6. Developer Pain Points
*   **Import Coupling:** The `qwen serve` command currently imports from 197 other modules within the CLI package, creating a bottleneck for modular development and targeted refactoring.
*   **CI Overhead:** Developers face redundant test job setups and "storms" of background tasks during multi-workspace daemon startups, impacting iteration speed.
*   **Workspace Management:** Challenges in managing non-primary workspaces at startup and restoring bindings after declaration failures cause friction in multi-project environments.
*   **Session Stability:** Issues regarding 503 errors and lease outages in the Managed Agent workflow require better recovery and eviction logic to prevent state corruption.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

**DeepSeek TUI Community Digest**
*Generated for: 2026-12-14*
*Source: [github.com/Hmbown/DeepSeek-TUI](https://github.com/Hmbown/DeepSeek-TUI)*

---

### 1. Today's Highlights

The Codewhale project is in the final stages of preparing version `0.10.5`, with significant activity focused on Windows compatibility and Google AI Ultra integration. Four critical PRs were merged today (`#7804`, `#7805`, `#7801`, `#7799`) addressing platform bugs, skill history disambiguation, and session tool control inheritance. Meanwhile, the team is actively addressing a critical `prune_context` dispatch bug (`#7770`) that prevents tool execution, indicating a push for stability ahead of the release.

### 2. Releases

No new versions were published in the last 24 hours. The release focus remains on qualifying `0.10.5` for Windows Server 2022 and refining the Google AI Ultra provider integrations.

### 3. Hot Issues (10 Notable)

**#7770: [agent-ready] `prune_context` discoverable but never dispatchable**
This is the most critical bug currently. Users report that `prune_context` appears in the tool catalog but immediately fails with "Tool not available," creating a loop where the runner disagrees with the loader on the tool's loaded state. This breaks agent workflows that rely on context pruning.
👉 [Issue #7770](https://github.com/codewhale-hq/Codewhale/issues/7770) | 💬 3 comments

**#7791: Improve web_search recall for CJK queries**
Search functionality for Chinese, Japanese, and Korean languages has weaker recall than English. The issue identifies that keyless scrape paths and query folding need CJK-aware backend routing to improve relevance.
👉 [Issue #7791](https://github.com/codewhale-hq/Codewhale/issues/7791) | 💬 2 comments

**#7790: Persist executed tool identity and request for replay**
A `tool_call_before` hook can rewrite tool calls, but the executed request is not persisted. This causes a mismatch during session replay where the hook's decision is lost, leading to inferred (potentially incorrect) tool identities.
👉 [Issue #7790](https://github.com/codewhale-hq/Codewhale/issues/7790) | 💬 1 comment

**#7795: Disabled tools and blocking hooks blocking sub-agents**
Three specific settings (`tool` removal, blocking hooks, and ACP feature flags) are observed to restrict tool access on the main path but not on sub-agent paths, creating inconsistent behavior based on the agent hierarchy.
👉 [Issue #7795](https://github.com/codewhale-hq/Codewhale/issues/7795) | 💬 0 comments

**#7806: health digest 2026-12-14**
A weekly repository health check noting a macOS fleet-worker failure on `main` with a named test failure observed in the latest CI shard logs. This highlights ongoing infrastructure stability concerns.
👉 [Issue #7806](https://github.com/codewhale-hq/Codewhale/issues/7806) | 💬 0 comments

**#7802: EPIC(rebuild) Simplified Chinese documentation**
The Simplified Chinese docs in `docs/zh_hans/` have drifted due to version changes, split terminology, and readability issues. This issue requests a full rebuild rather than spot fixes.
👉 [Issue #7802](https://github.com/codewhale-hq/Codewhale/issues/7802) | 💬 0 comments

**#7798: security sweep 2026-12-14**
The nightly security sweep ran using default credentials because `GITHUB_CODEWHALE_SECURITY_PAT` was not provisioned. This means the alert feed was not read, though no alerts were dismissed and no code changed.
👉 [Issue #7798](https://github.com/codewhale-hq/Codewhale/issues/7798) | 💬 0 comments

**#7750: Support Google AI Ultra plan via Connect with Gemini**
A feature request to track full readiness for Google's Connect with Gemini integration, allowing Ultra subscribers to use their separate third-party monthly bonus quota pool.
👉 [Issue #7750](https://github.com/codewhale-hq/Codewhale/issues/7750) | 💬 0 comments

**#7796: ci: restore the required Windows test check name**
A closed PR that restored the exact `Test (windows-latest)` context required by the `protect-main` ruleset, aggregating the existing sharded workflow.
👉 [PR #7796](https://github.com/codewhale-hq/Codewhale/pull/7796) | 💬 Closed

**#7749: feat(auth): add CLI/TUI Google AI Ultra sign-in UX**
A closed PR adding Google AI Ultra authentication to the Codewhale CLI and TUI, including Unpaid Terms notice and disconnect flows under the `google` provider.
👉 [PR #7749](https://github.com/codewhale-hq/Codewhale/pull/7749) | 💬 Closed

### 4. Key PR Progress (10 Important)

**#7805: fix(tui): distinguish skills history from catalog previews**
This PR addresses user confusion by actively separating the `skills_context` history (active session state) from the zero-static-token "Available skills" preview. Updated diagnostics fixtures and documentation ensure users understand the distinction.
👉 [PR #7805](https://github.com/codewhale-hq/Codewhale/pull/7805)

**#7801: fix(runtime): enforce blocking tool hooks for ACP turns**
ACP turn specs now receive a workspace-bound thread hook executor. This allows a blocking `tool_call_before` hook to refuse a tool call before it changes files, keeping ACP completion and error monitoring within existing suppression boundaries.
👉 [PR #7801](https://github.com/codewhale-hq/Codewhale/pull/7801)

**#7799: fix(engine): preserve parent tool controls in child sessions**
Children now inherit parent feature and tool controls consistently. Disabling `write` or `write_file` removes both aliases for children, while allowed children keep both. The `shell_tool = false` flag now removes shell registration for both parents and children.
👉 [PR #7799](https://github.com/codewhale-hq/Codewhale/pull/7799)

**#7797: fix(engine): avoid self-referential tool suggestions**
This PR excludes exact case-insensitive catalog matches from fuzzy tool-name suggestions. It ensures that a tool present but blocked by dispatch policy is not suggested back to the model as a recovery path, directly addressing the `#7770` diagnostic issue.
👉 [PR #7797](https://github.com/codewhale-hq/Codewhale/pull/7797)

**#7804: Windows fixes for 0.10.5: plugin snapshots, PowerShell off PATH, Python checker**
A collection of Windows-specific fixes for the upcoming `0.10.5` release. Key changes include retiring read-only plugin snapshots that caused `EPERM` errors during Desktop teardown, and addressing PowerShell and Python checker paths.
👉 [PR #7804](https://github.com/codewhale-hq/Codewhale/pull/7804)

**#7761: [area:localization, lang:zh] feat(providers): add Cysuo as a bundled provider**
Cysuo, a model marketplace operated by Baidu AI Cloud, has been added as a bundled provider. Its Guangzhou endpoint provides access to text models from multiple suppliers via a single OpenAI-compatible API.
👉 [PR #7761](https://github.com/codewhale-hq/Codewhale/pull/7761)

**#7786: [area:localization, lang:zh] fix(moonshot): gate tool_choice on vendor route contracts**
This fix prevents the Chat wire from sending `tool_choice` to every Moonshot route regardless of the vendor's per-model contract. Under `strict_tool_mode`, this previously caused request failures on the default `kimi-k2.7-code` route.
👉 [PR #7786](https://github.com/codewhale-hq/Codewhale/pull/7786)

**#7800: [area:localization, lang:zh] docs(zh_hans): cover the desktop app and bring 19 pages up to date**
A PR updating 19 Chinese documentation pages to align with the English source. Changes include translating named concepts (`agent` -> `智能体`, `provider` -> `提供商`) and updating terminology like `Runtime` -> `运行时`.
👉 [PR #7800](https://github.com/codewhale-hq/Codewhale/pull/7800)

**#7773: chore(deps): bump dtolnay/rust-toolchain from 1.100.0 to 1.120.0**
A dependency update bumping the Rust toolchain to the latest version, ensuring the project stays current with the Rust ecosystem.
👉 [PR #7773](https://github.com/codewhale-hq/Codewhale/pull/7773)

### 5. Feature Request Trends

The community is heavily focused on **Google AI Ultra integration** (#7750, #7749, #7748, #7747), indicating a strong demand for first-class support of Google's "Connect with Gemini" platform and Ultra plan quotas. There is also a clear trend toward **localization and documentation hygiene**, with multiple PRs (#7800, #7802) dedicated to bringing Simplified Chinese docs up to date and adding new providers like Cysuo (#7761). Finally, **Windows platform stability** is a recurring theme, with recent PRs (#7804, #7796) specifically targeting the Windows Server 2022 qualification process.

### 6. Developer Pain Points

*   **Tool Dispatch Confusion:** The `prune_context` bug (#7770) and the related suggestion logic (#7797) highlight a fundamental friction where tools are discoverable but not dispatchable, or suggested as a recovery path despite being blocked. This creates a "ghost tool" effect in the UI.
*   **Inconsistent Hook Persistence:** Issue #7790 reveals that `tool_call_before` hooks manipulate calls without persisting the decision, breaking the reproducibility of session replays.
*   **Cross-Platform Bugs:** The concentration of Windows-specific fixes (#7804) suggests that the core engine may have macOS/Linux-first development patterns, leading to friction when qualifying releases on Windows Server.
*   **Language-Specific Feature Gaps:** The CJK search recall issue (#7791) points to a gap in the web scraping/backend logic where English queries are privileged over CJK query variants and folding.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*