# OpenClaw Ecosystem Digest 2026-12-23

> Issues: 242 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-23 05:42 UTC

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

Here is the project digest for OpenClaw as of 2026-12-23.

### 1. Today's Overview
OpenClaw shows extremely high daily activity with 242 issues and 500 PRs updated in the last 24 hours. The project is currently in a state of active maintenance and rapid iteration, with two new beta releases published today (v2026.12.21-beta.1 and v2026.12.18). A significant portion of today’s activity focuses on bug fixes, cleanup operations, and stabilizing the v2 control flow, indicating a push toward production readiness ahead of the new year.

### 2. Releases
Two new releases were published today.
*   **v2026.12.21-beta.1**: This beta release focuses on the "OpenClaw ID" upgrade path, allowing users to opt into v2 from the Control UI while preserving their claw's address for remote access. It also introduces the "Side Chat" feature for exploring questions alongside the main conversation and includes a recovery kit integration with 1Password.
*   **v2026.12.18**: The stable release includes 3,088 commits from 2,221 PRs across 210 contributors. This release contains the same notes as v2026.12.21-beta.1 but is the official stable build.

### 3. Project Progress
Today saw a massive influx of merged and closed PRs (182 merged/closed), driving the project forward across multiple subsystems.
*   **Stability & Fixes:** PR #220653 fixed a critical issue where subagent runs launched from incognito chats would die prematurely. PR #224322 ensured queued messages remain intact in the main chat after a "Stop" command.
*   **Developer Experience:** PR #231027 resolved a chat-forking issue where context and thinking settings were silently overwritten. PR #231014 addressed a node connection storm where a computer connected via `openclaw node` opened a second connection every 6 seconds.
*   **Infrastructure:** PR #230971 improved Docker QuickStart clarity, and PR #225545 refined the Inspect run links to only show for the owner, reducing UI clutter.

### 4. Community Hot Topics
The most active discussions today center on stability and configuration persistence.
*   **Issue #225781 (5 comments):** Config settings are silently deleted across upgrades as the "Doctor" removes keys the new schema rejects. This highlights a major friction point for operators upgrading instances.
*   **Issue #229458 (4 comments):** Onboarding issues where cancelling setup before connecting a model leaves a partial config file, blocking future onboarding attempts.
*   **PR #230964:** A critical fix for the Feishu plugin (closing Issue #97287), resolving a token rejection issue that previously required a manual gateway restart.
*   **PR #231012:** Fixes onboard sign-in retry logic when a selected model is not found, smoothing the initial setup flow.

