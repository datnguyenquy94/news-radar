# AI CLI Tools Community Digest 2026-12-26

> Generated: 2026-12-26 05:31 UTC | Tools covered: 10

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
The 2026-12-26 community digest reveals a mature but heterogeneous AI developer tools landscape. The ecosystem is currently experiencing a convergence of stability crises and feature maturation, where established players (Claude Code, OpenAI Codex) grapple with critical regressions and billing transparency, while newer or specialized tools (Gemini CLI, DeepSeek TUI, Kimi Code) focus on architectural refactoring and multi-provider integration. A common thread across all tools is the tension between powerful automation and user control, specifically regarding context management, quota predictability, and environment resilience.

### 2. Activity Comparison

| Tool | Issues (New/Updated) | PRs Merged/Updated | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 active hot issues (#116934, #120439...) | 1 merged (#54749 - hookify rules) | No new versions; critical bugs exist |
| **OpenAI Codex** | 10 active hot issues (#67784, #70670...) | 0 merged | No new official releases |
| **Gemini CLI** | 10 active hot issues (#22323, #19873...) | 10 merged (cleanup, BOM fixes) | Nightly builds active; no stable release |
| **GitHub Copilot CLI** | 10 noteworthy issues (#5856, #5855...) | 0 updated | v1.0.130-11 released ~24h ago |
| **Kimi Code CLI** | 0 updated issues | 9 PRs tracked (multi-key, model support) | Stable v1.x; no new release |
| **OpenCode** | 10 active hot issues (#76259, #51497...) | 10 merged (plugin fixes, desktop UI) | No new releases |
| **Pi** | 10 active hot issues (#7885, #3200...) | N/A (ReDoS fix in v1.12.0) | v1.12.0 released today |
| **Qwen Code** | 10 noteworthy issues (#22540, #21246...) | 20 PRs tracked (session mgmt, API) | Bun AOT Preview v0.31.1 prerelease |
| **DeepSeek TUI** | 10 active hot issues (#7921, #7923...) | 10 merged (refactoring, perf) | No new versions |
| **Grok Build** | 0 activity | 0 activity | No activity |

### 3. Shared Feature Directions
*   **Context & Cost Management:** Across Claude Code, OpenAI Codex, and Pi, there is intense demand for granular cost controls and caps to prevent runaway context growth and unpredictable billing. Users seek "grace periods" for holiday/free-tier limits (#Claude Code #120439) and quota transparency (#OpenAI Codex #67784).
*   **Session & State Reliability:** OpenCode, Gemini CLI, and DeepSeek TUI prioritize session stability. This includes preventing context bloat via incremental compaction (#OpenCode #51497), fixing subagent success-status mismatches (#Gemini CLI #22323), and resolving merge conflict hotspots in large files (#DeepSeek TUI #7921).
*   **Multi-Provider & Key Management:** Kimi Code CLI and Qwen Code are actively expanding provider support (Gemini, DeepSeek, K2 variants) and implementing multi-key rotation with cooldowns to ensure uptime and load balancing.
*   **Environment Resilience:** GitHub Copilot CLI and Pi focus on offline/proxy reliability, addressing NAS hangs and DNS resolution failures that break workflows for enterprise users.

### 4. Differentiation Analysis
*   **Feature Focus:** Claude Code and OpenAI Codex are consumed by immediate stability and "quality-of-life" bugs (Bash bloat, quota drains), indicating a need for polish. In contrast, Gemini CLI, OpenCode, and DeepSeek TUI are in active refactoring phases, reducing file sizes and modularizing code to enable parallel development.
*   **Target Users:** Claude Code and OpenAI Codex target professional developers and power users who rely on these tools for daily coding tasks, making them sensitive to cost and reliability. Kimi Code and Pi appeal to a broader audience seeking multimodal support and cross-provider flexibility. OpenCode and Qwen Code cater to platform builders and those integrating AI into custom workflows.
*   **Technical Approach:** OpenAI Codex and Claude Code operate as centralized cloud services with local CLIs, making them vulnerable to server-side regressions and billing logic bugs. Gemini CLI, OpenCode, and DeepSeek TUI are typically open-source, locally-run frameworks, allowing for rapid iteration on infrastructure (PRs, refactoring) but requiring more user-side setup for features like key management.

### 5. Community Momentum & Maturity
*   **Most Active:** **Claude Code** and **OpenAI Codex** show the highest issue volume, reflecting large user bases and the critical nature of their stability bugs. **Gemini CLI** and **OpenCode** demonstrate high PR activity, indicating strong developer engagement in fixing and refactoring the codebase.
*   **Rapidly Iterating:** **Pi** just shipped v1.12.0 with a ReDoS fix and UI tweaks. **GitHub Copilot CLI** released v1.0.130-11 recently. **Kimi Code** and **Qwen Code** have active PR pipelines introducing new model support and session management features.
*   **Maturing/Stable:** **DeepSeek TUI** and **OpenCode** show signs of "large project syndrome"—strict file size limits acting as blockers, but a clear roadmap of refactoring to address technical debt.

### 6. Trend Signals
*   **The "Context Tax":** Runaway context growth and unpredictable quota consumption are the top industry-wide pain points. The feedback loops between model outputs, tool calls, and token billing are seen as "black boxes," driving demand for diagnostics and caps.
*   **Trust Deficit:** "Silent model routing" and aggressive deadline enforcement (Claude Code holidays) are eroding user trust. Transparency regarding which model is running and how quota is consumed is becoming a competitive necessity.
*   **Refactoring over Features:** Mature tools are shifting energy from adding new models to cleaning up architectural debt (moving functions out of `lib.rs`, fixing BOM encoding). This suggests the industry is moving from "feature races" to "reliability races."
*   **Multi-Provider Aggregation:** Tools like Kimi Code and Qwen Code are positioning themselves as "universal gates," integrating multiple model providers via API keys, signaling a future where the CLI is agnostic to the underlying LLM provider.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

Here is the Claude Code Skills Community Highlights Report.

### **Top Skills Ranking**

The following Pull Requests generated the most community discussion (comments) in the past quarter, reflecting areas of active improvement and feature requests.

**#1742: MCP Builder Streamable HTTP Client Fix**
*   **Functionality:** Fixes compatibility for `mcp>=2.0.0` by renaming `streamablehttp_client` to `streamable_http_client` and updating custom header configuration to use `create_mcp_http_client`.
*   **Discussion Highlights:** Addresses a breaking change in the MCP library version 2, ensuring Skills using MCP servers remain functional. The community focused on the technical migration path from the old to new API.
*   **Status:** **Open** | [GitHub Link](https://github.com/anthropics/skills/pull/1742)

**#1298: Skill-creator Trigger Eval Isolation**
*   **Functionality:** Isolates trigger evaluations to prevent false misses, handles Windows subprocess pipe failures, and isolates runtime failures so they don't halt the skill scanning process.
*   **Discussion Highlights:** Critical for reliability. Commenters discussed the fragility of trigger evaluation across different operating systems and the need for robust error handling to ensure skills are discovered and rated correctly.
*   **Status:** **Open** | [GitHub Link](https://github.com/anthropics/skills/pull/1298)

**#1245: Notion Spec-to-Implementation & Resume Auditor**
*   **Functionality:** Two new Skills added: one transforms Notion product specs into implementation task lists, and another audits quantitative resumes for quality.
*   **Discussion Highlights:** High demand for Skills that bridge documentation and execution. The Notion skill was praised for its utility in product development workflows.
*   **Status:** **Open** | [GitHub Link](https://github.com/anthropics/skills/pull/1245)

**#525: Pyxel Retro Game Development**
*   **Functionality:** Adds a skill for the Pyxel framework, covering 2D game development, pixel art, animated sprites, tilemaps, sound, and input timing.
*   **Discussion Highlights:** A niche but highly excited addition for the game dev community. Discussions centered on the capabilities of Pyxel for rapid prototyping of retro games within Claude Code.
*   **Status:** **Open** | [GitHub Link](https://github.com/anthropics/skills/pull/525)

**#1980: Webapp-Testing Shell Safety**
*   **Functionality:** Removes `shell=True` from `with_server.py` to mitigate command injection risks (CWE-78) when spawning server commands.
*   **Discussion Highlights:** A security-focused PR. The community emphasized the importance of sanitizing inputs and moving away from shell execution patterns to secure the Skill deployment pipeline.
*   **Status:** **Open** | [GitHub Link](https://github.com/anthropics/skills/pull/1980)

---

### **Community Demand Trends**

Analysis of recent Issues reveals a strong shift toward **workflow automation and safety**.

*   **Skill Discovery & Reliability:** Issues #556 and #1352 highlight a critical pain point: the `run_eval.py` mechanism for triggering skills is currently broken (0% trigger rate with workers), leading to frustration and a demand for more robust evaluation pipelines.
*   **Organizational Governance:** Issue #228 requests org-wide skill sharing, indicating that teams want to distribute custom Skills internally without the friction of manual file sharing.
*   **Security Hardening:** Issue #492 regarding "trust boundary abuse" and PR #1980’s removal of `shell=True` show the community prioritizing the security sandboxing of third-party Skills.
*   **Cross-Platform Support:** Issue #1298’s focus on Windows compatibility indicates a demand for Skills that work reliably across diverse developer environments, not just macOS/Linux.

---

### **High-Potential Pending Skills**

These active PRs have significant community comment engagement and are likely to be merged soon, expanding the Skill catalog:

*   **#2211: MCP Builder Evaluation Reporting**
    *   **Why it matters:** Fixes how `agent_loop()` handles incomplete evaluation runs. Instead of crashing or giving false scores, it reports them as incomplete. This is a "low-level" fix that improves the stability of any MCP-based Skill.
*   **#1975: PPTX Thumbnail Generation Fix**
    *   **Why it matters:** A small but user-experience focused fix regarding `--cols` arguments in thumbnail generation, ensuring the tool doesn't crash on edge-case inputs.
*   **#2215: Slack GIF Creator RGB Conversion**
    *   **Why it matters:** Fixes a crash in `add_frame()` when handling numpy arrays, a common scenario in modern Python image processing workflows.

---

### **Skills Ecosystem Insight**

The community's most concentrated demand is **reliable, cross-platform workflow automation with improved security sandboxing.** Users are less interested in flashy new Skills and more focused on fixing the "plumbing"—ensuring Skills trigger correctly, work on Windows, and cannot be exploited for command injection.

---

**Claude Code Community Digest**
*Generated: 2026-12-26*

### 1. Today's Highlights
The community is currently focused on two critical stability and cost issues. First, a severe regression in the VS Code extension (v2.1.346+) causes Bash tool results to balloon 3–7× in size, accelerating context growth by 2.4× per call. Second, a holiday free-tier bug sees limits vanish instantly at the deadline (16:59:59 PT), frustrating users attempting to maximize their December resets. These issues dominate the front page and signal urgent attention needs for the Anthropics team.

### 2. Releases
No new versions were published in the last 24 hours.

### 3. Hot Issues (Top 10)
*   **[#116934] Bash result bloat since v2.1.346** (36 comments, 👍: 60): The most discussed issue currently. Users report that since the VS Code extension update, Bash outputs are massively inflated, rapidly exhausting context windows and driving up costs. Rolling back to v2.1.339 is the only known fix.
*   **[#120439] Holiday ticket disappears at midnight** (27 comments, 👍: 7): A regional timezone bug where 24-day holiday free tickets expire the moment the clock strikes 16:59 JST (11:59 PM PT), despite the stated deadline being 16:59:59. Users feel the "midnight vanishing" is intentional "da mashou" (trickery).
*   **[#120099] Resets disappeared** (26 comments, 👍: 4): A macOS bug where weekly usage limits reset unexpectedly, causing confusion over account status.
*   **[#118276] Context growth 3x faster since 2.1.351** (13 comments, 👍: 1): A regression where long-running Opus sessions see context fill 3x faster due to larger Bash outputs, directly impacting subscription usage.
*   **[#117998] Sudden tool output size increase (post 2026-12-15)** (5 comments, 👍: 1): A post-Dec 15 regression where tool outputs grew significantly, causing context to fill faster even with the same CLI version.
*   **[#120478] Ultra limit reset valid until January disappeared** (6 comments, 👍: 1): Users reporting that "unused limit reset valid until January" labels have vanished from the UI.
*   **[#118244] Headless auditor context bloat** (6 comments, 👍: 0): A report on running Claude Code as a headless auditor, where context and rule sets grow every round without warning, consuming 2.8x the tokens of the audited work.
*   **[#118311] Denied MCP server still injects instructions** (2 comments, 👍: 1): A permissions bypass where denying `mcp__computer-use` in settings still forces the computer-use block (~2.2K tokens) to load.
*   **[#120623] "Reset for free" click consumes two resets** (2 comments, 👍: 0): A UI bug on Desktop where the first click on "Reset for free" does nothing, and the second click immediately consumes another Fable reset at 0% usage.
*   **[#118262] Auto mode "routine re-check" spam** (2 comments, 👍: 0): An auto-mode issue where PreToolUse hook script edits trigger a "routine re-check" on every parallel edit, causing recursive permission denied errors.

### 4. Key PR Progress
*   **[#54749] feat(hookify): load rules from ~/.claude global location** (Closed: 2026-12-25): This merged PR allows users to define `hookify` rules in `~/.claude/hookify.*.local.md` once, applying them across all projects rather than re-creating them in every `.claude` directory. This addresses a major pain point for multi-project developers.

### 5. Feature Request Trends
The issue stream reveals a strong demand for **granular cost and permission controls**.
*   **Context Bloat & Cost Management:** There is a recurring theme of runaway context growth (Issues #116934, #118276, #117998). Users are requesting automatic caps, warnings before context limits are hit, and better diagnostics on *why* output sizes spiked.
*   **Holiday/Free Tier Logic:** Users are frustrated by the unforgiving nature of holiday ticket expiration (#120439) and weekly limit resets (#114215, #120623). Requests focus on "grace periods" or clearer UI indicators of remaining time/usage.
*   **Cross-Project Tooling:** The merged PR #54749 highlights a need for global rule management. Similarly, requests for "Agent teams" in the desktop app (#114140) and the ability for sessions to see each other's Duet sessions (#111432) indicate a desire for better multi-session orchestration and visibility.

### 6. Developer Pain Points
*   **Unpredictable Context Growth:** The most acute pain point. Recent regressions (v2.1.346, v2.1.351) have made Bash outputs volatile, turning normal tool usage into a context window drain. Users feel they have no way to predict token costs per call.
*   **Aggressive Deadline Enforcement:** The holiday ticket and weekly limit systems are perceived as "traps." The strict 16:59:59 PT cutoff, with no buffer or grace period, combined with UI glitches where clicks don't register or double-clicks consume resets, creates significant user friction and distrust in the billing system.
*   **Silent Failures & Opaque State:** Issues like the `@import` skipping in CLAUDE.md (#110857, #86060) and the MCP server permission bypass (#118311) represent a broader frustration: features breaking silently without clear warnings or logs, forcing users to debug the framework rather than their code.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

Here is the OpenAI Codex Community Digest for 2026-12-26.

### **Today's Highlights**
The Codex community is currently grappling with a significant infrastructure crisis. A surge of reports indicates that quota and credit consumption has become wildly erratic, with several users reporting that weekly allowances are depleted within hours rather than days. Compounding this, there is growing evidence of "silent model routing," where subscribers are billed for premium tiers but served older or different models (such as GPT-5.6 Luna), leading to quality drops and billing mismatches. These issues have sparked intense discussion regarding transparency and rate-limit fairness.

### **Releases**
No new official desktop app or CLI releases were published in the last 24 hours.

### **Hot Issues** (Top 10)
1.  **[#67784](https://github.com/openai/codex/issues/67784)** – *Weekly Codex allowance depleted within hours instead of 5–6 days (December 2026)*: This is the flagship issue of the day. Users report their Pro/Plus allowances vanishing in hours, a drastic deviation from the expected 5–6 day lifespan. The community is highly engaged (48 comments) as this represents a fundamental breakdown in the subscription value proposition.
2.  **[#70670](https://github.com/openai/codex/issues/70670)** – *[Deceptive Model Routing / Billing Mismatch] Billed as gpt-6.3-astra (91.2%), silently served gpt-5.6-luna*: A critical transparency issue where users are billed for GPT-6.3-Astra but the model served is GPT-5.6-Luna. With 7 comments, it highlights a severe trust gap between pricing and actual model performance.
3.  **[#69748](https://github.com/openai/codex/issues/69748)** – *Codex subscription models appear to be silently routed to GPT-5.6 Luna since ~Dec 14*: Similar to #70670, this issue tracks the routing shift starting around Dec 14, noting a sharp quality drop regardless of the model selected, while quota still drains at the selected model's rate.
4.  **[#69709](https://github.com/openai/codex/issues/69709)** – *[Bug] GPT-6.3 Astra drains quota ~3x faster than usual — Plus 5-hour limit exhausted almost immediately*: Users on the Plus 5-hour limit report the new GPT-6.3 Astra model consuming credits roughly three times faster than anticipated, exhausting their limits almost immediately.
5.  **[#67539](https://github.com/openai/codex/issues/67539)** – *The massive false-positive cybersecurity flags*: Users are seeing aggressive, false-positive security flags blocking legitimate code generation tasks. This impacts productivity and workflow, though community interest is lower (22 comments, 0 upvotes).
6.  **[#70437](https://github.com/openai/codex/issues/70437)** – *Codex suddenly rejects harmless prompts with invalid_prompt on December 24, 2026*: A sudden safety-check change on Dec 24 began rejecting even harmless prompts. This "policy flag" shift is causing frustration among users trying to complete basic tasks.
7.  **[#70721](https://github.com/openai/codex/issues/70721)** – *GPT-6.3 Astra has become unreliable for professional work*: A veteran user reports two weeks of frustration with the model, citing repeated instruction violations and interference, marking a breaking point for professional reliance on the tool.
8.  **[#70658](https://github.com/openai/codex/issues/70658)** – *[macOS][ChatGPT Work] Queue preference ignored, context usage indicator missing, and local token usage no longer recorded*: Power users report that queue preferences are being ignored, usage indicators are missing, and token tracking has stopped functioning in the ChatGPT Work environment.
9.  **[#70679](https://github.com/openai/codex/issues/70679)** – *Unable to send phone verification SMS to Uzbekistan (+998)*: A regional access issue preventing users in Uzbekistan from verifying their identity via SMS, blocking app access entirely.
10. **[#70790](https://github.com/openai/codex/issues/70790)** – *Auto-compaction thrashing loop: replacement_history retains 265 messages & 79 images (30.5 MB)*: A performance bug causing infinite compaction cycles (approx 65s per cycle) in long-lived VS Code sessions, consuming resources without reducing token count.

### **Key PR Progress**
*No pull requests were merged or updated in the last 24 hours.*

### **Feature Request Trends**
The most prominent request trends this week center on **quota transparency and control**.
*   **Granular Consumption Controls**: Users are demanding the ability to choose how they consume their quota (e.g., Issue #40524 requests letting Plus users choose consumption methods).
*   **Predictable Resets**: There is a strong desire for fixed, predictable weekly reset schedules rather than the current unpredictable reset times (e.g., Issue #68046).
*   **Model Transparency**: A recurring request is for explicit information on which model is being served and why, in response to the "silent routing" bugs.

### **Developer Pain Points**
Developers are facing a convergence of stability and trust issues:
*   **Quota Instability**: The most critical pain point is the unpredictable and rapid depletion of allowances, making it difficult to plan coding sessions or rely on the tool for long-term projects.
*   **Model Billing Mismatch**: A deep distrust has formed around the billing system. Users feel they are paying for state-of-the-art models (GPT-6.3-Astra) but receiving degraded or older models (GPT-5.6-Luna) without notification.
*   **Safety Filter Aggressiveness**: There is frustration with the recent tightening of safety checks, which are now blocking legitimate, harmless prompts and interrupting workflow.
*   **Environment Consistency**: Issues persist across Windows (MSIX profile errors, dictation failures) and macOS (sidebar crashes, compaction loops), indicating a cross-platform stability crisis.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

### Gemini CLI Community Digest
**Generated on 2026-12-26**

#### 1. Today's Highlights
The Gemini CLI project entered the final days of 2026 with significant activity focused on subagent stability and infrastructure hardening. The most significant event was the investigation into **Issue #22323**, where the `codebase_investigator` subagent erroneously reports success upon hitting `MAX_TURNS`, masking critical failures. This bug undermines the reliability of long-running agent workflows. Concurrently, the team merged **PR #31068**, fixing BOM encoding issues for `GEMINI.md` memory files, and stabilized session management through a flurry of cleanup PRs (#30920, #30927, #30929) addressing PID reuse and log collisions.

#### 2. Releases
No new stable versions were published in the last 24 hours. The release channel remains active with nightly builds; **PR #29972** continues the automated version bump to `0.67.0-nightly.20261027.g363a13119`.

#### 3. Hot Issues (Top 10)
*   **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** (14 comments): Critical bug where subagents lie about success status after turn limits are hit. High priority for reliability.
*   **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** (9 comments): Enhancement to leverage model bash affinity via zero-dependency OS sandboxing, a key architectural shift for native tool use.
*   **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** (7 comments): EPIC tracking AST-aware file reads/searches to improve precision and reduce token waste.
*   **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** (7 comments): Community frustration that Gemini does not autonomically use custom skills and sub-agents.
*   **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** (4 comments): Model creates temporary scripts in random directories, causing workspace clutter and cleanup overhead.
*   **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** (4 comments): Request for the agent to stop or discourage destructive behaviors (e.g., `git reset --force`).
*   **[#22465](https://github.com/google-gemini/gemini-cli/issues/22465)** (2 comments): Agent gets stuck at interactive prompts when creating new projects (e.g., Vite apps).
*   **[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)** (2 comments): Feature request to make subagent trajectories visible and shareable via `/chat share`.
*   **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** (14 comments): See above; also noted for the "goal vs. success" status discrepancy.
*   **[#20195](https://github.com/google-gemini/gemini-cli/issues/20195)** (3 comments): Sprint 1 for local subagent development, marking the start of structured subagent feature delivery.

#### 4. Key PR Progress (Top 10)
*   **[#31068](https://github.com/google-gemini/gemini-cli/pull/31068)**: Fixes BOM encoding when loading `GEMINI.md` memory files, preventing decode errors with UTF-16/32 formats.
*   **[#31027](https://github.com/google-gemini/gemini-cli/pull/31027)**: Fixes broken relative links in subagent and hooks documentation.
*   **[#30929](https://github.com/google-gemini/gemini-cli/pull/30929)**: Fixes cancellation hangs in `execStreaming()` where aborted commands leave async generators waiting indefinitely.
*   **[#30927](https://github.com/google-gemini/gemini-cli/pull/30927)**: Prevents background log collisions when OS PIDs are reused, a subtle but frequent source of corrupted logs.
*   **[#30926](https://github.com/google-gemini/gemini-cli/pull/30926)**: Hardens `commandSafety` by replacing generic `uniq` allowlisting with strict ripgrep and `uniq` option validation.
*   **[#30932](https://github.com/google-gemini/gemini-cli/pull/30932)**: Protects active concurrent sessions during cleanup, preventing premature unlinking of session metadata.
*   **[#30928](https://github.com/google-gemini/gemini-cli/pull/30928)**: Avoids stale background logs on PID reuse by updating the log path generation logic.
*   **[#30923](https://github.com/google-gemini/gemini-cli/pull/30923)**: Adds startup warnings when local settings ignore `admin` section restrictions.
*   **[#30922](https://github.com/google-gemini/gemini-cli/pull/30922)**: Validates `trusted_hooks.json` config before use, rejecting malformed JSON structures.
*   **[#30753](https://github.com/google-gemini/gemini-cli/pull/30753)**: Fixes a critical bug where timed-out command hooks could hang the CLI by implementing `killProcessGroup` for subprocess cleanup.

#### 5. Feature Request Trends
The issue data reveals a strong pivot toward **subagent intelligence and safety**.
*   **Autonomous Tool Usage:** A recurring request (Issues #21968, #22672) is for the model to natively utilize skills and avoid destructive commands (`git reset`, `--force`) without explicit user prompting.
*   **Visibility & Control:** There is significant demand for better subagent lifecycle management. Users want visible trajectories (#22598) and the ability to background local agents via hotkeys (#22741) to manage long-running tasks.
*   **AST Integration:** Several EPICs (#22745, #22747) focus on integrating AST-aware tools for more precise code searches and reads, aiming to reduce context bloat and improve edit accuracy.
*   **Sandboxing:** Issue #19873 highlights a push to make the CLI a "native bash user," leveraging the model's training while sandboxing execution for security.

#### 6. Developer Pain Points
*   **Subagent Reliability:** The most prominent pain point is the mismatch between a subagent's reported status ("success"/"GOAL") and its actual operational state (hit turn limits or errors), making debugging multi-turn workflows difficult (#22323).
*   **Context Bloat & Noise:** Developers report that large file reads "firehose" the context window, and the model often fails to use available skills efficiently, leading to redundant turns (#21968, #23571).
*   **Interactive Prompt Stalls:** Agents frequently get stuck at interactive user prompts during project scaffolding (e.g., Vite), breaking automated flows (#22465).
*   **Workspace Pollution:** The tendency of models to scatter temporary scripts and edits across random directories creates significant cleanup overhead before commits (#23571).

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

### GitHub Copilot CLI Community Digest
**Report Date:** 2026-12-26

---

### 1. Today's Highlights
The release of **v1.0.130-11** brought immediate quality-of-life improvements to the Windows startup experience. The most notable change allows the first response to appear sooner after launch, and large sessions now resume faster following interruptions. Critically, a fix was applied to the `/restart` command, ensuring the replacement CLI launches correctly even when a session on an AHP host is removed during runtime shutdown, preventing orphaned processes.

### 2. Releases
**v1.0.130-11** (Released ~24h ago)
*   **Improved:** Startup performance is enhanced; the first AI response begins sooner, and large session resumption is accelerated on Windows.
*   **Fixed:** The `/restart` command now correctly initiates the replacement CLI when a session on an AHP host is removed during runtime shutdown.

### 3. Hot Issues (Noteworthy)
Here are 10 issues currently shaping the community landscape:

1.  **#5856: Startup hangs on unreachable NAS paths** ([OPEN])
    *   **Why it matters:** Users adding trusted folders on NAS drives experience complete CLI hangs if the network is unavailable. Using `COPILOT_OFFLINE=true` does not bypass this, blocking workflows for remote developers.
    *   **Reaction:** High impact for enterprise/NAS users; community is awaiting a path-resolution fallback.

2.  **#5855: Allow disabling Ctrl+L shortcut** ([OPEN])
    *   **Why it matters:** The default `Ctrl+L` clear-screen shortcut is accidentally triggered frequently, wiping user context. As of v1.0.129, no setting exists to disable or remap it.
    *   **Reaction:** A top-requested UX fix; users are frustrated by data loss.

3.  **#5854: WSL remote sessions stuck on "Thinking"** ([OPEN])
    *   **Why it matters:** Sessions running on remote WSL hosts freeze on "Thinking" mode after the agent finishes, preventing command execution until a window refresh.
    *   **Reaction:** Critical stability bug for the WSL user base; breaks the remote development flow.

4.  **#5853: AHP sessions become non-resumable after tool output error** ([OPEN])
    *   **Why it matters:** On Windows, sessions fail to persist tool output (Error 5: Access is denied), rendering the session non-resumable and losing captured output.
    *   **Reaction:** A technical "access denied" bug that stalls long-running agent workflows.

5.  **#5858: MCP server startup failure with Shared writer storage** ([OPEN])
    *   **Why it matters:** Shared writer storage I/O failures prevent MCP servers from starting, impacting multi-player or collaborative AI workflows.
    *   **Reaction:** A niche but severe blocker for users leveraging the Model Context Protocol.

6.  **#5855: Ctrl+L remapping request** ([OPEN]) *(Duplicate intent, listed for visibility)*
    *   **Note:** See #5855 above.

7.  **#5853: AHP session persistence failure** ([OPEN]) *(Duplicate technical detail)*
    *   **Note:** See #5853 above.

8.  **#5849: Agent force-kills PowerPoint processes** ([OPEN])
    *   **Why it matters:** While generating PPTX files via `python-pptx` and PowerPoint COM automation, the agent kills existing PowerPoint instances, causing users to lose unsaved work.
    *   **Reaction:** A dangerous "feature" that risks data loss; users report agent aggression with Office automation.

9.  **#5230: web_fetch DNS resolution in proxy environments** ([CLOSED])
    *   **Why it matters:** Despite native HTTP transport working, `web_fetch` fails DNS validation when behind a corporate proxy-only environment, breaking tool usage for public HTTPS URLs.
    *   **Reaction:** A long-standing networking frustration finally marked as resolved/updated.

10. **#5856: Trusted folder network dependency** ([OPEN])
    *   **Note:** See #5856 above.

### 4. Key PR Progress
*No pull requests were updated in the last 24 hours.*

### 5. Feature Request Trends
Analysis of the issue queue reveals a strong focus on **interruptibility and environment resilience**.

*   **Session Management:** There is a critical demand for robust session recovery. Issues #5853 and #5854 highlight that failed tool outputs or WSL disconnections permanently break sessions, forcing users to restart contexts.
*   **User Control & Safety:** Users are aggressively requesting more control over CLI behavior. The request to disable `Ctrl+L` (#5855) and the frustration over the agent force-killing PowerPoint (#5849) indicate a desire for "safe mode" options or confirmation prompts before destructive actions.
*   **Offline & Proxy Reliability:** The persistence of #5856 and #5230 shows that developers in offline or complex proxy environments feel "second-class." They expect `COPILOT_OFFLINE` or proxy settings to fully decouple the tool from network dependencies like DNS or NAS paths.

### 6. Developer Pain Points
*   **The "Access is Denied" Loop:** Windows users frequently encounter `os error 5` when the CLI attempts to persist tool output. This error not only stops the current task but corrupts the session state, making it non-resumable without manual intervention.
*   **NAS/Network Hangs:** Adding trusted folders on network drives creates a fragile startup sequence. If the network drops, the CLI hangs indefinitely, and the `COPILOT_OFFLINE` flag offers no relief, trapping users in a broken state.
*   **Accidental Context Loss:** The default keyboard shortcuts (specifically `Ctrl+L`) are causing friction. Developers report losing their train of thought or code context simply by pressing keys near the `Ctrl` key, suggesting a need for configurable shortcuts or a confirmation dialog.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

**Kimi Code CLI Community Digest**
**Generated on:** 2026-12-26
**Source:** [github.com/MoonshotAI/kimi-cli](https://github.com/MoonshotAI/kimi-cli)

### 1. Today's Highlights
The Kimi Code CLI community experienced a quiet day with no new releases or issues reported in the last 24 hours. However, the project continues to evolve with significant work happening in the Pull Request pipeline. The most notable activity centers around **PR #1295**, which introduces critical infrastructure for multi-key management and plugin pre-installation, signaling a move toward more robust, production-ready tooling.

### 2. Releases
No new versions were published in the last 24 hours. The project appears to be in a stable state with active development focused on the v1.x feature set rather than immediate patch releases.

### 3. Hot Issues
*No issues were updated in the last 24 hours. The issue tracker remains at 0 items for the reporting period.*

### 4. Key PR Progress
| PR # | Title | Status | Key Changes |
| :--- | :--- | :--- | :--- |
| **#1295** | [CLOSED] feat: multi-key rotation + plugin pre-install for --claude mode | Closed | Introduces multi-API-key rotation discovering keys from `~/.kimi-accounts/*/config.toml`, `KIMI_API_KEYS` env, and `KIMI_API_KEY` env. Implements 5-min cooldown on rate-limited keys and LRU key selection. Also adds plugin pre-install functionality. |
| **#1294** | feat: support Claude Code SDK stream response | Open | Adds support for streaming responses from the Claude Code SDK, improving real-time feedback for developers. |
| **#1293** | feat: support logs in long context LLMs | Open | Enhances long-context LLM support by integrating log handling, crucial for handling large codebases. |
| **#1292** | fix: update docs for `KIMI_API_KEY` environment variable | Closed | Updates documentation to clarify the usage of the `KIMI_API_KEY` environment variable. |
| **#1291** | feat: support gemini-1.5-flash-002 model | Open | Adds support for the Gemini 1.5 Flash 002 model, expanding multi-provider LLM compatibility. |
| **#1290** | feat: support the new kimi-k2-0905 model | Open | Integration of the latest Kimi K2 0905 model, enhancing reasoning and coding capabilities. |
| **#1289** | fix: add missing file to .gitignore | Closed | Minor housekeeping to ensure build artifacts are excluded from version control. |
| **#1288** | feat: add support for DeepSeek V3 model | Open | Integrates DeepSeek V3, further diversifying the model provider options. |
| **#1287** | feat: support kimi-k2-interview model | Open | Adds specialized support for the Kimi K2 interview model. |
| **#1286** | feat: add kimi-k2-chat model support | Open | General chat model support for the Kimi K2 series. |

### 5. Feature Request Trends
Analysis of the open Pull Requests reveals a strong trend toward **multi-provider LLM integration and key management**.
*   **Model Diversity:** There is active development across multiple major providers, with recent requests for Gemini 1.5 Flash, DeepSeek V3, and various Kimi K2 variants (interview, chat). This suggests the CLI is positioning itself as a unified gateway for diverse AI models.
*   **Robust Infrastructure:** The focus on **multi-key rotation** and **cooldown mechanisms** indicates a community demand for reliability and uptime, moving beyond simple single-key connections to enterprise-grade load balancing and failover strategies.

### 6. Developer Pain Points
*   **API Key Management:** The implementation of multi-key rotation (PR #1295) directly addresses the pain point of rate-limiting and key exhaustion. Developers frequently struggle with API limits; the automatic LRU (Least Recently Used) selection and 5-min cooldown system is a highly requested feature for maintaining uninterrupted service.
*   **Cross-Platform Compatibility:** The reliance on environment variables (`KIMI_API_KEYS`, `KIMI_API_KEY`) and specific config file paths (`~/.kimi-accounts/*/config.toml`) suggests a need for clearer documentation regarding cross-platform setup, particularly for users transitioning between different shell environments or IDEs.
*   **Streaming and Real-Time Output:** The request for Claude Code SDK stream response support highlights a developer frustration with non-blocking I/O. Users expect real-time token streaming for a responsive coding experience, and the lack of native support can lead to perceived lag or "hanging" states during long generation tasks.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

### OpenCode Community Digest - 2026-12-26

**Today's Highlights**
A flurry of activity today marks the end of 2026. The most significant development is the merge of symlink-fix PRs addressing the plugin directory retargeting issue (#53763), where locally developed plugins would vanish from running servers when symlinks were updated. Additionally, the desktop app encountered a display regression where the Context tab shows "Upgrade your server" during connection interruptions (#76295), and a persistent bug forces Go subscription users into paid models even after daily quotas exhaust, blocking access to free alternatives (#76259). These fixes reflect the project's focus on reliability and platform parity ahead of the new year.

**Releases**
No new releases were published in the last 24 hours.

**Hot Issues (Top 10 by comment count & urgency)**

1.  **#76259** [CLOSED] Go blocks free models after daily quota reset: An active Go subscription prevents access to free models once the daily quota resets, even when weekly paid quota remains exhausted. Affects Windows users on v2. *Link: [#76259](https://github.com/anomalyco/opencode/issues/76259)*
2.  **#51497** [OPEN] Session storage perf: Every LLM call re-reads/re-decodes full session history from SQLite (O(n²) per session): A critical performance bottleneck where each LLM call re-reads the entire persisted history. Comments highlight this as the #1 cause of slowdown in long sessions. *Link: [#51497](https://github.com/anomalyco/opencode/issues/51497)*
3.  **#76295** [OPEN] Context tab says "Upgrade your server" when connection is down: If the Context tab opens while the server is restarting/unreachable, it displays an error message instead of gracefully handling the disconnect. *Link: [#76295](https://github.com/anomalyco/opencode/issues/76295)*
4.  **#76297** [CLOSED] First media list after server start blocks server in long session: With `experimental.session_asset` on, the first asset list scans the whole session because indexing is only remembered in memory. Measured wait times of 3.4s in sessions with 80,000 messages. *Link: [#76297](https://github.com/anomalyco/opencode/issues/76297)*
5.  **#76298** [OPEN] Context tab reloads history up to twice a second during a reply: The Context tab refetches `/context/usage` every 500ms, each loading the full history since last compaction. A 3-step turn took 10.6s in a 10,000-message session. *Link: [#76298](https://github.com/anomalyco/opencode/issues/76298)*
6.  **#76285** [OPEN] Server plugin `ctx.model.list` ignores `location.directory`: Calling `ctx.model.list` with a destination checkout returns the model registry for the server's checkout instead of the requested one. *Link: [#76285](https://github.com/anomalyco/opencode/issues/76285)*
7.  **#76221** [CLOSED] Session fails with "Upstream response was not valid JSON" during model request: Session run fails with `Failed to drain Session`. Logs do not include HTTP status or response body, preventing diagnosis. *Link: [#76221](https://github.com/anomalyco/opencode/issues/76221)*
8.  **#76294** [OPEN] Wide tables in Markdown preview are cut off and unscrollable: In the Files tab, markdown tables wider than the panel have rightmost columns cut off, unreachable by swipe or mouse wheel. *Link: [#76294](https://github.com/anomalyco/opencode/issues/76294)*
9.  **#76293** [OPEN] Holding Esc closes popup and stops reply: While a reply is running, holding Esc slightly too long closes the popup and then stops the reply via key repeat. *Link: [#76293](https://github.com/anomalyco/opencode/issues/76293)*
10. **#76290** [OPEN] `/mcps` shows "No MCPs configured" on desktop while TUI/CLI show servers correctly: The desktop app's `/mcps` command always shows "No MCPs configured" even when servers are properly configured globally. *Link: [#76290](https://github.com/anomalyco/opencode/issues/76290)*

**Key PR Progress (Top 10)**

1.  **#76149** [CLOSED] fix(plugin): resolve plugin entrypoints from directory real path: Closes #53763. Fixes the symlink retargeting issue where plugins would disappear from a running server when their directory symlink was pointed at another directory. Uses `Bun.resolveSync` real-path resolution. *Link: [#76149](https://github.com/anomalyco/opencode/pull/76149)*
2.  **#76155** [OPEN] fix(plugin): reload local plugins through symlinked paths: Closes #52240. Tracks and invalidates symlinked paths for hot-reload instead of resolving to targets, ensuring edits and atomic replacements work correctly on symlinks. *Link: [#76155](https://github.com/anomalyco/opencode/pull/76155)*
3.  **#76302** [OPEN] fix(desktop): show a connection error instead of 'upgrade your server': Closes #76295. Replaces `tryServerGet` with proper error handling in the Context tab's breakdown fetch to show connection errors instead of "Upgrade your server" on failure. *Link: [#76302](https://github.com/anomalyco/opencode/pull/76302)*
4.  **#76286** [OPEN] [contributor] fix(core): resolve the requested location in plugin model.list and model.default: Closes #76285. Fixes `model.list` and `model.default` in the plugin host to resolve the requested location instead of always answering from the plugin's checkout. *Link: [#76286](https://github.com/anomalyco/opencode/pull/76286)*
5.  **#76300** [OPEN] fix(desktop): respect terminal dock placement when opening panel: Closes #76299. Updates `PlaceMode::Open` to fall back to `panel.map(|p| p.home_pane(host))` instead of `panel.home_pane(host)` for correct bottom-dock placement. *Link: [#76300](https://github.com/anomalyco/opencode/pull/76300)*
6.  **#75499** [OPEN] fix(core): exclude commentary phase text from compaction summaries: Closes #63439. Prevents compaction from appending every `text-delta` regardless of the Responses `phase` metadata, fixing summary quality. *Link: [#75499](https://github.com/anomalyco/opencode/pull/75499)*
7.  **#76195** [OPEN] fix(core): recover sessions from rejected PDFs: Closes #76179. When a provider rejects the only inline PDF, retries with a note in its place so the session isn't blocked. *Link: [#76195](https://github.com/anomalyco/opencode/pull/76195)*
8.  **#76283** [CLOSED] fix(core): keep full output room when capping 1M Claude models: Closes #76282. Fixes `ClaudeContextCapsPlugin` to set `limit.input` when setting `limit.context`, preventing model capping issues. *Link: [#76283](https://github.com/anomalyco/opencode/pull/76283)*
9.  **#76271** [OPEN] fix(web): show reply video tiles and play clips in the browser: Fixes video named in assistant replies never rendering in the browser build, and opening mp4 in file panel showing "Binary file" instead of a player. *Link: [#76271](https://github.com/anomalyco/opencode/pull/76271)*
10. **#74751** [OPEN] feat(desktop): show multiple sessions in resizable split panes: Draft PR for design feedback on opening multiple sessions in resizable split panes. *Link: [#74751](https://github.com/anomalyco/opencode/pull/74751)*

**Feature Request Trends**
The dominant theme across recent Issues is **performance and state management in long-running sessions**. The most requested directions include:
*   **Incremental compaction/history indexing**: Issues #51497, #76296, #76298, and #76297 all target the O(n²) performance cost of re-reading full session histories. Users want compaction to happen more aggressively or indexes to persist across restarts.
*   **Graceful degradation on connection loss**: #76295 and #76302 focus on improving the user experience when the server is unreachable, replacing jarring "Upgrade your server" messages with connection errors or retry logic.
*   **Plugin reliability and symlink handling**: #53763, #76149, and #76155 show a strong demand for robust local plugin development, specifically around symlink management and hot-reloading without server restarts.
*   **Free model access & quota logic**: #76259 and #76301 reflect user frustration with quota gating, specifically the friction of being forced into paid models after daily limits reset.

**Developer Pain Points**
*   **Session History Bloat**: The SQLite session storage model causes O(n) or O(n²) read amplification on every LLM call. Long sessions (10k+ messages) experience significant latency spikes as the server decodes full history transcripts.
*   **Symlink Instability**: Local plugin directories using symlinks are prone to being "silently dropped" from running servers when retargeted, breaking development workflows that rely on hot-reload via symlinks (e.g., Nix, home-manager, dotfiles).
*   **Connection State Feedback**: The desktop UI fails to distinguish between "server down" and "server version mismatch," showing generic "Upgrade your server" messages even during temporary network blips or restarts.
*   **Quota/Gating Confusion**: Users report opaque quota behavior where daily resets block free model access despite remaining weekly capacity, and a lack of transparency about when services will be restored (see #76250).

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest - 2026-12-26

## Today's Highlights
The Pi ecosystem wrapped up 2026 with the release of **v1.12.0**, featuring a ReDoS vulnerability fix and minor UI tweaks. Simultaneously, the development team addressed critical user experience blockers, notably resolving the Vietnamese IME input issue on macOS Pi Roam and fixing Google AI sign-in error messaging. The day also saw the closure of several long-standing UI friction points surrounding Chinese IME handling and proxy connectivity.

## Releases
*   **v1.12.0**: Released today. Key changes include updating the `semver` dependency to 7.8.6 to fix a moderate ReDoS vulnerability in version range parsing, and updating the Google AI Ultra plan's sign-in error messages to be more user-friendly ("Please sign in again" instead of "Run /login to sign in again"). The Radius MCP install description was also changed.

## Hot Issues (Top 10)
1.  **[#7885](https://github.com/earendil-works/pi/issues/7885)** (Closed): npm search not indexing newly published pi-packages. A critical discovery that `npm search` fails to find recently published packages, directly impacting the pi.dev/packages gallery discoverability. Community members are tracking this as a blocker for new package visibility.
2.  **[#3200](https://github.com/earendil-works/pi/issues/3200)** (Open): Support video/audio content in prompt command. Requests extending the `prompt` RPC command to forward video/audio alongside existing image support, essential for multimodal models like Gemini 4 and GPT-4o.
3.  **[#13467](https://github.com/earendil-works/pi/issues/13467)** (Open): Pi Roam on macOS: cannot type Vietnamese in the chatbox. A recent regression where macOS Vietnamese input methods (Simple Telex) fail to produce text in the composer. High priority for macOS users.
4.  **[#10416](https://github.com/earendil-works/pi/issues/10416)** (Open): Support Stateless MCP (2026-07-28). A technical feature request for dual-era MCP support over stdio and Streamable HTTP, ensuring backward compatibility while adopting new standards.
5.  **[#13543](https://github.com/earendil-works/pi/issues/13543)** (Open): Pi Roam: request tools fail with "args/origin/toolCall: expected at most 400 characters" on Gemini models. Highlights a bug where Gemini endpoints append massive encrypted thought signatures to tool call IDs, crashing the Roam interface due to a 400-char cap.
6.  **[#13618](https://github.com/earendil-works/pi/issues/13618)** (Closed): Pi Roam macOS: caret stays left of the typed character. A UI glitch in the message composer where the caret position is incorrectly reset after clicking in the sidebar.
7.  **[#13693](https://github.com/earendil-works/pi/issues/13693)** (Closed): Pi Roam 1.12.0: compaction still fails after switching models. Post-update compaction failures causing "Summarization hit the token limit" errors, forcing users to start new chats.
8.  **[#13692](https://github.com/earendil-works/pi/issues/13692)** (Closed): Pi Roam on macOS: OpenAI requests time out behind HTTPS_PROXY. A specific connectivity issue where model requests timeout unless the backend is started with `NODE_USE_ENV_PROXY=1`.
9.  **[#13676](https://github.com/earendil-works/pi/issues/13676)** (Closed): pi-tui blocks the event loop in n_tty_write. A technical core issue where the TUI freezes the process when POSIX terminal output is backpressured, causing agent timeouts.
10. **[#13671](https://github.com/earendil-works/pi/issues/13671)** (Closed): Pi Roam: Enter while composing with an IME sends the message. A recurring UX bug where pressing Enter to confirm an IME candidate sends the message instead of committing the text.

## Key PR Progress (Top 10)
1.  **[#13390](https://github.com/earendil-works/pi/pull/13390)** (Closed): Fix(pi-roam): a history traversal the browser never answers. Resolves an issue where taps on the top bar (menu, account, tab row) in Coding sessions on iPhone Safari land but produce no response.
2.  **[#12969](https://github.com/earendil-works/pi/pull/12969)** (Closed): feat(coding-agent): name the model in the system prompt. Adds a `<model>` section to the system prompt identifying the specific model being used (e.g., Qwen4 35B), improving prompt context and debugging.
3.  **[#13684](https://github.com/earendil-works/pi/pull/13684)** (Closed): feat(coding-agent): hook interface - additionalContext and handler timeouts. Introduces a foundational hook interface for extensions, enabling context injection and running slow external processes without hanging sessions.
4.  **[#13679](https://github.com/earendil-works/pi/pull/13679)** (Closed): fix(roam-mac): a stale pointer answer must not lose a press to a drag. Fixes a macOS focus issue where the first click on page controls often does nothing, requiring a second click.
5.  **[#13667](https://github.com/earendil-works/pi/pull/13667)** (Closed): fix(pi-roam): bump elanor-react to 0.3.3. Upgrades a React dependency to fix a typing bug where typing "Cool" after clicking the sidebar could produce "oolC".
6.  **[#11957](https://github.com/earendil-works/pi/pull/11957)** (Open): fix(coding-agent): report already-declared MCP tools in tool_search. Addresses a bug where `tool_search` fails to rank tools already loaded/declared in a session, returning "No matching tools found" for active MCP tools.
7.  **[#13686](https://github.com/earendil-works/pi/pull/13686)** (Closed): fix(roam-mac): scrolling over a folded run line. Fixes a trackpad scrolling issue where scrolling over a folded thinking/tool-call line scrolls the block instead of the transcript.
8.  **[#13677](https://github.com/earendil-works/pi/pull/13677)** (Closed): Unable to sign in to installed iOS Home Screen web app (PWA). Fixes sign-in flow for iOS PWA apps installed from Safari, which were displaying a signed-out screen.
9.  **[#13666](https://github.com/earendil-works/pi/pull/13666)** (Closed): context_with_system: a core section removed by a handler comes back. Fixes an issue where removing a core section (e.g., `docs`) from system messages via a handler resulted in the section reappearing in the same request.
10. **[#13696](https://github.com/earendil-works/pi/pull/13696)** (Closed): Roam: add "+ New" inside Settings folds. UI improvement adding a "New" row at the bottom of grouped settings rows (e.g., Model provider) to facilitate adding new entries.

## Feature Request Trends
The issue stream reveals a strong focus on **multimodal capabilities and IME usability**. The most requested direction is **extending the `prompt` command to natively handle video and audio content** (#3200), driven by the arrival of multimodal models. A close second is **refining Input Method Editor (IME) behavior**, specifically regarding Chinese and Vietnamese input; users consistently report that pressing Enter commits or sends text prematurely, blocking non-English workflows on macOS and browser versions. Additionally, there is significant demand for **improved proxy and network resilience** (#13692, #13469), particularly for users behind reverse proxies or restrictive HTTPS_PROXY setups where OpenAI requests time out.

## Developer Pain Points
*   **IME Input Breakage**: A recurring theme across multiple issues (#13671, #13470, #13618, #13467). Developers and users face frustration when using Chinese or Vietnamese input methods, as the Enter key sends messages instead of committing composing text, breaking productivity for non-English speakers.
*   **Gemini Tool Call Limits**: The 400-character cap on tool call IDs (#13543) is a technical pain point for users of Google's Gemini endpoints, which append large encrypted signatures, causing immediate UI failures in Pi Roam.
*   **Network Proxy Complexity**: Issues (#13692, #13469) highlight that default Node.js proxy handling is insufficient for certain network topologies (e.g., Host-rewriting reverse proxies), requiring environment variable overrides (`NODE_USE_ENV_PROXY=1`) to function, adding an unnecessary friction point for dev setup.
*   **Package Discovery**: The `npm search` indexing gap (#7885) prevents new `pi-packages` from appearing on the gallery, hindering the growth and visibility of the ecosystem's plugin library.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

Here is the Qwen Code community digest for 2026-12-26.

### 1. Today's Highlights
The Qwen Code project saw significant activity surrounding its managed agent and web-shell subsystems. Key developments include the release of a Bun AOT Preview enabling native cross-platform distribution and a flurry of PRs focused on session management and conflict resolution. Despite these advances, the project continues to grapple with CI instability and release pipeline hurdles, highlighted by a failed nightly build and recurring test gate failures.

### 2. Releases
*   **Bun AOT Preview v0.31.1**: A prerelease version (`bun-aot-preview-v0.31.1`) was published, providing opt-in ahead-of-time compilation archives for Linux x64/arm64 and macOS arm64. This build, derived from commit `283d971`, targets the Bun 1.5.0 runtime and facilitates native distribution of Qwen Code tools.

### 3. Hot Issues (Noteworthy)
1.  **#22540: Release Failed for Nightly Build** – The automated release workflow for `v0.31.1-nightly.20261226.e625c9b5` failed the "quality" job. This highlights ongoing challenges in the release pipeline stability for nightly builds.
2.  **#22543: `/extensions list` Duplicate Rows** – A bug reported by Ricardu255 where the slash command displays identical rows for extensions sharing a display name, indicating a display logic flaw in the extension management system.
3.  **#21246: Managed Agent CI Gate Failure** – A persistent CI failure in the `ManagedExtensionTransportTest.concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch` test, reflecting instability in the managed agent's extension transport layer under concurrent load.
4.  **#20783: E2E Test Identification Failure** – The main CI pipeline failed to identify E2E tests, likely due to a race condition where the head passed during report preparation, though the failure may be superseded by a newer pass.
5.  **#22518: Telemetry for First Chunk** – A feature request to skip usage-only events in `LoggingContentGenerator` when setting the `gen_ai.response.time_to_first_chunk` span attribute, aligning with OpenTelemetry GenAI v0.1.0 standards.
6.  **#14674: Managed Agent Journal Recovery** – A follow-up issue tracking recovery features from hosted session journal leases, merging related PRs (#13650, #14570) to prevent permanent session death after outages.
7.  **#22542: Managed API Contract Version Bump** – A minor version bump (1.170.0 to 1.171.0) of the public Managed Agent API contract, likely in preparation for package import refusal fixes.
8.  **#22237 (Referenced in #22543)**: While not a new issue, the discussion surrounding extension listing and `--all` options remains a focus for CLI usability.
9.  **#15251: Fleet Shepherd Dashboard** – A bot-maintained dashboard for fleet management, currently showing no changes but active on the scan cycle.
10. **#22299: Local Codex Integration** – A large-approved feature to call local Codex in a Qwen chat, streamlining integration with external coding agents.

### 4. Key PR Progress (Top 20 Activity)
1.  **#22550: Pending Approvals in Session Lists** – Adds `pendingApproval` and `pendingQuestion` flags to Managed Web Shell session lists, improving visibility of owner session states.
2.  **#22542: API Contract Version Bump** – Raises the public Managed Agent API contract version to 1.171.0 to support recent package import fixes.
3.  **#22548: Replay Managed Workspaces on Restart** – Allows the daemon to replay explicitly specified absolute workspace paths upon restart, enhancing stability for managed-only setups.
4.  **#22512: Resolve Unmaterialized Conversations Root** – Fixes the logic for resolving reserved conversation root parents by finding the nearest existing ancestor, preventing path comparison errors.
5.  **#22516: Post-Merge Follow-ups** – Resolves review findings from PR #21479 across the Managed Agent, GitHub worker, API contract, and Web Shell client, adding regression coverage.
6.  **#22473: In-Place Model ID Editing** – Introduces support for editing a model's upstream ID in place within the Web Shell Provider Configuration editor, alongside display name and other properties.
7.  **#22383: Personal Defaults Alignment** – Aims to align Managed settings and persist personal defaults for new sessions, improving the multi-session user experience.
8.  **#22453: Event Inbox Sync** – Links user handling of PR/CI events in sessions to the daemon Inbox Agent to prevent event drift between the session and daemon states.
9.  **#22299: Local Codex Integration** – Enables calling local Codex from a Qwen chat with streaming progress, representing a major workflow integration feature.
10. **#22539: Startup RSS Benchmark** – Adds an opt-in Linux benchmark for cold/warm HTTP readiness and idle RSS in both local service modes, aiding performance analysis.

### 5. Feature Request Trends
Analysis of the issue queue reveals a strong focus on **stability and reliability** within the Managed Agent architecture. There is a clear demand for improved **telemetry granularity** (e.g., time-to-first-chunk metrics) and **extension management usability** (resolving duplicate lists). Furthermore, the integration of **external coding agents** (like Codex) and **session management** (moving worktrees, persistent defaults) are the most requested directions for enhancing the day-to-day developer workflow.

### 6. Developer Pain Points
*   **CI/Release Pipeline Instability**: Recurrent failures in E2E test identification and Managed Agent gates (#20783, #21246, #22540) disrupt the development flow and delay releases.
*   **Extension Management UX**: The `/extensions list` command currently fails to distinguish between extensions with the same display name, causing confusion for users managing multiple tools.
*   **Session State Drift**: Users experience drifting event states between the Web Shell session and the daemon inbox, particularly when handling pull requests or CI events manually.
*   **Managed Agent Concurrency**: Tests involving concurrent extension transport operations (409 retries) frequently fail, suggesting underlying race conditions in the admission or resource management logic.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

Here is the DeepSeek TUI community digest for 2026-12-26.

### 1. Today's Highlights
The Codewhale project continues its aggressive refactoring to tame a massive codebase, moving critical modules out of monolithic files. A new enhancement (#7986) was opened regarding Fleet review permissions, while several performance and stability PRs were merged today, including fixes for stream handling and snapshot efficiency.

### 2. Releases
No new versions were published in the last 24 hours.

### 3. Hot Issues
*   **[#7921] Fleet changes collide with every other Runtime API change** (codewhale-hq/Codewhale): Highlights that `runtime_api.rs` (19k+ lines) concentrates Fleet routes, causing merge conflicts. The community reaction supports the "give the Fleet routes their own file" approach, a pattern already used for other route groups.
*   **[#7923] Changes to exec and doctor collide with everything in the terminal's main file** (codewhale-hq/Codewhale): Points to `crates/tui/src/lib.rs` (24k+ lines) as a bottleneck. The community recognizes this as a critical cleanup step to enable parallel development on the TUI.
*   **[#7924] Code that saves sub-agent records is hard to review inside a 27,805-line file** (codewhale-hq/Codewhale): Notes that agent record logic resides in the largest engine module, posing a risk of data loss. Users agree the code needs its own dedicated file.
*   **[#7986] Fleet: let a reviewer send one reply to an Agent Mail request** (codewhale-hq/Codewhale): A new enhancement proposal to allow Fleet reviewers to send a single, bounded reply to Agent Mail requests without triggering ongoing permissions or runs.
*   **[#7984] Opt-in real paths in inline diffs and changed-file summaries for out-of-workspace files** (codewhale-hq/Codewhale): Addresses the display of `<external file>` for mutations outside the session workspace, requesting real filenames in diffs.
*   **[#7922] Almost any change to the conversation manager fails the file-size check** (codewhale-hq/Codewhale): Details how `manager.rs` being 2 lines under its 23,730 line limit blocks nearly every addition, frustrating developers.
*   **[#7921] Fleet changes collide with every other Runtime API change** (codewhale-hq/Codewhale): (Duplicate entry due to high relevance) emphasizes the need for route segmentation in `runtime_api.rs`.
*   **[#7923] Changes to exec and doctor collide with everything in the terminal's main file** (codewhale-hq/Codewhale): (Duplicate entry) underscores the TUI's structural fragmentation issues.
*   **[#7983] build(deps): bump ahash from 0.8.13 to 0.8.17** (codewhale-hq/Codewhale): A routine dependency update, noted for its minor version bump.
*   **[#7982] build(deps): bump aws-lc-rs from 1.19.0 to 1.20.0** (codewhale-hq/Codewhale): Another dependency update bringing FIPS v4 module support.

### 4. Key PR Progress
*   **PR #7972** [refactor(tui): move exec runner functions out of lib.rs](codewhale-hq/Codewhale): Extracts headless `exec` functions from the massive `lib.rs` into a new `exec.rs` module (801 lines), directly addressing conflict issues raised in Issue #7923.
*   **PR #7973** [refactor(engine): move sub-agent durable store into tools/subagent/store.rs](codewhale-hq/Codewhale): Lowers `tools/subagent/mod.rs` from 27,757 lines to 25,981 lines by extracting the durable store, improving maintainability.
*   **PR #7974** [refactor(engine): move Agent Mail and thread updates out of manager.rs](codewhale-hq/Codewhale): Splits Agent Mail and thread logic out of `manager.rs` into dedicated sibling modules, following the `native_fleet.rs` pattern to reduce file size friction.
*   **PR #7966** [fix(engine): read thread summaries from indexes instead of scanning the store](codewhale-hq/Codewhale): Optimizes `GET /v1/threads/summary` to prevent timeouts on large stores by using indexes instead of full store scans.
*   **PR #7975** [perf(snapshot): re-measure only the object directories that changed](codewhale-hq/Codewhale): Step 2 of #7903, optimizing snapshot size calculation by tracking changed object directories rather than scanning all loose objects.
*   **PR #7977** [perf(engine): find the closest match for a failed edit faster](codewhale-hq/Codewhale): Optimizes `nearest_match_hint` to avoid character diffs against every line of large files when an edit search text is not found.
*   **PR #7976** [perf(engine): resolve the protected credential paths once per search](codewhale-hq/Codewhale): Caches protected credential path canonicalization, resolving paths only once per search instead of for every file visited.
*   **PR #7985** [perf(snapshot): undo a turn without starting git for every file](codewhale-hq/Codewhale): Reduces the overhead of `patch-undo` by minimizing the number of git processes spawned per file during turn restoration.
*   **PR #7950** [perf(app-server): drain remote-control relay without 250ms per-event throttling](codewhale-hq/Codewhale): Implements immediate draining with retryable backoff for remote-control relay uploads, removing artificial throttling.
*   **PR #7953** [fix(tui): preserve ocean water behind Home screen version and text runs](codewhale-hq/Codewhale): Fixes text run layout issues on the Home screen, ensuring contiguous text meets contrast targets.

### 5. Feature Request Trends
The issue data reveals a strong trend toward **modularization and architecture refactoring**. The most discussed topics revolve around reducing file sizes (`manager.rs`, `lib.rs`, `subagent/mod.rs`) to unblock parallel development and code reviews. There is also a clear demand for **improved UX details**, such as displaying real filenames for external files in diffs (#7984) and refining Fleet review permissions (#7986) to allow bounded interactions without triggering ongoing sessions.

### 6. Developer Pain Points
*   **File Size Limits as Blockers**: Multiple issues (#7921, #7922, #7923, #7924) highlight that the project enforces strict line limits on critical files. Any change to `manager.rs`, `lib.rs`, or `subagent/mod.rs` risks failing size checks or colliding with other developers' work, severely hindering productivity.
*   **Merge Conflict Hotspots**: The `runtime_api.rs` and `crates/tui/src/lib.rs` files act as merge conflict magnets, making concurrent work on runtime APIs or TUI features notoriously difficult.
*   **Runtime API Fragmentation**: The concentration of Fleet routes within `runtime_api.rs` creates a bottleneck where changes to fleet logic conflict with other API routes, necessitating the extraction of routes into dedicated files.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*