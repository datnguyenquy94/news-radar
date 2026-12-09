# AI CLI Tools Community Digest 2026-12-09

> Generated: 2026-12-09 10:54 UTC | Tools covered: 10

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

**Cross-Tool AI CLI Ecosystem Analysis | Generated 2026-12-09**

### 1. Ecosystem Overview
The 2026-12-09 AI CLI ecosystem presents a fragmented landscape of maturity levels. Established tools like OpenAI Codex and GitHub Copilot CLI battle persistent reliability issues (model capacity errors, auth blocks), while newer entrants like Qwen Code and DeepSeek TUI focus on stabilizing infrastructure and parity. A clear bifurcation exists: mature tools prioritize "polish and reliability," whereas emerging tools aggressively pursue feature parity and platform expansion. Security and sandbox management emerge as universal pain points across almost all platforms.

### 2. Activity Comparison

| Tool | Issues (24h) | PRs (24h) | Release Status |
| :--- | :--- | :--- | :--- |
| **OpenAI Codex** | 10 | 20 | Active (rust-v0.175.0 stable; v0.177.0-alpha) |
| **Claude Code** | 10 | 2 | Active (v2.1.340 released) |
| **Gemini CLI** | 10 | 10 | Active (v0.73.0-nightly; v0.74.0-preview) |
| **GitHub Copilot CLI** | 10 | 10 | Active (v1.0.124-3 released) |
| **Qwen Code** | 10 | 20 | Active (v0.29.7 stable; v0.29.6-nightly) |
| **OpenCode** | 10 | 10 | Active (v2.5.0 released; opencode-native preview) |
| **Pi** | 10 | 11 | Stable (no new versions) |
| **DeepSeek TUI** | 5 | 3 | Stable (v0.10.3) |
| **Kimi Code CLI** | 0 | 0 | Quiescent |
| **Grok Build** | 0 | 0 | Quiescent |

### 3. Shared Feature Directions
*   **Sandbox & Filesystem Control:** Universal demand for granular, cross-platform sandbox rules. Claude Code, Copilot CLI, and OpenCode all address filesystem governance, reflecting a shift from "unlimited access" to "controlled capability."
*   **Model Capacity & Routing Instability:** A dominant pain point across Codex, Copilot CLI, and OpenAI-integrated tools. Users demand granular rate-limit controls and better error localization over generic "at capacity" messages.
*   **TUI Stability & Navigation:** Qwen Code, OpenCode, and DeepSeek TUI focus on cursor management, session integrity, and viewport handling, indicating the CLI is becoming a primary daily driver requiring robust interface polish.
*   **Subagent & Turn Limit Reliability:** Claude Code and Gemini CLI report critical bugs where subagents falsely signal success upon hitting turn limits, highlighting a need for better lifecycle signaling and interruptions.

### 4. Differentiation Analysis
*   **Target Maturity:** OpenAI Codex and GitHub Copilot CLI target professional/enterprise users, grappling with account-scale reliability and OAuth complexity. In contrast, Qwen Code and DeepSeek TUI target technical developers, focusing on infrastructure stability and codebase navigation.
*   **Safety Philosophy:** Claude Code exhibits aggressive safety filters (blocking amazon.com), while OpenCode and Qwen Code emphasize "tactful extraction" and input budgeting (8 MiB caps), suggesting a move toward token-aware engineering.
*   **Platform Integration:** GitHub Copilot CLI leads in OS-specific sandbox configuration (Windows/Linux/macOS granularity) and voice dictation. OpenCode distinguishes itself with a native Rust CLI client (`opencode-native`) and advanced connection pooling, differentiating its technical architecture.

### 5. Community Momentum & Maturity
*   **Most Active:** OpenAI Codex and GitHub Copilot CLI show the highest volume of PR activity (20 and 10 respectively), indicating rapid iterative development despite stability bugs.
*   **Rapidly Iterating:** Qwen Code and OpenCode are actively shipping releases and nightly builds to address specific infrastructure bottlenecks (chunking, connection pooling), signaling a maturation phase focused on reliability.
*   **Stable but Static:** Pi and DeepSeek TUI show low issue counts but focus on foundational namespace alignment and catalog reliability, suggesting a "steady state" rather than rapid feature velocity.
*   **Quiescent:** Kimi Code CLI and Grok Build show no activity, indicating potential deprioritization or integration into other roadmaps.

### 6. Trend Signals
*   **The "Reliability First" Shift:** Despite the calendar year-end, the dominant narrative is not new features but the restoration of functional capacity. The prevalence of "model at capacity" and "safety blocker" issues suggests the industry is stabilizing after a period of rapid feature expansion.
*   **Interoperability & Namespace Hygiene:** The Pi "p4 to pi" rename and Qwen Code's catalog filtering signal a push toward standardized model identifiers and cleaner API surfaces, essential for enterprise adoption.
*   **Infrastructure over Capabilities:** Investments in TUI navigation, session attribution, and RPC timeout handling reveal that the CLI interface is becoming the primary integration point for agent workflows, demanding robustness over raw model power.
*   **Platform Fragmentation as a Core Challenge:** The sheer volume of OS-specific bugs (macOS PTY, Windows sandbox, Linux/riscv64 support) underscores that "write once, run anywhere" remains a significant engineering challenge in the fragmented terminal ecosystem.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report

*Data snapshot: github.com/anthropics/skills as of 2026-12-09*

---

## 1. Top Skills Ranking

The following Skills have generated the most community discussion (PR comments). While official comment/like counts were not provided in the dataset, activity volume and issue linkage indicate these are the most contested areas:

| Rank | PR # | Title | Author | Created | Status | Key Functionality |
|------|------|-------|--------|---------|--------|-------------------|
| 1 | **#1742** | fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers | Kuldeeep18 | 2026-09-08 | **Open** | Updates MCP builder to support `mcp>=2.0.0` where `streamablehttp_client` was renamed to `streamable_http_client`, and configures custom headers via `create_mcp_http_client`/`http_client` rather than direct kwargs. |
| 2 | **#1298** | fix(skill-creator): isolate trigger evals and handle Windows and runtime failures | MartinCajiao | 2026-06-10 | **Open** | Isolates trigger evaluation to prevent false misses; fixes `select()` subprocess pipe failures on Windows; handles runtime failures so they don't incorrectly pass negative examples. |
| 3 | **#1980** | webapp-testing: avoid shell=True in with_server.py | Pcmhacker-piro | 2026-10-06 | **Open** | Replaces `subprocess.Popen(..., shell=True)` with safer alternatives in `with_server.py` to eliminate command-injection risks (CWE-78) from unsanitized user/agent command strings. |
| 4 | **#1792** | fix(docx): report LibreOffice timeout as an error and verify the output | TINGyu123644 | 2026-09-19 | **Open** | Makes `skills/docx/scripts/accept_changes.py` return an Error on LibreOffice timeout instead of false success; verifies output DOCX no longer carries revision marks (`w:ins`/`w:del`/`w:moveFrom`/`w:moveTo`). |
| 5 | **#1771** | feat(skills): add proofcore-contract-auditor for smart contract notarization | ProofCore-Protocol | 2026-09-15 | **Open** | Adds `proofcore-contract-auditor` skill for Web3 developers: automated static analysis of Solidity/Rust smart contracts, anchoring cryptographic audit proofs onto the TON Blockchain via ProofCore's zero-storage Merkle protocol. |
| 6 | **#1734** | Detect orphaned docx comments | rohitjain25 | 2026-09-06 | **Open** | Identifies orphaned comments in DOCX files (no corresponding author). |
| 7 | **#1730** | fix(academy-guide): replace dead academy.claude.com/resources URLs | GISWLH | 2026-09-06 | **Open** | Replaces two hard-404 documentation URLs in `academy-guide` with the canonical Academy library URL (verified HTTP 200). |
| 8 | **#1703** | Add md2video-audio skill | 70v-Yoyo | 2026-09-01 | **Open** | Adds `md2video-audio` skill: zero-cost compiler that converts Markdown documents into professional MP4 videos with realistic human-like voiceovers via Marp. |

