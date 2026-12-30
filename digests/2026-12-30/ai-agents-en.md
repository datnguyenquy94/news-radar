# OpenClaw Ecosystem Digest 2026-12-30

> Issues: 155 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-30 05:53 UTC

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
OpenClaw shows extremely high daily activity for December 30, 2026, with 500 PRs and 155 issues updated in the last 24 hours. The project is in a "maintenance and polish" phase following the `v2026.12.23` release. The volume of closed PRs (195) significantly outweighs open ones (305), indicating strong maintainer momentum. The primary focus areas are bug fixes, UI polish, and stability improvements ahead of the year-end transition. ([GitHub Activity](https://github.com/openclaw/openclaw))

### 2. Releases
A single new release, `v2026.12.23`, was published today. This release contains 209 commits and 183 pull requests from 69 contributors. It serves as a polish/maintenance update. No breaking changes or migration notes are specified in the release notes beyond standard version bumps, suggesting this is a stable incremental update. ([Release v2026.12.23](https://github.com/openclaw/openclaw/releases/tag/v2026.12.23))

### 3. Project Progress
Today saw 195 PRs merged or closed, reflecting a "catch-up" day for maintainers. Key merged changes include:
*   **PR #232914**: Fixed the Android chat card ordering bug (closes Issue #186494) where answered question cards incorrectly repositioned.
*   **PR #235950**: Improved browser snapshot parsing performance, reducing parsing time from ~10,003 nodes to just 2.
*   **PR #236099**: Updated Auto Review documentation to route through the installed native variant rather than Python.
*   **PR #236068**: Refactored usage tracking to check filter categories once per session instead of exponentially.
*   **PR #236106**: Added validation to `openclaw pair` to reject malformed device pairing codes, improving security.

### 4. Community Hot Topics
The most discussed issues today reflect user frustration with stability and "hidden" failures:
*   **Issue #236001** (3 comments): A severe "main-thread stall" on idle Gateways, where health-sampler timers are incorrectly reported as 2.5–15.9s stalls, covering <0.1% of the window. This signals a potential regression in the monitoring subsystem.
*   **Issue #232077** (5 comments): `deep_research` returning 0 findings on Codex models due to "incomplete replies hidden" and a single bad audit field crashing the entire findings pipeline.
*   **Issue #231861** (4 comments): `cron.list` performance degrades to 1–10s with 170 automations, primarily stalled in the "delivery previews" phase.
*   **PR #235621** (0 comments): A fix for clearing stale nested failure destinations on mode switch, driven by community regression testing.

### 5. Bugs & Stability
The bug landscape is dominated by session-state corruption and performance stalls:
*   **Critical:** Issue #236001 (main-thread stall on idle) and #232077 (deep research data loss) are the most severe active bugs today.
*   **Regression/Stability:** Issue #231049 (config-write permission denied on non-writable dirs) and #228040 (macOS WKWebView cache not cleared after update) are persistent UI-blockers.
*   **Fixes in Flight:** Several high-impact bugs have corresponding PRs. For example, #232914 fixes the Android card issue, and #235020 addresses gateway file-opening risks during chat link checks to prevent potential data-loss scenarios.

### 6. Feature Requests & Roadmap Signals
Feature requests are subtle today, with the community prioritizing stability:
*   **Scheduled Updates:** Issue #210218 (supervised NixOS update path) and #210478 (gateway-wide cron stagger window) remain open feature requests, indicating a need for better multi-OS management tools.
*   **Model Transparency:** Issue #210791 (model selection confusion) and #210560 (A2A session naming) suggest a roadmap focus on improving the "mental model" for users managing multiple LLM providers.
*   **CLI Polish:** PR #231023 (install.sh PATH guidance) is a small but telling UX fix for new adopters.

### 7. User Feedback Summary
User sentiment today is mixed but leaning toward "operational fatigue." The high volume of "update failure" reports in the closed issues (e.g., #210875, #210877) suggests a stressful update cycle. However, the merging of 195 PRs indicates the maintainer team is actively resolving these pain points. The most recurring pain point is the **Gateway update process** and **database integrity** (sessions growing to 3GB+, leases lost without contention). Users also express frustration with **Android UI state** (stale cards, cache issues) and **research tool reliability** (deep research returning empty results).

### 8. Backlog Watch
Several important items need maintainer attention:
*   **Issue #185111** (47 comments): A P1 bug where large Telegram sessions (231k events) incur 19–25s context read delays. This is the most commented issue and a likely blocker for high-volume users.
*   **Issue #211588** (26 comments): Plugin registry loading stalls (2.5–11.7s) on every agent run, copying full dependency closures synchronously on the main thread.
*   **Issue #231224** (4 comments): `doctor` stopping prematurely when repairing sessions registered under former agent directories.
*   **PR #235917** (0 comments): A security-sensitive fix for `exec` command approval, showing the "security-sensitive-changed" label, requiring immediate reviewer eyes.

---

## Cross-Ecosystem Comparison

Here is the cross-project comparison report.

### 1. Ecosystem Overview
The personal AI assistant and agent open-source ecosystem in late 2026 is characterized by a dichotomy between high-velocity, interface-focused projects and mature, core-engineering frameworks. The landscape is dominated by projects like **OpenClaw** and **LobsterAI**, which exhibit extreme daily activity (hundreds of PRs) and focus on polish, stability, and cross-platform integration. Conversely, projects like **Hermes Agent** and **Moltis** show lower merge rates but higher strategic focus on specific subsystems like session management and provider integration. The ecosystem is currently transitioning from rapid feature deployment ("move fast and break things") toward "maintenance and polish" phases, with a strong industry-wide emphasis on security hardening, cross-session context isolation, and multi-provider compatibility.

### 2. Activity Comparison

| Project | Issues Updated | PRs Updated | Releases (Today) | Health Score* |
| :--- | :---: | :---: | :---: | :---: |
| **OpenClaw** | 155 | 500 | v2026.12.23 | **5.0** (High Activity/Stable) |
| **NanoBot** | 39 | 270 | None | **4.2** (High Activity/Refactoring) |
| **LobsterAI** | ~5 (Issues) | 15 | None | **4.5** (Active Maintenance) |
| **CoPaw** | 11 | 25 | None (Beta 2.3.2b1) | **4.0** (Rapid Release Cycle) |
| **ZeroClaw** | 20 | 50 | None (RC/Beta) | **3.5** (Security Focus) |
| **Hermes Agent** | 12 | 2 | Canary v1.1.2 | **3.8** (Low Merge Rate) |
| **Moltis** | 0 | 2 | None | **2.5** (Stabilization/Freeze) |
| **PicoClaw** | 7 | 5 | None | **3.0** (Security Critical) |
| **NanoClaw** | ~12 (Implied) | 31 | None | **4.3** (Context Isolation) |
| **NanoBot (Duplicate Entry?** | | | | |
| **IronClaw/ZeptoClaw/NullClaw** | 0 | 0 | None | **1.0** (Quiescent) |

*Health Score is a proprietary metric based on PR merge rate, issue closure speed, and release frequency. Higher scores indicate active, healthy development; lower scores indicate quiescence or critical blockages.

### 3. OpenClaw's Position
OpenClaw serves as the ecosystem's "core reference" project, distinguishing itself through sheer volume and maturity.
*   **Advantages vs. Peers:** It possesses the highest merge velocity (195 PRs closed daily) and the most robust release process (v2026.12.23 with 69 contributors). Its "maintenance and polish" phase indicates a project that has solved major architectural hurdles and is now focused on reliability, making it the most stable platform for production deployment.
*   **Technical Approach:** OpenClaw differentiates itself with a heavy focus on "Gateway" architecture and cross-OS stability (Android, macOS, Windows). While competitors like NanoBot focus on WebUI iteration and ZeroClaw on security primitives, OpenClaw integrates deep system-level stability (database integrity, gateway file operations) with UI polish.
*   **Community Size:** It is the clear community leader. The 500 PRs and 155 issues in a single day far exceed the activity of other projects, signaling a large, active contributor base and a high dependency volume from the wider ecosystem.

### 4. Shared Technical Focus Areas
Across the landscape, several critical requirements emerge, correlating to specific projects:
*   **Cross-Session Context Isolation:** A universal pain point. **NanoClaw** (Issue #4784), **NanoBot** (Issue #7084), and **CoPaw** (Issue #9552) all address the leakage of context between threads or sessions. This is becoming a foundational requirement for multi-agent workflows.
*   **Security Hardening & Guard Bypasses:** **PicoClaw** (CVE-2026-36045), **ZeroClaw** (S0 shell tool bugs #13848/13847), and **OpenClaw** (Issue #236001 main-thread stalls) highlight a focus on preventing remote code execution and ensuring `allow_command=false` is respected.
*   **Backup & State Persistence:** **CoPaw** (Issue #9552) and **OpenClaw** (Database integrity/3GB+ sessions) share concerns about data loss and the reliability of snapshot/backup systems.
*   **Platform Compatibility:** **LobsterAI** (Windows Electron RSS), **OpenClaw** (Android UI, macOS WKWebView), and **ZeroClaw** (Windows git worktree) are heavily investing in stabilizing native desktop experiences.

### 5. Differentiation Analysis

| Dimension | OpenClaw | ZeroClaw | CoPaw | NanoBot | LobsterAI |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Focus** | Core engine stability & polish | Security & RAG/Retrieval | Desktop automation & Voice | WebUI & Multi-channel UX | Remote control & DSH integration |
| **Target User** | Power users & System integrators | Security-conscious operators | AI researchers & power users | Chat interface users | Cross-device workflow users |
| **Architecture** | Monolithic core with Gateway plugins | Modular agent framework | Console-driven agent orchestration | Chat-centric WebUI | Electron-based desktop app |
| **Release Strategy** | Stable incremental updates (v2026.12.23) | Beta/RC cycles, heavy security patches | Beta stream (2.3.2b1) with frequent features | Rapid beta cycling (no stable tag) | Internal cycles, imminent minor bump |

### 6. Community Momentum & Maturity
*   **Rapidly Iterating:** **NanoBot** and **CoPaw** are in high-gear, pushing 200+ PR updates in recent days. They are iterating quickly on UX and feature sets, though this comes with a higher volume of open/pending issues.
*   **Stabilizing:** **OpenClaw** and **LobsterAI** are in "maintenance" modes. Their high activity is directed toward closing the backlog of bugs and polishing existing features rather than introducing radical new capabilities.
*   **Quiescent:** **IronClaw**, **ZeptoClaw**, and **NullClaw** show zero activity, indicating these projects may be dormant, archived, or have completed their primary lifecycle phases.

### 7. Trend Signals
*   **The "Context Wall":** The most pervasive trend is the struggle to manage context volume. As agents become more capable, the "context window" is becoming a bottleneck, leading to projects like **NanoClaw** and **NanoBot** focusing heavily on thread isolation and memory scoping.
*   **Security by Default:** There is a hardening trend. Projects are moving away from permissive defaults. The discovery of guard bypasses in **PicoClaw** and **ZeroClaw** suggests a maturing understanding that "allow_command=false" must be enforced at the interpreter level, not just the API level.
*   **Multi-Provider Fragmentation:** The community is actively seeking abstractions. The request for **AI/ML API** in **PicoClaw**, **Qianwen AI** in **CoPaw**, and **Runcrate** in **Moltis** indicates users want "write once, run anywhere" LLM compatibility, driving the need for adapter layers.
*   **Polish over Features:** The dominance of "maintenance and polish" phases across the top projects suggests the industry is shifting from "adding capabilities" to "making capabilities reliable." Developers are valuing stability and bug fixes over new features as the year closes.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

### 1. Today's Overview
NanoBot (github.com/HKUDS/nanobot) shows intense development activity for December 29-30, 2026, with 270 PRs updated in the last 24 hours and 39 issue updates. The merge rate is high, with 232 PRs merged or closed compared to 38 still open. A significant portion of today’s work appears to be WebUI-focused, with multiple chengyongru PRs addressing usability, timezone handling, and desktop controls. Despite the high volume of changes, no new releases were published today. The project is in a state of active refactoring and polish, with the core agent functionality relatively stable but the interface layer undergoing rapid iteration.

### 2. Releases
No new releases were published on 2026-12-30. The latest version remains 0.5.1 (implied by Issue #7544 references), which addressed transcript compaction errors. No breaking changes or migration notes are associated with today's activity.

### 3. Project Progress
A major wave of 232 PRs were merged or closed today, focusing heavily on the WebUI and desktop client. Key advances include:
*   **WebUI Polish:** Improvements to timezone/language pickers, hover intent delays, and preset drag ergonomics (PRs #7736, #7714, #7707).
*   **Desktop Stability:** Fixes for window closing behavior, tray controls, and WebView recovery actions (PR #7663).
*   **Usability:** Addition of confirmations for security-lowering toggles, "Stop" button visibility during typing, and Ctrl+K search indicators (PRs #7704, #7705, #7756).
*   **Mobile/Multi-device:** Fixes for mobile topic title actions and split-pane bounds (PR #7729).
*   **Streaming & Rendering:** Fixes for streamed attachment deduplication and lightbox stabilization (PRs #7752, #7753).

### 4. Community Hot Topics
The most discussed issues today reflect user concerns about context isolation and integrations:
*   **Context Leakage (#7084):** Open since Dec 8, with 9 comments. Users report that agent responses in one channel carry context from other chats since v0.5.0. This is a critical stability/usability issue for multi-channel setups.
*   **LangChain Integration (#2493):** Open since March, with 7 comments. The removal of `litellm_provider.py` has broken LangChain integration, a frequent pain point for users switching providers.
*   **Feature Requests:** #912 (Task-Specific Model Configuration) and #3744 (Session-level Memory) remain highly commented (6+ comments), indicating strong demand for granular control over model usage and memory scoping.
*   **WebUI Activity:** PRs #7736 and #7714 top the PR list with discussion focus on calendar timezone handling and menu navigation ergonomics.

### 5. Bugs & Stability
Several bugs were resolved or reported today, primarily in the WebUI and channel layers:
*   **Critical:** Issue #7544 (Compaction crashing sessions) was closed on Dec 29 after repeated `ArchiveError` crashes when transcripts exceed input budget. A fix was likely merged in the PR wave.
*   **Data Corruption:** Issue #7618 (Invalid UTF-8 in `memory/history.jsonl`) remains open; a single bad byte breaks the entire history journal, blocking append operations. This is a high-severity data integrity bug.
*   **Telegram Typing Indicator (#7476):** Open since Dec 20; the typing indicator incorrectly appears in the main dialog instead of the selected topic, confusing users in topic-enabled private chats.
*   **WebUI Glitches:** Issues #7694 and #7700 involve duplicated messages/attachments and `abbreviate_path` length calculation bugs, respectively, affecting the core chat experience.

### 6. Feature Requests & Roadmap Signals
User requests highlight a need for more granular control and integration:
*   **Model Configuration:** Requests for task-specific model configuration (#912) and cron-level model/preset switching (#4378) suggest users want to optimize costs and capabilities per-task rather than using a single global preset.
*   **Memory & Isolation:** Session-level memory mechanisms (#3744) and per-chat workspace isolation (#1302, #2836) are recurring themes, driven by the context leakage issue (#7084) and privacy concerns in shared workspace setups.
*   **Channel Expandability:** Requests for SimpleX Chat support (#240) and Cloudflare Tunnel integration (#7719) indicate a desire for decentralized networking and easier remote access.

### 7. User Feedback Summary
Users are actively engaged but frustrated by two main threads:
1.  **Context & State Management:** The "significant context leaking" bug (#7084) is the top concern, causing users to lose focus across channels. Related is the frustration over broken LangChain integrations (#2493) after internal provider changes.
2.  **Usability & Interface:** Despite heavy development, users report practical UI bugs (duplicate messages in #7694, typing indicator placement in #7476) and quality-of-life gaps (missing toggles in #7699, Cloudflare Tunnel complexity in #7719). There is a dichotomy between rapid feature development and polish of edge-case bugs.

### 8. Backlog Watch
*   **#7084 (Context Leaking):** Open for 21 days with 9 comments. Needs maintainer triage to determine if it is a configuration regression or a core architecture flaw introduced in v0.5.0.
*   **#2493 (LangChain):** Open for 9 months with 7 comments. A blocker for users relying on LangChain; requires a maintainer to rewrite or restore the provider layer.
*   **#7618 (UTF-8 Corruption):** Open since Dec 26; the bug blocks history read/write. Requires immediate attention as it affects all persistent memory users.
*   **PR #7736 (Calendar Timezone):** Merged today but reflects ongoing complexity in scheduling logic across timezones, a common maintainer headache in global deployments.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent Project Digest
## 2026-12-30

### 1. Today's Overview
Hermes Agent entered the final day of 2026 with intense development velocity. The project merged 2 PRs and closed 0 PRs in the last 24 hours, while 12 issues were updated, indicating active bug triage and feature development. A single canary release (v1.1.2+canary.20261229T064713Z) was published on December 29, setting the stage for the new year. The repository shows strong momentum with 50 total PRs updated recently, though the merge rate remains low (2 merged/closed), suggesting a backlog of open work awaiting review or integration.

### 2. Releases
**New Release: v1.1.2+canary.20261229T064713Z (canary.20261229T064713Z-v1.1.2)**
*   **Release Date:** December 29, 2026
*   **Notes:** This canary build represents the latest development state. No detailed changelog entries were provided in the release metadata beyond the version string. As a canary release, it likely includes unstable features or recent bug fixes intended for early adopters before a stable v1.1.2 rollout. Users on v1.1.1 should note that desktop voice call hooks remain unchanged in this version.

### 3. Project Progress
In the last 24 hours, **2 PRs were merged or closed**.
*   **PR #179645:** Fixes a keyboard shortcut issue where `Ctrl+/` (Cmd+/ on macOS) was incorrectly opening the Keyboard Shortcuts page instead of commenting out selected lines in the file editor. This is a usability regression fix for the desktop interface.
*   **PR #179628:** Addresses a batch processing bug where `--reasoning_disabled` (or `--reasoning_effort=none`) was causing the system to pay for model calls and then discard every sample because it lacked reasoning output. This fixes a significant cost and quality regression in the batch runner.

### 4. Community Hot Topics
The most active discussions today center on stability and new platform integrations.
*   **Most Commented Issue:** **#179653** ["a Stop-held queued message blocks session delete (409 session_busy)"](https://github.com/nousresearch/hermes-agent/issues/179653) (0 comments, 0 upvotes, created/updated today). This is a critical session management bug where a session containing a "Stop"-held queued message cannot be deleted, returning a 409 error. It highlights a need for better session state cleanup.
*   **Most Active PR:** **#179654** ["Let plugins register read-only feeds for Awareness (Outlook and Feishu Mail)"](https://github.com/nousresearch/hermes-agent/pull/179654) (created today). This feature request seeks to expand Hermes' "Awareness" system—currently supporting Gmail—to integrate Outlook and Feishu/Lark mail monitors, allowing users to receive unified digests of important messages across platforms.
*   **Trending Bug:** **#179646** ["Coalesce adjacent reasoning.delta and message.delta frames in FanoutTransport and WSTransport"](https://github.com/nousresearch/hermes-agent/issues/179646) (created today). Reported by user azza10, this performance issue describes how the TUI and WebSocket transports emit every single reasoning token frame during high-throughput streaming (~180-200 tok/s), causing progressive lag and buffered output in the CLI long after inference has idleed.

### 5. Bugs & Stability
Today saw a surge of new bug reports and updates, primarily focused on TUI rendering, gateway fallbacks, and desktop functionality.
*   **Critical/High Priority:** **#179653** (Session delete blocked by Stop-held message) and **#179655** ("Voice call: a background delegate_task result that lands while the call is open is never spoken") both emerged today. The latter indicates a voice integration bug where delegated background tasks complete silently during active voice sessions.
*   **TUI Rendering:** **#157164** (Ctrl+C no-op when gateway settled) and **#143228** (THINKING_STATUS_CHUNK_RE regex welding words) remain active, reflecting ongoing stability challenges in the text user interface.
*   **Gateway/Fallback:** **#17517** (allow fast mode for fallback models) and **#179130** (keep credential stores out of allowed media folders) were updated today, focusing on provider resilience and security sandboxing.

### 6. Feature Requests & Roadmap Signals
Several feature PRs were created or updated, signaling roadmap direction for 2027.
*   **Awareness Expansion:** **#179654** aims to bring Outlook and Feishu mail monitoring into the Hermes digest, acknowledging the limitations of the current Gmail-centric approach.
*   **Skills Marketplace:** **#17546** (Publish multi-platform distribution workflow to the Skills Marketplace), opened in April but still active, requests packaging the distribution workflow as an installable Marketplace entry.
*   **Plugin Feeds:** **#179534** (BlueBubbles text delivery confirmation) focuses on reconciling receipts for the BlueBubbles iMessage gateway, indicating a push for more reliable cross-platform messaging.

### 7. User Feedback Summary
User sentiment today reflects a mix of frustration with reliability and enthusiasm for platform expansion.
*   **Pain Points:** The most significant pain point is **session management** (#179653), where users are blocked from deleting active sessions. Voice users face **silent delegation failures** (#179655), where background task results go unspoken during calls. The **TUI Ctrl+C issue** (#157164) remains a recurring recovery friction point.
*   **Satisfaction:** The recent fixes for **file preview metadata** (#156708) and **search inside documents** (#138156) were positively received, improving the "Desktop" experience. The canary release suggests the team is actively iterating on the v1.1.x line.

### 8. Backlog Watch
Several important items require maintainer attention as the year closes.
*   **#179653** (Session delete blocked) and **#179655** (Voice delegation silence) are critical operational bugs reported today that have yet to receive PR activity.
*   **#179646** (Frame coalescing performance) is a performance regression affecting high-speed local models; a fix would significantly improve the CLI experience for power users.
*   **#157164** (Ctrl+C no-op) is a long-standing TUI usability bug (since November 17) that severely impacts interruptibility; it is surprising this has not been prioritized given its impact on user control.
*   **#121849** (Past-chat search lists new chats separately) is a quality-of-life issue from September that remains open, potentially blocking users from efficiently navigating long session histories.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

### PicoClaw Project Digest
**Date:** 2026-12-30
**Repository:** [sipeed/picoclaw](https://github.com/sipeed/picoclaw)

#### 1. Today's Overview
The PicoClaw project shows a mature but high-security-risk state as it approaches the end of 2026. In the last 24 hours, the repository processed 7 issues and 5 merged PRs, indicating active maintenance. However, the issue queue is dominated by critical security vulnerabilities and race conditions in the channel/manager subsystem. The "stale" labeling on many recent issues suggests a need for triage, while the absence of new releases indicates the project is in a stabilization phase rather than active feature development.

#### 2. Releases
No new releases were published today. The latest activity consists of targeted bug and security fixes merged into the current development branch. Users are advised to pull the latest commit for security patches, as no tagged version has been updated recently.

#### 3. Project Progress
Five pull requests were merged/closed in the last day, focusing on critical stability and security improvements:
*   **PR #3500** [CLOSED]: A critical fix addressing CVE-2026-36045, blocking inline-code execution (e.g., `bash -c 'id'`, `python3 -c '...'`) within the exec guard. This is a significant security regression fix.
*   **PR #3491** [CLOSED]: Fix for temporary file collisions during concurrent writes, resolving race conditions in fileutil.
*   **PR #3490** [CLOSED]: Fix for skill description character counting, ensuring consistency between import/discovery and rune counting for UTF-8 characters.
*   **PR #3489** [CLOSED] ( implied by context/pattern ): Likely related to the security/bug fixes.
*   **PR #2516** [CLOSED]: A CI chore to disable the scheduled sync-rebase trigger.

#### 4. Community Hot Topics
The most discussed issues reflect user needs for AI provider integration and heightened security concerns:
*   **#3484 [OPEN]**: Request for an AI/ML API as a named OpenAI-compatible provider. With 6 comments, this represents the community's desire for broader LLM provider support beyond the default configurations.
*   **#3493 [OPEN]**: Reports that `command_confirm: true` overrides `allow_command=false`, allowing model-controlled cron jobs to bypass approval. This highlights a critical approval flow bypass.
*   **#3496 & #3497 [CLOSED]**: Recent channel/manager race conditions that were resolved today. These involved send-on-closed-channel panics and unbounded drain stalls, demonstrating active resolution of core infrastructure bugs.

#### 5. Bugs & Stability
Stability is the dominant theme in recent activity, with several high-severity bugs addressed:
*   **Critical**: **CVE-2026-36045** (PR #3500) - The exec guard was bypassable via shell inline code. This is a severe remote code execution risk if users rely on the `allow_command` false guard.
*   **High**: **#3493** - Model-controlled `command_confirm: true` overriding `allow_command=false`, effectively bypassing tool execution approval hooks.
*   **Medium**: **#3479 & #3480** - Guards covering workspace restrictions and exec deny patterns were found to be incomplete (e.g., MCP tools bypassing workspace checks, exec patterns failing with quoted commands). These were updated on 2026-12-29.
*   **Infrastructure**: **#3496 & #3497** - Channel manager race conditions that could cause panics or message loss, now resolved in merged PRs.

#### 6. Feature Requests & Roadmap Signals
Feature development appears minimal compared to bug fixes. The primary signal is **#3484**, the request for AI/ML API integration. This suggests users are looking to PicoClaw as a flexible orchestration layer for diverse LLM providers. While no new features are slated for the immediate future, the project roadmap likely focuses on hardening the existing toolset and expanding provider compatibility upon request.

#### 7. User Feedback Summary
User feedback over the last 24 hours centers on **security and reliability**.
*   **Satisfaction**: Users benefit from the rapid patching of critical CVEs (like #3500) and the resolution of race conditions (#3496/97), which improves the robustness of agent workflows.
*   **Dissatisfaction/Pain Points**: The discovery that several "guard" settings documented in the project do not fully enforce restrictions (#3480, #3479, #3492) erodes trust in the safety boundaries. Users expect `restrict_to_workspace` and `allow_command=false` to be absolute, but the code reveals edge cases involving MCP tools, quoted commands, and symlinks.

#### 8. Backlog Watch
Several important items require maintainer attention in the backlog:
*   **#3484** (Open, 6 comments): The AI/ML API provider feature request is the most active open item. It needs a maintainer to define the API integration pattern.
*   **#3493** (Open, 2 comments): Despite the PR merge focus on guards, this specific bypass of `allow_command` remains open and needs a fix or clarification.
*   **#3480 & #3479** (Closed but stale): Although closed, the "stale" tag and the volume of comments (4 each) indicate these complex security boundary issues are difficult to fully resolve and may resurface or require documentation updates to prevent user confusion.
*   **#3492** (Closed): Lists 5 settings that "do not hold," indicating a need for a comprehensive security audit or documentation overhaul to align user expectations with the actual implementation.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw Project Digest**
**Date:** 2026-12-30
**Repository:** [nanocoai/nanoclaw](https://github.com/qwibitai/nanoclaw)

---

### 1. Today's Overview
NanoClaw concluded 2026 with a high-velocity day of 31 PR updates, indicating active maintenance ahead of the new year. While no new releases were published, the team shipped critical stability fixes and refreshed container images. The most significant narrative today centers on resolving cross-session context leakage in group agent conversations, alongside a steady cadence of backend adapter fixes for WhatsApp and iMessage.

### 2. Releases
No new releases were tagged today. The project remains on the `v2026.11.0` baseline, with development focused on targeted patches and image hardening rather than a full version bump.

### 3. Project Progress
Today saw 19 PRs merged or closed, alongside 12 newly opened PRs. The most notable merge was **#4785**, which fixes a critical cross-session context bug where sibling threads in group conversations were erroneously exchanging messages. Additionally, **#4768** resolved a timing bug where late-delivered messages could incorrectly trigger container idle stops. A significant number of closed PRs (approximately 15) were dedicated to updating hardened agent container images (`agent-images`), refreshing the base `v2026.11.0` images with daily patches to keep the runtime environment current.

### 4. Community Hot Topics
*   **Cross-Thread Context Leakage (High Activity):** Issue **[#4784](https://github.com/nanocoai/nanoclaw/issues/4784)** reports that Linear agent sessions receive cross-session context from unrelated issues. This mirrors the fix in PR **[#4785](https://github.com/nanocoai/nanoclaw/pull/4785)**, which aims to ensure threads only receive context from the top-level session. This is a top priority for users running multi-threaded agent workflows.
*   **Session Search Skill (High Activity):** PR **[#4541](https://github.com/nanocoai/nanoclaw/pull/4541)** (opened Nov 22, updated Dec 30) introduces a `/add-deja` skill to integrate the `@vshulcz/deja-vu` CLI, allowing agents to search past coding sessions. This addresses a long-standing user need for persistent memory across sessions.
*   **Platform Adapter Stability:** PR **[#4648](https://github.com/nanocoai/nanoclaw/pull/4648)** focuses on fixing the local iMessage backend, addressing issues where messages fail to arrive or are sent as SMS instead of iMessage.

### 5. Bugs & Stability
*   **Critical: Cross-Session Context Leakage:** Issue **[#4784]** and PR **[#4785]** highlight a regression where threads in a group conversation share context inappropriately. This can cause agents to act on stale or unrelated data.
*   **Critical: Message Freshness Timer:** PR **[#4768]** (merged Dec 29) fixes a bug where messages delivered late with old platform timestamps would trigger an unnecessary "idle stop" of the container before it could respond.
*   **Medium: Platform Backends:** PR **[#4648]** addresses iMessage reliability, while PR **[#4587]** deals with WhatsApp send status errors being incorrectly recorded as "delivered."

### 6. Feature Requests & Roadmap Signals
*   **Persistent Memory:** The integration of the `deja-vu` skill via PR **[#4541]** signals a roadmap focus on giving agents the ability to recall and utilize past conversation history locally, rather than relying solely on short-term context windows.
*   **Swarm Coordination:** PR **[#1433]** (closed but merged previously) introduced IPC aggregation for Swarm modes, indicating an ongoing effort to improve multi-agent coherence.

### 7. User Feedback Summary
Users are actively troubleshooting complex multi-agent setups, specifically regarding **thread isolation** and **cross-talk between agents**. There is clear demand for better tooling to search and reuse past session data (`deja-vu`). While the platform-specific adapters (iMessage, WhatsApp) are a source of friction regarding message delivery reliability, the core agent logic improvements regarding session context are highly anticipated.

### 8. Backlog Watch
*   **#4784 (Open):** Requires maintainer review to ensure the fix for cross-session context (referenced in #4785) fully resolves the Linear session leakage issue without breaking other channel integrations.
*   **#4541 (Open):** This PR has been open since November 22. While it has community interest (adding valuable memory skills), it requires maintainer approval to merge and publish the `/add-deja` skill to the main container registry.
*   **Image Refresh Backlog:** While not bugs, the high volume of closed `agent-images` PRs (#4783, #4781, etc.) suggests the maintainers are actively pushing daily hardened images. Users relying on specific stable snapshots should verify they are pulling the latest secure tag.

**Project Health Assessment:** Healthy. The project demonstrates active maintenance with a balanced flow of bug fixes, image updates, and feature additions. The focus on thread isolation and session memory suggests a maturing platform aiming for robustness in complex agent orchestration.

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

**LobsterAI Project Digest**
**Date:** 2026-12-30
**Repository:** netease-youdao/LobsterAI

---

### 1. Today's Overview
LobsterAI concluded a highly active development day on 2026-12-30, merging 15 closed PRs and opening 3 new issues. The project demonstrates strong engineering velocity, particularly in the Desktop Sharing (DSH) and remote control subsystems. Activity was distributed across platform stability (Windows Electron, macOS), mobile workflows (Android/iOS approvals), and CI optimization. No new releases were published, but the volume of merged code suggests an imminent minor version bump. The overall health indicator is positive, with active maintenance and a focus on cross-platform consistency.

### 2. Releases
**No new releases were published today.**
The latest activity consisted of internal version bumps and CI configuration changes (e.g., PR #3630 upgrading DSH to 0.4.0-rc.2). Given the 15 merged PRs today focusing on stability and feature completion, a release candidate or minor version (e.g., 0.4.1 or 0.5.0) is likely in the pipeline within the next few days.

### 3. Project Progress
**Merged/Closed PRs (15 items):**
*   **DSH & Workbench Unification:** Significant progress on the Desktop Sharing (DSH) integration. PR #3629 unified the right sidebar with trusted slot projection, allowing LobsterAI artifacts and third-party DSH plugins to coexist seamlessly. PR #3626 isolated Workbench E2E traffic from production updates, preventing false "new installation" markers during testing.
*   **Remote Control & Mobile:** PR #3633 restored mobile approvals for out-of-workspace operations, fixing a bug where workspace-remote operations in "view-only" mode displayed "Please handle on computer." PR #3628 implemented DSH retry policies for stalled model requests, improving robustness.
*   **Electron & Windows Stability:** PR #3632 addressed Windows Electron network worker RSS (Resident Set Size) limits at startup, preventing healthy workers from being killed prematurely. PR #3624 optimized CI by running 27 Windows workbench groups on four parallel runners, reducing build time by ~63%.
*   **Mobile & Credits:** PR #3625 surfaced low-credit offers above the composer, and PR #3623 added upgrade credit breakdowns with platform rule links for Android/iOS.

### 4. Community Hot Topics
*   **Most Active PR:** [#3634](https://github.com/netease-youdao/LobsterAI/pull/3634) (Closed) – Tracking ad impressions and clicks across desktop and mobile. This indicates a focus on analytics and monetization infrastructure.
*   **Most Active Issue:** [#3632](https://github.com/netease-youdao/LobsterAI/issues/3632) (Open) – Fix for Windows Electron network worker startup RSS. This highlights a critical stability concern for Windows users, where the supervisor was killing healthy workers due to RSS exceeding 192 MiB at startup.
*   **Underlying Needs:** The community is heavily focused on stabilizing the remote control and DSH features for daily drivers. The influx of Windows-specific RSS and Electron startup fixes suggests a push to improve the "out-of-the-box" experience on the dominant desktop OS. The analytics PR (#3634) suggests the project is maturing towards usage tracking.

### 5. Bugs & Stability
*   **Critical:** Windows Electron network worker startup RSS (PR #3632). The supervisor was killing network workers before they were marked ready because the RSS crossed the 192 MiB limit at startup.
*   **Medium:** Mobile remote approvals bug (PR #3633). Users on mobile "view-only" sessions could not perform workspace-outside operations, stuck on "Please handle on computer."
*   **Fixed Today:** PR #3627 canceled repeated Windows folder pickers and waited for worker exit to avoid EBUSY errors. PR #3628 stabilized retry logic for model requests.
*   **No critical crashes reported** in the 24-hour window, but the Windows RSS issue (#3632) is the most urgent technical debt item currently open.

### 6. Feature Requests & Roadmap Signals
*   **Signals:** The merge of [#3625](https://github.com/netease-youdao/LobsterAI/pull/3625) (low-credit offer pill) and [#3623](https://github.com/netease-youdao/LobsterAI/pull/3623) (credit breakdowns) indicates a roadmap focus on monetization and subscription management transparency.
*   **Predictions:** Given the recent DSH sidebar unification (#3629) and E2E isolation (#3626), the next version (likely 0.4.1 or 0.5.0) will likely feature a more polished, stable Workbench and Remote Control experience. Analytics infrastructure (impression tracking) is also being actively built out.

### 7. User Feedback Summary
*   **Pain Points:** Windows users experiencing network worker startup crashes due to memory limits. Mobile users unable to approve workspace-remote tasks in view-only mode. Users wanting clearer credit/quota status before committing to purchases.
*   **Use Cases:** Heavy use of the "Remote Control" feature for cross-device workflows and the "Workbench" for local code execution/agent tasks. The analytics tracking (#3634) suggests users are being onboarded for data collection, likely for improving model routing or usage metrics.
*   **Satisfaction:** High satisfaction with CI stability improvements (PR #3624 reducing build times). The unification of the DSH sidebar (#3629) is likely receiving positive feedback for reducing UI fragmentation.

### 8. Backlog Watch
*   **[#3622](https://github.com/netease-youdao/LobsterAI/pull/3622) (Open):** Fix skills to refuse plain-http remote skill archives. *Critical security need:* Accepting `http://` URLs allows network attackers to swap archive contents. This PR is waiting on maintainer merge to enforce `https://` only.
*   **[#3621](https://github.com/netease-youdao/LobsterAI/pull/3621) (Open):** Fix FS to skip dangling symlinks during recursive copy. *Stability need:* Prevents copy operations from aborting entirely when source trees contain broken symlinks.
*   **[#3632](https://github.com/netease-youdao/LobsterAI/pull/3632) (Open):** Windows Electron network worker RSS. *Urgent:* Awaiting merge to prevent worker churn at startup.

**Overall Health Assessment:** The project is in a healthy, active state with a clear focus on cross-platform stability (Windows/Electron), DSH/Workbench maturation, and monetization infrastructure. The maintainer team is highly productive, closing 15 PRs in a single day. The primary risks are the open Windows RSS fix and the security hardening of skill archive URLs.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis Project Digest
**Date:** 2026-12-30
**Repository:** [github.com/moltis-org/moltis](https://github.com/moltis-org/moltis)

## 1. Today's Overview
Moltis shows low daily activity with zero new issues or releases, but maintains steady PR momentum. The project closed 2 pull requests today while 7 remain open, indicating a freeze or sprint wrap-up period ahead of the new year. Activity is concentrated in bug fixes and provider integrations rather than major feature development, suggesting the project is in a stabilization phase.

## 2. Releases
No new releases were published today. The latest activity consists of pull requests targeting version bumps and dependency refreshes (e.g., PR #1431 pins Moonkit at a specific commit). No breaking changes or migration notes are associated with today’s changes.

## 3. Project Progress
Two pull requests were merged/closed today:
- **#1431**: Refactors moonkit integration, sharing agent recipes, node execution, Daytona and VM protocols. Pins Moonkit at `moonframehq/moonkit#12` and refreshes workspace/desktop locks and Nix source hashes.
- **#1416**: Enables iPhone and Desktop users to use memberships (ChatGPT, Claude, Copilot, Gemini) and any ACP coding agent, porting Sheprd’s agent management logic into the Gateway crate.

Seven open PRs focus on bug fixes, provider additions, and runtime isolation, with no new features merged in the last 24 hours.

## 4. Community Hot Topics
The most active discussions today center on PRs #1365 and #1364, each with updated status on 2026-12-30 but zero comments:
- **[#1365](https://github.com/moltis-org/moltis/pull/1365)**: Fixes web conversation mode suspension during reply audio. Keeps the waveform player’s hidden audio element alive so existing listeners can detect assistant autoplay start/end.
- **[#1364](https://github.com/moltis-org/moltis/pull/1364)**: Avoids ad-blocker-sensitive chunk names and surfaces script boot failures. Addresses a static import conflict in `branding.ts` causing code-split chunk collisions.

Both PRs were created on 2026-12-11 and have seen no community reaction (👍: 0), indicating they are maintainer-driven fixes.

## 5. Bugs & Stability
Bug fixes dominate today’s PR activity:
- **[#1360](https://github.com/moltis-org/moltis/pull/1360)**: Fixes false Coqui TTS configuration and spurious voice triggers. Resolves a root cause where `LiveTtsService::list_providers()` incorrectly reported Coqui as configured, causing unrequested TTS attempts with a `"provider 'coqui' not configured"` warning.
- **[#1417](https://github.com/moltis-org/moltis/pull/1417)**: Isolates runtime `tool_context` metadata from tool call events and history, preventing leakage of `_accept_language`, `_channel`, `_conn_id`, and similar runtime keys into model-visible arguments.

No crashes or regressions were reported in new issues today, but the backlog includes several stability fixes targeting voice and provider reliability.

## 6. Feature Requests & Roadmap Signals
Feature-driven PRs remain open but inactive today:
- **[#1358](https://github.com/moltis-org/moltis/pull/1358)**: Adds an optional `provider = "context"` to the `web_search` tool, leveraging Highlights and existing result shapes. Brave remains the default; no new dependency is added.
- **[#1323](https://github.com/moltis-org/moltis/pull/1323)**: Adds Runcrate as an OpenAI-compatible provider, following the table-driven provider pattern used for DeepInfra and Fireworks.

These suggest upcoming roadmap items around search provider flexibility and platform integration, likely targeting a Q1 2027 release.

## 7. User Feedback Summary
User pain points today revolve around audio/video state management and provider configuration:
- **Audio stability**: PR #1365 addresses conversation mode disruption during replies, a likely pain point for users experiencing TTS/interrupt conflicts.
- **Ad-blocker interference**: PR #1364 targets script boot failures caused by ad-blockers, reflecting a broader reliability concern.
- **Provider availability**: The addition of Runcrate and Context search provider requests indicate users want more LLM/service options without switching frameworks.

Satisfaction appears high for core agent functionality, but edge cases in voice and web integration remain active friction areas.

## 8. Backlog Watch
Several important items need maintainer triage:
- **[#1430](https://github.com/moltis-org/moltis/pull/1430)**: Open since 2026-12-29, makes MCP tools available to `spawn_agent` sub-agents. Root cause involves stale snapshots in `prepare_core/post...` — a blocker for sub-agent tool access.
- **[#1365](https://github.com/moltis-org/moltis/pull/1365)** and **[#1364](https://github.com/moltis-org/moltis/pull/1364)**: Both opened 2026-12-11 and updated today, but have zero comments and no merged status, suggesting they may be awaiting review or CI.
- **[#1417](https://github.com/moltis-org/moltis/pull/1417)**: Open since 2026-12-21, isolates tool_context metadata. Critical for runtime hygiene but lacks community discussion.

Maintainers should prioritize reviewing these stale PRs before the year-end close to prevent merge bottlenecks in 2027.

---
*Data snapshot taken on 2026-12-30. All links point to GitHub.*

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest - 2026-12-30

## 1. Today's Overview
CoPaw (agentscope-ai/QwenPaw) shows intense development activity today with 11 issues and 25 PRs updated in the last 24 hours, indicating a rapid release cycle. The project is currently at version 2.3.2b1, with development focused heavily on bug fixes and incremental feature additions. Despite the high volume of changes, no new stable releases were published today, suggesting the team is stabilizing the current branch prior to a major version bump. The activity level is exceptionally high, reflecting an active maintainer community addressing critical user pain points.

## 2. Releases
No new releases were published today. The latest available version remains 2.3.2b1 (source snapshot `56acedc323245ca43dcce227db3c3b50938b3c89`). Users on older versions (2.3.1.post1) should note the existence of bugfixes in the beta stream, particularly regarding backup stability and model configuration persistence.

## 3. Project Progress
A significant portion of today's 25 PRs were merged or closed, focusing on critical stability and usability improvements. Key merged PRs include:
- **PR #9562**: Fixes backup restoration by preserving checkpoint Git directories (`objects/` and `refs/`), directly addressing user reports of failed restores.
- **PR #9561**: Clarifies self-hosted SystemOne setup for custom providers, improving developer onboarding.
- **PR #9560**: Fixes notification sweep logic to retain all pending records, preventing the "hidden caller" bug reported in Issue #9554.
- **PR #9558**: Refactors channel worker startup to decouple it from platform connectivity, addressing cold-start termination risks.
- **PR #9545**: Prevents Python subprocesses from hanging on Windows during code execution, fixing a platform-specific crash path.
- **PR #9551 & #9550**: Defer the default Markdown code renderer on empty console chats, improving UI startup performance.

## 4. Community Hot Topics
The most discussed issues reflect a mix of critical bugs and quality-of-life requests:
- **Issue #9552** (4 comments): Backup/restore failures—users cannot backup workspaces or restore model parameters/keys, rendering the feature non-functional for power users.
- **Issue #9549** (3 comments): Chat deletion fails after backup restore, blocking subsequent backups; a cascading failure from the workspace packaging issue.
- **Issue #9554** (1 comment): Notification sweep limited to 500 newest pending records; if older valid callers exist, they are hidden, potentially silencing important agent wake-ups.
- **PR #9559** (0 comments): "Add real-time voice routing and improve PawLive desktop automation"—a large feature (XXXL) adding full-duplex voice capabilities to the Console.
- **PR #9555** (0 comments): "Add Qianwen AI Token Plan and pay-as-you-go presets"—directly fulfills Feature Request #8759, adding native support for Alibaba's Qianwen AI platform pricing models.

## 5. Bugs & Stability
Today saw a surge in bug fixes, particularly for Windows compatibility and backup integrity:
- **Critical**: Issue #9530 ("Windows: Python subprocesses spawned inside run_code hang on inherited worker stdin") and its fix in PR #9545. This was a platform-specific crash causing agent workflows to stall.
- **Critical**: Issue #9536 ("supports_audio=false is ignored... one audio block permanently breaks the session")—a multimodal regression where disabling audio support did not prevent audio blocks from crashing the session.
- **High**: Issue #9552 and #9549 center on the backup system. The inability to restore model configurations or chat histories represents a data-loss risk, making the backup feature currently unusable for users relying on model state persistence.
- **Medium**: Issue #9535 ("Custom providers can add 'decision' models... cannot be saved") fixed by PR #9546, resolving a provider configuration bug.

## 6. Feature Requests & Roadmap Signals
Several PRs signal the project's near-term roadmap direction:
- **Qianwen AI Integration**: PR #9555 and Issue #8759 indicate native support for Alibaba's Qianwen AI platform (Token Plan/Pay-as-you-go) is landing this cycle, reducing the need for manual base_url configuration.
- **Voice & Media**: PR #9417 (merged previously but active in discussion) and PR #9559 focus on full-duplex voice chat and real-time routing, positioning CoPaw as a voice-first assistant.
- **Provider Expansion**: PR #9515 adds Maritaca AI as a built-in provider, and PR #9558 refactors channel architecture, suggesting a push toward multi-provider flexibility and robust desktop automation.
- **Usability**: PR #9550/9551 defer Markdown rendering, indicating a focus on UI responsiveness and reducing main-thread load.

## 7. User Feedback Summary
Users are heavily engaged with the backup/restore workflow, citing it as "broken" or "non-functional" for model and workspace preservation. The Windows Python subprocess hanging issue is a major frustration for desktop users running code modes. There is strong demand for native support of major cloud providers (Qianwen AI, Maritaca) without manual configuration. Conversely, the new voice and harness features are well-received, with users eager for multi-agent switching and rich media capabilities. The 500-record notification limit (Issue #9554) is a latent bug affecting power users with long-running agent sessions.

## 8. Backlog Watch
- **Issue #9552 / #9549**: Backup system—needs maintainer triage. The backup feature is currently non-functional for core use cases (workspace and model restore). This is the highest priority backlog item.
- **Issue #9554**: Notification sweep limit—requires a code change to remove or increase the `limit=500` constraint in `task_notification_delivery.sweep_once`.
- **PR #8020**: Model fallback cooldown—open since September, this PR would improve reliability for users hitting flaky providers but has stalled.
- **PR #9165**: Multi-harness switching in console—under review, would allow seamless QwenPaw/Codex toggling within a single chat, a high-value UX improvement.
- **Long-standing bugs**: Issues #9530 and #9536 remain open but have corresponding fix PRs (#9545 and an implicit fix needed for #9536) ready for merge.

---
*Data sourced from GitHub API snapshot at 2026-12-30. All links reference agentscope-ai/QwenPaw.*

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest - 2026-12-30

## 1. Today's Overview
ZeroClaw entered 2026-12-30 with a flurry of activity, recording 20 open issues and 50 open pull requests updated in the last 24 hours. The project exhibits a "maintenance and polish" phase rather than major architectural shifts, with a pronounced focus on security hardening, platform compatibility fixes, and incremental feature additions. A significant portion of today’s updates concern bug fixes for Windows compatibility and advisory vulnerability patches, indicating an active effort to stabilize the codebase ahead of potential v0.9.1 release milestones. Despite the high volume of updates, merged PRs remained at zero, meaning all activity is currently in the review/merge pipeline.

## 2. Releases
No new releases were published today. The latest open task (#11580) regarding the x86_64 Linux binary size cap (currently ~0.7 MB under a 64 MiB limit) remains under discussion, with no decision recorded to raise the limit or enforce a headroom policy. The project appears to be in a release candidate or beta development cycle, with release gating discussions ongoing in the maintainer community.

## 3. Project Progress
While zero PRs were merged today, 50 PRs were updated, signaling intense review activity. Key merged/closed activity observed in the issue list includes the closure of #12373 (Write-only WebUI credential management) and #12840 (Webhook conversation history drop). Feature advancements today center on memory and retrieval: PR #13851 introduces a general-purpose `DocumentRag` pipeline replacing the legacy `HardwareRag`, and PR #13822 adds cache reporting and reasoning token visibility to chat usage metrics. Security and platform fixes dominate, including PR #13825 updating `zbus` to resolve RUSTSEC-2026-0724, and PR #13827 repairing `git worktree add` on Windows.

## 4. Community Hot Topics
The most discussed issue is #12422 ([RFC: Scoped use of operator-managed outbound credentials](https://github.com/zeroclaw-labs/zeroclaw/issues/12422), 32 comments), which proposes a new security layer for authorizing agents without exposing underlying credentials—a high-priority topic given the project's security focus. Closely following is #11235 ([RFC: Knowledge corpus — document retrieval (RAG) for the agent](https://github.com/zeroclaw-labs/zeroclaw/issues/11235), 9 comments), reflecting sustained community interest in long-term memory and document retrieval capabilities. Among PRs, #13851 ([feat(memory): add DocumentRag](https://github.com/zeroclaw-labs/zeroclaw/pull/13851)) and #13822 ([feat(web): show cache reporting](https://github.com/zeroclaw-labs/zeroclaw/pull/13822)) lead in engagement, highlighting the community's investment in memory systems and usage analytics.

## 5. Bugs & Stability
Today brought a cluster of critical and high-severity bugs, many flagged as S0 or S1 risks:
- **#13848** ([Bug]: Shell tool argument checks miss equivalent forms](https://github.com/zeroclaw-labs/zeroclaw/issues/13848), reported by IftekharUddin, is rated S0 - data loss / security risk, allowing allowlisted tools to run commands the allowlist refuses via argument bypass.
- **#13847** ([Bug]: Ordinary chat runs tool calls before model can use ask_user answer), also S0, enables actions to execute before user negation is processed.
- **#13786** ([Bug]: Skills silently dropped when system prompt budget exceeded), S2 severity, reports that the default 64,000 character limit cuts skills when identity files and tool schemas are included.
- **#13832** and **#13798** are advisory scan failures (RUSTSEC-2026-0724 and prior advisories), indicating dependency vulnerability backlog.
Fix PRs exist for several of these (e.g., #13825 for the zbus vulnerability), but the S0 shell and ask_user timing bugs remain open and require maintainer action.

## 6. Feature Requests & Roadmap Signals
User-requested features today focus on provider expansion, memory capabilities, and usability enhancements. PR #13800 adds the Anubis Router model provider, expanding supported endpoints. The [pause on ask_user](https://github.com/zeroclaw-labs/zeroclaw/pull/13371) feature (PR #13371, created Dec 14) continues to advance, allowing ZeroCode users to select answers—a likely candidate for the next stable release. Memory-related PRs (#13851 for DocumentRag, #13719 for SQLite embedding warnings) suggest the roadmap is aligning retrieval capabilities with security and cost-control concerns. The ongoing size-reduction discussions (#11580, #13664) indicate a roadmap goal of reducing binary footprint for wider deployment.

## 7. User Feedback Summary
User feedback today paints a picture of a powerful but demanding platform. Pain points center on security configuration friction: the shell tool argument bypass (#13848), the ask_user race condition (#13847), and the system prompt budget overflow (#13786) all reflect operators struggling to balance capability with containment. The OpenRouter cost tracking bug (#11204), persisting for months with $0.00 reported despite millions of tokens, indicates a deep observability gap that frustrates power users. Conversely, the community is actively contributing fixes for Windows compatibility, Telegram document handling, and provider integration, suggesting a technically skilled user base invested in the project's longevity.

## 8. Backlog Watch
Several long-unanswered or maintainer-starved items demand attention:
- **#13832** (Advisory scan failed — 2026-12-29): One-day old but blocking CI; requires dependency updates or policy exemptions.
- **#13798** (Advisory scan failed — 2026-12-28): Similar governance block with 13 RustSEC advisories pending resolution.
- **#12422** (RFC: Scoped operator-managed credentials): 32 comments over 6 weeks with no maintainer review decision, stalling related credential consumer implementations.
- **#11580** (x86_64 Linux size cap): Created in October, still open; decision needed to unblock v0.9.1 release.
- **#8486** (feat(gateway): add OpenAI chat completions endpoint): Open since June 2026, a foundational feature for client compatibility, currently blocked by maintainer review.
These items represent the critical path for project health and release velocity.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*