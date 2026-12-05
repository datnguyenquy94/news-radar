# AI Open Source Trends 2026-12-05

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-05 07:15 UTC

---

# AI Open Source Trends Report – 2026-12-05

## Step 1 (Filter): AI-Relevant Projects Selection

From the provided data, the following projects are clearly related to AI/ML. General tools, infrastructure, games, and unrelated repos were excluded. The focus is on AI agents, infrastructure, LLMs, RAG, and related workflows.

## Step 2 (Categorize): Grouping by Category

Projects were grouped into the specified categories. A project may belong to multiple categories; the primary one is listed.

## Step 3 (Output Report)

### 1. Today's Highlights

The GitHub AI ecosystem today is dominated by **agentic workflows** and **infrastructure for LLM-powered applications**. New entrants include `Decepticon`, an autonomous hacking agent for Red Team operations, and `Agent-Reach`, which grants AI agents access to social media and content platforms. Significant momentum is observed in the finance and trading agent space, with `TradingAgents` and `Vibe-Trading` both showing strong weekly growth. Meanwhile, foundational tools like `ollama` and `firecrawl` continue to attract massive community adoption, reflecting the maturation of the stack required to build and deploy AI agents at scale.

### 2. Top Projects by Category

#### 🔧 AI Infrastructure
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 189,164 (+601) | +601 since 2026-11-30 | Provides a unified interface for running 70+ local LLMs including Qwen, DeepSeek, and Gemma, making it the de facto standard for local AI development and deployment. |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 216,933 (+673) | +673 since 2026-12-04 | Offers knowledge infrastructure to make agents smarter by connecting them to the web and a library of curated data, effectively serving as the "web scraper and indexer" for the agentic era. |
| [microsoft/qlib](https://github.com/microsoft/qlib) | Python | 50,858 (+1,507) | +1,507 since 2026-10-14 | An AI-oriented quant investment platform that automates R&D processes via RD-Agent, bridging the gap between AI research and production finance workflows. |

#### 🤖 AI Agents / Workflows
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 117,253 (+1,524) | +1,524 since 2026-11-29 | Equips AI agents with "eyes" to search the entire internet—Twitter, Reddit, YouTube, GitHub—without API fees, addressing the critical data-access gap for autonomous agents. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | 7,323 (+28) | 🆕 first appearance | An autonomous hacking agent designed for Red Team simulations, demonstrating the expanding scope of AI agents into offensive security and automated vulnerability discovery. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 86,531 (+641) | +641 since 2026-12-01 | An AI job search agent that scores jobs against CVs, generates tailored resumes, and provides interview prep, showcasing vertical-specific agent automation for career services. |

#### 📦 AI Applications
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 147,592 (+541) | +541 since 2026-12-01 | Automates the generation of high-definition short videos from topics or keywords using AI large models, representing a popular application of generative AI for content creation. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 39,653 (+544) | +544 since 2026-11-28 | Positions itself as a "Personal Trading Agent," applying agentic AI to personal finance and market analysis, reflecting the growing trend of AI fintech tools for retail users. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 316,712 (+768) | +768 since 2026-12-04 | A performance optimization system for LLM agent skills, instincts, and memory, aiming to enhance the reliability and efficiency of coding agents across platforms like Claude Code and Cursor. |

#### 🧠 LLMs / Training
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | ---: | ---: | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 268,413 (+634) | +634 since 2026-12-03 | An agent framework that "grows with you," likely emphasizing continuous learning and adaptation, representing a key player in the open-weight agent ecosystem. |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Go | 124,954 (+508) | +508 since 2026-12-03 | A skill and local proxy for coding agents that prioritizes token efficiency, advocating for shorter answers and smaller tool outputs to reduce costs and latency. |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 33,842 (+501) | +501 since 2026-11-16 | An open-source AI memory platform that gives agents persistent long-term memory using small models, tackling the critical "amnesia" problem in multi-session agent workflows. |

#### 🔍 RAG / Knowledge
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | ---: | ---: | ---: | :--- |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 157,190 (+918) | +918 since 2026-12-03 | Turns any codebase or documentation into a queryable knowledge graph, providing a deterministic skill for Claude Code, Cursor, and Gemini CLI to enable precise retrieval over complex domains. |
| [meilisearch/meilisearch](https://github.com/meilisearch/meilisearch) | Rust | 60,117 (+516) | +516 since 2026-10-19 | A lightning-fast search engine API bringing AI-powered hybrid search to applications, serving as a critical retrieval layer for RAG pipelines. |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 33,842 (+501) | +501 since 2026-11-16 | (Also categorized under RAG/Knowledge) Functions as an AI memory platform, enabling agents to retain context and facts across long periods using lightweight vector storage. |

### 3. Trend Signal Analysis

Today's data reveals a clear **convergence of agent frameworks and retrieval infrastructure**. The most explosive attention is directed at **AI agents capable of operating across the web and vertical domains**, as evidenced by the massive +1,524 star surge for `Agent-Reach` and the appearance of `Decepticon` in the hacking space. A notable new tech stack direction is the rise of **Go-based tooling** (`caveman`, `ollama`), signaling a push toward performance-optimized, low-latency agent proxies rather than Python-only pipelines. The compounding momentum of established projects like `ollama` (+601) and `firecrawl` (+673) indicates that the community is solidifying around infrastructure that solves the "last mile" of agent deployment—specifically knowledge retrieval and local model execution. The 🆕 first appearances today, particularly `Decepticon` and `Agent-Reach`, represent **new entrants** addressing niche but growing concerns: offensive security automation and internet-scale data access for agents. In contrast, the 📈 re-appearances highlight projects that have **compounded value over time**, such as `qlib` and `ollama`, which continue to attract developers by refining their core utility. This dynamic suggests a maturing ecosystem where innovation is shifting from model capabilities to operational reliability, data integration, and domain-specific automation.

### 4. Community Hot Spots

*   **Agentic Internet Access**: Projects like `Agent-Reach` and `firecrawl` are solving the critical bottleneck of giving AI agents reliable, fee-free access to web data. Developers should focus here to enable truly autonomous workflows that can research, browse, and act without API constraints.
*   **Local LLM Orchestration**: The continued dominance of `ollama` underscores the demand for running powerful models locally. This trend is vital for privacy-conscious enterprises and developers seeking to avoid rate limits and censorship.
*   **Finance & Trading Automation**: With `TradingAgents` and `Vibe-Trading` showing strong momentum, the intersection of AI agents and personal finance is a high-growth area. These tools demonstrate the shift from experimental agents to production-ready financial assistants.
*   **Memory and Knowledge Graphs**: The parallel growth of `cognee` and `graphify` highlights that the industry is moving past "stateless" prompting. Investing in persistent memory and structured knowledge retrieval will be key to building complex, multi-step agentic systems.
*   **Token-Efficient Proxy Layers**: Tools like `caveman` represent a shift toward optimizing the "thought" process of agents. As token costs scale with complexity, these lightweight proxies will become essential for cost-effective agent deployment.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*