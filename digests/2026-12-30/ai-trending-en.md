# AI Open Source Trends 2026-12-30

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-30 05:53 UTC

---

# AI Open Source Trends Report – 2026-12-30

### Step 1 (Filter)
Selected AI/ML-relevant projects from the trending and topic data, excluding general tools, frontend frameworks, and games. Projects flagged with `[topic:llm]`, `[topic:ai-agent]`, `[topic:ml]`, `[topic:rag]`, or `[topic:vector-db]` were kept. Non-AI trending repos (e.g., general utility repos without AI tags) were excluded.

### Step 2 (Categorize)
Projects grouped into: AI Infrastructure, AI Agents/Workflows, LLM/Training, RAG/Knowledge, and AI Applications.

---

## 1. Today's Highlights
The AI open-source ecosystem today is dominated by **agentic infrastructure** and **knowledge retrieval**. The trending list is led by autonomous hacking and internet-scraping agents, while the topic search reveals strong momentum in LLM tooling, vector databases, and RAG applications. Notably, `firecrawl/firecrawl` and `ollama/ollama` continue to attract massive star growth, reflecting developer demand for web-accessible knowledge and local model execution. The appearance of new agents like `freefall` and `Vibe-Trading` signals a broadening of agent use cases beyond coding into media and finance.

## 2. Top Projects by Category

### 🔧 AI Infrastructure
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 225,615 (+928) | +928 since 2026-12-28 | A knowledge infrastructure that connects agents to the web and to Alexandria, a library of curated data, making agents significantly smarter via real-time web access. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 191,893 (+572) | +572 since 2026-12-25 | Enables running 100+ local LLMs (Qwen, Llama, Mistral, etc.) directly on macOS, Linux, and Windows, simplifying local AI development. |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 151,340 (+514) | +514 since 2026-12-16 | The de facto agent engineering platform, providing composable chains, agents, and tool integration for LLM-powered applications. |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Python | 44,278 (+510) | +510 since 2026-12-17 | A self-evolving context database unifying agent memory, knowledge RAG, and skills, designed for long-term agent context management. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | 361,211 (+1134) | +8,029 since 2026-12-20 | A curated collection of shell skills for AI agents, drawn from the author's `.agents` directory, emphasizing practical CLI utilities. |

### 🤖 AI Agents / Workflows
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 130,620 (+1676) | +1,482 since 2026-12-29 | An agent that gives AI "eyes" on the entire internet, enabling reading and searching Twitter, Reddit, YouTube, GitHub, and Bilibili with zero API fees. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | 30,790 (+2508) | +2,018 since 2026-12-29 | An autonomous hacking agent for Red Team operations, demonstrating the growing intersection of AI and cybersecurity. |
| [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat) | Rust | 5,410 (+1877) | +1,145 since 2026-12-29 | An open-source WeChat client alternative with AI agent support (OpenClaw), bridging social media automation and desktop CLI. |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | Python | 24,060 (+1197) | +1,058 since 2026-12-29 | A personal AI news radar that filters noise and delivers signal, showcasing agentic curation for information overload. |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | 88,836 (+632) | +632 since 2026-12-28 | An agentic social search engine that researches any topic across Reddit, X, YouTube, TikTok, HN, and 15+ sources in the last 30 days. |

