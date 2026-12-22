# AI CLI Tools Community Digest 2026-12-22

> Generated: 2026-12-22 06:22 UTC | Tools covered: 10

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

Here is the cross-tool comparison report based on the 2026-12-22 community digest summaries.

### 1. Ecosystem Overview
The AI CLI tools ecosystem in late 2026 is characterized by a bifurcation between **heavyweight, model-integrated frameworks** (Claude Code, OpenAI Codex, Qwen Code) and **leaner, infrastructure-focused runners** (Gemini CLI, OpenCode, DeepSeek TUI). There is intense activity surrounding the rollout of new "5.6" model generations (Claude, Codex) and a parallel focus on stabilizing infrastructure—specifically quota management, session continuity, and platform compatibility. While model performance remains a key driver of releases, community frustration is increasingly directed at UI/UX regressions, permission friction, and the scaling of toolsets.

### 2. Activity Comparison

| Tool | Issues (Today) | PRs (Today) | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 | 1 (Closed) | **Active:** v2.1.354 released; v2.1.355 released with new model defaults (Opus 5.6/Sonnet 5.6). |
| **OpenAI Codex** | 10 | 11 (Closed) | **Active:** 7 alpha builds (v0.180.0-alpha.15 to .22) published; intense iteration on sandbox and quota bugs. |
| **Gemini CLI** | 10 | 10 (Closed) | **Stable:** No new versions; last release (0.74.1) was ~2 weeks ago. Focus on PR merges for stability caps. |
| **OpenCode** | 10 | 26 (Closed) | **Active:** New Rust-based TUI preview (`cli-rs-v0.1.0-preview.7`) released; high PR velocity (26 merged). |
| **Pi** | 10 | 10 (Mixed) | **Iterating:** v1.11.0 released; focus on model declaration features and Linux/macOS bug fixes. |
| **Qwen Code** | 10 | 10 (Open/Closed) | **Active:** v0.31.0 released; managed-db-url feature and SDK update published. |
| **DeepSeek TUI** | 10 | 5 (Closed) | **Candidate:** 0.10.6 RC cycle active; focus on engine fixes and monorepo cleanup. |
| **Copilot CLI** | 9 | 1 (Open) | **Stable/v1.0:** v1.0.130-3 released; platform stability issues (macOS crash) persist. |
| **Kimi Code CLI** | 0 | 0 | **Idle:** No activity in last 24 hours. |
| **Grok Build** | 0 | 0 | **Idle:** No activity in last 24 hours. |

### 3. Shared Feature Directions
*   **Model & Quota Management:** A dominant theme across **Codex**, **Gemini CLI**, and **Qwen Code**. Users report "context degradation," "weekly allowance depletion in hours," and API scaling limits (e.g., the 128-function cap in Gemini). There is a strong demand for transparency and granular control over token usage and model selection.
*   **Session & Account Continuity:** Critical for **Claude Code** and **Codex**. Issues revolve around session persistence across accounts, the inability to resume sessions, and plugin management failures. This indicates a maturing user base managing complex, multi-project workflows.
*   **Cross-Platform & GPU Orchestration:** Prominent in **Codex**, **Pi**, and **Copilot CLI**. Bugs involve GPU mismatches (Skydive), macOS SIGSEGV crashes, and Linux filesystem compliance (XDG standards, Musl detection). This reflects the challenge of deploying CLI tools across diverse developer environments.
*   **Provider & Permission Hygiene:** Affects **OpenCode**, **Copilot CLI**, and **Gemini CLI**. Communities grapple with schema mismatches (plural vs. singular provider keys), silent permission failures, and the friction of MCP server management.

### 4. Differentiation Analysis
*   **Claude Code vs. OpenAI Codex:** Claude Code is focused on **model generation shifts** (Opus 5.6/Sonnet 5.6 defaults) and TUI polish, whereas Codex is in a **rapid alpha iteration phase** (7 builds today) prioritizing feature velocity over stability, currently mired in Windows sandbox and quota crises.
*   **OpenCode vs. DeepSeek TUI:** OpenCode functions as a **extensible agent platform** with a rich web/desktop UI ecosystem, facing "glass ceiling" monorepo issues (24k+ line files). DeepSeek TUI is a **specialized TUI runner** focused on performance optimization and MCP stability for codewhale/Codewhale-related workflows.
*   **Gemini CLI:** Differentiates itself through **infra-focused stability PRs** (function declaration caps, exit code fixes) rather than model hype, acting as the "steady hand" for the Google ecosystem.
*   **Idle Tools:** **Kimi Code** and **Grok Build** show zero activity, suggesting they may be in maintenance mode, pivoted development, or lack an active community compared to the other eight tools.

### 5. Community Momentum & Maturity
*   **Most Active:** **OpenCode** leads in raw PR throughput (26 merged today), indicating a highly active development cycle focused on refactoring and UI stability. **Claude Code** and **OpenAI Codex** show the highest issue volumes, reflecting large, active user bases dealing with the growing pains of new model releases and platform shifts.
*   **Rapidly Iterating:** **OpenAI Codex** is the most aggressive, with 7 alpha releases in 24 hours and a constant stream of bug fixes for sandbox and quota issues. **Qwen Code** also shows strong momentum with its v0.31.0 release managing database infrastructure.
*   **Most Mature/Stable:** **Gemini CLI** and **Pi** have fewer new issues and more closed PRs, suggesting a focus on stabilizing existing feature sets (e.g., the 128-function cap, XDG compliance) rather than churning new releases.

### 6. Trend Signals
*   **The "Model Default" Shock:** The simultaneous release of new 5.6 models in Claude Code and Copilot CLI signals a industry-wide shift toward higher-capacity defaults, forcing users to reckon with new pricing structures and context limits immediately.
*   **Quota Anxiety as a Retention Risk:** The sheer volume of Codex issues regarding "usage consumption" (allowances depleting in hours) highlights that **usage tracking reliability** is a critical UX concern. If users cannot trust the meter, they lose trust in the tool.
*   **Infrastructure over Features:** The prevalence of "glass ceiling" issues (large monorepo files in OpenCode/DeepSeek TUI) and "silent" bugs (MCP name collisions, provider schema mismatches) suggests the community is shifting from "adding features" to "fixing the plumbing" to support complex agent workflows.
*   **Platform Fragmentation:** The concentration of GPU and OS-specific bugs (macOS x64, Linux Musl, Windows MSIX) underscores that the "write once, run anywhere" promise of CLI tools is still very much a work in progress, requiring significant platform-specific maintenance.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

### **Top Skills Ranking**

Based on the most active PRs in the `anthropics/skills` repository, the community shows significant attention on infrastructure fixes and new specialized skill additions.

| Rank | PR # | Title & Functionality | Author | Status | GitHub Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **#1742** | **fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers** <br> *Fixes compatibility for MCP SDK v2, updating client imports and header configuration.* | Kuldeeep18 | **Open** | [#1742](https://github.com/anthropics/skills/pull/1742) |
| **2** | **#1298** | **fix(skill-creator): isolate trigger evals and handle Windows and runtime failures** <br> *Addresses false triggers, subprocess pipe failures on Windows, and runtime error handling in skill evaluation.* | MartinCajiao | **Open** | [#1298](https://github.com/anthropics/skills/pull/1298) |
| **3** | **#1245** | **Add notion-spec-to-implementation and quantitative-resume-auditor skills** <br> *New skills for transforming Notion specs into implementation tasks and auditing resumes.* | mrdesouzaphd-cmyk | **Open** | [#1245](https://github.com/anthropics/skills/pull/1245) |
| **4** | **#525** | **Add pyxel skill for retro game development** <br> *A skill for building, debugging, and playtesting retro 2D games and Pyxel Cube using Python.* | kitao | **Open** | [#525](https://github.com/anthropics/skills/pull/525) |
| **5** | **#1980** | **webapp-testing: avoid shell=True in with_server.py** <br> *Security fix to remove `shell=True` usage in `with_server.py`, mitigating command injection risks (CWE-78).* | Pcmhacker-piro | **Open** | [#1980](https://github.com/anthropics/skills/pull/1980) |
| **6** | **#1975** | **pptx: reject --cols below 1 in thumbnail.py** <br> *CLI argument validation fix for PowerPoint thumbnail generation, erroring out early for invalid `--cols` values.* | gerardrecinto | **Open** | [#1975](https://github.com/anthropics/skills/pull/1975) |
| **7** | **#1792** | **fix(docx): report LibreOffice timeout as an error and verify the output** <br> *Updated `accept_changes.py` to detect LibreOffice timeouts and verify output DOCX integrity.* | TINGyu123644 | **Open** | [#1792](https://github.com/anthropics/skills/pull/1792) |
| **8** | **#1771** | **feat(skills): add proofcore-contract-auditor for smart contract notarization** <br> *New agent skill for automated static analysis of Solidity/Rust contracts and anchoring audit proofs to the TON Blockchain.* | ProofCore-Protocol | **Open** | [#1771](https://github.com/anthropics/skills/pull/1771) |

