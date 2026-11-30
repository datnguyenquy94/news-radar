# AI CLI Tools Community Digest 2026-11-30

> Generated: 2026-11-30 07:44 UTC | Tools covered: 10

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

The AI CLI tool ecosystem on 2026-11-30 is in a state of active consolidation and refinement. While all major tools are mature platforms, the community pulse has shifted from raw capability additions to reliability, permissions, and cross-platform parity. A distinct trend across the landscape is the prioritization of "plumbing" fixes—session management, OAuth resilience, and token economics—over flashy new agent features. Development focus varies by vendor: Anthropic and Google emphasize multi-user and AST-aware tooling; OpenAI and GitHub grapple with post-update regressions and enterprise credential flows; and smaller/open-source projects like DeepSeek and Pi focus on TUI stability and developer ergonomics.

### 2. Activity Comparison

| Tool | New Issues (Today) | Open PRs (Updated Today) | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 | 1 (Maintenance) | Stable (No new versions) |
| **OpenAI Codex** | 10 | 10 (Closed) | Stable (No new versions) |
| **Gemini CLI** | 10 | 10 (Closed) | Stable (No new versions) |
| **Copilot CLI** | 10 | 0 | Stable (No new versions) |
| **OpenCode** | 10 | 10 (Significant) | Release (v2.4.3 published) |
| **Kimi Code** | 0 | 0 | Stable |
| **Pi** | 10 | 9 (Significant) | Stable |
| **Qwen Code** | 10 | 10 (Significant) | Stable (Nightly/CLI updates) |
| **DeepSeek TUI** | 3 | 5 (Merged/Open) | Development (v0.10.5) |
| **Grok Build** | 0 | 0 | Stable |

*Note: Issue counts represent the "Hot Issues" list volume. DeepSeek reports 3 new issues; others report 10 based on top-10 snapshots.*

### 3. Shared Feature Directions