### 🧠 LLMs / Training
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | ---: | ---: | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 277,679 (+390) | +620 since 2026-12-29 | A self-growing agent framework that evolves with user interaction, reflecting the trend toward adaptive, long-horizon AI companions. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 331,844 (+603) | +603 since 2026-12-29 | An agent harness performance optimization system focusing on skills, instincts, memory, and security for Claude Code, Codex, and beyond. |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Rust | 133,236 (+561) | +34,748 since 2026-11-01 | A design vocabulary for coding agents, enabling polished code review, critique, and audit to catch AI-generated slop before shipping. |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 166,645 (+540) | +540 since 2026-12-29 | Turns any codebase (with docs, SQL, configs, PDFs) into a queryable knowledge graph, providing deterministic AST parsing for LLM reasoning. |
| [datamllab/OpenEBFM](https://github.com/datamllab/OpenEBFM) | Python | 802 (+195) | +195 since 2026-12-13 | Open-source code for training and scaling energy-based foundation models, a niche but growing area of LLM research. |

### 🔍 RAG / Knowledge
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | ---: | ---: | ---: | :--- |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | Python | 149,957 (+552) | +552 since 2026-12-26 | A curated catalog of 100+ AI agents, agent skills, and RAG apps, serving as a primary reference for the application-layer ecosystem. |
| [paperless-ngx/paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) | Python | 50,083 (+721) | +721 since 2026-12-16 | A community-supported document management system that scans, indexes, and archives all documents, integrating OCR and LLM-powered search. |
| [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) | Python | 69,916 (+561) | +561 since 2026-12-27 | A lifelong personalized tutoring system built on RAG and agentic workflows, aiming to deliver lifelong learning experiences. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 44,904 (+535) | +535 since 2026-12-28 | A personal trading agent that applies agentic analysis to financial markets, demonstrating vertical-specific RAG and decision-making. |
| [f/prompts.chat](https://github.com/f/prompts.chat) | MDX | 181,814 (+528) | +528 since 2026-12-25 | A community-driven prompt repository (fork of Awesome ChatGPT Prompts) for sharing and collecting prompts, self-hostable for organizational privacy. |

---

## 3. Trend Signal Analysis
Today’s hot list confirms that **agentic infrastructure**—particularly tools that bridge LLMs to the web, local execution, and knowledge retrieval—is the primary driver of community momentum. The top three trending repos (`agent-sprite-forge`, `Decepticon`, `Horizon`) all center on autonomous agents performing specialized tasks (game art, hacking, news curation), while the topic search highlights `firecrawl/firecrawl`, `ollama/ollama`, and `langchain-ai/langchain` as the foundational layers enabling those agents. A notable new tech direction is the appearance of `Agent-Reach` and `freefall` in the agent category, both focusing on non-code domains (social media aggregation and voice-screen interaction), signaling a diversification of agent use cases beyond software development. The massive delta on `mattpocock/skills` (+8,029 since Dec 20) and `pbakaus/impeccable` (+34,748 since Nov 01) underscores a growing developer focus on agent tooling, security, and code quality. The first appearances (`🆕`) such as `raea` (render engine) and `freefall` indicate fresh innovation in media generation and voice UI, while the re-appearances (`📈`) show projects that have compounded interest over multiple report cycles—especially `impeccable` and `firecrawl`, which have accrued tens of thousands of stars through sustained utility. Absence from the list, as noted, reflects stability, not decline.

## 4. Community Hot Spots
*   **Web-Connected Agents (`firecrawl/firecrawl`, `Agent-Reach`)**: Projects that grant LLMs real-time web access and search capabilities are seeing the highest growth, reflecting the community's push to overcome the static knowledge cutoff of base models.
*   **Local LLM Runtimes (`ollama/ollama`)**: The continued dominance of `ollama` indicates that developers prioritize privacy, cost-control, and offline capability, making it the de facto standard for local model serving.
*   **Agent Tooling & Security (`impeccable`, `Decepticon`)**: The rise of tools focused on code review auditing and autonomous hacking shows that the ecosystem is maturing toward responsible and robust agent deployment.
*   **Vertical-Specific Agents (`Vibe-Trading`, `Horizon`)**: Niche agents for trading and news curation are gaining traction, suggesting that domain-specific RAG and workflow designs are becoming a key differentiator.
*   **Prompt & Knowledge Sharing (`awesome-llm-apps`, `prompts.chat`)**: The steady growth of curatorial repositories highlights the need for discoverable, reusable patterns as the number of AI projects proliferates.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*