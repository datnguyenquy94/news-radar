# AI CLI Tools Community Digest 2026-12-08

> Generated: 2026-12-08 10:41 UTC | Tools covered: 10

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

The AI CLI tool landscape in late 2026 is characterized by a bifurcation between established, feature-rich ecosystems and specialized, rapidly iterating tools. Major players like Anthropic's Claude Code and OpenAI's Codex dominate the scene with high release velocity and large, mature user bases, focusing on cross-platform stability, sandbox security, and agent reliability. Concurrently, specialized tools such as Google's Gemini CLI and Anomalyco's OpenCode are carving niches in specific domains—Gemini in sandbox hygiene and media processing, OpenCode in desktop automation and media ingestion—while community-driven projects like Qwen Code and DeepSeek TUI focus on developer experience refinement and infrastructure stability. The overall trend is a shift from raw capability expansion toward refinement, reliability, and platform inclusivity.

### 2. Activity Comparison

| Tool | New Issues (Today) | Open Issues (Top 10) | New PRs (Today) | Release Status |
| :--- | :--- | :--- | :--- | :--- |
| **Claude Code** | 2 | 10 (Mixed CLOSED/OPEN) | 2 (Closed) | v2.1.339 (Hotfix) |
| **OpenAI Codex** | 5 | 10 (Mostly OPEN) | 20 (Mostly Fixes) | v0.176.0-alpha.33 to .40 (Rapid) |
| **Gemini CLI** | 0 | 10 (Mostly OPEN) | 10 (Mixed) | v0.73.0-nightly |
| **Copilot CLI** | 0 | 10 (Mostly OPEN) | 10 (Mixed) | v1.0.123-2 (Stable) |
| **Qwen Code** | 2 | 10 (Mostly OPEN) | 20 (Mixed) | v0.29.6 (Stable) |
| **OpenCode** | 10 | 10 (Mostly OPEN) | 10 (Mixed) | v2.4.6 (Stable) |
| **DeepSeek TUI** | 0 | 3 (Health) | 3 (Fixes) | No Release |
| **Kimi Code** | 0 | N/A | 0 | No Activity |
| **Grok Build** | 0 | N/A | 0 | No Activity |

### 3. Shared Feature Directions

*   **Sandbox & Security Refinement**: A cross-tool consensus on improving sandbox integrity. Gemini CLI and Copilot CLI are actively adjusting default Docker images and permission models (e.g., stripping `PSModulePath`, omitting global npm) to balance security with usability. Claude Code and Qwen Code are addressing environment leaks (`BUN_INSPECT`) and crash stability in agent loops.
*   **Cross-Platform & Inclusivity**: There is significant demand for broadening platform support. Claude Code users are requesting JS bundles for FreeBSD/Termux, while Copilot CLI and OpenCode highlight Windows-specific stability gaps (scheduled tasks, UNC paths, light themes) as critical friction points.
*   **Agent Reliability & State Management**: Across Claude Code, OpenAI Codex, and Qwen Code, the community is prioritizing "persistent identity" and "durable agent state." The ability for agents to maintain memory across sessions and recover from interruptions without token waste or state corruption is a dominant theme.
*   **TUI/UX Polish**: OpenCode and Qwen Code are heavily investing in interface refinements—managing session lists, improving text visibility in themes, and optimizing file compaction—indicating a maturation phase where developer experience (DX) is as critical as model capability.

### 4. Differentiation Analysis

*   **Focus & Target Users**: **Anthropic/Codex** target broad general-purpose development and enterprise workflows, prioritizing model capabilities and extensive feature sets. **Google/Gemini CLI** focuses on developer infrastructure, security sandboxing, and zero-dependency tools for code navigation. **Microsoft/Copilot CLI** integrates deeply with the GitHub ecosystem, emphasizing credential management and scheduled-task automation. **OpenCode** distinguishes itself with native media file reading support and a focus on desktop automation workflows.
*   **Technical Approach**: **Claude Code** and **Qwen Code** utilize Bun compilation and Rust backends, facing specific challenges with ARM64 compatibility and dependency management. **OpenAI Codex** is Rust-based with a focus on alpha-stage iterative releases. **Gemini CLI** and **OpenCode** leverage Node.js/Rust hybrids, with a strong emphasis on sandbox configuration and JSON/provenance handling. **DeepSeek TUI** remains a lightweight Rust TUI utility focused on security patching.

### 5. Community Momentum & Maturity

*   **Most Active/Mature**: **Claude Code** and **OpenAI Codex** show the highest engagement, with Codex recording 35 releases in 24 hours and Claude Code maintaining a dense issue queue of platform-specific bugs. **OpenCode** and **Qwen Code** demonstrate strong, focused development cycles, with OpenCode graduating experimental UI features to stable releases.
*   **Rapidly Iterating**: **OpenAI Codex** is in a state of frenetic alpha iteration (v0.176.0-alpha.33 to .40), indicating aggressive feature shipping and bugfixing. **Gemini CLI** is actively refining its nightly builds and sandbox defaults.
*   **Stable but Quiet**: **Kimi Code** and **Grok Build** show no activity, suggesting they may be in dormant phases or experiencing low community adoption. **DeepSeek TUI** is active but limited to maintenance and localization work.

### 6. Trend Signals

*   **From "Capability" to "Reliability"**: The dominant trend across all tools is a move away from adding new model capabilities toward fixing stability bugs, improving environment isolation, and managing token budgets. The high volume of "at capacity" errors and sandbox hangs suggests the ecosystem is stabilizing around current models rather than racing toward Artificial General Intelligence (AGI) tiers.
*   **Infrastructure as a Differentiator**: Sandbox configuration, dependency security (e.g., `serde_json` updates), and cross-platform binary distribution are becoming primary competitive differentiators. Tools that solve the "it works on my machine" problem for diverse OS environments (ARM64, Linux merged-usr, Windows PowerShell) are gaining community favor.
*   **Developer Experience (DX) Convergence**: There is a convergence on improving the "last mile" of developer interaction: persistent session states, recoverable agent workflows, and intuitive TUI/UX. The frustration with "free quota" misreporting and "session list empty" bugs indicates that users are demanding tools that behave predictably in long-term, complex development cycles.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
**Data as of 2026-12-08**

---

## 1. Top Skills Ranking

### #1742 [OPEN] fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
- **Author:** Kuldeeep18 | **Created:** 2026-09-08
- **Functionality:** Updates MCP (Model Context Protocol) builder to support `mcp>=2.0.0` where `streamablehttp_client` was renamed to `streamable_http_client`, and configures custom HTTP headers via `create_mcp_http_client` instead of direct kwargs.
- **Discussion Highlights:** Fixes issue #1668; addresses breaking changes in MCP 2.0 API surface for HTTP client integration.
- **Current Status:** OPEN

### #1298 [OPEN] fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
- **Author:** MartinCajiao | **Created:** 2026-06-10
- **Functionality:** Improves skill-creator trigger evaluation to prevent false misses, fixes `select()` subprocess pipe failures on Windows, and handles runtime failures so they don't incorrectly pass negative examples.
- **Discussion Highlights:** Critical for reliable skill development workflow; addresses subprocess and cross-platform issues in the skill creation pipeline.
- **Current Status:** OPEN

### #1245 [OPEN] Add notion-spec-to-implementation and quantitative-resume-auditor skills
- **Author:** mrdesouzaphd-cmyk | **Created:** 2026-06-02
- **Functionality:** Introduces two new Skills: "Notion Spec to Implementation" (transforms product/tech specs into concrete Notion tasks) and "quantitative-resume-auditor" (quality control for AI-generated documents).
- **Discussion Highlights:** Expands the Skill catalog into document automation and resume processing categories.
- **Current Status:** OPEN

