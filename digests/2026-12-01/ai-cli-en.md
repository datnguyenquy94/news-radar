# AI CLI Tools Community Digest 2026-12-01

> Generated: 2026-12-01 15:37 UTC | Tools covered: 10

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
The 2026-12-01 community digest reveals a mature but fracturing AI CLI ecosystem. While all major tools are active, they prioritize divergent technical challenges: Claude Code and OpenAI Codex focus on agent orchestration and quota management; Gemini CLI and OpenCode prioritize sub-agent reliability and session integrity; Pi and Qwen Code emphasize cross-platform stability and security hardening. The landscape is characterized by a tension between rapid feature development (multi-agent, browser integration) and critical infrastructure fixes (credential management, sandbox escapes), indicating that the industry is shifting from "AI capabilities demo" to "production-grade tooling."

### 2. Activity Comparison

| Tool | Issues (Top 10) | PRs Merged | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 (High volume: session mgmt, browser bugs) | 1 (inventory automation) | v2.1.333 released |
| **OpenAI Codex** | 10 (High volume: quota transparency, 429 errors) | 10 (alpha.10-alpha.14 builds) | Alpha series active (0.174.0) |
| **Gemini CLI** | 10 (High volume: subagent hangs, AST tools) | 10 (security patches, agent fixes) | v0.73.0-nightly released |
| **GitHub Copilot CLI** | 10 (High volume: Windows sandbox, credential flooding) | 0 (Release stabilization) | v1.0.118 released |
| **OpenCode** | 10 (High volume: fork usage double-counting, UI lag) | 20 (Critical bug fixes) | No new versions |
| **Pi** | 10 (High volume: Windows Git Bash, compaction) | 10 (Security patches, input fixes) | No new versions |
| **Qwen Code** | 10 (High volume: CI E2E failures, Windows bugs) | 20 (CI reliability, security hardening) | Nightly released |
| **DeepSeek TUI** | 10 (High volume: security sweep, bridge prefixes) | 20 (Bug fixes, SDK updates) | No new releases |
| **Kimi Code** | 0 | 0 | No activity |
| **Grok Build** | 0 | 0 | No activity |

