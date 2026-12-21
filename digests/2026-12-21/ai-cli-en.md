# AI CLI Tools Community Digest 2026-12-21

> Generated: 2026-12-21 05:04 UTC | Tools covered: 10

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

# Cross-Tool Comparison Report: AI Developer Tools Ecosystem (2026-12-21)

## 1. Ecosystem Overview
The 2026-12-21 digest reveals a maturing yet fragmented AI CLI landscape. While foundational tools like Claude Code, OpenAI Codex, and Qwen Code demonstrate active iteration with frequent bug fixes and feature PRs, others (Kimi Code, DeepSeek TUI, Grok Build) show stagnation. A clear industry trend is the prioritization of stability and reliability over raw feature velocity, driven by user frustration with "silent" regressions and resource management issues. Cross-platform consistency remains a significant pain point, with Windows and Safari compatibility emerging as recurring blind spots across disparate toolchains.

## 2. Activity Comparison

| Tool | New Issues (24h) | PRs Merged (24h) | Release Status |
| :--- | :---: | :---: | :--- |
| **Claude Code** | 50 | 1 | No new releases |
| **OpenAI Codex** | 10 | 10 | 3 Alpha releases (0.180.x) |
| **Gemini CLI** | 10 | 10 | No stable versions; nightly deps |
| **GitHub Copilot CLI** | 10 | 0 | v1.0.130 released |
| **OpenCode** | 10 | 10 | v2.6.6 released |
| **Qwen Code** | 10 | 10 | v0.30.9 released |
| **Kimi Code** | 0 | 0 | No activity |
| **DeepSeek TUI** | 0 | 0 | No activity |
| **Grok Build** | 0 | 0 | No activity |

*Data sourced from community digests for 2026-12-21.*

## 3. Shared Feature Directions

