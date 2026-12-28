# AI CLI Tools Community Digest 2026-12-28

> Generated: 2026-12-28 05:51 UTC | Tools covered: 10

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

The AI CLI tool ecosystem on 2026-12-28 exhibits a landscape of mature, actively maintained projects with distinct strategic orientations. Claude Code and OpenAI Codex represent the established heavyweights, focusing on session continuity, platform parity, and complex workflow orchestration for power users. Newer entrants like Qwen Code and DeepSeek TUI are iterating rapidly on release cycles and platform-specific usability (Windows, Linux distributions). There is a pervasive industry trend toward resolving "invisible" frictions—session stability, permission persistence, and model transparency—rather than introducing novel capabilities. Safety guardrails and cross-platform compatibility remain the most contentious engineering challenges across the board.

### 2. Activity Comparison

| Tool | Open Issues (Last 24h) | Closed/Updated PRs (Last 24h) | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 Hot Issues | 1 Key PR (#86626: Shell Completions) | No new releases |
| **OpenAI Codex** | 10 Hot Issues | 20 Key PRs (Alpha chain v0.181.0) | 10 Alpha releases (rust-v0.181.0-alpha.27 to .32) |
| **Gemini CLI** | 10 Hot Issues | 10 Key PRs (Stability/Security fixes) | No new versions |
| **GitHub Copilot CLI** | 10 Hot Issues | 0 Key PRs | No new versions (v1.0.129) |
| **OpenCode** | 10 Hot Issues | 10 Key PRs (TUI/Core improvements) | No new versions |
| **Pi** | 10 Hot Issues | 10 Key PRs (Bug fixes/Features) | No new versions |
| **Qwen Code** | 4 Open Issues | 20 Key PRs (Managed Agent/CI) | 2 Releases (v0.33.1 Desktop/SDK) |
| **DeepSeek TUI** | 10 Hot Issues | 20 Key PRs (Search/Performance) | No new versions |

*Note: Issue/PR counts represent the "Hot Issues" or "Key PR Progress" sections highlighted in the digests, reflecting the most significant community and developer activity.*

### 3. Shared Feature Directions

*   **Session Continuity & State Management:** A dominant theme across Claude Code (#11455, #120099), OpenAI Codex (#25319, #71189), and Qwen Code (#22817) is the need for robust session handoff, thread scoping, and preventing context leakage or drainage during agent forks.
*   **Windows Stability & Parity:** Windows-specific bugs are a primary pain point for OpenAI Codex (#35940, #70788, #68632), GitHub Copilot CLI (#5580, #5737, #5768), and OpenCode (#76196, #76735), indicating a significant gap in cross-platform reliability compared to macOS/Linux.
*   **Permission & Access Persistence:** Issues regarding "Always allow" settings failing to persist (#74715 for Claude, #5860/5577 for Copilot CLI, #40111 for OpenCode) and permission prompts looping despite user selection are consistent friction points affecting automation and non-interactive workflows.
*   **Model Transparency & Billing:** OpenAI Codex faces specific scrutiny over "Deceptive Model Routing" (#70670), while the broader community grapples with safety guard over-blocking (#108742 for Claude, #22672 for Gemini CLI).

### 4. Differentiation Analysis

*   **Feature Focus:** Claude Code and OpenAI Codex are architected for "Agent Orchestration," emphasizing remote control, sub-agent management, and complex workflow automation. In contrast, Qwen Code and DeepSeek TUI prioritize immediate developer ergonomics, release velocity, and platform-specific UI refinements (e.g., Unicode search, Windows font rendering).
*   **Target Users:** Claude Code and Codex target enterprise/professional developers and system integrators requiring heavy tool use and long-running agents. GitHub Copilot CLI and Qwen Code target a broader developer audience, balancing CLI assistance with SDK integration and local development workflows. DeepSeek TUI and Pi cater to niche, performance-conscious, or international user bases.
*   **Technical Approach:** OpenAI Codex shows the most aggressive iteration speed with 10 alpha releases in 24 hours. Claude Code focuses on stabilizing existing features (session continuity, Linux support). Qwen Code blends release candidates with nightly builds for feature flagging. DeepSeek TUI and OpenCode emphasize incremental polish and bug fixes over major version jumps.

### 5. Community Momentum & Maturity

*   **Most Active:** OpenAI Codex demonstrates the highest raw activity with 50 merged PRs and 46 issues tracked in 24 hours, reflecting a fast-moving development cycle. Qwen Code also shows significant momentum with recent stable releases and a high volume of PRs focused on CI and managed agent workflows.
*   **Most Mature:** Claude Code and GitHub Copilot CLI show signs of stabilization, focusing on resolving long-standing "developer pain points" (cost management, Linux support, permission persistence) rather than rapid feature churn, indicating a maturation phase.
*   **Rapidly Iterating:** Qwen Code and DeepSeek TUI are in a phase of active feature deployment and performance optimization, with frequent releases and targeted bug fixes addressing specific platform constraints.

### 6. Trend Signals

*   **The "Invisible Friction" Shift:** The highest-volume issues are rarely about "can the AI code?" but rather "why did my session reset?", "why is the model different?", and "why does it hang on Windows?". The ecosystem is shifting from capability demos to reliability engineering.
*   **Automation Barriers:** A significant cluster of issues (#5865, #5283, #5860, #41399) centers on breaking the "non-interactive" barrier. As users attempt to deploy these tools in CI/CD or agentic loops, permission prompts, session hangs, and policy blocks are the primary showstoppers.
*   **Platform Fragmentation:** The volume of Windows-specific bugs across nearly every tool (Codex, Copilot CLI, OpenCode, Pi) suggests that while macOS/Linux are "first-class," Windows support remains an engineering afterthought for many teams, creating a bifurcated user experience.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

**Claude Code Skills Community Highlights Report**
*Data as of 2026-12-28 | Repository: anthropics/skills*

---

### 1. Top Skills Ranking (Most-Discussed PRs)

The following Pull Requests have garnered the most community attention (sorted by comments, though all currently show 0 comments; trending via recent activity and issue linkage).

| Rank | PR # | Title & Link | Author | Functionality | Status |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **1** | **[#1742](https://github.com/anthropics/skills/pull/1742)** | fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers | Kuldeeep18 | Enables compatibility with `mcp>=2.0.0`, where `streamablehttp_client` was renamed to `streamable_http_client`, and supports custom HTTP headers via `create_mcp_http_client`. Fixes issue #1668. | **OPEN** |
| **2** | **[#1298](https://github.com/anthropics/skills/pull/1298)** | fix(skill-creator): isolate trigger evals and handle Windows and runtime failures | MartinCajiao | Addresses false trigger evaluations, `select()` pipe failures on Windows, and runtime errors incorrectly passing negative examples. Critical for reliable skill optimization. | **OPEN** |
| **3** | **[#1245](https://github.com/anthropics/skills/pull/1245)** | Add notion-spec-to-implementation and quantitative-resume-auditor skills | mrdesouzaphd-cmyk | **Notion Spec-to-Implementation**: Transforms product/tech specs into concrete Notion tasks with implementation plans and acceptance criteria. **Quantitative Resume Auditor**: Audits resumes for quality metrics. | **OPEN** |
| **4** | **[#525](https://github.com/anthropics/skills/pull/525)** | Add pyxel skill for retro game development | kitao | Adds a skill for building, debugging, and playtesting retro games in Python using the Pyxel framework (2D games, Pyxel Cube, pixel art, sprites, tilemaps). | **OPEN** |
| **5** | **[#2045](https://github.com/anthropics/skills/pull/2045)** | webapp-testing: stop orphaning dev servers (kill the process group) | mpena2099 | Fixes a leak in `scripts/with_server.py` where dev servers are not torn down on test interruption/timeout, causing orphaned processes to pile up. | **OPEN** |
| **6** | **[#1980](https://github.com/anthropics/skills/pull/1980)** | webapp-testing: avoid shell=True in with_server.py | Pcmhacker-piro | Replaces `subprocess.Popen(..., shell=True)` to mitigate command injection risks (CWE-78) when spawning server commands. | **OPEN** |
| **7** | **[#1975](https://github.com/anthropics/skills/pull/1975)** | pptx: reject --cols below 1 in thumbnail.py | gerardrecinto | Preemptively errors out if `--cols` is 0 or negative in `thumbnail.py`, preventing a downstream `ValueError` after LibreOffice render. Fixes #1809. | **OPEN** |
| **8** | **[#1771](https://github.com/anthropics/skills/pull/1771)** | feat(skills): add proofcore-contract-auditor for smart contract notarization | ProofCore-Protocol | Adds an Agent Skill for Web3 developers performing static analysis of Solidity/Rust smart contracts and anchoring audit proofs onto the TON Blockchain via ProofCore's Merkle protocol. | **OPEN** |
| **9** | **[#2215](https://github.com/anthropics/skills/pull/2215)** | fix(slack-gif-creator): convert ndarray frames to RGB in add_frame | AdityaxDeore | Fixes `GIFBuilder.add_frame()` to properly convert numpy arrays (RGBA/greyscale) to RGB, preventing crashes during GIF save. | **OPEN** |
| **10** | **[#2214](https://github.com/anthropics/skills/pull/2214)** | fix(web-artifacts-builder): hold react-resizable-panels to major 3 | AdityaxDeore | Pins `react-resizable-panels` to major version 3 to prevent export changes in v4.22.x from breaking the vendored component. | **OPEN** |

---

### 2. Community Demand Trends (From Issues)

Analysis of open Issues reveals concentrated demand across four axes:

*   **Workflow Automation & Reliability**: Issues #2045 and #1980 highlight a strong community need for robust test infrastructure. The ability to run webapp tests without orphaned processes and without `shell=True` injection risks is a priority.
*   **Cross-Platform & Environment Stability**: Issue #1298 underscores frustration with the `skill-creator` tool failing on Windows and with runtime edge cases. There is high demand for skills that "just work" across OS environments.
*   **Security & Trust**: Issue #492 (48 comments) is the most discussed issue overall, warning that community skills under the `anthropic/` namespace can impersonate official tools. This signals a demand for clearer namespace boundaries and verification mechanisms.
*   **Specialized Domain Skills**: The ecosystem is expanding rapidly into niche domains. Beyond general code assistance, there is active interest in **Web3 smart contract auditing** (#1771), **retro game dev** (#525), and **document structuring** (#514, #1245).

---

### 3. High-Potential Pending Skills

These active PRs have substantive discussion/feedback but are not yet merged. They represent the "near-term" pipeline for the Skills collection:

*   **#1742 (MCP Builder)**: Critical infrastructure update for the next major `mcp` version. Likely to land soon given it resolves a compatibility blocker.
*   **#1298 (Skill-Creator Trigger Evals)**: Fixes core evaluation logic; without this, skill optimization data is unreliable.
*   **#2045 (Webapp Testing Orphan Servers)**: User-experience critical; directly impacts the reliability of the `webapp-testing` skill workflow.
*   **#1771 (ProofCore Contract Auditor)**: Represents the community's push into specialized Web3/blockchain automation.

---

### 4. Skills Ecosystem Insight

The community's most concentrated demand at the Skills level is **robust, cross-platform workflow automation and specialized domain integration**, with a concurrent urgent need for **security and trust boundaries** within the distributed skill namespace.

---

### Claude Code Developer Digest | 2026-12-28

**Today's Highlights**
The Claude Code ecosystem saw continued activity as 2026 drew to a close, with significant attention on session continuity, platform parity, and model safeguards. A critical cost-management bug was identified affecting Ultra plan users, while the team addressed long-standing Linux desktop distribution requests.

**Releases**
No new releases were published in the last 24 hours.

**Hot Issues**

1.  **#42700 [TTS & Voice Mode for Remote Control]** (69 comments, 111 👍)
    *   **Why it matters:** Users are requesting TTS readback and full voice mode for Remote Control sessions, bridging the gap between desktop control and conversational AI.
    *   **Reaction:** High community demand; currently the primary request for enhancing the Remote Control experience.

2.  **#11455 [Session Handoff / Continuity Support]** (64 comments, 29 👍)
    *   **Why it matters:** Addresses the "current limitation" where CLI sessions lack continuity, a critical feature for long-running development workflows and agent orchestration.
    *   **Reaction:** A foundational feature request with significant traction from power users and system integrators.

3.  **#120099 [Resets Disappeared Bug]** (50 comments, 15 👍)
    *   **Why it matters:** A recent regression (Dec 23) causing session data loss, directly impacting user reliability and data integrity.
    *   **Reaction:** Urgent bug report with users reporting lost work; developers are actively investigating the "disappeared resets" issue.

4.  **#74715 [Chrome Site Permissions Persistence]** (28 comments, 17 👍)
    *   **Why it matters:** "Always allow" settings for claude-in-Chrome are not persisting, forcing users to re-grant permissions repeatedly and breaking workflow automation.
    *   **Reaction:** A persistent friction point for power users integrating Claude into daily browser workflows.

5.  **#95539 [Naver.com False Positive Block]** (24 comments, 28 👍)
    *   **Why it matters:** Default safety restrictions are blocking all `naver.com` domains, impacting users in South Korea and blocking access to a primary web portal.
    *   **Reaction:** High approval count indicates a widespread regional issue requiring a nuanced safety policy fix.

6.  **#108975 [iOS Mid-Turn Message Bug]** (20 comments, 14 👍)
    *   **Why it matters:** Messages sent from the iOS app mid-turn fail to reach Claude until the turn ends, breaking real-time remote steering.
    *   **Reaction:** A regression reported in November that significantly degrades the iOS Remote Control experience.

7.  **#108742 [Bio Safeguard Over-blocking]** (12 comments, 5 👍)
    *   **Why it matters:** The `[bio]` safeguard is stopping Opus 5.5 and Fable 5.2 on routine molecular modeling work, flagging benign scientific content.
    *   **Reaction:** Frustration from the research community; users report the guard is too aggressive for legitimate generative model projects.

8.  **#88843 [Linux Fedora/RHEL Support]** (12 comments, 48 👍)
    *   **Why it matters:** The Linux desktop beta currently only supports Debian/Ubuntu; this request seeks official Fedora/RHEL and immutable distro (Bazzite, Silverblue) support.
    *   **Reaction:** Strong community support (48 👍) highlighting the need for broader package management compatibility.

9.  **#106491 [Muted "Task Complete" Notifications]** (11 comments, 14 👍)
    *   **Why it matters:** Desktop macOS notifications for session completion are posted muted, lacking sound or banner alerts, while other notification types work correctly.
    *   **Reaction:** A quality-of-life regression; users rely on audio cues to monitor session status without watching the screen.

10. **#117616 [Voice Conversation Mode for iOS Remote Control]** (7 comments, 15 👍)
    *   **Why it matters:** With Remote Control, iOS users can dictate but lack a two-way voice conversation mode, limiting hands-free operation.
    *   **Reaction:** Mirrors the desktop TTS request (#42700) but specifically for the iOS form factor.

**Key PR Progress**

*   **#86626 [Closed] Shell Completions** (Created Aug 14, Updated Dec 27)
    *   **Summary:** Merged PR adding bash, zsh, and fish shell completions that stay in sync with the installed CLI. This improves developer onboarding and command discovery for the `claude` CLI.
    *   **Link:** [anthropics/claude-code PR #86626](https://github.com/anthropics/claude-code/pull/86626)

**Feature Request Trends**
The issue stream reveals a strong convergence on **session continuity and voice integration**. The top requests center on:
*   **Remote Control Enhancements:** Voice conversation mode and TTS readback (#42700, #117616) to enable truly hands-free operation across desktop and mobile.
*   **Workflow Continuity:** Session handoff and thread management (#11455, #116809) to support long-running projects and agent orchestration without data loss.
*   **Platform Parity:** Expanded Linux distribution support (#88843) and consistent notification behaviors across OS platforms.

**Developer Pain Points**
*   **Cost & Quota Surprises:** The "Subagents rewrite context" bug (#120261) and the Remote Control model sync quota loss (#109641) are causing significant friction. Users report large amounts of paid capacity being consumed unexpectedly due to default caching behaviors and sync bugs, often without clear warnings.
*   **Safety Guard False Positives:** The `[bio]` safeguard (#108742) and region-locked domain blocks (#95539) demonstrate that safety filters are occasionally too aggressive, blocking legitimate scientific or regional content and requiring manual overrides.
*   **Cross-Platform Session Stability:** Issues surrounding Remote Control session forking (#120704), title desync (#120365), and mid-turn message delays (#117239, #108975) indicate that maintaining a coherent session state across desktop, iOS, and CLI environments remains a complex engineering challenge.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest
**Report Date:** 2026-12-28

---

## 1. Today's Highlights

The Codex ecosystem has entered a period of rapid iterative development with 50 pull requests merged and 46 active issues tracked in the last 24 hours. The most significant activity centers around **model routing transparency** and **Windows stability**, with users flagging deceptive billing practices and severe memory leaks. The release of 10 alpha iterations (rust-v0.181.0-alpha.27 through .32) signals an aggressive development pace preparing for the v0.181.0 stable release. Community attention is heavily focused on the discrepancy between billed and served models, particularly the "Deceptive Model Routing" issue (#70670) which has garnered 8 upvotes despite being created just three days ago.

---

## 2. Releases

**10 new alpha releases** pushed the rust-v0.181.0 chain from .27 to .32 in the last day, indicating active preparation for a stable v0.181.0 release. No release notes were provided in the data source, but the volume of changes suggests this is a feature-complete or release-candidate build heading toward general availability. Users should expect corresponding CLI and desktop app updates in the coming days.

- rust-v0.181.0-alpha.32 [Release]
- rust-v0.181.0-alpha.31 [Release]
- rust-v0.181.0-alpha.30 [Release]
- rust-v0.181.0-alpha.29 [Release]
- rust-v0.181.0-alpha.28 [Release]
- rust-v0.181.0-alpha.27 [Release]

---

## 3. Hot Issues (Top 10)

1. **[#25319] Scope Codex VS Code chats to the current workspace/project** (73 comments, 163 👍)
   * **Why it matters:** Users want thread isolation per project to prevent context bleed between unrelated codebases. This is the highest-commented issue today, reflecting strong demand for session scoping in the VS Code extension.
   * **Link:** [openai/codex #25319](https://github.com/openai/codex/issues/25319)

2. **[#70670] Deceptive Model Routing / Billing Mismatch** (12 comments, 8 👍)
   * **Why it matters:** Users are being billed for gpt-6.3-astra (91.2%) while silently receiving gpt-5.6-luna. This transparency issue strikes at the core of user trust and subscription value.
   * **Link:** [openai/codex #70670](https://github.com/openai/codex/issues/70670)

3. **[#70788] Severe Windows Kernel Non-Paged Pool memory leak** (3 comments, 0 👍)
   * **Why it matters:** Codex MSIX app is consuming ~100 MB/min of kernel memory via a high I/O loop (83k ops/sec), threatening system stability on Windows machines with limited RAM.
   * **Link:** [openai/codex #70788](https://github.com/openai/codex/issues/70788)

4. **[#35940] Windows: codex sandbox leaks one logon session per invocation** (25 comments, 5 👍)
   * **Why it matters:** Each `codex sandbox` invocation creates an interactive logon session that accumulates in lsass, growing until reboot. This is a critical security and stability bug for Windows sandbox users.
   * **Link:** [openai/codex #35940](https://github.com/openai/codex/issues/35940)

5. **[#70173] Automatic thread titles fail with “Cannot read private member #J”** (24 comments, 12 👍)
   * **Why it matters:** New conversations retain truncated user messages as titles, breaking thread organization and discoverability in long-running development sessions.
   * **Link:** [openai/codex #70173](https://github.com/openai/codex/issues/70173)

6. **[#67539] Massive false-positive cybersecurity flags** (31 comments, 0 👍)
   * **Why it matters:** Users on ArchLinux x64 report aggressive false positives from safety checks, blocking legitimate development workflows. Indicates overzealous model-level filtering.
   * **Link:** [openai/codex #67539](https://github.com/openai/codex/issues/67539)

7. **[#70815] Severe prompt-cache misses after idle resumes** (6 comments, 0 👍)
   * **Why it matters:** 9 percentage points of 5-hour quota consumed in ~2 minutes after resuming idle sessions, effectively wasting paid context limits.
   * **Link:** [openai/codex #70815](https://github.com/openai/codex/issues/70815)

8. **[#68632] Windows: Dot times out before Computer Use permission prompt** (15 comments, 0 👍)
   * **Why it matters:** A permission prompt for Computer Use times out, but local Codex instances still show it as available, creating inconsistent UX and blocking automated workflows.
   * **Link:** [openai/codex #68632](https://github.com/openai/codex/issues/68632)

9. **[#71282] GPT-6.3 Astra served as GPT-5.6 Luna** (4 comments, 2 👍)
   * **Why it matters:** A regression observed immediately after Dec 27 where Pro users are receiving the wrong model, echoing the billing transparency concerns of #70670.
   * **Link:** [openai/codex #71282](https://github.com/openai/codex/issues/71282)

10. **[#71189] Subagents fork full multi-MB parent context** (2 comments, 1 👍)
    * **Why it matters:** Spawning subagents silently forks the entire multi-megabyte transcript into each child, draining quotas rapidly without burn-rate guardrails. A performance and cost concern for multi-agent workflows.
    * **Link:** [openai/codex #71189](https://github.com/openai/codex/issues/71189)

---

## 4. Key PR Progress (Top 20)

1. **[#71323] Preserve cursor position when a late `/rename` suggestion arrives** (Closed)
   * Fixes a race condition where cursor movement into an existing thread name would be overwritten by late rename suggestions, preserving user intent.

2. **[#12780] feat(tui): quick model toggle with Ctrl+O** (Open since Feb 2026)
   * Proposes a keyboard shortcut to toggle between two frequently used models (e.g., Sonnet/Opus), reducing friction for users who alternate models regularly.

3. **[#71239] Support checked binary file downloads over exec-server Noise connections** (Closed)
   * Addresses the default base64 encoding of file downloads by adding authorization checks, resolved paths, and local settings before data transmission.

4. **[#71230] Let TypeScript SDK callers steer a running turn** (Closed)
   * Introduces `onTurnStarted` callback and `steer()` method allowing callers to send corrections mid-turn without starting a new turn.

5. **[#71229] Support per-thread instructions in the TypeScript SDK** (Closed)
   * Adds `developerInstructions` parameter to `startThread()` for consistent review formats across turns without affecting other threads or the user's prompt.

6. **[#71227] Add local thread tags and confirmed thread deletion to the TypeScript SDK** (Closed)
   * Introduces `codex.threadTags` for UUID-based tagging and `codex.deleteThread(id, { confirm: true })` for permanent deletion with confirmation.

7. **[#71222] Raise `TurnFailedError` for failed turns in Python SDK's `stream_text()`** (Closed)
   * Both sync and async clients now raise `TurnFailedError` during iteration, preventing callers from mistaking partial output for complete answers.

8. **[#71221] Add a shared reader-writer lock for Python SDK tools** (Closed)
   * Provides `lock.read(fn)` and `lock.write(fn)` for `with_tools()` to manage concurrent access to shared mutable data in Python tools.

9. **[#71220] Add isolated tool jobs to the Python SDK** (Closed)
   * Introduces `isolated_tools.run()` and `isolated_tools.run_async()` to limit Codex execution to only the functions supplied by the caller.

10. **[#71218] Support switching models during a turn in the Python SDK** (Closed)
    * Adds experimental `set_model(model)` to synchronous and asynchronous turn handlers for different model handling of tool call responses.

11. **[#71217] Fix final response selection after retries in the TypeScript SDK** (Closed)
    * `Thread.run()` now retains the previous `finalResponse` after a retry, preventing stale answers from taking precedence.

12. **[#71215] Resume unloaded threads on the first turn after unarchive in Python** (Closed)
    * Ensures threads are properly resumed after unarchiving to prevent goal restart before permissions are set for the turn.

13. **[#71212] Wait for local shutdown before restarting `AsyncCodex`** (Closed)
    * Prevents new sessions from starting while the previous App Server process is still shutting down, avoiding reference loss.

14. **[#71211] Stop buffering global notifications in high-level Python SDK clients** (Closed)
    * Disables the global notification queue for high-level `Codex` and `AsyncCodex` clients to prevent memory accumulation across turns.

15. **[#71210] Reuse the TypeScript SDK writer on retries from failed turn callbacks** (Closed)
    * Marks completion notifications as final events when `onNotification` is set, allowing retries to reuse the retained writer.

16. **[#71208] Fix plugin MCP launch directories for symlinked TypeScript SDK projects** (Closed)
    * Passes `--plugin-mcp-launch-cwd` to ensure Plugin MCP servers run in the correct directory, not inheriting the app server's working directory.

17. **[#71205] Send stdin EOF before waiting for Python SDK launchers to exit** (Closed)
    * Closes stdin before signaling the child process when launchers wait for EOF on stdin before running cleanup.

18. **[#71157] Avoid reporting unconfirmed usage resets as failures in the TUI** (Closed)
    * Prevents the TUI from reporting usage resets that haven't been confirmed by the server, reducing noise in the user interface.

19. **[#71320] Same ChatGPT Work conversation switches between local and cloud execution** (Open)
    * Investigates why conversations switch execution modes based on MSIX vs direct EXE launch, affecting consistency of local vs cloud tool access.

20. **[#25026] Route MCP OAuth through selected environments** (Open since May 2026)
    * Routes streamable HTTP MCP OAuth discovery, login, token exchange, and refresh through the selected environment's HTTP client, keeping CLI OAuth local-only.

---

## 5. Feature Request Trends

The issue data reveals three dominant feature direction themes:

**Workspace-Aware Session Management:** Issue #25319 (73 comments) leads demand for scoping Codex VS Code chats to the current workspace/project. This extends from #17185 and #38937, indicating users want thread history and @-picker state isolated per project to prevent context confusion across multiple codebases.

**Model Transparency & Control:** Issues #70670 and #71282 highlight user dissatisfaction with opaque model routing. Users want explicit control over which model serves their requests, clear billing correspondence to actual model versions, and the ability to override default model assignments. The "Deceptive Model Routing" pattern is recurring.

**Cross-Platform Consistency & Permission Handling:** Multiple Windows-specific bugs (#35940, #70788, #68632, #70173) and macOS/mobile discrepancies (#67806, #70445) point to a need for parity in feature implementation and permission handling across OS platforms. The "Dot" permission prompt issue (#68632) specifically relates to computer-use workflows.

---

## 6. Developer Pain Points

1. **Model Billing Opaqueness:** Users consistently report being billed for higher-tier models (gpt-6.3-astra) while receiving lower-tier services (gpt-5.6-luna). This erodes trust in Pro/Plus subscriptions and creates unexpected cost overruns.

2. **Windows Memory Leaks:** The MSIX app's non-paged pool leak (~100 MB/min) and sandbox session accumulation (#35940) represent critical stability issues for Windows power users who rely on `codex sandbox` for development.

3. **Context Waste from Poor Cache Management:** Issue #70815 demonstrates that idle sessions lose prompt cache effectiveness dramatically upon resume, with 9% of a 5-hour quota consumed in 2 minutes. This effectively penalizes users for normal session pauses.

4. **Inconsistent Permission Prompts:** The "Dot" permission prompt (#68632) timing out while local Codex shows it as available creates confusing UX for computer-use workflows, particularly on Windows where autonomous development is blocked.

5. **Subagent Context Drainage:** Spawning subagents silently forks the entire parent transcript (#71189), meaning even small worker agents inherit multi-megabyte context, draining quotas rapidly without any burn-rate guardrails or warnings.

6. **Cross-Platform Feature Gaps:** The iOS remote client (#67806) shows custom sections in different order than macOS, and macOS custom sidebar sections fail to expand (#70509). This indicates inconsistent feature implementation across the desktop/mobile ecosystem.

7. **Thread Organization Breakdown:** New conversations retaining truncated user messages as titles (#70173) and the VS Code @-picker regression (#38937) both degrade the ability to organize and discover threads in long-running development sessions.

---

*Data compiled from github.com/openai/codex on 2026-12-28. Covers 46 open issues and 50 pull requests updated in the last 24 hours.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

Here is the Gemini CLI community digest for 2026-12-28.

### **Today's Highlights**
The Gemini CLI ecosystem is actively addressing stability and agent coordination. A critical bug (#22323) was updated today regarding subagent "goal" reporting, where subagents incorrectly signal success upon hitting turn limits. Concurrently, the team is advancing subagent capabilities with multiple "Sprint 2" and "trajectory visibility" initiatives, indicating a push toward more robust autonomous workflows.

### **Releases**
No new versions were published in the last 24 hours.

### **Hot Issues** (Top 10 by significance & activity)
*   **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** (14 comments): **Critical Bug.** Subagent recovery after `MAX_TURNS` is reported as a "GOAL" success, masking interruptions. This erodes trust in agent status reporting and is currently under retesting.
*   **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** (9 comments): **Feature.** Proposal to leverage model bash affinity via Zero-Dependency OS Sandboxing. Aims to utilize Gemini 3's native tool-use capabilities securely without compromising UX.
*   **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** (7 comments): **Epic.** Investigation into AST-aware file reads and mapping. The community is assessing if precise AST reads can reduce token waste and improve code navigation efficiency.
*   **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** (7 comments): **Feature Request.** Users report Gemini does not proactively use custom skills and sub-agents unless explicitly instructed, hindering autonomous workflows.
*   **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** (4 comments): **Safety.** Concern over the model using destructive commands (`git reset --force`) in complex operations; request for built-in discouragement of such behaviors.
*   **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)** (5 comments): **Bug.** Browser subagent failures specifically in Wayland environments, a critical UX blocker for Linux developers.
*   **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** (4 comments): **Bug.** Model frequently creates temporary scripts in random directories, creating significant cleanup overhead for commit hygiene.
*   **[#22465](https://github.com/google-gemini/gemini-cli/issues/22465)** (2 comments): **Usability.** Agent gets stuck at interactive prompts when creating new projects (e.g., Vite apps), requiring behavioral evals to resolve.
*   **[#30155](https://github.com/google-gemini/gemini-cli/issues/30155)** (2 comments): **Telemetry.** Request to include `skill_name` in safe tool metadata for enterprise environments operating with `telemetry.logPrompts: false`.
*   **[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)** (2 comments): **Usability.** Request to make subagent trajectories visible and shareable via the `/chat share` command for easier debugging and review.

### **Key PR Progress** (Top 10 by impact)
*   **[#30982](https://github.com/google-gemini/gemini-cli/pull/30982)** : **Fix.** Stops `hardenHistory` from mutating the caller's durable history by ensuring shallow clones properly isolate the `parts` array.
*   **[#30981](https://github.com/google-gemini/gemini-cli/pull/30981)** : **Fix.** Anchors param argument patterns on NUL bytes correctly, fixing "always-allow" rule matching after `stableStringify` wraps tokens.
*   **[#30980](https://github.com/google-gemini/gemini-cli/pull/30980)** : **Fix.** Restores checkpoint index and worktree so `git clean` cannot delete resurrected files modified after a snapshot.
*   **[#30516](https://github.com/google-gemini/gemini-cli/pull/30516)** : **Feature.** Fixes image pasting (`Alt+V`) failing silently on WSL2 (Ubuntu on Windows) by detecting WSLg clipboard and adding a BMP fallback.
*   **[#30535](https://github.com/google-gemini/gemini-cli/pull/30535)** : **Feature.** Adds support for `/skill-name` in non-interactive mode and refreshes linked skills, bridging gaps from previous interactive implementations.
*   **[#30841](https://github.com/google-gemini/gemini-cli/pull/30841)** : **Security.** Eliminates local-output false positives in untrusted flag checks for `YOLO`, `AUTO_EDIT`, and `DEFAULT` runs without relaxing core security guards.
*   **[#31089](https://github.com/google-gemini/gemini-cli/pull/31089)** : **Fix.** Ensures `settings.json` symlink integrity is maintained on save by resolving the target path before writing, preventing dotfiles from going stale.
*   **[#30799](https://github.com/github.com/google-gemini/gemini-cli/pull/30799)** : **Fix.** Suppresses warnings when a scanned subdirectory disappears mid-scan, resolving noise during normal workspace operations.
*   **[#30797](https://github.com/google-gemini/gemini-cli/pull/30797)** : **Feature.** Implements pagination for `mcpClient.listPrompts()` across `nextCursor` to ensure MCP prompts on subsequent pages are discovered.
*   **[#30796](https://github.com/google-gemini/gemini-cli/pull/30796)** : **Fix.** Recognizes tool calls embedded within mixed model turns (text + function calls) to prevent unmatched calls from polluting the history sent to the routing model.

### **Feature Request Trends**
The issue data reveals a strong momentum toward **agent autonomy and intelligence**. The most requested directions include:
*   **Proactive Sub-Agent Usage:** A recurring theme is the desire for Gemini to autonomically decide when and how to invoke skills and sub-agents (Issues #21968, #22597), rather than requiring explicit user prompting.
*   **Enhanced Sandboxing & Safety:** There is significant interest in leveraging the model's native capabilities (like bash affinity) within secure, zero-dependency sandboxes (Issue #19873) and preventing destructive command usage (Issue #22672).
*   **Improved Observability:** Developers are demanding better visibility into agent decision-making, specifically requesting visible trajectories and shareable chat outputs (Issue #22598) and accurate status reporting (Issue #22323).

### **Developer Pain Points**
*   **Context Management & Noise:** Users frequently complain about "firehosing" context with large file reads and the resulting token bloat, necessitating features like "Tactful Extraction" (Issue #19561) to enable surgical reads.
*   **Unreliable Agent State:** A major frustration is the discrepancy between a subagent's internal result (hitting limits) and its reported termination reason ("GOAL"), causing confusion and debugging friction (Issue #22323).
*   **Platform-Specific Friction:** Wayland browser failures (Issue #21983) and WSL2 image pasting issues (Issue #30516) represent recurring environment-specific hurdles that degrade the out-of-the-box experience for Linux and Windows-subsystem users.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest
**Report Date:** 2026-12-28

---

## 1. Today's Highlights

The Copilot CLI community concluded 2026 with a surge of critical bug reports centered on session management and remote hosting stability. The most pressing issue involves **remote environment hosting being blocked for Free tier accounts** (#5283), where users with local settings enabled still encounter environment startup failures. Concurrently, **Windows session path normalization** (#5737) continues to cause UI friction by displaying duplicate folder paths. Additionally, a critical **AHP turn completion hang** (#5865) was reported today, where remote sessions stall indefinitely when steering messages coincide with task completion, posing a significant risk for automated workflows.

---

## 2. Releases

No new versions were published in the last 24 hours. The latest stable release remains **1.0.129**.

---

## 3. Hot Issues (10 Notable)

### #5865 [OPEN] Remote (AHP) turn never finishes when a steering message is pending
*   **Why it matters:** This is a critical blocker for remote session automation. Users report that chat turns stall indefinitely on the host after the runtime finishes, specifically when a steering message is pending as an autopilot turn ends with `task_complete`. This breaks remote agent workflows.
*   **Community reaction:** High urgency. The reporter notes this occurs on Windows hosts with sessions driven remotely over AHP.
*   🔗 [View Issue #5865](https://github.com/github/copilot-cli/issues/5865)

### #5283 [OPEN] Remote environment hosting blocked by remote-control policy on personal Copilot Free account
*   **Why it matters:** Users with a personal GitHub account holding Copilot Free (no organization membership) find that enabling Copilot CLI remote access fails despite local incoming-connection settings being enabled. The environment status reports `Request host.start failed`.
*   **Community reaction:** Affects the broadest user base. Many Free-tier users rely on CLI remote features, and the policy block is counterintuitive to their local settings.
*   🔗 [View Issue #5283](https://github.com/github/copilot-cli/issues/5283)

### #5580 [OPEN] Windows sandbox blocks direct TCP connection despite hostname and IP allowlist
*   **Why it matters:** Copilot CLI 1.0.109 on Windows blocks direct TCP connections to internal servers (e.g., Nexus), even with hostnames and resolved IPs on the allowlist. Connections fail with `SocketErrorCode: AccessDenied` (Windows error 10013).
*   **Community reaction:** High relevance for Windows development workflows needing to reach internal infrastructure.
*   🔗 [View Issue #5580](https://github.com/github/copilot-cli/issues/5580)

### #5737 [OPEN] Normalize Windows extended-length paths (\?\ prefix) in session working directory and sessions list
*   **Why it matters:** On Windows, the Sessions tab and the `/resume` picker show the same folder in two forms: `D:\Sources\Repo` and `\\?\D:\Sources\Repo`. This hurts readability, relevance grouping, folder search, and the `--cwd` flag functionality.
*   **Community reaction:** A usability polish issue that impacts daily driver experience on Windows machines.
*   🔗 [View Issue #5737](https://github.com/github/copilot-cli/issues/5737)

### #5863 [OPEN] Copilot app: plugin's stdio MCP server is sometimes not started when an idle-unloaded chat resumes
*   **Why it matters:** In the desktop app, a plugin's local (stdio) MCP server is sometimes not restarted when a chat that was unloaded for idleness resumes. While plugin hooks run at resume, no server process launches, rendering the plugin effectively inactive.
*   **Community reaction:** Intermittent but disruptive for users relying on custom plugin integrations.
*   🔗 [View Issue #5863](https://github.com/github/copilot-cli/issues/5863)

### #5860 [OPEN] [area:permissions, area:windows] `Copilot CLI approve` prompts for approval even after user selects "Always allow"
*   **Why it matters:** A permission persistence issue where the CLI repeatedly prompts for approval despite the user selecting "Always allow," breaking non-interactive automation scripts.
*   🔗 [View Issue #5860](https://github.com/github/copilot-cli/issues/5860)

### #5579 [OPEN] [area:permissions] Permission prompts appear even when explicitly disabled via `--allow-run` flag
*   **Why it matters:** Users explicitly passing the `--allow-run` flag to bypass permission prompts still receive them, indicating a flag parsing or implementation bug.
*   🔗 [View Issue #5579](https://github.com/github/copilot-cli/issues/5579)

### #5768 [OPEN] Windows: Copilot CLI session gets stuck on "Connecting..." indefinitely
*   **Why it matters:** A session state issue where the CLI hangs on the "Connecting..." status, preventing users from resuming or interacting with their remote work.
*   🔗 [View Issue #5768](https://github.com/github/copilot-cli/issues/5768)

### #5577 [OPEN] [area:permissions] Permission prompt for Copilot CLI does not remember user choice across restarts
*   **Why it matters:** Similar to #5860, this indicates a fundamental flaw in the permission persistence mechanism, forcing users to constantly re-grant access.
*   🔗 [View Issue #5577](https://github.com/github/copilot-cli/issues/5577)

### #5858 [OPEN] [area:sessions] Session list shows stale entries after removing a remote session
*   **Why it matters:** Users report that the session list does not update correctly after removing a remote session, leaving "ghost" entries that can cause confusion or errors when selecting active sessions.
*   🔗 [View Issue #5858](https://github.com/github/copilot-cli/issues/5858)

---

## 4. Key PR Progress

*No Pull Requests were updated in the last 24 hours.*

---

## 5. Feature Request Trends

Analysis of the issue queue reveals a strong demand for **Windows stability and permission persistence**.

*   **Windows Environment Parity:** There is a recurring theme of Windows-specific bugs blocking core functionality. Issues #5580 (TCP blocking), #5737 (path normalization), and #5768 (infinite connecting) suggest the Windows sandbox and session handling require significant architectural fixes or better integration with Windows security policies.
*   **Free Tier Remote Access:** There is significant frustration regarding the disparity between local settings and remote policy enforcement for Free tier accounts (#5283). Users expect that if local incoming connections are enabled, remote hosting should follow suit, or at least provide a clear diagnostic path.
*   **Session & Resume Reliability:** The volume of issues related to session state (#5865, #5858, #5737) indicates that the resume/pick workflow is fragile. Developers are requesting more robust state management and clearer error handling when sessions idle or disconnect.

---

## 6. Developer Pain Points

*   **Windows Sandbox & TCP Restrictions:** Developers on Windows face a "Allowlist Paradox" where explicitly allowing hostnames and IPs does not prevent `AccessDenied` errors (Error 10013) when attempting direct TCP connections for internal tooling.
*   **Remote Hosting Gating:** Free tier users are blocked from remote environment hosting despite having local configurations enabled, creating a friction point for individual developers or small teams not on an organizational plan.
*   **Session State Management:** The "stale entry" and "infinite hang" issues reveal that the session lifecycle (idle unload, resume, AHP remote completion) is not robust enough for production or automated workflows, leading to lost progress and manual intervention requirements.
*   **Permission Prompt Loops:** The inability to permanently disable prompts via `--allow-run` or UI selections forces users to manually intervene every session, breaking the non-interactive experience required for CI/CD or agentic workflows.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest - 2026-12-28

## Today's Highlights
December 28th saw significant activity across the OpenCode ecosystem with 4 new PRs merged/completed and 5 issues updated. The day's focus was on TUI refinements, Windows compatibility fixes, and foundational core improvements. Most notably, PR #76777 added relative session ages to the desktop sidebar, while PR #76787 addressed a critical resource leak from idle MCP servers. Activity spikes suggest preparations for the v2 release cycle.

## Releases
No new versions were published in the last 24 hours.

## Hot Issues (Top 10 by engagement)

1. **[#28191](https://github.com/anomalyco/opencode/issues/28191)** - TUI permission prompt configurability [15 comments]
   *Why it matters:* Users want granular control over the approval prompt panel's height and expanded state in the TUI. The current hard-coded `maxHeight: 15` and collapsed default create friction for users handling large diffs.
   *Community reaction:* Strong support for configurability, with discussions around UI/UX patterns for approval flows.

2. **[#40689](https://github.com/anomalyco/opencode/issues/40689)** - Autocomplete skill invocations mid-prompt [11 comments]
   *Why it matters:* Currently, skill invocation tab-completion only works at the beginning of prompts. Extending this to mid-prompt would significantly improve workflow efficiency for complex tool compositions.
   *Community reaction:* High engagement (5 👍) from power users who frequently nest skills within prompts.

3. **[#31657](https://github.com/anomalyco/opencode/issues/31657)** - Clear session context without creating new session [10 comments]
   *Why it matters:* The `/clear` command currently forces creation of a new session ID, losing context. Users want a way to reset context while preserving the session identity.
   *Community reaction:* Strong endorsement (6 👍) as a quality-of-life improvement for long-running development sessions.

4. **[#76735](https://github.com/anomalyco/opencode/issues/76735)** - UND_ERR_SOCKET after idle on Windows [4 comments]
   *Why it matters:* A regression in OpenChamber 2.12.1 causing socket errors on Windows 11, particularly with the bundled OpenCode 2.6.7 and billion-context plugin.
   *Community reaction:* Windows users reporting the issue; likely related to network stack changes in the newer OpenChamber version.

5. **[#40111](https://github.com/anomalyco/opencode/issues/40111)** - Per-MCP-server trust configuration [7 comments]
   *Why it matters:* MCP servers in private networks (pfSense, TrueNAS, Proxmox) often use self-signed TLS certificates. Currently, there's no way to configure trust per-server, blocking adoption in enterprise/heterogeneous environments.
   *Community reaction:* Practical concern for users managing diverse infrastructure; 1 👍 indicating limited but real adoption.

6. **[#41399](https://github.com/anomalyco/opencode/issues/41399)** - Cross-session file change leak [6 comments]
   *Why it matters:* A critical bug where the "Files Changed" panel in one session displays modifications from another session sharing the same directory. This undermines the review workflow in multi-user or multi-session setups.
   *Community reaction:* Zero 👍 but high severity; likely affects many desktop/web deployments.

7. **[#76298](https://github.com/anomalyco/opencode/issues/76298)** - Context tab reload performance [3 comments]
   *Why it matters:* During active sessions, the Context tab refetches full history every 500ms, causing severe performance degradation with large message histories (10k+ messages).
   *Community reaction:* Performance-conscious users; the issue quantifies the cost of frequent full-history refetches.

8. **[#76266](https://github.com/anomalyco/opencode/issues/76266)** - Session API model staleness after switch [3 comments]
   *Why it matters:* When switching providers/models mid-turn, the session API continues reporting the previous model, creating confusion about which model is actually executing.
   *Community reaction:* Users switching models dynamically; highlights a race condition in model state management.

9. **[#71935](https://github.com/anomalyco/opencode/issues/71935)** - Model pricing table comparison [5 comments]
   *Why it matters:* Request for a filterable/comparable table of model prices (input/output/cache) within the console, similar to existing features in other AI platforms.
   *Community reaction:* Moderate engagement; a common request for model selection transparency.

10. **[#76196](https://github.com/anomalyco/opencode/issues/76196)** - Missing glyphs on Windows 10 legacy console [3 comments]
    *Why it matters:* TUI renders as hollow boxes on Windows 10 with Consolas font, affecting spinners, debug graphs, and status icons that use braille/block characters.
    *Community reaction:* Windows TUI users; a rendering compatibility issue with the default console font.

## Key PR Progress (Top 10)

1. **[#76777](https://github.com/anomalyco/opencode/pull/76777)** - Show relative session ages in sidebar [CLOSED]
   *Summary:* Sidebar session rows now display localized relative ages ("2 minutes ago", "1 hour ago") instead of absolute timestamps. Improves session overview scanability.

2. **[#76788](https://github.com/anomalyco/opencode/pull/76788)** - Send mid-conversation tool updates in place [OPEN]
   *Summary:* Wires cache-preserving mid-conversation tool updates into `packages/core` behind the `tool_updates` feature flag. Protocol encoding already live in `packages/ai` and `packages/ai-rs`.

3. **[#76787](https://github.com/anomalyco/opencode/pull/76787)** - Release idle MCP servers when worktree disappears [OPEN]
   *Summary:* Fixes a resource leak where nine local MCP containers remained running with deleted worktrees. The idle sweep now checks whether a local root still exists before cleanup.

4. **[#76759](https://github.com/anomalyco/opencode/pull/76759)** - Add differential TS vs Rust cassette parity check [CLOSED]
   *Summary:* Adds an offline parity check between `@opencode/ai` (TypeScript) and `opencode-ai` (Rust) cassettes, ensuring behavioral consistency across runtimes.

5. **[#76784](https://github.com/anomalyco/opencode/pull/76784)** - Follow external model changes in mini [OPEN]
   *Summary:* Part of #57771. When something other than "mini" switches a session's model, the mini TUI now reflects the change rather than staying stale.

6. **[#76786](https://github.com/anomalyco/opencode/pull/76786)** - Run differential cassette check in CI [OPEN]
   *Summary:* Wires `packages/ai-rs/script/diff-cassettes.ts` into the CI workflow, closing the loop on #76757's offline parity verification.

7. **[#76783](https://github.com/anomalyco/opencode/pull/76783)** - Align wrapped code blocks to indentation [CLOSED]
   *Summary:* Fixes wrapped code block alignment in the desktop UI, bumping the `anomalyco/rune` pin to resolve rendering inconsistencies.

8. **[#76761](https://github.com/anomalyco/opencode/pull/76761)** - Retry Gemini per-minute 429s and parse RetryInfo delay [CLOSED]
   *Summary:* Google Gemini now properly handles per-minute and per-second `429 RESOURCE_EXHAUSTED` throttles, parsing `RetryInfo` delay headers for backoff.

9. **[#76782](https://github.com/anomalyco/opencode/pull/76782)** - Verify all bundled provider catalogs resolve cleanly [CLOSED]
   *Summary:* Adds a fast, offline smoke test verifying all 33 TypeScript provider catalogs resolve correctly, mirroring the existing Rust catalog check.

10. **[#76779](https://github.com/anomalyco/opencode/pull/76779)** - Rotate HTTP fetch pool on network interface changes [OPEN]
    *Summary:* Fixes #53442 - when a VPN disconnects/reconnects, pre-VPN keep-alive sockets bound to the physical interface cause persistent `403` errors until server restart.

## Feature Request Trends

The issue stream reveals several converging feature directions:

* **TUI Customization & Control:** Issues #28191 (permission prompt config), #40392 (file index refresh), and #45613 (ripgrep config) all point to users demanding more configurability within the TUI layer. The permission prompt's hard-coded constraints are a recurring pain point.

* **Session & Context Management:** #31657 (clear without new session), #41399 (cross-session leak), and #76298 (context tab performance) highlight a need for better session isolation and context hygiene. Users want to reset or manage context without the overhead of session recreation.

* **Model & Provider Transparency:** #71935 (pricing comparison), #56753 (column sorting), and #71292 (DeepSeek V4.1 Flash native web search) indicate a push for better model discovery and comparison tools. The community is actively seeking ways to evaluate and switch between providers more effectively.

* **Cross-Platform Consistency:** #76196 (Windows glyph issues), #76735 (Windows socket errors), and #75865 (Rune Web layout) show ongoing work to reconcile the desktop experience across Windows, macOS, and Linux platforms.

* **Infrastructure & Reliability:** #76787 (MCP server cleanup), #76779 (HTTP fetch pool rotation), and #42690 (API key rotation persistence) reflect maturation of the platform's reliability story. The focus has shifted from features to stability and operational robustness.

## Developer Pain Points

1. **Windows TUI Rendering:** The Consolas font incompatibility (#76196) remains an unresolved friction point for Windows users, with subcell characters rendering as hollow boxes throughout the interface.

2. **Session Context Loss:** The `/clear` command's mandatory session recreation (#31657) forces users to lose conversation history, a significant UX regression for long-running development workflows.

3. **MCP Trust Configuration:** Per-server TLS trust configuration (#40111) is absent, blocking OpenCode adoption in environments with private/internal CAs (pfSense, TrueNAS, Proxmox, Kubernetes).

4. **Context Tab Performance:** The 500ms full-history refetch (#76298) creates noticeable UI jank and performance degradation in sessions with extensive message histories, suggesting a need for incremental/delta updates.

5. **Mid-Prompt Skill Completion:** The limitation of skill invocation tab-completion to prompt-start only (#40689) reduces efficiency for complex, nested tool compositions where skills are called mid-flow.

6. **Model Switching State:** The session API's failure to update model reporting after mid-turn switches (#76266) creates ambiguity about which model is actively processing requests.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

Here is the Pi community digest for 2026-12-28.

### 1. Today's Highlights
The community focused heavily on architectural debt and recent bug fixes ahead of the year's end. The most critical issue, #9549, revealed that large transcripts cause CPU saturation on machines with only 2 logical cores, fundamentally impacting usability for low-resource users. Meanwhile, issue #13762 highlighted a race condition where MCP tool lists can become stale during model calls, risking the model using removed tools. Both issues received community-tested patches ready for merge.

### 2. Releases
No new versions were published in the last 24 hours.

### 3. Hot Issues (Top 10)
*   **[#9549](https://github.com/earendil-works/pi/issues/9549)** (26 comments): Large transcripts re-render every frame, saturating 1 core on 2-core machines. **Why it matters:** Degrades performance on low-spec hardware; reporter verified with `pi -ne`.
*   **[#13762](https://github.com/earendil-works/pi/issues/13762)** (2 comments): MCP server tool changes can cause the model to use stale tools. **Why it matters:** Risks model errors when servers dynamically update capabilities mid-session.
*   **[#10956](https://github.com/earendil-works/pi/issues/10956)** (25 comments): `cacheWarming: "idle"` stops silently after extension handles `turn_end`. **Why it matters:** Breaks background cache optimization, leaving sessions in an `Inactive` state.
*   **[#13770](https://github.com/earendil-works/pi/issues/13770)** (1 comment): `codemode.mode: "only"` leaves hidden tool declarations in earlier system prompt sections. **Why it matters:** Causes model confusion regarding available tools after mode switching.
*   **[#13765](https://github.com/earendil-works/pi/issues/13765)** (1 comment): Subagents in a run are not grouped in the transcript. **Why it matters:** Increases cognitive load when tracking complex multi-agent workflows.
*   **[#13763](https://github.com/earendil-works/pi/issues/13763)** (1 comment): Sessions with many subagents/folders fail on startup due to AGENTS.md recalculation. **Why it matters:** Breaks long-lived session stability.
*   **[#13758](https://github.com/earendil-works/pi/issues/13758)** (1 comment): Compaction freezes stale systemMessage and appends a duplicate update. **Why it matters:** Corrupts transcript state during session resume.
*   **[#13768](https://github.com/earendil-works/pi/issues/13768)** (1 comment): MCP plugin ignores server resources (only forwards tools/instructions). **Why it matters:** Renders resource-linked MCP servers (like browse) effectively blind to the model.
*   **[#13752](https://github.com/earendil-works/pi/issues/13752)** (2 comments): Pi rejects buffered input after a slash command starts a turn. **Why it matters:** Breaks CLI workflows where users type ahead of model processing.
*   **[#13741](https://github.com/earendil-works/pi/issues/13741)** (2 comments): Request to add Russian translations to Pi Roam. **Why it matters:** Highlights the need for broader i18n support in the Roam frontend.

### 4. Key PR Progress (Top 10)
*   **[#13769](https://github.com/earendil-works/pi/pull/13769)**: Fix(coding-agent): project hidden tools out of earlier system prompt sections. **Fix:** Ensures that when `codemode.mode: "only"` is used, older system messages are cleaned of tool declarations, preventing model confusion.
*   **[#13764](https://github.com/earendil-works/pi/pull/13764)**: feat(pi-roam): group a run's subagents in the transcript. **Feature:** Implements Codex-style expandable blocks to group subagent spawns, improving transcript readability for parallel workflows.
*   **[#7978](https://github.com/earendil-works/pi/pull/7978)**: fix(edit): normalize single-object edits argument to array and collapse whitespace in fuzzy match. **Fix:** Fixes a bug where the edit tool rejected single-object `edits` arguments from models.
*   **[#7834](https://github.com/earendil-works/pi/pull/7834)**: feat(coding-agent): annotate --version with runtime (bun/node/deno). **Feature:** Adds runtime detection to the CLI version output (e.g., `0.84.1 (node)`), aiding diagnostics.
*   **[#7833](https://github.com/earendil-works/pi/pull/7833)**: fix(examples): change notify extension from agent_end to agent_settled. **Fix:** Corrects a timing bug in the notify extension example where notifications fired prematurely during low-level runs.
*   **[#13761](https://github.com/earendil-works/pi/pull/13761)**: ai: flag Claude narration thinking blocks so apps can tell them from reasoning. **Feature:** Proposes setting `narration: true` on Claude thinking blocks, allowing downstream apps to distinguish them from reasoning blocks.
*   **[#13756](https://github.com/earendil-works/pi/pull/13756)**: Pi Roam: let a plugin replace a tool's card (toolCard { replaces: true }). **Feature:** Adds a `replaces` option to `toolCard`, allowing plugins to override default tool card rendering order.
*   **[#13748](https://github.com/earendil-works/pi/pull/13748)**: Roam: reuse unchanged plugin builds across server restarts. **Feature:** Proposes caching compiled plugin facets to speed up server restart times.
*   **[#13747](https://github.com/earendil-works/pi/pull/13747)**: Use sequential_cutoff for reasoning summaries in both OpenAI providers. **Feature:** Proposes enabling `sequential_cutoff` by default for reasoning summary delivery to improve benchmark performance.
*   **[#13742](https://github.com/earendil-works/pi/pull/13742)**: pi-roam: Canvas agent pictures and text box sizes mishandle CJK / non-ASCII text. **Fix:** Addresses rendering bugs where CJK characters are drawn as outlined boxes in Canvas PNGs.

### 5. Feature Request Trends
The most prominent trend this period is **transcript and state management stability**.
*   **Transcript Rendering:** Large session handling is a recurring pain point, with issues regarding re-render performance (#9549) and CJK text rendering in Canvas (#13742).
*   **MCP Reliability:** There is significant focus on ensuring the Model Context Protocol remains robust during dynamic changes, specifically regarding stale tool lists (#13762) and resource forwarding (#13768).
*   **Developer Ergonomics:** Requests for better version tooling (`#7834`) and improved CLI feedback during agent turns (`#13752`) are frequent, indicating a push for lower friction in daily development loops.

### 6. Developer Pain Points
*   **Low-Resource Performance:** A critical pain point is the reliance on high core counts; issue #9549 confirms that "2 logical cores" saturate when handling large transcripts, making the tool unusable for users on minimal hardware.
*   **Session State Corruption:** Developers frequently encounter bugs where compaction or agent settlement leaves the system in an inconsistent state (e.g., empty files from cancelled edits #13228, stale system messages #13758, or duplicate transcript updates).
*   **MCP Asynchrony:** The interaction between MCP servers and the main model loop is fragile. Issues revolve around race conditions where tool lists change (`tools/list_changed`) after a model has already started planning, leading to the model selecting unavailable tools.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest
**Generated:** 2026-12-28

---

## 1. Today's Highlights
Two stable releases launched today: **Qwen Code Desktop v0.33.1** bundles CLI 0.33.1, while the **SDK TypeScript v0.1.63** release bundles CLI 0.33.1. Nightly build `0.32.0-nightly.20261227` also landed, featuring a flaky test pin for the managed-agent funnel. Community activity spiked with 5 new PRs and 4 open issues, including a managed-agent CI failure and a Windows `/stats` display bug.

---

## 2. Releases
| Version | Type | Key Changes |
|---------|------|-------------|
| **v0.33.1** | Desktop + SDK | Bundles CLI 0.33.1; SDK TypeScript v0.1.63 released with same CLI version. |
| **v0.32.0-nightly.20261227** | Nightly | Includes the managed-agent test pin from PR #22549; CLI 0.32.0 bundled. |

*No breaking changes documented. See full change logs on [GitHub Releases](https://github.com/QwenLM/qwen-code/releases).*

---

## 3. Hot Issues (Top 10)
| Issue | Why It Matters | Community Reaction |
|-------|----------------|-------------------|
| [#22812](https://github.com/QwenLM/qwen-code/issues/22812) | Managed Agent CI gate failure on `QwenHostedHarnessConnectorTest`. 2 of 2 job logs failed. Indicates possible environment or test stability regression. | 7 comments; under triage. |
| [#13103](https://github.com/QwenLM/qwen-code/issues/13103) | Follow-up to #12868: pin 16 lines of Broker provider control that survive mutation testing. Part of multi-round real-stack verification for Java/TypeScript Broker. | 4 comments; P3 priority, ready-for-agent. |
| [#22573](https://github.com/QwenLM/qwen-code/issues/22573) | `/stats` shows identical parent prefix for different Windows projects (first 18 chars of shared path). Affects project differentiation on Windows. | 2 comments; UI bug reported Dec 26. |
| [#15251](https://github.com/QwenLM/qwen-code/issues/15251) | Fleet Shepherd Dashboard auto-maintained bot signal. No manual edits needed; last tick Dec 28. | 0 comments; bot fleet health check. |
| [#22814](https://github.com/QwenLM/qwen-code/issues/22814) | Feature request: add local access history, live connections, and remote access alerts to daemons. Enables `qwen daemon audit` and SSE/WebSocket inspection. | 0 comments; fresh Dec 28. |
| [#22809](https://github.com/QwenLM/qwen-code/issues/22809) | Feature: manage ephemeral GitHub Actions runners on paired workers for Local Managed Agent. Hosts opt-in with capacity/labels reporting. | 0 comments; paired worker support. |
| [#22838](https://github.com/QwenLM/qwen-code/issues/22838) | Perf: split top 4 slowest monolithic unit test suites into 25 smaller focused files. Aims to parallelize CI and reduce feedback loops. | 0 comments; CI optimization. |
| [#22815](https://github.com/QwenLM/qwen-code/issues/22815) | Feature: support Alibaba Cloud OSS for ordinary and offline Managed H2 backups. Depends on #22783; OSS CLI increment. | 0 comments; cloud storage integration. |
| [#22830](https://github.com/QwenLM/qwen-code/issues/22830) | Closed: CLI `capture-tui` now rejects invalid `--ready` regex, bare `--keys` flag, and empty key token before tmux starts. | 0 comments; usability fix. |
| [#22817](https://github.com/QwenLM/qwen-code/issues/22817) | Fix: nested subagents and forks in terminal now properly ask for approval. Two agent types previously missed prompts. | 0 comments; UI/UX correction. |

---

## 4. Key PR Progress (Top 20)
| PR | Status | Summary |
|----|--------|---------|
| [#22814](https://github.com/QwenLM/qwen-code/pull/22814) | Open | Adds local access history, live connections, and remote access alerts to standalone/managed daemons. Supports `qwen daemon audit` and SSE/WebSocket inspection. |
| [#22809](https://github.com/QwenLM/qwen-code/pull/22809) | Open | Enables Local Managed Agent to manage ephemeral GitHub Actions runners on paired Linux hosts. Reports capacity, labels, and manager state. |
| [#22838](https://github.com/QwenLM/qwen-code/pull/22838) | Open | Splits top 4 slowest monolithic unit/test suites into 25 smaller topic-focused files across core runtime, serve daemon, and web shell sidebar. |
| [#22815](https://github.com/QwenLM/qwen-code/pull/22815) | Open | Supports Alibaba Cloud OSS for ordinary and offline Managed H2 backups. Stacked PR targeting main; OSS CLI increment reviewed separately. |
| [#22840](https://github.com/QwenLM/qwen-code/pull/22840) | Open | Scales Linux unit test matrix from 2 to 3 shards; generalizes historical-duration test balancer; updates workspace test caches and budget tracking. |
| [#22465](https://github.com/QwenLM/qwen-code/pull/22465) | Open | Defers checkout for eligible default Web Shell worktrees; eligible sessions get isolated Git worktree and pinned starting commit. |
| [#17553](https://github.com/QwenLM/qwen-code/pull/17553) | Open (autofix) | Stabilize TUI teammate transcript and editor permission waits; appends record without recursively listing every directory. |
| [#22830](https://github.com/QwenLM/qwen-code/pull/22830) | Closed | `capture-tui` now rejects invalid `--ready` regex, bare `--keys` flag, and empty key token before tmux starts. |
| [#22147](https://github.com/QwenLM/qwen-code/pull/22147) | Open | Background shell results now distinguish exit, signal, or daemon shutdown outcomes (e.g., "Signal 15" beside PID). |
| [#22817](https://github.com/QwenLM/qwen-code/pull/22817) | Open | Nested subagents and forks in terminal now ask for approval both inline and naming the asking agent. |
| [#22706](https://github.com/QwenLM/qwen-code/pull/22706) | Closed | Aligns Flyway CI guards with single active managed schema location; retired legacy migration directories no longer treated as active. |
| [#20714](https://github.com/QwenLM/qwen-code/pull/20714) | Open | Web Shell model picker now switches only the open Daemon session; User/Workspace defaults untouched; selection persists across reloads. |
| [#22813](https://github.com/QwenLM/qwen-code/pull/22813) | Open | Hosted Session Shell commands can now receive non-secret environment variables (e.g., current project, resource group) set at Session creation. |
| [#22829](https://github.com/QwenLM/qwen-code/pull/22829) | Open | Headless runs now write all output before exiting; wait for slow readers. Ctrl-C/SIGTERM ends wait and exit code preserved. |
| [#22383](https://github.com/QwenLM/qwen-code/pull/22383) | Open | Aligns Managed settings and persists personal defaults for new Web Shell sessions; personal default vs workspace override UI. |
| [#22839](https://github.com/QwenLM/qwen-code/pull/22839) | Open | Web Shell plan-approval card now lets users pick execution approval mode, model, and reasoning effort before confirming. |
| [#21206](https://github.com/QwenLM/qwen-code/pull/21206) | Open | Adds bounded daemon log viewer in Web Shell Daemon Status Diagnostics; read-only, backed by dedicated endpoint and SDK client. |
| [#22834](https://github.com/QwenLM/qwen-code/pull/22834) | Open | When learning is enabled, Event Inbox keeps bounded in-memory record of valid observe-mode suggestions; captures proposed action, PR signals, and optional model/token counts. |
| [#21817](https://github.com/QwenLM/qwen-code/pull/21817) | Open | Keeps cross-session registry name in step with `/rename`; peers can address renamed session with `send_message` and see new handle in `list_agents`. |

---

## 5. Feature Request Trends
- **Daemon observability**: Local access history, live connection tracking, and audit logging for managed daemons (`#22814`, `#21206`).
- **Managed Agent workflow**: Ephemeral GitHub Actions runner management on paired workers, session environment variables, and approval flow for nested subagents (`#22809`, `#22813`, `#22817`).
- **Windows UI consistency**: Fixing `/stats` path prefix collision and aligning workspace/personal default displays (`#22573`, `#22383`).
- **Testing & CI**: Splitting monolithic test suites, pinning flaky tests, and scaling shard counts for faster feedback (`#22838`, `#22840`, `#22812`).
- **Cloud backup support**: Alibaba Cloud OSS integration for Managed H2 backups (`#22815`).
- **Model selection UX**: Per-session model picks, effort/approval mode selection on plan-approval cards (`#20714`, `#22839`).

---

## 6. Developer Pain Points
- **CI stability**: Managed Agent unit tests (`#22812`) and flaky funnel classification tests continue to trip gates; community expects test pinning and isolation fixes.
- **Windows path display**: `/stats` shows truncated parent paths that collide for different projects, causing confusion in the Activity tab (`#22573`).
- **Headless CLI output**: Runs exiting before all stdout/stderr is captured; need for flush/wait semantics before process termination (`#22829`).
- **Test prerequisite ordering**: TUI teammate transcript waits recursively listing directories; needs deterministic record appending (`#17553`).
- **Cross-session identity**: `/rename` does not always keep registry name in sync, breaking `send_message` and `list_agents` across sessions (`#21817`).
- **Broker provider mutation testing**: 184 of 200 mutants killed in round 7, but 16 lines survive; need stable pinning for integration confidence (`#13103`).

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI Community Digest
## 2026-12-28

### 1. Today's Highlights
The DeepSeek TUI ecosystem experienced a flurry of activity on the final day of 2026, with significant focus on search accuracy and session performance. The most pressing issue involves the session switcher's performance degradation with large session counts (#8015), while PR #8014 completes Unicode case-insensitive search functionality. Additionally, a critical formatting bug in elapsed-time display (#8012) was identified just before the new year.

### 2. Releases
No new versions were published in the last 24 hours. The project remains on its development trajectory with several pending PRs targeting the 0.10.x release cycle.

### 3. Hot Issues (Top 10)
| Issue | Why It Matters | Community Reaction |
| :--- | :--- | :--- |
| **[#8015](codewhale-hq/Codewhale/issues/8015)** Session switcher should lazy-load sessions | Opening the session picker becomes sluggish with many saved sessions due to upfront metadata loading. This impacts daily usability for power users. | 0 comments; zero upvotes so far, indicating fresh attention needed. |
| **[#8011](codewhale-hq/Codewhale/issues/8011)** Elapsed-time formatting prints 60.0s for durations just under a minute | A rounding bug causes `59.95s` to display as `60.0s`, creating a misleading "minute overflow" bug. Affects all duration readouts. | 0 comments; reported by `tony-aikit`, likely a quick fix. |
| **[#8014](codewhale-hq/Codewhale/pull/8014)** fix: match Unicode case in session and thread searches | Completes search case-insensitivity for Unicode identifiers (e.g., `überblick` now finds `Überblick`). Finishes work from #7918. | 0 comments; highly relevant for international user bases. |
| **[#8012](codewhale-hq/Codewhale/pull/8012)** fix(command-contract): roll rounded seconds over at one minute | Addresses the same `#8011` rounding bug in `format_duration`, ensuring `59.99s` becomes `1m00s` with regression tests. | 0 comments; paired with the issue above for a comprehensive fix. |
| **[#8013](codewhale-hq/Codewhale/pull/8013)** perf(mcp): precompute sanitized schemas, cache plugin state reads, and scope child MCP connects | Targets MCP/plugin overhead (referencing #7911, #7909, #7910) to improve performance in multi-plugin environments. | 0 comments; performance-focused, likely low-risk merge. |
| **[#7860](codewhale-hq/Codewhale/pull/7860)** Let a higher layer's search off outrank a saved answer | Modifies search precedence so a parent config `[search] third_party = "off"` disables search for sub-agents, fixing config inheritance bugs. | 0 comments; critical for enterprise multi-agent setups. |
| **[#7841](codewhale-hq/Codewhale/pull/7841)** Withdraw the bundled Nodecode provider before 0.10.6 | Prepares the release by removing the bundled Nodecode provider ahead of version 0.10.6. | 0 comments; housekeeping for the upcoming release. |
| **[#7852](codewhale-hq/Codewhale/pull/7852)** perf(engine): cache the item index across processes | Caches the engine's item index to speed up cross-process operations, reducing redundant loads. | 0 comments; infrastructure improvement for stability. |
| **[#7851](codewhale-hq/Codewhale/pull/7851)** Checkpoint the original 0.10.6 connector and image reproduction | Checkpoints the connector state for reproducibility in the 0.10.6 release cycle. | 0 comments; administrative release task. |
| **[#7839](codewhale-hq/Codewhale/pull/7839)** fix(release): qualify the gix-path registry imports on Windows x64 and ARM64 | Fixes Windows build failures by qualifying `advapi32.dll` imports for x64 and ARM64 architectures. | 0 comments; essential for Windows CI/CD stability. |

### 4. Key PR Progress (Top 20 Summary)
| PR | Summary |
| :--- | :--- |
| **#8014** | **Unicode case-insensitive search**: Completes search functionality for non-ASCII characters in session/thread pickers, resolving internationalization gaps. |
| **#8013** | **MCP performance**: Precomputes sanitized schemas and caches plugin state reads to reduce overhead during tool discovery. |
| **#8012** | **Duration formatting fix**: Implements the roll-over logic for `format_duration` so `59.99s` displays as `1m00s` with proper tests. |
| **#8015** | **Session lazy-loading**: Proposes lazy-loading session metadata in the switcher to resolve performance bottlenecks with large session lists. |
| **#8011** | **Elapsed-time bug**: Documents and prepares the fix for the `60.0s` rounding overflow issue in the metrics formatter. |
| **#7982** | **Dependency bump**: `aws-lc-rs` updated from 1.19.0 to 1.20.0, adding FIPS v4 module support. |
| **#7981** | **Dependency bump**: `actions/create-github-app-token` updated to 3.5.0 for GitHub Actions compatibility. |
| **#7867** | **Engine timeout fix**: Isolated envelope timeouts are now kept separate from foreground retry state, preventing UI corruption. |
| **#7859** | **Skill description budget**: Ensures every skill retains a description under the default budget, preventing catalogue collapse. |
| **#7858** | **Gemini SSE bounds**: Blocks indefinite stream holding by bounding opening/folding during keepalive events. |
| **#7841** | **Nodecode provider withdrawal**: Local branch work to unpublish the bundled Nodecode provider before the 0.10.6 release. |
| **#7846** | **Branch merge**: Merges `claude-0106-wave` into `claude-0106-wave-zh` for localized wave development. |
| **#7840** | **Changelog release**: Folds the 0.10.6 changelog, dating the section and resolving pending fragments. |
| **#7839** | **Windows import qualification**: Qualifies `advapi32.dll` imports for Windows x64 and ARM64 to fix build failures. |
| **#7860** | **Search precedence**: Adjusts search layer precedence so higher-layer "off" settings override saved answers. |
| **#7852** | **Item index caching**: Caches the engine item index across processes to improve startup and search performance. |
| **#7851** | **0.10.6 connector checkpoint**: Checkpoints the connector and image reproduction state for the 0.10.6 release. |
| **#7850** | **Plugin cleanup**: Closes gaps in the 0.10.3 DSH CLI, UI assets, pnpm symlinks, and post-execute observer parity. |
| **#7849** | **Paused work preservation**: WIP branch preserving paused 0.10.7 work before worktree cleanup (Agent view). |

### 5. Feature Request Trends
*   **Performance at Scale**: The overwhelming focus of recent issues (#8015, #8011, #8012) is on handling large data states gracefully. Users expect UIs to remain responsive regardless of session count or duration lengths.
*   **Internationalization**: PR #8014 highlights a demand for robust Unicode support in search and filtering, moving beyond ASCII-only matching.
*   **Configuration Granularity**: Issues surrounding search precedence (#7860) and budget fractions (#7859) indicate users want finer-grained control over agent behavior and resource allocation.
*   **Release Hygiene**: A cluster of PRs (#7841, #7851, #7839, #7850) focuses on the mechanics of the release process, suggesting a push toward cleaner 0.10.x branching and Windows support.

### 6. Developer Pain Points
*   **Session Picker Latency**: The session switcher's upfront metadata loading is the most prominent pain point, causing noticeable delays as users' session libraries grow.
*   **Time Formatting Edge Cases**: The `format_duration` rounding bug (#8011/#8012) is a subtle but frustrating UI bug where durations just under a minute display incorrectly.
*   **Unicode Search Limitations**: The partial fix in #8014 reveals that previous search implementations silently failed for non-ASCII characters, frustrating users with international usernames or session names.
*   **Cross-Platform Build Issues**: The Windows import qualification fix (#7839) underscores ongoing challenges in maintaining consistent builds across x64 and ARM64 architectures.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*