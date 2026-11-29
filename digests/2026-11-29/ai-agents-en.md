# OpenClaw Ecosystem Digest 2026-11-29

> Issues: 120 | PRs: 500 | Projects covered: 12 | Generated: 2026-11-29 06:57 UTC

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
**Generated:** 2026-11-29

## 1. Today's Overview
OpenClaw maintained a high velocity of development today, with 500 PRs updated and 120 issues refreshed in the last 24 hours. The project shows strong engineering activity, driven by a rapid release cadence (two versions in as many days) and a focus on stabilizing core workflows following the 2026.11.12 release. While the volume of commits suggests active development, the prevalence of "stale" and "needs-maintainer-review" labels across both issues and PRs indicates a potential bottleneck in merging and triage, despite a healthy pipeline of contributions.

## 2. Releases
**v2026.11.12** (Released 2026-11-12) and **v2026.11.11** were published recently. v2026.11.12 highlights include: "Live chats keep their place" enabling concurrent messaging without losing prior agent replies, and "Codex keeps replying across turns." v2026.11.11 contains 134 commits from 100 PRs and 40 contributors. No breaking changes or migration notes are specified in the release summaries, suggesting these are incremental stability and polish updates.

## 3. Project Progress
**Merged/Closed Activity:** 167 PRs were merged or closed today. A significant cluster of merges occurred this morning (PRs #208090 through #208088), focusing on UI fixes, model setup stability, and debug capture reliability. Key completed work includes fixing chat agent selection during model setup (#208090), preserving completed Linux Quick Chat replies after reconnection (#208073), and ensuring Gateway debug captures survive startup maintenance (#208056). A notable closed PR (#207728) refined Moonshot completion rejection logic.

**Features Advanced/Fixed:** Several UI/UX refinements landed, including fixing the "open selected cloud worker profile" navigation (#208089), naming accounts in channel health alerts (#208088), and keeping unavailable Workboard/Skill Workshop links visible rather than breaking (#208060, #207983). Stability fixes addressed repeated chat history read overhead on Gateways and preventing OpenAI image requests from hanging on Ctrl-C.

## 4. Community Hot Topics
The most discussed issue is **#204775** (79 comments), tracking the "Design: prepared-release updates" state on `main`. This issue serves as the central coordination point for update paths, describing what has landed, how updates work, and what remains. Its high comment count reflects its role as a release gate.

Other highly active threads include **#183048** (14 comments) regarding Slack outbound queue `unknown_after_send` entries, and **#205007** (12 comments) which, despite a sensational title referencing security takeovers, appears to contain technical dialogue about OAuth flows and device code challenges. Among PRs, the flurry of #208xxx merges dominate current discussion, particularly #208048 which fixes forked Claude chat separation after Gateway crashes—a critical stability issue for multi-turn sessions.

## 5. Bugs & Stability
Today saw several critical bug reports, primarily centered on state corruption and session stability:
*   **#207162** (8 comments, P0): A Linux ext4 inode replacement issue where the `openclaw.sqlite-wal` file was unlinked live by the Gateway, causing B-tree corruption and SIGKILL. This is a production-grade data-loss risk.
*   **#203065** (8 comments, P0): macOS app-owned Gateway service failing to update, getting stuck on 2026.11.4 and entering a credential recovery loop.
*   **#207850** (5 comments, P1): iMessage dispatching inbound DMs twice, with the first "fenced" run failing and sending an error to the user.
*   **#205790** (4 comments): The "Knowledge conversation scribe" stopping runs when history reads are truncated.

Fix PRs are actively moving on some of these; **#208048** specifically addresses the fork-conversation crash scenario linked to session stability.

## 6. Feature Requests & Roadmap Signals
Feature requests today are heavily weighted toward UI polish and cross-platform consistency, rather than core architectural shifts. Key signals include:
*   **#188475**: Control UI image viewer stepping through all chat images with a thumbnail strip.
*   **#188469**: Fixing the model picker to show single models instead of "All models (1)".
*   **#189815**: Adding WhatsApp progress drafts starting with an edit action.
*   **#187243**: Optional silent (no-notification) delivery for audio transcript echoes.

The concentration of "platinum hermit" and "gold shrimp" rating PRs suggests a focus on power-user features and performance optimizations (e.g., workboard lifecycle sweeps, image request handling) alongside core session state management.

## 7. User Feedback Summary
User pain points today cluster around **state synchronization** and **cross-channel consistency**. The most severe feedback involves data loss risks (#207162 SQLite WAL corruption) and credential recovery loops (#203065 macOS). Usability friction is high regarding stale UI states—session labels becoming uneditable during refreshes, model pickers showing phantom entries, and device tokens getting locked in rotation loops (#189206). The "fenced" iMessage behavior (#207850) and duplicate DM dispatches represent significant trust issues in the messaging layer. Overall, satisfaction appears high for new features (releases v2026.11.11/12), but stability in long-running sessions and cross-platform credential management remains the primary source of dissatisfaction.

## 8. Backlog Watch
Several long-unanswered or maintainer-blocked items require attention:
*   **#204775** (Design: prepared-release updates): 79 comments, open since 2026-11-24. This is the critical path for the next release; maintainer decision is needed to unblock the update mechanism.
*   **#183048** (Outbound queue: no CLI to inspect/settle unknown_after_send): 14 comments, open since 2026-10-25. A functional gap in Slack delivery recovery that has persisted for over a month.
*   **#205007** (Security review request): 12 comments, open since 2026-11-25. Despite the alarming title, it requires a security team review.
*   **#187350** (Plugin metadata snapshot rescans entire tree): 8 comments, open since 2026-10-29. A performance regression causing 58s startups on large plugin trees; a fix would yield immediate user-perceived speed gains.
*   **#208056** (Keep Gateway debug captures working after startup maintenance): Merged today, but represents a recurring pain point in the backlog that has now been resolved.

---

## Cross-Ecosystem Comparison

### 1. Ecosystem Overview
The personal AI assistant and agent open-source ecosystem in late-November 2026 is characterized by a bifurcation between high-velocity, feature-rich frameworks and lean, stability-focused runtimes. Projects like **OpenClaw**, **ZeroClaw**, and **Hermes Agent** dominate with heavy commit throughput (hundreds of PRs/week), focusing on cross-platform agent orchestration, SDKs, and complex workflow automation. Conversely, projects such as **NullClaw**, **IronClaw**, and **ZeptoClaw** exhibit minimal activity, often residing in maintenance or niche specialization modes. A middle tier—**NanoBot**, **PicoClaw**, **NanoClaw**, and **LobsterAI**—prioritizes specific niches: media handling, provider compatibility, lightweight deployment, and collaborative UX respectively. Security and sandbox bypasses represent a critical, cross-cutting concern across the landscape, driving urgent maintenance cycles in several repositories.

### 2. Activity Comparison

| Project | Issues (Open/Active) | PRs (Open/Merged) | Release Status | Health Score* |
| :--- | :---: | :---: | :---: | :---: |
| **OpenClaw** | 120+ (High Velocity) | 500 Updated / 167 Merged | v2026.11.12, v2026.11.11 | **High** (Active, but triage bottleneck) |
| **ZeroClaw** | 9 (Subset of 58 updates) | 50 Updated / 5 Merged | None (Pre-release/Stable) | **High** (Security-hardening focus) |
| **Hermes Agent** | 11 (High Velocity) | 50 Updated | v0.23.5+canary | **High** (Rapid canary cycle) |
| **CoPaw** | 8 (Cluster of bugs) | 7 Updated / 1 Merged | 2.3.0-beta.2 | **Medium** (Windows/i18n stability focus) |
| **NanoClaw** | ~7 (Inferred) | 7 Updated | v2026.11.0 | **Medium** (Setup/credential focus) |
| **NanoBot** | 8 (Stable queue) | 3 Updated | None | **Medium** (Media/Windows bugs) |
| **PicoClaw** | 5 (Security + Fork) | 5 Updated | None | **Low-Medium** (Maintenance transition) |
| **LobsterAI** | 0 (Stable queue) | 1 Merged | None | **Medium** (UI/UX polish) |
| **IronClaw** | 1 (QA Bug) | 0 | v1.4.1 | **Low** (Maintenance mode) |
| **NullClaw** | 1 (Critical) | 0 | v2026.5.29 | **Critical** (Security regressions) |
| **OpenClaw (core)** | 120+ (Refreshed) | 500 Updated / 167 Merged | v2026.11.12 | **High** |

*\*Health Score is a qualitative assessment based on activity velocity, release freshness, and issue/PR stability.*

### 3. OpenClaw's Position
OpenClaw occupies the **dominant high-velocity hub** of the ecosystem. Its advantages over peers include:
*   **Technical Approach:** A "core reference" architecture that integrates UI, model setup, and Gateway stability, positioning it as a full-stack assistant framework rather than a specialized tool.
*   **Community Size:** It exhibits the highest commit volume (500 PRs updated daily), indicating a large, active contributor base compared to the niche or low-activity projects.
*   **Positioning:** It sits at the intersection of stability (recent v2026.11.12 release) and rapid iteration (two versions in 48 hours), making it the de facto integration point for developers building or extending AI assistants. However, it faces a "triage bottleneck," with numerous stale items (#204775 with 79 comments) suggesting maintainer capacity is strained despite high output.

### 4. Shared Technical Focus Areas
Several critical requirements emerge across the ecosystem, highlighting industry-wide priorities:
*   **Sandbox & Security Bypasses:** Critical vulnerabilities regarding path guards and MCP tool bypasses are reported in **PicoClaw** (#3479, #3480), **ZeroClaw** (#12799), and **NullClaw** (#1096). This indicates a fundamental industry challenge in securing agent-tool interactions.
*   **Credential & Setup Ergonomics:** The "double registration" friction for HashiCorp Vault is a primary pain point in **NanoClaw** (#4586) and **NanoBot**, while **OpenClaw** grapples with credential recovery loops (#203065) and Linux WAL corruption (#207162).
*   **Cross-Platform Stability:** Windows compatibility issues are pervasive, affecting **CoPaw** (Windows shell tests/POSIX commands), **NanoBot** (Microsoft Store Python), **Hermes Agent** (WSL/bash scripts), and **OpenClaw** (Linux ext4 inode issues).
*   **Session & State Management:** Persistent session state, credential rotation loops, and debug capture reliability are central concerns in **OpenClaw** and **Hermes Agent**.

### 5. Differentiation Analysis
*   **Feature Focus:** The spectrum ranges from **OpenClaw**'s comprehensive agent orchestration and UI/UX polish to **NullClaw** and **IronClaw**'s minimal, security-hardened runtimes. **LobsterAI** and **LobsterAI** focus on collaborative/coworker UX and DSH integration, while **PicoClaw** and **ZeroClaw** emphasize provider expansion and runtime hardening.
*   **Target Users:** **OpenClaw**, **Hermes Agent**, and **CoPaw** target power users and developers building complex, multi-agent workflows. **NanoClaw**, **NanoBot**, and **PicoClaw** cater to users seeking lightweight, embeddable, or highly specialized assistants. **IronClaw** and **NullClaw** appear to serve niche or legacy users, given their low activity.
*   **Technical Architecture:** **OpenClaw** and **Hermes Agent** operate as heavyweight gateway/desktop frameworks. **ZeroClaw** and **NullClaw** are leaner, focusing on core execution loops. **NanoClaw** and **NanoBot** suggest a modular or plugin-oriented approach. **LobsterAI** is distinguished by its focus on the "coworker" and DSH (Direct Share Handler) integration model.

### 6. Community Momentum & Maturity
*   **Rapidly Iterating:** **OpenClaw** and **Hermes Agent** are in a state of constant, high-velocity evolution, pushing multiple canary/stable releases weekly. **ZeroClaw** also shows high update frequency, driven by security patches.
*   **Stabilizing:** **LobsterAI** and **IronClaw** show low issue counts and minimal PR activity, indicating mature, stable codebases in maintenance mode.
*   **Transitional/Volatile:** **PicoClaw** faces a fork scenario (#3417), signaling maintenance instability. **CoPaw** is actively fixing a cluster of Windows and governance bugs, indicating a maturation phase ahead of a potential 2.4.0 release. **NullClaw** is effectively dormant, with activity limited to a single critical security report.

### 7. Trend Signals
*   **Security-First Mindset:** The sheer volume of sandbox escape and command gate bypass reports across **PicoClaw**, **ZeroClaw**, and **NullClaw** signals that security is no longer a "nice-to-have" but a baseline requirement for any agent framework handling external tools or APIs.
*   **The "Double Registration" Friction:** The recurring theme of credentials needing registration in both the tool and an external manager (Vault/OneCLI) highlights a gap in abstraction layers that the ecosystem must resolve to improve usability.
*   **Platform Fragmentation Pressure:** The high incidence of Windows-specific bugs and macOS sandbox issues underscores the difficulty of maintaining a consistent agent experience across diverse operating systems and distribution channels (e.g., Microsoft Store).
*   **Triage as a Bottleneck:** Despite high commit velocity in projects like **OpenClaw**, the prevalence of stale issues and PRs labeled "needs-maintainer-review" suggests that the community's ability to ingest and stabilize contributions is the primary barrier to releasing polished, production-ready software.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot Project Digest
**Date:** 2026-11-29

### 1. Today's Overview
Nanobot shows moderate development activity with 8 new issues and 3 PRs addressed in the last 24 hours, indicating a stable but feature-active state. The project has no new releases. The issue queue is currently healthy at 8 open/active items, with contributors addressing recent bugs related to tool-calling, media handling, and platform-specific behaviors. The high volume of issues dated 2026-11-29 suggests active maintenance ahead of a potential version cycle.

[GitHub Repository](https://github.com/HKUDS/nanobot)

### 2. Releases
No new releases were published in the last 24 hours. The project remains on its latest released version. Users should monitor the repository for version bumps, especially given the recent surge of bug fixes and enhancements targeting the WebUI and provider layers.

### 3. Project Progress
Three PRs were updated recently:
- **#6832** (OPEN): Fixes inline reference preservation for pasted attachments, directly resolving Issue #6827.
- **#6824** (CLOSED): Enhances MCP tool discovery by exposing service directories upfront, improving model tool-selection efficiency.
- **#3137** (CLOSED): Introduces a unified `manage_skill` tool for skill CRUD operations, consolidating filesystem-based skill management.

### 4. Community Hot Topics
The most discussed issues today center on media handling and platform compatibility:
- **#6805** (4 comments): Large iPhone-resolution images (~4032×3024) fail silently after a 502 error, crashing the vision pipeline without downscaling. Users request configurable max image sizes.
- **#6827** (0 comments): pasted file paths lose positional context when converted to attachments, breaking natural language references like "Keep A.png unchanged; edit B.png."
- **#6831** (0 comments): Windows Microsoft Store Python users experience a "file not found" error on WebUI browser handoff.
- **#6830** (0 comments): Documentation gaps regarding shell path checks, plugin sandboxing, and SSRF refusal limitations.

[Issue #6805](https://github.com/HKUDS/nanobot/issues/6805) | [Issue #6827](https://github.com/HKUDS/nanobot/issues/6827) | [Issue #6831](https://github.com/HKUDS/nanobot/issues/6831)

### 5. Bugs & Stability
Four bugs were reported today, all marked [OPEN]:
- **#6825** (1 comment): Gemini OpenAI-compat tool-call failures due to streaming parallel `tool_calls` merging and post-compaction 400 errors on leading tool calls.
- **#6827** (0 comments): File path positioning loss during attachment conversion (see PR #6832 for fix).
- **#6831** (0 comments): WebUI browser handoff failure on Windows Microsoft Store Python.
- **#6830** (0 comments): Shell path checks and SSRF guards documented as best-effort but functionally weaker than suggested.

No fix PRs are currently open for the today-reported bugs, though #6832 addresses #6827.

### 6. Feature Requests & Roadmap Signals
Three enhancement proposals were created today:
- **#6829**: Request to expose manual cron job execution through the agent tool, enabling on-demand runs of recurring digests/reminders.
- **#6828**: Proposal for an environment variable to disable "openclaw" conventions (SOUL.md, USER.md, etc.) that are not widely adopted.
- **#1012** (aged): Long-standing request for subagent profiles with configurable tools and skills, allowing specialized agent types (e.g., research-only or coding-focused).

### 7. User Feedback Summary
Users are actively troubleshooting media pipelines and cross-platform compatibility. The most significant pain point is **silent vision failures** with large images (#6805), where uploads succeed but image processing breaks without feedback. Windows Microsoft Store Python users report a **blocking WebUI launch issue** (#6831). There is also demand for **granular feature toggles** (#6828) to disable conventions that clutter the workspace for users not following those standards.

### 8. Backlog Watch
- **#6805** requires maintainer attention regarding image downscaling configuration and error handling transparency.
- **#1012** (created Feb 2026, updated Nov 2026) remains open with 3 comments, representing a significant UX gap for subagent specialization that has seen little progress despite being a long-requested feature.
- **#6825** (created Nov 28) is a critical bug for Gemini API users leveraging OpenAI-compatible tool-calling; a fix is pending or in review.

---

*Data sourced from GitHub snapshot on 2026-11-29. Analysis focuses on open/active items and recent closures to assess project health and direction.*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent Project Digest
**Generated:** 2026-11-29

## 1. Today's Overview
Hermes Agent today demonstrated high development velocity with 11 issues and 50 PRs updated in the last 24 hours. The project released canary build v0.23.5+canary.20261128T064458Z on November 28, 2026. Activity is dominated by bug fixes and refinements to the desktop gateway and billing systems, with several critical Windows compatibility and session management issues resolved. The merge-to-close ratio suggests a healthy rhythm of shipping fixes alongside feature work.

## 2. Releases
**New Release:** Hermes Agent v0.23.5+canary.20261128T064458Z (canary.20261128T064458Z-v0.23.5)
*   **Release Date:** November 28, 2026
*   **Notes:** This canary build includes the latest fixes and features. No breaking changes or migration notes are specified in the release tag, indicating a incremental update within the v0.23.x series. Users on stable channels may need to wait for the sequencer to propagate these changes.

## 3. Project Progress
A substantial 8 PRs were merged/closed today, reflecting focused progress on bug fixes and gateway stability.
*   **Gateway Stability:** PR #128673 addressed credential and cooldown expiry during system suspend, preventing issues after long sleeps. PR #161403 fixed a product bug where cancelled exec quick commands left child processes running.
*   **Desktop & TUI:** PR #131014 resolved a navigation bug where clicking a bot in the Bots list sometimes failed to open the correct chat. PR #139561 preserved sessions until completion delivery, preventing cancellation of in-flight processes.
*   **CLI & Workflow:** PR #156055 fixed a WebSocket size mismatch in the TUI gateway's owner-forward logic. PR #152351 addressed a Nix package environment issue where plugin changes failed due to missing `uv.lock` files.

## 4. Community Hot Topics
The most active discussions today center on session management and platform-specific bugs.
*   **Session State & Memory (Issue #31584):** A long-standing feature request to treat `memory-context` as background context rather than authoritative user-message content. With 14 comments, it highlights a fundamental architectural tension in how agents manage persistent state vs. immediate prompts.
*   **Gateway Performance (Issue #160281):** Reports that an idle gateway on a multi-profile install burns 50-70% of a core and reads 110 MB/s. This performance regression, linked to change-watcher and board diagnostics rebuilds, is a critical stability concern for power users.
*   **Billing & Auth (Issue #159540):** A significant bug where silent model fallback to `anthropic/claude-fable-5.2` occurred after Nous Portal OAuth expiration, resulting in $20.81 in drained top-up credits. This underscores the financial risk of silent provider switches.
*   **Webapp Limits (Issue #161387):** A recent bug where the Webapp accepted more than 10 images (staging 28 JPEGs and a PowerPoint) but the gateway rejected the message on send with `invalid_params`.

## 5. Bugs & Stability
Today saw several critical stability and compatibility bugs resolved or actively reported:
*   **Windows Cron Scripts (Issue #161032):** Scripts with `.sh`/`.bash` extensions fail with exit 127 on Windows hosts with WSL, because the gateway process's PATH resolves bash via bare `shutil.which()` hitting the System32 WSL stub.
*   **Profile Switching (Issue #158364):** A profile switch leaves the previous chat's `session_id` in place, causing the next prompt to fail with `Prompt failed` as the gateway looks up the ID in the new profile and returns `not_found`.
*   **Slack Threading (Issue #161405):** With the default `bot_loop_guard`, a bot's new, unrelated ask in a Slack thread it already answered is dropped permanently, and the dropped post still receives the ✅ reaction, misleading the sender.
*   **kanban Completion (Issue #161404):** A completion claim is checked against the tree the host loads, but does not verify *where* the claimed work actually landed, allowing workers to pass checks even when editing detached copies or stale clones.

## 6. Feature Requests & Roadmap Signals
Several feature requests filed today signal near-term roadmap directions:
*   **Profile Management (Issue #161400):** Users request the ability to choose which profiles "Update all" applies to in Plugin settings, rather than applying globally.
*   **Subagent Tool Scoping (Issue #161377):** A proposal to pass `subagent_id` to tool hooks and middleware, allowing plugins to scope delegated child tool calls more precisely.
*   **Session Takeover (PR #117321 - Open):** An opt-in feature allowing one chat to "follow" a user between devices, tracking ownership at the person level rather than the surface level.

## 7. User Feedback Summary
User feedback today reveals a mix of frustration with performance regressions and appreciation for granular control.
*   **Performance Anxiety:** The gateway CPU burn issue (#160281) is the most palpable pain point for users with large installations (9.6k sessions), suggesting a need for more efficient idle-state management.
*   **Financial Risk:** The silent model fallback and credit drainage (#159540) represents a serious trust issue; users expect explicit confirmation before provider switches that cost money.
*   **Usability Friction:** The profile switching bug (#158364) and image limit mismatch (#161387) cause immediate, visible "Prompt failed" errors and `invalid_params` rejections, disrupting the user flow.

## 8. Backlog Watch
*   **Issue #31584 (Memory Context):** Created May 24, 2026. Despite being open for months and having 14 comments, it remains without a clear maintainer resolution. It is a high-priority item for anyone wanting to understand the agent's long-term memory architecture.
*   **Issue #160281 (Gateway Performance):** Created November 26, 2026. Recently opened but already generating significant concern due to the performance metrics (50-70% CPU, 110 MB/s I/O) on non-trivial installations.
*   **PR #117321 (Session Takeover):** Created September 20, 2026. Open for over two months with no merger, representing a potentially valuable UX feature stalled in the review/implementation pipeline.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw Project Digest**
**Date:** 2026-11-29
**Repository:** [github.com/sipeed/picoclaw](https://github.com/sipeed/picoclaw)

### 1. Today's Overview
PicoClaw exhibits a mixed health signal today, marked by a surge in security-focused bug reports and the emergence of an active external fork. The core repository (sipeed/picoclaw) saw 5 issues and 5 PRs updated in the last 24 hours, though no new releases were published. The most significant development is Issue #3417, where the original maintainer acknowledged abandonment and an external user (afjcjsbx) announced an active fork to ensure project continuity. This suggests the project is at a crossroads regarding maintenance sustainability. Internally, the team is addressing critical path traversal and safety guard bypasses, indicating a focus on stabilizing the core agent runtime despite the maintenance transition.

### 2. Releases
No new releases were published today. The latest release history is currently unavailable in the provided snapshot.

### 3. Project Progress
Activity today was dominated by merges and security patches. Three PRs were merged or closed:
*   **PR #3478:** A localization fix translating device code labels into Brazilian Portuguese.
*   **PR #3471:** The addition of `llmtr` as a new OpenAI-compatible provider, expanding supported API integrations.
*   **PR #1555 & #1558:** Historical merge clusters updating the codebase with fixes from March.
On the feature front, PR #3471 represents a significant provider integration, allowing users to connect to LLMTR services natively.

### 4. Community Hot Topics
The community's attention is currently split between the project's future and immediate security concerns.
*   **#3417 (Active Fork):** The most commented issue (6 comments) details the fork by afjcjsbx. This highlights a strong community demand for the project's survival and serves as the primary signal for its continued existence.
*   **#3471 (New Provider):** Open with 0 comments but represents a technical expansion requested by users seeking broader LLM compatibility.
*   **#3479 & #3480 (Security):** Two freshly opened bugs (0 comments each) regarding workspace and path guard bypasses, indicating immediate user concerns about agent safety.

### 5. Bugs & Stability
Two critical security bugs were reported today, ranking as high severity due to their potential to bypass core safety restrictions.
*   **#3480 [BUG]:** Reports that guards (MCP tools, `restrict_to_workspace`, and exec deny patterns) fail when commands are quoted or when using MCP tools, allowing actions on unintended routes.
*   **#3479 [BUG]:** Details how `restrict_to_workspace: true` can be bypassed via symlinked directories, swap-before-shell attacks, and `.git` pointers.
*   **Status:** No fix PRs exist for these specific issues as of yet; they were opened today (2026-11-29).

### 6. Feature Requests & Roadmap Signals
The most notable roadmap signal is the addition of the `llmtr` provider (PR #3471), suggesting the project is actively expanding its compatibility matrix beyond the major players. The community's interest in the fork (#3417) also signals a demand for more frequent updates or a more permissive maintenance cycle that the current sipeed repository may not be providing. Future roadmap signals point toward provider diversification and improved guardrail mechanisms.

### 7. User Feedback Summary
User feedback today reveals two primary pain points:
1.  **Safety & Trust:** A recurring theme in issues #3479 and #3480 is a lack of confidence in the agent's ability to respect workspace and path boundaries, which is critical for autonomous operation.
2.  **Provider Fragmentation:** Users are seeking support for non-standard or regional LLM providers (like LLMTR), indicating PicoClaw is being used in diverse infrastructure environments where standard OpenAI/Azure/GCP covers are insufficient.

### 8. Backlog Watch
*   **#3369 [Feature]:** Open since September 2026, this request for OpenCode Go session header support has 4 👍 and 3 comments. It remains a high-priority backlog item as it relates to conversational context management, a core functionality for AI assistants.
*   **#3454 [Closed]:** A stale issue regarding model identifier validation was closed recently, but it highlights an ongoing friction point regarding case-sensitivity in model IDs that may require a more permanent solution in the provider configuration layer.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw Project Digest**
**Date:** 2026-11-29
**Source:** [GitHub Repository](https://github.com/qwibitai/nanoclaw)

### 1. Today's Overview
NanoClaw exhibits moderate but focused activity ahead of the late-November period. The project saw 7 new Pull Requests (PRs) and 2 Issue updates within the last 24 hours. A significant portion of today’s activity centers on infrastructure stability, specifically resolving setup bottlenecks and credential management limitations. While no new releases were published, the volume of PR merges and issue triage suggests active development momentum targeting the next version cycle. The overall health appears stable, with maintainers efficiently cycling through bug fixes and feature implementations.

### 2. Releases
No new releases were published today. The latest version referenced in the activity is `v2026.11.0`, with a hardened agent image tagged `v2026.11.0-20261128T0454`. No breaking changes or migration notes were associated with today’s updates.

### 3. Project Progress
Seven PRs were merged or updated today, representing a mix of bug fixes and feature deliveries. Key advancements include:
*   **Setup & Installation:** PR #4049 fixed a stale corepack issue that was breaking `pnpm install` during setup.
*   **Agent Skills:** PR #4581 introduced `/add-remote-mailbox`, enabling session mailbox access over HTTP rather than requiring a mounted session directory, expanding runtime compatibility.
*   **Channel & Adapter Stability:** PRs #4533, #4534, and #4587 addressed mailbox polling efficiency, abandoned reply cleanup, and WhatsApp send delivery confirmation, respectively.
*   **Image Refresh:** PR #4585 refreshed the hardened agent image to the latest `v2026.11.0` build.

### 4. Community Hot Topics
The most discussed topics today revolve around **credential interoperability** and **setup ergonomics**.
*   **Issue #4586** (Open, 0 comments) highlights a critical friction point: operators must register secrets a second time in OneCLI if they are already stored in an external secret manager like HashiCorp Vault. This duplication workflow is the most active community pain point currently.
*   **PR #4049** (Open, 0 comments) is the most technically critical PR for new users, fixing a blocking `corepack` error during initial installation.
*   **PR #4581** (Open, 0 comments) represents a significant usability feature, allowing agents to operate in restricted environments (sandboxes, remote machines) without host folder mounting.

### 5. Bugs & Stability
Stability improvements were the primary focus of today’s PR activity. Three mailbox-related bugs were addressed:
*   **PR #4535** prevents the runner from re-reading through a session's entire history (up to 42,000 messages) on every poll.
*   **PR #4534** cleans up "replies left behind by timed-out ncl calls," preventing slot exhaustion in long-running direct messages.
*   **PR #4587** fixes a WhatsApp adapter bug where refused sends were recorded as errors instead of delivered status.
No critical crashes were reported in the Issues section today; the focus was on operational edge cases.

### 6. Feature Requests & Roadmap Signals
Feature development is actively diversifying the agent's operational scope.
*   **Remote Execution:** The addition of `/add-remote-mailbox` (PR #4581) signals a roadmap shift toward making NanoClaws operational in sandboxes and remote environments, breaking the dependency on mounted host folders.
*   **Credential Automation:** The open Issues #4584 and #4586 regarding Vault integration suggest a future roadmap goal of seamless external secret manager integration, eliminating the need for double registration.

### 7. User Feedback Summary
User feedback today highlights two distinct pain points:
*   **Operational Friction:** New users encounter blocking installation errors related to `corepack` (Issue/PR #4049 context), while existing users face repetitive credential management workflows when using HashiCorp Vault.
*   **Environment Constraints:** Users in sandboxed or remote environments (mentioned in PR #4581) are constrained by the current requirement for mounted session directories, indicating a demand for more flexible deployment models.

### 8. Backlog Watch
Several important items require maintainer attention or are nearing resolution:
*   **Issue #4584 & #4586:** These twin issues on Vault credential integration are the most critical backlog items. They address the "double registration" problem and have zero comments, suggesting they may need maintainer clarification or design input to resolve the architectural gap between OneCLI and external secret managers.
*   **PR #4049:** Despite being opened in October, this PR remains open and is blocking smooth setup for new installers. It requires a maintainer merge or closure decision to reduce the "time-to-first-run" for the project.
*   **PR #4581:** This feature PR is relatively fresh and merging would significantly broaden the project's usability across different runtime environments.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw Project Digest
**Date:** 2026-11-29

## 1. Today's Overview
NullClaw is currently in a low-activity state with no releases, PR activity, or new issue creation beyond a single critical security update published today. The project appears to be in maintenance mode, with the latest release (v2026.5.29) having been published on 2026-11-29. The sole update today is a newly reported bug regarding sandbox escapes and command gate bypasses, indicating ongoing stability concerns in the v2026.5.29 release.

## 2. Releases
No new releases were published today. The most recent release remains **v2026.5.29**, published on 2026-11-29. No release notes or changelog details are available in the provided data for this version.

## 3. Project Progress
Zero merged or closed PRs were recorded in the last 24 hours. Development activity is currently stalled, with no contribution merges or closures to report. The project's GitHub metrics show a complete lack of pull request movement.

## 4. Community Hot Topics
The most significant activity today centers on **Issue #1096**, the only open issue as of this digest. This bug report details critical security vulnerabilities regarding sandbox escapes and command gate bypasses. The issue has zero comments and zero reactions, suggesting it is either newly filed or awaiting triage. The underlying need appears to be a comprehensive security review of the sandboxing mechanisms and command execution gates.

## 5. Bugs & Stability
**Critical** - Issue #1096 reports three configured security limits that "do not hold in v2026.5.29":
1. **Subagent shell commands bypass sandboxing** - Commands run via `spawn` escape the intended security boundaries
2. **Medium-risk command gate only checks first word** - Allows potential bypass through multi-word command construction
3. **`workspace_only` constraint does not cover shell or MCP tools** - Permits operations outside the designated workspace

No fix PRs exist currently; these appear to be regressions or design flaws in the current release.

## 6. Feature Requests & Roadmap Signals
No feature requests or roadmap signals can be inferred from today's data. The absence of new issues or PRs suggests either user satisfaction with current features, user abandonment, or a lack of community engagement. The project roadmap appears dormant.

## 7. User Feedback Summary
The single reporter (Android-Login-Analysis) highlights significant user trust concerns. The reporter notes that SECURITY.md requests private vulnerability reporting, but this is "not enabled on this repository," forcing public disclosure. This creates a problematic feedback loop where security researchers must publicly expose vulnerabilities rather than responsibly reporting them. The three securitylimit bypasses represent fundamental trust issues with the agent's command execution layer.

## 8. Backlog Watch
**Issue #1096** (Created/Updated: 2026-11-29) requires immediate maintainer attention. Despite being newly filed, it exposes critical security vulnerabilities affecting the current release. The lack of a SECURITY.md enablement and the reporter's forced public disclosure suggests maintainers may need to establish responsible vulnerability disclosure processes. No other long-unanswered issues are present in the data, but the security state of v2026.5.29 warrants urgent review.

---
*Data source: GitHub repository nullclaw/nullclaw, analyzed 2026-11-29*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

**IronClaw Project Digest**
*Generated on: 2026-11-29*
*Source: GitHub Data for nearai/ironclaw*

### 1. Today's Overview
The IronClaw project exhibited minimal activity on 2026-11-29, with only a single issue updated in the last 24 hours. The project is currently in a stable state regarding code contributions, as no Pull Requests were merged or closed today. The sole activity consists of a quality assurance bug report concerning workspace limitations, suggesting the project is in a maintenance phase rather than aggressive development. Overall health appears steady, with community attention focused on refining existing tool boundaries rather than implementing broad new features.

### 2. Releases
No new releases were published today. The most recent tag referenced in the issue data is **ironclaw-v1.4.1** (commit b011eb3), indicating the project is currently operating on the v1.4.1 release binary. No release notes or changelogs were associated with today's activity.

### 3. Project Progress
Progress today was effectively zero in terms of merged code. The only measurable update was the opening and updating of a single issue. No Pull Requests entered the merged or closed state, meaning no new features or bug fixes were integrated into the main codebase during this period.

### 4. Community Hot Topics
The community hot topic for today is **Issue #8175**, which has garnered attention due to its specific technical constraint.
*   **Link:** [nearai/ironclaw Issue #8175](https://github.com/nearai/ironclaw/issues/8175)
*   **Analysis:** This issue highlights a discrepancy between the documentation and the actual behavior of the `builtin__shell` tool. Users expect the shell tool to adhere to workspace limits similar to `builtin__write_file`, but currently, the shell tool writes outside the designated workspace. This signals a need for better documentation clarification or a technical adjustment to enforce workspace boundaries for shell operations.

### 5. Bugs & Stability
The primary bug reported today is **Issue #8175**, categorized under "qa-bug."
*   **Severity:** Medium. The bug does not cause a crash but creates a functional limitation where the shell tool operates outside the workspace constraints that the `write_file` tool respects.
*   **Status:** No fix PR exists yet. The issue is currently open with zero comments, indicating it is a fresh report or one that has not yet been triaged by maintainers.
*   **Underlying Need:** The report underscores a gap in the "Built-in tools" documentation regarding path limits, specifically the distinction between file-tools and shell tools.

### 6. Feature Requests & Roadmap Signals
No feature requests were reported or merged today. However, the activity in Issue #8175 serves as a roadmap signal. It suggests that improving the **consistency and documentation of workspace boundaries** across different built-in tools (shell vs. file) is a priority for the project maintainers to ensure a predictable user experience.

### 7. User Feedback Summary
User feedback, as evidenced by the latest issue, centers on **tool interoperability and documentation clarity**.
*   **Pain Point:** Users attempting to use the shell tool within a constrained environment find that the "workspace limit" applies strictly to file operations (`write_file`) but not to shell operations. This leads to unexpected behavior or security concerns regarding file placement.
*   **Satisfaction:** The fact that this was caught via QA testing (QA Test Date: 2026-11-26) suggests the project's testing framework is catching edge cases, but the user experience is currently hindered by unclear boundaries.

### 8. Backlog Watch
**Issue #8175** itself is the critical backlog item requiring maintainer attention.
*   **Link:** [nearai/ironclaw Issue #8175](https://github.com/nearai/ironclaw/issues/8175)
*   **Why it needs attention:** With zero comments and the issue being created just today (2026-11-29), it sits at the top of the backlog. Maintainers need to determine if this is a documentation fix (updating the "docs" to reflect the limit) or a code fix (limiting the `shell` tool's output directory). Given the reference to "file-tools only" in the title, a documentation update is the likely immediate solution, but a code adjustment may be required for consistency.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

Here is the LobsterAI project digest for 2026-11-29.

### 1. Today's Overview
LobsterAI, the open-source personal AI assistant, experienced a quiet day in terms of issue activity, with **0 new issues reported or closed** in the last 24 hours. The project's issue queue remains stable with no active open issues requiring immediate attention. However, progress was made in the codebase, highlighted by the merging of a significant Pull Request. The overall activity level is low but stable, with maintenance work continuing alongside feature development.

### 2. Releases
No new releases were published today. The latest release history is currently unavailable, indicating the project may be in a development phase focusing on internal refinements rather than major version bumps.

### 3. Project Progress
The most significant activity today was the merging of **PR #3243**. This Pull Request represents a comprehensive update across multiple areas of the project, including the renderer, build system, documentation, main application, coworker features, and artifacts handling. The merge aligns the DSH (Direct Share Handler) native attachments and refines the coworker chat User Interface. Specifically, it removes redundant frontend canvas re-compression and `.cowork-temp` duplication by aligning attachment intake, staging, and upload with the DSH native `fileUploads` (`POST /api/session/uploadFileBinary`) and `receiptId` protocol.

**[GitHub PR #3243](https://github.com/netease-youdao/LobsterAI/pull/3243)**

### 4. Community Hot Topics
The community hot topic for today is the just-merged **PR #3243**. With no open issues to analyze, this PR serves as the primary indicator of community interest. The changes focus on technical alignment and UI polish for the "cowork" feature set. The underlying need reflected here is the optimization of file handling workflows and ensuring a smooth, non-redundant user experience when sharing attachments within the coworker interface.

### 5. Bugs & Stability
There are currently **no bugs, crashes, or regressions reported** in the last 24 hours. The merged PR #3243 includes a "macOS sandbox paste fix," which suggests that platform-specific stability issues (particularly regarding the macOS sandbox environment) are being actively addressed. No critical stability blockers were identified in the current timeframe.

### 6. Feature Requests & Roadmap Signals
No new feature requests or user-reported feature ideas surfaced today. However, the changes in PR #3243 signal a roadmap focus on **DSH (Direct Share Handler) integration** and **coworker/UX refinement**. The alignment of native file upload protocols indicates a roadmap priority on improving how the assistant handles external file inputs and collaborative sharing features.

### 7. User Feedback Summary
With zero issues filed, there is no direct user feedback available for today. However, the focus on "aligning DSH native attachments" and refining the "cowork chat UI" suggests that users relying on the collaborative/cowork features may have been experiencing friction related to file attachment handling or interface consistency. The "macOS sandbox paste fix" also implies feedback regarding paste functionality on Apple's desktop platform.

### 8. Backlog Watch
There are no long-unanswered issues or PRs requiring immediate maintainer attention at this moment, as the issue queue is currently empty. Maintainers have a clean slate to address any accumulated technical debt or future feature planning.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest
**Generated on:** 2026-11-29
**Source:** agentscope-ai/QwenPaw (GitHub)

---

## 1. Today's Overview
CoPaw (QwenPaw) shows moderate daily activity with **8 issues and 7 PRs updated in the last 24 hours**. The issue count includes 7 open/active bugs and 1 recently closed defect, while PRs consist of 6 open contributions and 1 merged closure. No new releases were published today. The project appears to be in active development with a steady influx of Windows-specific bugs and governance rule refinements, suggesting a focus on stabilizing the desktop experience ahead of potential 2.4.0 or post-2.3.0 releases.

## 2. Releases
**No new releases** were published in the last 24 hours. The most recent version referenced in issue comments is `2.3.0-beta.2`, with a nightly/build `2.3.1b1` (Tauri/WebView2) noted in issue #8967. No release notes or changelogs were triggered today.

## 3. Project Progress
**1 PR merged/closed today:**
- **#8854** [CLOSED]: "fix(console): make conversation history keyboard focusable" — A bugfix improving accessibility for conversation navigation via keyboard shortcuts. Merged on 2026-11-28 after 7 days open.

**6 open PRs** represent active development:
- **#8974**: Fix provider model discovery to recognize `max_input_tokens` for OpenAI-compatible endpoints.
- **#8647**: Add managed MLX engine and runtime auto-update (part of a trilogy with #8648/8649 for local model GPU/MLX support).
- **#8966**: Isolate Code Mode execution toolkit context across spawned turns.
- **#8965**: Resolve default workspace lookup for cron actions.
- **#8966** & **#8965**: First-time contributor sizes (M/S), indicating onboarding activity.

No major feature merges were completed today, but several infrastructure and governance fixes were landed.

## 4. Community Hot Topics
The most discussed issues today (all created and updated on 2026-11-29) form a cluster around **governance and tool policy**:

| Issue | Title | Comments | 👍 | Link |
|-------|-------|----------|-----|------|
| #8973 | [Bug] Governance rules match text as written, not the command reached | 1 | 0 | [View](https://github.com/agentscope-ai/QwenPaw/issues/8973) |
| #8972 | [Bug] Some tool calls skip governance checks (run_tool_batch, MCP, spawn_subagent) | 1 | 0 | [View](https://github.com/agentscope-ai/QwenPaw/issues/8972) |
| #8971 | [Bug] Failed to fetch/models load in UI | 1 | 0 | [View](https://github.com/agentscope-ai/QwenPaw/issues/8971) |
| #8970 | [Bug] Windows shell integration tests use POSIX commands | 1 | 0 | [View](https://github.com/agentscope-ai/QwenPaw/issues/8970) |

**Analysis:** Three of the four hot issues (#8973, #8972, #8971) were created today, indicating a sudden spike in user-reported governance and model-loading failures. #8972 is particularly critical as it reveals that tool policy (File Guard, Tool Guard, sandbox) is bypassed for `run_tool_batch`, MCP tools, and `spawn_subagent` under STRICT mode. #8973 reports that rules are matched against raw model output strings rather than canonicalized commands/paths, allowing spellings to bypass checks. #8971 describes a complete inability to load or select models in the desktop UI (v2.3.0-post1), suggesting a backend or registry corruption issue.

## 5. Bugs & Stability
**7 open bugs** were updated today, ranked by severity:

| Issue | Title | Severity | Status |
|-------|-------|----------|--------|
| #8972 | Tool calls skip governance checks (run_tool_batch, MCP, spawn_subagent) | **Critical** | Open; no fix PR yet |
| #8973 | Governance rules match text, not canonicalized commands | **High** | Open; 1 comment |
| #8971 | Failed to fetch/load models in UI | **High** | Open; 1 comment |
| #8970 | Windows shell tests use POSIX commands (failing on PowerShell) | **Medium** | Open; 1 comment |
| #8969 | Saving channel config fails to hot-reload Scroll workspace | **Medium** | Open; 1 comment |
| #8968 | Windows ACP stdin-close integration test hangs | **Medium** | Open; 1 comment |
| #8967 | Chinese date format, image truncation, table clipping (Windows) | **Low/Medium** | Open; 1 comment |

**Notable:** #8627 (closed 2026-11-28) was a bug regarding checkpoint service failures on Windows long-path prefixes and WeChat channel environment ambiguity — this was resolved recently but highlights the project's ongoing Windows compatibility challenges.

**Fix PRs exist for:** #8854 (console focusability, merged). No open PRs directly address #8972 or #8973 governance bypass issues yet.

## 6. Feature Requests & Roadmap Signals
No explicit feature-request issues were created today. However, the following PRs signal near-term roadmap direction:
- **#8647/8648/8649**: Managed MLX, llama.cpp GPU, and runtime auto-update for local models — likely targeting a 2.4.0 or post-2.3.0 local-model push.
- **#8974**: OpenAI-compatible `max_input_tokens` discovery — a polish/bugfix for provider compatibility.
- **#8965**: Cron workspace resolution — infrastructure for scheduled agent actions.

**Predicted next version:** Given the volume of governance/Windows bugs and local-model features, a `2.3.1` or `2.4.0-beta` release seems plausible within the next 2-4 weeks if these PRs merge.

## 7. User Feedback Summary
**Pain points** from today's issues:
- **Governance rule evasion**: Users report that File Guard/Tool Guard rules fail when model output uses alternative spellings (e.g., `Bash(touch *)` vs. `Bash(touch /tmp)`). This erodes trust in the safety layer.
- **Tool bypasses**: Critical tools like `run_tool_batch` and MCP calls skip governance entirely, creating security gaps.
- **Model loading failure**: Desktop users on v2.3.0-post1 cannot load any model, rendering the application unusable for new sessions.
- **Windows-specific UI bugs**: Chinese date formatting in anchors, image path truncation to `C:\`, and markdown table clipping indicate i18n and WebView2 rendering issues.

**Satisfaction:** The merge of #8854 (keyboard-nav focusable conversation history) represents a small but meaningful UX win. The sheer volume of Windows bugs (#8967, #8970, #8968) suggests the Tauri/WebView2 desktop path is the current stability bottleneck.

## 8. Backlog Watch
| Issue/PR | Age | Priority | Action Needed |
|----------|-----|----------|---------------|
| **#8972** (governance bypass) | 0 days (created today) | **Critical** | Maintainer review: confirm scope, assign owner, determine if rule-reform or permissions fix is needed. |
| **#8973** (rule matching) | 0 days (created today) | **High** | Maintainer review: verify if canonicalization layer exists; may require regex/URI normalization changes. |
| **#8971** (model fetch failure) | 0 days (created today) | **High** | Maintainer review: check backend model registry health; may need data migration or UI state reset guidance. |
| **#8647** (managed MLX auto-update) | 20 days (created 2026-11-09) | **Medium** | Maintainer review: PR is open but stagnant; may block local-model roadmap if not merged soon. |
| **#8854** (console focus) | 7 days (merged 2026-11-28) | Low | Verify release inclusion; backlog cleanup. |

**Key backlog concern:** Three critical governance/security issues were created today with no maintainer triage visible in the 24h window. #8647 has been open for 20 days without merge/close activity, which could slow local-model feature delivery.

---
*Data source: GitHub REST API snapshot for agentscope-ai/QwenPaw on 2026-11-29. All links point to https://github.com/agentscope-ai/QwenPaw.*

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest
**Date:** 2026-11-29

## 1. Today's Overview
ZeroClaw exhibits high velocity with 58 total updates today (9 issues + 50 PRs), indicating active development momentum. The project maintains a healthy mix of security hardening, infrastructure cleanup, and feature implementation. Despite the high PR merge count (5 closed today), the issue backlog remains substantial at 9 open items, with 2 high-risk security bugs and 1 stability regression reported in the last 24 hours. The absence of new releases suggests the project is in active pre-release development or a stable release cycle is pending the resolution of critical security and stability issues.

## 2. Releases
No new releases were published today. The latest activity consists of targeted bug fixes and security patches merged directly to `master`. Users on older versions should evaluate the merged PRs #12792 through #12795 for immediate security and stability benefits, as these address runtime hardening, credential handling, and channel attachment security.

## 3. Project Progress
Fifty PRs were processed today, with 5 merged/closed. The merged contributions focused on critical infrastructure and security hardening:
- **#12794** eliminates live process environment variable UB and enforces secure secret/config file permissions (0600).
- **#12792** hardens admin endpoints, Gmail webhook fail-closed behavior, rate-limiting, and WebAuthn isolation.
- **#12795** enforces Slack block_actions allowlists and enables capability-scoped attachment reading for Telegram/QQ.
- **#12793** hardens delegate/cron tool policies, binds browse to cap-std handles, and enforces timeout boundaries.
- **#12789** adds provenance checks before deserializing `.cwasm` plugins in non-Cranelift builds.

These merges represent a concentrated push on the "security-by-default" roadmap trajectory.

## 4. Community Hot Topics
The most discussed items center on emergency stop enforcement and runtime security:
- **#9390** (5 comments): A critical bug report detailing that `emergency stop` is a CLI-only state file unread by any runtime path. This foundational issue underpins the project's safety guarantees and requires runtime integration.
- **#9802** (4 comments): An RFC proposing complete emergency-stop enforcement for in-flight tool work and network operations, building on the partial fix in PR #9440.
- **#12158** (2 comments): Security review findings identifying 10 unpatched vulnerabilities, with a fork maintaining fixes upstream.
- **#12794** (merged): The most active merged PR today, directly addressing the runtime environment variable mutation risks flagged in the security review.

## 5. Bugs & Stability
Three stability bugs were updated today, ranked by severity:
1. **#12570** [S1] Daemon hangs at startup when the log directory holds millions of leaked `runtime-trace.tmp.*` files from failed rolling trims. Root cause: `trim_to_last_entries` leaks temp files on error under `StoragePolicy::Rolling`. No fix PR identified yet.
2. **#12799** [S2] `forbidden_paths` and `workspace_only` do not apply to MCP tool arguments. Path settings apply to built-in file tools and shell but bypass MCP tool path arguments.
3. **#12067** [S3] `untrusted_guard_sensitivity` moves the prompt guard and leak detector in opposite directions. Config doc states "0.0-1.0, higher = more strict," but code logic may invert this behavior.

## 6. Feature Requests & Roadmap Signals
Several user-requested features show momentum toward the next release:
- **#12709**: Add native embedded Turso as an opt-in memory backend (proposed 2026-11-25). This would provide an alternative to SQLite for ZeroClaw's curated memories storage.
- **#12717/12716**: OIDC refresh grant holding, sealing, and storage in the certificate ledger (slices 2-3, merged 2026-11-26). Indicates active identity-access roadmap progression.
- **#11322**: Forward plugin webhooks to the core over RPC (open since 2026-10-01, updated today). A long-gestating feature moving plugin communication to the RPC layer.

## 7. User Feedback Summary
User feedback today reveals three recurring pain points:
- **Emergency stop reliability**: Multiple issues (#9390, #9802) question whether the emergency stop mechanism actually reaches running tool processes and network boundaries, or if it is merely a CLI flag.
- **Path sandboxing gaps**: #12799 highlights that `forbidden_paths`/`workspace_only` configurations do not extend to MCP tool arguments, creating a sandbox bypass vector.
- **Log rotation stability**: #12570 reports daemon startup crashes when log directories accumulate leaked temporary files from failed rolling trim operations, blocking workflows entirely.

## 8. Backlog Watch
- **#9390**: Open since 2026-07-26, no-stale status, high risk. The emergency stop bug requires maintainer triage to determine if a runtime code path exists to interrupt in-flight operations.
- **#9802**: Open since 2026-08-07, blocked status, high risk. The RFC for complete emergency-stop enforcement is waiting on maintainer decision/implementation.
- **#12158**: Open since 2026-10-31, 2 comments. The 10 unpatched vulnerabilities identified in a professional security scan require prioritization against the feature roadmap.
- **#11322**: Open since 2026-10-01, updated today. The plugin webhook forwarding feature depends on multiple upstream PRs (#11319, #11339) and may be blocked by merge conflicts or scope changes.

---
*Data sourced from GitHub API for zeroclaw-labs/zeroclaw on 2026-11-29. Analysis performed by AI agent analyst.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*