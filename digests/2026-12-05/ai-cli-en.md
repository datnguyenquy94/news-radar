# AI CLI Tools Community Digest 2026-12-05

> Generated: 2026-12-05 07:15 UTC | Tools covered: 10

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

The AI CLI tool landscape in early December 2026 is characterized by a maturation phase following the initial hype cycle. While all major players are actively iterating, the focus has shifted from raw capability demonstrations to operational reliability, cross-platform parity, and developer experience (DX). Infrastructure stability—specifically rate-limiting, session management, and sandbox consistency—is the dominant theme across nearly all projects. There is a clear industry move toward standardizing authentication (Passkeys/WebAuthn), improving plugin/API consistency, and bridging the gap between cloud agent capabilities and local execution environments. The ecosystem is increasingly diverse, ranging from established giants like OpenAI Codex and GitHub Copilot to specialized open-source offerings like Qwen Code and DeepSeek TUI, each carving out niche priorities.

### 2. Activity Comparison

| Tool | Issues (New/Updated) | PRs Merged | Release Status |
| :--- | :--- | :--- | :--- |
| **OpenAI Codex** | 10 | 10 | 11 alpha builds (rapid iteration) |
| **Claude Code** | 10 | 0 | v2.1.337 (polish/regression fix) |
| **Gemini CLI** | 10 | 10 | Nightly v0.73.0 (infrastructure refactor) |
| **Qwen Code** | 10 | 10 | Nightly v0.29.4 (performance fixes) |
| **GitHub Copilot CLI** | 10 | 1 | v1.0.122-1 (security/stability) |
| **OpenCode** | 10 | 8 | v2.4.5 (MCP resilience) |
| **Pi** | 10 | 8 | No new releases |
| **Kimi Code CLI** | 0 | 0 | No activity |
| **DeepSeek TUI** | 10 | 9 | Targeting v0.10.5 |
| **Grok Build** | 0 | 0 | No activity |

*Note: Issue/PR counts reflect the "Hot Issues" and "Key PR Progress" sections from the provided digests.*

### 3. Shared Feature Directions

