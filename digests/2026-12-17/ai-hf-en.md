# Hugging Face Trending Models Digest 2026-12-17

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-17 05:30 UTC

---

Here is the Hugging Face Trending Models Digest for 2026-12-17.

### Today's Highlights
The Hugging Face leaderboard is currently dominated by the release of **Qwen4**, with the 35B MoE variant leading in sheer download volume. Concurrently, the open-source community is pushing heavily on quantized variants of the newly released **DeepSeek-V4.1-Flash**, with multiple "Uncensored" and GGUF versions cracking the top 30. In the generative media space, **Lightricks/LTX-2.5** remains a powerhouse for video generation, while **ACE-Music** showcases the growing capability of open-source audio models.

### Trending Models

#### 🧠 Language Models (LLMs, chat models, instruction-tuned)
| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 10,213 | 355,962 | The flagship release of Qwen4, this Mixture-of-Experts model leads the pack with over 355k downloads, signaling a major shift toward sparse architecture efficiency in the latest generation of large language models. |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,161 | 33,426,285 | The most downloaded GGUF model of the week, leveraging the unsloth optimization stack to make the massive 35B parameter MoE model accessible on consumer hardware. |
| [Deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 3,332 | 44,508 | The newest iteration of the DeepSeek Flash series, bridging the gap between dense and Mixture-of-Experts architectures with enhanced image-text understanding capabilities. |
| [OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored) | OpenUncensored | 506 | 4,032 | A community-driven variant removing safety guardrails, trending as users experiment with the raw capabilities of the new DeepSeek-V4.1 framework. |
| [AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF) | AtomicChat | 439 | 160,942 | Combines the uncensored DeepSeek-V4.1 release with advanced quantization (GSQ/RCO), demonstrating the speed-running nature of the current quantization ecosystem. |

#### 🎨 Multimodal & Generation (image, video, audio, text-to-X)
| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 15,996 | 3,327,061 | A top-tier diffusion model for image-to-video and text-to-video generation, maintaining high engagement due to its versatility and high-fidelity output. |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 997 | 7,849 | A specialized model for music and song generation, trending as the open-source audio generation space diversifies beyond speech synthesis. |
| [google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3) | google | 634 | 21,217 | An audio-to-audio and text-to-audio model from Google's Magenta team, trending for its real-time processing capabilities and low-latency audio generation. |
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 1,317 | 8,624 | The latest development version of the Ideogram model, trending for its advanced text-to-image and image-editing capabilities with improved typography handling. |
| [Cloudflare/clef-2](https://huggingface.co/Cloudflare/clef-2) | Cloudflare | 479 | 2,855 | A compact, efficient multimodal model focused on text and image processing, trending within the edge-computing and lightweight AI community. |

#### 🔧 Specialized Models (code, math, medical, embeddings)
| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,424 | 7,272,867 | A heavily modified "abliterated" version of Qwen4, trending for its unrestricted capabilities and popularity in the uncensored AI subset. |
| [banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF](https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF) | banyohavlusu23 | 369 | 211,777 | A distilled, coding-focused variant of Qwen4, trending among developers looking for efficient, specialized code-generation models. |
| [shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB](https://huggingface.co/shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB) | shinmegamiboson | 466 | 114,200 | A quantization showcase aiming to push the boundaries of model size vs. performance, trending for its specific 10.6GB parameter size. |
| [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | thinkingmachines | 506 | 7,124 | A Mixture-of-Experts model focusing on conversational agents and loop-based interaction, trending for its unique architectural approach. |
| [BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base) | BILGEM-AI | 612 | 6,670 | A Turkish language model base, trending for its representation of under-resourced language models in the global open-source landscape. |

#### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)
| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,382 | 5,044,120 | A quantization expert's take on Qwen4, utilizing GSQ and RCO techniques to reduce footprint while maintaining performance. |
| [unsloth/DeepSeek-V4.1-Flash-1214-GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) | unsloth | 343 | 550,650 | The GGUF port of the DeepSeek-V4.1-Flash model, trending as the unsloth team rapidly ports new releases to the GGUF format. |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 309 | 1,856 | A ternary quantization model, trending for its innovative approach to extreme compression and conversational tool use. |
| [ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | ukisai | 635 | 4,901 | A Swift-tuned version of Qwen4, trending for its optimized instruction-following and chat alignment. |
| [facebook/grog3d](https://huggingface.co/facebook/grog3d) | facebook | 469 | 862 | A 3D scene reconstruction model, trending for its ability to generate sparse-view 3D assets from 2D inputs. |

### Ecosystem Signal
The most significant trend this week is the **explosive adoption of the Qwen4 framework**, particularly the 35B MoE variant. Models like `unsloth/Qwen4-35B-A3B-GGUF` and `ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF` demonstrate that the community is not just waiting for full-precision releases but is immediately building the quantization and fine-tuning infrastructure necessary to run these models on consumer hardware. 

Furthermore, there is a clear **race to "uncensored" variants** of the newly released DeepSeek-V4.1-Flash. Multiple uploads (AtomicChat, OpenUncensored, SC117) are competing to provide the most flexible versions of the model, highlighting a persistent tension between model release cycles and community-driven modification. Finally, the dominance of **Lightricks/LTX-2.5** in the multimodal space indicates that video generation is becoming a primary battleground for open-source diffusion models, rivaling the text-focused LLM wars.

### Worth Exploring
*   **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)**: This is the essential entry point for anyone wanting to run the current state-of-the-art Qwen4 model. The unsloth optimization makes a 35B parameter MoE model viable on a single GPU, representing a major accessibility breakthrough.
*   **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**: For developers interested in video AI, this model is the current benchmark for high-quality, versatile video generation (text-to-video and image-to-video) within the open-source sphere.
*   **[AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF)**: A fascinating case study in the modern AI ecosystem, combining a new LLM release with aggressive quantization and uncensoring in a single package, showcasing the agility of the GGUF community.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*