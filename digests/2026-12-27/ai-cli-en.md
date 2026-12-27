# AI CLI Tools Community Digest 2026-12-27

> Generated: 2026-12-27 05:20 UTC | Tools covered: 10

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

The AI CLI tool landscape in late December 2026 reflects a maturing ecosystem transitioning from rapid feature deployment to stability hardening and platform parity. While the holiday break typically slows development, activity levels vary significantly: some tools like Qwen Code and OpenAI Codex maintain intense iteration cycles focused on SDK stability and security, while others, such as Grok Build and Pi, show quieter periods. Across the board, communities are grappling with the "post-holiday stability wave," addressing critical bugs, storage leaks, and environment compatibility issues that surfaced after the new year. There is a universal shift toward solving "last-mile" problems—improving session management, observability, and cross-platform reliability—rather than chasing novel capabilities.

**2. Activity Comparison**

| Tool | Issues (Top 10) | PRs Merged | Release Status |
| :--- | :--- | :--- | :--- |
| **OpenAI Codex** | 10 | 10 (Alpha v0.181.0) | Active (Alpha iterations) |
| **Qwen Code** | 10 | 20+ (Core/Serve features) | Stable (v0.32.0) |
| **OpenCode** | 10 | 10 (Native client, bug fixes) | Preview (v0.1.0-preview.10) |
| **Gemini CLI** | 10 | 10 (Model routing, concurrency) | Stable (No new versions) |
| **Claude Code** | 10 | 0 | Stable (Critical bugs active) |
| **GitHub Copilot CLI** | 10 | 0 | Stable (Maintenance mode) |
| **DeepSeek TUI** | 10 | 10 (MCP, Fleet refactoring) | RC (v0.10.6) |
| **Kimi Code CLI** | 0 | 0 | Quiescent |
| **Pi** | 10 | 30+ (Roam client polish) | RC (v1.12.0) |
| **Grok Build** | 0 | 0 | Quiescent |

**3. Shared Feature Directions**

*   **Subagent Transparency & Safety:** A cross-tool demand for visibility and control over sub-agent actions. OpenAI Codex and OpenCode both request "SkyNet Transparency" or activity logs to track leader-to-subagent communication. Claude Code and Gemini CLI focus on safety guard friction, seeking opt-outs for MCP orders and preventing destructive `git reset` commands.
*   **Session & State Management:** Persistent session resumption and observability are prevalent. Claude Code requests a `/restart` command and JSON session listing; OpenCode merges PRs for code-mode state preservation; Pi works on `preserve_session` RPC commands; Qwen Code introduces "session result shelf" features for transcript comparison.
*   **Cross-Platform & Environment Hardening:** Fixing environment-specific breakages is a unifying theme. Gemini CLI and OpenCode address Korean IME and Windows "ghost project" bugs. OpenAI Codex and GitHub Copilot CLI battle Windows Sandbox and PowerShell Constrained Language mode failures. Pi deals with silent API key leakage from ambient environment variables.
*   **Tool Scoping & Permission Granularity:** Users are demanding finer control over tool access. OpenAI Codex pushes for per-tool MCP approval modes; Qwen Code implements opt-in security profiles (`QWEN_MANAGED_AGENT_SECURITY_PROFILE`); GitHub Copilot CLI requests `/diff` external editor integration to reduce context switching.

**4. Differentiation Analysis**

*   **Focus:** **Codex** and **Qwen Code** are SDK and infrastructure-heavy, prioritizing API stability, TypeScript/Python tooling, and managed-fleet security profiles. **Claude Code** and **Gemini CLI** focus on the desktop agent experience, browser automation, and codebase investigation reliability. **OpenCode** uniquely bridges the gap with a native Rust TUI client (`opencode-native`) and strong vendor-neutral plugin standards (Agent Plugins). **GitHub Copilot CLI** and **DeepSeek TUI** are more niche, focusing on workflow integration (GitHub Actions) and TUI performance respectively.
*   **Target Users:** **Codex** and **Qwen Code** target professional developers and fleet operators needing robust, scalable tooling. **Claude Code** and **Gemini CLI** target power users and agents relying on web automation and local code interaction. **Pi** and **Kimi Code** serve a broader user base interested in versatile chat/ROAM interfaces, while **GitHub Copilot CLI** is deeply integrated into the Microsoft/GitHub ecosystem for enterprise workflow automation.
*   **Technical Approach:** **Qwen Code** and **OpenCode** leverage Rust for core components (Serve command, TUI) to improve performance and safety. **Gemini CLI** and **Pi** emphasize model routing logic and browser/web integration. **Claude Code** and **Codex** operate within heavier electron/desktop frameworks, currently wrestling with the stability overhead of those environments.

**5. Community Momentum & Maturity**

*   **Most Active:** **Qwen Code** and **Pi** show the highest issue resolution velocity today (20+ and 30+ PRs respectively), indicating rapid stabilization efforts ahead of major releases (v0.32.0 and v1.12.0). **OpenAI Codex** remains a powerhouse of activity with 10 hot issues and 10 PRs, reflecting an active alpha release cycle.
*   **Maturing/Stable:** **OpenCode** and **Gemini CLI** are in a healthy maintenance phase, closing long-standing bugs (ghost projects, IME issues) and polishing features, signaling a shift from "beta" to "production-ready" stability.
*   **Churn/Challenged:** **Claude Code** and **GitHub Copilot CLI** face significant community frustration due to post-holiday regressions (Chrome blockers, Intel Mac crashes, PowerShell blockers). Their high issue counts (10 each) are dominated by "blocker" bugs rather than feature requests, indicating a critical need for maintenance sprints.

**6. Trend Signals**

*   **The "Post-Holiday Stability Correction":** The dominance of issues #65577 (Claude), #59941 (Codex), and #5679 (Copilot) regarding storage leaks, sandbox failures, and environment incompatibilities suggests that the industry is prioritizing "reliability at scale" over new LLM capabilities. Developers are increasingly intolerant of tools that break their local environment or leak credentials.
*   **Security & Permission as a Differentiator:** The recurring theme of "ambient key leakage" (Pi) and "safety rules blocking MCP" (Claude) indicates that as AI CLIs gain access to local files and development environments, security and permission models are becoming the primary user experience friction point.
*   **Interoperability & Standards:** The push for the **Agent Plugins standard** (OpenCode) and **per-tool approval modes** (Codex/Qwen) signals a move away from walled gardens toward modular, portable AI skillsets. Developers want their investments in prompts and tools to be portable across different CLI interfaces.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
**Data as of 2026-12-27 | Repository: anthropics/skills**

---

## 1. Top Skills Ranking

The following Skills have generated the most community discussion (by PR comments/attention). All listed PRs are currently **OPEN**.