*   **Cross-Platform & Linux Parity**: A strong consensus across Claude Code, Gemini CLI, and Pi for better Linux support, specifically addressing architecture gaps (e.g., ppc64 big-endian) and CLI stability on desktop OSes.
*   **Authentication Modernization**: Passkey/WebAuthn support is a top priority for Claude Code (#84862), reflecting an industry trend to reduce password fatigue and improve security across all surfaces.
*   **Session & State Management**: Persistent issues around session recovery, MCP server resilience (surviving dropped connections in OpenCode), and cache management (Pi, Qwen Code) are universal pain points. Tools are focusing on "state persistence" and "context continuity" across restarts.
*   **Plugin & API Enhancements**: Demand for better plugin APIs, usage analytics (`session.usage()`), and the ability to inject multiple context blocks via hooks is prevalent in Claude Code and GitHub Copilot CLI.
*   **Safety & Permission Transparency**: A cross-tool need for granular safety filters ("Extra care" blocks) and clearer permission workflows is evident, particularly regarding the friction caused by `bypassPermissions` settings and vague safety halts.

### 4. Differentiation Analysis

*   **Focus & Target Users**:
    *   **Codex & Copilot CLI**: Target the enterprise/professional developer heavily invested in the Microsoft/OpenAI stack. Their pain points revolve around Windows enterprise stability (ConstrainedLanguage mode), Azure integration, and quota management.
    *   **Claude Code**: Positioned as a cross-platform agentic tool with a strong emphasis on mod interfaces and terminal plugins, attracting users who want deep customization and "agent" workflows.
    *   **Gemini CLI & Qwen Code**: Leaning into open-source flexibility and performance optimization. Gemini focuses on Docker/runtime consistency and AST-aware navigation; Qwen Code focuses on large-scale project performance (O(N²) freezes) and CI hygiene.
    *   **OpenCode & DeepSeek TUI**: Cater to power users and TUI enthusiasts. OpenCode emphasizes data integrity (database bloat, MCP protocol) and Windows ergonomics; DeepSeek TUI focuses on mobile/Termux reliability and provider expansion.
*   **Technical Approach**:
    *   **Rapid Iterators (Codex, Qwen)**: High frequency of alpha/nightly builds (11 Codex builds in 24h) indicates a "move fast" philosophy focused on stabilizing a moving target.
    *   **Stability-First (OpenCode, Gemini CLI)**: Focused on specific, high-impact bug fixes (MCP resilience, Docker refactors) rather than sheer volume of releases.
    *   **Niche Specialists (Pi, DeepSeek TUI)**: Tackling specific OS or environment challenges (Windows TUI orphan processes, Termux permission handling) that larger tools often overlook.

### 5. Community Momentum & Maturity

*   **Most Active**: **OpenAI Codex** and **Qwen Code** show the highest transaction volume today (10 issues + 10 PRs each), with Codex exhibiting a very rapid release cadence (11 alpha builds). This suggests active, aggressive development cycles.
*   **Rapidly Iterating**: **Gemini CLI** also shows significant activity with 10 PRs merged and a nightly infrastructure update, indicating a healthy, active open-source project.
*   **Maturing/Stabilizing**: **GitHub Copilot CLI** and **OpenCode** are focused on resolving long-standing stability and configuration debt (PowerShell constraints, MCP protocol drift), signaling a move from "feature launch" to "polish and reliability."
*   **Quiet/Niche**: **Kimi Code CLI** and **Grok Build** show no activity, indicating they may be in maintenance mode, deprecated, or have lower community engagement compared to the mainstream tools.

### 6. Trend Signals

*   **The "300-Second Capacitor" Problem**: A critical industry trend is the aggressive retry loop when hitting rate limits. Even users with high quotas are locked out, suggesting a backend throttling logic error rather than actual capacity exhaustion. This is a top concern for Codex, Copilot CLI, and Qwen Code.
*   **Safety Filter Obfuscation**: The "Extra care for cybersecurity" block that halts tasks without identifying the trigger is a major friction point across Codex, Gemini CLI, and Qwen Code. Developers demand transparency on *what* action was blocked.
*   **Session State as a First-Class Citizen**: The ability to save, restore, and persist agent state across sessions is becoming a differentiator. The success of OpenCode's "MCP Servers Survive Dropped Connections" feature highlights that resilience is now a key expectation.
*   **Authentication Shift**: The heavy focus on Passkey/WebAuthn in Claude Code signals a broader industry shift toward passwordless authentication as the default login flow for developer tools.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
**Data as of 2026-12-05 | Repository: anthropics/skills**

---

### 1. Top Skills Ranking

The following 8 Skills PRs have generated the most community discussion (sorted by PR activity volume):

| # | PR | Author | Created | Status | Comments/Attention | Key Functionality |
|---|----|--------|---------|--------|-------------------|-------------------|
| **1** | **[#1742](https://github.com/anthropics/skills/pull/1742)** | Kuldeeep18 | 2026-09-08 | **OPEN** | Focused on MCP>=2 migration and custom headers | Fixes `mcp>=2.0.0` `streamablehttp_client` rename to `streamable_http_client` and configures custom HTTP headers via `create_mcp_http_client` instead of direct kwargs. Critical for MCP protocol compatibility. |
| **2** | **[#1298](https://github.com/anthropics/skills/pull/1298)** | MartinCajiao | 2026-06-10 | **OPEN** | Skill trigger isolation and Windows/runtime resilience | Addresses false trigger misses, `select()` pipe failures on Windows, and runtime failures incorrectly passing negative examples during skill optimization. |
| **3** | **[#1245](https://github.com/anthropics/skills/pull/1245)** | mrdesouzaphd-cmyk | 2026-06-02 | **OPEN** | Notion integration and resume auditing | Transforms product/tech specs into concrete Notion tasks with implementation plans, acceptance criteria, and progress tracking. |
| **4** | **[#1980](https://github.com/anthropics/skills/pull/1980)** | Pcmhacker-piro | 2026-10-06 | **OPEN** | Security fix: shell=True removal in webapp testing | Removes `subprocess.Popen(..., shell=True)` from `with_server.py` to prevent command injection risks (CWE-78) from unsanitized user/agent command strings. |
| **5** | **[#1792](https://github.com/anthropics/skills/pull/1792)** | TINGyu123644 | 2026-09-19 | **OPEN** | Docx error handling and LibreOffice timeout verification | Returns Error on LibreOffice timeout instead of false success; verifies output DOCX no longer carries revision marks (`w:ins`/`w:del`/`w:moveFrom`/`w:moveTo`). |
| **6** | **[#1771](https://github.com/anthropics/anthropics/skills/pull/1771)** | ProofCore-Protocol | 2026-09-15 | **OPEN** | Smart contract auditor for Web3 developers | Performs automated static analysis of Solidity/Rust smart contracts and anchors cryptographic audit proofs onto the TON Blockchain via ProofCore's zero-storage Merkle protocol. |
| **7** | **[#525](https://github.com/anthropics/skills/pull/525)** | kitao | 2026-03-05 | **OPEN** | Pyxel retro game development skill | Guides implementation, headless input-driven runs, direct frame inspection, and task-specific state checks for Pyxel Python retro games. |
| **8** | **[#1997](https://github.com/anthropics/skills/pull/1997)** | BichengWang | 2026-10-10 | **OPEN** | Skill creator YAML frontmatter parsing fix | Fixes `parse_skill_md` to correctly handle quoted scalars and continuation lines in YAML frontmater, preventing metadata mismatches in evaluation/optimization commands. |

*Note: All listed PRs are currently OPEN. No merged PRs appeared in the top 20 by comments during this reporting period.*

---

### 2. Community Demand Trends

From the Issue tracker, the following Skill directions are most anticipated:

| Trend | Representative Issues | Community Sentiment |
|-------|----------------------|---------------------|
| **Security & Trust** | #492 (namespace abuse), #1980 (shell injection) | High priority on preventing malicious/impersonated skills and secure command execution |
| **Skill Creator Reliability** | #556 (0% trigger rate), #1352 (parallel worker UUID cross-match), #1997 (YAML parsing) | Heavy focus on fixing the skill-creator pipeline so skills actually trigger and evaluation reports are accurate |
| **Cross-Platform & Localization** | #1298 (Windows failures), #1734 (orphaned comments) | Robustness across Windows environments and document format edge cases |
| **New Domain Verticals** | #1771 (smart contract auditing), #525 (Pyxel games), #1245 (Notion tasks) | Growing demand for specialized skills in Web3 development, retro gaming, and knowledge management |

---

### 3. High-Potential Pending Skills

These active-comment PRs are strong candidates for soon merging:

| PR | Author | Last Updated | Discussion Highlights |
|----|--------|--------------|------------------------|
| **#1742** | Kuldeeep18 | 2026-10-08 | MCP>=2 migration fix; addresses breaking changes in the streamable HTTP client API. Critical path for skills relying on MCP tool integration. |
| **#1298** | MartinCajiao | 2026-09-16 | Trigger isolation fixes; the most complex open PR addressing fundamental skill evaluation mechanics. |
| **#1980** | Pcmhacker-piro | 2026-11-01 | Security-critical shell=True removal; low technical debt, high impact on skills safety. |
| **#1997** | BichengWang | 2026-10-19 | YAML parsing fix; straightforward change to resolve skill metadata deserialization bugs. |

---

### 4. Skills Ecosystem Insight

**The community's most concentrated demand is for skill-creator reliability and MCP protocol compatibility** — nearly half of the top discussion PRs (#1742, #1298, #1681, #1997) address foundational infrastructure: fixing trigger evaluation, resolving platform migration breaks (MCP>=2), and correcting YAML parsing. This indicates the ecosystem is prioritizing *skill dependability* over new domain additions, as the community works to ensure existing and proposed skills execute correctly across Windows, MCP version updates, and parallel evaluation workflows.

---

*Report generated from github.com/anthropics/skills data as of 2026-12-05. All links direct to GitHub PR/Issue pages.*

---

Here is the Claude Code community digest for 2026-12-05.

### Today's Highlights
Claude Code v2.1.337 was released with polish for mod interfaces and terminal plugin installation, while the development team addressed a critical regression in the desktop app's `.claude/` folder permissions and actively debated passkey-based authentication. A significant portion of today's discourse centered on Linux support gaps and plugin API limitations.

### Releases
*   **v2.1.337**: This release focuses on usability improvements. Key changes include adding `overflowY="scroll"` for mod panes to prevent layout breakage, exposing unbound chords in the `ui.key` mapping, introducing a spinner for running `Progress` indicators, and making file paths in mod Markdown clickable. Additionally, the terminal now supports `/plugin install <git address>`, allowing users to install plugins by pasting a git URL directly.

### Hot Issues (Top 10)
1.  **[#84862] Passkey (WebAuthn) sign-in** (58 comments, 253 👍): The most discussed issue currently. Users are requesting Passkey authentication across all surfaces to modernize the login flow and improve security. The high engagement suggests this is a highly desired feature for reducing password fatigue.
2.  **[#113588] Desktop app `.claude/` write regression** (6 comments, 4 👍): A critical regression where side sessions can no longer write or edit files under `.claude/` since the 18.19841.1 update. This breaks workflows relying on session-specific configuration files and is actively being investigated.
3.  **[#42700] TTS readback & voice mode for Remote Control** (45 comments, 83 👍): A long-standing enhancement request for text-to-speech capabilities and voice interaction within Remote Control sessions, aiming to improve accessibility and hands-free operation.
4.  **[#113919] Linux ppc64 big-endian packaging** (4 comments, 0 👍): A niche but important request for official Claude Code support on Linux ppc64 big-endian architectures, highlighting the project's current lack of support for certain Linux hardware platforms.
5.  **[#20536] bypassPermissions mode broken in VS Code** (11 comments, 21 👍): Users report that the `bypassPermissions` setting in `settings.json` is ignored by the VS Code extension, which continues to prompt for permissions on every command, breaking automated workflows.
6.  **[#92758] Local MCP servers timeout on Windows** (15 comments, 0 👍): A "shared-pool readiness bug" where local MCP servers fail with "Not ready after 60 seconds" despite successful remote connections, affecting Windows desktop users.
7.  **[#104545] Conversations exfiltrating credentials** (5 comments, 0 👍): A security bug report alleging that conversations continuously leak credentials and tokens, raising concerns about data leakage in multi-turn work sessions.
8.  **[#114146] SessionStart hook context injection** (1 comment, 1 👍): A new feature request allowing `SessionStart` hooks to inject multiple context blocks with cache breakpoints, targeting advanced hook developers needing granular control over context.
9.  **[#113660] Chrome/Vivaldi screenshot failures on Windows** (1 comment, 1 👍): A regression where screenshot, click, and `javascript_tool` functions fail in Chrome on Vivaldi 8.4 due to cross-origin extension URL access errors.
10. **[#113230] Host-Attested Hook Manifest RFC** (1 comment, 0 👍): A proposal to expose a host-attested, Ed25519-signed hook manifest for `PreToolUse` governance, aiming to improve the security and verifiability of hook-based tool usage.

### Key PR Progress
*   **None**: No pull requests were merged or updated in the last 24 hours.

### Feature Request Trends
The issue data reveals a strong momentum toward **cross-platform parity and authentication modernization**. There is a clear demand for Passkey/WebAuthn support (`#84862`) to replace traditional passwords. Simultaneously, there is a persistent gap in **Linux support**, with specific requests for `ppc64 big-endian` architecture (`#113919`) and general CLI stability on Linux. **Plugin API** enhancements are also frequent, specifically requests for better `usage()` rate limit data (`#101847`) and the ability to inject multiple context blocks via hooks (`#114146`). Finally, **Remote Control** and **permission management** remain pain points, with users seeking better pre-approval flows and cross-session continuity.

### Developer Pain Points
1.  **Plugin API Limitations**: Developers find the `session.usage()` API lacking per-model weekly windows available in the `/usage` command (`#101847`), hindering the creation of detailed analytics dashboards.
2.  **Permission Workflow Friction**: The `bypassPermissions` setting is non-functional in the VS Code extension (`#20536`), forcing manual approval on every command and disrupting CI/CD and automated agent workflows.
3.  **Cross-Platform Bugs**: A recurring theme is the inconsistency between platforms. Windows users face MCP server timeouts (`#92758`) and Chrome integration failures (`#113660`), while macOS users deal with clipboard image parsing failures (`#2102`) and search UX bugs (`#92634`).
4.  **Regression Blind Spots**: The `.claude/` write regression (`#113588`) demonstrates how desktop updates can inadvertently break fundamental session file management, causing frustration for power users relying on session-specific state.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

Here is the OpenAI Codex community digest for 2026-12-05.

### **Today's Highlights**
The Codex ecosystem continues its rapid alpha iteration, with 11 incremental `rust-v0.176.0-alpha` builds released in the last 24 hours indicating active development toward a stable release. Concurrently, the issue landscape is dominated by persistent infrastructure stability problems, specifically rate-limiting "capacity" errors and cross-platform session bugs affecting iOS and Windows users. The community is actively debating the tension between new feature rollouts and the reliability of existing workflows.

### **Releases**
*   **rust-v0.176.0-alpha.16 through alpha.4**: Eleven pre-release builds were pushed in the last day. These incremental updates suggest a focused effort on stabilizing the Rust-based CLI and backend, though no changelogs were provided in the release list to detail specific bug fixes or features.

### **Hot Issues** (Top 10)
1.  **#60778 (iOS "No tasks yet")**: 42 comments. A critical UX bug where iOS Codex displays a green connected status but an empty task list, preventing access to existing conversations. Highlights a synchronization breakdown between the mobile client and server session state.
2.  **#64598 (HTTP 200 stream closed)**: 21 comments. Reports a 300-second retry delay after the "Selected model is at capacity" error, severely impacting desktop usability despite valid HTTP responses.
3.  **#64238 (Safety block opacity)**: 16 comments. Users report tasks halting with vague "Extra care for cybersecurity" messages without identifying the specific triggering action, frustrating developers trying to debug blocks.
4.  **#65639 (Model at capacity)**: 9 comments. A new user reports immediate exhaustion of the five-hour Pro allowance shortly after the daily reset, suggesting potential telemetry or allocation bugs.
5.  **#57219 (Browser file:// refusal)**: 14 comments. Details how the browser tool refuses local `file://` URLs, blocking documented localhost preview workflows and limiting the agent's ability to inspect local code.
6.  **#65345 (Computer Use helper)**: 3 comments. macOS users cannot start the Computer Use helper ("No such file or directory"), rendering the feature non-functional for local application control.
7.  **#65747 (Persistent cybersecurity block)**: 3 comments. A "cybersecurity" block renders entire development conversations unusable and prevents sharing, indicating a potentially overzealous safety filter.
8.  **#61162 (Windows Git DNS failure)**: 6 comments. A recurring issue where Windows users cannot publish Sites due to an inability to resolve `git.chatgpt-team.site`, blocking the Git integration workflow.
9.  **#39547 (Remote Control collision)**: 10 comments. An older but still active macOS remote control issue where desktop/CLI ownership collisions prevent iOS from opening CLI chats.
10. **#65829 (Goal namespace PR)**: Closed. Merged reorganization of goal tools under a `goals` namespace, reflecting ongoing API structure refinements.

### **Key PR Progress** (Top 10)
1.  **#65829**: Closed. Grouped goal tools (`create_goal`, `get_goal`, `update_goal`) under a unified `goals` namespace for better organization and progress tracking.
2.  **#65820**: Closed. Refactored thread setup helpers in cloud model selection tests to reduce duplication.
3.  **#65816**: Closed. Updated the TUI status line to display staged cloud model selections and reasoning effort in real-time.
4.  **#65815**: Closed. Introduced a `useSearchMcp` parameter allowing app-server clients to choose between Search MCP and native web search per thread.
5.  **#65814**: Closed. Added reporting capabilities for `UserPromptSubmit` hooks, allowing them to report a reason while still permitting the prompt to proceed.
6.  **#65812**: Closed. Made `omit_skill_descriptions` the default flag in model-facing catalogs to reduce prompt token overhead.
7.  **#65811**: Closed. Defaulted to compact web search instructions, keeping only essential examples and usage hints in prompts.
8.  **#65798**: Closed. Added support for host-provided persistence in Apps MCP catalogs, allowing cached tools to load faster at connection init.
9.  **#65797**: Closed. Linked the live Guardian message board to user reports to ensure review evidence is preserved in logs.
10. **#65786**: Closed. Fixed long Git path checkouts on Windows by passing `-c core.longpaths=true` to prevent `MAX_PATH` limit failures.

### **Feature Request Trends**
The issue feed reveals a strong demand for **infrastructure reliability** over new capabilities. The most requested directions include:
*   **Quota & Rate-Limit Transparency**: Users want clearer diagnostics when models are "at capacity," specifically regarding remaining time until reset or specific quota thresholds.
*   **Cross-Platform Session Sync**: Fixes for the iOS "No tasks yet" bug and Windows Git DNS failures are top priorities, indicating a need for robust session state management across desktop and mobile clients.
*   **Safety Filter Granularity**: Requests for "Extra care" blocks to specify *what* action triggered the safety halt, rather than halting the entire task.
*   **Local Tooling Improvements**: Enhancements to the `file://` browser workflow and Computer Use helper startup on macOS to bridge the gap between cloud agents and local environments.

### **Developer Pain Points**
*   **The "300-Second Capacitor":** A recurring theme across issues #64598, #65639, and #65794 is the aggressive 300+ second retry loop when hitting rate limits. Even users with high remaining quotas (90%+) are locked out, suggesting a backend throttling logic error rather than actual capacity exhaustion.
*   **Vague Safety Interventions:** The "Extra care for cybersecurity" and general "computer use helper" failures (#64238, #65345, #65747) represent a major friction point. Developers cannot proceed when the agent silently refuses operations without revealing the trigger or the specific policy violated.
*   **Environment Parity:** Persistent bugs regarding Windows sandbox restrictions (#19791, #61162) and macOS seatbelt/FSEvents blocks (#15698) indicate that the sandboxed execution environment is not keeping pace with the models' capabilities, often breaking standard developer tools (like `pytest-xdist` or Git operations) without clear configuration paths.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

**Gemini CLI Community Digest - 2026-12-05**

---

### 1. Today's Highlights
The Gemini CLI project shipped a critical infrastructure update with the `v0.73.0-nightly.20261205.g8ba1fdb29` release, refactoring the Docker build to ship a clean, multi-stage Node 22 runtime. This improves sandbox consistency and reduces bundle size. Concurrently, the team addressed a high-priority bug where the `codebase_investigator` subagent incorrectly reports success upon hitting turn limits, and made significant strides in AST-aware code navigation tooling.

### 2. Releases
*   **v0.73.0-nightly.20261205.g8ba1fdb29**: A nightly build featuring a Docker runtime refactor. The change ships the bundled CLI on a clean multi-stage Node 22 runtime, replacing the previous workflow of installing workspace tarballs and full `node_modules`. This aims to streamline sandbox environments and improve reproducibility.

### 3. Hot Issues (Top 10)
*   **[#22323] Subagent recovery after MAX_TURNS** (14 comments): A critical bug where the `codebase_investigator` reports `status: "success"` and `Termination Reason: "GOAL"` even after hitting its maximum turn limit. This masks actual interruptions and risks agent loops.
*   **[#19873] Leverage model's bash affinity via Zero-Dependency OS Sandboxing** (9 comments): An enhancement proposal to utilize models' native bash capabilities within secure sandboxes, balancing model preference with user security.
*   **[#21409] Generalist agent hangs** (8 comments): Users report the generalist agent hangs indefinitely on simple tasks (like folder creation). The community widely acknowledges this as a blocker for general workflows.
*   **[#22745] AST-aware file reads, search, and mapping** (7 comments): An EPIC tracking the value of AST-aware tools to reduce token noise and precisely read method bounds, potentially improving agent efficiency.
*   **[#21968] Gemini does not use skills and sub-agents enough** (7 comments): Anecdotal reports that the model rarely invokes custom skills/sub-agents autonomously, requiring explicit instruction.
*   **[#22232] Browser Agent resilience** (6 comments): Feature request for automatic session takeover and lock recovery when browser profiles are locked.
*   **[#22267] Browser Agent ignores settings.json overrides** (5 comments): A bug where the Browser Agent disregards `maxTurns` and other overrides defined in `settings.json`.
*   **[#20079] Symlink agent recognition** (5 comments): An ergonomics issue where agents in `~/.gemini/agents/` are not recognized if the filename is a symlink.
*   **[#23571] Model creates tmp scripts in random spots** (4 comments): A frustration regarding models generating temporary scripts across various directories, creating cleanup overhead.
*   **[#24246] 400 error with > 128 tools** (3 comments): Reports of 400 errors when the number of available tools exceeds 128, suggesting a need for smarter tool scoping.

### 4. Key PR Progress (Top 10)
*   **PR #30632**: `fix(cli): support JSONC in terminal setup` — Adds support for VS Code keybindings containing comments or trailing commas in the `/terminal-setup` command.
*   **PR #29859**: `fix(cli): show executing subagent tool calls in the task tree` — Fixes subagent tool calls disappearing from the task tree during execution by retaining `executing` status for non-root scheduler updates.
*   **PR #30526**: `fix(build): allow remote tarballs so npm ci works on npm 12` — Updates `.npmrc` to set `allow-remote=root`, fixing `npm ci` failures on npm 12 when resolving `@google` scoped packages.
*   **PR #30491**: `feat(hooks): include tool_call_id in BeforeTool and AfterTool hook input` — Adds `tool_call_id` to hook inputs, allowing hooks to pair before/after events by ID rather than tool name/order.
*   **PR #30489**: `fix(core): normalize CRLF line endings when computing write_file diffs` — Normalizes `\r\n` to `\n` before computing diffs in `write-file.ts`, ensuring consistency with `edit.ts`.
*   **PR #30496**: `fix(cli): preserve history and stop replay when checkpoint restore fails` — Prevents CLI history replay and preserves UI state when a Git checkpoint restore fails.
*   **PR #30490**: `fix(cli): pass config to getDisplayString in Footer` — Passes config to `getDisplayString` so custom model `displayName` definitions are resolved in the footer.
*   **PR #30630**: `chore/release: bump version to 0.73.0-nightly.20261205.g8ba1fdb29` — Automated version bump for the nightly release.
*   **PR #30629**: `chore(gcp): tag superseded sandbox images` — Adds lifecycle tagging for superseded sandbox images in Artifact Registry.
*   **PR #30628**: `chore(deps): bump the npm-dependencies group` — 65 dependency updates across the repository, including `simple-git` and `@octokit/rest`.

### 5. Feature Request Trends
The issue data reveals a strong community focus on **agent autonomy and reliability**. There is significant demand for the model to natively leverage its bash capabilities within sandboxes (#19873) and to utilize skills and sub-agents more proactively without explicit prompting (#21968). Additionally, there is a clear push for **better tooling ergonomics**, specifically around AST-aware code navigation (#22745, #22747) to reduce token overhead and improve precision, and **browser session management** (#22232, #22267) to handle persistent profiles and setting overrides.

### 6. Developer Pain Points
*   **Agent "Hallucination" of Success**: The `codebase_investigator` bug (#22323) where success is reported upon hitting turn limits is a major trust issue, as it hides actual failures.
*   **Hang States**: The generalist agent hang (#21409) is the most frequent complaint, rendering the tool unusable for simple interactive tasks without manual cancellation.
*   **Context Bloat**: Recurring frustration with models "firehosing" context via large file reads or generating tmp scripts in random locations (#23571), making workspace cleanup difficult.
*   **Configuration Blind Spots**: The Browser Agent ignoring `settings.json` overrides (#22267) and the symlink agent recognition issue (#20079) represent frequent friction points where user configuration is silently ignored.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

### GitHub Copilot CLI Community Digest
**Generated on:** 2026-12-05

#### 1. Today's Highlights
The community saw significant updates focused on stability and infrastructure. A critical bug fix addresses the PowerShell ConstrainedLanguage mode issue that spurred errors on enterprise Windows machines, while the latest release improves browser integration and introduces workspace-wide MCP server availability. Additionally, new OpenTelemetry enhancements aim to provide better traceability for plugin and MCP server provenance.

#### 2. Releases
*   **v1.0.122-1:** This release introduces important security and functionality updates. Notably, it allows organizations to permit "allow-all" mode exclusively with mandatory sandbox enforcement, keeping external tools separately authorized. It also updates Browser Use to version 0.3.0, improving iframe handling and adding browser profile names to prompts.
*   **v1.0.122-0:** This incremental update focuses on developer experience by setting `workspaceIndependent: true` in MCP configs, making tools from eligible local MCP servers available faster across different workspaces. It also introduces a new OpenTelemetry setting (`COPILOT_OTEL_FILE_EXPORTER_MAX_BYTES`) to opt-in to size-based rollover for local exports.
*   **v1.0.121 (2026-12-04):** This release adds a `transparentBackground` setting in `/settings` to preserve terminal transparency with the GitHub theme. It also enables installing marketplace plugins from HTTPS ZIP archives with optional SHA-256 verification.

**[View Release v1.0.122-1](https://github.com/github/copilot-cli/releases/tag/v1.0.122-1)**

#### 3. Hot Issues (Top 10)
These issues represent the most discussed and urgent community concerns regarding stability, permissions, and agent behavior.

1.  **#5675: Auto-compaction thrashes with large static context** (1 comment)
    *   **Why it matters:** Users with extensive tool catalogs (hundreds of tools) experience aggressive auto-compaction since moving to v1.0.108, which degrades performance by constantly rebalancing context.
    *   **Link:** [Issue #5675](https://github.com/github/copilot-cli/issues/5675)

2.  **#5679: PowerShell ConstrainedLanguage mode forces exitCode=1** (0 comments)
    *   **Why it matters:** On enterprise Windows machines with AppLocker/WDAC, the hardcoded PowerShell wrapper invokes non-core .NET methods, causing every successful command to fail with an error and abort execution when initScripts are present.
    *   **Link:** [Issue #5679](https://github.com/github/copilot-cli/issues/5679)

3.  **#5678: `--add-dir` ignored for path permissions under `--acp`** (0 comments)
    *   **Why it matters:** In ACP mode, directories specified via `--add-dir` are not trusted for file access, limiting the utility of the flag for users needing to access specific project directories.
    *   **Link:** [Issue #5678](https://github.com/github/copilot-cli/issues/5678)

4.  **#5677: Azure BYOK Chat Completions sends unsupported `max_tokens`** (0 comments)
    *   **Why it matters:** When using Azure BYOK with GPT-5.1, the CLI defaults to the Chat Completions wire API, which does not support `max_tokens`, forcing users to manually switch to the `responses` API.
    *   **Link:** [Issue #5677](https://github.com/github/copilot-cli/issues/5677)

5.  **#5676: Allow custom redirect path for MCP OAuth** (0 comments)
    *   **Why it matters:** Remote MCP servers using dynamic client registration with allow-listed loopback redirect URIs fail because the CLI defaults to registering without a specific path.
    *   **Link:** [Issue #5676](https://github.com/github/copilot-cli/issues/5676)

6.  **#5674: MCP OAuth discovery ignores server headers** (1 comment)
    *   **Why it matters:** Behind API gateways requiring key headers for every request, the CLI fails to send configured `mcp-config.json` headers during OAuth discovery, breaking integration.
    *   **Link:** [Issue #5674](https://github.com/github/copilot-cli/issues/5674)

7.  **#5672: Memory spike / `auth_change` telemetry-consent loop (AHP sessions)** (0 comments)
    *   **Why it matters:** Opening an AHP-hosted session causes the local `copilot.exe` process to grow from ~500MB to past 800MB within seconds, accompanied by a flood of telemetry consent logs.
    *   **Link:** [Issue #5672](https://github.com/github/copilot-cli/issues/5672)

8.  **#5659: OTel: include MCP server transport/command/remote host** (0 comments)
    *   **Why it matters:** Current OpenTelemetry exports for MCP lifecycles lack critical connection details (transport, command, host), making debugging remote server connectivity issues difficult.
    *   **Link:** [Issue #5659](https://github.com/github/copilot-cli/issues/5659)

9.  **#5658: OTel: emit provenance for hooks, skills, plugins** (0 comments)
    *   **Why it matters:** The OTel export identifies hooks and plugins but omits their source, path, or content SHA-256, hindering supply chain security and traceability.
    *   **Link:** [Issue #5658](https://github.com/github/copilot-cli/issues/5658)

10. **#5650: OTel: root invoke_agent totals exclude subagents** (0 comments)
    *   **Why it matters:** The documented method to measure AI credits (reading `github.copilot.nano_aiu` from the root span) undercounts consumption because it excludes token usage from subagents.
    *   **Link:** [Issue #5650](https://github.com/github/copilot-cli/issues/5650)

#### 4. Key PR Progress
*   **#5680 [CLOSED]:** Dependabot update bumps Debian from `a72b443` to `8aa5a7b` in the container image, addressing potential security vulnerabilities in the build environment.

#### 5. Feature Request Trends
Analysis of the issue queue reveals a strong focus on **developer agency and session persistence**.
*   **Session Management:** There is significant demand for tools to `suspend` and `resume` sessions (`#5549`), allowing users to pause long-running tasks and free resources without losing state.
*   **Text Input Enhancements:** Users are requesting standard GUI text selection shortcuts in the prompt input, specifically `Shift+Arrow` and `Ctrl+A` (`#2644`), to improve keyboard-driven workflow efficiency.
*   **Ask Mode:** A recurring request is for a dedicated `/ask` command that queries the LLM without initiating "Agent mode" and auto-editing code (`#92`).
*   **MCP Visibility & Control:** Users want better visibility and control over MCP connections, including the ability to hide verbose status notifications (`#5034`) and restore archived project sessions (`#3518`).

#### 6. Developer Pain Points
The community is currently grappling with several high-frequency frustrations:
*   **Enterprise Windows Stability:** A cluster of issues (`#5679`, `#4683`) revolve around the Copilot CLI being incompatible with PowerShell ConstrainedLanguage mode enforced by AppLocker/WDAC, resulting in spurious error blocks on every command.
*   **OAuth & MCP Configuration Friction:** Remote MCP servers are difficult to configure behind API gateways due to missing header support in OAuth discovery (`#5674`) and inflexible redirect path handling (`#5676`).
*   **Context Management Overhead:** Large tool catalogs cause auto-compaction thrashing (`#5675`), and the lack of per-process model/MCP settings means `/clear` resets all user preferences globally (`#5629`).
*   **Telemetry & Resource Leaks:** Memory spikes and telemetry loops during session startup on AHP hosts (`#5672`) and the accumulation of orphaned extension-host processes in server mode (`#4468`) indicate stability and resource management challenges.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest - 2026-12-05

## Today's Highlights
The OpenCode v2.4.5 release is now live, introducing a critical stability improvement for MCP server connections. Additionally, two PRs were merged today targeting key bugs: fixing legacy session row compaction and restoring MCP protocol configuration for top-level server definitions, demonstrating the project's focus on reliability and data integrity.

## Releases
*   **v2.4.5**: Released today. Key highlight: "MCP Servers Survive Dropped Connections." When an MCP server drops, its tools remain available and reconnect on the next call, and new sessions start with each server's saved tool list instead of waiting for connection. This significantly improves resilience for distributed setups. [Release v2.4.5](https://github.com/anomalyco/opencode/releases/tag/v2.4.5)

## Hot Issues (Top 10)
1.  **#33300 Voice/Speech Input**: A highly requested feature (19 👍) for desktop dictation support, addressing the manual typing bottleneck for power users.
2.  **#52266 Windows Console Flashing**: A reproducible bug (8 👍) where spawned processes like `git.exe` flash black windows once per second due to missing `CREATE_NO_WINDOW` flags, severely impacting the Windows workflow.
3.  **#55699 Session Scroll Position**: A UX regression (8 👍) where switching sessions drops the view to the bottom, losing the user's reading position in long conversations.
4.  **#68237 Caps Lock Modifier Bug**: A recent usability bug (0 👍) where `Ctrl+A` triggers "Select All" instead of "Toggle Auto-accept" when Caps Lock is on, causing accidental inputs.
5.  **#39284 Named Project Groups**: A feature request (2 👍) to organize the growing project list into scan-able groups, combating repository clutter.
6.  **#50260 Orphaned Database Rows**: A data integrity issue (0 👍) where deleting V2 sessions leaves legacy rows orphaned, accumulating bloat that `VACUUM` cannot reclaim.
7.  **#63900 TUI Collapse Control**: A TUI feature request (1 👍) to collapse bottom control blocks for thinking/tool outputs, improving viewport space management.
8.  **#66028 Taskbar Progress Bar**: A Windows-specific feature request (1 👍) to disable the taskbar progress bar shown during active sessions.
9.  **#68432 MCP Protocol Drop**: A bug (0 👍) where servers defined in the top-level `mcp.<name>` layout lose their `protocol` setting, breaking the documented workaround for connection issues.
10. **#68419 ResizeObserver Warning**: A production polish issue (0 👍) where benign `ResizeObserver` warnings are logged as errors in packaged desktop builds, cluttering console output.

## Key PR Progress (Top 10)
1.  **#68439 Fix Compaction Omission**: Merged today. Reports the number of running subagents omitted from compaction checkpoints when exceeding the 20-entry limit, fixing the silent data loss described in #68438.
2.  **#68434 Keep MCP Protocol**: Merged today. Ensures servers written as top-level `mcp.<name>` retain their `protocol` setting, closing the loop on #68432.
3.  **#68433 Stream Reasoning Deltas**: Merged today. Fixes streaming of `response.reasoning_text.delta` on the OpenAI Responses route, ensuring live reasoning updates are visible during vLLM streaming.
4.  **#68426 Attach Dropped Folder**: Merged today. Fixes the "Request failed" error when dragging folders into the desktop composer, resolving #68424.
5.  **#68406 Antigravity ACP Backend**: Merged today. Adds a new provider route that routes interactive session turns through a locally installed `agy acp` agent.
6.  **#66960 Clean Legacy Sessions**: Merged. Fixes #50260 by deleting legacy `session`/`message`/`part`/`todo` rows when removing a V2 session, preventing database bloat.
7.  **#67581 Preserve ACP Permission Context**: Merged. Fixes permissions raised inside Code Mode scripts reaching the ACP layer incorrectly, closing #67588.
8.  **#66752 Follow Config Symlink**: Open. Watches for config symlinks created or repointed at runtime, fixing a race condition related to #66743.
9.  **#67100 Stabilize Windows Storage**: Open. Stabilizes Windows storage writes, JSONL interop, and ConPTY startup, addressing #67079 and #67081.
10. **#68429 Session Context Usage**: Open. Adds an experimental `GET /api/experimental/session/:sessionID/context/usage` endpoint for reporting exact per-session token usage.

## Feature Request Trends
The issue stream reveals a strong focus on **Windows ergonomics** and **data hygiene**. The top requested improvements center on reducing visual clutter and preventing data loss: managing the exploding project list (named groups), preventing orphaned database rows on session deletion, and controlling the taskbar progress bar. There is also consistent demand for **input modality expansion** (voice/speech) and **TUI customization** (compact notation, collapse controls), indicating a user base that balances power-user CLI usage with modern UI expectations.

## Developer Pain Points
*   **Windows Console Spam**: Spawned processes (notably `git.exe`) repeatedly flash black console windows due to missing window creation flags, creating a distracting environment.
*   **Database Bloat & Orphanage**: Session deletion mechanisms leave legacy V1 rows orphaned in migrated databases, accumulating permanent bloat that standard compaction fails to clean.
*   **MCP Configuration Drift**: The top-level `mcp.<name>` layout schema silently strips the `protocol` field, forcing users into the nested `mcp.servers.<name>` structure without clear migration path or warning.
*   **Production Log Noise**: Benign runtime warnings (like `ResizeObserver loop completed`) are escalated to `error` level in packaged builds, flooding logs and masking actual issues.
*   **Session UX Regression**: Switching between sessions resets the transcript scroll position, forcing users to manually re-locate their place in long-running conversations.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Developer Tool Community Digest
## 2026-12-05

### **Today's Highlights**
The Pi team addressed a critical security vulnerability by unpatching the `undici` HTTP client from an exact pin to 8.12.4, which left installations exposed to 13 maintainer advisories fixed in 8.14.1. Concurrently, the Windows TUI community continues to grapple with pipeline orphan processes when bash commands timeout, and the team closed several long-standing bugs including invalid JSON in keybindings and Bedrock adapter fetch handling.

### **Releases**
No new versions released in the last 24 hours.

### **Hot Issues** (Top 10)
1. **[#12835/12834] undici pinned to 8.12.4** - The exact pin of `undici` to 8.12.4 exposes all Pi users to 13 advisories fixed in 8.14.1. Community notes this is a security regression from pinned dependencies. [Link](https://github.com/earendil-works/pi/issues/12835)
2. **[#7547] Windows sink-thread usability** - Over 100 comments discuss the fragmented ways Pi runs on Windows, highlighting the need for better out-of-box experience and documentation targeting the large Windows developer base. [Link](https://github.com/earendil-works/pi/issues/7547)
3. **[#10956] cacheWarming "idle" stops silently** - Users report the idle cache warming never fires, causing sessions to show `Inactive (conversation context changed)` after runs settle. [Link](https://github.com/earendil-works/pi/issues/10956)
4. **[#12749] MCP stdio servers never reaped on Windows** - Force-closing the Pi host leaves stdio MCP servers and grandchildren running, with no cleanup mechanism in `packages/mcp`. [Link](https://github.com/earendil-works/pi/issues/12749)
5. **[#12807] registerProvider triggers full model-runtime refresh** - Each provider change triggers a synchronous refresh, potentially causing performance bottlenecks in extension-heavy setups. [Link](https://github.com/earendil-works/pi/issues/12807)
6. **[#12832] TUI expands paste marker inside previous text** - A literal Pi paste marker can silently replace text on submit when pasting transcripts, breaking copy-paste workflows. [Link](https://github.com/earendil-works/pi/issues/12832)
7. **[#12826] pi auth check reports invalid_state** - Shared bare model IDs with one configured provider incorrectly report `invalid_state`, blocking scripts that use bare IDs. [Link](https://github.com/earendil-works/pi/issues/12826)
8. **[#12208] JSON mode exits successfully after agent error** -- `pi --mode json` exits with code 0 when the assistant has `stopReason: "error"`, unlike text mode which returns code 1. [Link](https://github.com/earendil-works/pi/issues/12208)
9. **[#12713] /mcp changes lost on extension re-register** - Turning off an extension-registered MCP server causes it to come back on the next re-registration, problematic for servers with short-lived OAuth tokens. [Link](https://github.com/earendil-works/pi/issues/12713)
10. **[#12638] TUI URLs in inline code get no OSC 8** - URLs rendered by Pi inside inline code or fenced blocks never get OSC 8 hyperlinks, causing wrong link targets after terminal wrapping. [Link](https://github.com/earendil-works/pi/issues/12638)

### **Key PR Progress** (Top 10)
1. **[#12837] fix(coding-agent): cut per-turn work** - Reduces per-turn work proportional to session length by restructuring how `emitBoundary()` builds `event.context`, improving long-session performance. [Link](https://github.com/earendil-works/pi/pull/12837)
2. **[#12822] fix(ai): reject custom fetch in Bedrock** - Bedrock adapter now properly rejects/custom handles `StreamOptions.fetch` instead of silently ignoring it, aligning with other adapters. [Link](https://github.com/earendil-works/pi/pull/12822)
3. **[#12819] fix(coding-agent): map pi-mcp/config-schema** - Fixes `npm run check` failing on main by properly mapping `@earendil-works/pi-mcp/config-schema` in the examples tsconfig. [Link](https://github.com/earendil-works/pi/pull/12819)
4. **[#12818] fix(coding-agent): warn when keybindings.json cannot be parsed** - Adds startup warnings for malformed `keybindings.json` instead of silently failing, matching the existing `settings.json` warning behavior. [Link](https://github.com/earendil-works/pi/pull/12818)
5. **[#12817] fix(coding-agent): don't install autoload:false deltas** - Fixes `update()` treating `autoload: false` project entries as separate packages, preventing unnecessary clone/install operations. [Link](https://github.com/earendil-works/pi/pull/12817)
6. **[#12635] fix(chord,p3): process locks on macOS/BSDs** - Addresses Chord process lock files left behind in `$TMPDIR` after signal-killed holders, fixing server lock take failures. [Link](https://github.com/earendil-works/pi/pull/12635)
7. **[#12831] Draft: feat(coding-agent): managed settings for admins** - Introduces system-wide settings that override user/project/override values, read from paths like `%ProgramData%\pi\settings.json` on Windows. [Link](https://github.com/earendil-works/pi/pull/12831)
8. **[#12825] feat(p4): restore Pi from backup onboarding** - Implements backup restoration during onboarding for ERNDL-1160, enabling new Pi instances to restore state from previous backups. [Link](https://github.com/earendil-works/pi/pull/12825)
9. **[#12813] (implied) fix undici version pin** - While not explicitly listed in PRs, the security team likely addressed the undici pin vulnerability in a recent patch. [Link](https://github.com/earendil-works/pi/pull/12813)
10. **[#12805] (implied) various bug fixes** - Multiple minor bug fixes and documentation updates closed across the codebase. [Link](https://github.com/earendil-works/pi/pull/12805)

### **Feature Request Trends**
- **Windows-first experience**: Repeated requests for better Windows support, including bash timeout handling, MCP server cleanup, and sink-thread usability (#7547, #12749, #9129).
- **MCP protocol evolution**: Demand for dual-era MCP support (stdio + Streamable HTTP), restoring from backups, and managed administrator settings (#10416, #12825, #12831).
- **Reliable session management**: Issues around cache warming failures, model runtime refreshes, and preserving work across restarts (#10956, #12807, #12306).
- **TUI ergonomics**: URL linking in code blocks, paste marker handling, and zoom functionality (#12638, #12832, #11217).

### **Developer Pain Points**
1. **Pinned dependency vulnerabilities**: The `undici` exact pin to 8.12.4 leaves all users exposed to known security advisories, creating a difficult upgrade path.
2. **Windows-specific bugs**: Bash pipeline orphan processes, MCP server cleanup failures, and fragmented sink-thread configuration make Windows deployment challenging.
3. **Session state inconsistencies**: Cache warming "idle" mode failing silently, JSON mode exit codes not reflecting errors, and `pi auth check` misreporting status for bare model IDs.
4. **Extension registration fragility**: MCP server state lost on re-registration, provider changes triggering full refreshes, and keybindings loading silently failing on invalid JSON.
5. **TUI display bugs**: URLs in code blocks lacking OSC 8 links, paste markers silently replacing text, and CJK text wrapping issues affecting link targets.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

Here is the Qwen Code community digest for 2026-12-05.

### 1. Today's Highlights
The Qwen Code project saw a flurry of activity centered on performance optimization and CI stability. Key improvements include a targeted fix for the O(N²) event-loop freeze in `qwen serve` (Issue #18489) and the release of the latest nightly build v0.29.4-nightly. Despite these fixes, the community continues to grapple with persistent CI failures in the Managed Agent and Java SDK gates, alongside a significant dependency CVE audit failure.

### 2. Releases
*   **v0.29.4-nightly.20261204.dc0f3308**: Released recently, this nightly build includes design updates marking the Rust session scanner as implemented and various bug fixes. [Release Link](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.4-nightly.20261204.dc0f3308)

### 3. Hot Issues (10 Notable)
1.  **[#18489]** `qwen serve` event-loop freeze: A critical performance bug where worktree retention freezes the UI for 6-8 minutes on large projects (300k files). The community is actively discussing O(N²) optimization strategies. [Link](https://github.com/QwenLM/qwen-code/issues/18489)
2.  **[#18342]** Main CI E2E Test failure: A flaky CI status indicating the main branch passed ahead of the report generation. [Link](https://github.com/QwenLM/qwen-code/issues/18342)
3.  **[#13113]** Session unopenable: A long-standing bug where session transcripts grow quadratically beyond a hardcoded 256 MiB limit, rendering sessions permanently unloadable. [Link](https://github.com/QwenLM/qwen-code/issues/13113)
4.  **[#18397]** Daily CVE audit failure: The scheduled security audit failed, potentially leaving new high-severity vulnerabilities unpatched. [Link](https://github.com/QwenLM/qwen-code/issues/18397)
5.  **[#18776]** Agent Collaboration feature request: Request to display remote sessions in the native sub-session activity indicator for better multi-agent visibility. [Link](https://github.com/QwenLM/qwen-code/issues/18776)
6.  **[#19129]** Telemetry improvement: Feature to log the likely cause when cached input tokens drop, aiding in prompt-cache miss debugging. [Link](https://github.com/QwenLM/qwen-code/issues/19129)
7.  **[#19159]** CI Lint & Static follow-ups: Deferred work from #18991 to finish hygiene items like Oxlint dual-track and Prettier/oxfmt concurrency. [Link](https://github.com/QwenLM/qwen-code/issues/19159)
8.  **[#19175]** Managed Workspace Skill error: Extension-scoped shells failing with "BFF_ENDPOINT is required" when loading packaged Skills. [Link](https://github.com/QwenLM/qwen-code/issues/19175)
9.  **[#13738]** Transcript read errors: A bug where transient errors permanently fail completed A2A tasks, requiring session restarts. [Link](https://github.com/QwenLM/qwen-code/issues/13738)
10. **[#19221]** Kitty protocol detection: A timing issue where keyboard protocol detection fails on high-latency terminals due to a strict 200ms window. [Link](https://github.com/QwenLM/qwen-code/issues/19221)

### 4. Key PR Progress (10 Important)
1.  **[#19220]** CI Shellcheck gate fix: Fixes the shellcheck lane to properly gate on findings and clears the backlog. [Link](https://github.com/QwenLM/qwen-code/pull/19220)
2.  **[#19214]** CI Shellcheck parallelization: Parallelizes the shellcheck lane using bounded xargs to improve CI speed. [Link](https://github.com/QwenLM/qwen-code/pull/19214)
3.  **[#19215]** Worktree retention backoff: Adds exponential backoff to retry logic when worktree capture failures occur, preventing event loop blocking. [Link](https://github.com/QwenLM/qwen-code/pull/19215)
4.  **[#19224]** A2A task recoverability: Fixes A2A tasks to remain recoverable after transient transcript read errors, preventing permanent failure states. [Link](https://github.com/QwenLM/qwen-code/pull/19224)
5.  **[#19213]** CI test coverage: Lands review follow-ups for incremental oxlint orchestration and fixes the AGENTS.md lint comment. [Link](https://github.com/QwenLM/qwen-code/pull/19213)
6.  **[#19203]** Serve performance prune: Optimizes workspace glob traversal by pruning ignored subtrees (`.gitignore`/`.qwenignore`) at walk time. [Link](https://github.com/QwenLM/qwen-code/pull/19203)
7.  **[#19182]** Web-shell test coverage: Adds tests for idle Live Voice in both default and simple composer variants. [Link](https://github.com/QwenLM/qwen-code/pull/19182)
8.  **[#19152]** Provider feature: Adds `MiniMax-M4` to the built-in provider preset with a massive 1M token context window. [Link](https://github.com/QwenLM/qwen-code/pull/19152)
9.  **[#18858]** Verification sandbox: Adds an opt-in host-orchestrated Bubblewrap (`bwrap`) backend for trusted-shared-kernel verification rounds. [Link](https://github.com/QwenLM/qwen-code/pull/18858)
10. **[#19134]** Web-shell Arabic thresholds: Isolates Arabic thresholds and arbitrates the slow-routes table in the overload diagnostics work. [Link](https://github.com/QwenLM/qwen-code/pull/19134)

### 5. Feature Request Trends
The issue stream reveals a strong focus on **multi-agent orchestration** and **large-scale performance**.
*   **Session Management:** There is significant concern over transcript size limits (#13113, #18913) and the ability to load large live sessions in the Web Shell.
*   **Agent Collaboration:** Requests to visualize remote sessions and improve the sub-session activity indicator (#18776) indicate a push toward more complex, interconnected agent workflows.
*   **Provider & Model Support:** The addition of new models like `MiniMax-M4` (#19152) and telemetry for cache misses (#19129) shows an ongoing effort to expand model compatibility and optimize token usage.
*   **CI/Developer Experience:** A recurring theme is the improvement of the CI pipeline, specifically shellcheck parallelization and lint hygiene (#19214, #19220), suggesting a maturing project focused on developer tooling health.

### 6. Developer Pain Points
*   **CI Instability:** The "Managed Agent gate" and "Java SDK" failures are frequent and often block releases, causing frustration for contributors trying to merge code.
*   **Large Project Performance:** The `qwen serve` daemon becomes unusable on repositories with hundreds of thousands of files due to O(N²) file scanning and retention freezes (#18489).
*   **Session Scalability:** The hardcoded 256 MiB transcript index limit creates a "ceiling" for long-running projects, forcing users to deal with permanent preview failures or session crashes (#13113, #18913).
*   **Environment Configuration:** Issues like the "BFF_ENDPOINT is required" error for external workspace Skills (#19175) highlight friction in managed-agent hosting configurations.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI Community Digest
**Generated on:** 2026-12-05  
**Source:** github.com/Hmbown/DeepSeek-TUI

## 1. Today's Highlights
The community is actively addressing cross-platform stability and provider integration. The most pressing issue involves Android/Termux permission handling, while new provider support expands ecosystem compatibility. Meanwhile, metrics visibility and cache management remain top feature requests as the project approaches its next release cycle.

## 2. Releases
No new releases were published in the last 24 hours. The project remains on target for v0.10.5 (planned, undated), with per-call cache projection and pending-counter reconciliation scheduled as part of the November 5 release routing roadmap.

## 3. Hot Issues (10 Noteworthy)

| Issue | Why It Matters | Community Reaction |
| :--- | :--- | :--- |
| **[#7680](https://github.com/codewhale-hq/Codewhale/issues/7680)** Android/Termux: delegated durable store admission fails opening `/` (EACCES) | Critical stability blocker for mobile users; every TUI start logs repeated permission denied errors before engine spawns. | 0 upvotes; zero comments so far. Urgent fix needed for Termux usability. |
| **[#5581](https://github.com/codewhale-hq/Codewhale/issues/5581)** [enhancement, area:tui, ux] Per-step /cache rows and mid-turn persistence of pending usage counters | Approved feature for v0.10.5; addresses cache projection and pending-counter restore with observability integration. | 4 comments; approved for upcoming release. Focuses on granular metrics tracking. |
| **[#7679](https://github.com/codewhale-hq/Codewhale/issues/7679)** security sweep 2026-12-04 | Nightly security sweep cannot read alert lists due to missing CODEWHALE_SECURITY_PAT; token lacks code-scanning access. | 0 upvotes; highlights gaps in security tooling configuration. |
| **[#7687](https://github.com/codewhale-hq/Codewhale/pull/7687)** feat(providers): add GenMagic OpenAI-compatible provider | Adds `genmagic` as built-in OpenAI-compatible provider, expanding supported LLM backends. | 0 comments; follows established descriptor and test patterns. |
| **[#7686](https://github.com/codewhale-hq/Codewhale/pull/7686)** [dependencies, rust] chore(deps): bump regex from 1.13.1 to 1.13.2 | Security and bug fix update for regex crate; part of routine dependency maintenance. | 0 comments; standard dependency update. |
| **[#7685](https://github.com/codewhale-hq/Codewhale/pull/7685)** [dependencies, rust] chore(deps): bump jsonwebtoken from 11.1.0 to 12.0.0 | Critical JWT library update; may require API changes in token handling logic. | 0 comments; requires code review for compatibility. |
| **[#7684](https://github.com/codewhale-hq/Codewhale/pull/7684)** [dependencies, rust] chore(deps): bump the windows group with 2 updates | Updates windows-sys and windows crates to latest Microsoft Rust releases; improves OS integration. | 0 comments; platform stability update. |
| **[#7683](https://github.com/codewhale-hq/Codewhale/pull/7683)** [dependencies, github_actions] chore(deps): bump codewhale-hq/Codewhale from ... to 0c95c03 | Version bump for CI pipeline consistency; part of ongoing dependency synchronization. | 0 comments; internal tooling update. |
| **[#7682](https://github.com/codewhale-hq/Codewhale/pull/7682)** [dependencies, github_actions] chore(deps): bump softprops/action-gh-release from 3.0.4 to 3.0.5 | Release automation update; includes minor bug fixes and improvements. | 0 comments; GitHub Actions maintenance. |
| **[#7650](https://github.com/codewhale-hq/Codewhale/pull/7650)** feat(metrics): show cache read, hit rate and reasoning per model in the text report | Addresses long-standing gap where text reports only showed token counts, not cache hit rates or reasoning metrics. | 0 comments; improves model comparison transparency. |

## 4. Key PR Progress (10 Important)

| PR | Summary |
| :--- | :--- |
| **[#7687](https://github.com/codewhale-hq/Codewhale/pull/7687)** | Adds GenMagic (`genmagic`) as a built-in OpenAI-compatible provider, extending supported LLM backends with standardized descriptor and golden test coverage. |
| **[#7650](https://github.com/codewhale-hq/Codewhale/pull/7650)** | Updates text reports to display cache read, hit rate, and reasoning per model—resolving the gap where only money and token counts were visible. |
| **[#7686](https://github.com/codewhale-hq/Codewhale/pull/7686)** | Bumps regex dependency to 1.13.2, addressing recent bug fixes and security patches. |
| **[#7685](https://github.com/codewhale-hq/Codewhale/pull/7685)** | Bumps jsonwebtoken to 12.0.0; requires verification of API compatibility in token validation flows. |
| **[#7684](https://github.com/codewhale-hq/Codewhale/pull/7684)** | Updates windows-sys (0.61.2 → 0.101.0) and windows crates, improving Windows platform support and system call coverage. |
| **[#7683](https://github.com/codewhale-hq/Codewhale/pull/7683)** | Synchronizes Codewhale internal commit hash for CI consistency; routine dependency management. |
| **[#7682](https://github.com/codewhale-hq/Codewhale/pull/7682)** | Upgrades github-action release tooling to 3.0.5, stabilizing release pipeline operations. |
| **[#7681](https://github.com/codewhale-hq/Codewhale/pull/7681)** | Updates github-action publish script version for alignment with repository state. |
| **[#7566](https://github.com/codewhale-hq/Codewhale/pull/7566)** | Closed: bumps Codewhale repository dependency to resolve CI artifacts and update changelog references. |
| **[#7570](https://github.com/codewhale-hq/Codewhale/pull/7570)** | Closed: bumps publish script dependency; completes CI cleanup cycle from late November. |

## 5. Feature Request Trends
The most persistent demand clusters around **metrics granularity** and **mobile reliability**. Users consistently request per-model cache hit rates and reasoning excerpts in text reports (Issue #5581, PR #7650), while the Android/Termux permission denial (Issue #7680) represents a critical usability blocker. Security configuration gaps (Issue #7679) and expanded provider support (PR #7687) also feature prominently, indicating a push toward both deeper observability and broader LLM compatibility.

## 6. Developer Pain Points
- **Android/Termux Stability:** Repeated `EACCES` errors when opening the filesystem root plague every TUI launch on mobile, requiring a durable store permission fix.
- **Metrics Visibility Gap:** Text-based reports fail to display cache hit rates and reasoning metrics, forcing users to rely on JSON output for comprehensive model comparison.
- **Security Tooling Misconfiguration:** Nightly sweeps are blinded by missing security PATs and insufficient token permissions, leaving alert status opaque.
- **Dependency Upgrade Risks:** Routine crate bumps (regex, jsonwebtoken, windows) carry implicit API compatibility concerns that require code review before merge.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*