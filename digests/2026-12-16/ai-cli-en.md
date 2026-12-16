# AI CLI Tools Community Digest 2026-12-16

> Generated: 2026-12-16 11:36 UTC | Tools covered: 10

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

# Cross-Tool AI CLI Ecosystem Analysis
## 2026-12-16 Community Digest

### 1. Ecosystem Overview
The AI CLI tools ecosystem in mid-December 2026 reflects a maturation phase characterized by shifting focus from raw capability expansion to reliability, transparency, and platform stability. While all major tools released updates this cycle, the predominant community discourse has shifted from feature requests to debugging usage limits, sandbox stability, and model guardrail false positives. A notable industry trend is the emergence of "headless/CLI pricing clarity" as a distinct concern, driven by enterprises seeking predictable budgeting for agentic workflows. The landscape is dominated by three active heavyweights—Claude Code, OpenAI Codex, and Gemini CLI—while several niche tools show reduced activity, suggesting a market consolidating around the most robust integrations.

### 2. Activity Comparison

| Tool | Issues (Top 10) | PRs Merged (Top 10) | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | **10** (Highest volume; dominated by usage limit scrutiny and safeguard false positives) | 1 (Documentation/frontend matter fix) | v2.1.348 released; active nightly/beta cycle |
| **OpenAI Codex** | **10** (Focused on GPT-6.x transition issues, sandbox bugs, and "at capacity" errors) | 10 (Infrastructure, sandbox config, and model default fixes) | Multiple pre-release/alpha builds; stable v0.178.0 released |
| **Gemini CLI** | **10** (Stability focus; MCP discovery hangs, sandbox env vars, browser resilience) | 10 (Security hardening, env var fixes, crash bugs) | v0.76.0-nightly released; stable v0.76.0 pending |
| **OpenCode** | **10** (Desktop stability, PATH inheritance, tool call parsing) | 20 (Extensive desktop fixes, gateway model discovery shipped) | No new version; rapid patch cycle on existing release |
| **Qwen Code** | **10** (Agent tool naming, session compaction, CI stability) | 20 (PR detail card actions, session management fixes) | v0.30.3 released; nightly builds active |
| **DeepSeek TUI** | **9** (Windows git.exe explosion, `prune_context` dispatchability) | 10 (Windows fixes, dependency bumps, tool suggestion fixes) | v0.10.5 recent; stabilization PRs critical for production |
| **Copilot CLI** | **10** (Windows auth, model retirement, credential manager) | 0 (Last merge 24h prior; focused on v1.0.128 service release) | v1.0.128 released; low merge velocity today |
| **Kimi Code** | **0** | **0** | No activity |
| **Grok Build** | **0** | **0** | No activity |
| **Pi** | **0** | **0** | No activity |

