# OpenClaw Ecosystem Digest 2026-12-16

> Issues: 105 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-15 19:17 UTC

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

# OpenClaw Project Digest – 2026-12-16

## 1. Today's Overview
OpenClaw remains in an active development cycle with **105 issues** and **500 pull requests** updated in the last 24 hours, indicating extremely high velocity. The project merged/closed 208 PRs while 292 remain open, reflecting a robust contribution pipeline. Two new releases were tagged today (v2026.12.15-beta.1 and v2026.12.12), signaling frequent incremental updates. The high volume of activity, combined with 36 closed issues and 208 merged PRs, suggests the maintainer team is keeping pace with bug fixes and feature delivery, though the sheer volume of open items (69 active) warrants monitoring for triage bandwidth.

## 2. Releases
**v2026.12.15-beta.1** – The latest beta includes two notable highlights: on iPhone, users can now open "Side Chat" from a saved chat to ask questions about a conversation without interrupting the agent’s work (Related #220404). Additionally, users can send a correction while an ACP agent is working, and the agent can act on the message mid-flow. **v2026.12.12** – This stable release includes the standard changelog; no specific breaking changes are documented in the release notes excerpt, but it serves as the foundation for the beta’s new features.

## 3. Project Progress
In the last 24 hours, **208 PRs were merged or closed**. Key merged changes include:
*   **PR #223586**: Fixes a bug where "Couldn’t finish this reply" persisted after a silent background check was cancelled.
*   **PR #223591**: Fixes a security issue where `unset` in allowlisted exec commands was approved without user prompting.
*   **PR #223588**: Improves UI to avoid regrouping the sidebar for a single progress update.
*   **PR #223571**: Fixes session reading to correctly handle same-session reply files.
*   **PR #223589**: Fixes rejecting stale audit decision bookmarks after a restore.
*   **PR #223562**: Adds a feature to count who would lose access before an owner reset.
*   **PR #223492**: Fixes opening saved chat menus without waiting for chat creation.
*   **PR #223590**: Binds high reasoning for embedded Opus and Sonnet 5.

## 4. Community Hot Topics
The most discussed items today reflect a mix of bug fixes, security hardening, and UI polish:
*   **#223549** (1 comment): `unset …` dropped from shell-chain analysis – a security allowlist bypass. PR #223591 addresses this.
*   **#223585 / #223586** (1 comment each): "Couldn’t finish this reply" phantom warnings after cancelled background checks. PR #223586 closes this.
*   **#223536** (1 comment): Claude CLI native WebSearch removed from sandboxed sessions, contradicting documentation.
*   **#223530** (1 comment): Request to show ACP models alongside their provider in the chat model picker.
*   **#223568** (1 comment): Group/topic announcements incorrectly including an "Inspect run" link for non-operator readers.
*   **#223492** (0 comments, but linked): Fix for opening saved chat menus, closing #222984.
*   **#223588** (0 comments): UI improvement to avoid sidebar regrouping on progress updates, closing #223002.

## 5. Bugs & Stability
Today saw a surge of stability and security bugs, many tagged as P2 or diamond lobster (high severity):
*   **Critical/Security**: #223549 (`unset` allowlist bypass - fix PR #223591 exists); #223581 (Gateway crash-loop on Postgres - no fix PR yet); #223561 (Native Codex permission requests fail after parent closes - no fix PR); #223543 (`/skill` cannot find Skill Library skill by name - no fix PR); #223545 (Standalone skill command saved twice in transcript - no fix PR).
*   **High Severity**: #223580 (macOS app node worker ignores `database.engine=postgres`); #223568 (Announcements include Inspect run link); #223585 (Phantom "Couldn't finish this reply" warning).
*   **Note**: Several bugs have corresponding open PRs ready for review (e.g., #223591, #223586, #223588), indicating the fix pipeline is active.

## 6. Feature Requests & Roadmap Signals
Feature requests and enhancements are a constant driver:
*   **#223530**: Show ACP models alongside their provider in the chat model picker (P3).
*   **#223341**: Report the running Gateway build on the local startup health endpoint (P3).
*   **#223360**: SQLite session maintenance cleanup failing during cron session pruning (P2).
*   **#223334**: `openclaw update --channel` switching issue (P2).
*   **#223562**: Count who would lose access before an owner reset (P2, gold shrimp rating).
*   The volume of "needs-maintainer-review" and "needs-product-decision" tags on open issues suggests a backlog of feature decisions awaiting maintainer triage.

## 7. User Feedback Summary
User pain points extracted from issues and PRs center on **session state management**, **model switching**, and **API reliability**:
*   **Session State**: Issues #207079 (system prompt updates sent as user messages), #185111 (large session context reads), and #223360 (SQLite pruning failures) highlight friction in long-running sessions.
*   **Model/Provider Stability**: #223457 (ACP chats switching models after network failures), #223580 (macOS postgres ignore), and #221807 (text-only models incorrectly treated as image-capable) indicate reliability concerns across providers.
*   **UI/UX**: #223002/223588 (sidebar regrouping), #223492 (saved chat menus), and #223544 (Skill Library access) focus on Control UI usability.
*   **Security/Auth**: #223549 (shell allowlist), #217124 (native device approval), and #223341 (Gateway build reporting) show an active focus on access control.

## 8. Backlog Watch
Items requiring maintainer attention due to age, high impact, or lack of response:
*   **#44925** (33 comments, created Mar 2026): Subagent completion silently lost – a long-standing orchestration bug with no retry/notification/auto-restart. Highest comment count in the feed.
*   **#185111** (28 comments, created Oct 2026): Large-session context reads scan full transcript before applying limits – severe performance regression on Telegram sessions.
*   **#223581** (1 comment, created Dec 2026): Gateway crash-loop on Postgres – a regression blocking gateway startup.
*   **#223549** (1 comment, created Dec 2026): `unset` allowlist bypass – security critical, fix PR #223591 exists but may need merge/maintainer sign-off.
*   **#223369** (2 comments, created Dec 2026): `agents delete` by display name removes wrong agent – a usability/security bug.
*   **#222532** (4 comments, created Dec 2026): 20-turn pause for background command follow-ups – a workflow friction issue on Linux.

---

## Cross-Ecosystem Comparison

### 1. Ecosystem Overview

The 2026-12-16 snapshot reveals a fragmented but active open-source ecosystem for personal AI agents and assistants. Projects range from high-velocity core frameworks like OpenClaw and NanoBot to specialized or niche tools like PicoClaw and ZeptoClaw. The landscape is characterized by a dichotomy: a few "core" projects (OpenClaw, NanoBot, CoPaw, ZeroClaw) driving foundational infrastructure, agent orchestration, and multimodal capabilities, while many others exist in maintenance or transition phases. There is a prevailing trend toward stabilizing desktop/shared-handler interfaces (LobsterAI, Moltis, Hermes Agent) and refining security/hardening (NanoClaw, PicoClaw), though significant backlogs of security bugs and feature requests persist across the board.

### 2. Activity Comparison

| Project | Issues (Last 24h) | PRs (Last 24h) | Releases | Health Score |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 105 | 500 | 2 (v2026.12.15-beta.1, v2026.12.12) | **Critical** (Extreme velocity, 69 active open items) |
| **NanoBot** | 28 | 147 | 1 (v0.5.1) | **High** (Stabilizing release, focused bug fixes) |
| **CoPaw** | 22 | 50 | 1 (v2.3.1) | **Active** (High velocity sprint, context reclamation fixes) |
| **Hermes Agent** | 9 | 50 | 1 (v1.0.4 canary) | **Maintenance** (High merge rate, significant desktop backlog) |
| **ZeroClaw** | 5 | 50 | 0 (v0.9.2 blocked) | **Transition** (High PR volume, security deprecation blocking) |
| **NanoClaw** | 4 | 12 | 0 (v2026.11.0) | **Stabilizing** (Critical bug fixes merged, dependency bumps) |
| **LobsterAI** | 2 | 23 | 0 | **Refactoring** (DSH stability focus, cross-platform parity) |
| **PicoClaw** | 2 | 2 | 0 | **Stagnant/Governance** (Forking activity, maintainer acknowledgment) |
| **Moltis** | 2 | 2 | 0 | **Maintenance** (File permission bugs, desktop actions) |
| **ZeptoClaw** | 0 | 2 | 0 | **Dormant** (Automated Dependabot only) |

### 3. OpenClaw's Position

OpenClaw dominates the ecosystem by raw volume, processing **500 PRs** in 24 hours—far exceeding peers like NanoBot (147) and CoPaw (50). Its technical approach is "core-first," functioning as a reference implementation with extreme modularity (ACPs, gateways, session state) but suffering from a massive triage bottleneck (69 active open items). Compared to peers, OpenClaw has the largest community contribution pipeline but the lowest "health" score due to issue age; projects like ZeptoClaw and PicoClaw are technically healthier (fewer open items) but contribute negligible code volume. OpenClaw’s advantage is its feature completeness and integration breadth (mobile, desktop, ACP agents), while its disadvantage is maintainer bandwidth; NanoBot and CoPaw demonstrate that lower velocity can coexist with more responsive issue resolution.

### 4. Shared Technical Focus Areas

Several cross-project requirements emerge, indicating industry convergence:
*   **Session State & Context Management:** OpenClaw (#207079, #185111), Hermes Agent (#151156), and CoPaw (#9295) all grapple with context limits, token undercounting (CJK), and session state persistence. This is the most critical shared pain point.
*   **Security & Allowlist Hardening:** OpenClaw (#223549), NanoClaw (#4686), and ZeroClaw (#13132) prioritize preventing credential leaks, shell command bypasses (`unset`), and provider deprecation risks (OpenAI TTS).
*   **Desktop/Shared Handler Stability:** LobsterAI, Moltis, and Hermes Agent focus heavily on DSH reliability, profile recovery, and desktop interface bugs, suggesting this is the current maturity frontier for user-facing agents.
*   **Cross-Platform/U Consistency:** NanoBot, Hermes Agent, and LobsterAI report OS-specific crashes (macOS Postgres, Linux TTS, Windows path formatting), indicating that "write once, run anywhere" remains an unsolved challenge in the agent layer.

### 5. Differentiation Analysis

*   **Feature Focus:** OpenClaw and ZeroClaw are general-purpose "swiss army knives" focusing on runtime orchestration, model switching, and API integrations. In contrast, LobsterAI and Moltis target specific workflows (Desktop Shared Handler, remote execution), while NanoClaw and PicoClaw are lightweight framework implementations.
*   **Target Users:** OpenClaw and CoPaw cater to power developers and integrators requiring deep customization and high throughput. Hermes Agent and LobsterAI target end-users seeking polished desktop or mobile client experiences. PicoClaw and ZeptoClaw appear to target niche or educational audiences given their minimal activity.
*   **Technical Architecture:** OpenClaw employs a gateway/ACPs architecture with heavy CLI integration. NanoBot and ZeptoClaw are Rust-based with an emphasis on performance and binary distribution. Hermes Agent utilizes an Electron/desktop shell hybrid. CoPaw is Tauri/WebView2-based, focusing on a console-first UI. The architectural divergence reflects a split between "do-it-all frameworks" (OpenClaw/ZeroClaw) and "specialized clients" (LobsterAI/Hermes).

### 6. Community Momentum & Maturity

The ecosystem splits into three clear tiers:
*   **Rapidly Iterating (High Velocity):** OpenClaw and CoPaw. These projects show intense weekly activity (50+ PRs), indicating active development sprints and recent major releases (v2.3.1, v0.5.1). However, this velocity often correlates with younger or less-mature codebases and larger backlogs.
*   **Stabilizing (Maintenance Mode):** NanoBot, NanoClaw, Moltis, and Hermes Agent. These projects have lower PR volumes but a focused effort on closing critical bugs and releasing patches (v0.5.1, v1.0.4). They represent the "polish" phase where technical debt is being addressed.
*   **Stagnant/Dormant:** PicoClaw, ZeptoClaw. PicoClaw is in an active governance transition (forking), while ZeptoClaw is effectively abandoned to automated Dependabot updates with no human issue activity.

### 7. Trend Signals

*   **The "Context Reclamation" Crisis:** The most significant technical signal is the failure of context compression/compaction logic. CoPaw’s #9295 (CJK undercounting) and OpenClaw’s #185111 (large session reads) indicate that as agent contexts grow, current reclamation strategies are mathematically breaking. This is a first-order problem for LLM token cost and reliability.
*   **Security Hardening as a Release Blocker:** Provider deprecation (ZeroClaw #13132 - OpenAI TTS) and allowlist bypasses (OpenClaw #223549) are now treated as critical blockers. The community is moving beyond "does it work?" to "is it safe and sustainable?"
*   **Desktop/Infra Parity over Features:** Across LobsterAI, Hermes Agent, and Moltis, the loudest user feedback concerns UI polish, profile recovery, and cross-platform stability, not new "agent capabilities." The maturity signal is that the industry is shifting from "building an agent" to "deploying and maintaining one."
*   **Governance Flux:** The acknowledgment of maintainer stagnation in PicoClaw and the governance questions in ZeroClaw suggest that sustainability is becoming as important as code quality. We may see increased "friendly forking" or governance transfers in 2027 as projects hit critical mass or fade.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot Project Digest
**Date:** 2026-12-16
**Source:** [GitHub - HKUDS/nanobot](https://github.com/HKUDS/nanobot)

---

### 1. Today's Overview
NanoBot entered 2026-12-16 with a surge of final-day activity, recording 28 issues and 147 PRs updated in the last 24 hours. The project merged 141 PRs while leaving 6 open, indicating a strong focus on stabilizing the recent v0.5.1 release and preparing the WebUI for enhanced workflow integration. Activity is high but concentrated, with the team likely wrapping up features before a holiday slowdown.

### 2. Releases
**v0.5.1** (Latest)
*   **Changes:** This patch reduces repeated work in long conversations and improves recovery when a connection drops. Key enhancements include the reuse of stable prompt content between tool calls and reduced data written at recovery checkpoints. The token counter has been updated to include the `cl100k_base` vocabulary for offline functionality.
*   **Breaking Changes/Migration:** None indicated in the release notes; this is a patch release focused on reliability and token efficiency.

### 3. Project Progress
The most significant progress today was the merge of **#7328**, a P1 bug fix that resolves critical channel rendering issues. It fixes the duplication of image captions in Telegram streaming and ensures progress messages do not hide final replies. This PR directly addresses user pain points identified in issues #7315 and #7278. Additionally, the WebUI saw substantial refactoring (PRs #7341, #7343, #7345, #7347) focused on coordinating stop requests, preserving chat history across reconnects, and managing gateway requests, significantly improving the stability of the desktop client.

### 4. Community Hot Topics
*   **Image/URL Bug in Tool Calls (#7365):** Open issue reporting that the OpenAI-compatible Chat Completions adapter incorrectly sends `image_url` blocks within tool messages returned from `read_file`. This is a compatibility bug affecting multimodal workflows.
*   **Text-to-Speech Feature Request (#4010):** A long-standing open proposal (4 upvotes) to add voice output support, closing the "conversational loop" for channels that natively support voice notes.
*   **Spicrawl MCP Preset (#7344):** A new feature request to integrate Spicrawl as a search/backend preset, addressing the need for agents to handle paginated sites, browser-rendered content, and logins in a single service.

### 5. Bugs & Stability
Several critical stability bugs were reported and fixed today:
*   **Fixed:** **#7328** resolved the "duplicate image caption" and "progress hides final reply" bugs in Telegram/channel rendering.
*   **Open - Bedrock Tool Result Status (#7354):** A bug where a failed tool call (e.g., `read_file` on a missing file) is sent to the model with `status: "success"`, potentially causing the model to act on erroneous data.
*   **Open - Tool ID Reuse (#7358):** A concurrency bug where if a provider reuses tool call IDs per response, results from different calls in the same turn can be dropped or confused.
*   **Open - Telegram Streaming Drop (#7357):** Long replies streamed to Telegram lose text after the first chunk when the final edit returns "Message is not modified."

### 6. Feature Requests & Roadmap Signals
The community is actively requesting deeper integration and multimodal capabilities:
*   **Subagent Model Override (#4231):** A feature request to add a `model` parameter to the `spawn` tool, allowing subagents to use a different model than the main agent.
*   **OpenSERP Search Backend (#7338):** A request to add OpenSERP as a search backend, potentially offering a lighter alternative to the current Chromium-based rendering.
*   **Web UI "Pin" Feature (#7362):** A user request to pin external web apps (like dashboards or runbooks) beside the chat in the WebUI, reducing window-switching friction.

### 7. User Feedback Summary
Users are experiencing a mix of reliability fixes and feature gaps. The successful merge of #7328 suggests the team is responsive to "quality of life" issues in streaming and channel rendering. However, the persistence of bugs like #7354 (incorrect tool status) and #7365 (image URL handling) indicates that multimodal and cross-provider compatibility remains a complex area. The high volume of WebUI PRs (#7341-#7347) signals that the desktop/gateway experience is a current priority for maintainers.

### 8. Backlog Watch
*   **#7361 (Pin clawhub version):** An open issue warning that the `clawhub` skill runs `npx --yes clawhub@latest` without version pinning or a review step, posing a potential reproducibility and security risk.
*   **#7359 (Matrix attachment delivery):** An open bug where attachment-only delivery is recorded as "sent" even if the room rejects the file event, leading to lost messages in Matrix chats.
*   **#7355 (Email threading):** An open bug where replying to the first of two emails from the same sender incorrectly sets `In-Reply-To`/`References` to the second email, breaking email threading logic.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

### Hermes Agent Project Digest
**Date:** 2026-12-16

#### 1. Today's Overview
Hermes Agent is currently in a state of active maintenance with a significant focus on stabilizing the redesigned desktop interface and addressing critical infrastructure bugs. The project saw 9 issue updates and 50 PR updates in the last 24 hours, indicating high operational velocity. Despite the high merge rate of 8 PRs, 42 PRs remain open, suggesting a substantial backlog of feature development and bugfixes awaiting review. The recent v1.0.4 canary release suggests the project is stabilizing toward a major version release, though the volume of "P2" and "P1" bugs indicates ongoing quality assurance challenges.

#### 2. Releases
A new canary release, **v1.0.4+canary.20261215T065603Z**, was published on December 15, 2026. This release appears to be a maintenance update focused on the canary channel. No breaking changes or migration notes are specified in the release tag, suggesting this is a patch-level update addressing specific regressions or performance improvements within the new desktop shell interface.

#### 3. Project Progress
In the last 24 hours, **8 PRs were merged/closed**, representing significant progress across several core areas:
*   **Desktop Stability:** PR #170039 and #170024 fixed critical UX bugs where closing Settings or switching profiles would lose running transfers and prompt history.
*   **Gateway & CLI:** PR #158126 and #162395 improved the reliability of gateway restarts after system updates and optimized display history caching to reduce CPU overhead on long sessions.
*   **Tooling & Authentication:** PR #170463 added per-server rules for MCP elicitation responses, and PR #169962 streamlined the "hermes doctor" output by hiding unconfigured OAuth providers.
*   **Security:** PR #170612 fixed a critical vault redaction bug where a single space password was blanking out all spaces in tool outputs.

#### 4. Community Hot Topics
The most discussed issue is **#163051** (4 comments), a tracker for bugs and UX regressions in the new Desktop shell following its default activation in PR #152168. This highlights that the "redesign" is still maturing, with users reporting immediate fit-and-finish issues.

The most active PR is **#170615**, which addresses a threading issue where the Desktop goal panel fails to re-bind tasks when a `/goal` is replaced, causing stale subagent lists to persist. This reflects a core usability friction in session management.

Other highly active items include **#170614** (goal panel tasks not re-bound) and **#170608** (security bug involving VCS write rules), both created and updated today, indicating a "release sprint" finish line where maintainers are closing out the year's backlog.

#### 5. Bugs & Stability
Today saw a surge of "P2" and "P3" stability bugs, many created on 2026-12-15:
*   **Critical:** **#170608** describes a security bypass where unattended remote-write rules block `gh api` but not `gh` subcommands, indicating a discrepancy in VCS approval logic.
*   **Usability/CRash:** **#170043** reports that a whitespace-only vault password masks every space in replies, a pervasive bug affecting text rendering.
*   **Rendering:** **#168326** details the "vanishing reply" bug on Windows where rendered tool reports disappear from the transcript after streaming completes.

Notably, several of these bugs (e.g., #168326, #170043) have corresponding open PRs (e.g., #170612) aiming to fix the underlying logic, suggesting a push to clear the "bug milestone" before the year ends.

#### 6. Feature Requests & Roadmap Signals
Feature development is active, with several "P3" features merged or opened today:
*   **UniFi Integration:** PR #170613 adds "UniFi Network Insights" to the plugin catalog, signaling an expansion into network monitoring.
*   **Offline Skills:** PR #170611 introduces an offline portfolio workbook generation skill, focusing on local data analysis rather than web queries.
*   **Computer Use:** PR #166651 refines "computer_use" foreground delivery to ask before taking over the active display, addressing a common user concern about AI control.

The roadmap appears to be balancing **infrastructure stability** (gateways, caching, vaults) with ** niche feature expansion** (UniFi, portfolio skills).

#### 7. User Feedback Summary
User feedback today paints a picture of a powerful but finicky tool. The dominant pain points are:
*   **Desktop Redesign Friction:** Users are struggling with the transition from the old shell to the new default interface, specifically regarding session state persistence and goal tracking.
*   **Vault/Redaction Edge Cases:** The "space password" bug (#170043) reveals a lack of robustness in how credential redaction interacts with text formatting.
*   **Cross-Platform Consistency:** Bugs like the Linux TTS buzz (#161007) and Windows gateway exit (#159631) suggest the Electron/Desktopshell layer has platform-specific stability issues that vary by OS.

Satisfaction seems high regarding new capabilities (HappyWan video, UniFi), but low regarding the "polish" of the new desktop interface.

#### 8. Backlog Watch
Several long-standing or critical issues require maintainer triage:
*   **#151156** (Memory limits): Open since November 8th. This is a structural issue regarding how the gateway detects memory in containers, potentially affecting stability for all Docker-deployed users.
*   **#163051** (Desktop Redesign Tracker): While active, this is a meta-issue. Its longevity indicates the redesign is the primary source of user friction.
*   **PR #158126** (Gateway ensure): Open since November 20th, this fix is critical for users upgrading Linux systems, ensuring the gateway doesn't launch stale interpreters after path changes.

Maintainers are currently addressing a "year-end crunch" of both user-reported bugs and planned features, with a heavy focus on the desktop session state management.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Date:** 2026-12-16

## 1. Today's Overview
The PicoClaw project (github.com/sipeed/picoclaw) exhibits **low but active maintenance velocity** as of 2026-12-16. In the last 24 hours, two issues and two pull requests were updated. A significant portion of today’s activity centers on Issue #3417, where the original maintainer has acknowledged the project's stagnation and an external contributor (afjcjsbx) has stepped in to actively maintain a fork. This signals a potential governance shift. Meanwhile, two PRs were merged/closed, focusing on Telegram stability and passive ingest mechanisms, indicating ongoing, if niche, feature refinement. Overall, the project is in a transition state, balancing bug fixes with a community-driven fork to ensure longevity.

## 2. Releases
No new releases were published today. The latest release history is currently absent, and the project appears to be in a maintenance mode rather than a major version rollout phase.

## 3. Project Progress
Two pull requests were merged or closed today:
*   **PR #3482 ([CLOSED]):** Merged on 2026-12-15, this PR addressed Telegram-specific stability issues. It resolved a bug where orphaned feedback animations continued editing messages after a turn completed and honored Telegram's flood-cooldown thresholds to prevent message-sending throttling.
*   **PR #3501 ([CLOSED]):** Merged on 2026-12-15, this appears to be a passive notice or ingest update, likely refining how the system handles background data or status updates, though the diff summary was brief.

## 4. Community Hot Topics
The most significant community discussion is currently centered on **Issue #3417 ([OPEN])**.
*   **Analysis:** The original author (afjcjsbx) announced the creation of an active fork to ensure the project's survival, as the upstream `sipeed/picoclaw` repository was perceived as unmaintained. With 8 comments and growing interest, the community is actively vetting this fork. The underlying need is clear: users want a reliable, up-to-date AI assistant framework, but the original maintainer's inactivity has created a vacuum. The fork's success will depend on whether the original maintainer transfers ownership or if the community fully migrates to the new governance model.

## 5. Bugs & Stability
**Critical Stability Fix:** **Issue #3498 ([CLOSED])** was resolved today.
*   **Issue:** A single dispatcher goroutine per outbound stream was blocking inline on slow destinations, causing delays for unrelated channels. The blocking `select` statement at `manager.go:1627` had no per-destination timeout or backpressure.
*   **Resolution:** This issue has been closed, implying the blocking select logic was refactored or timed out to prevent cascade failures across channels.
*   **Ranking:** This is the only stability item addressed today; no new crash-inducing bugs were reported in the 24-hour window.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests or roadmap signals were identified in the today's data. The merged PRs (#3482, #3501) were primarily stability and infrastructure focused. However, the migration discourse in Issue #3417 suggests that "multi-account support" or "fork stability" is a primary user demand. Looking forward, users are likely to request formal migration guides or API stability guarantees once the fork governance stabilizes.

## 7. User Feedback Summary
User feedback today reflects two distinct personas:
1.  **The Maintainer/Contributor:** Focused on technical debt, specifically dispatcher blocking and Telegram flood cooldowns. The satisfaction here is derived from resolving race conditions and resource leaks.
2.  **The General User/Community:** Expressed concern in Issue #3417 regarding the project's future. The primary pain point is uncertainty—users are dissatisfied with the prospect of a "dead" repository and are seeking reassurance that the AI assistant functionality will remain accessible and functional.

## 8. Backlog Watch
*   **Issue #3417:** This is the most critical backlog item. While it has 8 comments and was updated recently (2026-12-14), it requires a decision from the original `sipeed` maintainers regarding repository transfer or archival. It is currently **needing maintainer attention** to prevent fragmentation.
*   **PR #3482:** Although closed, it addressed a long-standing Telegram friction point (orphaned edits). It serves as a signal that the maintainers are still responsive to specific platform-integration bugs, even if major features are stagnant.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw Project Digest
**Date:** 2026-12-16

## 1. Today's Overview
NanoClaw exhibits moderate but focused activity on 2026-12-16, with 12 Pull Requests and 4 Issues updated in the last 24 hours. The project is currently in a stabilization phase, evidenced by the merging of two critical bug fixes (PRs #4589 and #4683) that address long-standing race conditions in setup and update workflows. While no new releases were published today, the volume of dependency bumps and CI enhancements suggests maintainers are preparing for a stable v2026.12.0 release. Community engagement remains healthy, with two new security/hardening issues filed yesterday focusing on credential handling and container traceability.

## 2. Releases
No new releases were published today. The latest stable version remains v2026.11.0. Given the merger of the "await derived-image reconcile" fix (#4589) and the "snapshot restore" fix (#4683), a minor patch release (e.g., v2026.11.1 or v2026.12.0) is likely imminent to capture these stability improvements.

## 3. Project Progress
Significant progress was made on stability and tooling today. PR #4589 (`fix(setup): await the derived-image reconcile in the container step`) was merged, directly resolving Issue #4345 where setup container steps falsely logged errors due to a missing `await` keyword on an async reconcile function. Similarly, PR #4683 (`fix(update): never restore a snapshot the service has run since`) was merged, preventing data loss from retried update cutovers (addressing Issue #4605). On the tooling front, PR #4690 introduced type-checking for `setup/` and `scripts/`, and PR #4689 added ESLint checks to the CI workflow, improving code quality gate coverage.

## 4. Community Hot Topics
The most discussed items center on security hardening and credential management. Issue #4687 (`[hardening] Agent container IDs are never recorded...`) opened yesterday highlights a critical operational need: the inability to trace overlay rootfs paths back to specific sessions, which hinders EDR and file-integrity monitoring. Similarly, Issue #4686 (`Avoid pasting raw credentials into chat prompts...`) exposes documentation risks across `add-gchat` and `add-github` skills, instructing users to paste service account JSON directly into prompts. These two issues suggest a growing community concern over supply-chain security and safe credential handling.

## 5. Bugs & Stability
Stability improvements are the primary focus of today’s activity. The two merged PRs (#4589, #4683) represent the most significant bug fixes. Issue #4345 was a latent bug where setup's container step never waited for the derived-image reconcile, causing false error logs since v2.3.0. Issue #4605 addressed a data-loss risk where a retried update cutover could restore an old snapshot, wiping newer data. Both are now resolved. The open issue #4687 regarding missing container ID traceability is a stability/observability concern that requires a code change to log agent container IDs during session initialization.

## 6. Feature Requests & Roadmap Signals
Feature development activity is low today, with the most notable open PR being #4674 (`feat(add-onecli): upgrade to the latest OneCLI`). This upgrade from OneCLI gateway 1.45 to 3.3.1 indicates a roadmap trend toward adopting newer third-party AI tooling and improving compatibility with current gateway features. Dependabot updates (#4307, #4306, #4279) suggest a policy of keeping GitHub Actions dependencies current, which often signals preparation for new CI features or security patches rather than end-user features.

## 7. User Feedback Summary
User feedback, as reflected in recent Issues, paints a picture of a mature tool undergoing active stabilization. The primary pain points are operational: false-positive errors during setup (Issue #4345) and potential data loss during update retries (Issue #4605). The community is also vocal about security hygiene, specifically the risks of hardcoded credentials in skill documentation (Issue #4686) and the need for better container observability (Issue #4687). Overall, satisfaction appears high regarding the project's responsiveness, with two critical bugs fixed and merged within a 48-hour window.

## 8. Backlog Watch
Several important items require maintainer attention in the backlog.
*   **Issue #4687** (Created/Updated: 2026-12-15): This is the newest item and has zero comments but high relevance to security tooling. It needs a maintainer to decide on the logging strategy for agent container IDs.
*   **Issue #4686** (Created/Updated: 2026-12-15): Another new issue documenting a documentation anti-pattern regarding credentials. It requires a maintainer to update the `SKILL.md` files in `add-gchat` and `add-github` to instruct users on secure credential injection (e.g., via environment variables or secret references) rather than pasting JSON.
*   **PR #4691** and **#4685**: Both are image refresh PRs updating the hardened agent image to `v2026.11.0-20261215T0957` and `v2026.11.0-20261215T0249` respectively. These are ready for maintainer approval to push the latest hardened container images.
*   **Issue #4605**: While the fix PR #4683 is merged, the underlying bug report regarding snapshot restoration logic may warrant a review of the update state machine to ensure no edge cases remain.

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

# LobsterAI Project Digest
**Date:** 2026-12-16
**Source:** netease-youdao/LobsterAI

---

## 1. Today's Overview
LobsterAI exhibits high development velocity today, with **23 Pull Requests merged or closed** compared to just 2 Issues updated. The project remains in an active refactoring and stability phase, focusing on DSH (Desktop Shared Handler) reliability, cross-platform parity between mobile clients (iOS/Android), and refining the desktop remote-execution experience. No new releases were published, indicating the team is consolidating recent changes rather than shipping a major version. The sole open Issue (#3419) regarding "opencode" support highlights a specific integration gap that may require maintainer triage.

## 2. Releases
No new releases were published in the last 24 hours. The project continues on its current release train, with the team prioritizing incremental stability fixes and feature refinements over versioned milestones.

## 3. Project Progress
A significant wave of 23 PRs was merged/closed, primarily authored by `fisherdaddy` and `liuzhq1986`. Key advancement areas include:
*   **DSH Stability & Recovery:** Multiple PRs (#3439, #3438, #3437, #3429, #3426) focused on hardening the Desktop Shared Handler. Highlights include recovering corrupted profile configs on startup, isolating subprocess launches to prevent main-loop blocking, implementing transient gateway failure retries, and enhancing session header plugin extensions.
*   **Remote & File Delivery:** PRs #3436, #3425, and #3423 addressed desktop delivery evidence, connection liveness supervision, and file evidence persistence after mobile-triggered runs.
*   **Cross-Platform UX:** PRs #3433 and #3432, along with their iOS counterparts #3427 and #3428, refined the "Connection Computer" and "Agent Drawer" interfaces on Android and iOS to prioritize online devices and remove redundant UI elements, aligning the mobile client experiences.
*   **Documentation:** PR #3434 clarified desktop prerequisites, DSH upgrade workflows, and Windows build requirements in the README.

## 4. Community Hot Topics
*   **Most Active Issue:** **[#3419](https://github.com/netease-youdao/LobsterAI/issues/3419)** ("不支持opencode") – Opened and updated today by `transtone`. The user reports that `opencode` connections are not supported, though the official `dsh` client works. This signals a demand for broader LLM tool compatibility or specific connector implementations.
*   **Most Active PRs:** The merged PRs listed above dominate activity. Notably, **#3439** (corrupted profile recovery) and **#3426** (transient gateway retry) are technically significant, addressing core reliability primitives for the DSH subsystem.

## 5. Bugs & Stability
The PR merge set demonstrates a strong focus on stability:
*   **Critical Fixes:** #3439 (profile corruption safeguard), #3426 (gateway retry logic to prevent task interruption during 502/503 errors), and #3429 (subprocess isolation) represent the day's most impactful stability improvements.
*   **Regression Risks:** No new bugs were reported in the Issues section today that outweigh the closed fixes. The closed Issue #2998 ("咕咕嘎嘎~") was a low-severity, likely experimental comment.

## 6. Feature Requests & Roadmap Signals
*   **Opencode Integration:** Issue #3419 is the primary roadmap signal. The inability to connect `opencode` suggests users are looking to integrate alternative or additional coding assistants beyond the default DSH setup.
*   **Platform Parity:** The series of Android and iOS PRs (#3427-3432) focusing on computer listing and agent drawer UX suggest a roadmap goal of unified cross-platform mobile functionality.
*   **DSH Ecosystem:** The volume of `dsh`-focused PRs indicates ongoing investment in the desktop agent's capability to handle complex workflows, steering, and plugin ecosystems.

## 7. User Feedback Summary
Users are actively engaging with the mobile clients (Android/iOS), as evidenced by the device-connection list refinements. The feedback regarding `opencode` (Issue #3419) points to a segment of the user base seeking flexibility in LLM tooling choices. Overall, the merger of 23 PRs suggests a developer-focused satisfaction metric—stability and polish are being prioritized by the maintainers, which typically correlates with improved end-user reliability.

## 8. Backlog Watch
*   **#3419 (Open):** Requires maintainer attention regarding `opencode` connector support. This is currently the only open Issue and represents a specific integration gap.
*   **#2100+ (Long-term):** While not updated today, the project's heavy focus on DSH internals, remote session management, and cross-platform UI suggests a mature but complex codebase. Maintainers should monitor the balance between new feature PRs (like the `opencode` request) and the substantial backlog of technical debt being addressed in the merge queue.

---
*Data snapshot taken on 2026-12-16. Analysis based on GitHub activity for netease-youdao/LobsterAI.*

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis Project Digest
**Date:** 2026-12-16  
**Source:** github.com/moltis-org/moltis  

---

## 1. Today's Overview
Moltis exhibits low but focused activity for 2026-12-16, with **2 issues and 2 PRs updated in the last 24 hours**. The project is currently in a maintenance/bug-fix cycle rather than a major feature development phase. One open bug regarding file permissions (Issue #1395) and one open pairing/streaming verification PR (PR #1374) dominate the current workload. The merged PR #1393 adds desktop interaction features, signaling a push toward polished user-facing functionality. Overall project health appears stable, with maintainers actively addressing critical bugs and closing out year-end technical debt.

## 2. Releases
No new releases were published in the last 24 hours. The project has **0 new releases** since the last digest. No release notes or migration guides are available for this reporting period.

## 3. Project Progress
The most significant progress today comes from the merging of **PR #1393**, which adds "Retry, Fork, Voice and feedback actions to chat replies" for the desktop interface. This feature enhances the completed desktop reply experience by preserving run IDs and storage indexes when reading history and finishing a stream. Additionally, **PR #1374** remains open, focusing on verifying Moltis pairing, reconnection, and streamed chat through Sheprd relays—a core infrastructure effort ensuring reliable session continuity.

## 4. Community Hot Topics
The most discussed items are **Issue #1395** (file permissions bug) and **PR #1393** (desktop action buttons). Issue #1395 has garnered attention for its unexpected impact on file permissions, while PR #1393 reflects community interest in improving the desktop chat workflow. Both items have 0 comments/reactions currently, suggesting low immediate community chatter but high maintainer focus.

## 5. Bugs & Stability
**Issue #1395** is the primary bug report today: "[bug] Editing a configuration value unexpectedly changes file permissions from 644 to 600." This severity is **high** as it involves unexpected file permission changes during configuration editing. No fix PR exists yet, and the issue was created and updated on 2026-12-15 with 0 comments. **Issue #1331**, closed on 2026-12-15, addressed expired ElevenLabs voice IDs—a stability fix that has been resolved.

## 6. Feature Requests & Roadmap Signals
No new feature requests are evident in today's data. However, the merged **PR #1393** indicates a roadmap signal toward improving desktop interaction and user feedback mechanisms. The open **PR #1374** on Sheprd relay verification suggests ongoing work on reliable pairing and streaming infrastructure, which may precede or accompany future feature releases.

## 7. User Feedback Summary
User feedback today centers on two pain points: the file permission regression in Issue #1395 and the desire for enhanced desktop reply controls addressed in PR #1393. The closed Issue #1331 reflects proactive management of third-party API dependencies (ElevenLabs voice IDs). Overall satisfaction appears mixed, with a bug affecting core functionality offset by useful interface improvements.

## 8. Backlog Watch
**Issue #1395** requires immediate maintainer attention—it is open, uncommented, and impacts file security. **PR #1374** also needs focus, as it is open and involves complex Sheprd relay testing for pairing and streaming. Both items are critical for maintaining Moltis's reliability and should be prioritized before the end of the year.

---

*Data source snapshot: 2026-12-16. All GitHub links reference the official moltis-org/moltis repository.*

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

**CoPaw (QwenPaw) Project Digest**
**Date:** 2026-12-16
**Source:** github.com/agentscope-ai/CoPaw

### 1. Today's Overview
The QwenPaw project shows intense development activity with **22 issues and 50 PRs updated in the last 24 hours**, indicating a high-velocity sprint toward the next release. The community is actively addressing both polish and structural issues, with a notable focus on console ergonomics, backup performance, and cross-platform consistency. The recent v2.3.1 release introduced a Mobile Web App, but the subsequent patch cycle reveals a focus on stabilizing the desktop and console experiences. Overall project health appears strong, with active maintainer engagement and a robust pipeline of bug fixes and features.

### 2. Releases
*   **v2.3.1** (Latest): Released recently, this version primarily added a **Mobile Web App** (https://platform.agentscope.io/m) enabling users to switch between cloud and local workspaces, continue conversations, and handle approvals from a phone browser.
*   **v2.3.1-beta.3**: A beta branch was active, addressing specific desktop regressions.

### 3. Project Progress
*   **Merged/Closed PRs:** 16 PRs were merged or closed today, demonstrating significant momentum. Key merges include:
    *   **PR #9294**: A performance fix for backups (`perf(backup)`), resolving the "excessively slow full-backup" issue (Issue #4678) by avoiding recompressing files when signing new backups.
    *   **PR #9189**: Fixed a critical bug where console chat uploads lost attachment paths if parent directories contained `#`, `?`, or `%20` (related to Issue #8967).
    *   **PR #9264**: Aligned the macOS app icon with Dock neighbors, resolving a visual regression.
    *   **PR #9190**: Fixed outbound shell script approval security checks.
*   **Features Advancing:** PR #8367 (search) and PR #9165 (harness switching) are in active development, indicating a roadmap toward more agentic and interoperable workflows.

### 4. Community Hot Topics
*   **Most Active Issue:** **#9295** ([Bug](https://github.com/agentscope-ai/QwenPaw/issues/9295)) - "Compact trigger undercounts CJK-heavy context 5-7×, disabling #7965 media reclamation." This technical bug reports a session growing to 3.49M tokens from just 42 messages, causing request failures. It highlights a critical context reclamation failure.
*   **Most Active PR:** **#9296** ([Size/S](https://github.com/agentscope-ai/QwenPaw/pull/9296)) - "fix(console): send message immediately clear input box and consume persisted draft." This directly addresses the user pain point of sent text persisting in the input box (Issue #9293).
*   **Consensus:** There is a strong demand for UI polish consistency (Issues #9290, #9173) and reliable file handling (Issues #9289, #9283).

### 5. Bugs & Stability
*   **Critical/High Severity:**
    *   **#9293 / #9296:** Sent message remains in the input box after sending. A fix PR (#9296) exists and was merged today.
    *   **#9289:** Console chat uploads lose attachment paths with special characters (`#`, `?`, `%20`) in parent directories.
    *   **#9283:** Container rebuilds wipe `qwenpaw-creator` plugin dependencies, leaving plugins permanently failed.
    *   **#9295:** Context compact triggers undercount CJK content, breaking media reclamation.
*   **Fixed Today:** PR #9189 resolved the Windows path formatting issue for uploaded images.

### 6. Feature Requests & Roadmap Signals
*   **Search & Agentic:** PR #8367 adds keyword and agentic conversation search, addressing the need to find information in large histories.
*   **Harness Interoperability:** PR #9165 aims to allow a single chat to switch between built-in agents, Codex, and Claude Code, signaling a move toward multi-LLM orchestration within the Console.
*   **Backup Optimization:** The merge of #9294 suggests a roadmap focus on data management and integrity for power users.

### 7. User Feedback Summary
*   **Pain Points:** Users report frustrations with the chat composer retaining text (#9293), broken file path handling on Windows with special characters (#9289), and inexplicable session context growth due to compact logic failures (#9295).
*   **Satisfaction:** The Mobile Web App feature in v2.3.1 was well-received as a flexibility upgrade. Icon alignment fixes (#9264) also received positive visual feedback.
*   **Dissatisfaction:** The "compact trigger" bug (#9295) is causing deployment failures for users with CJK-heavy workflows, rendering the "media reclamation" feature ineffective.

### 8. Backlog Watch
*   **#4678** ([Question](https://github.com/agentscope-ai/QwenPaw/issues/4678)): Full-backup is excessively slow (800+MB data). While #9294 addresses the compression logic, the backlog item remains a signal for ongoing performance tuning.
*   **#8967** ([Bug](https://github.com/agentscope-ai/QwenPaw/issues/8967)): Windows Desktop issues (Chinese date formats, truncated attachments). Fixes are landing (e.g., #9189, #9288), but the backlog shows the complexity of cross-platform Tauri/WebView2 compatibility.
*   **#9283** ([Bug](https://github.com/agentscope-ai/QwenPaw/issues/9283)): Container rebuilds wiping plugin dependencies. This requires maintainer attention to ensure plugin persistence across rebuilds, as it blocks the "creator" skill functionality for docker users.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

# ZeptoClaw Project Digest
**Date:** 2026-12-16

## 1. Today's Overview
ZeptoClaw remains in a low-activity steady state as of 2026-12-16. No new releases have been published, and no issues were updated in the last 24 hours. The project's primary ongoing activity consists of automated dependency bumps via Dependabot. With 0 open issues and 0 new activity beyond routine maintenance, the project appears stable but dormant, likely in a maintenance phase rather than active development.

[GitHub Repository](https://github.com/qhkm/zeptoclaw)

## 2. Releases
No new releases were published in the observed period. The project has no tagged releases listed in the latest releases feed.

## 3. Project Progress
Two Dependabot-managed PRs were processed today:
- **#728 (Closed)**: Bumped `rust` from `1.98-slim-trixie` to `1.99-slim-trixie` (merged on 2026-12-15). This routine dependency update kept the Docker base image current.
- **#730 (Open)**: Bumps `rust` from `1.98-slim-trixie` to `1.100-slim-trixie`, submitted on 2026-12-15. This PR remains open and pending maintainer review or auto-merge.

No user-contributed features or bugfixes were merged today.

[PR #728 Details](https://github.com/qhkm/zeptoclaw/pull/728) | [PR #730 Details](https://github.com/qhkm/zeptoclaw/pull/730)

## 4. Community Hot Topics
The most active discussion thread is PR #730, the latest Rust version bump. With zero comments and no 👍 reactions, community engagement is minimal. The underlying need reflected here is automated dependency maintenance; the lack of manual intervention suggests the project relies heavily on Dependabot for upkeep, and maintainers may not be actively reviewing version bumps.

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported in the last 24 hours. The issue queue is currently empty (0 open issues). Given the absence of user-reported defects and the routine nature of the merged dependency updates, project stability appears well-maintained, though the lack of substantive issue activity limits conclusions about long-term reliability.

## 6. Feature Requests & Roadmap Signals
No feature requests or roadmap signals are evident from the current data. The closed PR #728 was purely a dependency update with no new functionality. With no open issues to infer user desires, it is unclear which features users might request next. The project's direction seems focused on base image and runtime compatibility rather than feature expansion.

## 7. User Feedback Summary
User feedback data is sparse for this reporting period. The sole observable activity is automated dependency management. There are no indications of user satisfaction or dissatisfaction through issue reports or feature requests. The project appears to have a small or niche user base, with maintenance conducted transparently via Dependabot rather than community-driven discussion.

## 8. Backlog Watch
No long-unanswered important issues or PRs requiring immediate maintainer attention were identified. The only open PR, #730, is a routine dependency bump that has been open for approximately one day. No stale issues or merging bottlenecks were detected in the short observation window.

---

**Project Health Assessment:** ZeptoClaw demonstrates healthy dependency hygiene with timely Rust version bumps, but shows signs of a project in maintenance-only mode. The absence of user issues and feature activity suggests limited current development momentum. Maintenance appears automated and effective, but the project may benefit from maintainer engagement to assess whether active development or a "archived" status is appropriate.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

Here is the ZeroClaw project digest for 2026-12-16.

### 1. Today's Overview
ZeroClaw remains in an active development cycle with moderate momentum heading into mid-December. A total of 55 items were updated in the last 24 hours, consisting of 5 open issues and 50 pull requests. The issue queue is currently hot, with two critical security and provider deprecation bugs flagged alongside routine maintenance and feature work. PR activity is dominated by "size:L" and "size:XL" runtime and channel integrations, suggesting a push toward stabilizing core infrastructure before the year's end.

### 2. Releases
No new releases were published today. The latest target remains v0.9.2, which is currently blocked by a suite of 19 draft PRs awaiting core placement and security review. Users should expect the next stable release once these drafts progress through CI and merge.

### 3. Project Progress
Significant progress was made on memory management and runtime reliability. Three PRs were merged or closed today, focusing on Qdrant memory integrity (`#13381`), SQLite storage metrics (`#13394`), and session prompt amendments (`#13372`). The merged work indicates a focused effort on data correctness and observability, though the high volume of open PRs (47) suggests the merge pipeline is currently broader than the close rate.

### 4. Community Hot Topics
The most discussed items center on provider stability and runtime flexibility. Issue #13132 regarding the OpenAI TTS provider falling back to the deprecated `tts-1` model (shutting down Jan 6, 2027) is the highest-priority bug currently. On the PR side, #13408 and #13409 represent the most immediate release-blocking work, focusing on macOS signing and safe installation scripts. Additionally, #13397 highlights community demand for Podman launcher support, indicating a shift away from exclusive Docker dependency.

### 5. Bugs & Stability
Two stability bugs were updated today and warrant attention:
*   **High Severity:** Issue #13132 (OpenAI TTS deprecation) is a looming hard failure for any TTS-enabled configurations after January 6, 2027. No fix PR is currently open, though the issue is tracked.
*   **Medium Severity:** Issue #13258 involves switching agent models and updating live settings on V4. It is a complex enhancement with 19 dependent draft PRs; failure to merge these could disrupt model switching functionality.

### 6. Feature Requests & Roadmap Signals
Feature development is heavily focused on "channel" and "runtime" abstractions. The top-requested features include private webapp chat channels (#13313), WeChat CLI login retention (#13384), and Telegram owner notification for unauthorized messages (#12346). The presence of numerous "size:XL" runtime PRs suggests a roadmap intent to modularize the agent loop and cost-override adapters, potentially paving the way for a v0.10 release focused on operator override capabilities.

### 7. User Feedback Summary
User feedback, as reflected in the issue tracker, reveals two primary pain points: **provider deprecation risk** (OpenAI TTS) and **installation safety** (prebuilt download failures). The community is actively seeking "rootless" alternatives, as evidenced by the Podman launcher request (#13397). There is a clear demand for more granular control over cost limits and model switching, though the current draft PR volume indicates these are complex, high-risk changes.

### 8. Backlog Watch
Several items require maintainer triage to unblock the project:
*   **#13410 & #13372:** Low-complexity cleanup tasks (removing unused setters/methods) that have been open since Dec 15 and Dec 14 respectively, with zero comments. These are "quick wins" to reduce technical debt.
*   **#13258:** The v0.9.2 enhancement blocker. With 19 draft PRs and a deadline implicit in the versioning, maintainer attention is needed to prioritize which drafts are essential for the release versus those that can be deferred.
*   **#11589 & #12165:** Older, large-scale PRs (from Oct/Nov) regarding cost-limit overrides that are still open, indicating a backlog of architectural decisions waiting on integration.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*