# AI CLI Tools Community Digest 2026-12-06

> Generated: 2026-12-06 07:01 UTC | Tools covered: 10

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

Here is the cross-tool comparison report based on the 2026-12-06 community digests.

### 1. Ecosystem Overview
The AI CLI tools ecosystem in early December 2026 is characterized by a tension between rapid feature iteration and hardening core infrastructure. While major players like OpenAI Codex and Anthropic Claude Code push frequent alpha releases and model updates, there is a simultaneous focus on sandbox stability, permission management, and session lifecycle control. Across the board, developers are demanding more granular control over token usage, safety filters, and environment permissions, indicating that the industry is shifting from "can the model code?" to "can the tool reliably manage the code in production?".

### 2. Activity Comparison

| Tool | Issues (New/Updated Today) | PRs Merged Today | Release Status |
| :--- | :--- | :--- | :--- |
| **OpenAI Codex** | 10 | 10 | Active (13 alpha builds released) |
| **Anthropic Claude Code** | 10 | 1 (Operational) | Stable (No new versions) |
| **OpenCode** | 10 | 13 | Stable (No new versions) |
| **Qwen Code** | 10 | 10 | Active (CI failures persist) |
| **Gemini CLI** | 10 | 10 | Active (Nightly released) |
| **GitHub Copilot CLI** | 10 | 1 | Stable (No new versions) |
| **Kimi Code / DeepSeek / Grok / Pi** | 0 | 0 | Quiescent |

