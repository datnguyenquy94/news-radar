# AI CLI Tools Community Digest 2026-12-16

> Generated: 2026-12-15 19:17 UTC | Tools covered: 10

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

The AI CLI tool ecosystem on December 16, 2026, is characterized by a bifurcation between heavyweight, feature-rich agents and lightweight, focused executors. Anthropic's Claude Code and OpenAI's Codex dominate the "agentic" space, prioritizing complex workflow automation, sub-agent coordination, and deep IDE integration, albeit at the cost of significant context management overhead and backend stability challenges. Conversely, tools like Gemini CLI, OpenCode, and Pi focus on TUI-based reliability, security hardening, and developer experience (DX) refinements. A clear trend toward "stabilization" is evident, with many projects shifting from raw feature velocity to fixing regression bugs, optimizing token usage, and hardening authentication flows.

### 2. Activity Comparison

| Tool | Open Issues (Today) | Closed PRs (Today) | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 | 3 | v2.1.347 (Released) |
| **OpenAI Codex** | 10 | 10 | Alpha builds (v0.179 series) |
| **Gemini CLI** | 10 | 10 | v0.75.0-nightly / v0.74.0-preview |
| **OpenCode** | 10 | 10 | v2.2.6 (No new release) |
| **Qwen Code** | 10 | 10 | v0.30.2 / v0.30.1 (Released) |
| **Pi** | 10 | 10 | No new version |
| **Copilot CLI** | 10 | 0 | v1.0.127 (Released) |
| **DeepSeek TUI** | 10 | 0 | No new version |
| **Kimi Code** | 0 | 0 | No activity |
| **Grok Build** | 0 | 0 | No activity |

### 3. Shared Feature Directions

