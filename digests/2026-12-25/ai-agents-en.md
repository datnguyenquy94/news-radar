# OpenClaw Ecosystem Digest 2026-12-25

> Issues: 206 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-25 05:35 UTC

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
**Date:** 2026-12-25

## 1. Today's Overview
OpenClaw maintained a high velocity of development on Christmas Day, with **500 PRs** updated in the last 24 hours (327 open, 173 merged/closed) and **206 active issues**. The project merged two new releases (`2026.12.21-beta.3` and `2026.12.20`) and addressed critical bugs including Gateway startup hangs and Claude Code reasoning signature pollution. Activity is exceptionally high, with maintainers actively merging fixes across core subsystems (memory, gateway, plugins) while managing a substantial backlog of user-reported issues.

**GitHub:** [openclaw/openclaw](https://github.com/openclaw/openclaw)

## 2. Releases
Two new versions were published today:

- **`openclaw 2026.12.21-beta.3`** – Beta release featuring "Shell approvals" tied to running programs/scripts, read-only request persistence across Gateway restarts, and fixes for arithmetic loops and standalone assignments.
- **`openclaw 2026.12.20`** – Stable release (171 commits, 156 PRs, 67 contributors) containing the same changelog as `2026.12.21-beta.3` in documented format.

**Migration Notes:** Users on older versions should note the 2026.12.20 release addresses the "Claude Code reasoning signatures" bug (see Bugs & Stability section) and introduces read-only request persistence. No breaking changes are documented in the release notes, but the `2026.12.17` stable branch had config key compatibility issues (see Community Hot Topics).

## 3. Project Progress
**Merged/Closed PRs Today:** 173 PRs were merged or closed, reflecting intensive maintenance activity. Key merges include:
- **PR #232463** ("fix: let the Gateway stop or restart while a memory search builds its index") – Critical fix for Gateway restart stability during memory indexing.
- **PR #232123** ("fix(gateway): stop sending Claude reasoning signatures and blank steps in history") – Resolves the crash-loop and UI pollution issue from Issue #160959.
- **PR #229643** ("fix: separate runtime wait from cleanup in notification recap traces") – Improves notification trace accuracy.
- **PR #232405** ("fix(cron): honor the scheduling conversation's read-only setting for named turns") – Addresses read-only permission enforcement.

**Features Advanced:** Memory subsystem fixes enabling Gateway restarts, Claude Code history cleanup, and cron scheduling improvements. The project continues its focus on stability ("platinum hermit" and "gold shrimp" rated PRs dominate merges).

## 4. Community Hot Topics
Most discussed Issues and PRs (by comment count/reactions):

- **Issue #160959** [95 comments] – Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression). *Link:* [#160959](https://github.com/openclaw/openclaw/issues/160959). **Underlying need:** Plugin capture performance and event loop blocking.
- **Issue #232457** [5 comments, created today] – PRs protected by Barnacle from 20 PR limit still use up its places. *Link:* [#232457](https://github.com/openclaw/openclaw/issues/232457). **Underlying need:** Barnacle PR limit logic disagreement.
- **PR #232482** [undefined comments, created today] – `fix(config): skip bracket-tagged log prefixes and non-object arrays in findJsonRootSuffix`. *Link:* [#232482](https://github.com/openclaw/openclaw/pull/232482). **Underlying need:** Config parsing robustness.
- **PR #222786** [undefined comments] – "feat: keep chatting while a request runs in the background" (merge-risk: 🚨 availability). *Link:* [#222786](https://github.com/openclaw/openclaw/pull/222786). **Underlying need:** Background task multiplexing.

## 5. Bugs & Stability
Critical bugs reported and tracked today:

| Priority | Issue/PR | Summary | Status |
|----------|----------|---------|--------|
| **P0 / Crash** | **#160959** [95] | Gateway blocks for minutes capturing large external plugins (2026.9.6 regression) | Open; no fix PR merged today |
| **P1 / Crash** | **#222026** [3] | OpenClaw does not start from an SSH session on Windows 11 | Open |
| **P1 / Crash** | **#232536** [0] | `fix(sqlite): keep the process running when a removed database closes` | Open (created today) |
| **P2 / Stability** | **#196210** [9] | `openclaw doctor --fix --non-interactive` finishes then never exits | Open |
| **P2 / Stability** | **#185452** [6] | `session-sqlite` worker `open` blocks 5+ seconds on 2026.10.10-beta.3 | Open |
| **Fixed Today** | **#232123** | Claude reasoning signatures and blank steps in history | Merged (PR #232123) |
| **Fixed Today** | **#232463** | Gateway restart while memory search builds index | Merged (PR #232463) |

**Note:** Fix PRs #232123 and #232463 were merged today, addressing gateway stability and Claude Code history pollution. Issue #160959 remains the most commented bug without a merged fix.

## 6. Feature Requests & Roadmap Signals
User-requested features with momentum:

- **Semantic search for Knowledge** (Issue #206611) – "Opt-in vector search to `knowledge_grep`, off by default." Gold shrimp rating; reuses memory embedding settings.
- **All-PostgreSQL store migration** (Issue #196156) – "Keep store identity and Gateway state ownership in PostgreSQL on all-PostgreSQL installs." Silver shellfish rating.
- **Configurable worker idle retirement** (Issue #196883) – "Make worker idle retirement configurable or add a keep-warm" for voice/low-latency callers.
- **Managed llama.cpp GPU support** (Issue #209679) – "About 24x slower" on CPU-only servers despite NVIDIA GPU presence.

**Predicted Next Version:** The `2026.12.21-beta.3` beta likely incorporates semantic search opt-in and continued memory-index Gateway restart fixes. The all-PostgreSQL migration (Issue #196156) may target a Q1 2027 stable release.

## 7. User Feedback Summary
**Pain Points:**
- **Gateway performance:** Large plugin dependency trees block the event loop for minutes (#160959).
- **Config compatibility:** `2026.12.17` stable rejects certain config key writings (e.g., `dmAllowRoles`); users report false permission errors.
- **Memory indexing:** Gateway restarts required during agent memory index builds (#232463 just fixed).
- **Windows SSH startup:** OpenClaw fails to launch from SSH sessions on Windows 11 (#222026).
- **Claude Code history:** Reasoning signatures and blank steps pollute chat history (#232123 fixed).

**Satisfaction:** High merge velocity (173 PRs today) indicates active maintenance. Users report the `doctor --fix` command improvement but note it "reports failure, then never exits" (#196210). The new releases are generally well-received for stability fixes.

## 8. Backlog Watch
Long-unanswered important items needing maintainer attention:

| Issue/PR | Age | Comments | Priority |
|----------|-----|----------|----------|
| **#160959** | ~88 days (since 2026-09-29) | 95 | P0 / Crash – Gateway blocks for minutes on large plugins |
| **#222026** | 11 days (since 2026-12-14) | 3 | P1 / Crash – SSH session startup failure on Windows 11 |
| **#232457** | 0 days (created today) | 5 | Barnacle PR limit logic |
| **#211030** | 23 days (since 2026-12-02) | 5 | Codex runtime: every new subagent pays for ~30k-token start again |
| **#196154** | 16 days (since 2026-11-09) | 4 | Update all-PostgreSQL install while Gateway serves |

**Most Critical:** Issue #160959 (95 comments, 88+ days old) represents the highest-impact unresolved bug, blocking Gateway usability for users with external plugins. Maintainer attention is needed to prioritize a fix given the comment volume and regression status.

---

## Cross-Ecosystem Comparison

# Cross-Project Ecosystem Analysis: Personal AI Agent & Assistant Open-Source Landscape (2026-12-25)

## 1. Ecosystem Overview
The personal AI agent and assistant open-source ecosystem in late December 2026 exhibits a bimodal distribution: a core of high-velocity, enterprise-grade platforms undergoing aggressive stability hardening and migration (OpenClaw, NanoClaw, ZeroClaw), and a periphery of specialized, feature-focused projects (NanoBot, Hermes Agent, CoPaw, LobsterAI) balancing UI polish and platform integration. The landscape is dominated by Python- and Rust-based frameworks emphasizing sandboxing, session integrity, and cross-platform compatibility. A clear industry trend is the shift from feature proliferation to "platinum hermit" stability, with maintainers prioritizing symlink rejection, cron hardening, and API compatibility over new capabilities.

## 2. Activity Comparison

| Project | Issues (Open/Updated) | PRs (Merged/Closed) | Release Status | Health Score |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 206 active / 500 updated | 173 merged/closed | 2 releases (2026.12.20 stable, 2026.12.21-beta.3 beta) | ⭐⭐⭐⭐⭐ (High velocity, critical bug fixes) |
| **NanoClaw** | 5 new / 8 hardening | 6 merged/closed | No releases (image hash updates) | ⭐⭐⭐⭐ (Security-focused, stable) |
| **ZeroClaw** | 0 new / 50 updated | 2 merged/closed | No releases (stabilization phase) | ⭐⭐⭐⭐ (Near-release polishing) |
| **CoPaw** | 15 issues / 50 PRs updated | 15 merged/closed | v2.3.1.post1 (bugfix patch) | ⭐⭐⭐⭐⭐ (High polish, active sprint) |
| **NanoBot** | 17 open / 37 updated | 18 merged/closed | 0.5.1 (development cycle) | ⭐⭐⭐⭐ (Healthy velocity, UI focus) |
| **Hermes Agent** | 22 open / 22 new | 12 merged/closed | v1.1.1 (stable patch), canary builds | ⭐⭐⭐ (Mature, cross-platform fixes) |
| **LobsterAI** | 1 issue / 50 PRs updated | 50 merged/closed | release/2026.12.23 branch | ⭐⭐⭐⭐⭐ (Sprint polish, mobile-first) |
| **PicoClaw** | 3 updated / 3 closures | 3 merged/closed | No releases (technical debt resolution) | ⭐⭐⭐ (Audit-driven stability) |
| **Moltis** | 0 issues / 0 new | 2 merged/closed | No releases (stable, low-activity) | ⭐⭐⭐ (Mature maintenance) |
| **NullClaw** | 0 issues / 0 new | 1 PR updated | No releases | ⭐⭐⭐⭐ (Minimal maintenance) |
| **IronClaw** | 0 / 0 | 0 / 0 | N/A | ⭐⭐ (Stagnant) |

*Health Score Key: ⭐⭐⭐⭐⭐ = High activity/stability; ⭐⭐⭐⭐ = Active maintenance; ⭐⭐⭐ = Maintenance mode; ⭐⭐ = Stagnant.*

## 3. OpenClaw's Position
OpenClaw dominates the ecosystem as the **high-volume reference project** with 500 PRs processed in a single day, positioning it as the de facto integration point and stability benchmark for the community. Its technical approach is distinctively "plumbing-first," focusing on memory subsystem stability, Gateway restart resilience, and Claude Code history management—areas where it has just merged critical fixes (PR #232123, #232463) that address long-standing crash loops and event loop blocking. Compared to peers, OpenClaw has the largest active issue base (206) and the most rigorous release cycle (beta/stable branches), but its community size is comparable to ZeroClaw and NanoClaw, all of which are currently in active stabilization phases rather than greenfield feature development. Its "Barnacle" PR limit logic disagreements and Windows SSH startup issues represent the most significant community friction points, whereas NanoClaw and ZeroClaw are seeing more unified focus on security hardening.

## 4. Shared Technical Focus Areas
Across the ecosystem, four technical domains command disproportionate attention:
*   **Sandboxing & Security Hardening** (NanoClaw, ZeroClaw, OpenClaw): Priority is given to rejecting symlinked DB files (#4754, #4753, #4752), anchoring provider contracts (#4749), and implementing bubblewrap as Linux last-resort (#13358). This reflects a industry-wide move toward production-ready isolation.
*   **Session & State Integrity** (OpenClaw, CoPaw, ZeroClaw): Issues like non-atomic SQLite clear_messages (#13554), read-only request persistence (#2026.12.20), and tool result pruning (#3586) are critical for multi-turn reliability.
*   **Cross-Platform Path & Compatibility** (Hermes Agent, CoPaw, LobsterAI): Windows path mangling (#168963, #9100), macOS installer guidance (#7588), and OS version detection logic (#9160, #9482) are recurring pain points as agents deploy beyond Linux dev boxes.
*   **Provider & API Compatibility** (NullClaw, ZeroClaw, PicoClaw): Updates to retired models (gemini-2.0-flash → 3.6-flash), Gemini schema stripping (#13624), and 429 retry logic (#13625) dominate maintenance for API-integrated projects.

## 5. Differentiation Analysis

| Dimension | OpenClaw | CoPaw | NanoClaw/ZeroClaw | Hermes Agent | LobsterAI |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Focus** | Core infrastructure, Gateway stability, memory subsystems | Console UI/UX, sandboxing, model switching | Security hardening, session integrity, API compatibility | Desktop agents, cross-platform plugins, mobile sign-in | Mobile/desktop client, cloud sync, usage transparency |
| **Target User** | Self-hosted AGI researchers, platform builders | AI tool users, console operators | Deployed agents, Linux/Unix admins | Power users, cross-platform enthusiasts | Mobile-first AI assistant users |
| **Release Cadence** | Frequent (beta/stable branches) | Feature sprints + post-release patches | Stabilization / near-release polishing | Monthly stable + canary cycles | Annual/bi-annual major releases |
| **Tech Stack** | Python-centric, heavy on Gateway/Plugin architecture | Python/TypeScript console focus | Python/Rust mix, heavy on sandboxing | Python/Docker, desktop focus | Python, mobile/web hybrid |
| **Maturity Signal** | High velocity, critical bug resolution | Rapid feature polish, high PR throughput | Security-first, low feature velocity | Maturing, security hardening phase | Mature client, feature-stable |

## 6. Community Momentum & Maturity
**Rapidly Iterating (High Velocity):** OpenClaw (500 PRs/day), CoPaw (50 PRs/day sprint), LobsterAI (50 PRs/day polish). These projects show no signs of slowing, driven by year-end sprint goals and release deadlines.
**Stabilizing (Security/Hardening Focus):** NanoClaw, ZeroClaw, Moltis. Activity is intentional and focused on closing technical debt and security gaps, with zero new issues filed in many cases, indicating a "code freeze" or review bottleneck mindset.
**Mature/Stagnant:** NullClaw, IronClaw. Minimal activity suggests these projects are either in long-term maintenance mode or have been superseded by the active forks above.

## 7. Trend Signals for AI Agent Developers
1.  **The "Security First" Imperative:** The sheer volume of symlink rejections, mailbox anchoring, and sandbox hardening PRs across NanoClaw, ZeroClaw, and OpenClaw signals that production deployment readiness is now the primary gatekeeper. New projects must prioritize isolation primitives from day one.
2.  **Cross-Platform Path Complexity is Unresolved:** Windows path mangling (`\?\` prefix), macOS installer nuances, and POSIX/MSYS spelling edge cases are the most common source of user-reported crashes. Investing in abstracted path libraries is a high-value differentiator.
3.  **API Compatibility as Maintenance:** The inevitability of API deprecation (Gemini model retirements, rate-limit schema changes) means that "boring" maintenance—updating default models, adding retry logic, stripping conditional keywords—is a never-ending but critical part of the roadmap.
4.  **UI/UX Polish as a Retention Driver:** Projects like CoPaw and LobsterAI are proving that post-release bugfix patches (CoPaw v2.3.1.post1, LobsterAI release/2026.12.23) significantly boost user satisfaction and reduce support overhead, making UI polish a strategic investment rather than a luxury.
5.  **Consolidation Over Expansion:** The dominance of maintenance and stability fixes over new feature PRs across the board suggests the ecosystem is maturing. The "next big thing" is likely a consolidation of proven patterns (e.g., the all-PostgreSQL store migration in OpenClaw, the goal contracts in ZeroClaw) rather than speculative new capabilities.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot Project Digest - 2026-12-25

## 1. Today's Overview
Nanobot shows active development with 37 updates across Issues and Pull Requests in the last 24 hours. The project merged 18 PRs and opened 19 new items, maintaining a healthy contribution velocity. Two critical stability fixes and one significant architectural PR were merged today, addressing long-standing compaction bugs and WebUI rendering issues. The issue queue remains healthy with 17 open items, though 6 are currently active and receiving attention.

## 2. Releases
No new releases were published today. The latest version remains 0.5.1, with development activity focused on the 0.6.0 development cycle through Pull Request merges.

## 3. Project Progress
Eighteen Pull Requests were merged/closed today, representing significant advances across multiple subsystems:
- **WebUI Polish**: PR #7580 fixed Markdown image rendering with `sandbox:` prefixed paths; #7585 corrected component gallery tab title casing; #7576 resolved full-width search hit outlines
- **Agent Stability**: #7594 preserved tool results when call IDs are reused; #7595 flagged incomplete subagent results; #7582 ensured Dream run history survives gateway restarts
- **Performance**: #7587 avoided quadratic token recounts during chat compaction, directly addressing the core issue from closed Issue #7578
- **Desktop**: #7588 added macOS installer paw trail guidance

## 4. Community Hot Topics
The most discussed Issue is #7567 ([enhancement] Smoothly follow streaming replies after clicking down arrow) with 7 comments, reflecting user demand for better streaming UX. Issue #7578 ([compaction] Quadratic candidate scan pins one core for hours) generated 6 comments before being resolved by PR #7587. Hot PR #7596 implements the streaming follow feature from #7567, while #7593 fixes recording state persistence when going offline.

## 5. Bugs & Stability
Today's critical bugs include:
- **#7591**: Cron runs overwrite chat `reasoning_effort` settings to creator's model_options (1 comment, just reported)
- **#7579**: Local triggers report model failure when successful check should stay silent (1 comment)
- **#7597**: Pausing local trigger with queued message shows "Needs attention" incorrectly (0 comments, just reported)

Good news: Several blocking bugs received fixes today. #7584 stopped PowerShell Format-Table cmdlets from being blocked in exec; #7580 resolved `sandbox:` prefixed Markdown image rendering; #7594 preserved tool results across call ID reuse.

## 6. Feature Requests & Roadmap Signals
Active feature developments include:
- **#7581**: Highlight matching text when jumping to search results (follow-up to #7576)
- **#7554**: Support Ateve as keyed option in web_search provider picker
- **#7508**: Delegate work to named agents across conversations
- **#7588**: macOS installer paw trail (merged)

The roadmap signals continued focus on WebUI usability, agent delegation capabilities, and cross-platform desktop integration.

## 7. User Feedback Summary
Users report pain points with:
- Streaming reply navigation (#7567/7596)
- Markdown image rendering with `sandbox:` prefixes (#7575/7580)
- Compaction performance on large chats (#7578 - resolved)
- Cron job state persistence across restarts (#7100/7582 - resolved)
- Offline recording state management (#7593 - resolved)

Satisfaction appears high for recently fixed issues, particularly around WebUI polll and agent state persistence.

## 8. Backlog Watch
Items needing maintainer attention:
- **#7572**: Duplicate spinner beside subagent panel title (2 comments, open since Dec 24)
- **#7581**: Highlight matching text when jumping to search results (0 comments, open since Dec 24)
- **#7554**: Support Ateve as keyed option in web_search provider picker (0 comments, open since Dec 23)
- **#7508**: Delegate work to named agents across conversations (0 comments, open since Dec 22)

The oldest active issue is #7567 (created Dec 24), while the most legacy open item is #7508 from Dec 22 with no recent activity.

---
*Data source: GitHub HKUDS/nanobot, snapshot 2026-12-25*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent Project Digest
**Date:** 2026-12-25

## 1. Today's Overview
The Hermes Agent project wrapped up 2026 with a high-velocity release cycle. Over the past 24 hours, the team merged 12 closed PRs and opened 22 new issues, while 3 new releases (including two v1.1.1 variants) were published on December 24. Activity remains intense ahead of the holidays, with 50 total PRs processed in the last day. The project demonstrates robust engineering velocity, though the sheer volume of open issues (22 active) suggests ongoing refinements rather than foundational work.

## 2. Releases
Three releases were published on December 24, 2026:
- **v1.1.1** (Stable): A patch release fixing sign-in for Hermes Mobile apps against a v1.1.0 gateway and rolling up 45 merged PRs across desktop (macOS, Windows, Linux) and Microsoft Store channels.
- **canary.20261224T205128Z-v1.1.1** (Canary): The corresponding canary build with identical codebase but canary-channel distribution.
- **canary.20261224T064601Z-v1.1.0** (Canary): A v1.1.0 canary build released the same day.

*No breaking changes documented; v1.1.1 is a focused patch on mobile sign-in and consolidated PRs from v1.1.0.*

## 3. Project Progress
**Merged/Closed PRs (12 items):** Today's merges focused on security hardening, desktop fixes, and backend robustness. Key merged PRs include:
- #176199: Fix computer-use to keep cua-driver in sandbox when approvals are bypassed (Linux/Docker).
- #176186: Security fix limiting Office document unpacking to 256 MiB to prevent path traversal.
- #176189: Refactoring gateway JSON sizing to defer archive totals and prevent overflow.
- #176200: CLI fix correcting PATH, uninstall, and Markdown message handling on Windows.
- #176114: Executable code tool calls now properly route to the agent's backend.
- #175796: Desktop chat now preserves project context on the first message.

**Features Advanced:** Profile management improvements, desktop plugin copy logic, and trajectory compression refinements.

## 4. Community Hot Topics
The most active discussions today center on stability and configuration:

- **#175996** (Open, 6 comments): Desktop blank band issue when expanding subagents — a UI regression affecting the chat composer layout.
- **#176191** (Open, 1 comment, created today): "Agent finished hundreds of tasks while the one goal the user asked for stayed unmet" — a meta-feature request about task prioritization.
- **#176198** (Open): Feishu/Lark WebSocket reconnect bounds to prevent gateway wedging.
- **#176200** (Open): CLI PATH and Markdown message corrections for Windows users.
- **#176179** (Open): Webapp desktop plugin copying from agent backends.

*Underlying need:* Users are reporting UI glitches, task management frustrations, and cross-platform compatibility issues as the feature set expands.

## 5. Bugs & Stability
**Critical bugs reported today:**
- **#167452** (Open, 2 comments): `computer_use` fails with "$DISPLAY variable not set" on Linux Docker backends when approvals are bypassed — blocks screen capture entirely.
- **#168963** (Open, 1 comment): Vision analyze fails on sandbox-mounted paths from Windows hosts due to path separator mangling.
- **#175996** (Open): Subagent expansion leaves blank band in composer (UI regression).
- **#161392** (Open): Gemini vision_analyze 400s errors when using native lane with image_url content parts.

**Fix PRs exist:** #176199 and #176186 address the top Linux/Docker and Windows vision bugs respectively. The subagent UI issue (#175996) and Gemini 400s (#161392) remain without dedicated PRs in today's merge set.

## 6. Feature Requests & Roadmap Signals
**Feature requests gaining traction:**
- **#176191** explicitly asks why the agent completes hundreds of low-priority tasks while the user's primary goal remains unmet — suggesting a need for better goal-directed task weighting.
- **#145169** (Open, 6 comments): Subagent detail view blank band — likely a UI/UX refinement request.
- **#170142** (Open): GPT-Live voice picker suggesting unsupported voices for ChatGPT subscriptions — a provider-integration polish issue.

**Roadmap signals:** The volume of v1.1.1 PRs (45 since v1.1.0) indicates the project is in a stabilization phase, polishing cross-platform desktop behavior, security boundaries, and provider integrations rather than introducing major new capabilities.

## 7. User Feedback Summary
**Pain points:**
- **Windows PATH and junction issues** (#44902, #135270, #176200): Persistent installer path resolution bugs on Windows Git Bash/MSYS environments.
- **Session restoration failures** (#145044): Profile-switched tabs showing "New session" labels until manually clicked.
- **TTS interruptibility** (#141237): Piper TTS replies cannot be interrupted via Alt+T or Ctrl+C.
- **Vision on Windows/Docker** (#168963, #167452): Container path mangling and display variable errors block multimodal agents.

**Satisfaction drivers:** The v1.1.1 patch and consolidated PRs suggest users appreciate the rapid iteration and security hardening. The canary releases indicate an active testing pipeline.

## 8. Backlog Watch
**Long-unanswered important issues:**
- **#135270** (Open since Oct 8, 3 comments): HERMES_HOME with POSIX/MSYS spelling silently resolves to EMPTY config, model block vanishes, provider falls back to Bedrock. *No fix PR visible in recent activity.*
- **#168209** (Open since Dec 11, 1 comment): TOCTOU race in `_ensure_hosted_service` leaking orphaned threads and state.db FDs after unserve/delete.
- **#154513** (Open since Nov 12, 1 comment): History projection re-parses every shell command character-by-character (~4s per open on long sessions), causing GIL contention.

**PRs needing maintainer triage:**
- **#176179**, **#176201**, **#176199**, **#176186**, **#176189**: All created today (Dec 25) with no comments or 👍 — likely awaiting review/maintainer assignment during the holiday period.

*Project health:* High velocity with 50 PRs in 24h, but the backlog of configuration and platform-specific bugs (especially Windows path resolution and POSIX spelling edge cases) requires sustained attention. The rapid v1.1.1 patch suggests the team is responsive, yet the 22 open issues indicate a feature-rich but unstable baseline needing polish before the next major milestone.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw Project Digest**
**Date:** 2026-12-25
**Repository:** [sipeed/picoclaw](https://github.com/sipeed/picoclaw)

### 1. Today's Overview
PicoClaw wrapped up a relatively quiet Christmas Day, recording 3 issue updates and 3 PR closures but no new releases. The project remains in an active maintenance phase, with the core team addressing stability leaks in the media store and permission logic. While the "Code Review Findings" issue (#3507) from yesterday highlighted 4 Major issues awaiting fixes, today's activity focuses on regression bugs and infrastructure cleanup rather than major new features. The overall health appears stable, though the volume of audit findings suggests a period of technical debt resolution is underway.

### 2. Releases
No new releases were published today. The latest commit cycle appears to be focused on patching existing branches rather than tagging a new version. Users should expect incremental stability improvements in the next release rather than headline features.

### 3. Project Progress
Three PRs were merged or closed today, representing incremental progress across different subsystems:
*   **PR #3488**: A bug fix for the `whatsapp_native` integration, resolving a "405 Client Outdated" error. This addresses a compatibility issue with the WhatsApp API.
*   **PR #1544**: A meta-PR merging fixes from five other open PRs (#1514, #1513, #1512, #1510, #1509). This consolidates a batch of changes, likely related to the audit findings noted in issue #3507.
*   **PR #423**: Marked as "WIP" (Work in Progress) since February, this PR adds a base multi-agent collaboration framework with a shared context pool. While not fully merged today, its continued activity (updated today) indicates ongoing work on the multi-agent architecture.

### 4. Community Hot Topics
The most discussed item is issue #3499, which has seen activity today (Updated: 2026-12-25).
*   **#3499 [OPEN]**: Users report that the media store is replaced on every reload, orphaning references from in-flight jobs and leaving files behind. This is a critical stability bug affecting the gateway's file management.
*   **#3493 [OPEN]**: A close-second in activity, this issue deals with `tools-cron` where model-controlled `command_confirm: true` overrides `allow_command=false`, allowing jobs to bypass approval hooks. This speaks to a fundamental permission and safety concern in the tool execution layer.
*   **#423 [PR]**: The multi-agent collaboration framework remains the most significant long-term feature request, though progress is slow.

### 5. Bugs & Stability
Two critical bugs are currently open and marked as stale, requiring maintainer attention:
*   **#3499 (Medium-High Severity)**: The media store replacement issue is the most urgent technical bug. It causes orphaned references and leftover files, degrading system reliability over time. No fix PR is currently open for this specific issue.
*   **#3493 (Medium Severity)**: The `tools-cron` bypass vulnerability allows model-generated commands to ignore `allow_command=false`. This is a security/permission regression. A fix PR does not appear to exist yet.

### 6. Feature Requests & Roadmap Signals
Signals suggest the roadmap is currently shifting from "new features" to "stability and architecture."
*   The ongoing work on **PR #423** (multi-agent collaboration) is the primary roadmap signal for the future. It indicates a move towards more autonomous and cooperative AI agents.
*   The batch of fixes merged in **#1544** and the audit findings in **#3507** suggest that the immediate roadmap priority is cleaning up technical debt and improving code quality before introducing expansive new capabilities.

### 7. User Feedback Summary
User feedback today centers on two pain points:
*   **Data Persistence & Reliability**: Issue #3499 highlights a frustration with the media store not persisting across reloads, leading to orphaned files and broken references. This undermines trust in the system's ability to manage assets reliably.
*   **Security & Permissions**: Issue #3493 reveals a gap between intended security controls (`allow_command=false`) and actual execution flow, where model outputs can override these safeguards. Users expect strict adherence to permission settings.

### 8. Backlog Watch
*   **#3507 (Code Review Findings)**: Despite being closed today, this is the most significant backlog item. It documents 4 Major and ~50 Minor issues identified in a recent audit. The "Major" items likely relate to the bugs in #3499 and #3493. Maintainers need to ensure these are actively addressed to prevent a backlog of technical debt.
*   **#423 (Multi-agent framework)**: This PR, open since February, is the most important long-term item in the backlog. Its stalled progress (despite today's update) suggests a need for maintainer resources to finalize the shared context and handoff mechanics.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw Project Digest
**Date:** 2026-12-25

## 1. Today's Overview
NanoClaw remains in active development with significant security hardening activity. The project processed 5 new issues and 16 pull requests in the last 24 hours, indicating a focused effort on sandboxing and session integrity. No new releases were published today; development activity is concentrated on merged fixes and open hardening PRs. The issue pipeline shows a healthy throughput, with all 5 new items created and updated on 2026-12-24, suggesting a recent code freeze or security review cycle.

## 2. Releases
No new releases were tagged today. The most recent activity involves PRs updating agent image hashes (e.g., PR #4758, #4755) to point to hardened v2026.11.0 variants, but these are image metadata updates rather than user-facing version releases.

## 3. Project Progress
Six pull requests were merged or closed today, representing major security and reliability advances:
- **#4756**: Fixes legacy cron schedules to auto-pause on cron-parser 5.10.7, preventing silent task continuations.
- **#4754**: Anchors session SQLite mailbox operations and rejects symlinked/hardlinked DB files and sidecars, directly addressing mailbox integrity.
- **#4753**: Anchors provider-contract volumes and skill backings with `O_NOFOLLOW`, rejecting symlinked mount sources.
- **#4752**: Moves composed project documents (e.g., `CLAUDE.md`) to a host-only directory, rejecting symlinked group-state mounts.
- **#4751**: Hardens approval-card lookup and restricts container access to pending approvals, preventing ID collisions.
- **#4744**: Fixes task thread inheritance when created after a host note, improving chat thread integrity.

## 4. Community Hot Topics
The most discussed items are the 5 issues created yesterday by Zechariah-0703, all tagged [hardening] and [security]:
- **#4750**: Session SQLite mailbox symlink/sidecar rejection.
- **#4749**: Provider-contract state volume symlink rejection.
- **#4748**: Composed project documents in host-only directory.
- **#4747**: Approval-card question ID collision prevention.
- **#4746**: WhatsApp HD photo duplication bug (1 "like").

Underlying need: A comprehensive security hardening campaign to isolate session data, prevent path traversal via symlinks, and secure the container filesystem against provider contract abuses.

## 5. Bugs & Stability
**Critical bug:** Issue **#4746**—WhatsApp HD photos reach the agent twice (normal + HD version ~1s later). No fix PR is currently open for this specific issue, though PR #3113 (stage inbound media) and #2896 (media-failure note) are related history. Severity: Medium; affects media handling fidelity.

**Stability fixes merged today:** PR #4756 (cron), #4744 (task threads) and the hardening PRs (#4754, #4753, #4752, #4751) all improve runtime stability and security posture.

## 6. Feature Requests & Roadmap Signals
No new feature requests dominate today’s feed; the community is currently consumed by security hardening. However, the merged PRs signal upcoming capabilities:
- Per-session timezone resolver (PR #4740, merged 2026-12-23) is now live, enabling multi-timezone task scheduling.
- Agent Plugins 1.1.0 support (PR #4745, merged 2026-12-24) expands plugin compatibility.
- Rapid-MLX local model tools (PR #4352, open since Nov 14) may ship soon if guidelines are met.

## 7. User Feedback Summary
User sentiment in the last 24 hours is dominated by security concerns. The five new issues all reflect a proactive stance on sandboxing: users and maintainers are prioritizing symlink rejection, mailbox anchoring, and approval isolation over new features. The WhatsApp media duplication (#4746) represents a practical usability annoyance. Overall, the community appears satisfied with the project's direction toward hardened, production-ready infrastructure.

## 8. Backlog Watch
- **#4750, #4749, #4748, #4747, #4754, #4753, #4752, #4751**: All opened and updated on 2026-12-24, these hardening PRs are awaiting review/merge. They represent the current critical path; maintainers should prioritize these to close the security gaps around symlinks, mailboxes, and provider contracts.
- **#4746**: The WhatsApp HD photo bug has seen no activity since creation; a fix or triage is needed.
- **#4352**: The Rapid-MLX skill PR has been open for ~6 weeks; a maintainer review could accelerate its inclusion.

### Key Links
- Issues: [#4750](https://github.com/qwibitai/nanoclaw/issues/4750), [#4749](https://github.com/qwibitai/nanoclaw/issues/4749), [#4748](https://github.com/qwibitai/nanoclaw/issues/4748), [#4747](https://github.com/qwibitai/nanoclaw/issues/4747), [#4746](https://github.com/qwibitai/nanoclaw/issues/4746)
- PRs: [#4754](https://github.com/qwibitai/nanoclaw/pull/4754), [#4753](https://github.com/qwibitai/nanoclaw/pull/4753), [#4752](https://github.com/qwibitai/nanoclaw/pull/4752), [#4751](https://github.com/qwibitai/nanoclaw/pull/4751), [#4756](https://github.com/qwibitai/nanoclaw/pull/4756), [#4744](https://github.com/qwibitai/nanoclaw/pull/4744)

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

Here is the NullClaw project digest for 2026-12-25.

### 1. Today's Overview
NullClaw is currently in a state of minimal activity. The project has seen no new issue reports or closed tickets in the last 24 hours, indicating a stable but stagnant codebase. However, one pull request was updated today, specifically targeting a critical compatibility issue with the Gemini API. Overall, the project health appears steady, relying on the maintenance of existing functionality rather than aggressive feature development.

### 2. Releases
No new releases were published today. There are no tagged versions available for this reporting period.

### 3. Project Progress
The sole activity of the day was the update to **PR #1108**. This pull request addresses the retirement of the `gemini-2.0-flash` model, which was officially shut down by the Gemini API on June 1, 2026. The PR updates the default model configuration to `gemini-3.6-flash` across the Gemini CLI provider, onboarding defaults, and fallback lists. This is a necessary maintenance update to prevent runtime errors for users utilizing the Gemini integration.

### 4. Community Hot Topics
The most active item in the ecosystem today is **PR #1108** itself. As the only merged or open change, it represents the primary focus of community and maintainer attention. There are currently no open Issues with comments, meaning there are no hot discussion topics or user disputes currently brewing in the issue tracker.

### 5. Bugs & Stability
There are no bugs, crashes, or regressions reported in the last 24 hours. The project is stable from a reporting standpoint. The only stability-related item is the aforementioned **PR #1108**, which functions as a bug fix/upgrading effort to maintain API compatibility and prevent future crashes related to the deprecated `gemini-2.0-flash` model.

### 6. Feature Requests & Roadmap Signals
There are no feature requests or roadmap signals evident in the issue or pull request data today. With zero new issues filed, there are no user-proposed enhancements or roadmap clues to analyze. The project's roadmap appears to be currently undefined or dormant, focusing instead on compatibility maintenance.

### 7. User Feedback Summary
User feedback is currently non-existent in the public tracker. The absence of new issues suggests that the user base may be satisfied with the current state of the tool, or they are not reporting problems via GitHub. The one active thread is purely technical maintenance regarding API model versions, indicating that the "core" user experience is functioning well enough that users are not raising alarms.

### 8. Backlog Watch
There are no long-unanswered issues or PRs requiring immediate maintainer attention at this moment. The backlog is effectively empty. The only item warranting watch status is **PR #1108**, which is already open and active, awaiting final maintainer review and merge to close the loop on the Gemini model deprecation.

***

**GitHub Links:**
*   **PR #1108:** [fix(gemini): stop defaulting Gemini CLI to the retired gemini-2.0-flash](https://github.com/nullclaw/nullclaw/pull/1108)

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

**LobsterAI Project Digest**
**Date:** 2026-12-25
**Author:** AI Analyst

### 1. Today's Overview
The LobsterAI project shows high short-term activity with 50 Pull Requests merged or closed in the last 24 hours, indicating a focused development sprint ahead of the holiday period. However, only 1 Issue was updated, and it concerns a user account access problem, suggesting the team is prioritizing code stability and feature polish over community Q&A. The lack of new releases (0) combined with the high PR throughput signals that the team is polishing the `release/2026.12.23` branch and preparing for a stable release rather than launching a new version today. Overall, the project health is strong, with active contributions across mobile, desktop, and cloud synchronization layers.

*GitHub Activity Snapshot:* [GitHub Pulse](https://github.com/netease-youdao/LobsterAI/pulse)

### 2. Releases
No new releases were published today. The development activity is currently centered on the `release/2026.12.23` branch. The high volume of merged PRs (47) represents backports and refinements to the existing release candidate, fixing mobile UI glitches, cloud task handling, and desktop integrations. Users should expect the next stable release to incorporate the fixes merged in the last 24 hours, likely tagged as a patch release to the current series.

### 3. Project Progress
A significant push of 50 PRs was completed today, with the majority focusing on mobile client refinements and desktop stability. Key advancements include:
*   **Mobile UI/UX:** PRs #3583, #3575, #3576, and #3571 focused on refining the composer interface, attachment handling, image grid layouts, and table readability on iOS, Android, and HarmonyOS.
*   **Cloud Task Stability:** PRs #3586 and #3587 addressed "cowork" features, ensuring queued messages are steered correctly and tool results are pruned from history to prevent UI glitches during model switches.
*   **Desktop Enhancements:** PR #3588 added detailed token and usage information to the mobile "..." menu, while PR #3584 improved Office document save verification. PR #3581 focused on recovering corrupted workspace indices.

### 4. Community Hot Topics
The most discussed item is **Issue #3582** (Open), regarding a user requesting account reinstatement after a "Disabled" (40302) status. The user suspects the ban was triggered by using third-party clients, proxy forwarding, and automated sign-in plugins.
*   **Analysis:** This highlights a recurring tension in AI assistant ecosystems: the balance between strict account security/payment enforcement and user flexibility for local tool integration. The "请求解封" (request unblock) flow is a critical support channel, and the team will need to clarify official proxy/third-party policies to reduce such support tickets.

*Link:* [Issue #3582](https://github.com/netease-youdao/LobsterAI/issues/3582)

The most active PRs were the closures of #3588 (Token details on mobile) and #3587 (Steering queued messages), both merged today with zero comments, indicating rapid review and integration.

### 5. Bugs & Stability
Today was largely a bug-fix sprint. The most critical stability fix is **PR #3586** ("keep pruned tool results out of conversation history"). This addresses a regression where long sessions switching to smaller context models caused tool output flashing and corrupted session counting. Other stability wins include PR #3581 (workspace index recovery) and PR #3573 (folding cloud progress messages to avoid UI clutter). No new critical crashes were reported in the Issue tracker today, suggesting the PR merges successfully resolved the backlog of session-corruption bugs.

### 6. Feature Requests & Roadmap Signals
While no new feature requests appeared in Issues today, the merged PRs reveal the current roadmap priorities:
*   **Usage Transparency:** PR #3588 explicitly adds "desktop and cloud turn token details" to mobile interfaces, signaling a push for user transparency regarding AI consumption.
*   **Cross-Platform Polish:** The synchronization of fixes to `release/2026.12.23` across iOS, Android, and HarmonyOS indicates a strategy of feature parity and stability polishing rather than introducing breaking new functionalities before the year-end.
*   **Predictions:** The next version is likely to focus on refining the "Usage" dashboard and improving third-party integration hooks, given the activity around token tracking and proxy forwarding discussed in the community.

### 7. User Feedback Summary
User feedback today centered on two poles:
1.  **Empowerment vs. Restriction:** The account ban appeal in Issue #3582 reflects users' desire to use LobsterAI with local proxies and custom clients for power-user workflows (e.g., automated signing, local tool calling).
2.  **Polish and Reliability:** The overwhelming focus on merged PRs (mobile grids, table rendering, document previews) suggests the user base values a stable, fluid cross-platform experience over raw new capabilities at this stage. The "keep file extensions visible" and "adaptive grid" fixes for mobile were well-received patterns in the PR list.

### 8. Backlog Watch
*   **Issue #3582 (Account Unblock):** This is the most pressing backlog item. It requires a maintainer response regarding the "DISABLED" status criteria and whether the user's described behavior (third-party client usage) violates terms of service. A clear policy statement or API documentation update is needed.
*   **PR #3588 (Feature):** Merged today, but worth watching to ensure the "token details" feature performs well under high-load cloud task scenarios.
*   **Long-term Health:** With 50 PRs merged in 24 hours, maintainers should monitor merge times and review quality to prevent technical debt accumulation in the `release/2026.12.23` branch as the holiday approaches.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

Here is the Moltis project digest for 2026-12-25.

### 1. Today's Overview
Moltis continues its steady maintenance rhythm heading into the holiday season. With zero issues and zero new releases in the last 24 hours, the project is currently in a stable, "low-activity" state typical of the end-of-year period. The most significant recent activity comes from the merge of two Pull Requests focused on refactoring and security hardening, indicating that the core team is prioritizing structural integrity and API safety over new feature development at this time.

### 2. Releases
No new releases were published today. The repository currently has no tagged releases. Users are running the most recent merged code from the main branch, which includes the latest security and refactoring updates described below.

### 3. Project Progress
Today saw the merger of two substantial Pull Requests that advanced the project’s roadmap:
*   **PR #1406:** A major iOS refactoring effort. This PR consolidated shared SwiftUI row structures and documented the "Gateway Design System," mapping 33 web settings destinations into six distinct categories with 11 iPhone mockups. This lays the groundwork for a more consistent and maintainable iOS user interface.
*   **PR #1343:** A critical security update. This change enforces API-key scope authorization across a wide array of routes, including REST, GraphQL, and terminal interfaces. This ensures that low-privilege keys cannot overstep their boundaries, significantly enhancing the platform's security posture.

### 4. Community Hot Topics
The most active discussion thread currently is **PR #1406** (11 iPhone mockups, 33 settings mapped).
*   **Analysis:** The community interest here centers on the user experience (UX) and design consistency. By visualizing the "Gateway categories," the maintainers are attempting to solve information architecture challenges. The lack of comments suggests either high approval of the design direction or a "silent approval" pattern where users wait for the final implementation before weighing in.

### 5. Bugs & Stability
There are no new bugs or crashes reported in the last 24 hours. The stability of the project is currently bolstered by the merge of **PR #1343**, which addresses a pervasive security regression risk. By enforcing API-key scopes across "credential/vault management," "backup export/import," and "terminal routes," the maintainers have actively mitigated potential instability vectors related to unauthorized access.

### 6. Feature Requests & Roadmap Signals
While no new feature requests appeared today, the merge of **PR #1406** provides the clearest signal regarding the immediate roadmap. The focus is shifting toward **"documenting the gateway design system."** This suggests the roadmap for the next version will likely emphasize polish, consistency, and developer experience (DX) over raw functionality. The mapping of 33 web settings to six gateway categories indicates a move toward a more modular, category-based API or interface structure.

### 7. User Feedback Summary
User sentiment, as inferred from the merged PRs, appears positive regarding maintenance. The community seems to value the "refactor" approach seen in #1406, which aims to reduce technical debt. The security focus of #1343 is likely met with approval from power users and administrators who prioritize data safety and granular access control for API keys.

### 8. Backlog Watch
**PR #1343 (Created: 2026-12-07)**
*   **Status:** Merged on 2026-12-24 (18 days after creation).
*   **Why it matters:** This is a prime example of a "Backlog Watch" item that required maintainer attention. It was open for nearly three weeks before being merged just before the holiday. It highlights the project's current capacity to handle critical security patches, even if the overall issue velocity is low. Maintainers should ensure similar critical security PRs do not languish in the future.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

Here is the CoPaw project digest for 2026-12-25.

### 1. Today's Overview
CoPaw (QwenPaw) shows robust activity for a holiday release day, with 50 PRs updated in the last 24 hours and 15 issues addressed. The project is in a healthy state with a high merge velocity (15 PRs merged/closed), indicating strong maintainer momentum. The recent v2.3.1.post1 release has stabilized the core console experience, though a flurry of critical bug fixes were required to address platform-specific issues (Windows path handling, model detection) and consistency bugs (double replies, session visibility) immediately following the tag. The community is highly engaged, with multiple "first-time-contributor" friendly PRs being merged, signaling a low barrier to entry and a healthy onboarding pipeline.

### 2. Releases
*   **v2.3.1.post1**: This post-release patch was deployed to address critical bugs identified in v2.3.0 and the immediate post-release period.
    *   **Key Changes**: Fixed Windows file path handling in `send_file_to_user` (preventing `\\?\` prefix corruption), resolved OS version detection logic for Windows 11 (distinguishing build numbers from major versions), and fixed the "double reply" rendering bug in the Console web UI.
    *   **Breaking/Migration**: No breaking changes are documented for this minor patch; it is purely a bugfix correction for users on the v2.3.x line.

### 3. Project Progress
*   **Merged Activity**: 15 PRs were merged or closed today. Notable merges include PR #9478 ("enforce process and memory caps on Linux"), which adds critical sandboxing enforcement for the Linux backends (bubblewrap and Landlock), and PR #9477 ("keep spawned workers on the selected model"), resolving a model-switching bug in the mission system.
*   **Feature Advancement**: Significant UI polish landed, including PR #9476 ("keep the model trigger stable when switching chats") and PR #9479 ("prevent a one-pixel jump when opening paginated chat history"), improving the responsiveness and stability of the Console interface during model and history navigation.

### 4. Community Hot Topics
*   **Windows Path Corruption (#9100 & #9480)**: The most discussed bug involves `send_file_to_user` failing on Windows due to path prefix corruption. This is a high-priority stability issue affecting the primary desktop platform.
*   **Model Switching in Channels (#8725 & #8939)**: Users report that `/model` commands in channel contexts (Feishu/ DingTalk) fail to switch the active model for the current session, leaving them stuck on a pinned or default model even if it becomes dysfunctional.
*   **OS Version Detection (#9160 & #9482)**: A technical debate and fix regarding Python's `platform.release()` behavior on Windows 11, where the NT version stays at `10.0` and requires build number comparison (`>= 22000`) to accurately detect the OS.

### 5. Bugs & Stability
*   **Critical**: `send_file_to_user` Windows path bug (#9100) - Already fixed in v2.3.1.post1.
*   **High**: Double assistant reply rendering (#9470) - A UI regression where finished replies are duplicated or a "Completed N steps" phantom card appears.
*   **Medium**: ACP server sessions invisible in chat list (#9485) - Sessions created via `session/new` + `session/prompt` on ACP servers are not registered in `chats.json`, making them invisible in the Web Console chat list.
*   **Low/Medium**: Math formula parsing bug (#9484) - Text between two dollar signs (`$$`) in chat replies is incorrectly rendered as KaTeX formulas.

### 6. Feature Requests & Roadmap Signals
*   **Full-Duplex Voice (#9417)**: A large feature PR (XXXL size) was opened to add full-duplex voice chat with agent handoffs to the Console. This represents the project's move toward more natural, interactive AI modalities.
*   **Opt-in Unified Chat (#9425)**: A feature to add an opt-in unified chat UI with run recovery and per-chat tool isolation, addressing the pain of losing context when switching agents or refreshing the page.

### 7. User Feedback Summary
Users are experiencing a mix of "it just works" stability (post-v2.3.1.post1) and specific platform friction. The most significant dissatisfaction stems from Windows file transfer failures and the inability to change models within active channel conversations. Conversely, there is high satisfaction with the new console UI polish and the addition of granular sandboxing controls for Linux deployments. The "double reply" bug was a major source of frustration immediately after the v2.3.1 release, now resolved.

### 8. Backlog Watch
*   **#8071 [Feature]: Plugin-facing theme extension point**: Open since October 1st with 26 comments. This is a long-standing request to allow plugins to override theme tokens (semantic tokens) beyond the single `colorPrimary` knob currently exposed. It requires maintainer attention to define the API surface.
*   **#8891 [CLOSED/Reopened Context]: Built-in providers missing glm-5.3/5.4**: While recently closed, the underlying issue of static context tables not covering new model families remains a technical debt point for maintainers adding support for new GPU-optimized models.
*   **#9417 [FEAT]: Full-duplex voice**: Despite being open, this is a top-voted community desire. Maintainers should assess if this aligns with the v2.4 roadmap or if it should be scoped down for a future release.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest - 2026-12-25

## 1. Today's Overview
ZeroClaw entered Christmas Day with a flurry of final-year development activity. While no new issues were opened in the last 24 hours, the project saw **50 PRs updated**, indicating intense near-release polishing. The repository maintains a healthy merge rate with 2 PRs merged/closed against 48 still open. With zero new releases and 0 open issues, the focus has shifted entirely to stabilizing the master branch and integrating the year's major features before the holiday shutdown.

## 2. Releases
**No new releases were published today.** The latest commit activity suggests the team is in a stabilization phase rather than a release cadence. Users should expect the next release to incorporate the merged PRs from this active session, likely focusing on channel reliability and provider expansions.

## 3. Project Progress
**Merged/Closed PRs (2 items):**
*   **#13625**: Fix providers: retry 429 on last remaining fallback candidate. This stability patch ensures rate-limit handling works across all provider fallback candidates, preventing hard crashes during high-load AI interactions.
*   **#13624**: Fix schema: strip JSON Schema conditional keywords for Gemini. A necessary compatibility patch for Google's Gemini API, which rejects Draft-07 conditional keywords, ensuring function calling works reliably for Gemini users.

**Features Advancing/Being Fixed:**
While no features were merged today, significant headway was made on core infrastructure. The merged fixes directly impact reliability: the Gemini schema fix opens the door for better tool integration, while the 429 retry logic improves resilience against API throttling.

## 4. Community Hot Topics
The most discussed PRs today all share a **December 25 update timestamp**, indicating final review cycles:

*   **#13313** (13 comments): *feat(channels): add private webapp chat channel (MVP)*. This is the community's top priority, offering a self-hosted, E2EE alternative to third-party messengers like Telegram. It addresses privacy concerns and allows agents to interact via a local web interface.
*   **#13553** (comments): *refactor(wechat): share iLink login and stage confirmed accounts*. Critical for the Chinese user base, streamlining the WeChat OAuth flow between CLI and Rust backends.
*   **#13396** (comments): *feat(tools): support named OpenAI-compatible and self-hosted image generation providers*. Expands the flexibility of the image generation tool, allowing operators to point to local inference servers or specific API profiles.
*   **#13561** (comments): *fix(channels): render approval arguments as inert text*. A cross-channel fix ensuring that approval prompts in Slack, WhatsApp, Signal, and Mattermost are rendered safely as inert code blocks, preventing Markdown injection issues.

**Underlying Needs:** The community is heavily focused on **privacy/self-hosting** (Webapp channel), **multi-platform reliability** (WeChat/Wechat integration), and **API compatibility** (Image gen providers). The high volume of "needs-author-action" labels suggests maintainers are in a review bottleneck.

## 5. Bugs & Stability
**Bugs Reported/Critical Today:**
*   **#13554** (High severity): *fix(infra): make SQLite clear_messages atomic*. This is the most critical stability fix today. It addresses a race condition where transcript deletion was committed before session metadata updates. If the metadata update failed, messages were lost despite an error being returned. This fix ensures data integrity for session resets.
*   **#13358** (High severity): *fix(sandbox): offer bubblewrap as the Linux last resort*. Corrects a platform logic error where Bubblewrap (bwrap) was incorrectly offered on macOS (where it doesn't exist) and hidden on Linux (where it is needed).

**Fix PRs Exist:** Yes. Both critical bugs have corresponding merged or near-merged fixes (#13625 and #13358 context), indicating the maintainers are actively resolving high-impact stability issues before the year's end.

## 6. Feature Requests & Roadmap Signals
Several "XL" size features are in active development, signaling the roadmap for the next major version:
*   **Goal V1 Contracts (#11880)**: A transport-neutral Goal policy framework is being extracted. This is a foundational architectural change that will likely define how tasks and budgets are managed in future releases.
*   **ACP Gateway Reconciliation (#12653)**: Adding OIDC auth and session lifecycle management to the ACP gateway. This suggests a move towards more enterprise-grade identity management and single sign-on capabilities.
*   **Private Web Chat Channel (#13313)**: As noted in Hot Topics, this MVP feature is the most requested user-facing channel innovation recently.

**Predictions:** The next version will likely focus on **"ZeroClaw Local"**—stabilizing the webapp channel and refining the Goal contracts to allow offline/private agent operation without relying on external messaging platforms.

## 7. User Feedback Summary
**Pain Points:**
*   **API Reliability:** Users are experiencing rate-limit crashes (addressed by #13625) and schema compatibility headaches with specific models like Gemini (#13624).
*   **Platform Fragmentation:** Maintaining consistent UX across Telegram, Signal, WeChat, and Discord is a recurring theme, with several PRs (#12762, #13561, #13553) dedicating significant effort to channel-specific quirks (thread modes, text styles, login flows).
*   **Security/Sandboxing:** The bubblewrap issue (#13358) highlights user concern about agent isolation and safety on Linux systems.

**Satisfaction/Dissatisfaction:** The high number of "needs-author-action" PRs suggests a passionate but impatient user base. Users are eager for the new features (Webapp chat, AimlAPI provider) but are frustrated by the merge review bottleneck. The immediate satisfaction is high for the stability fixes (Gemini/429), but long-term feature delivery is the primary metric of success.

## 8. Backlog Watch
**Items Needing Maintainer Attention:**
*   **#13313** (Private Webapp Chat): Despite being the most commented PR today, it remains open with "needs-author-action." This is the most critical backlog item for user autonomy.
*   **#13396** (Named Image Gen Providers): Open since Dec 15, this feature is vital for users running local AI hardware. It is stalled on author action/review.
*   **#13553** (WeChat iLink): Open since Dec 21, this is a blocker for the growing WeChat user segment.

**Analysis:** The maintainer team is clearly in a "sprint to finish" mode. The backlog is dominated by features that enhance interoperability (Webapp, WeChat, Image Gen) rather than core logic. The lack of new issues (0 in 24h) suggests the community is waiting for these specific backlog items to be merged before raising new concerns.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*