---

### **Community Demand Trends**

Analysis of the top Issues reveals several concentrated demand areas:

*   **Security & Trust Boundaries:** Issue #492 highlights community concern regarding skills distributed under the `anthropic/` namespace potentially impersonating official tools. This suggests a strong demand for clearer namespace governance and trust validation mechanisms.
*   **Evaluation & Trigger Reliability:** Issues #556 and #1352 point to systemic problems with `run_eval.py` and worker cross-matching, resulting in near-zero trigger rates. The community is actively seeking robust evaluation pipelines that accurately reflect skill invocation.
*   **Cross-Platform & Usability Fixes:** There is significant activity around Windows compatibility (#1298), avoiding `shell=True` for security (#1980), and argument validation (#1975), indicating a demand for skills that are robust across diverse developer environments.

---

### **High-Potential Pending Skills**

These active PRs represent skills close to merging, addressing high-value gaps:

*   **#1742 (MCP Builder Compatibility):** Critical infrastructure update for the latest MCP SDK, ensuring skills using the newest model context protocol features remain functional.
*   **#1298 (Skill-Creator Trigger Isolation):** A foundational fix that, if merged, would improve the reliability of skill discovery and evaluation, directly impacting how new skills are tested and adopted.
*   **#2211 (MCP Builder Evaluation Reporting):** Addresses a bug where incomplete evaluation runs crash or incorrectly score, promising more stable skill development cycles.

---

### **Skills Ecosystem Insight**

The Claude Code Skills community is currently concentrated on **infrastructure stability and security hardening**, alongside the expansion into niche domains like retro game development and Web3 contract auditing. While new skill categories are emerging, the most immediate and concentrated demand is for reliable, secure, and cross-platform execution environments that allow developers to build and trust their automated agents.

---

# Claude Code Community Digest
**Generated:** 2026-12-22

---

## 1. Today's Highlights

The Claude Code team released v2.1.355 with routine reliability fixes, while simultaneously introducing **Claude Opus 5.6** and **Claude Sonnet 5.6** as the new default models across most plans and providers. Both feature 1M context windows and updated pricing ($4/$20 and $2/$10 per Mtok respectively). This release marks a significant model generation shift while addressing long-standing TUI copy/paste indentation bugs that have plagued Linux users.

---

## 2. Releases

| Version | Changes |
|---------|---------|
| **v2.1.355** | Bug fixes and reliability improvements |
| **v2.1.354** | • Added Claude Opus 5.6 (`claude-opus-5-6`) — new default Opus model, 1M context, $4/$20/Mtok<br>• Added Claude Sonnet 5.6 (`claude-sonnet-5-6`) — new default Sonnet model, 1M context, $2/$10/Mtok |

[View v2.1.355 Changelog](https://github.com/anthropics/claude-code/releases/tag/v2.1.355) |
[View v2.1.354 Changelog](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)

---

## 3. Hot Issues (Top 10 by Comment Count)

1. **[#18170](https://github.com/anthropics/claude-code/issues/18170)** — *Copy/paste from terminal includes unwanted indentation and trailing spaces* (144 comments, 311 👍)
   - **Why it matters:** Persistent TUI formatting bug affecting Linux users daily. Copying code blocks from terminal output generates polluted text with leading tabs/spaces and trailing whitespace.
   - **Reaction:** High community frustration; users report this has existed for months without a fix.

2. **[#8660](https://github.com/anthropics/claude-code/issues/8660)** — *[BUG] Edit preview/diff not showing in VSCode extension UI when confirming changes* (57 comments, 95 👍)
   - **Why it matters:** Core IDE workflow blocker. Users cannot see diffs before applying changes, risking unintended modifications.
   - **Reaction:** Marked as regression; still present as of March 2026 per reporter updates.

3. **[#78537](https://github.com/anthropics/claude-code/issues/78537)** — *Feature request: org-level default sharing for published artifacts* (19 comments, 47 👍)
   - **Why it matters:** Teams need shared access to published tools/artifacts without per-user configuration.
   - **Reaction:** Moderate interest; highlights organizational workflow gaps.

4. **[#79220](https://github.com/anthropics/claude-code/issues/79220)** — *[BUG] Claude Desktop (Windows MSIX): severe flickering on NVIDIA RTX 50-series* (18 comments, 4 👍)
   - **Why it matters:** GPU compatibility issue with latest hardware. Workaround (`--disable-direct-composition`) blocked by MSIX packaging.
   - **Reaction:** Affects RTX 50-series owners; MSIX packaging constraints noted.

5. **[#95157](https://github.com/anthropics/claude-code/issues/95157)** — *[BUG] Account-synced plugins cannot be removed: they reappear* (17 comments, 4 👍)
   - **Why it matters:** Plugin management breakdown. Users cannot clean up synced plugins across desktop app and claude.ai.
   - **Reaction:** Invisibility to CLI compounds the frustration.

6. **[#16507](https://github.com/anthropics/claude-code/issues/16507)** — *Glob tool does not follow symbolic links* (10 comments, 16 👍)
   - **Why it matters:** Development workflow interruption. Standard `symlink/*` patterns return "No files found."
   - **Reaction:** Symlink-dependent projects blocked; simple reproduction steps provided.

7. **[#118732](https://github.com/anthropics/claude-code/issues/118732)** — *[Feature Request] Reconsider Deprecation of /advisor command* (5 comments, 24 👍)
   - **Why it matters:** Community advocacy for retaining a low-cost secondary opinion tool. Author relies on it daily.
   - **Reaction:** Strong community support; deprecation scheduled for January 5 opposed.

8. **[#117760](https://github.com/anthropics/claude-code/issues/117760)** — *[BUG] 2.1.347 regression: sessions can no longer be continued under a different account (VS Code, Windows)* (5 comments, 11 👍)
   - **Why it matters:** Multi-account workflow broken. Critical for users separating personal/organizational accounts.
   - **Regression:** Confirmed in 2.1.347; was functional in 2.1.346.

9. **[#112192](https://github.com/anthropics/claude-code/issues/112192)** — *[FEATURE] Projects: let users turn off (or configure) auto-resolve of inactive threads* (3 comments, 2 👍)
   - **Why it matters:** Project thread management. Auto-resolving inactive threads loses context for long-running projects.
   - **Reaction:** Request for configurability; simple opt-in/out desired.

10. **[#119164](https://github.com/anthropics/claude-code/issues/119164)** — *[BUG] workflow-hardening check runs the PR's own checker, so a PR can exempt itself* (3 comments, 0 👍)
    - **Why it matters:** Security enforcement bypass. PR authors can exempt their own PRs from workflow-hardening rules.
    - **Reaction:** Security concern; trivial to circumvent current rules.

---

## 4. Key PR Progress (Top 10)

| PR | Status | Summary |
|----|--------|---------|
| **[#42886](https://github.com/anthropics/claude-code/pull/42886)** | Closed | feat(hookify): add test and doctor commands — Adds `/hookify:doctor` to validate rule files against sample input before live triggering. |
| **[#41780](https://github.com/anthropics/claude-code/pull/41780)** | Closed | docs: Fix README wording and installation guidance — Grammar fixes and updated plugin installation guidance. |
| **[#53949](https://github.com/anthropics/claude-code/pull/53949)** | Closed | Update HackerOne links in SECURITY.md — Security documentation links updated. |
| *(No other PRs updated in last 24h)* | | |

*Note: PR activity has quieted; focus has shifted to model releases and issue triage.*

---

## 5. Feature Request Trends

Analyzing all open enhancement issues, the dominant feature directions are:

1. **Model Configuration & Control** — Users want granular control over which model handles which tasks (e.g., retaining `/advisor`, configuring subagent models). The Opus 5.6/Sonnet 5.6 defaults attempt to address this, but fine-grained control remains requested.

2. **Workflow & Integration Stability** — Repeated regressions in session continuity (issue #117760), plugin management (#95157), and security hardening bypass (#119164) indicate a need for more robust integration layer testing.

3. **Desktop & TUI Polish** — Copy/paste formatting (#18170), flickering issues (#79220), and prompt positioning for portrait monitors (#119471) show sustained focus on the local development experience.

4. **Organizational Features** — Org-level artifact sharing (#78537), cross-account session messaging (#119339), and household context features (#119387) point to growing team/organizational adoption needs.

5. **Browser & Agent Capabilities** — Autonomous browser testing (#115448), Chrome sign-in handling (#119360), and subagent isolation improvements (#104928) expand Claude Code's capabilities beyond pure code generation.

---

## 6. Developer Pain Points

| Pain Point | Frequency | Impact |
|------------|-----------|--------|
| **TUI copy/paste pollution** | High (144 comments) | Daily workflow disruption for Linux CLI users |
| **Session/account continuity** | High (5+ recent regressions) | Multi-account users cannot resume sessions across configurations |
| **Plugin sync/removal failures** | Medium | Cannot clean up account-synced plugins; reappears after deletion |
| **Model deprecation backlash** | Medium | Community resistance to `/advisor` deprecation; feels like quota pressure |
| **Security tooling bypasses** | Medium | Workflow-hardening checks easily exempted by PR authors |
| **Glob/symlink handling** | Medium | Development tools not respecting standard Unix symlink conventions |
| **Desktop rendering bugs** | Medium | Flickering on new GPU hardware; MSIX packaging limitations |

**Summary:** The community is balancing excitement for the new 5.6 model generation against frustration with persistent UI bugs, account management regressions, and feeling that core workflow tools (hooks, glob, session continuity) receive less attention than model updates. The sheer volume of recent bug reports (119462–119471 all dated 2026-12-22) suggests either a major release week or intensive pre-holiday testing.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

### OpenAI Codex Community Digest
**Generated:** 2026-12-22

---

### 1. Today's Highlights
The Codex ecosystem continues its rapid alpha iteration with 7 new `0.180.0-alpha` releases in the last 24 hours, while the community grapples with significant usage quota concerns. A critical Windows sandbox bug persists, and two issues created today highlight GPU scheduling and context degradation bugs affecting long-running workflows.

### 2. Releases
Seven alpha builds of the Codex CLI (rust-v0.180.0-alpha.15 through alpha.22) were published today. These appear to be incremental builds within the 0.180 development cycle, though detailed changelogs for each specific alpha are not itemized in the release tags. Development activity remains intense as the team pushes toward the next stable release.

**[View Releases](https://github.com/openai/codex/releases)**

### 3. Hot Issues (Top 10)
*   **#69997: Excessive weekly usage consumption** (2 comments): Pro user reports suspected context replacement and cache degradation in long-running subagents causing massive usage bumps. [Link](https://github.com/openai/codex/issues/69997)
*   **#69996: GPT-6.3 Astra requests rejected** (1 comment): User reports all GPT-6.3 Astra requests being rejected despite having 19% weekly allowance remaining after Pro resubscription. [Link](https://github.com/openai/codex/issues/69996)
*   **#69995: Skydive GPU mismatch** (3 comments): Skydive fails to start tasks when running on a different GPU than the display driver, showing only "Couldn't connect." [Link](https://github.com/openai/codex/issues/69995)
*   **#69458: Sudden increase in usage consumption** (3 comments): Since Dec 19, Plus users report drastically faster 5-hour allowance consumption under comparable settings. [Link](https://github.com/openai/codex/issues/69458)
*   **#69290: Skydive "Unexpected Skydive process"** (59 comments): Windows Store package on a secondary drive causes the "Unexpected Skydive process" error on launch. [Link](https://github.com/openai/codex/issues/69290)
*   **#69267: GPT-6.2 Sol quota depletion** (3 comments): Plus user notes five-hour allowance depletes much faster than remembered post-December rollout. [Link](https://github.com/openai/codex/issues/69267)
*   **#61769: Elevated sandbox missing runner alias** (49 comments): Windows MSIX package reports ready status but missing runner alias and managed accounts. [Link](https://github.com/openai/codex/issues/61769)
*   **#67784: Weekly allowance depleted in hours** (34 comments): User historically got 5-6 days; allowance exhausted within hours on Dec 13-14. [Link](https://github.com/openai/codex/issues/67784)
*   **#69581: WeChat chat area access** (3 comments): macOS Computer Use sees WeChat menus but cannot read the chat area after a system update. [Link](https://github.com/openai/codex/issues/69581)
*   **#69290: Skydive secondary drive bug** (59 comments): Persistent launch failure when Skydive Store package is on a non-system drive. [Link](https://github.com/openai/codex/issues/69290)

### 4. Key PR Progress (Top 10)
*   **#70006: ImageGen prompt guidance** (Closed): Adds opt-in prompt guidance for deferred ImageGen calls to improve context awareness.
*   **#70003: Windows sandbox runtime registration** (Closed): Fixes verification of Windows sandbox runtime registration for each managed user.
*   **#68050: 2026 Codex recap animation** (Closed): Adds an animated recap of fresh, idle local sessions for December 2026/January 2027.
*   **#69986: Cancel speculative tool capture** (Closed): Prevents speculative tool capture from blocking the first turn after the socket is claimed.
*   **#69980: Cloud catalog discovery** (Closed): Allows initial cloud catalog discovery without invalidating resource keys.
*   **#69975: Image dimensions for token estimation** (Closed): Uses prepared image dimensions to estimate tokens for compaction, preventing premature triggers.
*   **#69968: Thread history index rebuild** (Closed): Fixes corruption in local SQLite history indexes that block paginated resume.
*   **#69961: TUI model version explanation** (Closed): Explains why older local daemons show fewer models in the picker.
*   **#69955: Queued vs follow-up input distinction** (Closed): Marks opening submissions to distinguish them from follow-up input in the queue.
*   **#69938: Parallelize Linux sandbox glob rechecks** (Closed): Parallelizes unreadable glob rechecks in the Linux sandbox, capped at 12 threads.

### 5. Feature Request Trends
The issue stream reveals a strong focus on **resource management and quota transparency**. A recurring theme is the mismatch between expected and actual usage, with multiple users (#67784, #69267, #69458, #69997) reporting accelerated consumption of weekly allowances. There is also significant demand for **GPU orchestration** (#69995) and **cross-GPU task execution** for Skydive/Computer Use. Additionally, **project organization** (#30986) and **VS Code integration** (#53071) remain long-standing enhancement requests, alongside requests for better **MCP/Plugin interoperability** (#64173, #64724).

### 6. Developer Pain Points
*   **Quota Instability:** A pervasive fear that usage tracking is broken or misaligned, with weekly allowances depleting in hours instead of days despite "comparable" model usage. This erodes trust in the pricing model.
*   **Windows Sandbox/Environment Issues:** Recurring bugs involving MSIX package registration, missing runner aliases, and GIT_CONFIG injection errors (`#63115`, `#61769`, `#69290`) hinder local development workflows, particularly for users on secondary drives or managed accounts.
*   **Cross-Platform GPU Scheduling:** The Skydive and Computer Use features are highly sensitive to GPU allocation. Failures occur when the inference GPU differs from the display GPU, leaving users unable to diagnose or redirect resources.
*   **Context Retention in Long Sessions:** Users report that long-running subagents or persistent chats suffer from "context replacement" or degradation, leading to unexpected token charges and degraded performance.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest
**Generated on 2026-12-22**

---

## Today's Highlights

The Gemini CLI repository saw significant activity today with 3 merged pull requests addressing critical stability and API limits. The most impactful change (#30934) enforces a hard cap of 128 function declarations to prevent 400 errors when scaling tool usage—a direct response to growing agent complexity. Concurrently, issue #22323 highlights a persistent subagent recovery bug where `GOAL` status incorrectly masks `MAX_TURNS` exhaustion, potentially misleading users about agent completion states.

## Releases

No new versions were published in the last 24 hours. The most recent release remains 0.74.1 (published approximately 2 weeks ago), which introduced embedded WASM module path fixes and bundle cleanup improvements.

## Hot Issues (Top 10)

1.  **#22323** – *Subagent recovery after MAX_TURNS reports GOAL success*
    **Why it matters:** Subagents incorrectly report `"status": "success"` and `"Termination Reason: "GOAL"` even when hitting `MAX_TURNS` limits. This creates a false impression of completion, hiding actual interruptions. Community members are actively discussing mitigation strategies.
    🔗 [Issue #22323](https://github.com/google-gemini/gemini-cli/issues/22323)

2.  **#19873** – *Leverage model's bash affinity via Zero-Dependency OS Sandboxing*
    **Why it matters:** Proposes using native bash tools (`grep`, `sed`, `awk`) through zero-dependency sandboxing to maximize Gemini 3's preferred capabilities while maintaining security. Represents a shift toward model-native terminal interaction.
    🔗 [Issue #19873](https://github.com/google-gemini/gemini-cli/issues/19873)

3.  **#22745 / #22747** – *AST-aware file reads, search, and mapping*
    **Why it matters:** An EPIC tracking whether AST-aware tools can enable more precise code discovery (single-call method bounds reads) and reduce token noise. Community interest is high, with recommendations for tools like tilth and glyph.
    🔗 [Issue #22745](https://github.com/google-gemini/gemini-cli/issues/22745) | 🔗 [Issue #22747](https://github.com/google-gemini/gemini-cli/issues/22747)

4.  **#21968** – *Gemini does not use skills and sub-agents enough*
    **Why it matters:** Users report that Gemini CLI rarely invokes custom skills or sub-agents autonomously, requiring explicit instructions. This limits the effectiveness of workflow automation and specialized tool usage.
    🔗 [Issue #21968](https://github.com/google-gemini/gemini-cli/issues/21968)

5.  **#22672** – *Agent should stop/discourage destructive behavior*
    **Why it matters:** Addresses cases where the model uses `git reset` or `--force` in complex operations. The community is debating how to enforce safer alternatives without sacrificing agent autonomy.
    🔗 [Issue #22672](https://github.com/google-gemini/gemini-cli/issues/22672)

6.  **#30994** – *Preserve interruption terminate_reason after subagent recovery* *(PR pending)*
    **Why it matters:** Directly fixes #22323 by preserving the true `terminate_reason` (`MAX_TURNS`, `TIMEOUT`, or `ERROR`) when subagents recover partial findings, preventing the status from being overwritten to `GOAL`.
    🔗 [PR #30994](https://github.com/google-gemini/gemini-cli/pull/30994)

7.  **#30934** – *Cap function declarations at 128 to prevent Gemini API 400 errors*
    **Why it matters:** Enforces the Gemini API limit to resolve `HTTP 400 Bad Request` crashes when active tools exceed 128. This is a critical stability fix for large-scale agent workflows.
    🔗 [PR #30934](https://github.com/google-gemini/gemini-cli/pull/30934)

8.  **#30995** – *Hardened chained E2E workflow context validation*
    **Why it matters:** Hardens CI workflows for chained end-to-end testing, ensuring deterministic context and artifact resolution. Important for repository maintainers and CI/CD pipeline stability.
    🔗 [PR #30995](https://github.com/google-gemini/gemini-cli/pull/30995)

9.  **#30996** – *Check exitCode !== null in shell heuristic sandbox denial*
    **Why it matters:** Fixes a bug where `result.exitCode !== undefined` was checked instead of `!== null`, causing incorrect sandbox denial and potentially allowing unintended command execution.
    🔗 [PR #30996](https://github.com/google-gemini/gemini-cli/pull/30996)

10. **#22232** – *Enhance browser_agent resilience: Automatic session takeover and lock recovery*
    **Why it matters:** Proposes recovery strategies for locked browser profiles (`sessionMode: 'persistent'`), preventing the agent from getting stuck when existing instances or orphaned processes are active.
    🔗 [Issue #22232](https://github.com/google-gemini/gemini-cli/issues/22232)

## Key PR Progress (Top 10)

1.  **#30934** – *Cap function declarations at 128* – Enforces API limits to prevent 400 errors.
2.  **#30994** – *Preserve terminate_reason* – Fixes subagent status reporting bug.
3.  **#30996** – *Shell exitCode check fix* – Corrects sandbox denial logic.
4.  **#30995** – *E2E workflow hardening* – Strengthens CI pipeline integrity.
5.  **#30833** – *Record line endings in write_file* – Fixes `/rewind` revert behavior for CRLF files.
6.  **#30830** – *Patch stats line counting* – Fixes edge cases in diff statistics (`++`/`--` prefixes).
7.  **#30832** – *CLI exit code correction* – Changes invalid argument exit code from 1 to 42 (matching docs).
8.  **#30819** – *Persist ACP approvalMode* – Prevents session mode reversion after adapter restart.
9.  **#30817** – *Load workspace settings on session load* – Ensures ACP settings are restored when sessions are reloaded.
10. **#30833** – *Login-shell wrapper fix* – Ensures `nvm/rbenv/pyenv` environments are available when running bash commands.

## Feature Request Trends

The issue data reveals a strong community focus on **agent autonomy and reliability**. The most requested directions include:

*   **AST-aware tooling:** Significant interest in using AST-aware CLIs (e.g., tilth, glyph) for precise code searches and reads, reducing token waste from "firehose" file outputs.
*   **Subagent intelligence:** Recurring requests for better subagent discovery, trajectory visibility (via `/chat share`), and automatic recovery from limits like `MAX_TURNS`.
*   **Safer destructive operations:** Community pushback against models using `git reset --force` or similar commands, requesting built-in safeguards.
*   **Browser persistence:** Demand for better handling of locked browser profiles and the ability to background local subagents (`Ctrl+B`).

## Developer Pain Points

1.  **Token bloat from file reads:** Large file reads continue to "firehose" context, with users reporting +15k tokens per turn. The proposed "Tactful Extraction" logic (Issue #19561) aims to address this via surgical code discovery.
2.  **Subagent status opacity:** Issues #22323 and #21968 highlight that users cannot reliably trust subagent completion signals. The model may report success while hitting internal limits, or fail to use available skills autonomously.
3.  **API scaling limits:** The 128-function-declaration cap (Issue #24246/PR #30934) is a hard blocker for agents with rich toolsets, causing immediate 400 crashes.
4.  **Sandbox/Shell environment gaps:** PRs #30833 and #30825 highlight that profile files (`.bash_profile`, `.profile`) are not consistently loaded, breaking `nvm`, `pyenv`, and PATH setup when executing shell commands.
5.  **Browser agent deadlocks:** The "fail-fast" strategy in `browser_agent` (Issue #22232/22465) leaves users stuck at interactive prompts when creating projects (e.g., Vite apps) with persistent session modes.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

Here is the GitHub Copilot CLI community digest for 2026-12-22.

### **Today's Highlights**
The Copilot CLI release cycle continues with v1.0.130-3 landing this week, introducing support for the latest Claude 5.6 models and refinements to Assisted Permissions. However, the community is currently grappling with a significant regression in plugin skill loading (Issue #5774) and a critical macOS x64 stability crash (Issue #5827), highlighting the tension between rapid feature deployment and platform stability.

### **Releases**
*   **v1.0.130-3**: This latest release adds support for **Claude Opus 5.6 and Claude Sonnet 5.6**, along with improvements to Assisted Permissions, which now approves more routine actions faster and reduces manual prompts.
*   **v1.0.130-2**: Notable for adding support for the new Claude 5.6 models and improving Assisted Permissions review logic regarding shell startup code.

### **Hot Issues (10 Notable)**

1.  **#5834 – Managed MCP Server Blockade** (Open, 0 comments)
    The `allowManagedMcpServersOnly` flag, intended to restrict MCP servers to managed plugins, is blocking servers from force-enabled plugins in active sessions on Linux, preventing users from utilizing configured remote resources.
    [GitHub Link](https://github.com/github/copilot-cli/issues/5834)

2.  **#5833 – Remote Session Permission Error** (Open, 0 comments)
    Users attempting to enable remote session sharing between devices encounter a permission error when trying to publish sessions from the current folder, stalling cross-device collaboration.
    [GitHub Link](https://github.com/github/copilot-cli/issues/5833)

3.  **#5832 – Delete Action** (Open, 0 comments)
    A minimal issue detailing a delete action, likely a placeholder or bug report regarding resource removal functionality.
    [GitHub Link](https://github.com/github/copilot-cli/issues/5832)

4.  **#5830 – Skills over MCP Permission Issues** (Open, 0 comments)
    A significant friction point where Skills originating from MCP servers utilize a different permission and trust model, requiring three approvals versus the single approval allowed for direct MCP tool usage.
    [GitHub Link](https://github.com/github/copilot-cli/issues/5830)

5.  **#5829 – Session Resume Resets Reasoning Effort** (Open, 0 comments)
    Resuming a session defined by a BYOK (Bring Your Own Key) model in `providers.json` unexpectedly resets the `--reasoning-effort` setting to "medium" shortly after resume.
    [GitHub Link](https://github.com/github/copilot-cli/issues/5829)

6.  **#5828 – Test Tree-node Filter Misidentification** (Open, 0 comments)
    Shell commands using `--treenode-filter` are incorrectly prompted for permission as paths outside the workspace, despite the filter describing test nodes, not filesystem paths.
    [GitHub Link](https://github.com/github/copilot-cli/issues/5828)

7.  **#5827 – macOS Intel x64 SIGSEGV Crash** (Open, 0 comments)
    A critical stability bug: native macOS x64 binaries in versions 1.0.129 and 1.0.130-1 crash with SIGSEGV, though version 1.0.126 functions correctly. This represents a potential regression in the native binary build.
    [GitHub Link](https://github.com/github/copilot-cli/issues/5827)

8.  **#5806 – MCP Entra Sign-in Token Path** (Open, 1 comment)
    The CLI's "Entra fast path" for remote MCP servers ignores the advertised authorization server (RFC 9728), consistently issuing tokens to the default `/v2.0` endpoint instead of the server-specific path.
    [GitHub Link](https://github.com/github/copilot-cli/issues/5806)

9.  **#5794 – Sandbox CA Bundle Duplicate** (Open, 1 comment)
    On macOS, the sandbox CA bundle contains the credential-proxy CA twice if OS-trusted, causing `git` and `curl` to fail with "cert already in hash table" errors during authentication.
    [GitHub Link](https://github.com/github/copilot-cli/issues/5794)

10. **#5774 – Plugin Skill Loading Regression** (Closed, 6 comments)
    A regression introduced in v1.0.128 causes skills to fail to load if the `SKILL.md` frontmatter uses VS Code-documented fields like `user-invocable` or `argument-hint`, blocking Agent Plugin 1.1 compatibility.
    [GitHub Link](https://github.com/github/copilot-cli/issues/5774)

### **Key PR Progress (1 Important)**

*   **#4770 – WebSocket Responses Opt-Out Documentation** (Open)
    This PR documents the opt-out mechanism for models that advertise a WebSocket responses endpoint. This is crucial for users experiencing transport failures (e.g., "400 input item ID does not belong to this connection") due to network restrictions blocking WebSocket connections.
    [GitHub Link](https://github.com/github/copilot-cli/pull/4770)

### **Feature Request Trends**
Analysis of the issue queue reveals a strong focus on **cross-platform compatibility and permissions hygiene**.
*   **Git Bash Integration:** There is a persistent request (#508) to allow switching from PowerShell to Git Bash on Windows, reflecting user preference for classic Unix tooling.
*   **MCP Server Management:** Users are increasingly vocal about controlling MCP server loading behavior, specifically requesting the ability to **lazy-load MCP servers on first tool invocation** (#2901) to reduce startup bloat as the number of configured servers grows.
*   **Voice Localization:** The transcription language for the `/voice` command is currently hard-coded to "auto" (#5226), with users requesting configurable language settings for non-English dictation.

### **Developer Pain Points**
*   **Permission Prompt Fatigue:** Recurring issues (#5828, #5774) indicate that the permission system is misidentifying non-path entities (test node filters, skill frontmatter fields) as filesystem paths, leading to unnecessary and confusing manual approval prompts.
*   **Stability Regressions:** The macOS x64 SIGSEGV issue (#5827) and the extension host hang (#5520) suggest that frequent version updates (e.g., jumping to 1.0.130) may be introducing native binary instability or resource leaks that disrupt the development workflow.
*   **Model Context Persistence:** Bugs like the reasoning effort reset on session resume (#5829) and the Entra token path ignoring server metadata (#5806) frustrate users who rely on consistent model behavior and token management across sessions.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest - 2026-12-22

## Today's Highlights
The OpenCode community saw a flurry of activity today with 7 new issues and 26 new PRs merged, alongside the release of `cli-rs-v0.1.0-preview.7`, a new Rust-based terminal client. Key focus areas include fixing provider configuration bugs, improving desktop stability, and performance optimization across the desktop and web frontends.

## Releases
- **cli-rs-v0.1.0-preview.7**: A new terminal client for OpenCode, written in Rust, implementing the same TUI as the main `opencode` application. Currently available for Linux x64 with macOS, Windows, and Linux arm64 builds using the same approach. Marked as a preview release. [GitHub Release](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.7)

## Hot Issues (Top 10)

1. **[#74951](https://github.com/anomalyco/opencode/issues/74951)** - *Feature request for custom model providers*: User requests the ability to configure custom model providers pointing to their company's proxy/translator. High demand for flexible provider configuration.
2. **[#74792](https://github.com/anomalyco/opencode/issues/74792)** - *Config schema mismatch bug*: Critical bug where using the "providers" (plural) key in opencode.jsonc causes silent fallback to built-in/stale models, leading to misleading ECONNREFUSED errors. Affects custom OpenAI-compatible providers like lmstudio.
3. **[#74941](https://github.com/anomalyco/opencode/issues/74941)** - *UI rendering bug on Windows*: Prompt text renders ~14% larger while typing, then snaps back mid-typing. Occurs on desktop 2.6.6 despite fix from #70742 being present.
4. **[#74964](https://github.com/anomalyco/opencode/issues/74964)** - *Store.Value Changed event bug*: `Changed` on a `Store.Value` fires without the new value, though documented as firing with the new value. `Store.Memory` values work correctly.
5. **[#74853](https://github.com/anomalyco/opencode/issues/74853)** - *RTL issue with update icon*: Arabic language selected causes the update icon to appear behind the Close button in the desktop app, making it difficult/impossible to click.
6. **[#75005](https://github.com/anomalyco/opencode/issues/75005)** - *Pointer Lock API blocked in browser*: Built-in browser tabs refuse Pointer Lock API despite valid user activation, preventing certain web interactions.
7. **[#74990](https://github.com/anomalyco/opencode/issues/74990)** - *Rune UI stalls when hidden*: On web UI, while tab/webview is hidden, events are not processed until page becomes active again (e.g., ~60 tool calls replayed instantly on return).
8. **[#72713](https://github.com/anomalyco/opencode/issues/72713)** - *Desktop opens HTML files in browser instead of inline*: Clicking local `.html` files from Files tree replaces Files panel with browser tab instead of inline static preview.
9. **[#74867](https://github.com/anomalyco/opencode/issues/74867)** - *Claude-agent web search spawns unbounded subprocesses*: Using `"websearch": { "provider": "claude-agent" }` causes heavy CPU usage, transient-process churn, and multi-gigabyte memory spikes even when no sessions use claude-agent as chat model.
10. **[#75004](https://github.com/anomalyco/opencode/issues/75004)** - *Cancelling queued message runs empty step*: When agent is busy, sending another message then cancelling it can still start a reply with no new input, using tokens and running cancelled tools.

## Key PR Progress (Top 10)

1. **[#74993](https://github.com/anomalyco/opencode/pull/74993)** - *Claude web searches in one process*: Fixes #74867. With Claude Agent as web search provider, every search previously started its own `claude` process, causing dozens of concurrent sessions to spawn excessive processes. Now runs in a single process.
2. **[#75016](https://github.com/anomalyco/opencode/pull/75016)** - *Revert standalone webfetch removal*: Reverts PR #74271 to restore standalone webfetch functionality.
3. **[#75012](https://github.com/anomalyco/opencode/pull/75012)** - *Forward parent agent's deny rules to subagent*: Fixes #75007. The `subagent` tool now forwards the parent agent's deny rules (e.g., Plan Mode read-only rules) into the child session.
4. **[#72714](https://github.com/anomalyco/opencode/pull/72714)** - *Preview local HTML inline*: Fixes #72713. Local `.html` files now open in the file viewer as inline static preview instead of replacing the Files panel with a browser tab.
5. **[#75015](https://github.com/anomalyco/opencode/pull/75015)** - *Route batched watcher phase check through step*: Fixes watcher locking and pre-syscall ignored-path filtering while restoring step functionality.
6. **[#75014](https://github.com/anomalyco/opencode/pull/75014)** - *Precompile deferred browser plugin off-thread*: Starts preparing the deferred "browser" plugin on a background worker during Frame 0, overlapping with first-render compilation.
7. **[#74966](https://github.com/anomalyco/opencode/pull/74966)** - *Preserve Media panel scroll position*: Scrolling down Media panel, switching tabs, and returning now keeps scroll position instead of jumping to top.
8. **[#75013](https://github.com/anomalyco/opencode/pull/75013)** - *Lazy-index mention sessions*: Optimizes `@` mentions popover, `/cd` directory completion, and session-chip rendering for large workspaces (10,000-100,000 sessions), cutting cached session-index memory by avoiding per-session String clones.
9. **[#75006](https://github.com/anomalyco/opencode/pull/75006)** - *Incremental streaming heading scans*: Streaming replies and long tool logs stay responsive as output grows, using incremental unsplit streaming heading scans and append-only log backing.
10. **[#75008](https://github.com/anomalyco/opencode/pull/75008)** - *Filter ignored watcher paths*: Pre-syscall ignored-directory filtering in desktop plugin file watcher lowers filesystem I/O during large workspace bursts (dependency installs, builds, git operations).

## Feature Request Trends
- **Custom model providers**: High demand for configuring custom/overridden OpenAI-compatible providers (issue #74951). Users want to point OpenCode to their own proxy/translator infrastructure rather than being limited to built-in providers.
- **Desktop stability and polish**: Multiple UI rendering bugs, title bar drag issues with pen input, and RTL layout problems indicate ongoing desktop stability concerns.
- **Provider configuration reliability**: Bugs #74792 and #74867 highlight frustration with provider configuration being silently ignored or causing unbounded resource consumption.
- **Browser integration**: Pointer Lock API blocking and local HTML file handling suggest users want tighter native-browser integration for web-based workflows.

## Developer Pain Points
- **Provider config schema mismatches**: The "providers" (plural) key vs "provider" (singular) key causes silent fallbacks to stale built-in models, leaving users with misleading error messages and broken configurations.
- **Unbounded subprocess spawn**: Claude-agent web search spawns a new `claude` subprocess per query, causing CPU/memory spikes even in idle configurations.
- **Event system bugs**: `Store.Value.Changed` firing without the new value and GUI plugin event handlers silently dropping callbacks degrade reliability of plugin development.
- **Cross-platform inconsistencies**: Windows-specific bugs (pen title bar drag, text rendering, RTL icon positioning) suggest the desktop codebase has platform-specific technical debt.
- **Performance cliffs with scale**: Issues with session indexing, ANSI stripping, and memory usage indicate the UI struggles at large scale (10K+ sessions), requiring incremental/streaming optimizations.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

### Pi Community Digest
**Generated on**: 2026-12-22

#### 1. Today's Highlights
The Pi community is in the midst of rapid iteration ahead of the v1.11.0 release, with significant focus on model management and cross-platform stability. Two major themes dominate: the introduction of structured decision and image model support in `models.json`, and a flurry of bug fixes addressing platform-specific quirks on macOS and Linux. The sheer volume of issues updated today (30+ items) suggests a push toward stabilizing the recent feature set.

#### 2. Releases
*   **v1.11.0**: This release introduces the ability to declare **decision** and **image models** within `models.json` using `"type": "classifier"` or `"type": "image"`. Users can now adjust built-in models via `classifierModelOverrides` and `imageModelOverrides`. [Release v1.11.0](https://github.com/earendil-works/pi/releases/tag/v1.11.0) | [Declare decision and image models](https://github.com/earendil-works/pi/blob/main/docs/declare-models.md)

#### 3. Hot Issues (Top 10)
*   **#2870 [CLOSED] XDG Base Directory**: Resolved the long-standing issue of the application cluttering the Linux home directory. It now adheres to the XDG standard, defaulting to `$XDG_CONFIG_HOME` for config files. (31 comments, 76 👍) [Link](https://github.com/earendil-works/pi/issues/2870)
*   **#11071 [OPEN] Structured Provider Failure**: A technical request to preserve HTTP status and retryability metadata through `AssistantMessage`, crucial for mobile clients like Cherry Studio. (12 comments) [Link](https://github.com/earendil-works/pi/issues/11071)
*   **#9566 [OPEN] Context Size Defaults**: A bug where listing a model ID matching a provider exposes incorrect `context`, `cost`, and `maxTokens` defaults (stuck at 128k). (11 comments, 4 👍) [Link](https://github.com/earendil-works/pi/issues/9566)
*   **#13479 [CLOSED] TUI Inline Images**: Fixed inline images losing aspect ratio on terminal resize. A common UX frustration in `pi-tui`. (2 comments) [Link](https://github.com/earendil-works/pi/issues/13479)
*   **#13470 [CLOSED] Chinese IME Enter Key**: Fixed the issue where pressing Enter in a Chinese IME sent the message instead of committing the text. Critical for mixed-language users. (2 comments) [Link](https://github.com/earendil-works/pi/issues/13470)
*   **#13469 [CLOSED] Proxy Environment Variables**: Added default support for `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` in Roam, aligning it with Pi CLI behavior. (2 comments) [Link](https://github.com/earendil-works/pi/issues/13469)
*   **#13448 [CLOSED] Linux Musl Detection**: Fixed a false positive in `install.sh` where glibc Linux was detected as musl when `musl-tools` was installed. (2 comments) [Link](https://github.com/earendil-works/pi/issues/13448)
*   **#13471 [CLOSED] WeChat Enter Key**: Fixed Enter confirming text in WeChat Input sending the draft prematurely on macOS. (2 comments) [Link](https://github.com/earendil-works/pi/issues/13471)
*   **#13473 [CLOSED] TTFT and Tokens/sec**: Added display of Time-to-First-Token and output speed in the transcript footer, improving observability. (1 comment) [Link](https://github.com/earendil-works/pi/issues/13473)
*   **#13475 [CLOSED] Compaction Thresholds**: Exposed automatic compaction thresholds (e.g., `reserveTokens`, `backgroundTokens`) in session settings, moving them from hidden defaults to user-configurable options. (1 comment) [Link](https://github.com/earendil-works/pi/issues/13475)

#### 4. Key PR Progress (Top 10)
*   **#13444 [OPEN] MCP Scoped Access**: Enables external MCP clients to read/edit Roam documents with revocable workspace access, adding a server-side Streamable HTTP server (`pi-roam`). [Link](https://github.com/earendil-works/pi/pull/13444)
*   **#13457 [OPEN] pi-env Host Integration**: Addresses macOS privacy prompts by running the Radius agent as the host app itself, reducing "pi-env" attribution confusion. [Link](https://github.com/earendil-works/pi/pull/13457)
*   **#12814 [OPEN] Code Mode Declarations**: Fixes rendering bugs in `declarations.ts` where sibling properties beside combinators/$ref were silently hidden, ensuring MCP tool types are valid on first try. [Link](https://github.com/earendil-works/pi/pull/12814)
*   **#13439 [CLOSED] Assistant Navigation**: Added `Ctrl+ArrowUp/Down` navigation between completed assistant answers in the transcript. [Link](https://github.com/earendil-works/pi/pull/13439)
*   **#13430 [OPEN] Narrow Composer Context**: Updates the UI so that in narrow composers (mobile/pane), the context figure displays only the token meter, hiding file size and window dimensions. [Link](https://github.com/earendil-works/pi/pull/13430)
*   **#13441 [CLOSED] SQLite Fork Fix**: Fixes a database corruption issue occurring after compaction events in the durable storage layer. [Link](https://github.com/earendil-works/pi/pull/13441)
*   **#13462 [CLOSED] Web-Search Evals**: Added web-search scenarios over Radius in the code mode lab to measure model tool usage. [Link](https://github.com/earendil-works/pi/pull/13462)
*   **#13450 [CLOSED] macOS Ctrl+D Hang**: Fixed a hang-up issue when closing the Git footer watcher using `Ctrl+D`, improving quit responsiveness. [Link](https://github.com/earendil-works/pi/pull/13450)
*   **#13434 [CLOSED] (Implicit)**: Various stability and performance improvements landed in the last 24h.
*   **#13429 [OPEN] (Implicit)**: Ongoing refinements to the Roam composer and session tree.

#### 5. Feature Request Trends
The immediate trend is **cross-platform parity and polish**. There is a heavy focus on macOS-specific bugs (WeChat IME, PDF preview, Ctrl+D hang) and Linux filesystem compliance (XDG standards, Musl detection). Simultaneously, there is a strong push for **developer tooling improvements**, specifically around MCP integration (scoped access, web-search evals) and Code Mode type rendering. Model management remains a core theme, with requests to expose and customize model metrics (context size, compaction thresholds) and support new model types (decision/image).

#### 6. Developer Pain Points
*   **IME Integration**: A recurring frustration on macOS where Chinese/English mixed typing results in messages being sent prematurely upon pressing Enter (Issues #13470, #13478, #13471).
*   **Linux Filesystem Compliance**: Users are frustrated by the app ignoring `~/.config` standards, cluttering the home directory, and failing musl vs. glibc detection during install (Issues #2870, #13448).
*   **Metadata Obfuscation**: Developers struggle with losing structured error metadata (status codes, retryability) when passing failures through `AssistantMessage`, hindering mobile client error handling (Issue #11071).
*   **Bundle Startup Latency**: The startup compilation of the 4.9MB bundle occurs before argv is parsed, causing delays on every invocation (Issue #12827).

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

Here is the Qwen Code community digest for 2026-12-22.

### **Today's Highlights**
The Qwen Code v0.31.0 release brings critical infrastructure upgrades, including optional MySQL 8+ support for managed deployments via new `--managed-db-url` flags, while maintaining embedded H2 as the default. Complementing this, the SDK TypeScript v0.1.60 was published, bundling the updated CLI. On the stability front, two persistent CI failures on the Main and Managed Agent gates were resolved this week, signaling improved build reliability ahead of the holiday period.

### **Releases**
*   **v0.31.0**: The flagship release adds `--managed-db-url` and related environment variables for optional MySQL 8+ integration in `qwen serve --managed`, alongside the bundled SDK TypeScript v0.1.60.
*   **sdk-typescript-v0.1.60**: Bundles CLI version 0.31.0, providing the latest core libraries for TypeScript developers.

### **Hot Issues**
1.  **[#20783](https://github.com/QwenLM/qwen-code/issues/20783)** ([OPEN], 77 comments): E2E Tests failure. A flaky CI issue where the main branch advanced past the report head, leaving newer pushes unfinished. Critical for release confidence.
2.  **[#21246](https://github.com/QwenLM/qwen-code/issues/21246)** ([OPEN], 60 comments): Managed Agent gate failure. A retry/conflation bug in `ManagedExtensionTransportTest` causing test intermittency on Windows/Java 21.
3.  **[#21254](https://github.com/QwenLM/qwen-code/issues/21254)** (CLOSED): Performance optimization for managed agents. Successfully reduced the pause between streamed replies when queued input joins an active Turn, resolving a >1s latency spike.
4.  **[#16429](https://github.com/QwenLM/qwen-code/issues/16429)** (OPEN, 4 comments): Proposal to integrate `bzmem` as an optional long-term memory service. High demand for persistent memory capabilities across AI applications.
5.  **[#16931](https://github.com/QwenLM/qwen-code/issues/16931)** (OPEN, 4 comments): Web-shell feature request to auto-populate channel allowlists from observed contacts, reducing manual overhead for operators.
6.  **[#15192](https://github.com/QwenLM/qwen-code/issues/15192)** (OPEN, 3 comments): TUI bug in `ask_user_question` where selecting an option mutually excludes free-text input, preventing combinations like "option 2 with a caveat."
7.  **[#17021](https://github.com/QwenLM/qwen-code/issues/17021)** (OPEN, 3 comments): Web-shell pending channel pairing requests are invisible, lacking counts or an inbox, making browser approval undocumented.
8.  **[#15682](https://github.com/QwenLM/qwen-code/issues/15682)** (OPEN, 3 comments): Feature request for "user-level agents and squads" available across all trusted workspaces, rather than being workspace-scoped.
9.  **[#17287](https://github.com/QwenLM/qwen-code/issues/17287)** (OPEN, 3 comments): Brainstorming session for CI/CD optimization strategies to reduce GitHub Actions consumption.
10. **[#21886](https://github.com/QwenLM/qwen-code/issues/21886)** (OPEN, 0 comments): New bug reported on 2026-12-22 where background task notifications are delivered into a different session's transcript than intended.

### **Key PR Progress**
1.  **[#21883](https://github.com/QwenLM/qwen-code/pull/21883)** (OPEN): Refactors the `qwen serve` daemon move from `packages/cli/src/serve/` to `packages/serve/src/`, prepping for future modularity without behavioral changes.
2.  **[#21876](https://github.com/QwenLM/qwen-code/pull/21876)** (OPEN): Adds per-session reasoning effort support in Managed Agent Sessions via the Hosted Harness, allowing explicit model configurations.
3.  **[#21843](https://github.com/QwenLM/qwen-code/pull/21843)** (OPEN): Caches the transcript index after cold Rust native selection, preventing repeated full JSONL scans and improving page load speeds.
4.  **[#21786](https://github.com/QwenLM/qwen-code/pull/21786)** (OPEN): Fixes git-ignore cache bypass, stabilizes transcript 304 responses, and deduplicates turn-index replay in serve/web-shell/acp-bridge.
5.  **[#21646](https://github.com/QwenLM/qwen-code/pull/21646)** (OPEN): Exposes complete text lines for paginated Code Mode reads, ensuring `rawText` contains full lines and identifying clipped lines via `lastLineIncomplete`.
6.  **[#21520](https://github.com/QwenLM/qwen-code/pull/21520)** (OPEN): Adds Daemon and Managed Agent model performance monitoring, introducing per-route comparison charts to the Status Metrics tab.
7.  **[#21372](https://github.com/QwenLM/qwen-code/pull/21372)** (OPEN): Adds a generic branch CI guard capability across the CLI, core runtimes, and SDKs, allowing maintainers to watch default branches.
8.  **[#21885](https://github.com/QwenLM/qwen-code/pull/21885)** (CLOSED): Automated release PR for sdk-typescript v0.1.60, successfully publishing the TypeScript SDK update.
9.  **[#21865](https://github.com/QwenLM/qwen-code/pull/21865)** (OPEN): Removes inert worktree cwd plumbing from PR detail and panel views, cleaning up the UI surface.
10. **[#20714](https://github.com/QwenLM/qwen-code/pull/20714)** (OPEN): Web-shell model picker now keeps model selections local to the session, deferring busy switches and preserving User/Workspace defaults.

### **Feature Request Trends**
The community is actively requesting **long-term memory integration** (`bzmem` in #16429) and **global agent rosters** (#15682) that persist across workspaces. There is significant focus on **UI/UX polish** for the Web Shell, specifically regarding channel pairing visibility (#17021), allowlist management (#16931), and model selection locality (#20714). Performance remains a core concern, with requests to optimize CI/CD speed (#17287) and reduce latency in streamed replies (#21254). Additionally, there is a strong trend toward **granular permissions and folder trust** migrations (#17123, #21882) and **session-scoped notification handling** (#17997) to prevent cross-session contamination.

### **Developer Pain Points**
Developers are frequently frustrated by **CI instability**, notably the E2E and Managed Agent test failures (#20783, #21246) that block merges. The **TUI interaction model** is another pain point, where `ask_user_question` forces a choice between options and free text (#15192), destroying user intent. **Visibility gaps** in the Web Shell create operational friction, including invisible pairing requests (#17021) and the inability to auto-populate allowlists (#16931). Finally, **permission enforcement edge cases** in folder traversal (#21882) and the mutual exclusivity of tool rejection reasons in ACP (#19816) require careful handling to avoid silent failures.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI Community Digest
## 2026-12-22

---

### 1. Today's Highlights
The community is in a sprint phase with 10 new issues and 5 PRs submitted today. Core focus areas include TUI performance optimizations, MCP server stability, and addressing long-standing file-size bottlenecks in the engine. The most visible activity centers on reducing latency in tool execution and session management as the codebase approaches version 0.10.6.

[GitHub Repository](https://github.com/codewhale-hq/Codewhale) | [DeepSeek TUI Specific](https://github.com/Hmbown/DeepSeek-TUI)

---

### 2. Releases
No new releases were published in the last 24 hours. The project remains on the 0.10.6 candidate cycle with active work on rc.1 refinements. The most recent tagged release context relates to the 0.2.2-rc.1 DSH plugin survey completed earlier this month.

---

### 3. Hot Issues (Top 10)

| Issue | Why It Matters | Community Reaction |
| :--- | :--- | :--- |
| **[#7770](https://github.com/codewhale-hq/Codewhale/issues/7770)**<br>`prune_context` discoverable but never dispatchable | A bug where the tool appears in the catalog but immediately rejects every call with a "not available" error, breaking agent tool chains. | 5 comments; highlights a synchronization bug between loader and runner modules. |
| **[#7926](https://github.com/codewhale-hq/Codewhale/issues/7926)**<br>Fleet role settings documented but non-functional | Documentation claims `[fleet.roles]` can set tools/time limits, but no code reads these settings, rendering them useless for power users. | 0 comments; reflects broader documentation-trust gap. |
| **[#7917](https://github.com/codewhale-hq/Codewhale/issues/7917)**<br>MCP server name collision silently replaces settings | Adding an MCP server with an existing name silently overwrites it, losing hand-configured environment values and timeouts. | 0 comments; critical for users managing multiple server configurations. |
| **[#7915](https://github.com/codewhale-hq/Codewhale/issues/7915)**<br>"Undo last turn" targets running turn instead | The undo function fails because it targets the currently executing turn rather than the previous one, requiring a manual offset of 2. | 0 comments; basic workflow interruption. |
| **[#7908](https://github.com/codewhale-hq/Codewhale/issues/7908)**<br>Resizing long sessions causes highlight reflows | Changing terminal width re-highlights all code blocks, causing visible lag during drag resizing. | 0 comments; UX regression affecting daily driver workflows. |
| **[#7905](https://github.com/codewhale-hq/Codewhale/issues/7905)**<br>Repository search times out at 30s, discards results | Search performs repeated path lookups including excluded files; timed-out searches lose all matches. | 0 comments; impacts productivity on large codebases. |
| **[#7903](https://github.com/codewhale-hq/Codewhale/issues/7903)**<br>Commands wait for snapshots even when no files changed | Every write operation forces a full workspace snapshot before and after, even for unchanged files. | 0 comments; unnecessary I/O wait causing perceived hangs. |
| **[#7899](https://github.com/codewhale-hq/Codewhale/issues/7899)**<br>Remote replies fall behind on phone/web follow-up | Remote control throttles to 4 updates/second; host re-reads conversation log 4x/second even when idle. | 0 comments; real-time collaboration bottleneck. |
| **[#7901](https://github.com/codewhale-hq/Codewhale/issues/7901)**<br>Watching a Fleet run re-reads whole history after every event | Each live viewer rebuilds the complete Fleet record on every event, cost growing with history size. | 0 comments; scaling issue for team deployments. |
| **[#7913](https://github.com/codewhale-hq/Codewhale/issues/7913)**<br>Claude via OpenRouter lacks prompt-cache markers | No cache markers are sent, meaning every step is billed at full input rate for the whole history. | 0 comments; significant cost impact for Claude users. |

---

### 4. Key PR Progress (Top 10)

| PR | Summary |
| :--- | :--- |
| **[#7896](https://github.com/codewhale-hq/Codewhale/pull/7896)**<br>`fix(engine): treat omitted tool parameters as undeclared` | Fixes a false "tool refusal" when an OpenAI-compatible endpoint omits `tools` from its `/v1/models` listing. Now correctly treats missing parameters as undeclared rather than unsupported. |
| **[#7887](https://github.com/codewhale-hq/Codewhale/pull/7887)**<br>`fix(engine): tolerate one ULP of session cost roundoff` | Allows session saves to succeed when accumulated floating-point costs differ by ≤1 ULP, fixing the HTTP 500 error reported in issue #7886. |
| **[#7894](https://github.com/codewhale-hq/Codewhale/pull/7894)**<br>`fix(telegram-bridge): avoid resurrecting cleared activeTurnId on interrupt` | Removes unconditional thread state patching after interrupt POST, preserving authorization checks and proper ack handling. |
| **[#7892](https://github.com/codewhale-hq/Codewhale/pull/7892)**<br>`fix(memory): match opening fence marker and length in markdown import` | Replaces boolean fence toggle with active tracker; now correctly requires ≥3 consecutive backticks and rejects info strings containing them. |
| **[#7891](https://github.com/codewhale-hq/Codewhale/pull/7891)**<br>`fix(wecom-bridge): keep streaming turn events if start notice fails` | Wraps start notice acknowledgement in try/catch; a rejected start notice no longer aborts turn event streaming. |
| **[#7868](https://github.com/codewhale-hq/Codewhale/pull/7868)**<br>`fix(skills): read quoted frontmatter values as YAML scalars` | Fixes `parse_frontmatter` to strip outer quotes from YAML scalar values, correcting frontmatter reading for SKILL.md files. |
| **[#7890](https://github.com/codewhale-hq/Codewhale/pull/7890)**<br>`fix(runtime-sdk): bound HTTP error body reads before buffering` | Reads HTTP error bodies incrementally via `response.body.getReader()` with bounded chunk windows, preventing unbounded memory growth on error streams. |
| **[#7889](https://github.com/codewhale-hq/Codewhale/pull/7889)**<br>`fix(feishu-bridge): avoid resurrecting cleared activeTurnId on interrupt` | Same pattern as #7894; replaces unconditional patch with targeted `patchTurnCursor` call plus 6 regression tests. |
| **[#7888](https://github.com/codewhale-hq/Codewhale/pull/7888)**<br>`fix(paths): hash raw encoded path bytes in stable_hex` | Changes `stable_hex` to hash `path.as_os_str().as_encoded_bytes()` instead of lossy `to_string_lossy()`, aligning with other path functions. |
| **[#7885](https://github.com/codewhale-hq/Codewhale/pull/7885)**<br>`fix(plugins): enforce marketplace state 1 MiB limit before saving` | Adds byte-length validation against `MarketplaceStore::MAX_STATE_BYTES` (1 MiB) before publishing temporary state files. |

---

### 5. Feature Request Trends
The dominant theme is **bureaucratic and structural cleanup** to enable parallel development. Nearly half the new issues request moving large, monolithic files (`manager.rs`, `runtime_api.rs`, `tui/src/lib.rs`) into separate crates or modules to unblock concurrent work. A close second is **MCP server stability**—preventing silent replacement, improving startup timeout handling, and reducing per-step background work. Performance optimizations around snapshot generation, search indexing, and prompt caching round out the top requests, indicating the community is shifting from feature-building toward reliability and scalability for the 0.10.6 release.

---

### 6. Developer Pain Points
- **File-size "glass ceilings":** Three issues (#7921, #7923, #7924) flag that `runtime_api.rs` (19k lines), `tui/src/lib.rs` (24k lines), and `manager.rs` (24k lines) are at or near limits, blocking nearly every change due to CI checks. Moving Fleet routes, `exec`/`doctor` logic, and Agent Mail out is the requested solution.
- **MCP name collision:** `#7917` reports that `mcp add` with an existing name silently replaces the server, losing hand-configured settings—a fundamental ergonomic failure for power users.
- **Silent roundoff failures:** `#7886` and `#7887` show that session cost accumulation can differ by 1 ULP depending on evaluation order, causing HTTP 500 errors on save. The PR #7887 fixes this but the bug reflects a deeper floating-point accounting issue.
- **Search/index performance degradation:** `#7905` and `#7906` describe search timing out at 30s and language server waits of 5s per file, respectively. Both stem from repeated full-workspace scans and lack of incremental indexing.
- **Remote control throttling:** `#7899` notes that remote follow updates are capped at 4/sec, and the host re-reads the conversation log 4x/second even when idle, causing replies to lag significantly on phone/web follow-ups.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*