# AI Open Source Trends 2026-11-30

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-11-30 07:44 UTC

---

# AI Open Source Trends Report – 2026-11-30

## Step 1 (Filter) & Step 2 (Categorize)
From the provided data, the following projects are clearly related to AI/ML and have been categorized into the specified groups. Projects excluded as non-AI include: `superpowers` (general agentic framework), `CLI-Anything` (general software integration), `diagram-design` (template library), `last30days-skill` (general research agent), `stitch-skills` (general skill library), `app-store-compliance` (legal/regulatory), `opensre` (CI/CD reliability), `AFFiNE` (general knowledge base), `Ghost-Downloader-3` (downloader tool), `autoclip` (video clipping), `dsh-Go` (mobile control), and `caveman` (Go LLM proxy, categorized separately due to proxy nature but included here for completeness of LLM-related tools). Note: `superpowers` appears in both lists but is categorized as AI Infrastructure due to its "agentic skills framework" nature.

**Filtered & Categorized Projects:**

| Category | Projects |
| :--- | :--- |
| 🔧 **AI Infrastructure** | firecrawl, affaan-m/ECC, ollama |
| 🤖 **AI Agents / Workflows** | elementalsouls/Claude-BugHunter, graphify, thedotmack/claude-mem, NousResearch/hermes-agent, CopilotKit/CopilotKit |
| 📦 **AI Applications** | minimind, autoclip |
| 🧠 **LLMs / Training** | minimind, rasbt/LLMs-from-scratch, juliusbrussee/caveman |
| 🔍 **RAG / Knowledge** | graphify, thedotmack/claude-mem, bojieli/ai-agent-book |

---

## Step 3 (Output Report)

### 1. Today's Highlights
The AI open-source ecosystem today is dominated by **inference and knowledge infrastructure**, with `firecrawl` and `affaan-m/ECC` leading massive star surges. Training and fine-tuning remain active, highlighted by `minimind`'s claim that a 64M parameter LLM can be trained from scratch in two hours. Agent frameworks continue to evolve, with `elementalsouls/Claude-BugHunter` introducing a comprehensive red-team skill bundle, and `graphify` providing deterministic knowledge-graph RAG pipelines. The appearance of new RAG and agent tools suggests a maturing focus on making LLMs more practical and secure for real-world deployment.

### 2. Top Projects by Category

#### 🔧 AI Infrastructure
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 213,212 (+655) | +743 since 2026-11-29 | Knowledge infrastructure that searches, scrapes, and accesses 550+ data providers through a single API, making agents "smarter" by bridging the gap between web data and LLM context. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 313,176 (+560) | +560 since 2026-11-29 | An agent harness performance optimization system focusing on skills, instincts, memory, and security for coding agents like Claude Code and Cursor, emphasizing research-first development. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 188,563 (+512) | +512 since 2026-11-25 | A runtime that supports a wide range of models (Qwen, Gemma, DeepSeek, etc.), enabling developers to run hundreds of LLMs locally with a simple API. |

