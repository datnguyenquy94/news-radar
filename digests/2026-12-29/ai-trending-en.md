# AI Open Source Trends 2026-12-29

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-29 06:50 UTC

---

# AI Open Source Trends Report – 2026-12-29

### Step 1 (Filter)
Excluded projects unrelated to AI/ML (general operations research tools, browser games, pure frontend frameworks). Retained 14 AI-relevant projects from the Trending List and 12 from the Topic Search.

### Step 2 (Categorize)
Projects grouped into: AI Agents/Workflows, AI Infrastructure, RAG/Knowledge, and LLMs/Training.

---

## 1. Today's Highlights
The AI agent ecosystem continues to dominate GitHub trending, with **Agent-Reach** and **Horizon** leading massive daily star surges (+2,232 and +1,853 respectively). **LightRAG** and **Graphify-Labs/graphify** signal sustained momentum in retrieval-augmented generation, while **Decepticon** highlights a niche but growing interest in autonomous security agents. The day's data reveals a clear bifurcation: agents that interact with the world (social media, internet) and agents that optimize technical workflows (RAG, code analysis) are both seeing explosive adoption.

## 2. Top Projects by Category

### 🤖 AI Agents / Workflows
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 129,138 (+2,232) | +1,826 since 2026-12-28 | Gives AI agents eyes to see the entire internet; can read & search Twitter, Reddit, YouTube, GitHub, Bilibili, and XiaoHongShu via one CLI with zero API fees. |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | Python | 23,002 (+1,853) | +1,458 since 2026-12-28 | Personal AI news radar that filters noise and delivers signal; built to construct a personal news radar using AI. |
| [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat) | Rust | 4,265 (+841) | 🆕 first appearance | Open source WeChat client alternative for desktop, CLI, API & AI agents (OpenClaw); supports AI agent integration. |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | Python | 46,479 (+871) | +871 since 2026-12-28 | The #1 open-source alternative to OpenAI Skydive; voice + screen agent for macOS that works with any model. |
| [NVIDIA/warp](https://github.com/NVIDIA/warp) | Python | 8,829 (+680) | +621 since 2026-12-28 | Python framework for GPU-accelerated simulation, robotics, and machine learning; enables high-performance robotics and ML workloads. |

### 🔧 AI Infrastructure
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | ---: | ---: | ---: | :--- |
| [google/or-tools](https://github.com/google/or-tools) | C++ | 16,702 (+605) | +590 since 2026-12-28 | Google's Operations Research tools; optimized for routing, scheduling, and optimization problems often used in AI workflows. |
| [lusor-ai/lusor](https://github.com/lusor-ai/lusor) | TypeScript | 2,827 (+920) | +865 since 2026-12-28 | Brings agents to mobile; deploys real iPhones and Android devices in the cloud at scale for mobile agent workflows. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | 28,772 (+1,546) | +9,417 since 2026-12-18 | Autonomous Hacking Agent for Red Team; security-focused autonomous agent with significant recent momentum. |

### 📦 RAG / Knowledge
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | ---: | ---: | ---: | :--- |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | TypeScript | 166,105 (+780) | +780 since 2026-12-27 | Turns any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryable knowledge graph; a skill for Claude Code, Cursor, Codex, and Gemini CLI. |
| [HKUDS/LightRAG](https://github.com/HKUDS/LightRAG) | Python | 41,358 (+884) | +884 since 2026-11-02 | [EMNLP2025] LightRAG: Simple and Fast Retrieval-Augmented Generation; emphasizes simplicity and speed in RAG pipelines. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 96,326 (+699) | +699 since 2026-12-17 | Agent-native database: a RAG engine that grew into context infrastructure; supports complex retrieval workflows. |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 162,392 (+503) | +503 since 2026-12-24 | User-friendly AI interface supporting Ollama, OpenAI API, etc.; widely used gateway for local and hosted LLMs. |

### 🧠 LLMs / Training
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | ---: | ---: | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 277,059 (+777) | +777 since 2026-12-26 | The agent that grows with you; LLM-focused agent framework with a large star count and steady growth. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 331,241 (+678) | +678 since 2026-12-28 | The agent harness performance optimization system; skills, instincts, memory, security, and research-first development for major CLI tools. |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | TypeScript | 125,084 (+658) | +658 since 2026-12-26 | The open-source app everyone uses to manage agents at work; agent management platform for organizational workflows. |

---

## 3. Trend Signal Analysis (248 words)
Today's hot list reveals that **AI agents interacting with external data and interfaces** are capturing the majority of community attention. The top three gainers—Agent-Reach (+2,232), Horizon (+1,853), and Decepticon (+1,546)—are all agent frameworks, with Agent-Reach and Horizon emphasizing web/news navigation and Decepticon focusing on security automation. This suggests developers are prioritizing agents that can **act** in real-world domains rather than purely text-based assistants.

A notable new tech stack direction is the appearance of **agent-wechat** (Rust), the first Rust project in this report's trending list, indicating a potential shift toward performance- and safety-critical agent runtimes. The RAG category remains densely populated, with LightRAG, Graphify, and ragflow all showing consistent weekly growth, underscoring the maturation of retrieval infrastructure as a baseline requirement for production AI applications.

The 🆕 first appearances—agent-wechat and the continued surge of Decepticon—contrast with 📈 re-appearances like Agent-Reach and LightRAG. First entries mark new entrants expanding the ecosystem's boundaries, while re-appearances signal projects that have compounded momentum over time. The data shows no signs of decline across the board; absence from the list simply means unchanged status. The convergence of agent usability, infrastructure optimization, and domain-specific applications defines the current AI open-source momentum.

## 4. Community Hot Spots
* **Agent-Reach**: Highest daily star gain today; developers should focus on its zero-API-fee web scraping capability for building autonomous research agents.
* **LightRAG**: EMNLP 2025 acceptance; ideal for teams needing fast, simple RAG setups without complex vector store overhead.
* **Graphify-Labs/graphify**: Knowledge graph generation from arbitrary codebases; essential for code-aware agent development and RAG over software repositories.
* **freefall**: macOS-native voice/screen agent; valuable for developers building personal productivity agents that interact with desktop applications.
* **open-webui/open-webui**: The de facto interface layer for local LLMs; worth monitoring for new plugin integrations and model support updates.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*