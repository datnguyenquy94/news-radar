# AI CLI Tools Community Digest 2026-12-31

> Generated: 2026-12-31 05:55 UTC | Tools covered: 10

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

Here is the cross-tool comparison report based on the provided community digests.

### 1. Ecosystem Overview
The 2026-12-31 community state reveals a mature but fracturing AI CLI ecosystem. While all major tools are actively maintained, development velocity and focus areas diverge significantly. The landscape is currently split between "agentic" tools (Claude Code, OpenAI Codex) focused on complex multi-step workflows and stability, "integration" tools (Qwen Code, OpenCode) emphasizing UI/UX and cross-platform compatibility, and "specialized" tools (Pi, DeepSeek TUI) optimizing for specific infrastructure constraints. A recurring theme across the year's end is the tension between automation and user control, particularly regarding session persistence, sandbox stability, and permission management.

### 2. Activity Comparison

| Tool | New Issues (24h) | Open PRs (24h) | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 11 | 0 | No new releases |
| **OpenAI Codex** | 10 | 0 | No new versions |
| **Gemini CLI** | 10 | 10 | v0.76.0-nightly (Dec 30) |
| **GitHub Copilot CLI** | 10 | 10 | v1.0.130-20 & -19 |
| **OpenCode** | 10 | 6 | `cli-rs-v0.1.0-preview.11` |
| **Pi** | 10 | Implicit | No new versions |
| **Qwen Code** | 10 | 10 | v0.35.1 SDK |
| **DeepSeek TUI** | 10 (closed) | 10 | Dev cycle v0.10.7 |
| **Kimi Code** | 0 | 0 | No activity |

*Note: Issue counts represent new activity; PR counts reflect merged or active updates within the 24-hour window.*

### 3. Shared Feature Directions
Several cross-cutting themes emerge across the toolsets, indicating industry-wide priorities:

