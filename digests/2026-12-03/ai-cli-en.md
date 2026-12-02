# AI CLI Tools Community Digest 2026-12-03

> Generated: 2026-12-02 21:13 UTC | Tools covered: 10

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

The AI CLI tool ecosystem on 2026-12-03 is characterized by a maturation phase marked by intense focus on stability, platform parity, and developer experience. While the initial wave of "v1.0" launches has stabilized, communities are now heavily investing in incremental refinements—addressing sandboxing bugs, session persistence, and cross-platform consistency. There is a clear industry shift from feature proliferation to reliability hardening, with significant community energy directed toward resolving "stealth update" frictions, credential management, and session state persistence across diverse developer environments (Windows, macOS, Linux, WSL2).

### 2. Activity Comparison

| Tool | Issues (New/Updated) | PRs (Merged/Updated) | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 Hot Issues | 2 Merged | v2.1.334 released (Windows fixes, model search) |
| **OpenAI Codex** | 10 Hot Issues | 10 Merged | rust-v0.173.0 stable; 0.175.0-alpha series active |
| **Gemini CLI** | 10 Hot Issues | 10 Merged | v0.73.0-preview.2 & nightly released (OAuth/session fixes) |
| **GitHub Copilot CLI** | 10 Hot Issues | 1 Merged | v1.0.120-0 released (security, session resume) |
| **OpenCode** | 10 Hot Issues | 20 Merged/Opened | No new versions; heavy bug-fix activity |
| **Kimi Code CLI** | 0 | 0 | No activity |
| **Pi** | 10 Hot Issues | 23 Merged/Updated | No new versions; high PR velocity |
| **Qwen Code** | 10 Hot Issues | 20 Merged/Opened | SDK v0.1.43 / CLI v0.29.2 released; nightly active |
| **DeepSeek TUI** | 10 Hot Issues | 10 Merged/Updated | No new versions; bug-fix focus |
| **Grok Build** | 0 | 0 | No activity |

### 3. Shared Feature Directions

