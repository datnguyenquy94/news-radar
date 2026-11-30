# Hugging Face Trending Models Digest 2026-11-30

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-11-30 07:44 UTC

---

# Hugging Face Trending Models Digest (2026-11-30)

## Today's Highlights
The Hugging Face leaderboard today reveals a strong dominance of the Qwen3.8-27B family, with three variants in the top 5 by weekly likes, signaling sustained momentum for the Qwen ecosystem. Quantization formats continue to drive massive download spikes, evidenced by the Ternary-Bonsai-2.5-27B-GGUF and numerous Inkling-2-Mini-GGUF derivatives surpassing their base model download counts. Meanwhile, generative video models like LTX-2.5 maintain high engagement, reflecting ongoing diversification beyond pure text agents.

## Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)
| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Qwen | 22,083 | 5,507,087 | A 27B parameter conversational model leading the leaderboard, trending due to its strong multilingual performance and frequent appearance in quantized variants. |
| [deepseek-ai/DeepSeek-V4.1-Flash-1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017) | deepseek-ai | 6,936 | 553,656 | A high-likely model trending for its balanced text generation capabilities and integration of recent architectural improvements. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 6,804 | 211,843 | A compact instruction-tuned model gaining traction for its image-text-to-text pipeline and efficiency. |
| [unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) | unsloth | 1,761 | 3,926,671 | A GGUF-quantized version of Inkling-2-Mini that has overtaken the base model in downloads, highlighting the shift toward quantized deployment. |
| [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) | prism-ml | 895 | 554,366 | A 2-bit quantized LLM trending for achieving significant size reduction while maintaining surprising capability, appealing to resource-constrained users. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)
| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 13,999 | 3,063,511 | The top trending model overall, a diffusion-based system for image-to-video and text-to-video generation leading the multimodal space. |
| [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | kandinskylab | 433 | 1,744 | A super-resolution model trending for its specialized image enhancement capabilities within the Kandinsky ecosystem. |
| [inworld/voice-isolator](https://huggingface.co/inworld/voice-isolator) | inworld | 1,089 | 25,148 | An audio-to-audio model trending for its speech enhancement and denoising features, reflecting growth in applied audio AI. |
| [higurashi-ai/Haru-4B](https://huggingface.co/higurashi-ai/Haru-4B) | higurashi-ai | 1,224 | 11,803 | A speech-to-speech model trending for its full-duplex capabilities and natural conversation flow. |
| [nari-labs/Qwen3.8-27B-NariQ-GGUF](https://huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF) | nari-labs | 323 | 43,939 | A quantized variant of Qwen3.8-27B trending for its coding-agent focus and integration of NariQ techniques. |

### 🔧 Specialized Models (code, math, medical, embeddings)
| Model | Author | Likes | Downloads | Summary |
| :--- | --- | ---: | ---: | :--- |
| [facebook/sam3](https://huggingface.co/facebook/sam3) | facebook | 8,542 | 1,675,720 | A segment Anything Model trending for its video and feature extraction capabilities, representing the latest iteration in SAM research. |
| [facebook/sam-3d-body-dinov3](https://huggingface.co/facebook/sam-3d-body-dinov3) | facebook | 2,317 | 22,652 | A 3D human mesh recovery model trending for its integration of DINOv3 features for pose estimation and body recovery. |
| [aleph-alpha/Kolibri-1.1](https://huggingface.co/Aleph-Alpha/Kolibri-1.1) | Aleph-Alpha | 254 | 2,357 | A MoE reasoning model trending for its focus on advanced logical capabilities and efficiency. |
| [ai-sage/GigaAM-v4](https://huggingface.co/ai-sage/GigaAM-v4) | ai-sage | 97 | 3,352 | An automatic speech recognition model trending for its feature extraction quality in the speech domain. |
| [KRAFTON/Raon-1-mini](https://huggingface.co/KRAFTON/Raon-1-mini) | KRAFTON | 260 | 2,243 | A compact text-generation model trending for its specialized architecture and efficiency. |

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)
| Model | Author | Likes | Downloads | Summary |
| :--- | --- | ---: | ---: | :--- |
| [unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) | unsloth | 1,761 | 3,926,671 | A GGUF-quantized fine-tune that has dramatically outperformed the base model in downloads, underscoring the critical role of quantization in adoption. |
| [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) | prism-ml | 895 | 554,366 | A 2-bit quantized fine-tune trending for pushing the boundaries of low-bit inference quality. |
| [ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF) | ISTA-DASLab | 433 | 139,677 | A specialized GGUF quantization fine-tune trending for its mixed-precision and GSQ/RCO techniques. |
| [orcarouter/Inkling-2-Mini-abliterated-GGUF](https://huggingface.co/orcarouter/Inkling-2-Mini-abliterated-GGUF) | orcarouter | 423 | 25,915 | An "abliterated" GGUF fine-tune trending for its uncensored direction and community interest in removing restrictions. |
| [AtomicChat/Inkling-2-Mini-Uncensored-GGUF](https://huggingface.co/AtomicChat/Inkling-2-Mini-Uncensored-GGUF) | AtomicChat | 1,173 | 1,470,331 | A popular uncensored GGUF variant trending for its modified safety profile and high download count despite lower likes. |

## Ecosystem Signal
The current Hugging Face landscape is characterized by a powerful convergence of three forces: the Qwen family's architectural dominance, the quantization revolution driven by GGUF and similar formats, and the expanding multimodal capabilities of diffusion and transformer models. Qwen3.8-27B serves as the primary anchor, not only leading in raw likes but spawning a robust ecosystem of quantized and specialized derivatives. There is a clear and undeniable shift toward open-weight models that can be heavily quantized; the "downloads vs. likes" gap is widening significantly for GGUF variants like Inkling-2-Mini-GGUF and Ternary-Bonsai, indicating that researchers and power users are prioritizing runnable, low-bit versions over base model exploration. Furthermore, the lines between "base models" and "fine-tunes" are blurring, with community-driven iterations—such as the various ablated or uncensored Inkling variants—garnering substantial traction and reshaping the distribution of model authority on the hub.

## Worth Exploring
*   **Lightricks/LTX-2.5**: This model is worth studying for anyone interested in the current state of generative video. It represents the leading edge of single-file diffusion pipelines, offering a rare combination of high download counts (over 3 million) and strong weekly likes, suggesting it is both powerful and user-friendly for text-to-video and image-to-video tasks.
*   **unsloth/Inkling-2-Mini-GGUF**: This is a critical case study in the quantization trend. Its download count nearly doubles that of the base Inkling-2-Mini, demonstrating that the community values deployability and efficiency over raw model scale. It is an essential model to test if one wants to understand the practical limits and capabilities of 4-bit-quantized Llama-based architectures.
*   **deepseek-ai/DeepSeek-V4.1-Flash-1017**: This model is worth exploring for those tracking the competitive dynamics between major AI labs. It sits firmly in the top tier of likes while maintaining massive download numbers, representing a "flash" release that has quickly become a standard reference point for text-generation capabilities in the open-weight space.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*