*   **Agent Autonomy & Sub-agent Management:** A unified demand exists for reducing manual overhead. Claude Code, OpenAI Codex, Qwen Code, and Gemini CLI all report issues regarding sub-agents failing to utilize skills autonomously or hitting turn limits prematurely (#21968, #19694, #17854). The shared need is for native, "out-of-the-box" orchestration where the CLI delegates tasks to specialized sub-agents without explicit prompting.
*   **Cross-Platform Reliability:** Instability is pervasive across environments. Windows-specific bugs (skill.md case-sensitivity in Claude Code, registry hive locks in Codex, Pinyin IME in OpenCode) and Safari compatibility (Claude Code Artifact viewer) indicate that QA for edge cases lags behind core feature development.
*   **Session & Context Management:** Persistent session handles, context window "leakage" (new sessions consuming disproportionate tokens), and difficulty deleting sessions with non-standard IDs are recurring themes. Tools like Qwen Code (#2685, #18192) and Gemini CLI (#30661) highlight the friction in managing long-running workflows.
*   **Transparency & Trust:** Billing opacity and model downgrades are critical trustbreakers. OpenAI Codex users report alleged silent model downgrades (#69123), while Gemini CLI cites silent MCP server approval (#30369). The community demands explicit controls, separate allowances, and clarity on how models are selected and charged.

## 4. Differentiation Analysis

*   **Feature Focus:** 
    *   **Claude Code** and **OpenAI Codex** are consumed with "Cowork" VM performance and Skydive automation stability, respectively, reflecting a focus on collaborative and computer-use capabilities.
    *   **OpenCode** and **Qwen Code** place a heavier emphasis on Windows stability and IME integration, suggesting a stronger presence in local development environments.
    *   **GitHub Copilot CLI** is currently in a regression hotfix phase, prioritizing skill loading fixes (Issue #5774) over new functionality.
*   **Target Users:** 
    *   **Claude Code** and **Codex** target power users and enterprises requiring complex workflow automation and multi-agent orchestration.
    *   **OpenCode** and **Qwen Code** appear geared toward individual developers and editor-integrated workflows, with a focus on CLI ergonomics and platform-specific stability.
    *   **Copilot CLI** serves the GitHub ecosystem, focusing on connector integration and marketplace plugin management.
*   **Technical Approach:** 
    *   The landscape is split between "opinionated" hosted agents (Codex's Skydive) and "extensible" local runtimes (Qwen Code's AOT interpreters, OpenCode's GUI plugins). Claude Code sits between, offering deep Anthropic model integration but facing ecosystem-specific bugs.

## 5. Community Momentum & Maturity

*   **Most Active:** **OpenAI Codex** and **Qwen Code** lead in raw activity, with 10 issues and 10 PRs each, driven by rapid alpha releases and stability patches. **OpenCode** follows with 10 issues and 10 PRs, focusing on polishing a v2.x release.
*   **Rapidly Iterating:** **Gemini CLI** shows high PR velocity (10 merged) focused on dependency bumps and protocol compliance, indicating an active maintenance phase rather than feature explosions.
*   **Stagnant:** **Kimi Code**, **DeepSeek TUI**, and **Grok Build** have had zero activity in the last 24 hours, signaling potential disengagement or maturity plateaus in these specific sub-sectors.

## 6. Trend Signals

*   **Stability as a Feature:** The dominant signal is the shift from "release fast" to "fix fast." The high engagement on bugs like Claude Code's "Cowork" VM issue (#22543, 89 comments) and Codex's model downgrade allegations (#69123) suggests that user trust is now the primary currency.
*   **The "Silent Failure" Problem:** A consistent pain point across Claude Code, Gemini CLI, and Qwen Code is the disabling of expected functionality via configuration flags or file naming without clear error messages. This points to a need for better diagnostics and "safe defaults" in CLI tooling.
*   **Cross-Platform as a Differentiator:** As AI shifts from web-first to local/edge execution, the tools that solve cross-platform compatibility (Windows, macOS, Linux, Safari, WSL) will likely capture a disproportionate share of the enterprise market. The current fragmentation represents both a risk and an opportunity for new entrants.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
**Data as of: 2026-12-21 | Repository: anthropics/skills**

---

## 1. Top Skills Ranking

The following 8 Skills (PRs) have generated the most community discussion (comments) in the past quarter, reflecting areas of active development and refinement.

| Rank | PR # | Title & Link | Author | Status | Discussion Highlights |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **[#1742](https://github.com/anthropics/skills/pull/1742)** | fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers | Kuldeeep18 | **Open** | Critical compatibility fix for MCP v2. Community concerned with updating the `streamable_http_client` import and configuring custom headers via `create_mcp_http_client`. High priority for MCP integrations. |
| **2** | **[#1298](https://github.com/anthropics/skills/pull/1298)** | fix(skill-creator): isolate trigger evals and handle Windows and runtime failures | MartinCajiao | **Open** | Addresses false trigger reports and Windows subprocess pipe failures. Discussions focus on isolating per-worker command probes and handling runtime errors to improve skill reliability during evaluation. |
| **3** | **[#1980](https://github.com/anthropics/skills/pull/1980)** | webapp-testing: avoid shell=True in with_server.py | Pcmhacker-piro | **Open** | Security-focused PR to remove `shell=True` from `with_server.py` to prevent command injection (CWE-78). High community attention on security hardening. |
| **4** | **[#1245](https://github.com/anthropics/skills/pull/1245)** | Add notion-spec-to-implementation and quantitative-resume-auditor skills | mrdesouzaphd-cmyk | **Open** | Introduces two new Skills: one for breaking down Notion specs into implementation tasks, and another for auditing resume quality. Represents growth in product-to-code and HR automation directions. |
| **5** | **[#525](https://github.com/anthropics/skills/pull/525)** | Add pyxel skill for retro game development | kitao | **Open** | Adds a Pyxel skill for building, debugging, and playtesting retro games. Popular for hobbyist/game dev community integration with Python environments. |
| **6** | **[#1975](https://github.com/anthropics/skills/pull/1975)** | pptx: reject --cols below 1 in thumbnail.py | gerardrecinto | **Open** | Small but important fix preventing LibreOffice render failures from negative/zero column arguments. Demonstrates community focus on edge-case robustness. |
| **7** | **[#1771](https://github.com/anthropics/skills/pull/1771)** | feat(skills): add proofcore-contract-auditor for smart contract notarization | ProofCore-Protocol | **Open** | Introduces a Web3-focused skill for automated Solidity/Rust smart contract static analysis and blockchain proof anchoring. Reflects growing blockchain/developer tooling interest. |
| **8** | **[#1734](https://github.com/anthropics/skills/pull/1734)** | Detect orphaned docx comments | rohitjain25 | **Open** | Utility skill for detecting orphaned comments in DOCX files. Smaller scope but highlights document metadata hygiene needs. |

> **Note:** All listed PRs are currently **OPEN**. No merged PRs appeared in the top 20 by comments for this snapshot date.

---

## 2. Community Demand Trends

Analysis of the 12 most-commented Issues reveals the community’s most-anticipated Skill directions and systemic pain points.

| Trend | Representative Issue(s) | Insight |
| :--- | :--- | :--- |
| **Security & Reliability** | #492 (trust boundary abuse), #1980 (shell=True), #556 (trigger failures) | The community prioritizes secure deployment, trust boundary enforcement, and reliable trigger mechanisms. Skills that handle sanitization, org-level sharing, and robust evals are highly demanded. |
| **Developer Tooling & Integration** | #1742 (MCP v2), #1681 (skill-creator paths), #2211 (mcp evaluation) | Strong demand for updated framework integrations (MCP v2), improved skill-creator workflows, and robust evaluation pipelines for parallel workers. |
| **New Domain Verticals** | #1245 (Notion/Resume), #1771 (Smart Contracts), #525 (Pyxel Games) | The ecosystem is expanding beyond traditional software tasks into product management, HR automation, gaming, and blockchain audit tools. |
| **Cross-Platform & Workflow Automation** | #228 (org-wide sharing), #189 (duplicate plugins), #556 (run_eval.py) | Users want seamless skill sharing across organizations, reduced plugin duplication, and reliable cross-platform (Windows/macOS) evaluation. |

---

## 3. High-Potential Pending Skills

These active-comment PRs are close to landing and represent near-term community value additions.

| PR # | Title & Link | Author | Current Activity |
| :--- | :--- | :--- | :--- |
| **[#2215](https://github.com/anthropics/skills/pull/2215)** | fix(slack-gif-creator): convert ndarray frames to RGB in add_frame | AdityaxDeore | Open (updated 2026-12-19). Fixes GIF frame conversion crash; high likelihood of quick merge. |
| **[#2214](https://github.com/anthropics/skills/pull/2214)** | fix(web-artifacts-builder): hold react-resizable-panels to major 3 | AdityaxDeore | Open (updated 2026-12-19). Dependency pinning fix for React components; ready for integration. |
| **[#2212](https://github.com/anthropics/skills/pull/2212)** | fix(pdf): keep fillable fields whose widgets are /Kids children | AdityaxDeore | Open (updated 2026-12-19). PDF form field extraction bug; critical for document processing Skills. |
| **[#2211](https://github.com/anthropics/skills/pull/2211)** | fix(mcp-builder): report incomplete evaluation runs instead of scoring or crashing | AdityaxDeore | Open (updated 2026-12-19). Evaluation pipeline robustness fix; directly addresses Issue #556 trends. |

> All four pending PRs were updated within the last week (Dec 13–19, 2026), indicating active maintenance and a high probability of merging in the immediate future.

---

## 4. Skills Ecosystem Insight

**The community’s most concentrated demand is for secure, reliable framework upgrades and new domain expansions—particularly MCP v2 compatibility, Windows/runtime stability, and cross-domain automation (product, HR, blockchain, gaming).**

The Skills collection is evolving from a core set of document/code utilities toward a broader automation platform, with a simultaneous emphasis on hardening the evaluation and sharing infrastructure that skills depend on.

---

### Claude Code Community Digest - 2026-12-21

#### Today's Highlights
December 21st was a significant day for the Claude Code community, with a notable surge in new issue reports. Most notably, the total issue count jumped from 49 to 50 items, driven primarily by four "developer pain point" issues created today (issues #119152, #119160, #119161, and #119162). This suggests ongoing stability concerns alongside active development. Additionally, the high-priority "Cowork" performance bug (#22543) saw its comment count rise to 89, indicating persistent user frustration with resource management.

#### Releases
No new releases were published in the last 24 hours.

#### Hot Issues (10 Noteworthy)

1.  **#22543: Cowork VM Bundle Performance Degradation** (89 comments, 240 👍)
    *   **Why it matters:** This is the highest-engagement bug currently open. Users report that the "Cowork" feature creates a 10GB VM bundle that severely degrades Claude Desktop performance, causing slow startups and UI lag. It is a critical regression affecting the core collaborative workflow.
    *   **Link:** [anthropics/claude-code Issue #22543](https://github.com/anthropics/claude-code/issues/22543)

2.  **#116200: Usage Limits Reached Faster Since Dec 10** (25 comments, 5 👍)
    *   **Why it matters:** A recent bug report noting that usage limits are being hit much faster since December 10, 2026, specifically when using parallel agents and subagents. This impacts cost management and workflow planning for power users.
    *   **Link:** [anthropics/claude-code Issue #116200](https://github.com/anthropics/claude-code/issues/116200)

3.  **#32982: Remote Control Sessions Die After Idle** (23 comments, 89 👍)
    *   **Why it matters:** Remote Control sessions are silently terminating after 5-30 minutes of inactivity, ignoring keepalive signals. This disrupts long-running automated tasks and requires constant user intervention to maintain sessions.
    *   **Link:** [anthropics/claude-code Issue #32982](https://github.com/anthropics/claude-code/issues/32982)

4.  **#108712: Artifact/Docs Viewer Refuses Safari** (12 comments, 13 👍)
    *   **Why it matters:** A platform compatibility issue where links produced by the Artifact tool cannot be viewed in Safari, showing a "This browser isn't supported" message. Since Safari is the default browser on macOS, this blocks a primary access path for many users.
    *   **Link:** [anthropics/claude-code Issue #108712](https://github.com/anthropics/claude-code/issues/108712)

5.  **#86153: Heredoc Interpretation Inconsistency** (14 comments, 3 👍)
    *   **Why it matters:** Reports that using heredocs (multi-line strings) consistently misbehaves in the model's input processing. This affects how developers pass complex block-structured code or data to the AI.
    *   **Link:** [anthropics/claude-code Issue #86153](https://github.com/anthropics/claude-code/issues/86153)

6.  **#118134: Desktop Browser Tools Disabled in Chrome** (4 comments, 3 👍)
    *   **Why it matters:** A regression where the built-in desktop browser in Claude Code can no longer interact with claude.ai settings pages (clicking, typing, running JavaScript), though editing other sites works. This breaks the integrated web navigation workflow.
    *   **Link:** [anthropics/claude-code Issue #118134](https://github.com/anthropics/claude-code/issues/118134)

7.  **#79813: Environment Scrub Flag Disables Auto Mode** (6 comments, 5 👍)
    *   **Why it matters:** A configuration bug where setting `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1` silently disables auto mode at session start without clear error messaging, confusing users who rely on environment variable management.
    *   **Link:** [anthropics/claude-code Issue #79813](https://github.com/anthropics/claude-code/issues/79813)

8.  **#85786: skill.md Command Swallowing** (5 comments, 0 👍)
    *   **Why it matters:** A Windows/linux bug where a command file named exactly `skill.md` in `.claude/commands/` silently swallows all top-level commands in that directory due to case-insensitive matching, effectively breaking command organization.
    *   **Link:** [anthropics/claude-code Issue #85786](https://github.com/anthropics/claude-code/issues/85786)

9.  **#118713: GitHub Integration Access in Duet** (2 comments, 2 👍)
    *   **Why it matters:** Reports that Claude Duet cannot access GitHub repositories for scheduled tasks/routines. This hinders automated code review and repo interaction features that are central to the "Duet" experience.
    *   **Link:** [anthropics/claude-code Issue #118713](https://github.com/anthropics/claude-code/issues/118713)

10. **#119159: "I hate this horrible coordinator feature"** (1 comment, 0 👍)
    *   **Why it matters:** A raw user feedback post expressing strong dislike for the "coordinator" feature, requesting its removal. While subjective, it highlights user friction with the new orchestration layer.
    *   **Link:** [anthropics/claude-code Issue #119159](https://github.com/anthropics/claude-code/issues/119159)

#### Key PR Progress (1 Important)
*   **#95698: Fix Plugin Hook Execution Path** (Updated Dec 20)
    *   **Summary:** This PR fixes a bug where bundled plugins (`ralph-wiggum` and `output-style`) had their hook paths registered as bare, unquoted script paths. The fix ensures these hooks run correctly through bash with a quoted path, preventing execution failures in plugin workflows.
    *   **Link:** [anthropics/claude-code PR #95698](https://github.com/anthropics/claude-code/pull/95698)

#### Feature Request Trends
Analysis of recent enhancement requests reveals three primary focus areas:
1.  **Interoperability & Data Portability:** Users are heavily requesting the ability to share memory and context across platforms. Issue #119119 explicitly requests "Shared user-level memory between claude.ai chats and Claude Code," and issue #119158 requests a "One chronological view of all threads across chats, projects, Cowork and Code."
2.  **Workflow Customization & Control:** There is strong demand for granular control over the UI and agent behavior. This includes feature requests to disable the VS Code "Quote/Side question" popup (#117474), customize voice mode vocabulary (#31599), and improve the Threads pane to show project progress (#119163).
3.  **Stability & Reliability:** A significant portion of new issues focus on fixing regressions and "silent" failures, such as the environment scrub disabling auto mode (#79813), Remote Control TTL issues (#32982), and the Desktop browser JavaScript disabling (#118134). Users are prioritizing the restoration of existing functionality over new features.

#### Developer Pain Points
The current issue queue highlights several recurring frustrations for developers:
*   **Silent Feature Disabling:** Configuration flags like `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1` (#79813) or specific file names like `skill.md` (#85786) silently break expected functionality (auto mode, command processing) without clear error messages, leading to difficult debugging sessions.
*   **Resource & Performance Leaks:** The "Cowork" VM bundle issue (#22543) and the sudden spike in usage limit consumption (#116200) indicate that resource management and cost modeling are currently unstable, causing performance degradation and unexpected billing.
*   **Platform-Specific Blind Spots:** There is a pattern of bugs affecting specific environments (WSL sessions #93124, Safari #108712, Windows `skill.md` #85786), suggesting that quality assurance for edge cases and non-primary platforms lags behind core feature development.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

Here is the OpenAI Codex community digest for 2026-12-21.

### **Today's Highlights**
The Codex ecosystem remains in a state of active rapid iteration and stabilization. The release of `rust-v0.180.0-alpha.14` and its predecessors signals a push toward stabilizing the next generation of the CLI tooling. Concurrently, the issue queue is dominated by critical infrastructure bugs, specifically surrounding the **Skydive** desktop automation agent and persistent **rate-limit/model downgrade** controversies, reflecting a week of intense focus on reliability and user trust.

### **Releases**
*   **rust-v0.180.0-alpha.14 / .13 / .12**: Three alpha releases in the 0.180 series were published in the last 24 hours. These appear to be incremental builds targeting the next stable CLI release, likely focusing on internal refinements ahead of a broader public launch.

### **Hot Issues** (Top 10)
1.  **[#69290](https://github.com/openai/codex/issues/69290)** – *Windows Skydive Fail*: 47 comments. Users report Skydive fails to open with "Unexpected Skydive process" when the Store package is on a secondary drive. This highlights a critical path dependency issue in the desktop app's integration with Windows Store packaging.
2.  **[#68518](https://github.com/openai/codex/issues/68518)** – *macOS Skydive Connectivity*: 25 comments. A "Couldn't connect to Skydive" TimeoutError (Code 23) is plaguing macOS users on Apple Silicon, rendering the computer-use feature unusable for Business subscribers.
3.  **[#66790](https://github.com/openai/codex/issues/66790)** – *iOS Work File Creation*: 17 comments. A regression where ChatGPT Work fails to create even a 6-byte file with the error "Flora CCA executor provisioning failed," blocking basic file operations on iOS.
4.  **[#69384](https://github.com/openai/codex/issues/69384)** – *Windows Sandbox Regression*: 15 comments. An "Elevated sandbox regression" involving `CreateProcessWithLogonW failed: 3` after switching to a contained command-runner path under `WindowsApps`, indicating a security sandbox stability issue.
5.  **[#69123](https://github.com/openai/codex/issues/69123)** – *Blatant Scam/Downgrade*: 9 comments (17👍). Users allege that Codex silently downgrades paid 5x `gpt-6.3-astra` and `gpt-6.2-astra` models to `gpt-5.6-luna` while continuing to drain quota, raising serious concerns about transparency and billing.
6.  **[#68770](https://github.com/openai/codex/issues/68770)** – *Plus Subscription Limits*: 9 comments (7👍). ChatGPT Plus users report severe downgrades due to shared usage limits, requesting separate allowances for Codex and standard ChatGPT.
7.  **[#67539](https://github.com/openai/codex/issues/67539)** – *False Cybersecurity Flags*: 8 comments. Pro users on ArchLinux report massive false-positive cybersecurity flags triggering during normal CLI operations.
8.  **[#68686](https://github.com/openai/codex/issues/68686)** – *Audio Transcription Abort*: 8 comments. Audio transcript providers return "incomplete batch" errors across all media formats, aborting entire turns in the desktop app.
9.  **[#67368](https://github.com/openai/codex/issues/67368)** – *Analytics Ghost Messages*: 6 comments. Users report analytics showing ~51 GPT-5.6 Luna messages with no corresponding local requests, suggesting potential telemetry or billing discrepancies.
10. **[#69557](https://github.com/openai/codex/issues/69557)** – *Registry Hive Lock*: 3 comments. Skydive keeps the user registry hive locked after a freeze, causing next sign-in failures with "User Profile Service error (temporary profile)" on Windows 11.

### **Key PR Progress** (Top 10)
1.  **[#69738](https://github.com/openai/codex/pull/69738)** – *TUI Model Catalogs*: Closed. Scopes TUI model catalogs and default saves to the active provider, resolving conflicts when multiple providers offer the same model slug.
2.  **[#69733](https://github.com/openai/codex/pull/69733)** – *MCP Server Discovery*: Closed. Optimizes discovery of new MCP servers during thread connections, preventing slow startups from delaying the entire page.
3.  **[#69729](https://github.com/openai/codex/pull/69729)** – *Windows File Previews*: Closed. Allows local Windows file previews in the TUI without requiring full desktop access, fixing a usability blocker for terminal users.
4.  **[#69726](https://github.com/openai/codex/pull/69726)** – *Project Trust Control*: Closed. Allows clients to prevent implicit project trust on `thread/start`, giving developers finer-grained control over repository access.
5.  **[#69723](https://github.com/openai/codex/pull/69723)** – *Image Metadata*: Closed. Exposes image references in turn metadata, enabling clients to read full items before fetching original pixels.
6.  **[#69722](https://github.com/openai/codex/pull/69722)** – *Apps Tool List*: Closed. Waits for the initial Apps tool list outside the catalog lock to prevent blocking cloud plugin refreshes during model warmup.
7.  **[#69720](https://github.com/openai/codex/pull/69720)** – *MCP Status Snapshots*: Closed. Allows status snapshots to wait for startup already in progress, enabling catalog reuse during the `Starting` state.
8.  **[#69715](https://github.com/openai/codex/pull/69715)** – *Temp Directory Grants*: Closed. Preserves workspace temp directory grants in legacy sandbox reports when `TMPDIR` is unset.
9.  **[#69705](https://github.com/openai/codex/pull/69705)** – *Code Mode Deduplication*: Closed. Deduplicates namespace instructions in Code Mode tool catalogs to prevent exceeding the 64 MiB gRPC message limit.
10. **[#69699](https://github.com/openai/codex/pull/69699)** – *DNS Retries*: Closed. Extends DNS retries before macOS artifact uploads to handle negative DNS caching issues that were breaking `upload-artifact`.

### **Feature Request Trends**
Analysis of the issue queue reveals a strong push toward **cross-platform reliability and transparency**.
*   **Skydive Stability**: There is a high frequency of bugs related to the Skydive agent (issues #69290, #68518, #69557, #69384), specifically regarding Windows Store packaging, macOS connectivity, and registry hive management. The community is demanding a stable "Control computer" feature.
*   **Model & Billing Transparency**: Issues #69123 and #68770 highlight user frustration regarding model downgrades and shared quota limits. There is a clear demand for explicit controls, separate allowances, and transparency in how models are selected and charged.
*   **TUI & CLI Polish**: A significant portion of recent PRs (#69726, #69729, #69738) focus on improving the Terminal User Interface (TUI) and Command Line Interface (CLI), specifically around file previews, model catalog management, and project trust mechanisms.

### **Developer Pain Points**
*   **Skydive Integration Fragility**: Developers using the computer-use feature are experiencing frequent crashes and "Unexpected process" errors across Windows (Store path issues) and macOS (Timeout errors). The agent seems unstable when dealing with secondary drives, HDR content, and registry states after freezes.
*   **Opague Billing and Model Selection**: The alleged silent downgrading of high-tier models (`gpt-6.x`) to lower-tier ones (`gpt-5.6-luna`) while continuing to charge premium rates is the most significant trust-breaking issue currently. Users feel misled by the analytics and usage tracking.
*   **Cross-Platform Consistency**: There is a recurring theme of features working on one platform (e.g., Linux CLI) but failing or behaving differently on others (Windows Store, macOS Apple Silicon), suggesting a need for more rigorous cross-platform testing in the release cycle.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

### Gemini CLI Community Digest
**Generated on 2026-12-21**

#### 1. Today's Highlights
The Gemini CLI project entered a critical maintenance phase today, with a flurry of PRs addressing core stability and MCP protocol compliance. Notably, the team released 65+ npm dependency updates and fixed a critical 400-error threshold when tool counts exceed 128. Security hardening was a key theme, with fixes for null-pointer exceptions in the MCP content transformation layer and session deletion edge cases.

#### 2. Releases
No new stable versions were published in the last 24 hours. The changelog is dominated by automated nightly bumps (e.g., PR #18378, #29666) and dependency bumps (#30983, #30717), which primarily update `simple-git` to v4.3.0 and address security/vulnerabilities across the dependency tree.

#### 3. Hot Issues (Top 10)
*   **#22323 (14 comments):** A critical bug where `codebase_investigator` reports `GOAL` success despite hitting `MAX_TURNS`. This undermines agent reliability and is currently flagged for retesting.
*   **#19873 (9 comments):** An enhancement to leverage model bash affinity via "Zero-Dependency OS Sandboxing." This aims to make Gemini 3 models first-class bash users while maintaining security.
*   **#30369 (8 comments):** A security concern regarding MCP server-level `trust`, which silently approves all future tools from a trusted server without first-seen confirmation.
*   **#22745/22747 (7 comments):** An EPIC investigating the impact of AST-aware file reads, searches, and mapping. Community interest is high regarding reducing turn counts and token noise.
*   **#22672 (4 comments):** A request for the agent to stop or discourage destructive behavior (e.g., `git reset --force`), particularly during complex branch management.
*   **#21968 (7 comments):** Users report Gemini does not autonomously use skills and sub-agents, requiring explicit instruction for tasks like git or gradle execution.
*   **#22465 (2 comments):** The agent gets stuck at an interactive prompt when creating a Vite app, blocking workflow automation.
*   **#22598 (2 comments):** A feature request to make subagent trajectories visible and shareable via the `/chat share` command.
*   **#22323 (14 comments):** *(Duplicate entry for emphasis)* The subagent turn-limit issue remains the most discussed technical debt item.
*   **#22232 (8 comments):** Focuses on enhancing `browser_agent` resilience, specifically automatic session takeover and lock recovery for persistent browser profiles.

#### 4. Key PR Progress (Top 10)
*   **#30986:** Fix to preserve foreground shell focus and report shell activity when pressing Tab, improving CLI ergonomics.
*   **#30985:** Fix to honor intermediate `.gitignore` negations under directory globs, preventing accidental file re-inclusion.
*   **#30956:** Security hardening to wrap MCP `resource_link` blocks in untrusted context, preventing potential XSS or data leakage from MCP servers.
*   **#30806:** Fix to throw a contextual error on invalid issuer URLs in `MCPOAuthProvider`, preventing raw `ERR_INVALID_URL` exceptions.
*   **#30805:** Guard against null or non-object MCP content blocks to prevent `TypeError` crashes during tool execution.
*   **#30799:** Fix to paginate MCP prompts/list in discovery, ensuring slash commands on page 2+ are registered.
*   **#30798:** VS Code IDE companion fix to match `fsPath` case-insensitively on Windows, resolving platform-specific path issues.
*   **#30797:** Fix to not warn when a scanned subdirectory disappears mid-scan, reducing noise during normal workspace operations.
*   **#30796:** Fix to recognize tool calls in mixed model turns (text/thought + function call), preventing unmatched calls from polluting the history.
*   **#30661:** Fix to support deleting sessions with short or hyphenated IDs, fixing a common user frustration with session management.

#### 5. Feature Request Trends
The issue data reveals a strong momentum toward **agent autonomy and safety**. The most requested directions include:
*   **Autonomous Sub-agent Usage:** Multiple issues (#21968, #22597) highlight the desire for the CLI to natively utilize skills and sub-agents without explicit user prompting.
*   **AST-Aware Tooling:** A series of EPICs (#22745, #22747) track the integration of AST-aware greps and file reads to improve precision and reduce token consumption.
*   **Enhanced Browser & Shell Resilience:** Improvements to `browser_agent` lock recovery (#22232) and preventing stuck interactive prompts (#22465) are high priorities for developers running automated workflows.
*   **Trust & Safety Policies:** There is significant discussion regarding MCP trust granularity (#30369) and preventing destructive commands like `git reset --force` (#22672).

#### 6. Developer Pain Points
*   **Turn Limit Transparency:** Users are frustrated when subagents report spurious `GOAL` success after hitting `MAX_TURNS` (#22323), leading to confusion about task completion.
*   **Context Bloat:** The "firehose" effect of large file reads continues to be a concern, driving the need for "Tactful Extraction" logic (#19561) to surgically extract relevant code.
*   **MCP Trust Defaults:** The silent approval of all tools from trusted MCP servers (#30369) creates a security friction point for users who want fine-grained control.
*   **Session Management:** Difficulties in deleting sessions with non-standard IDs (short names or hyphens) (#30661) disrupts workflow continuity for users managing multiple projects.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

Here is the GitHub Copilot CLI community digest for 2026-12-21.

### **Today's Highlights**
The Copilot CLI reached version 1.0.130 with a focus on connector integration and cost optimization. Key additions include the ability to use bundled skills like `/workiqmcp` directly when connectors are active, and the introduction of `--service-tier flex` for lower-cost prompt-mode requests. However, the release was immediately followed by a regression report regarding Plugin skills failing to load due to VS Code-documented frontmatter fields.

### **Releases**
*   **v1.0.130-1**: A patch release focusing on fixes and changes.
*   **v1.0.130-0**: The latest major update. Notable additions include the usage of bundled skills (e.g., `/workiqmcp`) directly in the CLI when the corresponding Copilot Connector is connected, and the `--service-tier flex` flag for lower-cost requests in prompt mode on supported models, featuring configurable timeouts and optional fallback to the standard tier.

### **Hot Issues (10 Notable)**
1.  **[#5774](https://github.com/github/copilot-cli/issues/5774)** [OPEN] **Plugin skills fail to load**: A critical regression in 1.0.128 where skills bundled in Agent Plugins fail to load if `SKILL.md` frontmatter uses VS Code-documented fields (`user-invocable`, `argument-hint`). This blocks the core Agent Plugin functionality for many users.
2.  **[#5799](https://github.com/github/copilot-cli/issues/5799)** [OPEN] **Session identity persistence**: After reauthentication with a different Microsoft Entra account, resumed sessions retain the previous MCP identity, causing incorrect tool calls (e.g., Dynamics 365 F&O reads from the wrong account).
3.  **[#3358](https://github.com/github/copilot-cli/issues/3358)** [OPEN] **`/remote` toggle failure**: A long-standing issue where `/remote` stops working in long-running sessions; the off/on cycle does not recover the connection, requiring session abandonment.
4.  **[#5656](https://github.com/github/copilot-cli/issues/5656)** [OPEN] **Windows remote publish failure**: `host.publishSession` fails with identity conflicts when the workspace `cwd` diverges from the AHP catalog working directory on Windows.
5.  **[#5826](https://github.com/github/copilot-cli/issues/5826)** [OPEN] **Semantic version selection**: A feature request to allow pinning or selecting specific versions of marketplace plugins, rather than being forced to update to the latest.
6.  **[#5825](https://github.com/github/copilot-cli/issues/5825)** [OPEN] **Device identity exposure**: Request to expose the device name hosting each session via the Copilot REST API for cross-device work tracking workflows.
7.  **[#5823](https://github.com/github/copilot-cli/issues/5823)** [OPEN] **Delayed async notifications**: A concurrency bug where completion notifications from fast async background shells are delayed until longer concurrent shells finish.
8.  **[#5822](https://github.com/github/copilot-cli/issues/5822)** [OPEN] **Sub-agent tool starvation**: Background sub-agents sometimes arrive with `availableToolCount: 0`, forcing them to answer from the prompt alone despite declaring tools.
9.  **[#5818](https://github.com/github/copilot-cli/issues/5818)** [OPEN] **Repeated permission interruptions**: Users report Copilot CLI repeatedly interrupting authorized local operations, blocking autonomous engineering flows.
10. **[#5817](https://github.com/github/copilot-cli/issues/5817)** [OPEN] **Session resumption cache miss**: Resuming a session in a new process appears to rewrite the conversation into the prompt cache, losing the majority of the history.

### **Key PR Progress**
*   **None**: No pull requests were merged or updated in the last 24 hours.

### **Feature Request Trends**
The community is heavily focused on **version governance and identity management**. The most requested directions include:
*   **Semantic Versioning for Plugins**: Users want the ability to install, update, and pin plugins to specific versions (e.g., `v1.2.3`) rather than being forced to the latest version.
*   **Cross-Device Session Tracking**: A need to expose device identities via APIs to track which device is hosting a session, crucial for workflows involving network resources and compute.
*   **Improved Resume Logic**: Enhancements to session resumption to preserve conversation context and prompt caches when switching processes.

### **Developer Pain Points**
*   **Plugin Stability**: The immediate regression in skill loading (Issue #5774) represents a significant blocker for Agent Plugin users, highlighting a mismatch between the new 1.0.128 validation and existing skill metadata formats.
*   **Session State Management**: Recurring issues with `/remote` toggling and identity retention after reauthentication suggest the session management logic is fragile in long-running or cross-account scenarios.
*   **Tool Availability**: The "sub-agent tool starvation" issue (#5822) and the `SHELL` tool permission bug (#2173) indicate ongoing challenges in reliably passing tool access to AI agents, often resulting in tools being ignored or inaccessible.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

### OpenCode Community Digest — 2026-12-21

**Today's Highlights**
The OpenCode team shipped v2.6.6 with experimental GUI plugins for Web and remote servers, while simultaneously addressing critical Windows stability issues including D3D device removal crashes and Microsoft Pinyin IME integration bugs. The release underscores an active focus on cross-platform parity and developer workflow stability.

**Releases**
- **v2.6.6**: Experimental GUI plugins now work on Web and remote servers, isolated per server while the host retains loaded plugins. Fixes Office preview engine crashes on Windows that caused the desktop window to vanish, and resolves Microsoft Pinyin candidate window non-appearance on Windows 10.

**Hot Issues (10 noteworthy)**
1. **[#72109](https://github.com/anomalyco/opencode/issues/72109)** — Permission prompts in Desktop hide "Allow once" behind a dropdown, steering users toward "Always allow." *16❤️ 15 comments.* Critical UX concern for permission models.
2. **[#74273](https://github.com/anomalyco/opencode/issues/74273)** — Code Mode failed/ran call traces expose sensitive tool arguments (passwords, API keys). *0❤️ 0 comments.* High-severity security risk.
3. **[#74295](https://github.com/anomalyco/opencode/issues/74295)** — Batched tool calls run all at once regardless of dependencies, causing calls that read files written by earlier calls to fail. *0❤️ 1 comment.* Breaks async tool orchestration.
4. **[#74266](https://github.com/anomalyco/opencode/issues/74266)** — Microsoft Pinyin IME candidate window never appears on Windows 10 with OpenCode Desktop 2.6.4. *0❤️ 3 comments.* Language input blocker for East Asian users.
5. **[#74278](https://github.com/anomalyco/opencode/issues/74278)** — Desktop window vanishes after Office preview engine install; relaunch is a no-op, restart comes up minimized off-screen. *0❤️ 2 comments.* Severe stability regression.
6. **[#74288](https://github.com/anomalyco/opencode/issues/74288)** — Feature request to render Markdown in question tool cards (tables, headings, bold). *0❤️ 1 comment.* Polish for tool card UX.
7. **[#74260](https://github.com/anomalyco/opencode/issues/74260)** — Feature request: MCP Apps should accept `ui/message` and `ui/update-model-context` from an app's View in Desktop. *0❤️ 1 comment.* Bridges MCP app<->Desktop communication gaps.
8. **[#63855](https://github.com/anomalyco/opencode/issues/63855)** — ACP auto-resumed parent turn after background subagent lacks start/end markers, leaving clients unaware when turns begin/end. *0❤️ 4 comments.* Turn-state tracking deficit in ACP.
9. **[#74290](https://github.com/anomalyco/opencode/issues/74290)** — Composer prompt padding is asymmetric for wrapped lines with different text direction. *0❤️ 1 comment.* Accessibility/Localization UX bug.
10. **[#74274](https://github.com/anomalyco/opencode/issues/74274)** — Forking from a user message drops the assistant response, placing the user message as an unsent draft. *0❤️ 1 comment.* Session fork integrity issue.

**Key PR Progress (10 important)**
1. **[#74291](https://github.com/anomalyco/opencode/pull/74291)** — Fix desktop Office previews on CPU windows, avoid WARP shared fences, guard Win32 iconic coordinates. *Closes #74278.*
2. **[#74275](https://github.com/anomalyco/opencode/pull/74275)** — Redact sensitive tool arguments in Code Mode traces. *Closes #74273.* Security critical.
3. **[#74293](https://github.com/anomalyco/opencode/pull/74293)** — Fix symmetric composer prompt padding (closes #74290). *Accessibility fix.*
4. **[#74292](https://github.com/anomalyco/opencode/pull/74292)** — Raise Code Mode shell output cap to 4 MiB. *Productivity increase for long-running shell scripts.*
5. **[#74258](https://github.com/anomalyco/opencode/pull/74258)** — Offer Persistent on Responses models that support disabled effort. *Improves model reasoning control.*
6. **[#71526](https://github.com/anomalyco/opencode/pull/71526)** — Make permission prompts more compact (port from rune#4088). *UX polish landed.*
7. **[#74285](https://github.com/anomalyco/opencode/pull/74285)** — Overlap cold Ghostty/Zig bootstrap in CI to reduce build latency. *CI performance improvement.*
8. **[#74289](https://github.com/anomalyco/opencode/pull/74289)** — Update finished-shell notice index incrementally with SipHash for long streaming sessions. *Streaming responsiveness fix.*
9. **[#74287](https://github.com/anomalyco/opencode/pull/74287)** — Lazily split disclosure engine and sticky recall into disclosures chunk for WebAssembly builds. *Web build size/performance optimization.*
10. **[#74294](https://github.com/anomalyco/opencode/pull/74294)** — Improve light theme contrast (moves focus ring, success/warning/faint-text tokens to darker shades). *Accessibility contrast fix.*

**Feature Request Trends**
- **Cross-platform input parity**: Microsoft Pinyin IME support on Windows and mobile multi-host connection limitations highlight a need for better OS-level IME integration and remote connection flexibility.
- **Permission UX redesign**: The "Allow once" vs "Always allow" dropdown controversy (#72109) and compact permission prompt efforts (#71526) indicate active iteration on consent workflows.
- **Code Mode tooling maturity**: Requests for Markdown rendering in tool cards, batched tool call ordering, and sensitive argument redaction show developers pushing for production-grade tooling features.
- **MCP/Desktop integration**: Feature requests for MCP Apps to send `ui/message`/`ui/update-model-context` back to the chat suggest a desire for tighter app↔Desktop bidirectional communication.
- **Language/Accessibility support**: Asymmetric composer padding, light theme contrast, and IME issues point to improving non-English and accessibility workflows.

**Developer Pain Points**
- **Windows stability crashes**: Office preview engine integration and D3D device removal cause desktop windows to vanish or become unrelaunchable, forcing CLI repair workflows.
- **Permission prompt UX confusion**: Visual hierarchy in permission prompts steers users toward permanent grants instead of one-time approvals, creating security/compliance friction.
- **Sensitive data leakage in traces**: Tool call arguments (including vault-read passwords) persist in Code Mode execute rows and error output, posing security risks.
- **Batched tool call ordering**: Model-sent parallel tool calls execute simultaneously rather than sequentially, breaking dependency chains between tool outputs.
- **Cross-platform IME/Input gaps**: Microsoft Pinyin non-functionality and mobile single-host connection limits indicate fragmented OS integration.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

Here is the Qwen Code community digest for 2026-12-21.

### **Today's Highlights**
Qwen Code v0.30.9 was released, introducing critical stability fixes to the CLI, including AOT interpreter workers that prevent unnecessary process recursion and improved error reporting for missing interpreters. Additionally, the `qwen serve` daemon received deduplication fixes for history reports, and the Desktop client was updated to version 0.30.9.

### **Releases**
*   **v0.30.9**: The latest stable release focuses on CLI stability. Key changes include AOT installs now running JavaScript workers with the bundled interpreter, keeping CLI relaunhes on compiled apps, and reporting missing interpreters instead of recursing. It also fixes deduplication of incomplete history reports by workspace. [Release v0.30.9](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.9)
*   **Desktop v0.30.9**: The desktop client mirrors the CLI updates, specifically fixing the "run JavaScript workers" issue and history deduplication. [Desktop v0.30.9](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.30.9)
*   **SDK Typescript v0.1.59**: The SDK release bundles CLI version 0.30.9, ensuring type definitions are current with the latest features.

### **Hot Issues** (10 Notable)
1.  **[#17854](https://github.com/QwenLM/qwen-code/issues/17854)** (CLOSED): A critical security design observation regarding AUTO mode, where server-level MCP trust bypasses the LLM classifier entirely, allowing newly added tools to execute without review. *Reaction: High severity; discussed structural trust bypasses.*
2.  **[#19694](https://github.com/QwenLM/qwen-code/issues/19694)**: Web UI image attachments are sent as internal `{type:"image"}` parts, causing a permanent 400 error loop in the web-shell, making sessions unrecoverable without `/clear`. *Reaction: Interoperability blocking bug on macOS.*
3.  **[#16418](https://github.com/QwenLM/qwen-code/issues/16418)**: Critical bug where repeated auto-compaction turns review-only skills into unauthorized source-code implementations. *Reaction: Session management security risk.*
4.  **[#18921](https://github.com/QwenLM/qwen-code/issues/18921)**: Web Shell path resolution failure; clicking relative paths pointing at git worktrees (`*.qwen/worktrees/*`) results in 'GET /stat: ENOENT' errors. *Reaction: Workflow disruption for git users.*
5.  **[#19914](https://github.com/QwenLM/qwen-code/issues/19914)**: Token Plan API keys not being accepted across different platforms (Mac vs Windows), causing 401 errors despite using a single provider key. *Reaction: Multi-platform licensing friction.*
6.  **[#18192](https://github.com/QwenLM/qwen-code/issues/18192)**: Sign-in experience reported as a major blocker for new Windows Desktop users, with repeated "Authentication required" prompts in daemon logs. *Reaction: Onboarding friction.*
7.  **[#2685](https://github.com/QwenLM/qwen-code/issues/2685)**: User reports a "hello" message in new sessions consumes 20% of the context window, suspected to hit a fallback context size limit. *Reaction: Context window efficiency concern.*
8.  **[#12889](https://github.com/QwenLM/qwen-code/issues/12889)**: Deferred `tool_call` schema allows empty arguments for tools with required fields, causing unexpected tool execution behavior. *Reaction: Type system edge case.*
9.  **[#19216](https://github.com/QwenLM/qwen-code/issues/19216)** (Open PR associated): Feature to log the likely cause of prompt cache drops, aiding debugging of context management. *Reaction: Debuggability improvement.*
10. **[#15251](https://github.com/QwenLM/qwen-code/issues/15251)**: Fleet Shepherd Dashboard bot maintenance notice; indicates active monitoring of the codebase health. *Reaction: Operational governance.*

### **Key PR Progress** (10 Important)
1.  **[#21668](https://github.com/QwenLM/qwen-code/pull/21668)**: Enables `--channel <name | all>` in local Managed Agent mode (`qwen serve --managed`), reusing the shared durable-ledger runtime for zero-Java changes. *Feature: Local channel management.*
2.  **[#21678](https://github.com/QwenLM/qwen-code/pull/21678)**: Decouples the Managed Agent Server runtime distribution from the CLI release version, adding embedded runtime manifests and offline fallback recovery. *Feature: Runtime version decoupling.*
3.  **[#21520](https://github.com/QwenLM/qwen-code/pull/21520)**: Adds Daemon and Managed Agent model performance monitoring to the Desktop status metrics, enabling per-route model comparison. *Feature: Observability.*
4.  **[#21630](https://github.com/QwenLM/qwen-code/pull/21630)**: Adds experimental MCP Events support to the interactive TUI, allowing models to subscribe to server events (SEP-3415) with user approval. *Feature: MCP integration.*
5.  **[#21693](https://github.com/QwenLM/qwen-code/pull/21693)**: Optimizes managed-agent journal commits by issuing fewer SQL statements while maintaining the same data checks. *Performance: Journal efficiency.*
6.  **[#21694](https://github.com/QwenLM/qwen-code/pull/21694)**: Fixes the "active Turn" read gate to skip redundant checks during dispatch, preventing double-validation of session approval selections. *Performance: Turn processing.*
7.  **[#21696](https://github.com/QwenLM/qwen-code/pull/21696)**: Re-acquires established writers without tenant guards for sessions with no lifecycle authority and no external storage. *Performance: Writer acquisition.*
8.  **[#21563](https://github.com/QwenLM/qwen-code/pull/21563)**: Enables direct external object storage publication for oversized managed session messages (up to 32 MiB) beyond the 64 KiB inline threshold. *Feature: Scalable messaging.*
9.  **[#21553](https://github.com/QwenLM/qwen-code/pull/21553)**: Adds Personal NAT Worker support (S1-S3) for Managed Agents, allowing users behind home/corporate NAT to connect via outbound connections. *Feature: NAT traversal.*
10. **[#21134](https://github.com/QwenLM/qwen-code/pull/21134)**: Fixes ACP (Agent Control Plane) to let Zed users answer multiple-choice questions, completing a permission fallback request. *Integration: Zed editor support.*

### **Feature Request Trends**
Analysis of the issue queue reveals a strong focus on **session and context management**. Users are heavily requesting better handling of context window overflows (e.g., Issue #2685) and improvements to the compaction logic to preserve user input (e.g., PR #17894). There is also significant demand for **multi-platform reliability**, specifically resolving sign-in and API key configuration issues across Windows and macOS (Issues #18192, #19914). Finally, **workspace and tool integrity** is a recurring theme, with bugs surrounding git worktree path resolution in the Web Shell and tool allowlist discrepancies for forks (Issues #18921, #21650).

### **Developer Pain Points**
*   **Context Window Leakage**: New sessions consuming disproportionate context (20% on "hello") and unclear prompt cache drop causes are frequent frustrations.
*   **Onboarding Friction**: The sign-in flow, particularly on Windows Desktop, is reported as a "blocker" with repetitive authentication prompts, hindering new user adoption.
*   **Cross-Platform API Management**: Managing Token Plan keys across different operating systems and devices results in 401 errors and configuration confusion.
*   **Git Workflow Interruptions**: Relative path clicks in the Web Shell breaking when files are in git worktrees disrupts the editing flow for developers using version-controlled sub-directories.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*