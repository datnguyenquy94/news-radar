# AI Open Source Trends 2026-12-06

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-06 07:01 UTC

---

**GitHub AI Open Source Trends Report**
*Date: 2026-12-06*

### Step 1 (Filter) & Step 2 (Categorize)
I filtered the provided data for clear AI/ML relevance, excluding general tools, frontend frameworks, and CRM templates. I categorized the remaining projects into: **AI Infrastructure**, **AI Agents / Workflows**, **LLMs / Training**, **RAG / Knowledge**, and **AI Applications**.

---

### 1. Today's Highlights
Today's trending data reveals intense focus on LLM inference efficiency and AI agent tooling. The most significant momentum is driven by **unslothai/unsloth** and **ggml-org/llama.cpp**, both surpassing +180 stars today, indicating a sustained community push for local, high-performance LLM deployment. Notably, **Strata** and **omlx** represent a shift toward native, hardware-optimized inference servers for consumer hardware, while **cursor/plugins** and **Alishahryar1/free-claude-code** highlight the growing demand for accessible agent harnesses and model interaction tools.

### 2. Top Projects by Category

#### 🔧 AI Infrastructure
*Projects focusing on frameworks, SDKs, inference engines, developer tools, and CLIs.*

| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | Python | 81,335 (+181) | 🆕 first appearance | A local UI for running and training LLMs and diffusion models, supporting an extensive range of frameworks including GGUF, MLX, and Qwen4. Its first-time appearance with +181 stars signals a major update or surge in adoption for local AI workflows. |
| [jundot/omlx](https://github.com/jundot/omlx) | Python | 24,551 (+81) | 🆕 first appearance | An LLM inference server featuring continuous batching and SSD caching, specifically designed for Apple Silicon via the macOS menu bar. It represents a specialized infrastructure play for Mac AI developers. |
| [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | C++ | 137,743 (+173) | +3,055 since 2026-11-13 | The definitive C/C++ inference engine for LLMs. The massive +3,055 star delta since mid-November confirms it remains the backbone infrastructure for local AI deployment. |

#### 🤖 AI Agents / Workflows
*Projects involving agent frameworks, automation, and multi-agent systems.*

| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 317,258 (+546) | +546 since 2026-12-05 | An agent harness performance optimization system focusing on skills, instincts, memory, and security for major coding tools like Claude Code and Codex. The consistent daily growth underscores its role as a critical productivity layer for AI-assisted development. |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 122,849 (+537) | +537 since 2026-11-29 | Infrastructure for open-source browser agents, enabling automated web interaction and control. Its steady growth reflects the increasing need for automated web navigation and testing. |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 121,902 (+523) | +523 since 2026-12-03 | A persistent context system for agents across sessions, compressing agent activity with AI and injecting relevant context into future runs. It addresses the critical "memory" gap in long-running agent workflows. |

#### 🧠 LLMs / Training
*Projects involving model weights, training frameworks, and fine-tuning tools.*

| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | 21,968 (+274) | +596 since 2026-12-04 | Official plugin specification and plugins for the Cursor editor, tightening the integration between the AI code editor and the broader ecosystem. |
| [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) | Python | 77,501 (+397) | +7,998 since 2026-11-13 | A harness allowing free access to Claude Code and other models via terminal, app, IDE, or browser. The enormous +7,998 delta since November indicates a viral uptake or a significant policy/access change. |
| [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) | JavaScript | 68,947 (+593) | +593 since 2026-11-17 | A local-first agent experience platform for owning intelligence, bundling RAG and LLM capabilities. Its consistent growth reflects the "self-hosted AI" trend. |

#### 🔍 RAG / Knowledge
*Projects involving vector databases, retrieval-augmented generation, and knowledge management.*

| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [langgenius/dify](https://github.com/langgenius/dify) | Python | 162,492 (+507) | +507 since 2026-11-27 | A collaborative workspace for building Agentic workflows and RAG pipelines with rich model and tool support. Its broad feature set and +507 stars today make it a central hub for AI application development. |
| [thedaviddias/Front-End-Checklist](https://github.com/thedaviddias/Front-End-Checklist) | MDX | 74,940 (+614) | +614 since 2026-10-01 | Essential checklist for modern web development, tailored for humans and AI agents. While traditionally a frontend resource, its AI-agent tag and sustained growth mark it as a foundational workflow reference. |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Python | 43,252 (+527) | +527 since 2026-11-25 | A self-evolving context database unifying agent memory, knowledge RAG, and skills. It represents a specialized infrastructure play for long-term agent memory management. |

#### 📦 AI Applications
*Specific applications and vertical solutions.*

| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Strata](https://github.com/Niko1221/Strata) | C++ | 52,310 (+804) | 🆕 first appearance | An inference engine supporting all major hardware (Intel, AMD, Nvidia, Apple) with one-click install. Its first appearance and +804 today signal a push for consumer-grade, cross-platform AI accessibility. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | 340,694 (+1125) | +895 since 2026-12-05 | A collection of "skills" for real engineers, sourced from the `.agents` directory. The massive daily star count reflects its utility as a shared resource for AI agent tooling. |
| [VoltAgent/awesome-design-md](text) | Markdown | 135,126 (+1600) | +22,138 since 2026-09-02 | A collection of DESIGN.md files analysis by popular brand design systems, enabling coding agents to generate matching UI. The enormous +1,600 today and +22k since September indicate it has become a primary reference for design-to-code AI workflows. |

---

### 3. Trend Signal Analysis (248 words)
Today's data reveals a maturation of the AI open-source stack toward **inference efficiency and hardware accessibility**. The explosive growth of **VoltAgent/awesome-design-md** (+1,600 stars) and **mattpocock/skills** (+1,125) highlights a shift from pure model development toward the "plumbing" of AI—design systems and reusable agent skills that allow coding agents to function effectively in production environments. Simultaneously, the infrastructure layer is solidified by the continued dominance of **ggml-org/llama.cpp** and the first-time surge of **Strata**, which aims to democratize high-performance inference across diverse consumer hardware, moving beyond the Apple Silicon focus of projects like **omlx**.

A critical trend is the emergence of **free-claude-code** and **ECC**, which address the access and optimization problem for commercial AI tools. The sheer volume of stars for these harnesses suggests a community eager to bypass licensing constraints or optimize existing paid toolchains. Furthermore, the appearance of **Strata** and **unslothai/unsloth** as first-time entrants indicates a fresh wave of tools focused on local training and cross-platform deployment, signaling that the community is actively solving the "run anywhere" problem for LLMs. The consistent, moderate growth across RAG and agent frameworks (like **dify** and **browser-use**) indicates these are becoming stable, integral components of the AI stack rather than experimental novelties.

### 4. Community Hot Spots
*   **Cross-Platform Inference:** **Strata** and **ggml-org/llama.cpp** are the primary destinations for developers needing to run models locally on non-Apple hardware. Focus here for the latest optimization techniques.
*   **Agent Skill Curation:** **mattpocock/skills** and **VoltAgent/awesome-design-md** are becoming essential repositories for teams building multi-agent systems, offering standardized "capabilities" and UI/UX patterns.
*   **Local Training & UI:** **unslothai/unsloth** is the go-to for developers wanting a local interface to manage and fine-tune diverse model families (GGUF, MLX, etc.) without cloud dependencies.
*   **Persistent Agent Memory:** **thedotmack/claude-mem** and **volcengine/OpenViking** are the leading solutions for the "statefulness" problem, enabling agents to learn and recall context across sessions, which is crucial for complex task automation.
*   **Harness & Accessibility:** **Alishahryar1/free-claude-code** and **affaan-m/ECC** represent the frontier of community-driven efforts to integrate and optimize leading commercial models within open-source workflows.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*