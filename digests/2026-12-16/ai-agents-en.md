# OpenClaw Ecosystem Digest 2026-12-16

> Issues: 104 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-16 11:36 UTC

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

Here is the OpenClaw project digest for 2026-12-16.

### 1. Today's Overview
OpenClaw experienced a significant surge in activity on 2026-12-16, processing **500 new Pull Requests** and updating **104 Issues**. The project remains in active development with four new releases pushed between 2026.12.12 and 2026.12.15-beta.2. The high volume of contributions, particularly in the "clawsweeper" triage area, suggests the maintainers are in a sprint to stabilize the platform ahead of the year-end, balancing new features with critical bug fixes.

### 2. Releases
Four new releases were published leading up to and including 2026-12-16:
*   **v2026.12.15-beta.2**: Key improvements include updated delivery check retry logic to prevent duplicate replies and scheduled job result routing back to the originating chat.
*   **v2026.12.15-beta.1**: Introduced iPhone Side Chat integration and the ability to send corrections to ACP agents mid-task.
*   **v2026.12.13**: Focused on log redaction compatibility and main-session reminder persistence.
*   **v2026.12.12**: The latest stable release (2,017 commits, 1,278 PRs) included highlights on enforcing checkpoints for foreground WebChat runs and improvements to native SSH sandbox backend reliability.

### 3. Project Progress
Today saw a massive influx of merged and closed PRs (247 in the last 24h), indicating a push toward stability.
*   **Performance & Infrastructure**: PR #224724 optimizes gateway session artifact caching, and #224723 improves fast mode editing by skipping unnecessary credential lookups.
*   **UX & Interface**: #224728 refactors the Slack integration UI, and #224204 fixes a UI race condition related to model switching.
*   **Agent Reliability**: #224722 ensures failed first saves don't leave partial files, and #224720 fixes automation plan state loss during agent restarts.

