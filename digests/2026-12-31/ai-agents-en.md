# OpenClaw Ecosystem Digest 2026-12-31

> Issues: 141 | PRs: 500 | Projects covered: 12 | Generated: 2026-12-31 05:55 UTC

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

# OpenClaw Project Digest - 2026-12-31

## Today's Overview
OpenClaw remains in active development with significant momentum heading into 2027. The project processed 500 PRs and 141 issues in the last 24 hours, indicating a highly active development cycle. A single release (v2026.12.24) was published recently, featuring critical rolling-back capabilities and knowledge page restoration. The high volume of activity suggests the team is addressing a substantial backlog of community-reported bugs and feature requests ahead of a stable release.

## Releases
**v2026.12.24** (Latest)
*   **Highlights:** Introduces a safety mechanism where failed upgrades can be rolled back, preserving user chats and restoring the `HEARTBEAT.md` file. Owners of Knowledge pages can now compare saved versions and restore earlier titles and text.
*   **Breaking Changes/Migration:** None explicitly listed, though the rolling-back feature implies a more robust update pipeline that users should be aware of.

## Project Progress
*   **Merged/Closed PRs:** 211 PRs were merged or closed in the last 24 hours.
*   **Key Advances:** 
    *   **Bug Fixes:** Fixes for approval read expiration (PR #236874) and stopping configure from disabling default plugin features (PR #236372).
    *   **Feature Delivery:** PR #235041 allows agents to finish replies after getting stuck on repeated tool calls. PR #236790 enables gateway chat photos to resume after signal drops.
    *   **Infrastructure:** PR #236916 refactors daemon-cli to extract shared gateway package adoption, and PR #236908 removes unused stream settlement deadlines from the embedded-agent-runner.

## Community Hot Topics
*   **#209231** (34 comments): A critical UX friction bug where the system prompt references `docs.openclaw.ai` as a mirror, but the site serves the `main` branch. This means agents on specific releases read settings documentation their installation explicitly rejects, leading to configuration errors.
*   **#235588** (4 comments): A security-adjacent bug regarding the egress proxy trust bundle. The DEDUPE logic using `new Set()` misses re-wrapped encodings, causing macOS system tools like `curl` and `git` to fail TLS connections.
*   **#236917** (0 comments, just created): A fix for the Android keyboard not opening on new chats, attachments, replies, or slash commands, directly addressing user frustration with mobile usability.
*   **#236887** (0 comments, just created): Exposes the `progress_card` status enum and clarifies `sessions_yield` timing, aiming to reduce agent tool-call friction.

## Bugs & Stability
*   **Critical/High Severity:** 
    *   **#235588** (Security/Stability): Trust bundle DER duplicate certificates causing TLS failures on macOS.
    *   **#209231** (UX/Beta Blocker): System prompt docs mismatch across releases.
    *   **#228275** (Performance): `acpx` per-turn native-tools-reattach restarts persistent workers every turn, adding 17-65s latency and breaking prompt caching.
*   **Recent Crashes/Regression:** 
    *   **#231772**: Update failures when the Node.js binary is removed (nvm/Homebrew), causing `openclaw update` to stop the Gateway permanently.
    *   **#236730**: Android app stalls for up to a minute on silent connection death, leaving the UI frozen.
*   **Fix PRs Noted:** PR #236874 directly addresses the approval read issue in #235038. PR #236626 fixes Android reconnection after airplane mode.

## Feature Requests & Roadmap Signals
*   **CJK Tokenization:** Issue #170997 requests a CJK 'bigram' tokenizer for memory FTS, as the current trigram tokenizer fails on 2-character Chinese queries.
*   **Android UX:** Multiple recent PRs and issues (#236917, #236902) focus on fixing the mobile keyboard experience and photo visibility during connection drops, signaling a push for mobile parity.
*   **Knowledge Management:** The v2026.12.24 release notes and issue #228543 highlight ongoing work to ensure bundled docs match released code versions, a key roadmap item for release stability.

## User Feedback Summary
*   **Satisfaction:** Users are benefiting from the new rollback safety feature in the latest release, reducing update anxiety.
*   **Dissatisfaction/Pain Points:** 
    *   Persistent confusion regarding system prompt documentation paths across releases.
    *   Mobile (Android/iOS) usability issues, specifically the keyboard not appearing and photo delivery failures.
    *   Silent connection drops on Android causing app stalls.
    *   Security friction with egress proxy certificate generation on macOS.

## Backlog Watch
*   **#236874:** Awaiting maintainer merge to close the loop on the approval read expiration warning (#235038).
*   **#236916:** Awaiting author activity to complete the daemon-cli refactor for gateway package adoption.
*   **#236903:** Awaiting author to finalize the foreground compaction ownership transfer refactor.
*   **#209231:** High comment count (34) but still open; the team needs to decide whether to update the system prompt dynamically or lock docs to specific releases.

---

## Cross-Ecosystem Comparison

**AI Agent & Personal AI Assistant Open-Source Ecosystem Analysis**

### 1. Ecosystem Overview
The 2026-12-31 community digest reveals a vibrant but fragmented open-source ecosystem for personal AI assistants and agents. Projects span a spectrum of maturity, from highly active core frameworks like ZeroClaw and NanoClaw to more specialized or dormant repositories like PicoClaw and IronClaw. The landscape is currently characterized by a dual focus: core infrastructure hardening (security, session management, binary distribution) and platform integration (mobile clients, plugin ecosystems). A significant undercurrent is the sustainability challenge, with several projects experiencing maintenance gaps or community-forced forks, while others demonstrate robust engineering velocity heading into 2027.

### 2. Activity Comparison

| Project | Issues (Last 24h) | PRs (Last 24h) | Release Status | Health Score |
| :--- | :--- | :--- | :--- | :--- |
| **ZeroClaw** | 13 | 50 | No new releases | High (Rapid iteration) |
| **NanoClaw** | 14 | 39 | No new releases | High (Stabilization focus) |
| **OpenClaw** | 141 | 500 | v2026.12.24 (Latest) | Critical (High backlog) |
| **Hermes Agent** | 4 | 50 | v1.1.2+canary | Active (Canary cycle) |
| **LobsterAI** | 2 | 6 | No new releases | Healthy (Clean backlog) |
| **CoPaw** | 9 | 2 | 2.3.1.post1 (Dev branch) | Moderate (Bugs in queue) |
| **NanoBot** | 10 | 31 | No new releases | Active (0.5.x prep) |
| **Moltis** | 3 | 3 | No new releases | Steady (Maturing) |
| **PicoClaw** | 3 | 0 | No releases | Dormant (Fork active) |
| **IronClaw** | 1 | 0 | Previous release | Stable (Maintenance mode) |
| **ZeptoClaw** | 0 | 0 | N/A | Inactive |

### 3. OpenClaw's Position
**Advantages vs Peers:** OpenClaw stands out with the highest raw activity (500 PRs/141 issues in 24h), indicating an aggressive development pace aimed at clearing a substantial backlog prior to a stable release. Its recent v2026.12.24 release introduces critical "rolling-back" capabilities and knowledge page restoration, providing a safety mechanism largely absent in peers like IronClaw or PicoClaw.

**Technical Approach Differences:** OpenClaw distinguishes itself through a heavy focus on **gateway infrastructure** (daemon-cli refactoring, embedded-agent-runner optimization) and **Knowledge Management** (ensuring bundled docs match released code). While peers like NanoClaw focus on symlink/security hardening and ZeroClaw on runtime instability, OpenClaw addresses UX friction (system prompt documentation paths) and mobile usability (Android keyboard issues), bridging the gap between core agent logic and user-facing stability.

**Community Size Comparison:** OpenClaw commands the largest immediate activity volume, but this is accompanied by a high volume of open, long-standing issues (e.g., #209231 with 34 comments). In contrast, NanoClaw and LobsterAI demonstrate more efficient issue triage, maintaining cleaner backlogs despite lower PR volumes, suggesting a more sustainable maintenance model for the community.

### 4. Shared Technical Focus Areas
*   **Session & State Management:** A critical need across NanoClaw (issue #4804), Hermes Agent (issue #162474), CoPaw (issues #9574, #9575), and LobsterAI (issue #3641). All projects are actively resolving bugs related to session persistence, recovery after connection drops, and fork isolation.
*   **Security & Sandboxing:** PicoClaw (#3511), NanoClew (#4751-#4753), and CoPaw (#9573) all address sandbox escapes or permission bypasses, indicating a maturing focus on securing agent execution environments against malicious or accidental tool misuse.
*   **Mobile & Platform Integration:** NanoBot (#7765, #7748), Hermes Agent (#180571), and OpenClaw (#236917) show parallel efforts to bring AI assistants to mobile devices (iOS SwiftUI, Android WebView compatibility, keyboard UX), reflecting the move from desktop/LLM playgrounds to consumer-facing apps.
*   **Provider & Model Diversification:** ZeroClaw (#13878, #13892), Moltis (#1327), and CoPaw (#9143, #9130) are actively integrating new LLM providers (Azure, Gemini, OpenClaw-compatible APIs), signaling a roadmap away from single-vendor lock-in.

### 5. Differentiation Analysis
*   **Feature Focus:** 
    *   **Infrastructure/Stability:** ZeroClaw, NanoClaw, and IronClaw prioritize runtime stability, binary distribution, and dependency vulnerability management.
    *   **UX & Mobile:** OpenClaw, NanoBot, and Hermes Agent focus on user experience, mobile clients, and cross-platform polish.
    *   **Orchestration/Workflow:** CoPaw and LobsterAI emphasize distributed session management, plugin ecosystems, and remote task automation.
*   **Target Users:**
    *   **De/DevOps & Power Users:** ZeroClaw, NanoClaw, OpenClaw (heavy focus on config, CLI, and tool execution).
    *   **Enterprise/Team Deployments:** CoPaw, LobsterAI (focus on shared spaces, access control, and plugin hooks).
    *   **Casual/Consumer:** NanoBot, PicoClaw (simpler interfaces, though PicoClaw is currently dormant).
*   **Technical Architecture:**
    *   **Core Runtime:** ZeroClaw (Rust-focused, high performance) and NanoClaw (container/security hardening).
    *   **Agent Framework:** OpenClaw and Hermes Agent (Python-centric, tool orchestration).
    *   **Plugin Runners:** CoPaw and LobsterAI (extensible architectures for third-party LLM runners).

### 6. Community Momentum & Maturity
*   **Rapidly Iterating:** **ZeroClaw** and **OpenClaw** are in a state of high-velocity development, pushing significant volumes of code daily. ZeroClaw’s 50 PRs/day suggests a pre-release sprint, while OpenClaw is clearing a large backlog.
*   **Stabilizing:** **NanoClaw**, **LobsterAI**, and **Moltis** exhibit focused, measured activity. They are merging fewer PRs but with higher attention to security hardening and bug resolution, indicating a maturation phase where quality and stability are prioritized over new feature volume.
*   **Stagnant/Dormant:** **PicoClaw** and **IronClaw** show minimal activity, with PicoClaw reliant on a community fork for maintenance and IronClaw in a quiet period. **ZeptoClaw** appears inactive.

### 7. Trend Signals
*   **Security-First Refinement:** The concurrent reporting of sandbox escapes (PicoClaw), permission bypasses (CoPaw), and dependency vulnerabilities (ZeroClaw) signals that the industry is moving past "functional MVP" stages toward "production-grade safety." Security is no longer a afterthought but a core development pillar.
*   **The Mobile Imperative:** The sheer volume of issues and PRs dedicated to Android WebView compatibility, iOS clients, and mobile keyboard UX across NanoBot, OpenClaw, and Hermes Agent reveals that **mobile parity is the next frontier** for open-source AI assistants. Projects neglecting mobile UX are seeing user friction.
*   **Session Resilience as a Differentiator:** The high priority given to "orphaned runs," "session forks," and "reconnection" (CoPaw, LobsterAI, NanoClaw) indicates that reliability in unstable network environments (mobile, remote) is a key competitive differentiator. The ability to survive connection drops without data loss is becoming a primary user expectation.
*   **Sustainability via Forks:** The emergence of the `afjcjsbx/picoclaw` fork highlights a trend where community forks are becoming the primary source of truth for projects that lose maintainer momentum. This "benevolent dictator" or "BDFL" risk is a significant factor in long-term project viability assessments.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

**NanoBot Project Digest - 2026-12-31**

### 1. Today's Overview
NanoBot maintains a high level of development momentum as 2026 draws to a close. Today saw 31 PR updates and 10 issue resolutions, indicating a focused push toward stabilizing the 0.5.x series and preparing platform-specific clients. The project is in an active maintenance phase, with a notable surge in PR merges addressing critical bugs and polish across the WebUI, TUI, and mobile clients. While no new releases were published today, the volume of merged PRs suggests a imminent tagging of a new stable version.

### 2. Releases
No new releases were published on 2026-12-31. The project remains on the current development branch, with activity centered on merging the PR queue to unlock a forthcoming release.

### 3. Project Progress
A significant wave of 12 PRs were merged/closed today, spanning critical bug fixes and platform integrations:
*   **Tool Execution & Safety:** PR #7775 fixed a false-positive Windows drive path matching in `ExecTool`, directly resolving Issue #7767 where `date +%H:%M` was blocked under `restrictToWorkspace`.
*   **MCP Tool Search:** PR #7766 improved `tool_search` to handle Chinese and Japanese keywords by splitting character runs into overlapping pairs, fixing Issue #7763 where Chinese descriptions were missed.
*   **Cron & Sub-agent Stability:** PR #7772 closed a security loophole where sub-agents could create cron jobs that would ultimately fail with "you cannot create subagents," ensuring jobs are rejected at creation time.
*   **iOS Client Advancement:** PR #7748 merged a native SwiftUI client for iPhone/iPad, expanding NanoBot's reach beyond the WebUI and TUI.

### 4. Community Hot Topics
The most discussed items today reflect a mix of feature requests and platform-specific bugs:
*   **SimpleX Integration (High Interest):** Issue #240 (4👍) and corresponding PR #7779 detail the addition of SimpleX Chat support, a decentralized Telegram alternative. The community is actively discussing decentralized identity and account-less bot deployment.
*   **Android WebView Compatibility:** Issue #7765 (3 comments) highlights the need for an optional WebUI build target to support older Android system WebViews, a common pain point for deploying AI assistants on legacy devices.
*   **Tool Message Compatibility:** Issue #7771 (0 comments, but PR #7776 addressed it) reports that the Chat Completions adapter incorrectly adds a `name` field to tool messages, causing 400 errors on strict gateways like Adaption Labs.

### 5. Bugs & Stability
Stability improvements were the primary focus of today's merges:
*   **Critical:** PR #7775 and #7772 addressed safety guard bypasses and cron security flaws.
*   **Session Management:** Issue #7773 reports that `fork_session()` drops `Session.policy` (disabled_tools, persist, log_content), a bug introduced in the latest version. A fix PR is anticipated or under review.
*   **Exec Tool:** Issue #7767 remains open but has a direct fix in PR #7775. Users on Linux with `restrictToWorkspace` enabled are advised to update.

### 6. Feature Requests & Roadmap Signals
Several user-requested features are currently in active development or recently merged:
*   **Automatio Web Search:** Issue #7759 requests Automatio as an opt-in `web_search` provider. A branch exists, indicating this is a low-effort, high-value addition for users seeking alternative search APIs.
*   **SimpleX Chat:** The community is pushing for SimpleX integration (Issue #240/PR #7779), aligning with trends toward privacy-preserving, account-free communication.
*   **Android WebUI Target:** Issue #7765 signals a roadmap item for broader Android compatibility.

### 7. User Feedback Summary
Users are experiencing two distinct themes today:
*   **Power Users & Devs:** Focused on tool execution reliability (exec tool paths, Chinese tool search) and API compatibility (strict gateway `name` field). The recent fixes for Chinese `tool_search` and Windows drive matching are likely to be well-received.
*   **Mobile Deployers:** Concerned with platform compatibility, specifically the Android WebView constraints (Issue #7765) and the new iOS SwiftUI client (PR #7748), which offers a native alternative to the WebUI on Apple devices.

### 8. Backlog Watch
Several important items require maintainer triage:
*   **Fork Session Policy Bug:** Issue #7773 (created and updated today) is a regression affecting session fork integrity. It needs immediate attention to prevent policy loss during session duplication.
*   **SimpleX Feature Request:** Issue #240 has been open since February 2026 with 3 comments. Despite PR #7779 being open, the issue's longevity suggests a need for maintainer final review/merge to close the loop.
*   **Android WebView:** Issue #7765 is very recent (created yesterday) but already has 3 comments, indicating urgent interest from the Android AI-Lamp use case.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

**Hermes Agent Project Digest**
**Generated:** 2026-12-31
**Source:** GitHub Repository `nousresearch/hermes-agent`

### 1. Today's Overview
The Hermes Agent project wrapped up 2026 with a flurry of activity, recording 4 new issues and 50 new pull requests on the final day of the year. The repository shows high engineering velocity, with 6 merges and 44 open PRs targeting the canary release `v1.1.2+canary.20261230T064714Z`. The overall health appears stable, marked by a mix of critical bug fixes, platform-specific features (iOS Share Sheet), and infrastructure improvements to the plugin and tooling ecosystem. The project appears to be in an active development phase leading into the new year, focusing on stabilizing the core update mechanism and expanding platform integrations.

### 2. Releases
**New Release: v1.1.2+canary.20261230T064714Z (December 30, 2026)**
*   **Version:** Hermes Agent v1.1.2+canary.20261230T064714Z
*   **Changes:** This canary build includes a series of incremental bug fixes and feature ports from the main branch. While the release notes are sparse in the provided data, the associated activity suggests this version incorporates fixes for tool serialization, memory handling, and desktop preview functionality.
*   **Migration Notes:** No breaking changes are explicitly noted in the release header, though the high volume of "bug" and "fix" labels in recent PRs indicates a focus on refinements rather than architectural shifts in this release.

### 3. Project Progress
Today saw significant progress in platform stability and tool management:
*   **Tool & Memory Stability:** PR #144944 addressed policy hooks and memory tool redundancy, ensuring that memory tools no longer ask for absolute dates when full and that pre-tool hooks inspect the correct arguments.
*   **Desktop Experience:** PR #154248 improved the desktop preview's handling of minified JSON files, resolving a long-standing issue where files ran off the screen.
*   **CLI & Workflow:** PR #153004 fixed a regression where `/reasoning` and `/yolo` commands sent via `slash.exec` would not persist to the live session in the TUI gateway.
*   **Infrastructure:** PR #180576 and #180596 focused on critical backend stability, fixing race conditions in config persistence and ensuring runtime artifacts (databases, JSONL files) are excluded from member stamps to prevent performance degradation.

### 4. Community Hot Topics
The most active discussions today centered on usability and platform-specific quirks:
*   **iOS Share Sheet Integration (#180571):** A feature request to allow users to choose a default agent when sharing content from iOS. This highlights Hermes' growing role as a cross-platform assistant and the need for persistent preference settings across sessions.
*   **Tool Call Serialization Edge Case (#180575):** A bug report regarding intermittent illegal JSON errors during `tool_call` parameter serialization, specifically involving Chinese character escaping and double serialization. This technical issue impacts the reliability of tool execution.
*   **Update Cleanup (#162474):** A critical bug where `hermes update` silently destroyed user-installed files in the managed tool tree due to a forced clean-room reinstall, even when lock pins were byte-identical.

### 5. Bugs & Stability
Several stability issues were highlighted today, ranging from data-loss risks to JSON corruption:
*   **Critical:** Issue #162474 describes a "forced clean-room tool reinstall" during updates that destroys user files. This is the most severe reported issue currently.
*   **Medium:** Issue #180569 exposes a mismatch in the test environment guard logic where exemption paths do not match the actual directory structure (`installs/test-environments/gen-<identity>/venv`), potentially breaking test suites on macOS.
*   **Low/Medium:** Issue #180575 reports sporadic JSON serialization failures in `tool_call` arrays, causing client rejections. PR #180576 attempts to address underlying config serialization races.

### 6. Feature Requests & Roadmap Signals
User-requested features visible in the latest activity include:
*   **Default Agent Selection (#180571):** The iOS Share Sheet feature is the most prominent request, suggesting a roadmap focus on multi-agent workflow management and user preference persistence.
*   **Tool Granularity:** The feature request to disable single tools within a group (referenced in PR #113678) indicates users want finer-grained control over the toolset, likely to prevent accidental tool usage or manage API costs.

### 7. User Feedback Summary
User feedback today paints a picture of a powerful but occasionally fragile tool. The community is actively reporting edge cases in tool serialization and update mechanisms. There is a clear demand for better state management (config persistence, tool trees) and cross-platform polish (iOS Share Sheet). While the canary release cycle is active, users appear sensitive to "silent" data destruction (Issue #162474), emphasizing the need for safer update protocols.

### 8. Backlog Watch
*   **Issue #162474:** **High Priority.** The bug forcing clean-room reinstalls that destroy user files is open and requires immediate maintainer attention to prevent data loss during routine updates.
*   **PR #180576:** **High Priority.** A fix for thread-safe config serialization is open; this is a backend stability fix that, if merged, would reduce race conditions in multi-user environments.
*   **Issue #180575:** **Medium Priority.** The intermittent JSON serialization bug needs reproduction steps and a definitive fix to ensure tool reliability.
*   **Issue #180569:** **Low Priority.** A test configuration edge case that, while not blocking production, indicates a need for better directory path mapping in the PM (Project Manager) module.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Generated:** 2026-12-31
**Source:** sipeed/picoclaw @ github.com/sipeed/picoclaw

---

## 1. Today's Overview
The PicoClaw project shows **minimal activity** with only 3 issues updated in the last 24 hours and no new PRs or releases. The issue landscape is dominated by community-driven maintenance shifts and a critical security bypass bug reported on the final day of the year. The most significant development is the emergence of an active fork (afjcjsbx/picoclaw) to address long-term maintenance gaps, suggesting the original repository may be approaching end-of-life or stagnation. Overall project health appears **stable but dormant**, with community energy redirecting to forks to sustain development.

## 2. Releases
**No new releases** were published in the last 24 hours. The project has no tagged releases in the observed period. Users should refer to the fork maintained by afjcjsbx for the latest stable builds and security patches.

## 3. Project Progress
- **Merged/Closed PRs:** 0 (none in last 24h)
- **Development Activity:** No code merges or contributions to the default branch were recorded today.
- **Feature Advancement:** No new features were merged. The project's feature roadmap appears paused, with functionality likely being carried forward in the afjcjsbx fork.

## 4. Community Hot Topics
Three issues are currently active, generating the bulk of community engagement:

| Issue | Comments | Reaction | Analysis |
|-------|----------|----------|----------|
| **[#3417] Active Fork & Continued Maintenance** | 9 | 0 | The top discussion. User afjcjsbx announces a fork to take over maintenance, citing the original repo as unmaintained. This reflects a common open-source sustainability pattern where community forks step in to prevent project abandonment. [Link](https://github.com/sipeed/picoclaw/issues/3417) |
| **[#3484] Add AI/ML API as a named OpenAI-compatible provider** | 7 | 0 | A feature request from the aimlapi.com team to integrate their aggregator API. Indicates PicoClaw is being used for AI workflow orchestration, with users seeking broader LLM provider support beyond native integrations. [Link](https://github.com/sipeed/picoclaw/issues/3484) |
| **[#3511] Exec safety guard: tilde expansion bypasses workspace sandbox** | 1 | 0 | A recently discovered security bypass (created and updated on 2026-12-30). Critical for users relying on the exec tool in sandboxed environments. [Link](https://github.com/sipeed/picoclaw/issues/3511) |

## 5. Bugs & Stability
**Critical:** Issue #3511 reports a **workspace sandbox escape** in the `exec` tool. The safety guard blocks absolute paths and `..` traversal, but fails to expand `~` (home directory) or `$HOME` before pattern-matching. Since shell expansion of `~` occurs at execution time—after the guard approves the raw command string—commands like `~/.picoclaw/conf...` bypass restrictions. This is a **high-severity security regression** affecting all users with home-directory-configured paths. No fix PR exists yet in the main repo; the afjcjsbx fork may address this.

## 6. Feature Requests & Roadmap Signals
- **AI/ML API Integration (#3484):** Request to add aimlapi.com as an OpenAI-compatible provider. With 400k+ users on that platform, this signals a demand for PicoClaw to serve as a flexible AI orchestration layer, potentially expanding its usability beyond local tool execution.
- **Fork Maintenance (#3417):** While not a feature request, the fork announcement signals that the community expects continued feature evolution and bug fixes, which may not happen in the upstream repo without a maintainer.

## 7. User Feedback Summary
- **Positive:** The project is valued for its AI assistant capabilities and extensibility. The aimlapi integration request ( #3484 ) shows users want PicoClaw to act as a hub for diverse LLM providers.
- **Concern:** The lack of maintenance activity (#3417) and the recent sandbox bypass (#3511) indicate risks for users relying on PicoClaw for secure, automated workflows. The community is actively seeking maintained forks to fill the gap.
- **Use Case:** PicoClaw appears to be used for AI model interaction, command execution, and workspace management, with a notable subset of users building on top of it for AI aggregator purposes.

## 8. Backlog Watch
| Issue | Age | Status | Priority |
|-------|-----|--------|----------|
| **#3511** (Exec sandbox bypass) | 1 day (created 2026-12-30) | Open | **High** - Security critical; needs immediate maintainer attention or fork intervention. |
| **#3484** (AI/ML API provider) | 29 days (created 2026-12-02) | Open | Medium - Feature request with external contributor interest; could be triaged for next version. |
| **#3417** (Active fork announcement) | 85 days (created 2026-10-06) | Open | Informational - Indicates maintainer departure; the community is already acting via the fork. |

**Recommendation:** The maintainer (or a new maintainer from the fork) should prioritize fixing the sandbox escape in #3511 and triage the AI/ML API feature request. The fork at afjcjsbx/picoclaw is the primary source for current development and security patches.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw Project Digest**
**Date:** 2026-12-31
**Source:** github.com/qwibitai/nanoclaw

### 1. Today's Overview
NanoClaw closed out 2026 with a significant surge in security hardening and infrastructure fixes. The project processed 39 Pull Requests and 14 Issues within the last 24 hours, indicating a high-velocity development cycle focused on stabilizing the agent runtime and container security. With zero new releases shipped this period, the team appears to be prioritizing patch stability and foundational security over new feature drops as the year concludes.

### 2. Releases
No new releases were published during this reporting window. The latest tagged versions remain v2026.11.0 and v2026.12.0-beta.1, with development activity concentrated on the `main` branch. Users are advised to monitor the `main` commit `db3f914e` for the most recent stable builds pending the next release tag.

### 3. Project Progress
The most significant progress today centered on **symlink and mount security hardening**. Four critical PRs were merged (PR #4751, #4752, #4753, #4747) addressing approval-card ID isolation, project document composition paths, provider-contract volume anchoring, and approval-card access restrictions. Additionally, PR #4264 resolved a "stranded journal" bug preventing session wake-up after mid-write container kills, and PR #4227 implemented backoff logic for rate-limited delivery sends, improving reliability for transient network issues.

### 4. Community Hot Topics
The most discussed Issue is **#4396** ([OPEN], 1 comment), which requests "Rootless Podman as a session driver skill." This reflects a strong community demand for non-root container execution alternatives to Docker, highlighting a shift toward more secure, rootless infrastructure patterns. On the PR side, **#4798** (Closed) successfully removed the developer's Claude token from Iron Proxy auth tests, a quick win for developer experience and secret hygiene. The top PR by activity is **#4789** (Open), introducing plugin hooks for Cursor agents, part of a broader multi-PR initiative (#4787, #4788, #4789, #4777) to expand plugin compatibility across major LLM runners.

### 5. Bugs & Stability
A cluster of bugs emerged in the final hours of the year, all created and updated on 2026-12-30:
*   **#4804** (OPEN): A "one-off task reply" delivery regression where replies are lost if the session closes before retry logic fires. Severity: High (data loss risk).
*   **#4795** (CLOSED): Iron Proxy auth tests leaking the developer's `CLAUDE_CODE_OAUTH_TOKEN`.
*   **#4802** (OPEN): Slack suggested prompts failing to appear if Slack wasn't running during the initial welcome sequence.
*   **#4799** (OPEN): Slack welcome buttons missing for apps lacking the `assistant:write` scope.

Fix PRs exist for the token leak (#4798) and the Slack prompt pinning (#4806), but #4804 and #4799 remain open, representing active pain points as the community onboards new Slack and Proxy integrations.

### 6. Feature Requests & Roadmap Signals
The volume of "feat" PRs today (#4789, #4788, #4787, #4777) signals a roadmap focused on **plugin extensibility** and **runner diversification**. Beyond Claude, the team is actively building hooks for OpenCode, Codex, and Cursor, suggesting a strategy to make NanoClla agnostic of the underlying agent framework. Additionally, the request in **#4801** to document Slack's "Agent experience" optional step indicates a push for better developer onboarding and "zero-config" integrations.

### 7. User Feedback Summary
User feedback today reveals a tension between **feature velocity** and **security/posture**. While the community eagerly awaits plugin hooks for new runners (Codex, Cursor), there is simultaneous concern over mounting footguns: symlink escapes in provider-contracts, group egress lockdown limitations, and Slack scope requirements blocking basic functionality. The "hardening" PRs merged today suggest the maintainers are responding to this by securing the foundation before layering on more capabilities.

### 8. Backlog Watch
Several important items require maintainer triage attention:
*   **#4396** (Open, since 2026-11-15): The Rootless Podman session driver feature request has been open for over a month with no progress, despite 5 prior PRs (#332, #2230, etc.) that predate the current session driver architecture.
*   **#4804** (Open, since 2026-12-30): The one-off task reply delivery bug is urgent, as it risks breaking single-turn task workflows.
*   **#4793** (Open, since 2026-12-30): Per-agent-group egress lockdown is confirmed as not group-specific, meaning one agent's egress needs affect the entire installation—a architectural limitation needing design input.

**Project Health Indicators:** PR merge rate is robust (~39 in 24h), but the ratio of open Issues (14) to merged PRs suggests a backlog forming. The concentration of security hardening PRs is a positive sign of maturing project governance, though the "open since November" feature request (#4396) indicates a need for better roadmap prioritization or issue triage processes as the year ends.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest
**Date:** 2026-12-31

## 1. Today's Overview
The IronClaw project exhibited minimal activity on 2026-12-31, with only a single closed issue updated in the last 24 hours. The repository shows a pattern of intermittent engagement rather than sustained development momentum. No new releases or pull requests were merged, indicating a period of stabilization or maintenance mode. The solitary activity was the closure of Issue #6160, which addressed cross-platform binary building capabilities for the IronClaw Reborn release pipeline. Overall project health appears steady, with the core infrastructure functioning, but development velocity appears low heading into the new year.

## 2. Releases
No new releases were published on 2026-12-31. The project remains on its previous release cycle with no accompanying changelog or version bumps. Users should expect the current stable release to remain unchanged unless future development activity triggers a new version.

## 3. Project Progress
Progress today was limited to the closure of Issue #6160, which focused on enhancing the release pipeline's ability to build IronClaw binaries across multiple CPU architectures and OS targets. This closure likely involved finalizing configuration or documenting existing capabilities rather than implementing new features. No pull requests were merged, and the codebase saw no new contributions during this period. The project's progression appears to have stalled momentarily, awaiting future developer input.

## 4. Community Hot Topics
The most significant community activity centered on Issue #6160 ([CLOSED]), which garnered two comments and focused on architectural compatibility for the IronClaw Reborn release pipeline. The issue referenced a specific GitHub Actions run (run ID: 26905490192) intended to audit cross-platform building capabilities. The underlying need revealed is a demand for robust, multi-architecture distribution support—critical for an AI agent framework intended to run across diverse hardware environments. The two comments suggest maintainer-developer dialogue regarding pipeline configuration or audit results.

*   **Issue #6160**: [CLOSED] Build IronClaw Reborn binaries for multiple CPU architectures in the release pipeline (2 comments) - [GitHub Link](https://github.com/nearai/ironclaw/issues/6160)

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported or updated in the last 24 hours. The closed issue #6160 was feature/architecture-focused rather than a bug report, implying the current release stream is stable regarding reported defects. With zero new issues filed and no open issues flagged as active (the one update being a closure), the stability status remains positive. No associated pull requests for bug fixes were present today.

## 6. Feature Requests & Roadmap Signals
No new feature requests or roadmap signals emerged today. The closure of #6160 represents the primary signal of development direction, emphasizing release pipeline reliability and multi-architecture support. Given the lack of other open feature requests in the recent activity window, the project's roadmap appears dormant. Future feature development will likely depend on new contributors or maintainer prioritization in the coming release cycle.

## 7. User Feedback Summary
User feedback data for 2026-12-31 is sparse, reflecting the project's low activity period. The primary community concern, as evidenced by the day's activity, revolves around cross-platform compatibility and release infrastructure (#6160). Users relying on IronClaw for multi-OS agent deployment are likely awaiting the stabilization of the release pipeline improvements hinted at in the closed issue. Satisfaction levels are difficult to gauge without active issue filing, but the closure of infrastructure-related items typically signals maintainer responsiveness to core user needs.

## 8. Backlog Watch
**Long-unanswered Important Issue:** None identified for immediate maintainer attention beyond the standard backlog. The most notable pending item is the broader implementation of multi-architecture release pipelines, the specifics of which were discussed in the recently closed #6160.

**PRs Needing Maintainer Attention:** Zero open pull requests exist in the tracked timeframe. The project's pull request queue appears clear, contributing to the overall sense of a low-maintenance, stable state.

***

*Data Source: GitHub repository nearai/ironclaw, analyzed for activity on 2026-12-31. Metrics reflect the last 24-hour window.*

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI Project Digest: 2026-12-31

## 1. Today's Overview
LobsterAI closed out 2026 with a flurry of activity, merging **6 Pull Requests** and closing **2 open issues** within the final 24-hour window. The project demonstrates robust engineering velocity, with the team focusing on stabilizing Distributed Shared Humanity (DSH) sessions, refining remote session ownership, and hardening the desktop scheduling stack. Despite the high volume of changes, the issue backlog remains clean, with no open issues reported in the last 24 hours, suggesting effective triage and rapid iteration on user-reported problems.

## 2. Releases
No new releases were published today. The latest activity consists of internal PR merges and bug fixes targeting the current development branch. Users should expect the next release candidate to incorporate the batch of stability and desktop-integration fixes merged today.

## 3. Project Progress
Today’s merged PRs advanced several critical subsystems:
*   **DSH Stability & Recovery:** PR #3642 and #3639 focused on recovering returned inputs and canonicalizing bundle paths, respectively, ensuring that desktop sessions can recover from crashes or channel drops without data loss.
*   **Schedule Tool Integration:** PR #3640 adapted native DSH schedule tools (`schedule_list`, `schedule_view`, etc.) to integrate with the `LobsterScheduler`, modernizing the plugin architecture.
*   **Remote Session Health:** PR #3635 restored mobile approvals for PPT tasks and remote control changes, bridging the gap between desktop workflows and mobile device management.
*   **Computer Use & Preview:** PR #3638 improved embedded session view switching and pinned the Computer Use live preview, enhancing the "native chat and cast" experience.

## 4. Community Hot Topics
The most significant discussion today centers on **PR #3641** ([OPEN], 0 comments/👍), which addresses "orphaned runs" and "stale ownership proofs" in remote sessions. The summary highlights a critical race condition: when the model gateway channel drops, runs remain stuck in a permanent "reconciling" state because the reconciliation logic is purely event-driven with no timer fallback. A proposed 5-minute watchdog sweep aims to resolve this. This reflects a high-need area for remote users who experience dropped connections and require automatic recovery without manual intervention.

Other highly active items include **PR #3637** ([OPEN], 0 comments/👍), which deals with recovering verified PTC (Probabilistic Turn Completion) resets after a desktop reboot, and **PR #3636** ([CLOSED]), which finalized the default to native desktop chat with live cast.

## 5. Bugs & Stability
Stability was the primary focus of today's merges, with several fixes targeting crash regressions and path management:
*   **Critical:** PR #3639 canonicalizes managed bundle paths and classifies host startup failures, preventing "stale mixed-case" path errors that could prevent the application from launching or updating profiles.
*   **Medium:** PR #3642 resolves the recovery of returned inputs across desktop, IM, scheduled, and remote runs. This is essential for users who rely on multi-session continuity.
*   **Low/Feature:** PR #3638 addresses diagnostics for Computer Use live preview pinning, which, while improving UX, is secondary to core stability.

No new crash bugs were reported in the last 24 hours; the closed PRs represent the resolution of existing stability debts.

## 6. Feature Requests & Roadmap Signals
Analysis of today's PR titles reveals the project's current roadmap priorities:
*   **Native Desktop First:** The merge of PR #3636 ("default to native desktop chat with live cast") signals a shift toward keeping sessions in the Electron renderer by default, only falling back to the full WebUI explicitly. This is a significant UI/UX pivot.
*   **Scheduled & Automated Tasks:** The integration of schedule tools (PR #3640) and the focus on "scheduled runs" (mentioned in PR #3642) indicates a growing emphasis on automation and away-from-keyboard task execution.
*   **Mobile Integration:** The focus on mobile approvals (PR #3635) and "remote control changes" suggests a roadmap intent to make the mobile companion app a first-class citizen for task approval and monitoring.

## 7. User Feedback Summary
User feedback, as inferred from the PR activity, paints a picture of a project transitioning from a experimental framework to a polished daily-driver AI assistant.
*   **Satisfaction:** The high volume of merged PRs (6 in 24h) suggests the maintainers are responsive and the codebase is stable enough for frequent changes.
*   **Dissatisfaction/Pain Points:** The underlying theme is **session resilience**. Users appear to value the "remote" and "desktop" capabilities but are frustrated by the fragility of long-running sessions. The "orphaned run" issue (#3641) and the need for PTC reset recovery (#3637) are the primary pain points, highlighting a need for stronger session state management and persistence.

## 8. Backlog Watch
Several PRs merged today were originally created days ago, indicating a healthy backlog clearance pace. However, two open PRs warrant maintainer attention:
*   **#3641 (Open):** The "orphaned runs" fix is critical for remote stability. If the watchdog timer logic is not merged or validated soon, users with unstable connections will continue to face permanently stuck sessions.
*   **#3637 (Open):** The "recover verified PTC resets" fix addresses a regression related to desktop reboots. This should be prioritized to ensure that desktop sessions survive system restarts without losing the "turn" context.

**Key Links:**
*   PR #3642 (Recovery of returned inputs): [github.com/netease-youdao/LobsterAI/pull/3642](https://github.com/netease-youdao/LobsterAI/pull/3642)
*   PR #3641 (Orphaned runs/stale proofs): [github.com/netease-youdao/LobsterAI/pull/3641](https://github.com/netease-youdao/LobsterAI/pull/3641)
*   PR #3639 (Canonicalize bundle paths): [github.com/netease-youdao/LobsterAI/pull/3639](https://github.com/netease-youdao/LobsterAI/pull/3639)
*   PR #3636 (Native desktop chat): [github.com/netease-youdao/LobsterAI/pull/3636](https://github.com/netease-youdao/LobsterAI/pull/3636)

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis Project Digest - 2026-12-31

## Today's Overview
Moltis continues its steady development cadence as the year concludes, with 3 issues and 3 PRs updated in the last 24 hours. The project shows healthy maintainer activity, balancing new feature development with critical bug fixes. The closed issues (#1298, #1300) and merged PR (#1432) indicate progress across both user-requested features and infrastructure improvements. With no new releases this period, the team appears focused on stabilizing existing functionality rather than major version bumps, suggesting a maturing codebase.

## Releases
No new releases were published in the last 24 hours. The project maintains its latest stable version without updates during this reporting period. Given the recent activity across issues and PRs, a release is likely pending consolidation of recent changes, particularly the moonkit-memory integration in PR #1432.

## Project Progress
Three PRs were updated today, with one merged/closed:
- **#1432 [CLOSED]** - Fixes memory search by replacing Moltis's custom query builder with the shared `moonkit-memory` crate. This infrastructure improvement enhances keyword search accuracy in the SQLite backend and reduces technical debt by leveraging established library patterns.
- **#1361 [OPEN]** - Adds word mention mode for channels, allowing bots to respond only when explicitly summoned via configurable trigger words. Critical for group channel functionality in Discord, MsTeams, and WhatsApp.
- **#1327 [OPEN]** - Integrates Gemini speech-to-text provider, expanding voice note transcription capabilities beyond the Google Cloud dependency.

## Community Hot Topics
The most active discussion centers on **Issue #1298** (gpt-6 model tool support), which received updates today. Users are encountering HTTP 400 errors when attempting to use function tools with `gpt-6-luna`, specifically around `reasoning_effort` compatibility. The issue highlights a provider-level limitation where OpenAI's newer model requires `/v1/responses` endpoint or `reasoning_effort: none` for tool usage. **Issue #1300** (Discord tool forwarding) also remains critical, as channel classification currently strips tools from DMs even when senders are verified operators—a fundamental trust issue for automation workflows.

## Bugs & Stability
**Issue #1433** represents a recent bug report where cron jobs ignore `payload.timeout_secs` settings. Created yesterday and still open with no comments, this appears to be a regression or configuration issue affecting scheduled task reliability. The lack of community engagement suggests it may require maintainer prioritization. No other critical crashes or regressions were reported in the 24-hour window, though the gpt-6 tooling limitation in #1298 represents a significant functional blocker for users on OpenAI's latest model.

## Feature Requests & Roadmap Signals
Several roadmap signals emerge from today's activity:
1. **Model compatibility** - The gpt-6 demand indicates users are early adopting OpenAI's newest reasoning-capable models and need immediate provider support.
2. **Channel intelligence** - The word mention mode request (#1297/#1361) suggests a need for more nuanced group channel behavior beyond simple "shared/private" dichotomies.
3. **Provider diversification** - The Gemini STT addition (#1327) reflects demand for multi-vendor voice solutions beyond Google Cloud.

Given the pattern of adding providers and channel features, users can expect continued focus on multi-platform compatibility and model support in upcoming releases rather than core architecture shifts.

## User Feedback Summary
User feedback today reveals three distinct pain points:
1. **Tooling limitations with new models** - Developers building agentic workflows are blocked by gpt-6's tooling constraints, forcing workarounds or model downgrades.
2. **Discord automation trust** - Operators report that DM tools are incorrectly stripped, breaking trust in bot interactions and requiring manual intervention.
3. **Cron reliability** - Scheduled task timeout configuration is silently ignored, potentially leading to resource exhaustion or missed executions.

The overall sentiment suggests a mature project that's feature-rich but experiencing growing pains as users push into newer AI capabilities and more complex channel scenarios.

## Backlog Watch
Several items demand maintainer attention:
- **#1433** (cron timeout bug) - Open 1 day, no maintainer response. Critical for reliability.
- **#1300** (Discord tool forwarding) - Open since October with 2 comments, updated today. Affects core operator functionality.
- **#1361** (word mention mode) - Open since December 10, no merge yet. Blocks shared channel utility.
- **#1327** (Gemini STT) - Open since November 25, no merge. Expands voice capabilities but requires Google AI Studio key setup.

The team should prioritize #1433 for immediate stability, followed by #1300 to restore operator trust, and then address the backlog of feature PRs that have waited 2+ weeks without merge.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest - 2026-12-31

## Today's Overview
CoPaw (agentscope-ai/QwenPaw) shows moderate development activity on the final day of 2026, with 35 total interactions across Issues and Pull Requests in the last 24 hours. The project maintains a healthy merge rate with 2 PRs merged against 24 open PRs, indicating active development momentum ahead of the new year. However, the issue queue remains notably active with 9 open items, including several critical bugs affecting core functionality like backup/restore operations and session management. The absence of new releases suggests the team is focusing on stabilizing the current 2.3.2b1 development branch rather than publishing formal versions.

## Releases
No new releases were published today. The latest available version remains 2.3.1.post1, with a beta 2.3.2b1 active on the main branch (commit f1489f0). No breaking changes or migration notes are associated with today's activity, as the focus remains on incremental bug fixes and feature refinements to the existing release series.

## Project Progress
Two PRs were merged/closed today, both contributing to system stability and security:
- **#9562**: Fixes backup restoration to preserve checkpoint Git directories, addressing data integrity concerns during workspace recovery.
- **#9572**: Fixes authentication loopback exemptions when a trusted proxy is direct peer, improving security posture for reverse proxy configurations.

Additionally, PR #9577 was updated today, scoping workflow fork isolation to parent sessions—a critical fix for multi-session environments that prevents one session's fork from interfering with another's git state.

## Community Hot Topics
The most active discussion centers on **Issue #9574** (3 comments), which reports that starting `/ultrawork`, `/team`, or `/autopilot` in a new session discards the running forks from previous sessions of the same agent. This is closely followed by **Issue #9575** (2 comments) regarding `spawn_subagent(fork=True)` incorrectly using the agent's default repository instead of the chat-bound repository. These issues collectively highlight a fundamental session/fork isolation problem in the agent workflow system.

Other highly active items include **Issue #9553** (2 comments) about background task notifications being hard-cancelled at the 600-second timeout, and **Issue #9573** (1 comment) concerning macOS Seatbelt sandbox `deny_paths` being overridden by writable mounts.

## Bugs & Stability
Critical bugs reported today revolve around **backup/restore integrity** and **session isolation**:
- **#9552** (closed): Backup failures when selecting workspace or partial backups with workspace inclusion, plus inability to restore model configuration.
- **#9549** (closed): Chat deletion failures after backup restore, blocking further backups with "conversation deletion cleanup is pending" errors.
- **#9578** (open): Feature request to reduce `run_tool_batch` prompt overhead by loading extended examples on demand.
- **#9573** (open): macOS Sandbox `deny_paths` security bypass due to writable mount allow rules overriding configured denials.

Three fix PRs exist for today's bugs: #9562 (backup checkpoint preservation), #9571 (path traversal validation during restore), and #9576 (macOS Seatbelt deny_paths enforcement). However, #9552 and #9549 remain without dedicated PRs in the current update cycle.

## Feature Requests & Roadmap Signals
Today features two enhancement-focused PRs:
- **#9577**: Isolating workflow fork scopes by parent session (merged/closed today).
- **#9578**: Reducing `run_tool_batch` prompt overhead via on-demand extended example loading.

Feature request **#9143** (2 comments, opened Dec 8) proposes providing universal remote tool execution capability for the QwenPaw Runtime, and **#9130** (2 comments, opened Dec 8) requests migrating shared space capabilities to Hub team Runtime. Both remain open with enterprise version implementations already deployed, suggesting these are high-priority upstream integration items.

## User Feedback Summary
Users report significant pain points with **backup/restore workflows**—multiple issues (#9552, #9549) describe broken backup functionality that either fails during packaging or renders restored workspaces unusable due to missing model configurations and deleted chats. **Session management** is another major concern, with #9574/#9575 revealing that multi-session agent workflows actively destroy each other's state. **Security** configurations, particularly macOS sandbox settings (#9573), also draw concern from users running the application in restricted environments.

## Backlog Watch
Several important items need maintainer attention:
- **#9553**: Background task notifications hard-cancelled at 600s timeout while agents work—2 comments, no PR.
- **#9575**: `spawn_subagent(fork=True)` repository binding issue—2 comments, no PR.
- **#9143** and **#9130**: Both opened on Dec 8 with 2 comments each, representing month-old feature proposals with enterprise implementations already running but not yet merged upstream.
- **#9529**: Follow-up PR to close recovery gaps from #9377, updated Dec 28, still open with no comments.

The project demonstrates active maintenance with 26 PRs in the last 24h, but the high issue count (9 open) and several critical functional bugs suggest the team is in a stabilization phase rather than major feature development as 2026 closes.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

Here is the project digest for ZeroClaw as of 2026-12-31.

### 1. Today's Overview
ZeroClaw exhibits extremely high daily activity, with 13 new issues and 50 PRs merged or updated in the last 24 hours. The project is currently in a state of rapid iteration, focused on stabilizing critical infrastructure (runtime, shell, and channel integrations) while adding significant new capabilities in memory and provider support. The volume of activity suggests a pre-release stabilization phase or a major feature push culminating in the end of the year.

### 2. Releases
No new releases were published today. The latest release history is currently empty, indicating the project is likely in active development on the `master` branch, with changes being funneled directly into the main line rather than tagged releases at this moment.

### 3. Project Progress
Today saw significant progress in session management and infrastructure hardening. PR #13861 integrated the final approval and recovery stack for Matrix, completing a multi-slice implementation. Security and reliability were addressed via #13884, which preserves OIDC+WSS sessions on re-login and hardens daemon subprocess reaping. Additionally, #13836 optimized config reading, stripping approximately 7.9 MB from the release binary to meet size constraints.

### 4. Community Hot Topics
The most discussed issue is **#9859**, a critical P1 bug where distroless release images are missing `/bin/sh`, breaking webhook functionality and runtime shells. This has garnered 4 comments and 1 upvote, highlighting a fundamental infrastructure blocker. On the PR side, #13885 and #13887 (both by kstanghere) are highly active, fixing notification dispatch order for Bluesky and Reddit respectively, reflecting community focus on chat integrity.

### 5. Bugs & Stability
Stability is a mixed bag today. Several high-risk security advisories were flagged by CI, most notably **#13863** and **#13832**, both reporting `RUSTSEC-2026-0724` and related advisories, indicating active dependency vulnerability management. Operational bugs include **#13865** (Telegram broadcast posts silently dropped) and **#13830** (Dashboard Sessions tab not refreshing), both marked S2/S3 severity. Notably, **#12220** (fixing process group reaping for shell commands) appears to have a corresponding PR (#12220) currently open, suggesting an active fix cycle.

### 6. Feature Requests & Roadmap Signals
Feature development is robust. **#13878** and **#13892** both target external memory reranker improvements, specifically API key support and centralized CA certificate handling, signaling a roadmap focus on secure, modular memory backends. **#12480** seeks to standardize the default web search provider, and **#8584** aims to consolidate web dashboard localization. These indicate a push toward reducing configuration friction and improving the out-of-the-box user experience.

### 7. User Feedback Summary
User pain points are heavily concentrated on channel reliability and runtime environments. The "silently dropped" Telegram broadcasts (#13865) and the missing `/bin/sh` in releases (#9859) represent critical friction points where the agent fails to perform basic tasks. There is also visible dissatisfaction regarding the dashboard's UI polish, such as the missing page padding on the SOP Runs page (#13867) and the lack of code block copy functionality (#13452), suggesting a need for balance between backend stability and frontend refinement.

### 8. Backlog Watch
**#13892** (one shared loader for operator-supplied CA certificates) is a newly opened issue (created today) that addresses architectural duplication. It has zero comments but is tagged as high risk, suggesting it may be a blocking dependency for several other features (like #13878). **#11881** (Goal mode provider attempts) is a massive, long-running PR (created in October) with no comments updated recently, likely requiring maintainer triage to unblock the "Goal Mode V1" feature set.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*