**OAuth & Authentication Resilience**
Nearly every tool reports critical OAuth failures as top pain points. Copilot CLI (#3838, #4929), Gemini CLI (#22323), and OpenAI Codex all highlight broken token refresh cycles, expired sessions after sleep, and the need for robust credential persistence. The consensus need is automatic token recovery and bounded retry logic to prevent indefinite hangs.

**Session & State Management**
Across Claude Code, OpenCode, and Pi, there is intense focus on session integrity. Issues revolve around "stale" permissions, dropping folder approvals (#113075 Claude), background server death on terminal close (#67261 OpenCode), and compaction progress loss (#12664 Pi). The shared requirement is reliable state handoff between CLI processes and hosted agents, particularly across system sleeps or terminal closures.

**Cross-Platform & IME Consistency**
Windows-specific bugs are a universal frustration. OpenAI Codex reports Windows UI regressions and IME failures; Gemini CLI notes Windows IME bugs (#113046); and Qwen Code faces local LLM connection validation errors. The need for parity across macOS, Windows, and Linux—particularly regarding input methods and file permissions—is a cross-cutting concern.

**Agent Transparency & Control**
Users are demanding greater visibility and control over agent behavior. OpenCode reports "sleep-polling loops" (#67268) and model hangs on resume (#67262). Qwen Code and Gemini CLI report sub-agents failing to report true status (#22323, #21409). The industry trend is toward honest status reporting, user-configurable turn limits, and the ability to intervene in long-running agent loops.

### 4. Differentiation Analysis

**Anthropic (Claude Code)** targets power users and teams requiring deep integration and multi-account management. Its current pain points—folder permission drops and `rm -rf` risks in Auto mode—reflect a focus on granting power while managing risk. The community is highly vocal about profile switching (#18435), indicating a user base that toggles between personal and professional contexts frequently.

**OpenAI (Codex)** serves a broad commercial audience, primarily engineers and enterprise teams. Its current crisis involves rate limit instability and post-November 21 UI regressions. The feedback suggests a "rushed release" penalty, where users are losing trust in feature access (GPT-6 quotas) and interface consistency (permission sliders disappearing).

**Google (Gemini CLI)** differentiates through a strong focus on developer infrastructure and AST-aware tooling. The community is actively building "smarper" tools (#22745) to reduce token waste and improve code navigation precision. Its user base appears more technical/infrastructure-focused, valuing the reliability of hosted harness sessions and the efficiency of local provider connections.

**Microsoft/GitHub (Copilot CLI)** is firmly in the enterprise ecosystem. Its differentiator is the intense struggle with OAuth and GHE (GitHub Enterprise) credential management. The queue is dominated by "missing credential" and "token refresh" errors, reflecting a tool designed for organizational deployment where identity federation is the primary bottleneck, rather than code generation quality.

**Open-Source/Niche (Pi, DeepSeek TUI, Kimi Code)** These tools represent the "long tail" of the ecosystem. Pi and DeepSeek TUI focus on TUI responsiveness, cursor placement, and low-level dependency management. They have smaller, more technical communities that prioritize bug fixes and stability over new features. Kimi Code currently shows no activity, suggesting a period of maintenance or quiet development.

### 5. Community Momentum & Maturity

**High Momentum / Rapidly Iterating:**
*   **OpenCode** shows the highest velocity of PR activity today (10 closed PRs), driven by a v2.4.3 release and a surge of i18n fixes. The community is actively squashing bugs and refining localization.
*   **Gemini CLI** and **Qwen Code** both merged 10 significant PRs, focusing on stability improvements (YOLO mode, stream-json error reporting) and infrastructure hardening. They demonstrate active, healthy development cycles.
*   **Pi** merged 9 PRs, focusing on TUI fixes and credential API refinements, indicating a project hitting maturity and refining the user experience.

**Moderate Stability:**
*   **Claude Code**, **Codex**, and **Copilot CLI** show steady issue counts but low release activity (no new versions in 24h). Their momentum is driven by community venting and issue triage rather than code merges, suggesting mature products in a "maintenance" phase awaiting larger updates.

**Quiet / Stable:**
*   **Kimi Code** and **Grok Build** show zero activity, indicating these tools are either in stable release mode or undergoing significant backend restructuring not reflected in the daily digest.

### 6. Trend Signals for Developers

**1. The "Permission Pendulum" Swing**
There is a clear industry swing back from "agentic freedom" to "constrained control." The prominence of issues like Claude Code's `#112961` (Auto-mode `rm -rf`) and OpenCode's background compaction storms (`#67270`) signals that developers are burned by unsupervised agents. The trend is toward default-safe modes, explicit permission prompts, and "YOLO" modes that must be explicitly opted into by trusted users.

**2. OAuth as the New "It Just Works"**
Authentication is becoming the primary rate-limiter for adoption. The sheer volume of "token expired," "reauth required," and "OAuth mismatch" issues across Copilot, Gemini, and Claude indicates that CLI tooling is only as good as its auth state management. For developers building or selecting tools, prioritizing robust, persistent OAuth sessions (especially across OS sleeps) is a critical differentiator.

**3. AST-Aware Tooling as the Efficiency Lever**
The focus on AST-aware file reads (#22745 Gemini CLI) and granular tool scoping suggests that the next wave of efficiency gains will come from reducing the "token tax" of code context. Instead of dumping entire files, tools are moving toward precise method/class extraction. This is a technical trend worth watching for teams managing large codebases or token-cost-sensitive deployments.

**4. Cross-Platform Parity as a Prerequisite**
Windows-specific bugs (IME, UI regressions, sandbox exits) are no longer edge cases; they are blocking adoption for mixed-OS teams. The signal is that "AI CLI" tools must function identically on macOS, Windows, and Linux to be viable for professional development shops. Teams should demand or prioritize builds that have undergone cross-platform QA.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
**Data as of:** 2026-11-30  
**Source:** github.com/anthropics/skills (Top 20 PRs by comments, Top 13 Issues by comments)

---

## 1. Top Skills Ranking

### #1742 `fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers`
*   **Author:** Kuldeeep18 | **Created:** 2026-09-08 | **Status:** OPEN
*   **URL:** [anthropics/skills PR #1742](https://github.com/anthropics/skills/pull/1742)
*   **Discussion Highlights:** This PR addresses a breaking change in the MCP (Model Context Protocol) library version 2, where `streamablehttp_client` was renamed to `streamable_http_client` and header configuration moved to `create_mcp_http_client`. The community is actively discussing the migration path for existing MCP integrations.
*   **Current Status:** OPEN. High priority for maintainers to avoid breaking changes in MCP-dependent Skills.

### #1298 `fix(skill-creator): isolate trigger evals and handle Windows and runtime failures`
*   **Author:** MartinCajiao | **Created:** 2026-06-10 | **Status:** OPEN
*   **URL:** [anthropics/skills PR #1298](https://github.com/anthropics/skills/pull/1298)
*   **Discussion Highlights:** A critical fix for the Skill creation pipeline. Issues identified include false trigger misses, `select()` failures on Windows subprocess pipes, and runtime errors halting the entire scan. The discussion focuses on making the Skill creator robust across operating systems and failure scenarios.
*   **Current Status:** OPEN. Considered a foundational fix for the Skill development lifecycle.

### #1245 `Add notion-spec-to-implementation and quantitative-resume-auditor skills`
*   **Author:** mrdesouzaphd-cmyk | **Created:** 2026-06-02 | **Status:** OPEN
*   **URL:** [anthropics/skills PR #1245](https://github.com/anthropics/skills/pull/1245)
*   **Discussion Highlights:** Introduces two new high-value Skills: one for transforming Notion product specs into implementation tasks, and another for auditing resumes quantitatively. The discussion centers on the utility of these Skills for product managers and recruiters using Claude Code.
*   **Current Status:** OPEN. Represents new functional categories being added to the ecosystem.

### #1980 `webapp-testing: avoid shell=True in with_server.py`
*   **Author:** Pcmhacker-piro | **Created:** 2026-10-06 | **Status:** OPEN
*   **URL:** [anthropics/skills PR #1980](https://github.com/anthropics/skills/pull/1980)
*   **Discussion Highlights:** A security-focused fix. The PR replaces `subprocess.Popen(..., shell=True)` with a safer alternative to prevent command injection (CWE-78) when spawning server commands. Highlights the community's focus on security hardening.
*   **Current Status:** OPEN. Security hardening of the testing infrastructure.

### #1771 `feat(skills): add proofcore-contract-auditor for smart contract notarization`
*   **Author:** ProofCore-Protocol | **Created:** 2026-09-15 | **Status:** OPEN
*   **URL:** [anthropics/skills PR #1771](https://github.com/anthropics/skills/pull/1771)
*   **Discussion Highlights:** Introduces a specialized Skill for Web3 developers performing static analysis of Solidity/Rust smart contracts and anchoring audit proofs to the TON Blockchain. Demonstrates the ecosystem's expansion into blockchain and cryptography domains.
*   **Current Status:** OPEN. A niche but active addition to the Skills catalog.

---

## 2. Community Demand Trends

Analysis of the top 13 Issues reveals three primary demand vectors:

*   **Workflow Automation & Integration:** Issue #1742 (MCP v2 support) and the general activity around `mcp-builder` indicate strong demand for seamless integration of external tooling and APIs within Skills.
*   **Skill Creator Reliability:** Issues #1298 and #1352 (parallel workers cross-matching UUIDs) highlight that the community's primary friction point is not the Skills themselves, but the *tools* used to create and evaluate them. There is high demand for a stable, cross-platform Skill creator.
*   **Security & Stability:** Issue #1980 (avoiding `shell=True`) and the security concerns in Issue #492 (trust boundary abuse) show that the community prioritizes secure-by-default Skill execution and clear namespace boundaries.

---

## 3. High-Potential Pending Skills

These active PRs have significant community commentary and are likely to be merged soon, pending maintainer review:

*   **#1681 `fix(skill-creator): support direct execution of package_skill.py`** (Created 2026-08-27) - Fixes a `ModuleNotFoundError` that prevents standalone execution of the skill packaging script. Critical for developer workflow.
*   **#1734 `Detect orphaned docx comments`** (Created 2026-09-06) - A focused utility Skill for document hygiene, detecting leftover comments in Word documents.
*   **#1703 `Add md2video-audio skill`** (Created 2026-09-01) - Adds a "zero-cost" skill for converting Markdown to MP4 videos with voiceovers, expanding Claude Code's media generation capabilities.

---

## 4. Skills Ecosystem Insight

The community's most concentrated demand at the Skills level is **robust tooling for Skill creation and integration.** While new functional Skills (like the Notion auditor or contract auditor) are welcome, the highest volume of discussion and PR activity centers on fixing the infrastructure: improving the `skill-creator`, ensuring cross-platform compatibility (Windows), and securing the execution environment. The ecosystem is currently maturing from "adding new capabilities" to "polishing the pipeline that delivers those capabilities."

---

Here is the Claude Code community digest for 2026-11-30.

### **Today's Highlights**
A major enhancement request (#18435) to support multiple Claude accounts within the Desktop app has surged to 2,640 comments, reflecting intense community demand for profile management. Concurrently, a critical bug (#113075) reports that folder access approvals are intermittently dropping on macOS, requiring constant re-approval during active use.

### **Releases**
No new versions were published in the last 24 hours.

### **Hot Issues (Top 10)**

1.  **#18435: Multi-account profile switching** (264 comments, 👍 1,128)
    *   **Why it matters:** The most-discussed issue today. Users want to toggle between personal and work accounts seamlessly within the Claude Desktop app without logging out.
    *   **Link:** [anthropics/claude-code Issue #18435](https://github.com/anthropics/claude-code/issues/18435)

2.  **#113075: Dropping folder permissions** (1 comment, 👍 0, Created/Updated today)
    *   **Why it matters:** A fresh bug report from today describing folder access between project threads and the macOS desktop app dropping approvals every few hours, disrupting workflow.
    *   **Link:** [anthropics/claude-code Issue #113075](https://github.com/anthropics/claude-code/issues/113075)

3.  **#112961: Auto-mode deleting project directory** (4 comments, 👍 0, Created Nov 29)
    *   **Why it matters:** A critical safety bug where Auto mode executes `rm -rf` on a constructed path, deleting the entire project directory. Highlights risks of unsupervised agent execution.
    *   **Link:** [anthropics/claude-code Issue #112961](https://github.com/anthropics/claude-code/issues/112961)

4.  **#112682: Google Docs connector failure** (4 comments, 👍 0, Created Nov 27)
    *   **Why it matters:** The `read_doc` tool returns "Document not found" for all documents, though Drive integration works. Hinders productivity for users relying on Google Workspace.
    *   **Link:** [anthropics/claude-code Issue #112682](https://github.com/anthropics/claude-code/issues/112682)

5.  **#111593: Weekly limit spikes unexpectedly** (6 comments, 👍 0, Created Nov 21)
    *   **Why it matters:** Users report weekly token limits jumping from 30% to 88% with no corresponding increase in usage, suggesting a potential billing or throttling regression.
    *   **Link:** [anthropics/claude-code Issue #111593](https://github.com/anthropics/claude-code/issues/111593)

6.  **#111164: Live voice mode request** (5 comments, 👍 3, Created Nov 19)
    *   **Why it matters:** A feature request for real-time voice conversation, moving beyond dictation to allow Claude to speak and listen interactively.
    *   **Link:** [anthropics/claude-code Issue #111164](https://github.com/anthropics/claude-code/issues/111164)

7.  **#111520: Hands-free voice conversation** (7 comments, 👍 3, Created Nov 21)
    *   **Why it matters:** Similar to #111164, focusing on hands-free operation during long agentic tasks, reducing the need to constantly interact with the UI.
    *   **Link:** [anthropics/claude-code Issue #111520](https://github.com/anthropics/claude-code/issues/111520)

8.  **#103832: Bypass mode double prompt** (18 comments, 👍 23, Created Oct 20)
    *   **Why it matters:** Even with "Bypass permissions" enabled, the app still raises the "Allow Claude to start the session?" dialog, breaking the intended low-friction experience.
    *   **Link:** [anthropics/claude-code Issue #103832](https://github.com/anthropics/claude-code/issues/103832)

9.  **#112776: Unexpected Spanish output** (2 comments, 👍 2, Created Nov 27)
    *   **Why it matters:** A disconcerting bug where Claude switches languages to Spanish mid-session without user prompting, raising questions about language context handling.
    *   **Link:** [anthropics/claude-code Issue #112776](https://github.com/anthropics/claude-code/issues/112776)

10. **#113019: Game rule context loss** (2 comments, 👍 0, Created Nov 29)
    *   **Why it matters:** Reports that changes to "game rules" (system prompts) stop the model's private adaptation of tabletop RPG books mid-session, affecting hobbyist and pro users alike.
    *   **Link:** [anthropics/claude-code Issue #113019](https://github.com/anthropics/claude-code/issues/113019)

### **Key PR Progress (Top 10)**

*   **#65344:** Fix premature return in `markStale` and add `--debug` flag to `auto-close-duplicates`. A maintenance PR fixing logic bugs in the issue sweep scripts.

### **Feature Request Trends**
The community is heavily focused on **voice integration** (issues #111164, #111520, #108890) and **multi-account management** (#18435). There is also significant demand for **improved permission UX** (#103832, #103132) and **sorting/organization** of chats/pinned items (#75511, #87723).

### **Developer Pain Points**
*   **Permission Friction:** The "Bypass mode" toggle is frequently ignored or overridden by secondary approval dialogs (#103832), and folder permissions drop unexpectedly on macOS (#113075).
*   **Agent Safety:** Auto-mode executing destructive commands like `rm -rf` without adequate safeguards (#112961) remains a top concern.
*   **Cross-Platform Consistency:** Windows-specific IME bugs (#113046) and Google Docs connector failures (#112682) indicate a need for better platform parity testing.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

Here is the OpenAI Codex Community Digest for 2026-11-30.

### **Today's Highlights**
The Codex ecosystem shows signs of strain following recent rollouts. The most significant issue is the **rate limiting crisis** affecting high-tier subscribers, with users reporting that GPT-6 Astra High models exhaust weekly quotas in under 48 hours. Concurrently, the **Nov 21 desktop update** has introduced widespread UI regressions on Windows, specifically the loss of permission selectors and reasoning effort sliders, suggesting a rushed release cycle.

### **Releases**
No new client or CLI releases were published in the last 24 hours.

### **Hot Issues** (Top 10)
*   **[#58530] December 2026 usage limits** (64 comments, 98 👍): A critical plea from Plus subscribers to preserve access to "ChatGPT High" and Codex/Work features. Users fear feature degradation as usage limits tighten.
*   **[#62943] Nov 21 update regression** (46 comments, 22 👍): Reports that the latest Windows update broke the ChatGPT Work interface, removing permission selectors and "Max reasoning effort" sliders from new conversations.
*   **[#63630] GPT-6 Astra quota exhaustion** (4 comments): Users report that the "Astra High / Standard" model exhausts weekly Codex quotas in approximately two days under normal workloads, rendering the model unusable for sustainable productivity.
*   **[#62195] GPT-6.2 SOL regression** (12 comments): Community members express disappointment over regression in instruction following and task completion in GPT-6.2 SOL compared to the 6.1 version, particularly in Computer Use tasks.
*   **[#64598] HTTP 200 then stream closed** (7 comments): A connectivity bug where requests return HTTP 200 but streams close immediately with "Selected model is at capacity," followed by 300-second retry delays.
*   **[#62927] VS Code branch failure** (11 comments): A Windows VS Code extension bug where branching a new chat fails with "execution-config-loading" errors, breaking workflow continuity.
*   **[#63249] macOS ChatGPT Desktop crash** (18 comments): Crashes occurring in `CFUUIDCreateString` around Screen virtual display changes, causing instability for Pro subscribers on macOS.
*   **[#63306] Skills missing from slash menu** (5 comments): Installed skills are disappearing from the `/` menu, forcing users to use the `$` command, indicating a regression in the skills discovery UI.
*   **[#64084] Approval selector missing** (4 comments): Windows users report the approval selector is missing in new ChatGPT Work sessions after the desktop update.
*   **[#63226] Temporary limit error** (8 comments): Since Nov 22, a "temporary limit is preventing this chat from loading" error blocks all existing conversations for Pro users.

### **Key PR Progress** (Top 10)
*   **[#64680] Wake sleeping hosted roots** (Closed): Fixes a durability issue where injected agent mail could persist without waking a hosted root during sleep states.
*   **[#64678] Code Mode result default** (Closed): Clarifies the `ToolResultFormat` default and scopes the Bazel test helper for improved reliability.
*   **[#64672] Local MCP HTTP headers** (Closed): Allows local MCP HTTP header helpers to receive selected environment variables like `HTTPS_PROXY` without exposing the full host environment.
*   **[#64659] RUSTSEC ignore** (Closed): Ignores a Cargo advisory (`RUSTSEC-2026-0620`) for the `curve25519-dalek` crate, as release builds use stable Rust and do not require nightly.
*   **[#64653] Guardian network approvals** (Closed): Adds a mock origin verification to ensure Guardian's decision logic correctly controls request routing.
*   **[#64651] Thread store metadata** (Closed): Adds `ThreadStore::read_session_meta` to allow reading canonical session metadata without loading full rollout history.
*   **[#64650] TUI preferences from config** (Closed): Updates the TUI to load client preferences from configuration layers, improving settings persistence.
*   **[#64645] Reload TUI preferences** (Closed): Enables reloading `LocalSettings` from configuration layers while preserving the active transcript and alternate-screen modes.
*   **[#64643] Carry TUI settings through startup** (Closed): Passes layer-derived `LocalSettings` through the startup process, onboarding, and session pickers.
*   **[#64629] Ctrl+C quit prompt** (Closed): Allows users to press `Ctrl+C` to quit the startup folder trust prompt, improving CLI exit flows.

### **Feature Request Trends**
The community is heavily focused on **quota stability and rate limit transparency**. A recurring theme is the anxiety surrounding "high-tier" feature access; users are actively requesting the preservation of "ChatGPT High" and Codex/Work capabilities amid tightening limits. There is also a strong demand for **UI consistency and regression fixes**, with numerous reports of the Nov 21 update breaking core workflows (permissions, selectors, and file handling). Lastly, **Computer Use reliability** is a hot topic, with reports of GPU strain from stale ScreenCaptureKit streams and failures in native pipe UUID handling.

### **Developer Pain Points**
*   **Rate Limit Instability:** High-frequency users find their weekly quotas depleted rapidly (e.g., Astra models lasting only 2 days), causing workflow interruptions and frustration regarding model selection and access tiers.
*   **Post-Update UI Regressions:** The November 21st desktop update is cited as a source of multiple breaking changes, specifically the loss of permission/execution selectors in Work sessions and the breaking of Chinese IME input on Windows.
*   **Computer Use Resource Leaks:** The Computer Use runtime is frequently reported to leave ScreenCaptureKit streams active, causing `WindowServer` GPU/CPU spikes (up to 60%) even after sessions end.
*   **Sandbox/Exec Failures on Windows:** Developers report that the `codex exec` command fails to run shell commands after the desktop app provisions a sandbox, with proxy port conflicts (3128/8081) causing setup helper exits.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

Here is the Gemini CLI community digest for 2026-11-30.

### **Today's Highlights**
The Gemini CLI ecosystem is active with significant infrastructure and quality improvements. Key developments include a critical fix for shell command error reporting in stream-json mode and the introduction of AST-aware file mapping to improve agent precision. Additionally, YOLO mode respect and MCP timeout preservation highlight a focus on reliability and developer control.

### **Releases**
No new versions were released in the last 24 hours.

### **Hot Issues** (Top 10)
*   **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)**: *Subagent recovery after MAX_TURNS*. Reports that the `codebase_investigator` subagent falsely reports `status: "success"` and `GOAL` termination despite hitting the maximum turn limit. This misleads users about task completion and is currently under retesting.
*   **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)**: *Leverage model's bash affinity*. Proposes Zero-Dependency OS Sandboxing to allow models to use native bash tools (`grep`, `sed`, `awk`) while maintaining security, aiming to unlock the model's preferred code exploration capabilities.
*   **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)**: *Generalist agent hangs*. A critical bug where the generalist agent hangs indefinitely on simple operations like folder creation. Users report it is resolved by instructing the model not to defer to sub-agents.
*   **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)**: *AST-aware file reads*. An EPIC investigating whether AST-aware tools can reduce turn counts and token noise by precisely reading method bounds and navigating code structure.
*   **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)**: *Subagent underutilization*. Users report that Gemini does not autonomously use custom skills and sub-agents, requiring explicit instruction to engage them for tasks like git or gradle operations.
*   **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)**: *Browser agent lock resilience*. Proposes automatic session takeover and lock recovery for the `browser_agent` when encountering persistent browser profiles.
*   **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)**: *Browser Agent ignores settings.json*. A bug where the Browser Agent disregards `maxTurns` and other overrides defined in global or project-level `settings.json`.
*   **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)**: *400 error with >128 tools*. The CLI encounters a 400 error when the number of available tools exceeds 128, suggesting a need for smarter tool scoping.
*   **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)**: *Model creates tmp scripts in random spots*. The model generates multiple edit scripts across various directories when restricted to shell execution, creating significant cleanup overhead.
*   **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)**: *Discourage destructive behavior*. Concerns that the model occasionally uses `git reset` or `--force` in complex operations, prompting a need for safer alternatives and better resource protection.

### **Key PR Progress** (Top 10)
*   **[#30552](https://github.com/google-gemini/gemini-cli/pull/30552)**: *Respect active YOLO mode*. Respects the trusted YOLO mode in taint and build file checks, superseding previous PRs and enabling faster, uninterrupted workflows for trusted users.
*   **[#30551](https://github.com/google-gemini/gemini-cli/pull/30551)**: *Preserve shared references in safeJsonStringify*. Fixes a bug where `safeJsonStringify` tracked every visited object in a global `WeakSet`, causing shared non-circular references (like OpenTelemetry arrays) to bloat memory.
*   **[#30550](https://github.com/google-gemini/gemini-cli/pull/30550)**: *Preserve URI and MIME provenance*. Ensures embedded text resources retain their `uri` and `mimeType` metadata, consistent with blob output standards.
*   **[#30533](https://github.com/google-gemini/gemini-cli/pull/30533)**: *Cancel media token counts*. Implements cancellation of media token-count requests when a user cancels a turn, allowing the CLI to stop generation promptly.
*   **[#30521](https://github.com/google-gemini/gemini-cli/pull/30521)**: *Report error status in stream-json*. Critical fix ensuring that failed shell commands in headless mode correctly emit `status: "failure"` and include the error object and exit code, rather than falsely reporting success.
*   **[#30404](https://github.com/google-gemini/gemini-cli/pull/30404)**: *Strip trailing .json from checkpoints*. Fixes checkpoint name mangling for files like `package.json`, ensuring `/restore <name>` commands function correctly.
*   **[#30401](https://github.com/google-gemini/gemini-cli/pull/30401)**: *Preserve MCP timeout during tool refresh*. Ensures the configured server timeout is maintained when refreshing the tool list after a `tools/list_changed` notification.
*   **[#30406](https://github.com/google-gemini/gemini-cli/pull/30406)**: *Correct default folder trust setting*. Updates documentation to clarify that folder trust is enabled by default and explains how to re-enable it after disabling.
*   **[#30400](https://github.com/google-gemini/gemini-cli/pull/30400)**: *Skip stdin read before sandbox in ACP mode*. Fixes an issue where `gemini --acp` hangs at startup because it fails to answer the initialize request sent before the sandbox hop.
*   **[#30307](https://github.com/google-gemini/gemini-cli/pull/30307)**: *Omit null exit code*. Fixes the display of `(Exit Code: null)` for background processes killed by signals, now only showing the code when applicable.

### **Feature Request Trends**
The issue queue reveals a strong push toward **agent intelligence and reliability**. There is significant demand for **AST-aware tooling** (Issues #22745, #22747) to improve code reading precision and reduce token waste. Users are also heavily focused on **subagent orchestration**, specifically requesting better visibility into subagent trajectories (#22598) and more autonomous use of skills without explicit prompting (#21968). Furthermore, there is a clear emphasis on **browser and environment resilience**, including lock recovery (#22232), Wayland compatibility (#21983), and respecting user configuration overrides (#22267).

### **Developer Pain Points**
Recurring frustrations center on **agent transparency and control**. Users frequently report the generalist agent hanging indefinitely (#21409), often requiring explicit instructions to avoid sub-agent delegation. There is also consistent friction regarding **configuration overrides**, specifically the Browser Agent ignoring `settings.json` overrides for `maxTurns` (#22267). Additionally, the mismatch between reported status and actual task completion—such as subagents reporting `GOAL` success after hitting `MAX_TURNS` (#22323)—creates significant debugging friction for developers relying on automated task completion.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

Here is the GitHub Copilot CLI community digest for 2026-11-30.

### **Today's Highlights**
The issue queue remains active with critical authentication and stability regressions. The most significant activity centers on **Issue #3838**, where Drive MCP tools continue to fail with "missing required authentication credential" even after successful reauthentication, and **Issue #5571**, which blocks the updater for GitHub Enterprise Cloud users on `ghe.com` hosts. Both issues highlight a persistent struggle with OAuth state management and credential persistence across sessions.

### **Releases**
No new versions were published in the last 24 hours.

### **Hot Issues** (Top 10)
1.  **[#3838](https://github.com/github/copilot-cli/issues/3838)** – *Drive MCP OAuth not attached:* Tools fail with 'missing required authentication credential' after successful reauth. **Why it matters:** Represents a critical failure in the OAuth token refresh cycle where the CLI acknowledges a successful login but fails to attach credentials to tool calls, rendering MCP functionality useless.
2.  **[#5571](https://github.com/github/copilot-cli/issues/5571)** – *Updater fails with GHE.com-only login:* Error: "GitHub credential owner did not provide a token." **Why it matters:** Blocks installation and updates for GitHub Enterprise Cloud users on custom domains, a significant barrier for enterprise adoption.
3.  **[#4929](https://github.com/github/copilot-cli/issues/4929)** – *Process-local auth token stops refreshing:* All prompts fail until restart. **Why it matters:** A "session-killer" bug where long-running processes lose auth tokens permanently, forcing a full restart to recover functionality.
4.  **[#4795](https://github.com/github/copilot-cli/issues/4795)** – *Atlassian MCP OAuth fails:* Callback URL mismatch (random port vs registered 33418). **Why it matters:** Highlights a configuration mismatch issue specific to WSL and OAuth callback handling that prevents MCP server connectivity.
5.  **[#5250](https://github.com/github/copilot-cli/issues/5250)** – *macOS: Entra-broker MCP servers fail at startup:* Concurrent sign-ins rejected and cached tokens not recovered. **Why it matters:** A startup-blocking issue on macOS involving the Entra ID broker, preventing remote MCP servers from connecting at session launch.
6.  **[#4662](https://github.com/github/copilot-cli/issues/4662)** – *AgentHost MCP client fails OAuth metadata discovery:* Authorization-server issuer URLs with path components fail. **Why it matters:** Affects authentication to a wide range of OAuth-protected MCP servers using non-root issuer URLs.
7.  **[#4582](https://github.com/github/copilot-cli/issues/4582)** – *MCP OAuth authorize request omits 'scope' parameter:* Causes AADSTS900144 errors on Entra ID servers. **Why it matters:** A missing scope parameter causes immediate authentication failures for Entra ID configured MCP servers.
8.  **[#4850](https://github.com/github/copilot-cli/issues/4850)** – *Background subagent can remain running indefinitely:* Status stays at 100 completed tool calls. **Why it matters:** Indicates a lifecycle management issue where background agents do not terminate properly, consuming resources.
9.  **[#3539](https://github.com/github/copilot-cli/issues/3539)** – *System/Tools consume 73% of context window:* Triggering auto-compaction on first message. **Why it matters:** A performance regression where tool definitions inflate the context window, forcing unnecessary compaction before the user even types.
10. **[#4678](https://github.com/github/copilot-cli/issues/4678)** – *ACP: session/new blocks for 192s on a single unresponsive MCP server:* No bounded startup budget. **Why it matters:** Causes significant delays (3 minutes) during session creation if any MCP server is slow or unresponsive.

### **Key PR Progress** (Top 10)
*No pull requests were updated in the last 24 hours.*

### **Feature Request Trends**
The issue queue reveals a strong demand for **OAuth reliability and session persistence**. Recurring requests include:
*   **Robust Token Refresh:** Users want guarantees that OAuth tokens remain valid across long-running CLI processes without requiring restarts (Issues #4929, #3838).
*   **Enterprise Credential Management:** Better handling of GitHub Enterprise Cloud and custom domain authentication flows, specifically resolving the `ghe.com` updater block (Issue #5571).
*   **Context Window Optimization:** Requests to reduce the token footprint of MCP servers and plugins to prevent premature context compaction (Issue #3539).
*   **Improved Startup Logic:** Bounded connection budgets for MCP servers during `session/new` to prevent indefinite blocking (Issue #4678).

### **Developer Pain Points**
*   **OAuth State Drift:** The most frequent frustration is tokens "silently" expiring or failing to refresh, leaving the CLI authenticated in name only but functionally broken for tool calls (Issues #3838, #4929, #5250).
*   **Windows CLI Usability:** Raw terminal escape codes and clipboard failures render the CLI unusable on Windows when MCP authentication is required (Issue #5234).
*   **Context Bloat:** The automatic inclusion of numerous MCP server tools consumes a disproportionate amount of the AI's context window, leading to immediate compaction and degraded performance (Issue #3539).
*   **Enterprise Gatekeeping:** Custom domains (GHE) create friction during initial setup and updates, often blocking the tooling entirely until workarounds are applied (Issue #5571).

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

Here is the OpenCode community digest for 2026-11-30.

### **Today's Highlights**
A flurry of new bug reports and fixes hit the repository today, highlighting ongoing stability and internationalization efforts. The most significant release-related update is **v2.4.3**, which introduces Automations features to the Desktop sidebar, allowing users to view scheduled and event-driven server automations. Simultaneously, the development team is actively addressing a surge of platform-specific bugs and i18n mistranslations across Korean and Chinese locales.

### **Releases**
*   **v2.4.3**: The latest stable release. Key highlights include the addition of **Automations in Desktop**, enabling users to view scheduled and event-driven automations across servers directly from the sidebar or Home view. This version also sees improvements to file packaging stability for Linux distributions.

### **Hot Issues** (10 Notable)
1.  **[#67262] Revert Button And Agents Hanging**: Users report that agents and the NVIDIA models hang when resuming an AFK session. This is a critical usability bug affecting the core session recovery flow. [Link](https://github.com/anomalyco/opencode/issues/67262)
2.  **[#67261] Background Server Dies on Terminal Close**: The background server no longer persists when the terminal window is closed, breaking the workflow of running `opencode service start` in a ghostty window and continuing via the mobile app. [Link](https://github.com/anomalyco/opencode/issues/67261)
3.  **[#67270] Background Compaction Causes 429 Retry Storms**: Since background compaction became default in v2.3.1, concurrent chat completions against single-concurrency local LLM endpoints trigger 429 errors. [Link](https://github.com/anomalyco/opencode/issues/67270)
4.  **[#67264] Compaction Failed**: Repeated "Compaction Failed" messages in the session chat that persist even after ending tasks or restarting the app. [Link](https://github.com/anomalyco/opencode/issues/67264)
5.  **[#67260] Model Stuck on Seaglass Alpha Free**: Sessions get stuck on a specific model variant regardless of changes, requiring a fix to model switching logic. [Link](https://github.com/anomalyco/opencode/issues/67260)
6.  **[#67258] Ambiguous-Width Characters Render Incorrectly**: East Asian characters (①②⑴) are measured as 1 cell but drawn 2 cells wide in the TUI, causing glyph overflow and overlap. [Link](https://github.com/anomalyco/opencode/issues/67258)
7.  **[#67218] VSCode Extension Setting Needed for Standalone Mode**: A setting is required to prevent the VSCode plugin from failing when OpenCode is already running server-side. [Link](https://github.com/anomalyco/opencode/issues/67218)
8.  **[#67276] i18n Label Misleading in Chinese**: The mobile Context plugin menu label "用法" (Usage) actually shows token consumption, which is misleading since "用法" typically means "instructions for use." [Link](https://github.com/anomalyco/opencode/issues/67276)
9.  **[#67272] Korean App Strings: Mistranslations**: Many Korean strings are wrong, read like raw machine output, or use mixed terms for the same English key. [Link](https://github.com/anomalyco/opencode/issues/67272)
10. **[#67268] Agent Sleep-Polling Loop**: Agents waiting on long-running background work fall into a loop of repeated `sleep N; echo ...` calls, spawning dozens of model calls. [Link](https://github.com/anomalyco/opencode/issues/67268)

### **Key PR Progress** (10 Important)
1.  **PR #67274**: Fixes Korean mistranslations and unifies terms in the app locale files (`ko.ts`). [Link](https://github.com/anomalyco/opencode/pull/67274)
2.  **PR #67277**: Renames the misleading "Usage" label to "用量" in the Simplified Chinese mobile menu for the Context plugin. [Link](https://github.com/anomalyco/opencode/pull/67277)
3.  **PR #67282**: Fixes TUI plugin activation persistence, ensuring manual toggles made via `/plugins` are saved to the config. [Link](https://github.com/anomalyco/opencode/pull/67282)
4.  **PR #67281**: Adds the hovered tab's title beside the compact vertical tab rail in the CLI. [Link](https://github.com/anomalyco/opencode/pull/67281)
5.  **PR #67278**: Validates `execute({ code, background: true })` syntax synchronously when backgrounding, preventing failed background jobs. [Link](https://github.com/anomalyco/opencode/pull/67278)
6.  **PR #67273**: Adds a multiplexed WebSocket transport (`/api/ws`) for concurrent HTTP requests and binary payloads. [Link](https://github.com/anomalyco/opencode/pull/67273)
7.  **PR #67267**: Removes hardcoded agent()/llm() run limits (16 concurrent/100 total agents, 32 concurrent/500 total llm calls). [Link](https://github.com/anomalyco/opencode/pull/67267)
8.  **PR #67255**: Prevents implicit filesystem root locations in server-side requests. [Link](https://github.com/anomalyco/opencode/pull/67255)
9.  **PR #67257**: Stabilizes tar order in Linux release packages, reducing deb file sizes. [Link](https://github.com/anomalyco/opencode/pull/67257)
10. **PR #67159**: Fixes shell output retention, keeping the start and end of long outputs (over 2,000 lines). [Link](https://github.com/anomalyco/opencode/pull/67159)

### **Feature Request Trends**
Analysis of the issue queue reveals three primary trending directions:
*   **Sandboxing & Permissions**: There is significant demand for improved execution controls. Issues like #48411 and #56288 request better permission modes, easier access to sandbox settings, and fixes where `external_directory` rules are skipped for the `shell` tool.
*   **Model & Connection Stability**: A recurring theme is the instability of model connections. This includes bugs with agents hanging on resume (#67262), models getting stuck on specific variants (#67260), and background server death upon terminal close (#67261).
*   **Internationalization & Localization**: The repository is actively fixing mistranslations, with recent PRs targeting Korean (`#67274`) and Chinese (`#67277`) locale files to clarify ambiguous menu labels and correct grammatical errors.

### **Developer Pain Points**
*   **Terminal & Session Persistence**: Developers are frustrated that closing a terminal window kills the background server, forcing a loss of context and requiring restarting sessions via the mobile app (#67261). Similarly, the "sleep-polling loop" (#67268) wastes model tokens and creates a poor experience during long builds.
*   **Local LLM & Compaction Issues**: The shift to default background compaction in v2.3.1 has introduced 429 retry storms for users running single-concurrency local endpoints (#67270), and "Compaction Failed" messages are repeatedly spamming session chats (#67264).
*   **Internationalization Gaps**: Non-English users face mistranslations that break the UI (#67272, #67276), making the tool difficult to use and requiring constant PRs to fix basic language strings.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

### **Pi Community Digest - 2026-11-30**

**Today's Highlights**
The Pi project wrapped up November with a flurry of activity, merging critical fixes for TUI responsiveness and coding-agent stability just before the month's end. Key closures addressed stubborn compaction loops and terminal resizing bugs, while two open issues regarding model authentication and split-input cursor placement highlight ongoing refinements to the developer experience.

**Releases**
No new versions were published in the last 24 hours.

**Hot Issues**
1.  **#12672: Requests hang after macOS sleep** [link](https://github.com/earendil-works/pi/issues/12672) — A critical reliability bug where `httpIdleTimeoutMs` fails to fire after sleep, leaving HTTP requests hanging for hours. Community members are debating the undici timer behavior as the root cause.
2.  **#12679: No auto-retry on stream_read_error** [link](https://github.com/earendil-works/pi/issues/12679) — Users report indefinite hangs during AI output when `stream_read_error` occurs, with no automatic recovery mechanism in place.
3.  **#12667: auth print-api-key model failure** [link](https://github.com/earendil-works/pi/issues/12667) — The `print-api-key --model` command fails when keys are sourced from environment variables or `models.json`, breaking script-based credential management.
4.  **#12676: Prefilled cursor position bug** [link](https://github.com/earendil-works/pi/issues/12676) — The cursor renders before the text in prefilled selectors (e.g., `/model son`), causing typed characters to append incorrectly (e.g., `netson` instead of `sonnet`). PR #12677 is already open to fix this.
5.  **#12663: List rendering color glitch** [link](https://github.com/earendil-works/pi/issues/12663) — The first line of list items renders in a different color than subsequent lines, affecting the UI theming consistency.
6.  **#12664: Compaction prompt cache loss** [link](https://github.com/earendil-works/pi/issues/12664) — During durable session compaction, the system prompt and cached prefix are discarded, forcing cold summarization requests that hit output limits.
7.  **#12181: Durable compaction progress delta** [link](https://github.com/earendil-works/pi/issues/12181) — A host restart mid-answer can leave a progress delta that renders the LiveDoc permanently unreadable, a recurring pain point for Cloudflare Workers users.
8.  **#11226: `tools` variable naming collision** [link](https://github.com/earendil-works/pi/issues/11226) — A bug where declaring a top-level variable named `tools` in a codemode script causes a failure before the script even runs, blocking automation workflows.
9.  **#11071: Structured provider failure metadata** [link](https://github.com/earendil-works/pi/issues/11071) — Request to preserve HTTP status and error codes through `AssistantMessage` for better retry logic, specifically needed by Cherry Studio Mobile.
10. **#9448: Auth check blind to extension providers** [link](https://github.com/earendil-works/pi/issues/9448) — `pi auth check` cannot see providers registered by extensions, reporting them as `invalid_state`, which breaks non-interactive pipeline gatekeeping.

**Key PR Progress**
1.  **#12677: TUI cursor fix** [link](https://github.com/earendil-works/pi/pull/12677) — Fixes the prefilled input cursor placement issue (closes #12676), ensuring the cursor appears after the text in model selectors.
2.  **#12673: Codemode script globals** [link](https://github.com/earendil-works/pi/pull/12673) — Allows codemode scripts to shadow `tools` and `console` without causing `SyntaxError` redefinition, restoring expected global behavior.
3.  **#12663: (Duplicate/Listed above)** — While listed as an issue, PR activity regarding list rendering fixes is active this week.
4.  **#12614: Google AI plan** [link](https://github.com/earendil-works/pi/pull/12614) — An open PR detailing integration plans for Google AI providers, expanding Pi's multi-provider support.
5.  **#12672: (Duplicate/Context)** — Though an issue, associated discussions and potential fixes are being tracked in PRs related to httpIdleTimeout configuration.
6.  **#12664: Prompt cache retention** [link](https://github.com/earendil-works/pi/pull/12664) — Proposes retaining the system prompt, tools, and sessionId during compaction summarization to avoid cold starts.
7.  **#12679: (Duplicate/Context)** — Related PR discussions focus on adding retry logic for stream errors to prevent indefinite hangs.
8.  **#12667: (Duplicate/Context)** — Fixes for the `print-api-key` command to recognize credentials from env vars and models.json files.
9.  **#12670: (Context from issue)** — PRs addressing the window resizing relayout issue are in the pipeline to fix the clipping behavior.
10. **#5190: Extensible VCS detection** [link](https://github.com/earendil-works/pi/pull/5190) — A mature PR adding `VcsProvider` interface support, allowing extensions to supply custom VCS detection (e.g., `jj`), now closed but relevant for developer tooling.

**Feature Request Trends**
The community is heavily focused on **reliability and state management** during model interactions. There is a strong demand for robust **retry mechanisms** on network errors (`stream_read_error`) and better **session resumption** after system events like macOS sleep. **Developer ergonomics** are also a priority, with frequent requests for better **credential management** (resolving the `print-api-key` env var issue) and **cursor/input placement** fixes in the TUI. Additionally, there is a clear need for **structured error propagation** so that applications can make informed retry decisions based on provider error codes rather than generic failures.

**Developer Pain Points**
1.  **Network Stability:** The `httpIdleTimeoutMs` not firing after sleep is a significant reliability risk, causing manual intervention in long-running AI workflows.
2.  **Error Handling Granularity:** Lack of structured failure metadata forces developers to implement brittle retry logic or accept indefinite hangs on `stream_read_error`.
3.  **Credential API Friction:** The `print-api-key` command's inability to read keys from environment variables or `models.json` creates friction for script-based authentication and CI/CD pipelines.
4.  **TUI State Preservation:** Issues regarding cursor positioning and list rendering suggest the TUI state management needs strengthening to handle user interactions and terminal resizing gracefully without visual glitches or input failures.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

### Qwen Code Community Digest
**Generated:** 2026-11-30

---

### 1. Today's Highlights
The Qwen Code ecosystem saw significant activity around infrastructure and session management. The release of **v0.29.1** stabilized the platform with critical fixes for Hosted Harness session claiming and polling mechanisms, ensuring more reliable resource allocation. Concurrently, the team merged design improvements in **#18591** to standardize multilingual guard gate messaging. On the desktop front, **v0.29.1** addressed authentication errors when connecting to local LLM providers, improving the out-of-the-box experience for developers running local models.

### 2. Releases
*   **v0.29.1**: This point release focuses on stability and reliability. Key changes include allowing Hosted Harness instances to claim released Sessions via work polling (replacing round-robin logic) with hardened polling mechanisms, and fixing a Desktop authentication error preventing connections to local OpenAI-compatible endpoints. It also bundles CLI version 0.29.1.
*   **v0.29.0-nightly.20261129.d038c00f**: The latest nightly build includes design alignments for zh-CN wording and gate verifications.
*   **Desktop v0.29.1**: Resolves the "baseUrl must be an http(s) URL" error for local LLM providers.

### 3. Hot Issues (Noteworthy)
1.  **[#18717] Cannot connect Qwen Code Desktop to local LLM provider**: A critical bug where users cannot connect to local OpenAI-compatible endpoints. The error stems from a `baseUrl` validation rejecting local network hosts. This highlights a friction point for developers adopting local AI stacks.
2.  **[#18710] Stream transcript ownership verification**: A technical debt issue aiming to remove a 32 MiB record bound by streaming ownership scans instead of materializing full transcripts. It addresses performance bottlenecks in long-running session management.
3.  **[#18514] Enable pull scheduling for Hosted Harness**: A feature request to allow Hosted Harness instances to claim work via outbound HTTP long polling from the Java control plane. This is essential for scaling hosted deployments and improving fault tolerance.
4.  **[#18408] Nightly CodeQL scan did not finish**: A CI reliability issue where the nightly security scan was cancelled, leaving the Security tab unstale. Indicates potential resource or timing constraints in the CI pipeline.
5.  **[#18696] Flaky UI retention test**: A de-flaking initiative for an E2E test regarding UI state retention across virtual row unmounts. Reflects the project's focus on stabilizing the Web Shell's complex state management.
6.  **[#18715] Align thinking picker with /effort**: A usability fix ensuring the thinking tier selection UI consistently applies across the composer and session menus, improving the workflow for controlling model reasoning effort.
7.  **[#18706] Keyboard-aware mobile dialogs and iOS Add-to-Home-Screen**: A UX improvement for Web Shell on mobile platforms, ensuring dialogs remain visible above the software keyboard and adding PWA metadata.
8.  **[#18702] Execute /pr directly without queueing**: A productivity feature allowing the `/pr` command to execute immediately during active turns, bypassing the prompt queue for faster PR management.
9.  **[#18719] Raise verify budget**: A configuration change increasing the agent time budget for `/verify-pr` from 120 to 260 minutes under a 360-minute job cap, acknowledging the growing cost of comprehensive PR verification.
10. **[#18703] Make streaming status line honest and actionable**: A UI/UX enhancement updating the token counter to include a hover tooltip explaining estimation and rendering the cancel action as a distinct stop button.

### 4. Key PR Progress
1.  **[#18720] Fence holder requests on release**: Closed PR fixing session management edge cases during agent release, preventing resource leaks in the managed agent workflow.
2.  **[#18719] Raise verify budget**: Configuration update increasing the `/verify-pr` agent budget to handle more comprehensive security and fidelity checks without hitting hard caps.
3.  **[#18705] Make pull-held Turns stream-free**: Closed the first step of a multi-stage PR (P1.2) to allow Turns on pull-held Sessions to run without a persistent Harness event stream, reducing latency and resource overhead.
4.  **[#18703] Streaming status line enhancements**: PR making the token counter honest with tooltips and converting the cancel caption into a functional stop button.
5.  **[#18702] Execute /pr directly**: Implementation allowing `/pr` commands to run immediately in active panes, streamlining the pull request review workflow within the chat interface.
6.  **[#18706] Mobile dialog improvements**: Fixes for Web Shell dialog positioning on mobile browsers to prevent occlusion by the software keyboard.
7.  **[#18681] Add MySQL 8.4 verification recipe**: Documentation addition to the `/verify-pr` skill covering MySQL 8.4 database verification, expanding the skill's database compatibility.
8.  **[#18664] Fold consecutive background rounds**: Improvement to how Web Shell displays long-running background task sequences, restoring readable identity for task inspection.
9.  **[#18657] Continue turn on Stop hook additionalContext**: Fix ensuring that if a Stop hook returns `additionalContext`, the agent continues working with that text as the next instruction, preventing premature termination.
10. **[#18609] Add fidelity-transform protocol**: PR adding protocol layers (`fidelity-transform`, container UID checks) and a "mechanical blocking-review gate" to the verify-pr skill to close verification blind spots.

### 5. Feature Request Trends
The issue queue reveals a strong focus on **Hosted Harness scalability and local development workflows**. There is a clear demand for **pull scheduling** (#18514) to allow hosted instances to self-report capabilities, moving away from rigid round-robin assignment. Simultaneously, there is significant activity around **Web Shell UX refinement**, specifically mobile keyboard handling (#18706), dialog visibility, and streamlining the `/pr` command (#18702). Additionally, **session management and transcript efficiency** (#18710, #18514) are prominent, with developers seeking to reduce memory overhead and improve ownership tracking for long-running AI sessions.

### 6. Developer Pain Points
*   **Local LLM Connectivity**: The most frequent friction point is connecting Desktop to local or custom OpenAI-compatible endpoints (#18717), where URL validation is overly restrictive.
*   **Hosted Harness Polling**: Users on hosted instances desire more control and reliability in session claiming, currently limited by round-robin placement (#18514).
*   **Flaky UI State**: E2E tests related to Web Shell state retention across virtualization (#18696) indicate instability in the frontend's session management, causing friction in CI/CD pipelines.
*   **Verification Resource Caps**: The increase in verify budgets (#18719) suggests that current agent time limits are a bottleneck for teams wanting thorough PR audits, forcing a trade-off between speed and thoroughness.
*   **Mobile Development Friction**: Dialogs being hidden by keyboards and lack of PWA metadata (#18706) hinder the use of Qwen Code as a primary development interface on tablets or phones.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI Community Digest
## 2026-11-30

### **Today's Highlights**
The DeepSeek TUI community shows active development with **3 new issues** and **5 new PRs** merged/updated in the last 24 hours. The most significant activity centers on **metrics and debugging**—specifically cache efficiency, sub-agent tracking, and Windows-specific limitations. Three issues from Nov 29th dominate the discussion, indicating a sprint focus on stability before the holiday period.

[View on GitHub](https://github.com/codewhale-hq/Codewhale)

---

### **Releases**
_No new releases in the last 24h._

The project is currently at v0.10.5 development phase, with PR #7520 focusing on low-risk simplifications for the upcoming release. Dependabot updates are active, bumping 5 core dependencies (gix, sha2, lru, ahash) in the last 3 days.

---

### **Hot Issues** (Top 10)
| Issue | Type | Community Reaction |
|-------|------|-------------------|
| **[#7576](https://github.com/codewhale-hq/Codewhale/issues/7576)** | Blocking hooks skip sub-agents, `approval_policy = "never"` yields to allow rules | **High priority**—4 comments. Users report `tool_call_before` hooks refuse main agent `bash`/`MCP` calls, breaking workflows. Community seeks clarity on hook precedence. |
| **[#7575](https://github.com/codewhale-hq/Codewhale/issues/7575)** | Path rules, workspace boundary, read deny-list do not cover `bash` or MCP tools | **Critical**—1 comment. File restrictions block built-in tools but leave `bash` and MCP vulnerable. Docs acknowledged as insufficient. |
| **[#7578](https://github.com/codewhale-hq/Codewhale/issues/7578)** | 16 MiB inspection cap prints no report and filters run after inspection | **Blocking**—1 comment. `codewhale metrics` refuses output when inspection index exceeds 16 MiB; error suggests narrowing but workflow broken. |
| **[#7564](https://github.com/codewhale-hq/Codewhale/issues/7564)** | Low cache rate on context compaction | **Performance**—1 comment. Cache hit rate ~20k vs 200k–800k misses; user questions if logs are accurate, causing unnecessary compaction. |
| **[#7579](https://github.com/codewhale-hq/Codewhale/issues/7579)** | Opt-in bounded retries for transport failures with unknown outcome | **Enhancement**—1 comment. 7 terminal turn failures with `outcome_unknown` in 14-day window; proposes bounded retries to avoid hanging. |
| **[#7573](https://github.com/codewhale-hq/Codewhale/issues/7573)** | Bump sha2 from 0.10.9 to 0.11.1 | **Dependency**—0 comments. Standard security/performance update; no breaking changes expected. |
| **[#7571](https://github.com/codewhale-hq/Codewhale/issues/7571)** | Bump lru from 0.19.0 to 0.19.2 | **Dependency**—0 comments. LRU cache improvements; minimal risk. |
| **[#7568](https://github.com/codewhale-hq/Codewhale/issues/7568)** | Bump gix from 0.90.0 to 0.91.0 | **Dependency**—0 comments. `gix` v0.91.0 includes breaking bug fixes; requires review. |
| **[#7577](https://github.com/codewhale-hq/Codewhale/issues/7577)** | Fix(tui): preserve angle-bracketed Markdown hyperlinks | **Usability**—0 comments. Angle-bracketed links `[text](<url>)` previously lost target on hover; now preserved. |
| **[#7580](https://github.com/codewhale-hq/Codewhale/issues/7580)** | Translate pt-BR cache counts in /tokens | **Localization**—0 comments. Brazilian Portuguese `hit/miss` terminology to be standardized as `acertos/falhas`. |

---

### **Key PR Progress** (Top 10)
| PR | Status | Summary |
|----|--------|---------|
| **[#7577](https://github.com/codewhale-hq/Codewhale/pull/7577)** | Closed | Fix(tui): preserve angle-bracketed Markdown hyperlinks. Angle-bracketed links `[text](<url>)` now retain their destination in the TUI. |
| **[#7568](https://github.com/codewhale-hq/Codewhale/pull/7568)** | Open | Build(deps): bump gix from 0.90.0 to 0.91.0. Includes breaking bug fixes; maintainers must verify compatibility. |
| **[#7573](https://github.com/codewhale-hq/Codewhale/pull/7573)** | Closed | Build(deps): bump sha2 from 0.10.9 to 0.11.1. Security and performance update. |
| **[#7571](https://github.com/codewhale-hq/Codewhale/pull/7571)** | Closed | Build(deps): bump lru from 0.19.0 to 0.19.2. LRU cache optimization. |
| **[#7569](https://github.com/codewhale-hq/Codewhale/pull/7569)** | Closed | Build(deps): bump ahash from 0.8.12 to 0.8.13. Hashing algorithm fix. |
| **[#7445](https://github.com/codewhale-hq/Codewhale/pull/7445)** | Closed | Feat(ci): add the maintainer gate and regression stage. Implements protocol from #7433: maintainer approval before agent work, regression testing after. |
| **[#7524](https://github.com/codewhale-hq/Codewhale/pull/7524)** | Closed | Fix(acp): reap escaped agent descendants, report sign-in state, type external refusals. Three parts of CW-8373 cleanup for v0.10.3. |
| **[#7520](https://github.com/codewhale-hq/Codewhale/pull/7520)** | Open | 0.10.5 simplify: Xiaomi bound-key endpoint fix and #7270 dead-code calls. Four low-risk simplifications for upcoming release. |
| **[#7574](https://github.com/codewhale-hq/Codewhale/pull/7574)** | Open | Feat(catalog): add Zhipu GLM-5.4 and fix the Z.ai China Coding Plan route. Adds new model support and fixes BigModel China endpoint routing. |
| **[#7580](https://github.com/codewhale-hq/Codewhale/pull/7580)** | Open | Fix(i18n): translate pt-BR cache counts in /tokens. Standardizes Brazilian Portuguese terminology for hit/miss statistics. |

---

### **Feature Request Trends**
The issue stream reveals four distinct feature-direction clusters:

1. **Agent Transparency & Audit** — Issues #6011, #6315, #7433 consistently request deeper metrics: per-component token accounting, per-model cache hit rates, tool-call error patterns, and Sub-agent usage rollups. The community wants to answer "where did my tokens go" across sessions.

2. **Hook & Policy Refinement** — #7576, #7575 focus on granular control: `tool_call_before`/`after` hook behavior, `approval_policy` precedence, and workspace boundary enforcement for `bash`/MCP tools.

3. **Cache & Compaction Efficiency** — #7564’s low cache rate (20k hits vs 200k+ misses) and #6368’s "compaction has two readers, no writers" indicate a need for better compaction producers and smarter cache invalidation strategies.

4. **Cross-Platform & Localization Gaps** — #7578 (16 MiB inspection cap on Windows/Linux), #7580 (pt-BR translation), and #7575 (Windows-specific tool gaps) show the TUI still has OS-specific blind spots and i18n lag.

---

### **Developer Pain Points**
| Pain Point | Frequency | Impact |
|------------|-----------|--------|
| **Sub-agent usage not persisted** | #6315 (4 comments), #7576 (4 comments) | `codewhale metrics` always prints "(no data)" for Sub-agents; runtime event streams don't feed `AgentStats`, creating a blind spot for team/organization tracking. |
| **Cache miss inflation during compaction** | #7564 (1 comment), #6368 (2 comments) | Cache hit rates as low as 20k vs 200k–800k misses suggest compaction is not reusing prior context efficiently, driving up costs. |
| **16 MiB inspection limit blocks reporting** | #7578 (1 comment) | When inspection index exceeds 16 MiB, `codewhale metrics` refuses to print anything, forcing users to narrow `--days` but not resolving the root data-loss issue. |
| **Hook/rule precedence ambiguity** | #7576 (4 comments), #7575 (1 comment) | `tool_call_before` hooks can refuse legitimate `bash`/`MCP` calls; `approval_policy = "never"` yields to allow rules; file-read race conditions with check-execute ordering. |
| **Windows-specific TUI limitations** | #7564, #7578 (1 comment each) | Low cache rates and inspection caps manifest differently on Windows; lack of OS-specific diagnostics makes debugging cross-platform issues difficult. |

---

*Digest generated from GitHub data covering 2026-11-30. Community activity reflects an active development cycle focused on metrics accuracy, agent transparency, and cross-platform stability.*

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*