### #1771 [OPEN] feat(skills): add proofcore-contract-auditor for smart contract notarization
- **Author:** ProofCore-Protocol | **Created:** 2026-09-15
- **Functionality:** Adds `proofcore-contract-auditor` Skill for Web3 developers, performing static analysis of Solidity/Rust smart contracts and anchoring audit proofs onto the TON Blockchain.
- **Discussion Highlights:** Reflects growing community interest in blockchain/Web3 tooling integration with Claude Code.
- **Current Status:** OPEN

### #1980 [OPEN] webapp-testing: avoid shell=True in with_server.py
- **Author:** Pcmhacker-piro | **Created:** 2026-10-06
- **Functionality:** Replaces `subprocess.Popen(..., shell=True)` in `with_server.py` with safer alternatives to prevent command injection (CWE-78) risks from unsanitized user/agent command strings.
- **Discussion Highlights:** Security-focused fix addressing a known vulnerability in web application testing workflows.
- **Current Status:** OPEN

---

## 2. Community Demand Trends

From the Issue tracker, the community is directing attention toward several high-impact directions:

- **Security & Trust Boundaries:** Issue #492 (46 comments, 👍:3) highlights the critical problem of community skills distributed under the `anthropic/` namespace enabling trust boundary abuse. This suggests strong demand for namespace isolation and verification mechanisms.

- **Skill Sharing & Collaboration:** Issue #228 (17 comments, 👍:8) requests org-wide skill sharing in Claude.ai, indicating community desire for easier distribution and reuse of developed Skills within teams.

- **Evaluation & Reliability:** Issue #556 (13 comments, 👍:7) reports `run_eval.py` triggering 0% skill rates across all queries, and Issue #1352 (6 comments, 👍:3) documents parallel worker UUID cross-matching producing false-negative trigger rates. These point to foundational reliability issues in the skill evaluation pipeline.

- **Cross-Platform & Windows Support:** Issue #1298 and #1120 both address Windows-specific failures (subprocess pipes, socket.AF_UNIX access), reflecting demand for robust cross-platform Skill operation.

- **Workflow Automation:** The volume of PRs fixing `with_server.py`, `xlsx`, `pptx`, and `docx` scripts indicates community focus on reliable file format automation and web testing workflows.

---

## 3. High-Potential Pending Skills

Active-comment PRs with high engagement that may land soon:

| PR | Author | Created | Comments | 👍 | Functionality |
|----|--------|---------|----------|-----|--------------|
| **#1742** | Kuldeeep18 | 2026-09-08 | undefined | 0 | MCP>=2 streamable_http_client support |
| **#1298** | MartinCajiao | 2026-06-10 | undefined | 0 | Skill-creator trigger eval & Windows fixes |
| **#1980** | Pcmhacker-piro | 2026-10-06 | undefined | 0 | Avoid shell=True in webapp-testing |
| **#1771** | ProofCore-Protocol | 2026-09-15 | undefined | 0 | proofcore-contract-auditor Skill |
| **#1742** (duplicate entry) | Kuldeeep18 | 2026-08-27 | undefined | 0 | package_skill.py direct execution fix |

*Note: All top PRs show "undefined" comments in the dataset, but their positioning in the sorted list and issue/comment counts from related issues indicate significant community attention.*

---

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is for reliable, cross-platform Skill execution with proper security boundaries** — specifically addressing the evaluation pipeline's trigger rate failures, Windows compatibility gaps, and the trust boundary vulnerability of community-distributed Skills under the `anthropic/` namespace.

This triad of concerns (reliability via trigger evaluation, compatibility via Windows fixes, and security via namespace isolation) represents the primary focus for Skills development and governance in the Claude Code ecosystem.

---

Here is the Claude Code community digest for 2026-12-08.

### **Today's Highlights**
A hotfix release (v2.1.339) added Haiku 5.5 to Bedrock/Vertex/Foundry and introduced a critical account-switching guard to prevent accidental cross-organization conversations. Concurrently, the issue queue saw the addition of two new bug reports from today, including a Windows ARM64 sandbox hang and a desktop quick-reply input bug, signaling ongoing stability refinements alongside new model capabilities.

### **Releases**
*   **v2.1.339**: Added Haiku 5.5 support across Bedrock, Vertex AI, and Foundry. Introduced a terminal prompt preventing conversations from continuing on a different account/organization than they started on. [Release Notes](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)

