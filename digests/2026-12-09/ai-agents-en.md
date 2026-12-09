# OpenClaw Ecosystem Digest 2026-12-09

> Issues: 166 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-09 10:54 UTC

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

# OpenClaw Project Digest
**Date:** 2026-12-09

## 1. Today's Overview
OpenClaw remains in an active development cycle with significant operational traffic. As of 2026-12-09, the project reports 166 open issues and 500 open PRs, reflecting sustained contributor engagement. A single release (v2026.12.6) was published recently. The volume of merge activity (259 merged/closed PRs in the last 24h) indicates a healthy merge pipeline, though the high issue count suggests ongoing stability challenges. The project appears to be in a feature-completion and stabilization phase ahead of the next major release.

## 2. Releases
**v2026.12.6** was published recently. The release notes and changelog contain identical content formatted for documentation. No specific breaking changes or migration notes are detailed in the release metadata beyond the standard version bump. Users upgrading should consult the full release notes on the documentation site for granular changes.

## 3. Project Progress
In the last 24 hours, **259 PRs were merged or closed**. Key merged contributions include:
*   **PR #216838**: Fixes Discord voice turn execution, ensuring approved command results are returned to the originating voice turn.
*   **PR #216835**: Restores web-search and model-connection browser checks on the real Gateway.
*   **PR #216836**: Improves filename readability in Chat Details output lists.
*   **PR #216834**: Adds warnings for inactive security-boundary PRs to prevent unexpected closure.
*   **PR #216815**: Fixes personal-profile media flow through Tailscale, closing issue #188268.
*   **PR #216633**: Fixes Android Swarm worker queuing to prevent stale workers from generating replies.

These merges address immediate user-facing bugs, protocol management, and cross-platform compatibility.

## 4. Community Hot Topics
The most active discussions today center on stability and platform-specific workflows:

*   **Issue #216827** (`openclaw/openclaw Issue #216827`): A critical Control UI bug where the session panel fails with "unknown session catalog: pi" on Windows. This impacts usability for Windows hosts using the ACP agent.
*   **Issue #216820** (`openclaw/openclaw Issue #216820`): Users get stuck on "Connect" in the Control UI after reloading tabs with a Tailscale personal profile, despite the Gateway accepting login.
*   **PR #216815** (`openclaw/openclaw PR #216815`): The corresponding fix for the Tailscale media issue, indicating this was a high-priority blocker.
*   **Issue #216716** (`openclaw/openclaw Issue #216716`): A long-standing session transcript growth problem where the main session ID never rotates, starving project memory recall at a hard-coded 1s budget.
*   **PR #216674** (`openclaw/openclaw PR #216674`): A fix ensuring disabled Windows Gateways remain runnable after switching from npm to Git installations, addressing a frustrating migration path.

## 5. Bugs & Stability
Today saw several critical stability and crash-related reports:

*   **Issue #216809** (`openclaw/openclaw Issue #216809`): A **P1 Regression** where an update from 3.12.2026 to 6.12.2026 causes the gateway to refuse to start, and `doctor` becomes non-functional. This is a blocking issue for upgrade paths.
*   **Issue #216754** (`openclaw/openclaw Issue #216754`): On macOS, Bun reports reinstallation success while the Gateway continues serving the previous release, creating a version drift scenario.
*   **Issue #216817** (`openclaw/openclaw Issue #216817`): Long project names push other columns out of view in the Projects list, a significant UX friction issue on mobile/Sessions view.
*   **Issue #215215** (`openclaw/openclaw Issue #215215`): Gateway child exits silently (exitCode=1) on Windows after main-thread stalls during plugin dependency-health scans. The supervisor restarts the child, but no crash dump is produced.
*   **Issue #216805** (implied by #216809 context): Doctor fails to resolve schema mismatches related to FTS tables, as noted in a recent closed issue #210736 regarding untrusted MEMORY.md.

