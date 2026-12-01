# OpenClaw Ecosystem Digest 2026-12-01

> Issues: 148 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-01 15:37 UTC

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

# OpenClaw Project Digest - 2026-12-01

## 1. Today's Overview
The OpenClaw project shows intense short-term activity with 500 PRs and 148 issues updated in the last 24 hours. The merge rate remains robust, indicating active maintenance ahead of the 2026.12.1 release cycle. However, the volume of open issues (particularly P0 bugs and security-sensitive feature gaps) suggests the project is in a stabilization phase where developer velocity is focused on resolving critical path items rather than adding new capabilities.

**GitHub Activity:** 500 PRs updated | 148 issues updated

## 2. Releases
Two new releases were published today: **v2026.12.1-beta.3** and **v2026.11.13**.

**v2026.12.1-beta.3** Highlights:
*   **Gateway Recovery:** Webhook deliveries remain available during crash-loop safe mode pauses.
*   **Conversation Isolation:** Claude forks and their compaction are kept separate from other agents.
*   This beta precedes the stable **v2026.12.1** release.

**v2026.11.13** Release Notes:
*   Contains 706 commits and 511 pull requests across 54 contributors.
*   Release notes and changelog are presented in duplicate formats for public and internal documentation.

## 3. Project Progress
A significant wave of maintenance PRs were merged/closed today, focusing on system stability and migration.