### 3. Shared Feature Directions
*   **Granular Usage Transparency & Budgeting:** Across Claude Code, OpenAI Codex, and Gemini CLI, there is intense demand for dynamic weekly windows, safe-checkpoint allowances, and headless CLI pricing clarity. Users are frustrated by opaque quota consumption and upgrading tiers failing to reflect promised limits.
*   **Safety Guardrail False Positives:** A ubiquitous pain point. Claude Code ([#63751](#), [#117677](#)), OpenAI Codex ([#63939](#)), Gemini CLI ([#22672](#)), and OpenCode ([#71576](#)) all report models incorrectly blocking legitimate technical work (passwords, genealogy, debugging, image attachments).
*   **Tool Catalog/Runtime Alignment:** DeepSeek TUI ([#7770](#), [#7810](#)) and Qwen Code ([#18999](#)) highlight the critical gap between tool discoverability and actual dispatchability, specifically regarding `prune_context` and `edit_file` naming mismatches.
*   **Cross-Platform Environment & Sandbox Stability:** OpenAI Codex (Windows secondary folders, browser blocks), Gemini CLI (MCP discovery hangs, `$VAR` expansion), and DeepSeek TUI (300+ `git.exe` processes on Windows) share a focus on stabilizing the execution environment, particularly on Windows and within sandboxes.

### 4. Differentiation Analysis
*   **Claude Code** targets power users and enterprises heavily invested in the Anthropic ecosystem. Its current pain points are uniquely centered on **billing integrity and account stability** (instant limit exhaustion, account disabling post-payment), reflecting a monetization maturity phase.
*   **OpenAI Codex** is positioned as the universal SDK, grappling with the transition to new model families (GPT-6.x). Its issues are heavily weighted toward **sandbox configuration and model transition stability**, with a significant user base on Windows facing regression bugs post-upgrade.
*   **Gemini CLI** distinguishes itself with a strong focus on **MCP (Model Context Protocol) integration and sandbox security**. The community is actively hardening extension integrity and fixing environment variable leaks, reflecting Google's emphasis on enterprise-grade tooling and secure-by-default architectures.
*   **OpenCode** serves as a highly customizable, desktop-first interface (often embedded in editors like VS Code). Its differentiation lies in **UI/UX stability and provider parsing**. The high volume of PRs (20) indicates a team rapidly iterating on "invisible" bugs—desktop state, PATH inheritance, and tool serialization—that directly impact daily developer productivity.
*   **Qwen Code** and **DeepSeek TUI** represent niche but active segments. Qwen Code focuses on **session lifecycle management and CI stability** for managed services. DeepSeek TUI is uniquely focused on **Windows runtime governance**, addressing the fundamental instability of spawning `git.exe` and context pruning in that environment.

### 5. Community Momentum & Maturity
*   **Most Active:** **OpenCode** and **Qwen Code** lead in PR merge velocity (20 each), indicating rapid patch cycles and active maintenance cycles. **Gemini CLI** also shows strong momentum with 10 merged PRs focused on stability hardening.
*   **Rapidly Iterating:** **Claude Code** has the highest issue count (10, with deep community threads) but a low PR count (1), suggesting a community in "debugging and feedback" mode rather than solution-implementation mode, likely due to the high-stakes usage limit scrutiny.
*   **Maturing/Stabilizing:** **OpenAI Codex** and **DeepSeek TUI** are in a phase of addressing regressions from major version transitions (GPT-6.x) and Windows stabilization, respectively. **Copilot CLI** shows low merge activity today, indicating the release of v1.0.128 has shifted focus to service-side maintenance.
*   **Stagnant:** **Kimi Code**, **Grok Build**, and **Pi** show no activity in the last 24 hours, indicating these tools are either in dormant phases, experiencing development pauses, or have lower community engagement.

### 6. Trend Signals for Developers
*   **The "Pricing vs. Quota" Crisis:** The most critical industry signal is the erosion of trust in usage-based pricing. Across Claude Code and OpenAI Codex, users report a disconnect between subscription tiers (Max 20x, Pro) and actual limit consumption. Developers should anticipate a near-term industry shift toward **predictable subscription tiers** or **transparent, itemized usage APIs** to replace the current rolling weekly quota models.
*   **Safety as a First-Class Developer Experience Problem:** False positive safeguards are no longer just "model bugs"; they are UX blockers. The consensus across all active tools is that guardrails need "permission-gated opt-ins" and better diagnostics (request IDs, policy categories). Future tooling will likely prioritize **configurable safety taxonomies** over blanket filters.
*   **Environment Parity as a Competitive Moat:** The sheer volume of Windows-specific bugs (sandbox profiles, `git.exe` processes, credential managers) versus macOS/Linux issues suggests that achieving parity across operating systems is a major engineering challenge and a key differentiator for early adopters. Tools that solve "headless" or "cross-platform" execution reliably will capture the enterprise market.
*   **MCP and Agent Orchestration:** The focus on Model Context Protocol (MCP) in Gemini CLI and Copilot CLI, alongside "skill" management in Claude Code and Qwen Code, signals that the next wave of CLI evolution is not just about single-turn completion, but about **persistent agent sessions, tool inheritance, and cross-session context management**.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
**Data as of: 2026-12-16**  
**Source:** `anthropics/skills` GitHub Repository

---

## 1. Top Skills Ranking (Most Discussed PRs)

The following 8 Skills generated the most community discussion (by PR count), reflecting active development focus areas.

| # | PR | Author | Created | Status | Comments | 👍 | Summary |
|---|-----|--------|---------|--------|----------|-----|---------|
| **1** | **[#1742](https://github.com/anthropics/skills/pull/1742)** | Kuldeeep18 | 2026-09-08 | **OPEN** | undefined | 0 | Fixes MCP `streamable_http_client` rename and custom headers support for `mcp>=2.0.0`. Critical infrastructure update for modern MCP server compatibility. |
| **2** | **[#1298](https://github.com/anthropics/skills/pull/1298)** | MartinCajiao | 2026-06-10 | **OPEN** | undefined | 0 | Isolates trigger evals, handles Windows subprocess failures, and prevents unrelated tools from breaking skill scans. Reliability fix for skill evaluation pipelines. |
| **3** | **[#1245](https://github.com/anthropics/skills/pull/1245)** | mrdesouzaphd-cmyk | 2026-06-02 | **OPEN** | undefined | 0 | Adds `notion-spec-to-implementation` and `quantitative-resume-auditor` skills. New productivity skills for document transformation and resume optimization. |
| **4** | **[#525](https://github.com/anthropics/skills/pull/525)** | kitao | 2026-03-05 | **OPEN** | undefined | 0 | Adds `pyxel` skill for retro game development in Python. Covers 2D games, Pyxel Cube, pixel art, animated sprites, and tilemaps. |
| **5** | **[#1980](https://github.com/anthropics/skills/pull/1980)** | Pcmhacker-piro | 2026-10-06 | **OPEN** | undefined | 0 | Fixes `shell=True` usage in `webapp-testing` to prevent command injection (CWE-78) in `with_server.py`. Security hardening. |
| **6** | **[#1975](https://github.com/anthropics/skills/pull/1975)** | gerardrecinto | 2026-10-06 | **OPEN** | undefined | 0 | `pptx` skill rejects `--cols` below 1 in `thumbnail.py`, erroring out upfront instead of after LibreOffice render. Polish/UX fix. |
| **7** | **[#1771](https://github.com/anthropics/skills/pull/1771)** | ProofCore-Protocol | 2026-09-15 | **OPEN** | undefined | 0 | Adds `proofcore-contract-auditor` skill for Web3 developers. Performs static analysis of Solidity/Rust smart contracts and anchors audit proofs to TON Blockchain. |
| **8** | **[#1734](https://github.com/anthropics/skills/pull/1734)** | rohitjain25 | 2026-09-06 | **OPEN** | undefined | 0 | Detects orphaned docx comments. Utility skill for document cleanup. |

> **Note:** Comment counts are currently `undefined` in the dataset, but PR volume and recency indicate high community engagement. All listed PRs are **OPEN** as of the reporting date.

---

## 2. Community Demand Trends (From Issues)

Analysis of open Issues reveals the community’s most-anticipated Skill directions and platform concerns.

| Trend | Representative Issues | Insight |
|-------|----------------------|---------|
| **Security & Trust** | #492 (Community skills under `anthropic/` namespace), #1143 (Account email change) | Users are concerned about impersonation and platform account management. Trust and control are top priorities. |
| **Skill Sharing & Collaboration** | #228 (Org-wide skill sharing), #189 (Duplicate skills from plugin overlap) | Demand for easier organization-wide skill distribution and deduplication across `document-skills` and `example-skills`. |
| **Evaluation & Reliability** | #556 (`run_eval.py` 0% trigger rate), #1352 (Parallel workers cross-match UUIDs), #1385 (Reasoning Quality Gate Pipeline) | Persistent technical hurdles in skill trigger evaluation and parallel execution. The community is actively debugging the "trigger rate" problem. |
| **Documentation & Workflow** | #1997 (YAML frontmatter parsing), #2064 (theme-factory description clarity), #1487 (token exhaustion in `claude-api` skill) | Improved metadata handling, clearer skill descriptions, and context window management are actively requested. |
| **Cross-Platform & Compatibility** | #1298 (Windows subprocess failures), #1120 (Windows `AF_UNIX` socket crash), #1980 (shell=True security) | Windows support and sandbox compatibility remain a significant development focus. |

**Most-anticipated Skill categories:** Workflow automation (trigger reliability), organizational sharing, and security-hardened document/analysis tools.

---

## 3. High-Potential Pending Skills (Active-comment PRs not yet merged)

These Skills have active development PRs and are likely to land soon, based on comment activity and recency.

| PR | Author | Created | Updated | Functionality |
|----|--------|---------|---------|--------------|
| **[#1742](https://github.com/anthropics/skills/pull/1742)** | Kuldeeep18 | 2026-09-08 | 2026-10-08 | MCP `streamable_http_client` rename and custom headers support (mcp>=2.0.0) |
| **[#1298](https://github.com/anthropics/skills/pull/1298)** | MartinCajiao | 2026-06-10 | 2026-09-16 | Trigger eval isolation, Windows subprocess handling, runtime failure isolation |
| **[#1997](https://github.com/anthropics/skills/pull/1997)** | BichengWang | 2026-10-10 | 2026-10-19 | YAML frontmatter scalar parsing fix for skill-creator |
| **[#1975](https://github.com/anthropics/skills/pull/1975)** | gerardrecinto | 2026-10-06 | 2026-12-12 | `pptx` `--cols` validation upfront error |
| **[#1977](https://github.com/anthropics/skills/pull/1977)** | gerardrecinto | 2026-10-06 | 2026-10-18 | `algorithmical-art` `wrapAround()` modulo fix for negatives |
| **[#1976](https://github.com/anthropics/skills/pull/1976)** | gerardrecinto | 2026-10-06 | 2026-10-18 | `webapp-testing` element_discovery.py textarea/select reporting |
| **[#1796](https://github.com/anthropics/skills/pull/1796)** | rioyu123 | 2026-09-20 | 2026-12-12 | Skill packaging: exclude output archive from packaging |
| **[#1681](https://github.com/anthropics/skills/pull/1681)** | Kuldeeep18 | 2026-08-27 | 2026-11-19 | `skill-creator`: direct execution of `package_skill.py` and path updates |

> All listed PRs are **OPEN** and represent active contributions from the community. Merging timelines depend on maintainer review and dependency updates.

---

## 4. Skills Ecosystem Insight

The Claude Code Skills community is currently concentrated on **infrastructure reliability and security hardening**—particularly around skill trigger evaluation, Windows/multi-platform compatibility, and trust boundaries. While new Skill categories (game dev, Web3, document transformation) are emerging, the most urgent community demand is fixing the evaluation pipeline so skills reliably trigger, scale across platforms, and respect user trust boundaries.

---

Here is the Claude Code community digest for 2026-12-16.

### **Today's Highlights**
The Claude Code v2.1.348 release introduced significant UI enhancements, including `attachments` support in `UserPromptSubmit` hooks and new keyboard shortcuts (`Shift+Left` and `Ctrl+]`) for text selection and link opening. However, the community is currently dominated by intense scrutiny of usage limits, with multiple reports of subscriptions rapidly depleting quotas despite low activity.

### **Releases**
*   **v2.1.348**: Key changes include adding `attachments` (image/file paths) to the input of `UserPromptSubmit` hooks and introducing keyboard shortcuts for text selection (`Shift+Left` at empty prompt) and link opening (`Ctrl+]`).

### **Hot Issues** (Top 10)
1.  **[#16157] Instantly hitting usage limits with Max subscription** (1504 comments) – A critical bug where Max subscribers are exhausting limits instantly, sparking massive community discussion about pricing fairness and API cap integrity.
2.  **[#114233] Claude in Chrome blocks all of amazon.com** (245 comments) – A regression since Dec 5 where Claude refuses every amazon.com address due to "safety restrictions," blocking legitimate web navigation and KDP reports.
3.  **[#5088] Claude Account Disabled After Payment for Claude Code Max 5x Plan** (193 comments) – Users report accounts being disabled immediately after payment, raising serious trust issues regarding the billing and activation flow.
4.  **[#79773] Max 20x upgrade not reflected in weekly limits** (34 comments) – Users upgrading to Max 20x find limits depleting at the old 5x rate, suggesting a possible billing or calculation regression.
5.  **[#78160] Hard block on typing passwords** (27 comments) – A security feature blocking all password entry, even for legitimate developer/test workflows on localhost, prompting requests for permission-gated opt-ins.
6.  **[#102667] Possible Usage Accounting Regression** (25 comments) – Users reporting weekly quotas depleting "much faster than before," with some noting a shift from 10% consumption per 5-hour window to much higher rates.
7.  **[#63751] AUP/cyber-safeguard false positives on legitimate hardening** (21 comments) – "Session-level contamination" where one false positive block taints the entire subsequent session, disrupting workflow continuity.
8.  **[#116550] Abnormally Fast Usage Limit Consumption on $200 Subscriptions** (19 comments) – Users on $200 plans report significantly faster limit consumption compared to historical norms, requesting investigation.
9.  **[#115816] SMS two-step verification locks users out** (9 comments) – A verification flow bug where users receive "Something went wrong" and "Too many attempts" messages with no code sent, locking them out entirely.
10. **[#117677] False positive: [bio] safeguard stops genealogy work** (2 comments) – The [bio] safeguard flagging legitimate genealogy/history requests on Opus 5.5, reflecting ongoing guardrail false positive issues.

### **Key PR Progress**
*   **[#27717] Closed**: docs: Add missing frontmatter fields to command reference – Adds 5 officially documented frontmatter fields (`name`, `user-invocable`, `context`, `agent`, `hooks`) to the plugin-dev reference doc, aligning documentation with the skills specification.

### **Feature Request Trends**
The issue stream reveals a strong demand for **granular cost and usage transparency**. Users are repeatedly requesting:
*   **Dynamic 5-Hour Windows**: A feature request (#117796) for a "Fixed Weekly Usage Budget & Absolute Usage Transparency" to replace the current rolling window system.
*   **Safe-Checkpoint Allowance**: Requests (#117832) for a "Guaranteed Task Completion or Safe-Checkpoint Allowance" to prevent burning weekly allowance on non-critical tasks.
*   **Headless/CLI Pricing Clarity**: Questions (#107106) regarding subscription limits for headless `-p` usage and the `CLAUDE_CODE_ENTRYPOINT` environment variable.

### **Developer Pain Points**
*   **Safeguard False Positives**: A recurring theme is the model's over-aggressive filtering. Whether it's `<ip_reminder>` injections (#95941), `[bio]` safeguards blocking genealogy (#117677), or security classifiers halting antivirus remediation (#111652), developers report legitimate technical work being interrupted.
*   **Usage Limit Instability**: There is significant frustration regarding the predictability of weekly quotas. Users report rapid depletion (Issues #16157, #102667, #116550) and upgrading tiers (#79773) failing to reflect promised limits, creating anxiety around budgeting.
*   **OS-Specific Friction**: Windows users face specific hurdles, including network drive mapping issues (#107259) and screen reader regressions (#117284), while macOS users deal with TUI corruption on resize (#58906) and Chrome web navigation blocks (#114233).

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

**OpenAI Codex Community Digest**
*Generated: 2026-12-16*

### **Today's Highlights**
The Codex ecosystem shows a mix of major client-side feature shifts and persistent backend stability issues. Most notably, new desktop releases default to **GPT-6.3 Astra**, while a surge of "model at capacity" and "context continuity" bugs across Windows and macOS platforms indicates a fragile rollout. Community attention is heavily focused on safety-check false positives and agentic execution regressions following the GPT-6.2 transition.

### **Releases**
*   **rust-v0.180.0-alpha.2 & rust-v0.179.0-alpha.5**: Pre-release builds focusing on infrastructure and model defaults.
*   **rust-v0.178.0**: The stable release introducing **New chats default to GPT-6.3 Astra** for eligible accounts with no model configured. Users can switch models via **Try in this thread** without changing saved defaults. [Release Link](https://github.com/openai/codex/releases/tag/rust-v0.178.0)

### **Hot Issues** (Top 10 by Community Engagement)
1.  **[#60812](https://github.com/openai/codex/issues/60812)** – *Windows Desktop omits secondary project folders from writable roots.* (20 comments) A sandbox configuration bug preventing multi-root project access on Windows 11 26H2.
2.  **[#53912](https://github.com/openai/codex/issues/53912)** – *Windows: primary agent cannot acquire bundled Browser.* (15 comments) Blocks local testing workflows as the browser plugin remains unavailable to the primary agent.
3.  **[#54227](https://github.com/openai/codex/issues/54227)** – *Repeated server_overloaded failures across models for over a month.* (14 comments) A chronic stability issue affecting Pro subscribers since September, with no resolution despite available quota.
4.  **[#39547](https://github.com/openai/codex/issues/39547)** – *Desktop/CLI ownership collision returns HTTP 409, preventing iOS from opening CLI chats.* (13 comments) A cross-platform session ownership collision causing CLI chat lockouts.
5.  **[#63723](https://github.com/openai/codex/issues/63723)** – *GPT-6.2 Severe agentic execution regression: premature turn termination.* (9 comments) A regression reported immediately after switching from GPT-6 to GPT-6.2, rendering multi-step tool use unreliable.
6.  **[#66777](https://github.com/openai/codex/issues/66777)** – *Persistent "Selected model is at capacity" despite available quota.* (8 comments) Users report the error persists even after WebSocket diagnostics confirm available capacity.
7.  **[#63939](https://github.com/openai/codex/issues/63939)** – *GPT-6.2 Sol: Cybersecurity false positives during C++ debugging.* (7 comments) Safety blocks triggering falsely during ordinary debugging sessions, hindering development workflows.
8.  **[#61594](https://github.com/openai/codex/issues/61594)** – *Codex Desktop blocked by usage limit after Reset Card.* (6 comments) Web interface resets correctly, but the Desktop app continues to reject turns showing 100% weekly limit remaining.
9.  **[#68465](https://github.com/openai/codex/issues/68465)** – *CLI model picker mixes spaces and hyphens in GPT display names.* (4 comments) A cosmetic bug in the latest CLI (0.178.0) affecting the model selection interface on Linux.
10. **[#68506](https://github.com/openai/codex/issues/68506)** – *Codex CLI 0.177.1: repeated same-turn compaction with no smaller subsequent request.* (3 comments) A token efficiency regression observed in Astra 6.3 Persistent reasoning sessions.

### **Key PR Progress** (Top 10 by Activity)
1.  **#68515**: Closed. *Generate Seatbelt rules and path bindings together.* Improves Unix socket sandbox configuration by ensuring rules and bindings reference the same parameters.
2.  **#68510**: Closed. *Attribute local image and audio preparation errors to the harness.* Fixes misleading error messages where harness-generated errors were labeled as `user.text`.
3.  **#68507**: Closed. *Upgrade SQLx to 0.9.1 and drop the Git patches.* Resolves SQLite dependency conflicts by utilizing official crates.io versions instead of Git-pinned builds.
4.  **#68505**: Closed. *Run TUI `startup_idle_escape` tests in isolation under nextest.* Improves PTY test reliability by reserving threads to prevent competing test delays.
5.  **#68501**: Closed. *Wake the root agent for hosted replies deferred during a final answer.* Ensures worker replies arriving during root agent streaming are recorded in history and trigger root agent wakeup.
6.  **#68499**: Closed. *Attribute local image and audio wrappers to the harness.* Correctly assigns part kinds and sources for rendered media, preventing user-typed tags from being misinterpreted.
7.  **#68467**: Closed. *Add name filtering and compact responses to `experimentalFeature/list`.* Adds optional `names` filter to reduce payload size when checking specific feature flags.
8.  **#68460**: Closed. *Let `config/read` clients opt out of origin metadata.* Adds `excludeOrigins` parameter for clients only needing effective configuration values.
9.  **#68448**: Closed. *Gate Windows sandbox profile listing on read access.* Prevents the Windows sandbox from unconditionally listing profile contents, mitigating information disclosure risks.
10. **#68439**: Closed. *Avoid sharing violations during Windows sandbox profile ACL updates.* Optimizes ACL updates by following profile redirects and using minimal required rights.

### **Feature Request Trends**
Analysis of the issue queue reveals a strong push for **cross-platform interoperability and session persistence**.
*   **Import/Connector Workflows**: Users are requesting first-class connectors to import ChatGPT transcripts and project histories into Codex (#30636).
*   **Model Configuration Flexibility**: The shift to GPT-6.3 Astra as a default, coupled with reports of false safety blocks and capacity errors, suggests users want finer-grained control over model selection and fallback behaviors.
*   **Safety Policy Transparency**: A recurring demand is for better diagnostics when safety checks block actions, specifically regarding request IDs, policy categories, and review handles (#52095, #63939).

### **Developer Pain Points**
*   **Safety Check False Positives**: GPT-6.2 Sol and standard models are frequently flagging cybersecurity violations during benign activities like C++ debugging, Unity testing, and ordinary code edits, causing workflow interruptions.
*   **Context and Token Management**: Complaints persist regarding "Severe Context Continuity Degradation" and "Abnormal Token Consumption" in GPT-6.2, leading to rapid limit exhaustion and "at capacity" errors even for paying Pro subscribers.
*   **Sandbox and Environment Configuration**: Windows sandbox profiles are causing issues with secondary project folder access and attribute listing, while macOS users face "Slow connection" banners during remote control sessions despite normal connectivity.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest
**Generated on 2026-12-16**  
**Source:** [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

## 1. Today's Highlights
The Gemini CLI ecosystem is active with two point releases and a surge of security hardening. v0.76.0-nightly was released today, incorporating fixes from the v0.75.0 and v0.74.0 stable releases. Critically, two open PRs address urgent reliability and sandbox escape concerns: PR #30835 fixes a silent 10-minute hang on MCP discovery errors, and PR #30860 ensures API version variables are forwarded into execution sandboxes. These changes underscore a focus on stability ahead of the v0.76.0 stable release.

## 2. Releases
**v0.76.0-nightly.20261216.g92fd5619b** (Released today)
*   **Changelog:** Consolidates changes from v0.75.0-preview.0 and v0.74.0.
*   **Key Fixes:**
    *   **web search:** Added a time limit to web search and stopped retries on abort (PR #30415).
    *   **Docker:** Shipped a bundled CLI on a clean multi-stage Node 22 runtime (PR #30416).
*   **Note:** This is a nightly build; stable v0.76.0 is pending.

## 3. Hot Issues (Top 10)
1.  **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** Subagent recovery after MAX_TURNS is reported as GOAL success. *Why it matters:* Masks true agent limits, leading to false completion signals. *Reaction:* 14 comments, community flagging as a critical bug for agent reliability.
2.  **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** Leverage model's bash affinity via Zero-Dependency OS Sandboxing. *Why it matters:* Aims to unlock the native tool-use capabilities of Gemini 3 models while maintaining security. *Reaction:* 9 comments, significant interest in the "zero-dependency" approach.
3.  **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)** Enhance browser_agent resilience: Automatic session takeover and lock recovery. *Why it matters:* Addresses the "fail-fast" strategy that breaks persistent browsing sessions. *Reaction:* 8 comments, requested for complex web workflows.
4.  **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** Assess the impact of AST-aware file reads, search, and mapping. *Why it matters:* Explores if AST-aware tools can reduce token usage and improve precision. *Reaction:* 7 comments, marked as an EPIC for future tooling improvements.
5.  **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** Gemini does not use skills and sub-agents enough. *Why it matters:* User feedback on underutilization of custom capabilities. *Reaction:* 7 comments, anecdotal but widely agreed upon.
6.  **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)** Browser Agent ignores settings.json overrides (e.g., maxTurns). *Why it matters:* Configuration drift renders user settings ineffective. *Reaction:* 5 comments, a recurring frustration with the Browser Agent.
7.  **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** Model frequently creates tmp scripts in random spots. *Why it matters:* Creates workspace clutter and cleanup overhead. *Reaction:* 4 comments, a common "messy workspace" complaint.
8.  **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** Agent should stop/discourage destructive behavior. *Why it matters:* Prevents accidental `git reset --force` or data loss in complex operations. *Reaction:* 4 comments, safety-focused feature request.
9.  **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)** Gemini CLI encounters 400 error with > 128 tools. *Why it matters:* Hard limit on tool count causing agent failures in large repos. *Reaction:* 3 comments, a technical scaling bottleneck.
10. **[#20195](https://github.com/google-gemini/gemini-cli/issues/20195)** [Agents] - Local Subagent - Sprint 1. *Why it matters:* The first step in a roadmap to improve local subagent functionality. *Reaction:* 3 comments, the start of a structured development plan.

## 4. Key PR Progress (Top 10)
1.  **[#30863](https://github.com/google-gemini/gemini-cli/pull/30863)** fix(core,cli): enforce extension content integrity and block unhashed file smuggling. *Status:* Open. *Impact:* Hardens extension security, preventing malicious extensions from bypassing consent or tampering with disk files.
2.  **[#30862](https://github.com/google-gemini/gemini-cli/pull/30862)** fix(cli): clear terminal scrollback buffer on /clear. *Status:* Open. *Impact:* Fixes visual clutter when using the `/clear` command in inline mode.
3.  **[#30861](https://github.com/google-gemini/gemini-cli/pull/30861)** fix(core): preserve relative dedent in edit applyIndentation. *Status:* Open. *Impact:* Improves code edit accuracy when using flexible/regex/fuzzy matching for indentation.
4.  **[#30835](https://github.com/google-gemini/gemini-cli/pull/30835)** fix(core): fail fast on MCP discovery error and separate discovery timeout. *Status:* Open. *Impact:* Critical fix preventing the CLI from hanging silently for 10 minutes on bad MCP JSON-RPC responses.
5.  **[#30860](https://github.com/google-gemini/gemini-cli/pull/30860)** fix(cli): forward GOOGLE_GENAI_API_VERSION into the sandbox. *Status:* Open. *Impact:* Resolves 400 errors when using `GEMINI_SANDBOX` by ensuring API version variables are available inside the sandboxed environment.
6.  **[#30696](https://github.com/google-gemini/gemini-cli/pull/30696)** fix(cli): preserve shell env vars and Windows paths in LaTeX rendering. *Status:* Open. *Impact:* Fixes model prose being corrupted by `$` variables and `$env:` assignments during LaTeX conversion.
7.  **[#30692](https://github.com/google-gemini/gemini-cli/pull/30692)** fix(cli): reject mcp add when unknown flag precedes the command. *Status:* Open. *Impact:* Prevents silent recording of broken MCP servers due to yargs argument parsing quirks.
8.  **[#30691](https://github.com/google-gemini/gemini-cli/pull/30691)** fix(core): preserve agent mcp_servers under overrides and apply tools override. *Status:* Open. *Impact:* Ensures custom MCP server configurations are not silently dropped when agent overrides are applied.
9.  **[#30690](https://github.com/google-gemini/gemini-cli/pull/30690)** fix(cli): preserve $VAR placeholders in other MCP servers on mcp add/remove. *Status:* Open. *Impact:* Critical security/privacy fix preventing `$VAR` placeholders from being expanded and potentially persisted as secrets to disk.
10. **[#30557](https://github.com/google-gemini/gemini-cli/pull/30557)** fix(core): include bounded initial output and tool hint when backgrounding shell. *Status:* Closed. *Impact:* Fixes missing `result.output` in backgrounded shell command `llmContent`, ensuring captured output is preserved.

## 5. Feature Request Trends
Analysis of the 50 active issues reveals three dominant feature directions:
*   **Subagent Intelligence & Control:** A strong demand for better subagent management. Issues #21968, #22601, and #22598 highlight that users want the CLI to *automatically* use skills/sub-agents more effectively, visualize trajectories via `/chat share`, and establish evaluation strategies to measure subagent performance.
*   **Browser & Agent Resilience:** Significant focus on the `browser_agent` (#19873, #22232, #22672). The community is requesting native bash affinity, persistent session recovery, and hard limits on destructive commands (like `git reset --force`) to make the agent safer and more reliable in complex web/terminal environments.
*   **Tooling Scalability & Precision:** Issues #22745, #22747, and #24246 point toward AST-aware tools and better token management. The community is investigating AST-based file reads to reduce token "firehosing" and addressing hard limits on the number of available tools (currently >128 causes 400 errors).

## 6. Developer Pain Points
*   **Context Management:** Recurring complaints about "context rot" and token bloat. The model tends to "firehose" large file reads, and the current `WriteToDo` tool relies on in-context tracking, which fails between sessions. There is a push for "Tactful Extraction" and persistent, per-workspace task tracking (#18836, #18397).
*   **Configuration Drift:** Users report that `settings.json` overrides (particularly `maxTurns` and `approvalMode`) are frequently ignored by specific agents (Browser Agent, AgentRegistry), leading to unexpected behavior and crashes (e.g., #22267, #30819).
*   **MCP & Sandbox Stability:** A cluster of recent PRs and issues (#30835, #30860, #24246) indicate that Model Context Protocol (MCP) integration and Docker/Podman sandboxes are prone to hanging, timeouts, and environment variable leaks, causing significant developer friction during setup and execution.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest
**Date:** 2026-12-16

### 1. Today's Highlights
The Copilot CLI team released version `1.0.128` with significant focus on Agent Plugins integration and multi-format audio support. Key improvements include portable hooks and skills, MCP profiles and extensions support, and the ability to attach WAV, MP3, M4A, WebM, and Ogg recordings to prompts when using GPT-6.3 Astra. Additionally, the release addresses critical session management and model retirement scenarios, including automatic model switching and preventing approval prompt duplication.

### 2. Releases
**v1.0.128-2** (Latest): Added Agent Plugins 1.1 support (portable hooks and skills, MCP profiles and extensions) and audio attachment support for GPT-6.3 Astra. Improved terminal behavior with device policy and alternate screen management.
**v1.0.128-1**: Fixed model retirement switching, shell command sequencing, and duplicate approval prompts in Assisted Permissions.
**v1.0.128-0**: Added organizational model preference configuration and PowerShell performance improvements.
**v1.0.127** (2026-12-15): Fixed inflated context estimates, sandboxed .NET builds with SourceLink, and `copilot --host-environment` persistence.

### 3. Hot Issues (Noteworthy)
1. **[#5771] Windows Entra login fails with AADSTS65002** (1 comment) - Critical authentication bug blocking Microsoft 365 Copilot access on Windows; model retrieval fails due to Graph token mismatch.
2. **[#5591] Windows Credential Manager flood** (4 comments) - OAuth accumulation causes system-wide CredWrite errors, preventing other applications from logging in.
3. **[#5766] Auto/Fusion sessions fall back to retired gpt-5.5** (0 comments) - Free account users encounter immediate failures as the retired model is still referenced in new sessions.
4. **[#5767] deepseek-flash-v4.1-1214 400 error** (0 comments) - Thinking mode API mismatch requiring `content[].thinking` parameter passthrough.
5. **[#5765] MCP doesn't use WebMCP tools** (0 comments) - Feature request for CLI to prioritize WebMCP tool calls over UI clicking on browser-based MCP servers.
6. **[#5770] GitHub Mobile queues prompts, disables steering** (0 comments) - Remote session management issue where prompts queue invisibly and steering becomes unavailable after reopening.
7. **[#5768] Language not reliably fixed to Korean** (0 comments) - Persistent language instructions ignored; assistant responses vary despite explicit Korean requests.
8. **[#5771] Windows Entra login fails with AADSTS65002** (1 comment) - Duplicate authentication issue; model access blocked on Windows platform.
9. **[#5769] Agent Merge doesn't merge PR after approval** (1 comment) - Automation failure; PR remains unmerged despite full readiness and `merge_pr: true` configuration.
10. **[#5473] Windows stale copilot-keychain-chunk credentials** (2 comments) - Credential Manager exhaustion issue where accumulated entries prevent other apps from storing credentials.

### 4. Key PR Progress
*No pull requests were merged in the last 24 hours.*

### 5. Feature Request Trends
*   **MCP Integration Stability**: Requests for better detection of local MCP servers running under CLI (`#2107`) and automatic recovery when access tokens expire (`#5366`).
*   **Authentication Reliability**: Fixes for Windows Entra sign-in input issues (`#5611`, `#5771`) and credential management overflow (`#5591`, `#5473`).
*   **Model & Context Management**: Automatic retirement switching (`v1.0.128-1`), thinking mode parameter support for DeepSeek, and inflated context estimate fixes.
*   **Session & UI Consistency**: Steering persistence during skill-context turns (`#4792`), language instruction reliability (`#5768`), and remote MCP startup notifications (`#568`).

### 6. Developer Pain Points
*   **Windows Authentication Cascade**: Entra sign-in input blindness and credential manager exhaustion create systemic failures across the development environment.
*   **Model Retirement Gaps**: New sessions automatically falling back to deprecated models (`gpt-5.5`) without graceful degradation or user notification.
*   **OAuth Token Management**: Accumulation of persistent credentials in Windows Credential Manager requiring manual cleanup, impacting all applications on the machine.
*   **MCP Tool Prioritization**: Browser/WebMCP servers not utilizing available tools, forcing inefficient UI interaction paths instead of direct tool calls.
*   **Cross-Platform Consistency**: PowerShell startup improvements noted, but Linux/macOS authentication and credential management parity remains an area of active friction.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

**OpenCode Community Digest – 2026-12-16**

### Today's Highlights
A surge of high-priority bug fixes landed today, addressing critical desktop stability, provider parsing, and session management issues. Key wins include a fix for the desktop automations tab stale state, a parser fix for parallel tool calls with reused IDs, and a correction for SHA-256 git snapshot failures. The team also shipped gateway model discovery and resolved several long-standing reproducibility bugs.

### Releases
No new versions were published in the last 24 hours.

### Hot Issues (Top 10)

1.  **[#53914] ACP registered-command streaming bug** – ACP ends streaming before long-running command cycles finish. *Why it matters:* Breaks workflow integration for clients like Zed where execution cycles persist after command submission. *(15 comments, 👍4)*
2.  **[#68861] Gateway subq-savant-1.4-free tool call rejection]** – Input/output validation error on `/chat/completions`. *Why it matters:* Blocks basic tool use for free-tier users on a popular model. *(7 comments, 👍2)*
3.  **[#70716] macOS Desktop PATH inheritance issue]** – Server plugin subprocesses miss user PATH entries. *Why it matters:* User-installed tools (git hooks, `bun`, etc.) fail to execute from the shell tool. *(5 comments)*
4.  **[#68310] Desktop stale CLI after Nix rebuild]** – Desktop reuses a stale staged CLI binary. *Why it matters:* Causes version confusion and incorrect behavior after same-version Nix rebuilds. *(4 comments)*
5.  **[#71307] Deleted session tabs as "Unknown Session"]** – Tabs persist forever in the strip. *Why it matters:* Clutters UI and causes repeated 404 requests on startup. *(4 comments)*
6.  **[#71576] Image attachment rejected despite model support]** – Vision model rejects pasted images locally. *Why it matters:* Hinders multimodal workflows even when the provider claims support. *(4 comments, 👍0)*
7.  **[#71658] OpenAI-compatible Chat merges parallel tool calls]** – Parser picks slot from `index` before `id`. *Why it matters:* Corrupts tool call arguments when providers send parallel calls at `index: 0` with new `ids`. *(2 comments)*
8.  **[#71657] Anthropic/Bedrock tool calls without `input]`** – `input` is `undefined`, causing JSON drops. *Why it matters:* Breaks tool call serialization for these providers. *(2 comments)*
9.  **[#71644] deepseek-v4.1-flash-fast 400 error on large bodies]** – Requests over ~48 KiB fail with EOF boundary error. *Why it matters:* Blocks large code context or multi-file generation workflows. *(2 comments)*
10. **[#71676] Snapshot fails in SHA-256 git repositories]** – Snapshot store is SHA-1, borrows SHA-256 objects. *Why it matters:* Snapshots completely fail in modern git repos using SHA-256. *(1 comment)*

### Key PR Progress (Top 20)

| PR | Title | Impact |
| :--- | :--- | :--- |
| **[#71672]** fix(desktop): refresh automations tab and command cache live | Closes #71006 | Fixes stale Automations tab after creation. |
| **[#71674]** fix(desktop): synthesize fresh currentEvent timestamp for macOS CEF OSR | Closes #70360 | Prevents embedded browser tab crashes (exit code 5). |
| **[#71670]** fix(desktop): probe Nushell login shell env and frame probe output | Closes #70716, #67777 | Fixes PATH probing for login shells. |
| **[#71673]** fix(desktop): fingerprint staged bundled CLI directory | Closes #68310 | Prevents stale CLI reuse after Nix rebuilds. |
| **[#71671]** fix(desktop): add JSON filter to session export save dialog | Closes #67048 | Adds `.json` extension to exported session files. |
| **[#71669]** fix(desktop): prune tabs of deleted sessions | Closes #71307 | Removes "Unknown Session" tabs from the strip. |
| **[#71274]** docs(desktop): point dev download links at opencode.ai/update | Closes #71272 | Updates Rune dev build links to new domain. |
| **[#71667]** fix(cli): isolate managed service configuration | Closes #71666 | Prevents config overrides from leaking between service sessions. |
| **[#71661]** feat(core): expose LSP runtime to plugins | New feature | Adds plugin-facing LSP runtime via `ctx.lsp`. |
| **[#71656]** fix(desktop): reveal generic tool inputs and output | UX fix | Generic tools now show inputs/outputs in timeline card. |
| **[#71665]** fix(core): omit template contents from webfetch text | Closes #64068 | Excludes HTML template contents from webfetch output. |
| **[#71664]** fix(ai): start a new Chat tool call when a new id reuses an index | Closes #71658 | Fixes parallel tool call merging bug. |
| **[#71652]** refactor(core): use shared discovery for LiteLLM | Refactor | Aligns built-in LiteLLM plugin with gateway discovery. |
| **[#71654]** feat(desktop): show running image and video jobs in activity capsule | New feature | Visual indicator for background generate_image/video jobs. |
| **[#71662]** fix(ai): send `{}` for undefined tool call input | Closes #71657 | Sends empty JSON object instead of dropping `input` key. |
| **[#71651]** fix(desktop): apply remembered model speed on new sessions | Closes #71645 | New sessions now respect the last picked speed setting. |
| **[#71648]** feat(tui): show running image and video jobs in the composer | New feature | TUI shows progress for background generation jobs. |
| **[#70812]** chore: update nix hashes | Maintenance | Updates Nix fixed-output hashes for the latest build. |
| **[#71655]** feat(core): ship gateway model discovery | New feature | Ships model discovery; removes `gateway_discovery` feature flag. |

### Feature Request Trends
The dominant theme this cycle is **desktop stability and UI consistency**. Issues repeatedly request: fixing stale UI state (automations tab, session tabs, speed settings), improving environment probe accuracy (PATH/MOTD), and ensuring configuration isolation for managed services. On the provider side, there is significant activity around **tool call serialization**—specifically handling undefined inputs, parallel call merging, and free-tier validation errors. Additionally, there is a clear push for **better visibility of background jobs** (image/video generation) within the UI, moving from "silent" background tasks to visible progress indicators.

### Developer Pain Points
1.  **Stale State Persistence:** Desktop UI elements (automations, session tabs, speed settings) frequently fail to update or remember user preferences across sessions, requiring restarts or manual edits.
2.  **Provider Parsing Inconsistencies:** The team is actively fixing edge cases in tool call parsing across multiple providers (OpenAI-compatible, Anthropic, Bedrock, DeepSeek), specifically around `index` vs `id` prioritization and `undefined` input handling.
3.  **Cross-Platform Environment Probes:** macOS and Linux desktop probes inherit incomplete `PATH` variables or merge `MOTD` text into environment variables, breaking tool execution (e.g., git hooks, `bun`).
4.  **Configuration Leakage:** Managed services can inherit temporary configuration overrides (e.g., `OPENCODE_CONFIG_DIR`) from the spawning process, leading to unexpected instruction injection.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

**Qwen Code Community Digest – 2026-12-16**

---

### **Today's Highlights**
The community saw two significant releases today. **v0.30.3** landed with targeted UI enhancements to session PR workflows, including "Update branch" and "Dismiss requested changes" actions on detail cards, plus auto-compaction of pending sessions. Simultaneously, **v0.30.2** introduced a critical bugfix ensuring goal verifier feedback is retained for rejected completions, alongside the "Care Mode" accessibility preset. A nightly build (20261215) also propagated the PR detail card updates. These updates reflect an ongoing focus on session stability and workflow polish.

### **Releases**
*   **v0.30.3**: Released today. Key changes include session PR detail cards gaining "Update branch" and "Dismiss requested changes" actions, and the introduction of single-PR refresh in the conversation header. Sessions now auto-compact once and retry pending operations.
*   **v0.30.2**: Released. Highlights include retention of goal verifier feedback until it reaches the model (so rejected completions keep their reason), and the addition of a one-click "Care Mode" preset with high-contrast colors.
*   **v0.30.2-preview.0 & Nightly (20261215)**: Preview and nightly builds bundling CLI v0.30.3 and v0.30.2 respectively, containing the PR detail card fixes.

### **Hot Issues (Top 10)**
1.  **#18999**: Agents repeatedly attempting to use the non-existent tool `edit_file`. This bug accounts for 0.2% of failed tool calls and highlights a naming discrepancy (`edit` vs `edit_file`) that breaks agent workflows.
2.  **#20334**: Main CI failure in `server-default-bridge-wiring.test.ts`. A provisional status indicating the test may already be covered by a newer push, but requires verification to confirm the failure is resolved.
3.  **#20923**: Request to pin combined severity-floor and HTTP 422 anchor-recovery index mapping. A follow-up test hardening PR (#20838) to ensure regression stability for comment-only submissions.
4.  **#20926**: Feature request to reduce redundant `FOR UPDATE` locks in `managed-agent-server`. Aimed at improving database performance and concurrency without altering public APIs.
5.  **#20892**: Feature request to archive deferred follow-up items from PR #20641, specifically ledger compaction concurrency, `ACP archivedAt`, and Arabic i18n tracking.
6.  **#15251**: Fleet Shepherd Dashboard. A bot-maintained status dashboard showing scan-signal age and dispatch metrics, currently showing 9m age with 0 dispatches.
7.  **#20914**: Feature to improve mobile Live Voice reachability and + menu layout. Focuses on promoting the Live Voice action to the top of the mobile composer drawer for better accessibility.
8.  **#20876**: Feature to add a reload banner to Web Shell when the daemon version outdates the client. Ensures users are aware of version mismatches in real-time.
9.  **#20837**: Feature to suggest continuing long tasks in a new chat after every ten successful summaries. Aims to manage context length and improve UX for extended sessions.
10. **#20421**: Fix for superseding orphan restart-recovery rows. Resolves issues where interrupted tasks were permanently stuck in the Web Shell review panel with no execution or clear options.

### **Key PR Progress (Top 20)**
*   **#20924**: Fix to omit `submitted_prompt` for OpenTUI recalled or unknown-provenance input. Aligns the pipeline with the `UserPromptSubmit` provenance contract for chat history and stash recalls.
*   **#20773**: Fix for manual chat compression retries and API error surfacing. Provides bounded retries for `/compress` and diagnostic reasons when compression fails upstream.
*   **#20566**: Feature to rebuild `!` command result cards in Web Shell. Consolidates three disconnected fragments into a single structured card that streams output in place.
*   **#20612**: Feature adding a read-only "Fork to Managed" workflow for local dual-track fused mode. Allows carrying a Local daemon session into a new Managed session without full-history migration.
*   **#20876**: Feature adding a reload banner for outdated daemon versions in Web Shell. Detection covers both open tabs and stale caches.
*   **#20916**: Feature to restore a single compact model trigger button in the composer toolbar, removing split desktop effort triggers for a unified UI.
*   **#20754**: Closed PR summarizing completed shell results and folding repeated polls. Improves clarity of terminal output history.
*   **#20818**: Fix filtering leaked task-notification XML from streamed assistant text. Strips internal XML envelopes while preserving surrounding prose.
*   **#20421**: Fix superseding orphan restart-recovery rows. Resolves stuck tasks in the Web Shell review panel by recognizing single-session FIFO execution.
*   **#20913**: Feature to configure `serve.maxSubSessionDepth` (1-100) in project workspaces. Controls nesting depth for `create_sub_session` calls, checking parent chain metadata.

### **Feature Request Trends**
The issue stream this week reveals a strong shift toward **workflow resilience and session management**. Developers are actively requesting mechanisms to handle version mismatches ( #20876, #20913), improve the reliability of agent tool usage ( #18999 ), and manage the lifecycle of long-running tasks ( #20837, #20421 ). There is also a clear trend toward **accessibility and mobile optimization**, with "Care Mode" and improved Live Voice layouts prioritizing user comfort and reachability on smaller devices. Finally, **CI stability** remains a persistent concern, with several issues (#20334, #20805) focused on reducing false alarms and lock contention in the server infrastructure.

### **Developer Pain Points**
*   **Agent Tool Naming**: The persistent issue of agents calling `edit_file` instead of `edit` causes frequent, unnecessary failures (0.2% of calls), indicating a need for better tool aliasing or documentation.
*   **Session State Persistence**: Users report tasks getting "permanently stuck" in restart-recovery panels (#20421, #20892), suggesting the session archive and compaction logic needs more robust error handling.
*   **Version Synchronization**: The Web Shell experiencing out-of-date daemon versions creates friction, requiring manual refreshes or visible banners to alert the user.
*   **CI Noise**: Recurrent CI failures related to bridge wiring and lock contention (#20334, #20805) disrupt developer workflows and create "alert fatigue" among maintainers.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI Community Digest
**Generated:** 2026-12-16  
**Source:** github.com/Hmbown/DeepSeek-TUI

---

## 1. Today's Highlights

The DeepSeek TUI community shows intense activity around Windows stability and tool orchestration. A critical Windows bug (#7809) reveals 300+ concurrent `git.exe` processes saturating CPU during open sessions, while PR #7801 enforces blocking tool hooks for ACP turns to prevent uncontrolled file modifications. The most pressing technical debate centers on `prune_context` discoverability versus dispatchability, with two open issues (#7770, #7810) exposing a fundamental mismatch between tool catalog presentation and actual runtime availability.

---

## 2. Releases

No new versions released in the last 24 hours. The most recent release remains v0.10.5, with Windows stabilization PRs (#7804, #7801) qualifying that build for production deployment.

---

## 3. Hot Issues (10 Notable)

| Issue | Why It Matters | Community Reaction |
|-------|---------------|-------------------|
| [**#7770**](https://github.com/codewhale-hq/codewhale/issues/7770) `prune_context` discoverable but never dispatchable | Highlights a critical UX failure where tools appear available but cannot be invoked, breaking model-tool coordination. | 4 comments analyzing the loader/runner state disagreement; users report identical "Tool not available" errors despite catalog listing. |
| [**#7809**](https://github.com/codewhale-hq/codewhale/issues/7809) 300+ concurrent git.exe child processes on Windows | Causes complete desktop unresponsibility; represents a fundamental session stability regression on Windows platforms. | 1 comment from SparkofSpike detailing the CPU saturation event that froze mouse input until child processes were killed. |
| [**#7812**](https://github.com/codewhale-hq/codewhale/issues/7812) v0.10.5 answers single request multiple times | Reveals a reasoning loop regression where models re-derive plans on every step, duplicating work and increasing costs. | 0 comments but marks the first reported bug in the 0.10.5 release series. |
| [**#7810**](https://github.com/codewhale-hq/codewhale/issues/7810) `prune_context` has no opt-out and is not cache-safe | Exposes a design gap where context pruning is advertised but lacks user control and breaks caching semantics. | 0 comments; concerns about model being forced to use a tool with no escape hatch. |
| [**#7808**](https://github.com/codewhale-hq/codewhale/issues/7808) Preview which messages `/purge` will remove | Addresses nondeterministic purge behavior where identical conversations lose different message counts across runs. | 2 comments discussing acknowledgement removal patterns in repeated short conversations. |
| [**#7811**](https://github.com/codewhale-hq/codewhale/issues/7811) security sweep 2026-12-16 | Documents the security assessment cycle; notes GitHub API credential limitations prevented full alert visibility. | 0 comments; serves as an operational transparency record. |
| [**#7804**](https://github.com/codewhale-hq/codewhale/pull/7804) Windows fixes for 0.10.5: plugin snapshots, PowerShell off PATH, Python checker | Critical stability fixes for the latest release on Windows Server 2022, addressing read-only snapshot ACL issues. | Closed with no comments; represents production-readiness validation. |
| [**#7801**](https://github.com/codewhale-hq/codewhale/pull/7801) fix(runtime): enforce blocking tool hooks for ACP turns | Implements workspace-bound thread hook executors to prevent uncontrolled tool calls during ACP turns, enhancing file modification safety. | Closed; addresses tool call governance at the runtime level. |
| [**#7797**](https://github.com/codewhale-hq/codewhale/pull/7797) fix(engine): avoid self-referential tool suggestions | Fixes a diagnostic issue where blocked tools were suggested back to models as recovery paths, creating feedback loops. | Closed; improves suggestion algorithm precision. |
| [**#7773**](https://github.com/codewhale-hq/codewhale/pull/7773) chore(deps): bump dtolnay/rust-toolchain from 1.100.0 to 1.120.0 | Dependency update enabling newer Rust features and performance improvements. | Closed; routine maintenance keeping the toolchain current. |

---

## 4. Key PR Progress (10 Important)

| PR | Feature/Fix | Impact |
|----|-------------|--------|
| [**#7805**](https://github.com/codewhale-hq/codewhale/pull/7805) fix(tui): distinguish skills history from catalog previews | Reports active parent `skills_context` history separately from static skill previews, improving diagnostic clarity about live session state. | Closed; resolves confusion between available tools and actual session capabilities. |
| [**#7799**](https://github.com/codewhale-hq/codewhale/pull/7799) fix(engine): preserve parent tool controls in child sessions | Children inherit parent feature/tool controls; `[features] shell_tool = false` removes shell registration for both parent and child. | Closed; ensures consistent tool governance across session hierarchies. |
| [**#7804**](https://github.com/codewhale-hq/codewhale/pull/7804) Windows fixes for 0.10.5: plugin snapshots, PowerShell off PATH, Python checker | Retires read-only snapshot ACL issues; fixes Desktop teardown failures; addresses PowerShell/Python PATH detection. | Closed; critical for Windows production deployment of v0.10.5. |
| [**#7801**](https://github.com/codewhale-hq/codewhale/pull/7801) fix(runtime): enforce blocking tool hooks for ACP turns | ACP turn specs receive workspace-bound thread hook executor; blocking `tool_call_before` hooks can refuse calls before file changes occur. | Closed; enhances runtime tool call governance. |
| [**#7800**](https://github.com/codewhale-hq/codewhale/pull/7800) [area:localization, lang:zh] docs(zh_hans): cover desktop app and bring 19 pages up to date | Updates 19 Chinese documentation pages; addresses terminology inconsistencies (named→named, Runtime→运行时). | Closed; improves non-English user experience. |
| [**#7797**](https://github.com/codewhale-hq/codewhale/pull/7797) fix(engine): avoid self-referential tool suggestions | Excludes exact case-insensitive catalog matches from fuzzy tool-name suggestions; blocked tools won't be suggested as recovery paths. | Closed; prevents suggestion loops. |
| [**#7773**](https://github.com/codewhale-hq/codewhale/pull/7773) chore(deps): bump dtolnay/rust-toolchain from 1.100.0 to 1.120.0 | Updates Rust toolchain from 1.100.0 to 1.120.0, enabling newer language features and optimizations. | Closed; routine dependency maintenance. |
| [**#7764**](https://github.com/codewhale-hq/codewhale/pull/7764) feat(session): conversation-scoped session roles | Introduces session roles (e.g., "code reviewer", "implementer") injected into cache-stable constitution prefix for conversation lifetime. | Open; represents a significant conversational identity feature. |
| [**#7683**](https://github.com/codewhale-hq/codewhale/pull/7683) chore(deps): bump codewhale-hq/Codewhale from 836ba652729f526d1727ebde7f66c3caf5656184 to c3330dc3c43cce3bb9417f6ded8af6933a607441 | Major dependency update with associated changelog sourcing. | Closed; keeps package dependencies current. |
| [**#7644**](https://github.com/codewhale-hq/codewhale/pull/7644) bump gt from 2.22.4 to 2.28.5 in /web | Updates web frontend dependency `gt` to 2.28.5 with patch-level improvements. | Closed; frontend dependency maintenance. |

---

## 5. Feature Request Trends

The issue data reveals three distinct feature direction clusters:

1. **Tool Discovery & Control (4+ issues)**
   - `prune_context` opt-out mechanisms and cache-safety (#7770, #7810)
   - Tool suggestion transparency and blocking policies (#7797)
   - Conversation-scoped session roles for identity injection (#7764)

2. **Windows Stability & Runtime Governance (3+ issues)**
   - Concurrent `git.exe` process explosion (#7809)
   - Blocking tool hooks for ACP turn safety (#7801)
   - Plugin snapshot ACL management (#7804)

3. **Diagnostic & UX Transparency (2+ issues)**
   - Predictable `/purge` behavior with conversation history (#7808)
   - Separation of skills history from static previews (#7805)
   - Self-referential tool suggestion avoidance (#7797)

The dominant theme is **runtime-tool alignment**—ensuring that what the model discovers in the catalog is actually dispatchable, with particular emphasis on Windows environment stability and user control over context management.

---

## 6. Developer Pain Points

| Pain Point | Frequency | Evidence |
|------------|-----------|----------|
| **Tool catalog/model mismatch** | Very High | Issues #7770 and #7810 both center on `prune_context` being discoverable but undispatchable, creating model frustration when tools listed in prompts cannot execute. |
| **Windows session stability** | High | Issue #7809 reports 300+ concurrent `git.exe` processes saturating CPU, making the desktop unusable—a reproducible regression in session management. |
| **Unpredictable context pruning** | High | Issue #7808 demonstrates that identical conversations lose different message counts across purge runs, undermining deterministic session management. |
| **Lack of tool opt-outs** | Medium-High | Issue #7810 exposes that `prune_context` has no opt-out and is not cache-safe, forcing model usage of a tool users cannot control. |
| **Reasoning loop regressions** | Medium | Issue #7812 documents v0.10.5 answering single requests multiple times with re-derived plans on every step, increasing operational costs. |

**Summary:** The community is currently confronting a convergence of three failure modes: tool availability mismatches between catalog and runtime, Windows-specific session stability regressions, and deterministic context management failures. The most critical path forward appears to be aligning tool discoverability with actual dispatch capability, particularly for context management operations like `prune_context`.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*