### 3. Shared Feature Directions
*   **Sandbox & Permission Automation:** A critical mass of tools are addressing sandbox limitations. Claude Code and Gemini CLI both address auto-allowing loopback domains (.test/.localhost) to reduce manual friction. OpenAI Codex users are demanding respect for `CODEX_SANDBOX_NETWORK_DISABLED` settings, while Qwen Code reports sandbox failures that exit with code 0, masking errors in CI.
*   **Session Lifecycle & Stability:** "Hang" and "Deadlock" issues are prevalent. OpenAI Codex reports models becoming "effectively unusable" due to capacity, OpenCode identifies event loop deadlocks in Kubernetes, and Qwen Code highlights agents reporting success prematurely (#22323) after hitting turn limits.
*   **MCP & Integration Flexibility:** Model Context Protocol (MCP) integration is a friction point across GitHub Copilot CLI (ignored OAuth headers) and Qwen Code (progress formatting). There is a demand for more predictable, context-aware safety policies rather than universal restrictions.
*   **Cross-Platform Context & Portability:** Efforts to split native binaries (Qwen Code #19268) and improve RISC-V support indicate a push for lighter, more portable deployments. Similarly, Claude Code seeks seamless context migration between web and desktop (#13843).

### 4. Differentiation Analysis
*   **Target User & Maturity:** **OpenAI Codex** and **Qwen Code** are in active alpha/rapid iteration phases, characterized by high PR volume but persistent CI stability issues and "at capacity" errors that frustrate Pro/500-tier users. **Anthropic Claude Code** and **OpenCode** show signs of maturity; they have stable releases with fewer breaking changes but are plagued by "regressions" (e.g., Chrome Amazon blocking, OpenCode k8s deadlocks) that require operational workarounds.
*   **Technical Approach:** **Gemini CLI** and **Qwen Code** are heavily investing in AST-aware tooling and native binary splitting to optimize token efficiency and architecture support. **Claude Code** and **Copilot CLI** focus heavily on the desktop session experience, Remote Control, and OAuth authentication flows. **OpenCode** distinguishes itself with a focus on "decision models" and signal handling for TUI performance.
*   **Pain Point Severity:** **Codex** users face the most acute "capacity anxiety," where subscription tiers are threatened by model throttling. **Claude Code** users face the most acute "regression" pain, where recent updates (Dec 5th) actively break core workflows (Amazon/AWS). **OpenCode** users deal with the most platform-specific architectural debt (Kubernetes file watcher deadlocks, Windows PTY locks).

### 5. Community Momentum & Maturity
*   **Most Active:** **OpenAI Codex** and **Qwen Code** demonstrate the highest activity velocity, with 10+ issues and PRs merged daily, reflecting a "move fast and break things" approach to CLI development.
*   **Rapidly Iterating:** **Gemini CLI** is actively pushing nightly builds (v0.73.0) and addressing architectural debt (MCP headers, tool-scope logic), suggesting a healthy, evolving project.
*   **Mature & Stable:** **Anthropic Claude Code** and **OpenCode** have stabilized their release cycles. While they have significant active user bases and issue queues, the lack of new versions in the last 24 hours indicates a focus on polishing existing functionality rather than churning releases.

### 6. Trend Signals
*   **The "Safety vs. Utility" Tradeoff:** The most consistent theme across digests is the friction between aggressive safety filters (blocking Amazon, cyber_policy interruptions) and developer needs for uninterrupted workflows. Tools are responding with more granular controls (timeouts, auto-allow lists) rather than blanket restrictions.
*   **CI/CD as a First-Class Concern:** For Qwen Code and OpenAI Codex, CI pipeline stability (#18342, #18258) is a primary blocker for development, suggesting that the quality of the tooling is being judged as much on its reliability as on its coding capability.
*   **Granular Token & Context Billing:** The inability to see sub-agent token consumption (#106025 Claude Code, #63466 Codex) is a universal pain point. The industry trend is moving toward "cost-aware" tooling where users can set hard limits and visibility boundaries to prevent runaway costs in managed agent modes.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
**Data as of 2026-12-06 | Source: github.com/anthropics/skills**

---

### 1. Top Skills Ranking

The following 8 Skills (PRs) have generated the most community discussion (comments) in the past quarter, reflecting areas of active development and refinement.

| Rank | PR # | Title & Link | Author | Created | Status | Discussion Highlights |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | **[#1742](https://github.com/anthropics/skills/pull/1742)** | fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers | Kuldeeep18 | 2026-09-08 | **Open** | Critical migration fix for MCP v2. Renames `streamablehttp_client` to `streamable_http_client` and reconfigures custom headers via `create_mcp_http_client`. Community notes this resolves breaking changes in the latest MCP ecosystem. |
| **2** | **[#1298](https://github.com/anthropics/skills/pull/1298)** | fix(skill-creator): isolate trigger evals and handle Windows and runtime failures | MartinCajiao | 2026-06-10 | **Open** | Addresses false positives in skill trigger evaluation. Fixes `select()` pipe failures on Windows and ensures runtime errors don't incorrectly mark skills as non-triggers. Highlighted as blocking reliable skill validation. |
| **3** | **[#1245](https://github.com/anthropics/skills/pull/1245)** | Add notion-spec-to-implementation and quantitative-resume-auditor skills | mrdesouzaphd-cmyk | 2026-06-02 | **Open** | Introduces two new Skills: one for breaking down Notion product specs into implementation tasks, and another for auditing resume quantitative claims. Represents expansion into document transformation and analysis. |
| **4** | **[#1980](https://github.com/anthropics/skills/pull/1980)** | webapp-testing: avoid shell=True in with_server.py | Pcmhacker-piro | 2026-10-06 | **Open** | Security fix removing `shell=True` from `with_server.py` to prevent command injection (CWE-78) risks when spawning server commands. Awaiting merge to close the security gap. |
| **5** | **[#1771](https://github.com/anthropics/skills/pull/1771)** | feat(skills): add proofcore-contract-auditor for smart contract notarization | ProofCore-Protocol | 2026-09-15 | **Open** | New Skill for Web3 developers performing static analysis of Solidity/Rust smart contracts and anchoring audit proofs to the TON Blockchain. Reflects community growth into blockchain/security domains. |
| **6** | **[#1975](https://github.com/anthropics/skills/pull/1975)** | pptx: reject --cols below 1 in thumbnail.py | gerardrecinto | 2026-10-06 | **Open** | Argparse validation fix preventing `--cols 0` or negative values from causing post-render `ValueError`. Simple UX hardening for PPTX thumbnail generation. |
| **7** | **[#1730](https://github.com/anthropics/skills/pull/1730)** | fix(academy-guide): replace dead academy.claude.com/resources URLs | GISWLH | 2026-09-06 | **Open** | Replaces two dead `academy.claude.com/resources` URLs with the canonical Academy library URL (HTTP 200). Documentation maintenance task. |
| **8** | **[#1703](https://github.com/anthropics/skills/pull/1703)** | Add md2video-audio skill | 70v-Yoyo | 2026-09-01 | **Open** | Adds `md2video-audio`, a zero-cost skill converting Markdown to MP4 videos with human-like voiceovers via Marp. Expands creative media generation capabilities. |

---

### 2. Community Demand Trends

Analysis of open Issues reveals the community's most-anticipated Skill directions:

*   **Workflow Automation & Reliability:** Issue #1298 (trigger eval isolation) and #1980 (security hardening) indicate a strong demand for more robust, "production-ready" Skills that handle edge cases, Windows compatibility, and security sandboxing.
*   **Cross-Platform & Ecosystem Integration:** PR #1742 (MCP v2 support) and the recurring theme in Issue #492 (trust boundary abuse) show the community prioritizing Skills that integrate seamlessly with external toolchains (MCP, SSH, HPC) while maintaining security boundaries.
*   **Specialized Domain Expansion:** The influx of new Skills (#1245, #1771, #1703) demonstrates demand for domain-specific automation: Notion productivity, blockchain contract auditing, and Markdown-to-video media generation.
*   **Developer Experience:** Issues #1143 (account management) and #228 (org-wide sharing) alongside PR #1681 (skill-creator fixes) highlight a need for better tooling, sharing mechanics, and account lifecycle management to lower the barrier to Skill adoption.

---

### 3. High-Potential Pending Skills

These active-comment PRs are highly likely to be merged soon, pending final review:

*   **#1975 (pptx thumbnail validation):** A narrow but necessary fix to prevent runtime errors. Low friction, high certainty of merge.
*   **#1730 (dead URL replacement):** Documentation hygiene. Essential for users following Academy links; merge is expected.
*   **#1997 (YAML frontmatter parsing):** Fixes a subtle bug in skill metadata parsing that could cause description errors. Critical for skill discovery and optimization; likely to be addressed.
*   **#1976 (element_discovery.py corrections):** Fixes reporting of `<textarea>` and `<select>` elements in web UI testing. Improves reliability of webapp-testing Skill; merge pending.

---

### 4. Skills Ecosystem Insight

The community's most concentrated demand at the Skills level is **robust workflow automation and security hardening**. While new domain-specific Skills (blockchain, media, docs) are being actively contributed, the highest engagement is currently focused on stabilizing the existing ecosystem—fixing trigger evaluations, migrating to new library versions (MCP v2), and closing security gaps (shell injection). The community is prioritizing reliability and integration over pure feature expansion at this stage.

---

Here is the Claude Code community digest for 2026-12-06.

### Today's Highlights
The community is currently grappling with a significant regression affecting Chrome integration: starting December 5th, Claude in Chrome began blocking all Amazon domains (`amazon.com`, `kdp.amazon.com`, `sellercentral.amazon.com.br`) with "not allowed due to safety restrictions," breaking workflows for KDP reports and AWS Console access. Concurrently, the Remote Control feature for desktop sessions is experiencing stability issues, with `/clear` commands inadvertently turning off Remote Control on SSH connections. These issues represent the most urgent stability and compatibility concerns facing users today.

### Releases
No new versions were released in the last 24 hours.

### Hot Issues (Top 10)

1.  **#114233 / #114273: Amazon.com blocked in Chrome** – A regression since Dec 5th blocks all of amazon.com (Ads, KDP, product pages) with safety restrictions. With 85 comments and 75 upvotes, this is the highest-activity issue, indicating a widespread and urgent breakage of the primary browsing use case.
    *   *Link:* [Issue #114233](https://github.com/anthropics/claude-code/issues/114233)
2.  **#13843: Share conversation context from Claude.ai to Claude Code** – A long-standing enhancement request (33 comments, 142 upvotes) to bridge the gap between the web and desktop experiences, allowing context sharing for ongoing projects.
    *   *Link:* [Issue #13843](https://github.com/anthropics/claude-code/issues/13843)
3.  **#43454: apply-seccomp fails on Linux** – A sandbox regression preventing the application of seccomp filters on Linux, blocking tool execution. 31 comments, 60 upvotes.
    *   *Link:* [Issue #43454](https://github.com/anthropics/claude-code/issues/43454)
4.  **#107077: Cowork cloud sessions in deprecated mode** – Plugin hooks and slash commands fail to run in "deprecated mode," rendering cloud workspaces partially functional. 18 comments.
    *   *Link:* [Issue #107077](https://github.com/anthropics/claude-code/issues/107077)
5.  **#111743: Max plan usage limit reset removal** – Users report that unexpired limits covering Claude Code usage are removed without redemption, affecting 3+ accounts with no support path. 14 comments.
    *   *Link:* [Issue #111743](https://github.com/anthropics/claude-code/issues/111743)
6.  **#103056: Sign-in fails post-CAPTCHA** – A persistent auth bug where sign-in fails with "Couldn't complete sign-in" immediately after CAPTCHA, affecting both CLI and Desktop. 12 comments.
    *   *Link:* [Issue #103056](https://github.com/anthropics/claude-code/issues/103056)
7.  **#106025: Per-subagent token visibility** – A feature request highlighting that multi-agent runs consume vast tokens (98% of a 2.4B limit) without visibility on context limits. 10 comments, 2 upvotes.
    *   *Link:* [Issue #106025](https://github.com/anthropics/claude-code/issues/106025)
8.  **#65858: Native VSCode in-session text search** – A long-requested feature for a Ctrl+F within the current conversation in the VSCode extension. 9 comments, 17 upvotes.
    *   *Link:* [Issue #65858](https://github.com/anthropics/claude-code/issues/65858)
9.  **#92698: Auto-allow RFC 6761 TLDs (.test, .localhost)** – A permissions enhancement to auto-reserve loopback TDs in the desktop browser preview, avoiding manual overrides. 8 comments, 9 upvotes.
    *   *Link:* [Issue #92698](https://github.com/anthropics/claude-code/issues/92698)
10. **#81832: macOS sleep inhibitor SIGKILL** – A regression where the sleep inhibitor kills the `caffeinate` process before replacing it, causing mid-task sleep. 10 comments, 9 upvotes.
    *   *Link:* [Issue #81832](https://github.com/anthropics/claude-code/issues/81832)

### Key PR Progress (Top 10)

*   **#112684 [CLOSED]** – The sweep now posts stale notices when adding labels and marks at most 100 issues per run. This is an operational improvement for community health management.

### Feature Request Trends
Analysis of the issue queue reveals three primary feature demand directions:
1.  **Cross-Platform Context Persistence:** Users strongly desire seamless migration of conversation context between Claude.ai and Claude Code (#13843), alongside mentions routing documents back to sessions with repo context (#114330).
2.  **Granular Tool & Token Control:** There is significant demand for visibility into sub-agent token consumption and per-subagent limits (#106025), as well as default timeouts and liveness checks to prevent silent stalls during background work (#114345).
3.  **Browser & Permission Automation:** A recurring theme is the need for automated permission management, specifically auto-allowing loopback domains (.test/.localhost) for local development previews (#92698) and pre-approving computer-use apps for unattended sessions (#86649).

### Developer Pain Points
*   **Chrome Amazon Blockage:** The most acute pain point is the unannounced safety restriction blocking all Amazon domains in Chrome since Dec 5th, breaking KDP, AWS Console, and e-commerce workflows without clear configuration paths to whitelist these domains.
*   **Remote Control Instability:** The `/clear` command actively disrupts the Remote Control feature on SSH sessions, forcing users to re-enable connectivity, which hinders headless and remote development workflows.
*   **Linux Sandbox Barriers:** Linux users face fundamental sandbox restrictions where `/dev/null` placeholders break essential tools like `nix` and `git add -A`, rendering the sandbox non-functional for package management and version control.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest
**Generated:** 2026-12-06 | **Source:** openai/codex

## 1. Today's Highlights
The Codex ecosystem continues its rapid alpha iteration with 13 new `0.176.0-alpha` builds released today, while the community grapples with persistent rate-limit issues affecting Pro subscribers. A notable wave of closed PRs focuses on TUI stability and settings tooling, though significant user-facing bugs around model capacity and sandbox behavior persist.

## 2. Releases
**13 new alpha releases** pushed today (v0.176.0-alpha.24 through alpha.18), continuing the 0.176.0 development cycle. These frequent incremental builds suggest active development on the underlying CLI and TUI components, though no major user-facing changes are detailed in the release titles alone.

## 3. Hot Issues (Top 10)

| Issue | Why It Matters | Community Reaction |
| :--- | :--- | :--- |
| **[#58530](https://github.com/openai/codex/issues/58530)** | Requests preservation of ChatGPT High and Codex/Work access for Plus subscribers under new rate limits. | 96 comments, 128 👍. High community concern over subscription value. |
| **[#65771](https://github.com/openai/codex/issues/65771)** | Pro account effectively unusable for over a week; 302–371s retry waits on gpt-6.2-sol/astra/luna. | 5 comments, 2 👍. Illustrates the real-world impact of capacity throttling. |
| **[#65956](https://github.com/openai/codex/issues/65956)** | Repeated safety checks blocking legitimate SaaS QA; models withhold responses to functional tests. | 3 comments. Highlights friction between safety systems and developer workflows. |
| **[#65943](https://github.com/openai/codex/issues/65943)** | Pro 500 account shows "at capacity" at 38% usage with 301–374s backoffs. | 2 comments. Raises questions about quota reporting accuracy. |
| **[#65309](https://github.com/openai/codex/issues/65309)** | Repeated `cyber_policy` interruptions during C++ debugging; halts execution. | 5 comments. Disrupts low-latency development feedback loops. |
| **[#63466](https://github.com/openai/codex/issues/63466)** | Behavioral regressions in GPT-6.2 Astra/Sol; unreliable execution requiring excessive supervision. | 20 comments, 14 👍. Indicates a potential quality regression in newer models. |
| **[#62967](https://github.com/openai/codex/issues/62967)** | macOS Desktop ignores network access settings, forcing `CODEX_SANDBOX_NETWORK_DISABLED=1`. | 31 comments, 9 👍. Breaks expected sandbox isolation behavior. |
| **[#43337](https://github.com/openai/codex/issues/43337)** | Account-specific capacity errors despite fully available weekly allowance. | 82 comments, 6 👍. Long-standing issue with inconsistent rate-limit states. |
| **[#64251](https://github.com/openai/codex/issues/64251)** | Missing inline edited-files summary and diff after recent desktop update. | 3 comments, 4 👍. UI regression affecting file-change review workflows. |
| **[#65349](https://github.com/openai/codex/issues/65349)** | Windows app sign-in fails with `persist_failed` error; credentials not saved locally. | 3 comments, 1 👍. Authentication breakdown on the primary desktop platform. |

## 4. Key PR Progress (Top 10)
*Closely focused on TUI stability, settings tooling, and build infrastructure.*

| PR | Summary |
| :--- | :--- |
| **[#65982](https://github.com/openai/codex/pull/65982)** | Makes settings update example task-specific, passing changes to `codex_settings__update` beyond just subagent limits. |
| **[#65973](https://github.com/openai/codex/pull/65973)** | Honors model-required Daybreak access in the TUI, fixing display inconsistencies for limited-access models. |
| **[#65972](https://github.com/openai/codex/pull/65972)** | Surfaces configurable agent concurrency limit in role instructions for tasks benefiting from parallelism. |
| **[#65952](https://github.com/openai/codex/pull/65952)** | Defers loading `request_user_input` tool when discoverable, reducing prompt clutter on early turns. |
| **[#65950](https://github.com/openai/codex/pull/65950)** | Defers environment details to on-demand lookup, preventing working directories/shells from loading into the prompt upfront. |
| **[#65941](https://github.com/openai/codex/pull/65941)** | Explains failed goal pauses and resumes in the TUI when server errors conflict with client state. |
| **[#65938](https://github.com/openai/codex/pull/65938)** | Preserves unqualified names in goal tool hooks to avoid breaking exact-match hook configurations. |
| **[#65930](https://github.com/openai/codex/pull/65930)** | Stabilizes code mode settings snapshot across Cargo and Bazel builds by recursively sorting JSON keys. |
| **[#65907](https://github.com/openai/codex/pull/65907)** | Lets users save approved subagent limits as defaults, persisting settings across sessions rather than per-session only. |
| **[#65897](https://github.com/openai/codex/pull/65897)** | Lets users adjust subagent concurrency for the current session via `codex_settings__update`. |

## 5. Feature Request Trends
*Analysis of the top 30 issues reveals three dominant demand vectors:*

1.  **Rate-Limit & Quota Management:** A persistent theme across issues #58530, #43337, #65771, #65943, and #65901. Users demand transparent quota tracking, predictable backoff behavior, and the preservation of high-capacity access tiers (ChatGPT High/Codex/Work) for Plus/Pro subscribers. The recurrence of "at capacity" errors despite available quota suggests a need for better state management.
2.  **Safety/Filter Friction:** Issues #65956 and #63466 highlight a growing frustration where aggressive cybersecurity checks are blocking legitimate software QA and functional testing. Developers want safety policies that are context-aware rather than universally restrictive, particularly for agent-mediated QA tasks.
3.  **Sandbox & Environment Control:** Issues #62967 and #65309 point to friction between the sandbox environment and user intent. Requests focus on respecting network access settings, preventing `CreateProcessSecurityEnvironment` failures on Windows, and allowing MCP tool calls without requiring the dangerous `--dangerously-bypass-approvals-and-sandbox` flag.

## 6. Developer Pain Points
*Recurring frustrations extracted from the issue stream:*

*   **Capacity Anxiety:** Pro and 500-tier users report that models (gpt-6.2-sol, gpt-6.2-astra, gpt-6-luna) are frequently "at capacity," with backoff times of 5+ minutes even at low usage (e.g., 38% capacity). This renders accounts "effectively unusable" for daily driver tasks.
*   **Windows Sandbox Instability:** Issues #59941 (CreateProcessSecurityEnvironment failure) and #62301 (Playwright Chrome logon lock) indicate that the Windows sandbox is prone to hard crashes and auth loops that break local command execution and browser automation.
*   **Authentication Persistence:** Windows sign-in failures (#65349) where browser flow completes but credentials are not saved locally (`persist_failed`, os error 1307) force users through re-authentication cycles on every launch.
*   **Model Regression & Supervision:** GPT-6.2 series issues (#63466, #65805, #64083) consistently report behavioral regressions—overengineering, failure to ground UI mockups, and unreliable execution—necessitating heavier human oversight than previous generations.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest
**2026-12-06**

### Today's Highlights
The Gemini CLI ecosystem saw a flurry of activity today, anchored by the nightly release v0.73.0-nightly.20261206.g8ba1fdb29. Alongside the stable release, the team addressed critical sandboxing bugs and pushed forward on AST-aware tooling investigations, signaling a focus on both stability and architectural evolution.

### Releases
*   **v0.73.0-nightly.20261206.g8ba1fdb29**: The latest nightly build was released today. [Full Changelog](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261205.g8ba1fdb29...v0.73.0-nightly.20261206.g8ba1fdb29).

### Hot Issues (Top 10)
1.  **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** (14 comments): A critical bug where the `codebase_investigator` subagent reports `status: "success"` and `GOAL` termination even after hitting `MAX_TURNS`. This masks interruptions and poses a reliability risk for long-running agent workflows.
2.  **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** (9 comments): An enhancement leveraging model bash affinity via Zero-Dependency OS Sandboxing. This aims to let models natively use POSIX tools (`grep`, `sed`, `awk`) for codebase exploration, potentially reducing turn counts.
3.  **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)** (8 comments): A `p1` bug where the generalist agent hangs indefinitely on simple tasks like folder creation. Users report it can hang for over an hour, requiring explicit instructions to avoid sub-agents to resolve.
4.  **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** (7 comments): An EPIC tracking the value of AST-aware file reads, search, and mapping. The goal is to reduce token noise and misaligned reads by precisely reading method bounds with single tool calls.
5.  **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** (7 comments): Users report the model does not utilize custom skills and sub-agents sufficiently on its own, requiring explicit instruction to engage them even for related tasks.
6.  **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)** (5 comments): A bug where the Browser Agent ignores `settings.json` overrides, specifically `maxTurns`, despite the `AgentRegistry` correctly merging these settings at initialization.
7.  **[#20079](https://github.com/google-gemini/gemini-cli/issues/20079)** (5 comments): A symlink issue where `~/.gemini/agents/filename.md` is not recognized as an agent if the file is a symlink, breaking the subagent discovery workflow.
8.  **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)** (3 comments): A `400` error encountered when the CLI has more than 128 tools available, suggesting the tool-scope logic needs to be "smarter" about managing tool count.
9.  **[#22672](https://github.com.google-gemini/gemini-cli/issues/22672)** (3 comments): A feature request to assess and discourage destructive behavior (e.g., `git reset --force`) during complex operations like branch management.
10. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186)** (3 comments): A `p1` bug where the `get-shit-done` output hook causes a crash when the user summary is almost finished printing.

### Key PR Progress (Top 10)
1.  **[#30622](https://github.com/google-gemini/gemini-cli/pull/30622)**: Fix preserves `MCP structuredContent` and reports unsupported-only blocks, ensuring MCP server responses are handled correctly beyond just `response['content']`.
2.  **[#30619](https://github.com/google-gemini/gemini-cli/pull/30619)**: Expands MCP env and header variables in a single pass to fix edge cases where `$` characters in variable values (e.g., passwords) caused double-scanning issues.
3.  **[#30608](https://github.com/google-gemini/gemini-cli/pull/30608)**: Avoids false positives on `/dev/null`, read-only binaries, and `grep -e` in the untrusted command flags tracker, reducing noise for local shell commands.
4.  **[#30609](https://github.com/google-gemini/gemini-cli/pull/30609)**: Propagates non-`ENOENT` errors (e.g., `EACCES`, `EPERM`) during session deletion instead of silently swallowing them.
5.  **[#30610](https://github.com/google-gemini/gemini-cli/pull/30610)**: Adds a convergence backstop for auto-compression to prevent infinite loops when compression barely reduces context size.
6.  **[#30512](https://github.com/google-gemini/gemini-cli/pull/30512)**: Corrects a `null` exit code check in the shell sandbox denial heuristic, fixing crashes for processes killed by signals without captured signal strings.
7.  **[#30507](https://github.com/google-gemini/gemini-cli/pull/30507)**: Documents that stopped tool calls in headless mode (`-p`) may have already taken effect, improving resume reliability.
8.  **[#30504](https://github.com/google-gemini/gemini-cli/pull/30504)**: Forwards `setProtocolVersion` and `sessionId` from `McpComplianceTransport` to fix header propagation issues in MCP communication.
9.  **[#30513](https://github.com/google-gemini/gemini-cli/pull/30513)**: Fixes system settings and policy paths so system defaults and overrides apply correctly alongside user workspace settings.
10. **[#30397](https://github.com/google-gemini/gemini-cli/pull/30397)**: Closed the removal of stale references to the `/shells` command, which was replaced by keybinding-only background controls in a prior update.

### Feature Request Trends
The issue data reveals a strong community demand for **agent intelligence and reliability**. Key themes include:
*   **Sub-Agent Utilization**: Multiple issues (#21968, #22232, #22598) focus on making sub-agents more proactive, visible (via `/chat share`), and easier to manage.
*   **Browser & Interface Stability**: Fixes for the browser agent (#22232, #22267, #21983) and interactive prompts (#22465) are high priority, indicating users are hitting friction points in GUI-dependent workflows.
*   **Tool Management & Sandboxing**: There is significant effort on improving the tool-scope logic to handle >128 tools (#24246) and refining OS sandboxing to leverage model bash affinity without compromising security (#19873).
*   **Context & Token Efficiency**: Initiatives like "Tactful Extraction" (#19561) and AST-aware tools (#22745, #22747) are trending as ways to combat context bloat and improve the quality of codebase reads.

### Developer Pain Points
*   **Agent Hallucination/False Success**: The most frustrating bug currently is #22323, where agents report `GOAL` success prematurely after hitting turn limits, leaving users unaware of interrupted workflows.
*   **Agent Hang/Deadlock**: Issue #21409 represents a severe stability bug where the generalist agent hangs indefinitely on simple actions, often requiring manual intervention or specific prompting to unfreeze.
*   **Configuration Ignorance**: Users are experiencing "silent" failures where `settings.json` overrides (particularly `maxTurns` and sandbox settings) are read at init but ignored or overridden during execution (#22267).
*   **Tool Scaling Limits**: The 128-tool threshold (#24246) acts as a hard ceiling, causing 400 errors that disrupt agents working in large codebases or with rich MCP configurations.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

Here is the GitHub Copilot CLI community digest for 2026-12-06.

### Today's Highlights
The community is currently grappling with significant stability and performance regressions in the latest releases. The most pressing narrative revolves around the `copilot --version` command unconditionally extracting a massive 328MB archive, alongside a resurgence of memory leak issues plaguing AHP-hosted sessions. Furthermore, authentication and MCP (Model Context Protocol) integration remains a friction point, with users reporting failed OAuth discovery and redirect path limitations.

### Releases
No new versions were published in the last 24 hours.

### Hot Issues (Top 10)
1.  **#5685: `copilot --version` massive extraction** (1 comment, 👍: 0) - Criticizes the unconditional extraction of 328MB into the user cache prior to parsing flags, significantly slowing down version checks.
2.  **#5686: Sandbox configuration timeout** (0 comments, 👍: 0) - Reports that new sessions fail with "Timed out applying the Sandbox configuration" following the desktop app update to 1.6.x, rendering the tool unusable for many.
3.  **#5611: Entra sign-in keyboard ignore** (10 comments, 👍: 0) - Details a bug on macOS where the Microsoft Entra sign-in window ignores keyboard input and paste attempts, blocking authentication.
4.  **#5283: Remote environment hosting blocked** (6 comments, 👍: 11) - Highlights that remote access fails for personal Copilot Free accounts despite local settings being enabled, blocking essential workflows.
5.  **#5674: MCP OAuth headers ignored** (1 comment, 👍: 1) - Notes that `headers` from `mcp-config.json` are omitted during OAuth discovery requests, breaking integrations behind API gateways.
6.  **#5676: Custom redirect path for MCP** (1 comment, 👍: 0) - Requests support for custom redirect paths in MCP OAuth with dynamic client registration to accommodate stricter authorization server allow-lists.
7.  **#5666: Persistent reasoning output** (3 comments, 👍: 2) - Asks for the restoration of full, persistent reasoning output rather than limited 2-line rolling summaries for Claude models.
8.  **#5413: Sub-agents and hydrafusion** (1 comment, 👍: 0) - Reports that sub-launched agents cannot run `hydrafusion` or `hydrafusion-max` despite these models being listed as available by the `task` tool.
9.  **#5672: Memory spike telemetry loop** (1 comment, 👍: 0) - Documents a recurring memory spike and `auth_change` telemetry-consent loop when opening AHP-hosted sessions, previously thought resolved in #5577.
10. **#5684: Preserve binary on install failure** (0 comments, 👍: 0) - A pull request fixing a critical installation bug where failed archives overwrite the existing binary, replacing a working install with a partial executable.

### Key PR Progress (Top 10)
*   **#5684: Preserve existing binary when installation fails** - A critical fix ensuring that interrupted or failed archive extractions do not overwrite the existing `$PREFIX/bin/copilot` binary, protecting users from breaking working installations.

### Feature Request Trends
The issue stream reveals a strong demand for **authentication reliability** and **MCP flexibility**. There is a clear desire for improved **reasoning visibility**, with users requesting the return of full verbose outputs over abbreviated summaries. Additionally, there is significant frustration regarding **resource management**, specifically the unchecked extraction of massive binaries and memory leaks during session handling.

### Developer Pain Points
*   **OAuth Friction:** Users are blocked by MCP OAuth configurations that ignore custom headers or restrict redirect paths, particularly those using API gateways or enterprise allow-lists.
*   **Resource Bloat:** The `copilot --version` command triggers a 328MB extraction, and users report uncontrolled memory growth (up to 800MB+) during AHP session usage.
*   **Authentication UX:** macOS Entra sign-in windows failing to register keyboard input creates a non-functional authentication flow, forcing users to rely on less secure or convenient alternatives.
*   **Session Stability:** Recent desktop app updates have introduced "Sandbox configuration" timeouts and session startup failures, disrupting the primary developer workflow.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest - 2026-12-06

## Today's Highlights
December 6th proved to be a major release day for OpenCode, with 13 pull requests merged and several critical infrastructure improvements landing. The team focused on performance optimizations, refactoring core pathways, and addressing platform-specific stability issues. Most notably, a session deadlock bug in Kubernetes environments was identified, and new capabilities around session pausing and website project support were proposed.

## Releases
No new versions were published in the last 24 hours.

## Hot Issues (10 notable)

1. **#15988 - "Retry Now" button for rate limits** (23 comments, 29 👍)  
   Users want a manual override for the rate limit countdown rather than waiting. This highlights frustration with passive rate-limit handling in the Desktop app.

2. **#68608 - Stale background-shell results wake idle sessions after Windows resume** (5 comments)  
   A critical platform bug where waking from sleep causes sessions to restart unexpectedly, potentially losing context or triggering unintended model turns.

3. **#62687 - Event loop deadlock on shared-uid k8s containers** (3 comments)  
   The native file watcher blocks the main thread in k8s environments with overlayfs, requiring `OPENCODE_DISABLE_FILEWATCHER=1` as a workaround.

4. **#67418 - TUI hangs at 100% CPU when plugin reads focused_editor signal** (3 comments, 0 👍)  
   A reactive signal cascade causes the terminal UI to consume full CPU on new sessions, blocking all interaction.

5. **#60107 - Interrupting a session doesn't cancel background shell jobs** (3 comments)  
   Background processes continue running after session interruption, waking the session when they complete—violating user expectations.

6. **#64317 - Orphaned pty shell locks worktree directory on Windows** (3 comments, 1 👍)  
   Closing a worktree session leaves the terminal shell running, preventing directory deletion without a full restart.

7. **#63875 - Feature: Session pause (soft/hard/kill)** (2 comments)  
   The community is requesting a durable pause mechanism that nothing can wake until explicitly resumed, beyond the current `interrupt` functionality.

8. **#68450 - Support Website Projects with Live Preview** (2 comments)  
   Users want full website project support including HTML/CSS/JS preview inside Desktop, with live updates and optional publishing.

9. **#43088 - Make App prompt action shortcuts configurable** (10 comments, 18 👍)  
   While the app has a keyboard shortcuts editor, specific prompt submit/newline/alternate delivery shortcuts remain fixed, limiting power-user customization.

10. **#67533 - Artifact pages cannot query local server** (9 comments)  
    Content Security Policy sandboxing prevents artifact pages from making authenticated requests to the local server, breaking full-text search functionality.

## Key PR Progress (10 important)

1. **#68635 - Skip empty push clear fibers and redundant serialization**  
   Refactors push notification handling to remove unnecessary work with no behavior change.

2. **#68628 - Build shared PluginHost base context once per Location**  
   Extracts `PluginHost.makeFactory` from `make` to avoid repeated context construction.

3. **#68636 - Unify durable Bus commit paths and skip empty dispatch work**  
   Consolidates bus commit logic, reducing ~54 lines with zero API changes.

4. **#68644 - Add a decide tool for decision models in Code Mode**  
   Introduces a new `decide` tool that queries small, cheap models for probability-based decisions instead of text generation.

5. **#68632 - Speed up session search normalization and batch row decoding**  
   Performance improvements to session search that preserve behavior while accelerating query processing.

6. **#68639 - Memoize provider snapshot and integration list by revision**  
   Eliminates redundant SQLite scans and Effect Schema decodes on repeated `Model.get()` calls.

7. **#68643 - Skip word rescanning for non-directory commands and hot-loop slices in shell scan**  
   Hot-path optimizations for shell command parsing and output handling.

8. **#68642 - Share duplicated helpers across image, video, and subagent tools**  
   Extracts common helpers from `image-generate.ts`, `video-generate.ts`, and variant validation to reduce duplication.

9. **#68641 - Replace per-event Match dispatch and forSession binds**  
   Pure refactor of session projection and handle binding, reducing ~92 lines net with no behavioral change.

10. **#67133 - Conditionally wake idle sessions for synthetic input**  
    Adds conditional wake logic: `resume: { ifIdle: true, agent }` allows atomic decision about whether to wake idle sessions.

## Feature Request Trends
The most active feature directions this period center on **session lifecycle control** and **platform adaptability**. Users are demanding a durable `pause` state for sessions (#63875), better interruption handling (#60107), and platform-specific fixes for Windows worktree sessions (#64317) and k8s file watcher deadlocks (#62687). There's also strong interest in **customization**—configurable keyboard shortcuts (#43088) and the ability to manually override rate limits (#15988). On the infrastructure side, the team is actively refactoring core pathways for performance (#68632, #68639, #68641) and unifying duplicate code across tools (#68642, #68640).

## Developer Pain Points
Several recurring frustrations emerge from the issue tracker:
- **Rate limit workflows** feel passive—users want agency to skip countdowns rather than wait blindly.
- **Session interruption** is incomplete; background shell jobs persist and can resurrect interrupted sessions.
- **Platform-specific bugs** disproportionately affect Windows worktree sessions (orphaned PTY shells) and k8s deployments (file watcher deadlocks).
- **Reactive signal cascades** in the TUI can cause 100% CPU hangs when plugins interact with focused_editor signals.
- **Lack of durable pause** means `interrupt` is the only state management option, with no way to truly hold a session in abeyance.

The codebase shows vigorous activity with 13 PRs merged today alone, focusing on refactoring core pathways, improving performance, and adding pragmatic features like the `decide` tool. Infrastructure stability—particularly around file watching, session lifecycle, and platform-specific edge cases—remains the primary area of concern for the community.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

### Qwen Code Community Digest
**Date:** 2026-12-06

#### **Today's Highlights**
The Qwen Code project saw significant activity today with the merging of platform-native binary splitting (PR #19268/#19284) and the introduction of new Linux RISC-V support, improving cross-platform compatibility. Concurrently, the team addressed critical session management stability, closing issues related to transient harness loads and message queue sweeps. However, CI failures persist, with two major E2E test suites (`Main CI` and `tui-parity`) still reporting errors, indicating underlying stability challenges alongside new feature delivery.

#### **Releases**
No new versions were published in the last 24 hours. The project continues to rely on the per-platform native binary splitting initiative (referenced in PRs #19268 and #19284) to optimize package sizes and extend support to architectures like Linux RISC-V 64-bit.

#### **Hot Issues** (Top 10)
1.  **[#19272] Sandbox startup errors print a failure but the process still exits 0** (Created: 2026-12-06)
    *   **Why it matters:** A critical UX/CI blocker where sandbox failures result in exit code 0, causing CI pipelines to report success when the session never actually runs.
    *   **Link:** [Issue #19272](https://github.com/QwenLM/qwen-code/issues/19272)
2.  **[#19279] cli: ToolMessage renders agent-supplied text through the ANSI-only filter** (Created: 2026-12-06)
    *   **Why it matters:** Security and rendering bug where agent-supplied strings (names, descriptions) are filtered through an ANSI parser, potentially leaking control characters or failing to render correctly.
    *   **Link:** [Issue #19279](https://github.com/QwenLM/qwen-code/issues/19279)
3.  **[#19276] Enforce maxTurns for Managed Agent extension subagents** (Created: 2026-12-06)
    *   **Why it matters:** Feature request to honor the `maxTurns` frontmatter for extension subagents, preventing runaway agent execution in managed modes.
    *   **Link:** [Issue #19276](https://github.com/QwenLM/qwen-code/issues/19276)
4.  **[#18342] Main CI failed: E2E Tests — no test identified** (Updated: 2026-12-06, Created: 2026-11-25)
    *   **Why it matters:** The primary CI pipeline is failing due to E2E test identification issues. With 239 comments, this is a long-running stability obstacle for the project.
    *   **Link:** [Issue #18342](https://github.com/QwenLM/qwen-code/issues/18342)
5.  **[#18258] Main CI failed: Managed Agent gate — HostedMonitorRunFaultGatesIT.fg8cProcessCrashesNeverDuplicateOrFabricateOnMySQL** (Updated: 2026-12-06, Created: 2026-11-24)
    *   **Why it matters:** A recurring "Managed Agent gate" failure involving MySQL 8.4 and Java 21 process crashes, blocking managed agent deployments.
    *   **Link:** [Issue #18258](https://github.com/QwenLM/qwen-code/issues/18258)
6.  **[#19229] Scope managed-agent user-message queue sweep to the owning context** (Created: 2026-12-05)
    *   **Why it matters:** Fixes a race condition where user-message queue sweeps were global instead of scoped to the owning context, impacting multi-replica stability.
    *   **Link:** [Issue #19229](https://github.com/QwenLM/qwen-code/issues/19229)
7.  **[#19248] fix(hosted): settle a lost tool batch with durable per-call evidence** (Closed: 2026-12-05)
    *   **Why it matters:** A stability fix for "lost runtime generation," ensuring pending executions are accounted for during takeover recovery.
    *   **Link:** [PR #19248](https://github.com/QwenLM/qwen-code/pull/19248)
8.  **[#19239] fix(core): harden sub-agent transcript file permissions** (Closed: 2026-12-05)
    *   **Why it matters:** Hardens security by ensuring sub-agent transcript files are created with owner-only permissions, preventing credential exposure from umask issues.
    *   **Link:** [PR #19239](https://github.com/QwenLM/qwen-code/pull/19239)
9.  **[#19205] Main CI failed: tui-parity — installed/npm-opentui.test.ts** (Updated: 2026-12-06, Created: 2026-12-04)
    *   **Why it matters:** Another CI failure in the TUI parity suite, specifically related to npm/OpenTUI installations, adding to the project's current CI instability.
    *   **Link:** [Issue #19205](https://github.com/QwenLM/qwen-code/issues/19205)
10. **[#19274] perf(core): commit Hosted model requests without re-parsing them** (Closed: 2026-12-06)
    *   **Why it matters:** Performance improvement that commits model requests as snapshots without re-parsing, reducing CPU overhead per model round in the Hosted Harness.
    *   **Link:** [PR #19274](https://github.com/QwenLM/qwen-code/pull/19274)

#### **Key PR Progress** (Top 10)
1.  **[#19268] feat(release): split vendored native binaries into per-platform optional packages** (Opened: 2026-12-06)
    *   **Summary:** Splits `ripgrep`, `session-scan`, and `landlock-run` from the universal npm package into five per-platform optional dependencies (e.g., `@qwen-code/native-linux-x64`).
2.  **[#19284] feat(release): add linux-riscv64 native package for session-scan** (Opened: 2026-12-06)
    *   **Summary:** Adds Linux RISC-V 64-bit support for the `session-scan` helper, including specific `O_NOFOLLOW | O_NONBLOCK` open flags.
3.  **[#19282] fix(cli): format MCP progress as a human-readable label** (Opened: 2026-12-06)
    *   **Summary:** Re-renders MCP progress notifications through a shared formatter for both Ink and OpenTUI, displaying clamped/rounded percentages.
4.  **[#19283] fix(web-shell): sort the split-view picker by the sidebar mode** (Opened: 2026-12-06)
    *   **Summary:** The "Split View + Add session" picker now respects the sidebar's "Sort by" mode, re-reading from storage on open.
5.  **[#19280] [review/self-reported] feat(managed-agent): enforce maxTurns for extension subagents** (Opened: 2026-12-06)
    *   **Summary:** Enforces the `maxTurns` frontmatter limit for extension subagents during compilation, applying it as a model-round limit in the Hosted Harness.
6.  **[#19258] [review/self-reported] feat(serve,sdk): add opt-in pre-dispatch sub-session preparation seam** (Opened: 2026-12-05)
    *   **Summary:** Introduces an opt-in handshake for pre-dispatch preparation of newly spawned sub-sessions alongside runtime tool server management.
7.  **[#19257] [review/self-reported] fix(serve): bound permission waits on unattached sub-sessions** (Opened: 2026-12-05)
    *   **Summary:** Adds a configurable timeout for model-driven sub-sessions requesting tool permission without an attached client; the permission auto-denies after the timeout.
8.  **[#19247] fix(managed-agent): bound transient harness load waits to a fresh readiness window** (Closed: 2026-12-05)
    *   **Summary:** Bounds transient Harness load waits to a readiness window, preventing indefinite retries once the ordinary budget is spent.
9.  **[#19245] [scope/web-shell, area: managed] feat(web-shell): show session hooks in the managed sidebar** (Closed: 2026-12-05)
    *   **Summary:** Adds a read-only "Hooks" entry to the per-session actions menu in the managed WebShell, gated by the `hooks` capability.
10. **[#19281] fix(core): make App invocations fail safe on replay by structure** (Opened: 2026-12-06)
    *   **Summary:** Updates `canSafelyReplay()` to return `false` for App-boundary invocations and adds a behavioral test routing through `handleReconnectOnError`.

#### **Feature Request Trends**
Analysis of the issue queue reveals a strong focus on **Managed Agent stability and granular control**. The most requested directions include:
*   **Session Isolation & Recovery:** Significant activity around "bound session isolation" (Issues #17408, #17247) and recovery paths for sessions stuck in `RECOVERY_BLOCKED` (#17383). There is a clear demand for better handling of external runtime termination and workspace isolation conflicts.
*   **Sub-Agent Governance:** Multiple requests (#19276, #19280) to enforce `maxTurns` frontmatter for extension subagents, indicating a need for resource bounding and preventing runaway agent loops in managed deployments.
*   **CI/CD Stability:** A recurring theme of CI failures (Issues #18342, #18258, #19205). While not a "feature" per se, the volume of "needs-triage" and "bug" labels on CI failures suggests a developer pain point regarding pipeline reliability across different environments (MySQL, Java, TUI).
*   **Cross-Platform Support:** The recent release-focused PRs (#19268, #19284) highlight a trend toward formalizing native binary distribution to support obscure architectures (RISC-V) and reducing the universal package footprint.

#### **Developer Pain Points**
*   **Unreliable CI Pipelines:** The most prominent pain point is the series of persistent CI failures. With `#18342` (E2E Tests) and `#18258` (Managed Agent gate) having hundreds of comments and still being open, developers are blocked from merging confidently. The `tui-parity` failure (#19205) further disrupts the testing workflow.
*   **Sandbox Exit Codes:** Issue `#19272` highlights a frustrating UX bug where sandbox startup failures result in exit code 0, masking errors in CI/CD scripts that rely on exit codes to determine success.
*   **Complex Session Management:** The "Managed Agent" area is heavily active with issues concerning `RECOVERY_BLOCKED` states, transient harness loads, and message queue sweeps. Developers report that the logic for handling bound sessions, external workspaces, and runtime termination is complex and prone to leaving sessions in inconsistent states.
*   **Permission & Security Hardening:** While security PRs like #19239 are being merged, the underlying issue of umask-derived file modes exposing credentials in transcript files (#18874) remains a frequent source of configuration friction.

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