*   **Gateway & Config Migration (PR #209939):** Fixes a critical gap where outdated configs could bypass Doctor migrations after an upgrade, forcing manual intervention.
*   **Automation Stability (PR #210043):** Ensures Codex-harnessed automation runs keep the Gateway wait past the Codex watchdog, preventing premature tool kill.
*   **Session Management (PR #210065):** Improves Code Mode store replay speed for long sessions by optimizing payload lookups.
*   **Telegram Integration (PR #209783):** Fixes voice note transcription to use the bound agent's profile instead of a generic backup service.
*   **Google AI Sign-in (PR #209999):** Adds support for Google AI Ultra plan sign-in across CLI and Control UI.

## 4. Community Hot Topics

### Most Active Issues (by comments)
*   **[#153426](https://github.com/openclaw/openclaw/issues/153426)** (29 comments): *Curated memory roots silently excluded.* A critical provenance ratchet issue where `MEMORY.md`/`USER.md` are permanently dropped from bootstrap injection once marked "untrusted," with no diagnostics or recovery path. High community concern about data loss and control.
*   **[#205456](https://github.com/openclaw/openclaw/issues/205456)** (12 comments): *How to re-trust MEMORY.md/USER.md.* Directly related to #153426; users seek a method to reverse the provenance ratchet after an upgrade.
*   **[#209690](https://github.com/openclaw/openclaw/issues/209690)** (10 comments): *WhatsApp channel permanently down with 405.* A regression where WhatsApp version cutoffs cause permanent channel failure; the fix is in PR #210066.

### Most Active PRs (by comments/status)
*   **[#209939](https://github.com/openclaw/openclaw/pull/209939):** "Fix: apply config and automation migrations after an upgrade" - P1 priority, waiting on author review, critical for upgrade stability.
*   **[#210066](https://github.com/openclaw/openclaw/pull/210066):** "Fix: keep WhatsApp reconnecting after it rejects an old client version" - Direct resolution for #209690.
*   **[#209955](https://github.com/openclaw/openclaw/pull/209955):** "feat(config,ui): resolver-backed defaults, one-click Reset..." - XL size, needs proof, addressing UI friction and config defaults.

## 5. Bugs & Stability
Today saw several critical stability and regression bugs reported and addressed:

*   **Critical - WhatsApp Connectivity (Issue #209690):** Permanent 405 errors after WhatsApp client version cutoffs. **Fix:** PR #210066 implements reconnection logic to handle version rejections.
*   **Critical - Session Wedging (Issue #203134):** Sessions wedge on "SQLite session entry changed before lifecycle upsert" requiring Gateway restarts. No fix PR merged today, but high visibility.
*   **High - Memory Provenance (Issue #205456):** Inability to re-trust `MEMORY.md`/`USER.md` after provenance marking. Linked to the long-standing #153426 issue.
*   **High - Gateway Crash Loops (Issue #203065/203343):** macOS app loops on "client credentials need recovery," blocking launch. Related to Gateway recovery improvements in the beta release.
*   **Medium - Provider Catalog Performance (Issue #160501):** Provider-catalog acquisition loads a full plugin-generation isolate (~260-350 MB RSS), impacting resource usage on systems with many plugins.

## 6. Feature Requests & Roadmap Signals
Feature development is active but focused on integration and workflow polish:

*   **Model Discovery (Issues #193323, #193331):** Requests for auto-discovering and listing available models from any configured endpoint (OpenAI-compatible, Ollama, etc.).
*   **CJK Memory FTS (Issue #170997):** Feature request for a CJK 'bigram' tokenizer for memory search, addressing a gap where trigram tokenization fails on 2-character Chinese queries.
*   **Deep Linking (Issue #204020):** Request for macOS deep links to open specific sessions (`openclaw://session`).
*   **Usage Tracking (Issue #193331):** Per-endpoint usage and cost tracking to prevent surprise charges when routing to metered endpoints.

## 7. User Feedback Summary
User sentiment is mixed but leaning toward frustration with **state management and upgrade reliability**.

*   **Satisfaction:** New features like Google AI Ultra sign-in and Telegram voice transcription fixes are well-received.
*   **Dissatisfaction:** The "provenance ratchet" (`MEMORY.md`/`USER.md` exclusion) is a major pain point, causing silent data exclusion with no recovery path. Upgrade paths are reported as fragile, with configurations needing manual `doctor --fix` runs (Issue #209939).
*   **Usability:** UI friction remains high, specifically around Control UI composer microphone settings and plugin management visibility (PRs #210040, #209788).

## 8. Backlog Watch
Several important items need maintainer attention to unblock users:

*   **#153426** (Curated memory roots ratchet): 29 comments, no resolution path. This is the most discussed issue currently and represents a fundamental data integrity risk.
*   **#205456** (Re-trust MEMORY.md/USER.md): 12 comments, directly dependent on #153426.
*   **#203134** (Session wedging): 4 comments, blocking long-lived WhatsApp sessions; requires SQLite/orchard lifecycle fix.
*   **#209939** (Config migration after upgrade): Critical P1 fix, currently "waiting on author" to merge and unblock upgrade stability.
*   **#203065/203343** (macOS credential recovery loops): 10/4 comments, blocking app launch; fix likely in the beta release but requires user action.

---

## Cross-Ecosystem Comparison

# Cross-Project Ecosystem Analysis: Personal AI Agent Open-Source Landscape (2026-12-01)

## 1. Ecosystem Overview
The personal AI assistant and agent open-source ecosystem in early December 2026 is characterized by a bifurcated maturity landscape. A core group of high-velocity projects—led by OpenClaw, NanoClaw, and LobsterAI—demonstrates aggressive release cycles and rapid issue resolution, treating agent infrastructure as active software products rather than research prototypes. Concurrently, a long-tail of smaller or specialized projects (PicoClaw, NullClaw, IronClaw, ZeptoClaw) exists in maintenance or stabilization phases, focusing on incremental refinements and technical debt resolution. The ecosystem is increasingly defined by three convergence points: robust provider abstraction layers (handling multi-LLM backend compatibility), sophisticated session and state management (particularly around cross-session compaction and provenance tracking), and integrated messaging channel orchestration (Telegram, WhatsApp, Feishu). A notable trend is the migration toward "canary" or daily build strategies (observed in Hermes Agent and OpenClaw) to manage frequent changes without destabilizing user-facing stable releases.

## 2. Activity Comparison

| Project | Issues Updated | PRs Updated | Release Status | Health Score |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 148 | 500 | Active (v2026.12.1-beta.3) | ★★★★☆ (High velocity, stabilization phase) |
| **NanoClaw** | 3 | 30 | Maintenance (v2026.11.0) | ★★★☆☆ (Focused on container stability) |
| **LobsterAI** | 0 | 13 | Stable (2026.11.30) | ★★★★☆ (Mature DSH engine) |
| **CoPaw** | 7 | 35 | Development (Pre-release sprint) | ★★★☆☆ (Aggressive bug-fix sprint) |
| **Hermes Agent** | 11 | 50 | Canary (Daily builds) | ★★★★☆ (Robust Windows fixes) |
| **NanoBot** | 13 | 252 | Stabilization (No new releases) | ★★★☆☆ (High PR closure rate) |
| **PicoClaw** | 0 | 0 | Stagnant (Last merge: 2026-11-30) | ★★☆☆☆ (Minimal activity) |
| **ZeroClaw** | 4 | 50 | Development (Active refinements) | ★★★☆☆ (Integration focus) |

*Health Score is a qualitative assessment based on release cadence, issue resolution rate, and PR merge velocity.*

## 3. OpenClaw's Position
OpenClaw occupies the "engine room" of the ecosystem, distinguished by its unprecedented short-term activity (500 PRs/148 issues in 24h) and its role as the core reference architecture for many peers. **Advantages vs. Peers:** Its scale dwarfs competitors, offering the deepest feature set (Webhook recovery, conversation isolation, Google AI Ultra sign-in) and the most rigorous upgrade stability mechanisms (config/migration PRs). **Technical Approach:** OpenClaw employs a "gateway" architecture with distinct session management and webhook delivery systems, differentiating it from NanoClaw's container-image focus or LobsterAI's DSH engine integration. **Community Size:** While exact contributor counts vary, the 54 contributors in the recent v2026.11.13 release and the volume of merged PRs suggest a large, active maintainer team, positioning it as the primary on-ramp for new contributors to the AI agent space despite a steep learning curve regarding its "provenance ratchet" memory management system.

## 4. Shared Technical Focus Areas
Across the ecosystem, several critical requirements emerge, correlating to specific projects:
*   **Provider Abstraction & Tool Call Stability:** A universal need to normalize tool calls across diverse LLM backends (OpenAI-compatible Claude/Gemini, Groq, MiniMax). Projects actively fixing this: **NanoBot** (PRs #6884, #6885), **ZeroClaw** (Issue #12666 delegate schema), **CoPaw** (Issue #9004 tool call stripping).
*   **Session & State Management:** Managing session lifecycle, compaction, and provenance is a cross-project pain point. **OpenClaw** faces the "provenance ratchet" (#153426); **NanoClaw** battles stale container statuses (#4612); **LobsterAI** addresses DSH compaction recovery (#3263, #3264); **CoPaw** deals with `_execution_toolkit` context leaks (#9006).
*   **Channel Integration & Media Handling:** Robust integration with external messaging platforms is a high priority. **ZeroClaw** focuses on Telegram/document handling; **NanoClaw** on WhatsApp media pathing (#2715); **LobsterAI** on Feishu/WeChat file context (#3258); **OpenClaw** on WhatsApp version cutoffs (#209690).

## 5. Differentiation Analysis

| Dimension | OpenClaw | LobsterAI | CoPaw | NanoClaw | ZeroClaw |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Focus** | Comprehensive agent platform / Upgrade stability | DSH engine & Mobile remote integration | Plugin system & Console UX | Containerized agent deployment | Channel orchestration & Tooling |
| **Target User** | Power users / Enterprise integrators | Developers building cross-device assistants | Researchers / Plugin developers | Sysadmins / DevOps deploying agents | Agent developers / Platform builders |
| **Architecture** | Gateway-centric, config-migration heavy | DSH runtime with plugin ecosystem | Tauri-based Desktop/WebUI | Docker/containerruntime-focused | Provider-abstracted tooling |
| **Release Model** | Beta/stable cycle with canary branches | Stable monthly releases with canary daily builds | Rapid iteration, no formal release yet | Semantic versioning, stable baseline | Master-branch refinements |

## 6. Community Momentum & Maturity
The ecosystem segments clearly into three activity tiers:
*   **Rapidly Iterating (High Velocity):** **OpenClaw**, **Hermes Agent**, **NanoBot**, and **CoPaw** are in aggressive development sprints. They exhibit high PR volumes (35-500+ in 24h), frequent canary releases, and a "fix-forward" culture addressing critical bugs immediately. CoPaw and NanoBot specifically are in pre-release stabilization phases.
*   **Mature & Stabilizing:** **LobsterAI** and **ZeroClaw** show healthy, sustained activity but with a shift toward refactoring, dependency updates, and architectural cleanup (DSH migration, CI hygiene) rather than raw feature quantity. LobsterAI's recent DSH consolidation represents a mature stabilization point.
*   **Stagnant / Maintenance:** **PicoClaw**, **NullClaw**, **IronClaw**, and **ZeptoClaw** show little to no activity, indicating these projects have either reached a stable state, are in deep hibernation, or have been superseded by active forks.

## 7. Trend Signals for AI Agent Developers
Extracted from community feedback and issue pipelines, several industry trends emerge:
*   **The "Provenance & Trust" Crisis:** The most discussed risk across the ecosystem (exemplified by OpenClaw #153426 and CoPaw #9002) is the hardening of memory/state boundaries. Developers must design for "trust boundaries" early, as retrofitting provenance controls post-deployment is technically fraught and user-hostile.
*   **Provider Normalization as Primitiv:** Abstraction layers are no longer optional. The friction around "tool call failures" and "schema violations" (e.g., ZeroClaw's `delegate` dropping unknown args) indicates that seamless multi-LLM routing is a foundational requirement for production-grade agents.
*   **Session Hygiene as a UX Bottleneck:** Issues regarding "session wedging," "stale statuses," and "context compaction" are becoming critical path items. Projects that solve the "resume-from-compaction" problem (LobsterAI #3263) or "rootless Docker compatibility" (NanoClaw #3174) will see higher adoption rates.
*   **Channel-First Integration:** The volume of work on Telegram, WhatsApp, and Feishu integrations suggests that the "AI assistant" is increasingly synonymous with "messaging bot." Developers should prioritize message persistence, edited-message handling, and media pathing as core features, not afterthoughts.
*   **Canary & Daily Builds as Standard:** The adoption of canary releases (Hermes Agent, OpenClaw) to manage frequent changes without breaking stable users is becoming the de facto standard for active open-source agent frameworks, signaling a move toward "rolling stability."

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

**NanoBot Project Digest - 2026-12-01**

### 1. Today's Overview
NanoBot maintains a high-velocity development cycle, processing **252 PRs** and **13 issues** in the last 24 hours. The repository shows robust engineering activity with a 99% PR closure rate (246 merged/closed vs 6 open), indicating a maintainer team actively resolving technical debt and preparing for the next release cycle. Despite the volume of changes, **no new releases** were published today, suggesting the project is in a stabilization or beta phase leading up to a future v0.5.0 or v1.0.0 tag. The issue queue is diverse, spanning security hardening, provider bugs, and UI polish, reflecting a mature project balancing new feature development with critical infrastructure stability.

### 2. Releases
**No new releases** were published today. The latest activity centers on PRs targeting the next iteration of the codebase. Users on the current stable release should note that several critical bug fixes and feature enhancements are currently under review or recently merged but not yet tagged.

### 3. Project Progress
Today’s merged PR activity focused on three core areas:
*   **WebUI Polish:** A flurry of closures (#6871-6887) refined the user interface, including fixing skeleton alignment (#6870), improving language picker layout (#6871), and adjusting the send arrow behavior (#6887).
*   **Provider Stability:** Two high-priority provider bugs were resolved (#6884, #6885) addressing tool call handling on the OpenAI-compatible Claude and Gemini paths, specifically preserving `cache_control` markers and parallel tool checkpoints.
*   **Infrastructure & Chains:** Fixes for subagent task recovery from Telegram (#6882) and correcting forked session compaction routes (#6883) demonstrate ongoing work to improve multi-session and agent orchestration reliability.

### 4. Community Hot Topics
The most discussed items today reflect a mix of UI refinement and critical bug fixes:

*   **#6885 & #6884 (Provider Tool Calls):** These two PRs, created and updated today, directly address the "Gemini OpenAI-compat tool-call failures" (#6825) and "Claude textless tool call" (#6817) issues. The community needs robust tool-calling support across diverse LLM backends, and these PRs represent the engineering team's direct response to user-reported breaking behaviors.
*   **#6833 (Inline Image Processing):** This open issue, updated today, highlights ongoing friction with inline image handling. Users report severe CPU bottlenecks due to a lack of caching and format selection in `_inline_images`. With 3 comments, it represents a persistent pain point for multi-turn agentic workflows involving vision.
*   **#6831 (Windows WebUI Handoff):** A recent bug report regarding Microsoft Store Python builds failing to open the WebUI browser tab correctly. The issue gained attention quickly, with 2 comments, indicating a platform-specific regression affecting a subset of the user base.

### 5. Bugs & Stability
The bug pipeline is currently healthy, with several fixes merged today:
*   **Critical/High:** The merged PRs #6884 and #6885 fix provider-level bugs that could lead to lost tool call state or broken caching sessions. These are stability improvements for users on OpenAI-compatible endpoints (Gemini, Claude).
*   **Medium:** Issue #6831 describes a crash/regression on Windows Microsoft Store Python where the WebUI fails to launch. Issue #6866 reports a fork_session bug where compaction routes are incorrectly copied, potentially causing context loss in revised agendas.
*   **Low/Pending:** Issue #6833 (image processing) is flagged for "severe local CPU bottlenecks," suggesting a performance regression that, while not a crash, significantly impacts usability for vision-heavy agents.

### 6. Feature Requests & Roadmap Signals
Several enhancement requests posted today provide clues about the roadmap:
*   **#6834 (Lazy Load MCP Server):** A p2 priority request to defer MCP server connections until the first use, rather than connecting at startup. This aligns with a trend of optimizing initial load times and reducing resource contention.
*   **#6828 (Disable OpenClaw Features):** A request for environment variables to disable specific "openclaw" conventions (SOUL.md, etc.). This suggests a need for greater configurability for users not adopting the full NanoBot skill/agent framework.
*   **#6881 (Tool Guard Documentation):** While a doc PR, it resolves #6830, which highlighted gaps in SSRF and shell path denial documentation. This indicates a roadmap focus on improving security transparency and "safe-by-default" defaults.

### 7. User Feedback Summary
User feedback today paints a picture of a project that is **feature-rich but demanding on configuration**.
*   **Satisfaction:** The high PR merge rate (246 in 24h) suggests users appreciate rapid iteration and bug fixes. UI improvements (#6870-6877) are likely well-received, making the WebUI feel more polished and "native."
*   **Dissatisfaction:** The persistent issues around **provider compatibility** (Gemini/Claude tool calls) and **image processing performance** (#6833) represent the most significant user pain points. Users on non-standard Python distributions (Microsoft Store) also report friction with the WebUI launch flow. There is a clear demand for better out-of-the-box defaults and more granular environment-based configuration (e.g., the openclaw disable request).

### 8. Backlog Watch
*   **#6690 & #6691 (SSRF & IDNA):** These issues, created on 2026-11-17, remain open with only 1-2 comments each. They concern fundamental security infrastructure (`_BLOCKED_NETWORKS` and `resolve_url_target`). Given the project's focus on agent security, these "silent" backlog items regarding multicast, reserved, and TEST-NET ranges, as well as IDNA encoding edge cases, warrant maintainer attention to ensure the security model is comprehensive.
*   **#6833 (Image Caching):** Despite being open for a short time, the severity of the "local CPU bottlenecks" described in the summary makes this a backlog item to watch. It sits at the intersection of user experience and performance engineering.
*   **#6879 (Telegram Subagent IDs):** A very recent bug (created today) regarding integer message ID mismatches in Telegram subagents. While a PR (#6882) was already merged today to fix it, the fact that it made it to the issue tracker and PR queue so quickly highlights the complexity of cross-platform agent integration.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

### 1. Today's Overview
As of December 1, 2026, Hermes Agent is in active development with a high velocity of change. The project processed 11 issues and 50 pull requests in the last 24 hours, indicating a robust maintenance cycle. Two new canary releases (v0.23.5) were published today, reflecting a "canary" release strategy likely tied to daily builds or CI/CD automation. The project health appears strong, with a balance of bug fixes, feature additions, and infrastructure updates keeping the momentum steady.

### 2. Releases
**v0.23.5+canary.20261201T024413Z (canary.20261201T024413Z-v0.23.5)**
*   **Release Date:** December 1, 2026
*   **Details:** This is a canary build, suggesting it is a pre-release or daily build for testing upcoming features or fixes. No specific changelog details are provided in the data beyond the version bump.

**v0.23.5+canary.20261130T232922Z (canary.20261130T232922Z-v0.23.5)**
*   **Release Date:** November 30, 2026
*   **Details:** The preceding day's canary build, establishing a pattern of daily incremental releases leading up to the current date.

### 3. Project Progress
Today saw significant momentum in bug fixes and feature additions, particularly those addressing Windows stability and session management.
*   **Merged Fixes:** Several high-impact bugs were resolved, including fixes for the Windows gateway autostart issue (#162486) preventing connection via ephemeral ports, and a fix for the TUI gateway session resumption (#162483) to check sibling stores before materializing sessions.
*   **Feature Additions:** New capabilities were merged for the TUI voice mode, specifically the `/call` command (#162487) which enables hands-free voice calls, and the addition of Hermes Advanced Plugins to the catalog (#162075).
*   **Infrastructure:** Refactoring work continued on the auxiliary client to remove test-only names (#162482), and the Vercel Sandbox terminal backend was fixed to resolve an ImportError (#157110).

### 4. Community Hot Topics
The most discussed issues today reflect user struggles with platform-specific stability and provider authentication.
*   **Windows Gateway Stability:** Issues #162485 and #162486 are critical, both addressing the Desktop app's failure to connect to a healthy gateway due to ephemeral port assignments chosen by the OS (Chromium `ERR_UNSAFE_PORT`). These have corresponding PRs (#162486) currently open, indicating an active effort to resolve a major desktop usability hurdle.
*   **Authentication & Credential Rotations:** Issues #162465 (Qwen OAuth failures) and #131039 (invalid-key rejections for xAI/Gemini) highlight ongoing work to improve credential management and fallback authentication strategies across multiple AI providers.
*   **Session Management:** Issue #155135 regarding "stranded-session adoption" moving default profile sessions remains a focal point of discussion regarding profile isolation and state management.

### 5. Bugs & Stability
The bug report volume is high, with several P2 and P3 severity issues flagged for today.
*   **Critical Stability:** Issue #162484 reports a regression where `notify_on_complete` still emits a stale turn after `wait` returns an exited result, promoting foreground commands to background. This is a recurring stability concern.
*   **Plugin/Tool Integration:** Issues #162278 (memory tool `patch` failures) and #148461 (Windows gateway autostart failing to see pm-installed extras) point to integration friction between the core tools and the package manager/environment.
*   **Fix Availability:** Encouragingly, several critical bugs have immediate PR fixes available. #162486 (ephemeral port) and #162483 (session resumption) are open PRs ready for merge, suggesting a fast turnaround on quality assurance.

### 6. Feature Requests & Roadmap Signals
Feature development is active and diverse.
*   **Voice Interface:** The merging of PR #162487 (`/call` hands-free voice call) signals a push toward more natural, continuous voice interaction models within the TUI.
*   **Plugin Ecosystem:** The addition of "Hermes Advanced Plugins" (#162075) and the work on provider-specific plugins (Together AI, Qwen) indicates a roadmap focused on expanding the plugin marketplace and improving third-party AI provider compatibility.
*   **Cross-Platform:** The focus on Windows gateway port management and macOS browser cookie handling (#162221) suggests a commitment to stabilizing the agent across diverse operating systems.

### 7. User Feedback Summary
User feedback today centers on reliability and "it just works" functionality.
*   **Positive Signals:** The rapid cycle of canary releases and the merging of stability-focused PRs (like the Vercel Sandbox fix) suggest the maintainers are responsive to breaking changes in external dependencies (like Vercel or Python versions).
*   **Pain Points:** The most significant dissatisfaction stems from the Windows experience, specifically the gateway's inability to connect due to port conflicts and the failure of installed TTS extras to load during autostart. These are environment-specific bugs that disrupt the primary user workflow for desktop users.
*   **Authentication Friction:** Users report difficulties with OAuth sign-ins for specific providers (notably Qwen) where the system suggests commands that cannot actually repair the broken credential, leading to frustration and abandoned sessions.

### 8. Backlog Watch
Several important items require maintainer attention to prevent stagnation.
*   **Issue #162485** (Windows ephemeral port) and **#162486** (the corresponding fix) are at a critical juncture; the bug is actively breaking the product for Windows users, and the PR exists but may need final review/merge.
*   **Issue #162278** (memory patch deletion shape) is an "upstream issue draft" that has been open since today, indicating a need for design clarification on how the memory tool handles empty content patches.
*   **Issue #155135** (stranded session adoption) has been open since November 13th with 5 comments, representing a long-standing logic flaw in session management that could lead to data loss or profile confusion if not prioritized.
*   **PR #162488** (plugin capability approval) is open and could streamline the plugin installation flow, but sits without comments, suggesting it may need maintainer triage to unblock the feature.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Date:** 2026-12-01
**Source:** sipeed/picoclaw @ 2026-12-01

---

## 1. Today's Overview
The PicoClaw project shows **minimal activity** for 2026-12-01, with no new issues, releases, or pull requests merged in the last 24 hours. The project has effectively entered a maintenance phase, relying on accumulated fixes rather than new development. The most significant recent action was the merging of PR #1546 on 2026-11-30, which consolidated five smaller fixes (#1480, #1479, #1478, #1473, #1467) into the codebase. Overall project health appears stable but stagnant, with community engagement limited to sporadic bug fixes and localization updates.

[GitHub Repository](https://github.com/sipeed/picoclaw)

## 2. Releases
No new releases were published on 2026-12-01. The latest activity stems from PR #1546 (merged 2026-11-30), which merged five dependent PRs (#1480, #1479, #1478, #1473, #1467) into the main branch. No version bumps or changelog entries accompany this merge, suggesting these are patch-level improvements rather than feature releases. Users should expect incremental stability updates rather than major version changes in the immediate future.

## 3. Project Progress
**Merged/Closed PRs (last 24h):** 0
**Latest Merged Activity:** PR #1546 (2026-11-30) consolidated fixes for WebSocket authentication (#2363), i18n labeling (#3478), and three older PRs (#1480, #1479, #1478). No new features were merged today. The project's progression is currently driven by the resolution of technical debt and minor UI/localization issues, with the most recent merged PR (#2363) standardizing WebSocket headers and fixing authentication edge cases.

## 4. Community Hot Topics
The most active community discussion is centered on **PR #3478** (opened 2026-11-29), a Brazilian Portuguese i18n fix translating device code labels. This PR has already been updated on 2026-11-30, indicating rapid maintainer response. Underlying needs include **multilingual support** and **WebSocket security**—PR #2363 (closed 2026-11-30) addressed authentication and header casing standardization, suggesting these are recurring pain points. The community appears focused on polishing existing functionality rather than requesting breakthrough features.

- **PR #3478**: Brazilian Portuguese device label translation [Open] → [Updated 2026-11-30]
- **PR #2363**: WebSocket authentication & header casing fix [Closed] → [Updated 2026-11-30]

## 5. Bugs & Stability
**Bugs reported today:** 0
**Stability assessment:** The project appears stable with no critical regressions reported in the last 24 hours. The most recent bug fix is PR #2363, which resolved WebSocket authentication issues and standardized header casing—addressing a potentially stability-impacting issue in real-time communication channels. No open issues were reported today, and the closed PR count (3 in last 24h via #1546) suggests a healthy resolution rate for reported problems. The project maintains reasonable stability for its apparent user base, with fixes being merged promptly when raised.

## 6. Feature Requests & Roadmap Signals
No feature requests or roadmap signals are evident from today's data. The closed PR #1546 merged fixes from PRs #1480, #1479, #1478, #1473, and #1467, but their individual summaries are not detailed in the activity feed, making it difficult to discern new functionality. The open PR #3478 represents the closest signal to user-requested changes—a localization improvement for Brazilian Portuguese users. Based on activity patterns, the roadmap appears to prioritize **i18n completeness**, **WebSocket reliability**, and **minor UI refinements** over new capabilities.

## 7. User Feedback Summary
User feedback, as reflected in recent activity, centers on **localization accuracy** and **communication protocol stability**. The Brazilian Portuguese i18n fix (#3478) indicates an international user base needing language parity. WebSocket authentication fixes (#2363) suggest users experiencing connection or messaging issues. The consolidation of five PRs into #1546 implies a community of contributors fixing discrete problems rather than requesting major features. Overall satisfaction seems driven by the project's responsiveness to bug reports and localization needs, with no significant dissatisfaction signals in the data.

## 8. Backlog Watch
**Long-unanswered Issues:** None currently open (0 open issues as of 2026-12-01).
**PRs needing maintainer attention:**
- **PR #3478** (opened 2026-11-29): Brazilian Portuguese i18n fix—was updated on 2026-11-30, so maintainer engagement is active.
- **PR #1546** (merged 2026-11-30): The consolidation PR itself may need review to ensure all merged fixes (#1480, #1479, etc.) are fully validated.

No critical backlog items were identified. The project's issue pipeline is currently clear, with maintainers appear to be keeping up with incoming contributions.

---
*Digest generated from GitHub API data for sipeed/picoclaw on 2026-12-01. All timestamps and counts reflect the state at time of generation.*

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw Project Digest**
**Date:** 2026-12-01
**Repository:** [qwibitai/nanoclaw](https://github.com/qwibitai/nanoclaw)

### 1. Today's Overview
NanoClaw enters December with a flurry of activity, recording 35 total updates in the last 24 hours (5 issues and 30 PRs). The project is in a healthy state of rapid iteration, driven by both dependency maintenance and urgent bug fixes. The most critical item is the appearance of three new issues created today, December 1st, indicating immediate production concerns. Despite the volume of updates, there have been no new releases since v2026.11.0, suggesting the team is focused on stabilizing the current v2 branch rather than tagging new milestones.

### 2. Releases
No new releases were published today. The latest baseline remains **v2026.11.0**. The image infrastructure is actively being refreshed, with hardened agent images tagged with daily timestamps (e.g., `v2026.11.0-20261201T0128`), but no version number bumps have occurred.

### 3. Project Progress
A significant portion of today’s PR activity (20 of 30) consists of closed "agent-images" updates, which refresh the underlying container images to incorporate security patches and dependency updates. Functionally, two core bugs were addressed:
*   **PR #4613**: Fixes a startup adoption issue where `adoptRunningSessions` left stale `container_status` entries as 'running' even after the container had exited. This improves session hygiene and resource management.
*   **PR #4610**: Fixes a gateway webhook port pinning issue, allowing hosts with restricted loopback ports to function correctly.
*   **PR #3174** (updated today): Addresses rootless Docker compatibility for agent containers, a crucial fix for security-conscious deployments.

### 4. Community Hot Topics
The most discussed items center on stability and connectivity.
*   **Issue #4612** (0 comments): A critical startup adoption bug where sessions retain a 'running' status even though their containers are gone. This affects arm64/Raspberry Pi deployments using systemd.
*   **Issue #4613** (0 comments): A directly related PR/issue addressing the exact problem of #4612, focusing on clearing stale container statuses at startup.
*   **Issue #2715** (3 comments): A lingering bug regarding Inbound WhatsApp media. Files are saved to a host `DATA_DIR/attachments` directory that is not mounted into the agent container, rendering images and documents unreachable by the agent.

### 5. Bugs & Stability
The bug landscape is currently dominated by two high-impact stability issues:
*   **Critical**: **Issue #4612** – Stale session status at startup. A retried update or adoption cycle can leave the system in an inconsistent state regarding session health.
*   **High**: **Issue #2715** – WhatsApp media unattainability. The agent cannot access downloaded files because the path resides outside the container runtime.
*   **Medium**: **Issue #4605** – A "retried update cutover" bug where a second cutover of the same update ID can restore an old snapshot, potentially causing data loss of newer updates.

Notably, fix PRs exist for the startup adoption issue (#4613) and the channel dependency pinning (#4560), showing the project's responsiveness.

### 6. Feature Requests & Roadmap Signals
While no new feature requests were created today, the dependency update activity offers signals about the roadmap. The bumps of `@anthropic-ai/claude-agent-sdk` (PRs #4594 and #4608) and `chat` adapter packages suggest the team is keeping pace with the latest LLM SDK capabilities. The consistent refreshing of `agent-images` implies a roadmap focused on reliability, security hardening, and container compatibility over flashy new user-facing features in the immediate short term.

### 7. User Feedback Summary
User feedback today highlights two distinct pain points:
*   **Deployment Complexity**: Users on arm64 (Raspberry Pi) and rootless Docker setups are encountering fundamental container runtime issues (Issue #3174, #4612) that halt usability before agents can even start.
*   **Media Handling**: The WhatsApp media bug (#2715) represents a critical quality-of-service failure; users expect to send images or audio to the agent, but the agent is blind to these files due to pathing errors.

### 8. Backlog Watch
*   **Issue #4612 / #4613**: Created and fixed today, but warrants watching to ensure the fix merges cleanly and resolves the arm64/systemd edge case without introducing regressions.
*   **Issue #2715**: Created in June, still open with 3 comments. This "long-tail" bug affects the core communication loop for WhatsApp users and requires a maintainer to verify the container mount logic.
*   **PR #3174**: Merged today, but the rootless Docker fix is a significant architectural change. Watching for any follow-up issues regarding permission errors or startup failures in rootless environments is recommended.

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

### LobsterAI Project Digest
**Date:** 2026-12-01

#### 1. Today's Overview
LobsterAI exhibits high development velocity today, with 13 pull requests merged or closed and a new release tagged. The project is currently in an active stabilization phase, focusing heavily on the DeepSeek Harness (DSH) engine, context compaction resilience, and mobile remote integration. Activity is evenly distributed across renderer, main, and IM areas, indicating a comprehensive push toward feature completeness and bug fixing rather than exploratory development. The overall health status is **healthy**, with a robust merge pipeline and active community contribution.

#### 2. Releases
*   **New Release: LobsterAI 2026.11.30**
    *   **Key Changes:** This release builds on the new **DeepSeek Harness (DSH)** engine. Highlights include deeper plugin ecosystem compatibility, native binary attachment handling, resilient context-overflow compaction, live session telemetry, and full IM channel parity for streaming replies and native file transfer.
    *   **Breaking Changes/Migration:** The release consolidates the DSH runtime as the primary execution layer, migrating mobile remote control features from legacy implementations to the DSH runtime (see PR #3256).

#### 3. Project Progress
*   **Merged/Closed PRs:** 13 PRs were merged/closed today.
*   **Feature Advancements:**
    *   **DSH Stability:** PR #3264 and #3263 focus on recovering compaction and resuming old sessions after context compaction, addressing critical bugs where long sessions would stall or lose history when switching to smaller context models.
    *   **Remote Integration:** PR #3256 marks the migration of mobile remote control to the DSH runtime, incorporating session recovery and dual desktop/mobile approval synchronization.
    *   **UI/UX:** PR #3259 simplifies permission confirmation actions in the coworker mode, and PR #3254 clarifies image hints for text-only models.
*   **Bug Fixes:** Significant fixes were deployed for Feishu/WeChat mobile file context retention (#3258) and preserving sender open IDs in direct session titles (#3260).

#### 4. Community Hot Topics
*   **Most Active PR:** **[PR #3266](https://github.com/netease-youdao/LobsterAI/pull/3266)** ("Decouple account cloud sync and add legacy batch sync") - This PR is the most discussed activity today, focusing on architectural decoupling of cloud sync features and adding batch ownership association for legacy tasks.
*   **Most Active Issue:** No new issues were opened in the last 24 hours (total: 0 items). The community attention is currently entirely consumed by the high volume of PR merges and the new release.

#### 5. Bugs & Stability
*   **Critical Fixes Deployed:** Several high-impact stability fixes were merged today:
    *   **[PR #3264](https://github.com/netease-youdao/LobsterAI/pull/3264):** Fix for DSH compaction recovery, ensuring tasks don't stall on "context compaction incomplete" when model directories allow disabling thought but gateways reject it.
    *   **[PR #3263](https://github.com/netease-youdao/LobsterAI/pull/3263):** Fix for resuming old sessions after context compaction, preventing the misidentification of compression summaries as new inputs.
    *   **[PR #3258](https://github.com/netease-youdao/LobsterAI/pull/3258):** Fix for keeping file context in Feishu and WeChat mobile replies, preventing interrupted turns and stopped-reply cards.
*   **Severity:** All reported bugs today were addressed via merged PRs, indicating a "fix-forward" day with no outstanding critical regressions reported in the 24h window.

#### 6. Feature Requests & Roadmap Signals
*   **New Model Integration:** **[PR #3257](https://github.com/netease-youdao/LobsterAI/pull/3257)** (Open) proposes adding **MiniMax M3.1 Flash** to the built-in MiniMax provider defaults. This signals a roadmap trend toward supporting multi-modal, large-context flash models.
*   **Marketplace Expansion:** **[PR #3255](https://github.com/netease-youdao/LobsterAI/pull/3255)** expands the connector marketplace, adding entries for Tongdaixin, GitHub, Notion, and Baidu Netdisk, indicating a push to enhance the plugin/DSS ecosystem.
*   **Predicted Next Version:** Given the focus on DSH compaction and remote migration, the next release is likely to focus on "Session Persistence & Cross-Platform Continuity."

#### 7. User Feedback Summary
*   **Satisfaction:** Users appear satisfied with the increased stability of long-session handling (DSH compaction) and the improvement of mobile messaging integrations (Feishu/WeChat file handling).
*   **Pain Points:** The decoupling of account cloud sync from mobile remote access (referenced in PR #3266) suggests users are experiencing complexities in account management and legacy task ownership. The image hint clarification (PR #3254) addresses user frustration with image attachments on text-only models.
*   **Use Cases:** The migration of remote control to DSH (#3256) enables more seamless cross-device control, a highly requested use case for users managing AI assistants across desktop and mobile.

#### 8. Backlog Watch
*   **Long-unanswered PRs:** None identified as stale in the last 24h, given the high merge rate.
*   **Needs Maintainer Attention:**
    *   **[PR #3257](https://github.com/netease-youdao/LobsterAI/pull/3257):** Currently **OPEN**. This is the only open PR from today's batch. It adds a new model (MiniMax M3.1 Flash) to defaults. Maintainers should review this for inclusion in the next stable build.
    *   **[Issue Backlog]:** With 0 new issues today, the backlog remains static. Maintainers should monitor the transition of the "remote control" and "cloud sync" architectural changes to ensure they do not introduce new integration friction for existing users.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest
**Generated on:** 2026-12-01
**Project:** QwenPaw (agentscope-ai/QwenPaw)
**Total Stars/Activity:** [Data Context: High recent activity, 35 PRs in last 24h]

---

## 1. Today's Overview
CoPaw demonstrates intense development momentum entering December 2026. The project recorded **35 PRs updated in the last 24 hours** (25 open, 10 merged/closed), indicating an aggressive merge pace and likely a pre-release sprint. Seven issues were updated today, with six remaining open and one closed. Notably, three critical bugs reported today (#9004, #9005, #9002) involve plugin systems and model decision-making, while two significant feature PRs (#9008, #9009) focus on console and runtime localization. The absence of new releases suggests the team is stabilizing a rapid influx of changes rather than packaging a formal version.

## 2. Releases
**No new releases detected as of 2026-12-01.**
The lack of new releases alongside 35 updated PRs indicates an active development cycle focused on incremental improvements and bug fixes rather than a major version milestone. The most recent activity centers on patch-level refinements to the plugin system, console, and runtime integrations.

## 3. Project Progress
**Merged/Closed PRs Today (10 items):**
*   **Plugin System Stability:** PR #9001 and #9003 addressed plugin version conflicts and release artifacts, ensuring publishable plugins remain functional after unified releases.
*   **Console & UI Fixes:** PR #9000 resolved attachment preview rendering in steer messages, while PR #8982 fixed the "publish plugin" button functionality on Desktop (Tauri 2 shell).
*   **Code Mode & Execution:** PR #9006 specifically targeted the `_execution_toolkit` ContextVar hijacking bug (linked to Issue #8954), preventing stale toolkit contexts from dispatching to unrelated tools.
*   **Media & Video:** PRs #8932 and #8933 improved video memory segmentation logic and theme coercion, preventing crashes related to folded short-tail segments and null themes.
*   **Structured Output & Schema:** PRs #8911, #8915, and #8907 refined JSON schema handling and text block filtering in utility functions, improving robustness for constrained string fields and structured output extraction.

**Features Advanced:**
*   PR #9008 added an "Hourly" preset to the memory schedule picker, improving user workflow customization.
*   PR #9009 localized the protected execution contract for Chinese agents, enhancing accessibility for the primary user base.

## 4. Community Hot Topics
**Most Active Issues/PRs (by comment/reaction count):**

*   **Issue #9004** [Bug] Assistant replies consisting of a tool call with no accompanying text are sent to the channel as plain text instead of being executed
    *   *Comments: 1 | 👍: 0* | URL: [agentscope-ai/QwenPaw Issue #9004](https://github.com/agentscope-ai/QwenPaw/issues/9004)
    *   *Analysis:* A critical UX/functional bug where tool calls are stripped of execution context and rendered as plain text. This breaks agent autonomy and tool-using workflows entirely.

*   **Issue #9005** [Bug] Plugin hot-reload makes the plugin's tools unusable for the rest of the current turn
    *   *Comments: 1 | 👍: 0* | URL: [agentscope-ai/QwenPaw Issue #9005](https://github.com/agentscope-ai/QwenPaw/issues/9005)
    *   *Analysis:* Similar to #9004, this deals with the plugin lifecycle. Hot-reloading destroys tool availability mid-turn, forcing users to restart interactions.

*   **Issue #9002** [Bug] decision-model slot accepts any provider in the UI, but resolve_decision_model() hard-whitelists {typesafe, qwenpaw-local} — JEV silently degrades to fail-closed approvals
    *   *Comments: 1 | 👍: 0* | URL: [agentscope-ai/QwenPaw Issue #9002](https://github.com/agentscope-ai/QwenPaw/issues/9002)
    *   *Analysis:* A configuration integrity bug. Users can select any provider via the UI, but the backend resolver hard-locks to specific IDs, causing "JEV silently degrades to fail-closed approvals." This breaks custom provider setups.

*   **PR #9008** [size/S] feat(console): add an hourly memory schedule preset
    *   *Comments: undefined* | 👍: 0 | URL: [agentscope-ai/QwenPaw PR #9008](https://github.com/agentscope-ai/QwenPaw/pull/9008)
    *   *Analysis:* A usability enhancement addressing user workflow needs for finer-grained memory control.

*   **PR #9009** [size/S] feat(runtime): localize the protected execution contract for Chinese agents
    *   *Comments: undefined* | 👍: 0 | URL: [agentscope-ai/QwenPaw PR #9009](https://github.com/agentscope-ai/QwenPaw/pull/9009)
    *   *Analysis:* Directly addresses the linguistic needs of the project's primary demographic, localizing safety and execution contracts.

## 5. Bugs & Stability
**Critical Bugs Reported Today (Ranked by Severity):**

1.  **Issue #9004** (Severity: High) - Tool calls lost in reply. Tool calls with no text are sent as plain text. *No fix PR merged today, but PR #9006 addresses related ContextVar issues.*
2.  **Issue #9005** (Severity: High) - Plugin hot-reload kills tools for the rest of the turn. *Fixed by PR #9006 (merged).*
3.  **Issue #9002** (Severity: Medium-High) - Decision model provider whitelisting mismatch. UI allows any provider, but resolver rejects all but two hard-coded IDs, leading to silent failures (JEV).
4.  **Issue #8954** (Severity: Medium) - Subagent spawning leaks parent `_execution_toolkit`, causing `run_code` failures. *Actively being fixed via PR #9006.*

**Stability Note:** The volume of merged PRs today (10) suggests the maintainers are in a "fix-forward" mode, rapidly addressing the backlog of open issues. The high correlation between today's bugs (#9004, #9005) and today's fixes (#9006) indicates a focused effort on plugin and execution context reliability.

## 6. Feature Requests & Roadmap Signals
**User-Requested Features & Signals:**

*   **Webhook Integration** (Issue #338): A long-standing request (created 2026-03-02, updated today) to allow users to send messages to CoPaw and receive a key to query status later. This represents a fundamental integration need for connecting CoPaw to external software ecosystems.
*   **Memory Schedule Usability** (PR #9008): The addition of an "Hourly" preset shows the project responding to power-user demands for granular memory management.
*   **Plugin Theme Exposure** (PR #8787 - Under Review): Exposing semantic color roles to plugin themes (#8071 dependency) indicates a push toward deep customization of the UI/UX layer.

**Predicted Next Version Signals:** Given the volume of bug fixes and the two recent feature PRs (#9008, #9009), a minor version bump (e.g., 2.3.2 or 2.4.0) is likely once the current sprint of bug fixes stabilizes, potentially incorporating the webhook feature if Issue #338 is prioritized.

## 7. User Feedback Summary
**Real User Pain Points & Use Cases:**

*   **Plugin Ecosystem Fragility:** Users encounter breaking changes when hot-reloading plugins (#9005) or dealing with version conflicts during unified releases (#9001, #9003). The Tauri Desktop integration for plugin publishing (#8982) is currently non-functional, blocking distribution.
*   **Tool Execution Intermittency:** The "tool call as text" bug (#9004) and the `_execution_toolkit` leak (#8954 / #9006) represent significant reliability issues for users building agentic workflows that rely on `run_code` or custom tool dispatch.
*   **Provider Configuration Friction:** The whitelisting issue (#9002) frustrates users who configure custom providers via the UI, only to find them non-functional at runtime due to the hard-coded resolver logic.
*   **Positive Signals:** The active merge rate and the localization effort (#9009) suggest the team is attentive to the Chinese-speaking user base, which constitutes a large portion of the Qwen ecosystem.

## 8. Backlog Watch
**Long-Unanswered or Needs Maintainer Attention:**

*   **Issue #338** [Feature] Webhook functionality: Open since 2026-03-02 (274 days). With 10 comments and 1 👍, this is the oldest active feature request. It addresses a core integration gap (external communication) and has been pending for nearly a year despite being marked "good first issue." **Urgent attention needed** to unlock external workflows.
*   **Issue #8954** [Bug] Subagent toolkit leak: Created 2026-11-27, updated today. Currently has a fix PR (#9006) open, but the issue remains technically "open" until merged. This is a blocker for Code Mode users spawning subagents.
*   **Issue #8629** [Bug] Oversized historical image re-sent: Created 2026-11-08, updated today. Has 2 comments. While less critical than #9004, it involves media payload handling and potential infinite loops or quota exhaustion if not resolved.
*   **PR #8787** [Under Review, size/XXXL] Feature: Expose semantic colour roles to plugin themes. Created 2026-11-17. Despite being labeled "Under Review" and "XXXL" (extra large), it has seen no movement in the last two weeks. This is a significant API/UX expansion that could benefit from maintainer triage.

---
*End of Digest*

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

### 1. Today's Overview

The ZeroClaw project shows significant engineering activity as it approaches the end of 2026. In the last 24 hours, the team merged 15 closed PRs and updated 50 open ones, while addressing 4 new issues. The merge of PR #12828 ("ci(comment-hygiene): flag stale paths...") indicates ongoing efforts to clean up technical debt and improve developer tooling. However, the emergence of bugs like the `delegate` schema issue (#12666) and the Telegram context handling gaps (#12665) suggests the project is in a complex integration phase, balancing new feature delivery with core stability fixes. Overall, the project is healthy and active, with a clear focus on refining channel integration and runtime robustness.

### 2. Releases

No new releases were published today. The latest activity consists of internal refinements and bug fixes against the `master` branch. Given the volume of recent PRs focusing on channel integrations and runtime fixes, a release candidate or minor version bump (e.g., v0.9.1 or v0.10.0) is likely imminent once the current wave of stabilization is complete.

### 3. Project Progress

Today's merged PRs focused on stabilizing the runtime and refining channel interactions. Key advancements include:

*   **Runtime & Cron Stability:** PR #12511 ("fix(cron): keep polling while jobs run") resolved a critical scheduler bug where the slowest job in a batch would block all others, improving reliability for automated task execution.
*   **Cross-Agent SOP Fix:** PR #12060 fixed an issue where cross-agent Step Operators (SOP) discarded channel handles, ensuring that `send_via` shared channel maps are properly seeded.
*   **Telegram Enhancements:** Several PRs (#12371, #12404, #12346) advanced Telegram integration, specifically addressing edited message handling, document quoting, and unauthorized message notifications.
*   **Infrastructure Hygiene:** PR #12828 implemented a CI gate to flag stale paths and planning labels, improving codebase health and onboarding for new contributors.

### 4. Community Hot Topics

The most discussed items today reflect a mix of bug fixes and feature refinement:

*   **Bug: `delegate` argument dropping** (Issue #12666): This is the most commented issue today (7 comments). Users report that the `delegate` tool accepts unknown arguments and silently drops them despite a closed schema with `additionalProperties: false`. This represents a significant reliability and security concern, as it violates expected tool contract behavior.
*   **Feature: Retiring unreachable hardware registry** (Issue #12686): A cleanup initiative to remove the `zeroclaw_hardware::boot()` function and its associated legacy device layer, which builds a duplicate hardware system alongside the primary ZeroClaw registry.
*   **Feature: Removing hardware setup wizard** (Issue #12879): A follow-up cleanup PR created today to remove the `wizard::run_setup` interactive prompt and associated `datasheet` module from `zeroclaw-hardware` due to lack of callers.

### 5. Bugs & Stability

**Critical Bug:** Issue #12666 (`delegate` drops unknown arguments) is the primary stability concern. The bug describes a schema validation failure where the `delegate` tool advertises a strict set of properties but fails to error when unknown arguments are passed, effectively dropping data. This is rated S3 (minor) but impacts tool reliability.

**Other Stability:** Issue #12665 addresses a regression in `zeroclaw-providers` where recovered tool results from damaged envelopes still omit the `name` field, causing failures in Groq model replay. A fix PR exists but is blocked on the landing of PR #12188.

### 6. Feature Requests & Roadmap Signals

The PR activity signals a roadmap focused on **agent tooling** and **channel orchestration**. The recent spate of Telegram-related PRs (#12371, #12404, #12346) suggests a push to make ZeroClaw a more robust "swiss army knife" for diverse messaging platforms. The cleanup of the hardware registry (#12686, #12879) indicates a trend toward simplifying the architecture and removing "dead code" to focus on the core agent runtime. The introduction of `ChatRequest` builders (#12446) points toward making the API more programmable and flexible for defining tool usage and sampling.

### 7. User Feedback Summary

Users are currently grappling with two main pain points. First, there is frustration regarding the `delegate` tool's silent data dropping, which breaks expected tool chaining behavior. Second, there is active development around Telegram workflows; users are requesting better context preservation for voice/audio replies (#12197) and the ability for agents to process edited messages (#12371), indicating that ZeroClaw is being deployed in complex, real-time human-bot interaction scenarios where message integrity is paramount.

### 8. Backlog Watch

*   **Issue #12666** (delegate bug): Requires immediate maintainer attention to fix the schema validation logic.
*   **Issue #12665** (Groq replay): Blocked on PR #12188; maintainers need to merge the dependency PR to unblock this fix.
*   **PR #12197** (Telegram media captions): Open since November 2nd with no recent comment activity; may need a maintainer review or author action to proceed.
*   **PR #12828** (CI hygiene): Recently merged, but the backlog of "comment drift" it aimed to solve remains a watch point for code quality.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*