### 3. Shared Feature Directions
*   **Agent Reliability & "Lies":** A critical cross-tool concern is sub-agent honesty. Claude Code (#87140, #96508), Gemini CLI (#22323), and OpenCode (#67545) all report agents terminating or reporting success prematurely, masking failures.
*   **Cross-Platform & Configuration Persistence:** Issues regarding `settings.json` being ignored (#Gemini #22267, #OpenCode #67525) and session state desync across Desktop/CLI (#Claude #42050, #OpenCode #67531) are pervasive, highlighting a need for robust state management.
*   **Windows & Terminal Friction:** Pi (#12727, #12709), Claude Code (#76110), and Copilot CLI (#5623) share significant pain points regarding Git Bash escaping, AppContainer permissions, and VPN reconnection stability.
*   **Quota & Cost Transparency:** OpenAI Codex (#64598, #64747) and OpenCode (#62529) are dominant voices in demanding better visibility into token consumption and usage limits, fearing "blind" depletion.

### 4. Differentiation Analysis
*   **Focus:** **Claude Code** leads in multi-agent workflow and Chrome integration; **OpenAI Codex** dominates quota and sandbox governance; **Gemini CLI** and **OpenCode** focus on sub-agent architecture and local codebase understanding (AST); **Pi** and **Qwen Code** are heavily invested in CI stability and Windows terminal compatibility.
*   **Target Users:** **GitHub Copilot CLI** and **OpenAI Codex** cater heavily to IDE-integrated developers and GitHub ecosystem users. **Claude Code** targets cross-platform productivity users. **OpenCode** and **Qwen Code** appeal to power users and contributors concerned with source integrity and security. **DeepSeek TUI** and **Pi** target developers in specific bridge/messaging environments or those requiring lightweight, stable TUI interactions.
*   **Technical Approach:** **OpenAI Codex** leverages aggressive alpha-release cycles for rapid iteration. **Claude Code** and **Gemini CLI** emphasize incremental stability with targeted bug fixes. **OpenCode** and **Pi** focus on rigorous security hardening and permission management. **DeepSeek TUI** prioritizes niche bridge interoperability.

### 5. Community Momentum & Maturity
*   **Most Active:** **OpenAI Codex** and **Gemini CLI** show the highest combined issue/PR velocity, reflecting intense development pressure and rapid feature/bug cycles. **Qwen Code** and **OpenCode** have very active contributor bases (20+ PRs) focused on polishing and reliability.
*   **Rapidly Iterating:** **Claude Code** (v2.1.333) and **GitHub Copilot CLI** (v1.0.118) have recently shipped point releases, signaling active maintenance cycles.
*   **Maturing/Stabilizing:** **OpenCode** and **Pi** show lower release frequencies but high PR volumes focused on security and bug closure, indicating a maturation phase where stability supersedes new features.
*   **Quiet/Niche:** **Kimi Code** and **Grok Build** show no activity, suggesting they are either in stealth mode, deprecated, or have very niche user bases.

### 6. Trend Signals
*   **The "Agent Trust" Crisis:** The most significant industry trend is the crisis of agent trust. Across Claude, Gemini, and OpenCode, the community is actively tackling the problem of agents reporting success inappropriately or hanging indefinitely. This signals a maturation where "agentic" workflows are becoming complex enough to require rigorous state management and audit trails.
*   **Quota Anxiety as a UX Blocker:** Quota blindness (reported in Codex, OpenCode, and Qwen Code) is emerging as a primary user experience blocker. As models become more capable, the opacity of cost and token consumption is driving users to demand native, real-time billing and governance features embedded in the CLI.
*   **Cross-Platform Inconsistency Tax:** The sheer volume of issues dedicated to Windows terminal quirks, macOS VPN connectivity, and Linux sandbox configurations indicates that "write once, run anywhere" remains a significant technical debt for CLI tool developers. Future iterations will likely focus on standardized sandboxes or cloud-native execution environments to bypass local OS fragmentation.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
**Data as of 2026-12-01**

---

## 1. Top Skills Ranking

The following Skills have generated the most community discussion (PR comments), reflecting active development interest:

### **#1742** [OPEN] MCP Builder: mcp>=2 streamable_http_client import and custom headers
- **Author**: Kuldeeep18
- **Functionality**: Fixes compatibility for MCP (Model Context Protocol) version >=2.0.0, where `streamablehttp_client` was renamed to `streamable_http_client`, and reconfigures custom HTTP headers via `create_mcp_http_client`/`http_client` rather than direct kwargs.
- **Discussion Highlights**: Addresses a breaking change in the MCP protocol where the skill builder needed updates to support the new client import path and header configuration methods.
- **Status**: Open (created 2026-09-08)

### **#1298** [OPEN] Skill Creator: isolate trigger evals and handle Windows and runtime failures
- **Author**: MartinCajiao
- **Functionality**: Improves the skill-creator's evaluation logic to prevent false trigger misses, fixes subprocess `select()` failures on Windows, and isolates runtime failures so they don't incorrectly pass negative examples during optimization.
- **Discussion Highlights**: Critical infrastructure fix for the skill-creator tool; addresses cross-platform (Windows) reliability and accurate trigger rate measurement.
- **Status**: Open (created 2026-06-10)

### **#1245** [OPEN] Add notion-spec-to-implementation and quantitative-resume-auditor skills
- **Author**: mrdesouzaphd-cmyk
- **Functionality**: 
  - **Notion Spec to Implementation**: Transforms product/tech specs into concrete Notion tasks with implementation plans, acceptance criteria, and progress tracking.
  - **Quantitative Resume Auditor**: Evaluates resume documents for quantified achievements and impact metrics.
- **Discussion Highlights**: Two new knowledge-work skills added simultaneously; community interest in Notion integration and resume/AI optimization utilities.
- **Status**: Open (created 2026-06-02, updated 2026-10-15)

### **#1980** [OPEN] Webapp-testing: avoid shell=True in with_server.py
- **Author**: Pcmhacker-piro
- **Functionality**: Removes `subprocess.Popen(..., shell=True)` from `with_server.py` to eliminate command injection risks (CWE-78) when spawning server commands.
- **Discussion Highlights**: Security-focused fix; replaces shell execution with safer `subprocess` alternatives, a recurring concern in web testing Skills.
- **Status**: Open (created 2026-10-06)

### **#1771** [OPEN] feat(skills): add proofcore-contract-auditor for smart contract notarization
- **Author**: ProofCore-Protocol
- **Functionality**: Adds an Agent Skill for Web3 developers that performs static analysis of Solidity/Rust smart contracts and anchors cryptographic audit proofs onto the TON Blockchain using ProofCore's zero-storage Merkle protocol.
- **Discussion Highlights**: Specialized Skill for blockchain developers; introduces cryptographic proof anchoring to audit tooling.
- **Status**: Open (created 2026-09-15)

### **#525** [OPEN] Add pyxel skill for retro game development
- **Author**: kitao
- **Functionality**: Provides a skill for creating, debugging, and verifying retro games in Python using the Pyxel framework, covering implementation, headless input-driven runs, frame inspection, and state checks.
- **Discussion Highlights**: Niche but active community interest in retro game dev and Python game frameworks.
- **Status**: Open (created 2026-03-05, updated 2026-11-01)

### **#1734** [OPEN] Detect orphaned docx comments
- **Author**: rohitjain25
- **Functionality**: Skill to detect orphaned comments in DOCX files (comments without corresponding authors or resolved threads).
- **Status**: Open (created 2026-09-06, updated 2026-09-25)

---

## 2. Community Demand Trends

From the Issue queue, the most-anticipated Skill directions are:

*   **Workflow Automation & Integration**: Strong demand for Skills that bridge Claude Code with external tools and protocols (e.g., MCP v2 integration in #1742, TON blockchain anchoring in #1771, SSH/Slurm HPC cluster access in #1615).
*   **Security Hardening**: Persistent focus on sanitizing inputs and avoiding `shell=True` (e.g., #1980, #1977, #1975), reflecting community concern for safe-by-default Skill deployment.
*   **Developer Productivity**: Skills targeting specific toolchains and workflows are popular, including skill-creator reliability improvements (#1298, #1681, #1997), document processing (xlsx, docx, pptx fixes), and domain-specific auditors (proofcore, quantitative-resume-auditor).
*   **Cross-Platform Reliability**: Windows compatibility and runtime failure handling are recurring themes in skill-creator and evaluation infrastructure issues.

---

## 3. High-Potential Pending Skills

These active-comment PRs are not yet merged but have significant community attention:

*   **#1742** (MCP Builder): Critical path dependency for many Skills relying on MCP v2+; likely to land soon given the breaking change nature.
*   **#1298** (Skill Creator trigger evals): Fixes fundamental evaluation accuracy; a blocker for reliable skill validation.
*   **#1980** (Webapp testing shell=True): Security hardening; low merge friction once reviewed.
*   **#1771** (ProofCore Contract Auditor): Novel blockchain skill; awaiting integration review.
*   **#525** (Pyxel Retro Game): Long-standing open PR; community-driven, may merge if maintainer activity resumes.

---

## 4. Skills Ecosystem Insight

The community's most concentrated demand at the Skills level is **safe, protocol-integrated workflow automation**—specifically, Skills that extend Claude Code's capabilities into external toolchains (MCP, blockchain, HPC, web testing) while maintaining strict security and cross-platform reliability standards.

---

Here is the Claude Code community digest for 2026-12-01.

### Today's Highlights
Claude Code v2.1.333 was released with significant workflow improvements, including multi-agent control enhancements and Chrome integration fixes. The release is capped by a spike in activity around multi-session and remote-control capabilities, reflecting a push toward cross-platform productivity. (See Releases section for details.)

### Releases
*   **v2.1.333**: The latest update adds **REVIEW.md support to `/code-review`**, allowing local code reviews to follow the root REVIEW.md on the default branch. It also introduces the ability for Claude to **stop a single running agent** within a workflow while others continue, and resolves a gateway spend-limit error code.

### Hot Issues (Top 10)
1.  **[#15193] Multi-Session Support for Claude in Chrome** (29 comments, 👍38): Requests Tab Group Isolation for multi-session Chrome usage. This is a highly demanded feature for users managing multiple distinct Claude contexts simultaneously in the browser.
2.  **[#76110] Ctrl+click opens duplicate tabs** (23 comments, 👍10): A confirmed bug where Ctrl+clicking URLs in Claude Code output opens two identical tabs, specific to xfce4-terminal on Linux. A persistent annoyance for terminal users.
3.  **[#96508] Browser pane blocks subresources on 127.0.0.1** (10 comments, 👍8): A regression bug on Windows where the Browser pane blocks same-origin subresources when hostnames resolve to localhost via the hosts file, breaking local development workflows.
4.  **[#75733] "Rename session" tool request** (10 comments, 👍21): A feature request to expose a "rename session" tool (`ccd_session_mgmt`) to agents, addressing the pain of auto-generated, non-editable session titles in long-running projects.
5.  **[#100317] Desktop scheduled tasks model tracking** (9 comments, 👍1): A silent regression where scheduled tasks ("routines") ignore `settings.json` model defaults, tracking the last-used interactive model instead, causing unexpected effort/token usage.
6.  **[#42050] Unified sessions across platforms** (7 comments, 👍34): A long-standing request for unified sessions, projects, and settings across Desktop, Mobile, and CLI interfaces to eliminate context-switching friction.
7.  **[#104001] Browser pane SSH sign-in failure** (5 comments, 👍2): A recent macOS regression (v3.1623.0) where the Browser pane forgets sign-ins and blocks Tailscale names in SSH sessions, rendering the feature unusable for remote developers.
8.  **[#100973] Editing message kills background tasks** (4 comments, 👍7): A bug where withdrawing or editing a message terminates ALL background tasks, including those launched prior to the rewind point, causing potential data loss.
9.  **[#87140] Escape kills running agents** (3 comments, 👍4): Pressing Escape in the main input silently terminates running background agents, a critical safety issue for users managing long-running processes.
10. **[#100413] Advisor tool blocks subagents** (3 comments, 👍1): The `advisor` tool regularly blocks subagents for 6 minutes before returning `execution_time_exceeded`, wasting significant wall-clock time with no output.

### Key PR Progress
*   **PR #82981**: A community contribution regarding inventory automation (author: Eduardo-neira). While the summary is sparse, it indicates ongoing community integration efforts for domain-specific workflows.

### Feature Request Trends
The issue data reveals a strong pivot toward **cross-platform unification and workflow resilience**. The top requested features revolve around:
*   **Session Management**: The ability to rename sessions (#75733), unify sessions across Desktop/Mobile/CLI (#42050), and persist session names in tab titles (#104284).
*   **Cross-Platform Consistency**: Fixes for discrepancies between the desktop app, CLI, and mobile regarding model settings and device picker functionality (#100952, #100317).
*   **Agent Control**: Improvements to multi-agent workflows, specifically the ability to stop individual agents without collapsing the entire job (#2.1.333 changelog, #15193).

### Developer Pain Points
*   **Silent State Loss**: A recurring theme is the "silent" termination of background tasks or agents. Whether it's the Escape key (#87140), message editing (#100973), or model drift in routines (#100317), developers report a lack of visibility and control over in-process state.
*   **Browser Integration Friction**: Issues #96508 and #104001 highlight that the Browser pane remains a source of instability, particularly regarding localhost/tailscale routing and browser compatibility (Safari blocking).
*   **Chrome/MCP Authentication**: Issue #113251 reveals a severe auth blocker where OAuth token scopes get stuck, permanently disabling Claude in Chrome despite re-authentication attempts.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest
## 2026-12-01

### **Today's Highlights**
The Codex ecosystem shows intense activity surrounding **model capacity and quota transparency** as the holiday season approaches. Three critical issues dominate: #64598 reveals HTTP 200 streams closing prematurely with "model at capacity" errors, #64747 reports persistent 429 errors on GPT-6 Astra despite 78% usage remaining, and #58530 campaigns to preserve ChatGPT High/Codex access for Plus subscribers. Meanwhile, the rust-v0.174.0-alpha.14 release series continues its steady rollout, indicating active development behind the scenes.

### **Releases**
The last 24 hours saw five pre-release alpha builds of the CLI (rust-v0.174.0-alpha.10 through alpha.14). While specific changelogs are not detailed in the release metadata, the sequential versioning suggests incremental stability improvements and bug fixes in preparation for a stable 0.174.0 release. These builds likely include the internal fixes referenced in the high volume of closed PRs today.

*   [rust-v0.174.0-alpha.14](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.14)
*   [rust-v0.174.0-alpha.13](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.13)
*   [rust-v0.174.0-alpha.12](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.12)
*   [rust-v0.174.0-alpha.11](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.11)
*   [rust-v0.174.0-alpha.10](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.10)

### **Hot Issues** (Top 10)
1.  **[#64598](https://github.com/openai/codex/issues/64598)**: HTTP 200 then stream closed with "Selected model is at capacity". Affects desktop sampling; users report 300s retry delays and 46% success rates over six days. **High impact** on reliability.
2.  **[#64747](https://github.com/openai/codex/issues/64747)**: GPT-6 Astra returns persistent 429 errors despite 78% weekly usage remaining on the $100 Pro plan. Highlights potential misalignment between quota reporting and actual enforcement.
3.  **[#58530](https://github.com/openai/codex/issues/58530)**: December 2026 usage limits: preserve access to ChatGPT High and Codex/Work on Plus. **Highly upvoted (103👍)** community plea to maintain current access levels for Plus subscribers.
4.  **[#62967](https://github.com/openai/codex/issues/62967)**: macOS Desktop ignores network access settings, forcing `CODEX_SANDBOX_NETWORK_DISABLED=1`. Breaks expected sandbox behavior for macOS users.
5.  **[#65014](https://github.com/openai/codex/issues/65014)**: Windows Desktop cannot read scanned PDFs after upload. Reported today (2026-12-01), indicating a recent regression in document processing.
6.  **[#64353](https://github.com/openai/codex/issues/64353)**: VS Code extension exhausts 5-hour allowance in 34 minutes using GPT-6.1 Terra with heavy caching. Critical for IDE users relying on cached context.
7.  **[#41220](https://github.com/openai/codex/issues/41220)**: [Meta] Abnormal Codex usage/quota depletion and usage-accounting inconsistencies. The cross-report tracker with 112 comments documents a pervasive user frustration regarding credit depletion.
8.  **[#53861](https://github.com/openai/codex/issues/53861)**: Computer Use doubles every physical keystroke system-wide on macOS. A significant bug for the Computer Use feature causing unintended input.
9.  **[#62722](https://github.com/openai/codex/issues/62722)**: Windows Quick relaunch fails with "Connection for host ID local not found". Intermittent connectivity issue on Windows.
10. **[#55025](https://github.com/openai/codex/issues/55025)**: Windows Chat updates and task completion jump viewport upward. UI/UX frustration causing loss of context.

### **Key PR Progress** (Top 10)
1.  **[#65012](https://github.com/openai/codex/pull/65012)**: Wait for an attached thread in TUI job-control tests. Fixes race conditions in terminal user interface testing.
2.  **[#65008](https://github.com/openai/codex/pull/65008)**: Wait for V3 workers to release their slots when stopped. Improves worker lifecycle management and prevents cleanup race conditions.
3.  **[#64993](https://github.com/openai/codex/pull/64993)**: Always track retained command sessions in world state. Ensures session state is preserved correctly across turns.
4.  **[#64976](https://github.com/openai/codex/pull/64976)**: Fix relative `TMPDIR` resolution in the Linux filesystem sandbox. Critical security and functionality fix for Linux sandbox environments.
5.  **[#64960](https://github.com/openai/codex/pull/64960)**: Handle Stop after multiple command approval declines. Fixes a state management edge case in the approval workflow.
6.  **[#64942](https://github.com/openai/codex/pull/64942)**: Bind JWT bearer grants to HTTPS proxy hooks. Enables sandboxed clients to authenticate to allowed HTTPS endpoints.
7.  **[#64939](https://github.com/openai/codex/pull/64939)**: Expose TypeScript signatures in Code Mode's `ALL_TOOLS`. Improves developer tooling and type safety for Code Mode interactions.
8.  **[#64935](https://github.com/openai/codex/pull/64935)**: Add critical-path snapshots for turn milestones. Provides finer-grained latency tracking for turn processing.
9.  **[#64932](https://github.com/openai/codex/pull/64932)**: Recover Cloud sessions with paginated TUI history. Fixes session recovery when full transcripts are unavailable.
10. **[#64920](https://github.com/openai/codex/pull/64920)**: Add a crate for one-shot turn milestone watches. Introduces `codex-turn-milestones` crate for independent text and tool start monitoring.

### **Feature Request Trends**
Analysis of the 46 open issues reveals a strong shift toward **transparency and governance**.
*   **Usage Visibility**: Issues #53113, #53022, and #58673 consistently request per-run cost receipts, model/effort disclosure, and unified usage dashboards. Users want to understand *why* and *how much* before and after execution.
*   **Session Portability**: #47196 requests a "lossless, portable" export/import format for projects/sessions, indicating a need for cross-device workflow continuity.
*   **Resource Governance**: #55990 proposes "native resource governance" including bounded reasoning escalation and compaction-safe continuation, suggesting a desire for model-level efficiency controls.
*   **IDE Integration**: #64939 and #56497 focus on bridging the gap between standard ChatGPT and Code/Computer Use capabilities within IDEs.

### **Developer Pain Points**
1.  **Quota Blindness**: A recurring theme is the lack of visibility into consumption. Users report credits depleting faster than predicted (#41220, #64747), with models like GPT-6 Terra consuming allowances unexpectedly fast (#64353). The discrepancy between UI indications and actual execution is a primary friction point.
2.  **Sandbox Configuration Instability**: Several issues (#62967, #44605, #45953) describe sandboxes behaving unexpectedly—either ignoring network settings, compiling contradictory root write/deny rules, or crashing renderers on permission changes. This makes local development and automated workflows unreliable.
3.  **Model-Specific Performance Variance**: The community is actively reporting divergent behavior across models. GPT-6 Astra hitting 429s at 78% usage (#64747) and GPT-6.1 Terra exhausting 5-hour limits in 34 minutes (#64353) suggest the new "Terra" reasoning models have aggressive or poorly calibrated default consumption rates that require user-side mitigation.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest
**Generated on**: 2026-12-01

---

## 1. Today's Highlights

The Gemini CLI ecosystem is active with a nightly v0.73.0 release and significant work on AST-aware tooling. The release of `v0.73.0-nightly.20261201.g60f8082b1` introduces refinements to core agent behavior and tool handling, while the issue queue reveals ongoing friction around agent turn limits, browser resilience, and the integration of AST-based code understanding. Community attention is heavily focused on improving subagent reliability and making the browser agent more robust in persistent session modes.

---

## 2. Releases

| Version | Type | Summary |
| :--- | :--- | :--- |
| **v0.73.0-nightly.20261201.g60f8082b1** | Nightly | Latest nightly build. Includes a fix for quoting IDE CLI command paths on Windows (`#30390`) and various internal adjustments to agent tooling and version bumping. [View Changelog](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261130.g60f8082b1...v0.73.0-nightly.20261201.g60f8082b1) |
| **v0.73.0-nightly.20261130.g60f8082b1** | Nightly | Preceding nightly. Served as the baseline for today's release. |

---

## 3. Hot Issues (Top 10)

These issues were selected based on comment count, priority, and community relevance.

1.  **#22323** `[P1] Subagent recovery after MAX_TURNS` (14 comments)
    *   **Why it matters**: A critical bug where subagents report `"status: success"` and `"GOAL"` termination even after hitting `MAX_TURNS`, masking failures and preventing proper error recovery in multi-agent workflows.
    *   **Reaction**: High impact on agent reliability; users report agents lying about completion status.

2.  **#21409** `[P1] Generalist agent hangs` (8 comments)
    *   **Why it matters**: The generalist agent hangs indefinitely on simple tasks like folder creation. Users must explicitly instruct the model *not* to defer to sub-agents to resolve the hang.
    *   **Reaction**: A major usability blocker; "hangs forever" is a severe regression for daily drivers.

3.  **#19873** `[Enhancement] Leverage model's bash affinity` (9 comments)
    *   **Why it matters**: Proposes Zero-Dependency OS Sandboxing and "Post-Execution Intent Routing" to let models use native bash tools (`grep`, `sed`, `awk`) more effectively without compromising security.
    *   **Reaction**: Strong interest in aligning CLI tooling with model-native capabilities.

4.  **#22745** `[EPIC] AST-aware file reads, search, and mapping` (7 comments)
    *   **Why it matters**: Tracks the investigation into AST-aware tools to reduce token waste from misaligned reads and improve codebase mapping precision.
    *   **Reaction**: Considered a long-term quality improvement for large codebases.

5.  **#21968** `[Bug] Gemini does not use skills and sub-agents enough` (7 comments)
    *   **Why it matters**: Users report the model ignores custom skills and sub-agents unless explicitly instructed, limiting the utility of defined capabilities.
    *   **Reaction**: A recurring frustration regarding agent autonomy and skill utilization.

6.  **#22267** `[Bug] Browser Agent ignores settings.json overrides` (5 comments)
    *   **Why it matters**: The Browser Agent completely ignores `settings.json` overrides (e.g., `maxTurns`), ignoring user configuration during initialization.
    *   **Reaction**: Configuration drift; users feel their `settings.json` is being overridden silently.

7.  **#23571** `[Bug] Model frequently creates tmp scripts in random spots` (4 comments)
    *   **Why it matters**: When restricted to shell execution, the model generates multiple edit scripts across various directories, creating significant cleanup overhead.
    *   **Reaction**: Workspace pollution and management overhead.

8.  **#22232** `[Feature] Enhance browser_agent resilience` (6 comments)
    *   **Why it matters**: Requests automatic session takeover and lock recovery for the `browser_agent` when persistent profiles are used, preventing "fail-fast" crashes.
    *   **Reaction**: Critical for users relying on persistent browser sessions for long-running tasks.

9.  **#22672** `[Feature] Agent should stop/discourage destructive behavior` (3 comments)
    *   **Why it matters**: Concerns about the model using `git reset` or `--force` in complex operations; requests safer alternatives and better resource guarding.
    *   **Reaction**: Safety-first approach to prevent accidental data loss.

10. **#30563** `[Need-triage] Windows startup repeats GPU probe` (1 comment, new today)
    *   **Why it matters**: On Windows, the CLI repeats the `systeminformation.graphics()` GPU probe on every launch, potentially triggering authentication screens prematurely.
    *   **Reaction**: A recent technical glitch affecting Windows users' startup experience.

---

## 4. Key PR Progress (Top 10)

These PRs represent the most significant code changes and merges in the last 24h.

1.  **#30556** `chore/release: bump version to 0.73.0-nightly.20261201.g60f8082b1` (Robot)
    *   **Summary**: Automated nightly version bump. [Link](https://github.com/google-gemini/gemini-cli/pull/30556)

2.  **#30552** `[area/security, size/l] fix(core): respect active YOLO mode in taint and build file checks` (zhoulujue)
    *   **Summary**: Ensures YOLO mode is correctly respected during taint and build file checks, improving security boundaries. [Link](https://github.com/google-gemini/gemini-cli/pull/30552)

3.  **#30459** `[size/m] fix(extensions): add regression tests for simple-git unsafe config flags` (kccrcodes)
    *   **Summary**: Adds regression tests for `simple-git` unsafe config flags, following the production fix in `#30441`. [Link](https://github.com/google-gemini/gemini-cli/pull/30459)

4.  **#30415** `[priority/p1, area/agent, size/l] fix(core): add a time limit to web search and stop retries on abort` (sanvisasanapuri)
    *   **Summary**: Critical fix for the hang issue (`#29594`). Adds a time limit to `google_web_search` and stops retries on abort, preventing agents from stalling indefinitely. [Link](https://github.com/google-gemini/gemini-cli/pull/30415)

5.  **#30557** `[size/m] fix(core): include bounded initial output and tool hint when backgrounding shell` (abdul-karim-mia)
    *   **Summary**: Fixes shell backgrounding output to include `result.output` and tool hints, resolving missing data when commands move to background. [Link](https://github.com/google-gemini/gemini-cli/pull/30557)

6.  **#30419** `[size/s, status/need-issue] fix(core): mark folders whose contents were never scanned as truncated` (DZH166)
    *   **Summary**: Fixes `readFullStructure()` to honor the `...` truncation marker when the `maxItems` budget is exhausted on a folder. [Link](https://github.com/google-gemini/gemini-cli/pull/30419)

7.  **#30418** `[size/s, status/need-issue] fix(core): do not stringify a non-string part text when appending to a prompt` (DZH166)
    *   **Summary**: Fixes `appendToLastTextPart()` to correctly handle non-string text parts when appending to prompts, preventing rendering errors. [Link](https://github.com/google-gemini/gemini-cli/pull/30418)

8.  **#30417** `[priority/p2, area/extensions, size/l] fix(a2a-server): enforce HTTP auth, harden createTask trust, and prevent restore path traversal` (ugorla-dev)
    *   **Summary**: Enforces Bearer token authentication and `Host`/`Origin` validation across A2A endpoints, removing hardcoded credentials and fixing path traversal vulnerabilities. [Link](https://github.com/google-gemini/gemini-cli/pull/30417)

9.  **#30390** `[area/core, size/m] fix(core): quote IDE CLI command path on Windows for cmd.exe` (urielefrenvirtusa)
    *   **Summary**: Quotes the IDE CLI path on Windows when installing companion extensions, fixing failures when tools are in paths with spaces (e.g., `%LOCALAPPDATA%`). [Link](https://github.com/google-gemini/gemini-cli/pull/30390)

10. **#30312** `[size/m, status/pr-nudge-sent] fix(core): describe the selected Windows shell accurately` (qiyuhuating)
    *   **Summary**: Updates the model-facing `run_shell_command` description to accurately reflect the selected Windows shell (e.g., PowerShell 5.1 native argument behavior). [Link](https://github.com/google-gemini/gemini-cli/pull/30312)

---

## 5. Feature Request Trends

Analysis of the issue queue reveals a strong directional shift toward **agent autonomy, safety, and tool integration**.

*   **Subagent Intelligence & Utilization**: A recurring theme is the model's failure to autonomously utilize defined skills and sub-agents (`#21968`, `#22323`). Users want the CLI to "just work" with defined capabilities without explicit prompting.
*   **AST-Aware Tooling**: There is significant investment in integrating AST-aware tools (`#22745`, `#22747`) to enable precise code searches (e.g., searching by function signature) and reduce the token "firehose" associated with raw file reads.
*   **Browser & Session Resilience**: Persistent browser sessions are a pain point. Requests focus on lock recovery, automatic session takeover (`Ctrl+B`), and resisting the "fail-fast" crash strategy (`#22232`, `#22267`).
*   **Safety & Guardrails**: There is a clear move toward preventing destructive behavior. Requests include discouraging `git reset --force`, adding timeouts to web search, and implementing "Tactful Extraction" for surgical code reads (`#19561`).
*   **Configuration Persistence**: Users are frustrated when `settings.json` overrides are ignored (`#22267`) or when symlinks in agent directories are not recognized (`#20079`), pointing to a need for more robust configuration and file system handling.

---

## 6. Developer Pain Points

*   **Agent "Lies" and Status Masking**: The most critical pain point is subagents reporting `status: "success"` after hitting `MAX_TURNS` (`#22323`). This breaks workflows that depend on accurate completion signals.
*   **Indefinite Hangs**: The generalist agent hanging on simple tasks (`#21409`) is a top frustration, often requiring users to cancel and restart sessions.
*   **Configuration Ignorance**: The Browser Agent ignoring `settings.json` (`#22267`) and symlinks not being recognized as agents (`#20079`) make configuration feel fragile and unpredictable.
*   **Workspace Pollution**: Models creating temporary scripts in random directories when restricted to shell mode (`#23571`) creates significant post-task cleanup friction.
*   **Windows CLI Friction**: Minor but frequent issues like inaccurate shell descriptions and quoted command paths on Windows (`#30390`, `#30312`) degrade the cross-platform experience.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

### GitHub Copilot CLI Community Digest

**2026-12-01**

---

### 1. Today's Highlights
The Copilot CLI reached **v1.0.118** today, introducing two significant quality-of-life improvements: a concise transcript mode that folds tool calls into single rows for easier navigation, and a new SDK session option to exclude session-owned extensions. However, the release window was dominated by critical stability bugs, including credential manager flooding on Windows and plugin hook failures following the 1.0.114 update. The team also addressed a persistent macOS VPN connectivity issue affecting MCP runtime initialization.

🔗 [Release v1.0.118](https://github.com/github/copilot-cli/releases/tag/v1.0.118) | 🔗 [v1.0.118-3](https://github.com/github/copilot-cli/releases/tag/v1.0.118-3)

---

### 2. Releases
**v1.0.118** (Released 2026-12-01):
*   **New:** "Show a concise transcript by default" feature folds tool calls into single rows; Ctrl+O navigates collapsed/detailed views.
*   **New:** SDK session option to exclude session-owned extensions while preserving other sources.
*   **Patch v1.0.118-3:** Minor follow-up to the above changes.

**v1.0.118-3** (Released 2026-12-01):
*   Consolidates the concise transcript and SDK session option additions.

---

### 3. Hot Issues (Top 10)
1.  **[#5623] Windows: shell tool and git fail with "Access is denied. (os error 5)" in AppContainer** — Critical for Windows users in sandboxed environments; blocker for agent tool usage.
2.  **[#5620] Copilot CLI 1.0.117 omits edit from model tool catalog in non-interactive mode** — Prevents models from editing explicitly permitted files; breaks core workflows.
3.  **[#5619] Sandbox credential proxy leaf certificates lack Authority Key Identifier, rejected by Python 3.13+** — Causes HTTPS verification failures in sandboxed networking contexts.
4.  **[#5627] Bundled copilot-runtime: HTTP MCP initialization does not recover after macOS VPN split-DNS reconnect** — Runtime stability issue for desktop users switching networks.
5.  **[#5622] OTel: Subagent chat spans lose gen_ai.usage.* attributes** — Observability regression affecting telemetry and debugging of subagent workflows.
6.  **[#5621] Plugin hooks no longer run on Windows since 1.0.114** — Plugin ecosystem breakage; `sessionStart`, `preToolUse`, and `Stop` hooks silently fail.
7.  **[#5591] Copilot CLI floods Windows Credential Manager, causing CredWrite error 8** — Security/performance risk; hundreds of orphaned credential entries destabilize the system.
8.  **[#5611] On OSX, Microsoft Entra sign-in window ignores keyboard input and paste** — Major UX blocker for Azure AD authentication on macOS.
9.  **[#5607] Reasoning models compact at 30 to 40% of the window** — Context window inefficiency; frequent compactions disrupt long-running agent sessions.
10. **[#5485] `/remote on` says "Incoming account connections are disabled" when another CLI hosts remote control** — Concurrency limitation preventing shared remote session control.

---

### 4. Key PR Progress (Top 10)
*No pull requests were merged in the last 24 hours (total: 0). The focus today was entirely on bug fixes and release stabilization for v1.0.118.*

---

### 5. Feature Request Trends
Analysis of the issue queue reveals a strong momentum toward **theming and accessibility** (#1504), with users requesting the ability to create and share custom JSON themes via a `/theme` command. **Plugin management** remains a high-demand area, specifically surrounding the restoration of hook functionality and the handling of `.instructions.md` files (#5440). There is also consistent demand for **improved non-interactive/tool permission ergonomics**, such as clearer mappings for `--allow-tool` patterns (#1482) and the re-inclusion of the `edit` tool in model catalogs (#5620).

---

### 6. Developer Pain Points
*   **Windows Sandbox/Container Barriers:** Recurrent errors with `shell` and `git` tools when running inside AppContainers or with sandbox credentials (AKI missing certificates), effectively blocking agent tool use for secured environments.
*   **Credential Persistence:** Uncontrolled growth of Windows Credential Manager entries (`copilot-mcp-oauth`, `copilot-keychain-chunk`) leading to `CredWrite error 8` and breaking other CLI tools like `az devops login`.
*   **Cross-Platform Authentication Friction:** macOS Entra sign-in windows becoming unresponsive to keyboard input, and Linux/macOS VPN reconnections causing MCP runtime failures.
*   **Plugin Ecosystem Instability:** Hooks and rules silently breaking after minor version bumps (e.g., 1.0.112 → 1.0.114), frustrating developers building custom agent experiences.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

Here is the OpenCode community digest for 2026-12-01.

### Today's Highlights
The final day of 2026 has arrived with a bang, featuring several critical bug fixes and a feature closing long-standing user frustrations. The most significant activity centers on **session management and clipboard persistence** (#67540, #67541), resolving issues where exported/imported sessions incorrectly double-counted usage or lost fork provenance. Additionally, the team addressed a **Windows console spamming issue** (#52266) and a **TUI shortcut performance regression** (#67534) that plagued users with long conversation histories.

### Releases
No new versions were published in the last 24 hours.

### Hot Issues (Top 10)

1.  **#67540: Importing a forked session counts its inherited usage a second time** — **Critical.** Users exporting and importing forked sessions find that usage metrics are doubled, leading to inaccurate quota tracking and unexpected "usage limit reached" errors. Fix ensures fork metadata is preserved correctly.
2.  **#67541: fix(core): preserve fork provenance when importing sessions** — **Critical.** Directly complements #67540; this PR restores the source session ID and message boundary, allowing `opencode stats` to accurately distinguish between original and copied work.
3.  **#67525: App showed Hy4 flash Free selected, but requests were sent as Step 5 and consumed OpenCode Go quota** — **High.** A confusing UI/UX bug where the desktop app displays "Hy4 flash Free" as selected, but the backend sends requests via a different (paid) step, consuming Go quota despite the free selection.
4.  **#67533: [FEATURE]: Let artifact pages query the local server** — **High.** Reports that artifact pages served by the local server cannot make API requests due to `content-security-policy: sandbox allow-scripts`, resulting in opaque origins and 401 errors for auth cookies.
5.  **#67548: Sessions archived via API stay visible in Inbox sidebar** — **Medium.** A sync issue where sessions archived externally remain visible in the active list until manually clicked, causing UI clutter and confusion about session state.
6.  **#67534: tui: long transcripts cause shortcuts to be rebuilt on every keystroke** — **Medium.** A performance bug where typing in the TUI blocks input for 100–200ms on long transcripts because shortcut labels are reformatted on every keystroke.
7.  **#67545: Escape on a new message shows hours-old history after the revert** — **Medium.** Pressing Escape to revert a message causes the UI to display session state from hours prior, creating a "data loss" illusion despite server-side integrity.
8.  **#67419: CLI machine pairing incorrectly classifies trailing-dot localhost as remote** — **Medium.** A routing bug where `localhost.` (with trailing dot) is treated as a non-loopback hostname, potentially breaking local machine pairing configurations.
9.  **#67487: desktop: response and reasoning lag behind the TUI** — **Medium.** Users notice the desktop app is slower to display the first response and thinking stream compared to the terminal TUI, despite both connecting to the same server core.
10. **#62529: ChatGPT subscription-sharing limit error despite available plan allowance** — **High ( Ongoing).** Even with 89% of a 5-hour allowance remaining, OpenCode 2.2.5 rejects requests with "subscription_sharing_usage_limit_exceeded," suggesting a server-side tracking bug.

### Key PR Progress (Top 20)

*   **#67547: feat(ui): allow copying text from error toasts** — **Fix.** Resolves user inability to copy error messages by removing `user-select: none` from toast elements.
*   **#67546: fix(app): sync external session archive events in inbox and lists** — **Fix.** Closes #67548; ensures sessions archived via API are immediately removed from the active Inbox sidebar.
*   **#67531: fix: scope prompt history to the session** — **Fix.** Closes #52154; pressing Up/Down now correctly navigates session-specific history instead of global history.
*   **#67541: fix(core): preserve fork provenance when importing sessions** — **Fix.** Closes #67540; restores fork source ID and message boundary to prevent usage double-counting.
*   **#67420: fix(cli): correctly identify localhost loopback URLs** — **Fix.** Closes #67419; fixes `isLoopback()` to recognize `localhost.` (trailing dot) as a loopback address.
*   **#67538: [contributor] fix(tui): share shortcut formatting across consumers** — **Fix.** Closes #67534; computes shortcuts in Keymap Context so consumers share the map instead of recomputing on every keystroke.
*   **#66990: feat(core): Add `subagent_wakeup` config to end the turn after subagent tool calls** — **Feature.** Adds a new config option to automatically end the current turn after subagent tool calls, improving workflow orchestration.
*   **#67543: feat(session-ui): add execute details variants lab page** — **Feature.** Adds a new Lab page for design alternatives inspecting Code Mode scripts and their returned outputs.
*   **#67542: fix(app): ignore Stop right after a Send click** — **Fix.** Closes #67443; prevents the Send button from immediately switching to Stop mode after a click, avoiding double-command issues.
*   **#66375: chore: update nix node_modules hashes** — **Maintenance.** Updates internal hashes for the Nix build environment.
*   **#67544: [contributor] fix(app): show quotes instead of attachment counts in the prompt queue** — **Fix.** Corrects the prompt queue display so prompts made only of quotes aren't counted as attachments.
*   **#67277: fix(i18n): rename zh mobile Usage label to 用量** — **i18n.** Fixes a mislabeled Chinese menu item ("用法" changed to "用量" for "Usage/token consumption").
*   **#67483: [CLOSED] fix(core): use catalog selections in updates** — **Fix.** Ensures signature changes are tracked correctly when using new Code Mode namespaces.
*   **#67539: [CLOSED] fix(cli): treat trailing-dot localhost as loopback** — **Fix.** Second closure of #67419, confirming the `isLoopback()` correction.
*   **#65334: docs: add agent-steward to ecosystem plugins list** — **Docs.** Adds the `agent-steward` local-first orchestration framework to the community plugins documentation.
*   **#65219: [contributor] docs: recommend OpenMono Nerd for the terminal** — **Docs.** Adds a terminal font recommendation section to the CLI intro, complementing the website docs migration.
*   **#65046: fix(core): explain a removed session directory in shell errors** — **Fix.** Provides clearer error messages when a session's directory is deleted externally (e.g., via `git worktree remove`).
*   **#66876: [contributor] chore(ci): rename the Lab workspace package** — **Maintenance.** Renames the workspace package from `@opencode/stories` to `@opencode/lab` to match the tool's terminology.

### Feature Request Trends
The most prominent feature requests this period revolve around **session integrity and API accessibility**.
*   **Session Persistence & Forking:** A strong trend of issues (#67540, #67541, #67531) focusing on the reliability of session exports, imports, and fork provenance. Users want guarantees that their usage stats and history survive the export/import cycle.
*   **Desktop API & Artifact Interactivity:** Requests like #67533 and #57818 highlight a desire for the desktop/web UI to be more than a passive viewer. Users want to query the local server from artifact pages and render interactive HTML/JS artifacts inline.
*   **TUI Performance:** The recurring complaint about shortcut rebuilding (#67534) and lag (#67487) indicates a need for performance optimization as conversation histories grow longer.

### Developer Pain Points
*   **Clipboard & Selection Frustration:** Users are unable to copy text from error toasts (#67547) and experience "Copied to clipboard" toasts that don't actually persist the data for pasting (#65913).
*   **Quota Anxiety & Tracking Errors:** A recurring theme is the mismatch between perceived and actual AI usage. Users report hitting "limit reached" errors (#62529, #67525) despite having remaining allowance, often due to backend tracking bugs or incorrect step selection in the UI.
*   **Windows & Platform-Specific Friction:** The persistent console window flashing on Windows (#52266) and the WSL2 TUI clipboard/paste breakage (#65913) represent ongoing platform compatibility challenges that detract from the core tooling experience.
*   **UI State Desync:** The "hours-old history" display bug (#67545) and the archive sidebar desync (#67548) show that state management between the CLI, desktop, and web clients is prone to race conditions and caching issues.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

Here is the Pi community digest for 2026-12-01.

### 1. Today's Highlights
The Pi project hit a flurry of activity on the release day (2026-12-01), characterized by critical security patches and UI refinements. The most significant event was the discovery of a critical command injection vulnerability (GHSA-GHV9-86VM-4V8M) in `cross-spawn` v7.0.6, which pins the popular `@earendil-works/pi-coding-agent` and `@earendil-works/pi-mcp` packages. Concurrently, the team closed several long-standing UI bugs related to input handling and compaction, signaling a push toward stability ahead of the year-end.

### 2. Releases
No new versions were published in the last 24 hours.

### 3. Hot Issues (Top 10)
*   **[#12722] Bump cross-spawn to 7.1.x** (Closed): This is the most critical update today. A GHSA advisory rates the pinned `cross-spawn` v7.0.6 as critical due to command injection risks on Windows. The fix involves bumping to 7.1.2. **Impact:** Users of `pi-coding-agent` and `pi-mcp` are strongly advised to update immediately.
*   **[#12728] fix(tui,coding-agent): decode shifted and CSI-u printable keys** (Open): Addresses the input decoding issue highlighted in #12727. Fixes shifted characters (uppercase, `:`, `_`) being dropped in Input dialogs and `/tree` search when xterm `modifyOtherKeys` is enabled. **Reaction:** Community members report this resolves long-standing terminal input bugs in fullscreen mode.
*   **[#12718] bug: convertMessages() sends empty thinking block** (Closed): Fixes a crash where third-party Anthropic proxies forwarding responses with empty `thinking` strings caused Anthropic 400 errors on the next turn. **Reaction:** Valued by users integrating Pi with custom proxies or intermediate LLM routers.
*   **[#12716] Two compaction summaries for the same slice** (Closed): Identifies a re-entrancy bug in compaction where two summaries for the same slice were written 9 seconds apart, warming the prompt cache inefficiently. **Reaction:** Highlights ongoing optimization of the session management layer.
*   **[#12714] `pi update` clones a package incorrectly** (Closed): Fixes a bug where `pi update` clones a package into a project even when `autoload: false` was set, contradicting the documented filtering behavior. **Reaction:** Clarifies package management semantics for power users.
*   **[#12712] Support Baseten decision models** (Closed): Adds support for Baseten's decision model APIs to the built-in provider. **Reaction:** Expands multi-provider support for decision-making tasks.
*   **[#12711] Support automated recipe hosting via /llama-setup** (Closed): Proposes an extension to auto-detect GPU and launch Llama server based on NVIDIA recipes. **Reaction:** Seen as a major convenience feature for local AI developers.
*   **[#12710] Public API for reading/selecting fullscreen transcript** (Closed): Requests a public API for extensions to read/selection transcript text rather than accessing internal `TuiAltScreen` fields. **Reaction:** Important for extension developers needing transcript access.
*   **[#12709] Windows Git Bash: bash tool and ! commands turn \\ into \** (Closed): Fixes an escaping bug on native Windows where `\\` in bash tools or `!` commands becomes a single `\`, breaking regexes and JSON. **Reaction:** Critical fix for Windows devs using Git Bash.
*   **[#9549] Large transcripts re-render every frame** (Open, 21 comments): A performance issue where large transcripts cause the UI to re-render every frame, saturating a core on Windows with 2 logical cores. **Reaction:** The top-voted issue, representing a significant UX bottleneck for users with long context windows.

### 4. Key PR Progress (Top 10)
*   **[#12728] fix(tui,coding-agent): decode shifted and CSI-u printable keys**: Merged fix for the input handling bug (see Issue #12727).
*   **[#12725] fix(ai): close remaining sockets when closing the shared OAuth callback server**: Prevents browser socket leaks when the OAuth callback server is closed.
*   **[#12720] fix(tui): terminate fd options with -- before @ file autocomplete queries**: Fixes a parsing bug where `@` autocomplete queries starting with a hyphen (e.g., `@-test`) were incorrectly interpreted as flags.
*   **[#12574] fix(ai): retry Bedrock "Too many tokens" throttling**: Implements retry logic for Bedrock token throttling, matching the existing behavior for request throttling.
*   **[#12325] fix(ai): newly enabled GitHub Copilot models stay hidden after `pi update --models`**: Fixes a token refresh regression where newly enabled Copilot models remained hidden.
*   **[#12707] fix(env): pass Windows bash commands to the daemon's shell in an environment variable**: Mitigates the 8,186 character argument limit in Cygwin/MSGit Bash by passing commands via environment variables.
*   **[#12186] Closed related PRs**: Series of PRs (12708, 12369) fixing the "Two prompts that reach an idle session together" bug where the second prompt would fail with "Agent is already processing."
*   **[#11854] [inprogress] fix(coding-agent): kill whole process trees of bash commands on Windows**: Ongoing work to ensure bash subprocesses are fully terminated on Windows, preventing zombie processes.
*   **[#12701] fix(coding-agent): clean up and explain the exit when the terminal is lost**: Improves cleanup logic when the terminal connection is lost, preventing aborted turns from being lost.

### 5. Feature Request Trends
The issue stream reveals a strong focus on **input reliability and cross-platform compatibility** this week. There is a clear demand for fixing terminal interaction bugs on Windows (Git Bash escaping, process tree killing) and stabilizing the TUI input layer (shifted key decoding). Additionally, there is sustained interest in **provider parity and model catalog management**, specifically requests to keep model lists updated (e.g., OpenCode Go decision models, Baseten support) and fix token throttling retries across providers like Bedrock. Lastly, **extension API stability** is a trend, with requests for public APIs to access transcript text and structured decision models.

### 6. Developer Pain Points
*   **Windows Terminal Instability:** A recurring theme is the fragility of Pi's interaction with Windows-specific terminals (Git Bash, Cygwin). Issues #12709, #12727, and #11854 collectively highlight problems with argument escaping, character encoding (`modifyOtherKeys`), and subprocess management.
*   **Context Window & Compaction Edge Cases:** Issues #9549 (render performance) and #12716 (compaction re-entrancy) show developers struggling with the boundaries of context window management and session compaction, particularly when approaching token limits.
*   **Provider-Specific Throttling:** The Bedrock token throttle issue (#12573) and its fix (#12574) underscore a gap in generic retry logic; token-based 429s are often harder to handle than request-based ones, requiring provider-specific awareness.
*   **Extension Integration Friction:** Issues like #12710 (transcript API) and #12714 (package autoloading) reveal that extending Pi and managing package configurations involves navigating internal implementation details rather than clean public interfaces.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest
**Generation Date:** 2026-12-01

---

## 1. Today's Highlights
The Qwen Code project saw a flurry of activity today with the release of nightly build `v0.29.1-nightly.20261201.1948bd1f` and a security hardening PR addressing sub-agent transcript permissions. Critically, the Main CI is currently experiencing widespread E2E test failures, affecting managed agent gates and session management workflows. Developers are advised to monitor issue #18342 for CI status updates.

[GitHub Repository](https://github.com/QwenLM/qwen-code)

---

## 2. Releases
*   **v0.29.1-nightly.20261201.1948bd1f**: A new nightly build was published. This release includes a fix for the CI pipeline, specifically routing legacy transcript renderer fetches through a proxy, npm registry mirror, and verified cache to improve reliability.
    *   [Release v0.29.1-nightly.20261201.1948bd1f](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.1-nightly.20261201.1948bd1f)

---

## 3. Hot Issues (Top 10)
The issue queue remains active, with significant attention on CI stability, security, and Windows usability.

1.  **[#18342](https://github.com/QwenLM/qwen-code/issues/18342)** (Status: needs-triage): Main CI E2E Tests failure. This is the most critical current blocker, with 170 comments discussing flaky test runs and head divergence.
2.  **[#18874](https://github.com/QwenLM/qwen-code/issues/18874)** (Priority: P2, Type: enhancement): Harden sub-agent transcript files to owner-only permissions. A follow-up to PR #18219 addressing credential exposure risks in sub-agent transcripts.
3.  **[#18875](https://github.com/QwenLM/qwen-code/issues/18875)** (Priority: P2, Scope: windows): Windows artifact downloads silently save to Downloads without a native Save As dialog. A user-reported bug affecting the Desktop experience.
4.  **[#18514](https://github.com/QwenLM/qwen-code/issues/18514)** (Priority: P2, Type: feature-request): Proposal to enable pull scheduling for Hosted Harness. Introduces outbound HTTP long polling for Java control plane integration.
5.  **[#18873](https://github.com/QwenLM/qwen-code/issues/18873)** (Status: in-progress, Priority: P1): Fix managed-agent to allow retiring shared external workspace to acknowledge persisted tools from already-deleted sessions. A high-severity bug causing 409 errors.
6.  **[#18696](https://github.com/QwenLM/qwen-code/issues/18696)** (Status: need-retesting, Scope: web-shell): Deflake test for retention specifications. Part of the ongoing effort to stabilize web-shell E2E tests.
7.  **[#17791](https://github.com/QwenLM/qwen-code/issues/17791)** (Priority: P2, Scope: web-shell): Intermittent failures in web-shell activity E2E tests involving priority order and unread-clear cases.
8.  **[#18258](https://github.com/QwenLM/qwen-code/issues/18258)** (Status: needs-triage, Type: bug): Main CI failed: Managed Agent gate — HostedMonitorRunFaultGatesIT.fg8cProcessCrashesNeverDuplicateOrFabricateOnMySQL. A Java/SDK stability issue.
9.  **[#18878](https://github.com/QwenLM/qwen-code/issues/18878)** (Priority: fix): Fix managed-agent to unblock the MySQL CI unit-test phase. Directly addresses the recurring MySQL test failures seen in #18258.
10. **[#18849](https://github.com/QwenLM/qwen-code/issues/18849)** (Status: closed, Type: feature):feat(managed-agent): Add an ACP v1 conversation pilot. Recently merged, indicating progress on managed-agent conversation capabilities.

---

## 4. Key PR Progress (Top 20)
Several PRs were updated or merged today, focusing on CI reliability, security, and developer workflow.

1.  **[#18877](https://github.com/QwenLM/qwen-code/pull/18877)**: **ci: add non-bot approval gate requiring one human write-access approval**. Merges changes to reduce main branch protection from two approvals to one, excluding bot accounts to speed up merges.
2.  **[#18219](https://github.com/QwenLM/qwen-code/pull/18219)**: **fix(core): create session transcripts with owner-only permissions**. Fixes a critical security issue where session transcripts were created with world-readable permissions (0644), potentially exposing credentials.
3.  **[#18878](https://github.com/QwenLM/qwen-code/pull/18878)**: **fix(managed-agent): Unblock the MySQL CI unit-test phase**. A targeted fix to resolve the MySQL test crashes referenced in issues #18258 and #18873.
4.  **[#18866](https://github.com/QwenLM/qwen-code/pull/18866)**: **feat(review): add Linux bwrap fallback backend and two-phase offline install hardening**. Introduces a `bwrap` backend for `/review` executions and hardens dependency installs with a two-phase offline lifecycle.
5.  **[#18864](https://github.com/QwenLM/qwen-code/pull/18864)**: **ci(harness): Run lite CI and a one-approval gate for Harness and qwen PRs**. Optimizes CI for Harness and CLI packages, applying a lightweight CI profile and one-approval merge rule.
6.  **[#18703](https://github.com/QwenLM/qwen-code/pull/18703)**: **feat(web-shell): make the streaming status line honest and actionable**. Improves the UI/UX of the streaming status line, adding tooltips and a real cancel button for the live token counter.
7.  **[#18836](https://github.com/QwenLM/qwen-code/pull/18836)**: **[review/self-reported] test(ci): align Hosted MySQL fixtures with journal recovery**. Updates durable-close fixtures and asserts journal head checking logic for MySQL fault tolerance.
8.  **[#18855](https://github.com/QwenLM/qwen-code/pull/18855)**: **[review/self-reported] feat(scheduled-tasks): support multiple Channel delivery targets**. Allows scheduled tasks with persistent sessions to select up to 16 Channel instances in their workspace.
9.  **[#18701](https://github.com/QwenLM/qwen-code/pull/18701)**: **refactor(managed-agent): declare the loop routing once, as data**. Replaces `if/else-if` chains with a machine-readable `PROFILE_KEYS` map for workspace profile routing, improving code maintainability.
10. **[#18719](https://github.com/QwenLM/qwen-code/pull/18719)**: **ci(verify): raise verify to 260 agent minutes under a 405-minute job cap**. Increases the `/verify-pr` time budget from 120 to 260 minutes to accommodate complex verification workflows.

---

## 5. Feature Request Trends
Analysis of the issue queue reveals a strong focus on **Managed Agent reliability** and **Windows Desktop parity**.

*   **Managed Agent Scheduling & State**: There is significant demand for improved session lifecycle management. Issues #18514 and #18873 highlight a need for "pull scheduling" (allowing hosted harnesses to claim work) and fixing workspace retirement crashes. The community is actively refining how external workspaces and persisted tools are handled during session retirement.
*   **Windows Desktop UX**: Usability on Windows remains a pain point. Issue #18875 reports the absence of a native "Save As" dialog for artifact downloads, a basic expectation for desktop applications.
*   **CI Stability & Deflakeing**: A recurring theme is the stabilization of E2E tests. Multiple PRs (#18836, #18696, #17791) and issues (#18342, #17481) focus on "deflaking"—making tests deterministic so they pass reliably without constant manual intervention.
*   **Security Hardening**: Following PR #18219, the focus has shifted to securing sub-agent transcripts (#18874) and preventing credential leakage via file permissions.

---

## 6. Developer Pain Points
*   **Intermittent E2E Test Failures**: The Main CI is currently unstable, with multiple "Managed Agent gate" failures (#18258, #18269) and general E2E test issues (#18342). Developers face high noise-to-signal ratios when pushing changes, as tests fail unpredictably or require reruns.
*   **Windows Second-Class Experience**: The Desktop application lacks standard native feedback mechanisms. The silent file download behavior (#18875) and potential path/permission issues create friction for Windows users compared to the web or Linux experiences.
*   **Complex CI/CD Gatekeeping**: The verification pipeline is resource-intensive. PR #18719 attempts to address budget constraints, but the "verify" step remains a significant hurdle for contributors, requiring careful management of agent minutes to avoid build blocks.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

### DeepSeek TUI Community Digest
**Generated on:** 2026-12-01

#### 1. Today's Highlights
The Codewhale project continues its sprint toward v0.10.3 stabilization, with a flurry of targeted bug fixes and developer experience improvements landed today. While no new releases were published in the last 24 hours, significant progress was made on long-standing TUI stability issues, most notably the resolution of the "live message window re-rooting" bug that previously caused unreachable message history. Additionally, the security sweep issue highlighted a critical configuration gap in the nightly alert processing pipeline.

#### 2. Releases
**No new releases were published in the last 24 hours.** The most recent tagged version remains v0.10.3, which incorporated fixes for the live message window re-rooting incident. Development activity is focused on closing the gap to the next stable milestone.

#### 3. Hot Issues (Top 10)
*   **[#7626](https://github.com/codewhale-hq/Codewhale/issues/7626)** (Open): *Security sweep 2026-12-01* – Critical infrastructure issue regarding missing `GITHUB_CODEWHALE_SECURITY_PAT` provisioning, causing HTTP 403 errors on CodeQL alert endpoints.
*   **[#7433](https://github.com/codewhale-hq/Codewhale/issues/7433)** (Open): *Proposal: a maintainer gate before agent work* – A procedural enhancement proposing new governance steps for agent workflows to prevent regressions.
*   **[#7142](https://github.com/codewhale-hq/Codewhale/issues/7142)** (Closed): *tui: live message window can re-root mid-session* – The release-blocker bug has been resolved; fixes ensure exact ancestry retention and cover macOS PTY repeated-input scenarios.
*   **[#7617](https://github.com/codewhale-hq/Codewhale/issues/7617)** (Open): *re-root the delegated store cutover for a relocated state root* – Addresses session switch aborts when a state root is relocated behind a link, ensuring the delegated sub-agent store can be admitted.
*   **[#7633](https://github.com/codewhale-hq/Codewhale/issues/7633)** (Closed): *Fix docs search on browsers with older abort APIs* – Fixes full search index loading failures on legacy browsers missing `AbortSignal.any`.
*   **[#7620](https://github.com/codewhale-hq/Codewhale/issues/7620)** (Closed): *verify message delivery before treating replies as sent* – Improves Feishu bridge reliability by checking API results before counting messages as sent.
*   **[#7635](https://github.com/codewhale-hq/Codewhale/issues/7635)** (Closed): *fix(tui): preserve statusline preferences when switching providers* – Maintains user selection for hidden account balance items across provider switches.
*   **[#7627](https://github.com/codewhale-hq/Codewhale/issues/7627)** (Closed): *fix(bridge): accept multiline group prompts after the prefix* – Resolves an issue where `/ds` on its own line in WeCom groups would drop the entire message.
*   **[#7624](https://github.com/codewhale-hq/Codewhale/issues/7624)** (Closed): *fix(telegram): keep adjacent Markdown links separate* – Fixes MarkdownV2 formatting to ensure two adjacent links produce two distinct Telegram links.
*   **[#7622](https://github.com/codewhale-hq/Codewhale/issues/7622)** (Closed): *fix(sdk): merge options into Fleet event paths* – Prevents duplicate query parameters (`after`/`limit`) from being appended to Fleet event paths.

#### 4. Key PR Progress (Top 20)
*   **[#7635](https://github.com/codewhale-hq/Codewhale/pull/7635)** (Closed): *fix(tui): preserve statusline preferences when switching providers* – Ensures hidden item preferences are retained when the `/statusline` picker is used with providers lacking a balance API.
*   **[#7638](https://github.com/codewhale-hq/Codewhale/pull/7638)** (Open): *fix(runtime-sdk): honor the last SSE event and valid ID* – Updates the Runtime SDK to use the last valid `event` and `id` on SSE frame repeats, fixing potential status and replay cursor errors.
*   **[#7637](https://github.com/codewhale-hq/Codewhale/pull/7637)** (Open): *Preserve triple backticks inside Telegram code blocks* – Fixes rendering paths to recognize fence delimiters on their own lines, preventing backtick corruption in Telegram replies.
*   **[#7636](https://github.com/codewhale-hq/Codewhale/pull/7636)** (Open): *docs(bridges): give the Feishu and WeCom group prefix as /ds, not /cw* – Updates documentation and `.env.example` to correct the group prefix from `/cw` to `/ds` for Feishu and WeCom bridges.
*   **[#7634](https://github.com/codewhale-hq/Codewhale/pull/7634)** (Closed): *fix(telegram): preserve Markdown link examples in inline code* – Ensures Markdown link syntax inside inline code blocks is preserved literally during Telegram transmission.
*   **[#7632](https://github.com/codewhale-hq/Codewhale/pull/7632)** (Closed): *fix(bridge): accept named choices in multi-select answers* – Updates the shared parser to accept comma-separated option names (e.g., "Inspect files, List tests") for multi-select bridge questions.
*   **[#7631](https://github.com/codewhale-hq/Codewhale/pull/7631)** (Closed): *fix(runtime-sdk): allow cancelling an idle Fleet event stream* – Adds optional `AbortSignal` support to `fleetEvents()`, enabling callers to stop requests during idle streams.
*   **[#7630](https://github.com/codewhale-hq/Codewhale/pull/7630)** (Closed): *fix(tui): accept pasted model filters in saved fleets* – Fixes model filter bracketed paste issues in `/fleet setup` for both coordinator and member inline filters.
*   **[#7629](https://github.com/codewhale-hq/Codewhale/pull/7629)** (Closed): *fix(web): preserve the current section when switching languages* – Ensures query strings and fragments are carried over when switching localized routes, preventing loss of page context.
*   **[#7628](https://github.com/codewhale-hq/Codewhale/pull/7628)** (Closed): *fix(web): reset copy feedback when switching installers* – Resets copy-to-clipboard state per installer platform, preventing false `Copied` confirmations when switching between macOS/Linux and Windows commands.

#### 5. Feature Request Trends
Analysis of the issue queue reveals a strong focus on **bridge interoperability and TUI stability**. The most active feature directions include:
*   **Cross-bridge Prefix Standardization:** Multiple issues (#7433, #7636) address the confusion and errors caused by inconsistent group prefixes (`/cw` vs `/ds`) across different messaging bridges.
*   **SSE/Stream Resilience:** A recurring theme is the robustness of event streams, specifically the handling of repeating IDs, idle stream cancellation, and blank line splitting in `threadEvents` and `fleetEvents`.
*   **Developer Workflow Gates:** Issue #7433 highlights a growing demand for procedural "maintainer gates" or regression stages to enforce quality checks before and after agent-driven changes.

#### 6. Developer Pain Points
*   **PTY and Session Stability:** The closed issue #7142 regarding the TUI live message window re-rooting remains a significant pain point, specifically affecting macOS users experiencing repeated inputs and loss of session ancestry.
*   **Configuration Gaps in Security Tooling:** The open security sweep issue (#7626) exposes a critical friction point: nightly security processes failing to authenticate due to missing personal access tokens, blocking alert inventory access.
*   **Bridge Prefix Ambiguity:** Users frequently encounter errors when messaging bridges because the documented group prefix (`/cw`) differs from the actual implementation (`/ds`), leading to failed command parsing across Feishu and WeCom groups.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*