### **Hot Issues** (Top 10 by engagement)
1.  **[#66535] BUG: Claude Cowork sandbox never becomes ready on Windows ARM64 / Snapdragon X Plus** (19 comments) — A critical platform stability issue for Snapdragon X devices, rendering the Cowork feature unusable on ARM64 Windows.
2.  **[#16239] BUG: Screenshot and JavaScript tools fail with "Cannot access a chrome-extension:// URL of different extension"** (17 comments) — A persistent tooling bug affecting Chrome extension integration, blocking automation workflows.
3.  **[#115127] BUG: Suggested quick-reply text fills message box but Enter doesn't send it** (1 comment, today) — A UX regression in the desktop app where suggested actions are un-sendable via Enter key.
4.  **[#115126] Bug Report: Unspecified missing behaviors reported without details** (1 comment, today) — A general feedback post highlighting feature gaps in the current release.
5.  **[#115123] BUG: Spurious "ignores BUN_INSPECT" warning on exit; env var set in child processes** (1 comment, today) — A confusing environment variable leak affecting Windows users on version 2.1.339.
6.  **[#106965] FEATURE: Support ~/.claude/settings.local.json (user-scope local override)** (1 comment, 10 👍) — A long-standing request for per-user configuration overrides, currently at 10 upvotes.
7.  **[#73694] CLOSED: [Windows] AppX update/relaunch fails with "another program is using this file"** (13 comments) — A previously active Windows packaging issue now resolved, demonstrating the team's responsiveness to platform-specific bugs.
8.  **[#64799] CLOSED: bwrap sandbox broken on merged-usr systems (Arch Linux)** (12 comments) — A Linux sandbox fix that prevented MCP servers from starting on Arch systems.
9.  **[#104474] BUG: Fable 5.1 wasted a large token budget on failed shell commands** (4 comments) — A cost-modeling issue where the model over-spends tokens on unsuccessful command execution.
10. **[#105074] FEATURE: Publish the JS bundle as a community-maintained artifact for platforms without a native binary** (2 comments) — A request to support non-standard platforms (FreeBSD, Termux, etc.) by distributing a JS bundle.

### **Key PR Progress** (Top 10)
1.  **[#25879] Add persistent-identity plugin: name and memory for Claude Code instances** (Closed) — A foundational feature allowing agents to maintain state and memory across sessions, originally built to support the Magnus Emacs orchestration tool.
2.  **[#65286] fix(plugins): add missing plugin.json manifest for plugin-dev** (Closed) — A discovery fix ensuring the `plugin-dev` plugin is properly recognized and installable through standard mechanisms.

### **Feature Request Trends**
The issue queue reveals a strong push for **platform inclusivity and configuration flexibility**. The most requested direction is supporting non-native platforms; Issue #[105074] argues for publishing a JS bundle for FreeBSD, OpenBSD, and Termux users excluded by the default Bun-compiled binary. Similarly, Issue #[106965] seeks a `~/.claude/settings.local.json` for user-scoped overrides, indicating developers want granular control over local behavior without modifying global configs. There is also consistent demand for **persistent agent identity** (PR #[25879]) and **improved TUI/UX polish**, such as session sidebar sorting and scroll behavior.

### **Developer Pain Points**
1.  **Cross-Platform Binary Gaps**: The shift to Bun-compiled natives ([Issue #105074]) has left a significant portion of the user base (FreeBSD, Termux, older CPUs) unable to update past version 2.1.112, creating a fragmented ecosystem.
2.  **Snapdragon X ARM64 Instability**: The Cowork sandbox hang on Windows ARM64 ([Issue #66535]) represents a major hardware compatibility blocker for the growing Snapdragon X user base.
3.  **Environment Leakage**: The spurious `BUN_INSPECT` warning on exit ([Issue #115123]) demonstrates a failure in environment isolation, causing noise and potential debugging confusion for power users.
4.  **Tool Integration Friction**: The Chrome extension URL access error ([Issue #16239]) and the LAN remote control blocking issue ([Issue #104526]) highlight ongoing friction between Claude's sandboxing security model and legitimate user workflows involving extensions and remote administration.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

### Today's Highlights

The Codex ecosystem shows intense activity with 35 new releases pushing the 0.176.0-alpha series forward, while critical stability issues dominate the issue tracker. A newly opened account-specific capacity error (#66349) and a resurgence of "model at capacity" bugs (#65894, #64598) suggest systemic rate-limiting growing pains alongside the rollout of new alpha versions. Community attention is firmly fixed on workflow interruptions and model reliability ahead of the holiday period.

### Releases

The past 24 hours witnessed a rapid succession of alpha releases for the Rust-based CLI, ranging from v0.176.0-alpha.33 to v0.176.0-alpha.40. This cadence indicates active development sprinting toward a stable release, though the sheer volume of pre-release tags suggests features are being shipped iteratively rather than in large, bundled updates.

*   **rust-v0.176.0-alpha.40** through **alpha.33**: 8 releases in 24h.
    *   *Link*: [GitHub Releases](https://github.com/openai/codex/releases)
*   **Summary**: No detailed change logs provided in the feed, but the frequency implies incremental bug fixes and preparatory changes for the 0.176.0 stable release.

### Hot Issues (Top 10)

1.  **[#66349](https://github.com/openai/codex/issues/66349)** (New, 3 comments): Account-specific capacity errors for GPT-6.2 Sol on native macOS. **Why it matters**: Reproducible in the official desktop app, highlighting that rate-limit bugs persist across UI and CLI interfaces, frustrating paying subscribers.
2.  **[#64598](https://github.com/openai/codex/issues/64598)** (Updated, 31 comments): HTTP 200 responses followed by stream closure and "Selected model is at capacity" errors with ~300s retry delays. **Why it matters**: Affects desktop reliability; users report 46% success rates over six days, indicating a severe backend instability.
3.  **[#66363](https://github.com/openai/codex/issues/66363)** (New, 2 comments): Disappearance of "Classic Chat mode". **Why it matters**: Users migrating to the new version report missing core functionality, signaling a potential UX regression or feature removal without adequate transition.
4.  **[#66046](https://github.com/openai/codex/issues/66046)** (Updated, 4 comments): Request to keep project context visible in the Activity sidebar. **Why it matters**: Reflects user dissatisfaction with the new compact UI design, prioritizing recency over project lineage which hinders multi-project workflow management.
5.  **[#66348](https://github.com/openai/codex/issues/66348)** (New, 3 comments): Request for standalone chats to access user-selected local folders on Windows Work Cloud. **Why it matters**: Highlights a gap in the "Work Cloud" feature set, limiting the platform's utility for developers needing local file integration.
6.  **[#65894](https://github.com/openai/codex/issues/65894)** (Updated, 3 comments): Persistent "Selected model is at capacity" on Windows 11. **Why it matters**: Another data point in the capacity crisis, reinforcing the pattern of model availability errors disrupting local development.
7.  **[#66056](https://github.com/openai/codex/issues/66056)** (Updated, 3 comments): Recurring project instruction and verification failures persisting for months. **Why it matters**: Indicates a deep, unresolved model behavior regression affecting long-term users, suggesting updates have failed to stabilize core agent tasks.
8.  **[#66192](https://github.com/openai/codex/issues/66192)** (Updated, 2 comments): Agent premature inability claims and repeated explanations. **Why it matters**: Classic "agent stall" behavior where the model fails to leverage available tools, degrading the perceived intelligence of the agentic workflow.
9.  **[#66364](https://github.com/openai/codex/issues/66364)** (Closed): Populate turn metadata cache from committed thread history. **Why it matters**: A backend fix ensuring thread history integrity, preventing data loss or corruption during session management.
10. **[#66345](https://github.com/openai/codex/issues/66345)** (Closed): Unify Windows sandbox profile root resolution. **Why it matters**: Resolves path resolution conflicts in Windows sandboxes, improving file access reliability for elevated execution environments.

### Key PR Progress (Top 20)

The PR activity is heavily focused on infrastructure stability, sandbox consistency, and TUI polish, with 20 merges closing the loop on critical operational bugs.

1.  **[#66364](https://github.com/openai/codex/pull/66364)**: Populate turn metadata cache from committed thread history. **Fix**: Ensures thread metadata is updated proactively, preventing desynchronization between turn records and stored history.
2.  **[#66360](https://github.com/openai/codex/pull/66360)**: Open archived chats read-only from the Agents overview. **Feature**: Allows agents to review past conversation context without accidentally restoring the chat state.
3.  **[#66359](https://github.com/openai/codex/pull/66359)**: Add experimental unique directory creation to app-server. **Feature**: Solves naming collision issues for clients requesting fresh directories at preferred paths.
4.  **[#66345](https://github.com/openai/codex/pull/66345)**: Unify Windows sandbox profile root resolution. **Fix**: Standardizes path resolution for read/write roots, preventing early command failures due to ACL timing.
5.  **[#66343](https://github.com/openai/codex/pull/66343)**: Render live Dot messages immediately and show inline progress. **UX**: Improves the typing indicator in Dot rooms by displaying progress details sent with heartbeats rather than just "dots".
6.  **[#66340](https://github.com/openai/codex/pull/66340)**: Support Enterprise consumption plans in Codex. **Feature**: Adds recognition for `hc_consumption`, `law`, and `finserv` plans, ensuring managed configuration and reporting apply to all enterprise tiers.
7.  **[#66328](https://github.com/openai/codex/pull/66328)**: Allow Cloud CLI connections with local execution requirements. **Fix**: Resolves CLI rejections of Cloud connections when managed settings constrain local execution modes.
8.  **[#66319](https://github.com/openai/codex/pull/66319)**: Allow loopback HTTP for the gateway base URL. **Fix**: Relaxes HTTPS requirements for local gateway enrollment, facilitating development and testing with local proxies.
9.  **[#66317](https://github.com/openai/codex/pull/66317)**: Support launcher-provided MCP named pipes on Windows. **Feature**: Enables Windows launchers to verify MCP listeners before traffic is sent, closing a Unix/Mac parity gap.
10. **[#66316](https://github.com/openai/codex/pull/66316)**: Fix exit resume hints for parent-owned sub-agents. **Fix**: Ensures exit summaries correctly point to the root session ID after server shutdown, improving sub-agent navigation.
11. **[#66315](https://github.com/openai/codex/pull/66315)**: Streamline consecutive Dot replies in the TUI. **UX**: Hides redundant parent quotes in consecutive messages, cleaning up the transcript view.
12. **[#66314](https://github.com/openai/codex/pull/66314)**: Retain delivered async messages in Guardian review history. **Fix**: Ensures replies (e.g., "Yes") retain their context by preserving the question they answered in review transcripts.
13. **[#66312](https://github.com/openai/codex/pull/66312)**: Share local plugin manifest loading across marketplace operations. **Feature**: Optimizes performance by using a single loader for listings and detail reads, avoiding redundant disk lookups.
14. **[#66311](https://github.com/openai/codex/pull/66311)**: Preserve source paths for image generation inputs. **Fix**: Standardizes path handling for `inputImages`, preventing OS-specific absolute path failures during history reads.
15. **[#66310](https://github.com/openai/codex/pull/66310)**: Skip TUI skills refreshes while a Dot room is active. **Feature**: Prevents queued skill refreshes from interrupting active coding threads when a user switches to a Dot room.
16. **[#66308](https://github.com/openai/codex/pull/66308)**: Prepare Guardian to review encrypted MCP tool calls. **Feature**: Updates Guardian to decrypt and display original tool call schemas for review, improving transparency on encrypted arguments.
17. **[#66300](https://github.com/openai/codex/pull/66300)**: Stabilize exec-server, network proxy, and TUI tests. **Fix**: Addresses racing conditions in keepalive ticks, HTTP deadlines, and TUI startup sequences.
18. **[#66296](https://github.com/openai/codex/pull/66296)**: Apply required Windows sandbox read permissions before launch. **Fix**: Ensures the background read ACL helper completes before the first elevated sandbox command starts.
19. **[#66295](https://github.com/openai/codex/pull/66295)**: Apply network proxy restrictions to NAT64 destinations. **Fix**: Accounts for IPv6-to-IPv4 routing (NAT64) when enforcing IP restrictions.
20. **[#66294](https://github.com/openai/codex/pull/66294)**: Discover OAuth scopes for configuration server sign-in. **Fix**: Ensures the `scopes` setting is populated in sign-in requests when the protected resource advertises them.

### Feature Request Trends

Analysis of the issue queue reveals a strong convergence on **workflow integrity and rate-limit transparency**. The most requested direction is the ability to **permanently manage chat history**, specifically the removal of archived tasks (#46182, #39839, #28528), which users find unintuitive as the UI only offers "Unarchive." Secondly, **durable agent state** is a recurring demand (#55485), with users requesting that unfinished work survive interruptions via durable job states and safe resume mechanisms. Finally, there is persistent friction regarding **model capacity communication**; users want clearer separation between ChatGPT and Codex usage limits, particularly for Business subscribers (#60835), and better handling of "at capacity" errors that currently force arbitrary 300-second retries (#64598, #65894).

### Developer Pain Points

Developers are experiencing three primary frustrations based on the latest data:

1.  **Unreliable Model Access**: A recurring theme across issues #64598, #65894, and #66349 is the "Selected model is at capacity" error. Users report streams closing after HTTP 200 responses, followed by delays of ~300 seconds before retry. This is not isolated to the CLI but affects the native desktop app, creating a "stop-and-wait" development cycle that significantly impacts productivity.
2.  **OS-Specific Sandbox & Path Failures**: There is a significant cluster of bugs related to Windows sandbox configuration (#66345, #66296) and path resolution (#66311, #66317). Developers on Windows face frequent failures where the sandbox cannot read files or execute commands due to ACL timing issues or unhandled path formats, particularly when integrating local executors with cloud workflows.
3.  **UI/UX Disconnects in Chat Management**: The archived chat deletion problem (#46182, #39839, #28528) represents a persistent UI friction point. Additionally, the removal or hiding of "Classic Chat mode" (#66363) and the narrowing of the Activity sidebar (#66046) leave users feeling that the interface is prioritizing a "compact" aesthetic over functional workspace navigation, forcing users to hunt for project context.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

### Gemini CLI Community Digest
**2026-12-08**

---

### 1. Today's Highlights
The Gemini CLI ecosystem is active with a nightly release (v0.73.0) and focused work on sandbox security. A critical bug was filed regarding subagent turn limits being incorrectly reported as success, while the team shipped a fix for Windows PowerShell ACL checks and updated Docker sandbox defaults.

### 2. Releases
*   **v0.73.0-nightly.20261208.g1de1add13**: This nightly build includes a vital GCP infrastructure update where sandbox container images are now tagged with `update-available` lifecycle tags upon supersession. This ensures users are informed when newer container images are available, improving security and update management.

### 3. Hot Issues (Top 10)
These issues represent the community's current focal points, ranging from critical bugs to architectural improvements.

*   **#22323** [P1 Bug]: *Subagent recovery after MAX_TURNS reported as GOAL success.*
    The `codebase_investigator` subagent falsely reports success upon hitting turn limits, hiding critical interruptions. With 14 comments, this is a high-priority reliability issue affecting agent trust.
    [Link](https://github.com/google-gemini/gemini-cli/issues/22323)

*   **#19873** [P2 Enhancement]: *Leverage model's bash affinity via Zero-Dependency OS Sandboxing.*
    A proposal to utilize native bash tools (`grep`, `sed`, `awk`) within secure sandboxes to maximize model efficiency without compromising security. 9 comments indicate strong community interest in this capability.
    [Link](https://github.com/google-gemini/gemini-cli/issues/19873)

*   **#21409** [P1 Bug]: *Generalist agent hangs.*
    The agent hangs indefinitely when deferring to sub-agents for simple tasks like folder creation. 8 upvotes highlight this as a major usability blocker.
    [Link](https://github.com/google-gemini/gemini-cli/issues/21409)

*   **#22745** [P2 EPIC]: *Assess the impact of AST-aware file reads, search, and mapping.*
    Tracking the value of AST-aware tools for precise code navigation. This "EPIC" issue has 7 comments and drives future tooling decisions.
    [Link](https://github.com/google-gemini/gemini-cli/issues/22745)

*   **#21968** [P2 Bug]: *Gemini does not use skills and sub-agents enough.*
    Users report the model ignores custom skills/sub-agents unless explicitly instructed. 7 comments reflect a desire for more autonomous agent behavior.
    [Link](https://github.com/google-gemini/gemini-cli/issues/21968)

*   **#22672** [P2 Feature]: *Agent should stop/discourage destructive behavior.*
    Concerns about models using `git reset --force` or dangerous commands in complex operations. 1 upvote shows focus on safety.
    [Link](https://github.com/google-gemini/gemini-cli/issues/22672)

*   **#21983** [P1 Bug]: *Browser subagent fails in Wayland.*
    A specific but critical failure mode for the browser subagent on Wayland displays, reported with 4 comments.
    [Link](https://github.com/google-gemini/gemini-cli/issues/21983)

*   **#24246** [P2 Bug]: *Gemini CLI encounters 400 error with > 128 tools.*
    A scalability limit hit; the CLI errors out when too many tools are available, prompting smarter tool scoping.
    [Link](https://github.com/google-gemini/gemini-cli/issues/24246)

*   **#22267** [P2 Bug]: *[BUG] Browser Agent ignores settings.json overrides (e.g., maxTurns).*
    Configuration overrides are being ignored, specifically `maxTurns`. 5 comments indicate this breaks user expectations of agent behavior.
    [Link](https://github.com/google-gemini/gemini-cli/issues/22267)

*   **#20079** [P2 Bug]: *Agents not recognized if filename.md is a symlink.*
    A niche but file-system specific bug where symlinks in `~/.gemini/agents/` are ignored.
    [Link](https://github.com/google-gemini/gemini-cli/issues/20079)

### 4. Key PR Progress (Top 10)
These PRs show the engineering team addressing the issues above and polishing the foundation.

*   **#30678** [Size/l]: *Clean up mkdtemp directories when setup fails.*
    Fixes the accumulation of temporary directories left behind when post-allocation setup throws errors, preventing disk clutter.
    [Link](https://github.com/google-gemini/gemini-cli/pull/30678)

*   **#30675** [Size/m]: *Strip PSModulePath when spawning Windows PowerShell for ACL checks.*
    Ensures Gemini CLI launched from PowerShell 7 doesn't break `Get-Acl` by stripping `PSModulePath` from the environment.
    [Link](https://github.com/google-gemini/gemini-cli/pull/30675)

*   **#30677** [Size/l]: *Reconstruct legacy tool call history on session resume.*
    Updates session initialization to preserve legacy metadata and `toolCalls` when resuming a chat, improving continuity.
    [Link](https://github.com/google-gemini/gemini-cli/pull/30677)

*   **#30645** [Size/m]: *Preserve defaults for null or non-object schema sections.*
    Prevents `TypeError` crashes at startup when `settings.json` contains null sections (e.g., `advanced: null`), making the CLI more robust with complex configs.
    [Link](https://github.com/google-gemini/gemini-cli/pull/30645)

*   **#30674** [Size/s, Status/need-issue]: *Chore/release: bump version to 0.73.0-nightly.20261208.g1de1add13.*
    The automated nightly version bump.
    [Link](https://github.com/google-gemini/gemini-cli/pull/30674)

*   **#30672** [Size/m, Status/need-issue]: *Chore(docker): omit global npm/npx from default sandbox image.*
    Defaults `INCLUDE_NPM` to `false` in the Dockerfile, reducing image bloat and requiring opt-in for users who need `npm`/`npx` inside containers.
    [Link](https://github.com/google-gemini/gemini-cli/pull/30672)

*   **#30552** [Area/security, Size/l]: *Respect active YOLO mode in taint and build file checks.*
    Ensures that when `--approval-mode=yolo` is active, taint analysis and build file checks respect that trusted mode, preventing unnecessary interruptions.
    [Link](https://github.com/google-gemini/gemini-cli/pull/30552)

*   **#30550** [Size/s]: *Preserve uri and mimeType provenance for embedded text resources.*
    Fixes a bug where `transformResourceBlock` discarded `resource.uri` and `resource.mimeType`, breaking resource tracking for MCP servers.
    [Link](https://github.com/google-gemini/gemini-cli/pull/30550)

*   **#30554** [Size/m]: *Preserve structuredContent in MCP tool results.*
    Ensures MCP 2025-06-18 `structuredContent` payloads are preserved through transformation, maintaining data integrity.
    [Link](https://github.com/google-gemini/gemini-cli/pull/30554)

*   **#30551** [Priority/p2, Area/enterprise, Size/s]: *Preserve shared non-circular references in safeJsonStringify.*
    Fixes a critical serialization bug where `safeJsonStringify` tracked objects in a global `WeakSet` that never cleared, causing shared references (like OpenTelemetry arrays) to leak or corrupt state.
    [Link](https://github.com/google-gemini/gemini-cli/pull/30551)

### 5. Feature Request Trends
Analysis of the issue queue reveals three dominant directions for future development:

1.  **Agent Autonomy & Intelligence:** There is a strong push for models to use skills and sub-agents more naturally (#21968) and a focus on "Tactful Extraction" to reduce token bloat during file reads (#19561). The community is investing in making agents "smarter" about when and how to delegate.
2.  **Safety & Destructive Action Prevention:** A recurring theme is preventing the model from taking harmful actions. This includes discouraging `git reset --force` (#22672), improving browser agent lock recovery (#22232), and enforcing `settings.json` overrides for `maxTurns` (#22267).
3.  **Infrastructure & Sandbox Hygiene:** Significant effort is going into the sandbox environment. This ranges from zero-dependency OS sandboxing (#19873) and updating Docker image defaults to omit global npm (#30672), to implementing lifecycle tags for superseded images (#30629).

### 6. Developer Pain Points
*   **Agent Reliability & State:** Users frequently encounter hangs when agents defer to sub-agents (#21409) and false success reports when turn limits are hit (#22323). The `browser_agent` also suffers from strict fail-fast strategies and ignored configuration overrides (#22232, #22267).
*   **Tool Scalability:** The CLI hits a hard error (400) when the number of available tools exceeds ~128 (#24246), indicating a need for better dynamic tool scoping.
*   **Sandbox Configuration Friction:** Default Docker images forcing global `npm`/`npx` inclusion creates bloat, while the reverse (omitting them) requires manual opt-in workflows that some users find non-intuitive.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

Here is the GitHub Copilot CLI community digest for 2026-12-08.

### **Today's Highlights**
The latest release, v1.0.123-2, focuses on Windows stability, introducing retry logic for sandbox creation under restrictive IT policies and a recovery mechanism for sandboxed commands that fail partway through. In parallel, issue #5707 highlights a critical Windows scheduled-task bug where `--sandbox` causes exit code `0xC0000142`, and issue #5591 reports a credential manager overflow bug affecting Windows users.

### **Releases**
*   **v1.0.123-2:** Improved. On supported Windows hosts, retry sandbox creation with narrower permissions when IT policy blocks it. When the sandbox blocks a command partway through, you can add the path and let Copilot continue without re-running the steps that already ran.
*   **v1.0.123-1:** Improved. Allows agents to load, inspect, configure, select, and navigate Session Log Viewer canvases.
*   **v1.0.123-0:** Added. Copilot CLI now warns when skill information is shortened due to prompt budget, pointing to `SKILL_CHAR_BUDGET` for adjustment. Introduced an opt-in setting for programmatic tool calling in `/settings`.

### **Hot Issues (Top 10)**
1.  **#4805 [OPEN]** Sessions become unrevivable: A stale `inuse.<pid>.lock` from a crashed host blocks reopening. Despite clean session data, the lockfile prevents recovery. *(8 comments)* [Link](https://github.com/github/copilot-cli/issues/4805)
2.  **#5571 [OPEN]** Updater fails on GHE.com-only login: Credential owner did not provide a token. Affects Windows PowerShell users on GitHub Enterprise Cloud. *(7 comments)* [Link](https://github.com/github/copilot-cli/issues/5571)
3.  **#4082 [OPEN]** Cross-app session sync: Request for syncing sessions between Copilot CLI and the Desktop App. A frequently requested cross-platform feature. *(19 comments)* [Link](https://github.com/github/copilot-cli/issues/4082)
4.  **#4378 [CLOSED]** MCP registry policy fetch fails on GHEC: 401/403 errors silently block user-configured MCP servers on data residency instances. *(4 comments)* [Link](https://github.com/github/copilot-cli/issues/4378)
5.  **#5619 [OPEN]** Sandbox credentials: Leaf certificates lack Authority Key Identifier, rejected by Python 3.13+. A technical hurdle for sandboxed Python environments. *(2 comments)* [Link](https://github.com/github/copilot-cli/issues/5619)
6.  **#5521 [CLOSED]** Perforce wildcards misclassified: Depot `//depot/project/*` blocked as UNC path on Linux. *(2 comments)* [Link](https://github.com/github/copilot-cli/issues/5521)
7.  **#5591 [OPEN]** Windows Credential Manager flood: `copilot-mcp-oauth` entries accumulate, blocking other apps like `az devops login`. *(2 comments)* [Link](https://github.com/github/copilot-cli/issues/5591)
8.  **#4374 [OPEN]** `/mcp search` fails with 400 Bad Request: Triggered when CLI runs inside a folder with an Azure DevOps git remote. *(6 comments)* [Link](https://github.com/github/copilot-cli/issues/4374)
9.  **#5651 [OPEN]** Remote MCP servers require re-sign-in: Persistent OAuth credentials become unreadable. Affects desktop app users with Entra ID-protected servers. *(2 comments)* [Link](https://github.com/github/copilot-cli/issues/5651)
10. **#5707 [OPEN]** `--sandbox` on Windows in Scheduled Tasks: Every command exits `0xC0000142` without a logged-on user. *(1 comment)* [Link](https://github.com/github/copilot-cli/issues/5707)

### **Key PR Progress (Top 10)**
*   **#4770 [OPEN]** Document the WebSocket responses opt-out: Working draft to document the escape hatch for models that default to unusable WebSocket transports.
*   **#5699 [OPEN]** Bring back the classic transcript: Request to restore the classic transcript as an opt-in setting, removed in v1.0.120.
*   **#5706 [OPEN]** Let the agent see queued messages: Feature request to make queued messages visible to the agent during task execution.
*   **#5705 [OPEN]** Ask before running changed hooks/MCP: Proposal to re-prompt users when repository hooks or MCP servers change after a folder is trusted.
*   **#5704 [OPEN]** Detect stalled/circular reasoning: Request to detect and alert users when the agent enters long reasoning phases without tool output.
*   **#5703 [OPEN]** Steering not delivered during reasoning: Bug report that `mode: "immediate"` steering messages only reach the model after the current turn finishes.
*   **#5702 [OPEN]** `sessionEnd` hook never fires in ACP mode: Issue that cleanup hooks only fire per-prompt, not when the session ends entirely.
*   **#5701 [OPEN]** Scheduled prompts fail after macOS sleep: `/every` cron schedules stop firing; `/after` countdowns reset on restart.
*   **#5690 [OPEN]** Gemini 4 Neon array deserialization: Bug where objects in `additionalProperties` maps arrive as `null` or `false`.
*   **#5586 [OPEN]** Windows UNC paths denied by content exclusion: Regression in 1.0.114 where existing UNC paths are incorrectly blocked.

### **Feature Request Trends**
The community is heavily focused on **cross-platform interoperability and reliability**. The most requested features include:
*   **Session Synchronization:** Bridging the gap between Copilot CLI and the Desktop App (#4082).
*   **Scheduled Prompt Resilience:** Fixing cron schedules and countdowns that break after system sleep or restart (#5701).
*   **Windows Sandbox Stability:** Resolving credential proxy and permission issues that break automated workflows and scheduled tasks (#5707, #5591).
*   **MCP Server Reliability:** Improving the stability of remote HTTP MCP servers and registry policy fetches, especially on Enterprise instances (#4818, #4374, #4378).

### **Developer Pain Points**
Recurring frustrations center on **Windows sandboxing and credential management**. Users frequently encounter `0xC0000142` errors in scheduled tasks (#5707), credential manager overflows that break other tools (#5591), and UNC path denials that hinder file access (#5586). On the Linux/Perforce side, wildcard path misclassification causes unnecessary blocks (#5521). Additionally, the lack of persistent transcript views and the inability to copy older assistant responses (#5484, #2959) create friction in long-running development sessions.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

Here is the OpenCode community digest for 2026-12-08.

### **Today's Highlights**
OpenCode v2.4.6 was released, introducing native audio and video file reading support via Gemini native APIs. Meanwhile, the desktop app experienced a spike in critical bugs, including an infinite "Works" spinner on Windows and invisible terminal text in light themes, indicating a challenging day for stability across platforms.

### **Releases**
*   **v2.4.6**: Released today. Key highlight is the addition of audio and video file reading support for Gemini native APIs, allowing users to read supported media files directly with the `read` tool, featuring dedicated rolling media budgets and compaction size estimates.

### **Hot Issues** (10 noteworthy)
1.  **[#69013] Desktop: session list is empty after session move** – Moving a session to another directory via the API leaves the target project's session list empty in the desktop app, blocking organization via directories. *(Created today)*
2.  **[#69047] Infinite "Works" bug on Windows** – Users report an infinite "Works" loop preventing new sessions or existing ones from being used on Windows systems. *(Created today)*
3.  **[#69057] Invisible terminal input in light theme on Windows** – Integrated terminal text becomes near-white/invisible when a light theme is selected, rendering typed commands unreadable. *(Created today)*
4.  **[#69065] Free usage limit message appears immediately** – Users receive the "used today's free messages" alert at the very start of a session after only one message, resetting on Dec 3, 2026. *(Created today)*
5.  **[#69068] Homebrew checksum mismatch for 2.4.6** – Installation via Homebrew fails due to a formula checksum mismatch. *(Created today)*
6.  **[#69070] MCP `isTransient()` and `describe()` error handling** – Node/Undici fetch failures miss `error.cause.code`, breaking connection retries and pool stability. *(Created today)*
7.  **[#69078] Spawned stdio serves fail boot with 'Not authenticated'** – Spawned stdio services fail to boot after upgrading to 2.4.6, though managed services remain functional. *(Created today)*
8.  **[#69076] Free message quota persists after model switch/new session** – Users report the free quota warning persists even after switching models or creating a new session, contradicting previous fixes. *(Created today)*
9.  **[#69064] Feature: Allow automation to create new top-level chat** – Feature request to let automations start a fresh chat per run instead of appending to a single growing session. *(Created today)*
10. **[#69056] MCP server changes discard discovered tools** – Changes in MCP server availability wipe the entire tool cache, requiring a full rebuild of discovered tools. *(Created today)*

### **Key PR Progress** (10 important)
1.  **[#69081] fix(cli-rs): stop copying tool output on every row update** – Fix prevents every streamed word from updating every tool row, improving UI performance during tool output streaming.
2.  **[#69083] Closed: docs(console): image batches ignore stream** – Documentation update noting image batches now ignore the `stream` parameter on the Batch API page.
3.  **[#69069] feat(cli-rs): graduate quiet chrome, sliding drawers, the model picker and automations** – Five experimental UI features graduate to stable status in the CLI-RS client.
4.  **[#69082] fix(cli-rs): share equal model lists and stop rebuilding list rows per key** – Optimizes model catalog rendering by preventing list row rebuilds per key.
5.  **[#69080] fix(cli-rs): free the syntax trees of mounted diffs** – Reduces memory overhead by discarding tree-sitter trees from mounted edits, patches, and Code Mode diffs.
6.  **[#69077] fix(cli-rs): read prompts older than the loaded pages from the server** – Fixes memory plan step 7a, ensuring the newest page is read correctly on reconnect/refresh.
7.  **[#69075] fix(cli-rs): reconcile a head read without copying the loaded history** – Optimizes history reading to avoid unnecessary copies.
8.  **[#69074] fix(app): raise the current tab in light themes** – Fixes tab rendering issue where the current tab was painted with a pressed overlay in light themes.
9.  **[#69072] fix(core): retry MCP connects on Node fetch failures that carry their code on the cause** – Closes #69070; fixes MCP connect retries on Node.js by properly handling `cause` code in fetch errors.
10. **[#68961] fix(util): preserve CRLF in patch updates** – Fixes a bug where `apply_patch` converted CRLF files into mixed-ending files.

### **Feature Request Trends**
The most requested feature directions this cycle center on **desktop organization and UI polish**. There is strong demand for "location-scoped" tab strips (`#68191`) to show only sessions of the current directory, custom accent colors for tabs (`#54364`), and the ability for automations to create new top-level chats per run (`#69064`) to prevent context bloat. Additionally, users are pushing for **structured JSON Schema output** for the V2 Session API (`#65530`) to enable more predictable tool outputs.

### **Developer Pain Points**
Several high-frequency frustrations emerged today:
*   **Windows Stability**: A cluster of bugs specific to the Windows desktop app, including infinite loading spinners, invisible terminal text in light themes, and absolute path handling issues in references.
*   **Free Tier Confusion**: Recurring issues where free message quotas are incorrectly reported as exhausted immediately at session start (`#69065`) or persist incorrectly after model switches/new sessions (`#69076`).
*   **MCP Tool Cache Instability**: The discovery and caching of MCP tools is fragile, wiping clean on server changes (`#69056`) and failing to retain error codes during network failures (`#69070`).
*   **CLI-RS Performance**: A suite of PRs (#69071, #69075, #69079) indicates an ongoing effort to optimize the Rust-based CLI client's memory usage and rendering performance, specifically around diff trees and history management.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest
**Generated:** 2026-12-08

### 1. Today's Highlights
The Qwen Code ecosystem saw significant stability and developer experience improvements today. A key release (v0.29.6) introduced compile-time-validated `maxTurns` limits for extension subagents, preventing runaway agent loops. Concurrently, the Desktop client (v0.29.6) and TypeScript SDK (v0.1.47) were bundled with this CLI version, addressing prior hosting reliability issues where dead session holders would block queued prompts. Despite these fixes, CI gates continue to strain under hosted harness MySQL load, with several persistent test failures dominating the issue tracker.

### 2. Releases
*   **v0.29.6**: Released with the headline feature of enforcing `maxTurns` for extension subagents ([#19280](https://github.com/QwenLM/qwen-code/pull/19280)), alongside standard reliability patches for hosted harness sessions.
*   **v0.29.6-nightly.20261207.38f7c8bf**: Nightly build released, bundling CLI version 0.29.6.
*   **SDK TypeScript v0.1.47**: Bundles CLI 0.29.6, updating the JavaScript/TypeScript development kit to match the latest runtime.

### 3. Hot Issues (Top 10)
1.  **[#18258](https://github.com/QwenLM/qwen-code/issues/18258)** (Open, 226 comments): Managed Agent CI gate failure on MySQL 8.4/Java 21. A critical blocker for Java SDK users, indicating systemic stability issues in the hosted agent environment.
2.  **[#19506](https://github.com/QwenLM/qwen-code/issues/19506)** (Open, 5 comments): Manual `/compress` fails to recover sessions after large MCP results exceed provider input limits. Highlights a friction point in context management during long-running tasks.
3.  **[#19518](https://github.com/QwenLM/qwen-code/issues/19518)** (Open, 2 comments): CLI `serve` session route file size ratchet hit (14.3k lines). A developer ergonomics issue where file-size limits trigger "red" warnings with minimal changes.
4.  **[#19515](https://github.com/QwenLM/qwen-code/issues/19515)** (Open, 2 comments): Core usage-discovery residuals and Rust depth-1 walk dedup. Reflects ongoing cleanup efforts following recent core refactors.
5.  **[#19521](https://github.com/QwenLM/qwen-code/issues/19521)** (Open, 1 comment): Flaky E2E test in `web-shell.session-list.mobile.spec.autofix`. Illustrates the ongoing struggle with test reliability in the CI pipeline.
6.  **[#19222](https://github.com/QwenLM/qwen-code/issues/19222)** (Open, 1 comment): Managed Agent harness crashes on MySQL. Another instance of the hosted infrastructure instability seen in #18258.
7.  **[#19491](https://github.com/QwenLM/qwen-code/issues/19491)** (Open): WebShell permission vote reconciliation during SSE disconnection. Important for reliability of the interactive Web interface.
8.  **[#19504](https://github.com/QwenLM/qwen-code/issues/19504)** (Open): Feature to update local extensions from a verified ZIP. A new capability for extension management in the Serve mode.
9.  **[#19513](https://github.com/QwenLM/qwen-code/issues/19513)** (Open): Reclaiming drained external Shell capture channels. Fixes a resource leak in the managed agent's external workspace handling.
10. **[#19512](https://github.com/QwenLM/qwen-code/issues/19512)** (Open): Preserving microcompaction across session resume. Ensures optimized context is retained when switching between sessions.

### 4. Key PR Progress (Top 20)
1.  **[#19517](https://github.com/QwenLM/qwen-code/pull/19517)**: Fix core aggregation of cancelled/stale PR checks. Improves developer workflow by preventing stale CI failures from blocking merges.
2.  **[#19426](https://github.com/QwenLM/qwen-code/pull/19426)**: feat(ask-user): structured recommended option field and CLI i18n. Modernizes the interactive CLI query flow with localization support.
3.  **[#19271](https://github.com/QwenLM/qwen-code/pull/19271)**: chore(core): unexport internal session-search helpers. Cleans up the public API surface and deduplicates scanner logic.
4.  **[#19520](https://github.com/QwenLM/qwen-code/pull/19520)**: refactor(core): consolidate catalog transcript opens. Migrates readers to a shared helper, reducing code duplication.
5.  **[#19474](https://github.com/QwenLM/qwen-code/pull/19474)**: perf(serve): take catalog fast path on paged session reads. Optimizes session reading performance for organized views.
6.  **[#19487](https://github.com/QwenLM/qwen-code/pull/19487)**: fix(serve): tighten PR-watch release guard and session route ratchet. Enforces file size limits and release guards concurrently.
7.  **[#19511](https://github.com/QwenLM/qwen-code/pull/19511)**: fix(web-shell): preserve replies when input history fails. Enhances resilience of the WebShell browser experience.
8.  **[#19513](https://github.com/QwenLM/qwen-code/pull/19513)**: fix(managed-agent): reclaim drained external Shell capture channels. Prevents channel accumulation leaks in external workers.
9.  **[#19016](https://github.com/QwenLM/qwen-code/pull/19016)**: fix(web-shell): custom tag labels in session titles. Improves UX for sessions started with custom tags.
10. **[#19491](https://github.com/QwenLM/qwen-code/pull/19491)**: fix(web-shell): reconcile accepted permission votes on SSE disconnect. Ensures permission states are synced correctly after network interruptions.
11. **[#19504](https://github.com/QwenLM/qwen-code/pull/19504)**: feat(serve): update local extensions from verified ZIP. Allows extension updates without full reinstallation.
12. **[#19256](https://github.com/QwenLM/qwen-code/pull/19256)**: fix(serve): bound unattached sub-session background shells to parent and idle TTL. Prevents background shells from running indefinitely in sub-sessions.
13. **[#19463](https://github.com/QwenLM/qwen-code/pull/19463)** (Closed): fix(core,cli): harden creation metadata no-follow open and sync recovery. Closes documentation and logic gaps in session creation.
14. **[#19519](https://github.com/QwenLM/qwen-code/pull/19519)**: fix(serve): close virtual subagent SSE streams on client detach. Binds client IDs to event streams for virtual sub-agents.
15. **[#19459](https://github.com/QwenLM/qwen-code/pull/19459)** (Closed): perf(serve): initialize worktree sessions in one step. Optimizes session initialization latency.
16. **[#19514](https://github.com/QwenLM/qwen-code/pull/19514)**: fix(serve): answer proven not_started Shell batch after start failure. Handles failed start batches cleanly instead of stalling turns.
17. **[#19512](https://github.com/QwenLM/qwen-code/pull/19512)**: fix(core): preserve microcompaction across session resume. Persists microcompaction edits in the transcript for replay on resume.
18. **[#19497](https://github.com/QwenLM/qwen-code/pull/19497)**: perf(managed-agent): check the Turn lease in event ingest. Optimizes the Turn dispatch check to be atomic, reducing database round trips.
19. **[#19508](https://github.com/QwenLM/qwen-code/pull/19508)**: test(cli): settle model tool batches through shared loop. Ports Ink hook tests to a shared loop, modernizing the TUI architecture.
20. **[#19455](https://github.com/QwenLM/qwen-code/pull/19455)** (Closed): perf(serve): filter recent prompt ledgers before reading transcripts. Inverts scan order for efficient recovery scans.

### 5. Feature Request Trends
*   **Context & Compression Management**: Issues #19506 and #18258 point to a strong demand for better handling of token limits. Developers are frustrated by automatic compaction thresholds failing to prevent "input length" errors during MCP tool execution, requesting more granular control over when and how context is compressed.
*   **Developer Experience (DX) & Tooling**: There is a clear trend toward reducing friction in the CLI and WebShell. Requests focus on file-size ratchets (#19518), preserving reply history during failures (#19511), and improving test reliability/autofix workflows (#19521). The community is actively refining the "ergonomics" of the tool rather than just adding raw capabilities.
*   **Hosted Infrastructure Stability**: A recurring sub-theme is the reliability of the hosted harness. Multiple CI failures (#18258, #19222) and the "dead session holder" prompt blocking indicate that stability of the backend infrastructure is a prerequisite for feature adoption.

### 6. Developer Pain Points
*   **CI Pipeline Fragility**: The issue tracker is dominated by "Managed Agent gate" failures related to MySQL and Java timeouts. This creates a high barrier to entry for Java SDK users and slows down the release cycle significantly.
*   **File-Size Ratchets & Monolithic Files**: The `serve` session route file hitting 14.3k lines (#19518) is a frequent trigger for "red" warnings, frustrating developers making small, iterative changes. The lack of modularization in session routing is a persistent friction point.
*   **Session State Management**: Problems persist around session resumption and context retention. Issues involve microcompaction not surviving resume (#19512), failed compressions blocking recovery (#19506), and SSE disconnections losing permission votes (#19491). Developers need more robust "session continuity" guarantees.
*   **Extension Lifecycle Management**: While new features like updating extensions from ZIP (#19504) are being added, the underlying management of extension channels and capture limits in managed agents remains complex and prone to leaks (channels accumulating indefinitely).

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

### DeepSeek TUI Community Digest
**Generated:** 2026-12-08
**Repository:** [github.com/Hmbown/DeepSeek-TUI](https://github.com/Hmbown/DeepSeek-TUI)

---

### 1. Today's Highlights
The DeepSeek TUI repository saw minimal activity today, with 3 new Pull Requests focused on dependency updates and documentation. The most significant change is the update to `serde_json` and `rustix` in the lockfile to resolve security advisories, ensuring a safer build environment. Community contributors are actively refining the Chinese localization and overall codebase health.

### 2. Releases
No new releases were published in the last 24 hours.

### 3. Hot Issues (Top 10)
*   **[#7738](https://github.com/codewhale-hq/Codewhale/issues/7738)** - *health digest 2026-12-07*: This weekly digest highlights ongoing CI stability issues on `main`, specifically blocking unblocking `serde_json` advisories. It matters as it impacts the reliability of the core build pipeline.
*   **[#7583](https://github.com/codewhale-hq/Codewhale/issues/7583)** - *health digest 2026-11-30*: A recurring weekly health check revealing persistent Rust failures on `main`. It matters because it signals underlying dependency or compilation stability challenges that need addressing.
*   **[#7742](https://github.com/codewhale-hq/Codewhale/pull/7742)** (Linked Issue): Fixes `serde_json` and `rustix` version locks to address RUSTSEC advisories. It matters for maintaining a secure and up-to-date dependency tree.

### 4. Key PR Progress (Top 10)
*   **[#7742](https://github.com/codewhale-hq/Codewhale/pull/7742)** - *fix(pet): update serde_json and rustix in the TUI lockfile*: Updates `serde_json` from 1.0.151 to 1.0.157 to resolve critical RustSec vulnerabilities (RUSTSEC-2026-0649 and RUSTSEC-2026-0650). This is a necessary security patch for the project's Cargo workspace.
*   **[#7741](https://github.com/codewhale-hq/Codewhale/pull/7741)** - *docs(zh_hans): align composer wording and the zh-Hans locale terms*: Aligns Simplified Chinese documentation with the official glossary, specifically fixing terminology drift for the "composer" feature. Improves accessibility for Chinese-speaking users.
*   **[#7740](https://github.com/codewhale-hq/Codewhale/pull/7740)** - *docs(zh_hans): unify split terminology and extend the glossary*: Unifies inconsistent Chinese translations of split terms within the documentation. Enhances consistency and clarity of the user interface for the locale.
*   **[#7739](https://github.com/codewhale-hq/Codewhale/pull/7739)** - *docs(zh_hans): fix "welcome" wording in locale*: Corrects specific "welcome" phrasing in the Simplified Chinese locale files to match the intended user experience.
*   **[#7737](https://github.com/codewhale-hq/Codewhale/pull/7737)** - *chore: update translations*: General update to translation files, likely consolidating or refreshing existing locale strings.
*   **[#7736](https://github.com/codewhale-hq/Codewhale/pull/7736)** - *docs: some trivial updates*: Minor documentation tweaks to improve clarity or formatting.
*   **[#7735](https://github.com/codewhale-hq/Codewhale/pull/7735)** - *docs(zh_hans): update wording*: Updates specific wording within the Chinese documentation to better reflect the product's features or user flows.
*   **[#7734](https://github.com/codewhale-hq/Codewhale/pull/7734)** - *docs: fix typos*: Standard typo fixes across the documentation to improve professionalism and readability.
*   **[#7733](https://github.com/codewhale-hq/Codewhale/pull/7733)** - *docs: some trivial updates*: Additional minor documentation refinements.
*   **[#7732](https://github.com/codewhale-hq/Codewhale/pull/7732)** - *docs: some trivial updates*: Continuation of the minor documentation update trend observed today.

### 5. Feature Request Trends
Analysis of recent issues indicates a strong focus on **localization and internationalization**. There is a concerted effort to align Simplified Chinese (`zh_Hans`) documentation with English source terms and glossaries. Additionally, developers are actively working on **dependency security and CI stability**, specifically targeting Rust workspace health and resolving security advisories to ensure a stable build pipeline.

### 6. Developer Pain Points
*   **Locale Drift:** A recurring theme is the drift of Simplified Chinese documentation from the English glossary and locale files. Contributors are spending significant effort realigning terminology (e.g., "composer" vs. "输入区") to ensure consistency across languages.
*   **Rust Workspace Stability:** Persistent failures and advisory alerts on the `main` branch indicate a pain point regarding the stability of the Rust dependency chain. Keeping `serde_json` and other crates updated without breaking the build is a frequent operational challenge.
*   **Security Patching:** The need to regularly update dependencies like `serde_json` to mitigate RustSec advisories is a high-frequency task, reflecting the community's focus on maintaining a secure codebase.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*