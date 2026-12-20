# AI Open Source Trends 2026-12-20

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-20 04:38 UTC

---

Here is the structured AI Open Source Trends Report based on the 2026-12-20 data.

### Step 1 (Filter) & Step 2 (Categorize)
After filtering for AI relevance and categorizing, the following projects were identified across the provided data. Projects without a clear AI/ML focus (e.g., general utilities, frontend frameworks) were excluded.

**Category: AI Infrastructure**
*   `google/GNM`: Parametric human models and perception stacks.
*   `antirez/ds4`: DeepSeek 4 local inference engine (Metal, CUDA, ROCm).
*   `ollama/ollama`: Model runner supporting dozens of LLMs.

**Category: AI Agents / Workflows**
*   `sickn33/agentic-awesome-skills`: Reusable AI agent skills repository.
*   `HiveForensics-AI/knolo-core`: Open framework for AI agents to share knowledge.
*   `google-gemini/gemini-skills`: Skills for the Gemini API and model interactions.
*   `firecrawl/firecrawl`: Knowledge infrastructure to make agents smarter.
*   `ccch1mneyyy/dsh-Go`: DeepSeek Harness for local PC control.
*   `can1357/oh-my-pi`: Coding agent with IDE integration.

**Category: AI Applications**
*   `immich-app/immich`: Self-hosted photo/video management (AI-powered).
*   `HKUDS/Vibe-Trading`: Personal trading agent.
*   `mattpocock/skills`: Skills for "Real Engineers" (AI-adjacent automation).

**Category: RAG / Knowledge**
*   `HiveForensics-AI/knolo-core`: (Also fits Agents, focuses on knowledge verification).
*   `HKUDS/DeepTutor`: Lifelong personalized tutoring via RAG.

---

### 1. Today's Highlights
Today's trending list is dominated by **AI inference and agent tooling**. The most significant momentum belongs to `antirez/ds4`, which debuted as a new local inference engine for DeepSeek models, signaling a push for Metal/CUDA optimization. Simultaneously, the `Gemini skills` repository surged with +464 stars, reflecting active developer engagement with Google's latest API tooling. In the agent space, `knolo-core` made its first appearance, introducing a "knowledge image" protocol for agent communication without vector databases, while `agentic-awesome-skills` continues its steady climb, adding +4,074 stars since October, underscoring the maturation of reusable agent skill primitives.

### 2. Top Projects by Category

#### 🔧 AI Infrastructure
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [google/GNM](https://github.com/google/GNM) | Python | 3,114 (+351) | 🆕 first appearance | An open ecosystem of parametric human models and perception stacks, starting with GNM Head. Notable for its +351 star debut, backing Google's push into open perception pipelines. |
| [antirez/ds4](https://github.com/antirez/ds4) | C | 24,891 (+77) | 🆕 first appearance | DeepSeek 4 Flash and PRO local inference engine for Metal, CUDA and ROCm. A new entry optimizing DeepSeek models for local hardware acceleration. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 190,784 (+515) | +515 since 2026-12-16 | Get up and running with dozens of LLMs (Qwen, Gemma, DeepSeek, etc.). Maintains massive traction with +515 stars today, remaining the go-to runner for diverse local models. |

#### 🤖 AI Agents / Workflows
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | --- | ---: | ---: | :--- |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | Python | 52,245 (+91) | +4,074 since 2026-10-21 | 3,823+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery. The +4,074 delta since October marks it as a compounding staple in the agent ecosystem. |
| [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) | JavaScript | 510 (+21) | 🆕 first appearance | The open framework AI agents use to share knowledge. Pack knowledge into a portable, verifiable Knowledge Image, pin it by digest, mount it locally over MCP. A first appearance introducing a deterministic, vector-DB-free approach to agent knowledge sharing. |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | Python | 7,176 (+464) | +530 since 2026-12-19 | Skills for the Gemini API, SDK and model/agent interactions. A +464 star surge today indicates highly active developer onboarding for Gemini's agentic tooling. |

#### 📦 AI Applications
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | --- | ---: | ---: | :--- |
| [immich-app/immich](https://github.com/immich-app/immich) | TypeScript | 122,406 (+165) | 🆕 first appearance | High performance self-hosted photo and video management solution. Leverages AI for organization/search, marking a first appearance with massive total stars (122k). |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 40,801 (+78) | +599 since 2026-12-18 | "Vibe-Trading: Your Personal Trading Agent". Consistent momentum with +599 stars since yesterday, positioning it as a leading AI vertical application. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | 353,182 (+1170) | +979 since 2026-12-19 | Skills for Real Engineers. Straight from my .agents directory. A shell-based utility seeing +1,170 stars today, bridging the gap between CLI tools and AI automation. |

#### 🔍 RAG / Knowledge
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | --- | ---: | ---: | :--- |
| [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) | JavaScript | 510 (+21) | 🆕 first appearance | (Also listed under Agents) Focuses on verifiable knowledge management for AI agents via portable "Knowledge Images" and digests, eliminating the need for a vector DB. |
| [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) | Python | 68,302 (+525) | +525 since 2026-12-16 | DeepTutor: Lifelong Personalized Tutoring. Utilizes RAG for personalized educational content, showing steady +525 star growth. |

---

### 3. Trend Signal Analysis
Today's data reveals a clear pivot toward **local inference and agent tooling**. The explosive +1,319 star gain for `cinetic` (cinematic code) and the +1,170 gain for `mattpocock/skills` suggest a broadening definition of "AI projects" to include motion design and engineering productivity suites. However, the most telling signal is the debut of `antirez/ds4`. Its appearance alongside the established `ollama/ollama` indicates the community is actively seeking specialized, high-performance engines for specific model families (like DeepSeek 4) rather than generic runners. Furthermore, `knolo-core`'s first appearance highlights a maturation phase in agent development: the focus has shifted from "making agents work" to "making agents communicate and share knowledge reliably." The +530 growth on `gemini-skills` ties directly into the broader industry shift toward multi-modal and agentic capabilities following recent Gemini API expansions. Notably, the "first appearance" repos (`ds4`, `knolo-core`, `immich`) represent new entrants solving specific infrastructure gaps, whereas the "re-appearance" deltas (`ollama`, `agentic-awesome-skills`, `Vibe-Trading`) demonstrate the compounding effect of projects that have survived multiple report cycles by continuously adding value.

### 4. Community Hot Spots
*   **DeepSeek Local Inference (`antirez/ds4`)**: Worth focus for developers frustrated with generic inference speeds. It represents the community's move toward hardware-specific optimization (Metal/CUDA) for the leading open-weight model.
*   **Agent Knowledge Standard (`HiveForensics-AI/knolo-core`)**: A critical project for the multi-agent future. Its vector-DB-free, determinism approach could become the baseline for agent communication protocols.
*   **Gemini Skill Onboarding (`google-gemini/gemini-skills`)**: Essential for developers integrating Google's latest models. The star surge indicates a successful developer experience rollout.
*   **CLI Engineering Productivity (`mattpocock/skills`)**: A surprising heavy hitter in stars today. It signals that the "AI-native" workflow is increasingly defined by shell scripts and CLI utilities rather than just web UIs.
*   **Code-to-Cinema (`Leonxlnx/cinetic`)**: While perhaps a niche interest, its +1,319 today shows the trending list's expanding scope, where "AI-generated media" is blurring lines with developer tooling.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*