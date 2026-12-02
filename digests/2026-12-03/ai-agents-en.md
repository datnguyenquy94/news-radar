# OpenClaw Ecosystem Digest 2026-12-03

> Issues: 243 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-02 21:13 UTC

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
**Generated:** 2026-12-03

## 1. Today's Overview
OpenClaw (github.com/openclaw/openclaw) shows healthy development momentum with 243 active issues and 500 open PRs merged in the last 24 hours. The project processed 243 issue updates and 500 PR merges, indicating active maintenance. Two new releases were published today: `v2026.12.1` and the beta `2026.12.1-beta.4`. Community activity is high, with recent focus on gateway stability, plugin management, and cross-platform compatibility fixes.

## 2. Releases
**v2026.12.1** and **2026.12.1-beta.4** released today.
- **v2026.12.1**: General release with standard bug fixes and stability improvements.
- **2026.12.1-beta.4**: Highlights include Gateway restarts and reconnects where accepted messages stay queued across graceful restarts, retry notices warn when earlier work may already have run, and channel turns can continue after a scheduled account reconnect. (#204848, #208406, #208736)

## 3. Project Progress
**500 PRs merged/closed in the last 24 hours.** Key merged changes include:
- **PR #211022**: Fix resume Voice Wake when a microphone becomes available
- **PR #210926**: Remove three sources of stale exports from dependency checks
- **PR #210992**: Allow users to skip newer databases when resetting OpenClaw
- **PR #211021**: Quiet repeated CLI history truncation warnings
- **PR #210125**: Limit repeated actions by opted-in tools during agent retry loops
- **PR #209002**: Add acknowledgment reaction on Feishu messages accepted by the bot

## 4. Community Hot Topics
- **#204775** (107 comments): Design tracking the OpenClaw update path on `main` - what has landed, how updates work, and what remains. High community interest in the update mechanism.
- **#164294** (44 comments): Gateway state DB WAL auto-checkpoint never completes, pinned by in-process reader. Persistent infrastructure issue.
- **#209164** (11 comments): Memory provenance silently removes USER.md and MEMORY.md from agent context - a privacy/security concern for power users.
- **PR #210953**: Fix Slack button taps having no sender field - improves accountability in Slack integration.
- **PR #210990**: Fix Google Access blocked page during plan sign-in - addresses OAuth flow friction for Google AI Ultra plan users.

## 5. Bugs & Stability
**Critical bugs reported today:**
- **#205566** (8 comments): Control UI replies never complete - 360s reply watchdog aborts pre-flight auto-compaction/memory flush on long sessions.
- **#164294** (44 comments): Gateway state DB WAL auto-checkpoint never completes since boot - blocks normal operations.
- **#154812** (16 comments): Gateway runaway RSS outside V8 heap causes OOM and shutdown timeout at ~9.32 GiB.
- **#159499** (8 comments): On Windows, `gateway ready` takes ~220s due to two sequential plugin-registry phases (175s total).
- **#203065** (11 comments): macOS app-owned bundled Gateway service stays on stale version, enters credential recovery loop.

**Fix PRs identified:** Several PRs address gateway restart issues (#204848, #208406, #208736 mentioned in beta release notes), stale export cleanup (#210926), and database reset improvements (#210992).

## 6. Feature Requests & Roadmap Signals
- **#209164**: Memory provenance feature to quarantine (not remove) USER.md/MEMORY.md from agent context - indicates demand for better untrusted content handling.
- **#194300**: Configurable model, thinking level, and token budget for background Skill Workshop reviews - request for more customization of self-learning features.
- **#143387**: Android notification QoL with session-aware alerts and cross-device suppression - ongoing proposal status.
- **#204775**: Update path design - the main design issue tracking all update-related work.

## 7. User Feedback Summary
**Pain points:**
- Gateway performance degradation over time (runaway RSS, WAL checkpoint blocking)
- Update/repair processes failing or getting stuck (notably #164986: repair fails at finalize:plugins)
- Long startup times on Windows (220s ready time)
- Plugin management issues causing stalls and crashes
- Cross-platform inconsistencies (macOS credential loops, Windows plugin registry delays)

**Satisfaction indicators:** The high volume of merged PRs (500 in 24h) suggests maintainers are responsive. Beta release notes indicate active work on gateway restart reliability, which addresses a key pain point.

## 8. Backlog Watch
- **#204775**: Design issue with 107 comments - needs maintainer decision on update path completeness.
- **#164294**: WAL checkpoint blocked since boot (44 comments) - infrastructure issue requiring architectural fix.
- **#154812**: Runaway RSS issue (16 comments) - may need heap profiling or memory management changes.
- **#210871**: Closed but noteworthy - fix for automations returning when accounts return, showing active work on account lifecycle management.
- **#209164**: Memory provenance feature with 11 comments - feature needing design review and implementation.

*Data source: GitHub OpenClaw repository, captured 2026-12-03. Issues and PR counts reflect last 24-hour activity.*

---

## Cross-Ecosystem Comparison

**Cross-Project Analysis: AI Agent & Personal AI Assistant Open-Source Ecosystem**
*Data compiled from community digests dated 2026-12-03*

### 1. Ecosystem Overview
The personal AI assistant and agent open-source ecosystem in late 2026 is characterized by a bifurcated landscape of high-velocity infrastructure projects and specialized tooling platforms. The community is actively balancing rapid feature iteration—driven by provider compatibility and WebUI refinements—with critical stability work focused on sandbox security, session persistence, and cross-platform deployment. While projects like OpenClaw and ZeroClaw exhibit enterprise-grade robustness and high merge throughput, others like NanoBot and PicoClaw focus on accessibility and aggregation. A unifying trend is the shift from "feature hunger" toward "usability and polish," with maintainers prioritizing reliability, security hardening, and local model integration to lower the barrier to entry for diverse user bases.

### 2. Activity Comparison

| Project | Issues Updated | PRs Merged/Closed | Release Status | Health Score |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 243 | 500 | v2026.12.1 & Beta | 8/10 |
| **ZeroClaw** | 5 | 50 | RC/Pre-v1.0 | 7/10 |
| **Hermes Agent** | 20 | 15 | v0.23.6 (Dec 1) | 6/10 |
| **NanoBot** | 8 | 50 | None Recent | 6/10 |
| **NanoClaw** | 4 | 12 | v2026.11.0 | 7/10 |
| **CoPaw** | 15 | 36 | v2.2.2.post1 | 8/10 |
| **LobsterAI** | 0 | 8 | v2026.12.2 (Dec 2) | 7/10 |
| **PicoClaw** | 1 | 7 | Not Specified | 6/10 |
| **Picoclaw (sipeed)** | ~1 | 5 | Not Specified | 5/10 |

### 3. OpenClaw's Position
OpenClaw occupies the "core reference" tier of the ecosystem, distinguished by its monumental merge throughput (500 PRs in 24h) and active release cadence. **Advantages vs peers:** It serves as the most comprehensive "core" platform, handling gateway stability, plugin management, and cross-platform compatibility at a scale unmatched by specialist projects. **Technical approach:** It employs a robust, plugin-oriented architecture with a focus on gateway restarts and memory provenance, differentiating it from NanoClaw's local-llm focus or ZeroClaw's security-centric refactoring. **Community size:** While precise MAU data is absent, the 243 active issues and high PR volume indicate a substantial, engaged contributor base compared to the smaller, more focused nuclei of PicoClaw or ZeptoClaw.

### 4. Shared Technical Focus Areas
Across the ecosystem, several critical requirements emerge:
*   **Gateway & Infrastructure Stability:** OpenClaw, ZeroClaw, and Hermes Agent all report critical bugs regarding WAL checkpoints, RSS growth, and daemon config leaks. This indicates a maturing industry focus on production-grade reliability rather than just feature velocity.
*   **Provider Integration & Compatibility:** NanoBot, CoPaw, and PicoClaw show intense activity around Bedrock, Ollama, and domestic model (zleap) integration, reflecting the fracturing AI model landscape and the need for abstraction layers.
*   **Local Model & Ollama Workflow:** NanoClaw and PicoClaw are actively merging PRs for "one-command" Ollama launches and local provider payloads, signaling a strong industry trend toward local-first AI deployment to mitigate API costs and latency.

### 5. Differentiation Analysis

| Dimension | OpenClaw | ZeroClaw | Hermes Agent | NanoBot | CoPaw |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Focus** | General-purpose Agent Platform | Security-hardened Session Layer | Desktop AI Assistant | Lightweight WebUI Polish | Multi-agent Orchestration |
| **Target User** | Power users / Infrastructure | Security-conscious Deployers | End-users / Admins | Developers / Hobbyists | Researchers / Power Users |
| **Architecture** | Plugin-heavy, Gateway-centric | Rust-focused, Policy-driven | Electron/CLI hybrid | Python/JS WebUI | React/Console hybrid |
| **Release Cadence** | Frequent (Daily/Weekly) | High-velocity Pre-1.0 | Point-releases (v0.23.6) | Rapid polish cycles | Active feature branches |

### 6. Community Momentum & Maturity
The ecosystem is segmented into distinct activity tiers:
*   **Rapid Iterators:** OpenClaw, ZeroClaw, and NanoBot are in high-velocity cycles, merging 50+ PRs daily or weekly, prioritizing speed and polish.
*   **Stabilizing Platforms:** Hermes Agent and CoPaw are post-major-release, focusing on closing bug backlogs and refining UI/UX (e.g., Hermes' Windows button issues, CoPaw's console localization).
*   **Mature/Stable:** LobsterAI has released v2026.12.2 and appears to be in a "sprint mode" clearing a empty issue queue, indicating a healthy, finished product cycle.
*   **Niche/Small:** PicoClaw and Picoclaw (sipeed) show low activity, focusing on specific integration requests (AI/ML API) and maintenance merges.

### 7. Trend Signals
*   **Security as a Prerequisite:** The merging of security-critical PRs in ZeroClaw (#12800) and the focus on sandbox escapes across OpenClaw and ZeroClaw indicates that "production-ready" status now requires hardened sandbox policies as a baseline.
*   **The Rise of Local-First:** A clear signal from NanoClaw, PicoClaw, and CoPaw is the demand for local model integration (Ollama, domestic models) to reduce dependency on closed APIs and enable offline capabilities.
*   **Platform Fragmentation & Abstraction:** The simultaneous focus on Bedrock fixes (NanoBot), Google OAuth friction (OpenClaw), and domestic model integration (CoPaw) highlights the challenge of supporting a diverse, multi-provider AI ecosystem. Developers value projects that provide aggregation layers or robust compatibility shims.
*   **UI/UX as a Differentiator:** With core functionality maturing, projects like LobsterAI and NanoBot are investing heavily in "Liquid Glass" aesthetics and console polish, recognizing that user experience is the final barrier to mass adoption.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

Here is the NanoBot project digest for 2026-12-03.

### 1. Today's Overview
NanoBot shows healthy recent activity with 50 PRs and 8 issues updated in the last 24 hours, indicating a rapid release cadence. The project is currently in a "polish and stability" phase, with a significant focus on WebUI refinements and provider integrations. Despite the high volume of changes, new releases have not been published recently, suggesting the team is squashing fixes and refining features rather than hitting major milestones.

### 2. Releases
**No new releases** were published in the last 24 hours. The project has not tagged a new version since the last digest period. Users should expect the current git HEAD to contain all the bug fixes and features from the merged PRs listed below.

### 3. Project Progress
The last 24 hours saw a massive influx of merged PRs (43 closed), driven largely by user `chengyongru`. Key advancements include:
*   **WebUI Polish:** Significant UI/UX improvements, including fixing Mac titlebar actions, restoring chat composer insets, and centering the overview selection checkmark.
*   **Provider Stability:** Critical fixes for Bedrock providers, specifically enabling prompt caching (#6904) and resolving Claude Opus 4.8/5 model errors related to temperature and reasoning effort (#6913).
*   **Memory & Session Management:** Fixes to preserve session history during compaction failures and routing idle compaction notices to forked topics.

### 4. Community Hot Topics
The most discussed items currently are the new feature requests rather than bug fixes.
*   **Local GPU Detection (#6925):** An open issue with 0 comments/upvotes requesting visibility into GPU resources for local AI workloads. This signals a growing user base with hardware capable of local acceleration.
*   **Inline Image Processing (#6833):** An open enhancement requesting toggles, format selection, and caching for inline images. This has 3 comments and highlights a persistent pain point for users in multi-turn agentic conversations.
*   **WebUI "Liquid Glass" (#6927):** An open, lighthearted enhancement adding "optical" WebUI surfaces. While low priority, it reflects the project's focus on modern, aesthetic interface design.

### 5. Bugs & Stability
Bug fixes dominated the activity today. Notable stability improvements include:
*   **Bedrock Claude Errors (#6913, #6904):** Two related closed PRs fixing Claude Opus 4.8/5 model failures. These addressed `temperature` deprecation and enabled prompt caching, directly resolving the "every request fails" issue reported in Issue #6912.
*   **Gemini Tool-Call Failures (#6825):** A closed bug fix regarding streaming parallel tool calls and 400 errors on leading tool calls for Gemini OpenAI-compat endpoints.
*   **Telegram Message IDs (#6882):** A fix normalizing message IDs to prevent unreadable headers after restart.

### 6. Feature Requests & Roadmap Signals
Several user-requested features are currently open and awaiting implementation:
*   **Inline Image Controls (#6833):** Users want granular control over image encoding and caching to reduce CPU bottlenecks.
*   **GPU Visibility (#6925):** A demand for better hardware utilization metrics.
*   **WebUI Aesthetics:** The "Liquid Glass" and mobile layout PRs indicate a roadmap focused on user experience polish and visual modernity.

### 7. User Feedback Summary
Users are experiencing two primary categories of friction:
*   **Provider Compatibility:** Frustration with newer Claude models on Bedrock rejecting standard parameters like `temperature`, requiring specific patches to maintain compatibility.
*   **Image Handling:** Pain points regarding the lack of caching and format selection when processing inline images, leading to redundant local encoding work.

### 8. Backlog Watch
*   **Issue #6805 (Vision silent retry):** Open since Nov 25. A critical usability bug where iPhone photos are silently discarded (502 error) without informing the user. Despite 5 comments, no fix PR is currently merged, representing a risk of data loss/silent failure for vision users.
*   **PR #6881 (Security documentation):** Closed today, but watch this area for future security-related PRs as the project expands tool guards.
*   **Issue #6830 (Shell/SSRF gaps):** A long-standing documentation/compliance issue regarding shell path checks and SSRF guards that has seen recent activity but may need a maintainer's final sign-off on the proposed boundaries.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent Project Digest
**Date:** 2026-12-03

## 1. Today's Overview
Hermes Agent experienced high activity on 2026-12-02, the first day after the v0.23.6 stable release on December 1. A total of 20 issues and 50 PRs were updated in the last 24 hours, indicating an active development cycle focused on stabilizing the new release and addressing regressions from the recent Desktop redesign. The project maintainers appear to be in a "cleanup and stabilization" phase, with significant effort devoted to auto-formatting PRs and bug fixes targeting the Windows desktop and gateway components.

## 2. Releases
**v0.23.6** was released on **December 1, 2026**.
*   **Changes:** This patch release consolidates approximately 586 PRs merged since v0.23.5. It provides stable binaries for the CLI, Microsoft Store, Docker, and Hermes Cloud.
*   **Breaking Changes/Migration:** The release notes indicate that full curated notes for this window will ship with v0.24.0, suggesting significant internal changes or restructuring occurred that are not yet fully documented in the user-facing changelog.
*   **Links:** [v0.23.6 Release](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)

## 3. Project Progress
In the 24-hour window ending 2026-12-02, the project merged or closed **15 PRs** and had **35 open PRs** updated.
*   **Merged/Closed Highlights:**
    *   **Bug Fixes:** #162988 fixed a critical synchronization bug where background process status was stale across client reconnections. #146248 and #143841 addressed Kanban worker credential handling and OAuth token refresh issues.
    *   **UX Polish:** #163094 adjusted the `/capabilities` tab order to prioritize Plugins. #82822 added session steppers.
    *   **Automation:** Several PRs (#163143, #163138, #163132) were auto-generated `pnpm run fix` formatting updates, reflecting the project's heavy use of the `pnpm` ecosystem and CI auto-merge workflows.
*   **Links:** [Open PRs](https://github.com/NousResearch/hermes-agent/pulls?q=is%3Aopen+updated%3A2026-12-02), [Closed PRs](https://github.com/NousResearch/hermes-agent/pulls?q=is%3Aclosed+updated%3A2026-12-02)

## 4. Community Hot Topics
The most discussed items today centered on the new Desktop redesign and Windows-specific bugs.
*   **Most Active Issue:** #163128 ([Bug: Window buttons oversized/overhang frame on Windows/Linux](https://github.com/NousResearch/hermes-agent/issues/163128)) with 0 comments but high visibility due to its impact on the redesigned UI. Users report native title bar buttons clashing with the 48px chat bar.
*   **Feature Request:** #163144 requests telemetry for `hermes serve` event-loop stalls, indicating community interest in performance debugging tools.
*   **Links:** [Issue #163128](https://github.com/NousResearch/hermes-agent/issues/163128) | [Issue #163144](https://github.com/NousResearch/hermes-agent/issues/163144)

## 5. Bugs & Stability
A significant portion of today's 20 open bugs relate to the **Desktop Redesign** (merged default in #152168) and **Windows compatibility**.
*   **Critical/High Severity:**
    *   **#162864:** [Bug: Settings page close X overlaps native window close button on Windows](https://github.com/NousResearch/hermes-agent/issues/162864) - A UI overlap making the corner unreliable to click.
    *   **#163128:** [Bug: Window buttons oversized/overhang frame on Windows/Linux](https://github.com/NousResearch/hermes-agent/issues/163128) - Visual clipping of native controls.
    *   **#163135:** [Bug: Secrets shared uid 10000 in Docker mode blocks .env reads](https://github.com/NousResearch/hermes-agent/issues/163135) - Security/configuration issue in Docker deployments.
*   **Links:** [#162864](https://github.com/NousResearch/hermes-agent/issues/162864) | [#163135](https://github.com/NousResearch/hermes-agent/issues/163135)

## 6. Feature Requests & Roadmap Signals
Several P3/P2 feature requests suggest where the roadmap is heading post-v0.23.6.
*   **#163144:** Configurable event-loop stall thresholds for `hermes serve`.
*   **#163122:** Configurable timeouts for Codex app-server and Hermes-tools MCP startup (currently fixed at 15s and 30s).
*   **#163098:** A fix for Telegram in-band `SIGUSR1` restart losing updates, crucial for gateway reliability.
*   **#152996:** A long-standing feature request regarding `skills.create_dir` lifecycle management—the "curator never sees them" problem.
*   **Links:** [#163144](https://github.com/NousResearch/hermes-agent/issues/163144) | [#163122](https://github.com/NousResearch/hermes-agent/issues/163122)

## 7. User Feedback Summary
User feedback today highlights a mix of frustration with the recent UI overhaul and technical hurdles in deployment.
*   **UI Sentiment:** There is noticeable dissatisfaction with the "redesign" (referenced in issues #163051, #163092, #163091). Users report cluttered sidebars (no dividers/scrollers for plugin destinations), overlapping hover elements (⋮ button covering timestamps), and untranslated units in non-English locales (#163141).
*   **Deployment Pain:** The Docker user (#163135) reports a fundamental architectural issue where sharing uid 10000 across the gateway and tools prevents `.env` files from functioning correctly, a significant blocker for Docker-based users.
*   **Telegram Reliability:** The SIGUSR1 restart issue (#163098) represents a reliability concern for users running the Telegram gateway at scale.

## 8. Backlog Watch
These items require maintainer triage or have been open long enough to risk stalling:
*   **#163139:** [Bug: Handoff subagent background process invisible on composer bar](https://github.com/NousResearch/hermes-agent/issues/163139) - Open since Dec 2; impacts multi-agent workflow visibility.
*   **#163125:** [Bug: Desktop session sidebar stale on second client](https://github.com/NousResearch/hermes-agent/issues/163125) - Open since Dec 2; a sync issue for users running Hermes on multiple machines.
*   **#163145:** [Bug: Delegation children hang for hours on provider stalls](https://github.com/NousResearch/hermes-agent/issues/163145) - Open since Dec 2; a critical stability issue where `child_timeout_seconds=0` fails to cancel hanging tasks.
*   **#163051:** [Tracker: Desktop redesign bugs/regressions](https://github.com/NousResearch/hermes-agent/issues/163051) - A comprehensive tracker listing dozens of post-redesign issues; the maintainer's priority for closing the backlog.
*   **Links:** [#163139](https://github.com/NousResearch/hermes-agent/issues/163139) | [#163125](https://github.com/NousResearch/hermes-agent/issues/163125) | [#163145](https://github.com/NousResearch/hermes-agent/issues/163145)

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

Here is the PicoClaw project digest for 2026-12-03.

### 1. Today's Overview
The PicoClaw project experienced moderate activity on 2026-12-02, driven primarily by the merging of five legacy Pull Requests (#1543, #1555, #1558, #1559) that consolidated fixes and configuration updates from March 2026. A single new issue was opened regarding the integration of the AI/ML API as an OpenAI-compatible provider, signaling a push toward broader LLM aggregator support. Additionally, one minor web fix (#3483) was merged to improve DuckDuckGo result handling. Overall, the project is in a stable state with maintainers actively merging accumulated technical debt, while cautiously exploring new AI integration pathways.

### 2. Releases
No new releases were published today. The latest release history is not specified in the provided data, but the merging of PRs suggests a focus on stabilizing the existing codebase rather than launching new versioned features.

### 3. Project Progress
Seven Pull Requests were updated in the last 24 hours, though six were merges of older PRs from March and April 2026. The only new merge was **PR #3483**, which fixes a bug where DuckDuckGo snippets could be misaligned with their result titles. The other closures (#1543, #1555, #1558, #1559) were "fix: merge" events that bundled numerous older contributions, primarily related to launcher Dockerfiles, cron services, and QQ channel attachment handling, indicating a periodic cleanup cycle rather than immediate feature delivery.

### 4. Community Hot Topics
The most significant community interaction is **Issue #3484**, which requests adding the AI/ML API as a named OpenAI-compatible provider. With 0 comments but 0 likes, this is a feature request from the project maintainers (Lookoff-AIMLAPI) targeting the 400k+ user base of aimlapi.com. It highlights a demand for easier access to a wider variety of LLMs without modifying core code. On the PR side, **PR #3483** (DuckDuckGo fix) is the only recently active pull request receiving attention.

### 5. Bugs & Stability
Bug activity was low but specific. **PR #3483** addresses a stability issue in the web interface where DuckDuckGo results lacking snippets could cause text misalignment, potentially breaking the user experience for search-dependent workflows. No critical crashes or regressions were reported in the 24-hour window; the closed PRs represent maintenance fixes rather than emergency bug patches.

### 6. Feature Requests & Roadmap Signals
The primary roadmap signal is **Issue #3484** [Feature] Add AI/ML API as a named OpenAI-compatible provider. This suggests the project is moving toward becoming a more versatile AI agent platform. Users are looking for abstraction layers that allow switching between AI providers (like the 10,000+ models on ML API) seamlessly. This feature, if implemented, would likely be a major addition to the next stable release, positioning PicoClaw as a hub for diverse AI models.

### 7. User Feedback Summary
User feedback, inferred from the PR merges and the new AI/ML API issue, reveals two distinct user needs. Firstly, there is a need for robust integration with external communication channels (evidenced by the QQ channel attachment handling in closed PRs). Secondly, there is a growing need for AI/LLM orchestration, as users seek to utilize PicoClaw not just for chat, but as a gateway to various machine learning models. The merging of older PRs suggests maintainers are balancing new feature requests with the need to refactor existing infrastructure.

### 8. Backlog Watch
**PR #1543** (merged today) is a key item to watch; it merges five older PRs (#1520, #1519, #1518, #1515, #1517) related to Launcher Dockerfiles, Config docs, Cron service, Cron command, and Steering spec. While these were created in March 2026, their recent merging indicates the maintainers are finally closing the loop on long-standing configuration and deployment improvements. Additionally, **Issue #3484** remains open and uncommented, representing a potential blocker for users wanting to integrate the AI/ML API immediately.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw Project Digest**
*Generated for 2026-12-03*

### 1. Today's Overview
NanoClaw exhibits moderate but focused activity on 2026-12-03, with 4 new issues and 12 PR updates pushed in the last 24 hours. The project remains in active development, prioritizing infrastructure stability and provider integration. No new releases were published today, indicating the team is focused on stabilizing the v2026.11.0 cycle rather than launching new major versions. The issue queue is currently dominated by technical debt and compatibility fixes, while PR activity signals a push toward local model capabilities and test reliability.

### 2. Releases
**No new releases published today.**
The latest version remains **v2026.11.0**. With zero new releases in the last 24 hours, development effort is currently channeled into merged PRs and bug fixes rather than version bumps. Users on v2026.11.0 should expect continued incremental improvements via the image refresh pipeline.

### 3. Project Progress
**12 PRs were updated in the last 24 hours**, with 4 merged/closed and 8 remaining open.
*   **Merged/Closed Highlights:**
    *   **PR #3548**: Merged the "ollama launch nanoclaw" one-command local-model install feature, significantly lowering the barrier to entry for local LLM deployment.
    *   **PR #3547**: Merged engine seams for registry providers wrapping the Claude path, improving provider extensibility.
    *   **PR #3546**: Merged the local Ollama provider payload, enabling agent groups to route to local models.
    *   **PR #4621**: Merged a fix preserving UTF-8 across child output chunks, directly addressing a bug where status fields were mangled during stdout parsing.
*   **Open PRs of Note:** 8 PRs are open, including critical fixes for release workflow stability (#4618), Mattermost discovery test flakiness (#4619), and agent image version bumps (#4622, #4615).

### 4. Community Hot Topics
The most active discussion centers on **Infrastructure & Provider Stability**.
*   **Issue #1669** (2 comments): Concerns whether the Credential Proxy implementation risks Anthropic account bans due to OAuth reverse-proxy detection. This highlights a high-stakes compliance risk for users integrating Anthropic services.
*   **PR #4621 & #4620**: A direct technical pairing where the PR fixes the exact bug described in Issue #4620 (UTF-8 character mungling in status fields). The community is actively resolving output encoding bugs.
*   **PR #4618 & #4619**: Two related PRs fixing test reliability issues (#4618 addresses git fetch pruning; #4619 addresses Mattermost discovery timeouts), indicating a push for CI/CD robustness.

### 5. Bugs & Stability
**Critical stability issues reported today include:**
*   **Issue #4620** (0 comments, updated today): A crash/regression where UTF-8 characters spanning stdout chunks mangle status fields. This is marked as "bug" severity and directly impacts setup stability on macOS/arm64 environments.
*   **Issue #4616** (0 comments, updated today): Test failures in `release.test.ts` when global git config has `fetch.prune=true`, causing exit 128 errors. This blocks automated release workflows.
*   **Issue #4617** (0 comments, updated today): Flaky Mattermost discovery tests under load, resulting in unavailable configuration states.

**Fixes in Progress:** PR #4621 is the direct fix for #4620. PR #4618 aims to resolve #4616. Maintainers are actively merging these stability patches.

### 6. Feature Requests & Roadmap Signals
**Feature development is heavily focused on local AI and provider integration.**
*   **WebRouter Tool (PR #4600)**: Merged recently (created 2026-11-30), this adds a "keyless WebRouter tool skill" allowing NanoClaw groups to search the web via a local MCP server. This signals a roadmap trend toward reducing API key dependencies and enabling offline/web-capable agents.
*   **Ollama Ecosystem**: Three merged PRs (#3546, #3547, #3548) in August/December focus on integrating local Ollama models, suggesting a strategic push for "local-first" AI capabilities.
*   **Predictions**: The next minor release (likely v2026.12.0) will likely feature refinements to the local Ollama workflow and the WebRouter tool, along with the stability fixes currently in PR review.

### 7. User Feedback Summary
**User pain points revolve around developer experience and integration stability.**
*   **Positive**: The "one-command" Ollama launch feature (#3548) is highly valued by the community for simplifying local AI setup.
*   **Frustration**: UTF-8 output handling (#4620) and git config conflicts (#4616) represent recurring friction points for users on macOS/arm64 systems and those using standard git configurations.
*   **Satisfaction**: The carrier of sender/bot workspace information (PR #4078, merged recently) improves Slack integration clarity, indicating the team is responsive to communication platform needs.

### 8. Backlog Watch
**Items requiring maintainer attention:**
*   **Issue #1669**: Despite being created in April 2026, this issue remains open with only 2 comments. Given the risk of account bans, this requires a maintainer risk assessment or technical response to reassure the user base.
*   **Issue #4055**: Open since October 2026, this deals with channel re-arming on network failures. It is a latent stability risk for long-running agent processes.
*   **PR #4055**: The associated fix for channel re-arming has been open for ~2 months, awaiting maintainer merge to close the stability gap for channel adapters.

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

### LobsterAI Project Digest – 2026-12-03

**Today's Overview**
The LobsterAI project experienced a day of significant engineering activity, with 8 PRs merged and closed, indicating a focused push toward the recently released 2026.12.2 version. The merge activity centered on stabilizing the Windows execution environment, consolidating cloud sync UI, and enabling new remote control capabilities. Despite the high volume of closed tickets, the issue queue remains empty, suggesting the team is in a "sprint mode" clearing the backlog rather than addressing new user-reported bugs. The absence of new issues combined with the release of a monthly version suggests the project is transitioning from rapid feature development to refinement and polish.

**Releases**
*   **New Release:** v2026.12.2 (Released 2026-12-02)
*   **Summary:** This release appears to be a comprehensive stabilization and consolidation update. Key changes include the consolidation of cloud sync settings into a unified "Data & Privacy" page, fixes for Windows console window flickering during connector login, and the introduction of remote app functionality. There are no documented breaking changes for end-users in the provided PR summaries, though developers should note the internal script and ESLint adjustments bundled with the Windows builds.

**Project Progress**
Eight PRs were merged today, driving the project forward across multiple fronts:
*   **Windows Stability:** PR #3274 and #3270 focused on the "Windows connector" experience, specifically hiding console windows that briefly appear during authorization or status checks for Enterprise WeChat, Feishu, and DingTalk. This addresses a long-standing UX friction point for desktop users.
*   **Cloud Sync UX:** PR #3272 consolidated scattered sync entrypoints into a single "Settings → Data & Privacy" card, streamlining the user interface for account management and diagnostics.
*   **Remote Capabilities:** PR #3269 introduced "dsh remote connect" features, while PR #3268 extended paid media confirmation support to mobile remote control interfaces.

**Community Hot Topics**
While no new issues were opened in the last 24 hours, the most significant community discussion is reflected in the closed PRs:
*   **#3270 / #3274 (Windows Console Flicker):** These PRs highlight the community's sensitivity to desktop clutter and process management. The underlying need is for a "native-like" experience where AI tool integration does not disrupt the user's desktop environment.
*   **#3272 (Cloud Sync Consolidation):** This indicates users are seeking cleaner account management flows, with the sidebar being too cluttered with sync options.
*   **#3268 / #3269 (Remote & Connect Features):** These reflect a push toward decentralized control and integration with external media generation tools.

**Bugs & Stability**
The project appears stable regarding user-reported bugs, with **0 issues updated in the last 24 hours**. The most notable stability work today was the mitigation of "repeated console windows" (PR #3270) and the suppression of transient authorization consoles (PR #3274). No critical crashes or regressions were reported today. The "existing ESLint errors and unused variables" noted in PR #3270 are internal code quality issues, not user-facing bugs, though they suggest a codebase that is actively being refactored but perhaps not yet fully cleaned.

**Feature Requests & Roadmap Signals**
The merged PRs provide clear signals about the near-term roadmap:
*   **Modular Remote Control:** The ability to control paid media generation and receive confirmations via mobile (PR #3268) suggests a roadmap focused on "Bring Your Own AI" or hybrid human-AI workflows.
*   **Unified Sync & Data Privacy:** The consolidation of cloud sync (PR #3272) signals a priority on data governance and user control over their connected accounts.
*   **Cross-Platform Polish:** The heavy focus on Windows console management indicates a push to make the desktop app viable for power users who cannot tolerate transient UI glitches.

**User Feedback Summary**
User sentiment, inferred from the PR activity, seems to be shifting from "feature hunger" to "usability and polish." The consolidation of settings (PR #3272) is likely a response to user feedback regarding UI clutter. The focus on hiding Windows consoles (PRs #3270, #3274) suggests that the user base includes technical professionals who use the tool for automation and are highly sensitive to background processes impacting system performance or aesthetics.

**Backlog Watch**
*   **PR #3267 (Release/2026.12.2):** Merged today, this is the gatekeeper PR for the current release. Maintainers should ensure all associated test artifacts and documentation are finalized.
*   **PR #3271 (Feat/liuzhq remote app):** Merged alongside #3269, this feature requires attention to ensure the "remote app" integration is stable and documented, as it appears to be a core capability for the project's expansion.
*   **General ESLint Hygiene:** As noted in PR #3270, the repository contains existing sorting errors and unused variable warnings. Maintainers should consider a dedicated "code health" sprint to address these technical debts to prevent future merge conflicts and improve developer experience.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest
**Date:** 2026-12-03
**Project:** [CoPaw (agentscope-ai/CoPaw)](https://github.com/agentscope-ai/CoPaw) (also known as QwenPaw)

## 1. Today's Overview
The CoPaw project remains in an active development phase with **15 issues and 36 PRs updated in the last 24 hours**, indicating high velocity. The issue queue is currently healthy with 13 open/active bugs and feature requests, while 2 issues were closed. The substantial PR volume (32 open, 4 merged) suggests the team is actively addressing technical debt and polishing features ahead of a potential release. Overall project health appears strong, with sustained community engagement and a robust contribution pipeline.

## 2. Releases
No new releases were published today. The latest tagged version remains `v2.2.2.post1` (upstream commit `b6715daa`), with no incremental releases since. Development activity is focused on the `main` branch, with numerous sizeable PRs (XL and XXL) currently open, indicating significant architectural work in progress rather than immediate point releases.

## 3. Project Progress
Today saw significant progress on the console and runtime infrastructure:
*   **Runtime Localization (PR #9009):** Localized the protected execution contract into Chinese for Chinese agents, improving accessibility for domestic users.
*   **Console Polish (PR #9008):** Added an "Hourly" memory schedule preset with editable minutes, streamlining session management workflows.
*   **Feishu Integration (PR #9007):** Fixed a thread stall issue during socket cleanup, preventing reconnection blockers.
*   **Console UX (PR #9011):** Improved Android keyboard behavior, ensuring the Enter key functions correctly in the chat draft.
*   **Hub Administration (PR #9012):** Added support for private administrator notes on member accounts.

## 4. Community Hot Topics
The most discussed issue today is **[#8954](https://github.com/agentscope-ai/QwenPaw/issues/8954)** ("Spawning a subagent from a Code Mode session leaks the parent's _execution_toolkit into the child"), which has accumulated **8 comments**. This bug reports that child Code Mode sessions inherit the parent's `_execution_toolkit` ContextVar, causing `run_code` to fail with `ToolNotFoundError`. This highlights a critical isolation bug in the agent spawning mechanism.

High-interest PRs include:
*   **[#9021](https://github.com/agentscope-ai/QwenPaw/pull/9021):** "Fix(decision): support Aliyun Token Plan provider" — resolving runtime provider rejections.
*   **[#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022):** "Fix(feishu): ignore @all group messages and restore config reload" — addressing group broadcast triggers.
*   **[#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002):** A long-standing UI resolver bug where the decision model accepts any provider via the UI but rejects them at runtime, causing silent failures.

## 5. Bugs & Stability
Stability concerns are concentrated in the **Browser** and **Plugin** subsystems:
*   **[#9015](https://github.com/agentscope-ai/QwenPaw/issues/9015):** The Browser SDK silently replaces explicit `timeout=0` with a 30-second default, breaking scenarios requiring immediate returns.
*   **[#9026](https://github.com/agentscope-ai/QwenPaw/issues/9026):** A pre-1980 skill file modification time causes ZIP writer `ValueError` crashes during backup creation.
*   **[#9024](https://github.com/agentscope-ai/QwenPaw/issues/9024):** Legacy chat timestamps lacking timezone offsets break session lookup and completion logic.
*   **[#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005):** Hot-reloaded plugins become unusable for the remainder of the current turn, though they recover in the next turn.

Notably, several bugs have corresponding fix PRs opened today (e.g., #9026, #9024, #9015), suggesting rapid triage and patching.

## 6. Feature Requests & Roadmap Signals
User demand is heavily focused on **provider integration and UI/UX**:
*   **[#9019](https://github.com/agentscope-ai/QwenPaw/issues/9019):** Request to integrate the domestic decision model `zleap`, reflecting a need for localized AI infrastructure support.
*   **[#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959):** A technical review request for the "Enterprise Platform-Worker" implementation, discussing upstream contribution paths and interface extensions.
*   **[#8817](https://github.com/agentscope-ai/QwenPaw/issues/8817):** A harsh but specific critique of the Web UI/UX quality, noting inconsistent styling, poor mobile adaptation, and missing performance optimizations.
*   **[#7945](https://github.com/agentscope-ai/QwenPaw/issues/7945):** A long-standing request (since September) to add `@all` or `@Everyone` filtering capabilities for notifications.

## 7. User Feedback Summary
Users are experiencing a mix of **high-power frustration and polish gaps**. The **Code Mode subagent isolation issue (#8954)** is a technical blocker for multi-agent workflows. **Browser timeout behavior (#9015)** and **ZIP backup crashes (#9026)** represent tangible stability risks. Conversely, the active PR pipeline for **console scheduling (#9008)**, **Feishu reliability (#9007)**, and **Hub administration (#9012)** indicates the maintainers are prioritizing operational usability and administrator tooling, which likely improves day-to-day satisfaction for power users and deployments.

## 8. Backlog Watch
Several important items require maintainer triage:
*   **#8954** (Subagent toolkit leak): Critical bug with 8 comments, no fix PR yet.
*   **#8959** (Enterprise Platform-Worker review): High-value architectural discussion with 4 comments, pending maintainer decision on upstream integration.
*   **#8817** (UI/UX overhaul): A massive 2-comment issue highlighting significant interface debt; while not a "bug," it signals a need for design resources.
*   **#9002** (Decision model whitelist): A resolver bug causing silent degradation; linked to PR #9021 which aims to fix the provider acceptance issue.

**Project Health Score: 8/10** — High activity, rapid bug fixing, and a healthy contribution flow, though technical isolation bugs and UI consistency remain active focus areas.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest
**Date:** 2026-12-03
**Project:** [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) (AI Agent & Personal AI Assistant)

## 1. Today's Overview
ZeroClaw exhibits robust development activity with 54 total interactions in the last 24 hours (5 issues + 50 PRs). The project is in a high-velocity release cycle preparing for v1.0.0, with significant focus on security hardening and infrastructure refactoring. Despite the high PR volume, no new releases were published today. The merge of security-critical PRs #12800 and #12937 suggests the team is actively addressing sandbox escape vectors and environment isolation, which are critical for an AI agent platform.

## 2. Releases
**No new releases published today.** The latest tracker Issue #12712 outlines the roadmap to v1.0.0, indicating the project is in a feature-complete but polish/stability phase leading up to the major version.

## 3. Project Progress
**50 PRs were merged or closed today.**
*   **Security Hardening:** PR #12800 (enforcing `SecurityPolicy` path checks on MCP tool args) and PR #12937 (preventing shell startup-file execution) were merged, directly addressing the severe security bugs reported in Issues #12799 and #12142.
*   **Infrastructure & Refactoring:** Large-scale PRs #12934, #12935, and #12933 focus on adding a cost ledger, wiring durable session history, and adding authorized history views. These represent the core "session layer" being rebuilt for reliability.
*   **Dependencies:** Routine dependency updates landed, including bumping `tokio` and `zip` (PR #12914) and fixing a yanked `pin-project-lite` pin (PR #12936).

## 4. Community Hot Topics
*   **Most Active Issue:** [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) (Roadmap to v1.0.0) - 6 comments. This tracker serves as the single source of truth for release ordering and targets, replacing legacy documentation.
*   **Most Active PR:** [#12935](https://github.com/zeroclaw-labs/zeroclaw/pull/12935) (feat(session): wire durable history through runtime) - This is the most substantial PR by scope today, wiring the "append-only event stream" as the source of truth for execution and recovery.
*   **Community Need:** There is a strong, concurrent demand for both **security** (path traversal fixes) and **session persistence** (durable history). The team is balancing these two pillars aggressively.

## 5. Bugs & Stability
**High severity items addressed today:**
*   **Critical:** [#12800](https://github.com/zeroclaw-labs/zeroclaw/pull/12800) merged the fix for [#12799](https://github.com/zeroclaw-labs/zeroclaw/issues/12799). The bug where `forbidden_paths` and `workspace_only` did not apply to MCP tool arguments is now resolved. This prevents sandbox escape via MCP tool arguments.
*   **Critical:** [#12142](https://github.com/zeroclaw-labs/zeroclaw/issues/12142) (Daemon config/data directory leak) remains open but has a direct correlate in the merged PR #12937 (shell startup-file execution prevention).
*   **Medium:** [#12932](https://github.com/zeroclaw-labs/zeroclaw/issues/12932) (Config responsiveness test mutates environment) is a technical debt item affecting CI stability in multi-threaded runtimes.

## 6. Feature Requests & Roadmap Signals
*   **Retiring Legacy Tech:** Issue #12939 and PR #12940 target the retirement of the "gateway voice duplex protocol" and `Vad` trait, added in April but never fully utilized (#5896 closed unmerged). This cleanup is a signal that the project is pruning dead code to simplify the architecture.
*   **New Capabilities:** PR #12938 adds the `SearchApi` web search provider, and PR #12937 adds native Rust XMPP support. These indicate the project is expanding its integration options (web search and messaging).
*   **Next Version Predictions:** Based on the volume of "feat" and "fix(security)" PRs, the next release (likely a beta or release candidate for v1.0.0) will likely feature hardened sandbox policies and a stabilized durable session model.

## 7. User Feedback Summary
*   **Satisfaction:** Users appear satisfied with the rapid security response cycle. The merging of #12800 today directly resolves the "degraded behavior" reported in #12799.
*   **Pain Points:** The "daemon config leak" (#12142) is a persistent pain point. Users running with `level = "full"` and `workspace_only = false` find that the agent can read its own `config.toml` and secret files, which is a significant trust violation for an AI agent.
*   **Usability:** The retirement of unused voice duplex features (#12939/12940) suggests the community values a lean, focused codebase over bloated, non-functional features.

## 8. Backlog Watch
*   **#12142** (Daemon config leak): Open since Oct 31, 1 comment. This is the "S1" severity bug regarding master-key disclosure. While PR #12937 helps the shell vector, the core policy check `is_runtime_config_path` may still need updates to fully close this gap.
*   **#12712** (Roadmap): Open since Nov 25, 6 comments. Essential for maintainers and contributors to understand the release strategy.
*   **#12809** (Risk profile approvals): Open since Nov 29. Concerns unattended agent runs on cron/heartbeat potentially bypassing approval gates, a critical safety feature for production deployments.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*