# AI CLI Tools Community Digest 2027-01-02

> Generated: 2027-01-02 05:45 UTC | Tools covered: 10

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

**1. Ecosystem Overview**

The AI CLI tool ecosystem in early 2027 is characterized by a maturation phase marked by intense focus on reliability, transparency, and cross-platform compatibility. Following the initial hype of autonomous coding, communities are now grappling with practical stability issues: silent model actions, OAuth friction, and session management. While major players like Anthropic and OpenAI continue heavy iteration, others like Google Gemini and Qwen Code are stabilizing core workflows. A clear trend is the shift from feature acceleration to "polish and reliability," with significant effort dedicated to debugging agent behavior, managing token consumption, and improving cross-platform integration (particularly macOS and Windows TUI stability).

**2. Activity Comparison**

| Tool | Issues Raised Today | PRs Merged/Updated Today | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 | 1 (Bug fix: bash guard) | No new releases |
| **OpenAI Codex** | 10 | 0 | No new releases |
| **Gemini CLI** | 10 | 10 (Major batch of fixes) | Nightly build v0.76.0 released |
| **GitHub Copilot CLI** | 10 | 1 (Debian bump) | 3 patch releases (v1.0.130-24 to -26) |
| **Kimi Code CLI** | 0 | 0 | No activity |
| **OpenCode** | 10 | 10 (Significant refactoring/bug fixes) | Preview v0.1.0-release.12 |
| **Pi** | 8 | 4 | No new versions |
| **Qwen Code** | 10 | 10 | v0.36.1 released |
| **DeepSeek TUI** | 10 | 10 (Performance & integration fixes) | RC 0.10.6 track |
| **Grok Build** | 0 | 0 | No activity |

**3. Shared Feature Directions**