### 5. Bugs & Stability
Severity is mixed, with several P0/P1 issues reported today affecting core functionality.
*   **Critical/High:** Issue #166641 involves `web_fetch` cold fallback discovery capturing unrelated plugins on the Gateway main thread, causing liveness stalls. Issue #212504 reports that `openclaw system event` in channel-bound sessions loses send authority, causing refused sends (duplicates).
*   **Regression:** Issue #217604 notes that image resize notices appear as text blocks in assistant replies when images exceed limits. Issue #215528 reports that transcript worker lane retirement after 90s idle adds ~3.6s latency to the next model call.
*   **Fix Status:** Several high-impact bugs have corresponding open PRs (e.g., #230964 for Feishu), but others, like the `web_fetch` stall (#166641) and the system event authority loss (#212504), remain open and require maintainer attention.

### 6. Feature Requests & Roadmap Signals
Feature development is active, with several "needs-product-decision" items indicating roadmap planning.
*   **Memory & Search:** Issue #170997 requests a CJK bigram tokenizer for memory FTS to handle 2-character Chinese queries.
*   **A2A Protocol:** Issue #216628 requests fixing A2A outbound message tools so peer replies reach the sender session, enabling cross-gateway request/reply exchanges.
*   **Onboarding:** Issue #211739 requests exposing the Gateway’s startup config and state root for Windows managed pre-maintenance checks.
*   **Prediction:** Given the volume of "needs-maintainer-review" tags, expect several of these feature flags to be resolved or triaged in the next stable release.

### 7. User Feedback Summary
User pain points are heavily concentrated on the upgrade/onboarding experience and session stability.
*   **Upgrade Friction:** The most recurring complaint is the silent deletion of configuration settings during upgrades (#225781), leaving operators unaware of what changed.
*   **Session Management:** Users report orphaned processes after Ctrl-C (#211701) and slow session list loads due to materializing archived rows (#194285).
*   **Cross-Platform:** Windows-specific issues persist, such as elevated `gateway install --force` moving tasks to S4U mode (#211846) and npm backup failures (#211686).

### 8. Backlog Watch
Several important items are languishing and need maintainer triage.
*   **Issue #131426 (4 comments, created Aug 28):** "Codex-runtime sessions are cleared instead of compacted." This is a long-standing data integrity issue where sessions are deleted rather than compacted, risking data loss for long-lived Codex harness users.
*   **Issue #212504 (8 comments, created Dec 4):** Still affecting stable v2026.12.1, this bug involves channel-bound sessions losing send authority.
*   **PR #231013 (0 comments, created Dec 23):** A small but useful CLI fix to route foreground node packages through the package updater, preventing update hangs for node-only users.
*   **PR #230971 (0 comments, created Dec 23):** Fix for Docker QuickStart bind address display, waiting on author review.

---

## Cross-Ecosystem Comparison

# Cross-Project Ecosystem Analysis: Personal AI Assistant & Agent Open-Source Landscape

## 1. Ecosystem Overview

The personal AI agent and assistant open-source ecosystem (as of 2026-12-23) is characterized by a bifurcated landscape of rapid innovators and stable maintainers. A core cluster of actively developed projects—led by OpenClaw, Hermes Agent, and CoPaw—demonstrates intense year-end activity with 20-250+ PRs merged in recent windows, focusing on session stability, cross-platform compatibility, and provider integration. Simultaneously, a cohort of smaller, specialized, or transitioning projects (NanoBot, PicoClaw, NullClaw, Moltis) exhibits lower velocity, often concentrating on specific niches like desktop UX, search providers, or UI polishing. The ecosystem shows strong momentum in multi-agent orchestration, web search/provider diversity, and cross-platform desktop support, but significant friction remains in upgrade/onboarding experiences, session persistence, and platform policy enforcement.

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Release Status | Health Score* |
| :--- | :---: | :---: | :--- | :---: |
| **OpenClaw** | 242 | 500 | 2 Beta + 1 Stable | Critical (High Velocity) |
| **Hermes Agent** | 19 | 50 | 1 Canary (v1.0.8) | Active (Stabilizing) |
| **CoPaw** | 13 | 50 | 2.3.1 (Post-releases) | Active (Iterating) |
| **LobsterAI** | 2 | 24 | 2026.12.22 Release | Healthy (Stable) |
| **NanoBot** | 14 | 59 | 0.5.1 (Latest) | Hotfix (Consolidating) |
| **PicoClaw** | 2 | 2 | None | Fragile (Transition) |
| **NullClaw** | 0 | 1 | None | Stable (Maintenance) |
| **Moltis** | 0 | 5 | None | Steady (Polish) |
| **ZeroClaw** | 17 | 50 | None | Intense (Sprint) |
| **NanoClaw** | 0 | 0 | N/A | Inactive |

*Health Score: Qualitative assessment based on release cadence, issue/PR velocity, and stability indicators.

## 3. OpenClaw's Position

OpenClaw dominates the ecosystem by activity volume and architectural scope. With 242 issues and 500 PRs in 24 hours, it far exceeds peers in raw throughput, positioning itself as the "core reference" project. 

*   **Advantages vs. Peers:** Unmatched ecosystem depth (control UI, node management, inspect runs), dual beta/stable release cadence, and a mature plugin system (Feishu integration). Its "OpenClaw ID" upgrade path addresses a critical industry pain point: seamless version migration.
*   **Technical Approach:** Monorepo architecture with heavy focus on "control flow" and "subagent" orchestration. It differentiates by treating the gateway as a primary entity, supporting complex distributed setups (multiple gateways, node connections).
*   **Community Size:** The highest implied contributor base (2,221 PR authors in latest stable release), suggesting a large, though potentially fragmented, community. The high volume of "needs-maintainer-review" tags indicates a need for governance scaling.

## 4. Shared Technical Focus Areas

Several cross-cutting concerns emerge across the landscape, revealing the current priorities and pain points of AI agent developers:

*   **Session & State Persistence:** A universal challenge. OpenClaw (#225781, #212504), Hermes (#175023, #175013), CoPaw (#9362, #9410), and ZeroClaw (#13605) all grapple with session loss, authority transfer, and transcript hydration on restart or platform switch.
*   **Cross-Platform Desktop Support:** NanoBot (#7550), Hermes (#175013 Windows path), LobsterAI (macOS keychain, Windows cursors), and Moltis (iOS design) indicate a maturing demand for first-class desktop OS integration, moving beyond simple CLI tools.
*   **Provider & Search Integration:** CoPaw (#9444), PicoClaw (#3484), NullClaw (#1091 Keenable), and ZeroClaw (provider bumps) show a push for vendor-agnosticism and "zero-config" AI integration to lower adoption barriers.
*   **Security & Sandboxing:** NanoBot (#7514, #7515), Moltis (#1341), and Hermes (lock ownership) highlight an arms race to define and enforce workspace boundaries as agents gain file execution capabilities.

## 5. Differentiation Analysis

The projects differentiate sharply by target user and feature philosophy:

| Differentiator | OpenClaw | Hermes Agent | CoPaw | LobsterAI | NanoBot/PicoClaw/NullClaw |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Focus** | General-purpose agent framework & gateway | Multi-gateway orchestration & R&D tools | Console UI & Agent orchestration | Consumer-facing AI platform (Youdao) | Specialist tools, niches, forks |
| **Target User** | Self-hosters, power users, operators | Developers building distributed agents | AI researchers/integrators | End-users of integrated suite | Developers, tinkerers, specific niches |
| **Architecture** | Monorepo, Gateway-centric, Node-based | Gateway-centric, Codex runtime | Modular plugin system, Console UI | Full-stack application | Varied (Rust, Electron, etc.) |
| **Release Strategy** | Rapid beta/stable cycle | Canary leading to stable v1.0.8 | Semantic versioning (2.3.x) | Scheduled releases with patches | Often static or transitioning |

## 6. Community Momentum & Maturity

The ecosystem sorts into distinct activity tiers:

*   **Rapidly Iterating (High Velocity):** OpenClaw, Hermes Agent, CoPaw, and ZeroClaw are in intense sprint modes, pushing high volumes of PRs toward year-end. They represent the "bleeding edge" with frequent canaries/beta releases and active feature flag experimentation.
*   **Stabilizing & Polishing:** LobsterAI and Moltis show healthy, sustained activity focused on refining existing releases (LobsterAI 2026.12.22, Moltis UI/UX fixes). They have moved past the "rush to release" phase into quality assurance and platform-specific polish.
*   **Transitioning / Fragile:** PicoClaw (fork initiated), NanoClaw (inactive), and NullClaw (maintenance mode) represent projects in transition or minimal maintenance, often relying on community forks or awaiting specific maintainer availability.

## 7. Trend Signals for AI Agent Developers

Analysis of the community feedback reveals several industry trends with direct value for developers:

*   **The "Upgrade Friction" Problem:** The most recurring pain point across OpenClaw, PicoClaw, and Hermes is the silent deletion or modification of configuration/settings during upgrades. This signals a critical need for "schema-aware" migration tools and backward-compatible default behaviors in future framework versions.
*   **Session Continuity as a Differentiator:** Projects that solve session persistence across restarts, provider switches, and platform transitions (CoPaw, Hermes) are seeing higher user satisfaction. Conversely, bugs like Hermes #7966 ("Session broken after provider switch") represent significant blockers for production deployment.
*   **Democratization of Search & AI Access:** The push for "no-API-key" providers (NullClaw Keenable, PicoClaw aimlapi) and cross-platform web search indicates a move toward lowering the barrier to entry. Developers should anticipate frameworks building-in abstractions for multiple LLM/provider tiers out-of-the-box.
*   **Cross-Platform Parity as a Maturity Marker:** The sheer number of platform-specific bug fixes (LobsterAI macOS/Windows, Hermes Windows paths, NanoBot cross-browser CSS) suggests that "write once, run anywhere" is the next major hurdle for open-source agent frameworks. Teams prioritizing abstraction layers for OS-specific behaviors (keychain, subprocesses, UIs) will likely capture a broader user base.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot Project Digest
**Date:** 2026-12-23

## 1. Today's Overview
Nanobot shows robust development activity today, with 59 PRs updated (29 open, 30 merged/closed) and 14 new/updated Issues. The project appears to be in a hotfix and consolidation phase ahead of a potential release, focusing on WebUI stability, cross-platform desktop support, and critical security boundaries. While no new releases were published, the high volume of merged PRs indicates significant progress on the main branch.

## 2. Releases
No new releases were published today. The latest tagged version remains 0.5.1.

## 3. Project Progress
A substantial 30 PRs were merged or closed today, with significant activity in the WebUI and runtime sectors. Key merges include `#7547` and `#7548`, which optimize the context graph keyboard controls and fix viewport handling for graph nodes, directly addressing performance jank. Security hardening was also a major theme, with `#7140` merging 12 verified workspace and symlink boundary fixes. The desktop platform saw the opening of `#7550`, bringing native macOS, Windows, and Linux host support into the `desktop/` directory, marking a step toward multi-OS parity.

## 4. Community Hot Topics
The most discussed Issue is #7549, reporting a visual bug in iPhone Safari where the WebUI glass background exhibits vertical seams and text bleed-through, particularly around the "More" menu. This has drawn 3 comments and reflects a need for cross-browser CSS rigor. On the PR side, #7550 (desktop host support) and #7140 (security hardening) are the most prominent threads, each signaling major architectural shifts—cross-platform support and sandbox security—likely driven by maintainer adversarial audits.

## 5. Bugs & Stability
Today saw a surge in stability bugs, many appearing to be regressions from recent refactors. Issue #7544 is critical: compaction fails to shrink oversized transcripts, causing `ArchiveError` to repeat on every turn and effectively brick the session. Issue #7545 reveals a context window logic bug where unused fallback presets shrink the active window. Security concerns are prominent; #7515 and #7514 both flag that restricted WebUI sessions can rewrite `AGENTS.md` or run shell commands via `exec_session`, bypassing `restrictToWorkspace` guards. Notably, several of these security bugs have corresponding PRs (e.g., #7140) that have already been merged, suggesting a "fix the audit findings" sprint.

## 6. Feature Requests & Roadmap Signals
Feature development is active but fragmented across many long-standing branches. #6481 requests syncing unread activity across devices, while #3924 aims to re-implement audio/video multimodal support. #7550 is the most immediate roadmap signal, bringing native desktop host integration. The prevalence of `[conflict]` labels on PRs (e.g., #5112, #5253) suggests the project is in a complex merge window, potentially delaying the integration of these new features.

## 7. User Feedback Summary
Users are experiencing significant friction with file and session restrictions. The repeated theme is that `restrictToWorkspace: true` (the intended secure default) is either off by default or malfunctioning, leading to scenarios where restricted sessions gain full file access (Issue #7551) or can overwrite global project files like `AGENTS.md` (Issue #7515). There is also palpable frustration with channel-specific file handling, where duplicate filenames in WeCom/Feishu overwrite each other (Issues #7374, #7372, #7518), causing data loss or confusion.

## 8. Backlog Watch
Several important issues remain open with minimal recent activity but high impact. Issue #7520 describes a bug where imported system messages replace workspace prompts on the Anthropic API; it has been open since Dec 22 with no resolution. Similarly, #7519 reports a `/new` command bug where stale timeouts start new turns. On the PR side, #6191 (refactoring secret input controls) and #6267 (binding plugin approval to instance owners) are open since October and are critical for the project's security and plugin architecture stability, requiring maintainer attention to unblock the main branch.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent Project Digest
**Date:** 2026-12-23

## 1. Today's Overview
The Hermes Agent project experienced a highly active development day on 2026-12-23, marked by the release of v1.0.8+canary and a flurry of final-year contributions. With 19 issues and 50 PRs updated in the last 24 hours, the project demonstrates intense near-term activity, likely driven by year-end milestones. The merge of a significant bug fix for dual ownership of scoped locks (#124286 salvage) and the stabilization of the Codex runtime migration (#119941) suggests a focus on core stability ahead of the v1.0.8 release. The volume of activity indicates a healthy, rapidly iterating codebase preparing for the v1.0.8 stable release.

## 2. Releases
*   **New Release:** `canary.20261222T064612Z-v1.0.8` (Released December 22, 2026)
    *   **Version:** Hermes Agent v1.0.8+canary.20261222T064612Z
    *   **Changes:** This canary build represents the lead-up to the stable v1.0.8 release. While specific diff details for this canary are not itemized in the release notes beyond the version bump, the associated activity (50 PRs merged/closed) indicates this release consolidates numerous bug fixes and feature implementations. No breaking changes are explicitly listed for this specific canary, but it serves as the testing ground for the fixes mentioned in the "Bugs & Stability" section.

## 3. Project Progress
*   **Merged PRs Today:** 50 Pull Requests were updated (1 merged/closed, 49 open).
*   **Key Merged Fix:** PR #124286 (`fix(gateway): prevent dual ownership of scoped locks`) was merged, resolving a critical race condition where a gateway-scoped lock could be owned by two gateways simultaneously, potentially leading to data corruption or access conflicts.
*   **Feature Advancement:** Significant work was done on the "Hermes Evolution R&D Factory" series of PRs (e.g., #175014, #175016, #175020, #175021, #175025) focusing on subagent worktree management, gateway token exclusivity, and Codex runtime permission preservation. These improvements enhance the robustness of multi-gateway and subagent environments.

## 4. Community Hot Topics
*   **Most Active Issue:** **#175009** (`/yolo` in shared sessions) - 3 comments. This feature request addresses the need for sender-scoped YOLO toggling in shared chats (Mattermost, Telegram), allowing individual users to opt-in without forcing the mode on other thread members.
*   **Most Active PR:** **#175027** (`Preserve nested repositories when cleaning up Kanban tasks`) - 0 comments but open. This PR addresses a critical data-loss risk where completing a Kanban task could delete a nested git repository within an ignored directory.
*   **Reaction Highlight:** Issue **#123311** (Chat font not applying in CJK locales) has 2 👍 reactions, highlighting a persistent UI localization friction point for East Asian users.
*   **Underlying Need:** The volume of activity around session management (#175023, #175013, #175024) and gateway locking (#175020) indicates users are pushing Hermes into complex, distributed, and long-running workflows, stress-testing the core session and locking mechanisms.

## 5. Bugs & Stability
*   **Critical Bug (Fixed):** **#124285** / **#124286** - The "dual ownership of scoped locks" bug. This was actively addressed today with the merge of #124286. It prevented two gateways from simultaneously believing they owned a lock, a significant stability risk for self-hosted users.
*   **High Severity (Active):**
    *   **#175023** (Cold session on slow link): Spins indefinitely on session open due to uncompressed transcript responses exceeding a 30s timeout. No fix PR yet.
    *   **#175013** (Deferred platform load): Holds discovery lock indefinitely, never recovering outside the gateway.
    *   **#173710** (Windows path completion): `ValueError` when directories contain reserved names like `nul`.
*   **Regression:** **#139864** (Desktop SSH RAM bloat) - Seven configured profiles cause the creation of seven isolated `serve` backends, retaining >1 GiB RAM even when unused. This is a long-standing stability issue (created Oct 2026) with no merge today.

## 6. Feature Requests & Roadmap Signals
*   **Persistent Reasoning:** **#175015** requests "Persistent reasoning" for provider plugins (e.g., OmniRoute/gpt-6-astra), indicating a demand for maintaining context/reasoning state across sessions for specific model combos.
*   **Desktop Redesign:** **#166647** addresses hover behavior for the left Chats sidebar in the new "Portal" UI, reflecting an active redesign phase for the desktop interface.
*   **Auto-scroll & UI Polish:** **#44140** (Desktop GUI auto-scroll, sidebar overlap fix) is a long-standing user experience request (created June 2026) with 9 comments, indicating high priority for desktop usability.
*   **Prediction:** Given the focus on R&D Factory subagent management and gateway locking, the next stable release (v1.0.8+) will likely emphasize multi-tenant stability and sub-agent orchestration over purely cosmetic features.

## 7. User Feedback Summary
*   **Pain Point - Python Cache Bloat:** **#139500** remains a top complaint. A fresh install accrues ~22,600 `*.pyc` files bloating the install to >303 MiB. The dev team's refusal to fix this upstream creates a significant "out-of-the-box" experience penalty for new users.
*   **Pain Point - CJK Font Rendering:** **#123311** users find that selecting a chat font has no effect on the composer input when the UI is set to a CJK language, rendering the setting useless for a significant user base.
*   **Satisfaction:** The recent fixes for gateway locking (#124286) and Codex permission migration (#119941) are likely receiving positive feedback from power users and self-hosters who rely on multi-gateway setups.
*   **Dissatisfaction:** The "duplicate root default_permissions" issue (#108278) and the python cache bloat (#139500) represent areas where user configuration is being silently overridden or ignored, leading to frustration.

## 8. Backlog Watch
*   **Critical Unaddressed:** **#139864** (Desktop SSH RAM bloat). Created Oct 16, 2026, with only 2 comments. This is a ticking time bomb for users with multiple profiles, causing significant performance degradation over time.
*   **Long-standing UI:** **#44140** (Desktop auto-scroll/overlap). Created June 2026, 9 comments. Despite being "needs-decision," it remains open, representing a core quality-of-life issue for the primary Desktop GUI.
*   **Maintainer Attention Needed:** **#175013** and **#175023** are newly opened but block session usability on slow connections or platform switches. **#173710** is a Windows-specific bug requiring immediate attention for TUI-gateway users.
*   **PR Backlog:** PR #175027 (Nested repo safety) and #175021 (Codex sandbox preservation) are open and require final review/merge to stabilize the v1.0.8 canary.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw Project Digest**
**Date:** 2026-12-23
**Source:** github.com/sipeed/picoclaw

### 1. Today's Overview
The PicoClaw project shows signs of transitioning ownership rather than active development. In the last 24 hours, the repository saw minimal technical progress with 2 new Issues and 2 new Pull Requests, but no new releases. Critically, the most significant update is Issue #3417, where the original maintainer announced the repository appears unmaintained and a community member (afjcjsbx) has stepped in to fork the project to ensure its continuation. This suggests a healthy community interest but a fragile project governance status heading into the end of the year.

### 2. Releases
No new releases were published today. The latest release history is currently absent, indicating the project may be in a maintenance or refactoring phase rather than feature delivery.

### 3. Project Progress
Progress today was driven entirely by Pull Requests, though none have been merged yet. PR #3491 addresses a concurrency bug in `fileutil` to prevent temporary file collisions during parallel writes, and PR #3490 fixes character counting logic in `skills` to handle UTF-8 rune import correctly. Both PRs are currently open and awaiting maintainer review/merge. No merged PRs were recorded in the last 24 hours.

### 4. Community Hot Topics
The community's attention is currently split between preservation and functionality.
*   **Issue #3417** (9 comments) is the most discussed thread, serving as a notice of "Active Fork & Continued Maintenance." The underlying need here is clear: the community is worried about the project's longevity and is rallying around a fork to prevent stagnation.
*   **Issue #3484** (5 comments) requests an AI/ML API as a named OpenAI-compatible provider. This highlights user demand for modern AI integration capabilities within the assistant.
*   **PRs #3491 and #3490** represent the technical "hot topics," focusing on concurrency safety and i18n (Internationalization) support for skill descriptions.

### 5. Bugs & Stability
Two stability-focused PRs were submitted today but not yet merged:
*   **PR #3491** targets a race condition in `fileutil` where concurrent writes could fail due to timestamp collisions. This is a critical stability fix for users running parallel tasks.
*   **PR #3490** fixes a bug where skill descriptions with Chinese characters (or other multi-byte UTF-8 scripts) were truncated or dropped entirely from the `skills list` command due to byte-rune counting mismatches.

### 6. Feature Requests & Roadmap Signals
The roadmap is being shaped by two distinct user needs:
*   **AI Integration:** Issue #3484 signals a strong demand for first-class AI/ML API support, specifically looking to integrate with aggregator services like aimlapi.com. This suggests users want PicoClaw to act as a hub for diverse LLM providers, not just local models.
*   **Concurrency & Reliability:** The focus on `fileutil` and `skills` imports indicates a user base that is building complex, multi-agent workflows and hitting the limits of the current single-threaded or naive file-handling logic.

### 7. User Feedback Summary
User feedback reveals a project at a crossroads. There is a mix of **satisfaction** with the core functionality (evidenced by the fork attempt to keep it alive) and **dissatisfaction** with the lack of official maintenance. Pain points include:
*   **Governance:** Concern over the project being "unmaintained."
*   **Concurrency:** Crashes or errors when running multiple agents simultaneously.
*   **Localization:** Difficulty using non-English skill descriptions.
*   **AI Vendor Lock-in:** A desire to connect to external AI services beyond the default configurations.

### 8. Backlog Watch
*   **Issue #3417:** Requires maintainer attention to officially acknowledge the fork or integrate the upstream changes to avoid community fragmentation.
*   **PR #3491 & #3490:** These are ready for merge but stalled. Merging these would demonstrate active maintenance and immediately improve stability for concurrent users and non-English speakers.
*   **Issue #3484:** A feature request that, if approved, would modernize the project's AI capabilities but requires maintainer decision on API provider support.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

### NullClaw Project Digest
**Date:** 2026-12-23

#### 1. Today's Overview
The NullClaw project is currently in a low-activity state. Over the last 24 hours, there has been no updates to open issues or active development discussions, although one Pull Request was successfully merged. The project shows no new releases, indicating a stabilization phase or a period of maintenance rather than active feature development. The overall health of the project appears stable, with the merged PR contributing a new integration without introducing critical regressions.

#### 2. Releases
No new releases were published today. The repository remains on its previous release version. No breaking changes or migration notes are applicable at this time.

#### 3. Project Progress
The most significant activity today was the merging of **PR #1091**. This Pull Request adds **Keenable** as a new `web_search` provider. The integration is designed to be flexible: it calls a free public endpoint without requiring an API key by default. If a user sets the `KEENABLE_API_KEY` environment variable, the provider switches to the full API endpoint. This addition expands the search capabilities of NullClaw with a no-cost option for users.

#### 4. Community Hot Topics
The most active item in the community today is the just-merged **PR #1091** ([link](https://github.com/nullclaw/nullclaw/pull/1091)). With no comments or reactions listed in the data, the underlying need appears to be the integration of a free, API-key-free search provider. This suggests a user demand for accessible search functionality that does not burden the user with credential management or cost, aligning with the project's goal of providing accessible AI tools.

#### 5. Bugs & Stability
There are no bugs, crashes, or regressions reported or addressed today. The issue tracker remains empty, and the merged PR focuses on feature addition rather than bug fixing. The project stability is currently high regarding reported defects.

#### 6. Feature Requests & Roadmap Signals
While no new feature requests appeared in the issue tracker today, the merge of PR #1091 signals a roadmap focus on expanding the `web_search` provider ecosystem. The addition of Keenable suggests a trend toward integrating lightweight, free-tier AI services. Future roadmap signals likely point toward adding more "zero-config" or free providers to lower the barrier to entry for new users.

#### 7. User Feedback Summary
User feedback today is minimal, centered around the new Keenable integration. The primary pain point addressed is the need for search functionality that requires no API key setup. Users benefit from a "drop-in" search capability. There are no reported dissatisfactions in the data, but the lack of active issues suggests the user base may be silently using the tool or waiting on specific features.

#### 8. Backlog Watch
**Long-unanswered Issue:** There are currently no open issues to watch.
**PRs needing attention:** None identified in the last 24 hours. The recent merge of #1091 indicates the maintainer is actively merging contributions, which is a positive sign for backlog management.

*Data Source: GitHub API / NullClaw Repository Status as of 2026-12-23*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI Project Digest
**Date:** 2026-12-23

## 1. Today's Overview
LobsterAI (netease-youdao/LobsterAI) shows active momentum heading into the holiday period, with 24 PRs merged and 2 new Issues logged in the last 24 hours. The project has successfully rolled out the "LobsterAI 2026.12.22" release, upgrading to DeepSeek Harness 0.3.0-rc.4 and introducing cross-agent delegation features. Current activity is balanced, with engineering focus on stability fixes, platform-specific polish (macOS, Windows), and cross-platform scheduler improvements. No critical stability incidents were reported today, though one account restriction Issue highlights platform policy enforcement.

## 2. Releases
A new release **LobsterAI 2026.12.22** was published on 2026-12-22.
*   **Key Changes:** Integration of DeepSeek Harness `0.3.0-rc.4` with cross-agent delegated task projection and handoff; addition of a ProseMirror WYSIWYG Markdown editor; IM-origin scheduled task delivery; richer POPO media handling; team login support across iOS, Android, and HarmonyOS; and mobile cloud scheduled tasks.
*   **Breaking Changes / Migration:** Upgrading to `0.3.0-rc.4` requires applying 30 versioned runtime patch files located in `scripts/dsh-patches/0.3.0-rc.4/` and updating the bash approval workflow script (`05-bash-approval-workdir.cjs`). Users on previous rc releases should consult the upgrade guide for patch application.

## 3. Project Progress
A significant surge of 24 Pull Requests were merged/closed today, primarily authored by `liuzhq1986`, `fisherdaddy`, and `Mind-Hand`.
*   **Feature Advancement:** Major features landed include cross-agent delegated task projection/handoff (PR #3505), support for mixed attachments and inline images in POPO (PR #3508), and desktop banner deep links for cowork model prefilling (PR #3504).
*   **Stability & Polish:** Focus was on platform-specific fixes: preventing macOS keychain reset prompts (PR #3521), suppressing Windows command cursors (PR #3506), hiding companion panels from Dock/Mission Control (PR #3518), and preventing daily check-in banner flicker on mobile startup (PR #3512). PDF tools were also integrated with previews and DSH (PR #3517).
*   **Scheduler:** Improvements to guided scheduled task delivery and IM-created task routing back to originating chats were completed (PRs #3519, #3502).

## 4. Community Hot Topics
*   **Issue #3523 (1 comment, 0 👍):** An account restriction appeal regarding a temporary suspension due to third-party proxy usage (`magpie`). The user acknowledges the violation of terms regarding third-party proxies and requests early unbinding. This highlights the importance of platform policy enforcement and the friction points when users integrate LobsterAI via unofficial channels.
*   **Issue #3514 (1 comment, 0 👍):** A feature request for previewing duplicate headlines before scheduling a morning brief. Users want to avoid headline repetition, loss of attribution when dropping source links, and hidden updates when merging titles. This signals a demand for better content curation and feed management tools.
*   **PR #3522 & #3521:** While closed with undefined comment counts, these fixes for preserving preset context and preventing macOS keychain reset prompts respectively are critical for power-user stability.

## 5. Bugs & Stability
Today's activity was dominated by closed bug fixes, indicating a push for stability:
*   **Windows Stability:** PR #3503 addressed high background process counts and persistent startup cursors on Windows by fixing redundant `LobsterAI.exe` subprocesses used by office tools.
*   **macOS Stability:** PR #3521 prevents keychain reset prompts during Git credential storage; PR #3518 hides companion panels from Dock and Mission Control to reduce UI clutter.
*   **Renderer/UX:** PR #3516 fixes platform shortcut display (Cmd vs Ctrl) and resolves Word document preview loading states.
*   **No new critical crashes or regressions** were reported in the 24h window; the merged PRs primarily resolve existing issues or polish existing features.

## 6. Feature Requests & Roadmap Signals
*   **Delegation & Cross-Agent Workflow:** The merge of PR #3505 ("Cross-agent delegated task projection, handoff, and runtime fixes") indicates a firm push toward multi-agent orchestration. The upcoming integration of DeepSeek Harness 0.3.0-rc.4 suggests the roadmap is focused on advanced agent delegation capabilities.
*   **Scheduled Task Delivery:** The generalization of IM-origin scheduled task delivery across 8 platforms (PR #3502) and the guide for using built-in chat delivery (PR #3519) show a roadmap priority on reliable notification and task distribution pipelines.
*   **POPO Media Handling:** The support for mixed attachments and inline images (PR #3508) suggests a roadmap trend toward richer native media integration within the DSH channel.

## 7. User Feedback Summary
*   **Satisfaction:** The high volume of merged PRs (24 in one day) suggests the maintainers are highly responsive to both bug reports and feature implementation, contributing to a sense of active development.
*   **Dissatisfaction/Pain Points:**
    *   **Platform Policy Enforcement:** Issue #3523 users may feel restricted by the "no third-party proxy" policy, particularly those attempting to integrate LobsterAI into custom workflows or other applications.
    *   **Feed Management:** Users of the morning brief feature (Issue #3514) are frustrated by headline duplication and attribution loss, requesting a "preview" mode before scheduling.
    *   **Cross-Platform Consistency:** The numerous platform-specific fixes (macOS, Windows, Mobile) indicate that while features are cross-platform, the polish and stability vary significantly between OS environments.

## 8. Backlog Watch
*   **Issue #3507 (Open):** "Fix dsh: refresh desktop presets when the host becomes ready" created on 2026-12-22. This Issue addresses a race condition where the desktop task composer cannot request run-mode presets if the DSH host starts without a transport connection state change. It remains open and requires maintainer attention to ensure the composer can retry or detect the "Ready" state correctly.
*   **PR #3507:** Corresponding to the above Issue, this PR is also open and focuses on the same desktop preset refresh problem. It is a key item for the maintainers to close the loop on the desktop mode readiness UX.
*   **Long-term Health:** Monitoring the open Issues for account policy friction (#3523) and feed duplication (#3514) will be important for user retention and feature prioritization in the new year.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

### Moltis Project Digest
**Date:** 2026-12-23

#### 1. Today's Overview
The Moltis project is currently in a low-activity state with no new issue reports or release artifacts in the last 24 hours. The development pulse is driven entirely by pull request activity, specifically the closure of two significant iOS and web styling PRs and the opening of two documentation and feature requests. While the issue backlog remains empty, the merge activity indicates a focus on stabilizing existing workflows and refining the user interface rather than introducing core architectural changes. Overall, project health appears steady, with maintainers actively cleaning up the codebase and preparing documentation ahead of a potential future release cycle.

#### 2. Releases
No new releases were published today. The repository currently has no tagged releases listed in the Latest Releases section. Given the absence of new releases and the recent focus on refinements (such as the iOS design system and website styling), the next version will likely be a minor or patch update consolidating recent improvements.

#### 3. Project Progress
Today saw the merger of **5 pull requests**, representing steady progress across mobile, web, and security domains:
*   **iOS Design System (PR #1406):** Merged on 2026-12-23. This PR refactored iOS share settings, consolidating 33 web settings destinations into six gateway categories and adding a visual guide with 11 iPhone mockups. This suggests a push toward UI consistency and better documentation of the gateway architecture.
*   **Website Social Preview (PR #1408):** Merged on 2026-12-23. Focused on refreshing OpenGraph and Twitter card metadata to align with a new "warm editorial C1" visual identity, utilizing the updated 3D app icon.
*   **Security Hardening (PR #1341):** Merged on 2026-12-22. A critical update hardening host execution paths in the `process`, `mcp`, and `hooks` tools, wiring approval mechanisms to prevent sandbox boundary bypasses.
*   **MCP Documentation (PR #1424):** Opened on 2026-12-22. Adds a keyless streamable-http server example, indicating ongoing work to improve developer onboarding and integration patterns.

#### 4. Community Hot Topics
The most active discussion today centers on the two newly opened PRs, which highlight distinct community needs:
*   **Documentation & Integration (PR #1424):** This PR, authored by `pluginmd`, addresses the need for "keyless" streamable-http configurations. With zero comments currently, it signals a demand for simpler, password-free integration examples, likely targeting users wary of API key management or those testing local deployments.
*   **Feature Request (PR #1423):** Authored by `madiajijah11`, this open PR requests a "session timeline display settings" feature for the web interface. This indicates user interest in controlling chat history rendering, moving towards a more customizable session experience.

#### 5. Bugs & Stability
No bugs, crashes, or regressions were reported or fixed in the last 24 hours. The most recent closed security-related PR (#1341) from December 7th focused on hardening execution paths, suggesting the project maintains a strong focus on sandbox security. With zero open issues currently, the immediate stability risk appears low.

#### 6. Feature Requests & Roadmap Signals
Analysis of the open PRs reveals several roadmap signals:
*   **Session Customization:** PR #1423's timeline settings request suggests a roadmap element focused on user interface granularity.
*   **Integration Simplicity:** The keyless streamable-http example in #1424 points to a desire to lower the barrier to entry for MCP (Model Context Protocol) integrations.
*   **Platform Parity:** The iOS refactor in #1406 aligns with efforts to map web features to native gateway categories, indicating a goal of feature parity between the web and mobile experiences.

#### 7. User Feedback Summary
User feedback, as evidenced by the PR activity, seems to center on **usability and integration**. The merger of the iOS Design System PR suggests users are receiving a more polished mobile experience with better visual mapping. Simultaneously, the open feedback requests indicate a user base that values **customization** (timeline settings) and **simplicity** (keyless configs). The lack of issue reports combined with active PR mergers implies that the core functionality is stable, and the community is currently focused on polish and developer experience.

#### 8. Backlog Watch
There are no long-unanswered issues currently in the queue (Total: 0 items). However, two open PRs warrant maintainer attention to prevent stalling:
*   **PR #1423 (feat(web): add session timeline display settings):** Open since 2026-12-22. This is a relatively new feature request and may need triage to confirm scope.
*   **PR #1424 (docs(mcp): document keyless streamable-http server example):** Open since 2026-12-22. As a documentation contribution, it is low-risk but valuable for onboarding; merging this would clear the path for new MCP integrators.

**Key Links:**
*   PR #1406: [iOS Design System Refactor](https://github.com/moltis-org/moltis/pull/1406)
*   PR #1408: [Website Social Preview Refresh](https://github.com/moltis-org/moltis/pull/1408)
*   PR #1424: [Keyless Streamable-HTTP Docs](https://github.com/moltis-org/moltis/pull/1424)
*   PR #1423: [Session Timeline Settings](https://github.com/moltis-org/moltis/pull/1423)
*   PR #1341: [Security Hardening](https://github.com/moltis-org/moltis/pull/1341)

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

### CoPaw Project Digest
**Date:** 2026-12-23  
**Repository:** [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw)

---

#### 1. Today's Overview
CoPaw (QwenPaw) shows robust recent activity with 50 PRs updated in the last 24 hours and 13 issues addressed, indicating an active development cycle leading toward the end of 2026. The project has zero new releases today, focusing instead on iterative feature refinement and bug fixing. The high volume of merged/closed PRs (20) alongside open issues suggests the team is stabilizing the 2.3.x series while preparing significant enhancements for the console and platform integration. Overall project health appears strong, with active contributor engagement and a clear focus on cross-platform compatibility.

#### 2. Releases
No new releases were published today. The latest version remains 2.3.1 (with post-releases like 2.3.1.post1 under review). No breaking changes or migration notes are introduced in this digest period.

#### 3. Project Progress
Significant momentum was seen in console and platform features:
*   **Console UI:** PR #9425 merged an opt-in unified chat with run recovery and per-chat tool isolation. PR #9417 added full-duplex voice chat with agent handoffs.
*   **Remote Access & Platform:** PR #9395 enabled hosted Console login without Relay, while PR #9427 allowed configuring a Platform origin for embedded Consoles. PR #9445 unifies account sessions, mobile sign-in, and device management.
*   **Memory & Runtime:** PR #9313 fixed memory index maintenance race conditions. PR #9286 unified session messaging and execution control.
*   **Web Search:** PR #9444 introduced plugin-based search provider support.

#### 4. Community Hot Topics
The most discussed issues reflect user concerns about stability and cross-device functionality:
*   **Issue #9362 (5 comments, 3 👍):** Remote access Relay WSS handshake returning 503 UNAVAILABLE after authentication on Mobile Web App/Desktop. Highlights ongoing stability challenges in the relay networking layer.
*   **Issue #9410 (5 comments):** MCP server connection to GitHub repositories failing with "MCP client 'GitHub' is saved but not active yet." Reflects confusion around MCP client activation states.
*   **Issue #9401 (5 comments):** Multi-agent deployment usage feedback, specifically regarding media/context management and token estimation.
*   **PR #9445 (0 comments):** The unifying PR for account sessions and device management, likely of high maintainer interest.
*   **PR #9425 (0 comments):** The opt-in unified chat feature, representing a major UI evolution.

#### 5. Bugs & Stability
Several critical stability and connectivity bugs were updated today:
*   **#9362:** Relay WSS 503 UNAVAILABLE (high impact, affects mobile/desktop connectivity). A fix PR (#9427) was merged to allow configured Platform origins.
*   **#9410:** MCP GitHub connection 503 error (moderate impact on tool usage). No merge yet; users are seeking workarounds.
*   **#9435:** Newly reported security concern regarding sensitive API keys in creator plugin configs being potentially exposed.
*   **#7966:** Session broken after provider switch (persistent issue from September, still open with 6 comments).
*   **#9332:** Unfinished/outdated UI in the MCP tab (user experience regression).

#### 6. Feature Requests & Roadmap Signals
User requests are heavily focused on usability and integration:
*   **Smooth Streaming:** #9374 requests optional paced text reveal for streaming replies to reduce "jerky" output.
*   **Skill Security:** #9179 proposes hardening the skill scanner against disguised prompt injections and remote-payload scripts.
*   **Cross-Device Management:** #9445 and related PRs (#9395, #9427) signal a roadmap priority for unifying sign-in across local, hosted, and web-app deployments.
*   **Web Search Plugins:** #9444 adds plugin support for web search, indicating an open architecture strategy.
*   **Full-Dux Voice:** #9417 adds voice chat with handoffs, a significant UX addition.

#### 7. User Feedback Summary
Users are reporting a mix of satisfaction with new capabilities (voice chat, unified console UI) and frustration with stability and connectivity issues. The most prominent pain points are:
*   **Cross-Device Login:** Difficulty managing node limits when switching computers (addressed in PR #9445).
*   **Relay/Network Connectivity:** 503 errors and WSS handshake failures (#9362) are recurring themes.
*   **MCP Tool Activation:** Confusion regarding the "saved but not active" status of MCP clients like GitHub (#9410).
*   **Media Management:** Reference to #9295/#9401 regarding inline base64 images permanently residing in history and not participating in tool result trimming.

#### 8. Backlog Watch
*   **#9362 (Relay 503):** Requires maintainer attention to resolve the WSS handshake rejection, as it blocks the "Add to phone" feature.
*   **#9410 (MCP GitHub 503):** Needs clarification or a fix for the MCP client activation logic.
*   **#7966 (Session after provider switch):** A long-standing bug (since September) affecting session continuity; despite 6 comments, no clear resolution is visible in the recent activity.
*   **#9442 (Disconnect old nodes):** Recently merged, but worth monitoring for edge cases in device management.
*   **#8686 (Plugin data directory):** Closed recently, but the underlying concern about destructive file operations by third-party plugins remains a relevant backlog item for audit trails.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

### ZeroClaw Project Digest - 2026-12-23

**Today's Overview**
The ZeroClaw project shows significant momentum heading into the end of the year, with 17 open issues and 50 active PRs updated in the last 24 hours. The activity level is high, indicating an intense development sprint to close out 2026. Despite the volume of changes, no new releases were published today, suggesting the team is focused on stabilizing and integrating existing work rather than tagging versions. The project continues its trajectory as a robust AI agent framework, with recent commits addressing critical security scans and infrastructure improvements.

**Releases**
No new releases were published on 2026-12-23. The project remains on its current release cycle, with development activity concentrated in the `master` branch. Users should expect upcoming version tags once the current batch of high-priority PRs, particularly those addressing security advisories and provider stability, are merged and vetted.

**Project Progress**
Today saw 7 PRs merged or closed, alongside 43 new open PRs. Significant progress was made in provider and channel infrastructure: the `piper` TTS provider was updated to use its native HTTP API (`PR #13532`), and capabilities for structured model output preservation were expanded (`PR #12999`). Durable session history activation across all application entrances landed in a major PR (`PR #13084`), while security hardening continued with dependency bumps to address `RUSTSEC` advisories (`PR #13595`). The merging of the `zeroclaw user` password lifecycle commands (`PR #11265`) also represents a key usability milestone.

**Community Hot Topics**
The most discussed issue today is `#13577`, proposing an opt-in pre-turn decision model layer for routing and orchestration, which has already garnered community attention with a comment posted on 2026-12-22. Security and stability remain top concerns, highlighted by two advisory scan failures (`#13509` and `#13586`) tracking multiple `RUSTSEC` vulnerabilities (e.g., `RUSTSEC-2026-0691`). On the PR side, `#13607` and `#13606` regarding Lark channel attachment handling are the latest additions, reflecting the project's expanding multi-channel support.

**Bugs & Stability**
Bug activity today is focused on runtime diagnostics and channel integrity. A notable stability issue involves the service-installed daemon (`#10821`), which emits no tracing to stderr without the `--verbose` flag, causing the log viewer to present stale data as current. Channel transcript hydration bugs (`#12279` and `#13605`) address message loss and overwriting during startup restore. While no critical crashes were reported today, the unresolved advisory scans indicate an urgent need for dependency updates to maintain a secure baseline.

**Feature Requests & Roadmap Signals**
The feature request pipeline is heavy on provider integration and memory capabilities. Key signals include the addition of opt-in mid-turn steering for WeChat iLink (`PR #13508`) and the proposed pre-turn decision model layer (`#13577`). There is also a clear push toward enhancing the PostgreSQL memory backend with actual vector search (`#13585` and `PR #12451`). The volume of "adapt Anthropic and Bedrock" work (`PR #10611`) suggests ongoing refinement of LLM compatibility layers.

**User Feedback Summary**
User feedback, as reflected in the issue tracker, reveals a mix of frustration with diagnostic opacity and appreciation for granular control. The "silently dropped" malformed SOP issue (`#9786`) remains a persistent pain point, where users cannot distinguish between a missing file and a corrupted configuration. Similarly, the `thinking.display` enum narrowing bug (`#10617`) causes 400 errors on specific Claude models, impacting the user experience. Conversely, the community is actively engaging with new capabilities like the `VoiceWakeChannel` transcription fallbacks (`#13603` and `#13604`), indicating a demand for more robust, deployment-wide configuration options.

**Backlog Watch**
Several important items require maintainer triage. Issue `#7431` (pre-turn tool elicitation hints) and `#7951` (effort-based local/cloud model routing) have been open since June and June respectively, with "in-progress" status but no recent merges, suggesting they may be parked or awaiting specific infrastructure. PR `#13084` (durable session history) is massive in scope and may need a maintainer review to ensure it integrates cleanly with the rest of the codebase. Additionally, the recurring advisory scan failures (`#13509`, `#13586`) need immediate attention to clear the CI pipeline before a new release can be cut.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*