*   **Session & State Persistence:** A dominant theme across nearly all tools (Claude Code #95364, OpenCode #67843, Pi #12648, DeepSeek TUI #7653). Users demand reliable session survival across restarts, reboots, and platform switches, with specific pain points regarding "stealth updates" dropping remote sessions and compaction failures breaking long-context windows.
*   **Cross-Platform & Sandbox Stability:** Issues regarding Windows path handling (#5619, #67858), WSL2 quoting (#30516), and sandbox downgrades (#7649) are prevalent. There is a strong demand for consistent behavior across macOS, Linux, and Windows, particularly regarding credential proxies and TLS verification (Python 3.13+ AKI issues).
*   **Modular Configuration & UX Refinements:** Requests for `@include` directives (Codex #17401), custom keybindings (Claude #96608, OpenCode #67844), and form secret management (OpenCode #67844) indicate a push for user configurability and UI polish to match professional IDE standards.
*   **Agent Reliability & "Hang" Scenarios:** The fear of indefinite agent hangs is ubiquitous (Claude #113389, Codex #35659, Gemini #21409, Qwen #18258). Communities are prioritizing timeout mechanisms, turn limits, and recovery protocols to prevent workflow interruption.

### 4. Differentiation Analysis

*   **Claude Code vs. OpenAI Codex:** Claude Code focuses on the "Desktop and Web interface" experience, with heavy emphasis on account isolation (#27302) and UI lag on Windows. Codex, conversely, is deeply entrenched in the GitHub-native workflow, focusing on `AGENTS.md` modularity, `Computer Use` GPU management, and integration with the broader GitHub ecosystem. Claude targets broader AI-assisted development workflows; Codex targets GitHub-native code automation.
*   **Gemini CLI & Qwen Code (Google/Gemini ecosystem):** Both exhibit strong infrastructure focus. Gemini CLI emphasizes ACP protocol stability and OAuth fallbacks, while Qwen Code aggressively pursues Managed Agent scalability and CI/CD resilience. Qwen Code shows a higher volume of PR activity focused on architectural scalability (multi-replica, stateless agents), whereas Gemini focuses on immediate bug fixes and session management.
*   **OpenCode vs. Pi:** OpenCode is a mature, feature-rich framework undergoing a v2.3.0 stabilization phase, with a mix of UI bugs and deep core refactoring. Pi is a younger, high-velocity project focused on runtime reliability, session compaction, and extension API expansion, showing rapid iteration but fewer "big picture" feature requests.
*   **GitHub Copilot CLI:** Differentiates through its enterprise-centric sandboxing and credential management model, focusing on `managed-settings.json` and Windows path handling for restricted environments, distinct from the open-source focus of the other tools.

### 5. Community Momentum & Maturity

*   **Most Active:** **Qwen Code** and **Pi** show the highest raw activity (20+ PRs each), indicating rapid development cycles and strong community engagement. **DeepSeek TUI** also demonstrates vigorous bug-fixing activity.
*   **Maturing/Stable:** **Claude Code** and **OpenAI Codex** are in a "steady state" of maintenance, releasing stable versions and addressing high-vote bugs, but with lower PR velocity compared to the newcomers.
*   **Stagnant:** **Kimi Code CLI** and **Grok Build** show no activity, suggesting they may be in maintenance mode, deprioritized, or facing development challenges.

### 6. Trend Signals

*   **The "Reliability First" Shift:** The highest-voted issues and most commented PRs consistently revolve around preventing data loss, stabilizing sessions, and fixing platform-specific crashes. The industry is moving past "will it code?" to "will it crash and lose my work?".
*   **Credential & Auth Friction:** The sheer volume of issues regarding API keys, proxy certificates (AKI), and Entra sign-in friction highlights that authentication is the primary barrier to seamless adoption in enterprise environments.
*   **Infrastructure over Features:** The focus on CI/CD resiliency (Qwen Code), compaction stability (Pi), and sandbox integrity (DeepSeek TUI) suggests that as these tools become critical infrastructure, the community's tolerance for "beta" quality bugs is vanishing, replaced by demands for production-grade reliability.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

Here is the Claude Code Skills community highlights report.

### **1. Top Skills Ranking**
*The 5 most-discussed Pull Requests by community attention, sorted by activity metrics.*

1.  **[#1742](https://github.com/anthropics/skills/pull/1742)** `mcp-builder`: Support MCP v2 streamable_http_client import and custom headers
    *   **Functionality:** Fixes compatibility for the Model Context Protocol (MCP) builder to work with MCP v2, specifically renaming `streamablehttp_client` to `streamable_http_client` and reconfiguring custom headers via `create_mcp_http_client`.
    *   **Discussion Highlights:** Addresses a breaking change in the MCP v2 library, ensuring Skills relying on external tool integration remain functional. (Status: **Open**)
2.  **[#1298](https://github.com/anthropics/skills/pull/1298)** `skill-creator`: Isolate trigger evals and handle Windows and runtime failures
    *   **Functionality:** A major overhaul of the Skill creator's evaluation pipeline. It fixes false positives/negatives in trigger scoring, resolves `select()` subprocess pipe failures on Windows, and isolates runtime failures so they don't block the optimization of negative examples.
    *   **Discussion Highlights:** Critical infrastructure fix for the Skill creation workflow; without this, the `run_eval.py` trigger rates are unreliable, hindering Skill development. (Status: **Open**)
3.  **[#1245](https://github.com/anthropics/skills/pull/1245)** `notion-spec-to-implementation` & `quantitative-resume-auditor`
    *   **Functionality:** Introduces two new Skills: one that transforms product/tech specs into concrete Notion task implementations, and another that audits resumes for quantitative quality/structure.
    *   **Discussion Highlights:** Represents the community's push toward "knowledge-work" automation Skills, expanding Claude's utility beyond pure code into documentation and professional services. (Status: **Open**)
4.  **[#1980](https://github.com/anthropics/skills/pull/1980)** `webapp-testing`: Avoid shell=True in with_server.py
    *   **Functionality:** A security hardening update. Removes `subprocess.Popen(..., shell=True)` from the webapp testing framework to prevent command injection vulnerabilities (CWE-78) when spawning server commands.
    *   **Discussion Highlights:** Highlights the community's focus on security and best practices; moving away from shell execution is a standard requirement for trustworthy AI-assisted development. (Status: **Open**)
5.  **[#1771](https://github.com/anthropics/skills/pull/1771)** `proofcore-contract-auditor`
    *   **Functionality:** A new Skill for Web3 developers performing automated static analysis of Solidity and Rust smart contracts, anchoring audit proofs onto the TON Blockchain via ProofCore's protocol.
    *   **Discussion Highlights:** Signals growing community interest in blockchain and cryptocurrency tooling, extending Claude's capabilities into the rapidly evolving Web3 space. (Status: **Open**)

---

### **2. Community Demand Trends**
*Distilled from the top Issues, identifying the most-anticipated Skill directions.*

*   **Workflow Automation & Integration:** There is significant activity around MCP (Model Context Protocol) integration (#1742) and security hardening for web testing (#1980). The community is actively seeking Skills that bridge Claude with external APIs, developer tools, and infrastructure, indicating a demand for "plumbing" Skills that connect AI to the rest of the tech stack.
*   **Skill Reliability & Creator Tooling:** Issues #556 and #1352 reveal a core pain point: the `run_eval.py` mechanism for testing Skill triggers is broken, producing near-zero trigger rates. Consequently, there is high demand for improved Skill creator tooling, better debugging, and reliable evaluation pipelines so developers can confidently build and iterate on Skills.
*   **Specialized Domain Skills:** Beyond general coding, the community is proposing and implementing niche Skills. The proposal for `compact-memory` (#1329) and the addition of `proofcore-contract-auditor` (#1771) suggest a trend toward Skills that manage agent state, memory, and specialized industry verticals (Finance/Web3).

---

### **3. High-Potential Pending Skills**
*Active-comment PRs not yet merged; these Skills may land soon.*

*   **#1742 [mcp-builder MCP v2 support]:** As noted above, this is the highest-effort PR currently open. Once merged, it will likely unlock a wave of new MCP-compatible Skills.
*   **#1298 [skill-creator eval fixes]:** This is a "blocker" PR. Merging this will immediately improve the developer experience for everyone creating Skills, making it the highest-value pending merge for the ecosystem's health.
*   **#1997 [skill-creator YAML frontmatter parse]:** A focused fix to ensure Skill metadata is parsed correctly, directly impacting how Skills are discovered and described in the UI.

---

### **4. Skills Ecosystem Insight**
The community's most concentrated demand is **reliable infrastructure and integration**. While new Skills are being proposed at a steady pace (spanning Notion, Web3, and document processing), the highest-value activity is currently focused on fixing the underlying evaluation tooling (`run_eval.py`) and updating core builders (MCP) to support the latest library versions. The community is prioritizing the "plumbing" that makes Skills discoverable, triggerable, and secure over purely functional feature-sets.

---

Here is the Claude Code community digest for 2026-12-03.

### **Today's Highlights**
The Claude Code v2.1.334 release addressed critical Windows performance regressions and added a much-requested search box to the model selector. Community attention remains intensely focused on the "multiple connector accounts" feature request (#27302), which has amassed over 500 upvotes, signaling a strong demand for better account isolation in Claude Desktop and the Code web interface.

### **Releases**
*   **v2.1.334**: Key changes include the addition of a search box to the `/model` command for lists exceeding 25 models, improvements to Windows Arm support via `/desktop` and `claude --desktop`, and various stability fixes. [Release v2.1.334](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)

### **Hot Issues** (Top 10 by community engagement)
1.  **[#27302](https://github.com/anthropics/claude-code/issues/27302)** (511👍): Request for multiple Connector accounts. Users want to run Claude with separate personal and work accounts simultaneously on the web, rather than relying on config directory hacks.
2.  **[#26302](https://github.com/anthropics/claude-code/issues/26302)** (49👍): Severe UI lag and mouse stutter on Windows Desktop (v1.1.3189). A performance regression reported by many users that renders the desktop app difficult to use.
3.  **[#84862](https://github.com/anthropics/claude-code/issues/84862)** (246👍): Passkey (WebAuthn) sign-in feature. A highly requested security enhancement to enable passwordless sign-in across all Claude surfaces.
4.  **[#95364](https://github.com/anthropics/claude-code/issues/95364)** (29👍): Desktop auto-update quits and relaunches "stealthily," dropping Remote Control sessions. A critical stability bug for power users relying on remote sessions.
5.  **[#96608](https://github.com/anthropics/claude-code/issues/96608)** (15👍): Request to swap Enter/Cmd+Enter behavior in the Desktop app Code tab. Users want Cmd+Enter to submit and Enter to queue, matching standard IDE behaviors.
6.  **[#104422](https://github.com/anthropics/claude-code/issues/104422)** (6👍): Auto-update restarts the app mid-workday without consent. Users are frustrated by forced restarts interrupting active workflows.
7.  **[#110943](https://github.com/anthropics/claude-code/issues/110943)** (0👍): Claude Code sending 5.5 models system prompts without safety injection. A security concern regarding prompt injection on newer model versions.
8.  **[#112640](https://github.com/anthropics/claude-code/issues/112640)** (0👍): MCP OAuth Google Workspace returns 401 invalid_token after auth. A blocking bug for users integrating Google Workspace tools via MCP.
9.  **[#113389](https://github.com/anthropics/claude-code/issues/113389)** (0👍): Opus 4.7 destructive judgment errors during disk cleanup. Reported data loss incidents involving the latest Opus model.
10. **[#113609](https://github.com/claude-code/issues/113609)** (0👍): Claude Code blocked when disabling Windows Defender on headless machines. A friction point for developers on automated build agents.

### **Key PR Progress** (Top 10 merged/updated PRs)
1.  **[#65344](https://github.com/anthropics/claude-code/pull/65344)**: Fixes premature return in `markStale` and adds `--debug` flag to `auto-close-duplicates`. Improves script reliability and debugging for repository maintenance.
2.  **[#34399](https://github.com/anthropics/claude-code/pull/34399)**: Closed PR related to AI fitness optimization. [Note: Summary not provided in data, marked closed].

### **Feature Request Trends**
The community is driving significant demand in three primary areas:
*   **Multi-Account & Connector Isolation**: Issues #27302 and #109077 highlight a need for the Desktop and Web UIs to respect `CLAUDE_CONFIG_DIR` or support distinct Connector accounts without manual terminal aliasing.
*   **Desktop UX Refinements**: A strong trend toward customizing keybindings (#89673, #96608) and preventing disruptive auto-updates (#95364, #104422) that interrupt Remote Control and active sessions.
*   **MCP & Plugin Integration**: Issues #112932 and #111187 reveal friction points where bundled plugin MCP servers conflict with or duplicate the `claude.ai` connector, causing skill listing conflicts and permission confusion.

### **Developer Pain Points**
*   **Update Interruptions**: The "stealth update" behavior (#95364) remains the most disruptive pain point, causing data loss by dropping Remote Control sessions unexpectedly.
*   **Permission & Security Friction**: Users report that Approvals (#113621) are frequently ignored or repeated, and agents can inadvertently escalate permissions by editing `.claude.json` (#113223), creating a trust gap between the user and the agent's tool use.
*   **Cross-Platform Consistency**: Significant disparity in feature parity between the Web, Desktop, and CLI interfaces, particularly regarding account switching and keybindings, forcing users to maintain different workflows depending on their access point.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

### Today's Highlights

The Codex ecosystem entered a period of active maintenance this week. The most significant release is **rust-v0.173.0**, which introduces customizable status line alignment and enhanced Markdown rendering for Mermaid flowcharts and display equations. Complementing this is the stabilization of the 0.175.0-alpha series, with ten pre-release versions published, signaling a major upcoming feature cycle. Community sentiment remains focused on usability, as seen in the highly-upvoted issue requesting permanent removal of the 5-hour usage limit.

### Releases

*   **rust-v0.173.0**: The latest stable release. Key improvements include custom status line alignment (left, center, right, or spread) and enhanced Terminal Markdown rendering supporting multiline Mermaid flowchart arrows, labeled underbraces in equations, and `\widetilde` over single characters.
*   **rust-v0.175.0-alpha.10 through alpha.1**: Ten pre-release versions of the upcoming 0.175.0 release were published, marking the final stretch of the alpha testing phase.

### Hot Issues (Top 10)

1.  **[#34035](https://github.com/openai/codex/issues/34035)** (37 comments, 177 👍): **Permanent 5-hour limit removal.** The community is strongly advocating to make the temporary lifting of the 5-hour usage restriction permanent for Plus, Pro, and Business plans. This is the most-voted issue of the day, reflecting user demand for uninterrupted workflow capacity.
2.  **[#45163](https://github.com/openai/codex/issues/45163)** (43 comments, 50 👍): **TUI palette cache bug.** A startup-only color cache causes input to become unreadable after system light/dark mode changes. Users report this as a persistent rendering bug affecting daily driver usability.
3.  **[#61348](https://github.com/openai/codex/issues/61348)** (51 comments): **Continuous engineering workspace.** A feature request to integrate ChatGPT, Work, and Codex into a continuous, non-disposable workspace. Discussions focus on provenance and long-term session memory.
4.  **[#35659](https://github.com/openai/codex/issues/35659)** (18 comments): **Computer Use GPU spikes.** A bug where Codex's Computer Use runtime leaves ScreenCaptureKit streams running at ~56 FPS, causing high `WindowServer` GPU usage on macOS. Users report system slowdowns even after sessions end.
5.  **[#17401](https://github.com/openai/codex/issues/17401)** (17 comments): **`@include` directive for AGENTS.md.** A requested feature to allow modular `AGENTS.md` files via `@path/to/file.md` directives, enabling composable agent configurations and better context management.
6.  **[#63783](https://github.com/openai/codex/issues/63783)** (20 comments): **Windows ARM64 startup crash.** Users on Windows ARM64 report the ChatGPT desktop app crashing on startup with a "Missing scope instance" error following a recent update.
7.  **[#46847](https://github.com/openai/codex/issues/46847)** (15 comments): **Floating cursor overlays.** A macOS Desktop bug where Computer Use leaves floating cursor overlays on screen after tasks complete, obscuring UI elements.
8.  **[#64114](https://github.com/openai/codex/issues/64114)** (13 comments): **Linux search failure.** Linux users report that ChatGPT and Space global search fail with HTTP 404 errors, although browser search functionality remains intact.
9.  **[#64953](https://github.com/openai/codex/issues/64953)** (6 comments): **Windows AGENTS.md ignore.** Windows Desktop users report that mandatory AGENTS.md startup instructions are being ignored despite verified SessionStart context delivery.
10. **[#65018](https://github.com/openai/codex/issues/65018)** (3 comments): **Config.toml parsing error.** A config validation error where the elastic section minimums must sum to 128,000 tokens, but the user's config sums to 130,000, preventing the chat from loading.

### Key PR Progress (Top 10)

1.  **[#65332](https://github.com/openai/codex/pull/65332)**: **Simplify local thread reads.** Closed. Refactors thread ID and rollout metadata resolution to use a shared history attachment step, optimizing read performance.
2.  **[#65330](https://github.com/openai/codex/pull/65330)**: **Remote plugin archive verification telemetry.** Closed. Adds detail to install telemetry to distinguish archive verification failures from other bundle errors.
3.  **[#65328](https://github.com/openai/codex/pull/65328)**: **Guardian reviewer session preservation.** Closed. Implements a retry policy to preserve attached Guardian reviewer sessions and their gathered context across retries.
4.  **[#65325](https://github.com/openai/codex/pull/65325)**: **MCP handoff recognition.** Closed. Updates Guardian to recognize host-selected MCP handoffs, distinguishing them from unrelated tool calls in the root-thread context.
5.  **[#65324](https://github.com/openai/codex/pull/65324)**: **Cumulative summaries in Guardian.** Closed. Modifies the housekeeper to update channel descriptions from prior summaries and newly routed evidence, capturing user intent and authorized actions.
6.  **[#65319](https://github.com/openai/codex/pull/65319)**: **Pagination cursors in history schemas.** Closed. Exposes optional `cursor` parameters in history and notes tool schemas to support pagination and prevent evidence loss.
7.  **[#65318](https://github.com/openoi/codex/pull/65318)**: **Guardian v2 async history reuse.** Closed. Prevents unnecessary transcript replays when a fresh async review hits the soft reset limit.
8.  **[#65317](https://github.com/openai/codex/pull/65317)**: **Workload identity login status.** Closed. Adds principal ID, workspace ID, and account email to the `codex login status` output for clearer identity disclosure.
9.  **[#65316](https://github.com/openai/codex/pull/65316)**: **Explicit hooks in Agent Plugins.** Closed. Adds support for discovering and declaring hooks via the root `plugin.json` manifest's `extensions.com.openai.hooks` declaration.
10. **[#65312](https://github.com/openai/codex/pull/65312)**: **Guardian token usage reporting.** Closed. Persists per-response token usage for Guardian reviews in the requesting turn's rollout, aiding debugging and cost analysis.

### Feature Request Trends

Analysis of the current issue queue reveals a strong momentum toward **modularity and workspace continuity**.

*   **Modular Configuration:** There is a clear demand for `@include` directives (Issue #17401) and `AGENTS.local.md` overlays (Issue #28739) to allow users to break large configuration files into manageable, reusable chunks.
*   **Long-Term Memory & Provenance:** Users are increasingly frustrated by the "disposable task" model. Requests for cross-account project collaboration (Issue #48339), bidirectional memory sync between ChatGPT and local Codex (Issue #52511), and a continuous engineering workspace (Issue #61348) all point to a desire for persistent context across sessions and devices.
*   **Cross-Platform Stability:** Bugs specific to Windows ARM64, Linux search, and macOS GPU spikes indicate a community focus on stabilizing the core experience across diverse developer environments.

### Developer Pain Points

1.  **Configuration Brittleness:** The #65018 config.toml error and the #6038 "include files in AGENTS.md" request highlight that users feel constrained by rigid, monolithic configuration files and parsing limits.
2.  **Session & State Persistence:** A recurring theme is the loss of state. Issues #51894 (stuck reconnecting), #61924 (lost worktree status), and #65326 (dropped workspace root) show that developers are losing progress on restarts or platform switches, disrupting deep work flows.
3.  **Cross-Platform Rendering Bugs:** The TUI palette cache issue (#45163) and the macOS ScreenCaptureKit GPU spike (#35659) demonstrate that interface rendering bugs are a significant friction point, often making the CLI or Desktop app feel unstable or "buggy" during normal use.
4.  **Usage Constraints:** The vocal demand to permanentize the 5-hour limit removal (#34035) suggests that current throttling mechanisms are a primary frustration for power users attempting to automate complex, multi-hour tasks.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

Here is the Gemini CLI community digest for 2026-12-03.

### 1. Today's Highlights
The Gemini CLI project entered a release cycle focusing on stability and polish ahead of v0.73.0. Key updates include the patch release of v0.73.0-preview.2 and the nightly build v0.73.0-nightly.20261202, which features critical bug fixes for OAuth and session management. Community attention is heavily focused on agent reliability, specifically subagent turn limits and browser profile locking issues.

### 2. Releases
*   **v0.73.0-preview.2**: A targeted release patch that includes the latest changelog and fixes a core issue regarding IDE CLI quoting.
*   **v0.73.0-nightly.20261202.ge98c23e8a**: The latest nightly build introduces two significant fixes: consistent `GOOGLE_CLOUD_PROJECT_ID` fallback support and the implementation of `session/close` capabilities for the ACP (AI Core Provider) protocol.

### 3. Hot Issues (Top 10)
1.  **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)**: Subagent recovery after `MAX_TURNS`. A critical bug where subagents report `GOAL` success despite hitting turn limits, masking interruptions.
2.  **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)**: Zero-Dependency OS Sandboxing. An enhancement leveraging model bash affinity to enable native tool use without external dependencies.
3.  **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)**: Generalist agent hangs. A p1 bug causing the agent to hang indefinitely when deferring to the generalist agent for simple tasks like folder creation.
4.  **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)**: AST-aware file reads impact. An EPIC investigating the value of AST-aware tools for precise codebase mapping and reduced token noise.
5.  **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)**: Sub-agent underutilization. A feature request noting the model rarely uses custom skills/sub-agents unless explicitly instructed.
6.  **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)**: Browser session lock recovery. A feature request for automatic takeover and lock recovery in the `browser_agent` when using persistent session modes.
7.  **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)**: Browser Agent ignores `settings.json`. A bug where `maxTurns` and other overrides in settings are completely ignored by the Browser Agent.
8.  **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)**: Model creates tmp scripts in random spots. A recurring issue where models generate scripts across various directories, creating cleanup overhead.
9.  **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)**: 400 error with >128 tools. A bug where Gemini CLI crashes with a 400 error when too many tools are available, suggesting a need for smarter tool scoping.
10. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)**: Discourage destructive behavior. A customer issue highlighting the model's tendency to use `git reset --force` in complex operations.

### 4. Key PR Progress (Top 10)
1.  **[#30593](https://github.com/google-gemini/gemini-cli/pull/30593)**: Cherry-pick to patch v0.72.0 to create v0.72.1. Automated process to backport fixes to the stable release.
2.  **[#30516](https://github.com/google-gemini/gemini-cli/pull/30516)**: Fix image paste on WSL2. Fixes silent failure of `Alt+V` pasting in WSL2 Ubuntu environments with WSLg.
3.  **[#30415](https://github.com/google-gemini/gemini-cli/pull/30415)**: Time limit for web search. Addresses the hang in `#29594` by adding a timeout to the `google_web_search` tool to prevent indefinite waits.
4.  **[#30592](https://github.com/google-gemini/gemini-cli/pull/30592)**: Abort SDK OAuth DCR fallback. Prevents the MCP SDK from triggering discovery on revoked stored tokens.
5.  **[#30580](https://github.com/google-gemini/gemini-cli/pull/30580)**: Changelog for v0.73.0-preview.2. Auto-generated changelog reviewing the new release features and fixes.
6.  **[#30509](https://github.com/google-gemini/gemini-cli/pull/30509)**: Translate 403 CONSUMER_INVALID. Provides an actionable hint when a request is billed against a missing or invalid Google Cloud project.
7.  **[#30591](https://github.com/google-gemini/gemini-cli/pull/30591)**: Preserve synthetic binary ack turn. Fixes stripping of thoughts from binary media (audio/video) injection paths.
8.  **[#30590](https://github.com/google-gemini/gemini-cli/pull/30590)**: Configurable per-tool-call timeout. Introduces a `tools.callTimeout` setting to bound individual tool execution time, preventing tool call hangs.
9.  **[#30588](https://github.com/google-gemini/gemini-cli/pull/30588)**: Bump tar dependency. Updates the `/packages/cli` dependency from tar 7.5.22 to 8.0.2 for performance and security.
10. **[#30552](https://github.com/google-gemini/gemini-cli/pull/30552)**: Respect active YOLO mode. Ensures YOLO mode is respected during taint and build file checks, superseding a previous closed PR.

### 5. Feature Request Trends
The issue data reveals a strong community demand for **agent intelligence and reliability**. The most requested directions include:
*   **Subagent Orchestration**: Improving how the CLI delegates tasks to sub-agents (handling turn limits, recovery, and context preservation).
*   **Browser Integration**: Enhancing the `browser_agent` with features like backgroundability, lock recovery, and setting overrides.
*   **Tool Management**: Reducing token overhead and improving efficiency via AST-aware file reads and search, as well as better tool scoping to handle large numbers of available tools.
*   **Sandboxing & Security**: Implementing zero-dependency OS sandboxing to leverage native model capabilities safely.

### 6. Developer Pain Points
*   **Agent "Hang" Scenarios**: The most frequent frustration is the agent hanging indefinitely, whether due to the generalist agent deferral (`#21409`) or web search stalls (`#29594` / `#30415`).
*   **Tool Scoping Limits**: Developers are hitting API limits (400+ tools) which trigger 400 errors, forcing a need for better dynamic tool filtering.
*   **Subagent Context Loss**: Reports indicate subagents often fail to preserve context or report success prematurely (`#22323`, `#21763`), leading to wasted tokens and broken workflows.
*   **Settings Ignorance**: A recurring theme is configuration overrides in `settings.json` being ignored, specifically regarding `maxTurns` and browser settings (`#22267`, `#22232`).

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

### GitHub Copilot CLI Community Digest
**Date:** 2026-12-03

#### **Today's Highlights**
The community is actively addressing sandboxing and authentication challenges on Windows and macOS. Two critical fixes were merged this week: one resolving Windows path handling bugs that broke tool execution in restricted environments, and another improving cross-platform credential management for custom OpenAI endpoints. These updates signal a focused effort on stabilizing the CLI for enterprise and power-user workflows before the holiday season.

#### **Releases**
*   **v1.0.120-0**: Released with a key security and workflow improvement. It adds the ability to approve user-installed extensions once for all repositories and folders, or restrict approval to the current folder's parent. Additionally, pressing `Esc` in `/settings` now waits for pending edits to finish before closing the dialog.
*   **v1.0.119**: Released on 2026-12-02, this update enables the "Change session directory" tool in Settings and introduces automatic resume of saved local sessions when a terminal supporting the Program Resume Protocol (OSC 7577) restarts.
*   **v1.0.119-4 to -0**: A series of hotfixes addressing shell command semantics (cd/-/$_), recovering unsent prompts, and ensuring Windows sandboxed `pnpm`/`uv`/`dotnet` commands function correctly.

[View Changelog](https://github.com/github/copilot-cli/releases)

#### **Hot Issues (Top 10 by Comment Activity)**
1.  **[#5619] Sandbox credential proxy leaf certificates lack Authority Key Identifier** (1 comment)
    *   **Why it matters:** With sandboxing enabled, Python 3.13+ rejects HTTPS connections to injected hosts because the proxy's leaf certificate lacks an Authority Key Identifier. This breaks tool access for any sandboxed workflow relying on custom credentials.
    *   **Link:** [github/copilot-cli Issue #5619](https://github.com/github/copilot-cli/issues/5619)
2.  **[#5646] Headless resume ignores --plugin-dir** (0 comments, regression)
    *   **Why it matters:** A regression in v1.0.115 where resuming a session with `--resume` and `-p` fails to load plugins specified via `--plugin-dir`, causing `--agent <plugin>:<agent>` to fail with "No such agent."
    *   **Link:** [github/copilot-cli Issue #5646](https://github.com/github/copilot-cli/issues/5646)
3.  **[#5650] OTel: token totals exclude subagents** (0 comments)
    *   **Why it matters:** The documented method to measure AI credits undercounts usage because `invoke_agent` spans exclude subagent tokens, potentially leading to inaccurate billing for enterprise admins.
    *   **Link:** [github/copilot-cli Issue #5650](https://github.com/github/copilot-cli/issues/5650)
4.  **[#5645] Plan mode blocks read-only investigation** (0 comments)
    *   **Why it matters:** Users report that Plan mode prevents inspecting artifacts requiring temporary scratch space, making it impossible to plan tasks dependent on artifact inspection.
    *   **Link:** [github/copilot-cli Issue #5645](https://github.com/github/copilot-cli/issues/5645)
5.  **[#5644] Commands authorisation are false** (0 comments)
    *   **Why it matters:** A discrepancy where git command authorization reports false negatives, potentially blocking legitimate workflows or causing confusion over permissions.
    *   **Link:** [github/copilot-cli Issue #5644](https://github.com/github/copilot-cli/issues/5644)
6.  **[#5643] Inline images in terminal broken** (0 comments)
    *   **Why it matters:** Kitty graphics protocol support is broken in v1.0.119, meaning images sent by models are not rendered inline, degrading the interactive debugging experience.
    *   **Link:** [github/copilot-cli Issue #5643](https://github.com/github/copilot-cli/issues/5643)
7.  **[#5642] Support managed config for OTLP metric temporality** (1 comment)
    *   **Why it matters:** Admins request the ability to enforce OpenTelemetry metric temporality (delta vs. cumulative) via `managed-settings.json`, rather than relying on per-session defaults.
    *   **Link:** [github/copilot-cli Issue #5642](https://github.com/github/copilot-cli/issues/5642)
8.  **[#5641] Thought line collapses/expands repeatedly** (0 comments)
    *   **Why it matters:** A UI flicker bug where the "Thought for Ns" line repeatedly toggles between collapsed and expanded states during response streaming, causing visual distraction.
    *   **Link:** [github/copilot-cli Issue #5641](https://github.com/github/copilot-cli/issues/5641)
9.  **[#5611] macOS Entra sign-in window ignores keyboard input** (5 comments)
    *   **Why it matters:** A usability blocker on macOS where the Microsoft Entra sign-in prompt in `/login` is not focusable via keyboard or pasteable into, forcing mouse interaction.
    *   **Link:** [github/copilot-cli Issue #5611](https://github.com/github/copilot-cli/issues/5611)
10. **[#4946] HTTP 400 `content[].thinking` after shell completion** (10 comments)
    *   **Why it matters:** A persistent bug where a background shell command completing late triggers an HTTP 400 error regarding `content[].thinking`, destabilizing the session state after shell completions.
    *   **Link:** [github/copilot-cli Issue #4946](https://github.com/github/copilot-cli/issues/4946)

#### **Key PR Progress (Last 24h)**
*   **#5634**: Revised `LICENSE.md` to add a French translation and updates to comply with Quebec law.

#### **Feature Request Trends**
Analysis of recent issues reveals a strong focus on **sandbox interoperability** and **cross-platform consistency**. Developers are heavily requesting fixes for Windows path handling (`#5207`, `#5619`) and macOS native integration issues (`#5611`). There is also significant demand for **better credential management** for custom OpenAI providers and **OTel configurability** for enterprise compliance (`#5642`). Additionally, the `Plan` mode is frequently cited as needing more flexibility for artifact inspection (`#5645`).

#### **Developer Pain Points**
1.  **Windows Sandbox Path Errors:** A recurring theme is the failure of sandboxed shell commands to list or stat directories on non-system drives (e.g., `D:\`). This breaks fundamental workflows for developers using secondary drives.
2.  **Credential Proxy Certificates:** On systems with strict TLS verification (Python 3.13+), the sandbox's credential proxy presents certificates missing critical extensions (AKI), causing HTTPS connections to fail silently.
3.  ** macOS Entra Authentication Friction:** The inability to use keyboard input in the Microsoft Entra sign-in window creates a significant usability hurdle for Mac users authenticating via enterprise accounts.
4.  **Session Resume State Loss:** Users want reliable resuming of sessions, particularly when terminals restart, but currently face issues with plugin loading and state persistence across resume events.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

### Today's Highlights
December 3, 2026, marked a significant activity spike in the OpenCode community with **25 new and updated issues** and **15 new pull requests** merged or opened. The day was dominated by bug fixes related to session management, platform-specific path handling, and form interactions, alongside several feature proposals for voice input and MCP integration. Development activity appears to be focused on stabilizing the v2.3.0 release and addressing critical session persistence bugs.

### Releases
No new versions were released in the last 24 hours.

### Hot Issues (Top 10)

1.  **#67843: Harness env reports a mangled working-directory username** — A critical bug where the harness reports a corrupted username (e.g., `torstorcp1` instead of `torstcp1`), causing agent tool calls to fail until corrected paths are used. This highlights a fundamental issue in environment variable handling on macOS/CLI.
2.  **#67832: Desktop app: question dock drops line breaks and markdown** — Users report that the question dock strips formatting, rendering lists as plain paragraphs. This degrades the UX for the desktop app, making code reviews and complex prompts difficult to read.
3.  **#67851: Image generation: Invalid credential from default Grok image provider** — Image generation fails with "Invalid credential" when using the built-in Grok provider. This represents a breaking change or credential rotation issue for a core multimodal feature.
4.  **#67844: Feature request: Write-only secret fields for forms** — A requested feature to add masked/secret input modes to the `question` tool, preventing secrets from being echoed in model content or form replies.
5.  **#67865: Windows: opencode serve pins one CPU core after session worktree deletion** — A severe stability bug where `fs.watch` on removed worktree directories causes the server to lock at 100% CPU, requiring a full restart to recover.
6.  **#67841: Model selection fails to persist across Plan/Build mode transitions** — A usability regression where the selected model reverts when switching between Plan and Build modes, forcing users to re-select models frequently.
7.  **#67833: Refactor: keep message tokens context-sized and drop contextTokens field** — A clean-up PR that removes a new `contextTokens` field to keep message tokens strictly within the context window, improving resource management.
8.  **#67389: Feature request: 'opencode run' minimal one-shot mode** — A proposal to allow `opencode run` children to inherit a minimal environment instead of the parent's full MCP/plugin fleet, reducing boot overhead for headless agents.
9.  **#63899: Ollama provider overrides user-configured limit.context** — An ongoing issue where the Ollama provider ignores user-configured `limit.context` in favor of the model's GGUF metadata maximum, breaking compaction for `num_ctx-capped` variants.
10. **#33300: Feature request: Voice/Speech Input Support for Desktop App** — A long-standing feature request (created in June) to add voice/speech input to the Desktop app, aiming to replace manual typing for prompt entry.

### Key PR Progress (Top 20)

1.  **#67863: feat(plugin): expose session forms to server plugins** — Merged/opened to close Issue #51108. This exposes `ctx.session.form` to server plugins, enabling them to reply to forms—a critical capability for plugin functionality.
2.  **#67856: fix(cli): stream response bodies in opencode api** — Fixes the issue where `opencode api event.subscribe` produced no stdout. Now streams response bodies incrementally instead of reading the whole stream with `response.text()`.
3.  **#67852: fix(core): retry in-flight MCP calls aborted by session-expiry reconnect** — Prevents failures when legacy HTTP MCP sessions expire mid-call, ensuring in-flight requests are retried or handled gracefully during reconnect.
4.  **#67847: fix(core): resolve symlinks in session move destinations** — Resolves the symlink issue described in #67846, ensuring `session.move` correctly resolves paths and prevents subpath escaping the project root.
5.  **#67849: fix(opencode): accept both sap-ai-provider package names** — A bug fix ensuring Core accepts both suffixed and unsuffixed SAP package names from models.dev, maintaining compatibility during provider transitions.
6.  **#67648: feat(core): make Code Mode shell tool durable** — Makes the Code Mode `shell` tool durable, supporting start/wait/cancel workflows for long-running shell operations.
7.  **#67630: refactor(core): replace split session wake state with durable doorbell** — Replaces the split session wake state with a durable doorbell mechanism, simplifying the session coordination logic.
8.  **#66127: fix(tui): reload textarea keybindings live** — Closes issue #64415. Updates textarea shortcuts when `cli.json` changes without replacing the focused editor, fixing the Home/End keybindings issue.
9.  **#67859: docs: document the Google AI Ultra plan and the Gemini API key** — Adds documentation for Google's Gemini API and Ultra plan, clarifying that it is a pilot with plan limits applying.
10. **#67687: feat(core): add experimental approval and save policies** — Introduces experimental `tool.auto` (deny) and policy mechanisms, requiring fresh decisions on every matching tool call and skipping saved approvals.
11. **#67643: feat(goal): queue goals and start the next when one is met** — Allows users to queue multiple objectives, starting the next goal automatically when the current one is met, rather than replacing the active goal.
12. **#66718: fix(core): bound the first title prompt and skip cache markers on title requests** — Fixes a bug where the session title prompt included the whole first user message, including pasted files, causing unnecessary context bloat.
13. **#67850: feat(core): use worker-owned output files for remote shell commands** — Eliminates the remote shell output write-back round-trip, improving performance and reducing latency for remote command execution.
14. **#67855: refactor(codemode): observe extension calls with psychoscript Host.observe** — Implements psychoscript's `Host.observe` to track extension calls in Code Mode, a step toward durable extension support.
15. **#67857: fix(ci): unbreak the data deploy build and the Windows generate_image tests** — fixes CI redos caused by a missing `ssr_exports` declaration added in a previous PR.
16. **#67851: [Mistake] (User issue)** — Note: This issue appears to be a user mistake or duplicate regarding limit reached warnings immediately after installation.
17. **#67861: [Mistake] (User issue)** — Note: User reports the limit being reached immediately after installation, likely a configuration or perception issue.
18. **#67842: [FREEZE][Desktop]: typing "@" freezes the app** — A critical freeze bug where typing `@` to mention agents/sessions freezes the desktop app due to a mixed list rendering performance issue.
19. **#67864: Feature request: Opencode mobile connect via SSH** — A feature request to enable mobile/remote SSH connectivity, building on previous desktop app SSH capabilities.
20. **#67687: feat(core): add experimental approval and save policies** — (Duplicate entry for emphasis on policy features).

### Feature Request Trends
The issue stream reveals a strong focus on **remediation of stability and platform-specific bugs** (Windows path handling, CPU spinning, TUI freezes) alongside **UX improvements for form handling and input modalities**. There is a clear demand for **better environment and session isolation** (Issue #67389, #67843) to support headless/one-shot workflows. Additionally, **multimodal capabilities** (image generation, voice input - #33300) and **secret management** (#67844) are recurring themes, indicating a push toward making OpenCode a more versatile multimodal agent framework.

### Developer Pain Points
*   **Windows Path Resolution:** Persistent issues with path conversion under MSYS2 and drive-root operands in PowerShell quoting (#67858, #65495), causing tools to resolve to incorrect locations.
*   **Session & Environment Leakage:** The parent process's full environment/config leaking into child `opencode run` invocations (#67389), booting the entire MCP/plugin fleet unnecessarily.
*   **TUI Keybinding Persistence:** Keybindings added to `cli.json` after the TUI starts are not hot-reloaded, leaving users with default, unremappable behavior (e.g., Home/End keys) (#64415).
*   **Model State Persistence:** Model selection reverting when transitioning between Plan and Build modes, requiring manual re-selection (#67841).
*   **Form & Secret Handling:** Inability to ask for write-only secrets in forms, with replies being published unmasked (#51108, #67844), and server plugins being unable to interact with forms (#67863).
*   **Desktop Stability:** The app freezing when typing `@` to list agents/sessions, and the side panel failing to open in Inbox layout (#67842, #67681).

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest - 2026-12-03

## Today's Highlights
The Pi ecosystem shows significant momentum with 21 new issues and 23 PRs merged/updated in the last 24 hours. Critical stability fixes dominate the conversation, particularly around durable session management and compaction reliability, while developer experience improvements around MCP and authentication flow round out the activity.

## Releases
No new versions were published in the last 24 hours.

## Hot Issues (Top 10)

1.  **[#12779 OPEN] Durable auth error misleading** (2 comments, 👍: 0) - Reports that `pi-durable` shows "Provider is not configured: radius" when the actual issue is a missing API key. Community notes this confuses users who have correctly set up providers.
    *   *Link:* earendil-works/pi Issue #12779
2.  **[#12770 OPEN] Session disposal breaks virtual models** (2 comments, 👍: 0) - Subagents sharing a `ModelRuntime` cause extension-registered virtual models to be replaced, breaking the parent model registration. A critical issue for extension developers.
    *   *Link:* earendil-works/pi Issue #12770
3.  **[#12664 OPEN] Reuse cached prompt prefix during compaction** (2 comments, 👍: 0) - Addresses compaction inefficiency where the summarization request loses the session's cached prompt prefix, system prompt, tools, and sessionId, forcing cold starts.
    *   *Link:* earendil-works/pi Issue #12664
4.  **[#12648 OPEN] Watchdog fires before hello, causing 30s fails** (2 comments, 👍: 0) - The `pi-env` connection watchdog fires a 30s silence check before the daemon's `hello` message, causing legitimate startup delays to fail prematurely.
    *   *Link:* earendil-works/pi Issue #12648
5.  **[#12672 CLOSED] HTTP hangs after macOS sleep** (2 comments, 👍: 0) - Fixed an issue where `httpIdleTimeoutMs` never fires after macOS sleep, causing requests to hang for 1.5-2.5 hours.
    *   *Link:* earendil-works/pi Issue #12672
6.  **[#12686 CLOSED] Compaction fails with context-length 400** (1 comment, 👍: 0) - Auto-compaction permanently breaks on 1M-window models when the token estimate runs low, preventing session compaction entirely.
    *   *Link:* earendil-works/pi Issue #12686
7.  **[#12690 CLOSED] Extensions with relative .js imports load slow** (2 comments, 👍: 0) - Investigates why `.js` extensions importing `.ts` files load ~6x slower due to jiti resolution fallback attempts.
    *   *Link:* earendil-works/pi Issue #12690
8.  **[#12660 CLOSED] guidelines.flatMap is not a function** (2 comments, 👍: 0) - Fixed a crash in codemode when MCP servers provide non-array `promptGuidelines` attributes.
    *   *Link:* earendil-works/pi Issue #12660
9.  **[#12674 CLOSED] OpenBSD test-portability fixes** (2 comments, 👍: 0) - Three fixes submitted for OpenBSD compatibility: extracting packed manifests, discovering installed shells, and adjusting reftable fixture sizes.
    *   *Link:* earendil-works/pi Issue #12674
10. **[#12787 CLOSED] Let tool_result handlers return terminate** (1 comment, 👍: 0) - AI-assisted feature request to allow `tool_result` handlers to return `terminate`, similar to `tool_call` handlers for blocked calls.
    *   *Link:* earendil-works/pi Issue #12787

## Key PR Progress (Top 10)

1.  **[#12784 CLOSED] Note that Pi ignores skill allowed-tools** - Documentation update clarifying that the `allowed-tools` field in skill frontmatter is never read by the skill loader; only `name`, `description`, and `disable-model-invocation` are used.
2.  **[#12783 CLOSED] Fix auth print --model for env and models.json keys** - Fixes `pi auth print-api-key` to correctly look up providers when `--model` is specified without `--provider`, now considering environment variables and `models.json` keys.
3.  **[#12782 CLOSED] Send non-strict tools to Groq** - Corrects the built-in Groq catalog where all models were incorrectly marked `supportsStrictMode: true`, which caused built-in tools to be sent as strict schemas incompatible with Groq.
4.  **[#12781 CLOSED] Copy skill name/description so SKILL.md is not retained** - Fixes memory retention issues in `loadSkillFromFile` where long substrings were kept as slices pointing into parent SKILL.md content.
5.  **[#12780 CLOSED] Bump cross-spawn to 7.1.2** - Security fix for GHSA-ghv9-86vm-4v8m, updating `cross-spawn` to resolve a critical Windows command injection vulnerability.
6.  **[#12730 CLOSED] Show unloaded llama.cpp models in /model** - Updates the `/model` command to list unloaded models from the Hugging Face cache and `--models-dir` when autoload is enabled.
7.  **[#12764 CLOSED] Docs: proposal for displaying thinking-only responses** - Documents the UI behavior when a turn ends with `stopReason: "stop"` and only `thinking` content, with no text or tool calls.
8.  **[#12763 CLOSED] Fix exported session header counts all usage** - Fixes session export headers to correctly distinguish between assistant message usage, cache warming, tool result usage, and compaction usage.
9.  **[#12759 CLOSED] Fix tool paths keep the @ of an existing @-named directory** - Resolves path resolution issues where directories starting with `@` became unreachable due to `resolveToCwd` dropping the leading `@`.
10. **[#12754 CLOSED] Expose login/logout and LlamaClient to extensions** - Adds `llama` client, and login/logout APIs to extensions for managing local llama server connections.

## Feature Request Trends
The most requested feature directions this period center on **runtime reliability and developer control**. Top requests include:
*   **Durable session persistence** - Users want reliable ways to delete conversations and manage session state without crashes (`#12648`, `#12779`).
*   **Compaction stability** - Fixes needed for the summarization engine to handle long contexts and large `maxTokens` without permanent failure (`#12664`, `#12686`).
*   **Extension API expansion** - Requests for more control over tool execution, model registration, and session navigation within the TUI (`#12671`, `#12754`, `#12787`).
*   **Authentication clarity** - Improving error messages and provider discovery for API keys and environment variables (`#12783`, `#12751`).

## Developer Pain Points
Recurring frustrations focus on **compaction and context management** and **authentication transparency**:
*   **Compaction failure loops** - Users report that auto-compaction permanently breaks on models with large context windows (1M+ tokens), forcing manual intervention or session restarts (`#12686`, `#12572`).
*   **Misleading auth errors** - The durable mode's error messages frequently confuse users by pointing to a "missing provider" when the actual blocker is a missing API key (`#12779`).
*   **Path resolution bugs** - Built-in file tools fail to resolve directories starting with `@`, breaking projects that use `@-named` folders for type definitions or aliases (`#12759`).
*   **Tool strictness mismatches** - Automatic strict schema generation for tools often conflicts with specific LLM providers (like Groq), causing tool call rejections or errors (`#12782`).

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

Here is the Qwen Code community digest for 2026-12-03.

### 1. Today's Highlights
The Qwen Code team released **SDK TypeScript v0.1.43**, bundling CLI version **0.29.2**. This update introduces a new read-only API endpoint (`GET /v1/agents/sessions/{sessionId}/skills`) to list user-invocable session skills and adds per-model "think" settings within the Web Shell Models configuration. Additionally, the nightly build **v0.29.1-nightly.20261201** was published, focusing on routing legacy transcript renderer fetches through a verified proxy and cache layer to improve reliability.

### 2. Releases
*   **SDK TypeScript v0.1.43**: Bundles CLI v0.29.2. [Release Link](https://github.com/QwenLM/qwen-code/releases/tag/v0.1.43)
*   **Nightly Build v0.29.1-nightly.20261201**: A continuous integration snapshot focusing on proxy routing for transcript fetches. [Release Link](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.1-nightly.20261201.f074366e)

### 3. Hot Issues (Top 10)
These issues were selected based on activity, CI impact, and community relevance:

1.  **#18258** [OPEN] Managed Agent CI Failure: A "HostedProcessCrashes" error in the Java SDK (MySQL 8.4/Java 21) has accumulated 118 comments, indicating a persistent infrastructure stability issue affecting the hosted agent gate.
2.  **#18252** [OPEN] E2E Tests Failure: A flaky "cron-tools" test failure related to default tool registration; the community is watching for a passing push run to resolve the backlog.
3.  **#18995** [OPEN] CI Failure: A markdown formatting test (`markdown-utilities.test.ts`) is failing due to regex handling of `~~~~~` blocks, reflecting ongoing UI rendering stability challenges.
4.  **#18380** [OPEN] Serve CI Failure: A terminal eviction test failure on Windows (Node 22.x) highlights cross-platform compatibility risks in session management.
5.  **#19007** [CLOSED] Non-technical submission: A user submitted a document in Russian requesting answers be analyzed for an Olympiad, closed without technical resolution.
6.  **#19006** [OPEN] Autofix Approved: A deflaking attempt for an interactive MODS prompt submission test; the community is verifying if the flakiness is resolved or if a deterministic bug exists.
7.  **#18288** [OPEN] Managed Agent CI Failure: Similar to #18258, this failure ("no test identified") reflects gaps in the test identification logic within the CI pipeline.
8.  **#18264** [CLOSED] CI Failure: A provisional "Qwen Code CI" failure that was dismissed due to a newer push run overtaking the report head, a common race condition in large monorepos.
9.  **#18987** [CLOSED] CI Failure: A "build-test related" integration test failure dismissed due to a pending newer run, similar pattern to #18264.
10. **#19005** [OPEN] Documentation Request: A focused docs request to add an "Infer" section for OpenAI-compatible providers under the model-providers configuration.

### 4. Key PR Progress (Top 20 Highlights)
These PRs represent the most significant active developments:

1.  **#18997** [OPEN] **Feature**: Adds a session-scoped JavaScript REPL mode to the Tool Mode settings (`direct`, `code_mode`, `repl`), allowing a shared QuickJS runtime across live session calls. [Link](https://github.com/QwenLM/qwen-code/pull/18997)
2.  **#18992** [OPEN] **Test**: Prunes redundant coverage and partitions slow test suites (ACP Session into 18 files, Web Shell App into 13) to improve CI feedback loops. [Link](https://github.com/QwenLM/qwen-code/pull/18992)
3.  **#18955** [OPEN] **Feature**: Makes the Managed Agent ACP v1 endpoint stateless and multi-replica compatible, removing hard dependencies on Redis/RocketMQ for horizontal scaling. [Link](https://github.com/QwenLM/qwen-code/pull/18955)
4.  **#18976** [OPEN] **Feature**: Applies Generated UI settings to running sessions instantly, rather than waiting for session recreation. [Link](https://github.com/QwenLM/qwen-code/pull/18976)
5.  **#18973** [OPEN] **Feature**: Enables Mods to read session messages and identity via `$.session.messages()` and `$.session.identity()`. [Link](https://github.com/QwenLM/qwen-code/pull/18973)
6.  **#18950** [OPEN] **Feature**: Adds support for custom left-sidebar entries and main-area views in the Web Shell client API. [Link](https://github.com/QwenLM/qwen-code/pull/18950)
7.  **#18920** [OPEN] **CI**: Fixes a triage job bug where drafts were written to the wrong path (`/__w/temp/` vs `QWEN_TRIAGE_DRAFT_DIR`), ensuring proper artifact collection. [Link](https://github.com/QwenLM/qwen-code/pull/18920)
8.  **#18887** [OPEN] **Feature**: Surfaces GitHub PR attention signals (merge status, lifecycle icons) on Web Shell session badges and picker rows. [Link](https://github.com/QwenLM/qwen-code/pull/18887)
9.  **#18858** [OPEN] **Feature**: Adds a Bubblewrap (`bwrap`) backend for `/verify-pr` rounds classified as `trusted-shared-kernel`, providing an alternative to container-based sandboxes. [Link](https://github.com/QwenLM/qwen-code/pull/18858)
10. **#18852** [OPEN] **CI**: Extends the visual capture timeout for self-hosted runners from 90 to 120 minutes to accommodate longer workflows. [Link](https://github.com/QwenLM/qwen-code/pull/18852)
11. **#18609** [OPEN] **Feature**: Adds fidelity-transform protocol and container UID checks to `/verify-pr` to harden against silent verification blind spots. [Link](https://github.com/QwenLM/qwen-code/pull/18609)
12. **#18581** [Context] (Referenced by #18609): The PR that introduced the blind spots now being addressed by fidelity checks.
13. **#18470** [OPEN] **CI**: Isolates fork review model credentials using job-scoped tokens instead of maintainer-level PATs to prevent credential leakage. [Link](https://github.com/QwenLM/qwen-code/pull/18470)
14. **#18380** [Context] (Referenced in Issues): The serve test failure mentioned in Issue #18380.
15. **#18171** [OPEN] **Fix**: LSP fallback logic for pushed diagnostics when `pull` is unsupported, improving diagnostic persistence. [Link](https://github.com/QwenLM/qwen-code/pull/18171)
16. **#17894** [OPEN] **Fix**: Preserves user-typed text in core compaction requests, ensuring user prompts are not truncated when context windows are reduced. [Link](https://github.com/QwenLM/qwen-code/pull/17894)
17. **#17838** [OPEN] **Test**: Adds six component tests for the Managed workspace artifact library refresh and cancellation flows. [Link](https://github.com/QwenLM/qwen-code/pull/17838)
18. **#17767** [CLOSED] **Test**: Added desktop/mobile tests for the simple composer's Plan toggle when supplied by the host. [Link](https://github.com/QwenLM/qwen-code/pull/17767)
19. **#18914** [OPEN] **Fix**: Resolves an issue where the daemon's PR-state sweep failed to query repositories correctly in non-checkout workspaces (e.g., ops/docs directories). [Link](https://github.com/QwenLM/qwen-code/pull/18914)
20. **#18912** [OPEN] **CI**: Aligns the `publish-verify` GitHub Actions comment layout with local `/verify-pr --publish` reports for cleaner output. [Link](https://github.com/QwenLM/qwen-code/pull/18912)

### 5. Feature Request Trends
Analysis of the issue queue reveals a strong momentum toward **Infrastructure Stability and Multi-Replica Architecture**.
*   **CI/CD Resilience**: A significant portion of recent activity focuses on stabilizing the CI pipeline (issues #18258, #18288, #18380) and improving credential isolation for forks (#18470).
*   **Managed Agent Scalability**: There is a clear push to make the Managed Agent stateless and multi-replica compatible (#18955), indicating a transition from single-instance deployments to scalable cloud architectures.
*   **Developer Experience (DX)**: Features focusing on immediate feedback and customization are prioritized, such as the session-scoped REPL (#18997), custom Web Shell sidebar entries (#18950), and instant UI setting application (#18976).

### 6. Developer Pain Points
*   **CI Flakiness and Race Conditions**: Developers are frustrated by "provisional" CI failures (#18264, #18987, #18988, #18989) where the report becomes obsolete immediately due to newer push runs. This creates noise and obscures genuine bugs.
*   **Cross-Platform Instability**: Test failures appearing specifically on Windows (e.g., Issue #18380, SDK Java runs) suggest a disparity in how the tooling handles different operating systems, particularly Node 22.x environments.
*   **Test Maintenance Overhead**: The volume of "deflaking" requests (#19006) and the need to prune redundant coverage (#18992) indicates that the test suite has grown large and requires significant ongoing maintenance to remain reliable.
*   **Configuration Gaps**: Users are hitting gaps in documentation and configuration, specifically regarding OpenAI-compatible provider settings (#19005) and the lack of per-model "think" configuration hooks until the recent v0.29.2 update.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

Here is the DeepSeek TUI Community Digest for 2026-12-03.

### 1. Today's Highlights
The Codewhale project continues its rapid development cycle, with two significant bug fixes addressing session stability and sandbox security. Most notably, a session archiving issue was resolved where linear histories exceeding 8 MiB became unopenable, and a sandbox bypass vulnerability was patched to prevent unauthorized workspace writes when the bubblewrap probe fails.

### 2. Releases
No new versions were released in the last 24 hours.

### 3. Hot Issues (Noteworthy 10)
*   **[#7653] Session unopenable after reboot (8 MiB limit):** A linear session exceeding 8 MiB fails to open post-reboot, archiving history and pruning branches to resolve. **Why it matters:** Directly impacts long-term user productivity and session persistence.
*   **[#7654] 1800s Tools-phase stall on `request_user_input`:** The watchdog kills turns after 30 minutes of idle `request_user_input`, killing the session unexpectedly. **Why it matters:** Frustrates users during complex multi-step workflows where user interaction is pending.
*   **[#7648] On-demand skill reliability gap:** No mechanism to guarantee a specific skill is "present" or loaded on-demand, leading to discoverability issues. **Why it matters:** Hinders power-user workflows relying on specific agent capabilities.
*   **[#7579] Opt-in bounded retries for transport failures:** Proposes opt-in retries for `outcome_unknown` network errors to prevent cascading failures. **Why it matters:** Improves resilience in unstable network environments.
*   **[#7651] Security sweep token provisioning failure:** Nightly security checks fail because `GITHUB_CODEWHALE_SECURITY_PAT` is not provisioned, resulting in HTTP 403 errors. **Why it matters:** Compromises the automated security posture of the project.
*   **[#7649] Sandbox refusal on probe failure:** When the bubblewrap probe fails, `SandboxManager` incorrectly returns `None` for `workspace-write` policies, potentially bypassing restrictions. **Why it matters:** Critical security fix ensuring sandbox integrity on Linux systems.
*   **[#7652] Hide shell tools in Plan mode:** In interactive Plan turns, the model can see `bash` even though execution is gated, causing confusion. **Why it matters:** Improves UI/UX integrity by aligning tool visibility with execution permissions.
*   **[#7617] Re-root delegated store cutover for relocated state:** Relocated state roots fail to admit delegated sub-agent stores, aborting session switches. **Why it matters:** Essential for users who relocate their Codewhale data directories.
*   **[#7643/7642] Dependency bumps (cross-spawn/glob):** Routine updates to `cross-spawn` and `glob` to fix compatibility and performance issues in the web and core crates.
*   **[#7651] Security alert inventory access:** Related to #7651, the security automation cannot read GitHub alert inventories due to missing provisioned tokens.

### 4. Key PR Progress (Important 10)
*   **[#7652] Hide shell tools in Plan mode:** Fix ensures `bash` is hidden from the model during Plan turns unless explicitly allowed, preventing "ghost" tool visibility.
*   **[#7650] Show cache metrics in text report:** Adds cache read/write, hit rate, and reasoning tokens per model to the metrics text report, supplementing the existing JSON output.
*   **[#7649] Refuse workspace-write on probe failure:** Patches the sandbox to deny `workspace-write` commands if the `bwrap::is_available()` probe fails, preventing silent sandbox downgrades.
*   **[#7644] Bump `gt` to 2.28.5:** Updates the general translation library in the web frontend to resolve recent security and compatibility vulnerabilities.
*   **[#7642] Bump `cross-spawn` to 7.1.2:** Core dependency update in the engine extension-host to ensure stable process spawning.
*   **[#7647] Bump `fenix` to `609e134`:** Updates the Nix flake tooling, bringing rust-analyzer and toolchain improvements.
*   **[#7646] Bump `nixpkgs` to `78cc855:** Updates the Nix package collection, adding new exporters and updating existing ones.
*   **[#7617] Re-root delegated store cutover:** Implements logic to handle state root relocation, ensuring sub-agent stores function correctly after a move.
*   **[#7645] Bump `wrangler` to 4.169.0:** Updates the Cloudflare Workers SDK in the web area with the latest features and patches.
*   **[#7566] Bump Codewhale dependency:** Internal dependency update to the latest stable commit `f3cd488`.

### 5. Feature Request Trends
The issue stream reveals a strong focus on **reliability and state management**. Users are heavily requesting better handling of long-running sessions (#7653, #7654) and robust retry mechanisms for flaky networks (#7579). There is also a clear demand for **skill discoverability and control**, specifically the ability to force-load or guarantee the presence of specific on-demand skills (#7648). Furthermore, the security sweep failures (#7651) indicate a trend toward wanting more automated, provisioned security tooling rather than manual token management.

### 6. Developer Pain Points
*   **Session Persistence Limits:** The 8 MiB session history cap is a hard frustration, causing sessions to become "unopenable" after certain thresholds or reboots, forcing users to manually prune or archive history.
*   **Unpredictable Turn Termination:** The 1800s watchdog timer firing on idle `request_user_input` states kills turns that the user is still actively preparing to answer, leading to lost context.
*   **Sandbox Transparency:** Linux users experience "silent" sandbox downgrades where the system falls back to `SandboxType::None` without clear indication, potentially exposing workspace-write capabilities unexpectedly.
*   **Token Provisioning Friction:** Recurring failures in security automation due to missing `GITHUB_CODEWHALE_SECURITY_PAT` environment variables create a high maintenance burden for maintaining the project's security hygiene.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*