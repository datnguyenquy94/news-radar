# Hugging Face Trending Models Digest 2026-12-08

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-08 10:41 UTC

---

# Hugging Face Trending Models Digest
## 2026-12-08

### Today's Highlights

The trending landscape is dominated by the latest Qwen4-35B-A3B variants, with **Qwen/Qwen4-35B-A3B** leading at 6,652 likes and 133,411 downloads, reflecting strong community appetite for the new MoE architecture. A notable surge in specialized fine-tunes and quantizations is evident, particularly the "abliterated" and uncensored GGUF versions like **orcarouter/Qwen4-35B-A3B-abliterated-GGUF** (876 likes) and **AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF** (1,498 likes), which together amass millions of downloads and signal demand for boundary-pushing variants. Beyond the Qwen ecosystem, **Lightricks/LTX-2.5** stands out with 14,660 likes, cementing the momentum in image-to-video generation, while **google/cellgemma-e4b** (697 likes) represents a niche but growing interest in biology-focused text models. The list also reveals a healthy diversification, with models like **Amazon-FMR/Ergo** (2,660 likes) for text generation and **openbmb/MiniCPM5-15B-A2.5B** (978 likes) for efficient MoE text tasks.

### Trending Models

#### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 6,652 | 133,411 | The flagship Qwen4 MoE model leading the hub, featuring image-text-to-text capabilities with a sophisticated mixture-of-experts architecture that balances scale and efficiency. |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 2,537 | 14,430,809 | A GGUF-quantized version of the Qwen4-35B-A3B that dramatically increases accessibility, leveraging the unsloth optimization pipeline for efficient local inference. |
| [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon-FMR | 2,660 | 27,306 | A text-generation focused model from Amazon's lab, tuned for conversational AI and showcasing the corporate contribution to open-weight LLM spaces. |
| [openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) | openbmb | 978 | 16,940 | A MoE-text generation model that offers a compelling efficiency trade-off, utilizing the A2.5B expert configuration for lightweight yet capable inference. |
| [google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it) | google | 418 | 5,849 | An any-to-any multimodal model tailored for medical applications, integrating Gemini-inspired capabilities across text and imaging tasks. |

#### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | --- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 14,660 | 3,164,041 | A premier image-to-video and text-to-video diffusion model, leading the pack in video generation with versatile conditional control and high-fidelity output. |
| [Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) | Qwen | 647 | 91,155 | An FP8-quantized variant of the Qwen4-35B-A3B base, optimizing for speed and reduced memory footprint while maintaining the image-text-to-text pipeline. |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 2,735 | 28,491 | A transformer-based model for SVG generation, representing a unique intersection of AI and vector graphics rendering from Baidu's research. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,065 | 368,402 | A conversational image-text-to-text model featuring the novel "inkling2_loop" architecture, intriguing for its recurrent-depth reasoning capabilities. |
| [google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it) | google | 556 | 6,562 | A larger-capacity medical multimodal model with a 26B-A4B architecture, designed for complex image-to-text and text-to-image conversational flows. |

#### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | --- | ---: | ---: | :--- |
| [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | ibm-granite | 761 | 15,436 | A document understanding specialist focused on text extraction and structure preservation, part of the Granite family tuned for enterprise document AI. |
| [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | kandinskylab | 1,207 | 10,616 | A diffusion-based super-resolution model for image upscaling, leveraging the Kandinsky pipeline for high-fidelity detail recovery. |
| [Cactus-Compute/mirage](https://huggingface.co/Cactus-Compute/mirage) | Cactus-Compute | 552 | 117,007 | An image-to-text and zero-shot object detection model, notable for its "mirage" architecture that pushes multimodal grounding boundaries. |
| [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) | google | 697 | 16,530 | A biology-focused text-generation model (gemma4_text) that explores cellular and molecular language within the Gemm framework. |
| [black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b) | black-forest-labs | 327 | 2,217 | A feature-extraction and language-flow model that experiments with novel token dynamics and generative "flow" concepts. |

#### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | --- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 2,537 | 14,430,809 | (Appears in Language Models) A standout quantization that has become the most-downloaded Qwen4 variant, proving the community's shift toward GGUF for local LLM deployment. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 1,498 | 3,389,710 | A heavily downloaded uncensored GGUF port, reflecting a robust trend toward open, unfiltered model variants for research and creative use. |
| [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | orcarouter | 876 | 260,664 | An "abliterated" GGUF version that removes safety guardrails, part of a growing niche of community-driven, boundary-pushing model forks. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 369 | 1,578,002 | Another abliterated GGUF entry with specific "UD" (unstructured density) quantization, accumulating substantial downloads despite lower likes. |
| [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) | prism-ml | 1,380 | 1,205,913 | A ternary-quantized (2-bit) GGUF model pushing the extremes of compression, achieving remarkable size reduction for a 27B parameter architecture. |

### Ecosystem Signal

The December 8, 2026 snapshot reveals a clear bifurcation in momentum: the Qwen4-35B-A3B family absolutely dominates the leaderboard, accounting for the top three spots and numerous variants, which underscores Qwen's strategic success with the MoE architecture and the community's eager adoption. Quantization remains the primary driver of download volume, with GGUF variants collectively surpassing billions of downloads, indicating a mature ecosystem optimizing for consumer-grade hardware rather than just cloud throughput. There is a concurrent, vibrant trend in "abliterated" and uncensored fine-tunes, which, while lower in official likes, command massive download counts, suggesting a significant user base prioritizing unrestricted capability over curated safety. Outside the Qwen orbit, Lightricks' LTX-2.5 signifies that the video generation frontier is solidifying as a top-tier application area, while specialized domains like medical imaging (MedGemma) and document AI (Granite Docling) are gaining traction, reflecting a diversification away from pure chatLLMs toward vertical-specific utility.

### Worth Exploring

1. **unsloth/Qwen4-35B-A3B-GGUF** — This model is the essential entry point for anyone wanting to run the latest Qwen4 architecture locally. Its 14+ million downloads attest to the unsloth team's optimization prowess, making a 35B MoE model viable on consumer hardware. Studying this GGUF port offers a masterclass in modern quantization techniques and is the most practical way to experience Qwen4's capabilities without cloud credits.
2. **Lightricks/LTX-2.5** — For researchers or creators focused on video content, this is currently the most liked and downloaded video generation model on the hub. Its dual capability in image-to-video and text-to-video, combined with the high download count, makes it a benchmark for the state of open diffusion models in temporal generation.
3. **orcarouter/Qwen4-35B-A3B-abliterated-GGUF** — Worth examining for those interested in the "frontier" of open-weight customization. While the "abliterated" label implies removed safety constraints, the model's massive download volume (260K+) indicates it serves as a critical tool for specific research paradigms, jailbreak robustness testing, or creative writing workflows that require maximal model output flexibility.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*