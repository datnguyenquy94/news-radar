# AI CLI Tools Community Digest 2026-12-07

> Generated: 2026-12-07 07:39 UTC | Tools covered: 10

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

The AI CLI tools landscape in December 2026 is characterized by a maturation phase marked by intense focus on reliability, security hardening, and cross-platform interoperability. While foundational model capabilities have stabilized, community energy is shifting toward resolving regressions in safety filters, token management, and session persistence. There is a clear industry-wide pivot from feature velocity to stability, with significant effort dedicated to fixing "silent" bugs that disrupt headless and remote workflows. The ecosystem is fragmenting slightly along model-specific lines (Anthropic, OpenAI, Google, xAI), but unified demands for better governance, configuration persistence, and TUI stability persist across all tools.

### 2. Activity Comparison

The following table compares the raw activity metrics for each major AI CLI tool as of 2026-12-07:

| Tool | Open Issues (Today) | Closed PRs (Today) | Release Status |
| :--- | :--- | :--- | :--- |
| **Claude Code** | 10 | 0 | No new versions |
| **OpenAI Codex** | 10 | 10 | 11 Alpha releases |
| **Gemini CLI** | 10 | 10 | 1 Nightly release |
| **GitHub Copilot CLI** | 10 | 0 | No new versions |
| **Kimi Code CLI** | 0 | 0 | N/A |
| **OpenCode** | 10 | 10 | No new releases |
| **Pi** | 10 | 10 | No new versions |
| **Qwen Code** | 10 | 20 | No new versions |
| **DeepSeek TUI** | 5 | 9 | No new versions |
| **Grok Build** | 0 | 0 | N/A |

### 3. Shared Feature Directions

Several cross-cutting themes emerge across the tool ecosystems, reflecting developer priorities for robustness and control:

*   **Session & State Persistence**: A dominant theme is the need for session resilience. *OpenAI Codex* and *OpenCode* report bugs where sessions hang or fail to resume correctly after interruptions. *Gemini CLI* and *Qwen Code* focus on preserving transcript indexes and inputs across daemon restarts or crashes, indicating a demand for "lossless" CLI experiences in headless/CI environments.
*   **Configuration & Governance Interoperability**: Users are demanding finer control over how tools are configured and managed. *Claude Code* and *GitHub Copilot CLI* both report issues with MCP (Model Context Protocol) server configuration, specifically the need for CLI commands or `settings.json` management to support automation. *OpenCode* highlights the need for unified path handling and prefix management.
*   **TUI Rendering & Cross-Platform Consistency**: Rendering bugs are prevalent, particularly regarding terminal width and ANSI handling. *Pi*, *DeepSeek TUI*, and *OpenCode* all report issues with token rendering, tab widths, and CJK character alignment. Furthermore, *GitHub Copilot CLI* and *OpenCode* highlight inconsistencies between ACP (Agent Control Protocol) and non-ACP modes, or between GUI and terminal interfaces.
*   **Security & Trust Model Refinement**: Security is a rising concern, particularly regarding "trust bypasses" and token mishandling. *Qwen Code* reports a critical P1 vulnerability in AUTO mode MCP trust. *GitHub Copilot CLI* and *Pi* report bugs where environment variables containing "TOKEN" are incorrectly redacted, corrupting session IDs and breaking headless workflows.

### 4. Differentiation Analysis

The tools differentiate significantly based on their underlying architecture and target user base:

*   **Focus Scope**: *Claude Code* and *OpenAI Codex* are heavyweight, feature-rich assistants targeting complex software engineering tasks, evidenced by their large issue counts and focus on token efficiency and skill management. In contrast, *DeepSeek TUI* and *Pi* are lighter, TUI-focused tools prioritizing rendering performance and user interaction ergonomics.
*   **Target User & Model Integration**:
    *   *Anthropic/Claude Code* users are currently disrupted by a "safety filter regression" blocking Amazon.com, reflecting a tension between safety and utility for web-interaction workflows.
    *   *OpenAI/Codex* users are deep in a rapid alpha cycle (11 releases), focusing on TUI polish and model governance primitives.
    *   *Google/Gemini CLI* users are stabilizing ahead of a v0.73.0 release, focusing on subagent reliability and "Tactful Extraction" to reduce context bloat.
    *   *Qwen Code* places a sharp emphasis on sandbox security and managed agent recovery, reflecting its roots in hosted/agentic architectures.
*   **Technical Approach**: *OpenAI Codex* and *Qwen Code* demonstrate aggressive internal refactoring (e.g., migrating CLI files, optimizing ledger paths), while *Gemini CLI* and *Pi* focus on pragmatic bug fixes and API normalization. *DeepSeek TUI* exhibits a high volume of PRs (35+) focused on infrastructure and documentation translation, suggesting a rapid iteration cycle aimed at polishing a specific interface.

### 5. Community Momentum & Maturity

*   **High Momentum / Rapid Iteration**: *OpenAI Codex* is the most active, releasing 11 alpha versions in 24 hours, driven by a need to stabilize a rapidly changing TUI and permission system. *DeepSeek TUI* also shows extreme activity with 35+ PRs, focusing on iterative fixes for rendering and security. *Qwen Code* is highly active with 20 PRs, prioritizing security hardening and agent recovery.
*   **Mature / Stable**: *GitHub Copilot CLI*, *Kimi Code CLI*, and *Grok Build* show minimal activity, suggesting these tools are either in maintenance mode, experiencing a lull, or have reached a level of stability where fewer critical bugs require immediate attention. *Claude Code* remains highly active but is currently dominated by crisis management (the Amazon blocking bug) rather than steady iteration.

### 6. Trend Signals

The community feedback provides several actionable signals for developers and decision-makers:

*   **The "Headless Gap" is Widening**: There is a recurring pattern of features working in interactive mode but breaking in headless/JSON output modes (e.g., error reporting in *Gemini CLI*, session recovery in *OpenCode*, token counting in *Pi*). This signals a need for developers to rigorously test CLI tools in automated/pipeline contexts, not just interactive terminals.
*   **Safety Filter Rigidity**: The *Claude Code* Amazon blocking incident highlights a risk of over-aggressive safety updates breaking legitimate workflows. This serves as a cautionary signal for teams integrating LLMs into browser or web-automation contexts to implement fallback mechanisms or explicit allow-listing.
*   **Demand for Granular Governance**: The proliferation of requests for "repository-owned governance," "CLI commands for MCP," and "model transparency" indicates that users are moving beyond "black-box" usage. They desire auditability and programmatic control over which models handle specific tasks, a trend likely to influence future tool architecture.
*   **Rendering as a Persistent Friction Point**: Despite model improvements, TUI rendering inconsistencies (Unicode width, ANSI parsing, tab handling) remain a top pain point across *Pi*, *DeepSeek TUI*, and *OpenCode*. This suggests that investing in robust terminal abstraction layers is critical for user retention in developer-facing tools.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
**Data as of: 2026-12-07 | Source: github.com/anthropics/skills**

---

### 1. Top Skills Ranking

The following Skills have generated the most community discussion (PR comments), reflecting active development interest.