#### 🤖 AI Agents / Workflows
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Python | 29,069 (+1,221) | +1,458 since 2026-11-29 | A skill bundle of 85 techniques and 16 slash commands for bug hunting and red-team work, curating 681 disclosed-report patterns across 24 vulnerability classes and adding enterprise attack matrices. |
| [graphify-labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 155,129 (+784) | +784 since 2026-11-28 | Turns any codebase (with docs, SQL, configs, PDFs) into a queryable knowledge graph via local AST parsing, offering a deterministic RAG alternative to vector stores for Claude Code and Cursor. |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 120,718 (+655) | +655 since 2026-11-27 | Provides persistent context across sessions by compressing agent activity with AI and injecting relevant memories back into future sessions, working across Claude Code, OpenClaw, and Gemini. |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 267,097 (+617) | +617 since 2026-11-27 | An agent framework that "grows with you," designed for continuous improvement and adaptation in long-term workflows. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,057 (+508) | +508 since 2026-11-07 | The frontend stack for agents and generative UI, supporting React, Angular, Mobile, Slack, and AG-UI Protocol, enabling generative UI and agent actions in existing apps. |

#### 📦 AI Applications
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 73,241 (+353) | +589 since 2026-11-29 | Claims to train a 64M parameter LLM from scratch in just two hours, providing step-by-step code for education and rapid prototyping of small-scale models. |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | 18,955 (+557) | +682 since 2026-11-29 | A local-first AI video clipping tool that auto-generates shorts, subtitles, and captions from podcasts and interviews, positioning itself as an open-source alternative to OpusClip. |

#### 🧠 LLMs / Training
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,318 (+587) | +587 since 2026-11-21 | A step-by-step PyTorch tutorial series implementing a ChatGPT-like LLM from scratch, widely used for learning LLM fundamentals and architecture. |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 73,241 (+353) | +589 since 2026-11-29 | (Also appears here) Provides a pragmatic, code-first approach to training small LLMs, emphasizing accessibility and rapid iteration. |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Go | 123,767 (+611) | +611 since 2026-11-27 | A skill and local proxy for coding agents that strips down tool output to minimal tokens, ensuring shorter answers and full recoverability of original data. |

#### 🔍 RAG / Knowledge
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [graphify-labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 155,129 (+784) | +784 since 2026-11-28 | (Also appears in AI Infrastructure) Deterministic knowledge-graph RAG that parses codebases and documents into structured edges, avoiding vector-store ambiguity. |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 120,718 (+655) | +655 since 2026-11-27 | (Also appears in AI Agents) Persistent session memory compression and injection for agents, functioning as a knowledge-management layer. |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | Python | 60,333 (+583) | +583 since 2026-11-24 | An open-source book (Chinese title: *Deep Understanding of AI Agent*) covering design principles and engineering practices, with accompanying code and PDFs. |

---

### 3. Trend Signal Analysis
Today's hot list reveals a clear momentum shift toward **inference-time optimization and knowledge infrastructure**. The most explosive category is AI Infrastructure, led by `firecrawl`'s 655-star surge and `ECC`'s focus on agent security and memory—signaling that the community is moving beyond simple prompting toward building reliable, data-rich agent ecosystems. In the Agents category, `Claude-BugHunter`'s massive +1,221 today indicates a heightened focus on AI security and red-teaming, likely catalyzed by increased enterprise adoption of coding agents. The appearance of `graphify` as a deterministic RAG alternative to vector stores suggests developers are seeking more predictable, context-preserving retrieval methods for complex codebases. Notably, first-time entries like `claude-mem` and `graphify` introduce novel approaches to memory and knowledge organization, whereas the repeated appearance of `minimind` and `LLMs-from-scratch` reflects the compounding interest in low-barrier model training. There is a distinct lack of discussion around large-scale model releases or major industry events in the trending data, with focus instead on tooling, security, and practical deployment. Absences from the list—such as major foundation model repos—are stable, not declining, confirming that current mindshare is firmly on the applied layer.

### 4. Community Hot Spots
* **Firecrawl as the data backbone for agents**: With +743 stars today and 550+ data providers, firecrawl is becoming the de facto API for grounding agents in real-time web data. Developers should focus on integrating this for RAG pipelines that require live information.
* **Deterministic RAG via graphify**: The +784 star surge for graphify indicates strong interest in replacing probabilistic vector search with structured knowledge graphs for code and documentation. This is a key direction for agent reliability in software engineering tasks.
* **Agent red-teaming with Claude-BugHunter**: The +1,221 star jump shows a urgent community need for security tooling as agents gain agency. The 85-skill bundle and vulnerability matrices provide a practical starting point for safety testing.
* **Persistent memory solutions (claude-mem)**: The +655 star growth highlights the challenge of long-horizon agent workflows. Developers building multi-session agents should evaluate compression-based memory layers to maintain context without context-window bloat.
* **Small-model training accessibility (minimind)**: The enduring popularity of minimind (training a 64M LLM in 2 hours) suggests that the next wave of AI development will be driven by developers prototyping and fine-tuning compact models locally, rather than relying solely on API access.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*