# OpenClaw Ecosystem Digest 2026-12-10

> Issues: 152 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-10 14:06 UTC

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
**Date:** 2026-12-10

## 1. Today's Overview
OpenClaw maintained a high velocity of development today, with 500 PRs updated in the last 24 hours (340 open, 160 merged/closed) and 152 active issues. The project shows strong momentum with two new releases tagged (2026.12.9-beta.2 and 2026.12.7), addressing critical stability concerns around doctor hangs, memory provenance, and package updates. However, the issue queue remains heavy, with 113 open/active issues flagged as P1/P0 severity, indicating sustained pressure on core stability features like doctor, session management, and memory provenance. The merge rate suggests active maintainer engagement, but the high volume of silver/diamond rated issues suggests many known bugs are awaiting fixes or product decisions.

*GitHub Overview: [openclaw/openclaw](https://github.com/openclaw/openclaw)*

## 2. Releases
Two new releases were published today, both focusing on bug fixes and stability improvements:

- **v2026.12.9-beta.2**: Key highlights include preventing Git reinstall from losing unpushed commits when reinstalling from a branch, and ensuring package updates restore the previous version if the system service cannot start the new Gateway. These fixes address developer workflow stability and reliability of automated updates.

- **v2026.12.7**: A broader release containing 209 commits from 178 pull requests across 50 contributors. The release notes and changelog are presented in duplicate formats (release notes and docs). This version appears to be a stable channel build consolidating recent fixes.

*Release Notes: [v2026.12.9-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.9-beta.2), [v2026.12.7](https://github.com/openclaw/openclaw/releases/tag/v2026.12.7)*

## 3. Project Progress
Today saw 160 PRs merged or closed, with significant activity in the last few hours. Notable merged PRs include:
- **#217664**: Fix for Linux Bun reinstalls serving outdated Gateway builds
- **#217681**: Fix for release validation waiver children reuse
- **#217683**: Feature to let original requesters rebase PRs their session created
- **#217548**: Fix to save Activity recaps with completed chat turns
- **#217679**: Fix for Teams channel threading mention requirements

The PR pipeline shows diverse focus areas: UI polish, gateway stability, security hardening, and developer experience improvements. Several PRs target the "doctor" tool and memory provenance systems, reflecting the current bug bash focus.

## 4. Community Hot Topics
The most active discussions today center on two major themes:

**Memory Provenance & Session State** (multiple P0/P1 issues):
- **#209164** (22 comments): "Memory provenance silently removes USER.md and MEMORY.md from agent context" - Users report that a single write marking content as untrusted removes the entire persistent file, wiping owner-placed content.
- **#205456** (21 comments): "How to re-trust MEMORY.md / USER.md after memory provenance marks them untrusted" - Follow-up on recovery pathways for quarantined memory files.
- **#210901** (8 comments): Feature request for operator-controlled memory provenance off-switch for specific agents.

**Doctor Tool & Startup Stability** (P1 severity):
- **#178359** (41 comments): "doctor --fix --non-interactive idles for 15+ min in repair preparation" - The top-commented issue, indicating a severe hang bug making the diagnostic tool unusable.
- **#187900** (22 comments): "doctor: hangs indefinitely at startup (all modes)" on Linux hosts.
- **#166526** (11 comments): "Idempotent Doctor takes ~473 s on large state; sqlite-volume upgrade-survivor fails its 60 s budget" - Performance regression on large states.

**WhatsApp & Plugin Stability**:
- **#216687** (0 comments today but high relevance): "keep WhatsApp replies current when group messages change"
- **#215215** (6 comments): "Gateway child exits silently after main-thread stalls in plugin dependency-health scans on Windows"

## 5. Bugs & Stability
Today brought several critical stability concerns to the forefront:

**High-Severity Bugs (P1/P0):**
- **#178359** [P1]: Doctor hang issue - the most commented bug, rendering the primary diagnostic tool non-functional for extended repairs.
- **#187900** [P1]: Doctor hangs indefinitely at startup on Linux in all modes (lint, PTY, non-interactive).
- **#217338** [P2]: PostgreSQL port verification fails during updates, causing rollback with exit code 78.
- **#214279** [P1]: macOS app launches without menu bar icon or window; process aborts pending Gateway update.

**Memory & Performance Regressions:**
- **#204494** [P1]: Gateway RSS grows to 4-5GB in 1-2 hours with 3.6GB of anonymous RW mappings - a significant memory leak.
- **#162709** [P1]: Memory leak in session-transcript.worker.js at ~23 MB/min under normal load.
- **#181432** [P1]: Excessive baseline RSS memory (~1.9 GB) and SQLite transaction timeouts on Linux ARM64 after updating to 2026.10.5.

**Fixes in Progress:**
Several PRs directly address these issues, including #217684 (reduce retained prompt memory) and #202686 (clean up transient isolated hook base sessions).

## 6. Feature Requests & Roadmap Signals
Feature development today focused on operational enhancements and developer experience:

**Operational Features:**
- **#217453**: Request for an operator to turn memory provenance off for specific agents
- **#216852** (closed): Memory provenance per-agent trusted senders - addressing multi-user gateway scenarios
- **#215803**: Preview private GitHub issues and PRs in the sidebar (P1 security feature)

**Developer Experience:**
- **#217560**: Fix to find installed commands when working directory contains a semicolon
- **#217676**: Ask to sign in again before reusing MCP sign-ins that don't record their issuer
- **#217319**: Require consent for Podman sandbox host access (security-sensitive)

**Roadmap Indicators:**
The volume of "needs-product-decision" and "needs-security-review" tags across both issues and PRs suggests a period of careful feature evaluation. The consistent appearance of "security-sensitive-changed" tags indicates ongoing security hardening.

## 7. User Feedback Summary
**Satisfaction Points:**
- Recent releases (2026.12.7, 2026.12.9-beta.2) are actively fixing long-standing stability issues
- Plugin update mechanisms are improving (package updates restore previous version on failure)
- Browser extension and cross-browser support is expanding (Opera/Brave/Edge)

**Dissatisfaction Pain Points:**
- **Doctor tool unusability**: The persistent hang issues with `openclaw doctor --fix` make routine maintenance and troubleshooting extremely difficult
- **Memory provenance over-quarantining**: Users report that legitimate owner edits to MEMORY.md/USER.md are incorrectly marked untrusted, removing them from context entirely
- **macOS app stability**: Launch issues without UI elements (menu bar/Dock icons) are disrupting desktop users
- **Large-state performance**: Doctor runs and SQLite operations timing out on installations with many agents/sessions

**Use Cases Highlighted:**
- Multi-agent/gateway setups with explicit ownership configurations
- WhatsApp integration with group message handling
- Native cross-platform (Linux/macOS/Windows) gateway operations
- Plugin-rich environments with multiple tool-bearing plugins

## 8. Backlog Watch
**Items Needing Maintainer Attention:**

1. **#178359** (41 comments, P1): The top-priority doctor hang bug with no clear fix timeline. This is the most critical backlog item given its impact on all diagnostic workflows.

2. **#209164** (22 comments): Memory provenance wiping USER.md/MEMORY.md - needs a "re-trust" mechanism or more granular quarantine controls.

3. **#217338** (4 comments, P2): PostgreSQL verification failure during updates causing rollbacks - affects upgrade paths for PostgreSQL-backed installations.

4. **#210881** (10 comments): "Editing a quarantined MEMORY.md/USER.md doesn't restore it" - documented restore path not working as expected in 2026.12.1.

5. **#215215** (6 comments): Windows Gateway child exit after plugin health scan stalls - affects Windows operator stability.

**Longer-term Watch:**
- **#168955** (25 comments): Startup regression in 2026.10.1 on Windows (~1030s vs ~410s) - a performance regression that has persisted for months.
- **#152981** (21 comments): Gateway startup hang at sidecars.model-runtime - another persistent startup stability issue.

*All issues referenced contain direct GitHub links in the original data for further investigation.*

---

## Cross-Ecosystem Comparison

## Ecosystem Overview

The 2026-12-10 community digest reveals a fragmented yet active open-source ecosystem for personal AI agents and assistants. The landscape is dominated by high-velocity, feature-complete projects (OpenClaw, NanoBot, CoPaw, ZeroClaw) undergoing rapid iteration and bug bash phases, while others (IronClaw, PicoClaw, ZeptoClaw) show signs of stagnation or minimal maintenance. A clear dichotomy exists between "active refactoring" projects expanding their model catalogs and UI frameworks (Moltis, LobsterAI) and "maintenance mode" projects struggling with security advisories, dormant repositories, or architectural debt. Overall, the ecosystem is transitioning from rapid feature deployment toward stability hardening, security credential scoping, and cross-platform reliability.

## Activity Comparison

| Project | Open Issues | Merged PRs (24h) | Release Status | Health Score* |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 152 | 500 | 2 releases (v2026.12.7, beta.2) | ⭐⭐⭐⭐⭐ (High velocity, heavy bug queue) |
| **NanoBot** | 2 | 10 | v0.5.0 (stable) | ⭐⭐⭐⭐ (Feature-complete, context leakage bug) |
| **CoPaw** | 20 | 38 | Internal (2.3.1b2) | ⭐⭐⭐⭐ (Balanced bug/feature pace) |
| **ZeroClaw** | 4 | 50 | Master branch | ⭐⭐⭐⭐⭐ (High security focus, rapid delivery) |
| **LobsterAI** | 33 | 10 | Internal | ⭐⭐⭐ (Critical memory leaks, session lockups) |
| **NanoClaw** | 2 | 44 | Internal | ⭐⭐⭐⭐ (Steady incremental improvements) |
| **Hermes Agent** | 20 | 12 | Canary v1.0.0 | ⭐⭐⭐⭐ (Active v1.0 release cycle) |
| **Moltis** | 0 | 3 | No releases | ⭐⭐ (Minimal activity, architectural rebuild) |
| **IronClaw** | 2 | 1 | v1.4.1 (Sept 2026) | ⭐ (Stagnation, 91-day commit gap) |
| **PicoClaw** | 1 | 3 | Unreleased | ⭐⭐ (Dependency management, niche channels) |
| **ZeptoClaw** | 1 | 0 | No tags | ⭐ (Suspended animation, feature requests only) |

*Health Score is a qualitative assessment based on activity velocity, issue resolution rate, and release stability.*

## OpenClaw's Position

OpenClaw occupies the **high-velocity, core-reference** position in the ecosystem. Its advantages over peers include:
*   **Technical Approach:** A comprehensive "doctor" diagnostic tool and deep memory provenance architecture, distinguishing it from peers focused on UI or specific channel integrations.
*   **Community Size:** The largest issue queue (152) and PR volume (500/24h) indicate a massive, active contributor base, far exceeding the single-digit or low-teen activity of NanoBot, PicoClaw, or ZeptoClaw.
*   **Maturity:** It has a stable release channel (v2026.12.7) alongside beta fixes, suggesting a mature project balancing new features with critical stability patches, unlike IronClaw's stagnation or ZeptoClaw's suspended state.

## Shared Technical Focus Areas

Several cross-project requirements emerge, indicating industry-wide priorities:
*   **Memory & Session State Integrity:** OpenClaw (#209164), NanoBot (#7084), LobsterAI (#3364/3358), and ZeroClaw (scoped credentials) all grapple with context leakage, memory leaks, or session desynchronization.
*   **Provider & Dependency Stability:** ZeroClaw (Rust security advisories), PicoClaw (resty/botgo version conflicts), and NanoClaw (corepack/env leaks) highlight that dependency management is a universal pain point.
*   **Cross-Platform & Gateway Reliability:** OpenClaw (Linux/macOS/Windows doctor), Hermes Agent (Windows UWP crashes), and CoPaw (Windows Tauri bugs) show a shared need for robust native execution environments.
*   **Credential Scoping & Security:** ZeroClaw's RFC #12422 and scoped credential PRs contrast with OpenClaw's memory provenance, representing a split between "trust management" and "access control."

## Differentiation Analysis

*   **Feature Focus:** Projects diverge sharply: **OpenClaw** and **ZeroClaw** are infrastructure-heavy (diagnostics, vault integration, security); **NanoBot**, **Moltis**, and **LobsterAI** focus on WebUI polish, model catalog expansion, and user experience; **IronClaw**, **PicoClaw**, and **ZeptoClaw** are niche or dormant, focusing on specific channel integrations (WhatsApp/QQ) or minimal viable products.
*   **Target Users:** OpenClaw targets **developers and sysadmins** needing diagnostic tools and gateway management. ZeroClaw serves **enterprise/credential-focused users** requiring vault integration and least-privilege access. NanoBot and Moltis target **end-users and power users** seeking UI-rich, multimodal assistants. LobsterAI appears to be a consumer-facing platform balancing scheduled tasks and mobile alignment.
*   **Technical Architecture:** OpenClaw utilizes a Python/Gateway architecture with SQLite/Doctor tooling. ZeroClaw is Rust-based with a heavy focus on OXIDENTAL and SSH transport. NanoBot/Moltis/LobsterAI appear WebUI/Next.js/Moonframe-centric. IronClaw/PicoClaw/ZeptoClaw show fragmented, often older or experimental stacks.

## Community Momentum & Maturity

*   **Rapidly Iterating:** **OpenClaw** (500 PRs/24h), **ZeroClaw** (50 PRs/24h), and **CoPaw** (38 PRs/24h) are in a state of active feature completion and bug bash, pushing toward year-end milestones.
*   **Stabilizing:** **NanoBot** (v0.5.0 release, context leakage investigation) and **Moltis** (Moonframe rebuild, low issue count) are shifting from feature velocity to architectural consolidation and stability hardening.
*   **Stagnant/Declining:** **IronClaw** (91-day gap), **PicoClaw**, and **ZeptoClaw** show minimal activity, indicating potential project abandonment, maintenance mode, or lack of community momentum.

## Trend Signals

*   **Security as a First-Class Feature:** The surge in ZeroClaw's security advisories and Rust vulnerability fixes signals that "secure-by-default" is becoming a baseline expectation for AI agent frameworks, moving beyond functionality to trust and compliance.
*   **The "Doctor" Diagnostic Divide:** OpenClaw's extensive `doctor` tooling contrasts with the lack of diagnostic primitives in projects like NanoBot or ZeptoClaw, suggesting that maturity correlates with the investment in self-healing and troubleshooting capabilities.
*   **Credential Scoping Over Raw Access:** The industry is shifting from simple API key management (IronClaw era) toward **scoped, task-bound credentials** (ZeroClaw RFC #12422) and **vault integration**, reflecting the need for enterprise-grade access control in multi-user agent environments.
*   **UI as a Differentiator:** As core agent logic matures (OpenClaw, ZeroClaw), competition is shifting to the **User Experience layer** (LobsterAI mobile alignment, Moltis Moonframe, NanoBot trajectory visualization), indicating that future wars will be won on polish and accessibility, not just model capability.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

Here is the project digest for NanoBot based on the data from 2026-12-10.

### 1. Today's Overview
NanoBot shows a flurry of activity typical of a feature-complete project heading toward a stable release. Ten pull requests were merged or closed in the last 24 hours, indicating a high velocity of development focused on WebUI polish, architectural refactoring, and bug fixes. Two new open issues were raised, primarily concerning session isolation and context leakage, suggesting the core agent logic is maturing but requires careful tuning for multi-user environments. Overall, the project health appears strong, with active maintainers rapidly closing the gap between feature implementation and user feedback.

### 2. Releases
No new releases were published today. The latest version remains v0.5.0, which introduced the "Significant context leaking" issue (#7084) currently under investigation. Users on v0.4.2 are advised to stay on that version until the context leakage bug is resolved in a future patch.

### 3. Project Progress
The most significant progress today was the merging of PR #7102, which redesigned the WebUI Reasoning Shell into a "Git-History Trajectory." This major refactor unified the live preview and trajectory visualization. Additionally, PR #7116 fixed input handling in the activity scrollport, and PR #7114 aligned the Reasoning Shell width with the thread composer column, improving UI consistency. A cleanup PR (#7115) removed verified dead code across the Python gateway and WebUI, reducing technical debt.

### 4. Community Hot Topics
The most discussed issue is **#7084** ([question] Significant context leaking between rooms/channels/chats since v0.5.0), which has accumulated 8 comments. This is the community's primary concern, highlighting a critical regression in multi-room isolation. Additionally, **#7107** ([bug] Use per-conversation x-session-affinity for OpenAI-compatible gateways) is hot with 2 comments, focusing on session affinity when using Magpie providers. On the PR side, **#7116** and **#7115** are the most active, driving immediate user-facing changes.

### 5. Bugs & Stability
Two stability bugs were reported today. **#7084** is the most severe, describing a "significant context leaking" issue where agents in one channel reference topics from another, effectively merging distinct conversations. This is ranked as high severity. **#7107** is a moderate bug concerning OpenAI-compatible gateways (specifically Magpie), where separate conversations share a single session affinity token, potentially leaking credentials or state. A fix PR exists for #7107 (#7106), but #7084 requires further architectural investigation.

### 6. Feature Requests & Roadmap Signals
Several user-requested features were merged today, signaling the roadmap direction. **#7112** introduces a "Pin topic" mechanism for the Active topics panel, allowing multi-day tasks to remain locked. **#7109** distinguishes standalone topics from project folders in the UI. **#7110** adds vivid translucent project folders for attention. These indicators suggest the roadmap is shifting toward improved organization, visual hierarchy, and multi-day task management within the WebUI.

### 7. User Feedback Summary
User feedback today revolves around two poles: UI polish and core stability. The community is actively refining the WebUI experience, with comments on micro-interactions (motion primitives), pairing code inputs, and folder visualization. However, there is a undercurrent of frustration regarding the v0.5.0 upgrade, specifically the context leakage bug (#7084) which breaks the fundamental expectation of chat room isolation. The balance between rapid UI innovation and core reliability is the central theme of current user sentiment.

### 8. Backlog Watch
**#7084** is the critical backlog item requiring maintainer attention. Despite being open for only two days (created 2026-12-08), it has generated significant discussion (8 comments) and is blocking users on the latest version. **#7105** (the precursor to #7106 regarding OAuth refresh resources) is also on the radar, though #7106 was recently merged. Maintainers should prioritize a fix or a rollback strategy for #7084 to stabilize the v0.5.0 release.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

**Hermes Agent Project Digest**
**Date:** 2026-12-10
**Source:** [github.com/nousresearch/hermes-agent](https://github.com/nousresearch/hermes-agent)

### 1. Today's Overview
The Hermes Agent project is in an active release cycle, marking version 1.0.0 with two canary builds deployed today (December 10, 2026). The project shows robust development velocity with 50 PRs updated in the last 24 hours (38 open, 12 merged/closed) and 20 open issues. The community is highly engaged, with multiple critical bug fixes and UI refinements landing today, though the sheer volume of open issues (19 active) suggests a push toward stabilizing the v1.0 foundation while iterating on desktop and gateway experiences.

### 2. Releases
**Two new canary releases deployed today:**
*   **canary.20261210T065530Z-v1.0.0**: Hermes Agent v1.0.0+canary.20261210T065530Z.
*   **canary.20261210T022429Z-v1.0.0**: Hermes Agent v1.0.0+canary.20261210T022429Z.

Both releases are tagged as v1.0.0+canary, indicating this is a stable milestone release with daily canary builds. No specific migration notes or breaking changes are detailed in the release headers beyond the version bump. Users on the stable track should note that these are canary builds, implying new features or fixes are being tested ahead of the next stable tag.

### 3. Project Progress
**Merged/Closed PRs today (12 items):**
*   **Persistence & Gateway Stability:** PR #166139 (closed) and #167427 (closed) address critical SQLite writer contention and reader stalls in the gateway, resolving issues where long reads blocked concurrent writes.
*   **Desktop UI Refinements:** PR #167462 fixes a worker crash issue where managed workers kept accumulating session settings, and PR #167342 optimizes headless coding runs by stopping identical call loops.
*   **Tooling & Compliance:** PR #167458 prevents content-filtered partial text from becoming the final answer in OpenAI provider streams, and PR #167467 fixes Sentry webhook authentication.

**Features advanced:** The "Kanban worker" stability improvements (PR #167462) and the desktop sidebar layout adjustments (PR #163738) represent the most significant user-visible progress today.

### 4. Community Hot Topics
*   **Most Active Issue:** **[#167466](https://github.com/nousresearch/hermes-agent/issues/167466)** (0 comments) - A critical auth failure on the Android app where self-hosted OIDC sign-in succeeds server-side but the app receives HTTP 401 due to missing Bearer tokens. This is a top priority for mobile users.
*   **Most Active PR:** **[#167462](https://github.com/nousresearch/hermes-agent/pull/167462)** - Fixes the "managed worker keeps every session setting it saves" bug, preventing crashes and data persistence issues in the Kanban interface.
*   **High Engagement:** **[#167403](https://github.com/nousresearch/hermes-agent/issues/167403)** (1 comment) reports UI regressions in the new desktop sidebar, specifically the loss of the running-session indicator and hiding of context-usage readouts.

### 5. Bugs & Stability
**Critical bugs reported today:**
*   **[#167456](https://github.com/nousresearch/hermes-agent/issues/167456)** (0 comments): **Windows UWP Crash.** Repeated gateway restarts/crashes under heavy load due to `state.db` writer contention and GIL stalls. This is a severe stability issue for Microsoft Store users.
*   **[#167465](https://github.com/nousresearch/hermes-agent/issues/167465)** (0 comments): **Desktop Avatar Rendering.** Custom photo avatars display a light halo/edge (white orb background + hairline rim) in the redesigned shell.
*   **[#167403](https://github.com/nousresearch/hermes-agent/issues/167403)** (1 comment): UI regressions in the new sidebar (loss of session indicators).
*   **[#167414](https://github.com/nousresearch/hermes-agent/issues/167414)** (2 comments): **Skills Hub Bug.** A directory path installs as its JSON listing, and mirrored bundles have no size ceiling.

**Fix PRs identified:** PR #167427 closes the long-read API stall issue (#166139). PR #167462 addresses the Kanban worker crash/accumulation issue. PR #167458 fixes the content-filtered text bug.

### 6. Feature Requests & Roadmap Signals
*   **[#159775](https://github.com/nousresearch/hermes-agent/issues/159775)** (1 comment): Request to make supported Hermes settings discoverable without reading source code. This signals a need for better UI/UX documentation or a settings dashboard in v1.1.
*   **[#163120](https://github.com/nousresearch/hermes-agent/issues/163120)** (3 comments): Persistence of `codex_thread_id` for Codex app-server workers. This is a technical roadmap item for deep integration with development toolchains.
*   **[#167457](https://github.com/nousresearch/hermes-agent/issues/167457)** (0 comments): Recovery mechanisms for desktop local models when bundled `llama.cpp` engines are omitted. Indicates a shift toward on-demand model downloading for the desktop app.

### 7. User Feedback Summary
**Pain Points:**
*   **Mobile Auth Failures:** The self-hosted OIDC issue (#167466) is blocking Android app usage for self-hosted deployments.
*   **Desktop Stability:** Windows UWP users (#167456) are experiencing crash loops under load, and macOS users (#167460) report slow startup times (several seconds before the window is usable).
*   **UI Regression:** The new desktop sidebar design (#167403, #166873) is polarizing; users report losing the running-session indicator and experiencing clipping/padding issues with chat tabs.

**Satisfaction:**
*   The v1.0.0 release is generating positive momentum, with 50 PRs merged/updated in a single day demonstrating active maintenance. The fixes for gateway persistence (#167427) and worker stability (#167462) are likely improving day-to-day reliability.

### 8. Backlog Watch
*   **#163120** (Created Dec 2, 3 comments): The Codex app-server `codex_thread_id` persistence bug is nearing the 1-week mark. It blocks the integration of Codex-style workflows and requires a maintainer review of the `worker_sidecars` handler logic.
*   **#158813** (Created Nov 22, 3 comments): The "Benched summary model never recovers" bug involves `_fallback_probe_at` not being persisted. This latent issue could cause compression failures to cascade if not addressed before the next stable release.
*   **#167463** (Created Dec 10, 0 comments): The API server binding issue for per-user MCP OAuth is newly opened and requires immediate attention to enable Open WebUI compatibility.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw Project Digest**
**Date:** 2026-12-10
**Source:** sipeed/picoclaw (GitHub)

---

### 1. Today's Overview
The PicoClaw project shows low but consistent activity for 2026-12-10. One issue was closed today (marked as stale), addressing a breaking change in the QQ channel's authentication header caused by a resty v2.17.1 regression. Three pull requests were updated, with one new open PR focusing on WhatsApp native client fixes and two legacy merges closing out older work items. Overall, the project maintains a steady state with minimal new development activity, focusing on dependency management and niche channel stability.

🔗 [GitHub Project Page](https://github.com/sipeed/picoclaw)

### 2. Releases
No new releases were published today. The latest release history remains unavailable, indicating the project is likely in active development or maintenance mode without a formal version bump in this reporting period.

### 3. Project Progress
Three PRs were processed today:
*   **#3488 [OPEN]**: A bug fix for `whatsapp_native` addressing a "405 Client Outdated" error. Created and updated today, this PR represents the most current development effort.
*   **#1558 [CLOSED]**: A meta-PR merging fixes from #1344, #1342, #1341, and #1331, closed on 2026-12-09.
*   **#2516 [CLOSED]**: A CI chore to disable the scheduled sync-rebase trigger, closed on 2026-12-09.

Progress today is primarily maintenance and dependency-related, with #3488 being the sole active development item.

🔗 [PR #3488](https://github.com/sipeed/picoclaw/pull/3488) | 🔗 [PR #1558](https://github.com/sipeed/picoclaw/pull/1558) | 🔗 [PR #2516](https://github.com/sipeed/picoclaw/pull/2516)

### 4. Community Hot Topics
The most significant community interaction today surrounds **Issue #3472**, which was updated on 2026-12-09 (last day of the previous period but relevant to current stability). This issue reports a "QQ channel error 11241: Authorization header format error" stemming from a resty dependency regression (botgo v0.2.1 expects resty v2.6.0, but v2.17.1 is installed). With 5 comments, it highlights a friction point for users relying on the QQ integration. The recent closure of related PRs (#1558) suggests an effort to consolidate fixes, but the resty version conflict remains a pertinent hot topic.

🔗 [Issue #3472](https://github.com/sipeed/picoclaw/issues/3472)

### 5. Bugs & Stability
**Critical:** Issue #3472 represents a regression bug affecting the QQ channel. The error "Authorization header format error" (11241) prevents the channel from starting. This is caused by a version mismatch in the `resty` HTTP client library. A fix PR is not yet open, but the recent merge of older PRs (#1558) may contain related stability improvements. The "405 Client Outdated" error in PR #3488 also indicates client-side version compatibility issues worth monitoring.

### 6. Feature Requests & Roadmap Signals
No new feature requests or roadmap signals are evident in today's data. The closed PR #2516 ("disable scheduled sync-rebase trigger") suggests a move toward reducing automated maintenance overhead, which may indicate a roadmap focus on streamlining the CI/CD pipeline rather than adding user-facing features. The active PR #3488 for WhatsApp native fixes implies continued, albeit limited, support for messaging channel integrations.

### 7. User Feedback Summary
User feedback, as captured through issues, centers on **dependency compatibility and channel reliability**. The QQ channel failure (#3472) is a primary pain point, reflecting frustration with external library versioning breaking core functionality. The "405 Client Outdated" error (#3488) similarly indicates users are hitting version walls with third-party SDKs (WhatsApp). Overall satisfaction appears contingent on the maintainers' ability to keep dependent libraries (resty, botgo) in sync; failures in this area directly impact the "it just works" expectation for personal AI assistants.

### 8. Backlog Watch
*   **Issue #3472**: Requires maintainer attention to resolve the resty version conflict. Despite being open since 2026-11-23, it has accumulated 5 comments, suggesting community engagement but stalled resolution.
*   **PR #3488**: Open since today; merits a quick review to address the WhatsApp compatibility blocker.
*   **Older Closed PRs (#1558, #2516)**: While closed, they represent the project's approach to managing technical debt and CI hygiene. Maintainers should ensure the disabling of the sync-rebase trigger (#2516) does not introduce merge conflicts in future development.

🔗 [Issue #3472](https://github.com/sipeed/picoclaw/issues/3472) | 🔗 [PR #3488](https://github.com/sipeed/picoclaw/pull/3488)

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

### 1. Today's Overview
NanoClaw maintains a steady development pace with 44 pull requests merged or closed in the last 24 hours, indicating active feature integration and bug fixing. The project shows no new releases, focusing instead on incremental improvements to the agent runner, skills, and infrastructure. Two open issues remain active, both pertaining to bug fixes on Linux Docker environments and database constraint handling, suggesting the team is actively addressing stability concerns alongside new functionality.

### 2. Releases
No new releases were published today. The project continues its trend of frequent, smaller merged PRs rather than major version bumps, keeping the core stable while iteratively enhancing the skill set and scheduling engine.

### 3. Project Progress
A significant volume of merges (33 closed, 11 open) focused on provider optimizations and skill additions. Key advancements include the prioritization of MiniMax text models in OpenCode, the introduction of `/add-lean-tasks` for low-context scheduled runs, and the addition of session trace capabilities (`/add-turn-traces`). Infrastructure improvements such as the `registerEnvContributor` seam and session log sinks were also merged, enhancing container observability and environment management.

### 4. Community Hot Topics
The most discussed open issue is **#3951**, regarding Docker-created root-owned mount points blocking session directory cleanup on Linux, which causes indefinite `SqliteError` logs. This has attracted attention due to its impact on scheduled task reliability. Open PR #4049 addresses a setup/installation stall caused by stale corepack, a common friction point for new contributors. Additionally, PR #4219 reflects community demand for better model selection UX by prioritizing current MiniMax options.

### 5. Bugs & Stability
Two critical bugs were updated today. **#3457** describes a UNIQUE constraint crash in `insertMessage()` when retrying delivery of messages with duplicate IDs, potentially leading to duplicate-message symptoms. **#3951** remains the higher severity active bug, causing persistent database unreadable errors on Linux Docker hosts. A fix for scheduling timing is present in closed PR #4235, which ensures scheduled runs start at their due time rather than waiting for the next 60-second sweep tick.

### 6. Feature Requests & Roadmap Signals
The merge of **#3932** (`/add-lean-tasks`) and **#3933** (`/add-flows`) signals a roadmap shift toward minimizing the context burden on scheduled tasks, allowing them to run on smaller, local models. The addition of `/add-voice-replies` and Telegram progress opt-ins indicates a continued push for multimodal and real-time communication features. The "pluggable scheduler admission" from PR #3903 suggests an ongoing effort to manage resource contention in multi-task environments.

### 7. User Feedback Summary
Users are experiencing friction in two primary areas: Docker/Linux deployment stability (mount point and database locking issues) and environment/configuration management (corepack and env variable leaks). The community appears satisfied with the granular skill additions (voice, flows, lean-tasks) but is actively reporting pain points regarding persistent background processes and database integrity when tasks fail or retry.

### 8. Backlog Watch
**#3951** and **#3457** are the primary backlog items requiring maintainer triage. #3951 has been open since September and is currently blocking session cleanup; it requires a maintainer to address the `buildMounts` logic in `src/container-ru...`. **#4049** (corepack fix) sits in the open PR queue and needs merge/maintainer approval to resolve the `Cannot find matching keyid` setup error. Monitoring these will be key to preventing user onboarding blockers and data corruption.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

**IronClaw Project Digest**
*Generated for 2026-12-10*

### 1. Today's Overview
The IronClaw project shows signs of significant stagnation as of December 10, 2026. Activity is minimal, with only two issues and one pull request updated in the last 24 hours. The most pressing concern is the open issue #8177, where a user questions the long-term maintenance of the project, noting that the last commit to `main` was 91 days ago and the last release was 72 days ago. This suggests a potential disconnect between the project's public availability and its active development lifecycle. While a minor PR (#8178) was merged or opened today regarding MiniMax model discovery, it does little to stem the broader perception of slowed development.

### 2. Releases
No new releases were published today. The most recent version remains `ironclaw-v1.4.1`, released on 2026-09-29. There are no announced breaking changes or migration notes for this release cycle at this time.

### 3. Project Progress
Activity today was limited to a single pull request: #8178 ([OPEN] fix(llm): enable MiniMax model discovery in settings). This PR aims to enable the "Fetch models" control for the built-in MiniMax provider, resolving a setting visibility issue where the registry advertises model discovery as available, but the settings page hides the control. This indicates a minor but relevant usability fix for LLM provider integration, though it represents the extent of merged or closed progress for the day.

### 4. Community Hot Topics
The community hot topic is issue #8177 ([OPEN] Did NEAR.com Kill the opensource maintenance of ironclaw?), created and updated today. With zero comments and no reactions, the issue serves as a formal observation of the project's status. The author highlights a 91-day gap since the last commit and a 72-day gap since the last release. The underlying need here is transparency and maintenance assurance; users are seeking confirmation of the project's viability. The low engagement suggests this is a quiet observation rather than a heated debate, but it raises alarms about project abandonment.

### 5. Bugs & Stability
No bugs, crashes, or regressions were reported in the last 24 hours. The closed issue #365 ([CLOSED] Simplify installers) was a refactoring effort to update install scripts to use `install.cat`, which likely improved installation stability and reduced dependency on specific GitHub workflows, though no new stability issues were triggered today.

### 6. Feature Requests & Roadmap Signals
The primary signal for future development is the merged/open PR #8178 regarding MiniMax model discovery. Beyond this, there are no other feature requests or roadmap signals evident in today's data. The project appears to be in a maintenance mode, focusing on small adapter fixes rather than major feature sets. If the current maintainer activity continues at this pace, significant roadmap advancements are unlikely in the immediate future.

### 7. User Feedback Summary
User feedback, as reflected in issue #8177, paints a picture of a tool that is functional but neglected. The primary pain point is the perceived lack of maintenance and communication from the maintainers. Users relying on IronClaw for NEAR AI integration may feel uncertain about the longevity of their setup. The satisfaction level appears low regarding project governance, although the technical functionality (as seen in the MiniMax PR) seems to be mostly sound.

### 8. Backlog Watch
**Issue #8177** is the critical backlog item requiring immediate maintainer attention. Created today, it has already surfaced significant concerns regarding the project's health.
**Issue #365** remains relevant for users seeking a streamlined installation process via `install.cat`, though it is closed.
**Pull Request #8178** is the only open PR and requires a maintainer's review to merge the MiniMax discovery fix.
*Links:*
- [Issue #8177](https://github.com/nearai/ironclaw/issues/8177)
- [Issue #365](https://github.com/nearai/ironclaw/issues/365)
- [PR #8178](https://github.com/nearai/ironclaw/pull/8178)

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

**LobsterAI Project Digest**
**Date: 2026-12-10**

### 1. Today's Overview
LobsterAI remains in a high-velocity development state as the project approaches its end-of-year push. Today saw 10 pull requests merged or closed, indicating strong feature completion momentum, while 2 new critical bugs were opened, highlighting ongoing stability challenges in the core session and memory subsystems. The project is balancing rapid feature shipping (notably in scheduled tasks and mobile alignment) with the urgent need to address memory leaks and session lockups that impact daily usability.

### 2. Releases
No new releases were published today. The latest activity consists entirely of internal bug fixes and feature refinements merged into the main branch.

### 3. Project Progress
Ten PRs were merged/closed today, representing significant advances across multiple subsystems:
*   **Scheduled Tasks:** PR #3360 and #3368 fixed a critical regression where editing a scheduled task could silently broaden its cron schedule or drop explicit timezones. This improves reliability for users automating routine tasks.
*   **Co-worker/Continuity:** PR #3367 implemented "output continuation attestation" and legacy recovery for stuck running turns, directly addressing the issue of interrupted conversations.
*   **Remote & Skills:** PR #3361 reorganized subagent settlement tracking for better stability, while PR #3365 fixed a path-containment bug in skill detection that was incorrectly classifying sibling directories.
*   **Mobile UI:** PR #3363 aligned Android and iOS subscription benefit UIs with the web Portal’s compact format, and PR #3359 unified monthly subscription rules with server-driven presentation.

### 4. Community Hot Topics
The most discussed issues today both originated from the same author, **MiracleOfRevolutionary**, and center on critical stability failures:

*   **Issue #3358 (2 comments):** "[Bug] run 卡在 reconciling 且无超时兜底，会话被 pending recovery 永久锁死". This is the highest-priority pain point. Users report that after sending the first message in a session, all subsequent messages are rejected with a confirmation prompt, and the session becomes permanently stuck in a "pending recovery" state. The lack of a timeout mechanism is a significant blocker for workflow continuity.
    *   *Link:* [Issue #3358](https://github.com/netease-youdao/LobsterAI/issues/3358)
*   **Issue #3364 (0 comments):** "[Bug] 主进程内存 10 分钟内暴涨至 6.9GB 并伴随 dsh mux 反复 1006 断连，打断进行中的 turn". This reports a severe memory leak where the main process RSS grows from ~238MB to nearly 7GB in 10 minutes, accompanied by 11 rapid dsh mux disconnections (closeCode=1006). This crash directly interrupts active turns.
    *   *Link:* [Issue #3364](https://github.com/netease-youdao/LobsterAI/issues/3364)

### 5. Bugs & Stability
Two severe stability bugs were reported today, both requiring immediate maintainer attention:

1.  **Critical Memory Leak (#3364):** The main process memory spike (up to 7GB) and subsequent dsh mux disconnections (code 1006) represent a major regression. A fix PR exists in the recent merge history (#3367 addresses related turn recovery, but the root memory leak source may require further investigation).
2.  **Session Lockup (#3358):** The "pending recovery" lockout prevents users from continuing conversations. This is currently open with no merge candidate, indicating the fix is either in development or blocked by a complex dependency.

### 6. Feature Requests & Roadmap Signals
While today’s PRs focused on stability and polish, several signals point to near-term roadmap items:
*   **Provider Expansion:** PR #3357 added MiniMax M4 to the BYOK catalog, signaling continued expansion of supported model providers.
*   **Mobile Feature Parity:** The alignment of Android/iOS subscription UIs (#3359, #3363) suggests a roadmap focus on unifying the cross-platform mobile experience and reducing version fragmentation.

### 7. User Feedback Summary
User feedback today is divided between **high-crash dissatisfaction** and **appreciation for polish**:
*   **Dissatisfaction:** The memory leak and session lockup issues (#3364, #3358) are causing significant frustration, with users reporting permanent data lockout and system instability.
*   **Satisfaction:** The mobile UI improvements and scheduled task fixes are well-received, with users noting the importance of reliable cron editing and consistent subscription displays across devices.

### 8. Backlog Watch
*   **#3358 & #3364:** These two issues, both opened today, sit at the top of the backlog watch list. They represent critical path blockers for the product's reliability. Maintainer attention is needed to determine if the memory leak (#3364) is the root cause of the session lockup (#3358).
*   **#3367:** Although closed today, the "recover stuck running turns" fix is a key backlog item that should be monitored to ensure it resolves the session interruption issues described in #3364.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis Project Digest
**Date:** 2026-12-10

## 1. Today's Overview
The Moltis project exhibits minimal activity as of 2026-12-10, with no issues or releases updated in the last 24 hours. The primary driver of current development is a surge of three open Pull Requests merged or awaiting integration. The project appears to be in a state of active refactoring and platform expansion, specifically focusing on expanding the native model catalog and rebuilding the desktop experience on a new GPU-accelerated UI framework (Moonframe). While the core issue pipeline is dormant, the PR activity suggests a push toward feature completeness and platform modernization ahead of a potential stable release.

## 2. Releases
No new releases were published today. The latest release data indicates a version gap since the last tagged version, with development currently occurring on the `main` branch through Pull Requests. No breaking changes or migration notes are applicable at this time, as the project moves incrementally through feature additions and architectural rebuilds.

## 3. Project Progress
Three Pull Requests were updated in the last 24 hours, representing the core progression of the project today:

*   **PR #1312**: feat: add MiniMax M4 and M3.1 Flash to the native provider catalog. This PR expands the native model support, adding MiniMax-M4 and updating configurations for MiniMax-M3.1-Flash, while maintaining upstream cleanup for M2 catalog removals. This indicates a focus on broadening LLM provider compatibility.
*   **PR #1344**: feat(desktop): rebuild desktop app on Moonframe with full web UI parity. This is a significant architectural shift, rebuilding the desktop application using Moonframe (Rust + GPU-accelerated UI) to unify the codebase and enable "All-in-One" and "local-daemon" build modes.
*   **PR #1357**: feat(hooks): include tool_call_id in tool lifecycle hook payloads. A targeted fix addressing community issue #1254, adding a `tool_call_id` field to hook payloads to improve tool lifecycle tracking and debugging.

## 4. Community Hot Topics
The most significant community focus today is the trio of open Pull Requests, all updated on 2026-12-10:

*   **PR #1344** (Rebuild desktop on Moonframe): This is the most actively discussed item, likely due to its scope. It addresses the desire for a unified, performant desktop experience. The underlying need is a modern, GPU-accelerated UI framework to replace or supplement the existing web-based interface.
*   **PR #1312** (MiniMax M4/M3.1 Flash): Reflects the community's demand for diverse LLM provider support and the project's role as a hub for native model integration.
*   **PR #1357** (tool_call_id in hooks): A technical improvement driven by user feedback regarding tool orchestration and debugging capabilities.

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported or addressed in the last 24 hours, as indicated by the "0 issues updated" metric. The stability of the current codebase appears stable regarding reported bugs, with the current focus being on feature expansion and architectural rebuilds rather than crisis management.

## 6. Feature Requests & Roadmap Signals
Analysis of the open PRs reveals the project roadmap signals for the near future:

*   **Model Diversity**: The addition of MiniMax models suggests a roadmap focused on supporting a wide array of high-capacity and specialized LLMs (the PR notes M4 as a 204,800-token model).
*   **Desktop Modernization**: The Moonframe rebuild (#1344) is the most significant roadmap item, signaling a move toward a native, high-performance desktop application with "hot-reloadable" capabilities.
*   **Developer Tooling**: The hook payload update (#1357) indicates a roadmap focused on making the agent framework more customizable and debuggable for power users and plugin developers.

## 7. User Feedback Summary
User feedback, as inferred from the PR activity, highlights three primary pain points and desires:

*   **LLM Provider Coverage**: Users and contributors are actively seeking support for cutting-edge models. The MiniMax additions demonstrate a commitment to keeping the "native provider catalog" current with industry leaders.
*   **Desktop Experience**: There is a clear demand for a first-class desktop application that is not just a web wrapper. The move to Moonframe suggests users want lower latency, better resource management, and a more "app-like" feel.
*   **Extensibility/Hooking**: The specific fix for `tool_call_id` suggests users are building complex workflows and need granular control over tool execution lifecycles to debug or modify behavior dynamically.

## 8. Backlog Watch
While no issues are currently open or updated, the "Backlog Watch" should focus on the maintenance of the open Pull Requests:

*   **PR #1312**: Needs maintainer review to integrate the MiniMax models into the stable catalog.
*   **PR #1344**: The Moonframe rebuild is a large-scale change; it requires careful testing to ensure "full web UI parity" is maintained and that the new build modes (`default`, `local-daemon`) function correctly across different system configurations.
*   **PR #1357**: This PR should be merged quickly as it resolves a specific community issue (#1254) and improves the API consistency of the hook system.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest - 2026-12-10

## 1. Today's Overview
CoPaw (agentscope-ai/QwenPaw) shows healthy development activity with 38 PRs merged or closed and 20 issues updated in the last 24 hours. The project maintains a balanced rhythm of bug fixes and feature development, though the issue queue remains active with 13 open/active tickets. Today’s focus centers on stabilizing channel configuration reloads, improving video tool handling, and refining the user interface for tool permissions. The absence of new releases suggests the team is consolidating recent work rather than shipping a major version.

## 2. Releases
No new releases were published today. The latest activity consists of incremental internal PRs and bug fixes. The most recent tagged version appears to be 2.3.1b2 (or 2.3.0.post1), with development occurring on the `main` branch. Users should expect the next release to incorporate the bug fixes and features currently under review.

## 3. Project Progress
- **Merged/Closed PRs (10):** Ten PRs were merged or closed in the last 24 hours, spanning bug fixes across providers, video memory, and console UX. Notable closures include PR #9193 (CI locale fix) and PR #9189 (Windows attachment path correction).
- **Feature Advancement:** Several sizeable features landed, including PR #9154 (pluggable session storage) and PR #9192 (QwenPaw Creator 2.1.0 release with video gateway media). PR #9171 significantly relaxed runtime SHA checks for channel config reloads, addressing a long-standing friction point.
- **Refactoring:** The website migration from Vite SPA to Next.js static export (PR #9110) continues to progress, aiming for improved deployment reliability.

## 4. Community Hot Topics
- **#9119** (150+ views, 2 comments): Users report agents ignoring AGENTS.md directives, performing excessive exploration that exhausts free model quotas. The community is debating the addition of a "direct execution" mode to prevent autonomous probing.
- **#9099** (70+ views, 1 comment): Graceful channel config reloads frequently fail with `SOURCE_REVISION_MISMATCH`, requiring manual restarts. This is the primary driver for PR #9171.
- **#8967** (50+ views, 1 comment): Windows-specific bugs involving Chinese date formats, truncated image attachments, and markdown table clipping in the Tauri/WebView2 desktop app.
- **#9188** (New, 1 comment): A cron scheduling edge case where UTC deadlines paired with local start times cause "repeat-until" schedules to reject validation.
- **PR #9171** (Size/XXXL): The most substantial PR today, resolving the channel config reload issue by relaxing runtime SHA checks while maintaining security elsewhere.

## 5. Bugs & Stability
**High Severity (Active Today):**
- **#9126** (5 comments): *Critical.* Steer continuation and shared `cur_iter` counter cause premature round termination when iteration limits are hit, forcing summary generation and losing user context. No fix PR yet.
- **#9137** (1 comment): A failed channel delivery drops subsequent dequeued requests for the same session, leading to silent request loss.
- **#9135** (1 comment): Cancelling a cron registration desynchronizes the scheduler from `jobs.json`.
- **#9183** (1 comment): Video fallback misses 403 `video_not_available` errors, leaving sessions permanently stuck when video providers reject content.

**Medium Severity:**
- **#9125** (1 comment): `StreamIdleTimeoutError` terminates rounds after 30s of silence, even if content was already output, preventing retries.
- **#9148** (1 comment): Re-truncating old tool results can skip partial lines, causing the model to miss the remainder of a line.

## 6. Feature Requests & Roadmap Signals
- **Direct Execution Mode:** Strong demand from #9119 to suppress autonomous exploration and honor AGENTS.md discipline, potentially via a new agent mode or configuration flag.
- **Pluggable Session Storage:** PR #9154 merges this capability, allowing agents to select backend providers (SQLite default) via `session_storage.backend`. This is a significant infrastructure step for scalability.
- **MCP Tools & Permissions UX:** PR #9191 proposes UI optimization for the MCP tool access control panel, addressing user friction when toggling multiple tool permissions.
- **Remote Tool Execution:** Issues #9143 and #9130 propose unifying remote tool execution capabilities across enterprise and open-source runtimes, suggesting a roadmap toward distributed agent architectures.

## 7. User Feedback Summary
Users are experiencing three primary pain points:
1. **Quota Exhaustion:** Agents freely exploring without direction consume free model limits rapidly, penalizing users on constrained tiers.
2. **Channel Config Instability:** Editing agent.json configurations often fails to apply gracefully, forcing full restarts and disrupting workflows.
3. **Windows Desktop Friction:** The Tauri/WebView2 build exhibits locale-specific date formatting, image path issues, and markdown rendering bugs that degrade the desktop experience.

Satisfaction is moderate; the active PR count and frequent bug fixes indicate responsive maintenance, but the open issue queue and recurring stability bugs (especially #9126 and #9099) suggest areas needing urgent consolidation.

## 8. Backlog Watch
- **#9126** (Created 2026-12-08): The `cur_iter` sharing bug is the most urgent technical debt, with a high risk of data loss during steer continuations. No fix PR is currently open.
- **#9099** (Created 2026-12-06): The channel config reload failure has persisted for days, directly causing the large PR #9171 to address its root causes.
- **#8967** (Created 2026-11-28): The Windows desktop bug report remains open with community workarounds but no official fix merged.
- **PR #9171** (Created 2026-12-09): While open and active, this PR’s merge will be a key indicator of whether the maintainers can resolve the config reload instability.
- **#9119** (Created 2026-12-08): The exploration/quota issue has garnered significant community attention and may drive a feature addition in the next release cycle.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

# ZeptoClaw Project Digest
**Date:** 2026-12-10

## 1. Today's Overview
ZeptoClaw exhibits minimal activity on 2026-12-10, with only a single issue updated in the last 24 hours. The project has seen no new releases, and the Pull Request well is dry with zero merged or opened activity. The sole point of engagement is a feature request aimed at expanding the AI provider ecosystem. Overall, the project is in a state of suspended animation, relying on community-driven contributions to steer its development trajectory.

## 2. Releases
No new releases were published today. The repository currently has no tagged versions available. Users are advised to utilize the latest commit from the default branch, keeping in mind that without formal releases, breaking changes may exist between the working directory and any stable tag that may be introduced in the future.

## 3. Project Progress
Zero Pull Requests were merged or closed today. Consequently, no new features were integrated, and no bug fixes were deployed to the main codebase. The project's development pipeline is currently stalled, with all momentum directed toward issue resolution and feature solicitation rather than code merging.

## 4. Community Hot Topics
The community's primary focus today is Issue #729, titled "[OPEN] Add AI/ML API as a provider and a web_search backend." Authored and updated on 2026-12-10 by Lookoff-AIMLAPI, this issue currently holds zero comments and zero upvotes. The request originates from the AIMLAPI team, who operate an aggregator service providing access to over 10,000 models and MCP tools. The underlying need is to integrate AI/ML API as a provider for chat functionality and as a web search backend within ZeptoClaw, indicating a demand for broader LLM provider compatibility.

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported today. The issue queue remains quiet, with #729 being the solitary item of discussion. There are no associated Pull Requests flagged for bug fixes, suggesting the core codebase is stable or, alternatively, that users are currently focusing on feature expansion rather than stability reporting.

## 6. Feature Requests & Roadmap Signals
The dominant signal from the user base is the integration of AI/ML API. Beyond this specific request, the lack of other open issues makes it difficult to discern a broader roadmap. However, the request for a "web_search backend" alongside a new "provider" suggests users are looking to transform ZeptoClaw into a more versatile AI orchestration tool, potentially positioning it as a frontend or wrapper for diverse LLM services.

## 7. User Feedback Summary
User feedback is currently limited to the solicitation from AIMLAPI. There is no aggregated data on general user satisfaction or pain points outside of this specific integration request. The silence on other issues may imply a satisfied user base with few grievances, or a dwindling active community where users have migrated to other solutions. The request for web search capabilities indicates a use case involving real-time information retrieval, which is a common pain point for static LLM interfaces.

## 8. Backlog Watch
**Attention Needed:** Issue #729
*   **Status:** Open since today (2026-12-10).
*   **Details:** Requires maintainer decision on integrating a new external API provider (AIMLAPI) and implementing a web search backend.
*   **Link:** [Issue #729](https://github.com/qhkm/zeptoclaw/issues/729)
*   **Assessment:** This is the only item warranting maintainer attention at present. If the maintainers accept the integration, it could mark the project's first significant feature addition in its current lifecycle. Monitor this issue for any future comments or linked Pull Requests.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

**ZeroClaw Project Digest**
**Date:** 2026-12-10

### 1. Today's Overview
The ZeroClaw project shows significant engineering momentum heading into mid-December. With 4 issues and 50 pull requests updated in the last 24 hours, development activity is extremely high. The team is in a state of rapid feature delivery and dependency maintenance, though this pace has triggered multiple security advisories. The project appears to be in an active development sprint focused on credential management, security hardening, and cross-platform agent capabilities.

### 2. Releases
No new releases were published today. The repository remains on the master branch with active development occurring through pull requests.

### 3. Project Progress
Today saw 3 PRs merged or closed, focusing on critical security updates and dependency upgrades:
*   **PR #13239**: A necessary dependency update requiring `lettre 0.11.26` to resolve 5 Rust security advisories (RUSTSEC-2026-0665 through RUSTSEC-2026-0669). This was a reactive measure to protect the CI pipeline and downstream users.
*   **PR #13233**: An advisory scan failure flagged the same set of high-severity Rust security issues, prompting the update in #13239.
*   **PR #12266**: Documentation update recording the task-scoped SSH exception for PR #11869, refining the agent's transport reuse capabilities.

Beyond security, the merge of **PR #11869** (task-owned SSH transport reuse) represents a significant architectural advancement for agent connectivity, allowing for more efficient connection management within task lifecycles.

### 4. Community Hot Topics
The most discussed items today reflect the project's focus on secure credential provisioning and identity management:

*   **RFC #12422** (Scoped use of operator-managed outbound credentials): An active RFC with 20 comments discussing a new security layer that allows operators to authorize agents to perform tasks without exposing underlying credentials to the model or chat interface. This is a core security need for enterprise deployments.
*   **PR #12408** (Manage scoped HTTP credentials): A large-scale (XL size) feature implementing scoped HTTP credential management, carrying the accepted config revision and handling stale tabs with 409 responses.
*   **PR #12481** (Provision scoped catalog credentials in OpenBao): Focuses on integrating with HashiCorp OpenBao for secret management, introducing "vault-writers" as a default-off feature.
*   **PR #12596** (Scope username/password and TOTP access independently): Addresses browser credential isolation, ensuring that redirect responses are refused before replay to prevent credential leakage.

### 5. Bugs & Stability
Stability concerns are currently dominated by security advisories rather than runtime bugs:
*   **Critical**: The CI workflow failed an advisory scan due to 5 Rust security vulnerabilities (RUSTSEC-2026-0665 to RUSTSEC-2026-0669). These relate to the `lettre` email encoding library and potentially other dependencies.
*   **High Risk**: PR #11868 (*stop repeated calls before dispatch and retain closeout*) is marked as high risk, aiming to prevent agent loops and ensure clean task termination. Its prerequisite, PR #12265, documents the exception handling for this logic.
*   **Medium Risk**: Issue #7342 concerns identity-based authentication for Azure OpenAI, addressing security policies that block API key usage for specific Azure resources.

### 6. Feature Requests & Roadmap Signals
The roadmap is heavily weighted toward **credential scoping** and **vault integration**. The volume of PRs related to "scoped" credentials (HTTP, catalog, SSH, browser, SSH passwords/TOTP) suggests a strategic shift toward Zero Trust and least-privilege access models. The integration with external vaults like OpenBao and the focus on "default-off" writer features indicate a move toward safer-by-default configurations. Identity-based authentication (Issue #7342) is also a clear priority for Azure OpenAI users.

### 7. User Feedback Summary
User feedback, as reflected in the issue tracker, centers on **secure, non-interactive authentication** and **credential isolation**. Users need ways to authorize agents for specific tasks (RFC #12422) without revealing secrets. There is also a strong demand for supporting modern identity providers and vault systems (OpenBao, Azure OpenAI identity auth) to replace legacy API key management. The high volume of "size:XL" PRs suggests a user base building complex, integrated workflows that require robust, enterprise-grade configuration.

### 8. Backlog Watch
Several items require maintainer attention to unblock the pipeline:
*   **Issue #13233**: The recent advisory scan failure needs resolution. The fix is in PR #13239, but maintainers must ensure the update integrates cleanly without breaking existing workflows.
*   **PR #11847** (feat: add native Rust XMPP): This is a massive feature (size:XL) that has been open since October 2026. It sits at a decision point regarding "duplicate-crate allowances" and legacy OMEMO support. It requires a maintainer decision to merge or split before integration.
*   **Issue #12319** (Track bounded duplicate-crate allowances): A follow-up issue tracking the acceptance of XMPP maintenance updates, also stalled by the same maintenance decisions as #11847.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*