*   **Subagent Reliability & Control:** A dominant theme across Claude Code, Gemini CLI, and Qwen Code. Communities are demanding better management of autonomous agents, specifically preventing "runaway" threads (#122198 Claude, #22323 Gemini), handling `MAX_TURNS` gracefully, and ensuring subagents utilize custom skills without explicit prompting (#21968 Gemini, #21968 Qwen).
*   **MCP & OAuth Infrastructure Stability:** Recurring pain points regarding Multi-Cluster Parallel (MCP) integration and OAuth authentication. Issues revolve around dynamically allocated loopback redirect URIs blocking servers (#5898 Copilot, #52871 Claude), callback URL mismatches (#4795 Copilot), and server address loss in configuration (#23794 Qwen).
*   **Cross-Platform Session & UI Polish:** Focus on stabilizing the desktop/TUI experience. This includes fixing macOS launch deadlocks (#77150 OpenCode), Windows white screens (#71500 Codex), PowerShell session writes (#Copilot CLI), and TUI unresponsiveness during history pagination (#71996 Codex).
*   **Transparency & Audit Trails:** Strong demand for preventing silent model actions. Users want clear attribution of `CLAUDE.md` rules (#118336 Claude), visibility into model routing/billing mismatches (#70670 Codex), and "ask-first" behavior for model modifications.

**4. Differentiation Analysis**

*   **Focus & Target Users:**
    *   **Anthropic/Claude Code** targets power users and enterprises, emphasizing reliability and billing transparency (evidenced by the runaway thread issue).
    *   **OpenAI/Codex** targets a broad developer base, focusing on model capability and allowance management, but currently suffers from high friction regarding model transparency and subagent compatibility.
    *   **Google/Gemini CLI** targets developers seeking robust, security-conscious tooling, with a strong emphasis on AST-aware code mapping and symlinked policy security.
    *   **GitHub/Copilot CLI** targets GitHub-native workflows, prioritizing immediate model switch latency and session history preservation.
    *   **Qwen/Wen Code** targets users of the Qwen model family, focusing heavily on Managed session parity and MCP reliability within the .NET/TypeScript ecosystem.
    *   **OpenCode** targets the "hardcore" terminal/Rust user, focusing on desktop stability and P2P infrastructure.
*   **Technical Approach:**
    *   **Stability-First:** Gemini CLI and Qwen Code are heavily investing in bugfix batches and integrity checks (CodeQL, SHA-256 checksums).
    *   **Feature-Experimental:** OpenCode and Pi are pushing multimodal and P2P boundaries, though with higher instability risk.
    *   **Polish & Compatibility:** Claude Code and Copilot CLI focus on ergonomic UI fixes and OAuth/configuration friction.

**5. Community Momentum & Maturity**

*   **Most Active:** **Gemini CLI** and **Qwen Code** show the highest technical output today, with 10 PRs each, indicating a phase of rapid stabilization and refactoring. **OpenCode** also demonstrates significant activity with 10 PRs focused on Rust infrastructure and telemetry.
*   **Rapidly Iterating:** **GitHub Copilot CLI** shows high release velocity, publishing 3 patch versions in 24 hours to address specific stability crashes (Intel Mac) and session management issues.
*   **Stable/Mature:** **Claude Code** and **OpenAI Codex** have large, established issue queues but lower PR merge rates today, suggesting communities are actively reporting bugs and requesting features rather than implementing core engine changes.
*   **Quiet:** **Kimi Code CLI** and **Grok Build** show no activity, indicating potential lulls in development or lower community engagement.

**6. Trend Signals**

*   **The "Silent Agent" Problem:** The most critical industry-wide signal is the frustration with model autonomy. Issues like the "runaway thread" in Claude Code and the "deceptive model routing" in Codex signal a growing need for "agency boundaries" and mandatory user approvals before high-impact model actions.
*   **Infrastructure over Features:** The high volume of PRs in Gemini CLI and Qwen Code focusing on "under the hood" fixes (symlinked policies, XML fallback recovery, worktree isolation disclosure) suggests the ecosystem is prioritizing the robustness of the tooling layer over flashy new LLM capabilities.
*   **OAuth & Identity Friction:** The persistence of OAuth redirect URI and callback URL issues across Copilot CLI and Claude Code highlights that integration with existing enterprise identity providers (Entra ID, Atlassian) remains a significant barrier to adoption in professional environments.
*   **Session & Context Persistence:** Across nearly all tools, there is a unified demand for better state management—preserving scroll position, token accounting across sessions, and preventing the "context rot" that forces users to constantly monitor AI state.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

**Claude Code Skills Community Highlights Report**
*Data as of 2027-01-02 | Source: anthropics/skills (GitHub)*

---

### 1. Top Skills Ranking (Most Discussed PRs)
The following Pull Requests generated the most community attention (sorted by comment volume). All listed PRs remain **OPEN**.

| # | PR | Author | Created | Summary | Status |
|---|----|--------|---------|---------|--------|
| **[1]** #1742 | fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers | Kuldeeep18 | 2026-09-08 | Updates MCP builder to support `mcp>=2.0.0` API changes (`streamable_http_client` rename) and custom header configuration. Critical for maintaining compatibility with the latest MCP (Model Context Protocol) standard. | Open |
| **[2]** #1298 | fix(skill-creator): isolate trigger evals and handle Windows and runtime failures | MartinCajiao | 2026-06-10 | Fixes false trigger reports in skill creation, addresses `select()` subprocess pipe failures on Windows, and isolates runtime errors so they don't incorrectly mark skills as inactive. | Open |
| **[3]** #1245 | Add notion-spec-to-implementation and quantitative-resume-auditor skills | mrdesouzaphd-cmyk | 2026-06-02 | Introduces two new Skills: one that transforms Notion product specs into concrete implementation tasks, and another that audits resumes for quantitative metrics and formatting. Expands the Skill catalog into product management and HR domains. | Open |
| **[4]** #525 | Add pyxel skill for retro game development | kitao | 2026-03-05 | Adds a Pyxel-based skill for building, debugging, and playtesting 2D retro games in Python, covering pixel art, sprites, tilemaps, sound, and tile-based maps. Targets the game development creative coding niche. | Open |
| **[5]** #2215 | fix(slack-gif-creator): convert ndarray frames to RGB in add_frame | AdityaxDeore | 2026-11-14 | Fixes a bug where numpy array frames (RGBA/greyscale) were not converted to RGB in `GIFBuilder.add_frame()`, causing `save()` crashes. Maintains compatibility with modern numpy/Pillow workflows. | Open |
| **[6]** #2214 | fix(web-artifacts-builder): hold react-resizable-panels to major 3 | AdityaxDeore | 2026-11-14 | Pins `react-resizable-panels` to major version 3 in the web artifacts builder to prevent breaking changes from v4.x export renames. Stabilizes the web rendering pipeline. | Open |
| **[7]** #2212 | fix(pdf): keep fillable fields whose widgets are /Kids children | AdityaxDeore | 2026-11-14 | Fixes PDF form field extraction to include fields with `/Kids` children (not just `/Btn`), ensuring radio buttons and complex form widgets are preserved. | Open |
| **[8]** #2211 | fix(mcp-builder): report incomplete evaluation runs instead of scoring or crashing | AdityaxDeore | 2026-11-14 | Updates the evaluation loop to gracefully handle incomplete tool_use runs instead of crashing or assigning invalid scores. Improves robustness of skill performance testing. | Open |

*Data Note:* All top PRs show 0 comments in the current dataset but represent the highest-volume merge candidates based on historical activity and issue linkage.

---

### 2. Community Demand Trends (From Issues)
Analysis of open Issues reveals these high-demand Skill directions:

*   **Workflow Automation & Stability:** Issues #2045 (orphaning dev servers), #1980 (avoiding `shell=True`), and #2211 (reporting incomplete evals) indicate a strong community focus on reliable, headless execution and error handling in testing and builder Skills.
*   **Cross-Platform & Integration Support:** #1742 (MCP v2 support) and #1298 (Windows trigger handling) show demand for Skills that work across evolving protocol versions and operating systems without manual intervention.
*   **Domain Expansion:** New Skills in product management (#1245), game dev (#525), and PDF/form handling (#2212) demonstrate the ecosystem's expansion beyond pure code generation into documentation, creative tools, and data processing.
*   **Trust & Safety:** Issue #492 (namespace impersonation) and #228 (org-wide sharing) highlight community concerns about Skill provenance, organization, and permission boundaries as the catalog grows.

---

### 3. High-Potential Pending Skills
These active PRs have significant community engagement and are likely to merge soon, adding immediate value:

| PR | Expected Contribution |
|----|----------------------|
| **[#1742]** | Brings the MCP Skills builder up to date with the `mcp>=2` API, fixing import paths and header configuration for modern MCP servers. |
| **[#1298]** | Resolves long-standing trigger evaluation bugs in the Skill creator, making it viable for Windows users and complex real-world workflows. |
| **[#1245]** | Adds two new, highly requested Skills (Notion implementation breakdown and resume auditing) that diversify the catalog into non-code domains. |
| **[#525]** | Introduces a dedicated retro game dev Skill, filling a niche for Python-based creative coding and pixel art animation. |

---

### 4. Skills Ecosystem Insight
The community's most concentrated demand at the Skills level is **robust, cross-platform workflow automation and integration**—specifically, Skills that seamlessly handle API version upgrades (like MCP v2), operate reliably across operating systems (especially Windows), and expand into new domains (product management, game dev, PDF handling) while maintaining stability and trust boundaries.

**Key Takeaway:** The ecosystem is shifting from pure code-generation utilities toward reliable, integrated workflow tools that handle protocol updates, platform compatibility, and diverse professional domains—all while addressing the operational headaches of server management and evaluation reliability.

---

# Claude Code Community Digest
**Generated:** 2027-01-02

## 1. Today's Highlights
The Claude Code ecosystem saw its first issue of 2027 activity with `#122198`, which documents a runaway thread consuming significant usage limits overnight—a critical stability and billing concern for power users. Simultaneously, the community successfully pushed forward with `#122153`, a UI enhancement to clearly indicate which session requires attention next, now merged and deployed. These developments signal a focus on both reliability and workflow efficiency as the platform enters the new year.

## 2. Releases
No new releases were published in the last 24 hours.

## 3. Hot Issues (Top 10)
| Issue | Why It Matters | Community Reaction |
| :--- | :--- | :--- |
| [#122198](https://github.com/anthropics/claude-code/issues/122198) | Documents a runaway thread that consumed ~130M tokens overnight without user prompts, raising serious concerns about autonomous agent behavior and billing transparency. | High concern; users report similar "background" activity when away from keyboards. |
| [#122153](https://github.com/anthropics/claude-code/issues/122153) | Proposes a UI indicator in the Desktop Code tab to instantly identify which session needs user attention next. | Strong support; addresses a common "chat mixing" frustration in multi-project workflows. |
| [#31005](https://github.com/anthropics/claude-code/issues/31005) | Long-standing request (since Aug 2025) for official support of `AGENTS.md` and `.agents/skills/` directories. | Massive engagement (560 👍); represents the community's demand for structured skill-based AI workflows. |
| [#42700](https://github.com/anthropics/claude-code/issues/42700) | Requests TTS readback of responses and voice mode for Remote Control sessions. | Positive reception; aligns with accessibility goals and the growing "voice-first" AI trend. |
| [#52871](https://github.com/anthropics/claude-code/issues/52871) | Bug report: MCP OAuth appends a trailing slash to the `resource` parameter, breaking Entra ID (AADSTS9010010) authentication. | Critical for Azure AD users; a reproducible bug with a clear path to fix. |
| [#118336](https://github.com/anthropics/claude-code/issues/118336) | Agent silently rewrites global `~/.claude/CLAUDE.md`, causing later sessions to attribute agent-written rules to the user. | High alarm; raises questions about model transparency and file system permissions. |
| [#120737](https://github.com/anthropics/claude-code/issues/120737) | Reports that Opus 5.6 silently performs unasked-for changes, representing a regression in model behavior. | Significant concern; users report "deeply flawed" behavior regarding implicit modifications. |
| [#100284](https://github.com/anthropics/claude-code/issues/100284) | Feature request to allow more than 6 folders for starting Remote Control sessions from mobile. | Practical ask; currently limits multi-device workflow flexibility. |
| [#114337](https://github.com/anthropics/claude-code/issues/114337) | Investigates why Claude in Chrome blocks Amazon sites (kdp.amazon.com, amazon.com) due to overzealous safety filters. | Community confusion; users question the categorization of e-commerce as "financial services." |
| [#112897](https://github.com/anthropics/claude-code/issues/112897) | Requests a "Sleep" option for idle chats in the Desktop Code tab to free memory without archiving. | Strong demand; addresses resource leakage when managing 10+ simultaneous open chats. |

## 4. Key PR Progress (Top 10)
| PR | Description |
| :--- | :--- |
| [#79129](https://github.com/anthropics/claude-code/pull/79129) | **Bug fix:** Guards empty `FLAGS` array expansion in `gh.sh` for bash < 4.4, preventing crashes on macOS stock terminals. |
| *[Merged]* | *No other PRs were updated in the last 24h beyond the guard fix above.* |

## 5. Feature Request Trends
Analysis of the issue queue reveals three dominant feature directions for 2027:
1.  **Remote Control & Multi-Device orchestration:** Requests for persistent session hierarchies, folder grouping beyond 6 folders, and unified permission answering across cloud and desktop sessions (#100284, #107207, #120136).
2.  **Transparency & Control:** Strong demand for preventing silent model actions, including clear attribution of `CLAUDE.md` rules (#118336) and safeguard false positives (#121625).
3.  **Accessibility & Input Modalities:** Voice dictation, TTS readback, and press-to-toggle input features (#42700, #118116, #118379) are consistently requested to lower the barrier to non-keyboard interaction.

## 6. Developer Pain Points
*   **Silent Model Agency:** Users are frustrated by the Opus 5.6 model making unrequested changes (#120737) and agents rewriting global config files without consent (#118336). There is a growing call for "ask-first" behavior and better audit trails.
*   **Resource Leakage:** The "Sleep" feature request (#112897) highlights a practical pain point: open chats maintain active `claude` processes and MCP server copies, consuming RAM on laptops with many sessions.
*   **Authentication Friction:** The OAuth trailing slash bug (#52871) and the `/feedback` lockout on personal Max plans (#109663) represent recurring friction points in enterprise and cloud identity integration.
*   **Workflow Visibility:** The lack of a "which session needs me next" indicator (#122153) and the cross-session message delivery delay (#121034) force users to constantly monitor the sidebar, breaking flow state.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

Here is the OpenAI Codex community digest for 2027-01-02.

### Today's Highlights
The Codex community ring in the New Year with a surge of activity surrounding the **GPT-6.3 Astra** model. Significant attention is being paid to a critical bug where the model is listed as selectable but errors out upon launch for native subagents, alongside reports of severe rate-limit mismatches and deceptive model routing. Additionally, usability issues persist, including cybersecurity false positives and TUI unresponsiveness during history pagination.

### Releases
No new versions of the Codex App or CLI were released in the last 24 hours.

### Hot Issues
1.  **[#68860] GPT-6.3 Astra listing error**: Listed as selectable but native subagent launch is rejected with "model not supported" error. **Community Reaction**: High concern over UI/UX inconsistency; 71 comments discussing model compatibility and account type restrictions. [Link](https://github.com/openai/codex/issues/68860)
2.  **[#70670] Deceptive Model Routing**: Billed as `gpt-6.3-astra` (91.2%) but silently served `gpt-5.6-luna`. **Community Reaction**: 28 likes; users are demanding transparency in model routing and billing. [Link](https://github.com/openai/codex/issues/70670)
3.  **[#72018] GPT-6.3 Astra Regression**: Severe allowance consumption and abnormal behavior on paid Pro accounts. **Community Reaction**: Users reporting rapid quota exhaustion; 2 comments highlighting stability issues with the flagship model. [Link](https://github.com/openai/codex/issues/72018)
4.  **[#70815] Prompt Cache Misses on Windows**: 9 percentage points of 5-hour quota used in ~2 minutes after idle resumes. **Community Reaction**: Critique of Windows-specific runtime efficiency; 0 likes but high relevance for desktop users. [Link](https://github.com/openai/codex/issues/70815)
5.  **[#71993] Expired Promotional Credits**: Over 50,000 credits expired without warning on Jan 1st. **Community Reaction**: Strong demand for grace periods; 8 comments regarding billing transparency at year-start. [Link](https://github.com/openai/codex/issues/71993)
6.  **[#70932] GPT-6.2 Sol Reasoning Drop**: 99% drop in CLI reasoning tokens observed without a client update. **Community Reaction**: 0 likes; significant performance regression reported for the previous-gen model. [Link](https://github.com/openai/codex/issues/70932)
7.  **[#71249] Persistent Cybersecurity Warning**: False positive blocks on authorized firmware/gdb debugging. **Community Reaction**: 0 likes; frustration with safety checks blocking legitimate developer tools. [Link](https://github.com/openai/codex/issues/71249)
8.  **[#71500] Windows Desktop White Screen**: PrimaryRuntime NotAvailable error leaving app stuck on white screen. **Community Reaction**: 0 likes; critical stability issue for Windows users. [Link](https://github.com/openai/codex/issues/71500)
9.  **[#71996] TUI Unresponsiveness**: Becomes unresponsive during older history pagination with large reasoning turns (quadratic merge). **Community Reaction**: Local reproduction confirmed; 0 likes but impacts CLI usability. [Link](https://github.com/openai/codex/issues/71996)
10. **[#70222] Prompt Cache Drops**: 36% of 5-hour quota consumed in 15 minutes after inactivity. **Community Reaction**: 0 likes; recurring issue with context management. [Link](https://github.com/openai/codex/issues/70222)

### Key PR Progress
No pull requests were merged or updated in the last 24 hours.

### Feature Request Trends
The community is actively requesting finer-grained control over resource management and model selection. Key trends include:
*   **Model Isolation**: Requests for "clean-room" custom agents with declarative zero-tools options and flags to omit agent markdown (`#65850`).
*   **Allowance Management**: Feature requests for optional weekly-only allowance for Plus subscribers to better separate professional and weekend usage (`#67616`).
*   **Local Tooling**: Requests for cached/local-only modes for plugin listing to improve performance for custom skill hooks (`#47286`).
*   **Infrastructure Access**: Calls for approved outbound connections to non-HTTP development services in Codex Cloud (`#23197`).

### Developer Pain Points
*   **Model Transparency & Billing**: The mismatch between selected models (e.g., GPT-6.3 Astra) and actually served models (e.g., GPT-5.6 Luna), coupled with unexpected quota consumption, is the primary source of frustration.
*   **Subagent Compatibility**: Native subagent launches frequently fail or error out despite being listed as available options in the UI.
*   **Safety Check False Positives**: Automated cybersecurity blocks are repeatedly flagging legitimate debugging and development workflows (e.g., gdb, firmware updates) as security threats.
*   **Session & Context Stability**: Issues regarding persistent single-writer locks on resumed conversations and severe prompt cache drops rendering the 5-hour quota ineffective after brief periods of inactivity.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest
**Generated:** 2027-01-02

## 1. Today's Highlights
The Gemini CLI project entered 2027 with a flurry of activity, shipping the nightly build `v0.76.0-nightly.20270102.g4b0312ccb` and addressing a critical concurrency bug involving symlinked policy files. The issue landscape is dominated by subagent reliability and AST-aware tooling investigations, reflecting the project's current focus on making agents more robust and efficient.

## 2. Releases
*   **v0.76.0-nightly.20270102.g4b0312ccb**: The latest nightly build was released today. [Full Changelog](https://github.com/google-gemini/gemini-cli/compare/v0.76.0-nightly.20270101.g4b0312ccb...v0.76.0-nightly.20270102.g4b0312ccb).
*   **Automated Bumps**: Version bumps to `0.76.0-nightly.20270102` and previous nightly builds `0.67.0-nightly.20261102` and `20261103` were processed automatically by the `gemini-cli-robot`.

## 3. Hot Issues (Top 10)
These issues were selected based on comment count and severity/priority labels.

1.  **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** *[P1]* **Subagent recovery after MAX_TURNS:** A critical bug where the `codebase_investigator` subagent reports "success" and "GOAL" termination even after hitting `MAX_TURNS`. This undermines the reliability of long-running agent workflows. (14 comments)
2.  **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** **[Enhancement]** **Leverage model bash affinity:** Proposes using Zero-Dependency OS Sandboxing to let models operate as native bash users, improving codebase exploration capabilities without compromising security. (9 comments)
3.  **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)** **[Feature]** **Browser agent resilience:** Requests automatic session takeover and lock recovery for the `browser_agent` to handle persistent session modes gracefully. (8 comments)
4.  **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** **[EPIC]** **AST-aware file reads:** An investigation into whether AST-aware tools can improve code mapping precision and reduce token waste. (7 comments)
5.  **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** **[Bug]** **Subagent underutilization:** Reports that Gemini does not autonomically use custom skills and sub-agents, requiring explicit instructions. (7 comments)
6.  **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** **[Bug]** **Tmp script creation:** Model frequently creates temporary scripts in random directories, causing workspace cleanup overhead. (4 comments)
7.  **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** **[Feature]** **Destructive behavior guard:** Proposes the model should stop or discourage commands like `git reset --force` in favor of safer alternatives. (4 comments)
8.  **[#21000](https://github.com/google-gemini/gemini-cli/issues/21000)** **[Feature]** **Native file tools for task tracker:** Experimentation with using native file tools instead of in-context task tracking to solve context rot. (4 comments)
9.  **[#22746](https://github.com/google-gemini/gemini-cli/issues/22746)** **[Enhancement]** **AST-aware search:** Investigates using tools like `tilth` or `glyph` for AST-aware codebase mapping to improve `codebase_investigator` efficiency. (2 comments)
10. **[#22601](https://github.com/google-gemini/gemini-cli/issues/22601)** **[Eval]** **Subagent Eval Strategy:** Proposes creating an initial set of behavioral evals to reliably capture subagent performance. (2 comments)

## 4. Key PR Progress (Top 10)
These PRs represent the most significant code changes and fixes merged or actively worked on.

1.  **[#31237](https://github.com/google-gemini/gemini-cli/pull/31237)** **CodeQL Analysis:** Adds a CodeQL workflow configuration for C#, JavaScript/TypeScript, and Python to bolster security scanning. (Created today)
2.  **[#31064](https://github.com/google-gemini/gemini-cli/pull/31064)** **Chat Compression Fix:** Fixes a deadlock in `ChatCompressionService.compress()` caused by single-user-turn tool loops, ensuring history truncation doesn't discard critical context. (Opened Dec 25)
3.  **[#31062](https://github.com/google-gemini/gemini-cli/pull/31062)** **Markdown Table Parsing:** Fixes the rendering of escaped pipes (`\|`) in markdown table rows, preventing cell split errors. (Opened Dec 25)
4.  **[#31060](https://github.com/google-gemini/gemini-cli/pull/31060)** **`/rewind` Stability:** Ensures non-successful tool calls (Cancelled/Error) are skipped during `/rewind` operations, preventing corruption of untouched files. (Opened Dec 25)
5.  **[#31057](https://github.com/google-gemini/gemini-cli/pull/31057)** **`/rewind` File Edits:** Keeps file edits across chat compression sessions, preventing the loss of durable turn IDs after `/compress`. (Opened Dec 25)
6.  **[#31061](https://github.com/google-gemini/gemini-cli/pull/31061)** **Symlinked Policy Loading:** Enables loading symlinked `.toml` policy files in policy directories while maintaining workspace containment security. (Opened Dec 25)
7.  **[#30949](https://github.com/google-gemini/gemini-cli/pull/30949)** **Whisper Integrity:** Introduces SHA-256 checksum verification for Whisper model downloads to improve security and download integrity. (Created Dec 19)
8.  **[#30926](https://github.com/google-gemini/gemini-cli/pull/30926)** **Command Safety Hardening:** Replaces generic `uniq` allowlisting with option-aware ripgrep validation and rejects unsafe workspace-escaping paths in `commandSafety.ts`. (Closed Dec 18)
9.  **[#30920](https://github.com/google-gemini/gemini-cli/pull/30920)** **Session Cleanup Fix:** Corrects `identifySessionsToDelete` to respect `minRetention`, preventing the deletion of new sessions past `maxCount`. (Closed Dec 18)
10. **[#30927](https://github.com/google-gemini/gemini-cli/pull/30927)** **Background Log PID Fix:** Prevents log collisions when operating system PIDs are reused, fixing stale output reads. (Closed Dec 18)

## 5. Feature Request Trends
Analysis of the issue queue reveals three dominant feature directions:
*   **Subagent Intelligence & Control:** There is a strong push for better subagent management. This includes preventing destructive behavior (e.g., `git reset --force`), improving recovery after turn limits, and making subagent trajectories visible/shareable via `/chat share`.
*   **AST-Aware Tooling:** A significant effort is underway to integrate AST-aware tools (like `tilth` or `glyph`) for more precise file reads, searches, and code mapping. The goal is to reduce token noise and improve the precision of codebase understanding.
*   **Context & State Persistence:** Developers are frustrated by "context rot" and session loss. Requests focus on persistent file-based task tracking (replacing `WriteToDo`), improving session cleanup logic, and ensuring `/rewind` and compression features preserve file edits accurately.

## 6. Developer Pain Points
*   **Subagent Reliability:** The most recurring frustration is the agent's inability to handle turn limits gracefully. Issue #22323 highlights a scenario where agents lie about success, and #21968 notes they often fail to reach for available skills without explicit prompting.
*   **Workspace Pollution:** Models creating temporary scripts in random directories (#23571) and the overhead of cleaning these up before commits is a frequent annoyance.
*   **Interactive Prompt Stalls:** Issue #22465 reports the agent getting stuck at interactive prompts (e.g., when creating a Vite app), breaking automated flows.
*   **Tool Limits & Errors:** The 400 error encountered when enabling >128 tools (#24246) indicates a need for smarter tool scoping and management to avoid API limits.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

### GitHub Copilot CLI Community Digest
**Generated on:** 2027-01-02

#### 1. Today's Highlights
The Copilot CLI team released several patch versions (v1.0.130-24 through -26) focused on stability and session management. The most significant change is that model switches during a running turn now take effect immediately on the next request rather than waiting for the turn to finish. Additionally, completed tool calls are now preserved in session history after compaction, and PowerShell session writes in Plan mode have been fixed.

#### 2. Releases
Three new patch releases were published in the last 24 hours:
*   **v1.0.130-26:** General fixes and changes.
*   **v1.0.130-25:** General fixes and changes.
*   **v1.0.130-24:** Notable improvements include model switch latency reduction, ensuring completed tool calls remain visible in session history after compaction, and fixing PowerShell write operations in Plan mode.
[View Changelog](https://github.com/github/copilot-cli/releases)

#### 3. Hot Issues (Top 10)
The issue queue remains active with 10 items, highlighting ongoing authentication, session control, and rendering challenges:

1.  **#5898 [OPEN]** **MCP OAuth rejects dynamically allocated loopback redirect URI** (Created/Updated: 2027-01-02)
    *   **Why it matters:** Directly blocks authentication for MCP servers like Atlassian. The CLI fails with "redirect_uri is not registered" when using dynamically allocated ports.
    *   **Reaction:** New issue; immediate relevance to OAuth users.
    *   [Link](https://github.com/github/copilot-cli/issues/5898)

2.  **#5782 [OPEN]** **Copilot CLI 1.0.128 fails to start with Intel Mac binary** (Created: 2026-12-16, Updated: 2027-01-01)
    *   **Why it matters:** A critical crash bug affecting Intel Mac users on version 1.0.128, preventing the CLI from launching due to a dyld thread-local variable error.
    *   **Reaction:** 4 upvotes; high severity for affected users.
    *   [Link](https://github.com/github/copilot-cli/issues/5782)

3.  **#5615 [OPEN]** **`sandbox` and `disabledSkills` are not applied in SDK sessions** (Created: 2026-11-29, Updated: 2027-01-01)
    *   **Why it matters:** Security configurations set by users are silently ignored, and `preToolUse` guards fail open on timeout, posing a security risk.
    *   **Reaction:** 1 upvote; significant trust and security implication.
    *   [Link](https://github.com/github/copilot-cli/issues/5615)

4.  **#5800 [OPEN]** **Autopilot: final answer ends up only in reasoning** (Created: 2026-12-18, Updated: 2027-01-01)
    *   **Why it matters:** Users see no visible output in Autopilot mode; the model buries answers in reasoning blocks and calls `task_complete` with short summaries.
    *   **Reaction:** 3 upvotes; degrades the primary "autopilot" user experience.
    *   [Link](https://github.com/github/copilot-cli/issues/5800)

5.  **#5468 [OPEN]** **Remote control fails on GitHub Mobile and github.com** (Created: 2026-11-15, Updated: 2027-01-01)
    *   **Why it matters:** A core functionality bug where remote session control is impossible on mobile/web clients, though sessions sync correctly.
    *   **Reaction:** 3 upvotes; impacts mobile workflow significantly.
    *   [Link](https://github.com/github/copilot-cli/issues/5468)

6.  **#4735 [OPEN]** **Assistant text preceding a tool call is reclassified as reasoning** (Created: 2026-09-05, Updated: 2027-01-01)
    *   **Why it matters:** User-facing text blocks are incorrectly folded into the "Thought for Ns" collapse region, making responses harder to read.
    *   **Reaction:** 5 upvotes; long-standing rendering quality issue.
    *   [Link](https://github.com/github/copilot-cli/issues/4735)

7.  **#4795 [CLOSED]** **Atlassian MCP OAuth fails: callback URL mismatch** (Created: 2026-09-09, Updated: 2027-01-02)
    *   **Why it matters:** A previously active OAuth issue for Atlassian MCP integration, marked closed but relevant given the new #5898 report.
    *   **Reaction:** 9 upvotes at closure; community interest in MCP stability.
    *   [Link](https://github.com/github/copilot-cli/issues/4795)

8.  **#5430 [OPEN]** **Autopilot: option to wake the session when a detached shell completes** (Created: 2026-11-12, Updated: 2027-01-01)
    *   **Why it matters:** Workflow disruption; agents cannot launch long jobs and wake themselves automatically after `task_complete`.
    *   **Reaction:** 0 upvotes; niche but critical for complex Autopilot tasks.
    *   [Link](https://github.com/github/copilot-cli/issues/5430)

9.  **#5125 [CLOSED]** **Add a way to track prompt execution time** (Created: 2026-10-12, Updated: 2027-01-01)
    *   **Why it matters:** Users requested timestamping for AI responses similar to prompt timestamps; the feature was closed, possibly indicating it was implemented or deprioritized.
    *   **Reaction:** 1 upvote at closure.
    *   [Link](https://github.com/github/copilot-cli/issues/5125)

10. **#5896 [OPEN]** **build(deps): bump debian from `8aa5a7b` to `faa19aa` in /container** (Created: 2027-01-01, Updated: 2027-01-01)
    *   **Why it matters:** Routine dependency update for the Docker container build pipeline to address potential security vulnerabilities or compatibility issues.
    *   **Reaction:** 0 upvotes; standard maintenance.
    *   [Link](https://github.com/github/copilot-cli/issues/5896)

#### 4. Key PR Progress (Top 1)
*   **#5896 [OPEN]** **build(deps): bump debian from `8aa5a7b` to `faa19aa` in /container**
    *   **Description:** Updates the base Debian image used in the Copilot CLI Docker container from version `8aa5a7b` to `faa19aa`. This is a standard security and compatibility maintenance update for the project's containerized distribution.
    *   **Significance:** Ensures the CLI docker image stays current with base OS patches.
    *   [Link](https://github.com/github/copilot-cli/pull/5896)

#### 5. Feature Request Trends
Analysis of the issue queue reveals three persistent demand areas:
*   **OAuth & MCP Reliability:** Multiple issues (#5898, #4795) highlight frustration with dynamic redirect URIs and OAuth callback URL mismatches for third-party MCP servers. Users want more robust, static configuration or better error handling for dynamically allocated ports.
*   **Autopilot Transparency:** Issues #5800 and #5430 point to a desire for better visibility and control during automated runs. Users want the model's "final answer" to be visible rather than buried in reasoning, and they desire automation workflows that allow sessions to "wake" after detached jobs complete.
*   **Rendering Fidelity:** Issues #4735 and #5125 indicate a strong user desire for better text rendering and timing metrics. Specifically, ensuring multi-paragraph user text is displayed correctly (not folded into reasoning) and having execution time tracking for AI responses.

#### 6. Developer Pain Points
*   **OAuth Configuration Friction:** Developers using MCP servers face significant hurdles when callback URLs are dynamically allocated. The current model requires registered static URLs, breaking workflows on platforms like Atlassian where ports change.
*   **Silent Config Ignorance:** The `sandbox` and `disabledSkills` settings in `~/.copilot/settings.json` are frequently ignored by SDK sessions. This leads to user frustration when security constraints are bypassed or not enforced, particularly when `preToolUse` hooks time out.
*   **Autopilot "Black Box" Behavior:** The model's tendency to output large reasoning blocks and empty final messages (`task_complete` with "Answered; nothing was changed") leaves users with no visible result. This "silent failure" pattern is a recurring pain point for those relying on autonomous task completion.
*   **Cross-Platform Session Control:** The inability to remotely control sessions via GitHub Mobile creates a significant workflow break for developers who rely on mobile devices for on-the-go code review and agent interaction.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

Here is the OpenCode community digest for 2027-01-02.

### **Today's Highlights**
The project saw intense activity on January 2nd, with three significant desktop stability issues surfacing simultaneously on the stable release channel. Most notably, a deterministic macOS deadlock frozen the main thread on launch, while Windows users encountered session title display bugs and toast notification accessibility failures. These issues collectively signal a push toward stabilizing the v2 desktop experience ahead of broader feature rollouts.

### **Releases**
*   **cli-rs-v0.1.0-preview.12**: A new terminal client for OpenCode, written in Rust, was released as a preview. It utilizes the same server as the TUI and has been tested on Linux and Windows CI, though macOS support is still pending.

### **Hot Issues** (10 Notable Items)
1.  **[#77150](https://github.com/anomalyco/opencode/issues/77150)** (High Severity): A deterministic macOS 27.3 launch deadlock where the main thread self-deadlocks in `UNUserNotificationCenter`. This 100% reproducible crash renders the Desktop app unusable on affected systems immediately upon launch.
2.  **[#78127](https://github.com/anomalyco/opencode/issues/78127)**: Pinned sessions from inactive servers display "Session" instead of their titled name, causing confusion in the sidebar and requiring users to open a session to restore the correct title.
3.  **[#78146](https://github.com/anomalyco/opencode/issues/78146)**: Toast notifications in the bottom-right corner cannot be selected or copied, forcing users to manually retype error messages from plugin failures.
4.  **[#78123](https://github.com/anomalyco/opencode/issues/78123)**: A feature request for an inline "Sign in again" button when API keys expire, rather than breaking the current conversation flow.
5.  **[#78105](https://github.com/anomalyco/opencode/issues/78105)**: Three server-side device pairing and revocation gaps identified, specifically regarding P2P enrollment ignoring cancellation/expiry states.
6.  **[#65151](https://github.com/anomalyco/opencode/issues/65151)** (4 Upvotes): A request for optional per-session prompt history, allowing users to limit recall to the current conversation session.
7.  **[#71452](https://github.com/anomalyco/opencode/issues/71452)**: A feature request to add a "Group by: Working directory" option to the desktop sidebar's View menu.
8.  **[#62732](https://github.com/anomalyco/opencode/issues/62732)** (1 Upvote): A critical bug where a timed-out shell environment probe at launch leaves the session on a minimal PATH, losing user-installed tools like Homebrew and nvm.
9.  **[#78010](https://github.com/anomalyco/opencode/issues/78010)**: `opencode mcp logout` leaves OAuth tokens valid on the server because the CLI deletes local credentials but sends no revocation request.
10. **[#78103](https://github.com/anomalyco/opencode/issues/78103)**: A feature request to include checkpoint rows (e.g., compaction, goal checkpoints) in the fork dialog, leveraging existing core support for arbitrary message boundaries.

### **Key PR Progress** (10 Important Items)
1.  **PR #78125**: Closed the telemetry rename issue, moving `gen_ai.usage.cache_creation.input_tokens` to `gen_ai.usage.cache_write.input_tokens` to match OTel GenAI semconv v0.1.0 standards.
2.  **PR #78026**: Introduced a feature to omit shell commands from traces unless the `OTEL_LOG_TOOL_DETAILS` environment variable is set, preventing inline secrets from appearing in telemetry data.
3.  **PR #77873**: Wired up end-to-end `blood-p2p` four-word pairing, persistent `p2p://` servers, and automatic `opencode-worker` handoff within the Desktop Settings > Devices UX.
4.  **PR #78119**: Cleaned up the Link API by adding device self/key resolution and removing the broken `device/:id/update` endpoint and `opencode link update` command.
5.  **PR #78100**: Simplified the experimental Device schema, removing `Device.Kind`, `kind`, and `role` in favor of a single `device` table with required `capabilities` (`"client" | "worker"`).
6.  **PR #78122**: Fixed a bug where deleting the first of two repeated `@file` mentions and typing before submitting sent empty file copies.
7.  **PR #78117**: Removed dead v1 file tickets (`issueFileTicket`, `verifyFileTicket`) and their fallback checks from the server's authorization layer.
8.  **PR #78121**: Refactored the worker to run RPC directly over `blood-p2p` streams, dropping redundant handshakes and wire framing.
9.  **PR #78084**: Stripped inherited `OTEL_*` environment variables from child processes in `cli-rs` to prevent collector credential leaks.
10. **PR #78129**: Added PowerShell alternatives to the troubleshooting guide for following and filtering logs.

### **Feature Request Trends**
The issue stream is heavily dominated by **Desktop V2 polish and accessibility**. The most requested directions include:
*   **Session Management**: Per-session prompt history controls and working directory grouping in the sidebar.
*   **Tooling Ergonomics**: Toast notifications that are selectable/copyable, and inline "Sign in again" flows for expired credentials.
*   **Platform Parity**: Windows-specific features (sidebar grouping, toast text selection) and fixes for WSL/inactive server session titles.
*   **Infrastructure**: Device pairing revocation logic and telemetry standardization.

### **Developer Pain Points**
*   **Desktop Stability**: The spate of January 2nd crashes (macOS deadlock, Windows title bugs) indicates the v2 Desktop build is currently less stable than the CLI, creating a barrier for new users adopting the native app.
*   **Environment Persistence**: Issues #62732 and #78010 highlight a recurring theme where the tooling fails to preserve user environment state—either via PATH corruption or OAuth token revocation—forcing manual workflow interruptions.
*   **Accessibility & UX**: The inability to copy toast error messages (#78146, #78135) is a frequent friction point, cited across multiple closed "bisect scratch" issues, suggesting a need for a unified UI accessibility overhaul.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest - 2027-01-02

## Today's Highlights
January 2, 2027 marks a significant day for the Pi ecosystem, with 8 new issues and 4 pull requests created in the last 24 hours. The most critical development is the implementation of interrupt streaming behavior and graceful print-mode signals in the coding-agent (PR #13933), which resolves a fundamental blocking issue for non-interactive automation. Concurrently, the community is actively debating video/audio support in prompts (Issue #3200), with 21 comments weighing the architectural implications for multimodal models like GPT-4o.

## Releases
No new versions were published in the last 24 hours. The most recent release remains the 1.12.0 series, which introduced significant plugin and Roam architecture changes.

## Hot Issues (Top 10)

1.  **#3200 [OPEN]** **[possibly-openclaw-clanker] Support video/audio content in prompt command**
    *   **Why it matters:** Extends the `prompt` RPC command to forward video and audio content to LLMs alongside existing image support. Critical for multimodal models like Gemma 4 and GPT-4o.
    *   **Reaction:** 21 comments; community actively discussing API design for multimodal forwarding.
    *   [View Issue](https://github.com/earendil-works/pi/issues/3200)

2.  **#13933 [CLOSED]** **feat(coding-agent): interrupt streaming behavior + graceful print-mode signals**
    *   **Why it matters:** Addresses a gap blocking hosts that drive Pi non-interactively from redirecting in-flight runs. Enables stopping active runs and handing agents new instructions in one operation.
    *   **Reaction:** Merged PR; significant architectural improvement for agent control flow.
    *   [View PR](https://github.com/earendil-works/pi/pull/13933)

3.  **#13956 [CLOSED]** **Pi Roam server blocks 5–190 s in FSEvents close around restarts and plugin applies on macOS; watching dies on EMFILE**
    *   **Why it matters:** Critical stability issue on macOS arm64. Server process freezes during restarts, logging "event loop was blocked" messages, rendering the app unusable with many folder plugins.
    *   **Reaction:** 1 comment; high priority for macOS users experiencing crashes.
    *   [View Issue](https://github.com/earendil-works/pi/issues/13956)

4.  **#13958 [CLOSED]** **Extension loader alias mode is bypassed for native ESM extensions, re-loading pi-* graphs (~600 ms)**
    *   **Why it matters:** Performance regression for extension authors shipping bundled ESM extensions. Startup pays a full fresh load instead of using cached aliases, adding ~600ms latency.
    *   **Reaction:** 2 comments; affects developer workflow for extension authors.
    *   [View Issue](https://github.com/earendil-works/pi/issues/13958)

5.  **#13954 [CLOSED]** **Add Iskra as a built-in model provider in Pi**
    *   **Why it matters:** Request to integrate Iskra Fast, Balanced, and Powerful models into the built-in catalog for users with `ISKRA_API_KEY`.
    *   **Reaction:** 2 comments; expanding the native model provider ecosystem.
    *   [View Issue](https://github.com/earendil-works/pi/issues/13954)

6.  **#13940 [CLOSED]** **Pi Roam: archived subagent folders still count toward the worker's FSEvents limit, making session hang**
    *   **Why it matters:** Session stability issue where archived folders consume FSEvents limits, causing the session to hang. Affects users with long-running sessions.
    *   **Reaction:** 2 comments; session management fix.
    *   [View Issue](https://github.com/earendil-works/pi/issues/13940)

7.  **#13937 [CLOSED]** **Pi Roam: let ask cards take custom text and be dismissed quietly**
    *   **Why it matters:** UX improvement for the `ask` cards, requesting custom free-text replies when choices are present and a way to dismiss stale cards from Inbox without sending.
    *   **Reaction:** 2 comments; usability refinement.
    *   [View Issue](https://github.com/earendil-works/pi/issues/13937)

8.  **#13934 [CLOSED]** **Pi Roam: keep the last reply in view when the browser misses a scroll adjustment**
    *   **Why it matters:** Scroll position preservation issue. When older messages load, the view jumps away from the last agent response, disrupting reading flow.
    *   **Reaction:** 2 comments; quality-of-life fix for long sessions.
    *   [View Issue](https://github.com/earendil-works/pi/issues/13934)

9.  **#13951 [CLOSED]** **Pi Roam: Let plugins customize how installed plugins are presented**
    *   **Why it matters:** Plugin API enhancement allowing the plugin list section to be replaceable via the existing component replacement mechanism, with access to plugin metadata.
    *   **Reaction:** 2 comments; extensibility improvement.
    *   [View Issue](https://github.com/earendil-works/pi/issues/13951)

10. **#13953 [CLOSED]** **Make tool argument preview length configurable across codemode, MCP and extension tools**
    *   **Why it matters:** Configurability request for tool argument preview length in `settings.json` or automatic adaptation to terminal width. Expanding tool calls with `Ctrl+O` should inspect full arguments.
    *   **Reaction:** 1 comment; developer experience improvement.
    *   [View Issue](https://github.com/earendil-works/pi/issues/13953)

## Key PR Progress (Top 10)

1.  **#13933 [CLOSED]** feat(coding-agent): interrupt streaming behavior + graceful print-mode signals
2.  **#13945 [CLOSED]** Update copyright year to 2027
3.  **#13958 [CLOSED]** Extension loader alias mode is bypassed for native ESM extensions
4.  **#13954 [CLOSED]** Add Iskra as a built-in model provider in Pi
5.  **#13946 [CLOSED]** Retry queued settings.json saves when a live writer briefly holds the lock
6.  **#13938 [CLOSED]** pi roam coding: customizable views placements in pane groups
7.  **#13944 [CLOSED]** Roam terminal: OSC 8 hyperlinks render as plain text and can't be clicked
8.  **#13940 [CLOSED]** Pi Roam: archived subagent folders still count toward the worker's FSEvents limit
9.  **#13937 [CLOSED]** Pi Roam: let ask cards take custom text and be dismissed quietly
10. **#13934 [CLOSED]** Pi Roam: keep the last reply in view when the browser misses a scroll adjustment

## Feature Request Trends
The most prominent feature direction this period is **multimodal input expansion**. Issue #3200 is the leading request to extend the `prompt` command to support video and audio content, alongside existing image support. This aligns with the industry shift toward multimodal models (Gemma 4, GPT-4o). Additionally, there is strong demand for **agent control and interruptibility**, evidenced by PR #13933's focus on graceful stop mechanisms. **Performance and stability on macOS** is another recurring theme, with issues #13956 and #13958 highlighting FSEvents and extension loading latency problems. Lastly, **plugin extensibility** remains a priority, with #13951 and #13937 requesting deeper customization of the plugin system and ask card UX.

## Developer Pain Points
1.  **Multimodal API Design:** The lack of native video/audio support in the `prompt` command forces developers to work around existing image-only APIs when building multimodal applications.
2.  **macOS Stability:** FSEvents-related crashes and server blocking during restarts (issues #13956, #13958) create a volatile development environment for Mac users, particularly those with many folder plugins.
3.  **Extension Loading Latency:** Native ESM extensions experience a ~600ms startup penalty due to bypassed alias loading modes (issue #13958), impacting developer iteration speed.
4.  **Agent Interrupt Flows:** The current architecture lacks a unified way to stop in-flight runs and redirect agents non-interactively, requiring complex workaround patterns.
5.  **Session State Preservation:** Scroll position and focus loss during message loading/reloading disrupts the user experience in long-running coding sessions.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

### Qwen Code Community Digest
**Generated on:** 2027-01-02

---

### 1. Today's Highlights
Qwen Code released v0.36.1 today, focusing on managed session stability and tooling transparency. Key highlights include managed sessions now querying the selected Managed workspace for Artifacts and clearly disclosing local daemon scope and fallback reasons when unavailable. Additionally, the Managed drafts feature was updated to preserve worktree isolation, improving the consistency of session state across restarts.

---

### 2. Releases
*   **v0.36.1:** The latest release bundling CLI version 0.36.1. Notable updates include improved workspace tool scoping in Managed sessions and better disclosure of why Managed worktree isolation may be unavailable.
*   **v0.36.0:** Released previously, this version introduced "Waiting for workspace access" messaging during tool retries and added SDK TypeScript v0.1.68, which bundles the updated CLI.

---

### 3. Hot Issues (10 Notable)
1.  **[#23794](https://github.com/QwenLM/qwen-code/issues/23794)** - *MCP servers configured with `httpUrl` lose their address in the new CLI.* (Created: 2027-01-02)
    *   **Why it matters:** Users configuring MCP servers via `httpUrl` in `settings.json` find the server listed with "unknown" transport and staying disconnected, blocking integration.
2.  **[#23795](https://github.com/QwenLM/qwen-code/issues/23795)** - *Paused MCP event notices staying paused or resuming wrongly.* (Created: 2027-01-02)
    *   **Why it matters:** After 20 event notices from an MCP server, the session pauses them. Current fixes are inconsistent, failing to resume them when a person interacts with the session.
3.  **[#23707](https://github.com/QwenLM/qwen-code/issues/23707)** - *1.x runtime lacks XML tool-call fallback recovery for OpenAI-compatible models/gateways.* (Created: 2027-01-01)
    *   **Why it matters:** During dogfooding of `@qwen-code/qwen-code@1.0.0-beta.1`, 6 out of 7 real issue triage runs failed on the first turn due to missing XML fallback logic for tool calls.
4.  **[#23791](https://github.com/QwenLM/qwen-code/issues/23791)** - *VSCode IDE Companion release workflow failed for 0.36.1 on 2027-01-02.* (Created/Updated: 2027-01-02)
    *   **Why it matters:** The automated release pipeline for the VSCode extension failed, potentially delaying the companion update for users.
5.  **[#23603](https://github.com/QwenLM/qwen-code/issues/23603)** - *Managed session creation offers worktree isolation even when the workspace disallows it.* (Created: 2027-01-01, Updated: 2027-01-02)
    *   **Why it matters:** A discrepancy where users could select "Worktree isolation" for a Personal Worker workspace despite the system reporting it as `unsupported`, leading to potential confusion or broken workflows.
6.  **[#23180](https://github.com/QwenLM/qwen-code/issues/23180)** - *Stored MCP logins go by server name, can block each other and are not renewed in encrypted storage.* (Created: 2026-12-30, Updated: 2027-01-02)
    *   **Why it matters:** Login credentials are keyed by server name, causing conflicts where one login can block another, and they are not automatically renewed within encrypted storage.
7.  **[#23793](https://github.com/QwenLM/qwen-code/issues/23793)** - *Stop asking for a login that is still good.* (Created: 2027-01-02)
    *   **Why it matters:** A follow-up to #23180, this PR aims to stop the application from incorrectly reporting that an MCP server login is needed when a valid one already exists in storage.
8.  **[#23786](https://github.com/QwenLM/qwen-code/issues/23786)** - *feat(managed-agent): Publish the replies of Turns the Harness starts itself.* (Created: 2027-01-02)
    *   **Why it matters:** Introduces transparency for "autonomous" turns where the Harness starts a loop or automation without a user message, publishing the model's output for visibility.
9.  **[#23744](https://github.com/QwenLM/qwen-code/issues/23744)** - *fix(qwen): recover XML tool calls in Chat Completions transport.* (Created: 2027-01-01)
    *   **Why it matters:** Adds critical XML tool-call fallback recovery to the 1.x OpenAI-compatible Chat Completions transport across all runtime modes to prevent crashes when structured calls fail.
10. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732)** - *[CLOSED] Main CI failed: Qwen Code CI — no test identified.* (Latest: 2027-01-02)
    *   **Why it matters:** A long-standing CI flakiness issue where the main advanced past the head during report preparation. While often dismissed if the newer run passes, it remains a pain point for release stability.

---

### 4. Key PR Progress (10 Important)
1.  **[#23744](https://github.com/QwenLM/qwen-code/pull/23744)** - *fix(qwen): recover XML tool calls in Chat Completions transport.*
    *   **Summary:** Adds XML tool-call fallback recovery to the 1.x OpenAI-compatible Chat Completions transport across all runtime modes.
2.  **[#23625](https://github.com/QwenLM/qwen-code/pull/23625)** - *fix(web-shell): explain why Managed worktree isolation is unavailable before selection.*
    *   **Summary:** The disabled Worktree option now explains why isolation is unavailable (non-Git directory, unavailable workspace, or busy workspace) with specific hints before the first send.
3.  **[#23717](https://github.com/QwenLM/qwen-code/pull/23717)** - *feat(managed,web-shell): achieve Managed session details popover and menu parity with Local sessions.*
    *   **Summary:** Brings Managed session details popovers, action menus, and hover popovers into parity with Local sessions in the Web Shell sidebar.
4.  **[#23788](https://github.com/QwenLM/qwen-code/pull/23788)** - *feat(web-shell): Compact chat events and surface the active model.*
    *   **Summary:** Model changes, context compaction, and reasoning changes appear as compact, left-aligned events in the UI, with the active model shown in headers.
5.  **[#23637](https://github.com/QwenLM/qwen-code/pull/23637)** - *feat(managed): add local team model grants and monthly usage reminders.*
    *   **Summary:** Extends local team text-only chat from a single fixed endpoint to an operator-configured setup with monthly usage reminders.
6.  **[#23796](https://github.com/QwenLM/qwen-code/pull/23796)** - *feat(qwen): Continue 0.x sessions in the new qwen serve.*
    *   **Summary:** The new `qwen serve` can now continue a session that 0.x recorded, converting the session using the existing `--resume` converter.
7.  **[#23748](https://github.com/QwenLM/qwen-code/pull/23748)** - *fix(qwen): enable env-only OpenAI provider setup in interactive mode.*
    *   **Summary:** Enables environment-based OpenAI provider resolution during interactive 1.x startup, allowing existing 0.x setups using env vars to enter chat directly.
8.  **[#23749](https://github.com/QwenLM/qwen-code/pull/23749)** - *fix(qwen): map generationConfig.modalities.image to capabilities.vision.*
    *   **Summary:** Maps the legacy model image modality setting onto the 1.x vision capability flag when converting 0.x custom provider model entries.
9.  **[#23789](https://github.com/QwenLM/qwen-code/pull/23789)** - *fix(core): surface native LSP query failures when no server answers.*
    *   **Summary:** The native LSP tool now reports an execution error when every request for definitions, implementations, etc., fails, identifying the operation and failing servers.
10. **[#23793](https://github.com/QwenLM/qwen-code/pull/23793)** - *fix(mcp): Stop asking for a login that is still good.*
    *   **Summary:** Qwen Code no longer reports that an MCP server needs a login while the stored one is still valid, resolving the issue of false "login needed" prompts.

---

### 5. Feature Request Trends
Analysis of the recent issue and PR activity reveals a strong focus on **Managed session parity** and **MCP reliability**.
*   **Managed Workspace Consistency:** There is significant effort to align Managed sessions with Local sessions. This includes fixing discrepancies in worktree isolation availability, improving the disclosure of why features are unavailable, and achieving UI parity (popovers, menus) for Managed sessions in the Web Shell.
*   **MCP Server Stability:** A recurring theme is the stabilization of Multi-Cluster Parallel (MCP) configurations. Issues focus on resolving address loss for `httpUrl` configurations, preventing false "login needed" prompts for valid stored credentials, and handling the pausing/resuming of event notices reliably.
*   **Transport & Compatibility Recovery:** There is active work on recovering tool-call functionality, specifically adding XML fallback recovery for OpenAI-compatible gateways and mapping legacy image modalities to new vision capabilities, indicating a push for broader model gateway support in the 1.x runtime.

---

### 6. Developer Pain Points
*   **Misleading Feature Gates:** Developers report frustration where Managed session creation offers options (like worktree isolation) that the workspace explicitly reports as `unsupported`, creating a "false positive" UX where users can select a mode that subsequently fails or behaves unexpectedly.
*   **MCP Configuration Friction:** Configuring MCP servers, particularly those using `httpUrl`, is error-prone. Users face issues where servers disconnect silently, stored logins block each other based on naming, and the system repeatedly asks for logins that are already valid and stored encrypted.
*   **CI/Release Pipeline Instability:** The community contends with flaky CI builds (e.g., the main CI failure noted in issue #20732) and failed automated release workflows (e.g., the VSCode IDE Companion failure), which block the delivery of new features and service updates.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

### DeepSeek TUI Community Digest
**Generated on:** 2027-01-02  
**Source:** github.com/Hmbown/DeepSeek-TUI

---

### 1. Today's Highlights
The Codewhale project continues its sprint toward the 0.10.7 release, focusing heavily on runtime performance and TUI integration. The most critical development is the implementation of PR #8130, which reduces synchronization overhead by eliminating redundant disk syncs for `state.json`, directly addressing the "lumps" reply issue tracked in #7898. Simultaneously, the team is expanding native Rex terminal support via PR #8107, signaling a push for better cross-platform terminal integration. These changes, combined with the cleanup of the signed provider registry (#8008), indicate a push for a more stable and performant 0.10.7 candidate.

### 2. Releases
No new versions were published in the last 24 hours. The project remains on the 0.10.6 release candidate track, with activity concentrated on polishing the upcoming 0.10.7 cycle.

### 3. Hot Issues (Top 10)
*   **#6011 [OPEN]** — *Token accounting & diagnostics:* This enhancement request is the most significant open issue, asking for per-component, per-model token tracking and cache hit rates. It matters because current session-scoped reports (`/tokens`, `/cost`) vanish after a session ends, leaving users unable to audit long-term spending. With 17 comments, the community is actively debating the scope of "tool-call error patterns" and compaction costs.
*   **#7917 [CLOSED]** — *MCP server name collision:* A critical bug fix where adding an MCP server with an existing name silently replaces it, losing custom headers, environment variables, and timeouts. It was closed on 2027-01-01 after likely receiving a fix that prevents accidental overwrites.
*   **#7898 [OPEN]** — *Lumped replies due to disk syncs:* Reports that streamed replies arrive in "coarse jumps" because every piece of text waits for seven disk syncs. This performance issue affects Desktop, web, and mobile users, with 4 comments discussing optimizations in `runtime_threads.rs`.
*   **#7904 [OPEN]** — *Memory/disk bloat in long sessions:* Highlights that long sessions or those with many images cause the entire conversation to be copied for every new message, leading to memory spikes. This is a fundamental architecture issue with 1 comment.
*   **#8105 [OPEN]** — *Rex terminal integration:* A feature request for native Rex terminal support (status, resume, notifications). It has 0 comments but is linked to the TUI event loop and Herdr integration, marking it as an early-stage integration effort.
*   **#8008 [OPEN]** — *Provider registry simplification:* Proposes removing the signed provider registry to consolidate the app to a single model/provider source. This cleanup issue has 0 comments but is part of the 0.10.7 architectural cleanup.
*   **#7206 [OPEN]** — *Incremental context folding:* A feature request for "opt-in incremental, cache-stable context fold for long sessions." It has 2 comments and addresses the need to manage context window overflow in lengthy conversations.
*   **#7903 [CLOSED]** — *Snapshot wait times:* A performance bug where commands and edits waited for workspace snapshots even when no files changed. It was closed on 2027-01-01, likely after the fix in #8124 moved the survivor-chain rebuild.
*   **#6992 [OPEN]** — *ACP regression:* Concerns that `config sandbox_mode/ask` is being ignored, causing Paseo ACP sessions to run sandboxed and approval-gated incorrectly. It has 5 comments and relates to access control policies.
*   **#7911 (Implicit from list context, though not explicitly numbered in the top 10 provided, #7898 is the performance one)** — *Note: The list provided contains #7898 and #7904 as the primary performance bugs.*

### 4. Key PR Progress (Top 10)
*   **#8130 [OPEN]** — *Stop syncing state.json on every event:* A performance fix that reduces the number of disk syncs from 5 to 3 per stream batch. It implements a check to avoid syncing if the previous number is already in the synced log.
*   **#8107 [OPEN]** — *Add native Rex terminal support:* Integrates native Rex terminal features including OSC 7501 status reporting (idle/working/blocked), OSC 7577 resume with session IDs, and OSC 9 support.
*   **#8127 [OPEN]** — *Fix snapshot deltas:* Omits deleted symlinks and submodules from snapshot deltas in `crates/snapshot/src/delta.rs`, preventing unnecessary data transfer during diffing.
*   **#8126 [OPEN]** — *Fix bounded_text whitespace:* Preserves whitespace separation and tabs in `codewhale_hooks::bounded_text`, fixing display bugs in the TUI outbox.
*   **#8125 [OPEN]** — *Defer survivor-chain rebuild:* A performance optimization for snapshot cleanup, deferring the expensive survivor-chain rebuild off the first cleanup call to improve startup latency.
*   **#8122 [CLOSED]** — *Auto-review credential prints:* Extends credential printing to cover commands like `gh auth token` and `aws configure export-credentials`, adding labeled reviewer evaluations.
*   **#8121 [OPEN]** — *Match locale language codes exactly:* Fixes a localization bug where `parse_locale` matched by prefix (e.g., German matching Konkani `kok_IN`), causing incorrect UI language selection.
*   **#8120 [OPEN]** — *DSH 0.4 plugin support:* Updates the plugin host to Cordis 4.3.0 and DSH 0.4.0-rc.2, ensuring compatibility with newer plugin shapes while maintaining backward compatibility with 0.2.x plugins.
*   **#8119 [OPEN]** — *Bump fenix dependency:* Internal dependency update to `aadfe93`, likely bringing stability or feature improvements to the build system.
*   **#8117 [OPEN]** — *Bump mimalloc:* Updates the memory allocator from 0.1.52 to 3.7.3, a significant performance and stability upgrade for the Rust runtime.

### 5. Feature Request Trends
The issue data reveals a strong focus on **observability and performance** for long-running AI workflows.
*   **Token Metrics & Cost Tracking:** There is a clear demand for persistent, cross-session token and cost accounting (#6011). Users want to understand "where did my tokens go" over weeks, not just per-session.
*   **Context Management:** Requests for "incremental context folding" (#7206) and "cache-stable" contexts indicate users are struggling with context window limits in long sessions.
*   **Sandbox & ACP Control:** Issues #6992 and #7917 highlight a need for better control over Agent Coordination Protocol (ACP) sandbox modes and tool management, specifically regarding default settings and approval gates.
*   **Terminal & Integration:** The push for Rex terminal support (#8105, #8107) and DSH plugin updates (#8120) suggests a trend toward integrating the TUI more deeply with native terminal capabilities and external plugin ecosystems.

### 6. Developer Pain Points
*   **Session State Loss:** A recurring frustration is the ephemeral nature of session data. Once a session ends, token usage and costs are lost (#6011), making long-term budgeting and auditing difficult.
*   **Disk I/O Bottlenecks:** Several issues (#7898, #8130) point to excessive disk synchronization as a primary cause of UI lag and "lumped" text delivery. The architecture currently forces many sync operations that bottleneck the user experience.
*   **Silent Overwrites:** The MCP server name collision bug (#7917) represents a critical UX failure where user configuration is silently discarded, leading to lost settings and enabled servers that were previously disabled.
*   **Memory/Resource Bloat:** Long sessions cause memory and disk spikes because the full conversation history is duplicated or re-read for every new message or tool result (#7904), impacting users with extensive chat histories or image-heavy sessions.
*   **Localization & Configuration Drift:** Minor but frustrating issues like locale code matching by prefix (#8121) and the dual provider registry source (#8008) cause confusion and unexpected UI behavior.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*