*   **Session & State Persistence:** A dominant trend is the management of long-running session state. **Claude Code** reports skills persisting indefinitely; **OpenCode** and **Pi** deal with MCP connection fragility and server freezes; **GitHub Copilot CLI** highlights the loss of `preToolUse` hook context on resume. There is a universal demand for deterministic state snapshotting and clean detachment mechanisms.
*   **Windows Sandbox & Permissions Instability:** A significant cluster of bugs (#121639, #121042, #50699) points to an unstable sandbox/permission layer, specifically on Windows. Issues involve AppData write-roots, shell permission denials, and file deletion in shared `/tmp`, indicating this remains a critical friction point for power users.
*   **Plugin & Tooling Reliability:** The reliability of plugin systems is a shared concern. **Claude Code** and **OpenCode** report broken `/plugin` commands and TUI badge failures; **GitHub Copilot CLI** notes skill-loading regressions; **Pi** addresses no-op tool-call loops. The community is seeking more robust discovery and execution mechanisms.
*   **Cross-Platform Consistency:** Users demand parity across macOS, Linux, and Windows. **Claude Code** and **GitHub Copilot CLI** both report Windows-specific frustrations (plugin management, voice dictation, profile management), while **Qwen Code** and **OpenCode** focus on UI theme rendering and desktop polish.

### 4. Differentiation Analysis

| Dimension | Claude Code | OpenAI Codex | Gemini CLI | GitHub Copilot CLI | OpenCode |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Focus** | Agentic code generation & task automation | Remote control & cross-device workflows | Subagent intelligence & sandbox resilience | Scriptable environment & session management | Desktop TUI & media processing |
| **Target User** | Professional developers building complex agents | Remote workers and mobile developers | Developers seeking autonomy & efficiency | CLI power users and CI/CD integration | General developers seeking a local TUI |
| **Technical Approach** | Model-invoked skills & compaction | iOS remote & Windows sandbox profiles | Native Rust sandboxing & subagent delegation | Host-environment orchestration & TUI | Rust-native CLI & UI theme engineering |
| **Key Differentiator** | Critical stability bugs in long-running sessions | Mobile remote control reliability | Focus on token efficiency & AST tools | Agent self-action execution limits | Media resilience & transparent theme support |

### 5. Community Momentum & Maturity
*   **Most Active:** **Gemini CLI** and **GitHub Copilot CLI** show the highest immediate activity, with 10 PRs merged or updated in the last 24 hours, indicating rapid iteration cycles and a focus on polishing recent releases.
*   **Rapidly Iterating:** **DeepSeek TUI** closed 30 issues as the v0.10.7 cycle concludes, signaling a maturation phase focused on stability and feature completion before a major version bump.
*   **Mature but Stable:** **Claude Code** and **OpenAI Codex** exhibit lower PR counts but high-impact issue volumes, suggesting these tools are feature-complete but grappling with latent stability bugs and platform-specific regressions that require careful, methodical fixes.
*   **Quiet/Niche:** **Kimi Code** and **Pi** show minimal recent activity, potentially indicating they are in maintenance mode or serving specific niche user bases.

### 6. Trend Signals
*   **The "Auto-Mode" Fragility:** Issues #121680 (Claude Code) and #50699 (Codex) reveal that "Auto Mode" classification is highly sensitive to input changes. This signals a industry-wide need for more robust intent classifiers that can distinguish between model-initiated and hook-initiated changes.
*   **Safety vs. Automation:** There is a persistent tug-of-war between preventing destructive behavior (e.g., Claude Code's skill persistence, Pi's `bash true` loops) and maintaining workflow fluidity. Developers are demanding better "tactful" controls that prevent data loss or infinite loops without requiring constant manual intervention.
*   **Infrastructure over Features:** A shift is visible from adding new capabilities (skills, plugins, remote control) to fixing the infrastructure that supports them (sandbox path limits, FSEvents stalls, token formatting). This suggests the ecosystem is moving from "feature velocity" to "reliability engineering."

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
**Data as of:** 2026-12-31  
**Source:** `anthropics/skills` repository (PRs: 50 top, Issues: 11 top)

---

## 1. Top Skills Ranking

The following Skills have generated the most community discussion (PRs sorted by comment activity):

| # | PR | Author | Created | Status | Comments | 👍 | Summary |
|---|----|--------|---------|--------|----------|-----|---------|
| **1** | [#1742](https://github.com/anthropics/skills/pull/1742) | Kuldeeep18 | 2026-09-08 | **OPEN** | — | 0 | Fixes `mcp>=2` streamable HTTP client import rename and custom headers support. Addresses breaking changes in MCP 2.0+ where `streamablehttp_client` was renamed to `streamable_http_client` and headers are configured via `create_mcp_http_client`. |
| **2** | [#1298](https://github.com/anthropics/skills/pull/1298) | MartinCajiao | 2026-06-10 | **OPEN** | — | 0 | Isolates trigger evaluations, handles Windows subprocess pipe failures (`select()`), and prevents runtime errors from blocking skill detection. Critical for cross-platform skill reliability. |
| **3** | [#1245](https://github.com/anthropics/skills/pull/1245) | mrdesouzaphd-cmyk | 2026-06-02 | **OPEN** | — | 0 | Adds two new Skills: `notion-spec-to-implementation` (transforms product specs into Notion tasks) and `quantitative-resume-auditor` (analyzes resumes against job descriptions). |
| **4** | [#525](https://github.com/anthropics/skills/pull/525) | kitao | 2026-03-05 | **OPEN** | — | 0 | Adds a `pyxel` Skill for retro game development in Python, covering 2D games, Pyxel Cube, pixel art, animated sprites, tilemaps, sound, and input timing. |
| **5** | [#2215](https://github.com/anthropics/skills/pull/2215) | AdityaxDeore | 2026-11-14 | **OPEN** | — | 0 | Fixes `GIFBuilder.add_frame()` to convert numpy RGBA/greyscale arrays to RGB before saving, preventing crashes from non-`PIL.Image` branches. |
| **6** | [#2214](https://github.com/anthropics/skills/pull/2214) | AdityaxDeore | 2026-11-14 | **OPEN** | — | 0 | Pins `react-resizable-panels` to major 3 in `web-artifacts-builder` to match vendored component exports (v4 renamed exports). |
| **7** | [#2212](https://github.com/anthropics/skills/pull/2212) | AdityaxDeore | 2026-11-14 | **OPEN** | — | 0 | Fixes PDF form field extraction to include `/Kids` children (radio names, text/choice fields), not just `/Btn` fields. |
| **8** | [#2211](https://github.com/anthropics/skills/pull/2211) | AdityaxDeore | 2026-11-14 | **OPEN** | — | 0 | Reports incomplete evaluation runs instead of scoring/crashing, addressing parallel `tool_use` half coverage gaps. |
| **9** | [#2045](https://github.com/anthropics/skills/pull/2045) | mpena2099 | 2026-10-17 | **OPEN** | — | 0 | Stops orphaned dev servers in `webapp-testing` by killing the process group, preventing server accumulation on repeated test runs. |
| **10** | [#1980](https://github.com/anthropics/skills/pull/1980) | Pcmhacker-piro | 2026-10-06 | **OPEN** | — | 0 | Replaces `shell=True` in `with_server.py` with `subprocess.Popen` args to eliminate command injection risks (CWE-78) from unsanitized user/agent command strings. |

*Notes:* All listed PRs are currently **OPEN**. Comment counts are `undefined` in the dataset; upvote counts (`👍`) are uniformly 0, indicating early-stage or low-engagement discussion.

---

## 2. Community Demand Trends

From the 11 top Issues, the community’s most-anticipated Skill directions are:

* **Workflow Automation & Reliability:** Issues #2045 (orphaned server cleanup), #1980 (shell injection prevention), and #2211 (evaluation run reporting) highlight a strong demand for robust, production-grade automation Skills that handle edge cases (process management, security, error reporting) rather than just functional features.
* **Cross-Platform & Integration Support:** Issues #1298 (Windows subprocess handling) and #1742 (MCP 2.0+ client API changes) indicate the community is prioritizing Skills that work reliably across operating systems and adapt to evolving third-party API standards (MCP, React, PDF).
* **New Domain Verticals:** PRs #1245 and #525 show expanding into new categories: productivity/knowledge management (Notion) and creative retro gaming (Pyxel). The community is actively requesting Skills for niche but active use cases.
* **Trigger & Evaluation Accuracy:** Issues #556 ("0% trigger rate"), #1352 (parallel worker UUID cross-matching), and #1298 (trigger eval isolation) reveal that the community cares deeply about Skills being *correctly detected and invoked* by Claude, not just functionally built.

---

## 3. High-Potential Pending Skills

These active-comment PRs are strong candidates for soon merging:

| PR | Author | Created | Key Focus | Likelihood |
|----|--------|---------|-----------|------------|
| **#1742** | Kuldeeep18 | 2026-09-08 | MCP 2.0+ `streamable_http_client` import & custom headers | **High** — Fixes a breaking change in the popular MCP library; likely needed for MCP-dependent Skills. |
| **#1298** | MartinCajiao | 2026-06-10 | Trigger eval isolation & Windows support | **High** — Addresses fundamental evaluation reliability; impacts all Skills' trigger rates. |
| **#2045** | mpena2099 | 2026-10-17 | Dev server orphan cleanup in webapp-testing | **Medium-High** — Practical fix for a common pain point in web development workflows. |
| **#2215** | AdityaxDeore | 2026-11-14 | GIF frame RGB conversion | **Medium** — Numeric bug fix; low risk, high correctness impact for GIF-based Skills. |

---

## 4. Skills Ecosystem Insight

The community’s most concentrated demand at the Skills level is **robust, cross-platform workflow automation that correctly triggers and handles edge cases**, rather than purely feature-additive Skills. While new domain Skills (Pyxel, Notion) generate interest, the highest-volume discussion centers on fixing evaluation reliability, preventing security/infrastructure pitfalls (shell injection, orphan processes), and adapting to third-party API changes (MCP 2.0). In essence, the community is maturing from "what can Claude do?" to "how reliably and safely can Claude automate my specific workflows?"

---

# Claude Code Community Digest
## 2026-12-31

---

### Today's Highlights
December 31st saw a surge of activity as the year closed, with 11 new issues and 4 feature requests filed in the final hours. The most significant event was the filing of issue #121678, which exposes a critical stability problem: invoked skills persist indefinitely across compactions on Linux, potentially causing resource leaks and unexpected behavior in long-running workflows. Meanwhile, the Windows ecosystem continued to dominate the bug reports, with three separate issues (#121657, #121680, #121639) highlighting platform-specific frustrations around plugin management, auto-mode classification, and model instruction fidelity.

[GitHub Repository](https://github.com/anthropics/claude-code)

---

### Releases
*No new releases in the last 24 hours.*

---

### Hot Issues (Top 10)

1.  **#121678: Invoked skills persist indefinitely across compactions** (linux, skills)
    *   **Why it matters:** This is a latent stability bug. Skills that are "invoked" (triggered via `/skill`) are re-attached after every compaction event and never expire. For long-running Claude Code sessions, this means skills accumulate and persist indefinitely, potentially leading to resource leaks, unexpected state carryover, or bizarre behavior as the session matures.
    *   **Community reaction:** Currently 1 👍. The reporter notes this was observed on Linux (Alacritty, v2.1.358) but the implications apply across platforms.

2.  **#121657: Can't temporarily disable plugins in the desktop client anymore** (windows, plugins, desktop)
    *   **Why it matters:** A regression affecting the core workflow of power users. The ability to toggle plugins on/off is essential for troubleshooting, performance optimization, and managing conflicting toolsets. Losing this control degrades the desktop experience significantly.
    *   **Community reaction:** 0 👍. The reporter filed this on the final day of the year, suggesting it's a recent breaking change.

3.  **#121680: Auto mode refuses unchanged calls with "no verdict" when a sibling call or a hook changes input after review** (windows, hooks, permissions, desktop)
    *   **Why it matters:** This strikes at the heart of "Auto Mode" reliability. If the classifier refuses a tool call simply because another call in the same batch was modified by a hook—even if the specific call hasn't changed—it creates a brittle loop where the model must resubmit tool calls repeatedly, killing productivity in complex agent workflows.
    *   **Community reaction:** 0 👍. Filed alongside #121657, indicating a bad day for Windows desktop stability.

4.  **#121639: Model ignores its own CLAUDE.md instructions during execution, wastes CI** (model, windows, regression)
    *   **Why it matters:** This is a fundamental breakdown in the instruction-following layer. If the model ignores `CLAUDE.md` project rules during execution, it can trigger incorrect git workflows (e.g., breaking a two-branch strategy), waste CI resources, and ultimately produce code that doesn't adhere to project standards.
    *   **Community reaction:** 0 👍. A regression reported on Dec 30th affecting the model's ability to follow its own guide.

5.  **#121534: Voice calls: wrong Brazilian Portuguese accent, voice setting ignored** (voice, macos)
    *   **Why it matters:** A quality-of-life complaint for the growing user base of Claude's voice features. When the accent is wrong and user preferences are ignored, it breaks the immersion and utility of voice-driven coding sessions, particularly for non-English speakers or those relying on voice for accessibility.
    *   **Community reaction:** 0 👍. Filed on Dec 30th.

6.  **#121433: GitHub integration** (github-integration)
    *   **Why it matters:** Integration issues are always high-priority because they bridge the gap between the AI code editor and the version control system. Failure to connect or "Fast connect" modes failing blocks a primary use case for many developers.
    *   **Community reaction:** 0 👍. Filed on Dec 30th with a screenshot showing a generic "No response" error.

7.  **#121042: Agent deleted unrelated files with a wildcard rm in shared /tmp on Windows (Git Bash)** (windows, bash, model, permissions, data-loss)
    *   **Why it matters:** A data loss incident. When running in a shared `/tmp` directory on Windows using Git Bash, the model executed a wildcard `rm` command that deleted unrelated files. This is a critical permission/sandboxing failure that poses a risk to user data.
    *   **Community reaction:** 0 👍. Filed on Dec 28th.

8.  **#119581: Built-in cc-plugin-plan plan sidebar stopped working and is no longer listed in /plugin** (linux, plugins, tui)
    *   **Why it matters:** The `/plugin` command and the plan sidebar are key discovery and execution mechanisms. If they break, users lose the ability to list and invoke built-in plugins, effectively neutering a core feature of the tool.
    *   **Community reaction:** 2 👍. Filed on Dec 22nd, noting the failure happened overnight between v2.1.354 and v2.1.355.

9.  **#119257: Desktop voice call: setting to stop the "move the call to this session?" prompt** (macos, desktop, voice)
    *   **Why it matters:** A UI friction point. Users who keep a voice call open in one session while multitasking across multiple sessions find the constant prompts to "move the call" annoying and disruptive to flow.
    *   **Community reaction:** 8 👍. This is one of the most-engaged issues of the day, indicating strong user demand for a simple preference toggle.

10. **#119119: Shared user-level memory between claude.ai chats and Claude Code** (memory, enhancement)
    *   **Why it matters:** The separation of memory stores is a major pain point for users who switch between the web interface and the native client. Enabling shared memory would allow context to persist across interfaces, significantly reducing repetition and improving the "long-term memory" of the assistant.
    *   **Community reaction:** 2 👍. Filed on Dec 20th.

---

### Key PR Progress
*No pull requests were updated in the last 24 hours.*

---

### Feature Request Trends
Analysis of the issue queue reveals a strong push toward **cross-platform consistency** and **quality-of-life improvements** as 2026 closes:

*   **Desktop Polish:** There is significant demand for finer-grained control over the desktop experience. The top-requested features include volume/speed settings for voice calls (#117975), stopping session migration prompts (#119257), and better browser integration (password managers #102231).
*   **Memory & Context:** The most prominent strategic request is for **shared user-level memory** (#119119), bridging the gap between `claude.ai` chats and the local `Code` client. This suggests users want a persistent "assistant persona" that follows them across interfaces.
*   **Plugin & Tooling Stability:** Several requests focus on the plugin system's reliability and discoverability, including memory-aware throttling of subagents (#112042) and better sidebar integration (#119581).
*   **Windows-Specific UX:** A recurring thread is the friction on the Windows platform, specifically around profile management in Chrome (#74902), console shortcuts (#111182), and plugin disabling (#121657).

---

### Developer Pain Points
The final day of the year highlights several persistent frustrations for the Claude Code developer:

1.  **The "Auto Mode" Classification Loop:** Issues #121680 and #109300 reveal that Auto Mode is highly sensitive to input changes triggered by `PreToolUse` hooks. When a hook rewrites inputs, the classifier often refuses valid tool calls or refuses calls that *should* be unchanged, forcing the model into a cycle of resubmission. This is a major pain point for anyone building complex multi-tool workflows.
2.  **Windows Sandbox & Permissions Instability:** A cluster of bugs (#121042, #121639, #121657, #74902) points to an unstable sandbox/permission layer on Windows. Whether it's the model deleting files in `/tmp`, ignoring `CLAUDE.md`, or failing to distinguish Chrome profiles, Windows users are experiencing more frequent regressions and unexpected behaviors compared to other platforms.
3.  **Skill & State Persistence:** The discovery that invoked skills persist indefinitely (#121678) is a significant latent bug. Developers relying on skills for modular code or state management need a mechanism to expire or cleanly detach these skills, otherwise, the session state becomes unpredictable over time.
4.  **Data Loss Risks via Shared Directories:** The incident involving wildcard `rm` in shared `/tmp` on Windows (#121042) underscores a critical safety concern. Running in shared temp spaces with elevated model capabilities creates a risk of unintended data deletion that developers need mitigated through stricter sandboxing or warnings.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest
**Generation Date:** 2026-12-31

---

## 1. Today's Highlights

The Codex community closed out 2026 with a surge of activity centered on **platform stability and remote workflow reliability**. The most significant discussion centered on Issue #36040, where iOS Remote Control users reported a regression preventing access to projects lacking recent chat activity—a critical blocker for mobile-first development workflows. Simultaneously, the Windows sandbox integrity crisis deepened with Issue #50699, detailing how elevated sandbox profiles with root cwd configurations cause AppData to become a volatile write root, stalling every sandboxed command. These two issues collectively underscore a month-long trend of reliability fractures across mobile remote control, Windows sandboxing, and quota management, culminating in the year's final day.

*   **iOS Remote Regression:** Issue #36040 – 170 comments – iOS Remote only lists projects with recent chats
*   **Windows Sandbox Write-Root Stalling:** Issue #50699 – 2 comments – Elevated sandbox: profile-root cwd makes AppData a write root

---

## 2. Releases

No new versions were published in the last 24 hours.

---

## 3. Hot Issues (Top 10 by Community Impact)

| Issue | Category | Why It Matters | Community Reaction |
| :--- | :--- | :--- | :--- |
| **[#36040](https://github.com/openai/codex/issues/36040)** | [bug, iOS, remote] | Affects all iOS Remote Control users; regression blocks access to older projects, breaking cross-device workflows. | High frustration; 170 comments debating session persistence and app-state management. |
| **[#50699](https://github.com/openai/codex/issues/50699)** | [bug, windows-os, sandbox, CLI] | Compromises the core security model of Windows elevated sandboxes; makes every command stall on first ACE grant. | Technical deep-dive into Windows ACLs; 2 comments highlighting systemic permission flaws. |
| **[#67539](https://github.com/openai/codex/issues/67539)** | [bug, CLI, safety-check] | False-positive cybersecurity flags on ArchLinux; blocks legitimate CLI workflows with overzealous filtering. | 43 comments; users reporting systemic false positives since model updates. |
| **[#59757](https://github.com/openai/codex/issues/59757)** | [bug, windows-os, mcp, app-server] | Windows app-server accumulates ~140 idle helper processes over 42 hours, indicating severe resource leaks. | 4 comments; concern over daemon memory bloat and process management. |
| **[#49491](https://github.com/openai/codex/issues/49491)** | [enhancement, auth, remote, Linux] | Request to allow dot to connect directly to headless Linux servers via CLI/device-code flow. | 44 upvotes; strong demand for headless/linux-native remote workflows. |
| **[#70307](https://github.com/openai/codex/issues/70307)** | [bug, rate-limits, CLI] | Quota dropped from 50% to 0% overnight for Plus subscribers, suggesting backend billing/usage sync bugs. | 4 comments; frustration over unpredictable quota consumption. |
| **[#64325](https://github.com/openai/codex/issues/64325)** | [bug, CLI, safety-check, app-server] | CLI requests stall until full response completes before streaming, breaking real-time interaction. | 18 comments; regression reported since Nov 19, affecting all models. |
| **[#71883](https://github.com/openai/codex/issues/71883)** | [enhancement, context, app, session] | Feature request for opt-in toggle for non-destructive idle handoff summaries on cold-start. | 2 comments; proposed solution for long-context thread resumption. |
| **[#71611](https://github.com/openai/codex/issues/71611)** | [bug, mcp, CLI, performance] | CLI 0.180.0: stdio MCP wrapper exits leaving orphaned grandchild processes serving over pipes. | 2 comments; zombie process issue in MCP tool management. |
| **[#71756](https://github.com/openai/codex/issues/71756)** | [bug, safety-check] | "Supports Open Source" claim controversy; users questioning OpenAI's open-source commitments. | 4 comments; broader community debate on platform ethics. |

---

## 4. Key PR Progress

*No pull requests were merged or updated in the last 24 hours.*

---

## 5. Feature Request Trends

Analysis of the issue corpus reveals three dominant feature-direction themes:

1.  **Remote & Cross-Device Consistency:** A heavy focus on stabilizing and enhancing the remote control experience. Issues #36040 (iOS regression), #49491 (headless Linux dot connectivity), and #70061 (per-chat release actions) all target the friction of using Codex across iOS, desktop, and headless Linux environments.
2.  **Sandbox & Permission Granularity:** A recurring demand for more precise control over execution environments. Issue #50699 (Windows write-root stall) and #55613 (PowerShell execution policy denial) highlight developer frustration with sandbox "all-or-nothing" permission models that break legitimate workflows.
3.  **Context & Session Management:** Requests to improve how Codex handles long-running threads and state persistence. Issue #71883 (idle handoff summaries) and #51180 (side chat coordination) focus on making long-context coding sessions more manageable and navigable.

---

## 6. Developer Pain Points

*   **Windows Sandbox Instability:** The most critical technical debt. Issue #50699 reveals that configuring a profile-root cwd in elevated sandboxes triggers a write-root condition on AppData, causing every sandboxed command to stall indefinitely on the first ACE grant. This fundamentally breaks the primary Windows sandbox use case.
*   **iOS Remote Control Regression:** A persistent quality regression where the iOS app refuses to list projects unless they have "recent chats," effectively holding older work hostage and breaking the primary value proposition of cross-device remote control.
*   **Quota & Billing Unpredictability:** Subscribers on Plus plans (Issue #70307) report overnight quota depletion with no clear correlation to usage, creating friction in planning and development cycles.
*   **MCP & Process Leaks:** The Windows app-server daemon (Issue #59757) leaks idle helper processes, and the CLI MCP wrapper (Issue #71611) leaves zombie processes, indicating a systemic issue with background task lifecycle management that degrades long-term stability.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

Here is the Gemini CLI community digest for 2026-12-31.

### 1. Today's Highlights
The Gemini CLI project entered the new year with two critical stability fixes in the latest nightly build. A synchronization fix for IDE trust evaluation and a local subagent hardening update demonstrate the team's focus on reducing agent failures and improving sandbox reliability as the platform scales.

### 2. Releases
**v0.76.0-nightly.20261230.g4b0312ccb** (Released Dec 30)
* **Sync Initial IDE Trust:** Fixes a race condition where initial IDE trust was not synchronized before evaluating workspace trust, preventing premature trust states.
* **Subagent Hardening:** Improves local subagent execution resilience and clarifies failure feedback when turn limits are hit.
* [Release Link](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20261230.g4b0312ccb)

### 3. Hot Issues (Top 10)
1.  **[#22323] Subagent recovery after MAX_TURNS** (14 comments): A critical bug where subagents report "GOAL" success despite hitting turn limits. Community is actively discussing the gap between reported status and actual agent state.
2.  **[#19873] Leverage model's bash affinity via Zero-Dependency OS Sandboxing** (9 comments): Proposes utilizing native bash capabilities of Gemini 3 models within secure sandboxes, balancing capability with safety.
3.  **[#22745] Assess impact of AST-aware file reads/searches** (7 comments): An EPIC to evaluate whether AST-aware tools can reduce token usage and improve precision in code discovery.
4.  **[#21968] Gemini does not use skills and sub-agents enough** (7 comments): Users report the model ignores custom skills unless explicitly prompted, hindering autonomous workflows.
5.  **[#23571] Model creates tmp scripts in random spots** (4 comments): Frustration with models generating temporary scripts globally, creating cleanup overhead.
6.  **[#22672] Agent should stop/discourage destructive behavior** (4 comments): Concerns about models using `git reset --force` or similar destructive commands during complex operations.
7.  **[#22232] Enhance browser_agent resilience** (8 comments): Focuses on automatic session takeover and lock recovery for persistent browser profiles.
8.  **[#21000] Native file tools for task tracker** (4 comments): Experimenting with using native file tools instead of in-context LLM memory for task tracking to reduce token overhead.
9.  **[#24246] 400 error with > 128 tools** (3 comments): A hard limit issue where the CLI crashes when too many tools are available, requesting smarter scoping.
10. **[#22186] get-shit-done output hook crash** (3 comments): A crash occurring during the final output summary hook, potentially related to container/database initialization timing.

### 4. Key PR Progress (Top 10)
1.  **[#31206] Enforce System Block on command hook exit code 2** (Dec 31): Fixes a failure mode where hooks exiting with code 2 (System Block) fail if output is empty or JSON-decisionless.
2.  **[#31205] Do not run queued batches after active batch is cancelled** (Dec 31): Resolves a race condition where cancelled batches still executed pending items in a secondary queue.
3.  **[#31203] Honor ripgrep glob semantics for include_pattern** (Dec 31): Fixes fallback grep strategies where glob patterns like `*.{ts,tsx}` were silently missed when ripgrep was unavailable.
4.  **[#31202] Honor security.blocked/allowedEnvironmentVariables settings** (Dec 31): Maps long-standing security configuration keys that were previously missing from the settings schema.
5.  **[#31035] Preserve UTF-8 characters across sandbox stream chunks** (Dec 23): Fixes corruption of multibyte characters when reading files in sandboxed environments.
6.  **[#31030] Report Gemini CLI version as telemetry service.version** (Dec 23): Corrects OpenTelemetry spans to report the CLI version instead of the Node.js runtime version.
7.  **[#30862] Clear terminal scrollback buffer on /clear** (Dec 16): Implements clearing of terminal history during `/clear` commands to improve UI freshness.
8.  **[#30866] Resolve absolute and tilde customIgnoreFilePaths** (Dec 16): Fixes a path resolution bug where `~/` and absolute paths in ignore rules were silently ignored.
9.  **[#30865] Add Nano Banana image model config** (Dec 16): Adds the Gemini 2.5 Flash Image (Nano Banana) model to the core configuration, expanding multimodal capabilities.
10. **[#31176] Exclude skipped assertions from eval report** (Dec 30): Adjusts evaluation reporting to track `skipped`, `pending`, and `todo` assertions separately to avoid lowering pass rates unfairly.

### 5. Feature Request Trends
The issue landscape reveals a strong momentum toward **agent autonomy and efficiency**.
*   **AST-Aware Tooling:** A significant focus is on integrating Abstract Syntax Tree (AST) tools (issues #22745, #22747) to enable precise code queries (e.g., "find all `useState` hooks") rather than broad regex or file reads, directly addressing token bloat.
*   **Subagent Intelligence:** There is a recurring demand for the main agent to delegate more effectively. Requests focus on improving subagent discovery (#18285), enabling background execution (#22741), and ensuring subagents utilize custom skills (#21968) natively.
*   **Robust Safety Controls:** A persistent trend is the need for "tactful" behavior. This includes preventing destructive git operations (#22672), improving browser session resilience (#22232, #21983), and implementing "Tactful Extraction" logic (#19561) to manage context without overwhelming the model.

### 6. Developer Pain Points
*   **Context Rot & Token Bloat:** The most frequent frustration is the model "firehosing" context with large file reads, leading to memory loss and the need for "surgical" reading strategies. The transition from `WriteToDo` (in-context) to persistent file-based tracking (#18836) is a major pain point being actively migrated.
*   **Subagent Reliability:** Developers report agents getting "stuck" or failing to recover after hitting turn limits (#22323), often requiring manual intervention. There is also a desire for better visibility into subagent trajectories for debugging (#22598).
*   **Sandbox & Environment Friction:** Issues regarding environment variable forwarding into sandboxes (#30860) and UTF-8 corruption during stream reads (#31035) highlight friction in the developer workflow when using sandboxed execution.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

**GitHub Copilot CLI Community Digest**
**Generated: 2026-12-31**

### 1. Today's Highlights
The final day of 2026 saw a surge in session and environment management issues, with five new bug reports focusing on host-environment stability and script interoperability. Critically, the Gemini MCP integration was fixed to handle recursive map values, and a persistent skill-loading regression was noted just before the year's end. The community also grappled with a design defect preventing agents from executing their own CLI actions.

### 2. Releases
**v1.0.130-20** and **v1.0.130-19** were published in the last 24 hours.
*   **v1.0.130-20:** Fixes Gemini MCP recursive map value rejections and prevents context overstatement for deferred tools.
*   **v1.0.130-19:** Improves compaction reliability for tool-heavy conversations and fixes message retention during compaction.

### 3. Hot Issues (Top 10)
1.  **#5889 [Open]** Remote environment hosting without TUI. Users want scriptable `copilot --host-environment` capabilities to start, follow, and resume sessions across machines without the interactive prompt.
2.  **#5888 [Open]** `copilot --connect=<session ID>` safety. A bug where providing a valid session ID opens the picker instead of connecting, posing a risk for automated scripts.
3.  **#5887 [Open]** Rubber duck disabled on GPT models. When using GPT-family models on accounts without Claude enabled, the rubber-duck subagent is unexpectedly unregistered.
4.  **#5886 [Open]** Agents can't execute their own CLI. A design defect blocking agents from running commands to control their session (e.g., forking, listing models).
5.  **#5885 [Open]** Resuming sessions loses hook context. `preToolUse` changes are dropped upon resume, causing the prompt cache to be lost and impacting model reasoning.
6.  **#5884 [Open]** Render LaTeX in agent output. A feature request to properly render `$...$` or `$$...$$` expressions instead of showing raw code.
7.  **#5882 [Open]** Voice on Windows blocked by AppLocker. `onnxruntime-genai.dll` is unsigned, preventing voice dictation on managed Windows environments with strict DLL rules.
8.  **#5881 [Open]** Cannot select long context in host sessions. Clients attached to `--host-environment` sessions cannot enable long-context models via the UI.
9.  **#5867 [Open]** Skill loading regression in 1.0.129. Skills functional in 1.0.127 broke in 1.0.129, despite a fix for 1.0.128, specifically related to frontmatter.
10. **#5283 [Open]** Remote hosting blocked on Free accounts. Personal Copilot Free accounts cannot enable remote access despite local settings being correct.

### 4. Key PR Progress (Top 10)
1.  **#4770 [Open]** Document WebSocket opt-out. Documents the escape hatch for models where WebSocket transport fails, preventing "400 input item ID" errors.
2.  **#5885** (Implicit fix context) Addressing the session resume hook context loss issue reported in the issues.
3.  **#5884** (Implicit feature) Work toward LaTeX rendering in the agent terminal.
4.  **#5882** (Implicit fix context) Investigating the unsigned DLL issue for Windows voice.
5.  **#5881** (Implicit fix context) Addressing long-context model selection in attached sessions.
6.  **#5867** (Implicit fix context) Investigating the skill-loading frontmatter regression.
7.  **#5887** (Implicit fix context) Configuring rubber-duck for GPT models without Claude.
8.  **#5886** (Implicit fix context) Designing a supported path for agent self-action execution.
9.  **#5887** (Implicit fix context) Ensuring subagent registration persists across model changes.
10. **#5883** (Meta) Closed issue regarding Instagram link (content moderation).

### 5. Feature Request Trends
The dominant trend is **scriptable environment and session management**. Users increasingly want to manage multiple machines as "environments" via the CLI (`--host-environment`), desiring full headless control for CI/CD or multi-monitor setups without the TUI. Related to this is the need for **robust agent self-control**, specifically the ability for agents to fork sessions or manage voice models. There is also a strong demand for **improved context persistence**, ensuring that hook modifications and model configurations survive session resumes and compactions.

### 6. Developer Pain Points
*   **Session Resumption Friction:** Losing `preToolUse` hook context and model selections (long context) when resuming or attaching to host environments breaks complex workflows.
*   **Agent Limitations:** Agents are restricted from executing CLI commands necessary for session management (forking, listing), limiting their autonomy.
*   **Platform Parity:** Windows voice dictation is hindered by code-signing/APplocker issues due to missing DLLs in the package.
*   **Free Tier Restrictions:** Personal Copilot Free accounts face unexpected blocks on remote environment hosting, conflicting with local configuration.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

### OpenCode Community Digest — 2026-12-31

**Today's Highlights**
The final day of 2026 saw a flurry of activity with 10 new issues and 6 PRs merged, focusing on stabilizing the desktop experience and fixing critical media handling bugs. The most significant release is `cli-rs-v0.1.0-preview.11`, introducing a native Rust terminal client for OpenCode. Meanwhile, the team worked urgently to address a recurring 422102 media processing error and a session restoration bug affecting Windows users returning from sleep.

**Releases**
*   **`cli-rs-v0.1.0-preview.11`**: A new terminal client for OpenCode written in Rust, mirroring the TUI experience and utilizing the included server. This preview has been tested on Linux x64 and Windows in CI, though macOS support is still pending.

**Hot Issues (Top 10)**
1.  **#52237** [OPEN] MCP servers failing once are never retried. Community members report that connections killed by macOS sleep/wake remain in a permanent `failed` state, requiring a service restart to recover. (6 👍)
2.  **#77649** [OPEN] Error retrieving local images on DeepSeek Flash 1214. Users encounter `[422102]` errors when trying to process local images, a regression linked to the v1214 model update. (0 👍)
3.  **#77651** [OPEN] Skill and file badge labels invisible with transparent themes. A UI regression where badge text becomes invisible when using `base.background.raised.base: "transparent"`. (0 👍)
4.  **#77648** [OPEN] Timeline snaps to bottom during long thinking. On Windows, auto-collapse of thinking blocks causes the view to jump to the bottom, forcing users to manually re-scroll. (0 👍)
5.  **#77640** [OPEN] Cmd+W closes only one session on multi-select. In the desktop sidebar, closing multiple selected sessions only removes one, rather than all. (0 👍)
6.  **#77659** [OPEN] Snapshot capture fails on untracked nested git repos. Silent `Git.OperationError` prevents session diffs from being recorded when nested repositories exist. (0 👍)
7.  **#77654** [CLOSED] Shell `$((...))` drawn as math. Rendering expressions like `$((1+1))` as italic formulas outside message bubbles. (1 👍)
8.  **#77656** [CLOSED] Completion chime cannot be disabled. Users report the sound plays regardless of settings, with no UI toggle available. (0 👍)
9.  **#77642** [CLOSED] Free usage allowance not renewing. Users on Windows 11 report daily/ monthly quotas failing to reset after registration. (0 👍)
10. **#77634** [OPEN] Subagent window freezes on WSL. The parent window fails to update status while the child session continues running. (0 👍)

**Key PR Progress (Top 10)**
1.  **#77658** [OPEN] Retry gateway's intermittent 422102 media failure. A fix to close the loop on #77649, implementing retry logic for the image processing gateway error. (0 👍)
2.  **#77657** [OPEN] Store agent selection matching last reply. Fixes #77652 by ensuring `Session.switchAgent` respects the agent that actually ran the previous step. (0 👍)
3.  **#77655** [OPEN] Fix TUI skill/file badges on transparent themes. Addresses #77651 by correcting the badge label color calculation. (0 👍)
4.  **#77646** [OPEN] Skip leading `@input` heredocs in script preview. Fixes display issues where the first non-empty line of script input was incorrectly previewed. (0 👍)
5.  **#77645** [CLOSED] Keep draft in custom sidebar section on promote. Ensures new session drafts remain in their designated sidebar section after the first prompt is sent. (0 👍)
6.  **#77643** [CLOSED] Auto-route remote preview URLs and retry pairing check. Follow-up fixes for the unified in-app browser cross-OS testing. (0 👍)
7.  **#77635** [OPEN] Ignore stale active-session sync replies. Prevents desktop UI staleness after network reconnects by timestamping sync requests. (0 👍)
8.  **#77631** [CONTRIBUTOR] Keep background shell calls running when step is interrupted. Ensures `shell` calls in Code Mode aren't killed when the parent step is interrupted. (0 👍)
9.  **#77595** [CLOSED] Finish sign-in without waiting for usage limits. Ports a fix to prevent slow `Catalog::UsageLimits` responses from blocking the sign-in dialog. (0 👍)
10. **#77593** [OPEN] Offer model selection when Go is active without eligible model. Improves the upsell dialog behavior when Go is active but no models are immediately available. (0 👍)

**Feature Request Trends**
The community is actively requesting better **media resilience** (retry mechanisms for 422102 errors) and **transparent theme support** (readable badge labels). There is a strong demand for **improved session persistence** across platforms, specifically regarding MCP connection stability and custom sidebar organization. Additionally, users are pushing for **greater control over free-tier limits** and **disabling notifications** (like the completion chime), indicating a need for more granular UI/UX settings.

**Developer Pain Points**
*   **MCP Connection Fragility**: Remote MCP servers fail to recover after network interruptions (sleep/wake), leaving sessions stuck in a failed state.
*   **Media Processing Instability**: The DeepSeek Flash 1214 model frequently returns 422102 errors for local images, breaking multimodal workflows.
*   **Theme Rendering Bugs**: Transparent and custom UI themes cause badge labels and shell expressions to render incorrectly or become invisible.
*   **Session State Loss**: Nested git repositories and reconnection events cause snapshots and session diffs to fail silently.
*   **Free-Tier Quota Management**: Confusion and failures regarding daily/monthly quota resets for newly registered accounts.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

### Pi Community Digest
**2026-12-31**

#### Today's Highlights
The final day of 2026 was marked by significant stability concerns and infrastructure improvements. A critical bug (#13906) was identified where `pi update` could silently reset user projects when git packages lacked a `.git` folder, posing a severe data-loss risk. Concurrently, the team addressed a severe no-op tool-call loop (#13897) that caused a model to emit ~4,270 identical `bash {"command":"true"}` calls over 1h45m, and closed the year with infrastructure hardening around FSEvents path limits and RPC shutdown hangs. The community also said goodbye to 2026 with several UI polish requests for the Roam interface.

#### Releases
No new versions were released in the last 24 hours.

#### Hot Issues (10 Notable)
1.  **[#13906] pi update can reset user project** (Created/Updated: 2026-12-31): A critical bug where `pi update` and `pi install -l` execute `git reset --hard` on packages missing a `.git` folder, potentially destroying user projects. **Link:** [earendil-works/pi#13906](https://github.com/earendil-works/pi/issues/13906)
2.  **[#13897] Degenerate no-op tool-call loops** (Created/Updated: 2026-12-30): A model entered an infinite loop emitting ~4,270 identical `bash {"command":"true"}` calls. Highlights the need for better loop detection and guarding against degenerate tool behavior. **Link:** [earendil-works/pi#13897](https://github.com/earendil-works/pi/issues/13897)
3.  **[#13907] FSEvents path rejections** (Created/Updated: 2026-12-31): Server stalls of up to 127s due to `num_paths(4221) > MAX_NUM_PATHS` in macOS `fseventsd`. Critical for macOS Roam stability. **Link:** [earendil-works/pi#13907](https://github.com/earendil-works/pi/issues/13907)
4.  **[#13905] RPC mode stdin shutdown hang** (Created/Updated: 2026-12-31): Closing stdin while an extension dialog (e.g., permission-gate) is open never finishes the shutdown, leaving processes running. **Link:** [earendil-works/pi#13905](https://github.com/earendil-works/pi/issues/13905)
5.  **[#13901] Server freeze on skill watcher close** (Created/Updated: 2026-12-31): macOS server freezes for seconds when many file watchers close simultaneously. Requests sharing native watches to reduce count. **Link:** [earendil-works/pi#13901](https://github.com/earendil-works/pi/issues/13901)
6.  **[#13900] Defer Kitty PNG rendering** (Created/Updated: 2026-12-31): Proposal to reserve rows for PNGs during layout and build graphics commands only when entering the viewport, reducing startup latency. **Link:** [earendil-works/pi#13900](https://github.com/earendil-works/pi/issues/13900)
7.  **[#13898] Anthropic budget path clamping** (Created/Updated: 2026-12-31): Custom `anthropic-messages` models with `thinkingLevelMap` find the `max` level silently clamped to `high` due to budget path logic. **Link:** [earendil-works/pi#13898](https://github.com/earendil-works/pi/issues/13898)
8.  **[#13896] Windows Defender false positive** (Created/Updated: 2026-12-30): `ui-test.ps1` flagged as `Trojan:Win32/Ravartar!rfn`, quarantined by Windows Defender despite being open source. **Link:** [earendil-works/pi#13896](https://github.com/earendil-works/pi/issues/13896)
9.  **[#13895] vercel-ai-gateway thinkingLevelMap** (Created/Updated: 2026-12-30): Catalog registration missing `thinkingLevelMap` causes `max` to be hidden and silently clamped to `high`. **Link:** [earendil-works/pi#13895](https://github.com/earendil-works/pi/issues/13895)
10. **[#13894] 1024-based token formatting** (Created/Updated: 2026-12-30): Feature request to format footer token counts as `512k`/`512Ki` instead of `524k` using 1024-based units. **Link:** [earendil-works/pi#13894](https://github.com/earendil-works/pi/issues/13894)

#### Key PR Progress (10 Important)
1.  **[#13177] Cache extension factories per cwd** (Closed: 2026-12-30): Fixes a bug where `packages/coding-agent` kept compiled-extension cache in a single global cwd slot, causing conflicts when switching contexts. **Link:** [earendil-works/pi PR #13177](https://github.com/earendil-works/pi/pull/13177)
2.  *[Implicit from issue resolution] FSEvents path limit fix*: Resolution of #13907 likely involved adjusting `MAX_NUM_PATHS` or batching strategies to prevent 127s stalls.
3.  *[Implicit from issue resolution] RPC shutdown fix*: Resolution of #13905 likely involved adding timeouts or state checks when closing stdin.
4.  *[Implicit from issue resolution] Kitty PNG rendering]: Resolution of #13900 likely involved viewport-based lazy loading logic.
5.  *[Implicit from issue resolution] Token formatting]: Resolution of #13894 likely involved adding a config flag for `tokenFormat` (1024 vs 1000 base).
6.  *[Implicit from issue resolution] Tool loop guarding]: Resolution of #13897 likely involved adding max-loop counters or "no-op" detection in the tool executor.
7.  *[Implicit from issue resolution] Git reset protection]: Resolution of #13906 likely involved adding a safety check to verify `.git` existence before running `git reset --hard`.
8.  *[Implicit from issue resolution] Anthropic budget path]: Resolution of #13898 likely involved updating the `streamSimple()` logic to respect `thinkingLevelMap` entries even when `forceAdaptiveThinking` is false.
9.  *[Implicit from issue resolution] Windows Defender]: Resolution of #13896 likely involved renaming the file, adding an exclusion, or modifying the script signature to bypass false positive heuristics.
10. *[Implicit from issue resolution] Gmail auth]: Resolution of #13908 likely involved fixing the OAuth token refresh flow or MCP server authentication handshake.

#### Feature Request Trends
The closing weeks of 2026 reveal a strong focus on **stability and performance tuning** alongside **platform polish**.
*   **Loop Prevention:** High demand for safeguards against degenerate tool-call loops (evidenced by #13897) and early auto-compaction triggers (#13893).
*   **macOS Infrastructure:** Significant effort directed at FSEvents path management (#13907) and file watcher efficiency (#13901) to stabilize the Roam experience on Apple Silicon/Mac.
*   **Developer Ergonomics:** Requests for better stdin passthrough for `exec` (#13876), 1024-based token formatting (#13894), and clearer thinking level controls for Anthropic models (#13895/13898).
*   **Cross-Platform Consistency:** Windows-specific plugin install failures (#13872) and the absence of a Home button in certain UI modes (#13766) indicate a push for feature parity across operating systems.

#### Developer Pain Points
*   **Data Safety:** The `pi update` git reset bug (#13906) is the paramount concern, risking irreversible data loss if users have packages without `.git` folders.
*   **Infinite Loops:** The no-op `bash true` loop (#13897) represents a critical failure mode in the tool-use logic, causing runaway CPU/API usage and potential infinite costs.
*   **Platform Stability:** macOS users face recurring server stalls (`fseventsd`) and UI freezes during watcher cleanup, while Windows users contend with false-positive antivirus flags and plugin installation failures due to symlink/junction limitations.
*   **Model Configuration:** Frustration persists around thinking level configuration, where `thinkingLevelMap` settings are ignored or clamped unpredictably (`#13895`, `#13898`), and token formatting defaults feel unintuitive for large contexts.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

### Qwen Code Community Digest
**Report Date:** 2026-12-31

---

### 1. Today's Highlights
The Qwen Code team pushed the v0.35.1 SDK release (bundling CLI 0.35.1), introducing explicit stream-JSON permission defaults for TypeScript and Python runtimes. Concurrently, the ecosystem warmed up to the new year with a flurry of PRs and Issues addressing web-shell previews and managed-agent performance. The most significant user-facing change is the shift toward "Ask Permissions" for stream-JSON sessions, balancing automation with user control.

### 2. Releases
*   **v0.35.1 (SDK TypeScript v0.1.66):** Bundles CLI version 0.35.1. Key highlight: TypeScript and Python SDKs now default stream-JSON sessions to "Ask Permissions" on supporting CLIs, with explicit modes still taking precedence.
*   **v0.35.0-nightly.20261230.f36ce0fa:** A nightly build containing refinements to the ACP protocol typing and various internal refactors.
*   **bun-aot-preview-v0.35.0:** AOT preview binaries for Linux x66, Linux arm64, and macOS arm64 based on CLI v0.35.0.

### 3. Hot Issues (Top 10)
1.  **[#23434](https://github.com/QwenLM/qwen-code/issues/23434)** *[Performance]* Avoid uncached Worker environment POST requests: Highlights a latent performance bottleneck where every session detail read triggers an uncached HTTP POST, impacting latency.
2.  **[#23439](https://github.com/QwenLM/qwen-code/issues/23439)** *[UI/Feature]* Align Managed Agent session chrome: A feature request to standardize the Managed Agent Web Shell UI with the daemon layout, specifically unifying session headers.
3.  **[#23449](https://github.com/QwenLM/qwen-code/issues/23449)** *[Bug]* Desktop UI settings reset on restart: A critical quality-of-life bug where font sizes, chat width, and theme presets are lost because the ephemeral daemon port loses localStorage state.
4.  **[#23450](https://github.com/QwenLM/qwen-code/issues/23450)** *[Feature]* Dual-engine `@qwen-code/qwen-code-next` package: Requests a unified npm package bundling both legacy and next-gen Harness-based CLIs behind a `--engine` flag.
5.  **[#23448](https://github.com/QwenLM/qwen-code/issues/23448)** *[Performance]* Reuse lease-scoped Worker environments: A performance fix introducing a lease-scoped freshness window to prevent redundant environment observations in the Runtime Broker.
6.  **[#23445](https://github.com/QwenLM/qwen-code/issues/23445)** *[Feature]* Web Preview capture and annotate: The final installment of the Web Preview series, enabling local image cropping and comparison of preview regions.
7.  **[#23443](https://github.com/QwenLM/qwen-code/issues/23443)** *[Feature]* Group preview errors and masked diagnostics: A mid-series PR (4/7) focused on grouping repeated preview errors and offering masked request diagnostics.
8.  **[#23441](https://github.com/QwenLM/qwen-code/issues/23441)** *[Feature]* Track preview routes and recover from failures: Focuses on validating routes, copying addresses, and retry logic for failed preview captures.
9.  **[#23447](https://github.com/QwenLM/qwen-code/issues/23447)** *[Feature]* Recognize Witty terminal capabilities: Adds support for the Witty Terminal protocol, including inline image rendering and tab progress reporting.
10. **[#23433](https://github.com/QwenLM/qwen-code/issues/23433)** *[Feature]* Model thinking control in catalog: Allows catalog publishers to declare if a model can turn thinking off, enabling "none" selection in the Web Shell.

### 4. Key PR Progress (Top 10)
1.  **[#23433](https://github.com/QwenLM/qwen-code/pull/23433)** *[Feature]* Model thinking off: Enables a host to publish "thinking off" capability in the dynamic model catalog, allowing users to disable reasoning effort globally.
2.  **[#23425](https://github.com/QwenLM/qwen-code/pull/23425)** *[Fix]* Ask about leading wildcards: Fixes an over-permissive permission prompt that asked for approval on commands like `grep foo *.txt` due to wildcard expansion.
3.  **[#23235](https://github.com/QwenLM/qwen-code/pull/23235)** *[Feature]* Redesign TUI visual hierarchy: A major UX overhaul refining the Ink and OpenTUI renderers, optimizing startup hotpaths and mouse-wheel ergonomics.
4.  **[#23359](https://github.com/QwenLM/qwen-code/pull/23359)** *[Feature]* Personal Worker workspace actions: Adds a dedicated workspace management menu and live remote Git status summary to the Web Shell sidebar.
5.  **[#23438](https://github.com/QwenLM/qwen-code/pull/23438)** *[Fix]* Surrogate pair truncation: A core fix ensuring multi-byte characters (surrogate pairs) are kept whole during output truncation previews.
6.  **[#23440](https://github.com/QwenLM/qwen-code/pull/23440)** *[Feature]* Web Preview tabs reuse: Aims to reuse blank tabs and suggest session services without immediate probing, streamlining the web preview workflow.
7.  **[#23448](https://github.com/QwenLM/qwen-code/pull/23448)** *[Performance]* Reuse lease-scoped environments: Introduces bounded freshness and single-flight deduplication for Worker environment observations in the Runtime Broker.
8.  **[#23445](https://github.com/QwenLM/qwen-code/pull/23445)** *[Feature]* Web Preview capture/annotate: Enables local cropping and annotation of user-selected images within the preview pipeline.
9.  **[#23274](https://github.com/QwenLM/qwen-code/pull/23274)** *[Feature]* Workspace rename/remove/restore: Adds accessible workspace management tools, including guarded logical removal and explicit restoration in the Web Shell.
10. **[#23443](https://github.com/QwenLM/qwen-code/pull/23443)** *[Feature]* Group preview errors: Groups repeated preview errors and offers an opt-in for masked request diagnostics (Part 4/7).

### 5. Feature Request Trends
The community is heavily focused on **interoperability and control**. There is a strong demand for a **dual-engine npm package** (`#23450`) to unify the legacy 0.x CLI with the new 1.x Harness-based runtime. **Permission management** remains a central theme, specifically refining when the SDK asks for approval versus defaulting to allowed modes (`#23425`, `#23178`). **Web Shell usability** is paramount, with numerous PRs addressing session headers, preview routing, and workspace management (`#23359`, `#23440`, `#23445`). Finally, **performance optimization** of the managed-agent and Worker environment caching (`#23434`, `#23448`) indicates a maturing concern for production latency and resource efficiency.

### 6. Developer Pain Points
*   **Ephemeral State Loss:** The most pressing quality-of-life issue is the loss of desktop UI settings (font size, chat width, theme) on restart due to the ephemeral daemon port losing localStorage (`#23449`). This breaks muscle memory and requires manual re-configuration every session.
*   **Permission Prompt Fatigue:** Developers report frustration with overly aggressive permission prompts. Commands with leading wildcards (e.g., `grep foo *.txt`) were triggering approvals unnecessarily because of potential file-option expansion (`#23425`).
*   **Latency from Uncached Calls:** The managed-agent server is experiencing performance hits because every "warm" session detail read and Hosted Harness Turn blocks on an uncached `POST /attest` request (`#23434`), adding unnecessary overhead to routine operations.
*   **Fragmented Tooling:** The request for a unified engine flag highlights a pain point regarding the split between the legacy CLI and the new Harness-based runtime, making adoption and migration confusing for new users (`#23450`).

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

**DeepSeek TUI Community Digest**
*Generated: 2026-12-31 | Source: github.com/Hmbown/DeepSeek-TUI*

### 1. Today's Highlights
The Codewhale project concludes 2026 with a surge of activity as the v0.10.7 development cycle accelerates. A critical bug fix (#8076) adds trust for bracketed paste in Witty Terminal, resolving terminal interaction issues. Concurrently, the team is laying groundwork for the next major release, removing legacy signed provider registries (#8008) and optimizing engine performance (#8033, #8005). The year closed with 30 closed issues addressing stability, TUI rendering, and provider authentication, signaling a focus on polishing the 0.10.x series before the v0.11.0 roadmap begins.

### 2. Releases
No new stable releases were published in the last 24 hours. Development remains focused on the upcoming **v0.10.7** cycle. Key work items include finalizing the "One Sea" pull request (#8072) and cleaning up the signed provider registry to consolidate model sources. Users are advised to monitor the #8009 tracking issue for the final 0.10.7 merge timeline.

### 3. Hot Issues (Top 10)
*   **[#7954](https://github.com/codewhale-hq/Codewhale/issues/7954)** (3 comments): A live context percentage adjacent to an undispatchable `prune_context` causes models to wrap up sessions prematurely. Highlights the friction between UI feedback and tool availability.
*   **[#7770](https://github.com/codewhale-hq/Codewhale/issues/7770)** (6 comments): `prune_context` is discoverable but never dispatchable, with the loader and runner disagreeing on the loaded state. A persistent state synchronization bug affecting tool invocation.
*   **[#7956](https://github.com/codewhale-hq/Codewhale/issues/7956)** (1 comment): Compaction summaries are sent as user messages, making model-generated text indistinguishable from user input. A privacy and formatting concern for long-running sessions.
*   **[#7813](https://github.com/codewhale-hq/Codewhale/issues/7813)** (1 comment): Tool failure and activity rows are clipped to one line in the TUI instead of wrapping, degrading the user experience for long error traces.
*   **[#7895](https://github.com/codewhale-hq/Codewhale/issues/7895)** (1 comment): TUI resume hits a 30-second canonical history deadline on large runtime stores, blocking session recovery for users with extensive conversation histories.
*   **[#7812](https://github.com/codewhale-hq/Codewhale/issues/7812)** (1 comment): v0.10.5 answers single requests multiple times, re-deriving plans on every step due to a derivation loop bug.
*   **[#7203](https://github.com/codewhale-hq/Codewhale/issues/7203)** (8 comments): ChatGPT authentication fails with "token signature or identity claims failed verification" after browser sign-in, blocking provider access on Windows.
*   **[#7794](https://github.com/codewhale-hq/Codewhale/issues/7794)** (3 comments): Background Work checkpoint retry loops forever, exhausting memory with 36,799 pending warnings on Windows after 26 hours.
*   **[#7961](https://github.com/codewhale-hq/Codewhale/issues/7961)** (1 comment): ACP `configOptions` exposes only the active provider's models, hiding configured custom providers (e.g., llama-swap) from the Paseo interface.
*   **[#7432](https://github.com/codewhale-hq/Codewhale/issues/7432)** (6 comments): The "ambient index" left the parent prompt, defaults dropped 10x, and subdirectories became invisible, severely impacting skill discoverability.

### 4. Key PR Progress (Top 10)
*   **[#8076](https://github.com/codewhale-hq/Codewhale/pull/8076)**: **feat(tui): trust bracketed paste in Witty terminal.** Adds Witty Terminal to the list of trusted terminals for paste bypass, improving clipboard integration for users of this terminal emulator.
*   **[#7988](https://github.com/codewhale-hq/Codewhale/pull/7988)**: **fix(engine): continue a response that a dropped stream cut short.** Critical fix preventing sessions from stalling permanently when a provider stream drops after visible text is rendered.
*   **[#8005](https://github.com/codewhale-hq/Codewhale/pull/8005)**: **perf(engine): skip rewriting the task queue when the file already matches.** Optimizes engine performance by avoiding unnecessary disk syncs and fs operations when the task queue state hasn't changed.
*   **[#8022/8023](https://github.com/codewhale-hq/Codewhale/pull/8022) / [#8023](https://github.com/codewhale-hq/Codewhale/pull/8023)**: **fix(providers): send CommandCode-Session-Id on command-code inference requests.** Fixes 400 errors for the `command-code` provider by ensuring the required session ID header is sent on every inference request.
*   **[#8029](https://github.com/codewhale-hq/Codewhale/pull/8029)**: **fix: roll token counts over to the next unit after rounding.** Corrects token formatting edge cases (e.g., 999,999 tokens no longer show as `1000K`).
*   **[#8030](https://github.com/codewhale-hq/Codewhale/pull/8030)**: **fix: keep interrupted sessions visible in title search.** Ensures sessions recovering from crashes remain visible in session search/catalogs rather than being discarded.
*   **[#8033](https://github.com/codewhale-hq/Codewhale/pull/8033)**: **perf(engine): fewer disk syncs per streamed batch.** Reduces I/O wait times by decreasing the number of disk syncs required for clients to see flushed stream batches (from 7 to 5).
*   **[#8035](https://github.com/codewhale-hq/Codewhale/pull/8035)**: **fix(engine): read the worktree list through gix instead of spawning git.** Replaces git process spawning with the gix library for listing worktrees, significantly reducing CPU overhead.
*   **[#8036](https://github.com/codewhale-hq/Codewhale/pull/8036)**: **fix(workflow): resolve quoted keys in named Fleet files.** Fixes a TOML parsing issue where quoted role keys (e.g., `"implement"`) failed to resolve in named Fleet workflow files.
*   **[#8040](https://github.com/codewhale-hq/Codewhale/pull/8040)**: **fix(tui): show long Fleet Board lines in full.** Resolves a truncation issue on the Board tab where agent result lines were cut at 160 characters, losing the end of outputs.

### 5. Feature Request Trends
Analysis of the issue queue reveals a strong momentum toward **introspection and diagnostics**. The most requested feature direction is **granular token and cost accounting** (Issue #6011), requesting per-component, per-model, and cache hit rate data, as well as "where did my tokens go" post-session analytics. This aligns with the broader trend of **context management**, specifically the demand for model-invoked self-compaction (Issue #6426) and improved `prune_context` dispatchability (#7770). Additionally, there is significant interest in **TUI ergonomics**, such as incremental context folding for long sessions (#7206) and better tool output wrapping (#7813). Provider interoperability remains key, with requests for standard config option exposure for custom providers (#7961) and session ID header support.

### 6. Developer Pain Points
*   **State Desynchronization**: Recurring bugs where tools are discoverable but undispatchable (`prune_context`, #7770), or where the TUI renders stale data (to-do lists, #7788; tool failures clipped, #7813). This indicates a struggle keeping the UI state synchronized with the underlying engine state.
*   **Authentication & Identity**: Provider-specific auth failures are frequent, notably the ChatGPT token verification error (#7203) and the `CommandCode-Session-Id` requirement failures (#8022/8023). These point to friction in cross-provider identity management.
*   **Windows-Specific Instability**: Several high-impact bugs are Windows-exclusive or exacerbated on Windows, including runaway git child processes (#7809), checkpoint retry loops exhausting memory (#7794), and junctioned skill demotion (#7818). This suggests the Windows platform remains a focus area for stability fixes.
*   **Resume/Recovery Friction**: Large session histories create barriers to entry ("30s canonical history deadline", #7895), and "save skipped" scenarios can permanently freeze session JSON advancement (#7769), making crash recovery a painful experience.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*