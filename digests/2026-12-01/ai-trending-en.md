# AI Open Source Trends 2026-12-01

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-01 15:37 UTC

---

### Step 1 (Filter): AI Relevance Screening
Based on the data provided, the following projects are clearly AI/ML relevant. General infrastructure (nginx), frontend frameworks, and pure utilities are excluded.

**Selected AI Projects:**
*   `elementalsouls/Claude-BugHunter` (AI Security/Red-teaming)
*   `obra/superpowers` (Agentic framework)
*   `HKUDS/CLI-Anything` (Agent-native CLI hub)
*   `jingyaogong/minimind` (LLM Training)
*   `cursor/plugins` (AI Tooling)
*   `firecrawl/firecrawl` (Agent knowledge infra)
*   `cathrynlavery/diagram-design` (AI-assisted diagram design - borderline UI, but explicitly lists AI Code tools in description, included for completeness of "AI applications")
*   `mvanhorn/last30days-skill` (AI Research agent)
*   `google-labs-code/stitch-skills` (Agent Skills library)
*   `mjmirza/app-store-compliance` (AI policy/guardrails)
*   `toeverything/AFFiNE` (Not explicitly AI core, but "knowledge base" context + AI tools listed; included)
*   `XiaoYouChR/Ghost-Downloader-3` (Downloader - not AI core, excluded)
*   `zhouxiaoka/autoclip` (Video clipping - AI core for video processing, included)
*   **Topic Search Projects** (12 items, all explicitly tagged `ai-agent`, `llm`, `llm-model`, or `rag`).

---

### Step 2 (Categorize) & Step 3 (Output Report)

#### 1. Today's Highlights
The AI open-source ecosystem is experiencing a surge in **agentic infrastructure** and **domain-specific tooling**. Notably, the "Agent Skills" paradigm is dominant, with projects like `obra/superpowers` and `google-labs-code/stitch-skills` seeing significant daily star gains (+1,020 and +622 respectively). Concurrently, there is strong momentum in **local LLM training**, exemplified by `jingyaogong/minimind`, which guides users to train a 64M parameter model in two hours, reflecting a community drive for accessibility. Finally, **RAG optimization** is a technical focus, with tools like `headroomlabs-ai/headroom` aiming to slash token consumption by up to 95% for JSON outputs, signaling a maturation of retrieval-augmented generation pipelines.

#### 2. Top Projects by Category

**🔧 AI Infrastructure**
*Projects providing the foundational SDKs, frameworks, and dev tools for building AI applications.*

| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 214,246 (+814) | +1,034 since 2026-11-30 | A knowledge infrastructure platform that connects AI agents to the web and Alexandria library, effectively serving as the "search and data" layer for autonomous agents. |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 331,448 (+1,020) | +1,304 since 2026-11-30 | An agentic skills framework and software development methodology designed to standardize how AI agents execute tasks and interact with codebases. |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | TypeScript | 15,142 (+468) | +622 since 2026-11-30 | A library of Agent Skills adhering to the open Agent Skills standard, ensuring compatibility with major coding agents like Gemini CLI and Claude Code. |

**🤖 AI Agents / Workflows**
*Projects focusing on multi-agent systems, automation, and complex task orchestration.*

| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Python | 31,164 (+1,590) | +2,095 since 2026-11-30 | A comprehensive skill bundle for Claude Code featuring 85 skills and 16 slash commands dedicated to bug hunting and external red-team security work. |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Python | 69,246 (+617) | +823 since 2026-11-30 | "CLI-Anything" aims to make all software agent-native by providing a CLI hub that integrates various tools and models directly into the command line. |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | 78,703 (+754) | +968 since 2026-11-30 | An AI agent skill that researches topics across Reddit, X, YouTube, and HN, synthesizing a grounded summary of the last 30 days of information. |

**📦 AI Applications**
*Specific vertical applications or consumer-facing tools leveraging AI.*

| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 74,163 (+696) | +922 since 2026-11-30 | A tutorial and framework allowing users to train their own 64M parameter LLM from scratch in approximately two hours, democratizing LLM training. |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | 20,027 (+796) | +1,072 since 2026-11-30 | An open-source alternative to OpusClip that uses AI for local-first video clipping, automatically generating shorts, subtitles, and cover art from long-form content. |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | HTML | 76,936 (+893) | +1,218 since 2026-11-30 | A self-contained collection of 52 editorial diagram types designed for AI Code tools (Cursor, Claude Code, etc.), outputting clean HTML/SVG for design workflows. |

**🧠 LLMs / Training**
*Model weights, training frameworks, and tools for fine-tuning or training large language models.*

| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 74,163 (+696) | +922 since 2026-11-30 | (Listed for training focus) Provides the code and methodology to train a 64M parameter LLM from absolute zero, emphasizing a "two-hour" onboarding process for developers. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 147,051 (+738) | +738 since 2026-11-29 | An automated AI workflow that generates high-definition short videos from a topic or keyword, leveraging large model automation for content creation. |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | Dart | 35,998 (+1,199) | +1,199 since 2026-11-30 | "DeepSeek Harness" (dsh-go) allows for local mobile execution or remote control of a computer, optimizing LLM agent performance on resource-constrained devices. |

**🔍 RAG / Knowledge**
*Vector databases, retrieval-augmented generation, and knowledge management tools.*

| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 81,247 (+553) | +553 since 2026-11-24 | A compression tool that reduces token counts by 20% for coding agents and 60-95% for JSON outputs before reaching the LLM, acting as a proxy to optimize RAG pipeline costs. |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 155,751 (+622) | +622 since 2026-11-30 | Transforms codebases, documentation, and SQL schemas into queryable knowledge graphs, providing a deterministic AST-based alternative to vector stores for RAG. |
| [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) | Python | 64,817 (+727) | +727 since 2026-11-29 | A lifelong personalized tutoring system that leverages RAG and AI models to provide customized educational content and lifelong learning paths. |

#### 3. Trend Signal Analysis
Today's data reveals a distinct consolidation around **Agentic Infrastructure** and **Skill-based workflows**. The dominance of TypeScript-based projects like `firecrawl` and `stitch-skills` indicates a shift toward building scalable, web-native agent ecosystems rather than isolated Python scripts. Furthermore, the appearance of `elementalsouls/Claude-BugHunter` with a massive +2,095 star delta underscores a growing enterprise and security focus—developers are not just building agents, but arming them for red-teaming and vulnerability discovery. The recurring appearance of `minimind` in both trending and topic search lists highlights a persistent community interest in "DIY" LLM training, suggesting that as commercial model costs rise, the open-source appetite for reproducible, low-resource training recipes remains high. Finally, the focus on **RAG optimization** (exemplified by `headroomlabs-ai/headroom`) marks a move from *retrieving* information to *efficiently compressing* it, a necessary evolution as context windows expand and token costs become a primary concern for developers.

#### 4. Community Hot Spots
*   **Agent Skills Standards:** Projects like `stitch-skills` and `obra/superpowers` are gaining traction, indicating the community is standardizing how agents "think" and execute, which is critical for multi-agent interoperability.
*   **Local & Efficient Training:** `minimind` continues to be a hotspot for developers seeking to understand LLM internals without expensive compute, representing the "long tail" of open-source AI accessibility.
*   **RAG Cost Optimization:** `headroomlabs-ai/headroom` is a critical project for developers scaling RAG pipelines, offering a tangible way to reduce API costs and latency.
*   **AI-Enhanced Security:** The explosive growth of `Claude-BugHunter` signals a niche but vital intersection of AI coding tools and cybersecurity, where agents are being trained to find flaws in code autonomously.
*   **Vertical AI Tooling:** `autoclip` and `MoneyPrinterTurbo` demonstrate that the "killer app" for many users remains AI-driven media generation and manipulation, focusing on consumer-facing content creation.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*