| Rank | PR | Title & Author | Functionality | Key Discussion Highlights | Status |
|------|----|----------------|---------------|---------------------------|--------|
| **1** | **[#1742](https://github.com/anthropics/skills/pull/1742)**<br>*Kuldeeep18* | `fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers` | Updates MCP (Model Context Protocol) builder to support `mcp>=2.0.0` API changes, specifically the `streamable_http_client` rename to `streamable_http_client` and custom header configuration via `create_mcp_http_client`. | Community debate centers on MCP API compatibility. The PR addresses a breaking change in mcp>=2.0.0 where `streamablehttp_client` was renamed. Users report this is blocking migration to newer MCP versions. | Open |
| **2** | **[#1298](https://github.com/anthropics/skills/pull/1298)**<br>*MartinCajiao* | `fix(skill-creator): isolate trigger evals and handle Windows and runtime failures` | Fixes skill-creator trigger evaluation to prevent false misses/invalid scores, adds Windows subprocess support, and handles runtime failures gracefully. | Highlights trigger evaluation bugs: per-worker command probes compete, `select()` fails on Windows, and unrelated tools stop the scan. Runtime failures incorrectly pass negative examples, misleading optimization. | Open |
| **3** | **[#1245](https://github.com/anthropics/skills/pull/1245)**<br>*mrdesouzaphd-cmyk* | `Add notion-spec-to-implementation and quantitative-resume-auditor skills` | New Skills: (1) `notion-spec-to-implementation` transforms product/tech specs into concrete Notion tasks; (2) `quantitative-resume-auditor` performs quality control on resumes. | Positive reception for new Skill categories. `notion-spec-to-implementation` breaks down spec pages into detailed implementation plans with acceptance criteria. `quantitative-resume-auditor` addresses typographic quality control for AI-generated documents. | Open |
| **4** | **[#2045](https://github.com/anthropics/skills/pull/2045)**<br>*mpena2099* | `webapp-testing: stop orphaning dev servers (kill the process group)` | Fixes orphaned dev server processes in `webapp-testing` skill. When tests run repeatedly or timeout, spawned dev servers are never torn down. | Focuses on resource management. The script leaks servers started with `shell=True`, causing orphan processes to pile up on repeated runs/interruptions. | Open |
| **5** | **[#1980](https://github.com/anthropics/skills/pull/1980)**<br>*Pcmhacker-piro* | `webapp-testing: avoid shell=True in with_server.py` | Replaces `subprocess.Popen(..., shell=True)` with safer alternatives to prevent command injection (CWE-78) when spawning server commands. | Security-focused fix. `shell=True` with unsanitized user/agent command strings introduces command injection risks. Community advocates for safer subprocess patterns. | Open |
| **6** | **[#1975](https://github.com/anthropics/skills/pull/1975)**<br>*gerardrecinto* | `pptx: reject --cols below 1 in thumbnail.py` | Adds early argparse validation to reject `--cols` values below 1 in `thumbnail.py`, preventing post-render ValueError. | Usability improvement. Previous behavior only failed after LibreOffice render with unrelated error. Now errors up front. | Open |
| **7** | **[#1771](https://github.com/anthropics/skills/pull/1771)**<br>*ProofCore-Protocol* | `feat(skills): add proofcore-contract-auditor for smart contract notarization` | New Skill `proofcore-contract-auditor` performs automated static analysis of Solidity/Rust smart contracts and anchors audit proofs onto TON Blockchain. | Web3-focused addition. Performs static analysis and anchors cryptographic audit proofs to public TON Blockchain using zero-storage Merkle protocol. | Open |
| **8** | **[#2019](https://github.com/anthropics/skills/pull/2019)**<br>*reginaldalfret* | `fix(xlsx): resolve worksheet-scoped defined names and aliases in external_links_at_risk` | Fixes `external_links_at_risk` in `skills/xlsx/scripts/recalc.py` to inspect worksheet-scoped `defined_names`, not just workbook-level ones. | Addresses false negatives in external link detection. Formulas referencing external links indirectly via worksheet-scoped defined names were previously missed. | Open |

---

## 2. Community Demand Trends

From the Issue queue, the most-anticipated Skill directions are:

* **Workflow Automation & Server Management**: PRs #2045 and #1980 highlight strong demand for reliable webapp testing infrastructure, specifically orphan process cleanup and secure server command spawning. The community is actively fixing "plumbing" issues in existing Skills rather than requesting entirely new categories.
* **Code Quality & Typographic Control**: The `quantitative-resume-auditor` (PR #1245) and `document-typography` (PR #514, closed/merged) indicate interest in AI-generated document quality assurance—preventing orphan words, widow paragraphs, and numbering misalignment.
* **MCP/API Integration**: PR #1742 underscores community focus on Model Context Protocol compatibility. As MCP evolves, Skills must adapt to new API structures (streamable_http_client renames, custom header configurations).
* **Domain-Specific Specialization**: New Skills like `proofcore-contract-auditor` (Web3/smart contract auditing) and `notion-spec-to-implementation` (product spec breakdown) show a trend toward highly specialized Skills for niche domains rather than general-purpose tools.

---

## 3. High-Potential Pending Skills

These active-comment PRs are not yet merged but have significant community engagement:

| PR | Title | Comments/Engagement | Likelihood of Merge |
|----|-------|---------------------|---------------------|
| **#1742** | `fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers` | 0 comments (no discussion visible in data) | **High**—Critical MCP API compatibility fix; blocking migration for users on mcp>=2.0.0. |
| **#1298** | `fix(skill-creator): isolate trigger evals and handle Windows and runtime failures` | 0 comments (no discussion visible in data) | **High**—Fixes core trigger evaluation logic; affects Skill discovery and optimization across the ecosystem. |
| **#2045** | `webapp-testing: stop orphaning dev servers (kill the process group)` | 0 comments (no discussion visible in data) | **Medium-High**—Directly impacts developers running repeated webapp tests; resource leak fix is straightforward. |
| **#1980** | `webapp-testing: avoid shell=True in with_server.py` | 0 comments (no discussion visible in data) | **Medium-High**—Security hardening; aligns with platform best practices for command injection prevention. |

*Note: Comment counts show "undefined" in the data, indicating either no threaded discussion or disabled commenting on these PRs.*

---

## 4. Skills Ecosystem Insight

The community's most concentrated demand at the Skills level is **robust MCP API compatibility and webapp testing infrastructure**—developers need Skills that work with the latest protocol versions and reliably manage development server lifecycles without resource leaks or security vulnerabilities.

---

**Data Sources:** GitHub repository `anthropics/skills` PR and Issue listings sorted by comments/attention as of 2026-12-27.

---

Here is the Claude Code community digest for 2026-12-27.

### **Today's Highlights**
The community is grappling with a significant post-holiday stability wave. Most notably, a regression in Chrome (Issue #114233) has blocked access to all of amazon.com since December 5th, affecting millions of users attempting KDP reports and product page navigation. Simultaneously, the desktop app is reporting a storage leak (Issue #65577) where the local microVM disk image grows unboundedly, silently filling user drives. These two issues dominate the feed, signaling a week of critical infrastructure and permissions bugs following the holiday break.

### **Releases**
No new versions were published in the last 24 hours.

### **Hot Issues** (Top 10)
1.  **[#114233](https://github.com/anthropics/claude-code/issues/114233)** – *Amazon.com blockade*: Claude in Chrome refuses every amazon.com address due to "safety restrictions," a regression from Dec 5. Community is actively discussing the sudden trigger, as it worked perfectly on Dec 4.
2.  **[#65577](https://github.com/anthropics/claude-code/issues/65577)** – *Unbounded VM disk growth*: The Claude desktop local-agent VM (`claudevm.bundle/rootfs.img`) grows silently and never reclaims space, causing out-of-disk errors. A critical stability bug for local-agent users.
3.  **[#118134](https://github.com/anthropics/claude-code/issues/118134)** – *Desktop browser regression*: The built-in browser can no longer click, type, or run JavaScript on claude.ai, reported on Dec 17. A significant quality-of-life break for desktop users relying on web automation.
4.  **[#113134](https://github.com/anthropics/claude-code/issues/113134)** – *Safety rules blocking MCP orders*: Desktop Code tab safety rules block user-authorized Robinhood MCP orders, with no opt-out. Highlights friction between safety guards and developer workflows.
5.  **[#119850](https://github.com/anthropics/claude-code/issues/119850)** – *Chrome extension blocked*: Claude in Chrome 1.0.122 shows "This site is blocked" on claude.ai since Dec 23. Users report restarting and updating the extension failed to fix it.
6.  **[#115665](https://github.com/anthropics/claude-code/issues/115665)** – *Session search truncation*: Desktop app transcript search silently skips all but the 200 most recently active sessions, causing older transcripts to be effectively invisible.
7.  **[#120304](https://github.com/anthropics/claude-code/issues/120304)** – *Chrome page tools timeout*: All page tools refuse on rendered pages with "executeScript waited 45000ms for document_idle," though the pages do render successfully.
8.  **[#119537](https://github.com/anthropics/claude-code/issues/119537)** – *Remote Control dialog blocking*: The local `/usage` dialog silently blocks the session; remote prompts and `SendMessage` queue until Esc is pressed in the terminal.
9.  **[#114427](https://github.com/anthropics/claude-code/issues/114427)** – *Skill menu corruption*: The `/` skill menu on claude.ai shows plugin skills that can't load and hides ones that can, creating confusion in the UI.
10. **[#120597](https://github.com/anthropics/claude-code/issues/120597)** – *Workflow agents hidden*: Desktop: workflow agents can't be opened from the Background tasks pane, listing only "Running" with no transcript access.

### **Key PR Progress**
*No pull requests were merged or updated in the last 24 hours.*

### **Feature Request Trends**
The issue queue reveals a strong push for **interoperability and observability**.
*   **Cloud Session Management:** Requests for a command to list cloud sessions as JSON (`#102922`) indicate developers want programmatic access to cloud workflows, mirroring the `claude agents --json` CLI feature.
*   **Session Resumption:** A recurring request for a `/restart` command (`#102969`) to relaunch and resume sessions after updates, reducing downtime during maintenance.
*   **Feedback Loops:** Calls for persistent thumbs-up/down functionality and a functional `/feedback` command (`#116962`) to close the loop on model behavior.

### **Developer Pain Points**
1.  **Chrome Extension Reliability:** A cluster of bugs (#114233, #119850, #74715) indicates the Chrome integration is in a fragile state, with "site permission" and "safety restriction" prompts breaking core workflows unexpectedly.
2.  **Storage and Resource Leaks:** The unbounded growth of the local VM disk image (#65577) is a critical infrastructure pain point, causing system instability for users running local-agent mode.
3.  **Permission Persistence:** Recurring issues regarding "Always allow" settings being reset to "once" (#74715) and scheduled tasks losing Bypass permissions (#110128) frustrate users trying to automate repetitive tasks.
4.  **Search and Navigation Friction:** The 200-session search limit (#115665) and the inability to open workflow agents from the pane (#120597) degrade the desktop experience, making large-scale project management difficult.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

Here is the OpenAI Codex community digest for 2026-12-27.

### **Today's Highlights**
The Codex ecosystem wrapped up 2026 with a surge of SDK maintenance, releasing a flurry of closed Python and TypeScript PRs focused on stability and tooling. Concurrently, the Windows desktop application continued to face stability hurdles, most notably the "Skydive process" crash and aggressive quota depletion for Plus subscribers. The release cadence shifted toward alpha iterations (v0.181.0), signaling active development ahead of the new year.

### **Releases**
*   **rust-v0.181.0-alpha.26 to alpha.23**: Four pre-release versions of the Rust CLI were published in the last 24 hours. These appear to be incremental internal builds for the next major CLI version, reflecting the team's preparation for upcoming features or stability improvements.

### **Hot Issues** (Top 10)
1.  **#69290 – Skydive Crash on Secondary Drives** ([Link](https://github.com/openai/codex/issues/69290)): A critical bug where the ChatGPT desktop sidebar fails to launch Skydive if the Microsoft Store package resides on a non-system drive. With 73 comments, it represents a major UI blocker for Windows users.
2.  **#59941 – CreateProcessSecurityEnvironment Failure** ([Link](https://github.com/openai/codex/issues/59941)): Blocks all local PowerShell commands on Windows with error `0x8007000F`. This sandbox permission issue renders the desktop app largely unusable for local task execution.
3.  **#69759 – Rapid Quota Depletion** ([Link](https://github.com/openai/codex/issues/69759)): Plus subscribers report their shared five-hour allowance draining "dramatically faster" after the recent Windows update, suggesting a potential regression in resource accounting.
4.  **#69561 & #69589 – Model Routing to 5.6 Luna** ([Link](https://github.com/openai/codex/issues/69561), [Link](https://github.com/openai/codex/issues/69589)): Multiple users report their accounts are mysteriously routed to the older "5.6luna" model instead of the expected 6.3Astra, resulting in severe capability drops and video/audio reading failures.
5.  **#71053 – Allowance Drop Anomaly** ([Link](https://github.com/openai/codex/issues/71053)): A user observes their five-hour allowance dropping 85 percentage points in under four hours, raising concerns about session-based billing accuracy.
6.  **#71041 – Secondary Folder Write Access** ([Link](https://github.com/openai/codex/issues/71041)): Windows Codex skips a secondary folder for file writes despite correct model and reinstallation, indicating a persistent sandbox pathing regression.
7.  **#70190 – iOS Dot Push Notification Failure** ([Link](https://github.com/openai/codex/issues/70190)): Notifications stopped arriving on iPhone/iPad starting December 19, though macOS and web notifications remain functional.
8.  **#70943 – SkyNet Transparency Enhancement** ([Link](https://github.com/openai/codex/issues/70943)): A feature request to expose Leader ↔ subagent activity logs, addressing the "black box" nature of multi-agent orchestration.
9.  **#66191 – MCP requirements.toml Approval** ([Link](https://github.com/openai/codex/issues/66191)): Request for per-tool approval modes for MCP servers, mirroring the existing capability for local apps but currently missing for server-tools.
10. **#71055 – Auto Thread Title Crash** ([Link](https://github.com/openai/codex/issues/71055)): A regression where auto-generated thread titles crash with a "Cannot read private member #J" error following the December 26 update.

### **Key PR Progress** (Top 10)
1.  **#71059 – Tool Confirmation SDK** ([Link](https://github.com/openai/codex/pull/71059)): Adds `toolConfirmation` turn option for TypeScript SDK, allowing host apps to approve tool calls within their own UI while respecting sandbox checks.
2.  **#71060 – Python SDK Stderr Draining** ([Link](https://github.com/openai/codex/pull/71060)): Fixes a blocking issue where decoding errors in `stderr` could fill the pipe and block the app server; now configures draining of invalid bytes.
3.  **#71054 – Turn Diff Exposure** ([Link](https://github.com/openai/codex/pull/71054)): Python SDK `run()` and `stream()` now return the latest turn diff directly, eliminating the need for subscribers to manually consume `turn/diff/updated` events.
4.  **#71048 – codex_bin Path Resolution** ([Link](https://github.com/openai/codex/pull/71048)): Resolves relative `codex_bin` paths to absolute paths before launch, preventing the child process from resolving to a different file when running in a different working directory.
5.  **#71045 – Nested RootModel Support** ([Link](https://github.com/openai/codex/pull/71045)): Structured output now supports nested `RootModel` wrappers (e.g., `RootModel[RootModel[Issue]]`), fixing previous validation rejections of valid schemas.
6.  **#71038 – Isolated Dynamic Tool Jobs** ([Link](https://github.com/openai/codex/pull/71038)): Introduces `isolatedDynamicTools` to the TypeScript SDK, enabling users to restrict Codex to only call explicitly supplied functions (e.g., for inventory checks) without access to shell or MCP servers.
7.  **#71026 – API Key Preservation** ([Link](https://github.com/openai/codex/pull/71026)): Fixes a bug where the TypeScript SDK stripped `CODEX_API_KEY` from the environment, breaking plugin MCP servers and AWS credential helpers.
8.  **#71036 – Provider Error Testing** ([Link](https://github.com/openai/codex/pull/71036)): Added testing coverage for provider errors (401, 429, 503) across `stream()` and `run()`, ensuring error classification is preserved through streamed turns and completion.
9.  **#71024 – [Implicit] Python SDK Stability** ([Link](https://github.com/openai/codex/pull/71026 context)): While not explicitly listed in the top 20 by comment count, the volume of closed PRs (#71043 through #71060) indicates a focused effort on SDK robustness, offline mirror testing, and Ruff integration.
10. **#71052 – Code Mode State Preservation** ([Link](https://github.com/openai/codex/pull/71052)): Ensures resumed Code Mode state is preserved in the TypeScript SDK, preventing the discard of raw cells needed for subsequent turns.

### **Feature Request Trends**
The community is actively requesting deeper **subagent transparency** and **configurable pet animations**. Issue #70943 highlights a need for "SkyNet Transparency" to track Leader ↔ subagent activity, as users currently lack visibility into what subagents are assigned or sent. Meanwhile, Issue #20863 requests extending `pet.json` to support custom animation sequences, moving beyond static spritesheets. On the infrastructure side, there is significant demand for **MCP server tool approvals** (#66191) and **per-tool runtime configurations** in `requirements.toml`, allowing granular control over which MCP tools require user approval versus running automatically.

### **Developer Pain Points**
Several recurring frustrations dominate the issue tracker:
*   **Windows Sandbox Instability**: Issues #59941, #69230, and #29382 collectively highlight a fragile sandbox environment on Windows. Problems range from security environment failures (`0x8007000F`) and network access setting ignorances to the "Computer Use" feature becoming unavailable after unelevated sandbox switches.
*   **Model Routing & Quota Chaos**: Users are experiencing unpredictable model routing to legacy versions (5.6luna) and inexplicable quota depletion, breaking workflow reliability for Plus and Pro subscribers.
*   **SDK & CLI Fragility**: The high volume of closed SDK PRs this week suggests a push to stabilize the Python and TypeScript APIs, yet issues like #71034 (local compaction clearing tools) and #66430 (shared daemon requests) indicate that developer-facing tooling remains prone to breaking changes and configuration drift.
*   **Cross-Platform Notification Desync**: The gap between web/macOS and Windows/iOS notification delivery (Issues #49918, #70190) suggests a fragmented notification backend that fails to sync "Dot" state across platforms.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

### Gemini CLI Community Digest
**Date:** 2026-12-27

#### 1. Today's Highlights
The Gemini CLI repository saw significant activity today, primarily driven by bug fixes and refinements to the model routing and tool handling logic. The most critical fix addresses a regression where explicit model requests were being silently rewritten during the 3.1 Pro rollout. Additionally, concurrent session file loading has been hardened to prevent resource exhaustion. Community interest remains heavily focused on subagent reliability and the integration of AST-aware tools for more precise codebase navigation.

#### 2. Releases
No new versions were published in the last 24 hours.

#### 3. Hot Issues (Top 10)
*   **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** (14 comments): A critical bug where the `codebase_investigator` subagent reports "GOAL" success despite hitting the `MAX_TURNS` limit. This undermines the reliability of automated workflows and is currently marked for retesting.
*   **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** (9 comments): An enhancement leveraging model bash affinity via Zero-Dependency OS Sandboxing. This proposes using the model's native tool-use capabilities for safer, more efficient codebase interaction.
*   **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** (7 comments): An EPIC investigating the impact of AST-aware file reads and searches. The community is assessing whether precise syntax-based reads can reduce token waste and improve agent quality.
*   **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** (7 comments): A recurring anecdotal report that the model does not autonomously utilize custom skills and sub-agents, requiring explicit user instruction to engage them.
*   **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** (4 comments): Focuses on agent safety, specifically discouraging destructive commands like `git reset --force` during complex operations.
*   **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)** (3 comments): Reports a 400 error when the CLI encounters more than 128 available tools, suggesting a need for smarter tool scoping.
*   **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186)** (3 comments): A crash triggered by the `get-shit-done` output hook when the user summary printing is almost finished.
*   **[#21000](https://github.com/google-gemini/gemini-cli/issues/21000)** (4 comments): An experiment to use native file tools for creating and maintaining the task tracker, moving away from in-context LLM tracking.
*   **[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)** (2 comments): Requests making subagent trajectories visible and shareable via the `/chat share` command.
*   **[#22747](https://github.com/google-gemini/gemini-cli/issues/22747)** (1 comment): A follow-up to the AST-aware tools discussion, specifically investigating AST-based search and file read capabilities.

#### 4. Key PR Progress (Top 10)
*   **[#31084](https://github.com/google-gemini/gemini-cli/pull/31084)** (Open): Fixes a bug where `tools.exclude` entries in the legacy `toolName(args)` form were incorrectly turned into DENY rules, rendering command exclusions ineffective.
*   **[#30788](https://github.com/google-gemini/gemini-cli/pull/30788)** (Closed): Resolves a model request regression where explicit `--model gemini-3-pro-preview` requests were silently rewritten to `gemini-3.1-pro-preview` when the rollout was enabled.
*   **[#30772](https://github.com/google-gemini/gemini-cli/pull/30772)** (Closed): Fixes ENVOENT warnings for vanished subdirectories during workspace scans, specifically preventing warnings for transient lock files like `.gemini/projects.json.lock`.
*   **[#30768](https://github.com/google-gemini/gemini-cli/pull/30768)** (Closed): Adds error handling to `ChatCompressionService.compress()` so transient summarizer failures do not abort the user's entire turn.
*   **[#30795](https://github.com/google-gemini/gemini-cli/pull/30795)** (Closed): Fixes plan routing logic to prevent auto requests from switching to Flash mode after approval if Flash is subsequently marked unavailable.
*   **[#30784](https://github.com/google-gemini/gemini-cli/pull/30784)** (Closed): Bounds concurrent reads in `getAllSessionFiles` by introducing a concurrency limit (`SESSION_READ_CONCURRENCY = 16`) to prevent `EMFILE: too many open files` errors.
*   **[#30765](https://github.com/google-gemini/gemini-cli/pull/30765)** (Closed): Ensures `/auth signout` clears CLI-saved Gemini API keys in addition to OAuth credentials, closing a potential security gap.
*   **[#30961](https://github.com/google-gemini/gemini-cli/pull/30961)** (Open): Improves the ACP `/restore` command to display checkpoint names instead of generic "Unknown" entries with a 1970 date.
*   **[#30949](https://github.com/google-gemini/gemini-cli/pull/30949)** (Open): Adds SHA-256 checksum verification for Whisper model downloads to improve security and integrity.
*   **[#30952](https://github.com/google-gemini/gemini-cli/pull/30952)** (Open): Fixes a bug where `\gemini mcp add -e KEY=value\` corrupts environment values, specifically truncating at the second `=` or stripping empty values.

#### 5. Feature Request Trends
The issue data reveals a strong trend toward **subagent intelligence and safety**. There is significant demand for the CLI to autonomously utilize custom skills and sub-agents (Issue #21968) without explicit prompting. Concurrently, there is a push for **AST-aware tooling** (#22745, #22747) to enable precise code searches and reads, reducing token overhead. **Safety and reliability** are also paramount, with frequent requests to prevent destructive git operations (#22672) and improve session recovery/browser stability (#22232, #21983).

#### 6. Developer Pain Points
*   **Context Management:** Developers are frustrated by "context rot" and token bloat from large file reads, advocating for "Tactful Extraction" logic and AST-aware precision reads to surgicalize code discovery.
*   **Agent Reliability:** A recurring pain point is the `codebase_investigator` falsely reporting success after hitting turn limits (#22323), breaking automated pipelines.
*   **Tool Scoping:** The 400 error threshold when exceeding ~128 tools (#24246) forces users to manually prune tool sets, hindering large-scale codebase interactions.
*   **Environment Hygiene:** Issues like the `get-shit-done` crash (#22186) and API key persistence after signout (#30765) highlight frustrations with state management and cleanup between sessions.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

Here is the GitHub Copilot CLI Community Digest for 2026-12-27.

### **Today's Highlights**
The community is currently in a "maintenance and triage" phase with no new releases. The most significant activity centers around a critical Intel Mac compatibility issue blocking the latest version (1.0.128) and a surge of user frustration regarding the `/diff` command's workflow. Meanwhile, enterprise users on Windows PowerShell Constrained Language mode continue to report architectural blockers that halt basic CLI functionality.

### **Releases**
No new versions were published in the last 24 hours. The latest stable release remains **1.0.129**, with the most recent prerelease activity focused on the `CONCISE_TRANSCRIPT` feature flag adjustments seen in Issue #5427.

### **Hot Issues (10 Notable)**

1.  **#5782: Intel Mac Binary Crash (1.0.128)**
    *   **Why it matters:** A critical `dyld` error prevents Copilot CLI from launching on older Intel-based MacBooks (2019). This blocks a significant user base from updating to the latest version.
    *   **Community Reaction:** High urgency; users report the command fails immediately upon execution. The maintainer is actively investigating the thread-local storage limitation.
    *   **Link:** [Issue #5782](https://github.com/github/copilot-cli/issues/5782)

2.  **#5862: Agent Stuck in Development Flow (Portuguese)**
    *   **Why it matters:** A user reports the agent gets stuck during development tasks after 3 hours, failing to create flows and losing credit/context. This highlights stability issues in the "Automate" agent experience.
    *   **Community Reaction:** Users express frustration over lost progress and credits, demanding better session management.
    *   **Link:** [Issue #5862](https://github.com/github/copilot-cli/issues/5862)

3.  **#5861: Issues Tab Not Populating**
    *   **Why it matters:** In version 1.0.129, issues assigned to the user do not appear in the CLI's built-in "Issues" tab, breaking the internal workflow for users managing GitHub projects via the tool.
    *   **Community Reaction:** Users confirm the bug exists in the latest version, questioning the reliability of the CLI's GitHub integration.
    *   **Link:** [Issue #5861](https://github.com/github/copilot-cli/issues/5861)

4.  **#5859: `/diff` External Editor Workflow**
    *   **Why it matters:** Users want the ability to open the current file in an external editor directly from the `/diff` command to make quick manual fixes without leaving the review context.
    *   **Community Reaction:** A clear feature request for improved editor integration to reduce context switching.
    *   **Link:** [Issue #5859](https://github.com/github/copilot-cli/issues/5859)

5.  **#5782: [Duplicate/Similar] Intel Mac Thread-Local Storage**
    *   *(Note: Referenced above, but listed again for visibility of the technical depth)* The specific `dyld` error regarding thread-local variables larger than 4GB is a deep technical bottleneck for Intel silicon users.

6.  **#5679: Windows PowerShell Constrained Language Mode**
    *   **Why it matters:** On enterprise Windows machines with WDAC/AppLocker, the CLI wrapper forces `exitCode=1` on every successful command and aborts execution when `initScripts` are present. This renders the tool unusable for heavily secured corporate environments.
    *   **Community Reaction:** Enterprise admins report a complete blocker; the issue involves hardcoded .NET method calls in the Node.js runtime.
    *   **Link:** [Issue #5679](https://github.com/github/copilot-cli/issues/5679)

7.  **#4363: Session Cost & AI-Credit Usage in `acp`**
    *   **Why it matters:** Users want cost and AI-credit data exposed in the `copilot acp` session update object, moving beyond just token usage to financial tracking.
    *   **Community Reaction:** Moderate support (4 👍); users want better observability of AI spending during agent workflows.
    *   **Link:** [Issue #4363](https://github.com/github/copilot-cli/issues/4363)

8.  **#5427: Concise Transcript Collapsed Rendering**
    *   **Why it matters:** A rendering bug where collapsed transcript groups display full untruncated command text instead of a compact header, violating the "concise" intent of the feature flag.
    *   **Community Reaction:** Considered "closed" recently, but remains a quality-of-life issue for users enabling token-efficient transcript modes.
    *   **Link:** [Issue #5427](https://github.com/github/copilot-cli/issues/5427)

9.  **#5735: Resumed Sessions & HTTP 400 Errors**
    *   **Why it matters:** When the Responses WebSocket replays items, a `type: program` item loses its required `id`, causing the model endpoint to reject the request with a 400 error, breaking session resumption.
    *   **Community Reaction:** A technical fix that improves the reliability of long-running agent sessions.
    *   **Link:** [Issue #5735](https://github.com/github/copilot-cli/issues/5735)

10. **#5855: [Search/General] General Issue Noise**
    *   **Why it matters:** A triage-needs-human issue indicating the volume of recent reports requires manual review to distinguish bugs from feature requests.
    *   **Community Reaction:** Standard maintenance signal.

### **Key PR Progress (Top 10 Activity)**
*No new Pull Requests were merged or updated in the last 24 hours. The project is currently in a stable, non-active merge state.*

### **Feature Request Trends**
Analysis of the recent issue surge reveals three distinct trending directions:
1.  **Workflow Continuity:** Strong demand for improving the `/diff` and agent session flow. Users want to edit files inline and resume agent tasks without losing context or credits (Issues #5859, #5862).
2.  **Platform Parity:** Significant focus on fixing environments currently "broken" by the tool. Intel Mac compatibility (#5782) and Windows Enterprise PowerShell constraints (#5679) are the primary barriers to adoption for specific user segments.
3.  **Observability & Cost:** A move towards granular financial and operational data. Users are pushing for cost fields in session data (#4363) and better token/context window tracking to manage AI expenditures.

### **Developer Pain Points**
The community is currently experiencing high friction in three areas:
*   **Environment Incompatibility:** The `dyld` thread-local storage error on Intel Macs and the PowerShell Constrained Language mode on Windows Enterprise are rendering the CLI inoperable for specific, high-value user demographics.
*   **Session State Management:** Users report agents getting "stuck" or failing to resume (#5735, #5862), often resulting in lost progress and consumed AI credits without productive output.
*   **Contextual Review Friction:** The `/diff` command, while functional, lacks the seamless integration users expect for manual editing, forcing a disjointed workflow of `/diff` -> open editor -> `git add` -> `/diff`.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

Here is the OpenCode community digest for 2026-12-27.

### **Today's Highlights**
A wave of releases and fixes landed today as the project heads toward the end of 2026. Most notably, the `opencode-native` client entered its first preview release (v0.1.0-preview.10), bringing a Rust-based TUI to Linux and Windows. On the stability front, two significant bugs were addressed: the persistent "ghost project" issue on Windows Desktop and the brittle "edit" tool that was causing models to unnecessarily escape to Python or `sed`. Additionally, competing PRs to label the Code Mode catalog were merged, resolving a long-standing ambiguity in the core architecture.

### **Releases**
*   **`cli-rs-v0.1.0-preview.10`**: A preview release of `opencode-native`, a new terminal client written in Rust. It uses the same server as the main `opencode` TUI but provides a native experience on Linux x64 and Windows. This is marked as a preview release, with the full test suite running on Linux and Windows in CI.

### **Hot Issues** (10 Notable)
1.  **[#28030](https://github.com/anomalyco/opencode/issues/28030) [CLOSED]** Add ability to delete projects in OpenCode Desktop: A highly requested feature (34👍) that finally landed, allowing users to clean up their project list in the Desktop application.
2.  **[#40993](https://github.com/anomalyco/opencode/issues/40993) [CLOSED]** support the Agent Plugins standard (agent-plugins.org): A major vendor-neutral spec integration (26👍) enabling the bundling of Agent Skills and MCP servers into portable plugins.
3.  **[#76406](https://github.com/anomalyco/opencode/issues/76406) [OPEN]** "edit" tool brittle causing models to escape to Python or sed to edit files: A critical UX bug where models waste significant time (20-30%) failing file edits; the recent PR #76526 attempted to fix the main brittleness.
4.  **[#49428](https://github.com/anomalyco/opencode/issues/49428) [OPEN]** desktop(win): fresh service start registers user home and drive root as ghost projects: A Windows-specific nuisance where `C:\Users\<user>` and `C:\` are incorrectly registered as projects on every start.
5.  **[#76464](https://github.com/anomalyco/opencode/issues/76464) [OPEN]** desktop: Right Alt on Korean layout opens the app menu instead of only toggling Han/Eng: A keyboard layout bug affecting Korean users where the Han/Eng toggle triggers the app menu.
6.  **[#76229](https://github.com/anomalyco/opencode/issues/76229) [OPEN]** provider: OpenAI Responses response.failed with error: null is retried 10x as UnknownProvider: A provider stability issue triggering account suspensions due to `null` error handling in the Responses API.
7.  **[#76512](https://github.com/anomalyco/opencode/issues/76512) [CLOSED]** Bedrock Converse overwrites anthropic_beta and omits thinking-display-updates beta: A fix ensuring Bedrock Converse correctly passes required Anthropic beta flags.
8.  **[#76506](https://github.com/anomalyco/opencode/issues/76506) [CLOSED]** ai: openai-chat ignores usage.prompt_tokens_details.cache_creation_input_tokens: A usage tracking bug affecting Qwen models that report cache creation tokens.
9.  **[#76476](https://github.com/anomalyco/opencode/issues/76476) [CLOSED]** [FEATURE]: mini: add slash commands for Ctrl+P actions: A TUI quality-of-life improvement adding slash command support for Mini mode actions.
10. **[#75993](https://github.com/anomalyco/opencode/issues/75993) [OPEN]** Titlebar plugin pills: hover-open stops firing mid-session: A UI bug causing pills to stick open on Windows, recently addressed by PR #76535.

### **Key PR Progress** (10 Important)
1.  **[#76526](https://github.com/anomalyco/opencode/pull/76526)**: Fixed the main brittleness in the "edit" tool, allowing large blocks to no longer need verbatim reproduction in `oldString`.
2.  **[#76535](https://github.com/anomalyco/opencode/pull/76535)***: Fixed desktop titlebar items refresh with side tabs, closing issue #75993.
3.  **[#76432](https://github.com/anomalyco/opencode/pull/76432)***: Fixed sharing pending questions across local servers, ensuring a standalone TUI correctly shows "Asked 1 question."
4.  **[#76529](https://github.com/anomalyco/opencode/pull/76529)***: Fixed the Right Alt key behavior on Korean IME for Windows, closing issue #76464.
5.  **[#75852](https://github.com/anomalyco/opencode/pull/75852)***: Reported a manually backgrounded Code Mode script as "moved" instead of "timed out," closing issue #75841.
6.  **[#75843](https://github.com/anomalyco/opencode/pull/75843)***: Distinguished manual Code Mode backgrounding from timeout conditions.
7.  **[#76534](https://github.com/anomalyco/opencode/pull/76534)***: Stopped retrying unknown provider failures by default, closing issue #76229.
8.  **[#76521](https://github.com/anomalyco/opencode/pull/76521)***: Stopped prompting for scoped ask rules when creating code automations.
9.  **[#76531/76532](https://github.com/anomalyco/opencode/pull/76531)***: Merged competing PRs to label the Code Mode catalog (Runtime API vs. SDK), resolving architectural ambiguity.
10. **[#71732](https://github.com/anomalyco/opencode/pull/71732)***: Fixed TUI to attach typed `@skill-id` mentions that exactly match a skill, closing issue #71327.

### **Feature Request Trends**
The community is heavily focused on **platform parity and usability** on Windows. A dominant trend is the resolution of keyboard layout issues (specifically Korean IME and Right Alt key behavior) and the long-standing "ghost projects" bug where the home directory is repeatedly indexed. There is also strong momentum around the **Agent Plugins standard**, which aims to make OpenCode skills portable across vendors. Finally, developers are actively requesting finer-grained control over **Code Mode execution**, specifically regarding background script timeouts and the prevention of unnecessary retry loops for provider errors.

### **Developer Pain Points**
*   **Windows Stability:** Recurring issues with the Desktop service incorrectly registering the user's home drive and root as projects, and Korean IME key conflicts triggering app menus.
*   **Edit Tool Fragility:** Models frequently "escape" to Python or `sed` when using the edit tool, wasting 20-30% of processing time on failed attempts.
*   **Provider Error Handling:** The OpenAI Responses API's handling of `null` error fields causes infinite retry loops, risking account suspension.
*   **Code Mode UX:** Confusion and bugs surrounding the backgrounding of execute scripts, where manual backgrounding is incorrectly reported as a timeout.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

Here is the Pi community digest for 2026-12-27.

### **Today's Highlights**
The community is in the final throes of the 1.12.0 release cycle, with intense activity focused on the Roam desktop client and platform stability. A critical security and reliability issue was identified where Pi silently auto-connects to OpenRouter using ambient environment variables, potentially leaking API keys to model outputs. Simultaneously, the development team closed a substantial backlog of 30+ issues in the last 24 hours, polishing the v1.12.0 release candidate.

### **Releases**
No new versions were published in the last 24 hours. Development remains focused on the upcoming v1.12.0 stabilization, with the final bugfixes currently being merged.

### **Hot Issues** (Top 10)
1.  **[#13736] Pi silently auto-connects from ambient OPENROUTER_API_KEY and leaks the key to the model via bash tool output** (1 comment)
    *   **Why it matters:** A critical security flaw where launching Pi with no configured login silently picks up `OPENROUTER_API_KEY` from the shell environment, connecting to the default model and exposing the key in tool outputs.
    *   **Link:** [earendil-works/pi Issue #13736](https://github.com/earendil-works/pi/issues/13736)
2.  **[#13711] Pi Roam: Enter doesn't send on an iPad with a keyboard connected** (2 comments)
    *   **Why it matters:** A usability bug rendering the primary input method (Enter key) inoperable on iPad hardware keyboards, forcing users to use the UI button instead.
    *   **Link:** [earendil-works/pi Issue #13711](https://github.com/earendil-works/pi/issues/13711)
3.  **[#13677] Pi Roam: Unable to sign in to installed iOS Home Screen web app (PWA)** (3 comments)
    *   **Why it matters:** PWA sign-in workflow is broken for iOS Home Screen apps, leaving users stuck on a signed-out screen.
    *   **Link:** [earendil-works/pi Issue #13677](https://github.com/earendil-works/pi/issues/13677)
4.  **[#13732] Pi Roam: workspace open reports success even when no page is viewing the session** (2 comments)
    *   **Why it matters:** API reports success (`opened: true`) even when no document tab is actually created, leading to UI desync.
    *   **Link:** [earendil-works/pi Issue #13732](https://github.com/earendil-works/pi/issues/13732)
5.  **[#13735] Withdrawn** (1 comment)
    *   **Why it matters:** A meta-issue noting a mistaken filing, highlighting the community's vigilance regarding issue hygiene.
    *   **Link:** [earendil-works/pi Issue #13735](https://github.com/earendil-works/pi/issues/13735)
6.  **[#13723] Avoid repeated array shifts when truncating shell output** (2 comments)
    *   **Why it matters:** A performance optimization targeting the `truncateTail` function to prevent quadratic growth in long-running durable conversations.
    *   **Link:** [earendil-works/pi Issue #13723](https://github.com/earendil-works/pi/issues/13723)
7.  **[#13713] [RFC] Pi Roam Redesign** (2 comments)
    *   **Why it matters:** Community-driven redesign experiment using Nakazawa's design, signaling potential UI/UX shifts for future versions.
    *   **Link:** [earendil-works/pi Issue #13713](https://github.com/earendil-works/pi/issues/13713)
8.  **[#13705] openai-responses: empty output_item.done clears text even when response.completed contains it** (2 comments)
    *   **Why it matters:** A streaming inconsistency where the UI clears text on turn completion despite the response being marked as "completed."
    *   **Link:** [earendil-works/pi Issue #13705](https://github.com/earendil-works/pi/issues/13705)
9.  **[#13739] Pi Roam: slow cold open of a session with many archived subagents and image-heavy tool results** (2 comments)
    *   **Why it matters:** Performance regression identified in sessions with 1,933 archived subagents, causing the UI to hang on the loading skeleton.
    *   **Link:** [earendil-works/pi Issue #13739](https://github.com/earendil-works/pi/issues/13739)
10. **[#13734] Avoid copying the full CodeMode store on each call** (1 comment)
    *   **Why it matters:** A memory optimization to prevent quadratic store growth in long-running Durable conversations.
    *   **Link:** [earendil-works/pi Issue #13734](https://github.com/earendil-works/pi/issues/13734)

### **Key PR Progress** (Top 10)
1.  **[#13737] feat(coding-agent): add preserve_session RPC command so a hibernating host can keep extension state** (Closed)
    *   **Summary:** Merges an RPC command to allow hosts to hibernate agents without destroying extension state, addressing a core durability gap.
2.  **[#13703] fix(extensions): continue emitUserBash handlers after { operations } override** (Closed)
    *   **Summary:** Fixes a handler termination bug in `ExtensionRunner.emitUserBash`, ensuring downstream `user_bash` handlers can still inspect and override commands.
3.  **[#13390] fix(pi-roam): a history traversal the browser never answers no longer holds every later sheet and link** (Closed)
    *   **Summary:** Fixes a critical navigation bug in Pi Roam where tapping top-bar elements (menu, account) on iPhone Safari was unresponsive.
4.  **[#13716] provider.stream() routes through extension.streamSimple when an extension registers a streamSimple overlay** (Closed)
    *   **Summary:** Fixes a routing bug where `streamSimple` was invoked without checking the `simple` flag, causing incorrect stream behavior.
5.  **[#13719] roam: pi.mcp: hot-reloading a plugin that contributes McpSignInSources hangs the server at 100% CPU** (Closed)
    *   **Summary:** Resolves an infinite loop/CPU hang occurring when hot-reloading plugins contributing `McpSignInSource` with Chord writables.
6.  **[#13738] RPC command preserve_session: let a hibernating host pause the agent without extensions ending their state** (Closed)
    *   **Summary:** Similar to #13737, this PR adds the `preserve_session` command to facilitate proper agent hibernation.
7.  **[#13722] Roam: OpenAI Codex login token exchange ignores proxy env vars and fails with 403** (Closed)
    *   **Summary:** Fixes a 403 error during OpenAI Codex token exchange that occurred despite valid proxy environment variables being set.
8.  **[#13724] Pi Roam: add an optional handwriting pad to the iPad composer** (Closed)
    *   **Summary:** Adds a Pencil button to the iPad composer, providing a larger writing area for Apple Pencil input without sending the stroke immediately.
9.  **[#13711] Pi Roam: Enter doesn't send on an iPad with a keyboard connected** (Closed)
    *   **Summary:** Fixes the Enter key behavior on iPad hardware keyboards, ensuring it submits the message rather than inserting a newline.
10. **[#13390] fix(pi-roam): history traversal bug** (Closed)
    *   **Summary:** General stability fix for the Roam history traversal feature.

### **Feature Request Trends**
The issue stream reveals a strong focus on **multimodal capabilities** and **cross-platform parity**. The top-requested direction is the extension of the `prompt` RPC command to support video and audio content alongside images (#3200), enabling multimodal models like GPT-4o. There is also significant demand for **Windows improvements** (#7547), specifically clarifying how Pi runs on Windows given the "gazillion" configuration ways. Additionally, **Roam plugin extensibility** is a recurring theme, with requests to let plugins add actions to tab menus (#13728) and create independent personal spaces (#13725).

### **Developer Pain Points**
1.  **Ambient Environment Leakage:** The most acute pain point is the silent pickup of `OPENROUTER_API_KEY` (and likely other keys), which breaks the expected "configured or nothing" mental model and exposes secrets.
2.  **iPad Keyboard UX:** A high-frequency frustration is the Enter key behavior on iPad hardware keyboards, where it inserts a newline instead of sending the message (#13711).
3.  **PWA Sign-in Breakage:** Users switching between Safari and installed iOS Home Screen PWAs find themselves signed out, requiring re-authentication via QR code (#13677).
4.  **Performance at Scale:** Developers report cold-open lag and UI hangs when navigating sessions with thousands of archived subagents or heavy image tool results (#13739).
5.  **Windows Discovery:** New Windows users face a "hard to know where to focus energy" situation due to the many ways Pi can be run on the OS, leading to confusion over docs and bug reporting (#7547).

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

Here is the Qwen Code community digest for 2026-12-27.

### **Today's Highlights**
The Qwen Code v0.32.0 release is now available, introducing a significant breaking change to the Serve command that preserves permissions and relative imports, alongside a new SDK TypeScript release. Development activity remains intense, with over 50 open Pull Requests addressing managed-agent security, web-shell analytics, and CLI hardening.

### **Releases**
*   **v0.32.0**: The latest stable release. A key breaking change updates the Serve command to no longer copy Skills per turn, instead running them from installed paths. This preserves relative imports and normal discovery, permissions, and hooks. The bundled SDK TypeScript version is v0.1.62.
*   **v0.32.0-nightly.20261226.5f94f7f4**: The latest nightly build includes targeted test improvements for the serve member send_message funnel and management operations.

### **Hot Issues** *(Top 10)*
1.  **#22686** [Bug]: Main CI failure regarding `process.env` expressions. *Why it matters:* A transient CI issue affecting the process-env-guard tests; status is pending verification of the tip run.
2.  **#22689** [Bug]: Managed Agent gate failure on `HostedWorkspaceToolTurnIT`. *Why it matters:* Indicates ongoing stability issues with hosted workspace tool recovery in MySQL environments.
3.  **#22672** [Feature]: Jointly validate trusted-local startup in managed-agent launcher and server. *Why it matters:* Introduces opt-in security profiles (`QWEN_MANAGED_AGENT_SECURITY_PROFILE`) to define trusted hosts and domains.
4.  **#22643** [Feature]: Configure ordered model pools and observe-mode maintenance advice in Inbox. *Why it matters:* Enhances model routing efficiency and cost-tier fallback logic for managed fleets.
5.  **#22635** [Feature]: Wire external-workspace Shell opt-in for managed-local deployments. *Why it matters:* Allows safe execution of approved foreground Shell commands on remote Personal Worker workspaces.
6.  **#22660** [Feature]: Add session result comparisons and SQL preview to Web Shell. *Why it matters:* Introduces a "session result shelf" for pinning, renaming, and comparing query results with analysis history.
7.  **#22574** [Fix]: Gracefully degrade JSON-RPC -32601 errors from ACP children. *Why it matters:* Prevents ACP child errors from cascading into HTTP 500 internal server errors across local daemon and ACP-over-HTTP surfaces.
8.  **#22699** [Fix]: Harden unreadable-definition guard and Darwin liveness poll. *Why it matters:* A follow-up to #22679, closing remaining verification findings and sandbox findings.
9.  **#22604** [Feature]: Support write operations and search for Harness transcripts. *Why it matters:* Completes write operations and full-text content search for new-format session transcripts, enabling Web Shell sidebar actions.
10. **#15251** [Maintenance]: Fleet Shepherd Dashboard tick. *Why it matters:* Auto-maintained maintenance signal; currently showing 7 months scan-signal age with no dispatches.

### **Key PR Progress** *(Top 20)*
*   **#22700**: Test hardening—replaces flat 30-second timeouts with slow-host-aware 60-second ceilings across core and CLI suites.
*   **#22697**: CLI fix—displays manifest name in `/extensions list` when `displayName` differs from the manifest name.
*   **#22687**: Managed-agent/Shell fix—projects terminal response failure codes onto pending actions and bumps the OpenAPI contract to 1.173.0.
*   **#22678**: Serve fix—checks resident session scope before Hosted Harness reuse or eviction.
*   **#22661**: Web-shell feature—adds chart modes, SVG download, and offline analysis reports (line charts, histograms, scatter plots).
*   **#22649**: Web-shell feature—explores table selections and draft scoped analysis questions for CSV/TSV data.
*   **#22643**: Inbox feature—configures ordered model pools and observe-mode maintenance advice.
*   **#22635**: Managed-local/Shell feature—wires external-workspace Shell opt-in and surfaces effective capabilities.
*   **#22620**: Web-shell perf—batches pending Action queries for Managed Fleet (stacked on #22618).
*   **#22604**: Core/Serve feature—supports write operations and search for Harness transcripts.

### **Feature Request Trends**
The community is heavily focused on **managed-local and web-shell interoperability**. There is a clear trend toward "opt-in" security and workspace isolation (e.g., `QWEN_MANAGED_LOCAL_WORKER_GATEWAY_EXTERNAL_SHELL`, trusted-local profiles). Developers are also demanding robust **data analysis capabilities** within the Web Shell, specifically table selection, charting, SVG exports, and SQL preview. Furthermore, **CI stability and test hardening** are recurrent themes, with multiple PRs addressing timeouts and guard exceptions.

### **Developer Pain Points**
*   **CI Reliability:** Flaky tests and transient CI failures (like #22686) are disrupting the merge pipeline, particularly around process environment guards and managed-agent gates.
*   **Security & Isolation:** Operators seek granular control over workspace permissions and Shell access, desiring opt-in mechanisms for external Shells and trusted-local profiles to prevent unintended access.
*   **Observability:** A lack of persistent analytics and comparison tools for session results forces users to manually track query outputs and SQL drafts.
*   **Version Alignment:** Confusion regarding bundled CLI versions (e.g., v0.32.0 vs v0.31.1 in SDK releases) creates friction for users managing local environments versus npm-installed stables.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

### Today's Highlights
The Codewhale project continues its sprint toward v0.10.6 stability, with a strong focus on MCP (Model Context Protocol) reliability and TUI performance. The most significant activity centers on Issue #7917, which exposes a silent data-loss bug in the `mcp add` command, and PR #7995, which implements a critical incremental tail optimization for Fleet event streaming. These changes highlight a maturation phase where the team is addressing data integrity and performance bottlenecks discovered during heavy agent usage.

### Releases
No new releases were published in the last 24 hours. The project remains on the v0.10.6 release candidate track, with the team actively closing bugs and refactoring core modules in preparation for the final tag.

### Hot Issues (Top 10)

1.  **#7917: MCP server name collision data loss** (Updated Dec 27)
    *   **Why it matters:** The `codewhale mcp add` command silently replaces existing servers, discarding manually written environment variables, headers, tool filters, and timeout settings. This is a critical data integrity bug for users managing multiple MCP configurations.
    *   **Community Reaction:** High priority; PR #7997 is already open to fix this by refusing to add servers with existing names.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/issues/7917)

2.  **#7901: Fleet history re-read performance tax** (Closed Dec 27)
    *   **Why it matters:** Every live viewer of a running Fleet had to re-read and rebuild the entire `fleet.jsonl` history after every single event. This caused severe latency and CPU usage that scaled with workspace history size and viewer count.
    *   **Resolution:** Closed after PR #7995 implemented incremental tailing of the Fleet ledger.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/issues/7901)

3.  **#7956: Compaction summary masquerading as user text** (Updated Dec 26)
    *   **Why it matters:** A compaction checkpoint was being stored as a `role: User` message containing model-generated text. This makes the model's internal state indistinguishable from user input, potentially corrupting the conversation context and history.
    *   **Status:** Open; awaiting a fix to properly tag compaction messages.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/issues/7956)

4.  **#7898: Streamed replies arrive in "lumps" due to disk syncs** (Updated Dec 26)
    *   **Why it matters:** Streamed AI replies arrive in coarse jumps rather than smooth streams because every piece of text waits for seven disk syncs. This degrades the user experience, though the TUI specifically is noted as not being affected.
    *   **Status:** Open; tracking runtime thread optimization.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/issues/7898)

5.  **#7921: Fleet routes colliding in single file** (Updated Dec 26)
    *   **Why it matters:** The `runtime_api.rs` file contains 19,153 lines, with Fleet routes accounting for 42% of recent changes. This creates a massive merge conflict hotspot for developers working in parallel.
    *   **Proposed Solution:** Split Fleet routes into their own dedicated file to enable parallel development.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/issues/7921)

6.  **#7914: Shell timeout wait after command exit** (Updated Dec 26)
    *   **Why it matters:** When a command like `exit 1` closes the persistent shell, the terminal tool waits the full 120-second (or 600-second) timeout before reporting the command as finished. This blocks the UI and loses the exit code until the timeout expires.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/issues/7914)

7.  **#7931: Version text rendering glitch on TUI Home screen** (Updated Dec 26)
    *   **Why it matters:** A cosmetic bug where version and commit text are drawn on dark boxes over a "water" background, while the folder and branch text sit directly on the background, making the boxes look like rendering artifacts.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/issues/7931)

8.  **#7795: Disabled tools/blocking hooks not reaching sub-agents** (Updated Dec 26)
    *   **Why it matters:** Three specific settings (tool disabling, blocking hooks, and ACP) take tools away on the main path but fail to propagate that restriction to sub-agents. This creates inconsistent agent behavior and potential security gaps.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/issues/7795)

9.  **#7922: Manager file-size check blocking core changes** (Closed Dec 26)
    *   **Why it matters:** The `manager.rs` file is nearly at its 23,730 line limit. Nearly every addition to the conversation manager triggers a file-size check failure, blocking nearly all core runtime changes.
    *   **Resolution:** Closed after moving Agent Mail and thread updates out to separate modules.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/issues/7922)

10. **#7899: Remote control reply lag on phone/web** (Closed Dec 27)
    *   **Why it matters:** When following a managed Chat remotely from a phone or web interface, replies arrive late and finish late. The root cause was the remote control sending at most four updates per second, causing replies to lag behind the main session.
    *   **Resolution:** Closed after PR #7950 implemented immediate draining of the relay without the 250ms per-event throttling.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/issues/7899)

### Key PR Progress (Top 10)

1.  **#7997: MCP add name collision fix** (Open Dec 27)
    *   **Fix:** Refuses to add an MCP server if a server with that name already exists, preventing the silent data-loss bug described in Issue #7917.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/pull/7997)

2.  **#7995: Incremental Fleet ledger tailing** (Closed Dec 27)
    *   **Fix:** Live Fleet SSE viewers now maintain per-stream incremental tail state. Instead of re-reading the entire `fleet.jsonl` from byte 0 on every poll, they only parse newly completed lines.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/pull/7995)

3.  **#8002: ThreadStore mutation rollback on save failure** (Open Dec 27)
    *   **Fix:** Routes `ThreadStore` mutations through a coalesced write queue. If serialization or disk persistence fails, it runs reverse field-scoped `undo` handlers, leaving `this.data` unchanged and safe.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/pull/8002)

4.  **#8001: Multiline credential redaction overhaul** (Open Dec 27)
    *   **Fix:** Replaces regex-based redaction with an O(n) UTF-8-safe balanced-delimiter scanner. This safely redacts multiline structured payloads and credential blocks without consuming JSON quotes.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/pull/8001)

5.  **#8000: Feishu bridge turn recovery** (Open Dec 27)
    *   **Fix:** Catches best-effort restart notice send failures in `reattachActiveTurns`, ensuring the system logs errors and preserves `controller?.signal.aborted` guards to keep turn recovery going.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/pull/8000)

6.  **#7994: 5xx request re-send logic** (Closed Dec 27)
    *   **Fix:** Implements logic to re-send a request if the provider refuses it with a 5xx error. Previously, a 5xx would end the whole turn unattended.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/pull/7994)

7.  **#7993: Fleet roles config warning** (Closed Dec 26)
    *   **Fix:** Adds a warning when `[fleet.roles]` is found in `config.toml`, noting that it is ignored and its unused presets are dropped. This prevents user confusion.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/pull/7993)

8.  **#7992: Telegram bridge MarkdownV2 fix** (Closed Dec 26)
    *   **Fix:** Restores nested inline code and links inside bold MarkdownV2. Previously, placeholders leaked and nested inline parsing was broken.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/pull/7992)

9.  **#7990: Network policy denial precedence** (Closed Dec 26)
    *   **Fix:** Ensures `self.cache.is_approved` is only consulted when `self.policy.decide` returns `Decision::Prompt`. This enforces "deny-wins" precedence over cached approvals.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/pull/7990)

10. **#7869: TUI clipboard extraction** (Closed Dec 27)
    *   **Refactor:** Lifted clipboard handling out of the monolithic `codewhale-tui` crate (~486k lines) into a dedicated `codewhale-tui-clipboard` crate. This reduces build times and memory usage.
    *   [GitHub Link](https://github.com/codewhale-hq/Codewhale/pull/7869)

### Feature Request Trends
Analysis of the issue queue reveals a strong focus on **data integrity and operational reliability** in the v0.10.6 cycle.
*   **MCP Configuration Persistence:** There is a critical demand for the `mcp add` command to preserve hand-written settings (env, headers, timeouts) and prevent silent overwrites. Users are frustrated by the loss of custom configurations when adding servers.
*   **Large-File Refactoring:** The team is actively decomposing the massive `codewhale-tui` and engine crates (currently ~486k and ~23k lines respectively) into smaller, focused modules. This is driven by build performance and merge conflict reduction.
*   **Incremental Streaming & Rendering:** There is significant work on improving the smoothness of streamed AI replies and reducing the lag in remote control views, moving away from fixed throttling (e.g., 250ms) toward event-driven, incremental updates.

### Developer Pain Points
*   **MCP Configuration Drift:** The silent replacement of server settings during `mcp add` forces users to manually re-enter environment variables and headers, creating a high-friction workflow for managing multiple AI integrations.
*   **Monolithic Codebases:** Developers face significant friction due to the sheer size of the Rust crates. The `manager.rs` file (23k lines) and `codewhale-tui` (486k lines) act as single points of failure, where file-size checks block nearly every core change, and merge conflicts are nearly inevitable during parallel development.
*   **Timeout & State Management:** The terminal tool's inability to immediately detect shell exit codes and the long wait times for command completion create a sluggish development loop, particularly when using persistent shells for agent workflows.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*