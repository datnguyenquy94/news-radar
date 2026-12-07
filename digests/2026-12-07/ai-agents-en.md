# OpenClaw Ecosystem Digest 2026-12-07

> Issues: 175 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-07 07:39 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [NanoBot](https://github.com/HKUDS/nanobot)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [NanoClaw](https://github.com/qwibitai/nanoclaw)
- [NullClaw](https://github.com/nullclaw/nullclaw)
- [IronClaw](https://github.com/nearai/ironclaw)
- [LobsterAI](https://github.com/netease-youdao/LobsterAI)
- [Moltis](https://github.com/moltis-org/moltis)
- [CoPaw](https://github.com/agentscope-ai/CoPaw)
- [ZeptoClaw](https://github.com/qhkm/zeptoclaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

### 1. Today's Overview
OpenClaw (github.com/openclaw/openclaw) is experiencing a surge in activity with 175 issues and 500 PRs updated in the last 24 hours. The project is currently in a "post-release stabilization" phase following the v2026.12.4 launch, with a high volume of hotfixes targeting stability and startup regressions. The volume of work suggests a maturing codebase where new features are being iterated upon rapidly, but infrastructure and reliability remain the primary focus of community attention.

### 2. Releases
**v2026.12.4** was released recently, introducing key improvements in session safety and permissions.
*   **Highlights:** "Safer restart recovery in shared chats" prevents unintended access resumption if the original requester is absent. "Model permissions apply beyond chat" expands policy enforcement.
*   **Breaking Changes/Migration:** Users upgrading from v2026.11.10 or earlier are encountering significant startup stalls and "post-ready" freezes (see Bugs & Stability section), indicating a difficult migration path for some environments.

### 3. Project Progress
In the last 24 hours, **500 PRs** were processed, with 242 merged or closed and 258 remaining open.
*   **Merged Fixes:** A significant cluster of PRs focused on immediate bug fixes, including `#214583` (guide on finishing older Gateway upgrades) and `#214595` (preventing update rollbacks at startup).
*   **Feature Advancement:** Progress was made on agent compaction (`#214604` - compacting idle sessions) and browser session isolation (`#214596` - preventing session hijacking).
*   **Infrastructure:** PRs like `#214608` (Windows Git installer Node setup) and `#214613` (restoring scheduled CI checks) indicate efforts to improve the developer and ops experience.

### 4. Community Hot Topics
The most discussed issues and PRs reveal a community focused on reliability and compatibility:
*   **Issue #214513** (4 comments): A critical Windows 11 freeze immediately after `post-ready`, rendering `doctor` and `update` commands unreachable.
*   **Issue #214457** (2 comments): Gateway crash-loops on cold start due to main-thread stalls when loading large config files.
*   **PR #214596** (0 comments): A fix for browser session hijacking, addressing a core UX friction point for subagent workflows.
*   **PR #214581** (0 comments): A performance improvement reducing network round-trips during device startup.

### 5. Bugs & Stability
Stability is the dominant concern in the issue queue today, with several P0/P1 crashes and freezes reported:
*   **Critical Freeze (#214513):** Windows 11 gateways freeze in `post-ready` state, blocking all management commands. This is currently the most urgent stability blocker.
*   **Crash-Loop (#214457):** Cold startup stalls on large `openclaw.json` configs, exceeding the 300s recovery window and triggering SIGKILL.
*   **Regression (#214565):** The `/reset` command leaves legacy main sessions unusable due to transcript position constraint violations.
*   **Update Blockade (#205202):** The update doctor fails with legacy migration errors, blocking users from moving to newer releases.

### 6. Feature Requests & Roadmap Signals
Feature requests are tightly coupled to the stability fixes. Key signals include:
*   **Context Budgeting (#150238):** A request for a supported context budget/skip policy for "Skill Workshop Experience Review" to handle oversized sessions, suggesting a need for token management tools.
*   **Independent Command Streaming (#157614):** Users want the ability to separate command text budgets from human-readable activity commentary.
*   **Browser Tab Management (#203398):** A request to cap/sweep subagent browser tabs during sessions, addressing resource leakage.

### 7. User Feedback Summary
User feedback, reflected in issue titles and reactions, centers on three pain points:
*   **Startup Latency & Freezes:** The most pervasive complaint is the significant slowdown in startup times and the system freezing in "ready" or "post-ready" states, particularly on Windows and macOS.
*   **Update Friction:** Users report being blocked from updating due to legacy migration failures or being forced into rollbacks that break their sessions.
*   **Session State Leakage:** Concerns about memory fallout leaking to external channels and issues with shared-state leases in multi-user environments.

### 8. Backlog Watch
These long-standing or critically important items need maintainer triage:
*   **Issue #168955:** A startup regression where gateway ready time doubled from ~410s to ~1030s (Windows), with `sidecars.control-ui-assets` blocking 477s. High comment count (24) indicates deep investigation is needed.
*   **Issue #161378:** A severe Gateway/SQLite regression across 2026.8→2026.9 that forced a rollback to LTS. Despite being "closed" in the UI, it remains a critical reference for current stability bugs.
*   **PR #214518:** Routing Git stable/beta switches through releases, which is currently "waiting on author" and blocks channel management for power users.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: Personal AI Assistant & Agent Open-Source Ecosystem
*Generated 2026-12-07*

## 1. Ecosystem Overview
The personal AI assistant and agent open-source ecosystem in December 2026 presents a fragmented but active landscape. Projects range from mature, high-velocity cores like OpenClaw and ZeroClaw to niche, low-activity specialized tools like NullClaw and IronClaw. The community is currently in a phase of significant infrastructure and reliability investment, with a notable split between those undergoing rapid feature iteration followed by stabilization (e.g., CoPaw, NanoBot) and those focused on security hardening and credential management (e.g., Moltis, ZeroClaw). While release cadence varies, the dominant trend across the ecosystem is the prioritization of bug fixes, dependency hygiene, and security hardening over new feature deployment, suggesting a maturing field moving toward production readiness.

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Releases (24h) | Health Score* |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 175 | 500 | v2026.12.4 | 🔴 Critical (Stability Crisis) |
| **ZeroClaw** | 14 | 50 | None | 🟡 High Activity (Refactoring) |
| **CoPaw** | 18 | 33 | v2.3.1-beta.2 | 🟡 High Activity (Stabilizing) |
| **NanoBot** | 4 | 39 | None | 🟢 Healthy (Refinement) |
| **Hermes Agent** | 28 | 50 | v0.22.7 (Sep) | 🟡 Moderate (Gateway Bugs) |
| **PicoClaw** | 4 | 3 | None | 🟡 Moderate (Maintenance Fork) |
| **NanoClaw** | 2 | 6 | None | 🟢 Healthy (Onboarding Fix) |
| **NullClaw** | 0 | 1 | None | 🟢 Stable (Mature) |
| **IronClaw** | 1 | 0 | None | 🟢 Stable (Maintenance) |
| **LobsterAI** | 1 | 4 | None | 🟡 Moderate (Session Bugs) |
| **Moltis** | 4 | 14 | None | 🟡 Moderate (Security Hardening) |

*\*Health Score is a qualitative assessment based on issue severity, PR velocity, and release stability.*

## 3. OpenClaw's Position
OpenClaw dominates the ecosystem as the primary reference point, characterized by extreme activity volume (500 PRs/24h) but currently suffering from a "post-release stabilization" crisis. **Advantages vs. Peers:** It possesses the deepest feature set and largest community, serving as the de facto standard for agent workflows. **Technical Approach Differences:** Unlike peers focusing on specific niches (e.g., NanoBot's WebUI, ZeroClaw's credentials), OpenClaw is a comprehensive core attempting to manage session safety, permissions, and cross-platform stability simultaneously. **Community Size:** Its issue and PR counts dwarf other projects, indicating a massive user base, but this volume correlates with the current "Critical" health score due to the sheer volume of hotfixes required following the v2026.12.4 launch.

## 4. Shared Technical Focus Areas
Several critical requirements emerge across the ecosystem, mapping to specific projects:
*   **Credential & Access Scoping:** A pervasive need for fine-grained permissions is seen in **ZeroClaw** (RFC #12422, scoped catalog credentials), **Moltis** (API-key scope authorization, PR #1342), and **IronClaw** (OpenAny provider integration request). This signals a industry-wide shift toward preventing credential leakage and sandbox escapes.
*   **Session & State Management:** Issues regarding session continuity, restart recovery, and transcript management are central to **OpenClaw** (post-ready freezes, /reset command issues), **CoPaw** (graceful reload failures, Windows path corruption), and **NanoClaw** (`.env` configuration reading).
*   **Stability & Reliability:** The "post-release stabilization" phase is a shared pain point, observed in **OpenClaw** (critical Windows freezes), **Hermes Agent** (gateway watchdog exits, lingering processes), and **LobsterAI** (session reconciling errors blocking desktop interaction).

## 5. Differentiation Analysis

| Dimension | OpenClaw | ZeroClaw | CoPaw | NanoBot | Hermes Agent |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Focus** | Comprehensive core stability & features | Credential scoping & Goal execution | Browser-based agent orchestration | Lightweight TUI/WebUI polish | Desktop shell & Gateway reliability |
| **Target User** | Power users, infrastructure teams | Security-conscious developers, agent builders | LLM developers, AI workflow builders | End-users seeking refined UX | Power users, system administrators |
| **Architecture** | Monolithic core with high plugin surface | Modular, Rust-focused, credential-centric | Console-first, remote-access oriented | TUI-centric, provider-agnostic | Desktop agent with Mattermost/Telegram parity |
| **Release Strategy** | Frequent (daily/hotfixes) | Master-branch development | Beta cycle with infrastructure focus | Active Sunday dev cycles | Less frequent, stability-led |

## 6. Community Momentum & Maturity
The ecosystem splits into distinct activity tiers:
*   **Rapidly Iterating (High Velocity/High Risk):** **OpenClaw** and **ZeroClaw** exhibit the highest PR throughput but operate under significant instability pressure. OpenClaw is in a precarious "post-release" phase, while ZeroClaw is deep in a security-focused refactoring phase.
*   **Stabilizing (Moderate Velocity/High Polish):** **CoPaw**, **NanoBot**, and **Moltis** show robust merge rates (33, 39, 14 PRs) focused on polishing existing functionality, fixing UI polish, and hardening security protocols. They represent the "mature refinement" phase of the cycle.
*   **Stable/Low Activity:** **NullClaw**, **IronClaw**, and **PicoClaw** maintain minimal activity, indicating mature, stable codebases or projects in maintenance mode/forks. Their low velocity is a sign of technical stability, though it may indicate reduced community engagement.

## 7. Trend Signals
Extracted from community feedback and issue activity, several industry trends emerge for AI agent developers:
*   **The "Post-Release" Crisis:** The high volume of hotfixes in OpenClaw and Hermes Agent underscores a industry-wide challenge: rapid feature deployment often introduces regressions in session safety and startup reliability, particularly on Windows and macOS.
*   **Security as a Prerequisite:** The concurrent focus on credential scoping (ZeroClaw, Moltis) and SSRF/SSRF guards indicates that "production-readiness" is increasingly defined by fine-grained access control rather than feature count.
*   **Onboarding Friction:** Issues in **NanoClaw** (#4641/.env reading) and **CoPaw** (#9108/OAuth token failures) reveal that first-time user experience and configuration persistence are critical bottlenecks for adoption, often outweighing core agent capabilities.
*   **Infrastructure-First Roadmap:** A shift is evident where projects are investing in dependency updates, CI stability (Moltis PR #1345), and native brokers (ZeroClaw #12438 Rust SSH) before expanding feature sets, suggesting the ecosystem is stabilizing its foundation for the next wave of agent complexity.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

### 1. Today's Overview
NanoBot maintains a robust development pace for a December 7th Sunday, recording 43 total interactions (4 Issues + 39 PRs) in the last 24 hours. The project is currently in an active stabilization phase, with the majority of activity focused on WebUI refinements and bug fixes rather than new feature sets. Despite the weekend timing, the merge rate is exceptionally high (36/39 PRs), indicating a dedicated maintainer cycle squashing the backlog prior to year-end. No new releases were published today, suggesting the team is prioritizing in-progress PRs over version tagging.

### 2. Releases
No new releases were tagged today. The project remains on its most recent release train, with development focus firmly on the Pull Request pipeline. Users should expect the next release to incorporate the bulk of today's merged fixes, particularly those addressing WebUI polish and model provider stability.

### 3. Project Progress
A significant 36 PRs were merged or closed today, marking a high-velocity cleanup day. Key advancements include:
*   **WebUI Polish:** The backdrop blur issue in the subagent drawer was restored (`#7043`), and sidebar drop shadow clipping was fixed (`#7041`), improving the "Liquid Glass" aesthetic consistency.
*   **Model & Provider Stability:** Several critical fixes were merged addressing authentication and loading flows (`#7003`, `#7006`), specifically resolving misleading "not configured" errors and improving feedback for disconnect scenarios.
*   **TUI Enhancements:** The ability to edit previous messages with a double Escape keypress was added to the TUI (`#7001`), improving power-user workflows.
*   **Search & Navigation:** Features for searching persisted conversation text and jumping to matching messages (`#7044`) and removing per-message chat mention limits (`#7031`) were completed, enhancing information retrieval in long-running chats.

### 4. Community Hot Topics
The most discussed items today reflect a mix of bug reporting and feature delivery:
*   **#7030 [OPEN]**: A UI tooltip bug where hovering adjacent top-bar buttons shows stale tooltips. This is the most commented open issue (1 comment) and highlights a polish pain point in the desktop WebUI.
*   **#7033 [CLOSED]**: A "model talking to itself" bug was closed today. This high-impact stability issue, where the model loses context of self-referential loops, has been resolved, indicating effective maintainer triage.
*   **#7042 [OPEN]**: A new feature request to add a "Stop instance" button to settings, bridging the gap between restart and sign-out actions.
*   **#7037 [OPEN]**: A Slack threading edge case where context injection fires redundantly on the first reply, needing a maintainer fix for deduplication logic.

### 5. Bugs & Stability
Stability activity was dominated by fixes rather than new regressions:
*   **#7019 [OPEN]**: A critical compatibility bug where Groq requests fail if history contains `reasoning_content` from other providers. This is a provider-integration risk that requires a code fix to handle cross-provider history sanitization.
*   **#7033 [CLOSED]**: The "model @'s itself" bug was successfully closed, resolving repeated, unintended self-dialogue loops.
*   **#7037 [OPEN]**: A Slack threading redundancy issue where the context injection system fails to mark its attempt on the initial thread-creating message, potentially causing duplicate context injection on the first user reply.

### 6. Feature Requests & Roadmap Signals
Today’s open PRs and Issues signal several near-term roadmap directions:
*   **Navigation & Search:** The merge of `#7044` (search persisted text) and the removal of mention limits in `#7031` suggests a roadmap focus on "findability" within long-context conversations.
*   **User Control:** The new "Stop instance" feature (`#7042`) and the TUI double-Escape edit (`#7001`) indicate a push for granular user control over running sessions and message correction.
*   **Provider Flexibility:** The fixes around Groq and model setup validation (`#7003`, `#7006`) signal an effort to solidify multi-provider fallback strategies and error handling.

### 7. User Feedback Summary
User feedback today paints a picture of a project focused on **refined usability** and **cross-provider reliability**.
*   **Satisfaction:** The high volume of merged UI PRs (`#7041`, `#7043`, `#7024`) suggests users are receiving immediate value from visual polish and "Liquid Glass" consistency improvements.
*   **Dissatisfaction/Pain Points:** The persistent `reasoning_content` issue with Groq (`#7019`) represents a technical debt pain point for users mixing providers. Additionally, the tooltip staleness in `#7030` represents a minor but frustrating UX friction in the desktop interface.

### 8. Backlog Watch
Several items require maintainer attention to unblock contributors:
*   **#7030 [OPEN]**: The tooltip bug is simple to reproduce but may require a specific CSS/JS state reset fix. It is blocking smooth desktop navigation.
*   **#7037 [OPEN]**: The Slack thread context deduplication logic (`nanobot/channels/slack/runtime.py:656`) has a specific code path bug. A maintainer needs to review the `_thread_context_attempted` set logic to prevent redundant injections.
*   **#7019 [OPEN]**: The Groq `reasoning_content` crash is a blocker for users relying on Groq as a fallback model. A fix is needed to strip or handle this field before history is passed to the Groq endpoint.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent Project Digest
**Date:** 2026-12-07

## 1. Today's Overview
The Hermes Agent project wrapped up an intense day of development on 2026-12-07, merging 12 PRs and closing 5 issues while opening 28 new ones. Activity remained high with 50 total PR updates and a flurry of desktop redesign bug fixes. The project shows signs of steady progress with a backlog of UI/UX improvements and infrastructure stability work, though several critical gateway and session management bugs require immediate attention.

## 2. Releases
No new releases were published today. The latest stable build remains `v0.22.7+78.g1e208b2` (upstream `1e208b28`) from 2026-09-24. Users on older versions should note the absence of recent security or performance patches, though the active PR pipeline suggests a forthcoming release cycle.

## 3. Project Progress
Fifteen PRs were merged or closed today, spanning critical infrastructure and UI polish:
- **#165414** (Closed): Fixed local model context overflow caused by dense tokenizers post-compaction.
- **#165418** (Open/Active): Rectified desktop side-panel tab bar right-click behavior and link handling.
- **#165405** (Open/Active): Resolved Docker container UID restart scans that bloated startup times.
- **#165402** (Open/Active): Suppressed spurious `pnpm install out of sync` warnings in Docker images.
- **#165421** (Open/Active): Prevented history clean-up from deleting pinned chats and enabled server-side search.
- **#165409** (Open/Active): Fixed gateway profile restoration after update/restart under selected profiles.
- **#165412** (Open/Active): Addressed empty Connections categories, plugin screenshot viewer zoom drift, and plugin link routing.

Additional merges focused on Mattermost interactive layers, SVG artifact fixes, and desktop alignment refinements. The day’s work reflects a push toward stabilizing the redesigned desktop shell and improving developer/toolchain ergonomics.

## 4. Community Hot Topics
The most discussed items today centered on the desktop redesign and gateway reliability:
- **Issue #165417** (0 comments, 👍:0): Gateway watchdog exits (75) under memory starvation, blocking profile reconciliation—a critical stability concern for resource-constrained hosts.
- **Issue #165416** (0 comments, 👍:0): Post-teardown gateway processes that linger indefinitely, refusing supervised restarts for 15 minutes despite SIGTERM being ignored.
- **Issue #165378** (0 comments, 👍:0): Side panel tab bar right-click triggers menu that won't close, with links replacing the open tab.
- **Issue #165377** (0 comments, 👍:0): Zone menu offers "Hide" for the only visible chat tab, then blocks with "Last tab stays" warning.
- **PR #165412** (0 comments, 👍:0): Fixes for empty Connections categories, plugin screenshot zoom drift, and plugin link routing to the chat browser instead of external.

These items highlight community focus on polishing the new desktop interface and resolving gateway lifecycle bugs that impact daily usability.

## 5. Bugs & Stability
Today saw a surge in critical gateway and session bugs, many marked P2/P3 with zero comments but high visibility:
- **#165417** (P2): Watchdog exit (75) during memory starvation; loop blocked in profile reconcile stat, kills all child jobs. No fix PR yet.
- **#165416** (P2): Post-teardown gateway that never exits, owning the host; control socket never answers, blocking supervised starts for 15 minutes. No fix PR.
- **#165403** (P2): `reconcilePendingSubmissions` aborts queue projection when journal write fails due to storage quota, leaving in-memory state inconsistent.
- **#165403** also relates to **#158976** (P1, 15 comments): Settled gateway admission results never deleted, causing `state.db` to grow ~1 GB unboundedly.
- **#58226** (P2, 21 comments, 👍:11): Anthropic OAuth utilization scaling bug—low-usage accounts show 100% used despite actual 0–1% utilization. Actively discussed.

Fix PRs exist for several desktop UI bugs (#165418, #165412, #165421), but core gateway stability issues (#165417, #165416) lack immediate remedies and require maintainer triage.

## 6. Feature Requests & Roadmap Signals
Feature activity today was dominated by desktop polish and platform integrations:
- **PR #165395** (P3): Native Mattermost interactive layer—approval cards, model picker, clarify, and slash autocomplete for mobile users.
- **PR #164726** (P3): Opt-in native macOS screen sharing for local profiles, enabling `computer_use` observation and takeover for login, 2FA, and CAPTCHA.
- **PR #164992** (P3): Fold Inbox by job and mark folders read in one call to improve scheduled job result navigation.
- **Issue #64662** (P3, 6 comments): Proposal to allow `llm_execution` middleware to intentionally block provider execution, indicating developer interest in plugin middleware control.

Roadmap signals suggest the next release will emphasize desktop refinements, Mattermost parity with Telegram/Discord, and enhanced plugin middleware capabilities.

## 7. User Feedback Summary
Real-user pain points today fall into three clusters:
- **Gateway longevity**: Processes lingering after teardown, memory-starved watchdog exits, and runaway `state.db` growth (issues #165416, #165417, #158976).
- **Desktop UI regressions**: Empty Connection categories, broken plugin links, zoom/drift in screenshot viewers, and tab bar right-click anomalies (issues #165376–#165380, #165412).
- **OAuth/accounting inaccuracies**: Anthropic OAuth showing 100% usage for near-idle accounts (issue #58226), frustrating users who see no benefit from the integration.

Satisfaction is mixed: while the desktop redesign continues to iterate rapidly, stability bugs erode confidence in the new shell. The active PR merging rate suggests the team is responsive, but the backlog of critical gateway bugs may delay feature rollouts.

## 8. Backlog Watch
Several important items need maintainer attention:
- **#165417** & **#165416**: Gateway exit/kill bugs with zero comments but immediate impact on production reliability. No PRs opened; require triage and a fix strategy.
- **#158976** (15 comments): State DB growth from un-deleted admission results. Has discussion but no merged fix yet.
- **#58226** (21 comments, 👍:11): Anthropic OAuth scaling bug. Active thread; a root-cause fix in `agent/account_usage.py` is likely pending.
- **#165378** & **#165377**: Tab bar and zone menu bugs in the desktop redesign. Zero comments but affect daily driver workflows.
- **PR #165419**: Matrix cron retry logic after connection failures. Open but no comments; may need maintainer review to merge.

Maintainers should prioritize the gateway stability issues (#165417, #165416) and the Anthropic utilization bug (#58226) to restore user trust before the next release cycle.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Date:** 2026-12-07
**Source:** github.com/sipeed/picoclaw

## 1. Today's Overview
PicoClaw is currently in a transitional state. The repository has seen moderate activity over the last 24 hours, driven primarily by the closure of a large merge PR and the emergence of a critical maintenance fork. With 4 issues and 3 PRs updated recently, the project is experiencing a mix of bug fixes and community-driven maintenance shifts. The most significant signal is the active fork initiated by user `afjcjsbx`, indicating that the original repository is perceived as unmaintained despite ongoing community demand. This suggests a healthy but fragmenting ecosystem where the project's future maintenance likely depends on this fork.

## 2. Releases
No new releases were published today. The latest activity has been focused on issue resolution and PR merges rather than versioned releases. Users should expect continued use of the current stable build or the aforementioned fork for the most up-to-date features and fixes.

## 3. Project Progress
The most notable progress today is the merge of PR #1543, which consolidated fixes from five smaller open PRs (#1520, #1519, #1518, #1515, #1517). These merges touched diverse areas of the project, including Launcher Dockerfile configurations, documentation updates, and the restructuring of the cron service and commands. Additionally, PR #2810 was updated, signaling a sync with upstream/main and the forward-porting of customizations, specifically the reorganization of the agent loop and tool packages, which represents a significant internal architectural advancement.

## 4. Community Hot Topics
The community's attention is currently split between bug reports and the maintenance fork.
*   **Issue #3417** is the most talked-about topic, with 7 comments. User `afjcjsbx` announced the creation of an active fork (`afjcjsbx/picoclaw`) to ensure continued maintenance, as the original repository appears unmaintained. This highlights a strong community dependency on the tool and a willingness to take ownership of its future.
*   **Issue #3481** focuses on a feature request regarding exact-name calls to deferred MCP tools, reflecting users' efforts to build specialized voice assistants.
*   **PR #3471** proposes adding `llmtr` as an OpenAI-compatible provider, indicating a demand for broader LLM provider support.

## 5. Bugs & Stability
Stability concerns are the dominant theme in the issue tracker today, with three "stale" bugs reported on 2026-11-29 that were updated recently.
*   **Issue #3480** reports a critical failure in workspace and exec guards. Users found that the `restrict_to_workspace` guard does not apply to MCP tools, `edit_file`/`append_file` operations bypass isolation guards, and `exec` deny patterns fail when commands are quoted. This represents a significant security and safety regression.
*   **Issue #3479** details further workspace evasion techniques, including path siblings, symlinked directories, and `.git` pointer exploits.
*   **Severity:** These bugs strike at the core of PicoClaw's safety model. While no fix PRs were merged today, the recent activity in PR #1543 suggests the maintainers are actively addressing underlying code structure, which may pave the way for these security fixes.

## 6. Feature Requests & Roadmap Signals
Feature development is actively being requested and prototyped.
*   **Provider Expansion:** PR #3471 seeks to integrate `llmtr`, catering to users looking for alternative or specialized LLM hosting options.
*   **Tool Control:** Issue #3481 requests "exact-name calls" for deferred MCP tools, a feature likely driven by the voice assistant use case mentioned in the issue tracker. This suggests a roadmap trend toward more granular tool-call control and routing.

## 7. User Feedback Summary
User feedback reveals a project that is powerful but demanding of technical configuration. The primary pain points revolve around **safety guard bypasses** (Issues #3480 and #3479), which may deter new users or force advanced users to implement custom wrappers. Conversely, the community is highly engaged, as evidenced by the fork in Issue #3417. Users are leveraging PicoClaw for diverse purposes, from voice assistants on legacy hardware to general AI agent workflows, but they are increasingly concerned about the project's long-term maintainability and the robustness of its isolation features.

## 8. Backlog Watch
*   **Issue #3417 (Maintenance Fork):** Requires maintainer attention regarding policy on forks and whether official support will be extended to the forked version.
*   **Issue #3480 / #3479 (Security Guards):** These critical safety bugs have been open for a week with minimal comment resolution. They need prioritization to prevent potential agent misuse or security incidents.
*   **PR #3471 (llmtr Provider):** Awaiting maintainer review to expand provider compatibility.
*   **PR #3481 (Deferred Tool Calls):** Awaiting implementation to support the voice assistant workflow.

**Project Health Assessment:** The project is active but shows signs of maintenance strain. The community is stepping in to fill gaps (fork), but critical security bugs regarding workspace isolation remain unresolved. The architectural shifts in recent PRs are positive for long-term stability, but the immediate focus must shift to the guard exploits to maintain user trust.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw Project Digest
**Date:** 2026-12-07
**Project:** [NanoClaw](https://github.com/qwibitai/nanoclaw) (nanocoai/nanoclaw)

---

## 1. Today's Overview
NanoClaw exhibits moderate activity today with 6 Pull Requests merged or closed and 2 new Issues opened, alongside routine dependency updates. The project appears to be in active maintenance mode, primarily focusing on dependency management and configuration improvements. However, two critical user-facing bugs reported in the last 24 hours regarding `onecli` error handling and `.env` configuration suggest areas requiring urgent maintainer attention. The overall health indicator is positive due to the consistent PR flow, but the recent Issue surge highlights potential stability and usability debt.

## 2. Releases
No new releases were published today. The repository has no tagged releases in the observed period, indicating the project may be in active development or the release process is managed separately from the daily commit/PR cycle.

## 3. Project Progress
Six Pull Requests were processed today, all categorized as dependency or repository maintenance chores. Four PRs (4645, 4644, 4643, 4595) updated dev dependencies including `@types/node`, `typescript-eslint`, `vite`, `cron-parser`, and GitHub Actions workflows. Two PRs were closed: #4609 updated `typescript-eslint` and `vitest`, while #4606 updated `@types/bun` in the agent-runner directory. No new features or bug fixes were merged today; the activity is purely infrastructural, keeping the dependency chain current.

## 4. Community Hot Topics
The most discussed items are the two newly opened Issues from 2026-12-06, both authored by FlorianHeigl and receiving zero comments or reactions currently.

*   **[Issue #4642](https://github.com/ nanocoai/nanoclaw/issues/4642)**: Reports a bug where *any* error from `onecli` during first launch is incorrectly classified as a "default password error," regardless of the actual error message. This suggests a flaw in error type checking or propagation logic within the CLI tool.
*   **[Issue #4641](https://github.com/ nanocoai/nanoclaw/issues/4641)**: Requests that the setup/first-launch process read environment variables (specifically `NANOCLAW_DEFAULT_MODEL` and base URLs) from a `.env` file to prefill dialogs, avoiding repetitive manual entry even when the file is sourced.

**Analysis**: The simultaneous appearance of these Issues indicates a user onboarding friction point. Users are encountering error messages that are misleading (Issue #4642) and a setup flow that ignores their configuration (Issue #4641). The lack of community interaction (0 comments) suggests these are early reports or niche pain points, but they represent significant usability barriers for new adopters.

## 5. Bugs & Stability
Two bugs were reported today, both classified as `[kind/bug]` and `[triage/unresolved]`.

*   **#4642 (Critical/High Severity)**: The error handling/propagation issue in `onecli` is the more severe of the two. If users encounter *any* error on first launch (e.g., API connectivity, configuration errors), they are met with a generic "default password" message. This masks the root cause and prevents debugging. No fix PR exists yet; the issue is awaiting triage.
*   **#4641 (Medium Severity)**: The failure to read `.env` during setup is a usability/regression bug. While not a crash, it degrades the user experience by forcing re-entry of configuration, likely leading to user frustration or abandoned setup sessions.

**Stability Status**: Stable regarding codebase changes (no breaking changes merged), but unstable regarding user onboarding and error reporting.

## 6. Feature Requests & Roadmap Signals
The feature request in **[Issue #4641](https://github.com/ nanocoai/nanoclaw/issues/4641)** is the primary roadmap signal. The user explicitly asks for `.env` integration during setup to prefill model and URL configurations. This aligns with standard modern AI assistant deployment practices where environment-based configuration is expected. If the maintainers prioritize onboarding improvements, this feature (or a variant addressing the `onecli` errors mentioned in #4642) is a strong candidate for the next minor version or patch.

## 7. User Feedback Summary
User feedback, though limited in volume (2 Issues, 0 comments), reveals two distinct pain points:
1.  **Configuration Friction**: The setup process is not "remembering" user preferences or respecting existing `.env` files. This creates a "start from scratch" feeling every time.
2.  **Misleading Error Messages**: The `onecli` error mapping is too aggressive or incorrect, leading to confusion about why a launch failed.

The satisfaction level is currently mixed/negative for new users attempting initial configuration, while existing users performing routine updates (dependency bumps) likely remain satisfied.

## 8. Backlog Watch
Several items warrant attention from maintainers or contributors:

*   **#4642 & #4641 (New, High Priority)**: Both opened yesterday. These should be triaged immediately to prevent user drop-off during the critical first-launch experience.
*   **Dependency Update Hygiene**: The volume of Dependabot PRs (6 today) shows a healthy, actively maintained dependency strategy. However, the project relies heavily on automated updates for dev dependencies (`@types/*`, `typescript-eslint`). Maintainers should ensure these updates do not introduce breaking changes to the TypeScript configuration or build pipeline.
*   **Long-term Backlog**: While no ancient issues are visible in the 24-hour snapshot, the project's issue count is currently low. A review of closed vs. open issues over a longer horizon would be needed to assess if technical debt is accumulating beneath the dependency updates.

---

**Project Health Assessment**: **Healthy/Active**. The project maintains a steady cadence of dependency updates and has a responsive (though currently quiet) issue tracker. The primary risk area is the onboarding/user experience flow, as highlighted by the two new bugs. Immediate focus should be on resolving the `onecli` error mapping and `.env` configuration reading to improve the first-time user experience.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw Project Digest
**Date:** 2026-12-07

## 1. Today's Overview
NullClaw continues its trajectory as a stable, low-activity personal AI assistant project. Today's metrics reflect a quiet day in development, with zero issues updated and no new releases pushed. The solitary point of activity is an open Pull Request, suggesting the project maintainers are in a phase of refinement or awaiting contributions rather than aggressive feature development. The project health appears sound, with no critical alarms triggered by the day's data, though the lack of recent issue activity may indicate a need for better triage or community engagement to surface latent bugs.

## 2. Releases
No new releases were published today. The project remains on its current stable version. Given the absence of a recent release cycle, users are advised to check the repository's release page for the latest tagged version if they require the most up-to-date features or security patches.

## 3. Project Progress
The most significant development today is the update to Pull Request #1091. This PR adds **Keenable** as a new `web_search` provider. The contribution is notable for its user-friendly approach: it supports a free public endpoint without requiring an API key for basic functionality, while optionally accepting a `KEENABLE_API_KEY` for access to premium features. This integration advances the project's web search capabilities and expands the tool's utility for users seeking alternative search APIs.

## 4. Community Hot Topics
The community's focus today is firmly centered on the Keenable integration (PR #1091). With no open issues to discuss, this PR represents the primary pulse of current community interest. The underlying need being addressed is the desire for accessible, no-cost web search integration within the AI assistant. The fact that the provider defaults to a free public API key-less mode suggests a strong user demand for immediate, out-of-the-box functionality without financial barriers.

## 5. Bugs & Stability
There are currently no bugs, crashes, or regressions reported in the last 24 hours. The issue queue is effectively empty, and no crash reports or stability concerns have been logged. This contributes to a perception of a stable codebase. However, the absence of reported bugs could also mean that the user base is quiet or that the project is in a mature state where major instabilities have been resolved.

## 6. Feature Requests & Roadmap Signals
While no new feature requests were formally opened today, the merged/updated PR #1091 signals a roadmap direction focused on expanding the integrations of the `web_search` tool. The addition of Keenable suggests a strategy of adding lightweight, free-tier providers to broaden the assistant's search capabilities. Users can reasonably predict that future updates may continue to prioritize "zero-configuration" or free-tier integrations to lower the barrier to entry for new users.

## 7. User Feedback Summary
User feedback today is non-existent in the issue tracker, but the activity surrounding PR #1091 provides the primary signal. The feedback implicit in this PR is positive regarding usability; the decision to support a key-less public endpoint is likely to be well-received by the user base. It indicates that the community values ease of setup and immediate functionality. The lack of negative feedback in the issue queue suggests general satisfaction with the current state of the assistant, or perhaps a silence born from a lack of major recent changes.

## 8. Backlog Watch
The project backlog is currently clear of open issues, which is a healthy sign. However, the single open PR (#1091) has been open since November 3rd, 2026, and has not yet been merged. While the lack of comments suggests it may be straightforward, the duration it has spent in "open" status without resolution is a minor backlog item worth watching. Maintainers should ensure this PR receives a final review and merge to close the loop on this community contribution.

***

**Data Source:** GitHub API for `nullclaw/nullclaw` (Issues: 0 updated, PRs: 1 updated, Releases: 0)

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

### IronClaw Project Digest
**Date:** 2026-12-07
**Source:** [github.com/nearai/ironclaw](https://github.com/nearai/ironclaw)

---

#### 1. Today's Overview
The IronClaw project exhibited minimal activity on 2026-12-07, with only a single issue update recorded in the last 24 hours. The repository is currently in a stable state, characterized by a low velocity of development and no new releases. The solitary activity centers on a feature request to integrate a new LLM provider, suggesting the project is in a maintenance or consolidation phase rather than active feature expansion. Overall project health appears steady, with community attention focused on extending compatibility rather than addressing critical defects.

#### 2. Releases
No new releases were published today. The project maintains its latest stable version without updates. No breaking changes or migration notes are applicable at this time.

#### 3. Project Progress
No Pull Requests were merged or closed today. The merge activity remains stagnant, with the open pull request count standing at zero. Consequently, no new features or bug fixes were integrated into the codebase during this period.

#### 4. Community Hot Topics
The most significant community interaction is Issue #8176, titled "[OPEN] feat: add OpenAny as a built-in OpenAI-compatible LLM provider." Created and updated on 2026-12-06, this issue currently holds zero comments and zero reactions. The request seeks to add OpenAny—a Business-to-Agent (B2A) Gateway facilitating connections between AI agents and models, data APIs, and tools—as a first-class entry in the built-in provider catalog alongside io.net, Together, and MiniMax. This highlights a user need for expanded LLM provider compatibility and integration ease.

#### 5. Bugs & Stability
No bugs, crashes, or regressions were reported today. The issue landscape is clean regarding new defect reports, contributing to the project's perceived stability. There are no associated Pull Requests indicated for fixes, suggesting the current codebase is functioning as expected or pending attention on other fronts.

#### 6. Feature Requests & Roadmap Signals
Beyond the OpenAny integration request, the project shows no other active feature requests in the immediate 24-hour window. The roadmap signal points toward enhancing the LLM provider ecosystem, specifically supporting OpenAny's infrastructure. This type of integration typically aligns with the project's trajectory of broadening compatibility with emerging AI infrastructure providers.

#### 7. User Feedback Summary
User feedback, as reflected in the single active issue, indicates a demand for broader LLM provider support. The request for OpenAny integration suggests users are seeking tools that simplify agent-to-model connections and API access. There are no expressed dissatisfactions or pain points regarding stability or performance in the current data set, implying a satisfactory baseline experience for the user base.

#### 8. Backlog Watch
A key item requiring maintainer attention is Issue #8176. Despite being created recently, it has not yet attracted community discussion or maintainer response. As the sole open issue, it represents the primary backlog item. Maintainers may want to prioritize triaging this request to determine integration feasibility and roadmap placement.

---
*Data reflects the state of github.com/nearai/ironclaw as of 2026-12-07. All links direct to the GitHub repository.*

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

### LobsterAI Project Digest
**Date:** 2026-12-07

#### 1. Today's Overview
The LobsterAI project shows moderate daily activity with 4 PRs merged or closed and 1 new issue reported in the last 24 hours. The project appears to be in a stabilization phase, focusing on refining desktop session handling and compaction logic. However, a critical user-facing bug regarding plugin-injected context and session reconciling remains open, indicating underlying architectural tensions between the desktop interface and plugin systems. The absence of new releases suggests the maintainers are prioritizing bug fixes and internal quality improvements over new feature deployment.

#### 2. Releases
No new releases were published today. The latest release history is currently unavailable.

#### 3. Project Progress
Four Pull Requests were closed or merged today, focusing on system stability and data handling:
*   **PR #3310**: Fixed compaction to resume interrupted summaries from saved chunks, improving reliability for long-context summarization tasks.
*   **PR #3308**: Fixed an issue where the "dsh" (desktop session handler) would pause repeated edits that make no progress, preventing infinite loops of model calls when target text changes or is repeatedly undone.
*   **PR #3309**: A standard status update/merge associated with the author "liuzhq/2026.12.4".

#### 4. Community Hot Topics
The most significant community activity surrounds **Issue #3306** and **PR #3307**, both reported/created by the `dcn-autotest-team` on 2026-12-06.
*   **Issue #3306** details a bug where desktop sessions can only send one message before failing with a "reconciling" status error.
*   **PR #3307** attempts to fix the root cause: plugin-injected context (from the internal Cordis plugin) enters the session log as `user/message` rows without an `rpcId`. The `inspectRemoteTurn()` function does not recognize this format, causing valid completed rounds to be misclassified as `sharedTurn` + `foreignInput`, thereby breaking the turn attribution logic.
*   **Analysis**: This highlights a friction point between the core session reconciliation engine and the plugin architecture. The community needs a solution that allows plugin context to be recognized without breaking the "single message per turn" contract.

#### 5. Bugs & Stability
*   **Critical**: **Issue #3306** – "每条会话只能成功发送第一条消息" (Each session can only successfully send the first message). The error `Blocked by pending recovery { action: 'submit', runStatus: 'reconciling' }` is blocking further desktop interaction. A fix PR exists (#3307), but it is currently open.
*   **Medium**: **PR #3308** addressed a stability regression regarding repeated edits, which could have caused resource exhaustion or infinite retries.

#### 6. Feature Requests & Roadmap Signals
No new feature requests or roadmap signals were identified in the 24-hour data. The focus remains on operational fixes (compaction, session reconciling) rather than capability expansion.

#### 7. User Feedback Summary
Users are experiencing a "single-message" bottleneck in the desktop client. The frustration stems from the inability to continue a natural conversation flow, forcing users to restart or wait for session recovery. The root cause appears to be a mismatch in how the system handles context injected by lower-level plugins versus the session metadata expectations.

#### 8. Backlog Watch
*   **Issue #3307** (Open): The proposed fix for plugin-injected context needs maintainer review. It is the direct blocker for Issue #3306.
*   **Issue #3306** (Open): Requires attention to verify if PR #3307 resolves the "reconciling" deadlock or if additional changes to the session state machine are needed.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

**Moltis Project Digest – 2026-12-07**

### 1. Today's Overview
Moltis is experiencing a high-velocity development day with **14 pull requests** merged or closed and **4 issues** updated in the last 24 hours. The project continues its focus on security hardening and protocol compliance, with two security-focused PRs (#1339, #1342) and infrastructure upgrades (#1338) landing today. While activity is robust, the issue queue reflects ongoing stability challenges in TLS/WebSocket handling and cross-platform protocol negotiation.

### 2. Releases
No new releases were published today. The latest release data shows **0 new versions** in the period.

### 3. Project Progress (Merged & Closed PRs)
Significant architectural and security fixes were merged/closed today:
*   **Security Hardening (PR #1339, #1342):** Enforced API-key scope authorization across auth, REST, GraphQL, and terminal routes; hardened SSRF guards, restricted-host sandboxes, SVG media handling, and proxy XFF parsing.
*   **TLS/WebSocket Fix (PR #1334):** Restricted ALPN to `http/1.1` to preserve WebSocket upgrades, directly addressing the h2-ALPN breakage reported in Issue #245.
*   **MCP Protocol Negotiation (PR #1337):** Enabled negotiation of modern protocol versions (2025-11-25, 2025-06-18) instead of the hardcoded 2024-11-05, fixing compatibility with newer server revisions.
*   **Provider & Tooling (PR #1336, #1335):** Enabled GPT-6.2 prompt caching and hardened `ExecTool` approval against shell-chaining bypasses.
*   **Infrastructure (PR #1338):** Upgraded `wasmtime` and `wasmtime-wasi` dependencies to remediate security alerts.

### 4. Community Hot Topics
The most active discussions today center on protocol compatibility and access policy enforcement:

*   **MCP Protocol Negotiation (Issue #1326 & PR #1337):** The MCP client’s hardcoded `2024-11-05` protocol version is blocking integration with servers requiring newer revisions (e.g., Basecamp). PR #1337 proposes a negotiated fallback strategy. *Link: [#1326](https://github.com/moltis-org/moltis/issues/1326) / [#1337](https://github.com/moltis-org/moltis/pull/1337)*
*   **Channel Access Policy (Issue #1303 & PR #1340):** A critical security policy bypass where channel-bound web/cron/webhook turns were being delivered to channel chats, bypassing the account's chat access policy. PR #1340 enforces chat access policies on non-gateway turns. *Link: [#1303](https://github.com/moltis-org/moltis/issues/1303) / [#1340](https://github.com/moltis-org/moltis/pull/1340)*
*   **TLS/WS ALPN Conflict (Issue #245 & PR #1334):** The ongoing conflict between HTTP/2 ALPN advertisement and WebSocket upgrade stability. PR #1334 resolves this by prioritizing `http/1.1`. *Link: [#245](https://github.com/moltis-org/moltis/issues/245) / [#1334](https://github.com/moltis-org/moltis/pull/1334)*

### 5. Bugs & Stability
**High Severity:**
*   **TLS/WebSocket 405 Errors (Issue #245):** The root cause is now fixed in PR #1334. Browsers negotiating h2 caused WebSocket upgrades to fail with 405 on fresh connections. This is now resolved.
*   **Prompt Cache Misses (Issue #1332):** The `openai-codex` provider was sending no `prompt_cache_key`, rendering caching ineffective on gpt-6.2 models. PR #1336 addresses the caching pipeline.

**Medium Severity:**
*   **Channel Policy Bypass (Issue #1303):** As noted above, this allows unintended chat delivery and is addressed by PR #1340.

### 6. Feature Requests & Roadmap Signals
While no new feature requests dominated the activity feed, the merge of **PR #1344** ("rebuild desktop app on Moonframe with full web UI parity") signals a major roadmap shift toward a unified desktop experience. The migration to Moonframe and the enforcement of API-key scopes (PR #1343) suggest a focus on expanding the platform's reach and tightening security boundaries for distributed agents.

### 7. User Feedback Summary
User feedback today highlights two distinct pain points:
*   **Interoperability Frustration:** Developers are unable to use Moltis with newer MCP servers (like Basecamp) due to the rigid protocol versioning in the client.
*   **Browser Integration Friction:** The h2-ALPN/WebSocket issue (#245) previously caused broken browser workflows, though the fix has been deployed today.

### 8. Backlog Watch
*   **Issue #1332 (Prompt Cache):** Though a PR (#1336) exists to fix the `openai-codex`/provider key threading, the issue remains a focal point for GPT-6.2 users. Maintainers should ensure the fix is fully tested across model variants.
*   **Issue #1303 (Channel Policy Bypass):** Despite PR #1340 being merged, the long-standing nature of this policy bypass suggests edge cases may remain. Verification of the Matrix 1:1 DM classification intact (#1340) is noted as a verification step.
*   **PR #1345 (CI Stability):** The resolution of CodSpeed/Playwright/ubuntu-26.04 races is critical for maintaining CI health on the `main` branch; maintainers should monitor for regression.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest
**Generated on:** 2026-12-07
**Project:** QwenPaw (agentscope-ai/QwenPaw)

## 1. Today's Overview
The QwenPaw project maintains an intense development pace, with **33 PRs** and **18 issues** updated in the last 24 hours. Activity is currently driven by a surge of bug fixes and console stability improvements, though the issue queue has grown by one since yesterday. A notable trend is the concentration of Windows-specific path bugs and browser tool regressions. The project health appears robust, with a high velocity of merges addressing critical path issues, but the volume of recent regressions suggests a period of rapid feature deployment followed by stabilization.

## 2. Releases
No new releases were published today. The latest baseline remains **v2.3.1-beta.2** (and v2.3.0.post1), with no major version bumps or migration notes associated with today's activity.

## 3. Project Progress
**33 PRs** were updated in the last 24 hours, reflecting a highly active merge cycle. Key advances include:
*   **Console Performance:** PR #9081 implements gzip compression for text-based Console assets, reducing bundle sizes.
*   **Browser Stability:** PR #9088 and #9078 address timeout handling and Linux URL handler detection, directly fixing crashes reported in Issues #9015 and #9076.
*   **Remote Access:** PR #9105 and the closed PR #9065 focus on relay connection recovery and auth retry logic for remote nodes.
*   **Memory & Governance:** Significant PRs like #8989 (MCP tool governance) and #8472 (reranker model center) continue to advance the memory and tool management stack.

## 4. Community Hot Topics
The most discussed items today reflect user concerns about stability and configuration:
*   **Issue #9107 (2 comments):** A request for a toggleable "channel online/offline" reminder feature, indicating a need for better user-state awareness in long-running sessions.
*   **Issue #9108 (1 comment):** A deployment question regarding OAuth token failures when adding QwenPaw to mobile devices, highlighting onboarding friction for cloud users.
*   **PR #9106 (0 comments):** A fix ensuring startup plugins are registered before lazy workspace creation, directly preventing the memory backend fallback bug described in Issue #8867.
*   **Issue #9099 (1 comment):** Reports that graceful reloads after `agent.json` config changes fail, requiring a full restart—a significant workflow disruption.

## 5. Bugs & Stability
A cluster of **Windows-specific bugs** and **console regressions** dominate the stability picture today:
*   **Critical:** Issue #9100 describes a path corruption bug (`\\?\` to `/?/`) causing `send_file_to_user` to fail on Windows, potentially silently killing file delivery turns.
*   **Critical:** Issue #9101 reveals the QQ channel silently dropping group messages when `require_mention=true`, a fundamental group-chat failure.
*   **High:** Issue #9098 reports that channel delivery errors cancel the entire agent turn, causing lost responses.
*   **Medium:** Issue #9096 tracks the loss of the running indicator in the browser tab favicon, a UX regression from v2.3.0.post1.
*   **Note:** Fix PRs exist for several of these (e.g., #9097 for the favicon, #9088 for browser timeouts), but the Windows path and QQ group issues require immediate maintainer attention.

## 6. Feature Requests & Roadmap Signals
Feature requests today are centered on **configurability and cross-platform parity**:
*   **Channel Notifications:** Issue #9107 explicitly requests a toggleable online/offline status reminder, suggesting this is a high-priority UX gap.
*   **Model Integration:** Issue #9019 asks for integration of the domestic decision model "zleap," indicating a user base looking for localized LLM options beyond the primary providers.
*   **Memory Control:** The ongoing PR #7719 (allowing a separate model for ReMeLight writing) and the fallback bug (#8867) suggest a roadmap focus on optimizing memory cost and performance.

## 7. User Feedback Summary
Users are experiencing a mix of **high satisfaction with new capabilities** and **significant friction with recent regressions**.
*   **Positive:** The gzip compression (PR #9081) and browser fixes are welcomed performance improvements.
*   **Negative:** The "unbounded history" issue (#9086) and the 30x transcript bloat (#9061) are causing database corruption and performance fears for long-term users.
*   **Usability:** The QQ group mention bug (#9101) and the Windows file path bug (#9100) represent critical failures in the core communication layer, leading to user frustration and perceived "unreliability" of the desktop app.

## 8. Backlog Watch
These items require maintainer prioritization due to age or high impact:
*   **Issue #8867 (Memory fallback):** Created 2026-11-23, still open. The silent fallback to ReMeLight despite an installed plugin is a persistent stability risk for memory-backed agents.
*   **Issue #9086 (Unbounded history):** Created 2026-12-06, high severity. `full_history=true` saturates the backend, leaving QQ-bound sessions unable to recover.
*   **PR #8934 (Media clarification):** Open since 2026-11-26. Fixes screenshot handling gaps but remains in "Under Review, size/XXL," indicating a large, complex fix waiting on maintainer merge.
*   **Issue #9095 (CI workflow failure):** Created 2026-12-06. A `startup_failure` in `pull_request_target` workflows blocks CI, though this is a repository infrastructure issue rather than a user-facing bug.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest - 2026-12-07

## 1. Today's Overview

The ZeroClaw project shows healthy development momentum with 14 issues and 50 PRs updated in the last 24 hours. The issue queue is dominated by identity-access and runtime security topics, while PR activity centers on Goal execution lifecycle and credential provisioning. Despite a high volume of open PRs (42 open, 8 merged), the merged count indicates steady progress on core infrastructure. The project appears to be in a significant refactoring phase, focusing on scoped credentials, plugin security, and Goal execution contracts, with several high-risk security bugs recently surfacing.

**Link:** [GitHub Repository](https://github.com/zeroclaw-labs/zeroclaw)

## 2. Releases

No new releases were published in the last 24 hours. The project continues development on the master branch without a tagged release cycle observed in this digest period.

## 3. Project Progress

Eight PRs were merged or closed today, representing advancement across multiple domains:
*   **Goal Execution & Policy:** PR #13084 and #13083 focus on activating durable history and composing execution scopes, respectively, indicating progress on the Goal V1 proposal roadmap.
*   **Browser & Tooling:** PR #12596 scopes browser credential access, while #12695 adds scoped WebDAV operations for remote files.
*   **Infrastructure:** PR #12438 adds a native Rust SSH task broker, replacing the Python helper, and #12517 preserves extended catalog pending RFC 12422.

**Merged/Closed PRs Summary:** Goal session durability, execution scope composition, browser credential scoping, WebDAV operations, native SSH broker addition, and catalog credential preservation.

## 4. Community Hot Topics

The most active discussions center on security and identity management:
*   **RFC #12422** (18 comments): "Scoped use of operator-managed service credentials" addresses a critical security need: authorizing agents to perform tasks without disclosing underlying credentials to the model or chat. This RFC is foundational for the project's security model.
*   **Issue #12373** (6 comments): Discusses write-only WebUI credential management and scoped secret references, tied to the shared foundation of secret backends and tool-permissions UI.
*   **PR #11885** (Goal V1 proposal 8/12): Highly active discussion on policy cutovers and Goal ownership negotiation.

**Underlying Need:** The community is heavily focused on fine-grained access control, credential secrecy, and preventing unauthorized credential leakage within the agent ecosystem.

## 5. Bugs & Stability

Several critical and high-severity bugs were updated today, primarily in the tools and runtime domains:
*   **S0 Severity (#12514):** A supervised SOP bug where answering "no" to a step 1 `decide` question causes the engine to skip step 1 before its approval gate, representing a data loss/security risk.
*   **S2 Severity (#13116 & #13119):** `glob_search` bugs affecting absolute path patterns (Windows drive letters and `~/`) and channel breadcrumb records.
*   **S2 Severity (#12810):** Cron `delivery.to` accepts any recipient, allowing jobs to message addresses outside the agent's peer groups.
*   **S3 Severity (#11817 & #11358):** Plugin verification issues and migration lock bugs.

**Fix Status:** Fix PRs exist for several of these. For example, #12438 (native Rust broker) and #12517 (catalog credentials) are active PRs likely addressing underlying stability issues. However, the S0 severity SOP bug (#12514) remains open with only 1 comment, suggesting it may need deeper architectural review.

## 6. Feature Requests & Roadmap Signals

The roadmap is heavily influenced by the "Goal V1" proposals (PRs #11885 through #11881) and credential management RFCs.
*   **Upcoming Features:** Expect continued focus on Goal execution lifecycles, policy contracts, and durable session history. The "Write-only WebUI credential management" (#12373) and "Scoped catalog credentials" (#12482, #12481) PRs signal a push toward external vault integration (OpenBao, etc.) and granular secret access.
*   **Predictions:** The next version will likely feature improvements to the Goal execution engine, refined credential scoping based on RFC 12422, and further browser/tool sandboxing.

## 7. User Feedback Summary

User pain points revolve around **credential visibility and sandbox escape**:
*   **Satisfaction:** The native Rust SSH broker (#12438) is viewed as a significant stability and security improvement over the Python helper.
*   **Dissatisfaction:** Users report `glob_search` misreporting capabilities regarding `allowed_roots` (silently dropping authorized matches or rejecting absolute patterns). The `plugin migrate` bug (#11358) moving packages without locks is also a concern. The SOP approval skip (#12514) is a critical usability/security friction point where users lose control over supervised workflows.

## 8. Backlog Watch

These long-unanswered or maintainer-attention-required items need focus:
*   **#12422 (RFC):** High comment count (18) but slow progress. This RFC is a prerequisite for many other security features; its resolution should be a priority.
*   **#12518:** Track retirement of the Python SSH task helper. Related to the active #12438 PR, but the retirement timeline is unspecified.
*   **#13107:** Retire the unimplemented `cloudflare` runtime kind. A simple cleanup PR that prevents silent misconfiguration.
*   **#12810:** Cron delivery security flaw—allows messaging outside peer groups. Needs urgent validation fix.

**Links:**
*   [Issue #12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)
*   [Issue #12514](https://github.com/zeroclaw-labs/zeroclaw/issues/12514)
*   [Issue #13116](https://github.com/zeroclaw-labs/zeroclaw/issues/13116)
*   [Issue #12810](https://github.com/zeroclaw-labs/zeroclaw/issues/12810)
*   [PR #12438](https://github.com/zeroclaw-labs/zeroclaw/pull/12438)
*   [PR #11885](https://github.com/zeroclaw-labs/zeroclaw/pull/11885)

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*