Several of these have corresponding open PRs aiming to fix the underlying causes (e.g., PR #216837 for Linux NVIDIA crashes, PR #216674 for Windows Gateway switching).

## 6. Feature Requests & Roadmap Signals
Feature activity today focused on polish and platform parity:

*   **Issue #216832** (`openclaw/openclaw Issue #216832`): A request to allow users to reset their OpenClaw ID password after signing in with an email code, addressing account access friction for preview users.
*   **Issue #216833** (`openclaw/openclaw Issue #216833`): A request for a "Leave Claw" feature for invited members to exit a Claw from the "My Claws" interface without owner intervention.
*   **PR #216831** (`openclaw/openclaw PR #216831`): CI pipeline fix to use the qualification pager for stable Android clients, ensuring release validation runs against the correct scenario.
*   **PR #216839** (`openclaw/openclaw PR #216839`): A QA lab fix to restore inline "Allow once" buttons for system-agent approvals in chat, addressing a regression in the approval workflow.
*   **PR #216597** (`openclaw/openclaw PR #216597`): Fixes chat error notices to remain available offline after server disconnection.

## 7. User Feedback Summary
User feedback today highlights a mix of **upgrade instability** and **cross-platform UX gaps**.
*   **Positive signals**: The merge of PR #216838 and #216815 indicates active resolution of critical integration bugs (Discord/Telegram and Tailscale), improving reliability for power users.
*   **Dissatisfaction**: The high volume of "diamond lobster" (critical/blocker) and "silver shellfish" (high severity) issues indicates that recent releases have introduced or failed to resolve significant stability regressions. The inability to downgrade or the `doctor` tool failing post-update (#216809) is a major pain point for the user base.
*   **Platform Specifics**: Windows users face specific hurdles with Gateway switching and plugin health scans (#215215, #216674), while macOS/Bun users report version drift issues (#216754). iOS users continue to report rendering and serialization inefficiencies, though many are addressed by recent PRs (#215947, #215800).

## 8. Backlog Watch
Several important items require maintainer triage and are at risk of aging:
*   **Issue #216827** (Control UI "unknown session catalog: pi"): Needs immediate review for the Windows ACP agent workflow.
*   **Issue #216809** (Update regression breaking gateway/doctor): A P1 blocker affecting all upgrade paths; needs prioritization to prevent user lock-out.
*   **Issue #216716** (Unbounded session transcript): A systemic memory/performance risk for long-term installations.
*   **PR #216834** (Security-boundary inactivity warning): A process improvement that ensures the backlog of security-sensitive PRs is managed correctly.
*   **Issue #216517** (Agents not turn-based): A fundamental architecture question regarding owner-delegated authority and follow-up turns, which has broad implications for agent autonomy features.

**Project Health Indicators:**
*   **Activity**: High (500 PRs open, 166 issues).
*   **Release Cadence**: Frequent (v2026.12.6 recent).
*   **Severity Distribution**: Active bug smoldering (many P1/P2 crashes and session-state issues) alongside feature completion.
*   **Merge Velocity**: Strong (259 merges in 24h), suggesting the team is actively clearing the queue.

---

## Cross-Ecosystem Comparison

### 1. Ecosystem Overview
The personal AI assistant and agent open-source ecosystem in late 2026 is characterized by a bifurcation between **active feature development and stabilization phases**. High-traffic projects like OpenClaw and Hermes Agent are in intense post-v1.0.0 refinement cycles, addressing critical stability regressions and platform parity (Windows/macOS/Bun). Meanwhile, smaller or specialized forks (PicoClaw, NanoClaw, ZeroClaw) focus on integration, infrastructure hardening, and migration tooling. The landscape shows a strong trend toward **cross-platform compatibility** (Tailscale, iMessage, Signal, QQ) and **session hygiene**, with significant community concern regarding upgrade stability, configuration transparency, and agent autonomy.

### 2. Activity Comparison

| Project | Open Issues | Open PRs | Release Status | Health Score* |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 166 | 500 | v2026.12.6 (Recent) | **High Activity / High Risk** |
| **NanoBot** | 11 | ~6 | v0.5.0 (Stable) | **Active Maintenance** |
| **Hermes Agent** | ~10 (Updated) | 50 (Active) | v1.0.0 "Olympus" (Major) | **Production / Growing Pains** |
| **PicoClaw** | 0 | 9 | None (Maintenance) | **Stable / Integration** |
| **NanoClaw** | 0 | ~4 | v2026.11.0 (RC) | **Stable / Image Refresh** |
| **LobsterAI** | 1 | 13 | None (Active) | **High Velocity / Policy Stress** |
| **CoPaw** | 6 | ~37 | v2.3.1-beta (Beta) | **Healthy / Stabilizing** |
| **ZeroClaw** | 19 | 50 | None (Active) | **High Velocity / Refactoring** |
| **Hermes Agent** (Note: Duplicate entry in source, consolidated above) | | | | |
| **Other Projects** (IronClaw, Moltis, ZeptoClaw, ZeroClaw duplicate) | 0 | 0 | N/A | Inactive |

*\*Health Score is a derived metric based on issue/PR velocity, release recency, and critical bug density.*

### 3. OpenClaw's Position
OpenClaw dominates the ecosystem as the **core reference implementation** with the highest volume of activity (500 open PRs, 166 issues). Its technical approach is distinguished by a **modular "Claw" architecture** focusing on cross-platform Gateway integration (Tailscale, Discord, Telegram) and a sophisticated session management system. Compared to peers:
*   **vs. NanoBot/Hermes**: OpenClaw has a broader scope (full personal assistant vs. specialized agents) and a higher merge velocity (259 PRs/24h), but faces more acute "upgrade regression" issues (e.g., the v3.12.2026 to 6.12.2026 gateway failure).
*   **vs. ZeroClaw/CoPaw**: OpenClaw offers more immediate feature richness and platform integrations but has a steeper learning curve and higher operational overhead. ZeroClaw and CoPaw are more modular or framework-oriented, respectively.
*   **Community Size**: It possesses the largest community and contributor base, evidenced by the sheer volume of merged PRs, though this correlates with a higher volume of user-reported stability bugs.

### 4. Shared Technical Focus Areas
Across the ecosystem, several critical requirements emerge:
*   **Cross-Platform Session Stability**: All major projects (OpenClaw, Hermes, NanoClaw, CoPaw) are actively fixing session isolation, context leakage, and platform-specific bugs (Windows Gateway, macOS Bun drift, Linux NVIDIA crashes).
*   **Configuration & Migration Transparency**: A strong consensus is forming around the need for better documentation and behavior regarding config keys. Issues like "dead config knobs" (ZeroClaw) and "history Pruning" (CoPaw) highlight a need for discoverability.
*   **Infrastructure Hardening**: There is widespread activity in container image updates (NanoClaw), dependency management (Hermes Python site-packages), and CI pipeline stability (OpenClaw, PicoClaw).

### 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | NanoBot | CoPaw | ZeroClaw |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Feature Focus** | Full personal assistant, Discord/Tg integration, Account Mgmt | Production AI platform, Skills/Plugins, TTS/STT | Lightweight chat assistant, Memory stability | Agent orchestration, Multi-provider, Memory (ReMeLight) | Runtime management, SOP agents, Migration tools |
| **Target User** | Power users, Developers building custom agents | Enterprises, Power users seeking "Olympus" stability | Developers, niche platform users (QQ, Signal) | AI researchers, Multi-LLM users | Developers, migration users |
| **Architecture** | Monorepo Gateway + Client (Go/TS) | Desktop Gateway (Python/TS) | Embedded/ lightweight (Go/TS) | Framework + UI (TS/React) | Runtime orchestrator (Python/Go) |
| **Maturity Stage** | Feature-completion / Stabilization | Major release (v1.0.0) aftermath | Maintenance / Bug fixes | Beta / Feature refinement | Active refactoring / Simplification |

### 6. Community Momentum & Maturity
*   **Rapidly Iterating**: **ZeroClaw** and **Hermes Agent** show the highest recent PR merge rates (50+), indicating active development cycles, though Hermes is currently stressed by v1.0.0 growing pains.
*   **Stabilizing**: **PicoClaw**, **NanoClaw**, and **NanoBot** are in maintenance phases with low issue counts, focusing on polishing existing features and infrastructure.
*   **High Velocity / High Risk**: **OpenClaw** and **LobsterAI** have high activity but are plagued by critical stability regressions and user dissatisfaction regarding upgrade paths and policy enforcement, respectively.

### 7. Trend Signals
*   **The "v1.0.0" Reckoning**: The Hermes Agent v1.0.0 release has surfaced critical post-launch stability issues (Python site-packages wipes, session lag), signaling that the industry is moving past the "beta" label but facing new challenges in out-of-the-box reliability.
*   **Session Hygiene as a Differentiator**: Context leakage and transcript bloat are universal pain points. Projects that solve session isolation and memory efficiency (e.g., CoPaw's immutable parent chains, NanoBot's budget handling) will likely see higher adoption.
*   **Migration Friction**: The pain of migrating between frameworks (e.g., ZeroClaw's `openclaw` migration bug) is a significant barrier to entry for new users, suggesting a future trend toward standardized APIs or "golden images" for agent deployment.
*   **Platform Parity as a Necessity**: The sheer volume of Windows/macOS/Linux specific bugs (OpenClaw, Hermes, CoPaw) indicates that cross-platform deployment is no longer a "nice-to-have" but a core requirement for survival in the personal AI agent market.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

**NanoBot Project Digest - 2026-12-09**

### 1. Today's Overview
NanoBot shows healthy recent activity with 11 issues updated in the last 24 hours (3 open/active, 8 closed) and a significant volume of 52 PRs processed (6 open, 46 merged/closed). Despite no new releases today, the merge rate indicates steady progress toward stabilizing the v0.5.0 codebase. The project appears to be in an active maintenance phase, focusing on bug fixes, UI refinements, and cross-platform compatibility ahead of a potential future release.

### 2. Releases
No new releases were published today. The latest activity centers on internal refinements and bug fixes for the existing v0.5.0 version.

### 3. Project Progress
A substantial 46 PRs were merged or closed today, reflecting a focused development push. Key advancements include:
*   **WebUI Polish:** Improvements to channel icon display (PR #7101), IME input handling (PR #7090), and composer layout logic (PR #7049).
*   **Agent & Memory Stability:** Fixes for reasoning budget handling on Claude models (PR #7098), preserving inline attachment references during paste operations (PR #6832), and optimizing idle memory compaction (PR #7057).
*   **Cross-Platform & Channel Fixes:** Resolutions for QQ attachment timeouts (PR #7092), normalizing message IDs to prevent subagent reload breaks (PR #7096), and stabilizing Telegram menu expectations (PR #6820).
*   **Infrastructure:** Updates to desktop installer runtime preservation (PR #6836) and workspace folder picker enhancements (PR #6909).

### 4. Community Hot Topics
The most discussed issue is **[#7084](https://github.com/HKUDS/nanobot/issues/7084)** ("Significant context leaking between rooms/channels/chats since v0.5.0"), with 6 comments. Users report that agent responses in one channel occasionally carry context from unrelated conversations, making sessions feel "merged." This indicates a regression in session isolation introduced in the v0.5.0 upgrade.

Another highly active discussion is **[#7062](https://github.com/HKUDS/nanobot/issues/7062)** ("perf(session): long-running chats materialize the whole transcript on load"), which has 9 comments. This performance issue highlights that RSS (memory) usage scales with the entire chat history rather than cached context, a critical concern for long-running assistants.

### 5. Bugs & Stability
Several stability issues were addressed today:
*   **Critical:** PR #7098 fixes a regression where Claude models' manual thinking budgets (`xhigh`/`max`) provided less budget than `high`.
*   **Medium:** PR #7096 resolves integer message ID handling, preventing subagents from becoming "unreadable" after restart (linking to the closed issue #7053).
*   **Medium:** PR #7092 raises the QQ attachment upload timeout from 5s to 120s to prevent random failures for files over 2MB.
*   **Open/Active:** Issue #7077 reports that tools from internal MCP servers are not being called in v0.5.0, and Issue #7100 notes that Dream and Heartbeat lose run history after a gateway restart.

### 6. Feature Requests & Roadmap Signals
While no new feature requests dominated today, the merge of PR #6878 ("restrict new profiles to their workspace by default") signals a continued focus on security and permissions modeling. The activity around session isolation (#7084) and transcript materialization (#7062) suggests the roadmap is currently prioritizing **stability, session hygiene, and performance optimization** over major new capabilities.

### 7. User Feedback Summary
Users are experiencing tangible friction with the v0.5.0 upgrade. The primary pain points are **context leakage between isolated chats** and **performance degradation in long-running sessions**. The QQ attachment timeout issue represents a niche but frustrating technical hurdle for that user base. Overall satisfaction appears hindered by the "merged session" feeling described in #7084, where users lose track of which conversation the AI is actually referencing.

### 8. Backlog Watch
*   **#7077** ([bug] Tools from internal MCP Servers are not being called): 3 comments, created Dec 8. This is a functional blocker for users relying on custom tool ecosystems and requires maintainer investigation.
*   **#7100** ([bug] Dream and Heartbeat lose run history): Created and updated today (Dec 9). This data-loss issue affecting scheduled jobs needs immediate attention to prevent silent failures in automation workflows.
*   **#7082** (WebUI support for channel session sources): Closed today, but reflects an ongoing user need for better visibility into cross-channel session provenance, suggesting this remains a relevant feature request for the roadmap.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent Project Digest
## Generated on 2026-12-09

### 1. Today's Overview
The Hermes Agent project hit a major milestone on December 9, 2026, releasing version 1.0.0 "The Olympus Release," marking its graduation to a stable production platform. The day was characterized by intense development activity with 17 issue updates and 50 PR activity, including 11 merged closures. The project demonstrates robust health with a balanced flow of bug fixes, new features, and infrastructure improvements. The release of v1.0.0 represents the culmination of significant architectural work, though it has already surfaced several stability concerns regarding session management, Python dependency handling, and MCP integration.

### 2. Releases
**Hermes Agent v1.0.0+canary.20261209T065445Z (canary.20261209T065445Z-v1.0.0)**
*   **Release Date:** December 9, 2026
*   **Classification:** Major (v1.0.0)
*   **Key Changes:** The "Olympus Release" represents a stable, production-ready milestone. While the full changelog is truncated in the data, the release tag suggests comprehensive updates across the platform.
*   **Breaking Changes/Migration:** The release notes mention "Full CI pipeline / Python tests / e2e" with some test harness "reds," specifically noting a provider moved to the google plugin (removed in #166103) and a Windows x64 in-app update success. Users upgrading from earlier alpha/beta versions should anticipate configuration adjustments related to plugin providers and potential updates to their Python environments, as the bundled gateway Python site-packages are noted to be volatile in current bug reports.

### 3. Project Progress
Today saw significant momentum in both bug fixing and feature delivery. A total of 11 PRs were merged/closed, driving the project forward across multiple dimensions:
*   **MCP & Tooling:** PR #166752 successfully fixes the ACP editor MCP timeout issue, ensuring configured `timeouts.mcp.tool_call` settings are honored instead of being hardcapped at 30 seconds. PR #166735 introduces "plain MCP install" capabilities directly into `manage_connections`, reducing dependency on Nous Portal.
*   **Skills & Config Stability:** PR #166754 is a critical fix for `agent/skill_utils.py`, ensuring that when `config.yaml` is unparsable, the system keeps the "last good skill config" rather than returning an empty dictionary `{}`, preventing the silent loss of disabled skill settings.
*   **Profile Management:** PRs #166747 and #166746 address "delete incomplete" states and clone login warnings, refining the profile lifecycle and authentication state management.
*   **Windows & Testing:** PR #166751 isolates PowerShell console code page issues in Windows testing to resolve parallel CI flakes.

### 4. Community Hot Topics
The most active discussions today centered on the new v1.0.0 release and immediate regressions:
*   **Release Validation (#166737):** A bug report highlights that wide tables in the CLI/MDE collapse into run-on lines when rendered through Markdown(), indicating rendering regressions in the new desktop redesign.
*   **Model Authentication (#166755):** A critical P2 bug where the model picker incorrectly reports `external_process` provider plugins as `authenticated: true` even when the underlying CLI is logged out (e.g., Claude Code). This creates a misleading UI state regarding available capabilities.
*   **Cron Timing (#166734):** Users report cron jobs firing up to 60 seconds late, synchronized to the exact second the gateway booted, making scheduled tasks unpredictable.
*   **TTS Normalization (#166217):** A recently reported bug (created Dec 8) where the TTS cleaner silences numeric ranges (e.g., `-7…-12°C`) and drops `/` between non-ASCII words, degrading spoken output quality.

### 5. Bugs & Stability
The most pressing stability bugs reported today relate to the v1.0.0 debut:
*   **Session State & Performance (#127684):** A P2 performance bug where switching to long sessions causes several seconds of lag before the first paint, degrading with app uptime. This is a core UX blocker for the new desktop redesign.
*   **Python Dependency Wipe (#138689):** A significant regression where closing and re-opening Hermes Desktop wipes the bundled gateway Python's `site-packages`, silently losing third-party plugin dependencies (yaml, spacy, numpy, etc.).
*   **MCP Timeout Override (#166736):** In v1.0.0, MCP servers configured via ACP editor ignore the user-configured `timeouts.mcp.tool_call`, being hardcapped at 30 seconds. PR #166752 addresses this.
*   **409 Retry Logic (#166745):** A bug where `Retry-After` headers nested under `error.provider_specific_fields.headers` are ignored by the LiteLLM/OpenAI flex shape, potentially causing uncontrolled retry storms.

### 6. Feature Requests & Roadmap Signals
Several requests align with the v1.0.0 vision and upcoming refinements:
*   **Session State Indicators (#166740):** A P3 feature request to show "working/needs-input" marks on desktop chat tabs, mirroring the sidebar row. This directly addresses the "cold start" usability issue in the new tab-based interface.
*   **Project Disclosure UX (#166733):** Reports of carets in the redesigned sidebar turning into menus on hover, indicating refinement needs for the project expansion affordance.
*   **Inbox Routing (#166753):** A bug where the `inbox` delivery target is accepted by the scheduler but hidden from the Desktop/Web UI delivery checkboxes, blocking routing.

### 7. User Feedback Summary
User feedback today paints a picture of a powerful platform transitioning to stability. The community is actively testing v1.0.0, reporting a mix of "expected growing pains" and "regressions from the new architecture." There is a strong demand for reliability in the Python plugin environment and accurate state indicators in the desktop UI. The authentication state reporting bugs (#166755) are particularly concerning as they break the trust model between the user, the model picker, and the connected providers. Overall, satisfaction is high regarding the feature set of the Olympus release, but confidence in the "out-of-the-box" stability is currently being stressed by the reported site-packages wipes and session lag.

### 8. Backlog Watch
*   **#138689 (Python site-packages wipe):** Open since Oct 15, this is the highest-priority stability bug currently. It requires immediate maintainer attention to prevent user data/plugin loss on app restart.
*   **#166755 (Auth state):** Created today, this needs a quick triage to prevent misleading model availability.
*   **#166426 (Follow-up):** PR #166725 was merged today to address findings from this re-review, focusing on fencing and recovery races in the gateway. Maintenance appears active on this front.
*   **Long-term Issues (#127684, #100946):** These older performance and cron bugs remain open but are balanced by the high velocity of recent merges, suggesting the maintainer team is in "fix-it mode" following the v1.0.0 launch.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Generated on:** 2026-12-09
**Repository:** [github.com/sipeed/picoclaw](https://github.com/sipeed/picoclaw)

## 1. Today's Overview
The PicoClaw project shows **minimal activity** for 2026-12-09. With zero issues updated in the last 24 hours and no new releases, the project is currently in a stable, maintenance phase. The most significant event is the merging of 9 Pull Requests, the largest being #2810, which synced the fork with ~1095 commits from the upstream `main` branch and forward-ported customizations. Overall, activity has shifted from feature development to integration and bug-fix consolidation.

## 2. Releases
No new releases were published today. The project has no latest releases listed in the provided data. Given the recent heavy sync activity (PR #2810), a new release candidate or version bump is likely pending final validation of the merged changes.

## 3. Project Progress
**Nine Pull Requests were merged/closed today.** The standout merge is:
- **#2810**: A massive sync operation merging ~1095 commits from `sipeed/picoclaw` `upstream/main` (last synced at `7ea7bb0`). It also forward-ports 6 customization commits onto the upstream's restructured layout. This restructuring splits the agent loop into `agent_*.go`, reorganizes tools into `pkg/tools/{fs,integration}/`, and moves channel configuration. This suggests a major refactoring effort to align with upstream changes and improve code maintainability.
- **#1551, #1546, #1543, #1558, #1555, #1559**: A series of "fix" PRs by author `xuwei-xy`, each merging subsets of other open PRs (e.g., #1543 merged #1520 for Launcher dockerfile, #1519 for Config docs, #1518 for Cron service). These indicate active maintenance and incremental feature integration (docker, docs, cron).

## 4. Community Hot Topics
The most active item is **PR #2810** (updated today), which garnered attention due to its scale. It represents the project's effort to catch up with upstream developments and restructure the codebase.
Other highly active PRs include the series merged by `xuwei-xy` (e.g., #1551, #1546), which, while having fewer comments than #2810, show a pattern of merging "fix" PRs that likely address community-reported issues or feature requests. The underlying need appears to be keeping the fork current with the main project while integrating specific operational improvements (CI/CD, documentation, cron services).

## 5. Bugs & Stability
No bugs or crashes were reported in the last 24 hours (0 issues updated). However, the merged PRs indicate ongoing stability work:
- **#257** (Closed 2026-12-09): Temporarily disabled UPX compression due to it doubling memory consumption. This is a notable stability fix impacting deployment package size.
- **#2363** (Closed 2026-12-08): Fixed WebSocket authentication and standardized header casing. This addresses a bug in the channel domain, improving reliability for networked AI agent operations.
Overall, the project appears stable, with recent focus on memory optimization and authentication fixes.

## 6. Feature Requests & Roadmap Signals
Analysis of merged PRs reveals several roadmap signals:
- **Infrastructure & Automation**: PR #1518 (Cron service) and #1515 (Cron command) merged recently suggest a focus on scheduling and automation features.
- **Developer Experience**: PR #1519 (Config docs) and the Launcher dockerfile (#1520) indicate efforts to improve onboarding and configuration for users.
- **Code Structure**: The massive restructure in #2810 (splitting agent loops, reorganizing tools) signals a long-term roadmap focused on modularity and scalability of the AI agent framework.

## 7. User Feedback Summary
User feedback, as inferred from PR activity, reflects a mix of **operational needs and technical refinements**.
- **Positive signals**: The merge of documentation PRs (#1519) and launcher improvements (#1520) suggest the maintainers are responding to user needs for easier setup and better docs.
- **Technical constraints**: The temporary disabling of UPX compression (#257) highlights a pain point regarding memory usage, a critical concern for AI agent deployments on resource-constrained devices (typical for the "sipeed" hardware focus).
- **Integration**: The focus on WebSocket auth (#2363) and channel config indicates users are deploying PicoClaw in networked, real-time agent scenarios, requiring robust communication protocols.

## 8. Backlog Watch
Several long-unanswered or large-scale items require maintainer attention:
- **PR #2810** ("Sync with upstream/main"): While merged today, the sheer volume of ~1095 commits and the forward-porting of customizations suggests this was a "catch-up" effort. Maintainers should monitor for merge conflicts or regressions resulting from this deep restructuring.
- **Series of "fix" PRs by xuwei-xy**: The pattern of merging #1327-#1344, #1381-#1390, and #1467-#1520 indicates a backlog of fixes that were queued and processed. It would be beneficial to verify if any of these addressed critical community issues that have been resolved.
- **Legacy issues**: With 0 open issues currently, the backlog appears cleared for now, but the project should watch for new issues arising from the recent code restructuring in #2810.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw Project Digest
**Date:** 2026-12-09

## 1. Today's Overview
The NanoClaw project shows **minimal activity** for 2026-12-09, with no new issues or releases posted in the last 24 hours. The core development focus remains on the **agent image refresh pipeline**, as evidenced by three PRs updating hardened container images for the v2026.11.0 release. Community engagement is concentrated on stabilizing the Signal adapter and iMessage backend, with four merged PRs addressing router logic, permissions, and cross-session context propagation. Overall project health appears stable, though the volume of merged PRs suggests a push toward the upcoming v2026.11.0 release candidate phase.

## 2. Releases
No new releases were published today. The most recent activity involves internal image bumps for the v2026.11.0 series (see section 3).

## 3. Project Progress
**4 PRs merged/closed today:**
*   **#4655**: Fix router to silently drop denied admin slash commands when not waking. Prevents non-admin users from triggering `/clear` commands on accumulative wiring configurations.
*   **#4653**: Fix cross-session-context to carry `platformMessageId` on live sibling echoes. Ensures wake-context providers can accurately identify which platform messages a session already holds.
*   **#4652**: Fix permissions to skip user upsert in name-prompt interceptor when no prompt matches. Prevents unnecessary user creation from plain unmentioned chatter in unwired channels.
*   **#4648**: Fix iMessage backend to run the local backend natively on `@spectrum-ts/imessage-local`. Addresses reliability issues where messages to some contacts never arrive or are sent as SMS instead of iMessage.

**Feature advancements:** The merged router and permissions PRs refine the agent's engagement and user-management logic, while the iMessage fix improves cross-platform messaging stability.

## 4. Community Hot Topics
The most active discussions today center on **Signal adapter consolidation** and **image management**:
*   **#3837** ([OPEN](https://github.com/nanocoai/nanoclaw/pull/3837)): Consolidates Signal adapter fixes for attachment, DM-routing, and outbound-queue. Highlights the project's effort to align the Signal adapter with the standard inbox mechanism used by other chat adapters.
*   **#3838** ([OPEN](https://github.com/nanocoai/nanoclaw/pull/3838)): Documents the Signal attachment and DM-routing fixes. Aids troubleshooting for users implementing Signal integration.
*   **#4651, #4656, #4657** ([OPEN](https://github.com/nanocoai/nanoclaw/pull/4651), etc.): Three OPEN PRs from the `nanoclaw-image-refresh[bot]` updating the hardened agent images for v2026.11.0. These indicate an active CI/CD pipeline for container security updates.

## 5. Bugs & Stability
**Critical stability fixes merged today:**
*   **#4648 (iMessage)**: High impact. Reports messages to some contacts never arriving or arriving as SMS instead of iMessage, including the owner's own DM. The fix enables native execution on the local backend.
*   **#4655 (Router)**: Moderate impact. Fixes a gate logic issue where admin slash commands were incorrectly processed when `wake=false`, potentially exposing unintended command handling.
*   **#4653 (Cross-session context)**: Low impact. A data consistency fix ensuring `platformMessageId` is propagated across session echoes.

No new crashes or regressions were reported in the last 24h; the active bugs are primarily integration-focused (iMessage, Signal).

## 6. Feature Requests & Roadmap Signals
Signals for the next development cycle are evident in the OPEN PRs:
*   **Linear Agents API** (#4650): Allows Linear channel agents to be @-mentioned or assigned via a `LINEAR_MODE=agent-sessions` environment variable, opting out of answering every comment. This suggests a roadmap move toward more specialized AI agent modes in specialized workflow tools.
*   **Agent Image Hardening**: The three image refresh PRs (#4651, #4656, #4657) signal a commitment to updating the underlying LLM/runtime environment, likely aligning with the v2026.11.0 release timeline.

## 7. User Feedback Summary
User feedback today reflects a focus on **integration reliability and agent control**:
*   **iMessage Users**: Experiencing delivery failures and SMS fallback issues, seeking a stable local backend solution.
*   **Signal Users**: Require better attachment handling and direct messaging routing, indicating the adapter is a focus for early adopters of multi-platform support.
*   **Linear Users**: Requesting more granular control over agent participation (`agent-sessions` mode) rather than having the AI respond to every comment.

## 8. Backlog Watch
**Items needing maintainer attention:**
*   **#3837 & #3838** (OPEN since 2026-09-16): These stale PRs have been open for over 3 months. While they consolidate Signal fixes and documentation, their longevity suggests a need for maintainer review or integration to unblock the Signal adapter development.
*   **Image Refresh Pipeline**: The bot-driven PRs (#4651, #4656, #4657) are merging frequently. Maintenance should ensure these automated updates do not conflict with manual release tags or introduce breaking changes to the agent runtime.

[GitHub Project Link](https://github.com/qwibitai/nanoclaw)

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

### **LobsterAI Project Digest**
**Generated on:** 2026-12-09
**Repository:** [netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)

---

#### **1. Today's Overview**
LobsterAI exhibited a highly active development day on 2026-12-09, merging **13 closed Pull Requests** while maintaining a single open Issue concerning account suspension. The project demonstrates robust engineering velocity with significant focus on remote session management, DSH (Distributed Session Handling) stability, and coworking features. However, the emergence of a user account ban appeal highlights ongoing concerns regarding policy enforcement and user trust in the platform's risk management systems. Overall, the project health is strong from a code contribution standpoint, but community management requires attention.

#### **2. Releases**
No new releases were published today. The project remains on its latest existing version. Given the volume of merged PRs focusing on core architecture and remote stabilization, a minor version bump is likely imminent, but no tagging activity occurred in the last 24 hours.

#### **3. Project Progress**
Today saw **13 PRs merged**, reflecting a focused effort on refining the remote and DSH (Distributed Session Handling) infrastructure.
*   **DSH Stability:** PRs #3349, #3343, and #3346 addressed critical session reaping, turn failure handling, and legacy reconciling runs, respectively. These fixes are essential for preventing stalled agents and ensuring ownership consistency across sessions.
*   **Remote & Collaboration:** Significant work was done on ownership probing (#3340) and presentation syncing (#3339). PR #3348 refined the session approval mechanism, likely improving the security posture for external tool integration.
*   **UI/UX:** PR #3341 and #3344 focused on auto-scroll behavior and turn billing accuracy, improving the day-to-day user experience in the coworking interface.

#### **4. Community Hot Topics**
The most critical community item is **Issue #3345** regarding a disabled account.
*   **Analysis:** A user reported their account was disabled shortly after using a "DSH signing plugin" for automation. The user claims the action was personal "laziness" without malicious intent or commercial use.
*   **Need:** This underscores a significant pain point regarding the sensitivity of the platform's anti-abuse/fraud detection systems. Users are seeking a clear appeal process and transparency regarding what triggers account bans. The lack of a response (0 👍) suggests the issue is nascent but requires maintainer engagement to prevent user churn.

#### **5. Bugs & Stability**
While 13 PRs were merged, indicating active bug fixing, the specific bugs addressed today relate to infrastructure stability rather than user-facing crashes:
*   **Fixes Exist:** PR #3349 (protecting active subagent parents from reaping) and #3343 (hardening turn failure handling) directly target stability regressions in the DSH subsystem. These prevent scenarios where agents could be prematurely terminated or lose state.
*   **No Critical Crashes Reported:** No new crash-inducing bugs were reported in the Issue tracker today; the focus was on preventative maintenance and edge-case handling.

#### **6. Feature Requests & Roadmap Signals**
The merged PRs offer clues about the roadmap:
*   **Remote Ownership & Control:** The merging of PR #3340 ("probe ownership claim capability") suggests a push towards more granular remote access control and sandboxing.
*   **MCP & Protocol Efficiency:** PR #3347 (capping MCP reconnect attempts) and #3342 (disabling unused workspace changes) indicate a roadmap focus on reducing latency and optimizing bandwidth for remote AI operations.
*   **User Experience:** The auto-scroll refinements in #3341 point to a continuous effort to make the collaborative canvas more intuitive.

#### **7. User Feedback Summary**
User feedback today is dominated by a single concerning event (Issue #3345) alongside general appreciation for the high volume of updates.
*   **Pain Points:** The primary dissatisfaction stems from the perceived lack of due process for account suspensions. The user felt their "lazy" automation warranted a ban, creating a friction point between power-user workflows (automation/plugins) and platform policy.
*   **Satisfaction:** The 13 merged PRs signal to the community that the project is actively maintained, which generally boosts user confidence in the platform's longevity and feature development pace.

#### **8. Backlog Watch**
Several PRs from earlier in the cycle (dates like 2026-12-08) are now closed, but attention should turn to the sustained activity.
*   **Maintainer Attention:** While no PRs are stuck open today (all 13 were merged), the project maintainers should monitor the volume of merges (13 in one day) to ensure code quality and review standards are not slipping.
*   **Long-term Items:** No long-unanswered issues from previous days were observed in the 24h snapshot, but **Issue #3345** needs a response within the next few days to address the user's appeal regarding the DSH signing plugin usage.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest
**Generated on:** 2026-12-09
**Repository:** [agentscope-ai/CoPaw (QwenPaw)](https://github.com/agentscope-ai/CoPaw)

## 1. Today's Overview
CoPaw (QwenPaw) shows moderate development activity with **15 issues updated in the last 24 hours** (6 open/active, 9 closed) and **50 PRs updated** (37 open, 13 merged/closed). The project is in a healthy state with a high velocity of bug fixes and refactoring, though no new releases were published today. The merge rate (13 out of 50) suggests a feature freeze or stabilization phase, with maintainers prioritizing issue resolution over new functionality. Development appears focused on platform stability, channel reliability, and infrastructure clean-up ahead of a potential v2.4 or v3.0 release.

## 2. Releases
**No new releases** were published today. The latest tagged version remains `v2.3.1-beta.2` (or `v2.3.0.post1` depending on the release track). Development activity is currently directed at the `main` branch and upcoming patches, with PRs targeting version bumps and infrastructure improvements rather than a singular new release.

## 3. Project Progress
**13 PRs were merged/closed today**, reflecting a busy patch cycle. Key advancements include:
*   **Channel Reliability:** PR #9166 closes the loop on recovering missing conversations when accessing deleted sessions via old URLs; PR #9171 fixes channel config reload failures and relaxes runtime SHA checks across all channels.
*   **Chat Infrastructure:** PR #9159 recovers legacy migrations and unifies offline cleanup, preventing incomplete imports from blocking subsequent requests. PR #9067 refactors how agent revisions are stored, shifting from cumulative storage to immutable parent chains with deltas.
*   **Provider & Tooling:** PR #8974 adds `max_input_tokens` recognition in OpenAI-compatible model discovery; PR #8933 and #8932 fix video memory handling and theme coercion; PR #8825 implements a global default fallback when a run-config provider is disabled.
*   **Console & UX:** PR #9124 preserves streaming messages and reading position during turns; PR #8768 ensures `#` characters are preserved in local attachment file paths.

## 4. Community Hot Topics
The most active discussions today center on **OS detection** and **conversation recovery**.

*   **Issue #9160** ([Open](https://github.com/agentscope-ai/QwenPaw/issues/9160)): "Fix QwenPaw's OS version detection logic" (3 comments). Users report that `platform.release()` returns `10.0` for Windows 11, failing to distinguish between the two. The community needs robust detection using build numbers (e.g., `>= 22000` for Win 11).
*   **Issue #9156** ([Open](https://github.com/agentscope-ai/QwenPaw/issues/9156)): "An inbox update can discard existing history after a temporary read failure" (2 comments). A critical data-loss bug where the append operation treats unreadable history as empty, effectively replacing conversation contents.
*   **PR #9171** ([Open](https://github.com/agentscope-ai/QwenPaw/pull/9171)): "Fix channels: scope channel config reloads and relax runtime SHA checks" (0 comments, but size/XXL). Directly addresses the `SOURCE_REVISION_MISMATCH` errors reported in Issue #9099, a high-friction pain point for users editing agent configurations.
*   **Issue #9169** ([Open](https://github.com/agentscope-ai/QwenPaw/issues/9169)): "Collapsing a reasoning block causes uncontrolled jumps after history reload" (2 comments). A UI/UX regression causing viewport jumps when collapsing reasoning blocks after a backend reload.

## 5. Bugs & Stability
Today saw a mix of critical stability fixes and UI bugs. Several closed issues indicate active resolution of prior crashes.

*   **Critical/Data Loss:**
    *   **Issue #9061** (Closed): "Transcript store bloats legacy history ~30x". A per-chat DB migration issue where a 203 MB legacy `history.db` ballooned to 6.0 GB. This was a major stability/performance regression.
    *   **Issue #9156** (Open): "An inbox update can discard existing history after a temporary read failure". Risk of conversation contents being wiped.
*   **UI/UX Crashes/Glitches:**
    *   **Issue #9071** (Closed): "400 'Invalid history cursor' when after_message_id is a client-generated randomUUID". Intermittent chat pane blanking.
    *   **Issue #9169** (Open): "Collapsing a reasoning block causes uncontrolled jumps after history reload".
*   **Infrastructure:**
    *   **Issue #8696** (Closed): "Attachments cannot be resolved when the workspace path contains #". Fixes URI parsing errors for paths with hash symbols (PR #8768 closed this loop).
    *   **Issue #8962** (Closed): "QQ channel reconnect supervisor exits permanently". Fix implemented in PR #8963 to allow reconnection after websocket cleanup errors.

**Fix PRs Exist:** Yes. Most critical bugs have corresponding PRs open or recently merged (e.g., #8768 for attachment paths, #9067 for revision storage, #9171 for channel reloads).

## 6. Feature Requests & Roadmap Signals
Feature development is active but scoped to infrastructure and compatibility.

*   **New Provider:** **PR #9157** ([Open](https://github.com/agentscope-ai/QwenPaw/pull/9157)): "feat(providers): add IteraCompute provider". Adds a new OpenAI-compatible multi-vendor provider (`id="iteracompute"`), indicating the project continues to onboard new API services.
*   **Memory Specialization:** **PR #7719** (Closed/Under Review, large scope): "feat(memory): allow a separate model for ReMeLight memory writing". A long-requested feature to decouple memory-writing models from the chat model, potentially improving cost/efficiency for long-running agents.
*   **OS Version Detection:** The volume of discussion around Issue #9160 suggests OS detection is a foundational need for cross-platform stability, likely a prerequisite for other platform-specific features.

## 7. User Feedback Summary
Users are actively reporting pain points related to **data persistence**, **channel reliability**, and **cross-platform compatibility**.

*   **Data Safety:** The #9061 transcript bloat issue and the #9156 history discard bug are the most significant user concerns, highlighting a need for safer history migration and atomic update patterns.
*   **Channel Friction:** Issues #9099 (graceful reload failure) and #8962 (QQ reconnect) show users struggling with configuration changes and unstable channel connections, particularly with QQ/Feishu integrations.
*   **Platform Quirks:** Frequent mentions of Windows path handling (#8696/#8768) and OS version detection (#9160) indicate a user base that heavily utilizes the desktop agent across diverse Windows environments.
*   **Satisfaction:** The high volume of merged PRs (13 today) suggests the maintainers are responsive, but the high number of open issues (6 active today) indicates the backlog is persistent, potentially leading to user frustration if fixes take time.

## 8. Backlog Watch
Several important items require maintainer triage or urgent attention:

*   **#9156** (Open, 2 comments): The "inbox update discards history" bug is high severity. If a user experiences a temporary network glitch, their entire conversation history could be lost. This needs immediate validation and a fix.
*   **#9099** (Open, 1 comment): "Graceful reload after agent.json channel config change fails". This blocks the workflow for power users who iteratively tweak agent configurations. The linked PR #9171 attempts to fix the underlying SHA-check issue, but the reload mechanism itself may need a redesign.
*   **#8288** (Closed recently, but high impact): The "conversation switching UI freeze" issue. While closed, the sheer size of the investigation thread suggests a complex rendering bug that, if not fully resolved, could resurface in future UI updates.
*   **#8931 / #8930** (Related to PRs #8933, #8932): Video memory and theme handling. These "size/XS" fixes indicate underlying rendering engine instability that, while perhaps not blocking for all, affects users with specific GPU configurations or large video contexts.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest - 2026-12-09

## 1. Today's Overview
ZeroClaw remains in an active development state with 19 open issues and 50 open PRs updated today. The project shows high velocity with 5 merges/closures and significant architectural work occurring across the runtime, configuration, and tooling layers. A notable trend today is the concentration of fixes and architectural retirements—several long-standing config keys and runtime kinds are being actively removed or clarified, suggesting a push toward stability and simplification ahead of a potential v0.9 release.

## 2. Releases
No new releases were published today. The latest activity focuses on internal refinements rather than versioned feature drops. The most significant release-related change is PR #13108, which formally retires the unimplemented `runtime.kind = "cloudflare"` and enforces refusal of unknown runtime kinds, preventing silent falls back to `native`.

## 3. Project Progress
Fifty PRs were active in the last 24 hours, with 20 merged or closed. Key merges include:
*   **PR #13108**: Retires `cloudflare` runtime kind and refuses unknown kinds.
*   **PR #13171**: Fixes SOP approval-timeout reporting to accurately reflect cancelled status.
*   **PR #13169**: Resolves paced channel recipient "in-flight" state issues.
*   **PR #13167**: Corrects SOP gate-event cancellation reporting.
*   **PR #13165**: Refactors coding-CLI working-directory checks across tools.
*   **PR #13164**: Shares TLS accept-any verifiers across tests.

Feature additions today center on memory validation (PR #12083) and gateway capabilities (PR #12886), while infrastructure work includes dependency bumps (PR #11999) and test fixture sharing (PR #13184).

## 4. Community Hot Topics
The most discussed issues today revolve around **configuration transparency** and **runtime clarity**:
*   **Issue #12396** (2 comments): Exposes that `history_pruning.keep_recent` and `collapse_tool_results` are "dead config knobs" with no active readers since a legacy pruner removal. This is a critical UX failure where users set these options expecting token reduction, but they have no effect.
*   **Issue #10781** (7 comments): Follow-up on inert config keys, specifically `context_compression.*` and `history_pruning.*`, which users report as non-functional in v0.8.5.
*   **Issue #13152** (1 comment): Highlights a migration bug where V2 configs using `[channels_config]` lose all channel definitions.
*   **PR #13123** (undefined comments): Introduces opt-in turn-end summary compaction, a highly anticipated feature for context management.

## 5. Bugs & Stability
Severity is concentrated on S2/S3 degradations, with several critical stability fixes merged today:
*   **Merged**: PRs #13169, #13171, and #13167 fix SOP and channel pacing edge cases that could lead to stale states or incorrect status reporting.
*   **Open - S2**: **Issue #9902** reports that `sop.max_concurrent_total` silently overrides per-SOP limits and is undocumented, causing capacity refusals that never name the culprit config key.
*   **Open - S2**: **Issue #13172** details a migration bug where `zeroclaw migrate openclaw` imports memory under an agent named `default`, which the user's actual agent cannot read due to scoping issues.
*   **Open - S2**: **Issue #13182** notes that autosaved CLI input can displace the only matching memory returned at a recall limit of 1.

## 6. Feature Requests & Roadmap Signals
Active requests signal a maturing platform focused on **operator experience** and **provider reliability**:
*   **PR #13123** implements opt-in turn-end summary compaction, directly addressing context budget exhaustion.
*   **Issue #11799** requests that shell policy refusals name the rule that blocked a command and accept operator hints—a clear UX improvement for security feedback.
*   **Issue #12480** debates deciding the default web search provider and user communication, indicating a need for better out-of-the-box networking defaults.
*   **PR #12369** adds shared generation attempt budgets to providers, a reliability feature for adapter recovery and failover.

## 7. User Feedback Summary
Users are encountering a mix of "silent failures" and **discoverability gaps**:
*   **Configuration Blindness**: Issues #12396 and #10781 consistently flag that powerful config keys are inert or undocumented, leading to user frustration when settings like `history_pruning.keep_recent` fail to reduce context load.
*   **Migration Friction**: Issue #13152 and PR #13183 reveal that migrating from OpenClaw is painful, with memory being haphazardly attributed to a `default` agent or channels being lost entirely.
*   **Runtime Confusion**: The retirement of `cloudflare` (PR #13108) and the ongoing discussion in #7762 about cron/model specificity suggest users are still navigating a complex runtime landscape.

## 8. Backlog Watch
Several items demand maintainer triage to unblock contributors and users:
*   **PR #13183**: Fixes the `zeroclaw migrate openclaw` memory attribution bug. This is a high-priority fix for anyone attempting platform migration.
*   **Issue #9902**: The `sop.max_concurrent_total` documentation and behavior bug affects every user configuring SOPs. The lack of documentation makes this a "hidden trap."
*   **Issue #7762**: Cron documentation and model-specific scheduling are missing, blocking users who want to schedule low-priority tasks on cheap models.
*   **PR #13177**: The retirement of the "Live Canvas" tool is a major architectural change; maintaining backward compatibility or a clear migration path for existing canvas users is urgent.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*