### 4. Community Hot Topics
The most discussed issues today revolve around recent stability crashes and platform-specific bugs:
*   **Critical Crash (#222853)**: A P1 issue where a 69-agent Gateway crashes at startup with "SQLite worker store capacity reached." This is currently the most urgent stability blocker.
*   **Memory Leak (#182369)**: A long-standing RSS growth issue (~0.1 GiB/h) on constrained ARM64 hosts continues to attract attention (32 comments).
*   **Plugin Loading Stalls (#211588)**: Recent reports of 2.5–11.7s stalls during plugin registry loads on the Gateway main thread.
*   **Top PR**: #224699 aims to improve agent reporting by detailing admitted model profiles and inherited defaults.

### 5. Bugs & Stability
Today had a high rate of new bug reports, many marked as P1/P2 severity:
*   **Crash Loops & OOM**: Issue #224627 reports `PREPARED_MODEL_RUNTIME_PUBLICATION_SUPERSEDED` errors during long turns, and #224299 describes a Gateway restart failure after plugin updates rename saved settings.
*   **Data Loss / Session State**: #150635 highlights a "dreaming deep phase" promotion bug capped at 512 entries, and #224711 describes the session watchdog aborting healthy generations on slow models after 6 minutes.
*   **Fix Availability**: Several critical bugs (e.g., #224486 regarding Discord sticker thread confinement and #224722 regarding file saving) have corresponding open PRs ready for merging.

### 6. Feature Requests & Roadmap Signals
Activity signals point toward refining the agent automation and integration layer:
*   **Remote Execution**: PR #224715 proposes support for running `acpx` agents on paired remote nodes (e.g., developer laptops), expanding OpenClaw's distributed capabilities.
*   **Model & Token Integration**: PRs #224710 and #224709 focus on sourcing reasoning defaults from embedded chat profiles for Mistral and Tencent models, respectively.
*   **Automation Refinement**: PR #224721 addresses missing `planId` or `slotId` in incomplete automation bindings, improving the robustness of the workflow engine.

### 7. User Feedback Summary
Users are reporting a mix of power-user frustration and reliability concerns:
*   **Satisfaction**: The recent releases (especially the 12.15 betas) are praised for specific quality-of-life improvements, such as the Side Chat integration on iPhone and better delivery check handling.
*   **Dissatisfaction**: The "SQLite worker store capacity reached" crash (#222853) and the "plugin load stalls" (#211588) are causing significant disruption for users with large agent installations (69+ agents). There is also frustration regarding the "gold shrimp" model plan visibility issues noted in several model-related bugs.

### 8. Backlog Watch
Several long-circulating issues remain open and require maintainer triage:
*   **#192547**: Reducing Gateway startup memory on ARM64 hosts (32 comments, created Nov 2026).
*   **#182369**: Gateway RSS memory growth monitor failing to fire (18 comments, created Oct 2026).
*   **#150635**: The "dreaming deep phase" promotion bug preventing long-term memory advancement (36 comments, created Sept 2026).
*   **Stale PRs**: #185548 (CLI message read loading plugins) and #211192 (shipping license files) are open but marked stale, waiting on maintainer review despite having clear user impact.

---

## Cross-Ecosystem Comparison

**Cross-Project Analysis: AI Agent & Personal Assistant Open-Source Ecosystem (2026-12-16)**

### 1. Ecosystem Overview
The personal AI assistant and open-agent ecosystem is currently bifurcated between "power-platform" projects targeting complex, multi-agent orchestration and "lightweight" projects focused on specific channel integrations or desktop utility. The landscape is defined by a tension between rapid feature iteration (evident in projects like LobsterAI and CoPaw) and stabilization efforts aimed at resolving channel-specific reliability bugs (dominant in NanoBot and OpenClaw). While a core set of projects maintain active development cycles with dozens of daily contributions, a significant portion of the ecosystem exhibits minimal activity, suggesting these are niche tools or mature projects in maintenance mode. The overall health of the ecosystem is mixed: high-activity projects show robust engineering output but face growing pains in scalability and cross-platform compatibility, while low-activity projects indicate a stable, if quiet, codebase.

### 2. Activity Comparison

| Project | Issues Updated | PRs Updated | New Releases | Health Score* |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 104 | 500 | 4 (beta/stable) | **Extreme** (High volume, active sprint) |
| **CoPaw** | 18 | 43 | 0 | **High** (Active iteration, stability focus) |
| **ZeroClaw** | 11 | 50 | 0 | **High** (Sprint-ending, V4 focus) |
| **NanoBot** | 18 | 15 | 0 | **Moderate** (Bug fixes, channel stability) |
| **LobsterAI** | 1 | 23 | 0 | **Moderate** (High velocity, account mgmt issues) |
| **Hermes Agent** | 7 | 3 | 1 (canary) | **Moderate** (Maintenance, polishing) |
| **PicoClaw** | 0 | 2 | 0 | **Low** (Stable, dormant) |
| **NanoClaw** | 0 | 0 | 0 | **Inactive** |
| **NullClaw** | 0 | 0 | 0 | **Inactive** |
| **IronClaw** | 0 | 0 | 0 | **Inactive** |
| **Moltis** | 1 | 1 | 0 | **Low** (Security focus) |

*\*Health Score is a qualitative assessment based on merge velocity, issue resolution rate, and release cadence.*

### 3. OpenClaw's Position
OpenClaw dominates the ecosystem as the primary reference platform for large-scale agent orchestration. Its technical approach is distinct in its heavy reliance on a "Gateway" architecture and SQLite-based session management to coordinate hundreds of concurrent agents, a scale rarely attempted by peers. Compared to CoPaw or ZeroClaw, OpenClaw's contribution volume is an order of magnitude higher, reflecting a community focused on core infrastructure rather than niche integrations. However, this scale introduces unique stability challenges, such as the "SQLite worker store capacity" crash, which contrasts with the channel-specific attachment bugs plaguing NanoBot or the security hardening focus of Moltis. OpenClaw serves power-users and enterprise deployments requiring complex agent chains, whereas peers like PicoClaw or NullClaw cater to minimalists or specific embedded use cases.

### 4. Shared Technical Focus Areas
Across the active projects, several cross-cutting technical needs emerge:
*   **Channel Integration Reliability:** Bugs related to attachment handling and login states are pervasive. NanoBot (Email/Matrix/WeCom/Feishu), ZeroClaw (Telegram/Slack), and CoPaw (IPv6/MCP) all report issues in their channel abstraction layers, indicating a shared need for robust serialization and state-management utilities.
*   **Cross-Provider Model Integration:** Projects utilizing multiple LLM providers (NanoBot with Bedrock/OpenAI-compatible, ZeroClaw with OpenAI-image gen requests) face inconsistent `image_url` routing and tool-call ID handling. This suggests a maturing need for unified adapter utilities to normalize provider-specific quirks.
*   **Session & State Persistence:** OpenClaw, Hermes Agent, and CoPaw all grapple with session loss, context undercounting, or startup hangs. The "dreaming deep phase" bug in OpenClaw and the "context undercounting" issue in CoPaw highlight a common requirement for deterministic long-term memory and turn-state management.

### 5. Differentiation Analysis
*   **Feature Focus:** The ecosystem splits between **Orchestration** (OpenClaw, ZeroClaw—focusing on agent farms, V4 schema updates, and remote execution) and **Integration/UX** (LobsterAI, CoPaw—focusing on desktop polish, mobile About pages, and HarmonyOS companion apps).
*   **Target Users:** OpenClaw and ZeroClaw target developers and power-users building complex, self-hosted agent networks. In contrast, Hermes Agent and PicoClaw appeal to individual users or small teams seeking local, low-friction assistants. LobsterAI and CoPaw target the "coworker" demographic, emphasizing cross-device synchronization and workflow automation.
*   **Technical Architecture:** OpenClaw employs a Gateway-centric model with native SSH sandboxes. CoPaw utilizes a Tauri-based desktop framework with pluggable storage. NanoBot and PicoClaw are more modular, focusing on specific channel adapters (Telegram, Email) or lightweight processing, while Moltis is a security-hardened library suite.

### 6. Community Momentum & Maturity
The ecosystem is divided into distinct activity tiers:
*   **Rapidly Iterating:** OpenClaw, ZeroClaw, and CoPaw are in active sprint phases, merging 15-50 PRs daily. They exhibit "release candidate" energy, pushing features rapidly but accumulating technical debt in the form of open stability bugs.
*   **Stabilizing:** NanoBot and LobsterAI show high merge rates (11 and 23 respectively) but are heavily weighted toward bug fixes and UI polish, indicating a maturation phase where the core feature set is complete, and effort is shifting to reliability.
*   **Mature/Inactive:** PicoClaw, NullClaw, IronClaw, and Moltis show minimal to zero activity, representing either solved problems, abandoned projects, or niche tools in long-term maintenance.

### 7. Trend Signals
Several industry trends are extracted from the community feedback:
*   **Security Hardening as a Priority:** The merged PRs in Moltis and the "credential leakage" fix in LobsterAI (`https://user:secret@host`) signal that supply-chain security and credential management are becoming first-class concerns for open-agent projects, moving beyond pure functionality.
*   **The "Voice Gap":** The persistent feature request for Text-to-Speech in NanoBot (#4010, open for 8 months) versus the active development in other areas highlights an asymmetry in conversational AI—input modalities are prioritized over output, a friction point for user adoption.
*   **Cross-Platform Fragmentation:** The concentration of bugs across diverse messengers (QQ, Feishu, WeCom, Matrix) suggests that the "write once, run anywhere" promise of AI agents is currently limited. Maintainers are investing heavily in channel-specific adapters, but integration stability remains the primary barrier to mainstream deployment.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot Project Digest
**Date:** 2026-12-16

---

## 1. Today's Overview

NanoBot shows **moderate development activity** with 18 issues and 15 PRs updated in the last 24 hours. The issue queue is currently dominated by **regression bugs** across multiple channels (Email, Matrix, QQ, Feishu, WeCom) and provider integrations (Bedrock, OpenAI-compatible adapters), while PR activity is heavily focused on **WebUI refinements and infrastructure cleanup**. No new releases were published today. The project maintains a healthy merge rate (11/15 PRs), but the sheer volume of channel-specific bugs suggests ongoing stability work rather than major feature push.

**Key Metrics:** 16 open/active issues | 4 open PRs | 0 new releases | 11 PRs merged/closed

[GitHub Repository](https://github.com/HKUDS/nanobot)

---

## 2. Releases

**No new releases** were published today. The latest release history is not available in the provided data snapshot.

---

## 3. Project Progress

**Merged & Closed PRs (11 items):**
- **WebUI Polish:** PR #7385 removed the oversized watermark above the chat composer; #7384 kept Overview batch actions visible on narrow screens; #7382 applied plus-lighter vibrancy on dark surfaces; #7369 blended provider logos; #7368 carried folded message shadows; #7364 coordinated stop requests and waiting prompts; #7366 improved CI/CD check cancellation.
- **Feature Integration:** PR #7363 enabled opening generated documents from the local desktop; #7346 ensured the entire toolbar stays below native window controls on Windows.
- **Refactoring:** PR #7383 removed 641 lines of dead code, unused exports, and legacy shims across 77 files—this is the largest cleanup PR today and should improve codebase maintainability.
- **Infrastructure:** PR #7367 isolated desktop inputs from core packaging and PyPI releases in preparation for a future `desktop/` directory.

**Closed Issues Today:** #7370 (Telegram language configuration), #7371 (Telegram command language feature—resolves #7370), #7380 (UTF-8 BOM config.json fix), #7362 (WebUI external app pinning—though issue remains open), and several channel-specific bug fixes.

**Open PRs (4 items):** Focus on bug fixes (goal blocking after terminal failures), WebUI enhancements, and deployment chore cleanup.

---

## 4. Community Hot Topics

### Most Active Issues (by comments/reactions)

| Issue | Status | Comments | 👍 | Primary Focus |
|-------|--------|----------|----|---------------|
| [#4010](https://github.com/HKUDS/nanobot/issues/4010) | OPEN | 6 | 4 | **Text-to-Speech / Voice Output**—users want the agent to speak out replies, closing the conversational loop across voice-supported channels. |
| [#7365](https://github.com/HKUDS/nanobot/issues/7365) | OPEN | 4 | 0 | **OpenAI-compatible Chat Completions adapter sends image_url blocks in tool messages**—image attachments from `read_file` are incorrectly forwarded as `role: "tool"` messages, causing model errors. |
| [#6584](https://github.com/HKUDS/nanobot/issues/6584) | CLOSED | 3 | 0 | DeepSeek vision support limitation—images only supported in `user` messages for Chat Completions, not tool results. |
| [#7370](https://github.com/HKUDS/nanobot/issues/7370) | CLOSED | 2 | 0 | **Telegram interface language configuration**—request for `channels.telegram.language` to override per-user client language. |
| [#7344](https://github.com/HKUDS/nanobot/issues/7344) | OPEN | 2 | 0 | **Spicrawl MCP preset**—integration request for a unified web data API preset (scrape, crawl, browser, job search). |

### Underlying Needs Analysis
- **Voice output (#4010)** is the most discussed feature request, indicating a conversational completeness gap. The community understands voice input but expects symmetric voice output.
- **Image handling in tool messages (#7365, #6584)** reveals a cross-provider compatibility issue: OpenAI-compatible adapters and DeepSeek have divergent expectations about where image URLs should reside.
- **Telegram language configurability (#7370, #7371)** shows enterprise/team deployment use cases where uniform command menus are needed regardless of user client language.
- **Spicrawl integration (#7344)** reflects the "more than one page of text" problem—agents need unified web crawling/browser automation rather than stitching multiple services.

---

## 5. Bugs & Stability

### Critical Bugs Reported Today (2026-12-16)

| Issue | Channel/Provider | Severity | Status | Fix PR |
|-------|------------------|----------|--------|--------|
| [#7380](https://github.com/HKUDS/nanobot/issues/7380) | Core (config.json) | **High** | UTF-8 BOM causes JSON parse failure on Windows | None yet (0 comments) |
| [#7379](https://github.com/HKUDS/nanobot/issues/7379) | Mattermost | **High** | First `@bot /trigger ...` in a threaded reply treated as chat, not command | None yet |
| [#7378](https://github.com/HKUDS/nanobot/issues/7378) | Matrix | **High** | Channel status stays "running" after password login fails at startup | None yet |
| [#7377](https://github.com/HKUDS/nanobot/issues/7377) | Local triggers | **Medium** | Claimed deliveries never started are marked failed after gateway restarts | None yet |
| [#7376](https://github.com/HKUDS/nanobot/issues/7376) | Email | **Medium** | Setup check passes when `postAction: "move"` but `postActionMoveMailbox` empty; channel fails on start | None yet |
| [#7375](https://github.com/HKUDS/nanobot/issues/7375) | Email | **Medium** | First MOVE in post-action batch fails; other messages never moved | None yet |
| [#7374](https://github.com/7374) | WeCom | **Medium** | Later inbound file with same name overwrites earlier one; both messages point to newer version | None yet |
| [#7373](https://github.com/HKUDS/nanobot/issues/7373) | QQ | **Medium** | Overlapping downloads of same-named attachments share one `.part` file; first message gets second file | None yet |
| [#7372](https://github.com/HKUDS/nanobot/issues/7372) | Feishu | **Medium** | Two attachments with same name in rich-text post saved to one path; first file lost | None yet |
| [#7358](https://github.com/HKUDS/nanobot/issues/7358) | Tool handling | **Medium** | Tool result dropped when provider reuses tool call ID in later response same turn | None yet |
| [#7354](https://github.com/HKUDS/nanobot/issues/7354) | Bedrock | **Medium** | Failed tool call sent to model as `toolResult` with `status: "success"` | None yet |

**Stability Assessment:** A pronounced pattern of **channel-specific serialization and state-management bugs** across Email, Matrix, QQ, Feishu, WeCom, and Mattermost. The concurrent appearance of file-naming collision bugs (QQ, Feishu, WeCom) suggests a shared attachment-handling utility may need refactoring. The Bedrock and OpenAI-compatible adapter issues indicate provider-integration fragility. The config.json BOM bug is a straightforward Windows environment pitfall.

**Fix PRs Exist:** Only the WebUI and refactoring PRs (#7383, #7385, etc.) have been merged. Channel bugs and provider adapter issues currently lack corresponding fixes in the 24h window.

---

## 6. Feature Requests & Roadmap Signals

### Actively Requested Features
1. **Text-to-Speech / Voice Output (#4010)**—6 comments, 4 👍. The most-voted feature request. nanobot understands voice input but cannot speak out, breaking the conversational loop on voice-capable channels.
2. **Telegram Command Language Configuration (#7370, resolved by #7371)**—team-deployment use case for uniform command menus.
3. **Spicrawl MCP Preset (#7344)**—unified web data API for multi-page browsing, login handling, and job search automation.
4. **WebUI External App Pinning (#7362)**—sidebar docking for internal dashboards, Grafana, runbooks alongside chat.

### Roadmap Predictions
Given the 11 merged PRs today were predominantly WebUI polish, CI improvements, and dead-code removal, the next release (if one is cut soon) will likely include:
- The Telegram language configuration feature (already merged in #7371).
- WebUI composer watermark removal (#7385).
- The dead-code refactor (#7383).
- **Notably:** No voice output or Spicrawl integration appears imminent—they remain in the issue backlog.

---

## 7. User Feedback Summary

### Pain Points (Today's Reports)
- **File-naming collisions** across 5 Asian messenger channels (QQ, Feishu, WeCom, Email, Matrix)—when multiple attachments share a filename, downloads overwrite each other or save to incorrect paths.
- **Provider image handling inconsistencies**—OpenAI-compatible adapters and DeepSeek have incompatible expectations for `image_url` placement in tool messages.
- **UTF-8 BOM on Windows**—PowerShell 5.1 default save format breaks config.json loading.
- **Threaded Mattermost command recognition**—first `/trigger` in a thread with existing replies is ignored.
- **Matrix login failure leaves channel "running"**—users see misleading status after auth failure.

### Satisfaction Signals
- **High merge velocity:** 11/15 PRs merged in 24h indicates active maintainer responsiveness.
- **WebUI polish appreciated:** Several PRs (#7382, #7369, #7368) address visual refinements on Liquid Glass dark surfaces.
- **Infrastructure improvements:** PR #7367 (desktop input isolation) and #7383 (dead-code removal) show attention to build hygiene and package size.

### Dissatisfaction Signals
- **Channel reliability gaps:** The concentration of attachment and login-state bugs across diverse messengers suggests the channel abstraction layer needs significant restructuring.
- **Feature asymmetry:** Voice input works; voice output does not—the #4010 request has been open since May 2026 (8 months) without progress.
- **Provider adapter bugs:** Both OpenAI-compatible and Bedrock issues indicate the integration layer is fragile across non-default providers.

---

## 8. Backlog Watch

### Long-Unanswered Important Issues

| Issue | Age | Comments | 👍 | Priority |
|-------|-----|----------|----|----------|
| [#4010](https://github.com/HKUDS/nanobot/issues/4010) | **235 days** (since 2026-05-26) | 6 | 4 | **High**—voice output is the most-voted feature; oldest open feature request. |
| [#7365](https://github.com/HKUDS/nanobot/issues/7365) | 1 day | 4 | 0 | **High**—image_url in tool messages breaks OpenAI-compatible adapter; just filed. |
| [#7358](https://github.com/HKUDS/nanobot/issues/7358) | 1 day | 1 | 0 | **Medium**—tool call ID reuse drops results; cross-turn stability issue. |
| [#7354](https://github.com/HKUDS/nanobot/issues/7354) | 1 day | 1 | 0 | **Medium**—Bedrock failed tool calls reported as success; provider bug. |

### PRs Needing Maintainer Attention
- **#7371** (Telegram command language)—merged today; clean closure.
- **#7383** (dead-code removal)—merged today; significant refactor.
- **#7366** (CI check cancellation)—merged; improves CI maintainer workflow.
- **#7351** (deployment inputs move)—open since 2026-12-15; moves Docker/build inputs into `deploy/`—may need review for completeness.

### Maintainer Action Items
1. **Address #4010**—despite age, 4 👍 indicates real demand. A minimal TTS wrapper could close the conversational loop.
2. **Audit attachment-handling utilities**—the cluster of QQ/Feishu/WeCom filename collision bugs (#7372, #7374, #7373) likely share a root cause.
3. **Fix provider image URL routing**—#7365 and #6584 both concern `image_url` placement; a unified adapter utility may be needed.
4. **Resolve channel startup-state bugs**—#7378 (Matrix), #7379 (Mattermost) show login failures leaving channels in misleading `running` state.

---

*Data sourced from GitHub snapshot on 2026-12-16. Project health: **Active maintenance** with 11 PRs merged in 24h, but **channel stability** is the dominant theme in the issue queue. Voice output and cross-provider image handling are the top roadmap signals.*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

### 1. Today's Overview
Hermes Agent entered the new release cycle with a flurry of activity on 2026-12-16, marking the first day of the project's current tracking period. The project maintains a healthy state with **50 open Pull Requests** and **7 active Issues**, though the ratio of closed to open items suggests a productive maintenance cycle. The canary release `canary.20261216T064443Z-v1.0.4` signals ongoing development stability, while the volume of merged PRs indicates active engineering progress despite a quiet bug-reporting window for new issues.

### 2. Releases
A single new release was published today: **Hermes Agent v1.0.4+canary.20261216T064443Z**.
*   **Changes:** This canary build represents the daily development snapshot for December 16, 2026.
*   **Breaking Changes/Migration:** As a canary/pre-release build, no explicit migration notes or breaking changes were listed in the release metadata, suggesting this is a incremental update focused on bug fixes and feature polishing ahead of a stable v1.1.0 or similar milestone.

### 3. Project Progress
The most significant progress today was in maintenance and polish, with **3 PRs merged/closed**.
*   **Memory & Tooling:** PR #170538 fixed a dispatched turn recall query bug where the brief's subject was incorrectly targeted. PR #169910 resolved a Python state loss issue when using `cd` in the terminal, ensuring variables persist across folder changes.
*   **CLI & Performance:** PR #170939 performed a welcomed refactor, deferring heavy subcommand handler imports to reduce CLI startup overhead by 39 modules.
*   **Infrastructure:** PR #170934 consolidated OS liveness probes on Windows, standardizing process checking logic.

### 4. Community Hot Topics
The most discussed items center on **Desktop session stability** and **Gateway configuration**.
*   **Session Focus (PR #171022):** The top open PR addresses a long-standing UX bug where the chat view loses focus after a reply finishes in long conversations, a common frustration for power users.
*   **Telegram Permissions (Issue #153927):** This remains the most active bug thread (6 comments), detailing a `permission_denied` error when forwarding slash commands from a Telegram gateway session to the CLI. It highlights a friction point for users integrating Hermes with external messaging platforms.
*   **Bot Mode Glitches (Issue #170982):** A newly reported bug where @-mention tags for remote bots vanish after a Desktop restart, and agents duplicate under "This device," signaling potential state synchronization issues in multi-connection setups.

### 5. Bugs & Stability
Stability improvements were the focus of today's merges, but several high-impact bugs remain open:
*   **Critical:** Issue #144385 (Desktop update self-kill) and #153927 (Telegram permission denied) are the most severe open bugs. #153927 in particular blocks core functionality for Telegram users.
*   **Moderate:** Issue #170378 ("Open in new tab" focus jump) degrades the Desktop UI experience.
*   **Fix Correlation:** Several PRs merged today (e.g., #169910, #170538) directly address categories of bugs present in the open issue queue, suggesting a "fix the leak" cycle is currently active.

### 6. Feature Requests & Roadmap Signals
Feature development is active, with several P3-level requests filed today indicating the roadmap direction:
*   **Per-Chat Reasoning Control (Issue #171015):** A highly specific but useful request for per-chat toggles of `display.show_reasoning`, allowing users to hide reasoning blocks in group chats while keeping them in DMs.
*   **Plugin Enhancements (PR #171020):** A feature to let plugins prevent skill edits during automatic background reviews, giving users more control over their agent's long-term skill evolution.
*   **GPU Visibility (PR #168658):** A user-facing feature to show individual GPUs in the system resources panel, catering to users with multi-card setups.

### 7. User Feedback Summary
User feedback today paints a picture of a mature, polished product hitting the edges of complex workflows.
*   **Satisfaction:** The merge of #170939 (CLI startup speed) and #169910 (Python state persistence) received positive implicit feedback, as these are "quality of life" improvements that reduce daily friction.
*   **Dissatisfaction:** The most vocal dissatisfaction stems from **state management inconsistencies**. Users report that remote bot agents duplicate after restarts (#170982) and that session settings (like reasoning displays) are global rather than per-chat (#171015). There is also frustration regarding the "Update backend" flow in #144385, where users hit confusing error messages during routine maintenance.

### 8. Backlog Watch
Several items require maintainer triage attention to prevent stagnation:
*   **Old but Critical:** Issue #141967 (Closed today, but was a long-standing `recover_local_sessions` bug) demonstrates the project's activity. However, **Issue #153927** (Telegram `permission_denied`, created Nov 11) has been open for over a month with 6 comments and no maintainer fix yet, representing a blocker for the Telegram integration.
*   **PR Review Queue:** PR #170958 is on "review hold" due to reproducibility issues regarding worktree setup, which could delay related features if not addressed soon.
*   **Dependency Bump:** PR #169314 (actions dependency update) is a routine maintenance task that, if pending, could leave the project vulnerable to upstream security issues.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Date:** 2026-12-16

## 1. Today's Overview
The PicoClaw project (github.com/sipeed/picoclaw) entered 2026-12-16 with a minimal activity profile. A total of zero issues were updated in the last 24 hours, indicating a period of sustained stability with no new user-reported bugs or feature requests entering the triage pipeline. However, the project saw two pull requests merged or closed during this window, suggesting active maintainer attention to integrating previous contributions. With zero new releases and a clean issue backlog, the project appears to be in a healthy, maintenance-focused state rather than an aggressive development phase.

## 2. Releases
No new releases were published for PicoClaw on 2026-12-16. The repository has no tagged versions available in the latest release feed, meaning users are likely running the latest commit or a previous stable tag. There are no breaking changes or migration notes to report for this date, as the release cadence has stalled.

## 3. Project Progress
The most significant activity today consisted of the merging of two pull requests. PR #1550 served as a consolidation merge, integrating fixes from four prior open PRs (#1442, #1435, #1434, and #1430). This suggests a focused effort to resolve a backlog of smaller contributions, likely addressing incremental improvements or bug fixes that had been waiting integration. Additionally, PR #3482 was closed on 2026-12-15, addressing Telegram bot stability by preventing orphaned feedback animations and respecting flood-cooldown timers—a specific but impactful fix for users relying on the platform's messaging integration.

## 4. Community Hot Topics
The most discussed item today is PR #3482, which closed on 2026-12-15 and remains the focal point of community attention. This pull request addresses a tangible user pain point: completed scheduled turns leaving progress messages editing Telegram messages for extended periods (up to nine hours) and senders ignoring flood-control deadlines. The underlying need revealed is a desire for robust asynchronous messaging handling and respect for platform API rate limits. With zero comments and undefined reactions on the PR itself, the activity appears to be maintainer-driven rather than a burst of user engagement, though the summary indicates a previously observed instability that has now been resolved.

## 5. Bugs & Stability
Bug reports and stability issues are currently non-existent in the active issue queue. The "Latest Issues" section is empty, and the 24-hour update count stands at zero open or active items. This reflects a stable codebase state with no new crashes or regressions reported by the community today. While PR #3482 fixed a specific Telegram-related stability bug, there are no other outstanding stability threats flagged in the tracker at this moment.

## 6. Feature Requests & Roadmap Signals
There are no discernible feature requests or roadmap signals emerging from the issue tracker today. The absence of new issues means there are no user-proposed enhancements or roadmap clues to analyze. The project's direction appears to be dictated by maintainer priorities and the integration of existing PRs rather than community-driven feature development at this time.

## 7. User Feedback Summary
User feedback today is characterized by silence rather than commentary. The zero issue and zero PR update counts in the last 24 hours suggest that the user base is currently satisfied or dormant, with no pressing complaints or requests being voiced. The merged PR #3482 implies that the Telegram user subset was experiencing frustration with message editing and rate-limiting, but since that is now closed, the immediate feedback loop has quieted. Overall satisfaction appears high due to the lack of new drama, though active engagement is low.

## 8. Backlog Watch
The backlog watch reveals a clean state. There are no long-unanswered important issues languishing in the queue, as the issue count is zero. Similarly, the PR pipeline seems managed, with the two updates today being merges rather than stalled requests. Maintainers appear to be keeping up with the contribution flow, and there are no critical items crying out for attention based on the current data. The only item warranting a glance is the closed PR #3482, which serves as a reference for how the team handles Telegram-specific edge cases.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

No activity in the last 24 hours.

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

Here is the LobsterAI project digest for 2026-12-16.

### 1. Today's Overview
LobsterAI exhibits extremely high development velocity, with 23 pull requests merged or closed and only 1 new issue opened in the last 24 hours. The project is currently in an active release cycle targeting version `2026.12.14`, as evidenced by the merged PRs focusing on stabilization, telemetry, and cross-platform compatibility. However, the day is marked by a notable community support case regarding account suspension, alongside a flurry of technical bug fixes addressing edge cases in MCP, terminal, and markdown rendering. Overall, the project demonstrates robust engineering output but faces increasing pressure from user account management and cross-device synchronization stability.

### 2. Releases
No new releases were published today. The latest activity centers on the `release/2026.12.14` branch. Development appears to be stabilizing in preparation for a imminent release, focusing on refining existing features rather than introducing major version bumps.

### 3. Project Progress
A significant cluster of 17 PRs were merged/closed today, driving substantial progress across multiple subsystems:
*   **Remote Session Stability:** PR #3448 addresses critical sync issues, ensuring read states and attachments are correctly synchronized across desktop, iOS, and Android devices, with specific fixes for retaining draft files upon retry.
*   **DSH & Desktop UX:** PR #3449 hardens the stop recovery process and improves the "stop" user experience, preventing UI glitches during session finalization. PR #3439 adds recovery logic for corrupted profile configurations at startup.
*   **Mobile Polish:** PR #3450 adds open-source links and MIT license information to the About pages of iOS and Android apps, while PR #3451 aligns iOS update dialog copy with Android conventions.
*   **Renderer Enhancements:** PR #3453 moves telemetry to a compact footer and adds PPT template cover rendering, improving the visual session overview.

### 4. Community Hot Topics
The most significant community interaction today is an **Account Suspension Appeal** (Issue #3441). The user reports their family member's account was disabled shortly after registration, suspecting it was triggered by using the DSH (Desktop Share Helper) auto-signature plugin to gain points. Despite the user's claim of non-malicious intent, the incident highlights a sensitive area of the platform's risk controls. The issue currently has 1 comment and 0 upvotes, indicating it is a fresh support request requiring moderator attention.

Other highly active technical threads include **PR #3446** (rejecting non-string NIM QR login credentials) and **PR #3445** (clamping browser annotation text), both reflecting a focus on input validation and security hardening.

### 5. Bugs & Stability
Today saw a surge of "clamp" and "reject" style bug fixes targeting data sanitization and edge cases:
*   **High Severity:** PR #3443 fixes a critical security/MCP configuration issue where server URLs with embedded credentials (e.g., `https://user:secret@host`) were being stored verbatim in configs and logs. This poses a potential credential leakage risk.
*   **Medium Severity:** PR #3444 addresses MCP tool filter entries that could be coerced into `[object Object]` strings, and PR #3446 fixes QR login credential parsing.
*   **Low Severity/Edge Cases:** PR #3440 resolves Markdown preview rendering issues with oversized lists and indented code, ensuring code fences are not split incorrectly. PR #3442 prevents selected-text snippet ID collisions in the cowork feature.

### 6. Feature Requests & Roadmap Signals
Analysis of today's merged PRs reveals the current roadmap priorities:
*   **Cross-Platform Expansion:** The merge of **PR #3454** introduces a native **HarmonyOS companion app** with API 20 support, signaling an expansion into the Huawei ecosystem.
*   **Telemetry & UX Refinement:** The movement of telemetry to a footer (PR #3453) and the addition of open-source links to mobile About pages (PR #3450) indicate a push for cleaner UI/UX and transparency.
*   **Session Management:** The "stop recovery" and "session header" plugins (PR #3449, #3437) suggest an ongoing effort to make AI agent sessions more deterministic and recoverable after interruptions.

### 7. User Feedback Summary
User feedback today is split between **functional utility** and **account security**.
*   **Positive/Functional:** The community is actively engaged with new platform support (HarmonyOS) and refined desktop session controls (stop finalization), indicating that the core "Cowork" and "DSH" features are maturing.
*   **Pain Points:** The account suspension issue (#3441) represents a major friction point. Users introducing new accounts via referral are experiencing automatic risk controls that flag legitimate DSH usage (like auto-signing) as malicious behavior. This suggests a need for better whitelisting or exemption mechanisms for invited/beta users.

### 8. Backlog Watch
*   **Issue #3441 (Account Suspension):** Requires immediate maintainer attention. The user has provided credentials and a clear explanation of non-malicious intent. The lack of a quick automated response or resolution template may lead to public dissatisfaction.
*   **PR #3454 (HarmonyOS App):** While merged, the "public build uses a sample bundle ID" and "live remote sessions require an authenticated backend" notes suggest there may be remaining configuration or backend-integration tasks to fully open-source this feature for community use.
*   **Issue #3441 & PR #3443:** Both relate to security and access control. Maintainers should ensure that the fixes for credential handling (PR #3443) do not inadvertently break legitimate user workflows, such as the QR login process mentioned in other PRs.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

**Moltis Project Digest**
**Date:** 2026-12-16
**Repository:** [github.com/moltis-org/moltis](https://github.com/moltis-org/moltis)

### 1. Today's Overview
The Moltis project exhibits minimal activity as of December 16, 2026. The day's activity consists of a single merged pull request resolving security scanning alerts and a single newly opened bug report regarding file permission changes. With no new releases and only one open issue, the project appears to be in a maintenance phase. The overall health status is stable but quiet, with maintainers focusing on security hygiene rather than feature development.

### 2. Releases
No new releases were published today. The latest release history is currently unavailable. Users should refer to the repository's release page for the most recent stable version.

### 3. Project Progress
One pull request was merged/closed today: **#1353** ["fix(security): resolve open CodeQL security scanning alerts"](https://github.com/moltis-org/moltis/pull/1353). Merged by author *penso* on 2026-12-16, this PR addresses a broad spectrum of security vulnerabilities across multiple crates, including path handling, DOM rendering, subprocess argument construction, webhook payload deserialization, cryptographic nonce initialization, and credential transport. This merge represents a significant stability and security advancement for the codebase.

### 4. Community Hot Topics
The most significant community activity today centers on **Issue #1395** ["[bug] [Bug]: Editing a configuration value unexpectedly changes file permissions from 644 to 600"](https://github.com/moltis-org/moltis/issues/1395). Created and last updated on 2026-12-15 by *YaoAnthony*, this issue reports a permission regression where configuration editing alters file permissions from `644` to `600`. With zero comments and no reactions, the issue has not yet garnered community discussion, but it represents the primary hot topic for user concern.

### 5. Bugs & Stability
The primary bug reported today is **Issue #1395**, detailing an unexpected file permission change during configuration editing. The severity is moderate, as it affects file accessibility and security settings, though no crash or data loss is explicitly reported. Currently, no fix PR exists for this issue; it remains open and awaiting maintainer triage and resolution.

### 6. Feature Requests & Roadmap Signals
No feature requests or roadmap signals are evident in today's data. The merged PR #1353 suggests a roadmap focus on security hardening and supply chain integrity, but no new user-facing features were introduced. Future development signals lean toward robustness and safety rather than functionality expansion.

### 7. User Feedback Summary
User feedback today is sparse but indicative of a specific pain point: file permission management during configuration workflows. The reporter of Issue #1395 appears to be adjusting settings and encountering a permission downgrade, which may disrupt automated workflows or restrictive environments. No broader satisfaction or dissatisfaction trends can be extracted from the single data point, but the issue highlights an edge case in the configuration editing UX that may require maintainer attention.

### 8. Backlog Watch
**Open Issue:** #1395 (created 2026-12-15) – the file permission bug described above. This is the only open issue and should be monitored for triage.
**Open PR:** None beyond the merged #1353; no other open pull requests are listed in the 24-hour window.
**Maintainer Attention Needed:** The backlog currently contains only the permission bug. Maintainers should prioritize reviewing #1395 to determine the root cause and assign a fix, particularly given the project's recent security-focused merge activity.

---
*Data sourced from GitHub activity logs for moltis-org/moltis on 2026-12-16. All links direct to the respective GitHub issue or pull request.*

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

Here is the structured project digest for CoPaw (QwenPaw) based on the GitHub data for 2026-12-16.

### 1. Today's Overview
The CoPaw project (QwenPaw) shows high daily activity with **43 PRs updated** in the last 24 hours, indicating an active development cycle focused on stability and infrastructure fixes. Despite 18 new issues surfacing today, the merge rate is robust (20 closed vs. 23 open), suggesting the maintainers are successfully integrating contributions. The project is currently in a state of rapid iteration, addressing immediate desktop stability bugs and backend channel reliability ahead of the v2.3.x series.

### 2. Releases
No new releases were published today. The latest available version remains **v2.3.1** (and v2.3.0.post1), with development occurring on the `main` branch. Users are advised to monitor the release page for the upcoming stable build, which will likely incorporate the numerous bug fixes merged today.

### 3. Project Progress
Today saw significant progress in desktop stability and channel reliability. Key merged PRs include:
*   **PR #8398**: Fixed desktop cold-start issues and frozen WebView windows, directly addressing startup hangs reported in Issue #8115.
*   **PR #9294**: Optimized the backup process by avoiding recompression, resolving the "excessively slow full-backup" complaint from Issue #4678.
*   **PR #9305**: Improved plugin loading during console startup to prevent blank UI panels (addressing Issue #7841).
*   **PR #9154**: Added support for pluggable session storage, a major architectural feature allowing SQLite or alternative backends.
*   **PR #9224**: Fixed IPv6 host bracketing in agent API URLs, improving compatibility for IPv6 users.

### 4. Community Hot Topics
The most discussed issues today reflect user frustration with startup stability and session management:
*   **Issue #9303** (2 comments): "Sending a message during the turn-startup window is rejected" – highlights a race condition in the console chat flow.
*   **Issue #9295** (2 comments): "Compact trigger undercounts CJK-heavy context" – a critical bug causing unbounded context growth and request failures in long sessions.
*   **Issue #9310** (1 comment): "MCP stdio driver: first-connection timeout permanently disables the client" – reveals a lack of auto-retry logic for MCP connections, breaking tool integration.
*   **Issue #9216** (1 comment): "Outbound routing... makes permanent delivery failures look retryable" – a core routing bug where failed messages are never properly marked as such.
*   **PR #9309** (0 comments): "Fix(channels): return replayable outbound targets" – a direct follow-up to #9216 aimed at fixing the outbound target classification logic.

### 5. Bugs & Stability
Severity ranking of bugs reported or observed today:
1.  **Critical**: Issue #9310 (MCP client permanent disable) and #9216 (Permanent delivery failures) represent fundamental routing failures that break agent tool usage.
2.  **High**: Issue #9295 (Context undercounting) renders long sessions unusable due to token limit exhaustion.
3.  **Medium**: Issue #9303 (Message rejection during startup) and #9302 (Legacy migration appending old history) degrade the user experience and data integrity.
4.  **Note**: Fix PRs exist for several high-priority items, including #9306 and #9309 addressing the outbound routing classification bugs.

### 6. Feature Requests & Roadmap Signals
User requests and developer activity suggest the following direction for the next version:
*   **Pluggable Storage**: PR #9154 has been merged, signaling that configurable session storage (beyond default SQLite) is a near-term priority.
*   **Windows Stability**: The volume of Windows-specific bugs (#9272, #8115, #8714) and fixes indicates a focus on stabilizing the Tauri/desktop experience.
*   **MCP/Plugin Reliability**: The numerous issues regarding SIP channels, MCP timeouts, and plugin config_fields (#9265, #9310, #9279) suggest the roadmap includes robustizing the plugin and MCP integration layer.

### 7. User Feedback Summary
Users are experiencing a mix of growing pains and core functionality breaks. While the feature set is expanding (notably with local-llama.cpp upgrades and pluggable storage), the **primary pain point** is reliability. Complaints center on:
*   **Startup hangs** and UI freezing during backend initialization.
*   **Silent failures** where messages are sent but never delivered, or clients disconnect permanently.
*   **Migration data loss** or incorrect ordering during legacy-to-new format transitions.
Overall satisfaction is contingent on the resolution of these stability issues; the project is functional but "rough around the edges" for power users on non-default configurations (Windows, IPv6, large contexts).

### 8. Backlog Watch
These long-standing or critically important items need maintainer triage:
*   **Issue #7363** (Synchronous calls freeze event loop): A 3-month-old bug regarding timeout failures and event loop blocking, still open with 7 comments. This is a core runtime bug that needs urgent attention.
*   **Issue #8092** (Content-inspection false positives): An older issue from October regarding gateway misclassification and lack of retry logic.
*   **PR #9187** (Fix chat: stabilize message navigation): An XL-sized PR open since Dec 10 with no comments, likely blocking smooth chat UX.
*   **PR #9154** (feat chats: pluggable session storage): Despite being open since Dec 8, it is a high-impact feature; maintainers should review for inclusion in the next release.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

Here is the ZeroClaw project digest for 2026-12-16.

### 1. Today's Overview
ZeroClaw remains in an active development cycle with significant momentum heading into mid-December. The project saw 11 issue updates and 50 PR updates in the last 24 hours, indicating a busy maintenance and feature-landing day. With zero new releases but a high volume of merged changes and open work, the project is currently in a "sprint-ending" or release-candidate phase, focusing on stabilizing V4 components and expanding channel integrations.

### 2. Releases
No new releases were published today. The project continues development against the `master` branch, with activity concentrated on the `v0.9.2` target and V4 schema updates.

### 3. Project Progress
A substantial 50 PRs were updated today, with 2 merged/closed. The merged PRs focus on infrastructure and security:
*   **PR #11646**: Isolated null spelling aliases on macOS to prevent `nul`/`NUL` collisions.
*   **PR #13451**: Fixed a cron weekday counting edge case where Sunday was double-counted in wrapped ranges.

The merged work reflects a focus on platform stability and OS-specific compatibility.

### 4. Community Hot Topics
The most discussed items today center on the V4 listener architecture and new channel features.
*   **PR #13431 & #13435**: These high-risk PRs ([link](https://github.com/zeroclaw-labs/zeroclaw/pull/13431), [link](https://github.com/zeroclaw-labs/zeroclaw/pull/13435)) are critical for the V4 update, applying verified Telegram and Slack listener changes and enabling the first listener startup without RPC restart. They represent the core of the "listener switch" feature requested in Issue #13258.
*   **PR #12316**: A large feature adding SimpleX messaging, voice notes, and encrypted calls to the channels suite ([link](https://github.com/zeroclaw-labs/zeroclaw/pull/12316)).
*   **Issue #13217**: The most active discussion thread today (3 comments) requests an OpenAI-compatible images endpoint for `image_gen`, enabling self-hosted image servers.

### 5. Bugs & Stability
Bug reporting remains high, with 7 new or updated issues today, primarily in the memory and shell policy categories.
*   **Critical Memory Bug**: Issue #13412 reports that concurrent memory stores can exceed `max_entries_per_category/namespace` limits due to a race condition between the check and the write.
*   **Shell Policy Bug**: Issue #13154 describes the shell policy refusing quoted heredocs containing parentheses, globs, or `$VAR` expansions.
*   **Memory Backend Bug**: Issue #13390 highlights that with the Markdown backend, `memory list` reads `data_dir` and fails to show agent-stored workspace data.
*   **Fix Correlation**: PR #13376 and #13445 are directly targeted at the memory consolidation and backend labeling bugs, respectively, showing active remediation.

### 6. Feature Requests & Roadmap Signals
User-requested features are heavily weighted toward communication and integration.
*   **Channel Expansion**: The high volume of channel-related PRs (#13313, #13330, #13315, #12230) signals a roadmap focused on decentralizing chat options (Webapp, Zulip, PWA) beyond Telegram/Slack.
*   **AI Model Flexibility**: Issue #13258 addresses switching agent models and updating live settings on V4, indicating a need for dynamic model routing.
*   **Usability Polish**: Issue #13452 requests a copy button for code blocks in the dashboard chat, a common UX friction point.

### 7. User Feedback Summary
The user base is experiencing a mix of power-user and infrastructure needs. There is strong demand for **self-hosted compatibility** (Issue #13217 for images) and **verified third-party integrations** (Telegram/Slack in #13431). Simultaneously, there is frustration regarding **config isolation** (Issue #13259), where agents running via shell tools lose the parent process's `--config-dir` setting, falling back to `~/.zeroclaw`. Stability issues with the Markdown memory backend (#13389, #13390) regarding file encoding (UTF-16LE) also represent significant pain points affecting daily driver usability.

### 8. Backlog Watch
Several important items require maintainer attention due to age or risk:
*   **Issue #11829 (Created Oct 17)**: A critical task confirming plugin functionality in the notarized macOS desktop app. With the app's hardened runtime requirements, this is a blocker for desktop distribution.
*   **Issue #13259 (Created Dec 11)**: A bug where `zeroclaw` commands run through the shell tool ignore the agent's configured `--config-dir`, falling back to the global `~/.zeroclaw`. This breaks configured workflows and is currently open with 2 comments.
*   **PR #13432 & #13435**: These "risk:high" PRs route Telegram/Slack toggles through the daemon. Their successful merge is a prerequisite for the V4 listener switch stability.
*   **Issue #13379**: A memory bug where `memory clear` fails to persist after `memory reindex` restores old snapshots, potentially leading to data loss.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*