# Hugging Face Trending Models Digest 2026-12-04

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-04 00:49 UTC

---

# Hugging Face Trending Models Digest (2026-12-04)

### Today's Highlights

The trending leaderboard is currently dominated by **Lightricks/LTX-2.5**, which garnered 13,934 likes and 3.03M downloads, cementing its status as the week's most engaging model. The top three models by likes are all multimodal: **Qwen3.8-27B** (20,902 likes), **Amazon-FMR/Ergo** (2,023 likes), and **facebook/sam3** (7,708 likes). A noticeable trend this week is the proliferation of quantized and fine-tuned variants of the **Inkling-2-Mini** architecture, with four distinct GGUF and GGUF-adapted entries appearing in the top 30, signaling strong community interest in efficient local inference.

### Trending Models

#### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon-FMR | 2,023 | 10,312 | A text-generation model from Amazon focused on conversational AI and agent workflows, trending due to its robust instruction-tuning and enterprise backing. |
| [OpenUncensored/Ergo-Uncensored](https://huggingface.co/OpenUncensored/Ergo-Uncensored) | OpenUncensored | 235 | 1,637 | An uncensored variant of the Ergo model, trending within the open-weight community for removing safety guardrails. |
| [google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it) | google | 99 | 1 | A 26-billion parameter multimodal model fine-tuned on medical data, trending as a specialized tool for biomedical image and text reasoning. |
| [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) | google | 417 | 6,108 | A text-generation model specialized for biology, leveraging a Gemma4 architecture to process genomic and cellular data. |
| [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | ibm-granite | 414 | 6,054 | A 2-billion parameter model designed for document understanding and information extraction, trending for its efficiency in processing complex layouts. |

#### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 13,934 | 3,030,400 | The week's standout model, a diffusion-based system for image-to-video and text-to-video generation, trending due to its high-fidelity motion and broad task support. |
| [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Qwen | 20,902 | 4,634,656 | A massive 27-billion parameter model leading in multimodal capabilities, trending for its strong performance in image-text and video-text retrieval. |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 1,590 | 20,060 | A model capable of generating unlimited SVG vectors from text or images, trending for its unique approach to vector graphics and resolution independence. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,035 | 300,528 | A compact multimodal model trending for its versatility in image-to-text tasks and conversational agents, frequently adapted into quantized formats. |
| [facebook/sam3](https://huggingface.co/facebook/sam3) | facebook | 7,708 | 1,595,408 | An advanced segment Anything Model trending for video mask generation and 3D-aware feature extraction, widely used in computer vision pipelines. |

#### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | --- | ---: | ---: | :--- |
| [nvidia/Nemotron-Labs-Image-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B) | nvidia | 504 | 3,877 | A text-to-image model from NVIDIA trending for its high-fidelity generation and integration within the Nemotron research ecosystem. |
| [SulphurAI/Sulphur-3](https://huggingface.co/SulphurAI/Sulphur-3) | SulphurAI | 1,391 | 1,189,108 | A base model trending for its association with the MiniMax H3 architecture, noted for its large parameter count and unconventional licensing. |
| [openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) | openbmb | 294 | 15 | A MoE (Mixture of Experts) model trending for its efficiency in text generation despite a large parameter footprint, currently with minimal downloads. |
| [mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B) | mistralai | 348 | 5,017 | An embedding model trending for its multimodal contrastive learning capabilities, supporting video and text-to-video retrieval. |
| [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | kandinskylab | 654 | 7,870 | A super-resolution model trending for its ability to upscale images while preserving artistic style, part of the Kandinsky suite. |

#### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | --- | ---: | ---: | :--- |
| [unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) | unsloth | 1,761 | 5,151,924 | A highly downloaded GGUF-quantized version of Inkling-2-Mini, trending for making the model accessible on consumer GPUs via llama.cpp. |
| [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) | prism-ml | 1,172 | 962,541 | A 2-bit ternary quantized LLM trending for its extreme compression ratios and ability to run on very low-resource hardware. |
| [ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF) | ISTA-DASLab | 506 | 261,617 | A quantized variant utilizing GSQ and RCO techniques, trending for its mixed-precision efficiency and niche community adoption. |
| [AtomicChat/Inkling-2-Mini-Uncensored-GGUF](https://huggingface.co/AtomicChat/Inkling-2-Mini-Uncensored-GGUF) | AtomicChat | 1,112 | 2,029,583 | An uncensored GGUF port of Inkling-2-Mini, trending for users seeking unfiltered local inference. |
| [caveman-so/caveling-2-mini](https://huggingface.co/caveman-so/caveling-2-mini) | caveman-so | 204 | 1,409 | A small, community-adapted model trending for its specific focus on inkling2 loop architectures in a compact package. |

### Ecosystem Signal

The current Hugging Face landscape reveals a **bimodal distribution of interest**: large, capable multimodal models like Qwen3.8-27B and Lightricks/LTX-2.5 dominate the top ranks by download volume, reflecting a continued demand for general-purpose, high-capacity AI. Concurrently, there is a **surge in quantization activity**, with five distinct GGUF and ternary-quantized variants of the Inkling-2-Mini architecture appearing in the trending list. This suggests that while researchers and enterprises are pushing boundaries with 27B+ parameter models, the broader developer community is prioritizing efficiency, ease of local deployment, and accessibility. Open-weight models remain the clear leader, with proprietary or restricted models largely absent from the trending top 30, underscoring the platform's role as the primary distribution hub for community-driven innovation. Notable fine-tuning efforts are heavily concentrated on domain adaptation, specifically for medical reasoning (MedGemma) and document processing (Granite-docling), indicating a maturation of the ecosystem toward vertical-specific AI solutions.

### Worth Exploring

1.  **Lightricks/LTX-2.5**: This model is essential for anyone interested in the current state of AI video generation. Its ability to handle image-to-video, text-to-video, and video-to-video tasks within a single diffusion framework makes it a versatile tool for content creators and researchers looking to experiment with high-quality temporal consistency without needing multiple specialized pipelines.
2.  **Amazon-FMR/Ergo**: Worth studying for those tracking the integration of AI into enterprise workflows. As a text-generation model from Amazon, it represents a shift toward more conversational and agentic AI systems designed for complex task automation, providing insight into how major tech companies are fine-tuning models for specific productivity use cases.
3.  **unsloth/Inkling-2-Mini-GGUF**: A prime example of the week's quantization trend. For developers with limited GPU memory, this GGUF-quantized version of Inkling-2-Mini demonstrates how community-driven optimization can bring powerful multimodal capabilities to consumer-grade hardware, making it the most practical entry point for local inference of this architecture.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*