| Rank | PR | Title & Link | Author | Created | Status | Key Functionality |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **[#1980](https://github.com/anthropics/skills/pull/1980)** | **webapp-testing: avoid shell=True in with_server.py**<br>Pcmhacker-piro | 2026-10-06 | **Open** | Addresses critical security vulnerability (CWE-78) by replacing `subprocess.Popen(..., shell=True)` with a safer alternative in web application testing infrastructure. |
| **2** | **[#1742](https://github.com/anthropics/skills/pull/1742)** | **fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers**<br>Kuldeeep18 | 2026-09-08 | **Open** | Fixes MCP API compatibility for `mcp>=2.0.0`, renaming `streamablehttp_client` to `streamable_http_client` and updating custom header configuration via `create_mcp_http_client`. |
| **3** | **[#1298](https://github.com/anthropics/skills/pull/1298)** | **fix(skill-creator): isolate trigger evals and handle Windows and runtime failures**<br>MartinCajiao | 2026-06-10 | **Open** | Resolves false trigger reports, subprocess pipe `select()` failures on Windows, and runtime errors incorrectly marking skills as inactive during evaluation. |
| **4** | **[#1771](https://github.com/anthropics/skills/pull/1771)** | **feat(skills): add proofcore-contract-auditor for smart contract notarization**<br>ProofCore-Protocol | 2026-09-15 | **Open** | Introduces an agent skill for Web3 developers performing static analysis of Solidity/Rust smart contracts and anchoring audit proofs to the TON Blockchain. |
| **5** | **[#1975](https://github.com/anthropics/skills/pull/1975)** | **pptx: reject --cols below 1 in thumbnail.py**<br>gerardrecinto | 2026-10-06 | **Open** | Early argparse validation preventing `ValueError` crashes when `--cols` is 0 or negative in PowerPoint thumbnail generation. |
| **6** | **[#1734](https://github.com/anthropics/skills/pull/1734)** | **Detect orphaned docx comments**<br>rohitjain25 | 2026-09-06 | **Open** | Skill to identify and flag orphaned comments in DOCX files, likely addressing document cleanup workflows. |
| **7** | **[#1997](https://github.com/anthropics/skills/pull/1997)** | **fix(skill-creator): parse YAML frontmatter scalars correctly**<br>BichengWang | 2026-10-10 | **Open** | Fixes `parse_skill_md` to correctly handle quoted scalars and multi-line YAML values in skill metadata. |
| **8** | **[#1977](https://github.com/anthropics/skills/pull/1977)** | **algorithmic-art: wrapAround() now wraps**<br>gerardrecinto | 2026-10-06 | **Open** | Corrects the `wrapAround()` algorithm to properly handle negative values using modulo arithmetic, keeping results in `[0, max)`. |

> **Note:** All listed PRs are currently **Open**. No merged PRs appeared in the top-20 by comments, indicating active development focus rather than completion.

---

### 2. Community Demand Trends

Analysis of the 14 active Issues reveals three primary demand categories:

| Trend | Representative Issue | Summary |
| :--- | :--- | :--- |
| **Security & Reliability** | #492 (Security: trust boundary abuse)<br>#1980 (avoid shell=True) | Community prioritizes secure skill distribution and sandboxed execution. Issues focus on namespace impersonation risks and preventing command injection in testing infrastructure. |
| **Skill Creator & Evaluation** | #1298 (isolate trigger evals)<br>#1352 (parallel workers cross-match)<br>#1997 (parse YAML frontmatter) | Heavy interest in improving the `skill-creator` toolchain. Developers report systematically wrong trigger rates in parallel evaluation, YAML parsing bugs, and Windows compatibility barriers. |
| **Domain-Specific Automation** | #1771 (proofcore-contract-auditor)<br>#1975 (pptx thumbnail)<br>#1734 (docx comments) | Demand for skills targeting specific professional domains: Web3 contract auditing, presentation generation, and document hygiene. |

---

### 3. High-Potential Pending Skills

These active-comment PRs are strong candidates for near-term merging:

| PR | Title & Link | Comments | Reason for High Potential |
| :--- | :--- | :--- | :--- |
| **[#1742](https://github.com/anthropics/skills/pull/1742)** | fix(mcp-builder): support mcp>=2... | 0 (undefined) | Critical infrastructure fix; MCP v2 API compatibility affects many downstream skills involving HTTP client integration. |
| **[#1298](https://github.com/anthropics/skills/pull/1298)** | fix(skill-creator): isolate trigger evals... | 0 (undefined) | Fixes core evaluation pipeline; resolving false negatives would improve developer experience for skill authors. |
| **[#1975](https://github.com/anthropics/skills/pull/1975)** | pptx: reject --cols below 1 in thumbnail.py | 0 (undefined) | Small but user-facing fix; demonstrates community focus on polishing existing skills. |
| **[#1771](https://github.com/anthropics/skills/pull/1771)** | feat(skills): add proofcore-contract-auditor... | 0 (undefined) | Novel domain skill (Web3); if merged, would expand the ecosystem into blockchain development tools. |

---

### 4. Skills Ecosystem Insight

**The community's most concentrated demand is for robust, secure skill infrastructure and domain-specific automation tools.** Development focus is currently split between fixing evaluation pipelines and trigger mechanisms (enabling skills to work reliably) and adding new capabilities in security, Web3, and document workflows. The absence of merged PRs in the top rankings suggests the community is actively shaping the skill platform rather than consolidating existing offerings.

---

Here is the Claude Code community digest for 2026-12-07.

### Today's Highlights
The Claude Code community is experiencing significant disruption this weekend, primarily driven by a **sudden regression affecting Amazon.com in Chrome** since Dec 5, which has garnered nearly 200 comments and threatens workflow continuity for users relying on Claude for web interactions. Parallel to this, a long-standing **token efficiency crisis on the Max plan** has resurfaced, with users reporting 3-5x usage spikes since late March, prompting urgent scrutiny of model behavior and cost management.

### Releases
No new versions were released in the last 24 hours.

### Hot Issues (Top 10)

1.  **#114233: Amazon.com blocked in Chrome** (157 comments, 184 👍)
    A critical regression where Claude in Chrome blocks all of `amazon.com` with "not allowed due to safety restrictions" since Dec 5. Users report this broke KDP reports and product pages, though other retailer sites remain functional. This is the most discussed issue currently, highlighting a potential over-aggressive safety filter update.
    *   [View Issue](https://github.com/anthropics/claude-code/issues/114233)

2.  **#41506: Token usage spike on Max Plan** (59 comments, 29 👍)
    Since approximately March 28-29, Max plan users report a 3-5x increase in token consumption without configuration changes. This long-duration issue is causing significant cost anxiety for heavy users and represents a major reliability concern for the paid tier.
    *   [View Issue](https://github.com/anthropics/claude-code/issues/41506)

3.  **#38005: RTL Support for Hebrew & Arabic** (53 comments, 99 👍)
    A highly requested enhancement for Right-to-Left language support in the Desktop and Cowork interfaces. With 99 likes, the community is actively pushing for accessibility improvements to support non-Latin script users.
    *   [View Issue](https://github.com/anthropics/claude-code/issues/38005)

4.  **#14882: Skills token consumption regression** (23 comments, 20 👍)
    Users are reporting that Skills consume the full token count at startup instead of using progressive disclosure. This breaks the intended efficient context management and impacts performance for skill-heavy workflows.
    *   [View Issue](https://github.com/anthropics/claude-code/issues/14882)

5.  **#114273: Amazon.com blocked in Chrome (Duplicate/Variation)** (18 comments, 28 👍)
    A second report confirming the Amazon blocking bug in Chrome, noting that `walmart.com` and other sites work fine, isolating the issue to Amazon's domain specifically.
    *   [View Issue](https://github.com/anthropics/claude-code/issues/114273)

6.  **#10447: CLI Commands for MCP Server** (17 comments, 53 👍)
    A feature request to add CLI commands to enable/disable MCP servers for hook automation. This addresses a gap in automation capabilities introduced in v2.0.10, requested by users wanting programmatic control.
    *   [View Issue](https://github.com/anthropics/claude-code/issues/10447)

7.  **#32145: MCP config in settings.json** (11 comments, 22 👍)
    A request for user-managed MCP server configuration via `~/.claude/settings.json`. This would allow users to manage their MCP toolset outside the UI, appealing to power users and devops workflows.
    *   [View Issue](https://github.com/anthropics/claude-code/issues/32145)

8.  **#97369: Changed MCP tool description not reaching sessions** (10 comments, 0 👍)
    A bug report detailing that changes to MCP tool descriptions or input schemas are not reflected in sessions that already loaded the tool, persisting across reconnects and resumes.
    *   [View Issue](https://github.com/anthropics/claude-code/issues/97369)

9.  **#104749: Remote Control title update failure** (8 comments, 2 👍)
    A bug on Windows, VSCode, and iOS where `/rename` and `/remote-control` commands fail to update the session title, breaking remote session tracking and management.
    *   [View Issue](https://github.com/anthropics/claude-code/issues/104749)

10. **#102029: Desktop Linux NoNewPrivs regression** (8 comments, 2 👍)
    A regression where `claude-desktop` on Linux runs with `no_new_privs` again, preventing links from opening in the correct Snap browser, reverting a fix from issue #100854.
    *   [View Issue](https://github.com/anthropics/claude-code/issues/102029)

### Key PR Progress
*No pull requests were updated in the last 24 hours.*

### Feature Request Trends
The issue data reveals a strong focus on **automation and configuration interoperability**. The top requested directions include:
*   **CLI/MCP Management:** Multiple requests (#10447, #32145) for command-line and file-based control of MCP servers to support automation and hooks.
*   **Cross-Platform Consistency:** Bugs related to Linux desktop permissions (#102029) and Windows MSIX virtualization (#93152) indicate a demand for parity between the web, desktop, and mobile experiences.
*   **Accessibility & Localization:** The high engagement on the RTL support request (#38005) suggests a need for broader language support beyond English/Latin scripts.

### Developer Pain Points
*   **Safety Filter Overreach:** The Amazon.com blocking bug (#114233) is the most urgent pain point, causing immediate workflow failures in browsers and raising questions about the rigidity of site safety restrictions.
*   **Token Cost Volatility:** The Max plan token spike (#41506) remains a chronic frustration, with users feeling that model efficiency has degraded over several months without communication or resolution.
*   **Remote Session Management:** Issues regarding remote control titles (#104749) and keeping connections alive across idle updates (#110598) highlight friction in distributed and remote development workflows.
*   **Context Window Clarity:** Recent reports (#114772) of a 400k cap versus documented 1M limits on Pro plans suggest confusion and inconsistency in how context limits are enforced and communicated.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

**Today's Highlights**
On December 7, 2026, the Codex CLI entered a rapid alpha cycle, releasing 11 pre-release versions (v0.176.0-alpha.26 through .31) focused on stability and TUI polish. Community attention was drawn to a critical TUI rendering bug (#45163) where system light/dark mode changes leave input unreadable due to a stale startup palette cache, amassing 44 comments. Meanwhile, a new RFC (#65305) proposing repository-owned governance as a first-class agent primitive beyond AGENTS.md sparked 25 comments, signaling a shift toward decentralized project management.

**Releases**
Eleven alpha releases of `codex-cli` (0.176.0-alpha.26 to 0.176.0-alpha.31) were published in the last 24 hours. These incremental builds appear to address internal tooling and TUI rendering edge cases rather than introducing user-facing features.

**Hot Issues**
1.  **#45163 (TUI palette cache bug)** – 44 comments. A startup-only color scheme cache causes input to become unreadable after system theme changes. High community engagement indicates a pressing UI stability concern for daily drivers.
2.  **#65305 (Repository-owned governance RFC)** – 25 comments. Proposes making governance a first-class agent primitive. Reflects community desire for more granular project control and structured agent collaboration.
3.  **#66128 (Rate limit depletion on macOS)** – 3 comments. Reports rapid usage depletion and unexpected subagent session restoration. Highlights ongoing friction with resource management and session persistence.
4.  **#65956 (Cybersecurity restrictions blocking SaaS QA)** – 5 comments. Pro subscribers report legitimate functional QA assignments being withheld by safety checks. Indicates a tension between safety guardrails and developer productivity.
5.  **#66044 (iOS Codex chats in ChatGPT history)** – 3 comments. Users report iOS Codex chats mixing with regular ChatGPT history, breaking remote workflow segregation.
6.  **#65878 (Dot-delegated sessions overriding Full Access)** – 3 comments. Sandbox permission logic prevents autonomous development workflows by overriding explicit Full Access grants.
7.  **#63434 (GPT-6.2 SOL stopping prematurely)** – 11 comments. Model stops before completing approved tasks despite remaining work. Suggests potential issues with reasoning effort or task decomposition in the latest model.
8.  **#34026 (Windows threads stuck "thinking")** – 18 comments. Completed threads remain in a thinking state, preventing new turns and causing message queuing issues on the Desktop app.
9.  **#60543 (Windows in-app browser timeout)** – 10 comments. Manual browsing works, but in-app browser control times out, affecting remote development workflows on Windows.
10. **#66130 (Model congestion for Plus users)** – 2 comments. ChatGPT Plus users frequently hit model congestion errors, interrupting Codex development flows.

**Key PR Progress**
1.  **#66137** – Closed: Ensures `codex exec review` ends when Git target resolution fails, preventing hung processes.
2.  **#66134** – Closed: Moves permission requests into the `permissions` tool namespace, improving discoverability and namespace organization.
3.  **#66132** – Closed: Defers filesystem policy resolution during Bubblewrap lookup to optimize sandbox startup performance.
4.  **#66127** – Closed: Allows users to edit proposed settings before applying them, enhancing UX over binary accept/reject flows.
5.  **#66122** – Closed: Enables pasting multiple copied image files into the TUI simultaneously, fixing the single-file paste limitation.
6.  **#66115** – Closed: Recovers Cloud TUI replies and queued input after reconnection, improving reliability on unstable networks.
7.  **#66114** – Closed: Preserves TUI text when resizing with Sixel pets, preventing prompt erosion during terminal adjustments.
8.  **#66092** – Closed: Fixes transcript history pagination across TUI pane switches, ensuring chat widget routing accuracy.
9.  **#66086** – Closed: Preserves the displayed thread when the TUI detaches its event channel, maintaining session state consistency.
10. **#66068** – Closed: Adds on-demand lookup for subagent model choices, allowing agents to refresh the model catalog during a turn.

**Feature Request Trends**
The most prominent feature requests center on **TUI reliability and customization** (palette caching, Sixel handling, image pasting) and **governance primitives** (repository-owned permissions, thread naming). There is significant demand for **cross-platform parity**, specifically resolving Windows-specific bugs (browser links, sandbox permissions) and iOS integration issues (history segregation). Additionally, users are requesting **granular model control** (on-demand subagent model lookup) and **improved session persistence** (recovering input after reconnection).

**Developer Pain Points**
Recurring frustrations include **TUI state management** (stale palettes, text erasure on resize, pagination bugs) and **permission/ governance friction** (stale MCP paths, obscure namespace access, sandbox overrides blocking autonomy). Windows users face a disproportionate share of issues regarding **browser integration and sandbox permissions**, while macOS users deal with **rate limit mishandling and subagent session bugs**. A common theme is the need for **robust session recovery** and **clearer model governance** to support autonomous development workflows without constant manual intervention.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

Here is the Gemini CLI community digest for 2026-12-07.

### Today's Highlights
The Gemini CLI ecosystem is actively stabilizing ahead of the v0.73.0-nightly release. A new nightly build (`v0.73.0-nightly.20261207.g8ba1fdb29`) was published today, featuring refinements to tool handling and session management. Community attention is heavily focused on subagent reliability and the upcoming "Tactful Extraction" logic aimed at reducing context bloat. Additionally, several critical bug fixes landed in PRs today, including terminal compatibility warnings and session ID handling.

### Releases
*   **v0.73.0-nightly.20261207.g8ba1fdb29**: The latest nightly build is now available. [Full Changelog](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261206.g8ba1fdb29...v0.73.0-nightly.20261207.g8ba1fdb29).

### Hot Issues (Top 10)
1.  **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)**: *Subagent recovery after MAX_TURNS*. Reports that the `codebase_investigator` subagent declares `status: "success"` and `GOAL` termination even when hitting the maximum turn limit. **Why it matters**: Masks true agent limits, leading to unpredictable behavior and hidden interruptions in long-running tasks.
2.  **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)**: *Leverage model's bash affinity*. Proposes Zero-Dependency OS Sandboxing to let models use native bash tools (`grep`, `sed`, `awk`) for codebase exploration. **Why it matters**: Aims to unlock the native efficiency of Gemini 3 models while maintaining security sandboxes.
3.  **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)**: *Generalist agent hangs*. The generalist agent hangs indefinitely on simple operations like folder creation. **Community reaction**: Users report waiting over an hour; resolving this is a blocker for general agent adoption.
4.  **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)**: *AST-aware file reads*. An EPIC investigating the value of AST-aware tools for precise method-bound reading and reduced token noise. **Why it matters**: Could drastically improve context efficiency and code navigation accuracy.
5.  **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)**: *Does not use skills/sub-agents enough*. Anecdotal reports that the model ignores custom skills and sub-agents unless explicitly instructed. **Why it matters**: Questions the default autonomy and tool-use strategies of the agent.
6.  **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)**: *Browser Agent ignores settings.json overrides*. The Browser Agent ignores `maxTurns` and other overrides from `settings.json`. **Why it matters**: Breaks user configuration and expected behavioral constraints.
7.  **[#20079](https://github.com/google-gemini/gemini-cli/issues/20079)**: *Symlink agents not recognized*. Agents defined as symlinks in `~/.gemini/agents/` are not recognized. **Why it matters**: Hinders flexible agent organization and version control workflows.
8.  **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)**: *Model creates tmp scripts in random spots*. The model generates multiple edit scripts across various directories when restricted to shell execution. **Why it matters**: Creates significant cleanup overhead and workspace pollution.
9.  **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)**: *Agent discourages destructive behavior*. Models occasionally use `git reset --force` or unsafe commands in complex operations. **Why it matters**: Safety critical; requires better guardrails for resource management.
10. **[#30508](https://github.com/google-gemini/gemini-cli/issues/30508)**: *Opt-in persistence of unsent prompt draft*. Feature request to save unsent prompt drafts to disk to survive crashes. **Why it matters**: Improves resilience for long-running or headless CLI sessions.

### Key PR Progress (Top 10)
1.  **[#30660](https://github.com/google-gemini/gemini-cli/pull/30660)**: *Skip terminal compatibility warnings in non-interactive mode*. Skips 256-color warnings when running in headless/JSON output mode. **Fix**: Cleaner output for automated pipelines.
2.  **[#30661](https://github.com/google-gemini/gemini-cli/pull/30661)**: *Support deleting sessions with short or hyphenated IDs*. Fixes session deletion failures when IDs are < 8 chars or contain hyphens. **Fix**: Restores usability of custom session naming.
3.  **[#30603](https://github.com/google-gemini/gemini-cli/pull/30603)**: *Document delegating to external CLI agents*. Documents the `!{...}` shell injection mechanism for external agents. **Feature**: Improves discoverability of terminal delegation.
4.  **[#30533](https://github.com/google-gemini/gemini-cli/pull/30533)**: *Cancel media token counts on turn cancellation*. Ensures media token counts are cancelled when a user cancels a turn, preventing resource leaks. **Fix**: Improves headless mode responsiveness.
5.  **[#30529](https://github.com/google-gemini/gemini-cli/pull/30529)**: *Recognize linked pull requests in CI*. Fixes the `unassign-inactive-assignees` workflow to recognize cross-referenced PRs. **CI**: Improves contributor retention in open source maintainers.
6.  **[#30528](https://github.com/google-gemini/gemini-cli/pull/30528)**: *Classify project-local installs from subdirectories*. Fixes misclassification of local installs as global when run from monorepo subdirectories. **Fix**: Corrects installation detection logic.
7.  **[#30521](https://github.com/google-gemini/gemini-cli/pull/30521)**: *Report error status in stream-json*. Ensures `tool_result` emits correct status and exit codes for failed shell commands in headless mode. **Fix**: Critical for automated scripting and CI/CD integration.
8.  **[#30539](https://github.com/google-gemini/gemini-cli/pull/30539)**: *Document missing HookDecision values*. Adds `ask` and `approve` to the Hook documentation, fixing the omission of `allow`/`deny` aliases. **Docs**: Completes the HookDecision type coverage.
9.  **[#30524](https://github.com/google-gemini/gemini-cli/pull/30524)**: *Keep MCP server instructions in Tier 1*. Ensures MCP server `initialize.instructions` remain in the system instruction rather than moving to project memory. **Fix**: Stabilizes MCP tool synchronization.
10. **[#30400](https://github.com/google-gemini/gemini-cli/pull/30400)**: *Skip piped-stdin read before sandbox hop in ACP mode*. Fixes ACP clients hanging on startup by skipping pre-sandbox stdin reads. **Fix**: Critical for ACP/headless client stability.

### Feature Request Trends
The issue data reveals a strong trend toward **agent autonomy and reliability**.
*   **Subagent Orchestration**: There is significant focus on how agents handle turn limits (`#22323`, `#21968`, `#22672`). The community is actively discussing how models should behave when approaching `MAX_TURNS` and how to better leverage native bash skills without compromising safety (`#19873`).
*   **Context Efficiency**: "Tactful Extraction" (`#19561`) and AST-aware tools (`#22745`) are recurring themes, indicating a push to reduce token bloat and improve the precision of code reads.
*   **Configuration Persistence**: Users are frustrated when settings in `settings.json` are ignored (`#22267`) or when symlinks break agent recognition (`#20079`). There is also a demand for state persistence, such as saving prompt drafts (`#30508`) to survive crashes.

### Developer Pain Points
*   **Agent "Blindness"**: A recurring frustration is the agent's failure to utilize provided skills and sub-agents autonomously, requiring explicit user instruction for basic tasks (`#21968`).
*   **Configuration Ignorance**: The `Browser Agent` and other components frequently ignore `settings.json` overrides for `maxTurns` and other parameters, breaking user expectations (`#22267`, `#22672`).
*   **Symlink & Path Issues**: Symlinks in agent directories not being recognized and misclassification of project-local installs cause friction in development workflows (`#20079`, `#30528`).
*   **Headless/Non-Interactive Gaps**: Several recent PRs highlight that features work in interactive mode but break in headless/JSON output modes (e.g., terminal warnings, error reporting in `stream-json`), indicating a split in the developer experience.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

### GitHub Copilot CLI Community Digest
**Date:** 2026-12-07

---

#### 1. **Today's Highlights**
The Copilot CLI community is grappling with a significant privacy regression and a flurry of model compatibility issues. A newly identified bug (#5692) reveals that environment variables with "TOKEN" in their name and short values are being globally redacted as secrets, corrupting session IDs and breaking `--session-id` resume functionality—critical for headless workflows. Concurrently, the rapid influx of issues targeting Gemini 4 Neon and Claude model integrations (#5690, #5689) suggests a push-pull dynamic between new model capabilities and stability. The session management inconsistency (#5687) further highlights growing pains in multi-mode operation. These issues collectively signal a focus on authentication reliability and cross-model interoperability as the immediate priorities for the CLI team.

#### 2. **Releases**
No new versions were published in the last 24 hours.

#### 3. **Hot Issues** (Top 10)
*   **#5692 [OPEN]**: Short env var value (e.g., `TOKEN=1`) redacted globally, corrupting `--session-id`. *Why it matters*: Breaks non-interactive/resume workflows; community concerned about unintended secret masking.
*   **#5690 [OPEN]**: Gemini 4 Neon: objects in `additionalProperties` maps arrive as null/false/numbers. *Why it matters*: Breaks tool-call arguments for map-typed parameters; high impact on Gemini users.
*   **#5689 [OPEN]**: `task` tool starts agent with model not in its schema, immediately fails. *Why it matters*: Tool reliability issue; agent startup failure is disruptive.
*   **#5688 [OPEN]**: Request for footer item showing current Fusion model. *Why it matters*: Usability improvement for Copilot Fusion users to track model routing.
*   **#5687 [OPEN]**: Same session title differs between ACP and non-ACP mode. *Why it matters*: Inconsistency in session identity across different CLI modes.
*   **#5691 [CLOSED]**: Filed by mistake from wrong account. *Why it matters*: Housekeeping item; highlights the CLI's private feedback channel integration.
*   **#5690 [OPEN] (Duplicate entry in stream, see above)**: Gemini 4 Neon mapping errors.
*   **#5533 [CLOSED]**: Scrolled-up timeline jumps forward as output arrives. *Why it matters*: UX frustration; loss of reading position during agent output.
*   **#5488 [CLOSED]**: Emit structured warning when `<available_skills>` is truncated. *Why it matters*: Feature request for skill budget management; closure indicates progress on the feature.
*   **#2165 [OPEN]**: Ubuntu keychain support broken (updated recently). *Why it matters*: Persistent authentication hurdle for Linux users; documentation and tooling gaps.

#### 4. **Key PR Progress**
No pull requests were updated in the last 24 hours.

#### 5. **Feature Request Trends**
The issue stream reveals a strong demand for **model transparency and session consistency**. Users are actively requesting visibility into which specific AI model is handling requests during "Fusion" or "Auto" mode (#5688). There is also a clear need for **predictable session identity**, ensuring that a conversation title remains consistent regardless of whether the CLI is run in ACP or headless mode (#5687). Additionally, developers are seeking better **granular control over skill catalogs**, specifically wanting structured warnings or events when the skill list is truncated due to character budgets (#5488), indicating a need for more robust skill management tools.

#### 6. **Developer Pain Points**
*   **Authentication Instability**: Linux keychain failures and the broken `secret-tool` documentation (#2165) remain a recurring friction point for non-Windows environments.
*   **Secret Masking Overreach**: The new redaction logic targeting "TOKEN" named variables is causing collateral damage to legitimate environment variables and session IDs (#5692), frustrating developers using headless/CI pipelines.
*   **Model Integration Glitches**: Rapid adoption of new models like Gemini 4 Neon is outpacing the CLI's ability to correctly parse complex tool parameter schemas (#5690), leading to failed tool calls and "null/false" arguments.
*   **PTY Rendering Artifacts**: Issues involving ANSI escape sequence handling and terminal boundaries (#2103, #5533) continue to garble output, making it difficult to read agent reasoning or scrollback history.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

### OpenCode Community Digest - 2026-12-07

**Today's Highlights**
The community pushed 3 critical bug-fix PRs today targeting infinite compaction loops, patch approval race conditions, and OAuth error handling regressions. Notably, issue #68835 revealed an infinite auto-compaction loop triggered when plugin-native.message windows use a different model than the session, while PR #68837 directly addresses the related patch overwrite vulnerability.

**Releases**
No new releases in the last 24 hours.

**Hot Issues** (10 noteworthy)
1. **#68835** [Open]: Infinite auto-compaction loop when compaction agent model differs from session model. The compaction hook's `native.messages` window is stamped with the compaction agent's model, causing replay failures and infinite loops on model mismatch. [Link](https://github.com/anomalyco/opencode/issues/68835) | 👍: 0
2. **#68833** [Open]: `opencode run` process does not exit after response completes in default mode. A regression where the process hangs unless `--standalone` flag is used, likely tied to recent Free-tier quota changes. [Link](https://github.com/anomalyco/opencode/issues/68833) | 👍: 0
3. **#68807** [Open]: MetaProvider JS error in web interface. A React tree error (`MetaProvider should be in the tree`) appearing during session navigation, suggesting a state management breakage in the web UI. [Link](https://github.com/anomalyco/opencode/issues/68807) | 👍: 0
4. **#68725** [Open]: Mac Native App can't add 2.4+ servers. GUI failure to connect to new servers via password/pairing, forcing terminal-based `opencode pair` workarounds. [Link](https://github.com/anomalyco/opencode/issues/68725) | 👍: 0
5. **#68819** [Open]: Rejected Promise OAuth authorize/refresh becomes a defect instead of plugin error. Plugins using the Promise adapter see unhandled rejections classified as defects rather than typed failures. [Link](https://github.com/anomalyco/opencode/issues/68819) | 👍: 0
6. **#68814** [Open]: Review tab diff-anchored comments don't say which side of the diff the line refers to. Uncommitted changes cause line number mismatches, leaving agents unable to determine which code version a comment targets. [Link](https://github.com/anomalyco/opencode/issues/68814) | 👍: 0
7. **#68832** [Open]: Chat failure - "input rejected by content safety screening". Users report messages failing to send after reframing, suggesting overzealous safety filters. [Link](https://github.com/anomalyco/opencode/issues/68832) | 👍: 0
8. **#68791** [Closed]: Pairing Refresh produces stale links/QR codes on Windows desktop. GUI pairing flow broken; terminal `opencode pair` works, leaving GUI users unable to connect. [Link](https://github.com/anomalyco/opencode/issues/68791) | 👍: 0
9. **#68811** [Closed]: Refactor core: encapsulate relay bulk transfer policy in Machines. Internal cleanup optimizing machine relay governance. [Link](https://github.com/anomalyco/opencode/issues/68811) | 👍: 0
10. **#68805** [Open]: Don't auto-compact a session before its first response. Fixes estimation that incorrectly counted tool definitions against token capacity pre-response. [Link](https://github.com/anomalyco/opencode/issues/68805) | 👍: 0

**Key PR Progress** (10 important)
1. **#68839** [Open]: fix(core): avoid claiming automation lease when disabled. Directly closes #66713, preventing disabled automation processes from retaining the SQLite scheduler lease. [Link](https://github.com/anomalyco/opencode/pull/68839)
2. **#68837** [Open]: fix(core): reject patch edits that overwrite approval-time changes. Closes #60595, ensuring patches fail if the file was modified during the approval window. [Link](https://github.com/anomalyco/opencode/pull/68837)
3. **#68825** [Open]: fix(app): include the diff side in review comment notes. Closes #68814, attaching file path and side (old/new) context to review comments for uncommitted changes. [Link](https://github.com/anomalyco/opencode/pull/68825)
4. **#68821** [Open]: fix(plugin): keep Promise OAuth authorize and refresh errors. Closes #68819, preserving plugin error types instead of wrapping them in defects. [Link](https://github.com/anomalyco/opencode/pull/68821)
5. **#68836** [Open]: fix(core): stamp compaction-hook windows with the session model. Closes #68835, tagging `native.messages` windows with the session's model to prevent infinite compaction loops. [Link](https://github.com/anomalyco/opencode/pull/68836)
6. **#68834** [Open]: feat(tui): add home activity view. Adds a calendar-year activity view to TUI Home showing tokens, sessions, and contribution-style activity. [Link](https://github.com/anomalyco/opencode/pull/68834)
7. **#68824** [Open]: fix(core): recover sessions from media count and payload-too-large errors. Closes #47721 and #53107, adding recovery logic for HTTP 413/media-large rejections. [Link](https://github.com/anomalyco/opencode/pull/68824)
8. **#68813** [Closed]: refactor(sdk): cancel late response bodies on early abort in OwnedFetch. Internal SDK cleanup canceling pending fetch bodies on early request abort. [Link](https://github.com/anomalyco/opencode/pull/68813)
9. **#67716** [Open]: fix(app): keep the side region working for sessions without a tab. Closes #67681, fixing side region state for sessions lacking a shell tab. [Link](https://github.com/anomalyco/opencode/pull/67716)
10. **#68812** [Closed]: refactor(core): unify prefixed paths, transient link checks, and stdin EOF. Internal core cleanup unifying path handling and EOF detection. [Link](https://github.com/anomalyco/opencode/pull/68812)

**Feature Request Trends**
- **Cross-platform session visibility**: Multiple users request iOS and desktop unification, wanting sessions from all paired servers to appear in a single Recent list (Issues #65815, #64073).
- **Native app stability**: Persistent bugs in the Mac (#68725) and Windows (#68791, #66085) desktop apps regarding server pairing, language localization, and session search limitations.
- **Compaction & token management**: Recurring themes around auto-compaction timing (#68805, #68835), HTTP 413 payload rejections (#53107, #68824), and foreground subagent execution (#64073).
- **OAuth & plugin resilience**: Fixes for Promise adapter OAuth error handling (#68819, #68821) and ensuring plugin rejections remain typed failures.

**Developer Pain Points**
- **Infinite compaction loops**: A critical bug where plugin `native.messages` hooks cause infinite auto-compaction when the compaction agent model differs from the session model (#68835, #68805).
- **Patch approval races**: The `patch` tool silently overwrites external file edits made while approval is pending, reporting success erroneously (#60595, #68837).
- **Process exit failures**: `opencode run` hangs in default mode, requiring `--standalone` to exit cleanly, possibly linked to free-tier quota classification edge cases (#68833).
- **GUI pairing brokenness**: Windows and Mac desktop apps produce stale pairing links/QR codes, forcing terminal-dependent workflows (#68725, #68791).
- **OAuth error wrapping**: Promise-based plugins have their OAuth rejections wrapped in `Effect.promise`, converting typed errors into generic defects (#68819).

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

Here is the Pi community digest for 2026-12-07.

### Today's Highlights
Development on pi accelerated toward the 1.8.0 release, with two significant bug fixes landing on 2026-12-07 addressing the TUI width calculation and MCP authorization. Meanwhile, core feature requests for multimodal support and extension APIs continue to shape the roadmap.

### Releases
No new versions were published in the last 24 hours.

### Hot Issues
1.  **[#3200](https://github.com/earendil-works/pi/issues/3200)**: Support video/audio in prompt command. **Why it matters**: Extends the `prompt` RPC to support multimodal inputs (video/audio) for models like GPT-4o and Gemma 4, moving beyond static images. **Reaction**: High community interest in multimodal capabilities (8 👍).
2.  **[#12862](https://github.com/earendil-works/pi/issues/12862)**: Fix laggy terminal scrolling. **Why it matters**: Restores native terminal scrollback as the default, improving usability for long coding sessions. **Reaction**: Strong user demand for performance parity with v0.99.2.
3.  **[#12881](https://github.com/earendil-works/pi/issues/12881)**: `wrapTextWithAnsi` tab width discrepancy. **Why it matters**: A bug in the TUI rendering engine where tabs render differently than spaces, causing layout breaks in code blocks. **Reaction**: Technical pain point regarding ANSI rendering consistency.
4.  **[#12869](https://github.com/earendil-works/pi/issues/12869)**: `visibleWidth` Intl.Segmenter cache thrash. **Why it matters**: A performance regression where a 512-entry FIFO cache for text width calculation causes stutter on framed transcripts due to box-drawing character handling. **Reaction**: Critical for TUI performance stability.
5.  **[#12876](https://github.com/earendil-works/pi/issues/12876)**: Add configurable redo action to prompt editor. **Why it matters**: Users request a `Ctrl+Shift+Z` redo shortcut to complement the existing undo functionality in the editor. **Reaction**: Usability improvement for the TUI prompt flow.
6.  **[#12865](https://github.com/earendil-works/pi/issues/12865)**: OpenAI Codex SSE timeout stability. **Why it matters**: Investigates socket stability over long-running streams; 1.8.0 shows similar timing to 1.7.0, suggesting a regression or environmental factor. **Reaction**: Stability concern for long-duration coding tasks.
7.  **[#12886](https://github.com/earendil-works/pi/issues/12886)**: Allow extension providers to declare a default model. **Why it matters**: Solves the "fresh session ignores defaultProvider" issue (#8810) by allowing extensions to specify a default model at registration time. **Reaction**: Direct fix for extension developer workflow friction.
8.  **[#12873](https://github.com/earendil-works/pi/issues/12873)**: MCP `authorizeMcp` token wipe bug. **Why it matters**: A catch block in the OAuth flow invalidates valid tokens during retry attempts, breaking active MCP server sessions. **Reaction**: Critical bug for MCP integration reliability.
9.  **[#12872](https://github.com/earendil-works/pi/issues/12872)**: TUI `ansiCodeLength` CSI sequence parsing. **Why it matters**: Misinterprets ANSI sequences not ending in `m/G/K/H/J`, causing visible text to be "swallowed" or incorrectly measured. **Reaction**: UI rendering integrity issue.
10. **[#12884](https://github.com/earendil-works/pi/issues/12884)**: Retry after mid-stream drop repeating billed tool calls. **Why it matters**: Default retry logic can re-trigger billed OpenAI `web_search` calls after a transport error, potentially charging users twice. **Reaction**: Financial and reliability concern for hosted tool usage.

### Key PR Progress
1.  **[#12885](https://github.com/earendil-works/pi/pull/12885)**: feat(coding-agent): register editor and footer factories at extension load time. **Summary**: Introduces `registerEditor()` and `registerFooter()` APIs, allowing extensions to inject UI components before the first frame, eliminating "flash" of built-in components.
2.  **[#12883](https://github.com/earendil-works/pi/pull/12883)**: fix(tui): include box drawing in simple width fast path. **Summary**: Extends the `visibleWidth` fast path to cover box-drawing and block elements (U+2500–U+259f), fixing the tab width and frame rendering issues seen in #12869 and #12881.
3.  **[#12877](https://github.com/earendil-works/pi/pull/12877)**: fix(ai): normalize tool result output for OpenAI Responses API. **Summary**: Handles malformed/non-array tool result content to prevent upstream validation errors in the Responses API integration.
4.  **[#12859](https://github.com/earendil-works/pi/pull/12859)**: fix(subagent): gate --model forwarding on child-resolvable providers. **Summary**: Fixes a bug where `--model` flags were forwarded unconditionally to subagents, breaking when `--no-extensions` is used.
5.  **[#12278](https://github.com/earendil-works/pi/pull/12278)**: fix(coding-agent): refresh scoped models on interactive reload. **Summary**: `/reload` command now refreshes scoped models so changes to `enabledModels` take effect without a full pi restart.
6.  **[#7602](https://github.com/earendil-works/pi/pull/7602)**: feat(coding-agent): configurable summarization models. **Summary**: Adds configurable models and thinking levels for compaction and branch summaries, closing issue #7553.
7.  **[#12825](https://github.com/earendil-works/pi/pull/12825)**: feat(p4): restore a new Pi from a backup through the onboarding. **Summary**: Implements backup restoration logic for new Pi instances during the onboarding flow (ERNDL-1160).
8.  **[#12882](https://github.com/earendil-works/pi/pull/12882)**: fix(tui): wrap tabs as the three columns visibleWidth assigns them. **Summary**: Fixes the tab rendering width calculation so tabs wrap identically to three spaces of width.
9.  **[#12871](https://github.com/earendil-works/pi/pull/12871)**: fix(ai): show thinking live while streaming. **Summary**: Adds an option to show thinking blocks live during streaming and collapse them to a "hidden-thinking" label upon completion.
10. **[#12614](https://github.com/earendil-works/pi/pull/12614)**: Google AI Ultra plan. **Summary**: A placeholder PR likely tracking the integration or availability of Google's AI Ultra tier.

### Feature Request Trends
*   **Multimodal Expansion**: The top request is extending the `prompt` command to support video and audio content (#3200), indicating a push toward parity with leading multimodal LLM interfaces.
*   **Extension API Maturity**: Developers are seeking deeper integration hooks, specifically the ability for extension-registered providers to declare a `defaultModel` (#12886) and register UI components at load time (#12885) to reduce configuration friction and UI "flash."
*   **TUI Rendering & Performance**: A recurring theme is the refinement of the Text User Interface, specifically fixing tab width inconsistencies (#12882, #12881) and optimizing width calculation caches (#12869) to ensure smooth scrolling and rendering on framed code transcripts.
*   **Session & State Management**: Issues around session persistence and state (#12864, #11055) highlight a need for more robust "lossless" handoff mechanisms and the ability to reject requests before they are sent via hooks.

### Developer Pain Points
*   **ANSI/Rendering Inconsistencies**: The TUI suffers from several interrelated bugs regarding ANSI sequence parsing and width calculation (`wrapTextWithAnsi`, `visibleWidth`, `ansiCodeLength`). Tabs rendering differently than spaces and box-drawing characters requiring fallback to `Intl.Segmenter` create a fragile rendering pipeline that breaks on diverse code outputs.
*   **Extension Provider Defaults**: A frequent frustration is the inability to set a `defaultModel` for extension-registered providers. This forces sessions to fall back to incorrect providers or models unless manually configured in `models.json`, complicating the developer experience for those building custom integrations.
*   **Retry Logic & Billing**: The default retry mechanism for mid-stream transport errors poses a risk of re-billing hosted tool calls (e.g., OpenAI `web_search`). Developers want more granular control over which errors are retryable and whether the session state is preserved across retries.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest
**Generated on:** 2026-12-07

## 1. Today's Highlights

The Qwen Code team pushed three significant updates today, focusing on session management, security hardening, and developer experience. Most notably, the latest release (v0.29.5) introduces **session-scoped JavaScript REPL tool mode**, which shares one QuickJS runtime across calls within the same live session, improving efficiency for interactive workflows. Concurrently, the team **opt-in confined Shell profiles for Hosted Agent Sessions**, isolating commands to enhance security. Security vulnerabilities also took center stage, with two open P1 issues (#17854 and #16144) highlighting critical trust bypasses and access control flaws in AUTO mode and web-shell channels, respectively.

## 2. Releases

*   **v0.29.5**: The latest stable release bundles CLI version 0.29.5. Key highlights include the session-scoped JavaScript REPL tool and the opt-in confined Shell profile for Hosted Agent Sessions.
*   **v0.29.5-nightly.20261206.ca374af9**: The nightly build from December 6th, bundling CLI 0.29.5, contains the same recent fixes as the stable release.
*   **Desktop v0.29.5**: The desktop application received a minor CI fix regarding legacy transcript renderer fetches.

## 3. Hot Issues (Top 10)

1.  **[#17854](https://github.com/QwenLM/qwen-code/issues/17854) (P1/Security)**: A critical vulnerability where AUTO mode server-level MCP trust bypasses the LLM classifier entirely, allowing newly added tools from a trusted server to execute with zero review. **Community Reaction:** High severity; demands immediate structural fix to the trust mechanism.
2.  **[#16144](https://github.com/QwenLM/qwen-code/issues/16144) (P1/Security/Access)**: GitHub and GitLab channels created from the Web Shell start open to anyone, contradicting documentation that states group access is disabled by default. **Reaction:** User frustration over unintended exposure of repository channels.
3.  **[#19232](https://github.com/QwenLM/qwen-code/issues/19232) (P2/Performance)**: Proposal to stop losing settled Hosted Turns and shrink the resident dispatch backlog. **Reaction:** A follow-up to previous measurements; the community is tracking ordered fixes for dispatch efficiency.
4.  **[#19375](https://github.com/QwenLM/qwen-code/issues/19375) (P2/Bug)**: A flaky E2E test (`web-shell.session-list.mobile.spec.ts`) flagged by CI Failure Patrol. **Reaction:** Standard "deflake" process; awaiting rerun results to determine if it is nondeterministic or a real bug.
5.  **[#19378](https://github.com/QwenLM/qwen-code/issues/19378) (P3/Feature)**: Request to add "Explain selection" and "Branch from selection" options to the Web Shell reply toolbar. **Reaction:** Positive feedback on the working prototype; awaiting community design feedback.
6.  **[#19377](https://github.com/QwenLM/qwen-code/issues/19377) (P3/CI)**: Review publisher failing with HTTP 422 when carrying findings from earlier reviews into new rounds. **Reaction:** A specific technical bug affecting the `qwen review submit` workflow on merged PRs.
7.  **[#19364](https://github.com/QwenLM/qwen-code/issues/19364) (P3/Performance)**: Follow-up optimization for the `get_mut-first` ledger hot path and direct `ok-witness` recheck. **Reaction:** Performance-focused; aims to optimize core Rust token ledger aggregation.
8.  **[#19341](https://github.com/QwenLM/qwen-code/issues/19341) (P2/Performance)**: Guarding large JS-fallback delta hashing and aligning JS prefix-reader hardening. **Reaction:** Security/advent hardening follow-up from a recently merged PR (#19325).
9.  **[#18342](https://github.com/QwenLM/qwen-code/issues/18342) (CI/E2E)**: Main CI failed: E2E Tests — no test identified. **Reaction:** A timing issue where the newer push run at the tip had not finished; community waiting for the subsequent run to pass.
10. **[#18258](https://github.com/QwenLM/qwen-code/issues/18258) (CI/Managed Agent)**: Managed Agent gate failure related to `HostedMonitorRunFaultGatesIT.fg8cProcessCrashesNeverDuplicateOrFabricateOnMySql`. **Reaction:** A recurring SDK Java test instability involving MySQL 8.4 and Java 21.

## 4. Key PR Progress (Top 20)

1.  **[#19379](https://github.com/QwenLM/qwen-code/pull/19379)**: **fix(core): review calls to trusted MCP servers in AUTO mode.** Fixes the critical vulnerability in #17854 by ensuring calls to trusted MCP servers go through the AUTO mode classifier, preventing zero-review execution of new tools.
2.  **[#19374](https://github.com/QwenLM/qwen-code/pull/19374)**: **fix(channels): create GitHub and GitLab channels with group access disabled.** Addresses #16144 by ensuring new channels start with group policy set to "Disabled" instead of "Open."
3.  **[#19366](https://github.com/QwenLM/qwen-code/pull/19366)**: **fix(managed-agent): preserve large Hosted Hook inputs across durable recovery.** Fixes input truncation issues where large tool responses exceeded the 60 KiB limit, causing hosted turns to fail.
4.  **[#19354](https://github.com/QwenLM/qwen-code/pull/19354)**: **refactor(cli): remove headless's legacy agent loop.** Cleans up obsolete code as headless sessions have transitioned to the shared event-bus kernel default.
5.  **[#19350](https://github.com/QwenLM/qwen-code/pull/19350)**: **perf(core): persist bounded cross-process transcript index cache.** Introduces a bounded, versioned, on-disk cache so `qwen serve` daemons and workspace children share transcript indexes without protocol changes.
6.  **[#19344](https://github.com/QwenLM/qwen-code/pull/19344)**: **chore(serve): bound reconcile ledger reads, remove unused sync reader.** Completes hardening items from PR #19326, ensuring all daemon ledger readers are memory-bounded and removing unsafe synchronous readers.
7.  **[#19361](https://github.com/QwenLM/qwen-code/pull/19361)**: **feat(serve): let create_sub_session run on a linked daemon.** Enables models to run `create_sub_session` on a linked `qwen serve` daemon, facilitating distributed workflows.
8.  **[#19356](https://github.com/QwenLM/qwen-code/pull/19356)**: **feat(ci): support remote SSH Docker control for ephemeral runner manager.** Allows disposable container runners to operate a remote Docker daemon over SSH from a trusted control machine.
9.  **[#19353](https://github.com/QwenLM/qwen-code/pull/19353)**: **perf(cli): migrate 157 CLI production files off core root barrel.** Migrates 154 CLI files to import directly from defining core subpaths, shrinking the legacy ESLint allowlist significantly.
10. **[#19322](https://github.com/QwenLM/qwen-code/pull/19322)**: **feat(core): admit web_search and web_fetch in the tool execution sandbox.** Admits built-in web search/fetch tools in the Linux sandbox runtime so sandboxed sessions retain the search agent.
11. **[#19370](https://github.com/QwenLM/qwen-code/pull/19370)**: **fix(web-shell): keep manual tool toggles and guard host file opens.** Closes behavioral gaps in the Web Shell regarding lock flips clearing user toggles and host file access.
12. **[#19368](https://github.com/QwenLM/qwen-code/pull/19368)**: **perf(core): optimize ledger hot path and pin afterMs recheck.** Optimizes the Rust token ledger aggregation path, replacing double lookups with single-lookup zero-clone paths.
13. **[#18973](https://github.com/QwenLM/qwen-code/pull/18973)**: **feat(mods): let Mods read the session's messages and identity.** Lets Mods access `$.session.messages()` and `$.session.identity()` across all host environments.
14. **[#19179](https://github.com/QwenLM/qwen-code/pull/19179)**: **fix(core): Purge AUTO-mode stashed allow rules on persistent rule removal.** Fixes the removal of persistent allow rules in AUTO mode to prevent stale rules from persisting after deletion.
15. **[#19257](https://github.com/QwenLM/qwen-code/pull/19257)**: **fix(serve): bound permission waits on unattached sub-sessions.** Adds an opt-in timeout bound for permissions requested by unattached non-person-initiated sub-sessions.
16. **[#19358](https://github.com/QwenLM/qwen-code/pull/19358)**: **fix(vscode): bound the Node resolver sweep with one probe budget.** Bounds the PATH sweep for Node resolution with a 6s aggregate deadline per sweep.
17. **[#19072](https://github.com/QwenLM/qwen-code/pull/19072)**: **fix(core): run a visible tool when tool_call is given its arguments.** Ensures that when a model calls `tool_call` with existing arguments, the tool runs visibly in the same turn.
18. **[#18526](https://github.com/QwenLM/qwen-code/pull/18526)**: **feat(extensions): support single-store multi-version workspace extensions.** Allows different workspaces to install different versions of the same extension name.
19. **[#19376](https://github.com/QwenLM/qwen-code/pull/19376)**: **ci(release): authenticate Aliyun OSS release syncs via OIDC.** Migrates production release syncs from static AccessKey secrets to GitHub Actions OIDC federation.
20. **[#19373](https://github.com/QwenLM/qwen-code/pull/19373)**: **test(core): run subagent tool-step tests through the agent loop.** Updates legacy unit tests to run through the shared agent loop instead of the deleted legacy path.

## 5. Feature Request Trends

Analysis of the latest issue queue reveals a strong momentum in three distinct areas:

*   **Web Shell Usability:** There is a clear demand for richer interactive features within the Web Shell interface. The top feature request (#19378) asks for "Explain selection" and "Branch from selection" capabilities, while ongoing security fixes (#16144, #19374) indicate the interface is a frequent attack surface that needs both functionality and hardening.
*   **Managed Agent Stability & Recovery:** A significant portion of recent activity focuses on the resilience of hosted and sub-sessions. PRs like #19366 (preserving large inputs) and #19257 (bounding permission waits) target the "resident dispatch backlog" and "unattached permission" issues highlighted in issue #19232. The community is prioritizing reliability over raw feature velocity for agent-based workflows.
*   **Sandbox and Tooling Permissions:** There is consistent work on refining the boundaries of sandboxed execution and tool access. Recent PRs admit `web_search`/`web_fetch` into sandboxes (#19322) and tighten Node resolver budgets (#19358), suggesting a trend toward more granular, secure-by-default tool execution profiles.

## 6. Developer Pain Points

*   **Flaky Test Reliability:** The presence of deflake tasks (#19375) and recurring CI failures in E2E and Managed Agent gates (#18342, #18258) indicates that the test suite is unstable on the `main` branch. Developers are spending significant effort stabilizing tests rather than building features.
*   **Security Model Confusion:** The spate of P1 security issues (#17854, #16144) reveals that the trust and access control models—particularly for AUTO mode and Web Shell channels—are poorly understood or implemented. Users are frustrated by the discrepancy between documented defaults (group access disabled) and actual behavior (channels open to anyone).
*   **Large Input Truncation:** The "large Hosted Hook inputs" bug (#19363/#19366) highlights a low-level serialization limit (60 KiB) that breaks complex tool outputs. This is a recurring pain point for developers running rich, multilingual skills or large data responses within hosted agents.
*   **CI/CD Secrets Management:** The migration of Aliyun OSS syncs to OIDC (#19376) reflects a broader industry shift away from long-lived static secrets. While necessary, this migration requires careful orchestration to avoid breaking release pipelines.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

Here is the DeepSeek TUI community digest for 2026-12-07.

### 1. Today's Highlights
The Codewhale project continues its rapid iteration cycle, releasing 35+ PRs and 4 new issues in the last 24 hours. The most significant activity centers on **infrastructure stability**, with a nightly security sweep failing due to missing tokens and numerous closed PRs refining the engine’s sub-agent coordination and MCP tool handling. Concurrently, the team is making substantial progress on **internationalization**, closing two Chinese-language documentation PRs and addressing persistent CJK display-width bugs in the TUI components.

### 2. Releases
No new versions were published in the last 24 hours.

### 3. Hot Issues (Noteworthy Items)
*   **#7728 [CLOSED]** **CJK Display-Width Alignment Fix**: A critical TUI fix addressing column drift and truncation bugs in the approval card, fleet roster, phase strip, and skills manager. It resolves the core issue where the terminal assumed 1 Unicode scalar = 1 cell, essential for proper Chinese/Japanese/Korean rendering.
*   **#7722 [OPEN]** **Security Sweep Failures**: The nightly security scan could not read alert lists because `GITHUB_CODEWHALE_SECURITY_PAT` is not provisioned. This highlights a gap in the CI/CD security posture, leaving the team unaware of the actual count of open Dependabot alerts.
*   **#7721 [OPEN]** **MFJS Wire Whitelist Policy**: The `ALLOWED_KEYWORDS` schema still carries restricted keywords (`$id`, `anyOf`, `title`, etc.) outside the published contract. This poses a potential policy compliance risk for the Moonshot/Kimi MFJS wire.
*   **#7724 [OPEN]** **Repository Boundary Documentation**: A documentation request to clarify the boundaries between the public Codewhale repository and frontend/desktop surfaces to reduce contributor confusion.
*   **#7727 [CLOSED]** *(Implicit context)*: While not listed in the last 24h, the merge of #7728 follows up on #6804, indicating an ongoing effort to fix terminal rendering bugs that have persisted through multiple release cycles.

### 4. Key PR Progress
*   **#7733 [CLOSED]** **MCP Read-Helper Unification**: Refactored the MCP read-helper name lists into a single shared constant (`MCP_READ_HELPER_TOOLS`) and added an `is_mcp_read_helper` utility in `crates/engine/src/mcp.rs`, streamlining discovery logic.
*   **#7731 [CLOSED]** **Shell UTF-8 Decoding**: Completed the persistent UTF-8 state decoder for raw shell deltas and tails, fixing tail-alignment and single-cutoff issues across poll cycles.
*   **#7730 [CLOSED]** **Terminal Error Classification**: Introduced a `TurnErrorSource` enum (`Model` vs `Runtime`) to classify terminal turn errors, latching the classification onto the turn state for better debugging.
*   **#7726 [CLOSED]** **Chinese Documentation Translation**: Merged Simplified Chinese translations for `PLUGIN_PROVIDERS.md` and `SKILL_EVALUATION.md`, adding the `阅读简体中文版` banner to the docs.
*   **#7712 [CLOSED]** **Schema-less MCP Tools**: Fixed `McpPool::to_api_tools` to replace JSON-null input schemas with `{"type":"object"}`, ensuring schema-less MCP tools reach provider lanes with a valid object schema.
*   **#7711 [CLOSED]** **XAI Chat Lane Unions**: Fixed the xAI chat lane to preserve root unions of object branches, preventing tool projection errors when input schemas are `oneOf`/`anyOf` unions.
*   **#7710 [CLOSED]** **Kimi Digit-Led Tool Names**: Implemented a wire-ownership prefix (`_`) for digit-led tool names in the Moonshot/Kimi chat lane, with a corresponding resolution layer on the dispatch side.
*   **#7709 [CLOSED]** **Moonshot K3.1 Family Recognition**: Updated vendor route predicates to recognize the `k3.1` family (`kimi-k3.1-pro`, `k3.1-pro`), fixing family matching for the newer model IDs.
*   **#7709 [CLOSED]** **(Duplicate Entry in source, corrected here)**: Focuses on vendor route recognition for Moonshot/Kimi models.
*   **#7713 [CLOSED]** **Config Host Matching Normalization**: Normalized exact-route host matching to trim all trailing slashes (`trim_end_matches('/')`), aligning with transport-layer behavior before dialing.

### 5. Feature Request Trends
The issue landscape reveals a strong focus on **polish and compatibility** rather than core feature expansion.
*   **CJK Localization & TUI Rendering**: There is a persistent demand for proper Unicode width handling. Issues #7728 and the ongoing work following #6804 indicate that CJK character rendering in the terminal is a recurring pain point that requires iterative fixes.
*   **Documentation & Onboarding**: A clear trend is the translation of technical documentation into Simplified Chinese (#7726, #7725) and the clarification of repository boundaries (#7724) to lower the barrier for external contributors.
*   **Security & Compliance**: The exposure of `ALLOWED_KEYWORDS` (#7721) and the failed security sweep (#7722) suggest that policy compliance and secure-by-default configurations are high priorities for the maintainers.

### 6. Developer Pain Points
*   **Unicode Terminal Width Assumptions**: The most frequent technical friction is the assumption that 1 Unicode character equals 1 terminal cell. This causes visible "column drift" and "over-truncation" in CJK environments, requiring specific width-aware logic in TUI components like the approval card and skills manager.
*   **Schema Sanitization Drift**: Developers face friction with the `ALLOWED_KEYWORDS` whitelist carrying keywords (`$id`, `minLength`, etc.) that violate the published MFJS wire contract, leading to potential policy violations or wire protocol errors.
*   **CI/CD Security Gaps**: The inability of the nightly security sweep to read alerts due to missing provisioned tokens (`GITHUB_CODEWHALE_SECURITY_PAT`) creates a "blind spot" in the repository's security posture, leaving maintainers unaware of critical Dependabot vulnerabilities.

</details>

<details>
<summary><strong>Grok Build</strong> — <a href="https://github.com/xai-org/grok-build">xai-org/grok-build</a></summary>

No activity in the last 24 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*