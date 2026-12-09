# Hugging Face Trending Models Digest 2026-12-09

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-09 10:54 UTC

---

# Hugging Face Trending Models Digest — 2026-12-09

## Today's Highlights

The trending landscape is dominated by the Qwen4-35B-A3B family, with the base model and various quantization/ablation variants collectively generating significant engagement. The debut of the **Amazon-FMR/Ergo** model signals expanding enterprise adoption, while **Lightricks/LTX-2.5** continues its reign as the top multimodal model by a wide margin. A notable trend is the proliferation of "abliterated" and uncensored variants, reflecting community demand for unrestricted model access.

## Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 7,232 | 155,467 | The flagship Qwen4 MoE release, leading weekly likes with 7.2k+ approvals and 155k downloads, showcasing the latest generation of Qwen's Mixture-of-Experts architecture. |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 2,828 | 17,046,819 | The most-downloaded model in the digest with over 17 million downloads, popularizing the Qwen4 MoE architecture in GGUF format for local inference. |
| [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | orcarouter | 1,060 | 277,656 | An "abliterated" GGUF variant designed to remove safety guardrails, trending due to community interest in uncensored local LLMs. |
| [OpenUncensored/Qwen4-35B-A3B-Uncensored](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored) | OpenUncensored | 563 | 7,888 | A transformer-based uncensored release gaining traction as an alternative to the abliterated GGUF versions, offering full model weights without modification. |
| [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon-FMR | 2,801 | 31,798 | A enterprise-focused text-generation model from Amazon's research arm, trending for its conversational capabilities and corporate backing. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 14,840 | 3,158,044 | The clear market leader in image-to-video and text-to-video generation, far outpacing competitors with over 3.1M downloads and 14.8k likes. |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 2,893 | 30,993 | A DeepSeek VL V2-based model for SVG generation, trending for its ability to produce unlimited vector graphics from text prompts. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,175 | 382,728 | A conversational image-text-to-text model gaining attention for its interactive capabilities and looping architecture. |
| [google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it) | google | 542 | 6,873 | Google's "any-to-any" multimodal model, trending for its versatility across text, image, and video tasks under the Gemma 4 framework. |
| [GensPI/Vidu-S3](https://huggingface.co/GensPI/Vidu-S3) | GensPI | 382 | 0 | A video generation model focused on avatar and video-to-video editing, notable for its zero-download count despite trending popularity. |

### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | ---: | ---: | ---: | :--- |
| [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) | google | 772 | 20,024 | A Gemma 4 text-generation model specialized for biology, trending for its application in cellular and genetic analysis. |
| [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | ibm-granite | 937 | 17,648 | IBM's document parsing and understanding model, trending for its state-of-the-art text extraction from complex documents. |
| [PaddlePaddle/PaddleOCR-VL-1.8](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8) | PaddlePaddle | 635 | 41,537 | An OCR-vision-language model integrating ERNIE 4.5, trending for its high accuracy in document scanning and text recognition tasks. |
| [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | kandinskylab | 1,290 | 11,062 | A diffusion-based super-resolution model, trending for its ability to upscale images while preserving artistic style. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 540 | 2,251,329 | An unstructured density ("UD") abliterated GGUF variant, trending for its unique quantization approach and large download base. |

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | ---: | ---: | ---: | :--- |
| [SC117/Qwen4-35B-A3B-abliterated-Strata](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-Strata) | SC117 | 389 | 331,329 | A combined ablation and Strata quantization format, trending for experimenting with layered pruning and compression techniques. |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 660 | 1,024,642 | A Strata-engine optimized release, trending for its efficient MoE activation and token-level compression. |
| [jesdga/Qwen4-35B-A3B-Basalt](jesdga/Qwen4-35B-A3B-Basalt) | jesdga | 409 | 2,322,382 | A basalt-adapted MoE variant, trending for its significant download count despite moderate like engagement, indicating active local usage. |
| [sliderforthewin/Looped-Qwen4-35B-A3B](sliderforthewin/Looped-Qwen4-35B-A3B) | sliderforthewin | 383 | 0 | A recurrent-depth transformer experiment, trending for its innovative looped architecture and zero-download status. |
| [OBLITERATUS/Qwen4-35B-A3B-OBLITERATED](OBLITERATUS/Qwen4-35B-A3B-OBLITERATED) | OBLITERATUS | 558 | 147,799 | A generic "abliterated" transformer release, trending as part of the broader uncensored model movement. |

## Ecosystem Signal

The Qwen4-35B-A3B family overwhelmingly dominates the trending landscape, accounting for 13 of the top 30 models and representing a broad spectrum of adaptations—from base weights to GGUF, abliterated, Strata, and basalt variants. This MoE architecture is clearly the primary driver of current Hugging Face momentum, with the unsloth GGUF release alone surpassing 17 million downloads. A distinct bifurcation is emerging: enterprise-backed models like Amazon-FMR/Ergo and Google's medgemma variants are gaining traction alongside a parallel surge in community-modified "abliterated" and uncensored versions, highlighting a tension between regulated AI deployment and the demand for open, unrestricted weights. Quantization formats (GGUF, Strata, UD) are heavily represented, indicating a mature ecosystem optimizing these large models for local consumer hardware. While multimodal generation is led by Lightricks/LTX-2.5, the text-focused Qwen variants demonstrate that model scale and community forking remain the primary trending signals on the platform.

## Worth Exploring

1. **unsloth/Qwen4-35B-A3B-GGUF** — With 17+ million downloads, this is the definitive entry point for anyone wanting to run a Qwen4 MoE model locally. The GGUF format ensures compatibility with llama.cpp and standard local inference pipelines, making it the most accessible high-performance MoE option currently available.

2. **Lightricks/LTX-2.5** — The clear leader in video generation, this model deserves study for its technical approach to image-to-video and text-to-video tasks. Its 14.8k likes and 3.1M downloads represent a significant lead over competitors, and understanding its architecture could provide insights into the future of accessible generative video.

3. **Amazon-FMR/Ergo** — As a rare trending model with corporate backing, Ergo offers a glimpse into how major tech companies are releasing open-weight models for specific enterprise use cases. Its conversational focus and 2.8k likes suggest growing enterprise interest in audit-compliant, instruction-tuned LLMs that bridge the gap between research prototypes and production deployments.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*