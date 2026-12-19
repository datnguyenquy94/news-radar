# AI CLI Tools Community Digest 2026-12-19

> Generated: 2026-12-19 04:48 UTC | Tools covered: 10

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
The 2026-12-19 community digest reveals a mature but heterogeneous AI CLI tools ecosystem. While Claude Code and OpenAI Codex dominate in feature breadth and user base size, other tools like Gemini CLI and Qwen Code focus on specialized niches such as model agnosticism and hosted harness performance. A clear bifurcation exists between "general-purpose" agents (Claude, Codex, Copilot) and "domain-specific" or "infrastructure-focused" tools (Pi, DeepSeek TUI). The landscape is currently marked by a tension between rapid feature iteration and stabilizing core reliability, with several tools reporting critical regressions following recent releases.

### 2. Activity Comparison
| Tool | Issues (New/Updated) | PRs Merged | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 Hot Issues (High volume: #114233 Amazon blockage) | 2 Key PRs (#116004, #24321) | v2.1.353 GA (recent regression issues) |
| **OpenAI Codex** | 10 Hot Issues (Critical: #58530 Rate-limits, #30043 Sandbox crash) | 20 Key PRs (Performance & Catalog fixes) | Pre-releases (rust-v0.180.0-alpha); Stable focus on quota stability |
| **Gemini CLI** | 10 Hot Issues (Stability: #22323 Subagent turns) | 10 Key PRs (Safety & Sandbox fixes) | No new versions; Focus on incremental stability |
| **GitHub Copilot CLI** | 10 Hot Issues (Windows Credentials, ACP parity) | 0 New PRs (Focus on v1.0.130 stabilization) | v1.0.129 released (Folder persistence, Skill loading) |
| **Qwen Code** | 10 Hot Issues (CI Flakiness, Read dedup) | 10 Key PRs (Performance & Sandbox integration) | No new releases; Active main branch development |
| **OpenCode** | 10 Hot Issues (Windows SIGBUS, Accessibility) | 10 Key PRs (Performance & UI fixes) | v2.6.4 released (Rune UI rewrite) |
| **Pi** | 10 Hot Issues (Session disposal, Model runtime) | 10 Key PRs (Roam tour, CI stability) | No new versions; Focus on first-run experience |
| **DeepSeek TUI** | 10 Hot Issues (Scheduler conflicts, CJK search) | 10 Key PRs (Engine SSE bounding, Config hierarchy) | Active dev branch (0.10.7/0.10.8); No release today |
| **Kimi Code CLI** | 0 Activity | 0 Activity | No activity |
| **Grok Build** | 0 Activity | 0 Activity | No activity |

### 3. Shared Feature Directions
*   **Quota & Usage Transparency:** A cross-tool demand for better visibility and control over resource consumption. Claude Code users suffer from "all-or-nothing" safety blocks (Amazon), Codex users face inexplicable quota depletion during idle time, and Copilot CLI users request configurable prompt cache TTLs. (*Tools: Claude Code, OpenAI Codex, GitHub Copilot CLI*)
*   **Sandbox & Permission Friction:** Across the board, developers report friction between AI agents and system sandboxes. Gemini CLI and Qwen Code both grapple with `tools.executionSandbox` integration, while OpenAI Codex and OpenCode report crashes when launching GUI apps or handling terminal control sequences. (*Tools: Gemini CLI, Qwen Code, OpenAI Codex, OpenCode*)
*   **Sub-Agent & Session Orchestration:** There is a unified push for better visibility and control over sub-agent trajectories and session persistence. Issues range from Claude Code's request for "always-visible context panels" and "Remote Control persistence" to Pi's concerns over `ModelRuntime` sharing and Qwen Code's desire for Live Voice integration within project chats. (*Tools: Claude Code, Pi, Qwen Code, DeepSeek TUI*)
*   **Windows Stability & Credential Management:** Windows-specific pain points are prevalent, specifically credential accumulation (`copilot-keychain-chunk` in Copilot CLI) and system crashes (SIGBUS in OpenCode, Skydive failures in Codex). (*Tools: GitHub Copilot CLI, OpenAI Codex, OpenCode*)

### 4. Differentiation Analysis
*   **Feature Focus:** The ecosystem divides between **General-Purpose Reasoning** (Codex, Claude Code) optimizing for complex code generation and agent workflows, and **Developer Experience/Infrastructure** (OpenCode, DeepSeek TUI, Pi) focusing on UI polish, binary efficiency, and session management. GitHub Copilot CLI sits at the intersection, heavily integrating with the VS Code ecosystem and credential pipelines.
*   **Target Users:** Codex and Claude Code target professional software engineering teams requiring high-capacity model reasoning and extensive context handling. In contrast, tools like DeepSeek TUI and Pi cater to power users and researchers who prioritize configuration control, scheduling, and specific model interactions. OpenCode and Qwen Code appeal to a broad developer base seeking accessible, performant local or hosted interfaces.
*   **Technical Approach:** OpenAI Codex and Qwen Code are investing heavily in the Managed Agent Hosted Harness architecture, focusing on polling optimization and parallel plugin downloads. Claude Code and OpenCode are undergoing significant UI rewrites (Rune UI, Desktop Code tab) which, while modernizing the interface, have introduced platform-specific stability regressions (Windows/SIGBUS). GitHub Copilot CLI emphasizes ecosystem integration (MCP, ACP) over raw model performance.

### 5. Community Momentum & Maturity
*   **Most Active:** **OpenAI Codex** shows the highest issue throughput and PR activity (20 merged), indicating a fast-paced development cycle aimed at year-end stabilization. **Claude Code** maintains a large, active community (360+ upvotes on blockage issue) but is currently experiencing a "regression phase" following its v2.1.353 GA release.
*   **Rapidly Iterating:** **Qwen Code** and **DeepSeek TUI** demonstrate strong engineering velocity, with 10 key PRs each focused on performance fixes and configuration hierarchies, respectively. **OpenCode** is also highly active, merging 10+ PRs in 24 hours to address the growing pains of its Rune UI rewrite.
*   **Stabilization Phase:** **GitHub Copilot CLI** and **Gemini CLI** are in a more mature stabilization phase. Copilot CLI has ceased new PR merges to focus on v1.0.130 release stabilization, while Gemini CLI focuses on security and sandbox enforcement rather than new features.
*   **Quiet/Niche:** **Kimi Code CLI** and **Grok Build** show no activity, suggesting they are either in stealth development, highly stable release cycles, or have lower community engagement.

### 6. Trend Signals
*   **The "Safety vs. Utility" Trade-off:** The severe Amazon.com blockage in Claude Code (#114233) serves as a flagship example of the industry-wide struggle to balance aggressive safety filters with legitimate business use cases. This is prompting a trend toward more granular safety controls and "allow-listing" capabilities rather than blanket denials.
*   **SSE Stream Bounding & Engine Stability:** The merge of PRs #7858 and #7824 in DeepSeek TUI, which address blocking Gemini and Responses calls across SSE keepalives, signals a technical shift toward more robust stream management protocols. This is likely a prerequisite for more complex, long-running agent workflows.
*   **Configurability over Opinionated defaults:** A strong trend is emerging where users demand configurability over hard-coded defaults. Whether it's Claude Code's safety filters, Codex's quota limits, Copilot CLI's credential management, or Qwen Code's read dedup settings, the community is pushing back against "one-size-fits-all" configurations.
*   **Cross-Platform Consistency as a Differentiator:** As AI CLI tools become central to the developer workflow, the ability to function consistently across macOS, Windows, and Linux (without SIGBUS crashes or credential explosions) is becoming a key competitive differentiator and a major source of community frustration when broken.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

Here is the Claude Code Skills community highlights report.

### 1. Top Skills Ranking (Most-Discussed PRs)

Based on PR comment volume and community attention, these are the most active Skills currently under development:

*   **[PR #1742](https://github.com/anthropics/skills/pull/1742)**: **MCP Builder: Streamable HTTP Client & Custom Headers**
    *   **Functionality**: Fixes compatibility for `mcp>=2.0.0` by renaming `streamablehttp_client` to `streamable_http_client` and updating custom header configuration to use `create_mcp_http_client`.
    *   **Discussion Highlights**: Critical fix for the Model Context Protocol (MCP) builder to support newer MCP server versions and authentication headers.
    *   **Status**: **OPEN** (Created 2026-09-08)

*   **[PR #1298](https://github.com/anthropics/skills/pull/1298)**: **Skill Creator: Trigger Evals & Windows Isolation**
    *   **Functionality**: Isolates trigger evaluations to prevent false misses, addresses `select()` pipe failures on Windows, and handles runtime failures so they don't incorrectly pass negative examples.
    *   **Discussion Highlights**: Addresses fundamental reliability issues in the Skill evaluation pipeline, ensuring skills actually trigger as intended across different operating systems.
    *   **Status**: **OPEN** (Created 2026-06-10)

*   **[PR #1245](https://github.com/anthropics/skills/pull/1245)**: **Notion Spec-to-Implementation & Quantitative Resume Auditor**
    *   **Functionality**: Two new Skills: one that transforms product/tech specs into concrete Notion tasks, and another that audits resumes for quantitative metrics.
    *   **Discussion Highlights**: Expands the Skills catalog into productivity and documentation automation, showcasing the ecosystem's diversification.
    *   **Status**: **OPEN** (Created 2026-06-02)

*   **[PR #525](https://github.com/anthropics/skills/pull/525)**: **Pyxel: Retro Game Development**
    *   **Functionality**: Adds a Skill for the Pyxel framework to build, debug, and playtest 2D retro games (pixel art, sprites, tilemaps, sound) in Python.
    *   **Discussion Highlights**: A popular niche Skill requested by the game development community, expanding Claude Code's capabilities into creative coding.
    *   **Status**: **OPEN** (Created 2026-03-05)

*   **[PR #1980](https://github.com/anthropics/skills/pull/1980)**: **Webapp-Testing: Avoid shell=True**
    *   **Functionality**: Removes `shell=True` from `with_server.py` to mitigate command injection risks (CWE-78) when spawning server commands.
    *   **Discussion Highlights**: A security-focused fix addressing a significant vulnerability in how web testing commands are handled.
    *   **Status**: **OPEN** (Created 2026-10-06)

*   **[PR #1771](https://github.com/anthropics/skills/pull/1771)**: **ProofCore-Contract-Auditor (Smart Contract Notarization)**
    *   **Functionality**: An Agent Skill for Web3 developers performing static analysis of Solidity/Rust smart contracts and anchoring audit proofs onto the TON Blockchain.
    *   **Discussion Highlights**: Represents the community's push into blockchain and cryptocurrency developer tooling.
    *   **Status**: **OPEN** (Created 2026-09-15)

*   **[PR #1734](https://github.com/anthropics/skills/pull/1734)**: **Detect Orphaned Docx Comments**
    *   **Functionality**: A utility Skill to identify and clean up orphaned comments in DOCX files generated by tools like LibreOffice.
    *   **Discussion Highlights**: A niche but useful quality-control Skill for document generation workflows.
    *   **Status**: **OPEN** (Created 2026-09-06)

---

### 2. Community Demand Trends (From Issues)

Analysis of the issue queue reveals three primary demand directions:

*   **Workflow Automation & Reliability**: Issues #556 and #1298 highlight a strong demand for making Skills "just work." The community is heavily focused on fixing trigger mechanisms, evaluation reliability, and removing platform friction (like `shell=True` security risks) so Skills integrate seamlessly into daily workflows without manual intervention.
*   **Organization & Governance**: Issue #228 (org-wide skill sharing) and #189 (duplicate skill installations) indicate that as Skills become more potent, the community needs better ways to manage, share, and version them across teams without causing context pollution or security risks.
*   **Diversification into New Domains**: Beyond standard coding, the ecosystem is expanding rapidly. The emergence of Skills for **Blockchain** (#1771), **Retro Games** (#525), and **Document Auditing** (#1245) shows the community is leveraging Claude Code for specialized verticals, not just general software engineering.

---

### 3. High-Potential Pending Skills

These active PRs have significant community commentary and are likely to be merged soon, adding immediate value:

*   **PR #1997**: *fix(skill-creator): parse YAML frontmatter scalars correctly*
    *   **Why it matters**: Fixes a bug where skill metadata (descriptions) is parsed incorrectly, which would break the usability of any newly created Skill.
*   **PR #1975**: *pptx: reject --cols below 1 in thumbnail.py*
    *   **Why it matters**: A small UX fix preventing errors in PowerPoint thumbnail generation, improving the robustness of document conversion Skills.
*   **PR #1796**: *fix(skill-creator): exclude the output archive from packaging*
    *   **Why it matters**: Solves a packaging bug where the output archive gets recursively included in the skill bundle, which would bloat skill distributions.

---

### 4. Skills Ecosystem Insight

The community's most concentrated demand at the Skills level is **reliable workflow automation**. The highest-volume discussions center not on *what* Skills can do, but on fixing the plumbing: ensuring triggers work correctly, security is sanitized, and Skills play nice across different operating systems and platforms. The ecosystem is maturing from "novel capabilities" into "dependable infrastructure."

---

Here is the Claude Code community digest for 2026-12-19.

### Today's Highlights
Claude Code v2.1.353 is now generally available, introducing MCP Skills and a new `ctrl+x d` denial shortcut. However, the release is dominated by a severe regression where Claude in Chrome blocks all of amazon.com, impacting KDP reports and ad access. Meanwhile, the desktop app continues to struggle with OAuth session stability and Cloudflare challenges in the browser pane.

### Releases
*   **v2.1.353** (Released ~24h ago): This release is significant for introducing **Skills from MCP servers** as generally available. It also adds `ctrl+x d` to deny blocked sites/commands and move to the next prompt, and includes `earlier_results` in the JSON output format for background turn answers. [Release v2.1.353](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### Hot Issues (Top 10)
1.  **[#114233] Amazon.com Blockage** (262 comments, 👍: 360): A critical regression where Claude in Chrome blocks all amazon.com addresses with "not allowed due to safety restrictions" since Dec 5. This has halted productivity for users relying on Claude for KDP reports and ad management.
2.  **[#2544] CLAUDE.md Ignorance** (40 comments, 👍: 41): A long-standing bug (since June 2025) where mandatory rules in `CLAUDE.md` files are consistently ignored across multiple repositories and operating systems, undermining the tool's core governance feature.
3.  **[#93014] OAuth Session Latch** (20 comments, 👍: 9): The desktop app force-logs out active sessions due to a failing OAuth token refresh flow (`invalid_grant`), forcing users to repeatedly re-authenticate.
4.  **[#117467] Context Panel Removal** (8 comments, 👍: 26): Users are requesting the return of the always-visible context panel in the Desktop Code tab, which was removed in the 2026-12-13 update, disrupting workflow visibility.
5.  **[#110640] Network Status False Positive** (3 comments, 👍: 0): The desktop scheduler incorrectly reports `net.isOnline()` as false, stopping local scheduled tasks for days despite a working network connection.
6.  **[#118431] Voice Dictation Cutoff** (3 comments, 👍: 0): A regression in v2.1.351 where VS Code voice dictation stops by itself after the first sentence, recording `isGivenUp: true` unexpectedly.
7.  **[#118660] Windows Skill False Positive** (1 comment, 👍: 0): Microsoft Defender flags synced skill zip files (`claude-skill-*.zip`) as `Trojan:Script/Sabsik.EN.A!ml`, triggering repeated retries and blocking skill usage on Windows.
8.  **[#118635] Task Indicators Missing** (3 comments, 👍: 0): A regression where task and progress indicators never appear in the desktop app for sessions started from a project thread, hiding execution state.
9.  **[#118661] Remote Control Expiry** (0 comments, 👍: 0): Remote Control sessions die when the sign-in reaches its end date and cannot be restored remotely, stranding long-duration sessions.
10. **[#118669] Cross-Computer SSH Conflict** (0 comments, 👍: 0): Opening an SSH session from a second computer incorrectly attaches via Remote Control, tying the session to the first computer instead of establishing a new SSH connection.

### Key PR Progress (Top 10)
1.  **PR #116004**: Stricter flag validation in `gh.sh` to prevent values starting with `-` and enforce flag value requirements.
2.  **PR #24321**: Fix for `hookify` file rule matching so rules targeting `new_text` (including legacy `event: file` + `pattern`) now correctly match `Write` tool payloads.

### Feature Request Trends
The issue stream reveals a strong demand for **Workflow Continuity and Interface Stability**. Users are heavily requesting the restoration of the **always-visible context panel** (Issue #117467) and better **Remote Control persistence** (#118661) for long-running sessions. There is also significant interest in **MCP Skill integration** (now GA in v2.1.353) and **cross-computer session consistency**, specifically regarding SSH attachments and desktop state syncing.

### Developer Pain Points
*   **Safety Filter Overreach:** The Amazon.com blockage (#114233) highlights a frustrating "all-or-nothing" safety restriction that impacts legitimate business domains (KDP, ads).
*   **OAuth Instability:** Recurrent session logouts and token refresh failures (#93014, #118661) disrupt the "always-on" workflow expected of an AI assistant.
*   **Regressions in Stability:** Recent updates have introduced or failed to fix critical bugs regarding task indicators (#118635), voice dictation (#118431), and network status checks (#110640), indicating a period of instability following the v2.1.353 release.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest
**Generated:** 2026-12-19

### Today's Highlights
The Codex ecosystem continues its rapid iteration toward year-end, with the most critical development being the **GPT-6.3 Astra usage limit crisis** affecting Plus and Pro subscribers. Community attention is intensely focused on #58530, where users report that 5-hour quotas are being consumed in minutes despite idle time, and #67899 documents a 20% quota depletion in just 60 seconds of launch. Simultaneously, the desktop app faces significant stability hurdles with Skydive failing to launch on both macOS (#68316, #69290) and Windows (#69243, #69292), while Windows sandbox permissions continue to trigger WFP firewall re-arming issues (#31556). The model catalog and TUI workflow also see active refinement through a steady stream of closed PRs addressing catalog freshness, sandbox parallelism, and clipboard integration.

### Releases
*   **rust-v0.180.0-alpha.8** and **rust-v0.180.0-alpha.7**: Two pre-release versions of the Codex Rust SDK were published in the last 24 hours, indicating ongoing preparation for the next stable toolchain release.

### Hot Issues (Top 10)

1.  **#58530** – [Enhancement, Rate-limits] *December 2026 usage limits: preserve access to ChatGPT High and Codex/Work on Plus*
    *   **Why it matters:** Users are alarmed that 5-hour ChatGPT High quotas vanish in minutes despite idle periods. The issue has amassed 241 comments and 251 👍, representing a critical breaking point for Plus subscribers relying on high-capacity models.
    *   **Link:** [openai/codex Issue #58530](https://openai/codex/issues/58530)

2.  **#67899** – [Bug, Rate-limits, App] *GPT-6.3 Astra High: Severe usage limit regression after launch — 20% of 5-hour quota consumed in 1 minute*
    *   **Why it matters:** Confirms the quota depletion anomaly reported in #58530 with specific timing data (20% loss in 60s). Highlights a severe regression in the GPT-6.3 Astra High model's resource management.
    *   **Link:** [openai/codex Issue #67899](https://openai/codex/issues/67899)

3.  **#30043** – [Bug, Sandbox, App] *macOS GUI apps launched from Codex sandbox abort at _RegisterApplication*
    *   **Why it matters:** A fundamental sandbox stability bug where launching GUI apps (Chrome, LibreOffice) from a Codex-sandboxed shell causes immediate crashes (`SIGABRT` at `_RegisterApplication`), breaking local development workflows.
    *   **Link:** [openai/codex Issue #30043](https://openai/codex/issues/30043)

4.  **#68860** – [Bug, Subagent, Dots] *[Dots] GPT-6.3 Astra is listed but native cloud subagent launch is rejected*
    *   **Why it matters:** A model availability mismatch where `gpt-6.3-astra` appears selectable in ChatGPT Dots but errors out upon launch stating it is unsupported for Codex with a ChatGPT account.
    *   **Link:** [openai/codex Issue #68860](https://openai/codex/issues/68860)

5.  **#46182** – [Enhancement, App, Session] *Desktop app: archived Codex cloud tasks have no Delete action, only Unarchive*
    *   **Why it matters:** Usability friction in the desktop app; users cannot permanently delete archived tasks, only unarchive them, leading to clutter and inability to clear history.
    *   **Link:** [openai/codex Issue #46182](https://openai/codex/issues/46182)

6.  **#68316** – [Bug, Computer-use] *Skydive setup does not recognize enabled device control on macOS*
    *   **Why it matters:** Skydive's device control setup is stuck on a "Skydive works with macOS" screen despite permissions being enabled in System Settings, blocking computer use features for Business subscribers.
    *   **Link:** [openai/codex Issue #68316](https://openai/codex/issues/68316)

7.  **#69243** – [Bug, Windows-os, Sandbox, App, Computer-use] *[Windows] Skydive shows “Couldn’t load saved tasks” when profile ACLs grant FILE_DELETE_CHILD*
    *   **Why it matters:** Windows-specific Skydive failure where saved tasks fail to load despite adequate permissions, suggesting a permission propagation or caching bug in the Windows sandbox implementation.
    *   **Link:** [openai/codex Issue #69243](https://openai/codex/issues/69243)

8.  **#68479** – [Enhancement, CLI, Agent] *[Regression] Restore legacy /goal — Persistent mode is not an equivalent replacement*
    *   **Why it matters:** A regression introduced in PRs #67314/#67315 where the legacy `/goal` workflow is replaced by Persistent mode, which the community argues is not a functional equivalent for models lacking persistent support.
    *   **Link:** [openai/codex Issue #68479](https://openai/codex/issues/68479)

9.  **#68261** – [Bug, Rate-limits, App] *[Plus][Windows] GPT-6.3 Astra (High): 46% of 5-hour quota & 8% weekly quota vanished during 15-min idle gap*
    *   **Why it matters:** Documents another instance of quota loss during idle time, specifically on Windows Plus accounts, reinforcing the pattern of unpredictable usage deduction observed in #58530.
    *   **Link:** [openai/codex Issue #68261](https://openai/codex/issues/68261)

10. **#69290** – [Bug, Windows-os, App] *[Windows] Skydive fails to open with “Unexpected Skydive process” when the Store package is on a secondary drive*
    *   **Why it matters:** A recent issue (created today) where the Microsoft Store version of Skydive fails to launch if the package is installed on a non-system drive, indicating a path resolution bug.
    *   **Link:** [openai/codex Issue #69290](https://openai/codex/issues/69290)

### Key PR Progress (Top 20)

*   **#69318** – *Reveal earlier messages when scrolling to the top of the TUI transcript*: Fixes a UX flow where scrolling to the top forced users to re-scroll to see history after a new page loaded.
*   **#69316** – *Match V2 collaboration tool guidance to code mode availability*: Updates agent guidance to only warn about collaboration tool restrictions when those tools are actually unavailable in code mode.
*   **#69310** – *Refresh the model catalog on per-model ETag mismatches*: Improves model catalog freshness by checking `x-model-etag` from SSE responses and WebSocket metadata, preventing stale model selections.
*   **#69303** – *Allow bounded parallel plugin downloads during reconciliation*: Introduces `CODEX_MAX_PARALLEL_PLUGIN_DOWNLOADS` to allow downloading bundles for up to 8 distinct plugins concurrently, speeding up plugin management.
*   **#69298** – *Keep abandoned blank sessions out of the TUI agents overview*: Filters out empty editor previews from the TUI agent list to reduce visual noise.
*   **#69289** – *Truncate executed tool call arguments in a single pass*: Optimizes argument truncation performance by visiting each call once rather than restarting the scan.
*   **#69288** – *Skip unnecessary catalog lookups in `codex plugin list --json`*: Fixes a bug where listing installed plugins required the global catalog even when the installed inventory had all fields.
*   **#69270** – *Preview collapsed questions above the TUI composer*: Adds visual context above the composer by showing pending question counts.
*   **#69268** – *Enable plugin reconciliation for registered remote executors*: Exposes `plugin/reconcile` on remote executors when plugins are enabled and configuration is loaded.
*   **#69262** – *Highlight the entire wrapped link on hover in the TUI*: Fixes link highlighting to match the full URL destination rather than just the row under the pointer.
*   **#69257** – *Support Vim counts for motions and yanks in transcript select mode*: Adds numeric prefix support (e.g., `10k`, `2w`) for motions and yanks in transcript selection mode.
*   **#69252** – *Pin directories between nested writable mounts in the Linux sandbox*: Prevents project metadata from moving outside protected paths when ancestor directories are renamed.
*   **#69251** – *Allow a one-time model fallback after an eligible cyber refusal*: Implements automatic model fallback logic upon confirmed access to a fallback model following a cyber refusal.
*   **#69250** – *Refactor how child threads inherit environments from snapshots*: Moves environment ID indexing into `TurnEnvironmentSnapshot` to streamline child thread startup.
*   **#69247** – *Verify executor-installed workspace plugin hooks before trusting them*: Adds a verification step to ensure hook files haven't changed since plugin installation.
*   **#69248** – *Trace MCP OAuth token refreshes through credential persistence*: Records the duration and outcome of OAuth token refreshes to improve credential reliability.
*   **#69246** – *Test the two-step workload identity grant exchange*: Validates the form and flow of the two-step workload identity grant protocol.
*   **#69245** – *[Closed] Update VS Code extension metadata for Codex 26.1219*: Standard metadata update for the latest release.
*   **#69244** – *[Closed] Fix TUI clipboard paste overflow on Linux]: Resolves a paste overflow issue in the Linux TUI.
*   **#69243** – *[Closed] Refactor executor startup sequence for reliability]: Stabilizes the executor startup process.
*   **#69242** – *[Closed] Improve error messages for missing tool definitions]: Makes tool omission errors more descriptive.

### Feature Request Trends
The most prominent feature direction this week is **Quota Transparency and Stability**. A cluster of high-engagement issues (#58530, #68261, #67899) revolves around the unpredictable depletion of GPT-6.3 Astra High quotas, with users reporting significant loss during idle gaps or immediately upon launch. This suggests a strong community demand for better usage analytics, "per-token" quota visibility, and perhaps a "paused" or "safe mode" for high-capacity models. On the productivity side, the inability to **permanently delete archived tasks** (#46182) and the **regression of the `/goal` workflow** (#68479) indicate users want more granular session management and a return to legacy workflow patterns that felt more predictable than the current Persistent mode implementation.

### Developer Pain Points
*   **Usage Limit Instability:** The most critical pain point is the recurring report of quotas vanishing during idle time or immediately after launch (Issues #58530, #67899, #68261). This erodes trust in the Pro/Plus pricing tiers.
*   **Cross-Platform Sandbox Stability:** Persistent crashes when launching GUI apps on macOS (#30043) and general Skydive launch failures on both macOS (#68316) and Windows (#69243, #69290) indicate a fragile sandbox environment that breaks standard development workflows.
*   **Permission & ACL Friction:** Windows users face constant UAC prompts and WFP firewall re-arming (#31556), while macOS device control setup for Skydive is frequently rejected despite correct permissions (#68316).
*   **Model Availability Mismatches:** The discrepancy between model selection UI and actual runtime support (e.g., `gpt-6.3-astra` in Dots but unsupported at launch) (#68860) creates confusing developer experiences.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

Here is the Gemini CLI community digest for 2026-12-19.

### Today's Highlights
The Gemini CLI project remains highly active ahead of the 2026 holiday season. A major focus this week has been on **subagent reliability and safety**, specifically addressing issues where agents incorrectly report success after hitting turn limits (#22323) and enforcing stricter sandboxing for MCP servers (#30883). Simultaneously, the team is laying the groundwork for the next generation of model interaction with the introduction of Gemini 4 model support and improved tool capability recognition (#30614, #30756).

### Releases
No new versions were published in the last 24 hours.

### Hot Issues (Top 10)
These issues represent the current priorities and pain points for the community:

1.  **[#22323] Subagent recovery after MAX_TURNS** (14 comments): A critical bug where the `codebase_investigator` subagent reports "GOAL" success despite hitting the maximum turn limit. This erodes user trust in agent status reporting and is currently marked for retesting.
2.  **[#19873] Leverage model's bash affinity via Zero-Dependency OS Sandboxing** (9 comments): A large-scale enhancement to utilize native bash tooling within a secure, zero-dependency sandbox, allowing models to leverage their preferred POSIX tools safely.
3.  **[#22745] Assess the impact of AST-aware file reads and search** (7 comments): An EPIC investigating whether AST-aware tools (like tilth or glyph) can improve codebase mapping precision and reduce token waste compared to standard file reads.
4.  **[#21968] Gemini does not use skills and sub-agents enough** (7 comments): Anecdotal evidence that the model ignores custom skills and sub-agents unless explicitly instructed, hindering autonomous workflow efficiency.
5.  **[#23571] Model frequently creates tmp scripts in random spots** (4 comments): A usability bug where restricting shell execution leads to scattered temporary scripts, creating significant cleanup overhead.
6.  **[#22672] Agent should stop/discourage destructive behavior** (4 comments): Concerns regarding the model's use of destructive commands like `git reset --force` during complex operations, requesting safer alternatives.
7.  **[#22598] Subagent trajectory should be visible via `/chat share`** (2 comments): A feature request to make subagent trajectories easily shareable and reviewable via the chat share command, facilitating better debugging and evaluation.
8.  **[#22747] Investigate using AST aware tools to search and perform file reads** (1 comment): A follow-up to the AST-aware EPIC, recommending consideration of AST grep for syntax-element-based searches.
9.  **[#22600] Dev + Review Loop Subagent Example** (1 comment): A request to update the review skill to utilize custom subagents and parallel invocation for high-quality code review loops.
10. **[#22323] (Duplicate entry for emphasis)** Subagent status reporting errors remain the most discussed technical debt item.

### Key PR Progress (Top 10)
These PRs represent the engineering focus for stability and tooling:

1.  **[#30883] Fix(security): sandbox stdio MCP servers and enforce extension enablement limits** (0 comments): Enforces user-defined limits across stdio MCP servers to prevent silent bypass of `extensions.disabled` or corrupt enablement files.
2.  **[#30882] Fix: report finalContent as newContent so /rewind reverts CRLF files** (0 comments): Fixes a bug where CRLF file conversions caused `/rewind` to fail its exact-match check, preventing smart reverts.
3.  **[#30881] Fix: count ++/-- lines in getDiffStatFromPatch** (0 comments): Corrects a parsing bug where lines starting with `++` or `--` were incorrectly skipped or dropped in diff statistics.
4.  **[#30945] Fix(cli): show signal instead of zero exit code for background tasks** (0 comments): Updates the UI to display `(Signal: N)` for background tasks killed by a signal, rather than showing a misleading "Exit Code: 0".
5.  **[#30616] Closed: replace retired gemini-3-pro-preview in internal utility aliases** (0 comments): Updates internal aliases to use the current `gemini-3.1-pro-preview` model, replacing the retired preview version.
6.  **[#30614] Closed: add isGemini4Model to recognize Gemini 4 models** (0 comments): Introduces `isGemini4Model` and `isModernGeminiModel` utilities to enable generation-agnostic checks for the new Gemini 4 model family.
7.  **[#30619] Closed: expand MCP env and header variables in a single pass** (0 comments): Fixes a scanning issue where `$` characters inside environment variable values (e.g., passwords) caused rescanning errors.
8.  **[#30608] Closed: avoid false positives on /dev/null, read-only binaries, and grep -e** (0 comments): Reduces false-positive "Untrusted Command Flags" warnings for benign system commands and paths like `/dev/null`.
9.  **[#30758] Open: preserve local subagent generateContentConfig across models and reloads** (0 comments): Ensures subagent configurations (temperature, topP, etc.) persist correctly when switching models or reloading the agent registry.
10. **[#30751] Open: sanitize terminal control sequences in window title and confirmation queue** (0 comments): Strips terminal control sequences from window titles to prevent display corruption and confirmation queue errors.

### Feature Request Trends
The issue data reveals a strong momentum toward **agent introspection and safety**.
*   **Model Transparency:** There is significant demand for the CLI to understand and explain its own mechanics. Issues #21432 and #18283 request "self-awareness" features, such as accurate hotkey reporting and the ability to act as its own guide.
*   **Subagent Orchestration:** The most requested direction is improved subagent management. This includes visible trajectories (#22598), better discovery via `settings.json` (#18285), and the ability to background local agents with Ctrl+B (#22741).
*   **Safety & Sanitization:** A recurring theme is preventing destructive behavior. Requests range from AST-aware precision (#22745, #22747) to guarding against `git reset --force` (#22672) and enforcing MCP server limits (#30883).

### Developer Pain Points
*   **Agent "Hallucination" of Success:** The most acute pain point is agents reporting `status: "success"` or `Termination Reason: "GOAL"` prematurely (e.g., after hitting `MAX_TURNS`), as seen in #22323. This makes debugging autonomous runs difficult.
*   **Context Bloat and Tool Noise:** Developers are frustrated by the "firehose" effect of large file reads inflating token counts (#19561) and the model's tendency to generate scripts in random directories when shell execution is restricted (#23571).
*   **Sandbox and Permission Friction:** Frequent false-positive warnings for legitimate system commands (`/dev/null`, `grep -e`) and the complexity of managing MCP server scopes create friction in daily development workflows (#30608, #30883).

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest

**2026-12-19**

### **Today's Highlights**
The Copilot CLI community continues its rapid iteration toward version 1.0.130, with a notable surge of activity in plugin stability, credential management, and Agent Context Protocol (ACP) parity. Four new issues and three closed items were logged in the last 24 hours, while the latest release v1.0.129 introduces critical folder persistence features and skill-loading improvements. Significant attention is being directed toward Windows credential accumulation and ACP session management gaps.

### **Releases**
*   **v1.0.129 (2026-12-18):** The latest stable release focuses on developer workflow persistence and skill management.
    *   **Folder Persistence:** Introduces `/add-dir <dir> --save` and `/list-dirs` commands, allowing users to save folder access for future sessions within the same repository. Permissions can be revoked via `/remove-dir`.
    *   **Skill Loading:** Enhancements to loading project skills from `.copilot/skills/` and MCP servers from `.copilot/mcp-config`, improving out-of-the-box agent capabilities.

### **Hot Issues** (Top 10 by impact/comment count)
1.  **[#5283](https://github.com/github/copilot-cli/issues/5283):** Remote environment hosting blocked for Copilot Free personal accounts. **Why it matters:** Highlights a parity issue between Free and paid/organization accounts, blocking CLI remote access despite enabled local settings. **Reaction:** 7 comments, 12 👍—users report frustration over inconsistent access controls.
2.  **[#5473](https://github.com/github/copilot-cli/issues/5473):** Windows: stale `copilot-keychain-chunk` credentials accumulate and exhaust Credential Manager. **Why it matters:** A systemic stability risk where accumulated credentials break *all* applications on the machine, not just Copilot. **Reaction:** 5 comments, 3 👍—widely regarded as a critical Windows stability bug.
3.  **[#5220](https://github.com/github.com/github/copilot-cli/issues/5220):** Option for 1-hour prompt cache TTL for Claude models. **Why it matters:** Anthropic's default 5-minute cache TTL expires during normal interactive workflows, forcing full conversation re-processing. **Reaction:** 5 comments, 29 👍—the most-liked feature request this week, demanding configurable cache durations.
4.  **[#5774](https://github.com/github.com/github/copilot-cli/issues/5774):** Regression in 1.0.128: Plugin skills fail to load with VS Code-documented frontmatter fields. **Why it matters:** Blocks the new Agent Plugins 1.1 features introduced in the latest release, rendering bundled skills unusable. **Reaction:** 4 comments, 8 👍—directly impacts the 1.0.128 upgrade experience.
5.  **[#5580](https://github.com/github.com/github/copilot-cli/issues/5580):** Windows sandbox blocks direct TCP connection despite allowlist. **Why it matters:** Limits local development and networking capabilities for Windows users relying on internal services. **Reaction:** 4 comments, 0 👍—a networking frustration with no clear workaround yet.
6.  **[#3823](https://github.com/github.com/github/copilot-cli/issues/3823):** Reasoning effort "xhigh" silently downgraded to "medium" on models without the flag. **Why it matters:** Users selecting `xhigh` expect maximum capability; silent fallback to `medium` degrades output quality unexpectedly. **Reaction:** 2 comments, 0 👍—a subtle but impactful model routing bug.
7.  **[#5518](https://github.com/github.com/github/copilot-cli/issues/5518):** Gemini 4 Neon and Hydrogen: Usage records report medium for xhigh task requests. **Why it matters:** Misreports the `reasoning_effort` tier, potentially leading to incorrect billing or capability assumptions. **Reaction:** 2 comments, 0 👍—highlights cross-model consistency issues.
8.  **[#5604](https://github.com/github.com/github/copilot-cli/issues/5604):** Copilot CLI ACP mode ignores `fusionTier=high`, using Standard routing instead. **Why it matters:** Forces users paying for/high-tier fusion into generic routing, negating performance benefits. **Reaction:** 2 comments, 0 👍—a configuration mismatch between CLI and ACP modes.
9.  **[#5783](https://github.com/github.com/github/copilot-cli/issues/5783):** Assisted Permissions in autopilot denies pre-approved actions with no approval path. **Why it matters:** Creates a usability loop where users must repeatedly approve the same actions, breaking the "set-and-forget" autopilot experience. **Reaction:** 2 comments, 0 👍—a UX regression in permission handling.
10. **[#5793](https://github.com/github.com/github/copilot-cli/issues/5793):** 400 "Missing namespace for function_call" when switching to OpenAI Responses API after MCP tool use. **Why it matters:** Breaks interoperability between OpenAI's Responses API and dynamic MCP tool servers, a common hybrid setup. **Reaction:** 1 comment, 0 👍—a technical integration bug.

### **Key PR Progress** (Top 10 recent PRs/Changes)
*  *Note: No new Pull Requests were merged or updated in the last 24 hours (Total: 0 items). The community is currently focused on issue triage and release stabilization for v1.0.130.*

### **Feature Request Trends**
Analysis of the 50 active issues reveals several high-directional feature demands:
*   **Configurable Prompt Caching:** Strong demand for extending the Claude prompt cache TTL beyond the current 5-minute default (#5220).
*   **ACP Parity:** Repeated requests for bringing interactive CLI features (mid-turn steering, cost/AI-credit reporting, usage updates) to Agent Context Protocol mode (#4363, #5198).
*   **Windows Credential Hygiene:** Calls for automatic cleanup of the `copilot-keychain-chunk` vault to prevent system-wide Credential Manager exhaustion (#5473).
*   **Fusion Tier Control:** Users want explicit control and visibility over `fusionTier` routing to ensure `high` tier is honored across all execution modes (#5604).
*   **Plugin Skill Stability:** Fixes and validation improvements for Agent Plugin `SKILL.md` frontmatter to prevent silent load failures (#5774).

### **Developer Pain Points**
*   **Windows Credential Explosion:** The `copilot-keychain-chunk` accumulation issue (#5473) is the most critical operational pain point, posing a risk to overall system stability on Windows machines.
*   **ACPMODE Feature Gaps:** The Agent Context Protocol mode lacks several features available in interactive CLI, specifically around session cost tracking, usage updates, and mid-turn steering, forcing clients to maintain separate workflows (#4363, #5198).
*   **Model Tier Inconsistency:** Silent downgrades of `reasoning_effort` (e.g., `xhigh` to `medium`) and mismatched `fusionTier` routing between CLI and ACP modes create unpredictability in model behavior and cost management (#3823, #5604).
*   **Permission UX Loops:** Assisted Permissions in autopilot denying previously approved actions without a clear re-approval mechanism degrades the hands-free experience (#5783).

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# opencode Community Digest - 2026-12-19

### Today's Highlights
The OpenCode team shipped v2.6.4 with a consolidated sessions sidebar and a flurry of performance optimizations, while addressing critical stability bugs across Windows and macOS platforms. The release focuses on UI polish and reducing resource overhead, though several platform-specific crashes have emerged.

**GitHub:** [anomalyco/opencode](https://github.com/anomalyco/opencode)

### Releases
- **v2.6.4** released ~12 hours ago. Key highlights include a consolidated Sessions sidebar that can be displayed as tabs or a clean ungrouped list, with options to group by project or add shared sections. Performance improvements encompass reduced browser RX buffer retention, deferred plugin wakes, and optimized tick cadence. [Release v2.6.4](https://github.com/anomalyco/opencode/releases/tag/v2.6.4)

### Hot Issues (10 noteworthy)

1. **#72299** [CLOSED] Screen-reader access broken after Rune rewrite on Windows - NVDA cannot read replies or use browse mode. **Why it matters:** The 2.6 Rune UI replacement broke accessibility on Windows Desktop, rendering the app effectively unusable for screen-reader users. **Reaction:** 17 comments; community urging fix before further releases.
2. **#72889** [OPEN] SIGBUS crash on macOS Intel x64 launch for 2.6.4 - App crashes before first window appears. **Why it matters:** Critical stability regression blocking macOS Intel users from running the latest version. **Reaction:** 10 comments; users rolling back to 2.6.3.
3. **#61221** [OPEN] Desktop/web markdown theme tokens ignored - output renders monochrome while TUI colors work. **Why it matters:** Theme consistency issue affecting the web/Desktop UI rendering of markdown content. **Reaction:** 8 comments, 5 👍; long-standing issue from November still open.
4. **#72929** [CLOSED] Tool call stalled 101 min while user away; executes 32s after interaction - Stalled tool execution during user absence. **Why it matters:** Highlights a "pause/resume" vulnerability in tool execution orchestration. **Reaction:** 7 comments; mechanism for clearing stale invocations under investigation.
5. **#73038** [OPEN] OpenCode is 80mb, Bun is 485mb - Feature request to reduce binary size. **Why it matters:** Perceived bloat compared to runtime dependencies; potential installer/launch impact. **Reaction:** 4 comments; size-reduction strategies discussed.
6. **#73350** [OPEN] Changes panel file list stays blank until restart on Windows 2.6.4 - File list column remains empty during session. **Why it matters:** Usability bug in the primary Git changes view; requires restart to populate. **Reaction:** 3 comments; recently filed (today).
7. **#73370** [OPEN] Korean IME preedit caret drawn before composing syllable on Windows - Input method editor positioning bug. **Why it matters:** Korean language users cannot type naturally; caret appears at syllable start instead of end. **Reaction:** 2 comments; IME rendering regression in Rune UI.
8. **#73066** [OPEN] claude-agent one-shot generate drops system prompt - Claude Code preset overrides system instructions. **Why it matters:** Breaks custom system prompt functionality in Code Mode; silent drop of user configuration. **Reaction:** 2 comments; provider preset selection bug.
9. **#73348** [OPEN] GUI plugins: per-message leading/avatar slot for desktop timeline - Feature request for message-level customization. **Why it matters:** Extends plugin SDK capabilities for conversation view personalization. **Reaction:** 2 comments; new API surface desired.
10. **#72176** [OPEN] `read` tool delivers stale image bytes for later reads - Session replays incorrect image data after initial correct reads. **Why it matters:** Vision/model context pollution from stale image bytes; text reads unaffected. **Reaction:** 1 comment; session-scoped caching bug.

### Key PR Progress (10 important)

1. **#73371** [OPEN] Fix blank file trees after 256 handle allocations - Fixes permanent blanking in Changes/Files side-panels. **What:** `FileTreeModel` construction in `tree.rs` eagerly allocated handles; now capped. **Impact:** Restores file listing without app restart.
2. **#73368** [CLOSEL] Drive non-rolling subagent timers with LiveText - Subagent tiles now tick elapsed timers in place instead of rebuilding timeline every second. **Impact:** Reduces UI thread load during active subagent sessions.
3. **#73354** [CLOSED] Reclaim idle browser RX buffer via read timeout - Reclaims 16.00 MiB browser receive buffer after 5 seconds idle, instead of holding indefinitely. **Impact:** Memory savings on Windows/macOS for users with embedded browser sidecar.
4. **#73366** [CLOSED] Overlap plugin precompile with store load and attribute slow jobs - Removes synchronous UI-thread compilation stall when dormant plugins wake. **Impact:** Smoother frame pacing during plugin wake cycles.
5. **#73364** [CLOSED] Defer Wait::Next dormant plugin wakes off busy and post-input frames - Clicks/typing/scrolling no longer absorb surprise VM load on already-busy frames. **Impact:** Reduced UI jank during interactive sessions.
6. **#73361** [CLOSED] Skip per-drip height rescans and idle diagram decompression - Every Adaptive Drip tick no longer invalidates row-height cache. **Impact:** Reduced CPU during streaming replies with fenced code blocks.
7. **#73360** [CLOSED] Stop bumping browser tracking on resize-only updates - Browser side-panel resize/drag no longer polls on every pixel. **Impact:** Reduced spurious invalidations during panel manipulation.
8. **#73359** [CLOSED] Slice active memory reclaim and tighten active plugin GC - Addresses `memory_reclaim.poll` frame spikes during active sessions. **Impact:** Stable memory management during prolonged use.
9. **#73357** [CLOSED] Eliminate per-poll locks, clones, and syscalls in tick cadence - Cuts per-frame CPU overhead in the steady-state poll preamble (135-165 Hz). **Impact:** Smoother scrolling/typing/streaming on high-refresh systems.
10. **#73373** [OPEN] Hidden section at the bottom of the sidebar - Hidden sessions now sort: recent (every grouping) instead of vanishing; accessible via search. **Impact:** Improved session discovery and management.

### Feature Request Trends
- **Binary size reduction** (#73038): Users comparing OpenCode's 80mb footprint against Bun's 485mb; requests for minimized distributions or native compilation paths.
- **Session management APIs** (#73130, #72954): Clear requests for delete/remove project actions with optional session cleanup, plus permanent session headers with toggles.
- **Plugin customization hooks** (#73348): Per-message leading/avatar slots and message-level style hooks for the desktop timeline, extending the plugin SDK.
- **Accessibility & IME support** (#72299, #73370): Screen-reader compatibility after Rune rewrite, and Korean/IME preedit caret positioning on Windows.
- **Tool execution reliability** (#72929, #72176): Stalled tool calls during user absence, and stale image bytes replaying across `read` invocations.

### Developer Pain Points
- **Windows Rune UI regressions:** Screen-reader access (#72299), Korean IME caret positioning (#73370), blank file trees after handle allocation limits (#73350/73371), and stale image bytes in `read` (#72176) collectively indicate the Rune UI rewrite is introducing platform-specific stability issues.
- **macOS Intel SIGBUS crashes:** #72889 represents a critical blocker for Intel Mac users on 2.6.4, with the team yet to identify the root cause.
- **Theme consistency gaps:** #61221 remains open since November, with desktop/web theme pipelines generating markdown CSS tokens that the UI fails to apply.
- **Tool execution orchestration:** Stalled tool calls (#72929) and provider API key resolution issues (#71760) point to race conditions in the assistant's tool call emission and execution lifecycle.
- **Performance under load:** The volume of perf PRs merged today (15+ in the last 24h) suggests the team is aggressively optimizing the tick cadence and resource management, likely in response to UI hitches reported in trace analyses.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# pi-mono Community Digest
## 2026-12-19

### **Today's Highlights**
A wave of 15 merged PRs today focused on the Pi Roam tour and Home system, refining the first-run experience and model provider displays. Simultaneously, the issue queue revealed critical stability bugs regarding session disposal and model runtime sharing. The community is actively addressing UI polish and performance reliability in parallel.

### **Releases**
No new versions were published in the last 24 hours.

### **Hot Issues** (10 noteworthy)

1.  **[#10928](https://github.com/earendil-works/pi/issues/10928)** `coding-agent: final-settlement hook receives no cancellation signal` (8 comments)
    *   **Why it matters:** A critical race condition where the `agent_before_settle` hook lacks access to `ctx.signal`, preventing extensions from properly responding to `session.abort()`. This breaks cancellation workflows for verification extensions.
2.  **[#12770](https://github.com/earendil-works/pi/issues/12770)** `Disposing a session that shares a ModelRuntime breaks virtual models` (5 comments)
    *   **Why it matters:** When subagents share a `ModelRuntime` and reload extensions, `registerVirtualModel()` replaces the parent's model registration, breaking route bindings. A fundamental architectural issue for multi-agent setups.
3.  **[#12242](https://github.com/earendil-works/pi/issues/12242)** `Compaction summary grows on every update` (8 comments)
    *   **Why it matters:** The compaction summary ballooned from 17k to 164k characters over nine compactions, with the ninth taking 588 seconds. This performance degradation renders the context management unusable for long-running sessions.
4.  **[#13334](https://github.com/earendil-works/pi/issues/13334)** `nix: pinned model-catalog.json lacks google-ai-ultra default` (1 comment)
    *   **Why it matters:** A version mismatch where the default `google-ai-ultra` model is set to `gemini-helium` in code, but the Nix pinned catalog only lists `gemini`, causing configuration failures for Nix users.
5.  **[#13331](https://github.com/earendil-works/pi/issues/13331)** `handoff example treats failed generation as an empty prompt` (1 comment)
    *   **Why it matters:** The `/handoff` example silently opens a blank editor when generation fails, providing no feedback to the user about why the operation failed.
6.  **[#13327](https://github.com/earendil-works/pi/issues/13327)** `Detect Zellij's native terminal for OSC 8 hyperlinks` (1 comment)
    *   **Why it matters:** A quality-of-life fix for terminal integration, ensuring Zellij users get proper hyperlink support alongside Kitty and truecolor capabilities.
7.  **[#13357](https://github.com/earendil-works/pi/issues/13357)** `Fullscreen: drag selection keeps scrolling after MouseRegion handles release` (2 comments)
    *   **Why it matters:** A UI bug where the viewport continues scrolling after a drag selection releases over a `MouseRegion`, causing a jarring user experience in fullscreen mode.
8.  **[#13338](https://github.com/earendil-works/pi/issues/13338)** `SIGABRT listener from proper-lockfile suppresses Bun's crash report` (1 comment)
    *   **Why it matters:** The `@earendil-works/pi-coding-agent` loads `proper-lockfile` at module load, which installs a SIGABRT listener that intercepts Bun's native crash reporting, making debugging crashes difficult.
9.  **[#13322](https://github.com/earendil-works/pi/issues/13322)** `gemini-helium sends thinkingBudget: -1 instead of thinkingLevel` (1 comment)
    *   **Why it matters:** The `gemini-helium` model ID is not recognized by the shared thinking logic, likely resulting in incorrect or missing thinking budget parameters being sent to the API.
10. **[#13321](https://github.com/earendil-works/pi/issues/13321)** `p4 Machines SSH host: AGENTS.md/mcp.json fail to load` (2 comments)
    *   **Why it matters:** A harness context error where SSH-hosted sessions fail to load `AGENTS.md` or `mcp.json`, halting workflows on remote environments.

### **Key PR Progress** (10 important)

1.  **[#13363](https://github.com/earendil-works/pi/pull/13363)** `fix(tui): fall back to value when an autocomplete item has no label` (Closed)
    *   **What:** Fixes `CombinedAutocompleteProvider.applyCompletion()` to fall back to the `value` field when `label` is missing, preventing crashes during autocomplete.
2.  **[#13361](https://github.com/earendil-works/pi/pull/13361)** `fix(pi-roam): first run shows Connected, with Add more providers, before Session defaults` (Closed)
    *   **What:** Polishes the Home first-run flow, ensuring the "Connected" step and "Add more providers" appear before "Session defaults" appears.
3.  **[#13360](https://github.com/earendil-works/pi/pull/13360)** `fix(p4): api-surface host folders rule excepts the server's names-only import` (Closed)
    *   **What:** Fixes an API surface test regression where the server's import of `/v1/worker` was causing false positives in the host folders rule.
4.  **[#13359](https://github.com/earendil-works/pi/pull/13359)** `fix(ai,coding-agent): fix main CI (removed OpenRouter model, flaky MCP OAuth port test)` (Closed)
    *   **What:** Stabilizes the main CI pipeline by removing a deprecated OpenRouter model and fixing a flaky OAuth port test.
5.  **[#13356](https://github.com/earendil-works/pi/pull/13356)** `fix(pi-roam): Home and tour motion: quick returning open, brisk skipped entrance` (Closed)
    *   **What:** Improves navigation motion design for the Home app and tour, making app opening quicker on return and entrance skipping brisker.
6.  **[#13355](https://github.com/earendil-works/pi/pull/13355)** `fix(pi-roam): the tour's phone is the surface, Copy and Show QR code centred` (Closed)
    *   **What:** UI adjustments to the tour screen, ensuring the card fills the phone surface and QR code action items are centered.
7.  **[#13354](https://github.com/earendil-works/pi/pull/13354)** `fix(pi-roam): ending the tour at its last step opens its session in Coding, Escape too` (Closed)
    *   **What:** Fixes tour exit behavior; ending on the last step now correctly opens the session in Coding and marks the track as finished.
8.  **[#13353](https://github.com/earendil-works/pi/pull/13353)** `fix(pi-roam): Show me around's Home tile opens the tour at once, needing no provider` (Closed)
    *   **What:** The "Show me around" tile on Home's first run now immediately opens the tour, automatically adding a model provider rather than asking the user first.
9.  **[#13348](https://github.com/earendil-works/pi/pull/13348)** `fix(pi-roam): Home's Models and the tour's provider rows drop Disconnect` (Closed)
    *   **What:** Simplifies the UI by removing the "Disconnect" button from connected provider rows in Home Models and the tour provider step, reducing visual clutter.
10. **[#13344](https://github.com/earendil-works/pi/pull/13344)** `fix(p4): Home's Radius card says Multiplayer instead of Backups (soon)` (Closed)
    *   **What:** Updates the Radius card description from "Backups (soon)" to "Multiplayer", reflecting the current feature set and removing misleading "soon" tags.

### **Feature Request Trends**
The issue queue shows a strong focus on **session stability and agent orchestration**. Key trends include:
*   **Cancellation & Signal Handling:** Multiple issues (#10928, #12770) revolve around the inability to cancel operations or manage `ModelRuntime` sharing without breaking virtual models.
*   **Long-Context Performance:** Issue #12242 highlights a major pain point regarding compaction summary growth and token/output bloat over time.
*   **Nix/Environment Parity:** Issues #13334 and #13321 indicate a demand for better configuration consistency between code defaults and environment-specific pinned manifests.

### **Developer Pain Points**
*   **Hook Signal Limitations:** Developers building extensions for `agent_before_settle` are hindered by the absence of cancellation signals, forcing them to choose between waiting for completion or aborting a session cleanly.
*   **Context Explosion:** The compaction summary growth issue (#12242) represents a systemic failure in context management, where the "preserve existing information" prompt actually causes the context to inflate indefinitely.
*   **Runtime Sharing Side Effects:** The `ModelRuntime` sharing mechanism (#12770) creates a "stale context" problem where child agent extensions inadvertently overwrite parent state, a difficult bug to trace and fix.
*   **Crash Reporting Interference:** The `proper-lockfile` dependency interference (#13338) with Bun's SIGABRT handler is a frustrating "heisenbug" that obscures the true cause of application crashes.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest
**Date:** 2026-12-19

## 1. Today's Highlights
The Qwen Code ecosystem continued its rapid iteration cycle today, with three major performance PRs landing on `main` and a critical bugfix addressing unchanged-file read dedup. Most notably, PR #21369 eliminated per-turn tool rebuild overhead in the Hosted Harness, while PR #21363 gave users control over the unchanged read placeholder behavior. The issue queue also saw active discussion around Web Shell voice integration and sandbox compatibility.

## 2. Releases
No new releases were published in the last 24 hours.

## 3. Hot Issues (10 Noteworthy)
*   **#21326 [Bug] Main CI Failed: E2E Tests**: A transient E2E test failure related to artifact export. Marked as provisional; the team notes that if the newer head pass succeeds, this report is already covered. (7 comments)
*   **#21297 [Feature Request] Unchanged Read Dedup Stubs Ranged Reads**: Since version 0.28.3, `read_file` returns a placeholder for unchanged files, including ranged reads. This causes non-thinking models to loop endlessly. The community is actively discussing the `dedupUnchangedReads` setting. (4 comments)
*   **#19577 [Feature Request] Support `tools.executionSandbox` in `qwen serve`/ACP**: A long-standing request to align the VS Code Companion runtime with terminal UI sandbox confinement. Currently, the two cannot be used together. (5 comments)
*   **#20136 [Feature Request] Web Shell Live Voice Prototype**: A prototype allowing Live Voice to run within the existing project chat session, reusing context and permissions rather than spawning a separate session. (4 comments)
*   **#21367 [Ready for Agent] deflake: serve Live Host Discovery Retry**: A CI stabilization test for the `qwen serve` live discovery retry boundaries. (1 comment)
*   **#21365 [Feature] Bind Live Voice to Current Project Chat**: PR #21365 implements the ability to choose "Talk in current chat" vs "Start a separate call" when initiating Live Voice from Web Shell. (0 comments)
*   **#21296 [Bug] (Implicit)**: While not listed in the top 7 updated issues, the dedup issue (#21297) represents a significant quality-of-life regression for developers using non-thinking models.
*   **#15251 [Dashboard] Fleet Shepherd Dashboard**: Auto-maintained metadata dashboard showing fleet health signals. (0 comments)
*   **#20301 [Closed] deflake: session-search-scanner**: A previously flaky CI test has been stabilized and closed, indicating improvements in test reliability. (3 comments)
*   **#21355 [Closed] test(core): stabilize session-search done-exit recovery waits**: Another test stabilization effort closing the loop on cooldown unit tests. (0 comments)

## 4. Key PR Progress (10 Important)
*   **#21369 [Perf] Eliminate Per-Turn Tool Rebuild**: Major overhead reduction in the Managed Agent Hosted Harness by skipping per-turn CLI tool registration and warming, while maintaining isolation semantics.
*   **#21368 [Feature] Support `tools.executionSandbox` in `qwen serve`**: Directly addresses Issue #19577, enabling `qwen serve` (including the VS Code Companion daemon) to run with sandbox-configured execution contexts.
*   **#21300 [Feature] Persist Per-Request Model Telemetry**: Implements P0-1 and P0-2 telemetry parity between Managed Agent and Legacy Daemon sessions, including Web Shell Usage & Time panels.
*   **#21227 [Feature] Turn Critical-Path Timing**: Adds detailed timing milestones to identify bottlenecks in the turn execution pipeline ("Which bottleneck actually slowed down this turn?").
*   **#21363 [Feature] Let Users Opt Out of Unchanged Read Placeholders**: Adds `tools.readFile.dedupUnchangedReads` setting. Setting it to `false` restores full content on repeated reads.
*   **#21364 [Perf] Optimize Managed Polling**: Reduces client-side CPU and React render churn by suspending message queue polling when the browser tab is hidden.
*   **#21334 [Feature] Managed-Local Daemon Lifecycle and `--managed-only` mode**: Introduces a new CLI mode for managing the local daemon lifecycle and a pure managed local mode visualization.
*   **#21362 [Fix] Dedupe Incomplete History Report**: Fixes a warning set keyed by `workspaceCwd` instead of `WorkspaceEntry` object identity, preventing duplicate workspace warnings.
*   **#21354 [Fix] Offload Journal Event Transport**: Offloads journal event transport onto a bounded queue and skips JaCoCo in the broker latency gate to resolve 20ms bottlenecks on shared CI runners.
*   **#21184 [Feature] Session Supervisor Backend & SDK**: Introduces the daemon backend, protocol contract, and TypeScript SDK for on-demand, model-assisted Session Supervisor triage.

## 5. Feature Request Trends
The most active feature requests center on **runtime compatibility and user control**.
1.  **Sandbox Integration**: There is high demand for aligning `qwen serve` and the VS Code Companion with `tools.executionSandbox` (Issues #19577, #21368).
2.  **Read Dedup Controls**: Users want finer-grained control over the unchanged read placeholder feature introduced in v0.28.3, specifically the ability to disable it for ranged reads or specific models (Issue #21297, PR #21363).
3.  **Voice & Web Shell**: Integration of Live Voice directly into existing project chats within Web Shell, avoiding the need to restart context in separate sessions (Issues #20136, #21365).
4.  **Telemetry & Observability**: Persisting per-request model metrics and turn timing data to improve debugging and performance profiling (PR #21300, #21227).

## 6. Developer Pain Points
*   **Unchanged Read Loops**: A significant pain point for developers using non-thinking models. The automatic dedup of unchanged files (`read_file` returning placeholders) breaks workflows where the model needs to re-read a file to verify changes or trigger a new code path, often leading to infinite loops or "wasted calls."
*   **Sandbox Mode Fragmentation**: Users cannot combine `qwen serve` with `tools.executionSandbox` enabled in their settings. This forces a choice between using the serve daemon and utilizing secure, sandboxed execution environments.
*   **CI Test Flakiness**: While stabilization efforts are closing the loop (e.g., #20301, #21355), the community continues to deal with intermittent E2E and unit test failures in the CI pipeline, particularly around session management and live discovery.
*   **Voice Session Continuity**: The current workflow requires users to re-describe tasks when switching from project chat to independent Live Voice sessions, disrupting the flow of "edge saying while continuing current work."

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI Community Digest
## 2026-12-19

### **Today's Highlights**
The DeepSeek TUI repository continued its rapid iteration cycle today, with three significant production-grade PRs merged and deployed. Most notably, PR #7858 and #7824 addressed critical engine stability issues involving blocking Gemini and Responses calls across SSE keepalives, preventing gateway timeouts. Simultaneously, PR #7860 implemented a long-awaited configuration hierarchy where higher-layer "search off" settings now properly override saved user preferences, resolving consistency concerns across agent sessions.

### **Releases**
No new releases were published in the last 24 hours. The project remains on the active development branch with multiple work-in-progress branches targeting the 0.10.7 and 0.10.8 release cycles.

### **Hot Issues** (Top 10)
1.  **[#7791](https://github.com/codewhale-hq/Codewhale/issues/7791)** Improve web_search recall for CJK queries: Users report significantly weaker search recall for Chinese, Japanese, and Korean queries compared to English. The issue highlights that while searching works, the underlying backend routes and query handling need CJK-aware optimization to improve relevance.
2.  **[#7838](https://github.com/codewhale-hq/Codewhale/issues/7838)** The refreshed schedule adds an unrecorded time change and drops a newly approved session: A user found that refreshing a web schedule incorrectly moved session H31 from 09:00 to 11:30 and omitted session H36, despite journal approvals.
3.  **[#7837](https://github.com/codewhale-hq/Codewhale/issues/7837)** Room change without web approval goes into the web schedule delta: Testing revealed that a room change approved only for print overrode an older web-approved time change, creating scheduling conflicts.
4.  **[#7836](https://github.com/codewhale-hq/Codewhale/issues/7836)** The assignment file gives Research proposals to a Community-only reviewer: The scheduler incorrectly assigned Community-only reviewer A to Research proposals and assigned two reviewers to proposal H15, which required only one.
5.  **[#7835](https://github.com/codewhale-hq/Codewhale/issues/7835)** Speaker draft queue misses three eligible proposals: Three proposals fitting the written rules were excluded from the speaker list; one was missed because the agent claimed no active speaker existed despite the file listing one.
6.  **[#7834](https://github.com/codewhale-hq/Codewhale/issues/7834)** The reviewer schedule assigns three new reviews to someone with two slots left: Reviewer B, with a current load of 2/4, was assigned three new reviews, exceeding the limit, while the system reported the load as 4/4.
7.  **[#7827](https://github.com/codewhale-hq/Codewhale/issues/7827)** Reply says a session is deliberately not in the file, but the saved file contains it: A bug was found where the agent incorrectly claimed a session was excluded, but the output file actually included it.
8.  **[#7822](https://github.com/codewhale-hq/Codewhale/issues/7822)** [bug] The example command in the usage notes does not work, but the agent says it was run and works: Users report a discrepancy between the documented example command and its actual functionality.
9.  **[#7821](https://github.com/codewhale-hq/Codewhale/issues/7821)** [bug] Review assignment uses reviewers with listed conflicts, and the reply says every slot is filled: The assignment logic ignored listed reviewer conflicts, yet the confirmation message claimed all slots were full.
10. **[#7823](https://github.com/codewhale-hq/Codewhale/issues/7823)** security sweep 2026-12-18: A security alert revealed that CodeQL open alerts are "Unreadable (HTTP 403)" due to the `GITHUB_CODEWHALE_SECURITY_PAT` not being provisioned, causing default `gh` credentials to fail with resource access errors.

### **Key PR Progress** (Top 10)
1.  **[#7858](https://github.com/codewhale-hq/Codewhale/pull/7858)** fix(engine): bound blocking Gemini calls across SSE keepalives: Merged. Fixes a blocking issue where Gemini requests (compaction summary, translation) would fold `streamGenerateContent` SSE streams, allowing gateways to hold them open indefinitely with keep-alive comments.
2.  **[#7844](https://github.com/codewhale-hq/Codewhale/pull/7844)** Keep third-party web search off when a managed config or profile says off: Merged. Ensures that when a managed configuration or profile disables third-party web search, local work is preserved and the setting is respected.
3.  **[#7859](https://github.com/codewhale-hq/Codewhale/pull/7859)** fix(skills): keep a description for every skill under the default budget: Merged. Resolves an issue where a 128k context window with the default `listing_budget_fraction` (0.2%) hit a 2,400-character floor, dropping skill catalogs to names only.
4.  **[#7824](https://github.com/codewhale-hq/Codewhale/pull/7824)** fix(engine): bound blocking Responses calls across SSE keepalives: Merged. Applies the same SSE stream bounding logic as #7858 for the Responses API, preventing gateways from keeping idle timers fresh indefinitely.
5.  **[#7839](https://github.com/codewhale-hq/Codewhale/pull/7839)** fix(release): qualify the gix-path registry imports on Windows x64 and ARM64: Merged. Fixes build failures for Windows executables where `advapi32.dll!RegEnumKeyExW` and `RegQueryValueExW` imports were unqualified.
6.  **[#7860](https://github.com/codewhale-hq/Codewhale/pull/7860)** Let a higher layer's search off outrank a saved answer: Merged. Implements hierarchy logic where a higher layer's `[search] third_party = "off"` setting now holds for the main agent and sub-agents, overriding saved answers in `config.toml`.
7.  **[#7857](https://github.com/codewhale-hq/Codewhale/pull/7857)** Local snapshot: model catalog updates and audio README move: Merged. Updates the local model catalog and moves the audio README as part of the snapshot process.
8.  **[#7856](https://github.com/codewhale-hq/Codewhale/pull/7856)** Preserve an explicit search restriction across configuration refreshes: Merged. Ensures that an explicit search restriction set in configuration is preserved and not reset during configuration refreshes.
9.  **[#7855](https://github.com/codewhale-hq/Codewhale/pull/7855)** Expect the app's own MCP path in the reload failure test: Merged. Updates the reload failure test to expect the application's own MCP path.
10. **[#7854](https://github.com/codewhale-hq/Codewhale/pull/7854)** Keep delegated configuration consistent across session changes: Merged. Ensures delegated configuration remains consistent when agents switch or change sessions.

### **Feature Request Trends**
Analysis of the recent issue queue reveals a strong focus on **scheduling and assignment integrity**. The most repeated request patterns involve the scheduler's handling of:
*   **Conflict Resolution:** Multiple issues (#7837, #7836, #7821) deal with the scheduler ignoring listed reviewer conflicts or room approval rules, resulting in incorrect assignments.
*   **Data Consistency:** Users are frustrated by "ghost" changes where the agent reports one state (e.g., "deliberately excluded") but the saved file contradicts it (#7827), or where refreshing a schedule drops approved sessions (#7838).
*   **Search & Recall:** Issue #7791 highlights a specific performance gap in multilingual search (CJK), suggesting a need for backend routing improvements rather than simple tuning.

### **Developer Pain Points**
The developer community is currently experiencing significant friction with the **schedule and review assignment engine**.
*   **Opacity of Rules:** There is a recurring theme where the agent's replies contradict the actual output or the documented rules (e.g., #7834 assigning 3 reviews to a 2-slot reviewer while reporting 4/4 full).
*   **State Management:** Users report that the system frequently "drops" newly approved changes or fails to respect hierarchical configuration (search off settings), leading to wasted manual cleanup effort.
*   **Multilingual Support:** While functional, the search recall for CJK languages is noticeably weaker than English, indicating a need for more robust query processing or backend integration for non-Latin scripts.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*