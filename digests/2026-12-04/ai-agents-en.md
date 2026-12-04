# OpenClaw Ecosystem Digest 2026-12-04

> Issues: 233 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-04 00:49 UTC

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
The OpenClaw project shows intense short-term activity with 233 issues and 500 PRs updated in the last 24 hours. The release cadence remains rapid, with v2026.12.2 published just two days ago, focusing on in-place updates and plugin advisory stability. Despite the high volume of updates, the ratio of open to merged activity suggests a development push to stabilize the 2026.12 series while addressing critical path blockers. The project health appears robust but burdened by a growing backlog of cross-component integration issues, particularly around plugin management and state migration.

### 2. Releases
A single new release was published: **v2026.12.2**.
*   **Highlights:** This release addresses "tight disk" update logic, ensuring in-place updates no longer demand a full state copy. It resolves issues where plugin advisories could stall update finalization and provides safe ownership guidance for service-account installs.
*   **Links:** [v2026.12.2 Release Notes](https://github.com/openclaw/openclaw/releases/tag/v2026.12.2)

### 3. Project Progress
In the last 24 hours, **500 PRs** were updated, with 244 merged or closed and 256 remaining open. A significant portion of today's merges appear to be dependency refreshes and documentation updates handled by the `roboclaw-bot` account. Notable feature advances include PR #211877, which adds the ability for operators to select a model behavior profile in agent config, and #211856, which fixes gateway session admission when a role has no usable model.

### 4. Community Hot Topics
The most discussed issue is **#204775** (110 comments), tracking the design of the "prepared-release" update path on `main`. It highlights a community desire for clearer visibility into what has landed and what remains in the update pipeline. Another highly active thread, **#160959** (89 comments), reports a regression where the Gateway blocks for minutes while capturing large external plugins, a issue stemming from the 2026.9.6 plugin generation capture feature. On the PR side, #211869 restores Gemini API-key access for specific models, and #211871 addresses local Ollama non-response errors.

### 5. Bugs & Stability
Today saw several critical stability bugs ranked by severity:
*   **P0/Crash:** **#205402** (8 comments) reports that in Docker, the entrypoint doctor hangs at "Database engines" after updating from 2026.11.8 to 2026.11.10, preventing the gateway from ever listening.
*   **P1/Session State:** **#196199** (23 comments) details a regression since 2026.10.10 where native Codex helper completions fail to resume the parent agent, pausing goals and locking users out.
*   **P2/Update Blocker:** **#205202** (9 comments) shows an update from 2026.11.9 to 2026.11.10 blocked by a "candidate Doctor" legacy-main migration error.
*   **Fix PRs:** Several merge-risk mitigations were merged, including #211855 fixing plugin subagent runs at woken sessions and #211858 refactoring TTS provider choice order.

### 6. Feature Requests & Roadmap Signals
Feature development is active, with signals pointing toward better model control and session management. **#181791** requests "durable owner-native execution provenance for safe interruption recovery," indicating a roadmap focus on long-running agent resilience. **#211877** implements model behavior profile selection for agents. The high volume of "needs-product-decision" tagged issues suggests the roadmap is currently in a negotiation phase regarding feature prioritization and API design.

### 7. User Feedback Summary
Users are experiencing significant friction around update stability and plugin management. The recurring theme in issues like #201561 (Windows update leaving Gateway stopped) and #181662 (npm update keeping Gateway stopped for 19 minutes) indicates that the update pipeline is a primary pain point. There is also notable dissatisfaction regarding session state persistence, with users reporting lost threads (#194662) and inventors of sender threads (#194664) after helper completions.

### 8. Backlog Watch
Several long-unanswered or maintainer-blocked items require attention:
*   **#204775:** The design issue tracking the update path has 110 comments but no clear resolution path, blocking other update-related fixes.
*   **#160959:** The large-plugin capture regression (89 comments) remains open with no fix PR merged, severely impacting Gateways with external plugins.
*   **#211854:** A closed PR waiting on author action regarding pairing codes and certificates, though the code change is complete.
*   **#211674:** A feature PR waiting on author proof regarding session @mention integration, which impacts multi-user collaboration.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: AI Agent & Personal AI Assistant Open-Source Ecosystem
*Generated: 2026-12-04*

## 1. Ecosystem Overview
The personal AI agent open-source ecosystem in early December 2026 is characterized by a fragmented but active landscape of specialized frameworks. Projects range from high-velocity core platforms like OpenClaw and ZeroClaw (hundreds of daily updates) to more focused, stable tools like PicoClaw and NanoClaw (minimal activity). The community is currently divided between those aggressively refactoring provider compatibility and runtime safety (ZeroClaw, OpenClaw) and those prioritizing UI polish, cross-platform reliability, and specific integrations (NanoBot, Hermes Agent, CoPaw). A clear trend toward infrastructure hardening—particularly emergency stop mechanisms, provider output retention, and session persistence—dominates the high-activity projects, while UI/UX refinements and model-agnostic decision layers characterize the mid-tier projects.

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Releases (24h) | Health Score* |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 233 | 500 | v2026.12.2 | ⭐⭐⭐⭐⭐ (High velocity, high backlog) |
| **ZeroClaw** | 3 | 50 | None | ⭐⭐⭐⭐ (Very high activity, refactoring focus) |
| **CoPaw** | 10 | 50 | v2.3.1-beta.2 | ⭐⭐⭐⭐ (Active, beta stabilization) |
| **NanoBot** | ~0 | 41 | None | ⭐⭐⭐⭐ (Stable iterative phase) |
| **NanoClaw** | 1 | 12 | None | ⭐⭐⭐ (Steady, dependency-focused) |
| **PicoClaw** | 0 | 4 | None | ⭐⭐ (Low activity, maintenance) |
| **Hermes Agent** | 19 | 50 | None | ⭐⭐⭐⭐ (Active redesign phase) |
| **LobsterAI** | 2 | 13 | None | ⭐⭐⭐⭐ (Rapid iteration, UX focus) |
| **Moltis** | 1 | 0 | None | ⭐⭐ (Stalled, single issue) |
| **ZeptoClaw** | 0 | 0 | None | ⭐ (Inactive) |

*\*Health Score is a qualitative assessment based on update volume, release cadence, and issue PR status.*

## 3. OpenClaw's Position
**Advantages vs. Peers:** OpenClaw leads the ecosystem in raw update velocity, publishing v2026.12.2 just two days ago and merging 244 PRs in the last 24 hours. Its "in-place update" logic and plugin advisory stability features represent cutting-edge pipeline engineering not yet matched by competitors. The project demonstrates robust cross-component integration despite a growing backlog of 256 open issues.

**Technical Approach Differences:** OpenClaw employs a plugin-centric architecture with rapid release cadences (v2026.12.x series), focusing on stabilizing state migration and service-account ownership. This contrasts with ZeroClaw's provider-output-retention focus and CoPaw's console/plugin ecosystem refinement. OpenClaw's scale (500 PRs/day) dwarfs peers, indicating a "release early, iterate fast" philosophy versus the more measured release cycles of NanoBot or the dependency-maintenance focus of PicoClaw.

**Community Size Comparison:** OpenClaw has the largest observed community activity, with 110-comment design threads (#204775) and 89-comment regression reports (#160959) indicating substantial user engagement. This compares to ZeroClaw's technical focus (provider stability PRs), CoPaw's user-experience discussions (#8184 doom-loop gate), and the smaller, more niche communities of Moltis (1 issue) or PicoClaw (0 issues).

## 4. Shared Technical Focus Areas

| Area | Projects Involved | Specific Needs |
| :--- | :--- | --- |
| **Provider Output Retention** | ZeroClaw, OpenClaw, NanoClaw | Preserving "alternate reasoning," "partial output," and streaming content across LLM providers (Ollama, OpenAI-compatible, Bedrock) to prevent data loss during failures or streaming interruptions. |
| **Emergency Stop & Runtime Safety** | ZeroClaw, OpenClaw | Hardening "emergency-stop" states with OTP-based resume functionality and ensuring the running daemon owns the stop state for critical stability. |
| **Session Persistence & State Migration** | OpenClaw, NanoClaw, Hermes Agent | Managing cross-session context, preventing "lockup" bugs where safeguard refusals lock entire chats (#4625 NanoClaw), and ensuring durable owner-native execution provenance for interruption recovery. |
| **Plugin & Connector Stability** | OpenClaw, LobsterAI, Hermes Agent | Fixing gateway session admissions, recovering turn outcomes after idle settlements, and preventing "policy-notice turns" from breaking user flows in remote applications. |
| **Model Behavior & Configuration** | OpenClaw, CoPaw, NanoClaw | Enabling model behavior profile selection, supporting compatible models (Clef) in decision layers, and managing API-key access for specific models (Gemini/Ollama). |

## 5. Differentiation Analysis

| Dimension | OpenClaw | ZeroClaw | CoPaw | NanoBot | Hermes Agent |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Focus** | Pipeline stability & plugin management | Provider compatibility & runtime safety | Console & plugin ecosystem refinement | WebUI polish & cross-platform reliability | Desktop interface & gateway infrastructure |
| **Target Users** | Power users & enterprise deployments | Developers integrating multiple LLM providers | AI assistant builders & plugin developers | End-users of personal AI agents | Developers building desktop agent interfaces |
| **Technical Architecture** | Rapid-release plugin-centric | Provider-output retention & emergency stop | Console-driven with GPU/MLX engine support | Provider-stable WebUI layer | Matrix/Telegram gateway with Desktop redesign |
| **Release Model** | Frequent (v2026.12.x) | Bleeding-edge (`master`) | Beta patches (v2.3.1-beta.x) | No new releases (iterative) | No formal releases (main branch) |
| **Community Vibe** | High-volume, design-negotiation | Technical, infrastructure-focused | User-experience driven | Polish & bug-fix oriented | Feature-rich, redesign transition |

## 6. Community Momentum & Maturity

*   **Rapidly Iterating (High Velocity):** OpenClaw (500 PRs/day, weekly releases) and ZeroClaw (50 PRs/day, active refactoring) are in a state of constant flux, pushing features and fixes at breakneck speed. OpenClaw's "rapid cadence" is balanced by a significant backlog of integration issues, while ZeroClaw focuses on infrastructure hardening.
*   **Actively Developing:** CoPaw (50 PRs/day, beta releases) and Hermes Agent (50 PRs/day, Desktop redesign) show strong development velocity with clear roadmap signals. CoPaw is preparing for a stable v2.3.1 launch, while Hermes Agent concentrates on stabilizing its recent Desktop shell merge.
*   **Stabilizing / Mature:** NanoBot shows high merge activity (41 PRs) but no new releases, indicating a "polish and bug-fix" phase after feature completion. NanoClaw and PicoClaw represent stable, low-activity maintenance tiers, relying on automated dependency updates and showing minimal new feature development.
*   **Stalled / Inactive:** Moltis (1 issue) and ZeptoClaw (0 activity) represent the inactive end of the spectrum, with Moltis stuck on a single Matrix classification bug and ZeptoClaw showing no updates.

## 7. Trend Signals for AI Agent Developers

1.  **Infrastructure Hardening is the New Feature:** Across ZeroClaw, OpenClaw, and NanoClaw, the most discussed technical items are not "new capabilities" but "safety nets"—emergency stops, output retention, and session persistence. Developers should prioritize robust error handling and state management as much as new model integrations.
2.  **The Provider Parity Problem:** A dominant theme is the struggle to maintain consistent output handling across diverse LLM providers (Ollama, OpenAI-compatible, Bedrock, OpenRouter). Projects like ZeroClaw and NanoClaw are investing heavily in "alternate reasoning" and "partial output" preservation, signaling that multi-provider support requires bespoke stream-formatting logic.
3.  **Update Pipeline Fragility:** OpenClaw and LobsterAI highlight that rapid release cycles introduce "update blockers" and "regression" risks (e.g., large-plugin capture failures, Windows update stalls). The industry trend suggests a need for "safe upgrade" patterns (like OpenClaw's in-place update logic) to mitigate user friction during frequent version bumps.
4.  **Session State as a First-Class Concern:** Issues ranging from Claude chat lockouts (#4625 NanoClaw) to Gateway session admissions (#211856 OpenClaw) underscore that session continuity is a critical pain point. Future frameworks will likely differentiate on their ability to handle "safeguard refusals," "cross-session context," and "idle state migration" without data loss.
5.  **UX as a Differentiator:** As core agent capabilities converge, user interface polish and account management (noted in LobsterAI's DSH Web View disappearance and account suspension appeals) are becoming key differentiators. Projects that solve the "last mile" of usability—discoverable plugin interfaces and smooth account recovery—will likely see higher adoption despite having fewer raw features.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

Here is the project digest for the NanoBot project as of 2026-12-04.

### 1. Today's Overview
The NanoBot project shows high activity with 41 PRs merged or closed in the last 24 hours, indicating a strong focus on polish, bug fixes, and infrastructure improvements. While no new releases were published today, the volume of merged code suggests the project is in a stable, iterative phase. A notable trend is the refactoring of the WebUI to improve consistency and usability, though two open issues regarding provider stability and resource management signal areas requiring future attention.

### 2. Releases
**No new releases were published today.**

### 3. Project Progress
A significant wave of 37 PRs were merged or closed today, focusing heavily on the WebUI and provider layers. Key advancements include:
*   **WebUI Polish:** Improvements to select menu alignment in glass dialogs, preventing accidental text selection in token charts, and reserving intrinsic sizes for hosted images to prevent layout shifts.
*   **Provider Stability:** Fixes to preserve replies despite inconsistent prompt usage and the implementation of archive retries at the transport boundary.
*   **Gateway Performance:** Refactoring to compress archived history during idle time and releasing the idle tokenizer to improve foreground startup performance.

### 4. Community Hot Topics
The most discussed items today reflect a push toward reliability and cross-platform compatibility:
*   **#6964 (Open, 0 comments):** *"Fix(providers): preserve replies with inconsistent prompt usage."* This is the most critical technical item currently, addressing a crash where cache read/write counts exceeding input tokens destroy the generated reply.
*   **#6925 (Closed):** *"Local GPU Detection and Usage."* This closed enhancement highlights user demand for better hardware visibility and local acceleration support.
*   **#6966 (Open):** *"Feature request: Bowmark as an opt-in web_search provider."* This indicates a growing ecosystem interest in specialized search providers beyond the standard 14 supported options.

### 5. Bugs & Stability
Two high-severity stability issues were reported or fixed today:
*   **#6929 (Open):** *"Usage: an upstream cache count above prompt_tokens raises ValueError and destroys the already-generated reply."* This is a critical bug where the model's generated answer is discarded if the usage metadata is malformed. A fix PR (#6964) was merged today to address this exact issue.
*   **#6805 (Open):** *"Vision: some inbound images fail silently → provider 502 → silent retry without images."* Reported on Nov 25, this issue describes a silent failure mode when processing images, though it has seen 8 comments and updates as recently as Dec 3, suggesting active investigation.

### 6. Feature Requests & Roadmap Signals
Feature requests today are diversifying the agent's capabilities:
*   **#6965:** Reports defects with the default model (shutdown date), cache routing, and duplicate conversation IDs from `xai_grok`.
*   **#6802:** Proposes adding **Lexmount Web Fetch** as an optional reader for `web_fetch`, joining the existing Jina Reader and local extraction options.
*   **#6928:** A closed enhancement requesting a "Free cloud computer for nanobot users" (real browser + desktop via MCP), suggesting users are hitting the limits of local execution and seeking remote sandboxing solutions.

### 7. User Feedback Summary
Users are experiencing a mix of "it just works" stability (evidenced by the high merge count) and specific friction points. The most prominent pain point is the **silent failure of image processing** and **malformed usage metadata crashing the UI**. There is also a clear demand for better local GPU utilization and the ability to offload complex tasks to remote cloud browsers, indicating that while the core agent is functional, its interaction with vision and remote resources needs refinement.

### 8. Backlog Watch
*   **#6925 (Local GPU Detection):** While closed, this remains a key backlog item. The feature request for GPU status display and local acceleration is fundamental for power users but may require maintainer prioritization regarding supported GPU vendors and drivers.
*   **#6805 (Vision Image Failures):** This issue has been open for nearly a week with 8 comments. It requires maintainer attention to diagnose why iPhone JPEGs trigger 502 errors and silent retries, potentially affecting the core "show me what this image depicts" use case.
*   **PR #6714 (Conflict: continue channel sessions):** Open since Nov 18, this PR is essential for cross-platform continuity (Telegram to WebUI) and should be reviewed to prevent context loss for users switching devices.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent Project Digest
## 2026-12-04

### 1. Today's Overview
The Hermes Agent project shows robust activity with 19 open issues and 50 open PRs updated in the last 24 hours. The project is in an active development phase, merging 5 PRs while maintaining a healthy backlog of 18 active issues and 45 pending PRs. A notable trend today is the concentration of fixes and features targeting the redesigned Desktop interface, alongside infrastructure improvements to the gateway and MCP systems. The volume of activity suggests a push toward stabilizing the recent redesign (#152168) and addressing compatibility gaps before the year's end.

### 2. Releases
No new releases were published today. The latest merge commit `b62d59b` (referenced in issue #163051) introduced the redesigned Desktop shell as the default on 2026-12-02, but no formal version bump accompanied this milestone. Users on the `main` branch have access to the latest fixes, but there is no tagged release to migrate to at this time.

### 3. Project Progress
Five PRs were merged or closed today, representing significant polish across multiple subsystems:
*   **Desktop Polish (#163797, #163751, #163746, #163756):** A suite of UI/UX fixes including renaming "Plugins & skills" to "Hermes Market," fixing right-click menus, aligning composer controls, and preventing dead tab rows.
*   **MCP Reliability (#163801):** Fixes tool calls failing during MCP reconnection windows.
*   **Telegram Cron (#163800):** Preserves attachment destinations for scheduled jobs.
*   **Import Security (#163793):** Critical security fix ensuring restored scripts lose execute permissions by default.

### 4. Community Hot Topics
The most discussed issue today is **#143379** (120 comments), an RFC proposing "THE DOC-CHAIN SUBSTRATE'S NETWORK," which envisions a durable, provenance-preserving read/store/compaction cycle so agents can re-read compressed records without user repetition. This theoretical framework likely underpins long-term memory and compression goals. On the PR side, **#163793** (Import security) and **#163797** (Hermes Market rename) are the most visible current contributions, both addressing immediate usability and security concerns in the Desktop interface.

### 5. Bugs & Stability
Stability focus is currently on the Desktop redesign and import/export integrity. Critical bugs fixed today include:
*   **#163793:** Restored scripts retain execute permissions (Permission denied risks).
*   **#163788:** Background idle compaction fails to enable for existing sessions when global policy changes.
*   **#163785:** Anthropic thinking-signature recovery breaks on custom proxy base URLs.
*   **#163777:** Approval gates in Matrix/Gateway fleets die silently, leaving no durable markers.
A recurring pattern involves the redesigned Desktop sidebar and composer; issues #162961 and #163602 highlight alignment and searchability regressions in the new UI.

### 6. Feature Requests & Roadmap Signals
Feature activity is split between Desktop ergonomics and backend infrastructure. Notable requests include:
*   **#152136:** Configurable "Send shortcut" for the desktop composer (shift+Enter behavior).
*   **#126119:** CPU-pressure admission guard for the kanban dispatcher (currently memory-only).
*   **#163792:** Skill mutation logic to distinguish "duplicate" from "divergent approach."
*   **#163791:** Verification-on-stop improvements regarding tempfile paths.
These signals suggest a roadmap balancing user-facing customization with lower-level resource management and skill-graph integrity.

### 7. User Feedback Summary
User pain points are heavily concentrated in the **redesigned Desktop shell** (merged December 2nd). The most cited frustrations involve the composer action row vertical alignment (#162961, #163756), the loss of Unix file modes during import (#141088, #99259, #163793), and the search functionality gap in Settings menus (#163602). While the new interface is visually modern, users report functional regressions in file handling, navigation, and config discoverability. The "Permission denied" issue on script restoration (#163793) is a particularly acute security/usability friction point.

### 8. Backlog Watch
Several important items require maintainer triage or decision:
*   **#163789:** Worker persistence window (RECEIPT_RECOVERY_S 180s) is too brittle; the store should keep trying while the owner is alive, not just for a fixed window.
*   **#163794:** Prompt-cache warmer sending stale prefixes after cancellation during credential renewal—a race condition risk.
*   **#163791:** `verify-on-stop` ad-hoc verification impossible when tempdir lies inside the project root; `.jsonl` files treated as code.
*   **#86413:** Design question on the launch-directory contract, holding for seven backends because `terminal.cwd` carries no filesystem namespace.
*   **#143379:** The extensive RFC discussion (120 comments) on the Doc-Chain Substrate needs maintainer synthesis to determine if this becomes a roadmap feature or remains a theoretical proposal.

---
*Data source: GitHub API for nousresearch/hermes-agent, queried 2026-12-04. Activity metrics reflect the last 24-hour window.*

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw Project Digest**
*Generated on: 2026-12-04*
*Source: github.com/sipeed/picoclaw*

### 1. Today's Overview
The PicoClaw project shows minimal activity for 2026-12-04, with zero issues updated in the last 24 hours and a completely open issue queue. The primary driver of engagement today is automated dependency maintenance, as evidenced by four Pull Requests updated in the last day, all of which are dependency bumps for Go libraries (AWS SDK and Azure SDK). Overall, the project health appears stable but stagnant, with maintainers relying heavily on automated dependency updates to keep the codebase current.

### 2. Releases
No new releases were published today. The latest release history is currently unavailable, and there are no pending releases to announce.

### 3. Project Progress
Four Pull Requests were processed in the last 24 hours. Two were merged or closed, focusing on upgrading third-party Go dependencies. Specifically, `PR #3474` bumped `github.com/aws/aws-sdk-go-v2` from 1.42.0 to 1.48.0, and `PR #3473` updated `github.com/Azure/azure-sdk-for-go/sdk/azcore` from 1.22.0 to 1.24.0. Additionally, two historical PRs were closed: `PR #1558`, which merged fixes from several older PRs, and `PR #2810`, a large sync operation that aligned the project with upstream changes and restructured the agent loop and tool organization.

### 4. Community Hot Topics
The most active discussion today centers on dependency management. `PR #3474` and `PR #3473`, both authored by `dependabot[bot]`, are the primary points of interest. These automated updates indicate a need to keep the Go runtime dependencies secure and compatible with latest library versions. While these PRs currently have zero comments or reactions, they represent the primary way the community interacts with the project's maintenance cycle.

### 5. Bugs & Stability
No bugs, crashes, or regressions were reported in the last 24 hours. The issue queue remains empty, suggesting a currently stable period for the project. Since no fix PRs were opened for bugs today, stability is maintained by default, though the lack of reported issues may also indicate a disengaged user base or a mature codebase with fewer critical bugs.

### 6. Feature Requests & Roadmap Signals
There are no feature requests or roadmap signals activity today, as the issue tracker is dormant. However, the structural changes seen in closed `PR #2810` suggest an ongoing effort to modularize the agent loop and reorganize tools into `pkg/tools/{fs,integration}/`. This restructuring likely addresses scalability and maintainability, signaling a roadmap focus on improving the internal architecture rather than adding user-facing features in the immediate term.

### 7. User Feedback Summary
User feedback is currently non-existent in the public tracker. The absence of comments on PRs and issues suggests a quiet user community or a user base that relies on the project internally without filing reports. The recent activity is purely maintenance-oriented, indicating that users may be satisfied with the current stability or simply not engaging with the issue tracker.

### 8. Backlog Watch
The most notable backlog item requiring maintainer attention is the dormant issue queue. With zero open issues and zero new activity, there is a risk of "bit rot" where outdated dependencies or unmerged PRs could cause future integration headaches. While the Dependabot PRs are being handled, the maintainers should monitor the long-term health of the `upstream/main` sync, especially given the large-scale restructuring performed in `PR #2810` earlier in the year.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw Project Digest**
**Date:** 2026-12-04
**Repository:** [nanocoai/nanoclaw](https://github.com/qwibitai/nanoclaw)

### 1. Today's Overview
NanoClaw shows moderate daily activity with 13 total updates in the last 24 hours (1 issue, 12 PRs). The project is in an active development phase focused on dependency management, bug fixes, and skill additions. A critical user-facing bug regarding Claude chat safeguards persists, while the team continues to iterate on the agent's core infrastructure and provider integrations. Overall project health appears stable, with a steady flow of merges and dependency bumps.

### 2. Releases
No new releases were published today. The latest tagged version remains `v2026.11.0`. Development activity is currently focused on the `main` branch and preparing hardened agent images for the current release series.

### 3. Project Progress
Twelve PRs were updated today, with 2 merged/closed and 10 remaining open.
*   **Merged/Closed:** PR #4630 ("bump cross-spawn") was closed to address a security vulnerability (CVE-2026-137199). PR #4626 ("Agent prompt: use cross-session context only when...") was closed, refining how cross-session context is applied in Slack DM threads.
*   **Feature Advancement:** Significant progress was made on Proton Mail integration. PR #4218 (native Proton Mail adapter) and PR #3726 (Proton Mail skill) were updated, moving the feature closer to deployment. Additionally, PR #4442 added the `/add-antigravity` skill, allowing agents to run on Google's Antigravity CLI and Gemini models.

### 4. Community Hot Topics
The most discussed item is **Issue #4625** ([bug] One safeguard refusal breaks a Claude chat until someone sends /clear). With 0 comments but 0👍, it highlights a critical usability flaw where a single Opus 5.5 safeguard refusal locks the entire chat session, requiring a `/clear` command to recover. This indicates a need for better state management after safety filters trigger.
On the PR front, **PR #4628** (fix startup plugin install) and **PR #4627** (add date to logs) are the most recent activities, focusing on developer experience and runtime stability.

### 5. Bugs & Stability
*   **Critical:** Issue #4625 describes a "lockup" bug where a Claude/Opus safeguard refusal prevents further messaging in a session. No fix PR is currently open for this specific issue.
*   **Medium:** PR #4032 (fix delivery failure reporting) has been open since October and addresses the problem of agents not being notified when messages permanently fail to deliver.
*   **Low/Build:** PRs #4599 (eslint bump) and #4630 (cross-spawn bump) are standard dependency updates addressing security and tooling stability.

### 6. Feature Requests & Roadmap Signals
The roadmap is currently crowded with skill and channel additions.
*   **Proton Mail:** The integration of `/add-proton-mail` and its accompanying adapter (#3726, #4218) is the most significant user-requested feature currently in flight.
*   **Antigravity:** PR #4442 introduces `/add-antigravity`, signaling a push towards multi-provider support and integration with Google's CLI tools.
*   **Deja Vu:** PR #4541 adds a `/add-deja` skill for container session search, indicating a focus on long-term memory and context retrieval for agents.

### 7. User Feedback Summary
Users are experiencing two primary friction points:
1.  **Safety Lockouts:** The inability to recover from a safeguard refusal without manually clearing the session (Issue #4625) is causing significant disruption to daily driver interactions.
2.  **Proton Mail Integration:** There is strong community demand for native Proton Mail support, as evidenced by the multiple PRs dedicated to the bridge and adapter.

### 8. Backlog Watch
*   **Issue #4625:** Requires immediate maintainer attention due to its impact on chat continuity.
*   **PR #4032:** Open since October 4th; this fix for permanent delivery failure reporting is long-overdue and should be prioritized to improve reliability.
*   **PR #4626:** Recently closed, but the underlying cross-session context logic may still need review to ensure the fix fully resolves Slack thread isolation edge cases.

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

Here is the structured project digest for LobsterAI based on the 2026-12-04 data.

### **1. Today's Overview**
LobsterAI experienced a highly active development day on 2026-12-03, with 13 pull requests merged and 2 new issues opened. The project remains in a state of rapid iteration, primarily focusing on remote application stability, connector reliability, and decision-model flexibility. Despite the high volume of closed PRs, the two newly raised issues highlight critical UX gaps in the desktop interface and account management, suggesting a need for balance between new feature deployment and polish.

### **2. Releases**
No new releases were published today. The project continues to operate on a rolling release model via the main branch, with the latest merged changes integrated directly into the codebase.

### **3. Project Progress**
A total of **13 PRs were merged/closed** today, reflecting significant momentum in core infrastructure and connector management.
*   **Remote Application Stability:** Several PRs (e.g., #3286, #3283, #3282) focused on recovering turn outcomes and repairing policy-notice turns within the remote application pipeline, indicating active refinement of the "Remote" feature set.
*   **Connector & Marketplace Improvements:** PR #3285 and #3277 addressed marketplace tab alignment, Qichacha sign-in completion, and authorization recovery mechanisms for connectors like Enterprise WeChat and Feishu.
*   **Packaging & Infrastructure:** PR #3280 fixed packaging validation for new remote workers, moving away from fixed-limits to a manifest-based validation system.

### **4. Community Hot Topics**
The most discussed items center on usability and accessibility.

*   **#3289 [OPEN] DSH Web View Missing Entry (1 Comment, 0 👍):** This is the most critical UX issue today. Users report that the "Open DSH Ecosystem View" button has vanished from the desktop settings page, leaving "Web View" plugins (like `DS Harness Remote`) without a discoverable interface. The language pack still references the button, but the frontend rendering has lost the callback. This represents a regression in the discoverability of the DSH ecosystem.
*   **#3288 [OPEN] Account Suspension Appeal (1 Comment, 0 👍):** A user reports their phone number account was abruptly disabled, blocking all access to the web and client interfaces. The inability to retrieve the `uid` to file an appeal highlights a significant friction point in the authentication and account recovery flow.

### **5. Bugs & Stability**
The merged PRs indicate a focus on stabilizing remote workflows.
*   **Recovered Turns:** PR #3286 and #3283 address the preservation of turn outcomes after idle job settlements and verified settlements, respectively. These fixes are essential for preventing data loss in long-running remote agent sessions.
*   **Policy Notice Recovery:** PR #3282 focuses on repairing "policy-notice turns" and recovering legacy input fences, suggesting fixes for permission dialogs or policy prompts that were previously breaking the user flow.

### **6. Feature Requests & Roadmap Signals**
The most significant roadmap signal comes from PR #3287, which adds support for compatible models like **Clef** in the decision-model configuration.
*   **Clef Model Support:** Previously fixed to send `model: jev-latest`, the system now allows configurable model IDs and API keys per channel. This opens the door for users to integrate Radeon Cloud models or other OpenRouter-compatible alternatives, signaling a roadmap shift toward model-agnostic decision layers.

### **7. User Feedback Summary**
Users are experiencing two distinct pain points:
*   **Desktop Accessibility:** The disappearance of the DSH Web View entry (#3289) frustrates users who rely on local plugin interfaces, making installed features "invisible" within the UI.
*   **Account Recovery:** The abrupt account lockout experienced by user @Leon-Algo (#3288) creates a "hard wall" where users cannot log in, cannot find their `uid`, and have no clear path to restoration via the official channels.

### **8. Backlog Watch**
*   **#3289 (Open Issue):** Requires immediate maintainer attention to restore the missing UI entry point for DSH Web Views. This is a regression that impacts the usability of specific plugin types.
*   **#3288 (Open Issue):** Requires a maintainer or moderator response to assist the user in recovering their account, as the current UI provides no path for appeal or `uid` retrieval.
*   **PR #3287 (Open PR):** While open, this PR represents a valuable feature addition (Clef support) that should be reviewed for merge to enhance the decision-model flexibility of the platform.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis Project Digest
**Date:** 2026-12-04

## 1. Today's Overview
Moltis shows minimal activity as of 2026-12-04, with only a single issue updated in the last 24 hours and no new pull requests merged. The project appears to be in a maintenance phase, with community focus currently centered on a single bug report regarding Matrix direct-chat classification. While the lack of new releases and PR activity suggests stabilization, the solitary issue update indicates ongoing, if limited, developer engagement.

## 2. Releases
No new releases were published today. The project has no tagged releases in the observed period. Users should refer to the main branch for the latest features and bug fixes, as no formal versioned packages were distributed in the last 24 hours.

## 3. Project Progress
Zero pull requests were merged or closed today. Development activity is currently stalled, with no code contributions merging into the codebase. The project's progress is entirely dependent on the resolution of the single open issue or the arrival of new contributors.

## 4. Community Hot Topics
The community's primary focus is Issue #1333, the most active discussion thread currently. This bug report concerns the preservation of direct-chat classification within the Matrix protocol, specifically enabling operators to utilize tools in 1:1 direct messages. With one comment and zero likes, the issue reflects a specific technical constraint rather than broad user demand, but it highlights the project's ongoing integration with the Matrix communication standard.

*   **Issue #1333:** [Matrix: Preserve direct-chat classification so operators can use tools in 1:1 DMs](https://github.com/moltis-org/moltis/issues/1333)

## 5. Bugs & Stability
The only activity today stems from Issue #1333, classified as a bug. The report details a functional limitation within the Matrix direct-chat flow, where the current implementation prevents operators from accessing tools during 1:1 direct messages. No fix pull request exists at this time, meaning this stability concern remains unresolved and active.

*   **Issue #1333:** [Matrix: Preserve direct-chat classification so operators can use tools in 1:1 DMs](https://github.com/moltis-org/moltis/issues/1333)

## 6. Feature Requests & Roadmap Signals
No new feature requests or roadmap signals were generated today. The existing issue #1333 serves as the primary indicator of user needs, specifically focusing on operational workflows within Matrix 1:1 contexts rather than generic feature additions. No clear signals for upcoming functionality beyond the current bug fix pipeline were detected.

## 7. User Feedback Summary
User feedback is currently sparse, represented solely by the single bug report. The pain point centers on the inability of operators to use tools within personal 1:1 Matrix direct messages, suggesting a gap between group-chat operational capabilities and 1:1 direct-chat functionality. This indicates a need for protocol-specific handling of direct-message tool classifications.

## 8. Backlog Watch
**Issue #1333** represents the critical backlog item requiring maintainer attention. Created and updated on 2026-12-03, this issue has yet to receive a code fix or a maintainer response beyond the initial report. Given its age (one day old at time of digest) and its impact on operator workflows in Matrix 1:1 DMs, this warrants prioritization to prevent user frustration and ensure the tool's operational parity across chat modalities.

*   **Issue #1333:** [Matrix: Preserve direct-chat classification so operators can use tools in 1:1 DMs](https://github.com/moltis-org/moltis/issues/1333)

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest
**Date:** 2026-12-04

## 1. Today's Overview
CoPaw (agentscope-ai/QwenPaw) shows moderate development velocity with 10 issues and 50 PRs updated in the last 24 hours. The issue queue is balanced with 7 open/active bugs and 3 closures, indicating steady triage activity. The 50 PRs include 38 open feature/fix contributions and 12 merged closures, reflecting an active development pipeline. A single beta release (v2.3.1-beta.2) was finalized today, suggesting the project is preparing for a stable v2.3.1 launch. Overall health appears healthy, with maintainers actively merging contributions and addressing user-reported stability concerns.

## 2. Releases
**v2.3.1-beta.2** (Released: 2026-12-03)
*   **Changes:** This beta release includes critical bug fixes for plugin error logging, console configuration stability, and test cleanup. Key fixes address unhandled errors in RPC request handlers and prevent a tool configuration refresh loop in the console.
*   **Breaking Changes/Migration:** As a beta patch, it is a minor iteration on v2.3.1-beta.1. No breaking changes are noted in the changelog, but users on older versions should upgrade to access the latest stability improvements.
*   **Link:** [v2.3.1-beta.2 Release](https://github.com/agentscope-ai/QwenPaw/releases/tag/v2.3.1-beta.2)

## 3. Project Progress
Today saw significant progress in the console and plugin ecosystems. **38 PRs were opened** and **12 were merged/closed**.
*   **Merged Highlights:**
    *   **PR #9047:** Released v2.3.1b3 and retired the beta.2 recovery branch.
    *   **PR #9029:** Added parsing for Feishu location messages, resolving silent drops of location data.
    *   **PR #9057:** Added warnings when stale plugin tool handles are rejected during hot reloads.
    *   **PR #8376:** Added support for PowerContext prepared context and Artifact APIs, enhancing memory features.
    *   **PR #8610:** Introduced compact tool call display formats across channels.
*   **Ongoing Merges:** Work continues on local model integration (PRs #8647, #8648, #8649) and console refinements (PR #9033 for session switching guards).

## 4. Community Hot Topics
The most active discussions today center on stability and media handling.
*   **Issue #8184 (Doom-loop gate):** A critical bug where the "doom-loop gate" terminates legitimate task-authorized polling, causing false success records. This has 5 comments and is a high-priority stability concern.
*   **Issue #8979 (chats.json):** Reports untouched session files and missing registered chats, with 3 comments.
*   **PR #9029 (Feishu location):** High community interest in messaging platform integration fixes.
*   **PR #8610 (Compact tool calls):** Users are requesting cleaner UI displays for tool calls, indicating a focus on user experience.

## 5. Bugs & Stability
Several stability and crash bugs were reported or fixed today:
*   **Critical:** **Issue #8184** (Doom-loop gate) is the most severe open bug, risking task failure during legitimate background processing.
*   **High:** **Issue #7775** (Max_iters ending turn prematurely) remains open; users report turns ending without final answers or warnings.
*   **Medium:** **Issue #9035** (HTTP crypto error) blocks message sending over plain HTTP when a turn is running, a regression in v2.3.1b2.
*   **Fixed:** **PR #9057** addresses stale plugin tool handle rejections, and **PR #8610** improves tool call formatting to reduce clutter.

## 6. Feature Requests & Roadmap Signals
User requests focus on long-running task stability and media support.
*   **Issue #5101** (Optimize Agent Loop) is an old but highly relevant question from June, requesting loop optimizations for stable long-term automatic task execution. This signals a demand for robustness in multi-step workflows.
*   **PR #8974** (Recognize max_input_tokens) and **#8906** (_first_text_in_list bugs_) indicate ongoing work to improve provider discovery and response parsing reliability.
*   **Future Focus:** The volume of PRs related to GPU/MLX engines (#8647, #8649) and local models suggests a roadmap shift toward heterogeneous computing support.

## 7. User Feedback Summary
Users are experiencing a mix of performance and functionality growing pains.
*   **Satisfaction:** The recent beta release (v2.3.1-beta.2) is welcomed for fixing refresh loops and RPC errors.
*   **Dissatisfaction:** **Issue #9056** highlights user dissatisfaction with performance degradation when running on NAS, with users noting the current version is "much slower" and "less smooth" than previous versions, suspecting memory bloat from accumulated features.
*   **Usability:** The "compact tool call" feature (PR #8610) is well-received as a UI improvement to handle the increasing feature set mentioned in the performance feedback.

## 8. Backlog Watch
Several important items require maintainer attention in the backlog:
*   **Issue #8184:** The doom-loop gate bug is the top priority; it has been open since October 12 and persists despite the recent beta release.
*   **Issue #7775:** The "max_iters" preemption bug has been open since September 15 with no resolution, causing silent task failures.
*   **PR #8376:** The PowerContext memory API merge has been open since October 22; it is marked "Under Review" and may need a maintainer's final sign-off to advance the memory features.
*   **PR #8649:** The llama.cpp GPU controls PR, open since November 9, is size XXL and "Under Review," representing a major feature dependency for local model users.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

Here is the ZeroClaw project digest for 2026-12-04.

### 1. Today's Overview
ZeroClaw exhibits extremely high velocity today, with 50 pull requests updated in the last 24 hours. The project is in a state of active refactoring and stabilization, focusing heavily on provider compatibility and runtime safety. Three new issues were opened today, signaling rapid feature development and bug triage. The overall activity level is "very high," with a significant push toward infrastructure hardening (emergency stop, provider output retention) alongside user-facing feature shipping.

### 2. Releases
No new releases were published today. The latest release history is currently empty, indicating the project is operating on the `master` branch with bleeding-edge commits being merged continuously.

### 3. Project Progress
A significant volume of merges and updates occurred today, primarily in the "providers" and "runtime" domains. Key advancements include:
*   **Emergency Stop Hardening:** PR #12797 was updated, making the running daemon the owner of the emergency-stop state and introducing OTP-based resume functionality (phase 1 of #9390). This marks a critical stability improvement.
*   **Provider Output Retention:** Multiple PRs (#12999, #12997, #12988, #12987) focus on preserving "alternate reasoning," "partial output," and "compatible content" across various LLM providers (Ollama, OpenAI-compatible, Bedrock, OpenRouter). This aims to prevent data loss during streaming or failure scenarios.
*   **Goal Mode:** PR #12995 adds functionality to edit objectives and start paused goal modes, enhancing the agent's operational control.

### 4. Community Hot Topics
The most active discussion centers on **provider stability and output integrity**.
*   **PR #12999** ("preserve alternate reasoning and partial output fields") and **PR #12997** ("retain incomplete Ollama responses before failure") are top priorities, addressing a common pain point where model "thoughts" or intermediate steps are lost.
*   **Issue #12998** is the newest hot topic, reporting a regression where Discord and Matrix multi-message mode drops pre-tool narration after a recent change (#12992). This is currently the most urgent user-facing bug.
*   **PR #12995** ("feat(goal): edit objectives and start paused") is highly relevant to power users managing complex agent workflows.

### 5. Bugs & Stability
Three bugs were reported today, ranging from minor to degraded behavior:
*   **S2 Severity:** **Issue #12998** – Discord/Matrix multi-message mode dropping pre-tool narration. This degrades the user experience by hiding the model's reasoning before it calls a tool.
*   **S3 Severity:** **Issue #12956** – An empty skill directory blocks that skill name permanently. This is a minor but annoying usability bug in the skill creation pathway.
*   **Dependency:** **Issue #12992** (the root cause of #12998) deals with whitespace normalization at tool-call stream seams, which is a technical fix for stream formatting.

### 6. Feature Requests & Roadmap Signals
The roadmap is heavily weighted toward **provider parity and control**.
*   **Goal Mode Refinement:** The acceptance of PR #12995 suggests the "Goal Mode" (referenced in Issue #10341) is moving from tracker status into actionable UI features ("edit objectives").
*   **ACP Checkpointing:** PR #12996 introduces "checkpoint ACP output before display and deadlines," indicating a roadmap focus on reliable session persistence and crash recovery.
*   **New Providers:** The addition of **SpecStream** as a web search provider (PR #12994) signals an expanding ecosystem of integrated search tools.

### 7. User Feedback Summary
User feedback today highlights two distinct pain points:
*   **The "Lost Narration" Frustration:** Users on Discord/Matrix are experiencing a regression where the model's internal monologue or pre-tool text disappears in multi-message modes. This breaks the conversational flow and transparency.
*   **Skill Namespace Collisions:** The skill directory bug (#12956) reflects a frustration with state management, where users cannot reuse skill names after stopping and starting attempts, hindering iterative development.

### 8. Backlog Watch
Several items require maintainer attention to unblock the high PR volume:
*   **PR #12797 (Emergency Stop):** While updated, it requires confirmation that the "running daemon as owner" model is the correct architectural decision before full merge.
*   **Issue #10341 (Goal Mode Roadmap):** This is a high-priority tracker linking decisions from PRs #8303, #9702, and #9703. Maintainers need to ensure the V1/V2 implementations align so the V3 "future work" does not create fragmentation.
*   **PR #12459 (Web Voice for OIDC):** This PR has been "blocked" since Nov 15. With a re-review completed on Dec 1, it is ready for final merge to enable browser voice features for authenticated sessions.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*