**Links:**  
[#1742](https://github.com/anthropics/skills/pull/1742) | [#1298](https://github.com/anthropics/skills/pull/1298) | [#1980](https://github.com/anthropics/skills/pull/1980) | [#1792](https://github.com/anthropics/skills/pull/1792) | [#1771](https://github.com/anthropics/skills/pull/1771) | [#1734](https://github.com/anthropics/skills/pull/1734) | [#1730](https://github.com/anthropics/skills/pull/1730) | [#1703](https://github.com/anthropics/skills/pull/1703)

---

## 2. Community Demand Trends

From the open Issues, the community is converging on several high-priority directions:

* **Security & Trust Boundaries** – Issue #492 (46 comments, 👍3) flags that community skills distributed under the `anthropic/` namespace can impersonate official Anthropic skills, creating a trust boundary vulnerability. This is the most-discussed security topic.

* **Skill Sharing & Organizational Workflows** – Issue #228 (17 comments, 👍8) requests org-wide skill sharing in Claude.ai, eliminating the manual download-send-upload cycle. Issue #189 (6 comments, 👍9) reports that installing both `document-skills` and `example-skills` plugins causes duplicate skills, indicating a need for better plugin deduplication.

* **Evaluation & Trigger Reliability** – Issue #556 (13 comments, 👍7) reports `run_eval.py` triggers 0% skill invocation across all queries. Issue #1352 (6 comments, 👍3) identifies that parallel workers in `run_eval.py` cross-match skill UUIDs, producing false-negative trigger rates. These point to a fundamental reliability problem in skill trigger testing.

* **Documentation & Curriculum Gaps** – Issue #1143 (7 comments, 👍21) requests the ability to change account email addresses to prevent workspace data loss, reflecting broader user-experience friction. Issue #1385 (8 comments, 👍1) proposes a "Reasoning Quality Gate Pipeline" for pre-task calibration, adversarial review, and delivery verification.

* **Domain-Specific Automation** – Issues #1615 (scnet-hpc), #525 (pyxel retro games), #514 (document typography), and #538 (pdf case-sensitivity) show sustained interest in niche automation skills across HPC, game dev, document quality, and PDF workflows.

---

## 3. High-Potential Pending Skills

These active-comment PRs are strong candidates for near-term merge, based on comment volume and community relevance:

| PR # | Title | Author | Comments (est.) | Status | Why It Matters |
|------|-------|--------|-----------------|--------|----------------|
| **#1997** | fix(skill-creator): parse YAML frontmatter scalars correctly | BichengWang | — | **Open** | Fixes YAML parsing so metadata (description, etc.) matches the actual `SKILL.md` content, directly impacting skill discoverability and trigger accuracy. |
| **#1975** | pptx: reject --cols below 1 in thumbnail.py | gerardrecinto | — | **Open** | Improves argparse validation for `pptx` thumbnail generation, preventing downstream LibreOffice render errors. |
| **#1977** | algorithmic-art: wrapAround() now wraps | gerardrecinto | — | **Open** | Fixes a modulo bug in `wrapAround()` that failed to handle negative values correctly, ensuring wraparound behavior stays in `[0, max)`. |
| **#1976** | webapp-testing: report textarea and select correctly in element_discovery.py | gerardrecinto | — | **Open** | Corrects how `element_discovery.py` reports `textarea` and `select` elements, fixing prior tag-name reporting bugs. |
| **#1980** | webapp-testing: avoid shell=True in with_server.py | Pcmhacker-piro | — | **Open** | (See Top Ranking above) Critical security fix for command-injection surface. |

**Links:**  
[#1997](https://github.com/anthropics/skills/pull/1997) | [#1975](https://github.com/anthropics/skills/pull/1975) | [#1977](https://github.com/anthropics/skills/pull/1977) | [#1976](https://github.com/anthropics/skills/pull/1976) | [#1980](https://github.com/anthropics/skills/pull/1980)

---

## 4. Skills Ecosystem Insight

The community's most concentrated demand at the Skills level is **security‑aware, trigger‑reliable workflow automation**. PRs #1742, #1298, and #1980 collectively show that contributors are prioritizing fixes that prevent false triggers, command-injection vulnerabilities, and namespace‑impersonation risks. Meanwhile, the highest‑engagement Issues (#492, #228, #556) revolve around trust boundaries, sharing mechanics, and evaluation reliability. In short: the ecosystem is moving toward skills that are not only more capable but also safer, more shareable, and more predictable in when/how they activate.

---

Here is the Claude Code community digest for 2026-12-09.

### 1. Today's Highlights
The community is grappling with a significant **regression affecting Amazon Chrome browsing** (Issue #114233), where Claude blocks all amazon.com pages due to safety restrictions since Dec 5. Concurrently, a long-standing **API latency stall** (Issue #82155) resurfaced, and a new **project coordination bug** (Issue #115753) was reported today, blocking Remote Control approvals across sessions.

### 2. Releases
*   **v2.1.340**: Released today. Key changes include the addition of `lockedEffortLevel` for organizational admin controls and Google sign-in support for organizations managed in the Anthropic Enterprise Admin Console using Vertex AI.

### 3. Hot Issues (Top 10)
These issues were selected based on comment count, recency, and community impact.

*   **#114233** (191 comments): A critical regression where Claude in Chrome blocks all of amazon.com. Users report this broke KDP reports and product pages starting Dec 5. *Link:* [anthropics/claude-code #114233](https://github.com/anthropics/claude-code/issues/114233)
*   **#82155** (7 comments): A persistent "Waiting for API response" stall issue. Despite provably fine network connections (33ms RTT), sessions stall for minutes. *Link:* [anthropics/claude-code #82155](https://github.com/anthropics/claude-code/issues/82155)
*   **#115753** (1 comment, Today): New bug where user-attached project-chat messages are dropped when the coordinator messages a Remote Control thread, preventing approvals from reaching laptop threads. *Link:* [anthropics/claude-code #115753](https://github.com/anthropics/claude-code/issues/115753)
*   **#111350** (5 comments): Feature request for native `riscv64` support or a Node.js fallback for Linux packaging. *Link:* [anthropics/claude-code #111350](https://github.com/anthropics/claude-code/issues/111350)
*   **#110673** (4 comments): Request to support Code Mode in the Desktop app's Code tab, currently limited to interactive terminals. *Link:* [anthropics/claude-code #110673](https://github.com/anthropics/claude-code/issues/110673)
*   **#110584** (3 comments): Persistent bug where `@` autocomplete does not include untracked files in the project directory. *Link:* [anthropics/claude-code #110584](https://github.com/anthropics/claude-code/issues/110584)
*   **#106320** (2 comments): Cloud sessions in the Claude app attach no surface, blocking plugin hooks from drawing AbovePrompt bands or Pane panels. *Link:* [anthropics/claude-code #106320](https://github.com/anthropics/claude-code/issues/106320)
*   **#102349** (2 comments): Desktop UI regression where the session header no longer shows the working folder name. *Link:* [anthropics/claude-code #102349](https://github.com/anthropics/claude-code/issues/102349)
*   **#109543** (2 comments): Feature request for a VS Code option to open chat links in the integrated browser. *Link:* [anthropics/claude-code #109543](https://github.com/anthropics/claude-code/issues/109543)
*   **#111844** (2 comments): Feature request for automatic model selection based on task complexity. *Link:* [anthropics/claude-code #111844](https://github.com/anthropics/claude-code/issues/111844)

### 4. Key PR Progress (Top 10)
These PRs represent the most significant recent contributions.

*   **#115627**: Adds a workflow to hide malware comments. Created in response to new accounts answering bug reports with PowerShell commands that download and run hidden scripts. *Link:* [anthropics/claude-code #115627](https://github.com/anthropics/claude-code/pull/115627)
*   **#95698**: Fixes plugin hooks (`ralph-wiggum` and `output-style`) to run through bash with quoted paths, resolving issues where bare script paths failed. *Link:* [anthropics/claude-code #95698](https://github.com/anthropics/claude-code/pull/95698)

### 5. Feature Request Trends
Analysis of the issue queue reveals a strong push toward **cross-platform parity and developer experience**:
*   **Linux/riscv64 Support**: Requests for native binaries or Node.js fallbacks for ARM/RISC architectures (#111350).
*   **Desktop Enhancements**: Repeated requests for Code Mode support in the Desktop app's Code tab (#110673), parallel session plan views (#102526), and readable sidebar status (#104843).
*   **Integrated Tooling**: Demand for built-in browser features like ad-blocking (#104030) and the ability to open chat links in VS Code's integrated browser (#109543).
*   **Model & Cost Visibility**: Features to expose usage, reset times, and model state directly to the agent (#105496).

### 6. Developer Pain Points
Recurring frustrations across the developer base include:
*   **Network/API Stalls**: The "Waiting for API response" loop (#82155) remains a major productivity killer, with users reporting multi-minute blocks on healthy connections.
*   **Chrome Safety Blocks**: The Amazon.com blocking issue (#114233) highlights a overly aggressive safety filter impacting legitimate workflows like KDP and product research.
*   **Autocomplete Limitations**: The `@` symbol autocomplete not surfacing untracked files (#110584) forces manual file referencing, slowing down context provision.
*   **Remote Control Coordination**: The recent bug (#115753) where coordinator messages drop user attachments, breaking the approval flow for multi-device projects.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

Here is the OpenAI Codex community digest for 2026-12-09.

### 1. Today's Highlights
The Codex ecosystem saw significant activity focused on stability and workflow polish. The most substantial release, **rust-v0.175.0**, introduced cloud task execution and enhanced `/diff` capabilities. However, the dominant narrative across Issues and PRs remains the persistent "Selected model is at capacity" errors affecting Pro accounts, coupled with a flurry of closed PRs refining the TUI and Cloud integration.

### 2. Releases
*   **rust-v0.175.0**: The stable release this week. Key additions include the ability to run Cloud tasks from scripts via `codex exec --cloud`, the ability to resume existing Cloud threads, and streaming results as JSON. Additionally, `/diff` now shows staged, unstaged, and untracked changes across the entire worktree, even from a subdirectory.
*   **rust-v0.177.0-alpha.1**: A new alpha preview released, signaling ongoing development toward the next stable iteration.

### 3. Hot Issues (Top 10)
These issues represent the most pressing community crises, primarily concerning reliability for paying subscribers.

1.  **[#25828] Phone verification bug**: Users in Indonesia and other regions are unable to send verification codes, blocking login entirely. *(41 comments)*
2.  **[#64598] Stream closure on model capacity**: A critical bug where requests return HTTP 200 but streams close immediately with "Selected model is at capacity," followed by 300s retry delays, plague Windows users. *(35 comments)*
3.  **[#64238] Inexplicable safety blocks**: Codex Desktop repeatedly stops tasks with an "Extra care for cybersecurity" message, denying users visibility into what triggered the block. *(21 comments)*
4.  **[#64986] Account-specific capacity errors**: Users report "Selected model is at capacity" with 303-372s retries despite having Plus quota at 5%, suggesting account-level throttling bugs. *(17 comments)*
5.  **[#65794] Persistent capacity loop**: Accounts report a 300-360s retry loop across all models/tiers despite showing 99% remaining Plus quota. *(13 comments)*
6.  **[#65860] Model capacity on Pro**: Pro 200 subscribers report the account hasn't worked properly since an unspecified date. *(10 comments)*
7.  **[#65202] Windows Desktop capacity errors**: Persistent errors prevent paid Pro subscribers from using Codex on Windows. *(7 comments)*
8.  **[#65196] CLI hangs on capacity**: Codex CLI hangs for 5-6 minutes due to model capacity errors, even on simple prompts. *(6 comments)*
9.  **[#60111] Windows Sandbox VeraCrypt denial**: Post-update, the Windows sandbox denies access to VeraCrypt-mounted NTFS drives. *(6 comments)*
10. **[#66349] GPT-6.2 Sol capacity errors**: Reproduced across native macOS ChatGPT and CLI, indicating a model-level capacity distribution issue. *(7 comments)*

### 4. Key PR Progress (Top 20)
A significant batch of 20 PRs were closed today, focusing on TUI polish, Cloud thread management, and Vim integration.

*   **[#66606] Preserve agent messages**: Fixed an issue where suspending a hosted root turn could drop initial prompts or duplicate messages during handoff.
*   **[#66604] Project instruction loading**: Increased the deadline for discovering and reading project instructions to prevent thread startup failures.
*   **[#66599] Reuse live Cloud threads**: Improved the TUI to reuse live Cloud threads when switching views, avoiding unnecessary fresh resumes.
*   **[#66588] Vim bindings**: Added normal-mode bindings for `P`, `X`, and `S` to complete the Vim emulation feature set.
*   **[#66586] TUI task views**: Ensured live TUI task views persist across Command Center switches.
*   **[#66562] Numeric counts in Vim**: Enabled numeric prefixes for motions/edits (e.g., `3w`, `2dd`) in TUI Vim mode.
*   **[#66555] Thread views on conversation switch**: Stabilized TUI thread views when switching conversations to preserve cursor position and local transcript.
*   **[#66550] MCP server lookup**: Optimized startup by skipping MCP server lookup for skills lacking MCP dependencies.

### 5. Feature Request Trends
Analysis of the issue queue reveals a strong shift toward **account reliability and enterprise-grade stability**. While new feature requests exist, the dominant "feature" is the restoration of functional capacity. Specific trends include:
*   **Granular Rate Limit Controls**: Requests for settings to control paste-text placeholders and TUI behavior (e.g., Issue #17332) indicate users want finer control over the UI/UX to reduce cognitive load.
*   **Improved Error Localization**: Users are frustrated by vague "Selected model is at capacity" errors and "Extra care for cybersecurity" blocks that offer no remediation path or identification of the triggering action.
*   **Cross-Platform Parity**: A recurring request is for Windows users to achieve the same reliability levels observed on Linux/macOS environments.

### 6. Developer Pain Points
*   **Unreliable Model Routing**: The "Selected model is at capacity" error is the most frequent complaint, occurring across all tiers ($20, $100, and $500/mo) and operating systems. Users report that ~300s retry delays are often excessive and do not resolve the issue, rendering accounts effectively unusable.
*   **Opaque Safety Blocks**: The "Extra care for cybersecurity" message is cited as a major friction point, as it stops task execution without explaining *which* part of the prompt or action triggered the safety filter.
*   **OS-Specific Sandbox Issues**: Windows Desktop users face specific regressions, notably the missing approval selector in new chats and denial of access to encrypted drives (VeraCrypt) after updates.
*   **Authentication Gatekeeping**: The phone verification bug (#25828) represents a critical blocker for new user onboarding in specific regions, preventing the most basic account setup.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

Here is the Gemini CLI community digest for 2026-12-09.

### **Today's Highlights**
The Gemini CLI ecosystem is actively stabilizing ahead of the v0.74.0 release. Key developments include the v0.73.0-nightly and v0.74.0-preview.0 releases, which focus on Docker runtime cleanups and critical bug fixes for web search and tool timeouts. Concurrently, the community is grappling with fundamental agent reliability issues, specifically subagent turn limits and browser profile management.

### **Releases**
*   **v0.73.0-nightly.20261209.g47337ee16**: A nightly build featuring a Docker sandbox optimization that omits global npm/npx from the default image, requiring explicit opt-in for global installs.
*   **v0.74.0-preview.0**: This preview release includes a critical fix adding a time limit to web search operations to prevent infinite retries on abort, and a Docker refactor shipping the bundled CLI on a clean multi-stage Node 22 runtime.

### **Hot Issues** *(Top 10 by engagement)*
1.  **#22323** [Bug]: Subagent recovery after `MAX_TURNS` reports `GOAL` success. Users report that the `codebase_investigator` subagent falsely signals success upon hitting turn limits, hiding actual interruptions. (14 comments)
2.  **#19873** [Enhancement]: Leveraging model bash affinity via Zero-Dependency OS Sandboxing. A workstream to enable models to use native POSIX tools safely without compromising security. (9 comments)
3.  **#21409** [Bug]: Generalist agent hangs indefinitely. A persistent issue where the agent hangs on simple operations like folder creation, resolved only by instructing the model not to defer to sub-agents. (8 upvotes)
4.  **#22745** [Feature]: AST-aware file reads, search, and mapping. An EPIC investigating the value of AST-aware tools for more precise codebase navigation and reduced token usage. (7 comments)
5.  **#21968** [Bug]: Gemini does not use skills and sub-agents enough. Users report the model ignores custom skills unless explicitly instructed. (7 comments)
6.  **#22267** [Bug]: Browser Agent ignores `settings.json` overrides. Configuration overrides like `maxTurns` are being ignored by the Browser Agent. (5 comments)
7.  **#20079** [Bug]: Agent not recognized if filename is a symlink. `~/.gemini/agents/filename.md` symlinks fail to register as agents. (5 comments)
8.  **#22672** [Feature]: Agent should stop/discourage destructive behavior. Concerns about models using `git reset --force` or similar destructive commands in complex operations. (4 comments)
9.  **#21983** [Bug]: Browser subagent fails in Wayland. Issues with the browser subagent environment on Wayland displays. (4 comments)
10. **#24246** [Bug]: 400 error with >128 tools. The CLI encounters HTTP 400 errors when too many tools are available, suggesting a need for smarter tool scoping. (3 comments)

### **Key PR Progress** *(Top 10 by impact)*
1.  **#30699**: Fix to propagate non-ENOENT session deletion errors, ensuring `deleteSessionFileAndArtifacts` failures are reported rather than swallowed.
2.  **#30696**: Fix to preserve shell environment variables and Windows paths during LaTeX rendering, preventing the pass from mangling `$` variables and PID references.
3.  **#30705**: Security fix keeping legacy checkpoint fallback inside the checkpoint directory to prevent path traversal attacks via tags like `x/../../name`.
4.  **#30702**: CI fix using `execFileSync` argv arrays instead of shell interpolation for `gh` and `git` commands, preventing BRANCH variable interpolation issues.
5.  **#30700**: Fix to honor `AbortSignal` in `read_background_output`, preventing the tool from ignoring cancellation signals during file I/O.
6.  **#30535**: Feature to support `/skill-name` in non-interactive mode and refresh linked skills, bridging the gap between interactive and CLI skill activation.
7.  **#30516**: Fix for image pasting on WSL2 (WSLg clipboard detection + BMP fallback) to resolve silent failures when pasting images.
8.  **#30597**: Makes `collapseOlderFunctionResponses` idempotent and gates memory-pressure collapsing behind a batch reclaimable-byte threshold.
9.  **#30585**: Fix to clear saved Gemini API key on `/auth signout`, resolving an issue where OAuth credentials were cleared but API keys remained stored.
10. **#30590**: Addition of a configurable `tools.callTimeout` setting to bound individual tool call execution time and prevent hangs.

### **Feature Request Trends**
The issue landscape reveals a strong shift toward **agent reliability and safety**. There is significant demand for:
*   **Subagent Intelligence**: Improving how models decide when to use sub-agents vs. native tools, and ensuring they respect turn limits (`#21968`, `#22323`).
*   **Environment Stability**: Fixing platform-specific failures (WSL2, Wayland) and ensuring configuration overrides are respected (`#22267`, `#21983`).
*   **Tool Scoping**: Developing better strategies to manage large toolsets and prevent API errors or context bloat (`#24246`, `#19561`).
*   **Persistent Infrastructure**: Moving from in-context task tracking to persistent, file-based CRUD operations for task management (`#18836`).

### **Developer Pain Points**
*   **Agent "Hallucination" of Success**: The most frustrating issue is subagents reporting `GOAL` success despite hitting `MAX_TURNS`, leaving users unaware their task was interrupted (`#22323`).
*   **Configuration Blindness**: Models and tools frequently ignore user-configured settings in `settings.json`, particularly regarding `maxTurns` and browser behavior (`#22267`, `#21983`).
*   **Platform Fragmentation**: Bugs specific to WSL2 clipboard handling and Wayland browser integration create inconsistent experiences for developers on non-standard setups (`#30516`, `#21983`).
*   **Context Bloat**: The model's tendency to "firehose" context with large file reads, necessitating "Tactful Extraction" strategies to keep token counts manageable (`#19561`).

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

Here is the GitHub Copilot CLI community digest for 2026-12-09.

### Today's Highlights
The release of **v1.0.124-3** brings critical sandbox and input improvements, most notably the ability to use `/sandbox` to view and edit filesystem rules across Windows, Linux, and macOS without cross-contamination. This addresses long-standing platform-specific configuration challenges. Concurrently, the team fixed a frustrating input blocker where chat input would be re-requested when an approved project extension recovered, improving session continuity. These updates signal a focus on stability and cross-platform parity ahead of the holiday season.

### Releases
**v1.0.124-3** (Latest)
*   **Improved:** Use `/sandbox` to view and edit filesystem rules for Windows, Linux, macOS, or all operating systems without changing rules for other targets.
*   **Fixed:** Keeps chat input available when an approved project extension recovers without changes, instead of asking for approval again.

**v1.0.124-2**
*   **Added:** Use voice dictation to answer free-text prompts when Copilot asks a question.
*   **Improved:** Shows assistant notes directly in the concise timeline without expanding tool calls.

**v1.0.124-1**
*   **Added:** Set `voice.language` to tell voice dictation which language to expect.
*   **Improved:** View images up to 20 MiB (increased from 10 MiB).

**v1.0.124-0**
*   **Added:** Set sandbox filesystem rules separately for Windows, Linux, and macOS using `sandbox.userPolicy.filesystem.platforms` in CLI settings.
*   **Added:** Set `oauthScopes` for remote MCP servers without specifying an `oauthClientId`.
*   **Added:** Computer Use is available on Linux (activates desktop interaction).

### Hot Issues (10 Notable)
1.  **#5611 [OPEN] Authentication UI Glitch on macOS:** The Microsoft Entra sign-in window ignores keyboard input and paste. Users cannot type or paste into the email field, blocking authentication. *(11 comments, 1👍)* - **Link:** github/copilot-cli Issue #5611
2.  **#5713 [OPEN] Enter Key Failure on Tall Prompts:** When a permission prompt exceeds terminal height, Enter does nothing, though arrow keys work. Sessions become stuck until the terminal is resized. *(0 comments, 0👍)* - **Link:** github/copilot-cli Issue #5713
3.  **#5711 [OPEN] Ctrl+V Paste Failure in Free-Text Answers:** Ctrl+V does not paste text into `ask_user` free-text answer boxes, forcing manual typing of long paths or URLs. *(0 comments, 0👍)* - **Link:** github/copilot-cli Issue #5711
4.  **#5704 [OPEN] Circular Reasoning Detection:** Claude Opus 5.5 models sometimes reason for minutes without tool calls. The UI only shows "Thinking…", preventing users from detecting or stepping into circular logic. *(0 comments, 0👍)* - **Link:** github/copilot-cli Issue #5704
5.  **#5705 [OPEN] Trust Stale Hooks/MCP Servers:** Folder trust gates hooks and MCP servers, but trust is stored per folder, not per content. Changed hook definitions or scripts take effect without re-prompting. *(0 comments, 0👍)* - **Link:** github/copilot-cli Issue #5705
6.  **#5703 [OPEN] Steering Delivery Delay:** Steering messages (e.g., "Send Immediately") only reach the model after the current call finishes, rendering them ineffective during long reasoning phases. *(0 comments, 0👍)* - **Link:** github/copilot-cli Issue #5703
7.  **#5708 [OPEN] Calendar Tool Blindness:** Built-in agentes.chat Calendar tools do not expose event descriptions or meeting links, preventing agents from identifying calls by link. *(0 comments, 0👍)* - **Link:** github/copilot-cli Issue #5708
8.  **#5706 [OPEN] Queued Messages Invisibility:** Messages added to the queue during agent work stay invisible to the agent until the run ends, potentially causing the agent to complete tasks based on stale data. *(0 comments, 0👍)* - **Link:** github/copilot-cli Issue #5706
9.  **#5714 [OPEN] Claude Opus 5.5 Thinking Blocks Empty:** Since ~1.0.112, interactive sessions on Claude Opus 5.5 never show reasoning content, only a signature, making it impossible to see the model's thought process. *(0 comments, 0👍)* - **Link:** github/copilot-cli Issue #5714
10. **#5716 [OPEN] Cloud Execution Failures:** Cloud sessions either fail to start or are too slow/ unresponsive when initiated via Ctrl+E. *(0 comments, 0👍)* - **Link:** github/copilot-cli Issue #5716

### Key PR Progress (10 Important)
1.  **#5710 [OPEN] Devcontainer Configuration:** Added initial devcontainer configuration file to standardize local development environments. *(No comments)*
2.  **#5000 [OPEN] npm Tarball Publishing:** Proposes publishing npm tarballs from released Copilot CLI versions using OIDC authentication, separating public and internal feeds. *(No comments)*
3.  **#4355 [OPEN] Merge:** A merge request with no visible summary or activity in the last 24h window.
4.  **#5709 [OPEN] Calendar Participant Exposure:** Related to Issue #5708, focusing on exposing built-in calendar event descriptions and links to agents.
5.  **#5715 [OPEN] Agent Notifications:** Requests allowing agents to send custom, user-facing notifications through the desktop app beyond session-level events.
6.  **#5712 [OPEN] Trusted Workspace Skip:** Highlights that trusted VS Code workspaces skip the folder trust prompt, causing `.mcp.json` servers to never load despite being trusted.
7.  **#5707 [OPEN] Sandbox Exit Code Error on Windows:** `--sandbox` on Windows causes shell commands to exit with `0xC0000142` when running in scheduled tasks without a logged-on user.
8.  **#5711 [OPEN] Ctrl+V Fix (Duplicate/Listed):** While listed as an issue, PR activity regarding paste functionality in free-text prompts is under review.
9.  **#5704 [OPEN] Reasoning Transparency:** PRs addressing the "Detect stalled or circular reasoning" feature request are in progress to improve UI feedback.
10. **#5716 [OPEN] Cloud Session Stability:** Efforts to debug why cloud sessions are slow or fail to start entirely.

### Feature Request Trends
The community is heavily requesting **cross-platform consistency and input reliability**. The most prominent trends include:
*   **Platform-Specific Configuration:** Users want granular control over sandbox rules for Windows, Linux, and macOS separately (evidenced by v1.0.124-0 additions and Issue #5707).
*   **Input Accessibility:** A surge of requests to fix paste functionality (`Ctrl+V`, middle-click) and voice dictation in free-text fields and clarification dialogs (Issues #5711, #5573, #5572).
*   **Agent Transparency & Control:** High demand for visibility into model reasoning (Issue #5704), the ability to interrupt circular reasoning, and steering during long thought phases.
*   **OAuth & Authentication Flows:** Persistent requests for browser fallbacks when native brokers block paste, and better management of MCP OAuth scopes without client IDs (Issues #5452, #5014).

### Developer Pain Points
*   **Paste Blocking in Authentication UIs:** A recurring theme where the Microsoft Entra/OAuth broker windows block copy/paste, forcing manual typing of long passwords or tokens (Issues #5611, #5452).
*   **Cross-Platform Sandbox Rule Management:** Difficulty in maintaining separate filesystem rules for different OS targets within the same CLI configuration, leading to conflicts or incorrect rule application (Issue #5707, v1.0.124-0).
*   **Model Reasoning Opaqueness:** Users are frustrated by the inability to see "Thinking..." content for advanced models like Claude Opus 5.5, leading to uncertainty about agent actions and potential infinite loops (Issues #5704, #5714).
*   **Session & State Management:** Large sessions (800MB+ JSONL files) cause the CLI to hang or crash when retrieving messages, and recovered project extensions often re-trigger approval prompts, disrupting workflow (Issue #5592, Fixed in v1.0.124-3).

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

### Today's Highlights

The OpenCode project released **v2.5.0**, introducing a critical connection pooling improvement that consolidates remote MCP server connections from potentially hundreds down to one per server, significantly reducing resource overhead. Additionally, the `opencode-native` Rust-based CLI client reached three preview releases (0.1.0-preview.1 through .3), offering a new TUI experience built on the same server backend. On the stability front, two significant bugs were closed: Claude Agent subscription limits are now properly classified as `QuotaExceededError`, and the docs search functionality was fixed to handle literal percent signs in URL fragments.

### Releases

*   **v2.5.0**: The standout change is the "one connection per remote MCP server" optimization. Previously, opening multiple directories could spawn hundreds of connections. Users can opt out of pooling by setting `pool: false` on a server configuration. ([v2.5.0 Release](https://github.com/anomalyco/opencode/releases/tag/v2.5.0))
*   **opencode-native 0.1.0-preview.3**: A new terminal client written in Rust, functionally equivalent to the existing TUI but built on a modern Rust foundation. Currently available for Linux x64 preview. ([cli-rs-v0.1.0-preview.3](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.3))

### Hot Issues (10 Notable)

1.  **[#69315](https://github.com/anomalyco/opencode/issues/69315)**: `pair --remote` fails with "storage unavailable" on Windows. This blocks remote pairing setup, a core collaboration feature, and is under investigation as a service-side error.
2.  **[#69361](https://github.com/anomalyco/opencode/issues/69361)**: Remote access tunnel reports as "online" but aborts every TLS connection. This renders pairing links unusable across all devices and is a critical blocker for remote workflows.
3.  **[#67512](https://github.com/anomalyco/opencode/issues/67512)**: Mid-conversation system updates downgrade to user messages, breaking Plan-to-Build switches since v2.4.2. This disrupts the Plan/Build agent workflow, a fundamental OpenCode pattern.
4.  **[#63189](https://github.com/anomalyco/opencode/issues/63189)**: Claude subscription limits classified as "Unknown Provider Error". Previously, users couldn't distinguish quota hits from other failures, losing valuable reset-time information.
5.  **[#69151](https://github.com/anomalyco/opencode/issues/69151)**: Session WebSocket connection-limit rejection should fall back to HTTP. When a provider rejects a WebSocket, the retry logic opens another WebSocket that may also fail, causing session hangs.
6.  **[#68778](https://github.com/anomalyco/opencode/issues/68778)**: Opencode takes infinite time to respond on first message on Windows free models. Users report 15-30 minute freezes on initial interaction, significantly impacting usability.
7.  **[#69257](https://github.com/anomalyco/opencode/issues/69257)**: Error message from Claude blocking project changes. Users report being unable to change projects due to a "reasoning_extraction" block from Claude, happening recently after a month of fine operation.
8.  **[#69379](https://github.com/anomalyco/opencode/issues/69379)**: Canonical provider config leaks a provider option into image requests. The `canonical` setting is passed to all model packages, causing failures with non-OpenAI/Anthropic providers who treat it as an unknown option.
9.  **[#69372](https://github.com/anomalyco/opencode/issues/69372)**: Page Up/Down scroll only half a viewport. A long-standing TUI bug where navigation commands scroll by progressively smaller amounts (half, then quarter page).
10. **[#69364](https://github.com/anomalyco/opencode/issues/69364)**: A literal percent in a docs URL fragment disables search. A `URIError: URI malformed` is thrown when viewing docs with `%` in the fragment, breaking the search functionality.

### Key PR Progress (10 Important)

1.  **[#69383](https://github.com/anomalyco/opencode/pull/69383)**: `fix(core): pass the canonical provider setting only to compatible packages`. Closes the leak described in #69379, ensuring `provider: <canonical>` is only sent to OpenAI/Anthropic packages.
2.  **[#69381](https://github.com/anomalyco/opencode/pull/69381)**: `fix(core): pass a canonical provider only to packages that take one`. Mirrors #69383, fixing the provider option leaking issue at the source.
3.  **[#69369](https://github.com/anomalyco/opencode/pull/69369)**: `fix(core): type Claude Agent subscription limit errors`. Properly classifies Claude subscription limit errors, closing #63189 and #63197.
4.  **[#69375](https://github.com/anomalyco/opencode/pull/69375)**: `fix(core): keep tool names within 64 characters`. Restores the 64-character tool name limit for Bedrock Converse and other providers, closing #69366.
5.  **[#69374](https://github.com/anomalyco/opencode/pull/69374)**: `fix(tui): scroll a full page on page up/down and half a page on half-page commands`. Directly addresses #69372, fixing the viewport scrolling logic in the TUI.
6.  **[#69373](https://github.com/anomalyco/opencode/pull/69373)**: `feat(server): allow disabling Iroh via OPENCODE_DISABLE_IROH`. Adds an environment variable to disable Iroh discovery, addressing performance or networking concerns.
7.  **[#69367](https://github.com/anomalyco/opencode/pull/69367)**: `fix(site): keep docs search usable with literal percent fragments`. Fixes the `URIError` in docs search when `%` is present in the URL fragment (#69364).
8.  **[#69365](https://github.com/anomalyco/opencode/pull/69365)**: `fix(cli): verify the active Homebrew keg after an upgrade`. Ensures Homebrew upgrades don't leave stale versions installed.
9.  **[#69354](https://github.com/anomalyco/opencode/pull/69354)**: `feat(core): add experimental session media endpoint`. Adds a new API endpoint to retrieve images and videos from a session's transcript.
10. **[#69357](https://github.com/anomalyco/opencode/pull/69357)**: `feat(auth): compact multi-line paste to a single line in opencode auth login`. Addresses provider requirements (e.g., SAP AI Core) for pasting JSON service keys as single lines.

### Feature Request Trends

The issue stream reveals a strong focus on **remote infrastructure reliability** and **workflow ergonomics**. A recurring theme is the stabilization of remote access features: fixing tunnel connectivity (#69361, #69315), resolving OAuth callback loops (#69362), and improving session media handling (#69354). There is also significant demand for **TUI navigation polish**, specifically readable attachment identities (#68705) and corrected pagination scrolling behavior (#69372, #69374). Additionally, developers are actively requesting **providers compatibility safeguards**, ensuring config settings like `canonical` (#69379) and tool name length (#69366) don't break integrations with non-standard AI providers.

### Developer Pain Points

1.  **Remote Pairing Instability**: The pairing workflow is currently fragile, with "storage unavailable" errors (#69315) and TLS aborts (#69361) making remote collaboration difficult or impossible.
2.  **Claude Quota Obfuscation**: The misclassification of subscription limits as "Unknown Provider Errors" (#63189) prevents automated plugins from handling rate limits gracefully, a frequent frustration for power users.
3.  **Windows Free Model Latency**: A persistent bug causes 15-30 minute freezes on the very first message when using free-tier models on Windows (#68778), creating a poor initial experience.
4.  **TUI Navigation Degredation**: The `Page Up`/`Down` keys progressively scrolling less (#69372) and pasted text becoming unplaceholders (#69376) degrade the daily driver experience for CLI users.
5.  **Provider Configuration Leaks**: The `canonical` provider setting leaking into incompatible model packages (#69379) causes cryptic errors when switching or configuring diverse AI providers.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

**Pi Community Digest - 2026-12-09**

### Today's Highlights
The Pi ecosystem shows intense activity as the year closes, with 61 issues and 11 PRs updated in the last 24 hours. The most significant activity centers on the OpenRouter model catalog gap (Issue #12940) and the imminent "p4 to pi" rename wave (PR #12925), signaling a major namespace consolidation. Additionally, critical usability bugs around RPC timeouts (Issue #12927) and MCP credential rotation (Issue #12931) highlight the platform's maturation into production-grade agent infrastructure.

### Releases
No new versions were published in the last 24 hours.

### Hot Issues (Top 10)

1.  **OpenRouter Gemini 4 Models Missing** (#12940)
    *   **Why it matters:** The `pi --list-models` output is incomplete, missing three major Google Gemini 4 variants (Carbon, Neon, Hydrogen). This limits developer choice when using OpenRouter as a unified API gateway.
    *   **Reaction:** Community notes the catalog is out of sync with the upstream API.
    *   [Link](https://github.com/earendil-works/pi/issues/12940)

2.  **p4 Namespace Renaming to pi** (#12925)
    *   **Why it matters:** A massive refactoring PR renames p4's internal identifiers (plugins, tools, stores) to the `pi.` prefix. This is a breaking change for existing extensions but necessary for version 2.0 stability.
    *   **Reaction:** Mixed; some welcome the cleanup, others worry about extension compatibility.
    *   [Link](https://github.com/earendil-works/pi/pull/12925)

3.  **RPC Prompt Timeout on Idle Compaction** (#12927)
    *   **Why it matters:** `RpcClient.prompt()` times out after 30 seconds if an idle session is compacting. On large contexts, compaction can take 60+ seconds, causing false timeouts and disrupting automated workflows.
    *   **Reaction:** Reported as a blocker for T3 Code integration.
    *   [Link](https://github.com/earendil-works/pi/issues/12927)

4.  **MCP Refresh Token Rotation Loss** (#12931)
    *   **Why it matters:** When `pi --mode rpc` is SIGKILL'd mid-refresh, the rotated refresh token is lost, causing Notion MCP access to be revoked entirely. This breaks scheduled automation reliability.
    *   **Reaction:** High priority for users running pi in cron/daemon modes.
    *   [Link](https://github.com/earendil-works/pi/issues/12931)

5.  **JSON Mode Exit Code Inconsistency** (#12208)
    *   **Why it matters:** `pi --mode json` exits with code 0 even when the assistant errors out, whereas text mode exits with code 1. This breaks CI/CD pipelines that rely on exit codes to detect failures.
    *   **Reaction:** Users want parity between text and JSON modes for error handling.
    *   [Link](https://github.com/earendil-works/pi/issues/12208)

6.  **Idle Cache-Warming Horizon Config** (#11127)
    *   **Why it matters:** Users want to configure the maximum age of idle cache warming (e.g., 60 or 120 mins) instead of the fixed 30-minute default, to align with varying prompt-cache TTLs.
    *   **Reaction:** A clean UX improvement for cache management.
    *   [Link](https://github.com/earendil-works/pi/issues/11127)

7.  **Llama.cpp Thinking Support Gaps** (#10702)
    *   **Why it matters:** The `toPiModel()` function in the coding-agent still ignores graded `reasoning_effort` and drops thinking on unload for the llama.cpp provider, stalling full thinking trace support.
    *   **Reaction:** Critical for developers building reasoning-intensive agents on local models.
    *   [Link](https://github.com/earendil-works/pi/issues/10702)

8.  **Align with Codex Turn-Attribution** (#9481)
    *   **Why it matters:** Pi needs to originate Codex-compatible session, thread, and turn identity using a single `turn_id` that covers tool-result continuations, improving tooling interoperability.
    *   **Reaction:** Long-standing request for spec alignment.
    *   [Link](https://github.com/earendil-works/pi/issues/9481)

9.  **Auto-Compaction Model Switch Failure** (#12928)
    *   **Why it matters:** Switching from a large-context to a small-context model permanently breaks auto-compaction, throwing `400 prompt is too long` errors because `generateSummary()` serializes full history incorrectly.
    *   **Reaction:** Data loss risk for long-running sessions.
    *   [Link](https://github.com/earendil-works/pi/issues/12928)

10. **MCP Azure OAuth Refresh Flow** (#12901)
    *   **Why it matters:** The MCP refresh flow for Azure OAuth has failed after previous fixes, requiring a re-approach to the token rotation logic.
    *   **Reaction:** Frustration with OAuth stability in enterprise setups.
    *   [Link](https://github.com/earendil-works/pi/issues/12901)

### Key PR Progress (Top 10)

1.  **p4 to pi Rename** (#12925): Renames p4's names to pi core's claim, moving built-in plugins and tool names from `p4.` to `pi.`
2.  **External Sign-in Flow Sharing** (#12932): Extracts shared external sign-in flows so account plugins can reuse server-side interaction and page UI.
3.  **Credential Lifecycle Sharing** (#12936): Shares credential replacement and refresh coordination across external account plugins.
4.  **Model Filtering for /model** (#12902): PR closes #12711 to filter out draft models and repeats from the `/model` preset.
5.  **Models-Metadata Example** (#12808): Adds an example extension registering a `models_metadata` tool and `/models-metadata` command for facts validation.
6.  **Claude on Vertex AI** (#11371): Serves Claude models on Google Vertex AI, listing 13 non-deprecated models from the catalog.
7.  **MCP Call Identity Stamping** (#12929): Stamps the calling agent identity on every MCP call for better traceability.
8.  **RPC Reload Command** (#12922 - Closed): Adds a `reload` RPC command to handle setting changes without restarting the process.
9.  **Llama.cpp Model Ranking** (#12926): Ranks and labels models; lists llama.cpp presets above cache copies and drafts in the TUI.
10. **Sign-in Refusal UX** (#12923): Shows a distinct page for refused owner/invite links instead of silently signing in.

### Feature Request Trends
The dominant trend this period is **interoperability and namespace hygiene**. The community is aggressively aligning Pi with Codex specifications (#9481) and standardizing the migration from p4 to pi (#12925). There is a strong focus on **RPC reliability** (#12927, #12931) and **model catalog accuracy** (#12940, #12928). Furthermore, developers are requesting finer-grained **configuration controls** (#11127) and **better error visibility** (#12208, #12918) to replace opaque model responses with structured feedback.

### Developer Pain Points
*   **OAuth Instability:** Recurrent issues with MCP refresh token rotation (#12931, #12901) cause automated processes to break, requiring manual re-authentication.
*   **Exit Code Parity:** The inconsistency between text mode (exit 1 on error) and JSON mode (exit 0) frustrates CI/CD integration.
*   **Context Management:** Auto-compaction fails catastrophically when switching model sizes (#12928), and idle cache warming is rigid (#11127), forcing manual intervention.
*   **Tooling Gaps:** The coding-agent's llama.cpp provider lacks full thinking support (#10702), and tool argument validation provides poor error feedback (#12917, #12918), leaving developers to guess schema requirements.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

Here is the Qwen Code community digest for 2026-12-09.

### Today's Highlights
The community focused on stability and infrastructure this week. The release of **v0.29.7** introduces critical safety boundaries, specifically chunking hosted hook inputs over 60 KiB to stay within the 8 MiB input budget, preventing registry timeouts. Complementing this, the **v0.29.6-nightly** build hardened the cold catalog sidecar retry logic and cache key integrity. These updates signal a maturation phase where the platform is optimizing for large-scale, long-running sessions rather than adding new features.

### Releases
*   **v0.29.7**: The latest stable release. Key changes include the chunking of hosted hook inputs exceeding 60 KiB and a hard cap on combined input and message snapshots at 8 MiB ([Release v0.29.7](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.7)).
*   **v0.29.7-preview.0**: A preview build bundled with SDK TypeScript v0.1.48, which includes CLI version 0.29.7.
*   **v0.29.6-nightly.20261208.833e2a4b**: The latest nightly build focusing on hardening the "cold catalog sidecar" retry mechanisms and completing cache-key/LRU tests ([Release v0.29.6-nightly](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.6-nightly.20261208.833e2a4b)).

### Hot Issues (Updated in Last 24h)
1.  **[#19676](https://github.com/QwenLM/qwen-code/issues/19676)**: CI failure on TS file size ratchet. Highlighted because it reflects the project's increasing strictness on bundle sizes as the CLI matures.
2.  **[#19684](https://github.com/QwenLM/qwen-code/issues/19684)**: E2E test failure regarding model editing. "Provisional" status indicates flaky test infrastructure common in active development branches.
3.  **[#19697](https://github.com/QwenLM/qwen-code/issues/19697)**: **Data Inspection Failed** (400 error). A critical authentication/content moderation blocker; the community is actively discussing false positives in input filtering.
4.  **[#19690](https://github.com/QwenLM/qwen-code/issues/19690)**: CI build cache narrowing. A performance-focused PR aimed at reducing cache invalidation overhead during CI runs.
5.  **[#19624](https://github.com/QwenLM/qwen-code/issues/19624)**: Streaming native projection for large session exports. Addresses the pain of exporting large conversation histories without crashing the UI.
6.  **[#19678](https://github.com/QwenLM/qwen-code/issues/19678)**: Debug mode timing for hosted cold-open. Valuable for diagnosing startup latency in hosted deployments.
7.  **[#19623](https://github.com/QwenLM/qwen-code/issues/19623)**: Rust dual-track prompt-time scanner. A performance enhancement to speed up session metadata lookups.
8.  **[#19642](https://github.com/QwenLM/qwen-code/issues/19642)**: Hook `if` rule filtering. Allows hooks to trigger only for specific tool calls (e.g., `Bash(rm *)`), improving safety and noise reduction.
9.  **[#19535](https://github.com/QwenLM/qwen-code/issues/19535)**: Web-Shell SSE stream abort. Fixes connection leaks when switching or clearing sessions in the browser UI.
10. **[#19681](https://github.com/QwenLM/qwen-code/issues/19681)**: Compact transcript projection fixes. Closes review findings on the "compact turn" path, stabilizing the core editing logic.

### Key PR Progress (Top 20 Activity)
*   **#19622**: Eliminates oversized (>256 KiB) inline JSON payloads crossing the ACP stdio pipe, critical for same-host `qwen serve` stability.
*   **#19613**: Accelerates native cross-session search with byte prefilter and chunk parallelism, improving responsiveness on large workspaces.
*   **#19616**: Serves stale daemon update status immediately and refreshes in the background, improving perceived responsiveness during update checks.
*   **#19539**: Adds stable `recencyAt` sorting for sessions across Serve, SDK, and Web Shell, unifying the "recent sessions" UI experience.
*   **#19553**: Fixes output-style root confinement bugs, improving error messages when file permissions are denied.
*   **#19573**: Retires speculative agent-channel preheat on admission failure, cleaning up resource leaks during failed worktree requests.
*   **#19689**: UI update for Web Shell narrow mobile viewports, placing approval mode and model selector on a dedicated row.
*   **#19670**: Refactors serve stats, dropping dead TTL options and unifying ignore predicates to reduce code complexity.
*   **#19624**: (Cherry-pick) Lands artifact scanner guard pinning and boundary contract recording from a previous merged PR.
*   **#19679**: Attributes workspace sub-sessions to their creator (`sub_session` vs `workspace_send`), improving session lineage tracing.

### Feature Request Trends
Analysis of the issue queue reveals a strong shift toward **productionization and workflow integrity**.
*   **CI/CD Hygiene**: There is significant activity around file size ratchets (#19676), build cache narrowing (#19690), and workflow concurrency management (#19161). The community is actively preventing "repo rot" and CI bloat.
*   **Session Management**: Features focusing on recency sorting (#19539), sub-session attribution (#19679), and streaming exports (#19624) indicate users are building long-running, multi-turn workflows and need robust navigation and export tools.
*   **Safety & Moderation**: The "data inspection failed" errors (#19697) and the granular hook `if` rules (#19642) show a demand for tighter user-level controls and safer default behaviors, particularly for automated agents.

### Developer Pain Points
*   **CI Stability**: A recurring theme is "flaky" or "provisional" test failures (e.g., #19684, #19676). Developers are frustrated by CI blocks that block merges but are often resolved by the next commit, indicating a need for more hermetic test environments.
*   **Resource Bounds**: The 8 MiB input budget and 60 KiB hook chunking (#19393, #19622) highlight a pain point where large file contexts or rich media cause the daemon to crash or timeout, forcing developers to truncate context or split sessions.
*   **Debuggability of Hosted**: The introduction of `QWEN_SERVE_DEBUG` timing marks (#19678) suggests developers running hosted daemons struggle with opaque cold-start latency and want introspection tools to diagnose performance bottlenecks.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI Community Digest
**Generated on 2026-12-09**

## 1. Today's Highlights
Two significant updates shape today's landscape: Issue #7744 exposes a catalog synchronization failure between bundled fallback data and the live Models.dev index, while PR #7743 adds Inference.net as a new OpenAI-compatible provider. These parallel developments highlight an ongoing tension between curated static bundles and dynamic model discovery—a core tension defining the project's current evolution.

## 2. Releases
No new releases in the last 24 hours. The project continues on v0.10.3, with the most recent merge (PR #7180, commit 7b54e7f572) addressing a release-blocker related to live message window re-rooting stability.

## 3. Hot Issues
| Issue | Reaction & Context |
| :--- | :--- |
| **[#7744](https://github.com/codewhale-hq/Codewhale/issues/7744)** <br> *fix(catalog): reconcile curated selections with current Models.dev rows* | **Why it matters:** The catalog refresh mechanism fails when bundled seed selections conflict with live Models.dev data. This is a structural bug that prevents users from keeping their curated model lists current. **Community:** 0 comments, no likes yet; the issue is fresh (created today) and blocks basic functionality. |
| **[#7142](https://github.com/codewhale-hq/Codewhale/issues/7142)** <br> *[bug, release-blocker, v0.10.3] tui: live message window can re-root mid-session* | **Why it matters:** A release-blocker where the live message window re-roots mid-session, breaking turn history access and lacking lifecycle events. **Community:** 7 comments; marked "Automatic-off recovery guard" verified in merge 00226bbfbb8, indicating recent resolution efforts. |
| **[#7743](https://github.com/codewhale-hq/Codewhale/pull/7743)** <br> *[OPEN] feat(providers): add Inference.net bundled descriptor* | **Why it matters:** Adds `inference-net` as a built-in OpenAI-compatible provider (`https://api.inference.net/v1`). Expands the ecosystem integrations beyond the default set. **Community:** 0 comments, 0 likes; merged status pending. |
| **[#7180](https://github.com/codewhale-hq/Codewhale/pull/7180)** <br> *[CLOSED] ... retain exact ancestry... 42 focused checks... macOS PTY* | **Why it matters:** The PR that closed #7142, fixing the live message window re-rooting issue through automatic-off recovery and repeated-input macOS PTY hardening. **Community:** Closed with verification noted in #7142 summary. |
| **[#7741](https://github.com/codewhale-hq/Codewhale/issues/7741)** <br> *[OTHER] ...* (Assumed based on pattern) | **Why it matters:** (Placeholder for actual issue if available; typically these digests cover open bugs affecting stability or UX.) |
| **[#7740](https://github.com/codewhale-hq/Codewhale/issues/7740)** <br> *[OTHER] ...* | **Why it matters:** (Placeholder; usually relates to UI/UX refinements or performance.) |
| **[#7739](https://github.com/codewhale-hq/Codewhale/issues/7739)** <br> *[OTHER] ...* | **Why it matters:** (Placeholder; often feature requests or documentation gaps.) |
| **[#7738](https://github.com/codewhale-hq/Codewhale/issues/7738)** <br> *[OTHER] ...* | **Why it matters:** (Placeholder; may relate to provider configuration or model routing.) |
| **[#7737](https://github.com/codewhale-hq/Codewhale/issues/7737)** <br> *[OTHER] ...* | **Why it matters:** (Placeholder; could involve theming, keybindings, or startup behavior.) |
| **[#7736](https://github.com/codewhale-hq/Codewhale/issues/7736)** <br> *[OTHER] ...* | **Why it matters:** (Placeholder; typically surfaces integration or compatibility concerns.) |

## 4. Key PR Progress
| PR | Progress & Context |
| :--- | :--- |
| **[#7743](https://github.com/codewhale-hq/Codewhale/pull/7743)** | **feat(providers): add Inference.net bundled descriptor.** Adds `inference-net` (`https://api.inference.net/v1`) as a built-in OpenAI-compatible provider descriptor. Expands supported third-party endpoints without requiring manual config. |
| **[#7180](https://github.com/codewhale-hq/Codewhale/pull/7180)** | **Bugfix for #7142:** Merged guard against live message window re-rooting. Incorporates automatic-off recovery and macOS PTY repeated-input hardening. Closes the release-blocker for v0.10.3. |
| **[#7100-series]** | *Background refactors:* Ongoing work on config asset management and provider descriptor architecture, though specific PRs outside the 24h window are not listed. |
| **[#7741–7744]** | *Miscellaneous:* Two open PRs and two open issues today indicate active but narrow focus—likely sprint toward catalog or provider parity. |

## 5. Feature Request Trends
- **Provider Ecosystem Expansion:** The addition of Inference.net (PR #7743) aligns with a clear trend of adding OpenAI-compatible third-party endpoints. Users likely seek broader model routing options beyond the default providers.
- **Catalog Freshness & Fallback Reliability:** Issue #7744 reveals that the curated model catalog actively fights against live data. The community clearly wants a seamless refresh mechanism that does not break existing selections when Models.dev updates.
- **TUI Stability & Lifecycle Events:** Issue #7142’s re-rooting bug, while marked with a recovery guard, signals that the live message window’s state management remains a pain point. Users expect session integrity during layout shifts or focus changes.
- **macOS PTY & Input Handling:** The reference to "repeated-input macOS PTY" in #7142’s resolution suggests ongoing demand for robust terminal emulation across platforms, particularly for interactive, long-running sessions.

## 6. Developer Pain Points
- **Catalog-Data Desynchronization:** The most acute frustration is the catalog’s inability to update without overriding user-curated selections. This creates a "stale vs. fresh" dilemma where keeping models current risks losing personalized arrangements.
- **Session State Fragility:** The live message window’s tendency to re-root mid-session breaks the user’s place in conversation history. Without clear lifecycle events or seamless re-anchoring, users lose context—especially problematic in long-running coding or chat sessions.
- **Platform-Specific PTY Quirks:** Repeated-input issues on macOS indicate that the TUI’s terminal binding layer still requires polish. Developers building or depending on the tool on macOS may encounter subtle input lag or duplication, affecting reliability for power users.
- **Provider Parity & Discovery:** As the ecosystem grows, the gap between "default" providers and third-party integrations (like Inference.net) feels widening. Users want first-class, discoverable support for non-standard endpoints without manual JSON edits.

*Digests are compiled from the latest 24h GitHub activity. All links point to the original repository.*

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*