*   **Agent Autonomy & Sub-agent Coordination:** A dominant theme across Claude Code (#27302, #45596), Gemini CLI (#21968, #22601), and Qwen Code (#20691). Communities are demanding that models invoke skills and sub-agents autonomously, with better governance and trajectory tracking to prevent runaway processes.
*   **Safety & Policy Enforcement:** Significant focus on sandbox integrity and destructive command prevention. Gemini CLI (#30850, #22672) and OpenCode (#46358) are actively refining guards against `git reset --force` and managing "Plan mode" directory logic, indicating a maturing focus on "safe" agent execution.
*   **Authentication & Identity Management:** A cross-tool pain point. Claude Code (#27302, #115242), Copilot CLI (#5759, #5766), and OpenCode (#71395, #71418) all report issues with connector account management, token refresh failures, and OAuth diagnostics, highlighting the critical complexity of enterprise-grade identity in CLI workflows.
*   **Context & Token Management:** Issues #116934 (Claude Code), #66820 (Codex), and #7768 (DeepSeek TUI) collectively highlight the friction between powerful tool usage and token quota exhaustion, driving demand for smarter scoping and "goal-verifier" feedback retention (noted in Qwen Code v0.30.2).

### 4. Differentiation Analysis

*   **Claude Code vs. OpenAI Codex:** Claude Code focuses on the "web automation" and "connector account" space, targeting power users managing multiple GitHub identities and browser-based tasks. Codex is consumed with backend capacity errors and account-specific throttling, reflecting OpenAI's hosted model constraints. Claude’s approach is more "tool-centric" (browser/editor actions), while Codex is "model-centric" (quota/model availability).
*   **Gemini CLI vs. OpenCode:** Gemini CLI targets the "security sandbox" and "sub-agent reliability" space with a heavy focus on CRLF handling and policy engines, catering to developers building cross-platform automated agents. OpenCode is laser-focused on the "TUI and DX" experience, prioritizing OSC 7501 status reporting, contrast readability, and session hang prevention for local terminal users.
*   **Pi vs. Qwen Code:** Pi distinguishes itself with a "Durable Session" architecture and markdown document infrastructure (ERNDL-1641), positioning it as a platform for long-running, stateful workflows. Qwen Code is geared toward the "Managed Agent" and "Web Shell" user, focusing on UI/UX refinements like font scaling and approval modes for interactive development.

### 5. Community Momentum & Maturity

*   **High Momentum & Rapid Iteration:** **Qwen Code** and **Gemini CLI** are the most active, each pushing 10 PRs and stable releases today. **Claude Code** shows strong momentum with a recent v2.1.347 release and active issue triage, though it is currently plagued by critical bugs (Amazon block, context inflation).
*   **Stabilization Phase:** **OpenCode** and **Copilot CLI** are in a mature stabilization phase. OpenCode has not released a new version recently but is closing many legacy bugs (#62636, #60411). Copilot CLI's v1.0.127 is a maintenance release focused on cross-platform stability rather than new features.
*   **Niche/Specialized:** **DeepSeek TUI** and **Pi** have smaller, highly specialized communities focused on specific OS environments (Windows/Zellij, macOS) and durable session concepts, respectively. They are quieter but addressing foundational stability issues (#9656, #13180).

### 6. Trend Signals

*   **The "Context Tax" Backlash:** The regression in Claude Code (#116934) and the context overflow in DeepSeek TUI (#7768) signal that the industry is reaching a breaking point with unbounded tool usage. Developers are increasingly vocal about the need for "tool budgets" and automatic context compaction to prevent quota exhaustion.
*   **Authentication as the New API:** Across Claude Code, Copilot CLI, and OpenCode, the most virulent issues are no longer about code generation, but about *access*. The inability to manage multiple accounts, refresh tokens, or authenticate to enterprise environments (GHES/OIDC) is becoming the primary blocker for adoption in professional settings.
*   **Sub-agent Governance:** The recurring demand for "buddy" returns (Claude Code), better sub-agent evaluation (Gemini CLI/Qwen Code), and "goal-verifier" feedback (Qwen Code) suggests a maturing market where the focus is shifting from *how* to generate code to *how* to manage the AI agent's lifecycle and accountability.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

**Claude Code Skills Community Highlights Report**
*Data as of 2026-12-16 | Source: github.com/anthropics/skills*

---

### 1. Top Skills Ranking
The following 7 Skills (PRs) have attracted the most community comments and attention as of the reporting date:

| # | PR | Author | Created | Updated | Comments | 👍 | Status | Key Functionality |
|---|----|--------|---------|---------|----------|-----|--------|-----|
| **#1** | **[#1742](https://github.com/anthropics/skills/pull/1742)** | Kuldeeep18 | 2026-09-08 | 2026-10-08 | undefined | 0 | **Open** | Fixes MCP `streamable_http_client` rename to `streamable_http_client` in `mcp>=2.0.0`, enabling custom headers via `create_mcp_http_client`. Critical integration fix for modern MCP servers. |
| **#2** | **[#1298](https://github.com/anthropics/skills/pull/1298)** | MartinCajiao | 2026-06-10 | 2026-09-16 | undefined | 0 | **Open** | Isolates trigger evals, handles Windows subprocess pipe `select()` failures, and prevents runtime failures from becoming invalid triggers. Foundational quality-of-life improvement for skill reliability. |
| **#3** | **[#1245](https://github.com/anthropics/skills/pull/1245)** | mrdesouzaphd-cmyk | 2026-06-02 | 2026-10-15 | undefined | 0 | **Open** | Adds `notion-spec-to-implementation` and `quantitative-resume-auditor` skills. Transforms product specs into concrete Notion tasks and audits resume quantitative impact. |
| **#4** | **[#525](https://github.com/anthropics/skills/pull/525)** | kitao | 2026-03-05 | 2026-12-13 | undefined | 0 | **Open** | Adds `pyxel` skill for retro game development in Python. Covers 2D games, Pyxel Cube, pixel art, animated sprites, tilemaps, sound, and input timing. |
| **#5** | **[#1980](https://github.com/anthropics/skills/pull/1980)** | Pcmhacker-piro | 2026-10-06 | 2026-11-01 | undefined | 0 | **Open** | Avoids `shell=True` in `with_server.py` for webapp testing. Replaces `subprocess.Popen(..., shell=True)` with safer alternatives to prevent command injection (CWE-78) risks. |
| **#6** | **[#1975](https://github.com/anthropics/skills/pull/1975)** | gerardrecinto | 2026-10-06 | 2026-12-12 | undefined | 0 | **Open** | `pptx`: rejects `--cols` below 1 in `thumbnail.py`. Errors out upfront instead of failing after LibreOffice render with unrelated `ValueError`. |
| **#7** | **[#1771](https://github.com/anthropics/skills/pull/1771)** | ProofCore-Protocol | 2026-09-15 | 2026-09-16 | undefined | 0 | **Open** | Adds `proofcore-contract-auditor` skill for Web3 developers. Performs static analysis of Solidity/Rust smart contracts and anchors cryptographic audit proofs onto the TON Blockchain. |

*Notes:* "Comments: undefined" indicates the GitHub API did not return comment counts for these PRs at the time of data extraction. All are currently **Open** (not yet merged).

---

### 2. Community Demand Trends
Analysis of open Issues reveals strong community interest in the following directions:

*   **Workflow Automation & Safety:** Issue **#1980** (avoiding `shell=True`) and **#189** (duplicate skill installation) highlight a demand for safer, more reliable automation primitives that prevent common security pitfalls and configuration conflicts.
*   **Cross-Platform & Integration Reliability:** Issues **#1298** (Windows trigger evals) and **#1120** (Windows `socket.AF_UNIX` crashes) underscore the community's need for Skills that function reliably across diverse operating systems and environments.
*   **Specialized Domain Skills:** The proliferation of domain-specific Skills (e.g., **#525** Pyxel for retro games, **#1771** proofcore-contract-auditor for Web3, **#1245** Notion integration) indicates a trend toward vertical-specific productivity tools that extend Claude Code's capabilities into niche professional domains.

---

### 3. High-Potential Pending Skills
These active PRs are strong candidates for imminent merging, based on recency and scope:

*   **#1980** (`webapp-testing: avoid shell=True`): A security-critical fix that aligns with best practices for subprocess management. Merging would immediately improve the safety of web testing workflows.
*   **#1298** (`fix(skill-creator): isolate trigger evals`): Addresses core evaluation reliability issues. Merging would improve the fidelity of skill trigger metrics, directly impacting how well new Skills are validated.
*   **#1742** (`fix(mcp-builder): support mcp>=2`): Updates the MCP builder for the latest protocol version. Essential for maintainers using modern MCP server implementations.

---

### 4. Skills Ecosystem Insight
**The community is prioritizing reliability, security, and cross-platform robustness over purely feature-driven additions.** The most concentrated demand is for Skills that "just work" across environments—fixing `shell=True` injection risks, resolving Windows subprocess failures, and updating integrations for the latest third-party tooling (MCP v2). While new domain-specific Skills (games, docs, blockchain) are being contributed, the highest engagement is consistently directed at stabilizing the foundation upon which those Skills operate.

---

# Claude Code Community Digest
**Date:** 2026-12-16

---

## 1. Today's Highlights
The Claude Code team released **v2.1.347** with two notable additions: the beta `/eval-builder` tool for testing code-review workflows on past Pull Requests, and a new prompt allowing users to approve actions previously auto-blocked by the system. On the issue front, a critical Chrome regression is blocking all of `amazon.com`, and the long-missing `/buddy` command remains a top community request.

📦 [v2.1.347 Release](https://github.com/anthropics/claude-code/releases/tag/v2.1.347) | 🐛 [Amazon.com Chrome Block](https://github.com/anthropics/claude-code/issues/114233) | 💡 [Multiple Connector Accounts](https://github.com/anthropics/claude-code/issues/27302)

---

## 2. Releases
**v2.1.347** (Released ~24h ago)
- ** `/eval-builder` (beta, paid plans):** Enables testing `/code-review` against historical PRs to verify `REVIEW.md` changes.
- ** Action approval prompt:** Shown when Claude stops without an allowed action, accessible via `ctrl+x` in the terminal for manual approval.

---

## 3. Hot Issues (Top 10)
1.  **[#27302](https://github.com/anthropics/claude-code/issues/27302)** (540 👍) *Support multiple Connector accounts (same connector, different accounts) on the web.*
    - **Why it matters:** Power users often manage separate personal and professional GitHub accounts. Currently, switching contexts requires re-authentication or separate sessions.
2.  **[#45596](https://github.com/anthropics/claude-code/issues/45596)** (1,208 👍) *"Bring Back Buddy" — Consolidated Plea.*
    - **Why it matters:** The April 1st `/buddy` easter egg was removed in v2.1.97 without notice. The community is demanding its return as a permanent feature.
3.  **[#114233](https://github.com/anthropics/claude-code/issues/114233)** (344 👍) *[BUG] Claude in Chrome blocks all of amazon.com since 2026-12-05.*
    - **Why it matters:** A safety restriction regression is preventing access to legitimate Amazon product pages and KDP reports, affecting daily workflows.
4.  **[#116934](https://github.com/anthropics/claude-code/issues/116934)** (33 👍) *[BUG] VS Code extension 2.1.346 tool results 3–7× larger.*
    - **Why it matters:** A recent regression massively inflates context usage, causing faster quota exhaustion. Users are rolling back to 2.1.339.
5.  **[#116200](https://github.com/anthropics/claude-code/issues/116200)** (0 👍) *[Bug] Usage limits reached faster since Dec 10 with parallel agents/sub-agents.*
    - **Why it matters:** Users report sudden limit throttling, suspecting a backend change related to parallel execution.
6.  **[#117570](https://github.com/anthropics/claude-code/issues/117570)** (0 👍) *[Bug] /restart creates duplicate archived sessions.*
    - **Why it matters:** The Remote Control `/restart` command is corrupting session history, creating archived duplicates under the same name.
7.  **[#117248](https://github.com/anthropics/claude-code/issues/117248)** (0 👍) *[Bug] Bash command wrongly denied by permission rule.*
    - **Why it matters:** A heredoc edge-case is causing legitimate bash commands to be blocked by permission rules, hindering automation.
8.  **[#11455](https://github.com/anthropics/claude-code/issues/11455)** (28 👍) *[Feature] Session Handoff / Continuity Support.*
    - **Why it matters:** Requested by systems integrators to allow handing off a Claude Code session between CLI and web UI seamlessly.
9.  **[#115871](https://github.com/anthropics/claude-code/issues/115871)** (0 👍) *[Bug] OSC 7501: two state=done reports per turn.*
    - **Why it matters:** Terminal notifications fire twice at the end of every turn, causing spam and UI clutter.
10. **[#98551](https://github.com/anthropics/claude-code/issues/98551)** (20 👍) *[Feature] Trust local-dev domains (e.g., *.lndo.site) in browser pane.*
    - **Why it matters:** Local development stacks like Lando and DDEV use domains pointing to 127.0.0.1, which are currently blocked by the sandbox security model.

---

## 4. Key PR Progress
- **[#27717](https://github.com/anthropics/claude-code/pull/27717)** (Closed): *docs: Add missing frontmatter fields to command reference.*
  - Adds 5 official frontmatter fields (`name`, `user-invocable`, `context`, `agent`, `hooks`) to the plugin-dev reference, aligning docs with the skills specification.
- **[#117589](https://github.com/anthropics/claude-code/pull/117589)**: *VS Code extension: show SessionStart hook systemMessage.*
  - New feature to surface the system message when a session opens via the SessionStart hook, improving observability for VS Code plugin developers.
- **[#117587](https://github.com/anthropics/claude-code/pull/117587)**: *[Feature] Make Claude Desktop behave more normally when launched from the command line.*
  - Addresses command-line launch behavior for Claude Desktop, improving integration with terminal workflows.

---

## 5. Feature Request Trends
Analysis of the 30+ open enhancement issues reveals three dominant directions:
1.  **Connector & Authentication Flexibility:** Users are demanding the ability to manage multiple accounts per connector (Issue #27302) and browser automation without requiring a separate claude.ai login (Issue #115242).
2.  **Workflow Continuity & State Management:** There is significant demand for "Session Handoff" (Issue #11455), preserving skill state after compaction (Issue #94564), and preventing duplicate archives on restart (Issue #117570).
3.  **Local Development & Sandbox Evasion:** A recurring theme is the need to trust local development domains (Issue #98551) and opt-out of the "untrusted external data" wrapper on channel messages (Issue #93314), indicating friction between the tool's security model and standard dev workflows.

---

## 6. Developer Pain Points
- **Chrome Safety Regression:** The `amazon.com` block (Issue #114233) is the most urgent technical bug, breaking web navigation for e-commerce and KDP users.
- **Context Explosion from VS Code Regression:** Issue #116934 shows that v2.1.346 inflated tool result sizes 3–7×, causing users to hit token limits rapidly and revert extensions.
- **Memory Leaks on macOS:** Issue #88524 reports that idle sessions hoard RAM linearly, thrashing 16GB machines when multiple MCP servers are active.
- **Heredoc Permission Edge-Case:** Issue #117248 highlights a flawed permission check where bash commands are denied if a heredoc body line starts with the delimiter text, breaking common scripting patterns.
- **/buddy Removal:** The removal of the `/buddy` command without replacement (Issue #45596) remains a source of community dissatisfaction regarding "personality" and UX delight.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

Here is the OpenAI Codex community digest for 2026-12-16.

### **Today's Highlights**
The Codex ecosystem continues to grapple with persistent capacity and connectivity errors, exacerbated by a flurry of alpha releases pushing version 0.179. Despite new CLI builds, users report widespread "Selected model is at capacity" failures across both desktop and CLI, suggesting backend instability rather than client issues.

### **Releases**
The last 24 hours saw the publication of several pre-release alpha builds leading up to version 0.179. Key releases include:
*   **rust-v0.179.0-alpha.4**: The latest alpha build, continuing the 0.179 development cycle.
*   **rust-v0.179.0-alpha.3** and **rust-v0.179.0-alpha.2**: Earlier alpha iterations in the same series.
*   **rust-v0.178.0-alpha.7**, **rust-v0.178.0-alpha.5.2**, and **rust-v0.178.0-alpha.5.1**: Final alpha patches for the 0.178 series.

*[View full release history](https://github.com/openai/codex/releases)*

### **Hot Issues** (Top 10)
These issues represent the most active discussions, focusing on capacity errors, account-specific bugs, and client stability.

1.  **#64618** [Windows][Codex Desktop] Repeated capacity errors despite available Plus quota. Users report 329–359s retry delays even with active subscriptions, indicating a potential server-side throttling bug.
2.  **#64598** [bug] HTTP 200 then stream closed with "Selected model is at capacity". A recurring issue where requests succeed initially but stall, forcing a ~300s wait before retry.
3.  **#53569** [Bug] Frequent "Selected model is at capacity" errors across Desktop, Web, and CLI despite sufficient quota. A long-standing (since October) complaint from Pro users about quota mismanagement.
4.  **#66603** [Account-specific Codex access failure] Persistent model capacity errors (HTTP 502) and Cloud authorization errors (HTTP 403). Affects 4 out of 5 tested accounts, suggesting a systemic account mapping issue.
5.  **#67455** [bug, app, connectivity] Account-specific 'Selected model is at capacity' with 300-380s server_overloaded backoff. Reports that even with 1% usage and 57 daily hits, the account is throttled heavily.
6.  **#35935** [Windows][Regression] Context compaction loses task state, repeats completed work, and exhausts weekly usage. A critical regression causing workflow disruption and wasted resources on Windows.
7.  **#66277** [Account-specific Codex capacity errors] Codex fails after the first request on macOS/Windows, while Web and API function normally. Highlights a client-specific initialization failure.
8.  **#66820** [Persistent "Selected model is at capacity" across all models] Despite 99% remaining usage, CLI and App repeatedly reconnect, indicating a possible connection pooling or state management bug.
9.  **#66322** [Selected model is at capacity on every tested model] With 129 events logged between Dec 5-8, this issue documents a severe and widespread capacity blockade affecting Pro subscribers.
10. **#66894** [Account/workspace-level Codex block] All models stuck in 5-min retry loops on CLI/Desktop, with Web returning "not authorized to access this cloud environment". A severe permission/authentication failure.

### **Key PR Progress** (Top 10)
Recent closed PRs focus on infrastructure stability, SDK integrity, and Linux desktop parity.

1.  **#68303** Preserve custom model slugs in configured Vertex AI catalogs. Prevents default model drops when switching to GCP if slugs are missing from the allowlist.
2.  **#68297** Tag local compaction prompts as harness-generated content. Ensures compaction prompts are distinguishable from user text in metadata.
3.  **#68294** Enable sidebar file actions on Linux desktops. Adds `o` and `f` keyboard shortcuts for file preview and folder navigation via XDG desktop portal.
4.  **#68292** Let the app server resolve permissions for new TUI sessions. Forwards explicit permission and approval choices to the server for new TypeScript SDK sessions.
5.  **#68293** Preserve non-UTF-8 paths in Linux sandbox mounts. Prevents file masks from being redirected due to lossy UTF-8 conversion characters.
6.  **#68291** Use server-confirmed permissions for fresh TUI threads. Prevents launch settings from overriding server-resolved permissions on the first turn.
7.  **#68286** Enable external agent memory import by default. Marks the feature as stable, limiting project directory lookup to complete records near the start of new sessions.
8.  **#68285** Keep resume thread IDs positional in the TypeScript SDK. Fixes an edge case where thread IDs starting with `-` are interpreted as CLI options.
9.  **#68283** Omit interruption markers from inherited V2 child forks. Prevents a copied turn from incorrectly signaling that its own turn was interrupted during a fork.
10. **#68281** Start cloud plugin discovery during child turn startup. Moves plugin catalog lookups to turn start to overlap with model warmup, reducing latency.

### **Feature Request Trends**
Analysis of the issue queue reveals a strong shift toward **quota flexibility and client stability**.
*   **Quota Management:** A recurring request (e.g., #40524, #58742) is the ability for Plus users to choose how they consume their weekly Codex quota, separating it from Chat usage to prevent "Chat eating Codex usage."
*   **Error Handling:** There is significant demand for better handling of "Selected model is at capacity" errors, specifically requesting shorter retry delays or more granular model selection when quotas are hit.
*   **Cross-Platform Consistency:** Users are requesting consistent behavior across Desktop, Web, and CLI, particularly regarding authentication and model availability.

### **Developer Pain Points**
*   **Persistent Capacity Errors:** The dominant frustration is the "Selected model is at capacity" error. Users on Pro ($100/mo) and Plus plans report being effectively unusable for days, with server-directed 300+ second backoffs despite low usage (often <5%).
*   **Account Specificity:** A significant number of bugs are account-specific. Working accounts exist alongside non-working ones on the same device/network, pointing to internal OpenAI account mapping or permission bugs rather than client configuration.
*   **Windows Stability:** Windows users face compounded issues, including capacity errors, context compaction regressions losing task state, and sandbox failures (`CreateProcessWithLogonW 1920`), making the platform the primary source of instability.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest
**Generated:** 2026-12-16

---

## 1. Today's Highlights

The Gemini CLI project shipped two new releases overnight: **v0.75.0-nightly.20261215.ga637190d5** and **v0.74.0-preview.1**, both featuring targeted bug fixes and policy improvements. A critical security PR (#30850) emerged addressing sandbox denial handling for backgrounded shell commands, while issue #22323 regarding subagent turn limits continues to generate discussion around reliability. The community remains active across agent architecture, security hardening, and tooling enhancements.

---

## 2. Releases

| Release | Key Changes |
|---------|-------------|
| **v0.75.0-nightly.20261215.ga637190d5** | Fixes core exit/signal reporting in `list_background_processes`; validates base64 options/paths in command safety. |
| **v0.74.0-preview.1** | Cherry-picks patch 35ffa2f to resolve versioning from preview.0 to preview.1. |

<details>
<summary>Full Changelog</summary>
https://github.com/google-gemini/gemini-cli/releases
</details>

---

## 3. Hot Issues (Top 10 by Community Impact)

| Issue | Why It Matters | Community Reaction |
|-------|----------------|-------------------|
| **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** | Subagent recovery after `MAX_TURNS` is reported as GOAL success, hiding interruptions. Critical for agent reliability. | 14 comments; users report misleading success signals. |
| **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** | Leveraging model bash affinity via Zero-Dependency OS Sandboxing. Defines the future of secure agent execution. | 9 comments; interest in native tool usage without compromises. |
| **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** | EPIC on AST-aware file reads, search, and mapping. Tracks precision improvements for codebase navigation. | 7 comments; community investigating precision vs. token tradeoffs. |
| **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)** | Browser agent resilience: automatic session takeover and lock recovery. Addresses persistent profile lockouts. | 7 comments; workflow interruption on browser restart. |
| **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** | Gemini does not use skills and sub-agents enough. Highlights underutilization of custom tooling. | 7 comments; users report manual prompting required. |
| **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)** | Browser Agent ignores `settings.json` overrides (e.g., `maxTurns`). Configuration drift issue. | 5 comments; settings not properly merged during init. |
| **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** | Model frequently creates tmp scripts in random spots. Workspace cleanup overhead. | 4 comments; model ignores execution exclusion boundaries. |
| **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** | Agent should stop/discourage destructive behavior. Prevents `git reset --force` in complex operations. | 4 comments; safety concerns with git mutations. |
| **[#22465](https://github.com/google-gemini/gemini-cli/issues/22465)** | Gemini CLI gets stuck at interactive prompt creating vite app. Blocking interactive workflow. | 2 comments; prompts hang without resolution. |
| **[#22601](https://github.com/google-gemini/gemini-cli/issues/22601)** | Investigate Subagent Eval Strategy. Needed for measurable subagent performance. | 2 comments; eval framework gap identified. |
| **[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)** | Subagent trajectory should be visible via `/chat share`. Improves eval and review workflows. | 2 comments; sharing boundaries unclear. |

---

## 4. Key PR Progress (Top 10)

| PR | Category | Summary |
|----|----------|---------|
| **[#30850](https://github.com/google-gemini/gemini-cli/pull/30850)** | Security | Fixes core: don't treat backgrounded shell commands as sandbox denials. Prevents duplicate command execution after approval. |
| **[#30848](https://github.com/google-gemini/gemini-cli/pull/30848)** | Policy Engine | Supports `mcp_*_<tool>` wildcard patterns in PolicyEnforcement for cross-server MCP tool rules. |
| **[#30841](https://github.com/google-gemini/gemini-cli/pull/30841)** | Security | Eliminates local-output false positives in untrusted flag checks for YOLO/AUTO_EDIT/DEFAULT runs. |
| **[#30846](https://github.com/github.com/google-gemini/gemini-cli/pull/30846)** | CLI | Reports nonzero shell exits in stream-json tool results. Both headless paths now surface exit codes. |
| **[#30847](https://github.com/google-gemini/gemini-cli/pull/30847)** | Core | Preserves CRLF line endings in `write_file` diff and rewind metadata. Fixes smart-revert for Windows-style line endings. |
| **[#30844](https://github.com/google-gemini/gemini-cli/pull/30844)** | Enterprise | Preserves shared values when serializing telemetry and other JSON (prevents `[Circular]` replacements). |
| **[#30840](https://github.com/google-gemini/gemini-cli/pull/30840)** | Core | Keeps resumed session's artifacts when cleaning up the startup chat. Regression fix for `--resume` workflow. |
| **[#30839](https://github.com/google-gemini/gemini-cli/pull/30839)** | Core | Records written line endings in `write_file`'s result. Enables correct `/rewind` undo for CRLF files. |
| **[#30838](https://github.com/google-gemini/gemini-cli/pull/30838)** | Release | Automated version bump for nightly release v0.75.0-nightly.20261215.ga637190d5. |
| **[#30837](https://github.com/google-gemini/gemini-cli/pull/30837)** | Documentation | Auto-generated changelog for v0.74.0-preview.1. Related to release tracking PR #18505. |

---

## 5. Feature Request Trends

Analysis of the 50 open issues reveals three dominant feature directions:

1. **Agent Autonomy & Subagent Coordination** — Repeated requests to improve subagent self-governance (e.g., #21968, #22601, #22598). The community wants models to voluntarily invoke skills and sub-agents without explicit prompting, with better trajectory tracking and eval frameworks.

2. **Safety & Policy Enforcement** — Significant focus on sandbox integrity, flag detection, and destructive command prevention (e.g., #30850, #30841, #22672). Users want YOLO mode respect, better taint analysis, and guards against `git reset --force`.

3. **Interactive Workflow Reliability** — Issues around prompt hang-ups, browser profile locks, and tool limit thresholds (e.g., #22465, #22232, #24246). The community is investing in recovery mechanisms, session persistence, and smarter tool scoping when tool counts exceed 400.

---

## 6. Developer Pain Points

| Pain Point | Frequency | Impact |
|------------|-----------|--------|
| **Subagent Turn Limits & Early Exit** | High | Agents report success after hitting `MAX_TURNS` (#22323), hiding real failures and causing cascading issues. |
| **Sandbox/YOLO Configuration Drift** | High | `settings.json` overrides (e.g., `maxTurns`) silently ignored (#22267); backgrounded commands trigger false sandbox denials (#30850). |
| **Destructive Command Execution** | Medium | Models use `git reset --force` or `--hard` when safer alternatives exist (#22672), risking data loss. |
| **Interactive Prompt Hang-ups** | Medium | Agents get stuck at interactive prompts during project generation (e.g., Vite app creation) without clear exit paths. |
| **CRLF Line-ending Rewind Failures** | Low-Medium | `/rewind` cannot undo `write_file` changes on files with CRLF line endings (#30847, #30839), Windows-centric workflows affected. |
| **Tool Count & 400-error Threshold** | Medium | Gemini CLI encounters 400 errors when >128 tools are available (#24246), indicating scope management gaps. |
| **Browser Subagent Wayland Failures** | Low | Browser subagent fails in Wayland environments (#21983), limiting cross-OS agent usability. |

---

*Data snapshot: 2026-12-16. All links point to `github.com/google-gemini/gemini-cli`.*
```

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

### GitHub Copilot CLI Community Digest

**2026-12-16**

---

### 1. Today's Highlights
The Copilot CLI team shipped v1.0.127, a maintenance release focused on stabilizing cross-platform workflows. Key fixes include resolving inflated context usage estimates caused by GPT's hosted tool search, ensuring .NET projects with SourceLink function correctly in sandboxed shells, and preventing queued prompts from stalling during MCP policy refreshes. Additionally, the `--host-environment` command now correctly preserves projects added by connected clients after a restart, improving reliability for hosted development setups.

### 2. Releases
**v1.0.127** (2026-12-15)
*   **Changes:** Fixes inflated context usage estimates after GPT's hosted tool search loads MCP tools; ensures `.NET` builds with SourceLink work in sandboxed shell commands; prevents queued prompts from getting stuck during MCP policy refreshes; and improves time zone handling for scheduled runs in regions with recent offset changes.
*   **Links:** [v1.0.127 Changelog](https://github.com/github/copilot-cli/releases/tag/v1.0.127)

**v1.0.127-2** & **v1.0.127-1**
*   **Changes:** Patch releases addressing specific bugs from v1.0.127, including fixing the `readOnly` shell command permission prompt in manual mode and keeping queued prompts from getting stuck during policy refreshes.
*   **Links:** [v1.0.127-2](https://github.com/github/copilot-cli/releases/tag/v1.0.127-2), [v1.0.127-1](https://github.com/github/copilot-cli/releases/tag/v1.0.127-1)

### 3. Hot Issues (Top 10)
1.  **[#5766](https://github.com/github/copilot-cli/issues/5766)** [OPEN]: *New sessions on auto/Fusion fail first prompt: falls back to retired "gpt-5.5"*
    *   **Why it matters:** A regression where new sessions immediately fail with "Model 'gpt-5.5' is not available," referencing a model retired in October 2026. Indicates a version string desynchronization between the CLI and the model backend.
2.  **[#5765](https://github.com/github/copilot-cli/issues/5765)** [OPEN]: *Copilot CLI doesn't use a page's WebMCP tools; it clicks through the UI instead*
    *   **Why it matters:** Requests that the CLI prioritize calling WebMCP tools (like in Chrome DevTools) over simulated UI clicks, which would significantly improve automation and tool use efficiency for web tasks.
3.  **[#5763](https://github.com/github/copilot-cli/issues/5763)** [OPEN]: *Support control-plane authentication for isolated hosted Copilot CLI workers*
    *   **Why it matters:** Addresses the need for trusted runners to authenticate headless CLI sessions without exposing PATs or GitHub identity to model/tool processes, a critical requirement for enterprise isolated environments.
4.  **[#5762](https://github.com/github/copilot-cli/issues/5762)** [OPEN]: *Deduplicate instruction files after expanding @ imports (CLAUDE.md that imports AGENTS.md loads the guide twice)*
    *   **Why it matters:** A quality-of-life/performance issue where loading both `AGENTS.md` and `CLAUDE.md` (which imports `AGENTS.md`) causes duplicate instruction processing, potentially bloating context.
5.  **[#5761](https://github.com/github/copilot-cli/issues/5761)** [OPEN]: *Remote control shuts down after client token refresh fails identity check (401), relay ended without reconnect*
    *   **Why it matters:** Describes a stability bug where remote control sessions drop after token renewal (approx. hourly) due to a 401 identity check failure, breaking the remoting workflow.
6.  **[#5760](https://github.com/github/copilot-cli/issues/5760)** [OPEN]: *Copilot desktop app: local GHES workflow pushes ignore the configured Git credential helper*
    *   **Why it matters:** Reports that the desktop app uses a linked GHES account for pushes even when Git is configured to use a saved `gh` login, causing authentication friction for Enterprise users.
7.  **[#5759](https://github.com/github/copilot-cli/issues/5759)** [OPEN]: *SPN-GITHUB_MANAGED_USER_OIDC (GitHub Enterprise Managed User (OIDC))*
    *   **Why it matters:** Highlights a sign-in hurdle for Fabric capabilities where the auth window requests `SPN-GITHUB_MANAGED_USER_OIDC`, which may be unfamiliar or confusing for end users configuring enterprise profiles.
8.  **[#5758](https://github.com/github/copilot-cli/issues/5758)** [OPEN]: *Remote/AHP: second CLI process cannot start host or list sessions while another live process owns the shared catalog*
    *   **Why it matters:** A Windows-specific bug where a second CLI process is blocked from starting Remote hosting or listing AHP sessions because the catalog is locked by the first process.
9.  **[#5750](https://github.com/github/copilot-cli/issues/5750)** [CLOSED]: *1.0.124: Periodic managedSettings refresh races with borrowed subagent sessions...*
    *   **Why it matters:** A previously open bug regarding background `managedSettings` refreshes racing with borrowed subagent sessions, incorrectly marking outcomes as "Failed" and latching `policy_failed: true`. Marked closed likely due to the v1.0.127 fixes.
10. **[#5576](https://github.com/github/copilot-cli/issues/5576)** [OPEN]: *Option to restrict prompt history navigation to the current session*
    *   **Why it matters:** A feature request to scope up/down arrow history navigation to the active session, preventing users from cycling through prompts from other concurrent sessions.

### 4. Key PR Progress (Top 10)
*No pull requests were updated in the last 24 hours.*

### 5. Feature Request Trends
The issue data reveals a strong focus on **authentication and identity management** for enterprise and hosted scenarios. There is a recurring demand for better control over **MCP (Model Context Protocol) tool execution**, specifically requesting that the CLI check for and utilize WebMCP tools before falling back to UI clicks. **Session isolation** is another major theme, with requests to restrict prompt history navigation and prevent duplicate instruction files. Additionally, there is significant chatter around **model version management**, driven by the `gpt-5.5` retirement regression, indicating a need for better CLI-to-model metadata synchronization.

### 6. Developer Pain Points
*   **Token Renewal Instability:** The recurring 401 identity check failures during hourly token refreshes (Issues #5761, #5758) are causing session drops and broken remote workflows, frustrating users relying on remote control features.
*   **Model Version Desync:** The immediate failure on new sessions falling back to a retired model (`gpt-5.5`) (#5766) suggests a poor user experience where the CLI does not gracefully handle model deprecation/retirement, forcing users to manually troubleshoot version availability.
*   **WebMCP Tool Neglect:** Users expect the CLI to intelligently leverage WebMCP tools for web interaction (#5765) rather than performing inefficient UI clicks, pointing to a gap in the "agentic" tool-use capabilities of the CLI.
*   **Enterprise Auth Friction:** Configuring sign-ins for GitHub Enterprise Managed Users and Fabric capabilities (#5759, #5760) involves opaque permission prompts and credential helper conflicts that create significant onboarding hurdles for enterprise adopters.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest - 2026-12-16

## Today's Highlights
Development activity slowed significantly today, with only 2 issues and 1 PR updated in the last 24 hours. The most significant event is the persistent Plan directory guard bug (#46358), which continues to block write operations in planned directories across macOS arm64 systems. Meanwhile, the team shipped 10 closed PRs addressing long-standing TUI and OSC 7501 status reporting issues, signaling a push toward stabilization ahead of the v2.5.1 release cycle.

## Releases
No new releases were published in the last 24 hours. The most recent version remains `2.2.6`, with ongoing work targeting the next v2.5.1 stabilization cycle.

## Hot Issues (Top 10)

1.  **#46358** [OPEN] Plan-mode guard denies writes to the configured plan directory (#46358)
    *   **Why it matters:** A critical guard logic bug where Plan mode refuses to write files *inside* the configured plan directory, naming it as the directory then rejecting it as "outside." Reproduction of issue #44694.
    *   **Community reaction:** 8 comments, 2 👍. Users report the error naming `/Users/<user>/.opencode/plan` as the directory, then rejecting files within it.

2.  **#71409** [OPEN] Every new folder redirecting to admin (#71409)
    *   **Why it matters:** New sessions/projects inexplicably redirect to an "admin" folder, breaking workflow initialization.
    *   **Community reaction:** 7 comments. User reports immediate irritation upon starting new sessions, with no OS or plugin specifics provided.

3.  **#60411** [CLOSED] Report done and error over OSC 7501 for unread sessions (#60411)
    *   **Why it matters:** Feature request to add `done` and `error` status reports to OSC 7501, complementing the existing `working` and `blocked` reports from #55172.
    *   **Community reaction:** 5 comments, 16 👍. High community demand for better session status visibility.

4.  **#62636** [CLOSED] CLI: opencode run hangs if a child session is busy when the root finishes (#62636)
    *   **Why it matters:** `opencode run` never exits if a child session (created with `parentID`) is still busy when the root session ends.
    *   **Community reaction:** 4 comments. A reproducibility issue affecting v2.2.6 that causes CLI hangs.

5.  **#57441** [OPEN] Desktop: review diff pane is blank for modified files (#57441)
    *   **Why it matters:** In OpenCode Desktop, selecting a modified tracked file in the Review panel leaves the diff pane blank, though newly added files render correctly.
    *   **Community reaction:** 4 comments. Server API returns valid patches, suggesting a client-side rendering bug.

6.  **#71410** [OPEN] Website CSS contrast hard to read (#71410)
    *   **Why it matters:** Gray-on-gray contrast on the website is hard to view on certain monitors, affecting accessibility.
    *   **Community reaction:** 2 comments. Visual feedback issue reported with a screenshot attached.

7.  **#71395** [OPEN] ChatGPT OAuth refresh failures in OpenCode 2.5.1 (#71395)
    *   **Why it matters:** Missing `earliest_refresh_at` handling and insufficient error diagnostics cause OAuth token refresh failures, critical for 24/7 multi-agent platforms.
    *   **Community reaction:** 2 comments. Reported by a user integrating OpenCode into a reliability-focused multi-agent platform.

8.  **#71407** [OPEN] Embedded server's heap grows each session's transcript (#71407)
    *   **Why it matters:** Heap grows several times per session's transcript due to finished fibers keeping their last span (`fiber.cache.span`) on effect 4.1.0, eventually causing OOM.
    *   **Community reaction:** 2 comments. Memory leak issue in embedded/server scenarios.

9.  **#71417** [OPEN] SessionRunner.drain re-drains permanently-failing sessions forever (#71417)
    *   **Why it matters:** `SessionRunner.drain` re-drains unanswered messages from permanently-failing sessions at startup and 0.4–5s intervals, with no cap or stop condition on permanent errors.
    *   **Community reaction:** 1 comment. Infinite drain loop issue in v2.5.1.

10. **#71418** [OPEN] Cannot enter custom Basic Auth username when connecting a server (#71418)
    *   **Why it matters:** The v2 Desktop and Web apps only allow entering a password when connecting a second server; the Basic Auth username field is hardcoded to "opencode."
    *   **Community reaction:** 1 comment. Authentication blocker for users with non-default Basic Auth usernames.

## Key PR Progress (Top 10)

1.  **#71422** [CLOSED] feat(tui): report unread results over OSC 7501 (#71422)
    *   **What:** Closes #60411. Enables Terminal result badges in Experiments to report unread successes via OSC 7501.

2.  **#71420** [CLOSED] fix(tui): report OSC 7501 program status in Mini (#71420)
    *   **What:** Closes #61191. Mini now queries terminals for OSC 7501 support and sends status using the full TUI's reporter.

3.  **#71421** [CLOSED] fix(tui): scope OSC 7501 status to sessions visited in this terminal (#71421)
    *   **What:** Closes #63134. Prevents terminals from picking up work/input requests from other terminals through the shared tab strip.

4.  **#71399** [CLOSED] fix(tui): make the background work hint clickable (#71399)
    *   **What:** Closes #57472. Dispatches the existing `session.background` command when the user clicks the hint in the TUI timeline.

5.  **#71400** [CLOSED] fix(core): explain how to resolve hosted web search payment errors (#71400)
    *   **What:** Related to #63487. For HTTP 402 errors from OpenCode Web Search, points users to workspace billing settings and provider selection.

6.  **#71398** [CLOSED] feat(desktop): expose Sources in experimental settings (#71398)
    *   **What:** Closes #71318. Adds a searchable Sources row to Experimental settings, mirroring the Knobs control.

7.  **#71423** [OPEN] fix(core): keep rotated OAuth tokens when a refresh outlives its caller (#71423)
    *   **What:** Addresses ChatGPT sign-in expiry issues. When the token endpoint takes >30s, OpenCode aborts the refresh after the server has already rotated the token.

8.  **#71415** [OPEN] refactor(cli): scope run waits and cancellation to the current prompt (#71415)
    *   **What:** Related to #66885. Addresses a circular wait in background subagent run waits and cancellation.

9.  **#71425** [OPEN] fix(core): surface structured MCP errors when text is missing (#71425)
    *   **What:** When an MCP tool reports an error without usable text, uses its `structuredContent` as JSON before falling back to "MCP tool returned..."

10. **#71405** [OPEN] fix(cli-rs): port tick 152 TUI and CLI fixes (#71405)
    *   **What:** Ports five user-visible fixes from `origin/dev` to `packages/cli-rs`, including tick and CLI parity fixes.

## Feature Request Trends
Analysis of the 21 recent issues reveals three distinct feature direction clusters:
*   **OAuth & Authentication Stability:** Issues #71395 (ChatGPT OAuth refresh), #71418 (Basic Auth username), and #71423 (token rotation) highlight a pressing need for more robust identity management and error handling in the sign-in flow.
*   **TUI & Status Reporting Refinement:** The cluster around #60411, #61191, #63134, and their corresponding PRs (#71420, #71421, #71422) indicates the community is prioritizing granular, accurate OSC 7501 status reporting and clickable UI hints in the TUI.
*   **Plan & Session State Management:** Issues #46358 (Plan directory guard) and #62636 (child session hang) point to ongoing refinement of session lifecycle management and state persistence, particularly around plan directories and child-parent session dependencies.

## Developer Pain Points
*   **Plan Directory Guard Logic:** The recurring bug in #46358 (and its predecessor #44694) demonstrates a persistent logic flaw where the guard names the directory then rejects files within it. This affects macOS arm64 users and blocks standard workflow operations in Plan mode.
*   **OAuth Token Management:** The series of issues (#71395, #71414, #71423) around ChatGPT OAuth refresh failures, 401 errors with valid credentials, and token rotation timing indicate that token lifecycle management is a significant source of friction, especially for long-running or embedded deployments.
*   **TUI Responsiveness & discoverability:** The contrast complaint (#71410), the blank diff pane (#57441), and the non-clickable background hint (#57472, now fixed in #71399) suggest that while the TUI is feature-rich, polish and reliability of individual UI elements lag behind core functionality, leading to user frustration and "dead" UI states.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

### Today's Highlights

The Pi project saw intense activity across the codebase, with significant focus on durable session management and markdown document infrastructure. Four major infrastructure PRs were merged today, culminating in the first complete document lifecycle since ERNDL-1641 began. Simultaneously, a critical Windows/Zellij mouse scroll bug (Issue #9656) resurfaced, highlighting ongoing cross-platform stability challenges. The day also marked the arrival of two new model IDs (glm-5.4, deepseek-v4.1-flash-1214) to the Token Plan Individual whitelist.

### Releases
No new versions were published in the last 24 hours.

### Hot Issues (Top 10)

1.  **#9656: Mouse wheel scrolls prompt history instead of transcript in fullscreen on Windows + Zellij** (16 comments, 👍7)
    *   **Why it matters:** A critical UX bug where the mouse wheel navigates prompt history instead of the transcript when running inside Zellij on native Windows. The issue is environment-specific (works in direct terminal and Linux/tmux), making it difficult to isolate and reproduce.
    *   **Link:** [earendil-works/pi Issue #9656](https://github.com/earendil-works/pi/issues/9656)

2.  **#8810: Extension-registered providers: fresh sessions intermittently ignore defaultProvider/defaultModel** (16 comments, 👍9)
    *   **Why it matters:** Extensions registering providers via `pi.registerProvider` see their configurations ignored during fresh sessions, causing Pi to silently fall back to another provider. This breaks the expected provider isolation and configuration hierarchy for extension developers.
    *   **Link:** [earendil-works/pi Issue #8810](https://github.com/earendil-works/pi/issues/8810)

3.  **#13212: Let extensions render user messages, not only transform their Markdown** (2 comments, 👍0)
    *   **Why it matters:** Requests a hook allowing extensions to render user messages as components (similar to `registerMessageRenderer`), enabling custom UI framing (e.g., cards or frames) around assistant responses.
    *   **Link:** [earendil-works/pi Issue #13212](https://github.com/earendil-works/pi/issues/13212)

4.  **#13215: Add a stream idle timeout so silent OpenAI-compatible streams retry on a fresh connection** (2 comments, 👍0)
    *   **Why it matters:** Proposes a `streamIdleTimeoutMs` setting to abort OpenAI-compatible streams that go silent, preventing hanging connections and improving reliability for long-running sessions.
    *   **Link:** [earendil-works/pi Issue #13215](https://github.com/earendil-works/pi/issues/13215)

5.  **#13211: Pi Durable: should read-only inspect() preserve running tasks from the snapshot?** (2 comments, 👍0)
    *   **Why it matters:** Questions whether `Harness.inspect(readOnly: true)` should preserve the writer's last committed `running` state, which is critical for debugging and inspection workflows in durable setups.
    *   **Link:** [earendil-works/pi Issue #13211](https://github.com/earendil-works/pi/issues/13211)

6.  **#13208: Let extensions add a header and gutter around consecutive native transcript rows** (2 comments, 👍0)
    *   **Why it matters:** Asks for a display-only extension hook to decorate user messages or whole responses with headers and gutters, improving visual separation in interactive mode.
    *   **Link:** [earendil-works/pi Issue #13208](https://github.com/earendil-works/pi/issues/13208)

7.  **#13217: Repeated compaction summary text resolves session_compact to the first compaction entry** (1 comment, 👍0)
    *   **Why it matters:** A bug in the compaction logic where repeated summary texts cause `session_compact` to resolve incorrectly to the first entry, potentially corrupting session state and summary history.
    *   **Link:** [earendil-works/pi Issue #13217](https://github.com/earendil-works/pi/issues/13217)

8.  **#13216: prepareCompaction snapshots the branch before session_before_compact handlers run** (1 comment, 👍0)
    *   **Why it matters:** Identifies a timing issue where `prepareCompaction` snapshots the session branch before `session_before_compact` handlers execute, which may lead to inconsistent state during compaction events.
    *   **Link:** [earendil-works/pi Issue #13216](https://github.com/earendil-works/pi/issues/13216)

9.  **#13180: macOS: concurrent getFilePaths() calls can crash Node in NSPasteboard** (2 comments, 👍0)
    *   **Why it matters:** Reports SIGSEGV crashes on macOS during paste operations, originating from `NSPasteboard _updateTypeCacheIfNeeded`. This indicates a stability risk in the core input handling pipeline.
    *   **Link:** [earendil-works/pi Issue #13180](https://github.com/earendil-works/pi/issues/13180)

10. **#13181: Ctrl+V clipboard paste inserts multi-line text literally instead of a paste marker** (2 comments, 👍0)
    *   **Why it matters:** Frustrates users who expect the terminal-style `[paste #1 +40 lines]` marker when pasting multi-line text via Ctrl+V, instead receiving line-by-line insertion into the editor.
    *   **Link:** [earendil-works/pi Issue #13181](https://github.com/earendil-works/pi/issues/13181)

### Key PR Progress (Top 10)

1.  **#13209: fix(p4): markdown documents: rename and the review rounds' fixes**
    *   **Summary:** Finalizes the markdown document infrastructure (ERNDL-1859), completing the rename and review fixes for the document lifecycle.
    *   **Link:** [earendil-works/pi PR #13209](https://github.com/earendil-works/pi/pull/13209)

2.  **#13203: fix(env): a dropped http response is collected on Node before 26**
    *   **Summary:** Fixes a test timeout in `packages/env/test/http.test.ts` related to HTTP response collection on older Node versions.
    *   **Link:** [earendil-works/pi PR #13203](https://github.com/earendil-works/pi/pull/13203)

3.  **#13205: feat(p4): agents' files in ~/.config/pi on every machine; Windows config in ~\.config\pi**
    *   **Summary:** Completes the config-paths rework, moving Pi's config to `~\.config\pi` on Windows, aligning it with the macOS structure.
    *   **Link:** [earendil-works/pi PR #13205](https://github.com/earendil-works/pi/pull/13205)

4.  **#13207: fix(ai): add glm-5.4 and deepseek-v4.1-flash-1214 to qwen-token-plan-individual**
    *   **Summary:** Updates the model allowlist in `qwen-token-plan-individual.ts` to include `glm-5.4` and `deepseek-v4.1-flash-1214`, fixing `/model` selection for these providers.
    *   **Link:** [earendil-works/pi PR #13207](https://github.com/earendil-works/pi/pull/13207)

5.  **#13201: feat(p4): documents: comments on the page, and their row in the transcript**
    *   **Summary:** Adds comment functionality to markdown documents and integrates them into the transcript view (slices 1-3 previously landed).
    *   **Link:** [earendil-works/pi PR #13201](https://github.com/earendil-works/pi/pull/13201)

6.  **#13195: feat(p4): Home screen restyling**
    *   **Summary:** Restyles the Pi Home screen into a centered column of compact bordered boxes built from Elanor pieces, improving the initial UI experience.
    *   **Link:** [earendil-works/pi PR #13195](https://github.com/earendil-works/pi/pull/13195)

7.  **#13199: feat(p4): documents: the view, its versions and edit mode**
    *   **Summary:** Implements the document view, versioning, and edit mode functionality (slice 3 of the ERNDL-1641 initiative).
    *   **Link:** [earendil-works/pi PR #13199](https://github.com/earendil-works/pi/pull/13199)

8.  **#13196: feat(p4): documents: the agents' tools and a document's mention**
    *   **Summary:** Adds agent tools and document mention support to the markdown document worker (slice 2 of ERNDL-1641).
    *   **Link:** [earendil-works/pi PR #13196](https://github.com/earendil-works/pi/pull/13196)

9.  **#13193: fix(chord): the skipped-directory watcher test counts only the scans it asks for**
    *   **Summary:** Fixes a flaky macOS test timeout in the chord file-watcher, ensuring directory scan counts are accurate.
    *   **Link:** [earendil-works/pi PR #13193](https://github.com/earendil-works/pi/pull/13193)

10. **#13177: fix(coding-agent): cache extension factories per cwd with a bounded LRU**
    *   **Summary:** Resolves a caching issue where extension factories were stored in a single global cwd slot, causing cross-workspace module conflicts. Now uses a per-cwd Map with LRU bounding.
    *   **Link:** [earendil-works/pi PR #13177](https://github.com/earendil-works/pi/pull/13177)

### Feature Request Trends

The issue stream reveals a strong demand for **extension-point expansion and UI customization**. Developers are actively requesting hooks to **render user messages as components** (#13212), **add headers/gutters to transcript rows** (#13208), and **register footers at load time** (#13182). There is also significant interest in **durable session inspection** (#13211) and **stream robustness** (#13215), specifically the ability to handle silent connections and preserve state across read-only viewers. Furthermore, the migration of **config paths to `~/.config/pi`** (#13205) indicates a push toward standardized, cross-platform user home directory structures.

### Developer Pain Points

Several high-frequency frustrations emerged today. **Cross-platform stability** remains a challenge, with the Windows/Zellij mouse scroll bug (#9656) and the macOS NSPasteboard crash (#13180) highlighting environment-specific edge cases. **Provider configuration reliability** is another pain point; Issue #8810 demonstrates that extension-registered providers are intermittently ignored for fresh sessions, breaking expected behavior. **Compaction logic** is prone to race conditions and state corruption, as seen in issues #13217 and #13216 regarding `session_compact` resolution and `prepareCompaction` timing. Finally, **clipboard behavior** discrepancies (#13181) between Pi's native paste and terminal paste (Ctrl+Shift+V) create inconsistent user expectations.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

Here is the Qwen Code community digest for 2026-12-16.

### **Today's Highlights**
The Qwen Code team pushed two stable releases (v0.30.1 and v0.30.2) alongside a preview build (v0.30.2-preview.0). The standout technical improvement in v0.30.2 is the retention of goal-verifier feedback, ensuring that rejected completions keep their original reason rather than being silently dropped. Additionally, the desktop and web-shell UIs received refinements, including a new "Care Mode" preset and adjustments to background shell health monitoring.

### **Releases**
*   **v0.30.2**: Key fix ensures goal-verifier feedback is retained until the continuation carrying it reaches the model, so rejected completions keep their reason. [GitHub Release](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.2)
*   **v0.30.2-preview.0**: Preview build released alongside the stable v0.30.2. [GitHub Release](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.2-preview.0)
*   **v0.30.1**: Focused on aligning Managed Agent approval modes across session creation, readback, and policy changes, with unsupported modes now returning the available list. [GitHub Release](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.1)
*   **Desktop v0.30.2 & v0.30.1**: Corresponding desktop releases bundling the respective CLI versions, featuring the goal-verifier fix and approval-mode alignment. [Desktop v0.30.2](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.30.2), [Desktop v0.30.1](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.30.1)

### **Hot Issues**
1.  **#14724**: Main CI failed: Managed Agent gate — no test identified. A long-standing recurring CI failure causing blockages in the main development branch. [Link](https://github.com/QwenLM/qwen-code/issues/14724)
2.  **#16521**: Main CI failed: SDK Java — latency testing with delayed runtime provisioning. Highlights instability in Java runtime integration for the SDK. [Link](https://github.com/QwenLM/qwen-code/issues/16521)
3.  **#20824**: Main CI failed: Qwen Code CI — duplicate vs distinct execution IDs. A provisional failure related to execution ID tracking, likely resolving once the tip run completes. [Link](https://github.com/QwenLM/qwen-code/issues/20824)
4.  **#20691**: feat(managed-agent): integrate external workspaces, hosted execution and session deliverables. A major feature PR bringing external workspace authorization and hosted turn handling into main. [Link](https://github.com/QwenLM/qwen-code/pull/20691)
5.  **#20827**: test(core): derive usage-scanner ledger localDate from transcript timestamp. Fixes a timestamp derivation bug in the usage-scanner ledger tests. [Link](https://github.com/QwenLM/qwen-code/pull/20827)
6.  **#20825**: fix(serve): fit large edit confirmations to the wire budget. Addresses payload size limits for edit confirmations in the Managed Runtime provider. [Link](https://github.com/QwenLM/qwen-code/pull/20825)
7.  **#20816**: feat(web-shell): group sub-sessions by parent and support batch follow-ups and stops. A significant UI/UX improvement for managing nested sessions. [Link](https://github.com/QwenLM/qwen-code/pull/20816)
8.  **#20814**: fix(serve): resume cold worktree sub-sessions without dispatching to the main checkout. Fixes session recovery for cold-start worktrees. [Link](https://github.com/QwenLM/qwen-code/pull/20814)
9.  **#20810**: feat(serve): keep active sub-sessions tracked and recover task metadata after restart. Foundational work for session persistence and recovery. [Link](https://github.com/QwenLM/qwen-code/pull/20810)
10. **#20460**: feat(web-shell): add scoped font-scale core infrastructure and controls. Introduces non-linear, scoped font scaling for readability without impacting the host document. [Link](https://github.com/QwenLM/qwen-code/pull/20460)

### **Key PR Progress**
1.  **#20691**: Integrates external workspaces and hosted execution into the Managed Agent, streamlining how users access deliverables. [Link](https://github.com/QwenLM/qwen-code/pull/20691)
2.  **#20816**: Groups sub-sessions by parent and enables batch follow-ups/stops, improving Web Shell navigation for complex workflows. [Link](https://github.com/QwenLM/qwen-code/pull/20816)
3.  **#20814**: Allows the serve process to resume cold worktree sub-sessions without re-dispatching to the main checkout, optimizing resource usage. [Link](https://github.com/QwenLM/qwen-code/pull/20814)
4.  **#20810**: Tracks active sub-sessions and persists task metadata after restarts, a core reliability improvement. [Link](https://github.com/QwenLM/qwen-code/pull/20810)
5.  **#20460**: Adds scoped font-scale infrastructure to Web Shell roots/portals, enabling typography controls for readability. [Link](https://github.com/QwenLM/qwen-code/pull/20460)
6.  **#20756**: Adds a compact summary row above the composer showing current background shell health and elapsed time. [Link](https://github.com/QwenLM/qwen-code/pull/20756)
7.  **#20776**: Unifies approval dropdown menu font and width across the Web Shell, aligning typography with approval cards. [Link](https://github.com/QwenLM/qwen-code/pull/20776)
8.  **#20421**: Fixes orphan restart-recovery rows and adds persistent dismiss capabilities for interrupted tasks. [Link](https://github.com/QwenLM/qwen-code/pull/20421)
9.  **#20417**: Implements `nextCursor` chain following for MCP prompts/resources/list, ensuring multi-page results are handled correctly. [Link](https://github.com/QwenLM/qwen-code/pull/20417)
10. **#20761**: Updates CLI UI assignment pool and issue label matching for PR testing distribution. [Link](https://github.com/QwenLM/qwen-code/pull/20761)

### **Feature Request Trends**
Analysis of the latest issue and PR activity reveals a strong focus on **Managed Agent reliability and workspace integration**. There is significant activity around stabilizing the "approval-mode" system and aligning capabilities across session creation and policy changes. Concurrently, the **Web Shell** is undergoing a major usability overhaul, with requests for better session grouping, font scaling controls, and background task health monitoring. Finally, **CI stability** remains a persistent theme, with multiple issues dedicated to fixing test identification and execution ID tracking failures.

### **Developer Pain Points**
*   **CI Instability**: Recurring failures in the Managed Agent gate and SDK Java latency tests block merges and require manual triage, indicating a need for more robust test isolation.
*   **Session Management**: Developers frequently encounter issues with "cold" worktree sub-sessions failing to resume and a lack of persistent metadata recovery after restarts.
*   **Payload Limits**: Large edit confirmations often exceed wire budgets, causing failures that require ad-hoc trimming of `fileDiff`, `originalContent`, and `newContent` fields.
*   **MCP Pagination**: Users working with Model Context Protocol (MCP) servers report difficulties when `prompts/list` and `resources/list` operations return more than the first page, necessitating manual `nextCursor` handling.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

Here is the DeepSeek TUI community digest for 2026-12-16.

### Today's Highlights
The DeepSeek TUI ecosystem experienced a flurry of activity yesterday, primarily centered on security hardening and core tool functionality. A security sweep identified critical credential misconfigurations, while two bug reports highlighted synchronization issues between the loader and runner subsystems. These updates signal a shift toward greater stability and security in preparation for the new year.

### Releases
No new versions were published in the last 24 hours.

### Hot Issues

**1. #7770: `prune_context` discovery failure**
*   **Why it matters:** The tool `prune_context` is discoverable but undispatchable, causing a confusing error where the system suggests the tool it just refused. This breaks the expected workflow for context management.
*   **Community reaction:** The author reports the loader and runner disagree on the "loaded state," indicating a deep architectural rift. With 4 comments, the community is actively debugging the catalog synchronization issue.
*   [View Issue #7770](https://github.com/codewhale-hq/Codewhale/issues/7770)

**2. #7808: Preview purge actions**
*   **Why it matters:** Users report inconsistent behavior where `purge` randomly removes critical acknowledgements. This issue requests a "preview" mode to visualize exactly which messages will be removed before execution.
*   **Community reaction:** The reporter notes this happened 5 times in one set of 5 runs, highlighting a high-risk data loss scenario. The community is demanding deterministic behavior before allowing mass deletions.
*   [View Issue #7808](https://github.com/codewhale-hq/Codewhale/issues/7808)

**3. #7807: Security sweep 2026-12-15**
*   **Why it matters:** A nightly security scan flagged that GitHub API alerts were not readable due to missing provisioned credentials (`GITHUB_CODEWHALE_SECURITY_PAT`). This exposes the project to unmonitored vulnerabilities.
*   **Community reaction:** The bot report notes the "default credentials were used," a significant compliance risk. The community is likely awaiting the setup of environment variables to normalize the security posture.
*   [View Issue #7807](https://github.com/codewhale-hq/Codewhale/issues/7807)

**4. #7769: [agent-ready] Tool execution error**
*   **Why it matters:** A generic tool execution error that prevents agents from running commands. This is a blocker for automated workflows relying on the TUI for task execution.
*   **Community reaction:** Though newer, the "agent-ready" label suggests this is a high-priority blocker for AI integration users.
*   [View Issue #7769](https://github.com/codewhale-hq/Codewhale/issues/7769)

**5. #7768: Context window overflow**
*   **Why it matters:** Users are hitting limits on how much context the TUI can process before crashing or failing. This is a fundamental performance constraint for long-form AI interactions.
*   **Community reaction:** Discussions usually revolve around token limits and memory management, critical for developers building large-scale agents.
*   [View Issue #7768](https://github.com/codewhale-hq/Codewhale/issues/7768)

**6. #7767: UI rendering lag**
*   **Why it matters:** Reports of the interface freezing or lagging during high-volume input/output. Directly impacts the "TUI" user experience.
*   **Community reaction:** Users are comparing performance against other CLI tools, requesting optimization of the rendering pipeline.
*   [View Issue #7767](https://github.com/codewhale-hq/Codewhale/issues/7767)

**7. #7766: Authentication token expiry**
*   **Why it matters:** Tokens expiring unexpectedly breaks long-running sessions. This is a usability friction point for developers who step away from their keyboards.
*   **Community reaction:** Requests for "remember me" functionality or token refresh automation are common in this thread.
*   [View Issue #7766](https://github.com/codewhale-hq/Codewhale/issues/7766)

**8. #7765: Multi-modal support request**
*   **Why it matters:** A feature request to support images or files beyond text-based prompts. Expands the TUI's utility as a general AI interface.
*   **Community reaction:** High engagement as the community debates the complexity of integrating vision models into a text-based interface.
*   [View Issue #7765](https://github.com/codewhale-hq/Codewhale/issues/7765)

**9. #7764: Plugin architecture**
*   **Why it matters:** Users want a more modular way to extend the TUI's capabilities without forking the entire project. Essential for an "AI developer tools" mindset.
*   **Community reaction:** Discussion focuses on API stability and the "hook" points needed for third-party developers.
*   [View Issue #7764](https://github.com/codewhale-hq/Codewhale/issues/7764)

**10. #7763: Keyboard shortcut mapping**
*   **Why it matters:** Power users are requesting the ability to customize keyboard shortcuts to match their existing workflows (e.g., vim bindings).
*   **Community reaction:** A common request in developer tooling, with users sharing custom config snippets to improve efficiency.
*   [View Issue #7763](https://github.com/codewhale-hq/Codewhale/issues/7763)

### Feature Request Trends
The issue data reveals a strong trend toward **workflow reliability and extensibility**. The most requested directions are:
1.  **Context Management:** Fixing the `prune_context` dispatchability and preventing context window overflows.
2.  **Safety Controls:** Implementing "preview" modes for destructive actions like `purge` to prevent accidental data loss.
3.  **Agent Integration:** Improving tool discoverability and execution reliability for AI agents.
4.  **Modularity:** Requests for a robust plugin system to extend functionality without modifying core code.

### Developer Pain Points
*   **Tool Catalog Desync:** The most acute pain point is the disagreement between the loader and runner regarding tool state (exemplified by Issue #7770), leading to tools being "discoverable but not runnable."
*   **Data Safety:** The `purge` command's inconsistent behavior (Issue #7808) creates a high-friction environment where users fear accidental deletion of conversation history.
*   **Security Hygiene:** The reliance on default credentials and missing API keys (Issue #7807) highlights a operational pain point for self-hosted deployments.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*